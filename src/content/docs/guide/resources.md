---
title: 状態と資源
description: dyn handler で資源を開いて release で閉じる、ハンドラのメンバー、layer、State エフェクト、能力の持ち出し
---

接続やファイルのような資源は `dyn handler` で扱います。本体が with に入るときに資源を開き、`release` が with を抜けるときに必ず閉じます。値は不変なので、書き換える状態は State エフェクトに置きます。

```emela check
import Std.Console.{Console, SystemConsole}

effect Config {
  fn prefix() -> String
}

effect Store {
  fn get(key: String) -> String
}

handler EnvConfig: Config {
  fn prefix() { "v1" }
}

dyn handler MemoryStore() -> Store {
  with config = Config, console = Console {
    prefix = config.prefix()
    console.print_line("open store #{prefix}")
    provide {
      fn get(key) { "#{prefix}/#{key}" }

      release { console.print_line("close store #{prefix}") }
    }
  }
}

fn main() {
  console <- Console
  with SystemConsole, EnvConfig, MemoryStore() {
    store <- Store
    console.print_line(store.get("alice"))
    console.print_line(store.get("bob"))
  }
}
```

```console
$ emela run main.emel
open store v1
v1/alice
v1/bob
close store v1
```

## 準備、provide、release

`dyn handler` の本体のうち、`provide` より前を準備と呼びます。準備は with に入るときに1回走ります。`provide { ... }` は操作の実装を渡し、そこから with の本体が始まります。操作と `release` は、引数と、準備で束縛した変数をそのまま使えます。変数は不変なので、呼ぶたびに変わる状態は後で説明する State に置きます。

`release` は with を抜けるときに1回実行され、本体が値で終わっても、エラー、defect、中断で終わっても必ず走ります。片付けるものがなければ書きません。

次の例では本体が `Boom` で失敗しますが、release が先に走ってから escape がエラーを受けます。

```emela check
import Std.Console.{Console, SystemConsole}

error Boom

effect Store {
  fn get(key: String) -> String
}

dyn handler MemoryStore(prefix: String) -> Store {
  with console = Console {
    console.print_line("open")
    provide {
      fn get(key) { "#{prefix}/#{key}" }
      release { console.print_line("close") }
    }
  }
}

fn main() {
  console <- Console
  with SystemConsole {
    r = with MemoryStore(prefix: "v1") {
      console.print_line("body")
      if True { fail Boom }
      "unreachable"
    } escape {
      Boom -> "recovered"
    }
    console.print_line(r)
  }
}
```

```console
$ emela run main.emel
open
body
close
recovered
```

`dyn handler` の引数は with に入る前、with の外で評価されます。設定をエフェクトから受け取るときは、最初の例の `Config` のように準備の中で能力の値にして使います。

### provide を書ける位置

`provide` は本体の最後の式に書きます。最後の式が `if`、`match`、`with`、ブロックなら、その中の最後の式に書けるので、条件によって違う実装を渡せます。

```emela check
error BadLevel(name: String)

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler LevelLogger(level: String) -> Logger {
  level match {
    "info" -> provide {
      fn info(msg) {
        dbg(msg)
        ()
      }
    }
    "off" -> provide {
      fn info(_) { () }
    }
    _ -> fail BadLevel(name: level)
  }
}

fn greet() {
  log <- Logger
  log.info("hello")
}

fn main() {
  with LevelLogger(level: "info") { greet() }
  with LevelLogger(level: "off") { greet() }
  with LevelLogger(level: "loud") { greet() } escape {
    BadLevel(name:) -> {
      dbg("bad level #{name}")
      ()
    }
  }
}
```

```console
$ emela run main.emel
"hello"
"bad level loud"
```

- どの道も、`provide` に着くか、`fail` のように値を返さない式で終わらなければなりません（E4019）。ほかの位置の `provide` はエラー（E4018）です。
- 準備が失敗すると、with はそのエラーで終わります。起こすエラーは推論されます。`dyn handler LevelLogger(level: String) -> Logger fails BadLevel` と書いて固定することもでき、`pub` のハンドラで省くと lint が報告します（W3003）。
- ハンドラを開けるのは、with と layer の項目と、`by` の右だけです。ふつうの式としては呼べないので、release を飛ばすことはできません。

### 依存と初期化の順序

準備、release、操作が使うエフェクトが、そのハンドラの依存です。依存は with の外側のハンドラか、同じ with で先に開いた名前のない項目のハンドラが満たします。`with H1, ..., Hn { 本体 }` はハンドラを依存の順に並べて準備を順に実行し、本体を評価してから、逆の順に release を実行します。

