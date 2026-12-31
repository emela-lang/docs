---
title: State
description: 書き換える状態もエフェクトで持ち、使う関数に能力を渡す
order: 4
---

値は変わらないので、呼ぶたびに変わる状態は標準ライブラリのエフェクト `State[S]` に置きます。`S` は状態の型です。操作は3つあります。

- `get()` は今の状態を返す
- `set(value)` は状態を `value` にする
- `update(f)` は状態に関数 `f` を適用する

状態は `with ids = State(1) { 本体 }` で作ります。`State(1)` は、初期値が 1 の状態を用意するハンドラです。このように値を受け取って何かを用意するハンドラには括弧を付け、操作だけを持つ `English` のようなハンドラには付けません。

`with` の項目に `ids = ` と名前を付けると、`ids` はその状態を使うための値になります。これを能力と呼びます。関数には引数で渡し、型は `use State[Int]` と書きます。`next_id` は呼ぶたびに今の番号を返し、1つ進めます。

能力はどの状態を指すかが決まっているので、同じ型の状態を2つ並べても混ざりません。右の `users` と `orders` は別々に数えています。状態は `with` の本体の中にだけあり、能力をその外へ持ち出すとコンパイルエラーになります。

> **試してみよう**
> `State(100)` の `100` を変えてみてください。`next_id` の `ids.set(id + 1)` を消すとどうなるかも見てください。

```emela check tour
import Std.State.{State}

fn next_id(ids: use State[Int]) -> Int {
  id = ids.get()
  ids.set(id + 1)
  id
}

fn label_all(names: List[String], ids: use State[Int]) -> List[String] {
  List.map(names, |name| "#{next_id(ids)}: #{name}")
}

fn main() {
  with users = State(1), orders = State(100) {
    dbg(label_all(["alice", "bob", "carol"], users))
    dbg(label_all(["book"], orders))
    dbg(users.get())
    dbg(orders.get())
  }
  ()
}
```

```console
$ emela run main.emel
["1: alice", "2: bob", "3: carol"]
["100: book"]
4
101
```
