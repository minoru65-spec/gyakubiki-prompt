# 逆引きプロンプト

写真やイラストから、画像生成AI用のプロンプトを逆引きするための無料ツールです。
Midjourney・Higgsfield・ChatGPT（画像生成）向けのプロンプトを作れます。

ページ自体はAIを呼び出しません。APIキーも登録も不要で、画像はどこにも送信されません。

公開ページ: https://minoru65-spec.github.io/gyakubiki-prompt/

## 使い方

1. 画像を選ぶ（プレビュー用）
2. 出力先と「味付け」（画風、時間・天気、雰囲気、カメラ、縦横比、自由入力）を選ぶ
3. 「指示文をコピー」を押し、画像と一緒に ChatGPT か Claude に貼って送信する
4. AIの回答をページに貼り戻すと、出力先ごとにコピーできる形で表示される

手順4で「味付けをここでも付け足す」にチェックを入れると、指示文に入れ忘れた味付けを後から足せます。

## 仕組み

- `index.html` 1ファイルだけで動きます。ダウンロードしてブラウザで開くか、GitHub Pages で公開して使えます。
- 選んだ設定はブラウザの localStorage にだけ保存されます。

## 出力形式の根拠

- Midjourney: [Parameter List](https://docs.midjourney.com/docs/parameter-list)
- Higgsfield: [How do I write a good prompt](https://higgsfield.ai/creator-hub/help-center/getting-started/how-do-i-write-a-good-prompt)
- ChatGPT: [Image prompting guide](https://developers.openai.com/api/docs/guides/image-prompting)

（2026年12月時点の情報）