途中の準備が失敗すると、開き終えたハンドラだけを逆順に release し、本体は評価しません。with はそのエラーで終わるので、escape で受けられます。

```emela check
import Std.Console.{Console, SystemConsole}

error ConnectFailed(url: String)

effect Config {
  fn url() -> String
}

effect Db {
  fn query(sql: String) -> String
}

dyn handler EnvConfig() -> Config {
  with console = Console {
    console.print_line("open config")
    provide {
      fn url() { "db://down" }
      release { console.print_line("close config") }
    }
  }
}

dyn handler LocalDb() -> Db {
  with config = Config, console = Console {
    url = config.url()
    if url == "db://down" { fail ConnectFailed(url:) }
    provide {
      fn query(sql) { sql }
      release { console.print_line("disconnect") }
    }
  }
}

fn main() {
  console <- Console
  with SystemConsole {
    with EnvConfig(), LocalDb() {
      console.print_line("body")
    } escape {
      ConnectFailed(url:) -> console.print_line("cannot connect to #{url}")
    }
  }
}
```

```console
$ emela run main.emel
open config
close config
cannot connect to db://down
```

### release は失敗できない

release はエラーで終われません（E4007）。失敗しうる後始末は release の中で escape して受けるか、`panic` で defect にします。

### init とフィールドを持つ handler から移る

0.29 までは、`handler` にフィールドと `init`、`release` を書いて資源を扱っていました。0.30 では警告（W4004）になり、0.31 でなくなる予定です。`emela lint --fix` では直らないので、手で書き換えます。

```emela
# 0.29 まで
handler LocalDb(url: String): Db {
  init {
    config <- Config
    Self(url: config.url())
  }
  release { close(self.url) }
  fn query(sql) { run(self.url, sql) }
}

# 0.30 から
dyn handler LocalDb() -> Db {
  with config = Config {
    url = config.url()
    provide {
      fn query(sql) { run(url, sql) }
      release { close(url) }
    }
  }
}
```

| 旧い書き方 | 新しい書き方 |
|---|---|
| `handler H(field: T): E` と `init(x: X) { ... }` | `dyn handler H(x: X) -> E { ... }`。引数は init のものを書き、フィールドは宣言しない |
| `Self(field: v)` | `provide { ... }` |
| `self.field` | 準備の変数か引数 |
| init の中の `config <- Config` | そのまま書ける。操作や release でも使うなら `with config = Config { ... }` |
| 操作の中の `log <- Logger`（W4003） | `provide` の外の `with log = Logger { ... }` |
| 何も持たない `handler H(): E` | `handler H: E`。with の項目の括弧も外す |
| init の中で開く `Files.Open(path)`（W4005） | `with file = Files.Open(path) { provide { ... } }` |

## ハンドラのメンバー

ファイルのように、1つのハンドラの下でいくつも開いては閉じる資源は、エフェクトのハンドラのメンバーで表します。`dyn handler Open(path: String) -> ReadFile` は操作ではなく、「このエフェクトのハンドラはみな、ReadFile を実装する Open という内側のハンドラを持つ」という宣言です。

```emela check
import Std.Console.{Console, SystemConsole}

error FileMissing(path: String)

effect ReadFile {
  fn read() -> String
}

effect Files {
  dyn handler Open(path: String) -> ReadFile fails FileMissing
}

dyn handler MemoryFiles() -> Files {
  with console = Console {
    provide {
      dyn handler Open(path) {
        if path == "missing.txt" { fail FileMissing(path:) }
        console.print_line("open #{path}")
        provide {
          fn read() { "contents of #{path}" }
          release { console.print_line("close #{path}") }
        }
      }
    }
  }
}

fn concat(a: use ReadFile, b: use ReadFile) -> String { "#{a.read()} + #{b.read()}" }

fn main() {
  with SystemConsole, MemoryFiles() {
    console <- Console
    with a = Files.Open("a.txt"), b = Files.Open("b.txt") {
      console.print_line(concat(a, b))
    }
    with c = Files.Open("missing.txt") {
      console.print_line(c.read())
    } escape {
      FileMissing(path:) -> console.print_line("no #{path}")
    }
  }
}
```

```console
$ emela run main.emel
open a.txt
open b.txt
contents of a.txt + contents of b.txt
close b.txt
close a.txt
no missing.txt
```

