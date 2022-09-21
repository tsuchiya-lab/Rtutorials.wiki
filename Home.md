Welcome to the Rtutorials wiki!

# Rのインストール
Rの公式ホームページ： https://www.r-project.org/

## Windows版
Note 1: Windows版Rは2022年4月22日公開のバージョン4.2より対応文字コードがCP932(Shift-JIS互換)からUTF-8に対応になりました。
日本語によるテキストマイニング等を行う方はバージョン4.2以降のインストールをお勧めします。

Note 2: Rは複数のバージョンを共存できます。

### 公式版インストール
公式サイト: https://cloud.r-project.org/
もしくは、
ミラーサイト: https://ftp.yz.yamagata-u.ac.jp/pub/cran/
からダウンロードできます。ダウンロードしたファイル、例えば R-4.2.1-win.exe をダブルクリックしてダウンロードできます。

コマンドラインでは、コマンドプロンプトを開いて

`winget install RProject.R`

でインストールできます。

### Microsoft R Open版のインストール
MicrosoftがIntel Math Kernel Libraryを用いてビルドしたハイパフォーマンス版です。
Intel版のPC等で特に線形計算の演算性能の向上が見込まれます。

現在ではバージョン4.0.2がリリースされています。

公式サイト： https://mran.microsoft.com/open

から、ダウンロード・インストールする、もしくは以下のコマンドラインでインストールができます。

`winget install Microsoft.ROpen`

## R Studioのインストール
Note: Windows版Rのバージョン4.2以降を使用する場合は、その対応を済ませた最新バージョンのインストールをお勧めします。

R StudioはRでのデフォルトの開発環境です。Open Source Editionをダウンロードしてインストールします。

公式サイト: https://www.rstudio.com/products/rstudio/ 

からOpen Source Editionをダウンロード・インストールするか、もしくは、以下のコマンドラインで

`winget install RStudio.RStudio.OpenSource`

でインストールできます。
