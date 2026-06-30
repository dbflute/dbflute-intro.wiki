## Node

* Node は LTS を基準にする
* 現時点 (2026/06/30) では Node 20 LTS を標準にする
* Node major はむやみに最新へ追随しない
* 以下の場合に Node major update を検討する

  * 利用中の Node LTS のサポート期限が近い / 切れた
  * Dependabot PR / alerts 対応で、依存ライブラリがより高い Node version を要求し始めた
  * webpack / Jest / TypeScript / Babel など主要 toolchain が現行 Node をサポートしなくなった
* Node version は以下で揃える

  * `.node-version`
  * `frontend/package.json` の `engines`
  * `README`

## Dependabot / Bump

* Dependabot alerts / PR は原則対応する
* runtime dependency は基本的に更新して直す
* dev / build / test dependency も、通常更新で直るなら更新して直す
* patch / minor update は通常対応する
* major update は単独で扱い、影響確認してから取り込む
* `npm audit fix --force` は原則使わない

  * 使う場合は major update 扱いで単独検証する

## npm audit

* `npm audit` を使って脆弱性を確認する
* まずは `npm audit fix` を `force` なしで試す
* 残ったものがローカル開発専用で、Service として提供していない依存なら dismiss を検討する
* dismiss する場合は理由を明記する

## 更新後の確認

依存更新や Node 更新後は、必ず clean install で確認する。

```bash
cd frontend
npm ci
npm run build
npm test
npm start
npm audit
```

* `npm ci` で `node_modules` を lockfile 通りに作り直す
* build / test が通ることを確認する
* dev server 起動と画面の実動作を確認する
* dev server 関連の更新では `npm start` を必須確認にする
