# ビルド方法: Mac OS

Qtをインストールしてシェルスクリプトを叩くだけで出来ます。

```shell
brew update
brew install qt
```

もしかしたらこうかも  
動いたら編集してもらえると助かります

```shell
brew update -all
brew install cartr/qt4/qt
```

```shell
git clone https://github.com/satoshishimada/game_monitor.git
cd game_monitor
./qt_make.sh
ln -s build/GameMonitor.app/Contents/MacOS/GameMonitor GameMonitor
```
