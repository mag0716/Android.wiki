# DaggerSample

## 対象ライブラリ

Dagger

http://square.github.io/dagger/

## ライブラリ使用方法

### シンプルな使用

1. インタフェースを実装
1. インタフェースを implements したクラスを実装
1. @Module を、インタフェースを implements したクラスを提供するクラスに指定
1. @Provide を、@Module を指定したクラス内のメソッド(provideから始まるメソッド名)に指定
1. @Inject を、インジェクトしたい変数に追加
1. ObjectGraph#create -> ObjectGraph#inject を実行

## 参考URL

http://antonioleiva.com/dagger-android-part-2/

http://hajimes.github.io/dagger/

http://kazy.hatenablog.com/entry/2014/01/11/194142