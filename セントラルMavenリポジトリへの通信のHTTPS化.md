* 2020/1/15から、セントラルMavenリポジトリがHTTPS通信のみ受け付けるようになったため、HTTP通信で接続するとエラーになるようになった。
* 古いEcliplseの場合、ライブラリとプラグインのリポジトリをHTTPSで接続するようにPOMに設定しないと、ビルドに失敗する
* 新しいEclipseの場合、何もしなくてもHTTPSで接続してくれるため、ビルドに成功する

参考
* [2020/1/15 から Maven の Central Repository が HTTPS になってハマったよ！](https://qiita.com/seaweeds/items/45b026293a38f6001d6f)
* [SpringMVCの散歩道](https://qiita.com/yoshi389111/items/34d1ceeff000d41ee44e)