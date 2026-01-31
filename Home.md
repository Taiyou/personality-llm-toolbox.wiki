# Personality LLM Toolbox Wiki

テキストからBig Fiveパーソナリティ特性を推定するためのゼロショットLLMツールキットへようこそ。

## 概要

このツールボックスは、Wright et al. (2025) の研究 "Assessing Personality Using Zero-Shot Generative AI Scoring of Brief Open-Ended Text" に基づいています。

LLMを使用して、日記やストリーム・オブ・コンシャスネス（意識の流れ）などのオープンエンドテキストから、ファインチューニングなしでパーソナリティを評価できます。

## 主な特徴

| 機能 | 説明 |
|------|------|
| **マルチモデルサポート** | GPT-4.1, Claude 3.7, Gemini 2.5, Llama 4, Qwen3, Grok-3 |
| **質問紙対応** | IPIP-NEO-120 (120項目, 30ファセット) / NEO-FFI (60項目) |
| **並列処理** | レート制限付きの効率的なバッチ処理 |
| **心理測定学的分析** | Cronbach's α、相関分析、MTMMマトリックス |
| **コスト追跡** | API使用量とコストのモニタリング |

## クイックナビゲーション

### 入門
- [はじめに](Getting-Started) - インストールと基本的な使い方
- [インストール](Installation) - 詳細なインストール手順
- [クイックスタート](Quick-Start) - 5分でできる最初の評価

### APIリファレンス
- [LLMクライアント](LLMClient) - APIクライアントの使い方
- [プロンプトビルダー](PromptBuilder) - プロンプト構築
- [質問紙](Questionnaires) - IPIP-NEO-120とNEO-FFI
- [スコアリング](Scoring) - 回答マッピングとスコア計算
- [分析](Analysis) - 心理測定学的分析ユーティリティ

### チュートリアル
- [単一被験者の評価](Tutorial-Single-Subject)
- [バッチ処理](Tutorial-Batch-Processing)
- [妥当性検証](Tutorial-Validation)
- [カスタムプロンプト](Tutorial-Custom-Prompts)

### 高度なトピック
- [並列処理](Parallel-Processing)
- [コスト最適化](Cost-Optimization)
- [モデル比較](Model-Comparison)
- [心理測定学的背景](Psychometrics)

### 開発
- [テスト](Testing) - テストスイートの実行方法

### リソース
- [よくある質問](FAQ)
- [トラブルシューティング](Troubleshooting)
- [参考文献](References)
- [元論文の解説](Original-Research)

## 研究の背景

### なぜLLMでパーソナリティ評価？

従来のパーソナリティ評価には以下の方法がありました：
1. **自己報告式質問紙** - 最も一般的だが、社会的望ましさバイアスの影響を受ける
2. **他者評価** - 家族や友人による評価。r ≈ 0.30-0.45 の一致度
3. **行動観察** - コストが高く、大規模研究には不向き

LLMによるゼロショット評価は：
- テキストデータから自動的にパーソナリティを推定
- 他者評価と同程度の妥当性（r ≈ 0.30-0.60）
- 大規模データセットの処理が可能
- ファインチューニング不要

### Big Five モデル

このツールキットは、最も広く検証されているパーソナリティモデルであるBig Fiveを使用します：

| 特性 | 高い場合 | 低い場合 |
|------|---------|---------|
| **N (神経症傾向)** | 感情的に不安定、ストレスを感じやすい | 落ち着いている、感情が安定 |
| **E (外向性)** | 社交的、活発、エネルギッシュ | 内向的、一人を好む |
| **O (開放性)** | 想像力豊か、好奇心旺盛 | 現実的、伝統的 |
| **A (協調性)** | 協力的、信頼的、利他的 | 競争的、懐疑的 |
| **C (誠実性)** | 組織的、責任感がある、計画的 | 柔軟、自発的 |

## システム要件

- Python 3.8以上
- OpenRouter APIキー
- インターネット接続

## サポート

- [Issues](https://github.com/Taiyou/personality-llm-toolbox/issues) - バグ報告・機能リクエスト
- [Discussions](https://github.com/Taiyou/personality-llm-toolbox/discussions) - 質問・議論

## ライセンス

GPL-3.0 License
