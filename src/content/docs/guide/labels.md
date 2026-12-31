---
title: エフェクトのラベル
description: effect L of E と X by S で、同じエフェクトを場所ごとに別のハンドラで供給する
---

同じエフェクトを、場所ごとに別のハンドラで供給したいときはラベルを使います。ラベルは、あるエフェクトと同じ操作を持つ別の名前のエフェクトです。監査ログと通常の出力をどちらも Console で書きつつ、行き先を分ける、といった場面に使います。

```emela check
import Std.Console.{Console, SystemConsole, TestConsole}
import Std.State.{State}

effect AuditLog of Console

handler StderrConsole: Console {
  fn print_line(text) {
    console <- Console
    console.print_error_line(text)
  }
  fn print_error_line(text) {
    console <- Console
    console.print_error_line(text)
  }
}

fn transfer(from: String, to: String, amount: Int) {
  console <- Console
  audit <- AuditLog
  console.print_line("sent #{amount} from #{from} to #{to}")
  audit.print_line("transfer #{from} -> #{to}: #{amount}")
}

fn main() {
  with SystemConsole, AuditLog by StderrConsole {
    transfer("alice", "bob", 100)
  }
}

@test
fn transfers_are_audited() {
  audit <- State[List[String]]
  with SystemConsole, State([]), AuditLog by TestConsole {
    transfer("alice", "bob", 100)
    assert audit.get() == ["transfer alice -> bob: 100"]
  }
}
```

```console
$ emela run main.emel 2>/dev/null
sent 100 from alice to bob
$ emela run main.emel 2>&1 >/dev/null
transfer alice -> bob: 100
$ emela test main.emel
running 1 test
sent 100 from alice to bob
test transfers_are_audited ... ok

test result: ok. 1 passed; 0 failed; 0 filtered out
```

`transfer` の R は `{ Console, AuditLog }` です。Console と AuditLog は別のエフェクトなので、`main` では標準出力と標準エラーに、テストでは監査の行だけを State に集められます。

## ラベルを宣言する

```emela
effect AuditLog of Console
effect Hits of State[Int]
```

`effect L of E` は、E と同じ操作を持つエフェクト L を宣言します。L を E のラベル、E を L の元のエフェクトと呼びます。`audit <- AuditLog` と別名を付けて `audit.print_line(...)` のように E の操作をそのまま呼べますが、R に載るのは AuditLog で、Console とは別のエフェクトとして数えます。

