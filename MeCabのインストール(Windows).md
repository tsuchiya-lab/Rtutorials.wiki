# MeCabのインストール(Windows)

(2023年06月28日更新)

日本語の形態素解析ソフトウェアMeCabをWindowsにインストールする手順を説明します。

### Contents

* [Rのバージョンの確認](#rのバージョンの確認)
* [MeCabのインストール](#mecabのインストール)
* [RMeCabパッケージのインストール](#rmecabパッケージのインストール)
* [リンク](#リンク)

## Rのバージョンの確認

文字コードUTF8対応のRを用います。
Rコマンドラインで以下のコマンドを実行してRのバージョンが**4.2**以上で
あることを確認してください。

```R
# 4.2 以上
R.version
```

## MeCabのインストール

[公式ページ](https://taku910.github.io/mecab/#download) から
 **mecab-0.996.exe** をダウンロードします。
 インストーラはIPA辞書も同時にインストールします。

インストールするときに、文字コードは **UTF8** を選択します。

確認

```bash
mecab
すもももももももものうち
```

## RMeCabパッケージのインストール

RMeCabパッケージをRにインストールします。RStudioを立ち上げ、
Rのコマンドラインから、以下のRコマンドを入力します。

```R
install.packages("RMeCab", repos = "http://rmecab.jp/R")
```

Rのコマンドラインから以下のコマンドで確認します。

```R
library(RMeCab)
res <- RMeCabC("すもももももももものうち")
unlist(res)
```

### リンク

* [MeCab公式](https://taku910.github.io/mecab/)
* [RMeCab](https://rmecab.jp/wiki/index.php?RMeCab)