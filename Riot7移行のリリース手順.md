# Riot7移行のリリース手順

このドキュメントは、DBFlute Intro の Riot7 移行完了後に、リリースできる状態まで持っていくための手順書。

目的は以下です。

- 通常開発と通常リリースで使うフロントエンドを `frontend/` に一本化する
- 旧 Riot3 資産を `develop` と `master` から削除する
- 次バージョンを `master` から正式リリースする

## ブランチ方針

- `develop`: 通常開発ブランチ
- `master`: リリース用ブランチ
- Riot7 移行後、Riot3 資産は `develop` にも `master` にも残さない
- Riot3 系の hotfix が必要になった場合だけ、既存リリースタグから `maintenance/0.6.x` のようなブランチを切る

## タグ方針

タグは2種類ある。

### `riot3-final`

Riot3削除前の状態を残すための参照用タグ。

これはリリースタグではない。

打つ場所は、以下を満たす `develop` 上のコミット。

- Riot7移行は完了している
- Riot3資産はまだ残っている
- Riot3資産削除PRはまだ入っていない

コマンド:

```sh
git switch develop
git pull
git tag riot3-final
git push origin riot3-final
```

確認:

```sh
git show --no-patch --decorate riot3-final
```

あとから Riot3 の状態を参照したいだけなら:

```sh
git switch --detach riot3-final
```

作業ブランチが必要なら:

```sh
git switch -c maintenance/riot3 riot3-final
```

### `dbflute-intro-x.y.z`

実際のリリースタグ。

これは `master` 上のリリースコミットに打つ。

例:

```sh
git switch master
git pull
git tag dbflute-intro-0.7.0
git push origin dbflute-intro-0.7.0
```

確認:

```sh
git show --no-patch --decorate dbflute-intro-0.7.0
```

## 全体フロー

1. Riot7移行作業を完全に完成させる
2. Riot7移行PRを `develop` にマージする
3. `develop` 上で `riot3-final` タグを打つ
4. releaseフロー更新PRを `develop` にマージする
5. Riot3資産削除PRを `develop` にマージする
6. `develop` でわいわい動作確認する（８割型動作確認）
7. version bump PRを `develop` にマージする
7.5. 最終確認しよう！わいわい動作（残り1-2割）
8. `develop` を `master` にマージする
9. `master` 上で `dbflute-intro-x.y.z` タグを打つ
10. GitHub Release を公開する
11. Docker image を公開する
12. public.properties を更新する
13. ドキュメントを更新する
14. リリース通知を送る

## 1. Riot7移行作業を完成させる

まずアプリ移行作業を完了させる。

この時点では、リポジトリに以下が両方存在していてよい。

- 旧 Riot3: `src/static`
- 新 Riot7: `frontend/src/static`

## 2. Riot7移行PRを `develop` にマージする

## 3. `riot3-final` タグを打つ

Riot7移行PRを `develop` にマージした直後に打つ。

このタイミングでは、releaseフロー更新PRも Riot3資産削除PRもまだ入れない。

```sh
git switch develop
git pull
git tag riot3-final
git push origin riot3-final
```

確認:

```sh
git show --no-patch --decorate riot3-final
```

## 4. releaseフロー更新PR

`develop` から作業ブランチを切る。

```sh
git switch develop
git pull
git switch -c feature/riot7-release-flow
```

### 目的

正式な release タスクで、Riot7 の `frontend/` を使うようにする。

現状:

```text
release
  -> npm_run_build
  -> src/static を dist にコピー
  -> build/libs/dbflute-intro.jar

releaseWithRiotV6
  -> buildFrontend
  -> frontend-build.sh
  -> frontend/src/static と frontend/dist/main.js を dist にコピー
  -> build/libs/dbflute-intro.jar
```

移行後:

```text
release
  -> buildFrontend
  -> frontend-build.sh
  -> frontend/ を使って dist を作る
  -> build/libs/dbflute-intro.jar
```

### 変更するファイル

```text
build.gradle
gradle/gradlePlugin/frontend.gradle
```

### `build.gradle` でやること

