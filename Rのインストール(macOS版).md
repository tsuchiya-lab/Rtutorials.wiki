
# R言語のインストール(MacOS版)

(2023年06月28日更新)

(所要時間約10分)

本稿では、パッケージ管理ソフトHomebrewとR言語、標準IDEのRStudioのインストール方法を解説します。
Homebrewのインストールは必ずしも必要ではありませんが、インストールしていると便利な場合があります。

### Contents

* [Homebrewのインストール](#homebrewのインストール)
* [Rのインストール](#rのインストール)
* [RStudioのインストール](#rstudioのインストール)

## Homebrewのインストール

ターミナルを開いて以下を実行します。

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

最後にインストラクションの2つのコマンドを実行する必要があります。

## Rのインストール

ターミナルを開いて

```bash
brew install r
```

でインストールできます。(ただし、この方法は依存ライブラリのインストールに時間がかかる場合があります)

もしくは、公式サイト: https://cloud.r-project.org/ の"Download R for macOS"から、

* [ARM版(M1/M2) v4.3.1](https://cloud.r-project.org/bin/macosx/big-sur-arm64/base/R-4.3.1-arm64.pkg)
* [Intel版(x86) v4.3.1](https://cloud.r-project.org/bin/macosx/big-sur-x86_64/base/R-4.3.1-x86_64.pkg)

のいずれかをダウンロードしてインストールします。

旧バージョンのリンク

* [ARM版(M1/M2) v4.3.0](https://cloud.r-project.org/bin/macosx/big-sur-arm64/base/R-4.3.0-arm64.pkg)
* [ARM版(M1/M2) v4.2.3](https://cloud.r-project.org/bin/macosx/big-sur-arm64/base/R-4.2.3-arm64.pkg)
* [Intel版(x86) v4.3.0](https://cloud.r-project.org/bin/macosx/big-sur-x86_64/base/R-4.3.0-x86_64.pkg)
* [Intel版(x86) v4.2.3](https://cloud.r-project.org/bin/macosx/base/R-4.2.3.pkg)
<!-- [ARM版バージョン4.2.3  macOS 11+](https://cran.r-project.org/bin/macosx/big-sur-arm64/base/R-4.2.3-arm64.pkg)、 または、[Intel版バージョン4.2.3  macOS 10.13+](https://cran.r-project.org/bin/macosx/base/R-4.2.3.pkg) のいずれかをダウンロードしてインストールします。 -->

## RStudioのインストール

RStudioはRでのデフォルトの統合開発環境(IDE)です。
macOSのバージョンによってインストール方法が異なるので注意してください。

### ARM版(M1/M2)

ターミナルから

```bash
brew install --cask rstudio
```

とインストールするか、

公式サイト: https://www.rstudio.com/products/rstudio/ から
[Open Source Edition 2023.06 macOS 11+](https://download1.rstudio.org/electron/macos/RStudio-2023.06.0-421.dmg)
をダウンロードして、ダウンロードファイルをクリックして開き、その中にあるRStudioのアイコンをApplicationのアイコンにドラッグしてインストールします。
![Rstudioインストール](img/rstudio1.png)

### Intel版(x86)

Intel版のMacは手間がかかる場合があります。

[2022.07 for x86_64](https://s3.amazonaws.com/rstudio-ide-build/desktop/macos/RStudio-2022.07.2-576.dmg) をダウンロードして、ダウンロードファイルをクリックして開き、その中のRStudioのアイコンをApplicationのアイコンにドラッグしてインストールします。

次にFinderから起動してみてエラーが出たときには、次のように対処します

```bash
xattr -d com.apple.quarantine /Applications/RStudio.app/
```

を実行し、
[libssl.1.1.dylib](https://github.com/tsuchiya-lab/Rtutorials/raw/master/libs/libssl.1.1.dylib) と [libcrypto.1.1.dylib](https://github.com/tsuchiya-lab/Rtutorials/raw/master/libs/libcrypto.1.1.dylib) をダウンロードして  `/Applications/RStudio.app/Contents/Frameworks/` にコピーする。

DownloadsフォルダにあるファイルのコピーはターミナルのシェルのカレントディレクトリがDownloadsであるとして、以下のコマンドで実行できます。

```bash
cp libssl.1.1.dylib /Applications/RStudio.app/Contents/Frameworks/
cp libcrypto.1.1.dylib /Applications/RStudio.app/Contents/Frameworks/
```


もしくは、xcode等のコンパイラがインストール済みであれば、以下のコマンドをターミナルで実行して対処できます。

```bash
xattr -d com.apple.quarantine /Applications/RStudio.app/
brew install openssl@1.1
cp /usr/local/opt/openssl@1.1/lib/libssl.1.1.dylib /Applications/RStudio.app/Contents/Frameworks/
cp /usr/local/opt/openssl@1.1/lib/libcrypto.1.1.dylib /Applications/RStudio.app/Contents/Frameworks/
```

上記の方法でインストールできない場合は、以下の古いバージョンで試してみてください。

* [2022.02 for x86_64](https://s3.amazonaws.com/rstudio-ide-build/desktop/macos/RStudio-2022.02.4-500.dmg)
* [2021.09 for x86_64](https://s3.amazonaws.com/rstudio-ide-build/desktop/macos/RStudio-2021.09.4-403.dmg)