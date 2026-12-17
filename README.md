# pomo

自分用の macOS ポモドーロアプリです。仕様は [docs/spec.md](docs/spec.md) にあります。

## インストール

1. [Releases](https://github.com/alesion30/pomo/releases) から最新の dmg をダウンロードします。
2. dmg を開き、`pomo.app` を `/Applications` にドラッグします。
3. 初回だけ Gatekeeper の制限を解除します（ad-hoc 署名のため）。ターミナルで実行してください。

   ```sh
   xattr -cr /Applications/pomo.app
   ```

4. 起動すると、Dock に `pomo` が表示され、メインウィンドウが開きます。

- 起動時と 6 時間おきに更新を確認します。新しい版があると、設定画面に「更新あり」が出ます。押せるのは待機中だけで、押すと新しい版で起動し直します。
- リリース版は起動するたびに、ログイン時の自動起動を LaunchAgent（`~/Library/LaunchAgents/pomo.plist`）で登録します。
- 状態とセッションログは `~/.local/share/pomo/` に保存されます。セッションログは `sessions.jsonl` です。

ウィンドウを閉じてもタイマーは動き続けます。Dock アイコンかメニューバーの `🍅` をクリックすると開き直せます。

## 開発の準備

`gitleaks` を PATH に置いてから、依存を入れます。`pnpm install` の `prepare` で lefthook の pre-commit フックが入り、コミット前に gitleaks が秘密情報を検査します。

```sh
pnpm install
pnpm tauri dev
```

アプリアイコンの原本は `src-tauri/icons/icon.svg` です。変えたら `pnpm tauri icon src-tauri/icons/icon.svg` で `src-tauri/icons/` の画像を作り直し、一緒にできる `android/`・`ios/`・`64x64.png` は使わないので消してください。

## 動作確認

デバッグ版をビルドしてから、E2E テストを動かします。E2E はセッションの記録と `config.json` を書き換えるので、`XDG_DATA_HOME` と `XDG_CONFIG_HOME` に使い捨てのディレクトリを渡します。区切りや超過を待つ spec があるので、`POMO_TIME_SCALE=60` で時間を 60 倍に縮めます（25 分の集中が 25 秒になります）。

```sh
pnpm tauri build --debug --no-bundle --config '{"identifier":"dev.alesion30.pomo.e2e"}'
POMO_TIME_SCALE=60 XDG_DATA_HOME=/tmp/pomo-e2e/data XDG_CONFIG_HOME=/tmp/pomo-e2e/config pnpm e2e
```

ビルドでは identifier を `dev.alesion30.pomo.e2e` に差し替えます。pomo は二重に起動せず、macOS では identifier から決まる `/tmp` のソケットで起動済みかを判定します。identifier が同じままだと、インストールした pomo が動いているときにデバッグ版がすぐに終了し、E2E が始まりません。identifier を変えれば、インストールした pomo を動かしたまま E2E を走らせられます。

デバッグ版だけが `<データディレクトリ>/debug.sock` に制御ソケットを開きます。`scripts/pomoctl tray-click`、`scripts/pomoctl title`、`scripts/pomoctl key-window`、`scripts/pomoctl key-quit`、`scripts/pomoctl close` で、トレイのクリック、メニューバーの文字列、キーウィンドウ、メニュー経由の ⌘Q、赤ボタンでの閉じる操作を扱えます。macOS のソケットのパスは 104 バイトまでなので、`XDG_DATA_HOME` には短いパスを使ってください。

`swift scripts/onscreen.swift pomo` は、画面に出ている pomo のウィンドウを JSON で出します。
