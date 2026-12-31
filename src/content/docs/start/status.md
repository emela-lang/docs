---
title: 実装の状況
description: emela 0.30.0 で動くもの、ターゲットごとの違い、実験的な機能、仕様にあってまだ動かないもの、既知の不具合
---

このサイトは emela 0.30.0 に合わせて書いています。仕様は emela リポジトリの [`spec/`](https://github.com/emela-lang/emela/tree/main/spec) にあり、コンパイラはそのほとんどを実装しています。ここには、0.30.0 で使えるもの、ターゲットごとの違い、実験的な機能、まだ動かないものをまとめます。各版で入ったものは emela リポジトリの [CHANGELOG](https://github.com/emela-lang/emela/blob/main/CHANGELOG.md) にあります。

## 版ごとに入ったもの

| 版 | 入ったもの | ページ |
|---|---|---|
| 0.20 | 言語の土台。データ型、パターンマッチ、モジュール、型付きのエラーとエフェクト、`suspend fn`、状態を持つハンドラ、fiber、ファイル、`Http` のクライアント、`@test` | [データ型](/guide/types/)、[エラー](/guide/errors/)、[エフェクト](/guide/effects/) |
| 0.21 | WebAssembly と C のターゲット、`emela doc`、エフェクトのラベル | [ターゲット](/reference/targets/)、[エフェクトのラベル](/guide/labels/) |
| 0.22 | 依存（`emela pome`）、`@external` のファイルを出力にコピーする | [プロジェクトと Pome](/tools/pome/) |
| 0.23 | テストのルート `test/` と `[dev-dependencies]`、言語サーバーの機能の追加 | [テスト](/guide/testing/) |
| 0.24 | `trait`、`impl`、`derive`（`Eq`、`Ord`、`Show`）、`Std.Map`、`Std.Set`。テストの補助は Pome の [brix](https://github.com/emela-lang/brix) に移った | [Trait と導出](/guide/traits/)、[コレクション](/std/collections/) |
| 0.25 | HTTP サービス（`@entry(Http.serve)`）、`@export`、ハンドラの `init` の引数、WASM ですべての構文が動く、`emela test --reporter`、`emela new` | [Http](/std/http/)、[emela コマンド](/tools/cli/) |
| 0.26 | メソッド呼び出し `x.f(a)`、`Std.Bytes` | [メソッド呼び出し](/guide/functions/#メソッド呼び出し) |
| 0.27 | 無名関数 `\|x\| e`、`uses { R }`、`escape` の `_`、`Std.Array`、`Std.Exit` | [束縛と関数](/guide/functions/)、[エラー](/guide/errors/) |
| 0.28 | `--target native`、`Std.Process`（引数、標準入出力、`main` の終了コード）、局所関数、`each`、`Std.Json` と `derive Encode, Decode`、`Semaphore` と `Queue`、能力の型 `use E`、1つのハンドラで複数のエフェクトを実装する、handler member、Bun、`emela doctor`、Windows 向けのリリース、ブラウザで動くコンパイラ（[Playground](/playground/)） | [ターゲット](/reference/targets/)、[標準ライブラリ](/std/overview/)、[emela コマンド](/tools/cli/) |
| 0.28.1 | Playground とツアーのエディタの補完、ホバー、診断（ブラウザで動く言語サーバー）。同じ `with` の `L by P` の不具合などの修正 | [Playground](/playground/)、[エフェクトのラベル](/guide/labels/) |
| 0.28.2 | 修正だけ（`State[use A]` と `State[use B]` を別のエフェクトにする、引数のある handler member の括弧を省くと E4104 にする、など） | |
| 0.29 | `Std.Fiber` を `Std.Task` に置き換えた（`Task.Group` と `Task.Background`）。`Deferred`、`Queue`、`Semaphore` を with の項目で作る。エフェクトの別名 `x <- E` と、`use E` を式に書くことの非推奨（W4401）。能力を型と R で区別し、名前を付けた with の項目はエフェクトを名前で供給しない。外部関数のホストの副作用を `External` として R に入れる。組み込みの Trait `Capability`。ハンドラの型パラメータ。`Std.Tcp`（JS）、`Duration.parse` と `Instant.parse`。`main.mjs` を JS のホストで直接起動できる。native の境界の `Bytes`。診断コードを 1000 ずつの帯に振り直した。ターゲット名 `c` を取り除いた | [並行処理](/guide/concurrency/)、[エフェクトとハンドラ](/guide/effects/)、[外部関数](/guide/external/)、[診断コード](/reference/diagnostics/) |
| 0.29.1 | match のガード `where`、`loop` 式、init の中の `Self(...)`、言語サーバーから同梱の core と std の定義へ飛ぶ | [制御構文](/guide/control-flow/)、[状態と資源](/guide/resources/) |
| 0.29.2 | with の項目を括弧で囲んで複数行に並べる、layer の引数、impl とハンドラの fn の引数にパターンを書く、enum の名前でバリアントを修飾する（`Kind.Whitespace`）、native の書記素クラスタの関数、`option-error-operators`（実験的） | [状態と資源](/guide/resources/)、[パターンマッチ](/guide/pattern-matching/) |
| 0.29.3 | 何かを開く with と layer の項目に `()` を書ける、native の `--profile` | [emela コマンド](/tools/cli/#プロファイルを取る) |
| 0.30 | 資源を開くハンドラを `dyn handler` と `provide` で書く。フィールド、`init`、`release` を持つ `handler` は非推奨（W4004）。項目の括弧が必須になった。suspend fn の実装は値を返すだけになり、`resume` がなくなった。`Task.Group` を `Tasks` に改名し、`Std.Deferred` を取り除いた。誰も答えない待ちは defect（`deadlock`）。式の `use E` を取り除いた。能力の値を束縛する `with x = E`、エフェクトも差し替えられる `X by S`（ラベルの `default` は廃止）、ハンドラの `State(...)`、ブロックの残りを本体にする `scoped with`。後置の `!` と `?`、`Result`。ジェネレータと `for`、`Std.Seq`。ホストに触れることを表す `Io` と `pure fn`。外部関数のコールバックの廃止。符号なし整数 `UInt8`、`UInt`、`UInt64`。`Std.Command`。`emela lint` と `emela compiler`。実験的な機能 `default-arguments`、`ensure`、`markup` | [状態と資源](/guide/resources/)、[エラー](/guide/errors/)、 [並行処理](/guide/concurrency/)、[中断する操作](/guide/suspend/)、[ジェネレータと for](/guide/generators/)、[ラベル](/guide/labels/)、[外部関数](/guide/external/)、[実験的な機能](/guide/experimental/) |

### 0.29 から移る

多くは `emela lint --fix` と `emela fmt` が書き換えます。

1. `emela lint --fix` を実行する。括弧の付け足し、`Self`、`where`、`x <- E`、std の改名、`pure fn` が直る
2. 残ったエラーを助言に沿って直す。[`resume` を使う実装](/guide/suspend/)、[`Std.Deferred`](/guide/concurrency/)、[ラベルの項目](/guide/labels/)、[コールバックを渡す外部関数](/guide/external/#ホストからの通知を待つ)は手で直す
3. `emela check` の警告を見て、[`init` やフィールドを持つ `handler` を `dyn handler` に書き換える](/guide/resources/#init-とフィールドを持つ-handler-から移る)。0.31 でエラーになる予定なので、急がなくてもよい
4. `emela fmt` で整形する

## ターゲット

| ターゲット | Tier | 0.30.0 での状況 | 実行に要るもの |
|---|---|---|---|
| `js` | 1 | 既定。すべての構文と std が動く | Node.js 22 以降か Bun 1.4.3 以降 |
| `wasm` | 1 | すべての構文が動く。標準入力、`Http` のクライアント、`Std.Tcp`、`Std.Command` はまだない。利用者の `@external(wasm, ...)` と `@export(wasm, ...)` はまだ書けない | Wasmtime 49 以降 |
| `native` | 2 | 境界の `Array`、HTTP サービス、`Http` のクライアント、`Std.Tcp` がまだない | C11 のコンパイラ、POSIX の C ヘッダとライブラリ |

- native は macOS（arm64）と Linux（x86_64、glibc）だけで動きます。Windows の `emela` は JS と WASM のターゲットを使えます。
- 細かな違いは [ターゲット](/reference/targets/) にあります。

## 実験的な機能

仕様の中には、まだ安定していない「実験的な機能」があります。互換性の保証の外にあり、どの版でも変わったり取り除かれたりします。Pome ごとに `Pome.toml` の `[experimental]` で有効にするか、コマンドの1回の実行だけ `--experimental-<名前>` で有効にします。

```toml
[experimental]
default-arguments = true
```

```sh
emela check --experimental-default-arguments
```

0.30.0 で使える機能です。使い方は [実験的な機能](/guide/experimental/) にあります。

| 名前 | 入った版 | 内容 |
|---|---|---|
| `default-arguments` | 0.30.0 | 引数の既定値 |
| `ensure` | 0.30.0 | 条件が成り立たないときに抜ける文 `ensure ... instead` |
| `markup` | 0.30.0 | マークアップを書ける `.emelx` のファイル |

0.29.2 の `option-error-operators` と `unsigned-int` は 0.30 で安定しました。

- 知らない名前、安定した機能、取り除いた機能の名前は警告 W2304 です（``experimental feature `capture-checking` was removed``）。
- フラグは `check`、`lint`、`build`、`run`、`test` が受け取ります。言語サーバーは `Pome.toml` だけを見るので、フラグだけで有効にした機能はエディタの診断に出ません。

## 仕様にあって、まだ動かないもの

| 機能 | 0.30.0 での動き |
|---|---|
| 相互再帰の末尾呼び出しの警告 | 出ない（[emela#265](https://github.com/emela-lang/emela/issues/265)） |
| `Std.Tcp` の native と WASM の実装 | `SystemTcp` は JS にだけある。native と WASM で操作を呼ぶと E5001 |
| 型引数を持つエフェクトを能力の値とラベルでだけ使う規則 | まだ働かない。`uses { State[Int] }` や `with State(0)` も使え、警告も出ない。後のマイナーバージョンでエラーになる（[エフェクトとハンドラ](/guide/effects/)） |
| `@deprecated` の警告 | 出ない。`State.run` と `String.join` は次のマイナーバージョンでなくなる |
| `emela pome publish` | コマンドがない（`unrecognized subcommand 'publish'`）。公開は tag を push するだけでできる |
| `FileSystem` と `Http` でのバイナリ | `Std.Bytes` はあるが、`FileSystem` と `Http` は UTF-8 のテキストだけを扱う |
| derive できる Trait | `Eq`、`Ord`、`Show`、`Encode`、`Decode`、`ObjectKey`、`Shaped` だけ。Trait の作者が導出規則を書く構文は未決 |
| ブラウザで動く JS | ターゲットではない。JS の出力はサーバーのホストを前提にする |

仕様でまだ決まっていない点は [`spec/open-questions.md`](https://github.com/emela-lang/emela/blob/main/spec/open-questions.md) にあります。

## 既知の不具合

0.30.0 で分かっている、仕様と違う動きです。

| 不具合 | 回避のしかた |
|---|---|
| 仕様は WASM の `SystemClock.sleep` と `Std.FileSystem` をまだ使えないとしているが、0.30.0 では動く | 使ってよい |
| 外部関数の宣言に `fails` を書いてもエラーにならない（[emela#263](https://github.com/emela-lang/emela/issues/263)） | 書かない |

ほかの不具合は [GitHub の issue](https://github.com/emela-lang/emela/issues) にあります。

## 版の方針

0.y.z の範囲では、minor の版で言語に壊れる変更が入ることがあります。変更は CHANGELOG に記録しています。実験的な機能は、patch の版でも変わることがあります。
