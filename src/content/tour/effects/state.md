---
title: State
description: 書き換える状態もエフェクトで持つ
order: 4
---

値は変わらないので、呼ぶたびに変わる状態は標準ライブラリのエフェクト `State[S]` に置きます。`S` は状態の型です。操作は3つあります。

- `get()` は今の状態を返す
- `set(value)` は状態を `value` にする
- `update(f)` は状態に関数 `f` を適用する

`next_id` は呼ぶたびに状態の番号を返し、1つ進めます。`uses { State[Int] }` と書いたとおり、状態に触ることが型に出ています。

状態の置き場所は、`with` の項目に書いた `State(初期値)` が作ります。エフェクトと同じ名前の、標準ライブラリのハンドラです。状態は `with` の本体の中にだけあり、本体の値として `st.get()` を返せば、最後の状態を外へ渡せます。2つ目の `with` は 100 から数え直しています。

`State` のように初期値を取るハンドラは、開くときに括弧を付けます。操作だけを持つハンドラ（前のページまでの `English` や `SystemConsole` など）には付けません。

> **試してみよう**
> `State(1)` の `1` を変えてみてください。`next_id` の `st.set(id + 1)` を消すとどうなるかも見てください。

```emela check tour
import Std.State.{State}

fn next_id() -> Int uses { State[Int] } {
  st <- State[Int]
  id = st.get()
  st.set(id + 1)
  id
}

fn label_all(names: List[String]) -> List[String] {
  List.map(names, |name| "#{next_id()}: #{name}")
}

fn main() {
  names = ["alice", "bob", "carol"]
  with State(1) {
    st <- State[Int]
    dbg(label_all(names))
    dbg(st.get())
  }
  with State(100) {
    dbg(label_all(["dave"]))
  }
  ()
}
```

```console
$ emela run main.emel
["1: alice", "2: bob", "3: carol"]
4
["100: dave"]
```
