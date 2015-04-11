# RetrofitSample

## 対象ライブラリ

[Retrofit](http://square.github.io/retrofit/)

### サンプル作成時のバージョン

* 1.9.0

## 導入方法

### Gradle

`compile 'com.squareup.retrofit:retrofit:1.9.0'`

## 使用方法

### API の宣言

1. API を定義する interface を作成
2. interface を implements したクラスを作成
 1. RestAdapter を build し、API オブジェクトを create する
 2. 1. で定義したメソッドを呼び出す

### GET API の宣言

* interface に宣言したメソッドに、@GET を指定する
* API の URL を動的に変更する場合は、@Path を指定する
* クエリパラメータは @Query, @QueryMap で指定する

```
@GET("/group/{id}/users")
List<User> groupList(@Path("id") int groupId);
```

### POST API の宣言

* interface に宣言したメソッドに、@POST を指定する
* パラメータは、@Body で指定する

```
@POST("/users/new")
void createUser(@Body User user, Callback<User> cb);
```

### 同期実行

* interface に定義するメソッドの戻り値に API が返却する型を指定する

### 非同期実行

* interface に定義するメソッドの戻り値を void にし、引数に Callback<T> を指定する
* interface に定義するメソッドの戻り値に RxJava.Observable<T> を指定する

### Header を設定

* interface に宣言したメソッドに、@Headers を指定する
* interface に宣言したメソッドの引数に @Header を指定する

### 優先順位を変更

* 不可
* [Android Priority Job Queue](https://github.com/path/android-priority-jobqueue) などで実現する

### リトライ処理

[2.0 で簡単に実装できる様になるらしい](https://github.com/square/retrofit/issues/297)

### タイムアウト値

以下のいずれかの方法で設定する(https://github.com/square/retrofit/issues/641#issuecomment-60674680)

* UrlConnectionClient を継承したクラスを作成し、RestAdapter.Builder#setClient で設定する
* OkHttp を使用する

### キャッシュ

* Retrofit には、キャッシュ機構はない
* [実現するためには、OkHttpClient を利用する](https://github.com/square/retrofit/issues/791)

## その他