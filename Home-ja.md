## 📄 著作権と出典の表示

Study Roomの資料は、keysubがAIを活用して作成・編集しています。

- **作成・編集**: keysub
- **Study Room**: [https://keysub.duckdns.org/](https://keysub.duckdns.org/)
- **引用時の出典表記**: 「出典: keysub (https://keysub.duckdns.org/)」

引用する場合は出典を表示してください。出典表示は再配布の許可を意味しません。外部資料は各権利者の利用条件に従い、再配布に必要な許可は該当する権利者に別途確認してください。

[🇰🇷 한국어](Home) | [🇯🇵 日本語](Home-ja) | [🇺🇸 English](Home-en)

---

# 🚀 Studyプロジェクト：個人学習向けパイロットシステムアーキテクチャ

## 🎯 目的
このドキュメントでは、個人学習およびパイロットプロジェクト向けのシステムアーキテクチャと環境構成を定義します。
* **学習目標:** Spring Boot + MyBatis + Oracle DB環境に習熟し、React、Vue、Pythonとの連携を学ぶ
* **環境構築:** 開発環境と実際のデプロイ環境（無料のOCI）の構築経験を得る

---

## 🛠️ 技術スタック（Tech Stack）

### ☁️ インフラストラクチャ
* **クラウド:** OCI（Oracle Cloud Infrastructure）- Linux 9
* **VCS:** GitHub
* **Webサーバー:** Nginx（リバースプロキシとルーティング、静的ファイルの配信）
* **ランタイム:** Node.js（フロントエンドのビルド）

### 🎨 フロントエンド
* **エントリーポイント:** Pythonダッシュボード（メインの入口）
* **フレームワーク:** React.js / Vue.js（任意で使用）
* **ビルドツール:** Vite
* **言語:** TypeScript
* **UIライブラリ:** AG Grid（データグリッド）

### ⚙️ バックエンド
* **コア1:** Spring Boot（Java）- Mavenビルド
* **コア2:** FastAPI（Python）
* **永続化:** MyBatis（Spring Bootと連携）

### 💾 データベース
* **RDBMS:** Oracle Database（OCIインスタンス上に構築）

### 🌐 外部API連携
* **韓国気象庁API:** リアルタイムの気象データを収集
* **Donghaeng Lottery（동행복권）API:** 韓国のロト当選番号データを収集
* **Google Maps API:** 空間データや地図データを可視化

---
