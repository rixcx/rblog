---
title: "VSCodeからZedに乗り換えつつある"
date: "2026-11-20"
---

Webデザイナー時代はSublime Text、エンジニアになってからはVSCodeを使ってきましたが、最近Zedを使い始めています。

きっかけはVSCodeのゴチャゴチャ感から抜けたくなったこと。
試しに使ってみるとUIのすっきりさは言うまでもなく、細かいところでいいなと思う場面が多かったので、紹介しようと思います。

## UIがシンプル
まず第一にこれ。
VSCodeは四方にいろんなアイコンやメニューが表示されていて、情報が多く、なんだかしんどいと感じていました。最近のUI変更で~~AIチックで無駄な~~余白も増えました。
Zedは余計なアイコンも説明も余白もなく、スッキリした見た目です。
MacBookの画面で使うときに、コードウィンドウを大きく取れるのが嬉しい。

![](/images/articles/26-11-20_zed-intro/01_window.png?w=600)

ブランチやリポジトリの切り替えUIも、絶妙なfont-sizeのおかげで見やすいです。
![](/images/articles/26-11-20_zed-intro/02_branch.png?w=500)


## 動作が速い
よくこれも言われているやつ。
実際速くなっているのは1秒未満だと思いますが、それでも速いことははっきりと体感できます。
起動時、検索時、ブランチ切り替え時...
（最近よく聞くRustが気になってきた）


## 各種AIエージェントが使える
下部の🌟な`Agent panel`→`+ボタン`から、Claudeを始め、各AIエージェントを接続することができます。
https://zed.dev/docs/ai/use-an-existing-subscription

ACPという技術のもとに成り立っています。
https://github.com/agentclientprotocol

業務ではClaude Codeを使っているのですが、VSCodeの拡張機能に比べて応答もなんだか速い気がしています。ただちょっとシンプルな出力になるので、最初は読みづらく感じました。


## その他細かい部分で気に入ってるところ
※私が知らないだけでVSCodeにも同じ機能はあるかも

#### エクスプローラービューが見やすい
上にある画像でいう左側のファイル一覧。上下に余計なアイコンやメニューがないので、広々と使えます。

#### Copy and Trim
右クリック → `Copy and Trim` で、コードの余計なインデントを消したものをコピーできます。
チャットやドキュメントにコードを貼る時、余計な空白がなくなるので便利。

#### Copy permalink
右クリック → `Copy permalink to line`でGithubへのPermalinkをコピーできます。
該当行を素早く共有したいときに助かってます。

#### ブランチ・ワークツリーの切り替えがしやすい
上部のパンくずリストから、ブランチの切り替えと、なんとワークツリーの切り替えもできます。
ブランチ切り替え感覚でできるのがありがたい。

#### Stashメニューにアクセスしやすい
同じく上部のブランチ → `Stash`からスタックされているスタッシュを確認・適用できます。
VSCodeのスタッシュなんかわかりにくくていつもSourceTree見てました。


## デメリット
良くないところというか、気になるところ。

#### すべて英語
とりあえず雰囲気で使ってます。

#### 下部のアイコン群が拡大できない
`ui_font_size`を変えると大きくなりますが、タブの名前やエクスプローラービューの名前も大きくなってしまいます。
ちょっと小さすぎるので個別に変えられるようにしてほしい...
![](/images/articles/26-11-20_zed-intro/03_icon.png?w=500)


#### AIエージェントでいくつかのコマンドは使えない
Claude Codeのスラッシュコマンドは、一部のコマンドのみ対応している模様。
`/usage` は使えるが `/btw` は使えない。カスタムコマンドは使えます。

#### 拡張機能の説明ページがない
Githubの配布ページ、もしくはInstallしないと内容を見ることができません。
（Themeでイメージ画像つけてないのは不親切な気がする...）

---

## おまけ：今の設定など

##### Icon：Catppuccin Mocha
```json
"icon_theme": {
  "mode": "dark",
  "light": "Zed (Default)",
  "dark": "Catppuccin Mocha",
},
```
アイコンテーマで一番人気のやつです。ネオンチックなのがかわいい。

##### Theme：Sublime Mariana
```json
"theme": {
  "mode": "dark",
  "light": "One Light",
  "dark": "Sublime Mariana",
},
```
Sublime Textからずーっと使っているお気に入りThemeです。これじゃないと開発捗らない...🥺
背景色などをカスタムして使用しています。

##### パネル位置：
```json
"project_panel": { "dock": "left" },
"git_panel": { "dock": "left" },
"outline_panel": { "dock": "left" },
"agent": { "dock": "right" },
```
VSCodeの位置と合わせて、ファイル一覧、Gitなどを左に、エージェントを右に置いています。


##### フォントサイズ：
```json
"ui_font_size": 13.0,
"buffer_font_size": 11.5,
"terminal": { "font_size": 10.5 },
"project_panel": { "indent_size": 12.0 },
```
UIは13、エディタは11.5、ターミナルは10.5と、全体に小さめにしています。

##### font：JetBrains Mono
```json
"buffer_font_family": "JetBrains Mono",
"buffer_font_features": {
  "liga": false,
  "calt": false,
},
```
リガチャはOFFにしています。

## おまけ：Theme Builder
記事書きながら調べてたら偶然見つけた、テーマ編集アプリ。
実際のエディタでどう見えるか確認しながら編集できます👀
https://zed.dev/theme-builder


右上の点線四角矢印アイコンをクリックしてホバーすると、その箇所で設定されているキーとカラーを確認することができます。
気に入ったThemeの中であとここだけ変えたい...ってときにかなり便利そう👀👀
![](/images/articles/26-11-20_zed-intro/04_theme.png?w=600)