旧 `release` タスクを削除する。

旧 `release` は `npm_run_build` に依存しているもの。

`releaseWithRiotV6` を `release` にrenameする。

最終形:

```gradle
task release(dependsOn: ['build', 'manifest', 'cacheKey', 'buildFrontend']) {
    tasks['build'].mustRunAfter('buildFrontend')
    tasks['build'].mustRunAfter('manifest')
    tasks['build'].mustRunAfter('cacheKey')
}
```

### `gradle/gradlePlugin/frontend.gradle` でやること

削除する:

```text
copyStaticResource
npm_run_build
```

残す:

```text
manifest
cacheKey
cleanDist
buildFrontend
```

### このPRではやらないこと

- Riot3資産はまだ消さない
- root `package.json` はまだ消さない

### ローカル確認

```sh
./gradlew release
```

期待結果:

```text
BUILD SUCCESSFUL
build/libs/dbflute-intro.jar が存在する
```

jar に必要なファイルが入っているか確認:

```sh
jar tf build/libs/dbflute-intro.jar | grep -E 'index.html|main.js|manifest.json|cacheKey.json'
```

最低限、以下が出ること:

```text
index.html
main.js
manifest.json
cacheKey.json
```

動作確認：

```sh
java -jar build/libs/dbflute-intro.jar
```
ブラウザで開いて動作することを確認する


コミット:

```sh
git status
git add build.gradle gradle/gradlePlugin/frontend.gradle
git commit -m "Switch release task to Riot7 frontend"
git push origin feature/riot7-release-flow
```

PRの向き:

```text
feature/riot7-release-flow -> develop
```
レビューとCIが通ったらマージする。

## 5. Riot3資産削除PR

releaseフロー更新PRをマージした後、`develop` から作業ブランチを切る。

```sh
git switch develop
git pull
git switch -c feature/remove-riot3-assets
```

### 目的

Riot3資産と旧 root frontend tooling を削除し、`frontend/` を唯一のフロントエンドにする。

### 削除するもの

旧 Riot3 フロント本体:

```text
src/static
```

旧 root frontend tooling:

```text
package.json
package-lock.json
webpack.config.js
```

旧 Gradle root npm support:

```text
build.gradle: com.moowork.node plugin
build.gradle: versions.node
gradle/gradlePlugin/frontend.gradle: node { ... }
gradle/gradlePlugin/frontend.gradle: upgradePackageDependencies
```

これらは root `package.json` と root `node_modules` 前提の仕組みなので、root frontend tooling 削除と同じPRで消す。

root Riot3 ESLint 設定:

```text
.eslintrc.json
```

root `.eslintrc.json` は `.tag` と旧 root webpack / eslint-loader 前提の設定なので、Riot3資産削除PRで消す。

CircleCI の未使用 npm cache command:

```text
restore-npm
save-npm
```

これらは現在 job から呼ばれておらず、root `package.json` を checksum している。root `package.json` 削除後に残す意味がないので消す。

探す文字列:

```yaml
checksum "package.json"
```

### 更新するもの

README類:

```text
README.md
frontend/README.md
```

`README.md` の compile 手順。

旧:

```text
install node v8.x.x
repository root で npm ci
```

新:

```text
install Node.js 16.15.0 or compatible version
cd frontend
npm install
```

`README.md` の boot 手順。

旧:

```text
npm start
```

新:

```text
cd frontend
npm start
```

`README.md` の frontend 構成図。

旧:

```text
src/static/app/**/*.tag
```

新:

```text
frontend/src/static/app
```

`README.md` の Release Engineering。

旧:

```text
Increment version at build.gradle and package.json
upload "intro.jar"
```

新:

```text
Increment version at build.gradle and frontend/package.json.
Update frontend/package-lock.json.
Upload build/libs/dbflute-intro.jar.
```

`frontend/README.md` から Riot3 用 VS Code 拡張の説明を削除する。

削除する記述:

```text
Riot-Tag ... Riot3 の.tag タグのシンタックスハイライト
```

### 削除しないもの

Riot7 フロント資産:

