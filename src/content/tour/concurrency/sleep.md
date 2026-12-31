---
title: 待つ操作
description: suspend fn の操作、Clock.sleep、待たないハンドラ
order: 1
---

時計のエフェクト `Clock` の `sleep(ms)` は、`ms` ミリ秒待ってから戻ります。右の `countdown` は 0.5 秒ごとに数を出します。

`Clock` の宣言では、`sleep` に `suspend` が付いています。

```emela
pub effect Clock {
  suspend fn sleep(ms: Int) -> ()
  fn now() -> Instant
}
```

`suspend fn` の操作は、結果が出るまで呼び出し元を待たせることがあります。その間、ほかのタスクが動けます（次のページ）。呼ぶ側の書き方は普通の呼び出しと同じで、印は付きません。

ハンドラでの実装は、普通の操作と同じく `fn` と書き、本体の値が操作の結果になります。本体の中で、ほかの待つ操作を呼んでもかまいません。

`NoWait` は、待たずにすぐ戻る `Clock` のハンドラです。`with NoWait()` の中では、同じ `countdown` がすぐに終わります。テストで時間を待ちたくないときは、こうしたハンドラに差し替えます。

> **試してみよう**
> `NoWait` の `sleep` の本体を `clock.sleep(100)` に変えて、本当に待つハンドラにしてみてください。

```emela check tour
import Std.Clock.{Clock}
import Std.Console.{Console}
import Std.Platform.{Platform}

fn countdown(n: Int) {
  clock <- Clock
  console <- Console
  List.each(List.range(0, n), |i| {
    clock.sleep(500)
    console.print_line("#{n - i}")
  })
  console.print_line("liftoff")
}

dyn handler NoWait() -> Clock {
  with clock = Clock, console = Console {
    provide {
      fn sleep(ms) { console.print_line("(skip #{ms}ms)") }
      fn now() { clock.now() }
    }
  }
}

fn main() {
  with Platform() {
    countdown(3)
    with NoWait() {
      countdown(2)
    }
  }
}
```

```console
$ emela run main.emel
3
2
1
liftoff
(skip 500ms)
2
(skip 500ms)
1
liftoff
```
