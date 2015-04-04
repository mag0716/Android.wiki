# OkHttpSample

## 対象ライブラリ

OkHttp

http://square.github.io/okhttp/

## 導入方法

### Gradle

`compile 'com.squareup.okhttp:okhttp:2.3.0'`

## 使用方法

### 同期実行

1. OkHttpClient を生成
2. Request を生成
3. OkHttpClient#newCall で Request を渡す
4. OkHttpClient#execute を実行

### 非同期実行

1. OkHttpClient を生成
2. Request を生成
3. OkHttpClient#newCall で Request を渡す
4. OkHttpClient#enquete を実行
 - Callback#onResponse に成功時の処理
 - Callback#onFailure に失敗時の処理

※ Callback のメソッドはワーカースレッドで実行されるので UI 操作は不可。

### POST API 実行

1. パラメータを生成
2. Request#post にパラメータを渡して、Request を生成
3. OkHttpClient に Request を渡して実行

### Header を設定

* Request#header, Request#headers, Request#addHeader

### 優先順位の変更

* 不可
* どうしてもという場合は、[Retrofit](https://github.com/square/retrofit) を使用する。

### リトライ処理

1. Interceptor を実装したクラスを作成
2. OkHttpClient#interceptors().add で Interceptor を追加

https://github.com/square/okhttp/wiki/Interceptors

* Intercept#intercept 内で複数のリクエストを実行する場合は、application interceptors で行う必要がある

### タイムアウト値

* OkHttpClient#setConnectTimeout
* OkHttpClient#setWriteTimeout
* OkHttpClient#setReadTimeout

### キャッシュ

* OkHttpClient#setCache

## その他

## 参考 URL

https://github.com/square/okhttp/wiki