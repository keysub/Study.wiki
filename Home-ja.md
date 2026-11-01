## 📄 ライセンスと著作権

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

本プロジェクトのソースコードおよびWikiに含まれるすべての著作物は、**クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）**ライセンスの下で提供されます。内容を引用または再配布する場合は、以下のとおり出典を明記してください。

- **作成者**: keysub
- **原本URL**: [https://github.com/keysub/Study](https://github.com/keysub/Study)
- **出典の表記例**: 「出典: keysub ([https://github.com/keysub/Study](https://github.com/keysub/Study))」

> **注記:** 本ライセンスに基づき自由に共有・改変できますが、原著作者の表示は必須です。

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
