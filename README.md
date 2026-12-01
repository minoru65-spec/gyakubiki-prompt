# 逆引きプロンプト

写真やイラストから、画像生成AI用のプロンプトを逆引きするツールです。
Midjourney・Higgsfield・ChatGPT（画像生成）向けのプロンプトを作れます。

公開ページ: https://minoru65-spec.github.io/gyakubiki-prompt/

## 2つの使い方

### 一発生成（APIキー・有料）

画像を選んでボタンを押すだけで、Claude が画像を解析し、3つのAI向けのプロンプトを作ります。

1. Anthropic の APIキーを入力する（「このブラウザに保存する」で次回から入力不要）
2. モデルを選ぶ（Sonnet 5.5 がおすすめ。Haiku 5.5 は安く、Opus 5.5 は丁寧）
3. 画像を選び、出力先と「味付け」を選ぶ
4. 「プロンプトを作る」を押す

- APIキーはブラウザから Anthropic の API にだけ送られます。このリポジトリやほかのサーバーには送られません。
- 料金は Anthropic の API 利用料として、キーの持ち主に請求されます。
- 画像は送る前に長辺1568pxに縮小します。

### 無料（指示文をコピー）

ページ自体はAIを呼び出しません。画像はどこにも送信されません。

1. 画像を選ぶ（プレビュー用）
2. 出力先と「味付け」（画風、時間・天気、雰囲気、カメラ、縦横比、自由入力）を選ぶ
3. 「指示文をコピー」を押し、画像と一緒に ChatGPT か Claude に貼って送信する
4. AIの回答をページに貼り戻すと、出力先ごとにコピーできる形で表示される

## 仕組み

- `index.html` 1ファイルだけで動きます。
- 一発生成では、公式の Anthropic SDK（`@anthropic-ai/sdk` 1.10.0）を jsDelivr から読み込んで使います。
- 選んだ設定はブラウザの localStorage にだけ保存されます。

## 出力形式の根拠

- Midjourney: [Parameter List](https://docs.midjourney.com/docs/parameter-list)
- Higgsfield: [How do I write a good prompt](https://higgsfield.ai/creator-hub/help-center/getting-started/how-do-i-write-a-good-prompt)
- ChatGPT: [Image prompting guide](https://developers.openai.com/api/docs/guides/image-prompting)

（2026年12月時点の情報）
