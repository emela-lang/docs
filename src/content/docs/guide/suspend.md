---
title: 中断する操作
description: suspend fn の操作、ハンドラでの実装、Async と Immediate
---

`suspend fn` で宣言した操作は、結果が出るまで呼び出し元を待たせることがあります。待っている間、ほかのタスクが走れます。呼ぶ側の書き方は普通の呼び出しと同じで、`await` のような印は付きません。

```emela check
import Std.Console.{Console, SystemConsole}
import Std.Clock.{Clock, SystemClock}
import Std.Instant.{Instant}

fn countdown(n: Int) {
  console <- Console
  clock <- Clock
  List.each(List.range(0, n), |i| {
    clock.sleep(100)
    console.print_line("#{n - i}")
  })
  console.print_line("liftoff")
}

fn main() {
  with SystemConsole, SystemClock {
    countdown(3) # 100 ミリ秒ごとに 3, 2, 1, liftoff
  }
}

# その場で答えるので、テストは待たない
handler InstantClock: Clock {
  fn sleep(_) { () }
  fn now() { Instant.from_unix_milliseconds(0) }
}

@test
fn countdown_does_not_wait() {
  with SystemConsole, InstantClock {
    countdown(3)
  }
}
```

```console
$ emela run main.emel
3
2
1
liftoff
```

同じ `countdown` が `main` では本当に待ち、テストではすぐ終わります。違うのは with に書いたハンドラだけです。

## suspend fn の操作

```emela
pub effect Clock {
  suspend fn sleep(ms: Int) -> ()
  fn now() -> Instant
}
```

ホストのタイマーや通信を待つ操作、ほかの suspend な操作を呼ぶ操作は、エフェクトの側で `suspend fn` と宣言します。中断しうることを示す印はここにだけ付き、関数のシグネチャ（`uses { Clock }`）にも呼び出し（`clock.sleep(100)`）にも付きません。呼ぶ側はエフェクトの宣言を見て、中断しうるかを知ります。

## ハンドラで実装する

実装は `fn` と書き、本体の値が操作の結果になります。`fn` の操作と書き方は変わらず、違うのは、本体で中断しうる呼び出しをしてよいことだけです。

```emela check
import Std.Clock.{Clock, SystemClock}
import Std.Console.{Console, SystemConsole}

effect Ask {
  suspend fn ask(question: String) -> Int
}

dyn handler SlowAnswer() -> Ask {
  with clock = Clock {
    provide {
      fn ask(question) {
        clock.sleep(50) # 本体で待てる
        String.length(question)
      }
    }
  }
}

fn main() {
  console <- Console
  ask <- Ask
  with SystemConsole, SystemClock, SlowAnswer() {
    n = ask.ask("hello")
    console.print_line("got #{n}")
  }
}
```

```console
$ emela run main.emel
got 5
```

実装に `suspend fn` と書くとエラー（E4017）です。`suspend` は、エフェクトの操作とハンドラのメンバー、外部関数という、本体のない宣言にだけ書きます。

```emela check=error
effect Ask {
  suspend fn ask(question: String) -> Int
}

handler LengthAnswer: Ask {
  suspend fn ask(question, resume) { resume(String.length(question)) }
}
```

```text
error[E4017]: the implementation of `ask` cannot take `resume`
   = help: write `fn ask` without `resume`, and make what is passed to `resume` the value of the body
```

:::caution[0.29 までの resume]
0.29 までは、実装が最後の引数で `resume` を受け取り、`resume(v)` で呼び出し元を再開していました。0.30 で `resume` はなくなりました。本体の最後で `resume(v)` を1回呼んでいるだけの実装は、`emela lint --fix` が `v` を返す形に書き換えます。ほかの使い方は次のように直します。

