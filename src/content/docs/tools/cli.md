---
title: emela コマンド
description: new、check、lint、build、run、test、fmt、doc、pome、lsp、compiler、doctor の引数と出力、実験的な機能のフラグ、環境変数、終了コード
---

`emela` は、プロジェクトの作成、検査、ビルド、実行、テスト、整形、文書の生成、依存の管理、言語サーバー、環境の診断を1つにまとめたコマンドです。規範となる規則は仕様の [付録 B コマンド](https://github.com/emela-lang/emela/blob/main/spec/tooling/commands.md) と [テストランナー](https://github.com/emela-lang/emela/blob/main/spec/tooling/test-runner.md) にあります。このページの出力は emela 0.30.0 のものです。

```console no-check
$ emela --help
Compile, run, test, and format Emela programs

Usage: emela <COMMAND>

Commands:
  new       Create a new Pome in a new directory
  check     Report diagnostics without compiling
  lint      Report diagnostics and lints: remarks on how a correct program is written
  build     Compile to the output of `--target` (`target/emela/js` for JS; an executable for native; `main.wasm` for WASM)
  run       Compile and run: on Node.js, as a native executable (`--target native`), or with wasmtime (`--target wasm`)
  test      Run the functions marked `@test`
  fmt       Format the sources in place
  doc       Generate API documentation under `target/emela/doc`
  pome      Manage dependencies: Pome.toml and Pome.lock
  lsp       Start the language server over standard input and output
  compiler  Run the stages of the compiler for a build tool, and write the result as one JSON object
  doctor    Report whether the programs each build target uses can be found and are new enough
  help      Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

| コマンド | 働き |
|---|---|
| `emela new [--lib] <NAME>` | 新しい Pome を新しいディレクトリに作る |
| `emela check [PATH]` | 診断だけを出す。コンパイルしない |
| `emela lint [PATH]` | 診断に加えて、書き方についての警告（lint）を出す |
| `emela build [PATH]` | コンパイルして出力先に書き出す |
| `emela run [PATH] [-- ARGS...]` | コンパイルして実行する |
| `emela test [PATH] [FILTER]` | `@test` の関数を実行する |
| `emela fmt [PATHS...]` | ソースを整形して書き換える |
| `emela doc [PATH]` | API の文書を生成する |
| `emela pome <COMMAND>` | 依存を管理する（`Pome.toml` と `Pome.lock`） |
| `emela lsp` | 言語サーバーとして動く |
| `emela compiler <COMMAND>` | ビルドツールのためにコンパイラの段だけを動かし、結果を JSON で返す |
| `emela doctor [PATH]` | 各ターゲットが使うプログラムがあり、版が足りているかを調べる |

`--help` の文面は英語です。各サブコマンドの `--help` は、そのコマンドが受け取る実験的な機能のフラグも並べます。このページの `--help` は、そのフラグと、`-h, --help` の行と引数の説明を省いて載せています。

## 渡すパス

`check`、`lint`、`build`、`run`、`test`、`doc`、`compiler`、`doctor` の `PATH` には、プロジェクトのディレクトリかファイルを渡します。省けば `.` です。

ディレクトリを渡すと、祖先をたどって最初に見つかった `Pome.toml` のプロジェクト全体が対象になります。渡せるのはプロジェクトのディレクトリか、`src/` か `test/` の中のディレクトリで、それより外（`scripts/` など）はエラー（E2006）です。`src/` の中のディレクトリを渡しても、型の検査はモジュールをまたぐのでプロジェクト全体を検査します。`Pome.toml` が見つからないディレクトリもエラー（E2301）です。

ファイルを渡して `Pome.toml` が見つからなければ、単独のファイルとして扱います。同じディレクトリの直下の `.emel` だけがモジュールになり、エントリから import でたどれるファイルだけを読みます。ファイル名は小文字の snake_case で、モジュール名に変換できる形でなければなりません。

プロジェクトの決まりは [プロジェクトと Pome](/tools/pome/) にあります。

```console no-check
$ emela check scripts
error[E2006]: directory `scripts` is outside the source root `src`
   = note: source files of a project (the directory with Pome.toml) go under src/, and those only the tests use under test/; pass the project directory, or a file or directory under one of them

1 error
```

## emela new

```text
Usage: emela new [OPTIONS] <NAME>

Arguments:
  <NAME>  A name (`hello`) or a source path (`github.com/alice/hello`, `github:alice/hello`)

Options:
      --lib   Create a library (`src/lib.emel`) instead of an application (`src/main.emel`)
```

- 新しいディレクトリに `Pome.toml`、`.gitignore`（`target/`）、`src/main.emel` を書きます。`--lib` なら `src/main.emel` の代わりに、`pub fn` とテストを持つ `src/lib.emel` を書きます。
- ディレクトリの名前は `NAME` の最後の区切りです。source path を渡すと、それを `[pome].name` に書きます。名前だけなら `github.com/your-name/<名前>` を仮に書き、書き換えるようにコメントを添えます。
- `[pome].emela` には、動かしたコンパイラの版を書きます。

```console no-check
$ emela new hello
created application `hello`
$ emela new --lib github.com/alice/kv
created library `kv`
```

## emela check

```text
Usage: emela check [PATH]

Arguments:
  [PATH]  Entry file or project directory [default: .]
```

- 型を検査して診断を出します。何も書き出しません。
- 診断は標準エラーに出します。形は [エディタと言語サーバー](/tools/editors/#診断の表示形式) にあります。
- `check` はターゲットを取りません。ターゲットに関わる診断（そのターゲットの `@external` がない E5001 など）は `build`、`run`、`test` で出ます。`[build].target` の誤り（E2302）は `check` でも出ます。
- `test/` と `[dev-dependencies]` も読みます。

## emela lint

```text
Usage: emela lint [OPTIONS] [PATH]

Options:
      --fix  Apply the quick fixes that are safe to apply without asking, and report what remains
```

`check` と同じ検査をして、エラーがなければ lint も報告します。lint は、正しいプログラムの書き方についての警告です。`lint` と言語サーバーだけが出します。

| コード | 報告するもの |
|---|---|
| W3003 | `pub fn` が戻り値の型、または空でない `uses` 節を省いている |
| W3102 | 末尾呼び出しに見える自分自身への呼び出しが、`escape` の対象か `with` の本体の中にある（スタックを使わない保証がない） |

- 対象はプロジェクトのファイル（`test/` を含む）です。依存と同梱のモジュールについては報告しません。
- 終了コードは、警告か lint が1つでもあれば 1、なければ 0、引数の誤りは 2 です。警告だけなら 0 で終わる `check` と違います。

```emela check
pub fn double(n: Int) { n * 2 }

fn main() {
  dbg(double(2))
  ()
}
```

```console
$ emela check main.emel
$ emela lint main.emel
warning[W3003]: public function `double` omits `-> Int`
   ╭─[ main.emel:1:8 ]
   │
 1 │ pub fn double(n: Int) { n * 2 }
   │        ───┬──
   │           ╰────
───╯

1 warning
```

### 直せるものを直す

`--fix` は、確かめずに当ててよい quick fix を、なくなるまで当ててファイルを書き換えます。残った診断を報告します。W3003 の型の挿入のほか、0.29 までの書き方の書き換えに使えます。

| コード | 書き換え |
|---|---|
| E4108 | with の項目に括弧を付ける（`Platform` → `Platform()`） |
| E4014 | init の中のハンドラの名前を `Self` にする |
| E4410 | 別名で書ける `use E` を `x <- E` にする |
| E1406 | ガードの `if` を `where` にする |
| E2115 | std の古い名前を新しい名前にする |
| W5001、E5002 | 外部関数の `uses {}` を `pure fn` にする |

- 書き換えたファイルは整形しません。続けて `emela fmt` を実行します。
- 操作の実装の `resume`、`use E` を値として使うところ、[`init` やフィールドを持つ `handler`](/guide/resources/#init-とフィールドを持つ-handler-から移る)（W4004）は自動では直りません。診断の助言を見て直します。
- 初めはエラーがなかったのに書き換えるとエラーになるときは、何も書き込みません。

## emela build

```text
Usage: emela build [OPTIONS] [PATH]

Options:
      --out-dir <OUT_DIR>  Output directory [default: <project>/target/emela/<target>]
      --target <TARGET>    The target [default: `[build].target` of Pome.toml, or js]
      --profile            Make a profiling build of the program, for a sampling profiler (`--target native` only)
```

- 出力先はプロジェクトなら `<プロジェクト>/target/emela/<ターゲット>`、単独のファイルならファイルのあるディレクトリの `target/emela/<ターゲット>` です。`--out-dir` で変えられます。前の出力は消さずに上書きします。
- `test/` と `[dev-dependencies]` は読みません。`test/` の中のファイルを渡すとエラー（E2006）です。
- ライブラリだけのプロジェクト（`src/lib.emel` だけ）では、検査だけをして何も書き出しません。
- 標準エラーが端末で、コーディングエージェントの中でないときは、キャッシュにない依存を取得している間と native の C コンパイラを動かしている間、その進み具合を1行で描き直して出します。パイプや CI では出しません（`check`、`run`、`test`、`emela pome` も同じです）。

### --target

| 値 | 書き出すもの |
|---|---|
| `js` | `main.mjs` とランタイム `emela_runtime.mjs`。`@external` が指すファイルは `emela_core/`、`emela_project/`、`emela_pomes/` に写す。`node target/emela/js/main.mjs` のように JS のホストで `main.mjs` を直接起動すると `main` を実行する |
| `wasm` | WASI 0.3 のコンポーネント `main.wasm` 1つ |
| `native` | 実行ファイル `main` とヘッダ `emela.h`。ほかに出力した C などを置く |

- 省けば `Pome.toml` の `[build].target`、それもなければ `js` です。`--target` が優先します。
- 値は `js`、`native`、`wasm` のどれかです。
- ターゲットごとに要るものと違いは [ターゲット](/reference/targets/) にあります。

```console no-check
$ emela build --target native
$ ls target/emela/native
emela.h  emela_runtime.c  emela_runtime.h  main  main.c
```

### プロファイルを取る

`build`、`run`、`test` に `--profile` を付けると、native の実行ファイルに関数の名前とデバッグ情報を残します。`run` と `test` は、続けて OS のサンプリングプロファイラ（macOS は `sample`、Linux は `perf`）の下でプログラムを動かし、時間を使った関数の一覧を標準エラーに出します。

```sh
emela run --target native --profile main.emel
```

- `--target native` だけで使えます。ほかのターゲットでは引数の誤りです。
- プログラムの出力と終了コードは、付けないときと同じです。
- 記録と、それを見るためのファイルは出力先に書きます。名前と形式は規定していません。
- プロファイラを起動できなければ E9101、起動しても失敗したか OS が計測を許さなければ E9104 です。
- `test --profile` は、テスト全体を1回の実行として計り、テストごとの経過時間も並べます。

## emela run

```text
Usage: emela run [OPTIONS] [PATH] [-- <ARGS>...]

Options:
      --out-dir <OUT_DIR>  Output directory [default: <project>/target/emela/<target>]
      --target <TARGET>    The target [default: `[build].target` of Pome.toml, or js]
```

- `build` と同じ出力先に書き出してから実行します。
- 診断はプログラムを起動する前に出します。エラーがあれば起動しません。
- 起動する前に、起動するコマンドを ``running `<コマンド>` `` の1行で標準エラーに出します。この行を POSIX のシェルに貼れば同じコマンドが動きます。このサイトの例ではこの行を省いています。
- プログラムへの引数は `--` の後に書きます（`emela run -- a b`）。`Std.Process` の `Args` で読めます。標準入力はプログラムが引き継ぎます。
- `js` は JS のホスト（既定は `node`）に `main.mjs`（HTTP サービスなら `serve.mjs`）を渡して、`native` は実行ファイル `main` を直接、`wasm` は `wasmtime run -S p3=y` で動かします。`--` の後の引数は、そのままプログラムに渡ります。
- `main` が返した値は表示しません。`main` が `ExitCode` を返したときは、その終了コードで終わります。
- エントリに `main` がなく、HTTP サービスでもなければエラー（E2009）です。HTTP サービス（`@entry(Http.serve)`）は `127.0.0.1:8080` で待ち受けます。`--addr <host>:<port>` か環境変数 `HOST` と `PORT` で変えられます。

```console no-check
$ emela run
running `node /path/to/hello/target/emela/js/main.mjs`
Hello, world!
```

## emela test

```text
Usage: emela test [OPTIONS] [PATH] [FILTER]

Options:
      --out-dir <OUT_DIR>    Output directory [default: <project>/target/emela/test, or test-native for `--target native`]
      --target <TARGET>      The target [default: `[build].target` of Pome.toml, or js]
      --reporter <REPORTER>  How results are shown [default: agent inside a coding agent, pretty at a terminal, plain otherwise]
```

- `src/` と `test/` の `@test` を付けた関数を1つずつ実行します。
- テストの名前は、エントリのモジュールのものは関数名だけ、ほかのモジュールのものはモジュール名を前に付けます（`Greeting.says_hello`）。
- `FILTER` を渡すと、名前に部分一致する（大文字小文字を区別する）テストだけを実行します。
- 出力は `target/emela/test`（native は `test-native`、WASM は `test-wasm`）に書き、通常のビルドの出力を上書きしません。
- 1つでも失敗すれば終了コード 1、なければ 0 です（テストが0個でも 0）。
- テストだけのファイルに `main` は要りません。

### --reporter

| 値 | 形 |
|---|---|
| `pretty` | 端末で人が読む形。印、色、経過時間を付ける |
| `plain` | テストごとに1行、失敗をまとめて最後に出す。同じ入力からは同じ出力になる |
| `agent` | 失敗と最後の集計の行だけ。コーディングエージェント向け |

省けば、コーディングエージェントの中では `agent`、端末では `pretty`、それ以外（CI、パイプ）では `plain` です。

```emela check
fn add(a: Int, b: Int) -> Int {
  a + b
}

@test
fn adds_small_numbers() {
  assert add(1, 2) == 3
}

@test
fn adds_negative_numbers() {
  assert add(-1, -2) == -3
}
```

```console
$ emela test main.emel --reporter plain
running 2 tests
test adds_small_numbers ... ok
test adds_negative_numbers ... ok

test result: ok. 2 passed; 0 failed; 0 filtered out
$ emela test main.emel small --reporter plain
running 1 test
test adds_small_numbers ... ok

test result: ok. 1 passed; 0 failed; 1 filtered out
```

テストの書き方は [テスト](/guide/testing/) にあります。

## emela fmt

```text
Usage: emela fmt [OPTIONS] [PATHS]...

Arguments:
  [PATHS]...  Files or directories to format [default: `src` of the project at `.`]. `-` reads standard input and writes standard output

Options:
      --check  Do not write; list the files that need formatting on standard output and exit with 1 if any
```

- 渡したファイルとディレクトリの `.emel` を整形して書き換えます。省けば `.` のプロジェクトです。設定の項目はありません。
- ディレクトリには `Pome.toml` が要ります。プロジェクトのディレクトリなら `src/` と `test/` の下全部、その中のディレクトリならその下全部が対象で、外はエラーです。
- `.` で始まるものは飛ばします。名前がモジュール名にならないファイルも整形します。
- 構文エラーのファイルは書き換えず、診断を出してほかのファイルを続けます。整形しても変わらないファイルには書き込みません。
- `--check` は書き換えず、整形が要るファイルを標準出力に1行ずつ出します。CI で使えます。
- `-` は標準入力を整形して標準出力に書きます。エディタから呼ぶときに使います。
- 終了コードは、診断にエラーがあるか、`--check` で整形が要るファイルがあれば 1、引数の誤りは 2 です。

```emela check
fn main() {
  dbg(1 + 2)
}
```

```console
$ printf 'fn  main( ) {\n dbg( 1+2 )\n}\n' | emela fmt -
fn main() {
  dbg(1 + 2)
}
```

## emela doc

```text
Usage: emela doc [OPTIONS] [PATH]

Options:
      --std                Document the bundled core and std instead of the project
      --format <FORMAT>    Output format [default: html] [possible values: html, md]
      --out-dir <OUT_DIR>  Output directory [default: <project>/target/emela/doc]
```

- `pub` の宣言と、その `##` の文書コメントから API の文書を作ります。依存と `test/` のモジュールは出しません。
- `--format html`（既定）はモジュールの一覧のサイドバー、色付けしたシグネチャ、型の間のリンクを持つページを書きます。`--format md` は `index.md` とモジュールごとの Markdown を書きます。
- `--std` は、プロジェクトの代わりに同梱の core と std の文書を作ります。

```console no-check
$ emela doc --std --format md --out-dir std-docs
std-docs/index.md
$ ls std-docs
Bool.md  Float.md  index.md  Int.md  Int64.md  List.md  Option.md  Prelude.md  Std.Array.md  Std.Bytes.md  ...
```

## emela pome

```text
Usage: emela pome <COMMAND>

Commands:
  add      Add a dependency: `<source path>[@<version>]`, or `github:owner/repo`. Without a version, the latest one
  remove   Remove a dependency (from `[dependencies]` or `[dev-dependencies]`)
  install  Make Pome.lock match Pome.toml and get the dependencies
  update   Raise requirements to the latest version (all of them when none is given)
  list     Print the resolved dependency tree
  verify   Check the cached dependencies against the hashes in Pome.lock
```

- `add` は `--dev`（`[dev-dependencies]` に足す）と `--allow-external`（`[external]` の `allow` にも足す）を取ります。
- 出力と規則は [プロジェクトと Pome](/tools/pome/#emela-pome) にあります。

## emela lsp

```text
Usage: emela lsp
```

引数を取らず、標準入出力で言語サーバーとして動きます。`exit` の通知を受けると 0 で終わります。機能とエディタの設定は [エディタと言語サーバー](/tools/editors/) にあります。

## emela compiler

```text
Usage: emela compiler <COMMAND>

Commands:
  check  Report diagnostics without compiling
  emit   Write the output of the compiler: JS modules, C sources or a WASM component
```

ビルドツールやバンドラのプラグインが使うコマンドです。C コンパイラ、JS のホスト、wasmtime を起動せず、結果を1つの JSON として標準出力に書きます。

- `check` は `emela check` と同じ検査をします。`emit` は `emela build` と同じファイルを書いて止まります。`--tests` を付けると `emela test` が使うプログラムを書きます。
- 答えには、診断（`diagnostics` と、`emela check` と同じ文面の `rendered`）、答えが依存するファイルとディレクトリ（`inputs`）、書いたファイル（`output`）が入ります。`inputs` が変わらなければ、答えも出力も変わりません。
- `api` は答えの形の版です。キーを取り除くか意味を変えると上がります。
- 終了コードは `ok` が true なら 0、そうでなければ 1 です。
- キーの一覧は仕様の [付録 B](https://github.com/emela-lang/emela/blob/main/spec/tooling/commands.md) にあります。

```console no-check
$ emela compiler check main.emel | jq '{api, ok, diagnostics}'
{
  "api": 1,
  "ok": true,
  "diagnostics": []
}
```

## emela doctor

```text
Usage: emela doctor [OPTIONS] [PATH]

Options:
      --target <TARGET>  Require this target instead of the build target of the project
      --format <FORMAT>  Output format [default: text] [possible values: text, json]
```

- ターゲットごとに、使う外部のプログラム（JS のホスト、C コンパイラ、wasmtime）が見つかって動き、版が足りているかを調べます。native では、C コンパイラで小さな C のプログラムをコンパイルしてリンクしてみます。
- Pome の取得の経路（`EMELA_POMEPROXY`、`EMELA_POMESUMDB`、`EMELA_POMEPRIVATE` の前置きの数）と、git が動くかも出します。前置きそのものと URL の認証情報は出さないので、出力をそのまま公開の報告に貼れます。
- 何も入れず、環境変数も変えず、ネットワークにも出ません。
- プロジェクトの中ではそのビルド対象を必須とします。`--target` で必須のターゲットを選べます。必須のターゲットのプログラムが全部通れば 0、そうでなければ 1 で終わります。
- `--format json` は1つの JSON を出します。

```console no-check
$ emela doctor --target wasm
emela 0.30.0+<commit>

js
  ok       node 22.23.4 (/usr/local/bin/node)
native
  ok       cc gcc (GCC) 16.2.0 (/usr/bin/cc)
wasm (required)
  missing  target `wasm` needs wasmtime 49 or later, but `wasmtime` is not on PATH
           install Wasmtime 49 or later and add it to PATH, or set EMELA_WASMTIME to the wasmtime executable

pome
  proxy    https://pomes.emela.dev, direct
  sumdb    https://sum.emela.dev
  private  0 prefixes
  ok       git 2.56.0 (/usr/bin/git)
```

## 実験的な機能のフラグ

`check`、`lint`、`build`、`run`、`test`、`compiler` は、実験的な機能ごとに `--experimental-<名前>` を受け取ります。その1回の実行だけ、ビルドする Pome（単独のファイルなら読むファイル）で機能を有効にします。`Pome.toml` の `[experimental]` に足す形で働き、依存には効かず、`Pome.toml` で有効にした機能を無効にもできません。

- 0.30.0 で使える機能は `default-arguments`、`ensure`、`markup` です（[実験的な機能](/guide/experimental/)）。
- `--experimental-` で始まり、知らない機能、安定した機能、取り除いた機能を指すフラグはエラーにせず、警告（W2304）にします。
- 言語サーバーはフラグを持たず、`Pome.toml` だけを見ます。

```console no-check
$ emela check --experimental-foo
warning[W2304]: unknown experimental feature `foo`

1 warning
$ emela check --experimental-capture-checking
warning[W2304]: experimental feature `capture-checking` was removed

1 warning
```

## 環境変数

| 変数 | 働き |
|---|---|
| `EMELA_JS_HOST` | `run` と `test` が使う JS のホスト。なければ `node`（Node.js と Bun） |
| `EMELA_CC` | native が使う C コンパイラ。なければ PATH の `cc`。値全体で1つのプログラムを指す |
| `EMELA_CC_ARGS` | C コンパイラに足すフラグ。空白で区切り、コマンドラインの最後に付ける |
| `EMELA_WASMTIME` | WASM が使う wasmtime。なければ PATH の `wasmtime` |
| `EMELA_POMEPROXY`、`EMELA_POMESUMDB`、`EMELA_POMEPRIVATE`、`EMELA_POME_CACHE` | 依存の取得の経路、sumdb、非公開の Pome、キャッシュの場所（[プロジェクトと Pome](/tools/pome/#proxy-と-sumdb)） |
| `EMELA_LIB_DIR` | 同梱の core と std のソースを、コンパイラに入っているものの代わりに読むディレクトリ。core と std を開発するためのもので、振る舞いは予告なく変わる |
| `NO_COLOR` | 空でない値を入れると、診断に色を付けない。色は、標準エラーが端末で `NO_COLOR` が空か未設定のときだけ付く |

- `js` では、起動する前にホストの版を読み、Node.js 22 か Bun 1.4.3 より古ければ起動せずにエラー（E9101）にします。版を読めなければ起動します。
- `wasm` では、wasmtime の major が 49 より古ければエラー（E9101）です。

```console no-check
$ EMELA_JS_HOST=bun emela run main.emel
running `bun /path/to/target/emela/js/main.mjs`
1
$ EMELA_JS_HOST=/nonexistent/node emela run main.emel
running `/nonexistent/node /path/to/target/emela/js/main.mjs`
error[E9101]: `/nonexistent/node` not found
   = note: install Node.js 22 or later or Bun 1.4.3 or later and add it to PATH, or set EMELA_JS_HOST to the JS host

1 error
```

## 終了コード

`check`、`build`、`run`、`test` の終了コードです。`lint` は警告だけでも 1 で終わります。

| コード | 意味 |
|---|---|
| 0 | 成功。診断が警告だけのときも 0 |
| `ExitCode` の値 | `run` で、`main` が `ExitCode` を返した |
| 1 | 診断にエラーがある。`run` では、`main` まで届いたエラー。`test` では、失敗したテストがある |
| 101 | `run` で、プログラムが defect で止まった |
| 141 | `run` で、閉じた標準出力に書いた |
| 128 + シグナル番号 | シグナルで止まった（SIGTERM なら 143） |
| 2 | コマンドの引数の誤り |

```emela check
import Std.Process.{Args, Process, Stderr}

fn main() {
  args <- Args
  stderr <- Stderr
  with Process() {
    args.get(0) match {
      None -> {
        stderr.print_line("usage: greet <name>")
        Process.exit_code(2)
      }
      Some(name) -> {
        dbg("hello, #{name}")
        Process.exit_code(0)
      }
    }
  }
}
```

```console
$ emela run main.emel; echo $?
usage: greet <name>
2
$ emela run main.emel -- emela; echo $?
"hello, emela"
0
```

エラーと defect の違いは [エラー](/guide/errors/) にあります。誰も答えない待ちも defect（101）です（[枯渇](/guide/concurrency/#枯渇)）。0.29 までの `interrupted`（130）はなくなりました。
