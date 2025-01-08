# 開発ドキュメント

近大高専プロコン部 HP 開発ドキュメントへようこそ！
このドキュメントでは

- リンク集
- 技術スタック
- 開発フロー

について解説します。

また、

- [環境構築](環境構築)
- [設計ページ](設計ページ)
- [Next.js の書き方](Nextの書き方)

は別ページで説明しています

## リンク集

- Web ページ
  - 本番環境(まだない)
  - [検証環境](https://procon-homepage.vercel.app/)
- [GitHub](https://github.com/mokkun55/proconHomePage)
- [Vercel](https://vercel.com/mokkuns-projects/procon-homepage)(mokkun しか見れない)

## 技術スタック

- フロントエンド
  - フレームワーク: Next.js + typescript
  - スタイル: mantine + sass
- 開発ツール
  - パッケージ管理: pnpm
  - formater / linter: biome
  - フックツール: lefthook
  - スペルチェック: cSpell
  - CI: Github Actions

## 開発フロー

### ブランチの運用

git flow (簡略化 ver) を採用しています

- main ブランチ
  - 本番環境(今は検証環境も)にデプロイされているもの
  - 常にデプロイできる状態を保つため、レビューの通っていない commit は push しないこと
- feature ブランチ
  - 1 機能ごとに main ブランチからブランチを切り、1 機能の開発が終われば main に merge します
- fix ブランチ
  - main ブランチから作成し、main ブランチに merge する

### Pull Request の出し方

- PR を作成する際は、テンプレートを埋めた上で、main ブランチに向けて PR を出してください
  - テンプレのコメント文は消さなくてOKです
  - 画面の変更がある際は画面のスクショも乗せてください
- PR を作成したら、何かしらの連絡手段で review 依頼を投げてください
- 別の PR に依存する PR を出すとき
  - main 以外のブランチから切った PR を出す際に、PR の向き先を main にすると関係ない diff も含まれてレビューしづらいです
  - PR の向き先は作業ブランチを切った元ブランチに向けて出すようにお願いします

### commit message の書き方

↓ がとても参考になるのでこちらに則るかたちでお願いします
https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/
