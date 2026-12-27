# rs-screen

Rust で作る端末マルチプレクサです。1 つの端末の中で複数のシェルを動かします。端末を閉じたり接続が切れたりしても、シェルは動き続け、あとから接続し直せます。

このリポジトリは計画の段階で、まだ実行できるプログラムはありません。

## 目標

- 対象の OS は Linux と macOS。Windows は後回し。
- 端末からの切り離し (detach) と再接続 (attach)
- ウィンドウの追加と切り替え
- 画面の左右と上下の分割
- スクロールバックとコピー
- 日本語などの全角文字を崩さずに表示する。

## tmux との互換性

- 設定ファイルは `.tmux.conf` の書式を使う。
- コマンドの名前とオプションは、できるだけ tmux と同じにする。
- キー操作の既定値は tmux と同じにする。
- 通信の形式は独自なので、tmux の server や client とは接続できない。
- GNU screen との互換性は、目標にしない。

## 仕組み

1 つの常駐プロセス (server) が PTY とシェルを持ち、利用者の端末で動くプロセス (client) がそこに接続します。

```text
+--------+                      +----------------------------------+
| client |  Unix domain socket  | server                           |
| 端末   | <------------------> |  session                         |
+--------+                      |   +- window                      |
                                |       +- pane: PTY + 画面の状態  |
                                |             +- shell             |
                                +----------------------------------+
```

| プロセス | 役割 |
| :--- | :--- |
| server | シェルの起動、出力の解釈、画面の状態の保持、分割の配置、描画内容の作成 |
| client | 端末を raw モードにする。入力と端末の大きさを送り、受け取った描画内容を出力する |

出力の解釈と描画を server に集めると、client は接続し直すだけで直前の画面を表示できます。

## 使うクレート

