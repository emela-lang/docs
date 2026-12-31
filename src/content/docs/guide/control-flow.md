---
title: 制御の流れ
description: if 式、&& と || の短絡、コレクションの関数と再帰と loop 式と for による繰り返し、末尾呼び出しの保証
---

分岐は `if` と `match` で書き、どちらも値を返す式です。while はなく、繰り返しは `List.map`、`List.fold`、`List.each` のような関数、再帰、`loop` 式、1つずつ渡される値を回す `for` で書きます。変数を書き換えて回すループはありません。

```emela check
fn sum(xs: List[Int], acc: Int) -> Int {
  xs match {
    []          -> acc
    [x, ..rest] -> sum(rest, acc + x) # 末尾呼び出し
  }
}

fn main() {
  dbg(sum(List.range(1, 10001), 0)) # 50005000
  ()
}
```

自分自身への末尾呼び出しはスタックを消費しないので、1万要素のリストをたどる再帰もループと同じように書けます。

## if

```emela check
error Invalid(input: String)

fn sign(n: Int) -> String {
  if n > 0 { "positive" } else if n < 0 { "negative" } else { "zero" }
}

fn validate(input: String) -> String fails Invalid {
  if String.length(input) == 0 { fail Invalid(input:) }
  input
}

fn main() {
  dbg(sign(-3)) # "negative"
  label = if 3 > 0 { "あり" } else { "なし" }
  dbg(label) # "あり"
  dbg(validate("ok") escape { Invalid(_) -> "?" }) # "ok"
  ()
}
```

条件を囲む括弧は要らず、本体の `{ }` は省けません。条件に書けるのは Bool だけで、数値や Option は条件になりません。if が式なので、三項演算子（`c ? a : b`）の代わりに `if c { a } else { b }` と書きます。

`else` のない if は値を返さず、型は `()` です。`validate` の `if ... { fail Invalid(input:) }` のように、条件付きで抜けるときに使います。値として使うなら `else` が要ります。

```emela check=error
fn main() {
  x = if True { 1 }
}
```

```text
type mismatch: expected `()`, found `Int`
```

## && と ||

`&&` と `||` は左から評価し、結果が決まった時点で右辺を評価しません。

```emela check
fn crash() -> Bool {
  panic("evaluated")
}

fn main() {
  dbg(False && crash()) # False   crash は呼ばれない
  dbg(True || crash()) # True
  ()
}
```

`a && b` は `if a { b } else { False }`、`a || b` は `if a { True } else { b }` と同じ意味です。否定は `!x` です。

## 繰り返し

リストを処理するときは、まず `List` の関数を使います。

```emela check
type Item(name: String, price: Int)

fn main() {
  items = [
    Item(name: "pen", price: 120),
    Item(name: "book", price: 1500),
    Item(name: "cup", price: 800),
  ]

  names = List.map(items, |i| i.name)
  dbg(names) # ["pen", "book", "cup"]

  cheap = List.filter(items, |i| i.price < 1000)
  dbg(List.length(cheap)) # 2

  total = List.fold(items, from: 0, f: |acc, i| acc + i.price)
  dbg(total) # 2420

  dbg(List.any(items, |i| i.price > 1000)) # True
  dbg(List.range(0, 5)) # [0, 1, 2, 3, 4]
  ()
}
```

決まった回数の繰り返しは、`List.range(from, to)` で作ったリストに関数を当てるか、再帰で書きます。リストの関数の一覧は [core のモジュール](/std/core/) にあります。

値を作らず、要素ごとに出力のような効果を起こすだけなら `List.each` を使います。`f` を先頭から順に呼び、`()` を返します。`f` も `()` を返す関数にします。

```emela check
import Std.Console.{Console, SystemConsole}

fn main() {
  with SystemConsole {
    out <- Console
    List.each(List.range(1, 4), |i| out.print_line("step #{i}"))
  }
}
```

```console
$ emela run main.emel
step 1
step 2
step 3
```

`f` が失敗すると、そこで止まって残りの要素には呼びません。`Std.Array`、`Std.Map`、`Std.Set` にも同じ `each` があり、それぞれの順序（Map と Set はキーの順）でたどります（[データ型](/guide/data/)）。

### 再帰

```emela check
fn count_down(n: Int, acc: List[Int]) -> List[Int] {
  if n == 0 { acc } else { count_down(n - 1, [n, ..acc]) }
}

fn gcd(a: Int, b: Int) -> Int {
  if b == 0 { a } else { gcd(b, a % b) }
}

fn main() {
  dbg(count_down(5, [])) # [1, 2, 3, 4, 5]
  dbg(gcd(48, 18)) # 6
  ()
}
```

