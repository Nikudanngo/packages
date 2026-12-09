# cv-nikudanngo

A Typst package and template for creating a Japanese-style résumé (履歴書) in the standard two-page format commonly used for job applications in Japan.

日本で一般的に使われている形式（市販の履歴書用紙に近いレイアウト）の履歴書を作成する[Typst](https://typst.app/)パッケージです。

![サンプル](example.png)

## インストール・使い方

### テンプレートから作る

```sh
typst init @preview/cv-nikudanngo:0.1.1 my-resume
cd my-resume
typst compile main.typ
```

証明写真を入れるには、`main.typ` の隣に `photo.png` を置き、`main.typ` 冒頭の設定を次のように変更します。

```typ
#let 写真パス = "photo.png"
```

サブフォルダの写真なら `"images/photo.png"`、写真を入れない場合は初期値の `""` のままにします。

### 既存の文書から使う

`#import "@preview/cv-nikudanngo:0.1.1": 履歴書` で読み込み、`#show: 履歴書.with(...)` で適用します。写真を入れる場合は、`履歴書.with(...)` の引数に次の行を追加します。

```typ
写真: read("photo.png", encoding: none),
```

`写真パス` は生成された `main.typ` の設定なので、直接インポートした場合は使いません。

`学歴` / `職歴` / `資格` は `(年, 月, 内容)` を持つ辞書の配列で指定します。見出し行・区切りの空行・「以上」の挿入、1枚目/2枚目への分割は自動で行われます。

- `学歴` と `職歴` は合わせて最大19行（1枚目14行 + 2枚目5行。見出し行・空行・「以上」も1行ずつ消費します）
- `資格` は最大7行

超過した分は枠外にはみ出して表示されます。

## 日本語フォントについて

このパッケージはフォントを指定しないため、システムに入っている日本語フォントがそのまま使われます。表示が崩れる場合は [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) などのインストールをお勧めします。特定のフォントを使いたい場合は、`#show: 履歴書.with(...)` の前に `#set text(font: "好きなフォント名")` を書いてください。

## 参考にした書式

- [rireki-style](https://github.com/shigio/rireki-style)
- [doda履歴書テンプレート](https://doda.jp/guide/rireki/template/)

## ソースコード

開発用リポジトリ: [Nikudanngo/typst-ja-resume-template](https://github.com/Nikudanngo/typst-ja-resume-template)
