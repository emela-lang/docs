---
title: for とジェネレータ
description: 値を1つずつ渡す関数と、それを受け取る for と break
order: 3
---

値を1つずつ作って渡す関数をジェネレータと呼びます。右の `naturals` は、4章の `State` と同じように、能力 `out` を引数で受け取ります。`out.yield(n)` を呼ぶと値 `n` を渡して止まり、次の値を求められると続きから動きます。

`for x <- ジェネレータ { 本体 }` は、渡された値ごとに本体を実行します。`naturals` は終わりのない列ですが、`break` で `for` を抜けると、`naturals` もそこで止まります。

リストを `for` で回すときは `Seq.from_list(xs)` を渡します。`<-` の左にはパターンを書けます。

`Std.Seq` には、列を変換する `Seq.map`、`Seq.filter`、`Seq.take` や、リストに集める `Seq.to_list` があります。値は1つずつ流れるので、終わりのない列にも使えます。`squares` は、必要な5個を作ったところで止まります。

> **試してみよう**
> `Seq.take(5)` の前に `|> Seq.filter(|n| n % 2 == 0)` の行を足してください。

```emela check tour
import Std.Generator.{Yield}
import Std.Seq

fn naturals(out: use Yield[Int, ()]) -> () {
  loop go(n: 1) {
    out.yield(n)
    go(n + 1)
  }
}

fn main() {
  for n <- naturals {
    if n > 3 { break }
    dbg(n)
  }

  for (name, age) <- Seq.from_list([("alice", 30), ("bob", 25)]) {
    dbg("#{name} is #{age}")
  }

  squares = naturals
    |> Seq.map(|n| n * n)
    |> Seq.take(5)
    |> Seq.to_list
  dbg(squares)
  ()
}
```

```console
$ emela run main.emel
1
2
3
"alice is 30"
"bob is 25"
[1, 4, 9, 16, 25]
```