トップレベルの関数は宣言の順序に関係なく、同じモジュールのほかの関数と自分自身を呼べます。補助の再帰は、関数の中の [局所関数](/guide/functions/#局所関数) にもできます。

### loop 式

その場で回す再帰は `loop` 式で書けます。自分を末尾で呼ぶだけの関数を宣言して、すぐに初期値で呼ぶ式です。

```emela check
fn digits(n: Int) -> List[Int] {
  loop go(rest: n, acc: []) {
    if rest < 10 { [rest, ..acc] } else { go(rest / 10, [rest % 10, ..acc]) }
  }
}

fn main() {
  dbg(digits(2026)) # [2, 0, 2, 6]
  ()
}
```

- 括弧の中には引数の名前と初期値を書きます。引数と同じ名前の変数から始めるときは `loop go(n:) { ... }` と省けます。型は初期値と呼び出しから推論します。
- 本体で `go(...)` を呼ぶと、新しい値で本体を最初から実行します。呼ばずに本体が終わると、その値が loop 式の値です。
- `go` を書けるのは本体の末尾位置での呼び出しだけです。`go(n) + 1` のように後に計算が残る呼び出しや、`escape` の対象、`with` の本体の中での呼び出しはエラー（E3111）です。局所関数の再帰と違い、スタックを消費しないことをコンパイラが確かめます。

### for

`for x <- e { ... }` は、`e` が1つずつ渡す値を受けて本体を実行します。途中でやめる `break` も書けます。リストは `Seq.from_list(xs)` で渡します。値を1つずつ渡す関数の書き方と合わせて[ジェネレータと for](/guide/generators/)で説明します。

## 末尾呼び出し

自分自身への末尾呼び出しはすべてのターゲットでスタックを消費しません。局所関数が本体の中で自分の名前を呼ぶときと、suspend な操作を含む関数でも同じで、100万回の再帰でもスタックはあふれません。

```emela check
fn count(n: Int, acc: Int) -> Int {
  if n == 0 { acc } else { count(n - 1, acc + 1) }
}

fn all_positive(xs: List[Int]) -> Bool {
  xs match {
    []          -> True
    [x, ..rest] -> x > 0 && all_positive(rest) # && の右辺も末尾位置
  }
}

fn main() {
  dbg(count(1000000, 0)) # 1000000
  dbg(all_positive(List.range(1, 1000000))) # True
  ()
}
```

末尾位置は関数の本体の最後の式と、そこにある if の分岐、match の腕、ブロックの最後の式、`&&` と `||` の右辺です。無名関数と局所関数の本体は、外側の関数にとっての末尾位置ではありません。`x + sum(rest)` のように呼んだ後に計算が残る再帰は末尾呼び出しにならず、深さの上限は実装に依ります。深くなりうるときは、累積の引数を足して末尾呼び出しの形にします。

`escape` の対象の式と `with` の本体は、最後の式に見えても末尾位置になりません。後で escape の腕やハンドラの release が走りうるので、呼んだ後にまだ仕事が残っています。escape の腕の本体は末尾位置です。対象や本体で自分を呼ぶと、末尾呼び出しに見えてスタックを消費するので、`emela lint` が警告（W3102）します。

```emela check
error Retry

fn attempt(n: Int) -> Int fails Retry {
  if n < 3 { fail Retry } else { n }
}

fn retry(n: Int) -> Int {
  attempt(n) escape {
    Retry -> retry(n + 1) # 腕の本体は末尾位置
  }
}

fn main() {
  dbg(retry(0)) # 3
  ()
}
```

2つ以上の関数が互いを末尾で呼ぶ相互再帰は、スタックを消費しないことを保証しません。

```emela check
fn is_even(n: Int) -> Bool {
  if n == 0 { True } else { is_odd(n - 1) }
}

fn is_odd(n: Int) -> Bool {
  if n == 0 { False } else { is_even(n - 1) }
}

fn main() {
  dbg(is_even(10)) # True
  ()
}
```

`is_even(1000000)` は JavaScript のターゲットでスタックがあふれます。深くなりうる相互再帰は1つの関数にまとめて状態を引数で渡す形に書き直します。

末尾位置の正確な定義は [ターゲット](/reference/targets/) にあります。

## 途中で抜ける

`return` と `continue` はなく、`break` は `for` の中にだけ書けます。関数の値は常に本体の最後の式です。早く抜けたいときは、分岐を if や match で分けてそれぞれの最後に値を置くか、失敗として `fail` で抜けます（[エラー](/guide/errors/)）。条件付きで抜けるだけなら、`if 条件 { fail ... }` を本体の先頭に並べます。

## match

値の形で分けるときは `match` を使います。後置で `式 match { 腕 }` と書きます。

```emela check
fn describe(n: Int) -> String {
  n match {
    0             -> "zero"
    n where n < 0 -> "negative"
    _             -> "positive"
  }
}

fn main() {
  dbg(describe(-2)) # "negative"
  ()
}
```

パターンの種類と網羅性の検査は [パターンマッチ](/guide/pattern-matching/) にあります。
