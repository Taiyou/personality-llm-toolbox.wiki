# よくある質問 (FAQ)

personality-llm-toolboxに関するよくある質問と回答をまとめました。

## 一般的な質問

### このツールは何に使えますか？

personality-llm-toolboxは、LLM（大規模言語モデル）を使用して、テキストデータからBig Fiveパーソナリティ特性を評価するためのPythonツールキットです。

**主な用途：**
- 日記やエッセイからのパーソナリティ評価
- SNS投稿の分析
- 研究目的でのパーソナリティ推定
- 自己報告質問紙の補完

### どのようなテキストデータが必要ですか？

被験者の思考、感情、行動を反映したテキストであれば使用できます。

**適切なテキストの例：**
- 日記や思考記録
- 自由記述式のアンケート回答
- メールやメッセージ（本人の同意がある場合）
- エッセイや自己紹介文

**必要な長さ：** 最低でも200-300語程度。長いほど評価の精度が向上します。

### 精度はどのくらいですか？

Wright et al. (2025) の研究によると、LLM予測と自己報告の相関は：

| ドメイン | 相関係数 r |
|---------|-----------|
| N（神経症傾向） | 0.51 |
| E（外向性） | 0.60 |
| O（開放性） | 0.46 |
| A（協調性） | 0.31 |
| C（誠実性） | 0.29 |

これは家族による他者評価（r ≈ 0.43）と同程度の精度です。

### 臨床診断に使用できますか？

**いいえ、使用できません。**

このツールは研究目的専用です。以下の用途には使用しないでください：
- 精神疾患の診断
- 採用・選考の判断基準
- 法的手続きの証拠
- 本人の同意なしでの評価

## 技術的な質問

### どのLLMモデルがおすすめですか？

**用途別の推奨：**

| 用途 | 推奨モデル | 理由 |
|------|-----------|------|
| 大規模バッチ処理 | GPT-4.1 Mini | コスト効率が最も良い |
| 高精度が必要 | GPT-4.1, Claude 3.7 Sonnet | 精度が高い |
| 予算が限られている | Gemini 2.5 Flash | 最も低コスト |
| 日本語テキスト | GPT-4.1, Claude 3.7 | 多言語性能が高い |

### APIキーはどこで取得できますか？

OpenRouter APIキーを使用します：

