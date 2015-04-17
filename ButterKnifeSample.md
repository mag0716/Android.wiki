# ButterKnifeSample

## 対象ライブラリ

[ButterKnife](http://jakewharton.github.io/butterknife/)

## サンプル作成時のバージョン

* 6.1.0

## 導入方法

### Gradle

`compile 'com.jakewharton:butterknife:6.1.0'`

## 使用方法

* @InjectView, @InjectViews を View の変数に指定する
* @OnClick などをメソッドに指定する

### Activity

* onCreate で ButterKnife.inject を呼び出す

### Fragment

* onCreateView で ButterKnife.inject を呼び出す

### ListView

* ViewHolder を作成し、ViewHolder のコンストラクタで ButterKnife.inject を呼び出す

### include

* Activity と同じ手法で問題なし

### merge

* Activity と同じ手法で問題なし

## Tips

* @InjectView, @InjectViews を指定する変数は、static, private 以外である必要がある
* @OnClick を複数のメソッドに指定すると、指定したメソッド全てが呼び出される