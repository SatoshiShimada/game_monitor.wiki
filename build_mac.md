# ビルド方法: Mac OS

Qtをインストールしてシェルスクリプトを叩くだけで出来ます。

```shell
brew update
brew install qt
```

```shell
git clone https://github.com/satoshishimada/game_monitor.git
cd game_monitor
./qt_make.sh
ln -s build/GameMonitor.app/Contents/MacOS/GameMonitor GameMonitor
```
