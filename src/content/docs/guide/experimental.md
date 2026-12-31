---
title: 実験的な機能
description: option-error-operators、default-arguments、ensure、scoped-with、markup、dyn-handler の使い方と有効にする方法
---

まだ安定していない機能は、名前を指定して有効にしたときだけ使えます。互換性の保証の外にあり、どの版でも変わったり取り除かれたりします。

```toml
# Pome.toml
[experimental]
ensure = true
```

```sh
emela run --experimental-ensure main.emel   # この1回だけ有効にする
```

0.30 で試せる機能は次の6つです。

| 名前 | 使えるようになるもの |
|---|---|
| [`option-error-operators`](#option-error-operators) | 後置の `!` と `?`、`Result` 型 |
| [`default-arguments`](#default-arguments) | 引数の既定値 |
| [`ensure`](#ensure) | 条件を満たさなければブロックを抜ける文 |
| [`scoped-with`](#scoped-with) | ブロックの残りを本体にする with |
| [`markup`](#markup) | `.emelx` ファイルのマークアップ |
| [`dyn-handler`](#dyn-handler) | 開くときの処理を本体に書くハンドラ |

- `Pome.toml` で有効にすると、その Pome のソースだけに効きます。依存する側にもされる側にも伝わりません（[プロジェクトと Pome](/tools/pome/#experimental)）。
- 実験的な機能が出す診断には、``= note: experimental feature `ensure` `` のような行が付きます。
- 0.29.2 で実験的な機能だった符号なし整数（`unsigned-int`）は、0.30 で安定しました。名前を書いたままだと警告（W2304）が出ます。

## option-error-operators

Option や Result の値と、`fail` による失敗を行き来する後置の演算子です。

```emela check experimental=option-error-operators
error Down

type User(name: String, email: Option[String])

fn load(id: Int) -> User fails Down {
  if id == 1 { User(name: "alice", email: Some("a@example.com")) } else if id == 2 { User(name: "bob", email: None) } else { fail Down }
}

# None なら Option.Missing で失敗する
fn email_of(id: Int) -> String fails Down | Option.Missing {
  load(id).email!
}

fn main() {
  dbg(email_of(1)? escape { Down -> None }) # Some("a@example.com")
  dbg(email_of(2)? escape { Down -> None }) # None
  n: Result[Int, ParseError] = Int.parse("4x")?ParseError?
  _ = dbg(n) # Err(ParseError(input: "4x"))
}
```

```console
$ emela run --experimental-option-error-operators main.emel
Some("a@example.com")
None
Err(ParseError(input: "4x"))
```

- `e!` は、`Some(v)` か `Ok(v)` なら `v` を取り出し、`None` なら `Option.Missing` で、`Err(e)` なら `e` で失敗します。Bool には使えません。
- `e?` は、`!` が起こした `Option.Missing` を受けて Option に戻します。ほかのエラーはそのまま伝わります。
- `e?T?` は、エラー `T` だけを受けて `Result[A, T]` にします。
- 公開する関数の E に `Option.Missing` が残ると警告（W3203）になります。どの値がなかったのかが呼ぶ側に伝わらないためです。

## default-arguments

トップレベルの fn の引数に既定値を付けると、呼び出しで省けます。

```emela check experimental=default-arguments
fn connect(host: String, port: Int = 5432) -> String { "#{host}:#{port}" }

fn main() {
  dbg(connect("localhost")) # "localhost:5432"
  _ = dbg(connect("localhost", port: 80)) # "localhost:80"
}
```

- 既定値の式は純粋なものに限り、省いた呼び出しのたびに評価します。ほかの引数は参照できません。
- 既定値は型の一部ではありません。関数の値にすると、すべての引数が要ります。
- 省けるのは、呼ぶ側のモジュールでもこの機能を有効にしているときだけです。

## ensure

`ensure 条件 instead { ... }` は、条件が False なら残りの文を実行せず、`instead` のブロックの値でそのブロックを終えます。`ensure パターン = 式 instead { ... }` は、パターンに合わないときに抜け、合えば残りで変数を使えます。

```emela check experimental=ensure
error Invalid(reason: String)

fn first_even(xs: List[Int]) -> Int fails Invalid {
  ensure !List.is_empty(xs) instead { fail Invalid(reason: "empty") }
  ensure Some(n) = List.find(xs, |x| x % 2 == 0) instead { 0 }
  n * 10
}

fn main() {
  dbg(first_even([1, 4]) escape { Invalid(_) -> -1 }) # 40
  dbg(first_even([1, 3]) escape { Invalid(_) -> -1 }) # 0
  _ = dbg(first_even([]) escape { Invalid(_) -> -1 }) # -1
}
```

- `ensure パターン = 式 where 条件 instead { ... }` と、ガードも書けます。
- 抜けるのは書いたブロックだけです。関数の本体の一番外側に書けば関数が終わり、`if` や `with` の中に書けばそのブロックが終わります。
- ブロックの最後の文には書けません（E1116）。

## scoped-with

`scoped with 項目` は、ブロックの残りを本体にする with です。入れ子を増やさずにハンドラを供給できます。

```emela check experimental=scoped-with
import Std.Console.{Console}
import Std.Platform.{Platform}

fn main() {
  scoped with Platform()
  console <- Console
  console.print_line("hi")
}
```

`with 項目 { 残り }` と同じ意味で、ブロックの終わりで release します。続けて書いたときは、後に書いたものから release します。

## markup

拡張子が `.emelx` のファイルでは、関数の呼び出しの木をマークアップで書けます。タグは関数の名前、属性は名前付き引数です。

```emela
fn text(value: String) -> String { value }

fn div(class: fn() -> String, children: List[fn() -> String]) -> String {
  inner = List.map(children, |child| child()) |> String.concat
  "<div class='#{class()}'>#{inner}</div>"
}

fn b(children: List[fn() -> String]) -> String {
  "<b>#{List.map(children, |child| child()) |> String.concat}</b>"
}

fn page(user: String) -> String {
  <div class="page">
    Hello, <b>#{user}</b>
  </div>
}

fn main() {
  _ = dbg(page("alice"))
}
```

```console
$ emela run --experimental-markup main.emelx
"<div class='page'>Hello, <b>alice</b></div>"
```

- `<div class="page">...</div>` は `div(class: || "page", children: [...])` と同じです。属性と子は、引数のない関数で包んで渡します。
- `{式}` で式を埋め込みます。文字の並びは、その場で見える関数 `text` の呼び出しになります。
- `<>...</>` は関数 `fragment` の呼び出しです。
- HTML の要素の関数は同梱していません。関数を用意すれば、HTML に限らずどんな木にも使えます。

## dyn-handler

`dyn handler` は、`init` とフィールドの代わりに、開くときの処理を本体に書き、最後に `provide { ... }` で操作を渡すハンドラです。操作は本体の変数をそのまま使えます。

```emela check experimental=dyn-handler
import Std.Console.{Console, SystemConsole}

effect Store {
  fn get(key: String) -> String
}

dyn handler PrefixStore(prefix: String) -> Store {
  with console = Console {
    console.print_line("open #{prefix}")
    provide {
      fn get(key) { "#{prefix}/#{key}" }
      release { console.print_line("close #{prefix}") }
    }
  }
}

fn main() {
  store <- Store
  with SystemConsole, PrefixStore(prefix: "v1") {
    _ = dbg(store.get("a"))
  }
}
```

```console
$ emela run --experimental-dyn-handler main.emel
open v1
"v1/a"
close v1
```

- 開くときは、引数がなくても括弧を付けます（`PrefixStore(prefix: "v1")`）。
- 操作の中では、エフェクトを名前で使えません（E4301）。上の例のように `with console = Console { ... }` で能力の値にしてから使います。
- エフェクトのメンバーにも `dyn handler Open(path: String) -> ReadFile` と書けます。
- この機能を有効にしたモジュールでは、`handler` の操作の中で名前のままエフェクトを使うと警告（W4003）が出ます。