- 実装する側は `dyn handler Open(path) { ... }` と書きます。引数の型、実装するエフェクト、`fails` はメンバーの宣言から決まるので書きません。
- with では `x = Files.Open(引数)` の形で開きます。引数がなくても `()` を付けます。最も内側で Files を供給するハンドラの Open の準備が走り、x はその能力の値になります。with を抜けるときに release が走ります。能力の値 `fs: use Files` からは `fs.Open(引数)` で開けます。
- 名前を付けて開くと、開いたハンドラは x を通してだけ使います。同じ with に `Files.Open` を2つ並べても、a と b はそれぞれのファイルを指します。
- 名前を付けずに `with Files.Open("a.txt") { ... }` と書くと、ほかのハンドラと同じく、そのエフェクト（ここでは ReadFile）を名前で供給します。
- メンバーの中では、準備でもエフェクトを名前で使えません（E4301）。上の Console のように、外側の `dyn handler` の準備で能力の値にしておきます。
- `suspend dyn handler Open(...)` と宣言したメンバーは、開くときと閉じるときに中断できます（[中断する操作](/guide/suspend/)）。
- 引数も準備も要らないメンバーは、エフェクトに `handler ReadOnly: ReadFile` と宣言し、`handler ReadOnly { ... }` と実装します。開くときも括弧を付けません（`with r = Files.ReadOnly`）。
- [ラベル](/guide/labels/)も元のエフェクトのメンバーを持ちます（`x = AuditFiles.Open(path)`）。

## layer

layer はハンドラの束に名前を付ける宣言です。

```emela check
import Std.Console.{Console, SystemConsole}

effect Config {
  fn url() -> String
}

effect Db {
  fn query(sql: String) -> String
}

effect Cache {
  fn get(key: String) -> String
}

dyn handler EnvConfig() -> Config {
  with console = Console {
    console.print_line("open config")
    provide {
      fn url() { "db://local" }
      release { console.print_line("close config") }
    }
  }
}

dyn handler LocalDb() -> Db {
  with config = Config, console = Console {
    url = config.url()
    console.print_line("connect #{url}")
    provide {
      fn query(sql) { "#{sql} @ #{url}" }
      release { console.print_line("disconnect #{url}") }
    }
  }
}

dyn handler DbCache() -> Cache {
  with db = Db, console = Console {
    console.print_line("open cache")
    provide {
      fn get(key) { db.query("get #{key}") }
      release { console.print_line("close cache") }
    }
  }
}

layer AppLive {
  DbCache()
  LocalDb()
  EnvConfig()
}

handler TestConfig: Config {
  fn url() { "db://test" }
}

fn main() {
  console <- Console
  cache <- Cache
  with SystemConsole, AppLive() {
    console.print_line(cache.get("a"))
  }
  with SystemConsole, AppLive(), TestConfig {
    console.print_line(cache.get("b"))
  }
}
```

```console
$ emela run main.emel
open config
connect db://local
open cache
get a @ db://local
close cache
disconnect db://local
close config
connect db://test
open cache
get b @ db://test
close cache
disconnect db://test
```

layer の中にはハンドラ、ハンドラのメンバー、別の layer を並べます。`x = H` と `X by S` の項目は書けません。並び順は意味を持たず、初期化の順序はコンパイラが依存から決めます。上の例では `DbCache` を先に書いていますが、Db を使うので LocalDb の後に開かれます。

with に書いた layer は中のハンドラに展開してから並べられます。一部だけ差し替えるときは、`with AppLive(), TestConfig { ... }` のように後ろに並べます。上書きされた EnvConfig は開かれもしないので、2回目の実行では `open config` が出ていません。

layer の中で満たされない依存はエラーにならず、with の R に残ります。そのため、一部の依存を外から与える layer も書けます。main とテストでは R が空でなければならないので、そこで供給を忘れるとエラーになります。

```emela
layer Storage {
  DbCache()
  LocalDb()      # 準備で Config を使っている
}

fn main() {
  with SystemConsole, Storage() { ... }    # Config が供給されていない
}
```

layer は引数も取れます。型を書いた引数を名前の後ろに並べ、項目の引数の中で使います。項目の引数に書けるのは純粋な式だけです。

```emela check
effect Config {
  fn url() -> String
}

effect Db {
  fn query(sql: String) -> String
}

dyn handler FixedConfig(url: String) -> Config {
  provide {
    fn url() { url }
  }
}

dyn handler LocalDb() -> Db {
  with config = Config {
    provide {
      fn query(sql) { "#{sql} @ #{config.url()}" }
    }
  }
}

layer AppLive(host: String) {
  FixedConfig(url: "db://#{host}")
  LocalDb()
}

fn main() {
  db <- Db
  with AppLive(host: "local") {
    _ = dbg(db.query("select 1")) # "select 1 @ db://local"
  }
}
```

### Platform と Process

同梱のホスト用のハンドラは2つの layer にまとめてあります。

