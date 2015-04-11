# RetrofitSample

## 対象ライブラリ

[Retrofit](http://square.github.io/retrofit/)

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

### 優先順位を変更

### リトライ処理

### タイムアウト値

### キャッシュ

## その他