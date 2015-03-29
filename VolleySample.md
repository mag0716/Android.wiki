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

## 参考URL

* http://techbooster.org/android/hacks/16474/