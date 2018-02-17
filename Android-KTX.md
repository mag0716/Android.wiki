# android-ktx

## animation

* Animator
  * AnimatorListener の指定を楽にする

## content

* Context
  * `withStyledAttribures`:`obtainStyledAttributes`して `TypedArray#recycle`まで呼び出す
* SharePreference
  * `edit`:指定したラムダを実行後、`SharedPreferences.Editor#apply` まで呼び出す

### res  

* TypedArray
  * 指定した値 or 例外を返すので NonNull な値として扱える
  * `use`:指定した関数を呼び出したあとに `TypedArray#recycle` を呼び出す

## database

* SQLiteDatabase, Cursor 周り
* ORMライブラリを使わなければ便利だが、おそらく使わない

## graphics

* Color
  * `compnentN`:分解宣言が可能になった
* Rect, RectF
  * `componentN`:分解宣言が可能になった

### drawable

* Drawable  
  * `toBitmap`:Drawable から Bitmap へ変換

## net

* Uri
  * `toUri`:String から Uri へ変換

## os

* Bundle
  * `bundleOf`:Pair で渡したデータを Bundle に含める
* File
  * `toUri`:File から Uri へ変換
* Handler
  * `postDelayed`:SAM変換を利用してシンプルに記述できる

## text

* SppannableStringBuilder
  * TODO

## time

* 日時の扱いが楽になるが、`@RequiresApi(26)` なのでおそらく使わない

## transition

* Transition
  * TransitionListener の指定を楽にする

## util

* Pair
  * `componentN`:分解宣言が可能に
  * `toAndroidPair`:Kotlin の Pair を Android の Pair に変換
* SparseArray
  * SparseArray の利用が楽になる

## view

* View
  * `updatePadding`:デフォルト値が指定されているので一部のみパディングを変更することもできる
  * `isVisible`, `isGone`:変更するだけで View の表示状態も変更できる
    * 0.1 には含まれていない
* ViewGroup
  * `updateMargins`:デフォルト値が指定されているので一部のみマージンを変更することもできる
