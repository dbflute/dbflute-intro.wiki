# 概要

decommentのメンテナンスする人が dbflute-runtime や dbflute-engine を修正したときに、UnitTestだけではなくデプロイした環境で動作確認ができるように。

jfluteはフルメンテのフローをやっているが、introコミッターが一部で良い。なのでその一部をできるように。


# 基本構成を事前に構築

## Java8が入ってること

OpenJDKのJava8が良いと思う。(jfluteがそうなので)

## デプロイ用のテストプロジェクト

以下のようなディレクトリ構成になるように git clone すること。
(相対ディレクトリでコピーなどをするので、正確に)
```
[workspace]
 |
 |-dbflute-core
 |  |-dbflute-engine
 |  |-dbflute-runtime
 |
 |-dbflute-test-active-dockside
 |-dbflute-test-active-hangar
```

https://github.com/dbflute/dbflute-core
https://github.com/dbflute-test/dbflute-test-active-dockside
https://github.com/dbflute-test/dbflute-test-active-hangar



# DBFlute Runtime を修正した時の手順

(Runtime と Engine を両方修正しているケースもこちらでOK)


## 1. dbflute-runtime/pom.xml にて、バージョンを x.x.x-trial-SNAPSHOT にする。
```
<version>1.3.0</version>
　↓
<version>1.3.0-trial-SNAPSHOT</version>
```


## 2. dbflute-engine/build.xml にて、EngineとRuntimeのbuildバージョンに -trial-SNAPSHOT を付ける。
```
<property name="version" value="1.3.0" />
<property name="build.version" value="${version}" />
<property name="runtime.version" value="1.3.0" />
<property name="runtime.build.version" value="${runtime.version}" />
　↓
<property name="version" value="1.3.0" />
<property name="build.version" value="${version}-trial-SNAPSHOT" /> // ここ！
<property name="runtime.version" value="1.3.0" />
<property name="runtime.build.version" value="${runtime.version}-trial-SNAPSHOT" /> // ここ！
```
注: 両方とも、"buildバージョン" の方に付与すること。


## 3. dbflute-engine/deploy-script/runtime-local-trial-deploy.sh を実行する。
```
...$ cd (略)/deploy-script
...$ sh runtime-local-trial-deploy.sh 
```
注: shファイルの場所にcdして実行すること。そこからの相対パスを前提としている。


## 4. dbflute-engine/deploy-script/quick-dist-deploy.sh を実行する。
```
...$ cd (略)/deploy-script
...$ sh quick-dist-deploy.sh
```

すると、DBFlute Engineがビルドされ、dockside/hangarプロジェクトに新しいDBFlute Engineが反映され...

かつ、それぞれ自動生成処理 (regenerate) まで実行される。


## 5. あとはお試し
dockside と hangar で、ローカルで修正した DBFlute Runtime が反映されてるのであれこれやる。



# DBFlute Engine を修正した時の手順

## 1. dbflute-engine/build.xml にて、Engineのbuildバージョンに -trial-SNAPSHOT を付ける。
```
<property name="version" value="1.3.0" />
<property name="build.version" value="${version}" />
　↓
<property name="version" value="1.3.0" />
<property name="build.version" value="${version}-trial-SNAPSHOT" /> // ここ！
```
注: "buildバージョン" の方に付与すること。

## 2. dbflute-engine/deploy-script/quick-dist-deploy.sh を実行する。
```
...$ cd (略)/deploy-script
...$ sh quick-dist-deploy.sh
```

すると、DBFlute Engineがビルドされ、dockside/hangarプロジェクトに新しいDBFlute Engineが反映され...

かつ、それぞれ自動生成処理 (regenerate) まで実行される。

## 3. あとはお試し
dockside と hangar で、ローカルで修正した DBFlute Engine が反映されてるのであれこれやる。



# 後片付け

試しが終わったら、一時的に修正した設定ファイルやgit修正ファイルになっているjarファイルをrevert。

自分の修正をrevertしないように注意。自分の修正はもろもろコミットしてgit的に綺麗にしてからやった方がいいかな。

そうすれば、とにかくgit修正ファイルになってるものは全部revertしていいという感じになるので。



# 補足

すごく厳密には、ローカルで閉じる話だから "-trial-SNAPSHOT" とか付けなくてもいいっちゃいいんだけど...
なにかローカルであれこれやって混在してややこしくなったときに目印になるので、みんなにやってもらうときは付けてもらったほうがいいかなと思って。