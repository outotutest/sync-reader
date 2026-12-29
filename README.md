# 夜の読書は、音楽の速度で

音楽に合わせて読み進める、約80秒のサンプル記事です。
段落ごとに10秒ずつ、ハイライトと自動スクロールが音楽と同期します。
音楽はブラウザ内（Web Audio）で生成されるため、音声ファイルは不要です。

## GitHub Pages への公開手順

1. GitHub で新しいリポジトリを作成します（Public）。
   例: `sync-reader`
2. このフォルダの中身（`index.html` / `README.md` / `.nojekyll`）を、
   リポジトリの一番上の階層にアップロードします。
   - GitHub のリポジトリ画面で「Add file」→「Upload files」から
     ドラッグ＆ドロップできます。
   - `.nojekyll` が見当たらない場合は、なくても公開できます。
3. リポジトリの「Settings」→「Pages」を開きます。
4. 「Build and deployment」の Source で
   「Deploy from a branch」を選び、Branch は `main` / `(root)` にして Save します。
5. 数分待つと、以下のURLで公開されます。

   `https://あなたのユーザー名.github.io/sync-reader/`

## カスタマイズ

- 記事本文と段落ごとの時間は `index.html` 内の
  `<p data-start="開始秒" data-end="終了秒">` で変更できます。
- 全体の長さを変えた場合は、スクリプト冒頭の `const DUR=80;` と
  時間表示も合わせて変更してください。
- 実際の音楽ファイルを使う場合は、Web Audio の生成部分を
  `<audio>` 要素に差し替え、`audio.currentTime` を基準に同期させます。
