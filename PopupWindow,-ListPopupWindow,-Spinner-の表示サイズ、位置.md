# PopupWindow, ListPopupWindow, Spinner の表示サイズ、位置

## 調査目的

* Spinner などで表示項目数が多くなると画面の一番下まで表示される。PopupWindow の表示領域を制限して、PopupView 外をタップしやすくしたい。

## 現時点の調査状況

* 打つ手なし
* Spinner の表示位置、サイズ計算処理も ListPopupWindow が担っている
* ソフトウェアキーボードの分だけ表示サイズが変わるので、そのあたりのサイズ計算処理を調査する

## PopupWindow

### PopupWindow の表示位置判定はどこでやっているのか？

https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/widget/PopupWindow.java#1263

```
        final boolean aboveAnchor = findDropDownPosition(anchor, p, xoff, yoff,
                p.width, p.height, gravity, mAllowScrollingAnchorParent);
        updateAboveAnchor(aboveAnchor);
        p.accessibilityIdOfAnchor = (anchor != null) ? anchor.getAccessibilityViewId() : -1;
````

で、anchor の上下どちらに表示するかを決定する。
`findDropDownPosition` では以下の流れで、PopupWindow のサイズ、表示位置、anchor のスクロール位置を決定する

#### `findDropDownPosition` の流れ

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

### PopupWindow の高さはどうやって計算されているのか？

* まず、PopupWindow に表示する View がスクロール可能でなければ、その View が利用される
* スクロール可能であれば、表示対象領域に収まるようにリサイズされる

## ListPopupWindow

* https://android.googlesource.com/platform/frameworks/support/+/refs/heads/master/v7/appcompat/src/main/java/android/support/v7/widget/ListPopupWindow.java

### 実際の動作

* anchor View の位置から anchor の上下の領域の内、サイズが大きい方の位置に表示する
* そのサイズが ListPopupWindow よりも大きければそのまま表示
* 小さければ、リサイズして表示
 * anchor View の下側に表示する場合は、anchor View に重なっても、ListPopupWindow の高さを大きくしている

### 調査結果

* リストの高さは `ListView#measureHeightOfChildren` で計算されている
* 表示位置は PopupWindow に任せている
* 画面下部まで表示しないようにするには
    * `ListView#measureHeightOfChildren` で渡す maxHeight から表示不可領域のサイズを引ければ可能
        * `setPromptView` で設定する View を高さのある透明な View にしたら？ -> List 内に含まれるので不可

#### 表示処理

* `ListPopupWindow#show`
  * `buildDropDown` で高さを計算
  * ソフトウェアキーが出てなかったら anchor View のスクロールを許可する
  * ListPopupWindow が表示中
    * サイズを設定し直す
    * `PopupWindow#update` で更新
  * ListPopupWindow が非表示中
    * 幅を計算
      * `wrap_content` だったら anchor View の幅と同じにする
    * 高さを計算
      * `wrap_content` だったら、計算済みの高さを利用
    * ListPopupWindow のサイズを設定
    * `PopupWindow#setClipToScreenEnabled` で切り取りを可能にする
    * `PopupWindow#showAsDropDown` で表示する
    * リストの選択位置は未設定にする

##### サイズ計算

* `buildDropDown`
  * `DropDownList` が未生成
    * `DropDownList` を生成、初期化
      * Adapter を設定
    * `setPromptView` で View が設定されていたら
      * 適切な位置に View を add 
      * サイズを計算
  * `DropDownList` が生成済み
    * `setPromptView` で設定した View の高さを取得
  * background を取得し、padding を取得
  * `PopupWindow#getMaxAvailableHeight` で最大の高さを取得
  * DropDownView を常に表示 or 高さが `match_parent` だったら最大の高さ + padding を返却
  * リストのコンテンツの高さを `DropDownList#measureHeightOfChildren` で取得
  * サイズが 0 より大きかったら、padding を加える
  * リストのコンテンツと `setPromptView` で設定した View の高さを返却

##### `PopupWindow#getMaxAvailableHeight`

* anchor View の root View を取得
* ソフトウェアキーボードを除いた、Window の矩形を取得
* anchor に重ねてよい場合
  * 画面下部までの距離を画面端 - anchor View の top - offsetとする
* anchor に重ねるのが不可の場合
  * 画面下部までの距離を画面端 - anchor View の bottom - offset とする
* 画面上部までの距離を計算
* 画面上部、下部までで大きい方の高さからパディングを引いた距離を表示可能な高さとして返却する

##### `DropDownList#measureHeightOfChildren`

* `ListView#measureHeightOfChildren`
  * 各セルの高さを順に計算する
  * 引数で渡した maxHeight を超えたら
    * 引数で渡された最小のセル数を超えていたら、今まで足したセルの高さを返却
    * 引数で渡された最小のセル数を超えていなかったら、maxHeight を返却
  * maxHeight を超えなかったら、全てのセルの高さを足した値を返却する

###### ListPopupWindow では disallowPartialChildPosition は何？

* `final int listContent = mDropDownList.measureHeightOfChildren(childWidthSpec, 0, DropDownListView.NO_POSITION, maxHeight - otherHeights, -1);` なので必ず -1
    * セルが途中で切れる可能性はあるが、表示可能高さの最大値が適用される

## Spinner

* https://android.googlesource.com/platform/frameworks/base/+/refs/heads/master/core/java/android/widget/Spinner.java

### 実際の動作

#### `overlapAnchor="true"`

* anchor View の上下のサイズは見るが、anchor View の下側の領域がある一定サイズよりも大きければ、anchor View に重ねて、リサイズせずに表示する
* anchor View の下側の領域がある一定サイズ(セル3つ分？)以下になったら、anchor View の上側に表示
* anchor View の位置によっては、ListPopupWindow がリサイズされるが、リサイズされる量が ListPopupWindow と比べて小さく、どういう条件でリサイズされるのかがよく分からない

#### `overlapAnchor="false"`

* ListPopupWindow 単体での動作とほぼ同じ

### 調査結果

* サイズ、表示位置の計算などは `ListPopupWindow` に任せている

#### 表示処理

* `Spinner#performClick`

##### `SpinnerPopup#show`

* `computeContentWidth` でコンテンツの幅を計算
* `LisPopupWindow#show` を呼び出す
* `ListView` を取得し、ChoiceMode などを設定
* anchor View が消えた場合の、再表示処理の設定
