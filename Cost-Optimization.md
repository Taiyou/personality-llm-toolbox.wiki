# コスト最適化 (Cost Optimization)

API利用コストを最小限に抑えながら、効果的なパーソナリティ評価を行う方法を説明します。

## コスト構造

### OpenRouter料金体系

料金はモデルとトークン数によって決まります：

```
コスト = (プロンプトトークン × 入力レート) + (完了トークン × 出力レート)
```

### モデル別コスト比較

| モデル | 入力 ($/1M tokens) | 出力 ($/1M tokens) | 推定コスト/120項目 |
|--------|-------------------|-------------------|------------------|
| GPT-4.1 | $2.00 | $8.00 | ~$0.80 |
| **GPT-4.1 Mini** | **$0.15** | **$0.60** | **~$0.08** |
| Claude 3.7 Sonnet | $3.00 | $15.00 | ~$1.20 |
| Gemini 2.5 Flash | $0.075 | $0.30 | ~$0.05 |
| Llama 4 Maverick | $0.20 | $0.80 | ~$0.10 |

**推奨**: 開発・大規模処理には `GPT_41_MINI` を使用

## 最適化戦略

### 1. モデル選択

```python
from personality_llm.client import GPT_41_MINI, GEMINI_FLASH

# 開発・テスト時: 最安モデル
client = LLMClient(model=GEMINI_FLASH, api_key=api_key)

# 本番・研究: バランス型
client = LLMClient(model=GPT_41_MINI, api_key=api_key)
```

### 2. プロンプトの最適化

#### 冗長なテキストを削減

```python
# 悪い例: 長いプロンプト
prompt = f"""
Your task is to carefully and thoughtfully respond to the following
personality assessment question based on the participant's daily diary
entries which are provided below in full detail. Please respond as
though you are the individual who generated these thoughts, taking
into account all aspects of their personality traits that can be
inferred from the text...
[500語続く]
"""

# 良い例: 簡潔なプロンプト
prompt = f"""
Based on the diary below, answer this personality question as if you
are the person who wrote it.

Question: {question}
Diary: {diary_text}

Answer with one of: Very Inaccurate, Moderately Inaccurate,
Neither Accurate nor Inaccurate, Moderately Accurate, Very Accurate
"""
```

#### 文字数の見積もり

```python
import tiktoken

def estimate_tokens(text: str, model: str = "gpt-4") -> int:
    """トークン数を見積もる"""
    try:
        encoding = tiktoken.encoding_for_model(model)
    except:
        encoding = tiktoken.encoding_for_model("gpt-4")
    return len(encoding.encode(text))

# 使用例
tokens = estimate_tokens(my_prompt)
estimated_cost = tokens * 0.00015 / 1000  # GPT-4.1 Mini入力レート
print(f"推定入力コスト: ${estimated_cost:.5f}")
```

### 3. テキストの前処理

```python
def preprocess_diary(text: str, max_words: int = 500) -> str:
    """
    日記テキストを前処理してトークン数を削減
    """
    # 改行を統一
    text = ' '.join(text.split())

    # 単語数を制限
    words = text.split()
    if len(words) > max_words:
        # 最も重要な部分を保持（先頭と末尾）
        half = max_words // 2
        words = words[:half] + ['...'] + words[-half:]

    return ' '.join(words)

# 使用例
diary = preprocess_diary(long_diary, max_words=400)
```

### 4. バッチプロンプト

複数の質問を1つのリクエストにまとめる：

```python
# 個別リクエスト: 120リクエスト = 高コスト
for item in items:
    result = client.send_message(build_prompt(item))

# バッチリクエスト: ドメインごと = 5リクエスト = 低コスト
for domain in ['N', 'E', 'O', 'A', 'C']:
    domain_items = IPIP_NEO_120.get_items_by_domain(domain)
    questions = [item.question_text for item in domain_items]

    prompt = prompt_builder.build_ipip_batch_prompt(
        thoughts=diary,
        questions=questions,
        include_reasoning=False
    )

    schema = prompt_builder.generate_json_schema(questions)
    result = client.send_message(message=prompt, json_schema=schema)
```

**注意**: バッチが大きすぎると精度が低下する可能性あり

### 5. キャッシング

```python
import hashlib
import json
from pathlib import Path

CACHE_DIR = Path('.cache')
CACHE_DIR.mkdir(exist_ok=True)

def cached_send(client, prompt: str, **kwargs) -> dict:
    """キャッシュ付きメッセージ送信"""
    # キャッシュキーを生成
    key = hashlib.md5(prompt.encode()).hexdigest()
    cache_file = CACHE_DIR / f"{key}.json"

    # キャッシュがあれば返す
    if cache_file.exists():
        return json.loads(cache_file.read_text())

    # APIを呼び出し
    result = client.send_message(message=prompt, **kwargs)

    if result:
        response, _ = result
        cached_data = {
            'content': response.choices[0].message.content,
            'model': response.model,
        }
        cache_file.write_text(json.dumps(cached_data))
        return cached_data

    return None
```

