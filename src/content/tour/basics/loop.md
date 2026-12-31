---
title: loop
description: 名前と初期値を持つ繰り返しを、その場に書く
order: 7
---

前のページの `sum_to` は、途中の結果を渡すためだけに引数 `acc` を持っていました。`loop` を使うと、こうした繰り返しを関数に分けずにその場に書けます。

`loop 名前(変数: 初期値, ...) { 本体 }` は、変数を初期値にして本体を1回実行します。本体の中で `名前(次の値, ...)` と呼ぶと、変数を次の値にして本体をもう一度実行します。呼ばなければそこで終わり、本体の値が `loop` 全体の値になります。

`digits` は、`rest` を 10 で割りながら桁を数えます。`rest` が 10 より小さくなったら `count` を返して終わります。

変数を書き換えているのではなく、回るたびに新しい値に名前を付け直しています。名前の呼び出しは、本体の最後の処理でなければなりません。そのため、何回回ってもスタックを使い切りません。

リストの要素を順に扱うだけなら、`List.map` や `List.fold` のほうが短く書けます。`loop` は、いつ終わるかが途中の値で決まる繰り返しに向いています。

> **試してみよう**
> `go(rest / 10, count + 1)` を `go(rest / 10, count + 1) + 0` に変えて、コンパイラが何と言うか見てください。

```emela check tour
fn digits(n: Int) -> Int {
  loop go(rest: n, count: 1) {
    if rest < 10 { count } else { go(rest / 10, count + 1) }
  }
}

fn main() {
  dbg(digits(7))
  dbg(digits(12345))

  power = loop double(x: 1) {
    if x > 1000 { x } else { double(x * 2) }
  }
  dbg(power)
  ()
}
```

```console
$ emela run main.emel
1
5
1024
```
