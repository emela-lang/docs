---
title: Emela とは
description: Emela がどういう言語かを例で見る
---

Emela は、関数が起こしうるエラーと使う副作用が型に出る関数型言語です。型はコンパイラが推論するので、ふだんのコードには書きません。出力先は JavaScript、WebAssembly（WASI 0.3 のコンポーネント）、このマシン向けの実行ファイル（C を経由する native）で、どのターゲットでも同じ結果を返すことを仕様で求めています。

```emela check
import Std.Console.{Console}
import Std.Platform.{Platform}

type User(id: Int, name: String)

error NotFound(id: Int)

effect Users {
  fn find(id: Int) -> User fails NotFound
}

handler SampleUsers: Users {
  fn find(id) {
    if id == 1 { User(id: 1, name: "alice") } else { fail NotFound(id:) }
  }
}

# 推論される型: fn(Int) -> String fails NotFound uses { Users }
fn greeting(id: Int) {
  users <- Users
  user = users.find(id)
  "Hello, #{user.name}!"
}

fn main() {
  with Platform(), SampleUsers {
    console <- Console
    console.print_line(greeting(1))
    console.print_line(greeting(2) escape { NotFound(_) -> "Hello, guest!" })
  }
}
```

```console
$ emela run main.emel
Hello, alice!
Hello, guest!
```

`greeting` には型を書いていませんが、`NotFound` で失敗しうること、`Users` を使うことが型に載ります。`main` はその両方を片付けてから終わらなければなりません。エラーは `escape` で値に戻し、エフェクトは `with` でハンドラを渡して消します。

## 失敗の見落としをコンパイラが拾う

戻り値の型を `-> String` と書くと「失敗しない」という意味になります。中で `greeting` を呼んで `NotFound` を受けなければ、コンパイルが通りません。

```emela check=error
type User(id: Int, name: String)

error NotFound(id: Int)

effect Users {
  fn find(id: Int) -> User fails NotFound
}

fn greeting(id: Int) {
  users <- Users
  user = users.find(id)
  "Hello, #{user.name}!"
}

fn banner(id: Int) -> String uses { Users } {
  greeting(id)
}

fn main() {}
```

```text
error[E3201]: unhandled error `NotFound`
    ╭─[ main.emel:16:3 ]
    │
 16 │   greeting(id)
    │   ──────┬─────
    │         ╰───────
────╯
   = help: handle it with `escape`, or declare it with `fails`
```

どの関数がどのエラーで失敗するかを、例外の文書や実装を読まずに型から知れます。

## 実装はハンドラで差し替える

`Users` の実装は `with` に渡すハンドラで決まります。本番ではデータベースに問い合わせるハンドラを、テストでは `SampleUsers` のような手元のハンドラを渡します。`greeting` 自身は書き換えず、モックの仕組みも要りません。

## 決めてあること

次の点は設計の土台で、後の版でも変えません。

エラーはエフェクトとは別のチャネルで扱い、`fail` と `escape` はハンドラを通りません。ゼロ除算や `assert` の失敗は defect で、型に出ず `escape` でも受けられません。try / catch はなく、失敗を Result 型で包んで返すこともしません（`Result` と後置の `?`、`!` は、[関数の中で値と失敗を行き来するため](/guide/errors/#値と失敗を行き来する--と-)のものです）。

変数は不変で、同じ名前で束縛し直すことはできても再代入はありません。繰り返しは `List.map`、`List.each` のような関数、`for`、`loop`、再帰で書き、変数を書き換えて回るループはありません。高カインド型、部分型、null、暗黙の型変換、演算子の多重定義は持たず、値の不在は `Option` で表します。

## 次に読むもの

- [Emela ツアー](/tour/) は、ブラウザでコードを動かしながら言語を一通り見る対話式のツアーです。
- [Playground](/playground/) では、インストールせずにブラウザでコードを書いて動かせます。
- 手元で動かすには [インストール](/start/installation/) から [最初のプロジェクト](/start/first-project/) に進みます。
- 何が動き、何がまだかは [実装の状況](/start/status/) にあります。

0.20 は 0.1x 系とは別の言語として作り直した版で、構文も型の体系も互換性はありません。0.1x 向けに書かれた記事やコードは、今の Emela ではそのまま動きません。0.1x のコンパイラは emela リポジトリの `legacy` ブランチに残っています。
