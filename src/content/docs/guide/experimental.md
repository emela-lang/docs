---
title: 実験的な機能
description: default-arguments、ensure、markup の使い方と有効にする方法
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

0.30 で試せる機能は次の3つです。

| 名前 | 使えるようになるもの |
|---|---|
| [`default-arguments`](#default-arguments) | 引数の既定値 |
| [`ensure`](#ensure) | 条件を満たさなければブロックを抜ける文 |
| [`markup`](#markup) | `.emelx` ファイルのマークアップ |

- `Pome.toml` で有効にすると、その Pome のソースだけに効きます。依存する側にもされる側にも伝わりません（[プロジェクトと Pome](/tools/pome/#experimental)）。
- 実験的な機能が出す診断には、``= note: experimental feature `ensure` `` のような行が付きます。
- 0.29.2 で実験的な機能だった[後置の `!` と `?`](/guide/errors/#値と失敗を行き来する--と-)（`option-error-operators`）と[符号なし整数](/guide/types/)（`unsigned-int`）は、0.30 で安定しました。名前を書いたままだと警告（W2304）が出ます。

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
