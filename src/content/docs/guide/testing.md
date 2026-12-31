---
title: テスト
description: "@test と assert、ハンドラの差し替え、テスト用のハンドラ、テスト関数の制約、emela test"
---

テストは `@test` を付けた関数で、検証は `assert` で書きます。外の世界にはエフェクトを通して触れるので、ハンドラを差し替えるだけでテストになります。モックのための仕組みはありません。

```emela check
import Std.Console.{Console, SystemConsole, TestConsole}
import Std.State.{State}

type User(id: Int, name: String)

error NotFound(id: Int)

effect Users {
  fn find(id: Int) -> User fails NotFound
}

fn greet(id: Int) -> String fails NotFound uses { Users, Console } {
  users <- Users
  console <- Console
  user = users.find(id)
  console.print_line("Hello, #{user.name}!")
  user.name
}

handler FakeUsers: Users {
  fn find(id) {
    if id == 1 { User(id:, name: "alice") } else { fail NotFound(id:) }
  }
}

fn main() {
  with SystemConsole, FakeUsers {
    greet(1)
    ()
  }
}

@test
fn greet_returns_the_name() {
  lines <- State[List[String]]
  with State([]), TestConsole, FakeUsers {
    assert greet(1) == "alice"
    assert lines.get() == ["Hello, alice!"]
  }
}

@test
fn greet_fails_for_unknown_id() {
  with SystemConsole, FakeUsers {
    result = Some(greet(999)) escape { NotFound(_) -> None }
    assert result == None
  }
}
```

```console
$ emela test main.emel
running 2 tests
test greet_returns_the_name ... ok
test greet_fails_for_unknown_id ... ok

test result: ok. 2 passed; 0 failed; 0 filtered out
```

`greet` はテストのことを知りません。本番では with に本物のハンドラを、テストでは FakeUsers と TestConsole を書きます。

## @test と assert

`@test` は引数のない fn に付けます。どのファイルにも書けます。実装と同じファイルに書けば、非公開の関数をそのままテストできます。テスト関数は通常のビルドでは取り除かれるので、呼べるのはほかのテスト関数の中からだけです。

プロジェクトの `test/` はテストのルートで、テストにだけ使うモジュールを置きます。ここのモジュールは `@test` がなくても通常のビルドから取り除かれるので、引数を取る補助の関数も置けます。`src/` のモジュールの公開された関数を import して使い、`Pome.toml` の `[dev-dependencies]` に書いた Pome も使えます。

`assert 式` は、式が False のとき defect になります。

```emela check
error NotFound(id: Int)
  derive Show

fn find(id: Int) -> String fails NotFound {
  if id == 1 { "alice" } else { fail NotFound(id:) }
}

fn add(a: Int, b: Int) -> Int { a + b + 1 }

fn main() { () }

@test
fn add_works() {
  assert add(1, 2) == 3
}

@test
fn find_alice() {
  assert find(1) == "alice"
}

@test
fn find_bob() {
  assert find(2) == "bob"
}

@test
fn not_empty() {
  xs = [1, 2]
  assert List.is_empty(xs)
}

@test
fn crashes() {
  panic("boom")
}
```

```console
$ emela test main.emel
running 5 tests
test add_works ... FAILED
test find_alice ... ok
test find_bob ... FAILED
test not_empty ... FAILED
test crashes ... FAILED

failures:

---- add_works ----
 --> main.emel:14:3
defect: assertion failed: add(1, 2) == 3
  left: 4
 right: 3

---- find_bob ----
error: NotFound(id: 2)

---- not_empty ----
 --> main.emel:30:3
defect: assertion failed: List.is_empty(xs)

---- crashes ----
defect: boom

failures:
    add_works
    find_bob
    not_empty
    crashes

test result: FAILED. 1 passed; 4 failed; 0 filtered out
$ echo $?
1
```

失敗のメッセージは `assertion failed: <式の字面>` で、比較のときは続けて両辺の値（`left:` と `right:`）を出します。assert はキーワードで、コンパイラが式の形を見ます。`assert_eq` のような関数を使い分ける必要はありません。テスト関数の外でも使え、`main` の中で失敗すれば defect（終了コード 101）です。

