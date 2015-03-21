# LombokSample

## 対象ライブラリ

Lombok

http://projectlombok.org/setup/android.html

## 導入方法

### Gradle

`provided "org.projectlombok:lombok:1.12.6"`

### Plugin

1. Go to File > Settings > Plugins
1. Click on Browse repositories...
1. Search for Lombok Plugin
1. Click on Install plugin
1. Restart Android Studio

## 使用方法

### LombokSample で確認済み

#### @Data

@ToString, @EqualsAndHashCode, @Getter / @Setter, @RequiredArgsConstructor を一気に適用できるアノテーション

ただし、callSuper, includeFieldNames, exclude などのパラメータとは一緒に使用できない。

@Setter は、final でない変数のみに適用される。

全ての getter, setter は public となる。変更したい場合は、AccessLevel を使用する。
#### @Value

@ToString, @EqualsAndHashCode, @Getter, @RequiredArgsConstructor を一気に適用できるアノテーション

全ての変数が private final になる。private final にしたくない場合は、@NonFinal, @PackagePrivate を使用する。

#### @NonNull

変数、コンストラクタやメソッドの引数などに指定可能。

変数に指定した場合、@Setter, @Getter で生成されたメソッドの null チェックが実装される。
コンストラクタやメソッドの引数に指定した場合も同様で、該当の変数に対して、null チェックが実装される。

メソッド自体に指定する事も可能だが、処理が実装されている場合は、何も影響を受けない。

@NonNull を適用した値に null を指定すると、NullPointerException が throw される。
lombok.config を修正することで、IllegalArgumentExcpetion を throw させることも可能。

#### @ToString

指定したクラスの toString() を自動的に生成する。

callSuper で親クラスの toString を含めるかどうか、
includeFiledNames で変数名を含めるかどうか、
exclude で対象外の変数を指定する事が可能。

#### @EqualsAndHashCode

指定したクラスの equals(), hashCode を自動的に生成する。

callSuper で親クラスの変数を対象とするかどうか、
exclude で対象外の変数を指定する事が可能。

#### @NoArgsConstructor

指定したクラスにデフォルトコンストラクタを生成する。

final 指定の変数がある場合は使用不可。

#### @RequiredArgsConstructor

指定したクラスに初期化が必要な変数(final, @NonNull)が引数のコンストラクタを生成する。

#### @AllArgsConstructor

指定したクラスの全ての変数が引数のコンストラクタを生成する。

### LombokSample で未確認

#### val

Android Studio (Plugin) が対応していない。

#### @CleanUp

ローカル変数に指定すると、スコープを抜ける時に自動的に close() を呼び出す。

`@CleanUp("dispose")`

などで、呼び出すメソッドを変更可能。

#### @Getter/@Setter

指定された変数のgetter/setterを生成する。

@Accessors で chain を true にすると、メソッドチェインが可能。
@Accessors で fluent を true にすると、get/set がつかなくなる。

#### @Builder

指定されたクラスのオブジェクトを返却するBuilderクラスを生成する。

#### @SneakyThrows

指定されたメソッド内で throws の宣言なしで、Exception の throw を可能にする。

#### @Synchronized

指定されたメソッドをロックオブジェクト($LOCK)を使用して、ロックする。

`@Synchronized("lock")`

などで、使用するロックオブジェクトを指定する事が可能。

## 参考URL

http://projectlombok.org/features/index.html