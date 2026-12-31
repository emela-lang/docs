---
title: 外部関数
description: "@external による JS と C の関数の宣言、呼べる場所、ホストの型、境界を越えられる型、例外と失敗、非同期のホスト関数"
---

`@external` は、ホスト（JS や C）の関数を Emela から呼ぶための逃げ道です。本体のない `fn` に付けて宣言します。副作用のある外部関数を呼ぶと、ホストのエフェクト `Io` と、宣言したモジュールのエフェクト `External` が R に載ります。`External` を外せるのはそのモジュールのハンドラだけです。そのため、外部関数を使っても、すべての副作用は名前の付いたエフェクトを通ります。

```emela check
import Std.Console.{Console}

@external(js, "Math.hypot")
@external(c, "hypot")
pure fn hypot(x: Float, y: Float) -> Float

@external(js, "console.log")
@external(c, "puts")
fn host_print(text: String) -> ()

handler HostConsole: Console {
  fn print_line(text) { host_print(text) }
  fn print_error_line(text) { host_print(text) }
}

fn main() {
  console <- Console
  d = hypot(3.0, 4.0) # pure fn なので、どこからでも呼べる
  with HostConsole {
    console.print_line("distance: #{d}")
  }
}
```

```console
$ emela run main.emel
distance: 5.0
$ emela run --target native main.emel
distance: 5.0
```

ふだんのプログラムで `@external` を書くことはほとんどありません。ホストへ出る道は同梱の std の Console、Clock、FileSystem、Http などのエフェクト（[Platform](/std/platform/)）が受け持ちます。`@external` は、std にまだない機能をプロジェクトの中で使うときのものです。

## 宣言

```emela
@external(js, "console.log")
fn console_log(msg: String) -> ()

@external(js, "Math.sin")
@external(wasm, "env", "sin")
@external(c, "sin")
pure fn sin(x: Float) -> Float

@external(js, "./http_ffi.mjs", "fetchText")
@external(wasm, "wasi:http/client", "fetch")
suspend fn fetch_text(url: String) -> String
```

コンパイラはホストの関数の中身を見られないので、引数と戻り値の型は必ず書きます。副作用がなく、結果が引数だけで決まる関数は `pure fn` と書きます。注釈はリンクする相手の言語（`js`、`wasm`、`c`）ごとに1つ書き、1つの fn に並べられます。ビルドのターゲット `native` は `c` の注釈を使います。

`(js, "名前")` はグローバルから辿れる JS の関数（`console.log`、`Math.sin`）を指し、`(c, "名前")` はリンクのときに解決する C の関数（libc や OS のライブラリのもの）を指します。

`(ターゲット, "ファイル", "名前")` の形は自分で書いたホスト側のファイルを指します。ファイルは宣言を含むソースのディレクトリからの相対パスで、`./` か `../` で始めます。JS では `.mjs` のファイルから export した関数を指します。出力は、そのファイルを含む Pome のソースのルートの下にある `.emel` 以外のファイルを出力先へ写し、相対パスで読むので、出力のディレクトリごと別の場所へ移しても動きます。`.mjs` から同じ Pome のほかのファイルを相対パスで読んでもかまいません。C では `.c` のファイルの関数を指し、コンパイラはそのファイルを出力と一緒に `cc` でコンパイルしてリンクします。

同梱の std も同じ形で書かれています。`Std.Clock` のソース（`clock.emel`）は隣の `clock.mjs` と `clock.c` を指しています。

```emela
@external(js, "./clock.mjs", "sleep")
@external(c, "./clock.c", "emela_clock_sleep")
suspend fn sleep_milliseconds(ms: Int) -> ()
```

:::note
ビルドのターゲットは `js`、`native`、`wasm` で、使う注釈はそれぞれ `js`、`c`、`wasm` です。注釈の言語の `c` とターゲット名は別物です。0.28 まで `native` の古い名前だったターゲット名の `c` は、0.29 で取り除きました（[ターゲット](/reference/targets/)）。
:::

## 呼べる場所

| 宣言 | 意味 | 呼び出しが R に足すもの |
|---|---|---|
| `pure fn` | ホストの副作用を持たない | 何も足さない |
| `fn` で `uses` を省略 | ホストの副作用を持つ | `Io` と、宣言したモジュールの `External` |
| `uses { ProcessHost }` か `uses { PageHost }` | ホストの副作用を持ち、そのホストでだけ動く | `Io` と `External` と、そのホスト種別 |
| `suspend fn` | 完了を待つ必要がある | Async と `Io` と `External`、uses 節のホスト種別 |

