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

### Post 実行

### Header を設定

### 優先順位の変更

### リトライ処理

### タイムアウト値

### キャッシュ

## その他

## 参考 URL