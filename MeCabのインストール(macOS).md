# MeCabのインストール(macOS)

(2023年06月28日更新)

日本語の形態素解析ソフトウェアMeCabをmacOSにインストールする手順を説明します。

### Contents

* [Homebrewのインストール](#homebrewのインストール)
* [xcodeのインストール](#xcodeのインストール)
* [MeCabと辞書のインストール](#mecabと辞書のインストール)
* [RMeCabパッケージのインストール](#rmecabパッケージのインストール)
* [リンク](#リンク)

## Homebrewのインストール

すでにインストール済みの場合には不要です。
ターミナルを Application -> ユーティリティー -> ターミナル から開いて、
以下を実行します。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

最後にインストラクションの2つのコマンドを実行する必要があります。

## Xcodeのインストール

パッケージのコンパイルに用います。
ターミナルから以下のコマンドでインストールできます。

```bash
xcode-select --install
```

## MeCabと辞書のインストール

先ほどインストールしたHomebrewを用いてターミナルから,
MeCabと辞書をインストールします。

MeCabのインストール

```bash
brew install mecab
```

辞書のインストール

```bash
brew install mecab-ipadic
```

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

- [MeCab公式](https://taku910.github.io/mecab/)
- [RMeCab](https://rmecab.jp/wiki/index.php?RMeCab)
- [Homebrew](https://brew.sh/)