| layer | 中身 | ホストに求めるもの |
|---|---|---|
| `Platform`（`Std.Platform`） | SystemConsole、SystemClock、SystemRandom、SystemHttp | Async |
| `Process`（`Std.Process`） | Platform と SystemArgs、SystemStdin、SystemStdout、SystemStderr、SystemEnv、SystemFileSystem、SystemTcp、SystemCommand | Async、ProcessHost |

Process の中のハンドラは、ホストが OS のプロセスであること（ProcessHost）を求めます。`main` とテスト関数には ProcessHost が与えられるので、どちらも書けます。引数、標準入出力、環境変数、ファイルを使わないプログラムは `with Platform() { ... }` と書きます。

```emela check
import Std.Platform.{Platform}
import Std.Console.{Console}

fn main() {
  console <- Console
  with Platform() {
    console.print_line("hi")
  }
}
```

引数と標準出力を使うときは Process を書きます。Args はプログラム名を除いた引数を返し、Stdout と Stderr は改行を足さずに書く `print` を持ちます。人に読ませる行は Console、パイプやファイルに流すデータとプロンプトは Stdout と使い分けます。

```emela check
import Std.Console.{Console}
import Std.Process.{Process, Args, Stdout}

fn main() {
  args <- Args
  console <- Console
  with Process() {
    names = args.list()
    out <- Stdout
    out.print("hello")
    List.map(names, |n| out.print(", #{n}"))
    out.print_line("")
    console.print_line("#{List.length(names)} names")
  }
}
```

```console
$ emela run main.emel -- alice bob
hello, alice, bob
2 names
```

一部を差し替えるときは `with Platform(), MyClock { ... }` と後ろに並べます。Http を使わないプログラムなら、Http の注釈のないターゲットでも `with Platform()` のままビルドできます（[外部関数](/guide/external/)）。個々のハンドラは[標準ライブラリ](/std/platform/)を見てください。

## State

可変な状態は同梱のエフェクト `State[S]`（`Std.State`）で表します。with の項目 `State(初期値)` が状態を作り、値そのものは不変のままです。

```emela
pub effect State[S] {
  fn get() -> S
  fn set(value: S) -> ()
  fn update(f: fn(S) -> S) -> ()
}
```

```emela check
import Std.State.{State}

fn count_words(words: List[String]) {
  st <- State[Int]
  List.each(words, |_| st.update(|n| n + 1))
  st.get()
}

fn main() {
  with State(10) {
    _ = dbg(count_words(["a", "b", "c"])) # 13
  }
}
```

`State(10)` は `State[Int]` を名前で供給するので、別名 `st <- State[Int]` で使う関数にそのまま届きます。`State[Int]` は with を抜けると R から消え、外からは純粋に見えます。状態は with の終わりでなくなるので、最後の値が要るときは本体の中で `get` して返します。

仕様では、`State` を名前で使う形を後のマイナーバージョンで取り除くことが決まっています。`with st = State(10)` と名前を付け、`st` を引数で渡す形は、その後も使えます（[エフェクトとハンドラ](/guide/effects/)）。

状態の型 S は、初期値と、本体の R の `State[...]` から決まります。`State([])` の `[]` の要素の型も推論されますが、決まらないとき（同じ with に別の `State` を並べたときなど）はエラー（E4107）になるので、`State[List[String]]([])` と書きます。`update` の一息での実行や、中断をまたぐときの扱いは [State と Task](/std/state-task/) にあります。

:::caution[`State.run` は非推奨]
0.29 までの `State.run(initial, body)` は 0.30 で非推奨になりました（0.30.0 のコンパイラはまだ警告を出しません）。次のマイナーバージョンでなくなります。`(result, final) = State.run(10, || work())` は、`with State(10)` の本体で `work()` を呼び、終わりに別名の `get` で状態を読む形に直します。
:::

### 本体が失敗したとき

本体が失敗すると、状態を捨ててエラーだけが伝わります。失敗の時点の状態も欲しいときは、本体の中で escape して値に変えます。

```emela check
import Std.State.{State}

error TooMany(n: Int)

fn push(x: Int) {
  st <- State[List[Int]]
  st.update(|xs| List.append(xs, [x]))
  if List.length(st.get()) > 2 { fail TooMany(n: x) }
}

fn main() {
  # 外で受けると、状態は残らない
  r1 = with State([]) {
    List.each([1, 2, 3], push)
    []
  } escape {
    TooMany(n:) -> [n]
  }
  dbg(r1) # [3]

  # 本体の中で受けると、そこまでの状態が残る
  st <- State[List[Int]]
  with State([]) {
    List.each([1, 2, 3], push) escape { TooMany(_) -> () }
    _ = dbg(st.get()) # [1, 2, 3]
  }
}
```

