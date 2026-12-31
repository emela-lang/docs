---
title: 他の言語との対応
description: TypeScript、Rust、Go、Kotlin / Java、Python の書き方が Emela で何に当たるかと、他の言語の感覚で書くと引っかかるところ
---

よく使う言語の書き方が Emela で何に当たるかを並べます。言語の全体を順に知りたいときは [Emela ツアー](/tour/) から読んでください。

## どの言語にも共通する対応

| ほかの言語 | Emela |
|---|---|
| null / nil / None | `Option[A]`（`Some(x)` と `None`） |
| throw / try / catch | `error` を宣言して `fail`、受けるのは `escape` |
| for / while | `List.each`、`List.map`、`List.fold`、再帰 |
| 再代入する変数 | 同じ名前での束縛し直し、可変な状態は `State` |
| クラスとメソッド `x.f()` | `type` と同じモジュールの関数。`x.f()` か `x \|> f` で呼ぶ |
| interface で依存を渡す、DI、モック | `effect`、`handler`、`with` |
| リソースの後始末（defer、try-with-resources、Drop） | `dyn handler` の `release` |
| async / await | 印なしの呼び出しと `Std.Task` |
| 文字列補間 | `"Hello, #{name}"` |
| 型クラス / interface | `trait` と `impl`、`derive` |

## TypeScript

| TypeScript | Emela |
|---|---|
| `type Shape = { kind: "circle"; r: number } \| ...` と `switch` | `enum Shape { Circle(r: Float) ... }` と `match` |
| `interface` / 構造的な型 | `type`（名前で区別する） |
| `null` / `undefined`、`?.`、`??` | `Option[A]`、`Option.map`、`Option.or` |
| `throw` / `try` / `catch` | `fail` / `escape`。エラーは型に出る |
| `async` / `await` / `Promise` | 印なしの呼び出しと `Std.Task` |
| `let` と再代入 | 同じ名前での束縛し直し |
| `` `Hello, ${name}` `` | `"Hello, #{name}"` |

## Rust

