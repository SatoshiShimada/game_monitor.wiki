# ビルド方法: Windows

(Windows 7でのビルドは確認済み)

README参考  
手元にWindows環境がないのでどなたか編集してもらえると助かります

## 参考

[install Qt on Windows](http://peanutice.hatenablog.com/entry/2016/03/19/%EF%BC%88Windows%EF%BC%89Qt%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)

1. Qt 4.8とVisual Studioをインストールする  
2. Developer Command Prompt windowを開く  
3. スタートメニューから開けるらしい  
4. ビルドする(以下の手順のどっちか)  
4.1 Developer Command Prompt windowで`qt_make.bat`を実行  
4.2 `CMakeLists.txt`を使ってVisual Studioのプロジェクトを作成する  
