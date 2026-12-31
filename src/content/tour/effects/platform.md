---
title: Console と Platform
description: 出力も時計もエフェクト、Platform はホストのハンドラの束、dyn handler
order: 3
---

1章から使ってきた `Console` も、標準ライブラリの普通のエフェクトです。宣言はこうなっています。

```emela
pub effect Console {
  fn print_line(text: String) -> ()
  fn print_error_line(text: String) -> ()
}
```

本当に画面に書くのはハンドラ `SystemConsole` です。時計の `Clock` には `SystemClock`、乱数の `Random` には `SystemRandom` があります。`Platform` は、こうしたホストのハンドラをまとめて名前を付けたものです。`with Platform()` と書くと、全部をまとめて渡せます。束（layer）を開くときは括弧を付けます。

`Console` のハンドラも自分で書けます。右の `Loud` は、受け取った行を大文字にして、外側の `Console` に書きます。

ほかのエフェクトを使うハンドラは `dyn handler` で書きます。`dyn handler 名前() -> エフェクト { 本体 }` の本体は `with` に入るときに走り、最後の `provide { ... }` で操作を渡します。`with console = Console` は、そのとき外側にあるハンドラ（ここでは `Platform` の `SystemConsole`）に `console` という名前を付け、操作の中で使えるようにします。

`dyn handler` は引数も取れます。開くときは、引数がなくても `Loud()` と括弧を付けます。

`announce` は1文字も変えずに、`with` の中だけ出力が変わります。

> **試してみよう**
> `with Loud() {` を `with Loud(), Platform() {` に変えてみてください。同じ `with` に同じエフェクトのハンドラを並べると、後ろのものが使われます。

```emela check tour
import Std.Console.{Console}
import Std.Platform.{Platform}

dyn handler Loud() -> Console {
  with console = Console {
    provide {
      fn print_line(text) { console.print_line(String.to_ascii_uppercase(text)) }
      fn print_error_line(text) { console.print_error_line(text) }
    }
  }
}

fn announce(event: String) {
  console <- Console
  console.print_line("#{event} starts now")
}

fn main() {
  with Platform() {
    announce("lunch")
    with Loud() {
      announce("fire drill")
    }
  }
}
```

```console
$ emela run main.emel
lunch starts now
FIRE DRILL STARTS NOW
```
