<p align="center">
  <img alt="AnyKana" src="./Resources/AppIcon.png" width="88" height="88" />
</p>

# AnyKana

キーを単独で押して離すだけで、ほしい入力ソースを直接選ぶ macOS の常駐アプリです。Control + Space や 🌐 の巡回と違い、今どの入力ソースかを気にせず、左右の ⌘・左右の ⌥・🌐 の5つにそれぞれ好きな入力ソースを割り当てられます。

- 長押し・同時押し・ダブルタップは使わず、単独で押して離したときだけ切り替えます
- 初期設定は、左 ⌘ で英数（ABC）、右 ⌘ でかな（日本語）、右 ⌥ でボポモフォ（注音）です
- メニューバーや Dock には出ず、ログイン時に起動し、二重には起動しません

## 使い始める

ビルド済みのアプリは配っていないので、手元の Mac でビルドして使います（Xcode は不要、macOS 26.5・Apple Silicon・Swift 6.3.3 で動作確認）。

1. Command Line Tools を入れ（`xcode-select --install`、Swift 6.0 以上）、このリポジトリを clone する
2. 署名の証明書を作る。キーチェーンアクセスのメニュー「キーチェーンアクセス」→「証明書アシスタント」→「証明書を作成…」で次を選ぶ:
   - 名前: `AnyKana Dev`（`scripts/build-app.sh` の `SIGN_IDENTITY` と同じ）
   - 固有名のタイプ: 自己署名ルート
   - 証明書のタイプ: コード署名
   - 有効期間は既定で1年。「デフォルトを無効にする」にチェックを入れると長くできる（例: 3650 日）
3. `security find-identity -p codesigning` に `"AnyKana Dev"` が出ることを確かめる（自己署名なので `CSSMERR_TP_NOT_TRUSTED` と付くがそのまま使える）
4. 使いたい入力ソースをシステム設定（キーボード → 入力ソース）で足す。英数・かな以外の入力ソース（ボポモフォなど）も使う場合は、ABC を有効にし、システム設定（キーボード → キーボードショートカット → 入力ソース）で「前の入力ソースを選択」がオンかつ `⌃Space` のままになっていることを確かめる
5. 同じ役割のアプリ（⌘英かな、Karabiner-Elements の ⌘ 単押しルールなど）を止める
6. `scripts/build-app.sh` でビルド・署名し、`open ~/Applications/AnyKana.app` で起動する
   - 署名時にキーチェーンのパスワードを聞かれたら「常に許可」を選ぶと次から聞かれない
   - `swift run` や実行ファイルを直接動かすと権限がターミナルに付いてしまうため、必ず `.app` から起動する
7. 権限の案内が出たら、システム設定（プライバシーとセキュリティ）の「入力監視」と「アクセシビリティ」の両方で AnyKana をオンにする。ログイン項目は最初の起動で登録される

### 割り当てを変える・終了する

動いている AnyKana をもう一度開く（Spotlight か `open ~/Applications/AnyKana.app`）と小さな設定画面が出ます。終了もこの画面から行えます。

コマンドで書き換える場合は `defaults` を使います（対応表まるごとを置き換えます。枠の名前は `leftCommand`・`rightCommand`・`leftOption`・`rightOption`・`globe`）。

```bash
defaults write io.github.takashi-w.anykana keyMap -dict globe com.apple.inputmethod.TCIM.Zhuyin
defaults delete io.github.takashi-w.anykana keyMap  # 初期設定に戻す
```

### 証明書の期限が切れたら

古い証明書をキーチェーンアクセスで消してから上の 2 で作り直し、`scripts/build-app.sh` で再ビルド・署名します（同じ名前が 2 つあると `codesign` が止まります）。証明書が変わるため、システム設定の「入力監視」と「アクセシビリティ」から AnyKana を一度消して 7 をやり直します。期限は次で確かめられます。

```bash
security find-certificate -c "AnyKana Dev" -p | openssl x509 -noout -enddate
```

### うまく動かないとき

- 起動しているかは `pgrep -x AnyKana`、詳しい動きは `log stream --predicate 'subsystem == "io.github.takashi-w.anykana"' --level debug` で確かめる
- 権限をオンにしても効かないときは、システム設定の「入力監視」と「アクセシビリティ」から AnyKana を一度消し、`pkill -x AnyKana` のあと `open ~/Applications/AnyKana.app` で起動し直して許可し直す
- 🌐 に割り当てた入力ソースが二重に動くときは、システム設定（キーボード）の「🌐 キーを押して」を「何もしない」にする

## 構成と開発

```
Sources/AnyKanaCore/     OS に触れない純粋なロジック（単押しの判定と対応表）
Sources/AnyKana/        OS につなぐ部分（イベントタップ、入力ソースの切り替え、設定画面）
Tests/AnyKanaCoreTests/  Swift Testing のテスト
Resources/Info.plist    Bundle ID、LSUIElement（Dock に出さない設定）
Resources/*.lproj      画面の文言（英語・日本語。システム言語に従う）
Resources/AppIcon.icns アイコン（scripts/make-icon.swift で生成）
scripts/build-app.sh   .app に組んで自己署名し、~/Applications に置く
scripts/test.sh        swift test を動かす（Command Line Tools だけで必要なパスを補う）
```

- 権限は Bundle ID と署名証明書で識別されるため、同じ証明書（`SIGN_IDENTITY`）で署名し続ければ、作り直しても付け直さなくてよい
- 英数・かな以外の入力ソースは、API（`TISSelectInputSource`）だけでは表示しか変わらないことがあるため、目的 → ABC → `⌃Space`（⌃ を離す前に 20 ms 空ける）で切り替えている

| やること | コマンド |
| --- | --- |
| ビルド | `swift build` |
| テスト | `scripts/test.sh` |
| アイコンを作り直す | `swift scripts/make-icon.swift` |
| ログイン項目に登録し直す | `defaults delete io.github.takashi-w.anykana registeredLoginItem` のあと再起動 |

## License

MIT. See `LICENSE`.