### 6. 部分評価

すべての項目を評価する必要がない場合：

```python
# 特定のドメインのみ
n_items = IPIP_NEO_120.get_items_by_domain('N')  # 24項目のみ

# ファセットのサンプリング
sampled_items = []
for facet_code in ['N1', 'E1', 'O1', 'A1', 'C1']:  # 各ドメイン1ファセット
    facet_items = IPIP_NEO_120.get_items_by_facet(facet_code)
    sampled_items.extend(facet_items[:2])  # 各ファセット2項目
# 計10項目のみ評価
```

## コスト見積もり計算機

```python
def estimate_assessment_cost(
    n_subjects: int,
    n_items: int = 120,
    avg_diary_words: int = 300,
    model: str = 'gpt_41_mini'
) -> dict:
    """
    評価コストを見積もる

    Parameters
    ----------
    n_subjects : int
        被験者数
    n_items : int
        評価項目数
    avg_diary_words : int
        平均日記単語数
    model : str
        使用モデル
    """
    # トークン見積もり
    prompt_tokens_per_item = avg_diary_words + 150  # 日記 + 指示
    completion_tokens_per_item = 5  # Likert回答のみ

    total_prompt_tokens = n_subjects * n_items * prompt_tokens_per_item
    total_completion_tokens = n_subjects * n_items * completion_tokens_per_item

    # 料金レート ($/1M tokens)
    rates = {
        'gpt_41_mini': (0.15, 0.60),
        'gpt_41': (2.00, 8.00),
        'gemini_flash': (0.075, 0.30),
        'claude_sonnet': (3.00, 15.00),
    }

    input_rate, output_rate = rates.get(model, (0.15, 0.60))

    input_cost = (total_prompt_tokens / 1_000_000) * input_rate
    output_cost = (total_completion_tokens / 1_000_000) * output_rate
    total_cost = input_cost + output_cost

    return {
        'n_subjects': n_subjects,
        'n_items': n_items,
        'total_requests': n_subjects * n_items,
        'prompt_tokens': total_prompt_tokens,
        'completion_tokens': total_completion_tokens,
        'input_cost': f"${input_cost:.2f}",
        'output_cost': f"${output_cost:.2f}",
        'total_cost': f"${total_cost:.2f}",
        'cost_per_subject': f"${total_cost / n_subjects:.4f}",
    }

# 使用例
estimate = estimate_assessment_cost(
    n_subjects=100,
    n_items=120,
    model='gpt_41_mini'
)
print(json.dumps(estimate, indent=2))
```

出力例：
```json
{
  "n_subjects": 100,
  "n_items": 120,
  "total_requests": 12000,
  "prompt_tokens": 5400000,
  "completion_tokens": 60000,
  "input_cost": "$0.81",
  "output_cost": "$0.04",
  "total_cost": "$0.85",
  "cost_per_subject": "$0.0085"
}
```

## コスト比較表

100被験者 × 120項目の場合：

| 最適化戦略 | 推定コスト | 削減率 |
|-----------|-----------|--------|
| GPT-4.1（ベースライン）| $8.00 | - |
| GPT-4.1 Mini | $0.85 | 89% |
| + プロンプト最適化 | $0.60 | 92% |
| + キャッシング（再実行時）| $0.00 | 100% |
| Gemini Flash | $0.40 | 95% |

## モニタリング

### リアルタイムコスト追跡

```python
class CostTracker:
    def __init__(self):
        self.total_cost = 0.0
        self.request_count = 0

    def update(self, client):
        cost, _, _ = client.get_usage_stats()
        self.total_cost = cost
        self.request_count += 1

        if self.request_count % 100 == 0:
            print(f"[Progress] Requests: {self.request_count}, "
                  f"Cost: ${self.total_cost:.4f}")

    def report(self):
        return {
            'total_cost': self.total_cost,
            'total_requests': self.request_count,
            'avg_cost_per_request': self.total_cost / max(self.request_count, 1)
        }

# 使用例
tracker = CostTracker()
for item in items:
    result = client.send_message(prompt)
    tracker.update(client)

print(tracker.report())
```

### 予算アラート

```python
MAX_BUDGET = 10.0  # $10

def check_budget(client, max_budget: float = MAX_BUDGET) -> bool:
    cost, _, _ = client.get_usage_stats()
    if cost >= max_budget:
        print(f"WARNING: Budget limit reached! (${cost:.2f} >= ${max_budget:.2f})")
        return False
    return True

# 使用例
for item in items:
    if not check_budget(client):
        break
    result = client.send_message(prompt)
```

## 関連ページ

- [[LLMClient|LLMクライアント]]
- [[Parallel-Processing|並列処理]]
- [[Tutorial-Batch-Processing|バッチ処理チュートリアル]]
