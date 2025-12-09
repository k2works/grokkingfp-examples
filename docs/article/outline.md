# Grokking Functional Programming 解説記事アウトライン

本記事は「Grokking Functional Programming」（Michał Płachta著）の学習コンパニオンリポジトリに基づき、関数型プログラミングの概念を日本語で解説するものです。

## 対象読者

- Java や OOP の経験があり、関数型プログラミングに興味がある開発者
- Scala を学びたいが、FP の概念から理解したい方
- 実践的な FP の適用方法を知りたいエンジニア

---

## 執筆方針

- ダイアグラムにはPlantumlを使う
- コードサンプルはapp/scala/src/main/scalaのものを使う
- 各章ごとに主要トピックと学習ポイントを整理する

## Part I: 関数型プログラミングの基礎

### 第1章: 関数型プログラミング入門

**ソースファイル**: `ch01_IntroScala.scala`

**主要トピック**:
- 命令型プログラミングと関数型プログラミングの違い
- Scala の基本構文
- 純粋関数（Pure Functions）の概念
- 不変性（Immutability）の重要性

**学習ポイント**:
- なぜ FP が重要なのか
- 副作用（Side Effects）を避けることの利点

### 第2章: 純粋関数とテスト

**ソースファイル**:
- `ch02_ShoppingCartDiscountsScala.scala`
- `ch02_TipCalculationScala.scala`
- `ch02_TestingPureFunctions.scala`

**主要トピック**:
- 純粋関数の定義と特徴
- 参照透過性（Referential Transparency）
- ショッピングカートの割引計算例
- 純粋関数のテストの容易さ

**学習ポイント**:
- 状態を持たない関数の書き方
- テスト可能なコードの設計

---

## Part II: 関数型スタイルのプログラミング

### 第3章: イミュータブルなデータ操作

**ソースファイル**:
- `ch03_ItineraryScala.scala`
- `ch03_AbbreviateNames.scala`
- `ch03_ListVsStringScala.scala`
- `ch03_SlicingAndAppending.scala`

**主要トピック**:
- List の基本操作
- スライシングと結合
- 名前の省略処理の例
- 旅程（Itinerary）の管理

**学習ポイント**:
- イミュータブルなコレクション操作
- データ変換のパターン

### 第4章: 関数を値として扱う

**ソースファイル**:
- `ch04_PassingFunctions.scala`
- `ch04_ReturningFunctions.scala`
- `ch04_WordScoringScala.scala`
- `ch04_ProgrammingLanguages.scala`

**主要トピック**:
- 高階関数（Higher-Order Functions）
- 関数を引数として渡す
- 関数を返す関数
- `map`、`filter`、`reduce` の活用
- ワードスコアリングの例

**学習ポイント**:
- 関数型プログラミングの柔軟性
- コードの再利用性向上

### 第5章: flatMap とイミュータブルなネスト構造

**ソースファイル**:
- `ch05_BookAdaptations.scala`
- `ch05_BookFriendRecommendations.scala`
- `ch05_Points2d3d.scala`
- `ch05_PointsInsideCircles.scala`
- `ch05_Events.scala`
- `ch05_RandomForComprehensions.scala`
- `ch05_SequencedNestedFlatMaps.scala`
- `ch05_StatementsVsExpressions.scala`

**主要トピック**:
- `flatten` と `flatMap` の理解
- ネストしたリストの扱い
- for 内包表記（For Comprehensions）
- 書籍の映画化レコメンデーション例
- 円内の点の判定例

**学習ポイント**:
- flatMap によるデータの平坦化
- for 内包表記の糖衣構文としての理解
- 複数のリストの組み合わせ処理

---

## Part III: エラーハンドリングと Option

### 第6章: Option 型による安全なエラーハンドリング

**ソースファイル**:
- `ch06_TvShows.scala`

**主要トピック**:
- `Option` 型の導入
- `null` の代替としての `Option`
- `Some` と `None`
- TV 番組のパースと検証
- `orElse` によるフォールバック

**学習ポイント**:
- 安全なエラーハンドリング
- Option を使った for 内包表記

### 第7章: Either 型と複合的なエラー処理

**ソースファイル**:
- `ch07_MusicArtistsSearch.scala`
- `ch07_Playlist.scala`

**主要トピック**:
- `Either` 型の導入
- `Left` と `Right` の使い分け
- 音楽アーティスト検索の例
- プレイリスト管理

**学習ポイント**:
- エラー情報の保持
- 複数のエラー種別の扱い

---

