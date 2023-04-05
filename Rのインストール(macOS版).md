# macOS版Rのインストール

## R言語のインストール

### 公式版インストール

ターミナルを開いて

`brew install r`

でインストールできます。　


もしくは、公式サイト: https://cloud.r-project.org/
の"Download R for macOS"から、
[ARM版バージョン4.2.3  macOS 11+](https://cran.r-project.org/bin/macosx/big-sur-arm64/base/R-4.2.3-arm64.pkg)、 または、[Intel版バージョン4.2.3  macOS 10.13+](https://cran.r-project.org/bin/macosx/base/R-4.2.3.pkg) のいずれかをダウンロードしてインストールします。


## R Studioのインストール

R StudioはRでのデフォルトの統合開発環境(IDE)です。
macOSのバージョンによってインストール方法が異なるので注意してください。

### macOS 11以上
ターミナルで

`brew install --cask rstudio`

でインストールするか、
公式サイト: https://www.rstudio.com/products/rstudio/ から [Open Source Edition 2023.03 macOS 11+](https://download1.rstudio.org/electron/macos/RStudio-2023.03.0-386.dmg) をダウンロードして、ダウンロードファイルをクリックして開き、その中にあるRStudioのアイコンをApplicationのアイコンにドラッグしてインストールします。

### macOS 10

[2022.07 for x86_64](https://s3.amazonaws.com/rstudio-ide-build/desktop/macos/RStudio-2022.07.2-576.dmg) をダウンロードして、ダウンロードファイルをクリックして開き、その中のRStudioのアイコンをApplicationのアイコンにドラッグしてインストールします。

次にFinderから起動してみてエラーが出たときには、以下のコマンドをコンソールで実行して対処します。
* `xattr -d com.apple.quarantine /Applications/RStudio.app/`
* `brew install openssl@1.1`
* `cp /usr/local/opt/openssl@1.1/lib/libssl.1.1.dylib /Applications/RStudio.app/Contents/Frameworks`
* `cp /usr/local/opt/openssl@1.1/lib/libcrypto.1.1.dylib /Applications/RStudio.app/Contents/Frameworks`

