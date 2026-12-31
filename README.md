# Quiz: 街のアレ

毎日見ているのに、名前も理由も知らない「街のアレ」を、クイズと図鑑で紹介するウェブサイトです。

**遊ぶ：https://quiz-street-things.netlify.app/**

<p>
  <img src="images/tile-lines.svg" width="32%" alt="線の形をした点字ブロック">
  <img src="images/manhole.svg" width="32%" alt="マンホールのふた">
  <img src="images/reflector-fan.svg" width="32%" alt="風車のついた反射板">
</p>

[English](#english)

## できること

- **クイズ 100問**：道路、建物、信号など6つのジャンルと、3段階の難易度から選べます
- **図鑑 47種類**：街で見かけるものの名前と、その理由をまとめて読めます
- **2つの遊び方**：「四択」と、答えを考えてから確かめる「自分で考える」を切り替えられます
- **答えの絵**：正解を確認すると、絵が答えを説明するものに変わります
- **実際の写真**：32種類は、街にある本物の写真も見られます
- **日本語と英語**：いつでも切り替えられます

無料で遊べます。広告やアクセス解析はなく、回答の記録は遊んでいる人のブラウザの中だけに保存されます。

## 手元で動かす

ビルドやインストールは不要です。リポジトリをダウンロードして、そのフォルダーで次を実行し、`http://localhost:8000` を開きます。

```
python -m http.server 8000
```

## 構成

HTML、CSS、JavaScriptだけで作った静的サイトです。

| 場所 | 中身 |
|---|---|
| `index.html` | 画面、問題、図鑑の文章 |
| `images/` | 問題と図鑑の絵、背景の絵（SVG） |
| `images/answers/` | 答えの絵（SVG）。ファイル名は問題の番号 |
| `images/photos/` | 実際の写真（WebP） |
| `fonts/` | LINE Seed JP。サイトで使う文字だけを収録 |

## まちがいを見つけたら

内容の誤りや不具合は、[Issues](https://github.com/9ra369/quiz-street-things/issues) でお知らせください。

## 写真とフォントのライセンス

`images/photos/` の写真は、Wikimedia Commonsで公開されているものを切り抜き、縮小したものです。作者とライセンスは写真ごとに違い、サイトの「[このサイトについて](https://quiz-street-things.netlify.app/#about)」に一覧があります。切り抜いた写真も、元と同じライセンスです。

LINE Seed JP（© LY Corporation）は、[SIL Open Font License 1.1](fonts/OFL.txt) にもとづいて使っています。

---

## English

**Quiz: Street Things** is a website about the things you see on Japanese streets every day but may not know the name of, or the reason for.

**Play: https://quiz-street-things.netlify.app/**

- 100 questions in six categories and three levels, plus a guide to 47 things
- Multiple choice, or think it through yourself and then check
- The picture changes to explain the answer once you have seen it
- Real photos for 32 of the things, from Wikimedia Commons ([authors and licences](https://quiz-street-things.netlify.app/#about))
- Available in Japanese and English, with no ads or analytics

To run it locally, serve this folder with `python -m http.server 8000` and open `http://localhost:8000`. No build step is needed.