## Part IV: IO と副作用の管理

### 第8章: IO モナドの導入

**ソースファイル**:
- `ch08_CastingDie.scala`
- `ch08_CardGame.scala`
- `ch08_SchedulingMeetings.scala`
- `ch08_SignatureIntuitions.scala`

**主要トピック**:
- IO モナドの概念
- 純粋関数で副作用を記述する
- サイコロを振る例（乱数生成）
- カードゲームのシミュレーション
- ミーティングスケジューリング
- cats-effect ライブラリの使用

**学習ポイント**:
- 副作用の遅延実行
- IO の合成と実行

### 第9章: ストリーム処理

**ソースファイル**:
- `ch09_CastingDieStream.scala`
- `ch09_CurrencyExchange.scala`

**主要トピック**:
- fs2 ストリームの導入
- 無限ストリームの扱い
- 通貨交換レートの処理
- `take`、`filter`、`scan` などの操作

**学習ポイント**:
- ストリームによる遅延評価
- リアクティブなデータ処理

---

## Part V: 並行処理

### 第10章: 並行・並列処理

**ソースファイル**:
- `ch10_CastingDieConcurrently.scala`
- `ch10_CheckIns.scala`

**主要トピック**:
- Fiber による軽量スレッド
- `Ref` による共有状態管理
- `Deferred` による同期
- チェックイン処理の並行実行
- ランキング計算の並列化

**学習ポイント**:
- 安全な並行処理
- 非同期プログラミングのパターン

---

## Part VI: 実践的なアプリケーション

### 第11章: 実践的なアプリケーション構築

**ソースファイル**:
- `ch11_TravelGuide.scala`
- `ch11_WikidataDataAccess.scala`

**主要トピック**:
- 旅行ガイドアプリケーションの構築
- Wikidata API との連携
- SPARQL クエリの実行
- データアクセス層の設計

**学習ポイント**:
- 実際の API との統合
- 関数型アーキテクチャの実践

### 第12章: テスト戦略

**ソースファイル**:
- `ch12_TravelGuide.scala`
- `src/test/scala/ch12_TravelGuideTest.scala`

**主要トピック**:
- 関数型プログラムのテスト
- プロパティベーステスト
- スタブとモックの代替
- 統合テストの実装

**学習ポイント**:
- テスト可能な設計
- IO を使った副作用のテスト

---

## 付録

### 付録A: Scala チートシート

**ソースファイル**: `chA_ScalaCheatSheet.scala`

**内容**:
- 本書で使用する Scala 構文のまとめ
- 型システムの基礎
- パターンマッチング
- case class の使い方

---

## 記事の執筆計画

### フェーズ1: 基礎編（第1-5章）
- 関数型プログラミングの基本概念
- イミュータブルデータと純粋関数
- コレクション操作と flatMap

### フェーズ2: エラーハンドリング編（第6-7章）
- Option と Either の使い方
- 安全なエラー処理パターン

### フェーズ3: 副作用管理編（第8-10章）
- IO モナドの理解
- ストリーム処理
- 並行プログラミング

### フェーズ4: 実践編（第11-12章）
- 実アプリケーションの構築
- テスト戦略

---

## 参考情報

### リポジトリ構成

```
grokkingfp-examples/
├── app/scala/src/main/scala/    # Scala のサンプルコード
├── app/java/src/main/java/      # Java の比較用コード
├── src/test/scala/    # テストコード
├── docs/journal/      # 開発履歴
└── docs/article/      # 解説記事（本ディレクトリ）
```

### 開発履歴から見る書籍の進化

`docs/journal/` ディレクトリには、2018年10月から2025年にかけての開発履歴が含まれています。これらの履歴から、以下のような書籍の進化を追うことができます:

1. **2018年10月-12月**: 第5章のサンプルコード作成開始
   - flatMap と for 内包表記の例
   - Book、Point、Event などのドメインモデル

2. **2019年**: 基礎的な章の充実
   - ショッピングカート例の改善
   - 命令型と関数型の比較強化

3. **2020年**: Option/Either の章の追加
   - TvShows パースの例
   - エラーハンドリングパターン

4. **2021年**: IO と並行処理の章の完成
   - cats-effect の導入
   - fs2 ストリームの例
   - テスト章の完成

### 使用ライブラリ

- **cats-effect**: IO モナドの実装（第8-12章）
- **fs2**: ストリーム処理（第9-10章）
- **scalatest**: テストフレームワーク（第12章）
- **scalacheck**: プロパティベーステスト（第12章）
