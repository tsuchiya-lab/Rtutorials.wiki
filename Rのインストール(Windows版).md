# Windows版Rのインストール

Rの公式ホームページ： https://www.r-project.org/

## R言語のインストール
Note 1: Windows版Rは2022年4月22日公開のバージョン4.2より対応文字コードがCP932(Shift-JIS互換)からUTF-8に対応になりました。
日本語によるテキストマイニング等を行う方はバージョン4.2以降のインストールをお勧めします。

Note 2: Rは複数のバージョンを共存できます。

### 公式版インストール(推奨)
公式サイト: https://cloud.r-project.org/
の"Download R for Windows" -> "base"　からダウンロードします([最新版4.2.3](https://cran.r-project.org/bin/windows/base/R-4.2.3-win.exe))。
ダウンロードしたファイルをダブルクリックしてインストールします。

また、別の方法として、コマンドプロンプトを開いてコマンドラインから、パッケージ管理ツール
[`winget`](https://learn.microsoft.com/ja-jp/windows/package-manager/winget/)を用いて、

`winget install RProject.R`

でインストールします。

### Microsoft R Open版のインストール
MicrosoftがIntel Math Kernel Libraryを用いてビルドしたハイパフォーマンス版です。
Intel版のPCで線形計算の性能は向上しますが、現時点ではUTF-8には対応していません。

現在では[バージョン4.0.2](https://mran.blob.core.windows.net/install/mro/4.0.2/Windows/microsoft-r-open-4.0.2.exe)がリリースされています。

公式サイト： https://mran.microsoft.com/open から、[バージョン4.0.2](https://mran.blob.core.windows.net/install/mro/4.0.2/Windows/microsoft-r-open-4.0.2.exe)をダウンロード・インストールする、もしくは以下のコマンドラインでインストールします。

`winget install Microsoft.ROpen`

## R Studioのインストール
Note: Windows版Rのバージョン4.2以降を使用する場合は、その対応を済ませた最新バージョンのインストールをお勧めします。

R StudioはRでのデフォルトの統合開発環境(IDE)です。

公式サイト: https://www.rstudio.com/products/rstudio/ 
から、[Open Source Edition](https://download1.rstudio.org/electron/windows/RStudio-2023.03.0-386.exe)をダウンロード・インストールするか、もしくは、以下のコマンドラインで

`winget install RStudio.RStudio.OpenSource`

でインストールします。
