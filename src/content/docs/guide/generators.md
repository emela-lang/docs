---
title: ジェネレータと for
description: Yield で値を1つずつ渡す関数、for と break、Std.Seq の関数、Generator を next で進める
---

値を1つずつ作って渡す計算は、`Yield` の能力を受け取る関数として書きます。`out.yield(x)` で値を1つ渡して止まり、次の値を求められると続きから走ります。受け取る側は `for` で書きます。

```emela check
import Std.Console.{Console, SystemConsole}
import Std.Generator.{Yield}

fn countdown(out: use Yield[Int, ()], from: Int) -> () {
  if from > 0 {
    out.yield(from)
    countdown(out, from - 1)
  }
}

fn main() {
  console <- Console
  with SystemConsole {
    for n <- |out| countdown(out, 3) {
      console.print_line("#{n}")
    }
    console.print_line("liftoff")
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

渡す値の型は `Yield` の1つ目の型引数です。2つ目は `yield` の結果の型で、`for` と `Std.Seq` で使う関数では `()` にします。

## for

`for x <- e { 本体 }` は、`e` が渡す値ごとに本体を実行します。全体の型は `()` です。

- `e` は `Yield` の能力を1つ取る関数です。取るのがそれだけの関数は名前で書けます（`for x <- ticks { ... }`）。ほかにも引数を取る関数は、上の例のように無名関数で包みます。
- `<-` の左には、必ず合うパターンを書けます（`for (i, item) <- ...`）。
- List を回すときは `Seq.from_list(xs)` を渡します。
- `e` と本体が使うエフェクトと起こすエラーは、`for` を書いた関数の R と E に合流します。
- 変数を書き換えて繰り返すのではなく、値ごとに新しい変数を束縛します。集計には `List.fold`、`Seq.fold`、[loop 式](/guide/control-flow/#loop-式)を使います。

### break

`break` は、それを囲む最も内側の `for` を終わらせます。値は取りません。止まっていた側は、その `yield` のところで中断され、途中の with の release が走ります。終わりのない計算も、受け取る側が必要なだけ取って止められます。

```emela check
import Std.Console.{Console, SystemConsole}
import Std.Generator.{Yield}

fn naturals(out: use Yield[Int, ()]) -> () {
  loop go(n: 0) {
    out.yield(n)
    go(n + 1)
  }
}

fn main() {
  console <- Console
  with SystemConsole {
    for n <- naturals {
      if n * n > 10 { break }
      console.print_line("#{n}")
    }
  }
}
```

```console
$ emela run main.emel
0
1
2
3
```

`for` の外と、`for` の本体に書いた無名関数や局所の fn の中では、`break` を書けません（E3113）。

## Std.Seq

`Std.Seq` には、こうした関数（列）を変換する関数と、畳む関数があります。変換する関数は列を返すので、パイプでつなげます。リストを作らずに1つずつ流れるので、終わりのない列にも使えます。

```emela check
import Std.Generator.{Yield}
import Std.Seq

fn naturals(out: use Yield[Int, ()]) -> () {
  loop go(n: 0) {
    out.yield(n)
    go(n + 1)
  }
}

fn main() {
  even_squares = naturals
    |> Seq.map(|n| n * n)
    |> Seq.filter(|n| n % 2 == 0)
    |> Seq.take(4)
    |> Seq.to_list
  dbg(even_squares) # [0, 4, 16, 36]
  first = naturals |> Seq.find(|n| n * n > 50)
  _ = dbg(first) # Some(8)
}
```

- 列を作る `Seq.from_list(xs)`、変換する `map`、`filter`、`take`、`scan`、畳む `to_list`、`find`、`fold` があります。型は [API リファレンス](/std/api/std-seq/)を見てください。
- `take` と `find` は、必要な分を受け取ったところで元の列を閉じます。
- 渡す関数は純粋なものに限ります。エフェクトを使う変換は `for` で書きます。

## next で進める

自分の都合で1つずつ進めたいときは、with の項目 `Generator(...)` で開いて `next` を呼びます。本体の1つ目の引数が `Yield` の能力、2つ目が最初の `next` に渡した値です。2回目からの `next` に渡した値は、止まっていた `yield` の結果になります。

```emela check
import Std.Generator.{Generator, Yielded, Done}

fn main() {
  with g = Generator(|out, first: Int| {
    second = out.yield("got #{first}")
    third = out.yield("got #{second}")
    first + second + third
  }) {
    dbg(g.next(1)) # Yielded("got 1")
    dbg(g.next(2)) # Yielded("got 2")
    dbg(g.next(3)) # Done(6)
    g.next(4) match {
      Yielded(_) -> ()
      Done(sum)  -> { _ = dbg(sum) } # 6
    }
  }
}
```

- `next` は、本体が次の値を渡せば `Yielded(値)`、終われば `Done(本体の値)` を返します。終わった後は、何度呼んでも同じ `Done` です。本体が失敗すると、`next` がそのエラーで失敗します。
- 本体は最初の `next` まで走りません。
- with を抜けると、止まっている本体は `yield` のところで中断され、途中の release が走ります。
- `Yield` の能力は本体の外へ持ち出せません（E4405）。本体の中で、別の関数やタスク、ハンドラに渡すのはかまいません。
- release の中では `yield` できません（E4016）。

`yield` も `next` も suspend fn の操作ですが、ホストを待たないので Async は要りません（[中断する操作](/guide/suspend/)）。
