# 職務経歴書

<p align="right">2026年12月現在</p>
<p align="right">氏名：高木 賢哉</p>

---

# ■ 職務要約

モバイルアプリ・ゲーム開発を基盤に、生成AIを活用した開発プロセスとオンデバイスAIアプリの実装に取り組むエンジニアです。  
Unity / C#を中心に10年以上のモバイルクライアント開発経験を有し、アーキテクチャ設計、パフォーマンス最適化、CI/CD構築まで一貫して担当してきました。

2026年以降は、Claude Code・Codex等のコーディングエージェントを実務に組み込み、実装、コードレビュー、仕様策定、テスト、レガシーコードの現代化を効率化しています。  
また、Swift / Kotlin / ONNXを用いた端末内推論アプリや、ChatGPT APIを組み込んだWebツールの個人開発を通じて、AI機能をモバイル・Webプロダクトへ組み込む経験を蓄積しています。

- Claude Codeを中心としたAI駆動開発の実践
- Swift / Kotlin / ONNXによるモバイル端末内推論アプリ開発
- Unity / C#によるモバイルゲーム・アプリ開発
- プロファイリングに基づくメモリ・処理速度の最適化
- GitHub Actions / Jenkins / fastlaneによるCI/CD構築
- レガシーコードの現代化と保守性の高いアーキテクチャ設計

---

# ■ 専門領域

### AI駆動開発
- Claude Codeを活用した実装・リファクタリング・テスト支援
- Codexを活用したコードレビュー、仕様書作成、設計補助
- 複数のコーディングエージェントを役割分担させて開発を進めるワークフロー構築
- LLM API（ChatGPT API）を用いたWebサービス機能の実装
- 生成AIを活用した既存コードの理解、修正、移行、ドキュメント整備

### オンデバイスAI・モバイルAI
- Swift / Kotlin / ONNXを用いたモバイルアプリ開発
- 端末内で完結する推論処理の設計・実装
- 学習済みモデルのダウンロード、量子化、最適化に関する技術検証
- プライバシー・通信コスト・オフライン動作を考慮したオンデバイス処理の設計

### モバイル・ゲームクライアント開発
- Unity / C#によるモバイルゲーム・アプリ開発
- MV(R)P + DI + UniTaskを用いたクライアントアーキテクチャ設計
- VContainer、R3 / UniRxを用いた疎結合な実装
- iOS / AndroidのOS機能連携およびUnityネイティブプラグイン開発
- Flutterを用いたクロスプラットフォーム開発の技術検証

### パフォーマンス最適化
- Unityプロファイラによるボトルネック分析
- メモリアロケーション削減、シリアライザ最適化
- モバイル端末でのロード時間短縮・安定動作改善
- 処理速度・メモリ使用量の定量改善

### 開発基盤・CI/CD
- GitHub Actions、Jenkins、fastlaneを用いたCI/CD構築
- アセットビルド自動化、デプロイフロー整備
- テスト・レビュー・リリースまでを含む開発プロセスの改善

---

# ■ 技術スタック

### AI・開発効率化
- Claude Code
- Codex
- ChatGPT API
- Antigravity
- MCP（技術検証・活用経験）

### モバイル・アプリ開発
- Swift
- Kotlin
- Java
- Objective-C
- Flutter
- ONNX
- Firebase App Distribution

### ゲーム・クライアント
- Unity
- C#
- C++
- VContainer
- R3 / UniRx
- UniTask
- uGUI / NGUI

### Web・バックエンド
- TypeScript（技術検証・個人開発）
- Go
- Ruby
- Node.js
- Supabase
- Cloudflare
- WebAssembly（WASM）

### CI / DevOps
- GitHub Actions
- Jenkins
- fastlane
- Amazon S3

### 開発環境
- Mac
- Rider
- Xcode
- Android Studio

---

# ■ 代表案件

## 端末内推論による音源分離アプリ開発（2026年）

役割  
個人開発（設計・実装・モデル最適化・配布）

使用技術  
Swift / Kotlin / ONNX / Claude Code / ChatGPT / Amazon S3 / Firebase App Distribution