モジュールはどれもエフェクト `External` を1つ持ちます。外部関数のホストの副作用を表すエフェクトで、操作はありません。`pure fn` でない外部関数を呼ぶか関数の値として参照すると、宣言したモジュールの `External` が R に載ります。宣言に `External` は書きません。

R から `External` を外すのは、そのモジュールで宣言したハンドラの中（`dyn handler` の本体、操作、release）だけです。with も `main` も外しません。そのため、外部関数を呼ぶ普通の関数を書いてもかまいませんが、その関数の R にも `External` が残り、最後はそのモジュールのハンドラの中から呼ぶことになります。

```emela check
import Std.Console.{Console}

@external(js, "console.log")
@external(c, "puts")
fn host_print(text: String) -> ()

fn tagged(tag: String, text: String) { host_print("[#{tag}] #{text}") }

handler TaggedConsole: Console {
  fn print_line(text) { tagged("out", text) }
  fn print_error_line(text) { tagged("err", text) }
}

fn main() {
  console <- Console
  with TaggedConsole {
    console.print_line("hello")
    console.print_error_line("oops")
  }
}
```

```console
$ emela run main.emel
[out] hello
[err] oops
```

`tagged` の R は `{ External, Io }` で、`TaggedConsole` の操作の本体が `External` を外します。`Io` は with を通っても残り、`main` に与えられます（[エフェクトとハンドラ](/guide/effects/#ホストが与えるもの)）。ハンドラの外で外部関数を呼ぶと、`External` が残ってエラー（E4301）になります。

```emela check=error
@external(js, "console.log")
fn console_log(msg: String) -> ()

fn main() {
  console_log("hi")
}
```

```text
error[E4301]: effect `Main.External` is not provided in `main`
   = help: `External` of `Main` is removed only in the handlers of `Main`; call it in a handler of `Main`, or declare in `Main` an effect and a handler that call it
```

- モジュールの中で `External` と書けば、そのモジュールの External を指します。ほかのモジュールの External は `M.External` と書きます。モジュールが違えば、別のエフェクトです。
- `External` のハンドラは書けず（E4003）、`use External` も書けず（E4402）、with や layer にも並べられません。
- `External` は Immediate です。
- 外部関数を参照する関数の値は、型の uses に `External` を持ちます。型の許す場所ならどこへでも持ち回れますが、呼べるのはそのモジュールのハンドラの中だけです。

`pure fn` の宣言が正しいかどうかを、コンパイラは検証できません。宣言した人が責任を持ちます。`pure` を書けるのは、`suspend` でない外部関数だけです（E5005）。

:::caution[外部関数の `uses {}`]
0.29 までは、純粋な外部関数を `fn sin(x: Float) -> Float uses {}` と書きました。0.30 では警告（W5001）になり、次のマイナーバージョンでエラー（E5002）になります。`emela fmt` と `emela lint --fix` が `pure fn` に書き換えます。
:::

uses 節に書けるのはホスト種別の ProcessHost と PageHost だけです（ほかは E5002）。`uses { ProcessHost }` は、ホストが OS のプロセスでなければ動かないことを表します。この外部関数を呼ぶハンドラは ProcessHost を要求します。ProcessHost は with で消えずに R に残るので、そのハンドラを使う関数は ProcessHost が与えられる `main` やテスト関数から呼ぶことになります。同梱の SystemArgs や SystemFileSystem がこの形です。

suspend fn の外部関数は JS では Promise を返す関数に対応します。呼び出したタスクは完了まで中断します。

## JS のファイルを指す例

プロジェクトの `src/` に `.mjs` を置き、エフェクトのハンドラから呼びます。

```text
host-demo/
├── Pome.toml
└── src/
    ├── host.mjs
    └── main.emel
```

```toml
# Pome.toml
[pome]
name = "github.com/acme/host-demo"
version = "0.1.0"
emela = "0.30.0"
```

```js
// src/host.mjs
// Emela の Int は JS の number、String は string で渡ってくる
export function platform() {
  return process.platform;
}

// 失敗は例外にせず、値（-1）で返す
export function parsePort(text) {
  const n = Number.parseInt(text, 10);
  return Number.isInteger(n) && n >= 0 && n <= 65535 ? n : -1;
}

// suspend fn の外部関数は Promise を返す。最後の引数に AbortSignal が来る
export function wait(ms, signal) {
  return new Promise((resolve) => {
    const timer = setTimeout(resolve, ms);
    signal?.addEventListener("abort", () => clearTimeout(timer), { once: true });
  });
}
```

```emela
# src/main.emel
import Std.Console.{Console, SystemConsole}

error BadPort(text: String)

effect Host {
  fn platform() -> String
  fn port(text: String) -> Int fails BadPort
  suspend fn pause(ms: Int) -> ()
}

@external(js, "./host.mjs", "platform")
fn host_platform() -> String

@external(js, "./host.mjs", "parsePort")
pure fn parse_port(text: String) -> Int

@external(js, "./host.mjs", "wait")
suspend fn wait(ms: Int) -> ()

handler NodeHost: Host {
  fn platform() { host_platform() }
  fn port(text) {
    n = parse_port(text)
    if n < 0 { fail BadPort(text:) } else { n }
  }
  fn pause(ms) { wait(ms) }
}

fn main() {
  with SystemConsole, NodeHost {
    host <- Host
    console <- Console
    console.print_line("platform: #{host.platform()}")
    host.pause(100)
    console.print_line("port: #{host.port("8080")}")
    p = host.port("http") escape { BadPort(text:) -> 80 }
    console.print_line("port: #{p}")
  }
}
```

```console
$ emela run .
platform: darwin
port: 8080
port: 80
```

`main` から見えるのは Host のエフェクトだけです。テストでは Host のハンドラを差し替えれば、`.mjs` なしで動きます（[エフェクトとハンドラ](/guide/effects/)）。

### AbortSignal

JS では、suspend fn の外部関数の最後の引数に、ランタイムが `AbortSignal` を足して渡します。待っているタスクが中断されると abort します。通信やタイマーを止めるためのもので、使わない関数は無視してかまいません。

上の `host.mjs` の `wait` を `Task.timeout`（`import Std.Task.{Task}`）の中で待たせると、違いが分かります。

```emela
host <- Host
console <- Console
r = Task.timeout(50, || host.pause(10000))
console.print_line("#{r}") # None
```

`signal` で `clearTimeout` する `wait` なら、プログラムは 50 ミリ秒ほどで終わります。`signal` を無視する `wait` だと、`None` を出した後もタイマーが残り、プロセスが終わるまで 10 秒かかります。

同梱のハンドラ（SystemClock の sleep を含む）はこの形で書かれています。

## ホストの型

フィールドを持たない `@external type` はホスト側のオブジェクトを表す不透明な型です。

```emela check
@external
type JsValue

@external(js, "JSON.parse")
pure fn parse(text: String) -> JsValue

@external(js, "JSON.stringify")
pure fn stringify(value: JsValue) -> String

fn main() {
  v = parse("{ \"name\": \"alice\",  \"tags\": [1, 2] }")
  _ = dbg(stringify(v)) # "{\"name\":\"alice\",\"tags\":[1,2]}"
}
```

Emela からは持ち回ることしかできず、中身を見るにはそれを受け取る外部関数を書きます。C では `@external type` の値はホストのポインタ（`void *`）で、Emela は解放も検査もしません。解放はハンドラの release から、解放する外部関数を呼んでします（下の C の例）。

## 境界を越えられる型

外部関数の引数と戻り値に使えるのは、次の型だけです。

- Int、Int64、UInt8、UInt、UInt64、Float、Bool、String、Bytes（`Std.Bytes`）、`()`
- `Array[A]`（`Std.Array`）。A は境界を越えられる型（`Array[Array[Int]]` や `Array[Bytes]` も渡せます）
- `@external type` で宣言した型

List、Option、タプル、自分で定義した型、能力の値、関数は渡せず、宣言がエラー（E5006）になります。型引数のある外部関数では、呼ぶ場所で決まった型を検査します。ハンドラの中で変換します。並びを渡したいときは Array に変えて渡します。Bytes と Array は境界を越えるときに写されるので、ホスト側で後から書き換えても Emela の値は変わりません。同梱の SystemEnv は `Option[String]` を返したいので、ホストからは「あるか」（Bool）と「値」（String）を別々の外部関数で受け取り、ハンドラの中で `Some` / `None` に組み立てています。

`()` を返す外部関数は、ホストの戻り値を捨てて `()` を返します。上の `host_print` を `console.log` や `puts` に向けられるのはこのためです。

native のターゲットは、まだ Array を境界で受け渡せません。エントリからたどれる外部関数が受け取るか返すと、コンパイルエラー（E5204）です。

### ホストからの通知を待つ

Emela の関数をホストへ渡すこと（コールバック）はできません。ホストで起きたことは、`@external suspend fn` で起きるまで待って受け取り、続きを Emela の側に書きます。

```emela check
import Std.Console.{Console, SystemConsole}

effect Timer {
  suspend fn wait(ms: Int) -> ()
}

@external(js, "./timer.mjs", "wait")
suspend fn host_wait(ms: Int) -> ()

handler JsTimer: Timer {
  fn wait(ms) { host_wait(ms) }
}

fn main() {
  timer <- Timer
  console <- Console
  with SystemConsole, JsTimer {
    timer.wait(10)
    console.print_line("fired")
  }
}
```

- 何度も起きること（受信したメッセージなど）は、ホスト側のコードで列に貯め、`suspend fn` の呼び出し1回ごとに1つ返します。待っていない間に起きたことは、貯めなければ失われます。
- 別の処理と並行に待つときは、待つ側をタスクにします（[並行処理](/guide/concurrency/)）。
- ホストの関数を使いたいときは、`@external type` の値として持ち、それを呼ぶ外部関数を書きます。
- イベントの処理中にホストがその場で必要とする答え（`preventDefault` など）は、ホスト側に書きます。

:::caution[0.29 までのコールバック]
0.29 までは、外部関数の引数に関数型を書いてコールバックを渡せました。0.30 からは境界を越えられない型のエラー（E5006）になります。`@borrowed` もなくなりました。
:::

### C の型

`native` のターゲットでは、Emela の型を次の C の型に写します。C の関数のプロトタイプはこの表で決まり、コンパイラは C のヘッダを読みません。宣言とホストの関数の型が合わないときの振る舞いは決めていません。

| Emela の型 | C の引数 | C の戻り値 |
|---|---|---|
| Int | `int32_t` | `int32_t` |
| Int64 | `int64_t` | `int64_t` |
| UInt8 | `uint8_t` | `uint8_t` |
| UInt | `uint32_t` | `uint32_t` |
| UInt64 | `uint64_t` | `uint64_t` |
| Float | `double` | `double` |
| Bool | `bool`（C99 の `_Bool`） | `bool` |
| String | `const char *`（NUL 終端の UTF-8） | `char *`（NUL 終端。`malloc` で確保したもの） |
| Bytes | `const uint8_t *data, size_t len`（2つの引数） | `em_bytes`（`emela.h` の構造体。`data` は `malloc` で確保するか、`len` が 0 なら NULL） |
| `()` | 引数にしない | `void` |
| `@external type` | `void *` | `void *` |

C に渡す String と Bytes は呼び出しの間だけ有効です（suspend fn では完了を知らせるまで）。後から使うなら C の側で写します。C から受け取った String と `em_bytes` の `data` は、ランタイムが Emela の値に写した後すぐに `free` します。`size_t` や `int` のような表にない型は、C の側に小さな関数を書いて表の型に直します。

## C のファイルを指す例

`.c` のファイルを `src/` に置き、`@external type` でホストのオブジェクトを持ち回ります。`dyn handler` の本体で作り、release で解放します。

```text
counter/
├── Pome.toml
└── src/
    ├── counter.c
    └── main.emel
```

```toml
# Pome.toml
[pome]
name = "github.com/acme/counter"
version = "0.1.0"
emela = "0.30.0"

[build]
target = "native"
```

```c
// src/counter.c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

#include "emela.h"

typedef struct { int32_t value; } counter;

void *counter_open(int32_t start) {
  counter *c = malloc(sizeof(counter));
  c->value = start;
  return c;
}

int32_t counter_bump(void *handle) {
  counter *c = handle;
  return ++c->value;
}

// 戻り値の String は malloc で確保して返す。ランタイムが写してから free する
char *counter_label(void *handle, const char *prefix) {
  counter *c = handle;
  char *out = malloc(64);
  snprintf(out, 64, "%s%d", prefix, (int)c->value);
  return out;
}

void counter_close(void *handle) { free(handle); }

static void on_timer(em_task *task, void *ctx) {
  (void)ctx;
  em_complete_unit(task);
}

// suspend fn の外部関数。引数の後ろに em_task * を受け取り、void を返す
void counter_pause(int32_t ms, em_task *task) {
  em_after(ms, task, on_timer, NULL);
  em_on_cancel(task, on_timer, NULL);
}
```

```emela
# src/main.emel
import Std.Console.{Console, SystemConsole}

effect Counter {
  fn bump() -> Int
  fn label(prefix: String) -> String
  suspend fn pause(ms: Int) -> ()
}

@external
type Handle

@external(c, "./counter.c", "counter_open")
fn counter_open(start: Int) -> Handle

@external(c, "./counter.c", "counter_bump")
fn counter_bump(h: Handle) -> Int

@external(c, "./counter.c", "counter_label")
fn counter_label(h: Handle, prefix: String) -> String

@external(c, "./counter.c", "counter_close")
fn counter_close(h: Handle) -> ()

@external(c, "./counter.c", "counter_pause")
suspend fn counter_pause(ms: Int) -> ()

dyn handler NativeCounter(start: Int) -> Counter {
  handle = counter_open(start)
  provide {
    fn bump() { counter_bump(handle) }
    fn label(prefix) { counter_label(handle, prefix) }
    fn pause(ms) { counter_pause(ms) }

    release { counter_close(handle) }
  }
}

fn main() {
  console <- Console
  with SystemConsole, NativeCounter(start: 10) {
    counter <- Counter
    counter.bump()
    counter.pause(20)
    counter.bump()
    console.print_line(counter.label("count = "))
  }
}
```

```console
$ emela run .
count = 12
```

`[build] target = "native"` を書いたので、`emela run .` は C に出力して `cc` でビルドし、実行します。`emela.h` はランタイムが出力先に書き出すヘッダで、`.c` からはそのまま include できます。

### C の非同期のホスト関数

C には Promise にあたるものがないので、`native` のターゲットの suspend fn の外部関数は、完了を後からランタイムに知らせる形で書きます。上の `counter_pause` がこの形です。

C の関数は型の表の引数の後ろに完了を待っているタスクを表す `em_task *task` を受け取り、`void` を返します。完了は戻り値の型に応じた `em_complete_int`、`em_complete_string`、`em_complete_bytes`、`em_complete_unit` などの関数で、1つの `task` についてちょうど1回知らせます（2回目は defect です）。C の関数の中ですぐに呼んでも、後から呼んでもかまいません。

待ちの登録には `em_after(ms, task, callback, ctx)`（ミリ秒の後）、`em_on_readable` と `em_on_writable`（ファイル記述子の準備ができたら）を使います。待っているタスクが中断されると、`em_on_cancel` で登録したコールバックが呼ばれます（JS の `AbortSignal` にあたります）。

### ホストが自分のイベントループを持つとき

GUI のツールキットのように、ランタイムのスレッドで自分のイベントループを回すホストもあります。ふつうに回すと、その間ほかのタスクが止まります。`em_after` などのコールバックの中でループに入り、その中から `em_run_ready` を呼ぶと、タスクも進みます。

```c
#include <poll.h>
#include <stdbool.h>
#include "emela.h"

static bool open_;

/* ウィンドウのイベントループの代わり。閉じられるまで回る */
static void window_loop(em_task *task, void *ctx) {
  (void)ctx;
  em_wait waits[16];
  struct pollfd fds[16];
  while (open_ && em_run_ready()) {
    int64_t ms;
    size_t n = em_waits(waits, 16, &ms);
    if (n > 16) n = 16;
    for (size_t i = 0; i < n; i++) {
      fds[i] = (struct pollfd){.fd = waits[i].fd, .events = waits[i].writes ? POLLOUT : POLLIN};
    }
    if (open_) poll(fds, (nfds_t)n, (int)ms);
  }
  em_complete_unit(task);
}

void window_run(em_task *task) {
  open_ = true;
  em_after(0, task, window_loop, NULL);
}

void window_close(void) { open_ = false; }
```

- `em_run_ready()` は、期限の来たタイマー、準備のできたファイル記述子、届いた完了を、待たずに処理します。`false` を返したらプログラムの実行は終わっているので、ホストはループを抜けます。
- `em_waits(waits, cap, &ms)` は、ランタイムが待っているファイル記述子を配列に書き、その数を返します。`ms` は次のタイマーまでのミリ秒で、すぐにすることがあれば 0、タイマーがなければ -1 です。書かれたファイル記述子から、ホストが読んではいけません。
- 呼べるのは、`em_after`、`em_on_readable`、`em_on_writable` のコールバックの中です。外部関数の中や `em_on_cancel` のコールバックのように、Emela のコードが走っている間に呼ぶと、プログラムは異常終了します。

## 例外と失敗

外部関数が投げた例外は defect になります。Promise の拒否も同じです。

```emela check
@external(js, "JSON.parse")
pure fn parse_int(text: String) -> Int

fn main() {
  dbg(parse_int("42")) # 42
  _ = dbg(parse_int("{")) # defect
}
```

```console
$ emela run main.emel
42
defect: SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
```

C には例外がありません。C の関数が `abort` したりシグナルで止まったりしたときは、defect でなくプロセスが終わります。

外部関数の宣言には `fails` を書けません。失敗として扱いたい結果はホスト側で値にして返し、ハンドラの中で `fail` に変えます。上の `parsePort` が -1 を返したのもこのためです。

```emela check
import Std.Console.{Console, SystemConsole}

error BadNumber(text: String)

effect Numbers {
  fn parse(text: String) -> Float fails BadNumber
}

@external(js, "Number")
pure fn js_number(text: String) -> Float

handler JsNumbers: Numbers {
  fn parse(text) {
    x = js_number(text)
    if x != x { fail BadNumber(text:) } else { x } # NaN は自分自身と等しくない
  }
}

fn main() {
  with SystemConsole, JsNumbers {
    numbers <- Numbers
    console <- Console
    console.print_line("#{numbers.parse("2.5")}")
    n = numbers.parse("abc") escape { BadNumber(text:) -> 0.0 }
    console.print_line("#{n}")
  }
}
```

```console
$ emela run main.emel
2.5
0.0
```

エラーの名前はエフェクトの操作の `fails` に出るので、呼ぶ側はホストの事情を知らずに `escape` できます。C でも同じで、`errno` を自動で失敗に写すことはしません。同梱の FileSystem はホストから「エラーの名前」を String で受け取り、ハンドラの中で FileNotFound などに変えています。

:::caution[検査の抜け]
コンパイラは、外部関数の宣言に書いた `fails` を拒みません（[emela#263](https://github.com/emela-lang/emela/issues/263)）。書いても、ホストの関数が失敗を返す手段はないので、書かないでください。
:::

## ターゲットの注釈がないとき

ビルドするターゲットの注釈がない外部関数は、エントリからたどれるときだけエラーになります。エントリは、`emela build` と `emela run` では `main`、`emela test` ではテスト関数です。

```emela check
@external(js, "Math.cbrt")
pure fn cbrt(x: Float) -> Float

@external(js, "Math.log2")
@external(c, "log2")
pure fn log2(x: Float) -> Float

fn main() {
  dbg(log2(8.0))
  _ = dbg(cbrt(27.0))
}
```

これを `emela run --target native main.emel` で実行すると、次のエラーになります。

```text
error: external function `cbrt` has no `@external(c, ...)` for target `native`
  = help: add `@external(c, ...)`, or avoid calling it from the entry
```

`_ = dbg(cbrt(27.0))` の行を消せば、`cbrt` はたどれなくなり、C でもビルドできます。だから `with Platform()` と書いても、Http を使わなければ、Http の注釈のないターゲットでビルドできます。この検査は build、run、test でします。`emela check` と LSP はターゲットを決めないので、しません。

## 依存の Pome

依存として使う Pome の `@external` は、ビルドしている側の `Pome.toml` が `[external]` の `allow` で許したときだけ使えます。

```toml
# アプリの Pome.toml
[dependencies]
"github.com/emela-lang/x/platform-cloudflare" = "v0.1.0"

[external]
allow = ["github.com/emela-lang/x/platform-cloudflare"]
```

- `allow` には Pome のソースパスを並べ、版は書きません。依存の依存も、ここに書かなければ `@external` を使えません。
- 許していない依存の `@external` はコンパイルエラー（E2303）です。`@export` も `@external` と同じに数えます。`emela pome add --allow-external <ソースパス>` は、依存を足すときに `allow` にも書き足します。
- 依存の中の `@external` の関数も `pub` にできます（0.29 から）。ほかのモジュールから呼んでも、R に載るのは宣言したモジュールの `External`（`M.External`）で、それを外すのはそのモジュールのハンドラだけです。ホストに触れる Pome は、外へはエフェクトとハンドラとして見せます。

ライブラリはふつう純粋な Emela と std のエフェクトの上に書き、どのターゲットでも同じ意味で動くようにします。多くのプログラムが使うホストの機能は、std に platform のエフェクトか値の型として足します。特定のホストにしかない機能は、ターゲット専用の Pome に置きます（[Pome](/tools/pome/)）。