```text
frontend/src/static
frontend/package.json
frontend/package-lock.json
frontend/webpack.config.js
frontend/.eslintrc.json
frontend/tsconfig.json
frontend/jest.config.js
frontend-build.sh
```

`.gitignore` の以下も残す:

```text
node_modules/
dist/
```

### ローカル確認

フロント:

```sh
cd frontend
npm install
npm run test
npm run build
cd ..
```

バックエンド:

```sh
./gradlew test
```

release jar:

```sh
./gradlew release
```

jar の中身:

```sh
jar tf build/libs/dbflute-intro.jar | grep -E 'index.html|main.js|manifest.json|cacheKey.json'
```

jar 起動:

```sh
java -jar build/libs/dbflute-intro.jar
```

ブラウザで主要画面を確認する。

コミット:

```sh
git status
git add .
git commit -m "Remove Riot3 frontend assets"
git push origin feature/remove-riot3-assets
```

PRの向き:

```text
feature/remove-riot3-assets -> develop
```

レビューとCIが通ったらマージする。

## 6. `develop` で動作確認する

releaseフロー更新PRと Riot3資産削除PRが `develop` に入った後、`develop` を確認する。

```sh
git switch develop
git pull
```

実行:

```sh
cd frontend
npm install
npm run test
npm run build
cd ..
./gradlew test
./gradlew release
```

jar の中身:

```sh
jar tf build/libs/dbflute-intro.jar | grep -E 'index.html|main.js|manifest.json|cacheKey.json'
```

jar 起動:

```sh
java -jar build/libs/dbflute-intro.jar
```

ブラウザ確認:

- top page が開く
- main page が表示される
- client list が表示される
- client creation flow が動く
- migrated client pages が表示される
- logs page が表示される
- replace schema flow が表示される
- schema sync check flow が表示される
- schema policy check flow が表示される
- database info page が表示される
- 通常操作で browser console error が出ない
- などなど

確認後、jar のプロセスを止める。

## 7. version bump PR

確認済みの `develop` から作業ブランチを切る。

```sh
git switch develop
git pull
git switch -c release/bump-0.7.0
```

更新するファイル:

```text
build.gradle
frontend/package.json
frontend/package-lock.json
```

例:

```text
0.7.0
```

`frontend/package.json` を更新したら、`frontend/package-lock.json` も更新する。

例:

```sh
cd frontend
npm install
cd ..
```

確認:

```sh
rg -n '"version": "0.7.0"|version = '\''0.7.0'\''' build.gradle frontend/package.json frontend/package-lock.json
```

release build:

```sh
./gradlew release
```

コミット:

```sh
git status
git add build.gradle frontend/package.json frontend/package-lock.json
git commit -m "Bump version to 0.7.0"
git push origin release/bump-0.7.0
```

PRの向き:

```text
release/bump-0.7.0 -> develop
```

レビューとCIが通ったらマージする。

## 8. `develop` を `master` にマージする

version bump PR マージ後、`develop` を `master` にマージする。

```sh
git switch master
git pull
git merge --no-ff develop
```

conflict が出たら解消する。

最終確認:

```sh
cd frontend
npm install
npm run test
cd ..
./gradlew test
./gradlew release
```

push:

```sh
git push origin master
```

## 9. リリースタグを打つ

`master` 上で release tag を作る。

例:

```sh
git switch master
git pull
git tag dbflute-intro-0.7.0
git push origin dbflute-intro-0.7.0
```

確認:

```sh
git show --no-patch --decorate dbflute-intro-0.7.0
```

## 10. GitHub Release を公開する

GitHub Releases を開く。

```text
https://github.com/dbflute/dbflute-intro/releases
```

対象タグ:

```text
dbflute-intro-0.7.0
```

アップロードするファイル:

```text
build/libs/dbflute-intro.jar
```

成果物名は以下。

```text
dbflute-intro.jar
```

`intro.jar` にはリネームしない。

GitHub Release を publish する。

## 11. public.properties を更新する

更新対象:

```text
https://github.com/dbflute/dbflute.github.io/blob/master/meta/public.properties
```

