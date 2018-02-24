# PopupWindow

PopupWindow が表示される領域を制限できないのか？
-> PopupWindow を表示する位置は画面全体を元に計算されているので無理。PopupWindow の高さ自体を変更するか、PopupWindow を継承して、計算処理を変更するしかない

## PopupWindow の表示位置判定はどこでやっているのか？

https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/widget/PopupWindow.java#1263

```
        final boolean aboveAnchor = findDropDownPosition(anchor, p, xoff, yoff,
                p.width, p.height, gravity, mAllowScrollingAnchorParent);
        updateAboveAnchor(aboveAnchor);
        p.accessibilityIdOfAnchor = (anchor != null) ? anchor.getAccessibilityViewId() : -1;
````

で、anchor の上下どちらに表示するかを決定する。
`findDropDownPosition` では以下の流れで、PopupWindow のサイズ、表示位置、anchor のスクロール位置を決定する

### `findDropDownPosition` の流れ

* anchor のサイズを取得
* anchor に重ねるならオフセットから anchor の高さを引く
* anchor の左下に配置し、オフセットを加える
  * アプリの表示領域取得
  * 画面の表示領域取得
  * アプリの表示領域と画面の表示領域から描画領域を計算する
* 表示位置が anchor の右側の場合に表示位置を調整する
* サイズ変更なしで表示可能かを確認(`tryFitVertical`, `tryFitHorizontal`)
* 表示が不可能だったら
  * anchor のスクロール位置を取得
    * スクロールが許可されていたら、PopupWindow が収まるように、anchor のスクロール位置を変える
  * PopupWindow 自体をリサイズする
* PopupWindow の上端と描画領域を比較し、anchor より上にあるかどうかを返却する

## PopupWindow の高さはどうやって計算されているのか？

* まず、PopupWindow に表示する View がスクロール可能でなければ、その View が利用される
* スクロール可能であれば、表示対象領域に収まるようにリサイズされる

## その他、調査中に知った API

* `View#getLocationOnScreen` : 画面上での View の位置を返却する
* [WindowManagerGlobal](https://android.googlesource.com/platform/frameworks/base/+/0e40462e11d27eb859b829b112cecb8c6f0d7afb/core/java/android/view/WindowManagerGlobal.java)
  * 内部からしか呼ばれない
  * system window manager との通信を提供する
* [WindowManagerGlobal#getWindowView](https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/view/WindowManagerGlobal.java#254)
  * 渡した windowToken を保持している View を返却する
* `View#getApplicationWindowToken`
  * View がアタッチされている Window のユニークトークン