| Rust | Emela |
|---|---|
| `struct User { id: i32, name: String }` | `type User(id: Int, name: String)` |
| `User { name, ..user }` | `User(name:, ..user)` |
| `enum Shape { Circle { r: f64 }, Rect(f64, f64) }` | `enum Shape { Circle(r: Float), Rect(Float, Float) }` |
| `match x { A => .., _ => .. }` | `x match { A -> .. }` |
| `i32` / `i64` / `f64` / `bool` | `Int` / `Int64` / `Float` / `Bool` |
| `Result<T, E>` と `?` | `-> T fails E`。`?` を書かなくても伝わる。値として持ちたいときは [`e?T?`](/guide/errors/#値と失敗を行き来する--と-) で `Result` にする |
| `opt.ok_or(NotFound(id))?` | `Option.or_fail(opt, NotFound(id:))` |
| `panic!`、`todo!()` | `panic(..)`、`todo()` |
| `Drop` | ハンドラの `release` |
| `tokio::join!` / `select!` / `timeout` | `Task.both` / `Task.race` / `Task.timeout` |
| `dbg!(x)` | `dbg(x)` |

所有権、借用、ライフタイムはありません。値はすべて不変です。

## Go

| Go | Emela |
|---|---|
| `type User struct { ID int; Name string }` | `type User(id: Int, name: String)` |
| `func (u User) Greet() string` | `fn greet(u: User) -> String` と `u.greet()` |
| `(T, error)` を返す | `-> T fails E` |
| `if err != nil { return err }` | 何も書かない（自動で伝わる） |
| `errors.As` / `errors.Is` | `escape { NotFound(..) -> ... }` |
| `fmt.Errorf("...: %w", err)` | `escape { A(..) -> fail B(..) }` |
| `defer conn.Close()` | ハンドラの `release` |
| `go f()` | `tasks.start(|| f())`（`with tasks = Tasks()` か `Task.Background()` の中だけ） |
| `errgroup.Group` | `Tasks`、`Task.all`、`Task.map` |
| `context.WithTimeout` | `Task.timeout` |
| `select` で最初の1つ | `Task.race` |
| チャネル | `Queue`（一度だけの受け渡しも、容量 1 の `Queue`） |
| `semaphore`、ワーカーの数の上限 | `Semaphore` |

goroutine と違い、タスクはそれを始めた `with` より長生きしません。キャンセルのために `ctx` を引数で回す必要もなく、`Tasks` の本体が値を返した時点で残っているタスクが中断されます。1つのタスクだけを止めたいときは、そのタスクを専用の `Tasks` で始めてその `with` を抜けるか、`Queue` を閉じて止める合図にします。

## Kotlin / Java

| Kotlin / Java | Emela |
|---|---|
| `data class` / `record` | `type User(id: Int, name: String)` |
| `user.copy(name = "bob")` | `User(name: "bob", ..user)` |
| `sealed interface` と実装 | `enum` とバリアント |
| `when (x) { is A -> ... }` / `switch` のパターン | `x match { A(..) -> ... }` |
| `User?`、`?.`、`?:`、`Optional` | `Option[User]`、`Option.map`、`Option.or` |
| 検査例外 `throws NotFoundException` | `fails NotFound` |
| `RuntimeException` | defect（`panic`） |
| 拡張関数 / static ユーティリティ | モジュールの関数と `\|>` |
| コンストラクタ注入、Mockito | `effect` / `handler` / `with`、テスト用のハンドラ |
| `coroutineScope` / `StructuredTaskScope` | `Tasks` |
| `async` と `await()` | `tasks.start` と `join` |
| `withTimeoutOrNull` | `Task.timeout` |
| `@Test` と `assertEquals` | `@test` と `assert` |

オーバーロードはありません。引数の数や型が違う関数には別の名前を付けます。

## Python

| Python | Emela |
|---|---|
| `@dataclass(frozen=True) class User` | `type User(id: Int, name: String)` |
| `replace(user, name="bob")` | `User(name: "bob", ..user)` |
| `match` / `case` | 後置の `x match { ... }` |
| `None` / `Optional[T]` | `Option[T]` の `None` |
| `raise NotFound(id)` | `fail NotFound(id:)` |
| `try` / `except NotFound` | `escape { NotFound(_) -> ... }` |
| `for x in xs` / 内包表記 | `for`（[ジェネレータと for](/guide/generators/)）、`List.each`、`List.map`、`List.filter`、`List.fold` |
| ジェネレータと `yield` | `Std.Generator` と `Std.Seq` |
| `x += 1` | `x = x + 1`（束縛し直し） |
| `mock.patch` | ハンドラの差し替え |
| `asyncio.gather` / `TaskGroup` / `wait_for` | `Task.all` / `Tasks` / `Task.timeout` |
| `print(x)` | `console <- Console` と `console.print_line(...)`、デバッグなら `dbg(x)` |
| インデント | `{ }` |

型は静的に決まり、ほとんどは推論されます。`dict` と `set` に当たるのは `Std.Map` と `Std.Set`、`json` に当たるのは `Std.Json` と `derive Encode, Decode` です。

## 引っかかりやすいところ

```emela check
type User(id: Int, name: String)

fn greet(user: User) -> String {
  "Hello, #{user.name}!"
}

fn main() {
  count = 0
  count = count + 1 # 再代入でなく、同じ名前で束縛し直す
  sum = List.range(1, 11).fold(0, |acc, n| acc + n)
  first = [10, 20, 30].get(0)
  user = User(id: 1, name: "alice")
  dbg(user.greet())
  dbg("#{count} #{sum}")
  dbg(first)
  ()
}
```

```console
$ emela run main.emel
"Hello, alice!"
"1 55"
Some(10)
```

繰り返しは `List.each`、`List.fold` のような関数、`for`、`loop` で書きます（[制御構文](/guide/control-flow/)）。`while` はなく、`loop` は値を渡しながら自分を呼び直す形です。自分への末尾呼び出しはスタックを使いません。添字アクセス `xs[0]` もなく、`List.get` が `Option` を返します。

クラスはありません。`user.greet()` は、`User` を定義したモジュールにある、最初の引数が `User` の関数 `greet` を呼びます。`.` で書けるのは、フィールドの参照、この形の関数の呼び出し、エフェクトの操作（`users <- Users` の後の `users.find(1)`）です。

`x <- X` は import とは別物で、エフェクト `X` に別名 `x` を付ける文です。値は作らず、`x.op(...)` を呼んだ時点でいちばん内側の `X` のハンドラが働きます。特定のハンドラを指す値（能力の値）が要るときは、`with x = H` と名前を付けた項目で作ります。すでに供給されているものは `with x = X` で名前を付けます。能力の値の型は `use X` で、引数に渡したり返したりできますが、それを作った `with` の外へは持ち出せません（E4405）。名前を付けた項目は、エフェクトを名前で供給しません。`use X` は型で、式には書けません（E4410）。`main` に残ってよいエフェクトはなく、使うものは `main` の中の `with` で全部供給します。標準のハンドラは `Std.Platform` の `Platform` と、ファイルや引数も含む `Std.Process` の `Process` にまとまっています。

文字列は `+` でつなげず、補間 `"#{a}#{b}"` を使います。数の型の間に暗黙の変換はなく、`Int` は32ビットです。`Float.from_int` や `Int64.from_int` で明示して変換します。

名前の大文字と小文字に意味があります。変数と関数は `snake_case`、型・構成子・エフェクト・モジュールは `PascalCase` で、`HTTP` は型名に使えず `Http` と書きます。
