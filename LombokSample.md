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

### @Data

@ToString, @EqualsAndHashCode, @Getter / @Setter, @RequiredArgsConstructor を一気に適用できるアノテーション

ただし、callSuper, includeFieldNames, exclude などのパラメータとは一緒に使用できない。

@Setter は、final でない変数のみに適用される。

全ての getter, setter は public となる。変更したい場合は、AccessLevel を使用する。
### @Value

@ToString, @EqualsAndHashCode, @Getter, @RequiredArgsConstructor を一気に適用できるアノテーション

全ての変数が private final になる。private final にしたくない場合は、@NonFinal, @PackagePrivate を使用する。

### val

Android Studio (Plugin) が対応していない。

## 参考URL

http://projectlombok.org/features/index.html