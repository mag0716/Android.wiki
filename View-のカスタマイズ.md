# View のカスタマイズ

以下の条件で View のカスタマイズをする方法をまとめる

* 4 系以上を対象
* サードパーティ製のライブラリは使用しない
* 4 以下の端末では無理にマテリアルデザインに準拠させない

## ボタンのカスタマイズ

* デフォルトのボタンの style は `Widget.AppCompat.Button`
* 以下は style の指定によりカスタマイズが容易
  * `background`
  * `textAppearance`
  * `minHeight`, `minWidth`
* ただし、`background` を変更すると、`AppCompatButton` 内で行われている各状態時の色の指定の処理が呼ばれないので、適宜指定する必要があるので注意

### ボタンの色を変更したい

#### `Widget.AppCompat.Button`

* `colorButtonNormal` にカスタマイズしたい色を指定

#### `Widget.AppCompat.Button.Colored`

* `colorAccent` にカスタマイズしたい色を指定
* 非活性時の背景色も同じ(alphaは異なる)にしたい場合は `colorButtonNormal` も指定

### ボタンのテキスト色、サイズを変更したい

### ボタンの形状を変更したい

### ボタンにアイコンを表示させたい