担当内容
- 選択した学習済みモデルをAmazon S3からダウンロードし、端末内で音源分離の推論処理を実行するモバイルアプリを開発
- SwiftおよびKotlinを用いたiOS・Android向け実装を担当
- ONNXモデルを用いた端末内推論の構成を設計
- モデルの量子化等による最適化を検討
- Claude Codeを活用して実装を進め、Firebase App Distributionでテスト配布

技術的ポイント
- 推論処理を端末内で完結させる構成により、オフライン動作・通信コスト・プライバシーへの配慮を重視
- 生成AIを「コード生成ツール」としてだけでなく、設計・検証・改善の補助として活用

---

## Claude Code・Codexを活用したSwiftライブラリ改善（2026年）

役割  
個人開発（バグ修正・最適化・ベンチマーク・公開）

使用技術  
Swift / Claude Code / Codex / GitHub

担当内容
- 公開済みの文字列圧縮ライブラリSwift移植版について、バグ修正および最適化を実施
- Claude Codeによる実装と、Codexによるコードレビューを組み合わせて改善を進行
- 既存の圧縮結果との互換性を維持しながら、Base64圧縮時のメモリ確保回数を907回から18回へ削減
- 公開ベンチマークにおけるLatin文章入力・p50の改善を確認

成果
- Base64圧縮時のメモリ確保回数：907回 → 18回
- 圧縮結果の互換性を維持したまま、メモリ効率を改善

公開リポジトリ  
https://github.com/takagi-denki/lzstring-swift

---

## レガシーmacOSアプリの現代化（2026年）

役割  
個人開発（現行化・リファクタリング・公開）

使用技術  
Objective-C / Cocoa / WKWebView / NSURLSession / Claude Code / GitHub

担当内容
- 約20年前に開発されたObjective-C / Cocoa製掲示板ブラウザを、macOS 26以降のAppleシリコン・Intel Macに対応
- 旧WebViewをWKWebViewへ置き換え
- 通信処理をNSURLSessionによる非同期HTTPSへ移行
- Claude Codeを活用し、既存コードの理解、修正、現代化を進行
- ソースコードを公開

成果
- レガシーコードを現行macOS環境へ対応させ、公開リポジトリとして提供
- 既存資産を活かしつつ、セキュリティ・互換性・保守性を改善

公開リポジトリ  
https://github.com/mtakagi/SevenFourRetro

---

## ChatGPT API・WASMを活用したWebツール開発（2026年）

役割  
個人開発（設計・実装・公開）

使用技術  
Antigravity / ChatGPT API / WebAssembly / libmagic / Cloudflare

担当内容
- ブラウザ内でファイル内容の確認・画像フォーマット変換が完結するWebツールを開発
- libmagicをWebAssemblyで利用し、ファイル内容の判定を実装
- ChatGPT APIを用いて、ファイルタイプの解説機能を実装
- Cloudflareを利用した公開・運用を検証

技術的ポイント
- ブラウザ内処理を中心に据え、ファイル内容をサーバーへ送信しない設計を意識
- 生成AI APIを、ファイル理解・説明機能としてプロダクトへ組み込み

サイト
https://filepeek.abadbabe.com/

---

## Web3モバイルゲーム新規開発（2022〜2025）

役割  
Unityクライアントエンジニア（クライアント基盤・画面開発）

チーム規模  
約60名（クライアントエンジニア6名）

使用技術  
Unity / C# / VContainer / R3 / UniTask / GitHub Actions

担当内容
- VContainer + R3を用いたMV(R)Pアーキテクチャでの画面実装
- Terrainを用いた3Dマップシステムの実装
- uGUIによる編成UI開発
- GitHub Actionsによるアセットビルドパイプライン構築

技術的取り組み
- DIコンテナ、Reactiveプログラミング、UniTaskを組み合わせ、変更に強く保守性の高いクライアント実装を実現
- 大規模チームでの開発において、機能追加・仕様変更に対応できる基盤的な設計を担当

---

## モバイルゲーム シリアライザ最適化（ディライトワークス）

役割  
Unityクライアントエンジニア（パフォーマンス最適化担当）

使用技術  
Unity / C# / Unity Profiler

担当内容
- 通信データのシリアライザ処理を最適化
- メモリアロケーション削減
- Unityプロファイラによるボトルネック分析

