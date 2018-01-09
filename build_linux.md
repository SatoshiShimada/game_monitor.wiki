# ビルド方法: Linux

Qtをインストールして  
シェルスクリプト叩くだけでできます

```shell
apt-get install libqt4-core libqt4-dev libqt4-gui qt4-dev-tools
```

```shell
git clone https://github.com/satoshishimada/game_monitor.git
cd game_monitor
./qt_make.sh
ln -s build/GameMonitor ./GameMonitor
```