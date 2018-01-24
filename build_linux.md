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

### Ubuntu 12.04の場合

ビルドする前にコンパイラを`gcc 4.8`にする設定が必要

```shell
add-apt-repository ppa:ubuntu-toolchain-r/test
apt-get update
apt-get install gcc-4.8 g++-4.8
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 20
update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 20
```