成果
- デシリアライズ時のメモリ使用量を約50%削減
- デシリアライズ処理速度を約2倍改善
- モバイル端末でのロード時間短縮および安定動作に貢献

---

# ■ 個人開発・技術検証（2026年）

### AI駆動開発の実践
- Claude Codeを実装、Codexをコードレビュー・仕様書作成に活用し、複数エージェントで役割を分担
- 実装だけでなく、既存コードの理解、リファクタリング、テスト、ドキュメント整備にもAIを活用
- Antigravityを用いたWebツール開発も実施

### 公開済みライブラリの改善
- Swift製文字列圧縮ライブラリのバグ修正・最適化
- Base64圧縮時のメモリ確保回数を907回から18回へ削減
- 公開ベンチマークで改善効果を確認

### 端末内推論アプリ
- Swift / Kotlin / ONNXを用いた音源分離アプリを開発
- モデルダウンロード、端末内推論、量子化・最適化を検討
- Firebase App Distributionでテスト配布

### Webツール・API連携
- ChatGPT APIを組み込んだファイル確認・変換ツールを開発
- libmagicをWebAssemblyで利用
- Cloudflareを用いた公開・運用を検証

### その他
- Flutter / Supabase / Google Vision API / Node.js製クローラを組み合わせた家電取扱説明書管理アプリを開発中
- 既存Markdownノートアプリとの互換性を意識したノートアプリを開発中

---

# ■ GitHub

個人  
https://github.com/masaya-takagi  

組織  
https://github.com/orgs/takagi-denki/

---

# ■ 職務経歴

## 2018年5月〜現在  
有限会社高木電機製作所（フリーランス）

### Web3モバイルゲーム新規開発（2022〜2025）
Unityクライアント開発を担当。

担当業務
- Terrainを用いた3Dマップシステム開発
- 編成UIなどの画面実装
- VContainer / R3を用いたMV(R)Pでの画面開発
- GitHub Actionsによるアセットビルド自動化

### モバイルゲーム開発サポート（2021）
担当業務
- バトル機能のレジューム機能実装
- バトルリプレイ機能実装

### IPタイトル モバイルゲーム最適化（2018）
担当業務
- Unityプロファイラによるパフォーマンス調査
- メモリ使用量および処理速度改善
- Unityバージョン移行

---

## 2015年8月〜2017年6月  
ディライトワークス株式会社

モバイルゲームの開発・運用を担当。

担当業務
- Jenkins / DeployGateを用いたCI環境構築
- NGUIによるUI実装
- セキュリティ関連機能実装
- シリアライザ処理の最適化

成果
- メモリ使用量を約50%削減
- 処理速度を約2倍改善

---

## 2013年5月〜2015年7月  
株式会社オルトプラス

ソーシャルゲーム開発および研究開発を担当。

担当業務
- Unityクライアント開発
- 通信処理 / ログイン処理実装
- Unityプラグイン開発
- NGUIによるUI開発

研究開発
- Live2D / SpriteStudio技術調査
- Google Cardboard VR SDK調査

---

## 2012年2月〜2013年4月  
株式会社イクス

スマートフォンアプリ開発を担当。

担当業務
- ARアプリ開発
- Androidアプリ開発

---

# ■ 自己PR

モバイル・ゲームクライアント開発で培ったアーキテクチャ設計力、パフォーマンス最適化力、開発基盤構築力を土台に、生成AIを活用した開発に取り組んでいます。

Claude Codeを中心に実装を進め、Codexをコードレビューや仕様策定に活用するなど、AIを単なるコード補完ツールではなく、設計・実装・検証・保守を加速する開発パートナーとして活用しています。  
また、Swift / Kotlin / ONNXを用いた端末内推論アプリの開発を通じて、AI機能をモバイルプロダクトへ組み込む経験も蓄積しています。

Unity / C#による長期運用を見据えたクライアント設計、プロファイリングに基づく最適化、CI/CD構築の経験を持ちます。  
AI駆動開発とモバイル開発の両方を理解したうえで、開発速度・品質・保守性のバランスを取りながら、プロダクトの技術的持続性を高めることを重視しています。

<p align="right">以上</p>