元のエフェクトには、操作か[ハンドラのメンバー](/guide/resources/#ハンドラのメンバー)を持つ利用者のエフェクトを書きます。ラベルのラベルや、Async、Tasks のような組み込みのエフェクトのラベルは作れません（E4201）。ラベルを実装するハンドラも書けない（E4003）ので、元のエフェクトのハンドラを書いて、次の `by` で差し込みます。

ラベルは元のエフェクトのハンドラのメンバーも持ちます。`effect AuditFiles of Files` なら、with に `x = AuditFiles.Open(path)` と書いて、AuditFiles を担うハンドラの Open を開けます。

## X by S で供給する

with の項目 `X by S` は、エフェクトかラベル X を、S が指すハンドラで供給します。X が E かそのラベルのとき、S には次のどれかを書きます。

| S | 例 | 意味 |
|---|---|---|
| E のハンドラ | `AuditLog by StderrConsole` | ハンドラを開いて X を担わせる |
| ハンドラのメンバー | `Logs by Files.Open("a.log")` | メンバーを開いて X を担わせる |
| E か、E のラベル | `AuditLog by Console`、`Console by AuditLog` | その名前で供給されているハンドラに X も担わせる |
| E の能力の値 | `AuditLog by log` | その能力のハンドラに X を担わせる |

E に合わないものを書くとエラー（E4203）です。同じ X の項目を1つの with に2つ書くこともできません（E4204）。

```emela check
import Std.Console.{Console, SystemConsole}

effect AuditLog of Console
effect DebugLog of Console

handler PrefixConsole: Console {
  fn print_line(text) {
    console <- Console
    console.print_line("[audit] #{text}")
  }
  fn print_error_line(text) {
    console <- Console
    console.print_error_line("[audit] #{text}")
  }
}

fn audit() {
  console <- Console
  console.print_line("user 1 logged in")
}

fn debug() {
  console <- Console
  console.print_line("cache miss")
}

fn report() -> () uses { AuditLog, DebugLog } {
  with Console by AuditLog { audit() } # audit の中の Console を AuditLog が担う
  with Console by DebugLog { debug() }
}

fn main() {
  # 監査は PrefixConsole が、デバッグは SystemConsole が担う
  with SystemConsole, AuditLog by PrefixConsole, DebugLog by Console {
    report()
  }
}
```

```console
$ emela run main.emel
[audit] user 1 logged in
cache miss
```

- `audit` はラベルを知らないまま、普通に `console <- Console` と書いています。`Console by AuditLog` が、本体の中の Console を AuditLog の担い手に回します。
- `DebugLog by Console` は、DebugLog の区別を外して Console の担い手に戻します。
- PrefixConsole の依存の Console と、`by` の右の Console は、同じ with の SystemConsole が満たします。
- 複数のエフェクトを実装するハンドラ（`handler H: A + B`）を右に書くと、X に合う実装だけが使われます。
- `X by S` の項目には名前を付けられず、layer の中にも書けません。ラベルの担い手を能力の値にしたいときは、`with log = AuditLog { ... }` と書きます。型は元のエフェクトの `use Console` です。
- 本体が X を使わないと、警告（W4201）になります。

### 能力の値で供給する

`by` の右に能力の値を書くと、引数で受け取った能力を、名前で使う関数に渡せます。X はラベルでなく、ふつうのエフェクトでもかまいません。

```emela check
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

handler Tagged(tag: String): Logger {
  init(tag: String) { Self(tag:) }
  fn info(msg) {
    console <- Console
    console.print_line("[#{self.tag}] #{msg}")
  }
}

fn step(name: String) {
  log <- Logger
  log.info(name)
}

fn run_with(log: use Logger) {
  with Logger by log { step("build") }
}

fn main() {
  with SystemConsole, ci = Tagged(tag: "ci"), dev = Tagged(tag: "dev") {
    run_with(ci)
    run_with(dev)
  }
}
```

```console
$ emela run main.emel
[ci] build
[dev] build
```

能力の値は with の外で評価するので、同じ with で名前を付けた項目は書けません。

## 供給を忘れたとき

ラベルの供給を忘れると、`main` とテストでエラーになります。監査ログが黙って標準出力に混ざることはありません。混ぜたいときは、呼ぶ側が `AuditLog by Console` と明示します。

```emela check=error
import Std.Console.{Console, SystemConsole}

effect AuditLog of Console

fn main() {
  audit <- AuditLog
  with SystemConsole {
    audit.print_line("x")
  }
}
```

```text
effect `AuditLog` is not provided in `main`
```

関数の uses 節にはラベルをそのまま書きます（`uses { AuditLog, DebugLog }`）。元のエフェクトに戻すかどうかは呼ぶ側が決めるので、元のエフェクトは書きません。LSP もラベルのまま表示します。

:::caution[0.29 までの書き方]
0.30 で、ラベルの供給は `X by S` の1つの形にまとまりました。

| 0.29 まで | 0.30 |
|---|---|
| `with AuditLog { ... }` | `with Console by AuditLog { ... }` |
| `effect DebugLog of Console default` | `default` はなくなりました。`DebugLog by Console` と書いて供給します |

エフェクトやラベルだけを項目に書くとエラー（E2106）になります。
:::

## 型引数のあるエフェクトのラベル

型引数のあるエフェクトのラベルには、元のエフェクトの具体的な型引数を書きます（`effect Hits of State[Int]`）。ラベル自身は型引数を持ちません。同じ型の状態を2つ、名前で使い分けるのに使えます。

```emela check
import Std.State.{State}

effect Hits of State[Int]
effect Misses of State[Int]

fn look(key: String) {
  hits <- Hits
  misses <- Misses
  if key == "a" {
    hits.update(|n| n + 1)
  } else {
    misses.update(|n| n + 1)
  }
}

fn main() {
  hits <- Hits
  misses <- Misses
  with Hits by State(0), Misses by State(0) {
    List.each(["a", "b", "a"], look)
    _ = dbg((hits.get(), misses.get())) # (2, 1)
  }
}
```

能力の値を引数で渡す方法（[状態と資源](/guide/resources/#同じ型の状態を2つ持つ)）と比べ、途中の関数の引数を増やさずに済みます。