- コールバックの中で後から resume していたものは、`@external suspend fn` で完了を待ちます（[外部関数](/guide/external/#ホストからの通知を待つ)）。
- resume した後に続けていた仕事は、[Task.Background](/guide/concurrency/#taskbackground) で始めます。
- 値を1つずつ渡していたものは、[ジェネレータ](/guide/generators/)で書きます。
:::

## Async

Async は「ホストが後から続きを実行させる」ことを表すホストのエフェクトです。供給できるのはホストだけで、ハンドラも `x <- Async` も書けません。

Async を要求するのは `@external suspend fn`（[外部関数](/guide/external/)）の呼び出しだけです。それを呼ぶ同梱の SystemClock は Async に依存するので、`with SystemClock { ... }` の R には Async が残ります。タスクを始めて待つことや、Queue、Semaphore は、ホストを待たないので Async を要求しません。

`main` とテスト関数にはホストが Async を与えるので、残っていても動きます。uses 節で効果がないと宣言した関数の中では、エラーになります。

```emela check=error
import Std.Clock.{Clock, SystemClock}

fn pause() -> () uses {} {
  clock <- Clock
  with SystemClock { clock.sleep(10) }
}
```

```text
effect `Async` is not declared in `uses`
```

### その場で答えるハンドラ

テスト用の InstantClock のようにその場で答えるハンドラは、Async を要求しません。`with InstantClock { ... }` は実際に中断せず、型の上でも Async が現れません。

```emela check
import Std.Console.{Console, SystemConsole}
import Std.Clock.{Clock}
import Std.Instant.{Instant}

handler InstantClock: Clock {
  fn sleep(_) { () }
  fn now() { Instant.from_unix_milliseconds(0) }
}

# uses {} と書いても通る
fn nap() -> () uses {} {
  clock <- Clock
  with InstantClock {
    clock.sleep(1000)
  }
}

fn main() {
  console <- Console
  with SystemConsole {
    nap()
    console.print_line("woke")
  }
}
```

## Immediate

Immediate は「中断せず、呼んだその場で完了する」ことを表す組み込みの制約です。コンパイラが宣言から判定するので、実装を書くことはありません。suspend fn も `suspend handler` のメンバー（[状態と資源](/guide/resources/#ハンドラのメンバー)）も持たないエフェクトは、Async を除いて Immediate で、Console は Immediate、Clock は Immediate ではありません。どのハンドラを使うかには左右されません。

中断されると困る場所だけが、効果の型引数に `R: Immediate` と書いてこの制約を求めます。状態を読んでから書くまでの間に受け取った関数を呼ぶ、といった場所です。呼び出し側に印を付ける代わりに、型検査で止めます。

```emela check=error
import Std.Clock.{Clock, SystemClock}
import Std.Console.{Console, SystemConsole}

fn run_now[R: Immediate](f: fn() -> () uses { R }) -> () uses { R } { f() }

fn main() {
  console <- Console
  clock <- Clock
  with SystemConsole, SystemClock {
    run_now(|| console.print_line("ok")) # 通る
    run_now(|| clock.sleep(10)) # Clock は中断しうる
  }
}
```

```text
effect `Clock` may suspend, but `R` of `run_now` must be `Immediate`
```

エフェクトをまったく使わないことを求める制約 `Pure` もあります。どちらの細かい規則も[型と効果の体系](/reference/type-system/)にあります。

## fn の操作は中断できない

`fn` の操作（suspend fn でないもの）の実装が中断しないことは、コンパイル時に確かめられます。中断しうる呼び出しを含めたいなら、エフェクトの宣言で `suspend fn` にします。

```emela check=error
import Std.Clock.{Clock}
import Std.Instant.{Instant}

effect Stamp {
  fn stamp() -> Instant
}

dyn handler Slow() -> Stamp {
  with clock = Clock {
    provide {
      fn stamp() {
        clock.sleep(10)
        clock.now()
      }
    }
  }
}
```

```text
operation `sleep` of `Clock` is a `suspend fn` and may suspend, but operation `stamp` is not a `suspend fn`
  = help: declare `stamp` as a `suspend fn` in the effect
```

その場で答えるハンドラの with の中なら、本体の R が Immediate になるので suspend fn の操作も呼べます。

```emela check
import Std.Clock.{Clock}
import Std.Instant.{Instant}

handler InstantClock: Clock {
  fn sleep(_) { () }
  fn now() { Instant.from_unix_milliseconds(0) }
}

effect Stamp {
  fn stamp() -> Instant
}

# 本体の R が Immediate なので通る
handler Settled: Stamp {
  fn stamp() {
    clock <- Clock
    with InstantClock {
      clock.sleep(10)
      clock.now()
    }
  }
}

fn main() {
  stamp <- Stamp
  with Settled { _ = dbg(stamp.stamp()) }
}
```

`clock <- Clock` を書いて `clock.now()` のように fn の操作だけを呼ぶ本体も通り、Clock はハンドラの依存になります。

ハンドラのメンバーも同じです。`suspend` を付けずに宣言したメンバー（`dyn handler Open(path: String) -> ReadFile`）を実装するときの準備と release は、fn の操作の本体と同じ規則で検査します。開くときや閉じるときに待つなら、エフェクトの宣言で `suspend dyn handler Open(...)` にします。

## 誰も答えない待ち

待っている操作に答えるものがなくなると、枯渇という defect になり、終了コード 101 で終わります。タスクが互いに待ち合ったときと、ホストが外部関数の完了を知らせないまま終わるときに起きます（[並行処理](/guide/concurrency/#枯渇)）。

複数の処理を中断点で切り替えながら進めるのがタスクです（[並行処理](/guide/concurrency/)）。