| 役割 | クレート |
| :--- | :--- |
| PTY とシェルの起動 | [rs-pty](https://github.com/sluchin/rs-pty) |
| 出力の解釈と画面の状態 | `alacritty_terminal` |
| raw モード、端末の大きさ、シグナル | `libc` |
| client と server の間の形式 | `serde` と `postcard` |

画面の状態の扱いと分割の配置は、[rs-terminal-native](https://github.com/sluchin/rs-terminal-native) の `core` クレートを参考にします。

## 構成

```text
rs-screen/
  src/
    main.rs       # 引数の解釈, client か server の起動
    client.rs     # raw モード, 入力の送信, 出力の表示
    server.rs     # ソケットの待ち受け, 接続と pane の管理
    protocol.rs   # client と server の間のメッセージ
    pane.rs       # PTY と画面の状態
    layout.rs     # ウィンドウと分割の配置
    render.rs     # 画面の状態から, 端末へ送る差分を作る
    keys.rs       # プレフィックスキーとキー割り当て
    command.rs    # tmux 形式のコマンドの解釈と実行
    config.rs     # 設定ファイルとオプション
  tests/
```

`layout.rs`、`render.rs`、`keys.rs`、`command.rs` は、端末やソケットがなくてもテストできる形にします。

## 設計

### 通信

- メッセージは、長さを先頭に付けたバイト列にする。
- 接続の最初に版を交換し、合わなければ理由を表示して終了する。

| 向き | メッセージ |
| :--- | :--- |
| client から server | 接続 (版、セッション名、端末の大きさと種類)、入力、大きさの変更、切り離し、コマンド |
| server から client | 描画するバイト列、終了の理由、コマンドの結果 |

### ソケット

- `$XDG_RUNTIME_DIR/rs-screen/` に、セッションごとに作る。環境変数がなければ `/tmp/rs-screen-<UID>/` を使う。
- ディレクトリの権限は `0700` にする。所有者が違うディレクトリは使わない。
- 応答のないソケットが残っていたら、削除して作り直す。

### server の常駐

- 最初の起動で server がなければ、新しいセッション (`setsid`) で起動し、標準入出力を切り離す。
- 終了したシェルは回収し、その pane を閉じる。最後の pane が閉じたら、server も終了する。
- `SIGHUP` で server を終了しない。

### 描画

- client ごとに直前の画面を覚え、変わったセルだけを送る。
- 出力が続くときは、描画の回数を毎秒 60 回までにする。
- 全角文字は 2 桁として扱う。分割の境界にかかる全角文字は、空白に置き換える。
- client の端末が True Color に対応していなければ、256 色に置き換える。
- client の受信が遅いときは、途中の画面を捨てて最新の画面を送る。

### 入力

- プレフィックスキーの既定値は `Ctrl+B`。`set -g prefix` で変えられる。
- プレフィックス以外の入力は、選んでいる pane へそのまま送る。
- アプリケーションカーソルモード、bracketed paste、マウスの通知は、選んでいる pane の状態を client の端末にも設定する。

### 複数の client

同じセッションに複数の client がつながるときは、最も小さい端末の大きさに合わせます。

## コマンドと設定

コマンドライン、設定ファイル、キー割り当ては、同じコマンドの解釈を使います (tmux と同じ構造)。

### コマンド

| コマンド (省略形) | 主なオプション |
| :--- | :--- |
| `new-session` (`new`) | `-s 名前` `-d` `-n ウィンドウ名` `-c ディレクトリ` |
| `attach-session` (`attach`、`a`) | `-t 対象` `-d` |
| `list-sessions` (`ls`) | `-F 書式` |
| `kill-session` / `kill-server` | `-t 対象` |
| `detach-client` (`detach`) | `-t` `-s` |
| `new-window` (`neww`) | `-n 名前` `-c ディレクトリ` `-d` |
| `select-window` (`selectw`) | `-t 対象` |
| `split-window` (`splitw`) | `-h` `-v` `-l 大きさ` `-c ディレクトリ` |
| `select-pane` (`selectp`) | `-L` `-R` `-U` `-D` `-t 対象` |
| `resize-pane` (`resizep`) | `-L` `-R` `-U` `-D` `-Z` |
| `send-keys` (`send`) | `-t 対象` `-l` |
| `source-file` (`source`) | `ファイル` |

全体のオプションの `-L`、`-S` (ソケットの指定) と `-f` (設定ファイルの指定) も、tmux と同じにします。対象は `セッション:ウィンドウ.pane` の形で指定します。

```sh
rs-screen                      # 新しいセッションを作って接続する
rs-screen new -s work          # 名前を付けて作る
rs-screen ls                   # セッションの一覧
rs-screen attach -t work       # 接続し直す
rs-screen kill-session -t work # セッションを終了する
```

### 設定ファイル

次の順で最初に見つかったファイルを読みます。`-f` を指定したときは、そのファイルだけを読みます。

1. `~/.rs-screen.conf`
2. `~/.tmux.conf`
3. `$XDG_CONFIG_HOME/tmux/tmux.conf`

`.tmux.conf` の機能は多いので、次の順に対応します。対応していない行は、行番号を付けて知らせ、残りの行を読み続けます。

| 順 | 対応する内容 |
| :--- | :--- |
| 1 | コメント、引用符、行の継続、`;` による連結 |
| 2 | `set` (`set-option`)、`setw` (`set-window-option`)。`prefix`、`mouse`、`history-limit`、`base-index`、`default-shell`、`mode-keys` など |
| 3 | `bind` (`bind-key`)、`unbind` (`unbind-key`)。`-n`、`-r`、`-T` |
| 4 | `source-file`、`run-shell`、`if-shell` |
| 5 | 状態の行の色と書式 (`status-style`、`status-left`、`#{...}` の書式) |

tmux のプラグイン (TPM など) は tmux の多くのコマンドに依存するので、動くことを目標にしません。

### キー操作の既定値

| キー | 動作 |
| :--- | :--- |
| `Ctrl+B` `d` | 切り離す |
| `Ctrl+B` `c` | ウィンドウを追加する |
| `Ctrl+B` `n` / `p` | 次 / 前のウィンドウ |
| `Ctrl+B` `0` から `9` | 番号のウィンドウ |
| `Ctrl+B` `%` / `"` | 左右 / 上下に分割する |
| `Ctrl+B` 矢印 | 隣の pane を選ぶ |
| `Ctrl+B` `x` | pane を閉じる |
| `Ctrl+B` `z` | pane を一時的に全画面にする |
| `Ctrl+B` `[` / `]` | コピーモード / 貼り付け |
| `Ctrl+B` `:` | コマンドを入力する |
| `Ctrl+B` `Ctrl+B` | `Ctrl+B` を pane へ送る |

## 実装の順序

### 段階 1: PTY の中継

- [ ] `cargo` のプロジェクトと CI (整形、lint、テスト、カバレッジ)
- [ ] 端末を raw モードにし、終了時に元へ戻す (異常終了のときも戻す)。
- [ ] 1 つのシェルと入出力を中継する。
- [ ] 端末の大きさの変更を PTY に伝える。

完了の条件: `vim` と `less` が、直接動かしたときと同じように使える。

### 段階 2: 切り離しと再接続

- [ ] server と client を分け、ソケットで通信する。
- [ ] server の常駐と後始末
- [ ] 画面の状態を `alacritty_terminal` で持ち、接続し直したときに描き直す。
- [ ] tmux 形式のコマンドの解釈
- [ ] `new-session`、`list-sessions`、`attach-session`、`kill-session`、`kill-server`

完了の条件: 端末のウィンドウを閉じても、シェルで動かしたコマンドが続き、接続し直すと画面が戻る。

### 段階 3: 描画の差分とウィンドウ

- [ ] 変わったセルだけを送る。
- [ ] プレフィックスキー
- [ ] ウィンドウの追加、切り替え、終了
- [ ] 下端の状態の行 (セッション名、ウィンドウの一覧)

完了の条件: 大量の出力中も入力に反応し、全角文字の表示が崩れない。

### 段階 4: 分割

- [ ] 左右と上下の分割、選択、大きさの変更
- [ ] 境界線の描画
- [ ] pane ごとのカーソルとモードの反映

### 段階 5: 使い勝手

- [ ] スクロールバックとコピー (OSC 52 という端末の制御文字列で、利用者の端末のクリップボードへ送る)
- [ ] マウス
- [ ] 設定ファイル (`set`、`bind`、`unbind`、`source-file`)
- [ ] `send-keys`、`resize-pane`、コマンドの入力 (`Ctrl+B` `:`)
- [ ] `run-shell`、`if-shell`、状態の行の色と書式
- [ ] 複数の client の接続

### 段階 6: 配布

- [ ] Linux と macOS のバイナリをリリースする。
- [ ] 使い方の文書

## テスト

- `layout.rs`、`render.rs`、`keys.rs`、`command.rs`、`config.rs`、`protocol.rs` は単体テストで確かめる。
- コマンドと設定の解釈は、同じ入力を tmux に与えた結果と比べる。
- 描画は、出力したバイト列を `alacritty_terminal` に読ませ、できた画面を期待値と比べる。
- 切り離しと再接続は、server を起動する結合テストで確かめる。
- カバレッジは 100% を保つ。

## 後で決めること

- 画面の状態と分割の配置を、rs-terminal-native と共通のクレートに切り出すか。
- Windows に対応するか (ConPTY と名前付きパイプが必要)。
- `.tmux.conf` のうち、5 番目より後に対応する機能の範囲

## ライセンス

[GPL-3.0](LICENSE)
