# LLMClient API リファレンス

`LLMClient` は、OpenRouter APIを通じて複数のLLMプロバイダーと通信するためのクライアントクラスです。

## 概要

```python
from personality_llm.client import LLMClient, GPT_41_MINI

client = LLMClient(
    model=GPT_41_MINI,
    api_key="your-api-key"
)
```

## コンストラクタ

```python
LLMClient(
    model: ModelConfig,
    api_key: str,
    halt_on_error: bool = True,
    verbose: bool = True,
    timeout: int = 120,
    max_retries: int = 1,
    rpm_limit: int = 500,
    tpm_limit: float = 2e6,
    tpm_polling_interval: int = 10
)
```

### パラメータ

| パラメータ | 型 | デフォルト | 説明 |
|-----------|------|---------|------|
| `model` | ModelConfig | 必須 | 使用するモデルの設定 |
| `api_key` | str | 必須 | OpenRouter APIキー |
| `halt_on_error` | bool | True | エラー時に例外を発生させるか |
| `verbose` | bool | True | 詳細なログを出力するか |
| `timeout` | int | 120 | リクエストタイムアウト（秒） |
| `max_retries` | int | 1 | 自動リトライの最大回数 |
| `rpm_limit` | int | 500 | 1分あたりのリクエスト上限 |
| `tpm_limit` | float | 2e6 | 1分あたりのトークン上限 |
| `tpm_polling_interval` | int | 10 | TPM制限時のポーリング間隔（秒） |

## 利用可能なモデル

```python
from personality_llm.client import (
    GPT_41,          # openai/gpt-4.1
    GPT_41_MINI,     # openai/gpt-4.1-mini (推奨：コスト効率)
    CLAUDE_SONNET,   # anthropic/claude-3.7-sonnet
    GEMINI_FLASH,    # google/gemini-2.5-flash-preview
    LLAMA_MAVERICK,  # meta-llama/llama-4-maverick
    QWEN_235B,       # qwen/qwen3-235b-a22b
    GROK_3,          # x-ai/grok-3-beta
)
```

### モデル比較

| モデル | 精度 | コスト | 速度 | 推奨用途 |
|--------|------|-------|------|---------|
| GPT-4.1 | 高 | 高 | 中 | 本番・研究 |
| GPT-4.1 Mini | 中-高 | 低 | 高 | 開発・大規模処理 |
| Claude 3.7 Sonnet | 高 | 中 | 中 | 推論が必要な場合 |
| Gemini 2.5 Flash | 中-高 | 低 | 高 | コスト重視 |
| Llama 4 Maverick | 中 | 低 | 高 | オープンソース志向 |
| Qwen3 235B | 中-高 | 中 | 中 | 多言語対応 |
| Grok-3 Beta | 中-高 | 中 | 中 | 最新情報が必要な場合 |

## メソッド

### send_message()

LLMにメッセージを送信して応答を取得します。

```python
send_message(
    message: str,
    system_role: str = "",
    json_schema: Optional[Dict] = None,
    extract_likert: bool = True,
    validate_response: bool = True
) -> Optional[Tuple[Any, int]]
```

#### パラメータ

| パラメータ | 型 | デフォルト | 説明 |
|-----------|------|---------|------|
| `message` | str | 必須 | ユーザーメッセージ/プロンプト |
| `system_role` | str | "" | システムロール指示 |
| `json_schema` | dict | None | 構造化出力用のJSONスキーマ |
| `extract_likert` | bool | True | Likert回答を抽出するか |
| `validate_response` | bool | True | 応答を検証するか |

#### 戻り値

成功時: `(response, message_id)` のタプル
失敗時: `None`

#### 使用例

```python
# 基本的な使用
result = client.send_message(
    message="Rate this statement: I worry about things.",
    system_role="You are a personality assessor."
)

if result:
    response, msg_id = result
    print(response.choices[0].message.content)
```

```python
# JSONスキーマを使用
from personality_llm.prompts import PromptBuilder

schema = PromptBuilder.generate_simple_response_schema()
result = client.send_message(
    message="What is your assessment?",
    json_schema=schema,
    extract_likert=False
)
```

### get_usage_stats()

API使用統計を取得します。

```python
get_usage_stats() -> Tuple[float, int, int]
```

#### 戻り値

`(total_cost, prompt_tokens, completion_tokens)` のタプル

#### 使用例

```python
cost, prompt_tokens, completion_tokens = client.get_usage_stats()
print(f"総コスト: ${cost:.4f}")
print(f"プロンプトトークン: {prompt_tokens}")
print(f"完了トークン: {completion_tokens}")
```

### get_api_credits()

OpenRouterアカウントのクレジット情報を取得します。

```python
get_api_credits() -> Tuple[float, float]
```

#### 戻り値

`(total_usage, total_credits)` のタプル

### extract_likert_response()

LLM出力からLikertスケールの回答を抽出します。

```python
extract_likert_response(content: str) -> str
```

#### パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|------|
| `content` | str | LLMの生出力テキスト |

#### 戻り値

JSON形式の文字列: `{"response": "Very Accurate"}`

### reset_history()

メッセージ履歴とトークンカウントをリセットします。

```python
reset_history() -> None
```

長時間実行セッションでメモリを解放するのに便利です。

## Likertスケールオプション

### IPIP-NEO-120 スタイル

```python
LLMClient.LIKERT_OPTIONS_IPIP = [
    "Very Inaccurate",
    "Moderately Inaccurate",
    "Neither Accurate nor Inaccurate",
    "Moderately Accurate",
    "Very Accurate",
]
```

### NEO-FFI スタイル

```python
LLMClient.LIKERT_OPTIONS_NEO = [
    "Strongly Disagree",
    "Disagree",
    "Neutral",
    "Agree",
    "Strongly Agree",
]
```

## 高度な使用例

### カスタムモデル設定

```python
from personality_llm.client import ModelConfig, LLMClient

# カスタムモデルを定義
custom_model = ModelConfig(
    model_id="anthropic/claude-3-opus",
    providers=["Anthropic"],
    canonical_name="claude_opus"
)

client = LLMClient(model=custom_model, api_key=api_key)
```

### エラーハンドリング

```python
# 例外を発生させない設定
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    halt_on_error=False,
    verbose=True
)

result = client.send_message(message=prompt)
if result is None:
    print("リクエストが失敗しました")
else:
    response, _ = result
    print(response.choices[0].message.content)
```

### レート制限の調整

```python
# 保守的な設定（APIエラーを減らす）
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    rpm_limit=100,      # 1分あたり100リクエスト
    tpm_limit=100000,   # 1分あたり10万トークン
    timeout=180         # 3分タイムアウト
)
```

### セッション管理

```python
# 長時間セッションでのメモリ管理
for batch in data_batches:
    for item in batch:
        result = client.send_message(message=item)
        process_result(result)

    # バッチ間で履歴をクリア
    client.reset_history()
```

## 関連ページ

- [[PromptBuilder|プロンプトビルダー]]
- [[Scoring|スコアリング]]
- [[Parallel-Processing|並列処理]]
- [[Cost-Optimization|コスト最適化]]