テスト関数の中で処理されなかったエラー（上の `find_bob`）と defect（上の `crashes`）は、そのテストの失敗として報告され、ほかのテストは続けて実行されます。失敗することを確かめるときは、最初の例の `greet_fails_for_unknown_id` のように escape で値に変えて assert します。

## ハンドラを差し替える

テストで使うハンドラは普通のハンドラと同じように書きます。上の FakeUsers がそれです。同梱のエフェクトには、状態を State に置くテスト用のハンドラがあります。同じ with に `State(最初の状態)` を並べ、終わりに `State` の別名から状態を読んで確かめます。

| ハンドラ | 状態 | 説明 |
|---|---|---|
| `TestConsole` | `State[List[String]]` | `print_line` の行を順に貯める。`print_error_line` は捨てる |
| `TestClock` | `State[Instant]` | 仮の時刻で動く。実際の時間は待たない |
| `TestFileSystem` | `State[TestFiles]` | ファイルとディレクトリを状態に置く |
| `TestHttp` | `State[TestServer]` | `respond` の関数が応答を返し、送った要求を `sent` に貯める |
| `TestStdin` | `State[StdinLines]` | まだ読んでいない行を置く。`read_line` は先頭の行を取り出す |
| `TestStdout`、`TestStderr` | `State[StdoutText]`、`State[StderrText]` | 書いた文字列を `text` の後ろに足していく |

使い方は [Platform](/std/platform/)、[FileSystem](/std/file-system/)、[Http](/std/http/) にあります。TestStdin、TestStdout、TestStderr は `Std.Process` にあります。State そのものは [状態と資源](/guide/resources/) で扱います。後のマイナーバージョンで、これらのハンドラは状態の能力を引数で受け取る形に変わる予定です（[エフェクトとハンドラ](/guide/effects/)）。

TestClock の `sleep` は、どのタスクも先に進めなくなったとき、一番早く起きる予定の時刻まで時刻を進めます。タスクを使うコードも、実際の時計と同じ順で、待たずにテストできます。

```emela check
import Std.Clock.{Clock, TestClock}
import Std.Instant.{Instant}
import Std.State.{State}
import Std.Task.{Task}

fn slow() -> Int uses { Clock } {
  clock <- Clock
  clock.sleep(5000)
  1
}

@test
fn gives_up_after_100ms() {
  now <- State[Instant]
  with State(Instant.from_unix_milliseconds(0)), TestClock {
    assert Task.timeout(100, || slow()) == None
    assert Instant.to_unix_milliseconds(now.get()) == 100
  }
}

fn main() { () }
```

状態の型が違えば、`State(...)` はいくつでも同じ with に並べられます。`with Platform(), State(start), TestClock { ... }` のように、layer の後ろに書いたハンドラで一部だけを置き換えることもできます。

テスト関数の中で使うエフェクトは、ホストが与えるもの（Async、Io、ProcessHost）を除いてすべて with で供給します。この3つはテストランナーが与えるので、`sleep` や `with Process() { ... }` のハンドラもそのまま使えます。

```emela check=error
import Std.Console.{Console}

@test
fn prints() {
  console <- Console
  console.print_line("hi")
}

fn main() { () }
```

```text
error[E4301]: effect `Console` is not provided in test function `prints`
```

## emela test

```sh
emela test [パス] [フィルタ]
```

パスはエントリのファイルかプロジェクトのディレクトリで、省くと `.` です。フィルタを渡すと、名前に部分一致するテストだけを実行します。1つでも失敗すれば終了コード 1、なければ 0 です（テストが0個でも 0 です）。

テストの名前は、エントリのモジュールのものは関数名だけ、ほかのモジュールのものはモジュール名を前に付けます。`src/main.emel` と `src/text/slug.emel` のプロジェクトでは次のようになります。

```console
$ emela test
running 2 tests
test main_slug ... ok
test Text.Slug.joins_words ... ok

test result: ok. 2 passed; 0 failed; 0 filtered out
$ emela test . Slug
running 1 test
test Text.Slug.joins_words ... ok

test result: ok. 1 passed; 0 failed; 1 filtered out
```

ほかのオプションは [CLI](/tools/cli/) にあります。
