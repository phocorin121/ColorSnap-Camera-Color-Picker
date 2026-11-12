# Color Picker – Camera & Palette

Android color picker app (Kotlin / Jetpack Compose / CameraX). Offline-first, English & Japanese.

カメラや写真から色を取得する Android アプリ「カラーピッカー」です。基本機能はオフラインで使えます。

## 現在の状況 / Status

- [x] 企画・仕様確認
- [x] Web 試作品（`web-prototype/index.html`）※ 動作確認はこれから
- [ ] Android 実装（Web 試作品の承認後）
- [ ] 不具合修正・品質検証
- [ ] Google Play 公開準備

## Web 試作品の開き方

`web-prototype/index.html` をブラウザーで開きます（インストール不要）。
カメラはブラウザーの権限許可が必要です。使えない場合は写真アップロードと Color Studio で試せます。

## 主な機能

- カメラ／写真から色を取得（HEX・RGB・HSL・HSV・CMYK）
- 5 色パレット自動抽出、配色提案（補色・類似色・三角配色・同系色）
- 手動カラー作成、お気に入り・履歴、近似色名
- コントラスト比チェック、色覚シミュレーション（近似）、コードのエクスポート
- 日本語・英語、ライト／ダーク

## 注意

取得した色は照明・ホワイトバランス・端末性能で変わります。測色器の精度は保証しません。色名は近似です。