### 同じ型の状態を2つ持つ

名前のない `State(0)` を2つ並べると、後ろだけが使われます。名前を付けると、それぞれの能力の値で使い分けられます。

```emela check
import Std.State.{State}

fn look(key: String, hits: use State[Int], misses: use State[Int]) {
  counter = if key == "a" { hits } else { misses }
  counter.update(|n| n + 1)
}

fn main() {
  with hits = State(0), misses = State(0) {
    List.each(["a", "b", "a"], |key| look(key, hits, misses))
    _ = dbg((hits.get(), misses.get())) # (2, 1)
  }
}
```

引数で渡さずに名前で使い分けたいときは、別の型で包む（`State[Hits]` と `State[Misses]`）か、[ラベル](/guide/labels/)（`effect Hits of State[Int]`）を使います。

### 状態を使うハンドラ

状態を使うハンドラは、状態の能力を `dyn handler` の引数で受け取ります。

```emela check
import Std.State.{State}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler RecordingLogger(lines: use State[List[String]]) -> Logger {
  provide {
    fn info(msg) { lines.update(|xs| List.append(xs, [msg])) }
  }
}

fn greet(name: String) {
  logger <- Logger
  logger.info("hello #{name}")
}

fn main() {
  with lines = State([]) {
    with RecordingLogger(lines) {
      greet("alice")
      greet("bob")
    }
    _ = dbg(lines.get()) # ["hello alice", "hello bob"]
  }
}
```

項目の引数は with の外で評価するので、State と RecordingLogger は別の with に分けます。ハンドラの中だけで使う状態なら、`dyn handler` の中で `with lines = State([]) { provide { ... } }` と開きます。

同梱のテスト用ハンドラ（TestConsole、TestClock、TestStdout など）は、0.30.0 では状態を名前で使う形なので、`with State([]), TestConsole { ... }` と並べます（[テスト](/guide/testing/)）。

## 能力を with の外へ持ち出さない

能力は、with の項目のハンドラが準備を終えてから release されるまでの間だけあります。能力の値と、それを抱えた値（捕まえたクロージャや、能力を入れたデータ）は、その能力を作った with の外へ出せません。外へ出たクロージャを呼ぶと、release 済みのハンドラを使うことになるためです。

```emela check=error
import Std.Console.{Console, SystemConsole}

effect Logger {
  fn info(msg: String) -> ()
}

dyn handler FileLogger(name: String) -> Logger {
  with console = Console {
    provide {
      fn info(msg) { console.print_line("#{name}: #{msg}") }
      release { () }
    }
  }
}

fn make_greeter() {
  with log = FileLogger(name: "app.log") {
    || log.info("hi") # log を抱えたまま with の外に出る
  }
}

fn main() {
  with SystemConsole {
    greet = make_greeter()
    greet()
  }
}
```

```text
error[E4405]: capability `log` leaves the `with` that made it
```

- 能力の値の操作を呼ぶと、R にはその能力そのもの（`log`）が載ります。`|| log.info("hi")` の型は `fn() -> () uses { log }` です。
- with の本体の値の型か with の Rにその with が作った能力が残ると、E4405 のエラーです。どの経路で外へ出ようとしても、能力は型と R に残るので、コンパイラが止めます。
- 能力の値そのものを返したり、データに入れて返したりしても同じです。with の中で引数に渡す、データに入れる、クロージャで捕まえるのはかまいません（[エフェクトとハンドラ](/guide/effects/)）。with の中で使い終わるクロージャ（`List.map(names, |n| log.info(n))`）も問題ありません。

別名はどのハンドラにも固定されません。別名を使うクロージャを関数から返すと、そのエフェクトは型の R に残り、呼んだ場所のハンドラが供給します。

```emela check
effect Logger {
  fn info(msg: String) -> ()
}

handler PlainLogger: Logger {
  fn info(msg) {
    dbg(msg)
    ()
  }
}

fn make_greeter() {
  log <- Logger
  || log.info("hi") # 型は fn() -> () uses { Logger }
}

fn main() {
  greet = make_greeter()
  with PlainLogger {
    greet()
  }
}
```

```console
$ emela run main.emel
"hi"
```

Tasks の能力、Task、Semaphore、Queue、`Yield` の能力の持ち出しも同じ規則で防ぎます（[並行処理](/guide/concurrency/)）。error のフィールドには能力を持たせられない（E4411）ので、エラーに乗って出ていくこともありません。
