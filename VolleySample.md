# VolleySample

## 対象ライブラリ

Volley

https://github.com/mcxiaoke/android-volley

## 導入方法

### Gradle

```
compile 'com.mcxiaoke.volley:library:1.0.+'
// or 
compile 'com.mcxiaoke.volley:library:1.0.+@aar'
```

## 使用方法

### API の実行

1. API の Request を生成する
2. RequestQueue を生成する
 - API が成功した場合、Response.Listener<T> が呼び出される
 - API が失敗した場合、Response.ErrorListener が呼び出される
3. RequestQueue に Request を add する

#### POST 実行

* Request 生成時に、パラメータとして渡す
* Request の getParams を override する

#### Header を設定

* Request の getHeaders を override する

#### 優先順位の変更

Request を継承したクラスを実装し、getPriority で優先順位を返却する。

#### リトライ処理

Request#setRetryPolicy を呼び出す。

DefaultRetryPolicy が使用可能。

#### タイムアウト値の変更

デフォルトでは、2500[msec] になっているので、
DefaultRetryPolicy のコンストラクタに渡すタイムアウト値を変更する。

#### キャッシュ

Volley.newRequestQueue を使用して、RequestQueue を生成すると、
ディスクキャッシュが自動的に行われる。

キャッシュの有効期限は、サーバによって設定された値を、Header(cache-hit-expired) から取得している。

キャッシュが不要な場合は、NoCache を RequestQueue 生成時に指定する。

### 画像の取得、表示

1. NetworkImageView を配置する
2. ImageLoader に RequestQueue, ImageChache を渡し、生成する
3. NetworkImageView#setImageUrl を URL, ImageLoader を渡して、呼び出す

#### 画像のキャッシュ

##### メモリキャッシュ

ImageCache を実装したクラスで行う。
ImageCache 内では、ディスクキャッシュは実行してはならない。

```
/**
 * Simple cache adapter interface. If provided to the ImageLoader, it
 * will be used as an L1 cache before dispatch to Volley. Implementations
 * must not block. Implementation with an LruCache is recommended.
 */
public interface ImageCache {
    public Bitmap getBitmap(String url);
    public void putBitmap(String url, Bitmap bitmap);
}
```
##### ディスクキャッシュ

Volley.newRequestQueue 内で、DiskBasedCached を渡しているので、
自動的にディスクキャッシュ(最大5MB)が行われる。

カスタマイズが必要な場合は、DiskBasedCache を継承したクラスを実装し、RequestQueue に渡す。

### その他

#### デバッグログ

`adb shell setprop log.tag.Volley VERBOSE`

## 参考URL

* http://techbooster.org/android/hacks/16474/
* http://qiita.com/kuchinashi_r/items/e664c17ef2144b5f8148