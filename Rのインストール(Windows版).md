# R言語のインストール(Windows版)

(2023年06月28日更新)

(所要時間約10分)

Note 1: Windows版Rは2022年4月22日公開のバージョン4.2より対応文字コードがCP932(Shift-JIS互換)からUTF-8に対応になりました。
**日本語によるテキストマイニング等を行う方はバージョン4.2以降のインストールをお勧めします**。

Note 2: Rは複数のバージョンの共存が可能です。

### Contents

* [公式版Rのインストール](#公式版rのインストール推奨)
* [Microsoft R Openのインストール(Optional)](#microsoft-r-openのインストールoptional)
* [RStudioのインストール](#rstudioのインストール)

## 公式版Rのインストール(推奨)

[公式サイト](https://cloud.r-project.org/)
の"Download R for Windows" -> "base"　から以下の実行ファイルが
ダウンロードできます。

* [最新バージョン v4.3.1](https://cloud.r-project.org/bin/windows/base/R-4.3.1-win.exe)
* [旧バージョン v4.2.3](https://cran.r-project.org/bin/windows/base/R-4.2.3-win.exe)

ダウンロードしたファイルをダブルクリックしてインストールします。

また、別の方法として、コマンドプロンプトを開いてコマンドラインから、パッケージ管理ツール
[`winget`](https://learn.microsoft.com/ja-jp/windows/package-manager/winget/)を用いて、

```cmd
winget install RProject.R
```

でインストールします。

## Microsoft R Openのインストール(Optional)

MicrosoftがIntel Math Kernel Libraryを用いてビルドしたハイパフォーマンス版です。
Intel版のPCで線形計算の性能は向上しますが、現時点では**UTF-8には対応していません**。

現在では[バージョン4.0.2](https://mran.blob.core.windows.net/install/mro/4.0.2/Windows/microsoft-r-open-4.0.2.exe)がリリースされています。

公式サイト： https://mran.microsoft.com/open から、[バージョン4.0.2](https://mran.blob.core.windows.net/install/mro/4.0.2/Windows/microsoft-r-open-4.0.2.exe)をダウンロード・インストールする、もしくは以下のコマンドラインでインストールします。

```cmd
winget install Microsoft.ROpen
```

# RStudioのインストール

Note: Windows版Rのバージョン4.2以降を使用する場合は、その対応を済ませた最新バージョンのインストールをお勧めします。

RStudioはRでのデフォルトの統合開発環境(IDE)です。

[公式サイト](https://www.rstudio.com/products/rstudio/) 
から、

* [最新バージョン v2023.06](https://download1.rstudio.org/electron/windows/RStudio-2023.06.0-421.exe)

をダウンロード・インストールするか、もしくは、以下のコマンドラインで

```cmd
winget install RStudio.RStudio.OpenSource
```

でインストールします。