1. [OpenRouter](https://openrouter.ai/) にアクセス
2. アカウント作成
3. [API Keys](https://openrouter.ai/keys) でキーを生成

OpenRouterは複数のLLMプロバイダーへの統一的なアクセスを提供します。

### コストはどのくらいですか？

**GPT-4.1 Mini（推奨）での目安：**

| 項目 | コスト |
|------|--------|
| 1項目あたり | 約$0.0004 |
| 120項目（1被験者） | 約$0.05 |
| 100被験者 | 約$5 |
| 1000被験者 | 約$50 |

詳細は [[Cost-Optimization|コスト最適化]] を参照。

### レート制限エラーが発生します

OpenRouterのレート制限に達した可能性があります。

**解決策：**

```python
from personality_llm import LLMClient
from personality_llm.client import GPT_41_MINI

# RPM制限を下げる
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    rpm_limit=50  # デフォルト100から下げる
)
```

または、並列処理のワーカー数を減らしてください。

### JSONパースエラーが発生します

LLMの出力がJSON形式でない場合に発生します。

**解決策：**

```python
import json

def safe_parse_response(response_text: str) -> str:
    """安全にレスポンスをパース"""
    try:
        data = json.loads(response_text)
        return data.get('response', '')
    except json.JSONDecodeError:
        # JSONを抽出する試み
        import re
        match = re.search(r'\{[^}]+\}', response_text)
        if match:
            try:
                data = json.loads(match.group())
                return data.get('response', '')
            except:
                pass
        return ''
```

### 処理が途中で止まります

ネットワークエラーやタイムアウトの可能性があります。

**解決策：**

```python
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    halt_on_error=False,  # エラーで停止しない
    timeout=60,           # タイムアウトを延長
    max_retries=5         # リトライ回数を増やす
)
```

チェックポイント保存も推奨：

```python
# 途中結果を保存
import pickle

def save_checkpoint(results, file='checkpoint.pkl'):
    with open(file, 'wb') as f:
        pickle.dump(results, f)
```

## 質問紙に関する質問

### IPIP-NEO-120とNEO-FFIの違いは？

| 特徴 | IPIP-NEO-120 | NEO-FFI |
|------|-------------|---------|
| 項目数 | 120 | 60 |
| ファセット | 30（各ドメイン6） | なし |
| ライセンス | パブリックドメイン | 著作権あり |
| 詳細度 | 高（ファセットレベル） | 中（ドメインのみ） |
| 処理時間 | 長い | 短い |

**推奨：** 詳細な分析が必要な場合はIPIP-NEO-120、コスト優先ならNEO-FFI。

### 逆転項目とは何ですか？

逆転項目（reverse-keyed items）は、高スコアが低い特性を示す項目です。

**例：**
- 「I trust others」→ 高いスコア = 高いAgreeableness（通常）
- 「I am suspicious of others」→ 高いスコア = 低いAgreeableness（逆転）

このツールキットは自動的に逆転採点を処理します。

### 独自の質問紙を使用できますか？

はい、カスタム質問紙を作成できます：

```python
from personality_llm.questionnaires import Questionnaire, QuestionnaireItem

# カスタム質問紙を定義
custom_items = [
    QuestionnaireItem(index=1, text="I enjoy parties", domain="E", keyed="plus"),
    QuestionnaireItem(index=2, text="I prefer solitude", domain="E", keyed="minus"),
    # ...
]

custom_questionnaire = Questionnaire(
    name="Custom Big Five",
    items=custom_items,
    likert_scale=["Strongly Disagree", "Disagree", "Neutral", "Agree", "Strongly Agree"]
)
```

## 分析に関する質問

### Cronbach's αが低いです

α < 0.70 の場合、以下を確認してください：

1. **サンプルサイズ**: 30以上推奨
2. **項目数**: 各ドメイン最低4項目
3. **データ品質**: 欠損値や異常回答を確認
4. **逆転採点**: 正しく処理されているか確認

### 自己報告との相関が低いです

以下の要因が考えられます：

1. **テキストの質**: テキストがパーソナリティを反映していない
2. **テキストの長さ**: 短すぎると情報不足
3. **文脈の違い**: テキストの状況と自己報告の文脈が異なる
4. **時間差**: テキスト作成時と自己報告の時期が離れている

### 結果をどう解釈すればよいですか？

**スコアの解釈ガイド（0-4スケール）：**

| スコア | 解釈 |
|--------|------|
| 0.0-1.0 | 非常に低い |
| 1.0-2.0 | 低い |
| 2.0-2.5 | やや低い |
| 2.5-3.0 | やや高い |
| 3.0-4.0 | 高い |

**注意：** 絶対的な解釈より、個人内の相対的なパターンに注目してください。

## プライバシーに関する質問

### テキストデータはどこに送信されますか？

テキストはOpenRouter経由でLLMプロバイダー（OpenAI、Anthropic等）に送信されます。

**プライバシー対策：**
- 個人を特定できる情報を削除してから送信
- 匿名化されたIDを使用
- 機密データは送信しない

### データは保存されますか？

- OpenRouterの[プライバシーポリシー](https://openrouter.ai/privacy)を確認してください
- ローカルでの結果保存は利用者の責任です
- APIリクエストのログはOpenRouterのポリシーに従います

### 倫理審査は必要ですか？

**研究目的の場合：** はい、IRB（倫理審査委員会）の承認を取得してください。

考慮すべき点：
- インフォームドコンセント
- データの匿名化
- 結果の使用目的
- データの保管と破棄

## その他の質問

### 他の言語（英語以外）で使用できますか？

はい、GPT-4.1やClaude 3.7は多言語に対応しています。

**日本語での使用：**
```python
# 日本語プロンプトを使用
class JapanesePromptBuilder(PromptBuilder):
    # カスタム日本語プロンプト
    pass
```

詳細は [[Tutorial-Custom-Prompts|カスタムプロンプト]] を参照。

### オフラインで使用できますか？

**いいえ、できません。**

このツールはクラウドベースのLLM APIを使用するため、インターネット接続が必要です。

オフライン使用が必要な場合は、ローカルで実行可能なオープンソースLLM（Llama等）を自己ホストする必要があります。

### 商用利用は可能ですか？

このツールキット自体はGPL-3.0ライセンスで提供されています。

**注意点：**
- 各LLMプロバイダーの利用規約を確認
- IPIP-NEO-120はパブリックドメイン
- NEO-FFIの項目テキストには著作権あり

### バグを見つけた場合は？

[GitHub Issues](https://github.com/Taiyou/personality-llm-toolbox/issues) で報告してください。

報告時に含める情報：
- Pythonバージョン
- パッケージバージョン
- エラーメッセージ
- 再現手順

## 関連ページ

- [[Troubleshooting|トラブルシューティング]] - 問題解決ガイド
- [[Getting-Started|はじめに]] - 基本的な使い方
- [[References|参考文献]] - 学術的背景