設定例:

```properties
intro.latest.version = 0.7.0
intro.download.url = https://github.com/dbflute/dbflute-intro/releases/download/dbflute-intro-0.7.0/dbflute-intro.jar
```

そのリポジトリの通常手順で commit / publish する。

## 12. Docker image を公開する

`build/libs/dbflute-intro.jar` が存在する状態で実行する。

build:

```sh
sh docker-build.sh
```

push:

```sh
sh docker-push.sh 0.7.0
```

pushされるタグ:

```text
dbflute/dbflute-intro:0.7.0
dbflute/dbflute-intro:latest
```

必要なら Docker Hub の説明を更新する。

```text
https://hub.docker.com/repository/docker/dbflute/dbflute-intro
```

## 13. ドキュメントを更新する

dbflute-document の Intro ページにリリース情報を書く。

```text
https://github.com/dbflute/dbflute-document/blob/master/web/ja/manual/function/generator/intro/index.html
```

そのリポジトリの通常手順で deploy する。

## 14. リリース通知を送る

GitHub Release、Docker image、public.properties、ドキュメント更新が終わってから通知する。

通知先:

- DBFlute mailing list
- DBFlute Slack

通知に含める内容:

- リリースバージョン
- GitHub Release URL
- Riot7移行の説明
- 互換性の注意点
- Docker image tag

## Riot3 hotfix 方針

Riot7リリース後、通常修正は Riot7 系に入れる。

Riot3 系でバグが見つかっても、原則は Riot7 へのアップデートを案内する。

Riot3 系の maintenance release を作るのは、以下のような重大問題に限定する。

- アプリが起動できない
- データ破壊またはデータ消失につながる
- 重大なセキュリティ問題

Riot3 hotfix が必要な場合は、`develop` や `master` からではなく、実際のリリースタグからブランチを切る。

例:

```sh
git switch -c maintenance/0.6.x dbflute-intro-0.6.0
```

修正後、`0.6.1` に bump して tag を打つ。

```sh
git tag dbflute-intro-0.6.1
git push origin dbflute-intro-0.6.1
```

`0.7.x` が推奨最新版である限り、`intro.latest.version` は `0.6.1` に戻さない。

## 最終チェックリスト

リリース完了宣言前に確認する。

- [ ] Riot7移行が完了している
- [ ] `develop` に `riot3-final` タグがある
- [ ] `./gradlew release` が `frontend/` を使う
- [ ] 旧 `npm_run_build` が消えている
- [ ] 旧 `copyStaticResource` が消えている
- [ ] Riot3資産が `develop` から消えている
- [ ] Riot3資産が `master` から消えている
- [ ] 旧 root frontend `package.json` が消えている
- [ ] 旧 root frontend `package-lock.json` が消えている
- [ ] 旧 root frontend `webpack.config.js` が消えている
- [ ] README が `frontend/` 前提に更新されている
- [ ] `build.gradle` の version が更新されている
- [ ] `frontend/package.json` の version が更新されている
- [ ] `frontend/package-lock.json` の version が更新されている
- [ ] `cd frontend && npm install && npm run test` が通る
- [ ] `./gradlew test` が通る
- [ ] `./gradlew release` が通る
- [ ] `build/libs/dbflute-intro.jar` が存在する
- [ ] jar に `index.html` が入っている
- [ ] jar に `main.js` が入っている
- [ ] jar に `manifest.json` が入っている
- [ ] jar に `cacheKey.json` が入っている
- [ ] `java -jar build/libs/dbflute-intro.jar` で起動する
- [ ] ブラウザで主要画面の smoke test が通る
- [ ] `develop` が `master` にマージされている
- [ ] `master` に `dbflute-intro-x.y.z` タグがある
- [ ] GitHub Release が公開されている
- [ ] GitHub Release に `dbflute-intro.jar` がアップロードされている
- [ ] `dbflute.github.io/meta/public.properties` が更新されている
- [ ] Docker image が push されている
- [ ] dbflute-document が更新・deploy されている
- [ ] リリース通知が送られている
