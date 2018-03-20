# android-ktx

調査バージョン:0.2

## animation

* Animator
  * AnimatorListener の指定を楽にする
    * 引数のデフォルト値が指定されているので不要なメソッドを指定しなくて良い

## content

* Context
  * `withStyledAttribures`:`obtainStyledAttributes`して `TypedArray#recycle`まで呼び出す
* SharePreference
  * README にかいてあるやつ
  * `edit`:指定したラムダを実行後、`SharedPreferences.Editor#apply` まで呼び出す
  * 引数に `true` を指定すれば、`apply` だけでなく`commit` が呼ばれる

### res

* TypedArray
  * 指定した値 or 例外を返すので NonNull な値として扱える
  * `use`:指定した関数を呼び出したあとに `TypedArray#recycle` を呼び出す

## database

* SQLiteDatabase, Cursor 周り
* ORMライブラリを使わなければ便利だが、おそらく使わない

## graphics

* Color
  * `compnentN`:API 26 以上だが、分解宣言が可能になった
  * `String#toColorInt` で文字列から `Int` に変換する
    * `Color#parseColor` が使用される
* Rect, RectF
  * `componentN`:分解宣言が可能になった

### drawable

* Drawable
  * `toBitmap`:Drawable から Bitmap へ変換

## net

* Uri
  * `toUri`:String から Uri へ変換
    * README に書いてあるやつ

## os

* Bundle
  * `bundleOf`:Pair で渡したデータを Bundle に含める
* File
  * `toUri`:File から Uri へ変換
* Handler
  * `postDelayed`:SAM変換を利用してシンプルに記述できる

## text

* SannableString
  * `toSpannable` で文字列から `Spannable` へ変換できる
  * `+`, `-` operator で操作できる
* SpannableStringBuilder
  * SpanedString の生成が StyleSpan を使わず直感的に実装できる
* String
  * `htmlEncode` で html エンコードした文字列に変換する

## time

* 日時の扱いが楽になるが、`@RequiresApi(26)` なのでおそらく使わない
  * 0.2 で deprecated になって、1.0 で削除予定(master では削除済み)

## transition

* Transition
  * TransitionListener の指定を楽にする
    * 引数のデフォルト値が指定されているので不要なメソッドを指定しなくて良い

## util

* Pair
  * `componentN`:分解宣言が可能に
  * `toAndroidPair`:Kotlin の Pair を Android の Pair に変換
* SparseArray
  * SparseArray の利用が楽になる
    * `size`
    * `[]` でのアクセス
    * `+` での結合
    * `getOrDefault`, `getOrElse`
    * `isEmpty`, `isNotEmpty`

## view

* View
  * `updatePadding`:デフォルト値が指定されているので一部のみパディングを変更することもできる
  * `isVisible`, `isGone`:変更するだけで View の表示状態も変更できる
    * 0.1 には含まれていない
* ViewGroup
  * `updateMargins`:デフォルト値が指定されているので一部のみマージンを変更することもできる
  * `updateLayouParams`:設定済みの LayoutParams を変更して再セットするのが楽になる
* Menu
  * Menu の利用が楽になる
    * `[]` でのアクセス
    * `isEmpty`, `isNotEmpty`
    * `forEach`, `forEachIndexed` でのアクセス

## 気になった PR

* https://github.com/android/android-ktx/pull/201
  * ORMライブラリの利用が推奨されるので、SQLite, Curosr はこれ以上拡張されないかも
* https://github.com/android/android-ktx/pull/238
  * `bundleOf` をタイプセーフにする -> Lint でチェック
* https://github.com/android/android-ktx/pull/289
  * `Log` の拡張