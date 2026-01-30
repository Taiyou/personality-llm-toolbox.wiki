# スコアリング (Scoring)

LLMの回答を数値スコアに変換し、パーソナリティ特性スコアを計算する方法を説明します。

## 概要

スコアリングプロセス:

```
LLM出力 → Likertテキスト抽出 → 数値変換（逆転処理含む）→ ドメイン/ファセット平均
```

## ResponseMapper

`ResponseMapper` は、Likertスケールのテキスト回答を数値に変換します。

### 基本的な使用法

```python
from personality_llm.scoring import ResponseMapper

# IPIP-NEO-120用
mapper = ResponseMapper(scale='ipip')

# NEO-FFI用
mapper_neo = ResponseMapper(scale='neo')
```

### 数値への変換

```python
mapper = ResponseMapper(scale='ipip')

# 基本変換
score = mapper.to_numeric("Very Accurate")  # 4
score = mapper.to_numeric("Very Inaccurate")  # 0

# 逆転採点
score = mapper.to_numeric("Very Accurate", reverse=True)  # 0
score = mapper.to_numeric("Very Inaccurate", reverse=True)  # 4

# 無効な回答
score = mapper.to_numeric("Invalid")  # nan
score = mapper.to_numeric(None)  # nan
```

### バッチ変換

```python
responses = ["Very Accurate", "Moderately Accurate", "Very Inaccurate"]
reverse_flags = [False, True, False]

scores = mapper.to_numeric_batch(responses, reverse_flags)
# [4, 1, 0]
```

### マッピング表

#### IPIP-NEO-120

| 回答 | 通常スコア | 逆転スコア |
|------|----------|-----------|
| Very Inaccurate | 0 | 4 |
| Moderately Inaccurate | 1 | 3 |
| Neither Accurate nor Inaccurate | 2 | 2 |
| Moderately Accurate | 3 | 1 |
| Very Accurate | 4 | 0 |

#### NEO-FFI

| 回答 | 通常スコア | 逆転スコア |
|------|----------|-----------|
| Strongly Disagree | 0 | 4 |
| Disagree | 1 | 3 |
| Neutral | 2 | 2 |
| Agree | 3 | 1 |
| Strongly Agree | 4 | 0 |

## TraitScorer

`TraitScorer` は、個別の項目回答からドメインレベルおよびファセットレベルのスコアを計算します。

### 初期化

```python
from personality_llm.scoring import TraitScorer
from personality_llm.questionnaires import IPIP_NEO_120, NEO_FFI

# IPIP-NEO-120用スコアラー
scorer = TraitScorer(IPIP_NEO_120)

# NEO-FFI用スコアラー
scorer_neo = TraitScorer(NEO_FFI)
```

### ドメインスコアの計算

```python
# 回答データ（項目インデックス -> 回答テキスト）
responses = {
    1: "Very Accurate",      # N1 - Worry about things
    2: "Moderately Accurate",  # E1 - Make friends easily
    3: "Very Accurate",      # O1 - Have a vivid imagination
    4: "Moderately Inaccurate",  # A1 - Trust others
    5: "Very Accurate",      # C1 - Complete tasks successfully
    # ... 残りの項目
}

# ドメインスコアを計算（平均）
domain_scores = scorer.calculate_domain_scores(responses, method='mean')
# {'N': 2.8, 'E': 3.2, 'O': 3.5, 'A': 2.6, 'C': 3.1}

# 合計スコア（代替）
domain_sums = scorer.calculate_domain_scores(responses, method='sum')
# {'N': 67.2, 'E': 76.8, 'O': 84.0, 'A': 62.4, 'C': 74.4}
```

### ファセットスコアの計算

IPIP-NEO-120のみで利用可能：

```python
facet_scores = scorer.calculate_facet_scores(responses, method='mean')
# {
#     'N1': 3.0,  # Anxiety
#     'N2': 2.5,  # Anger
#     'N3': 2.8,  # Depression
#     'N4': 3.2,  # Self-Consciousness
#     'N5': 2.3,  # Immoderation
#     'N6': 2.8,  # Vulnerability
#     'E1': 3.5,  # Warmth
#     ...
# }
```

### DataFrameからのスコアリング

```python
import pandas as pd

# データフレーム形式の回答データ
df = pd.DataFrame({
    'subject': ['S001', 'S002', 'S003'],
    'question_1': ['Very Accurate', 'Moderately Accurate', 'Very Inaccurate'],
    'question_2': ['Moderately Accurate', 'Very Accurate', 'Neither Accurate nor Inaccurate'],
    # ... question_120まで
})

# スコアを計算
scores_df = scorer.score_from_dataframe(
    df,
    question_prefix='question_',
    method='mean'
)
# DataFrame with columns: N, E, O, A, C
```

## 互換性関数

元のノートブックコードとの互換性のための関数：

### score_neo_ffi()

```python
from personality_llm.scoring import score_neo_ffi

# NEO-FFI形式のDataFrame（テキスト回答）
df = pd.DataFrame({
    'subject': ['S001', 'S002'],
    'question_1': ['Agree', 'Disagree'],
    'question_2': ['Strongly Agree', 'Neutral'],
    # ... question_60まで
})

# スコアを計算（合計スコア）
scores = score_neo_ffi(df)
# DataFrame with columns: subject, Neuroticism, Extraversion, Openness, Agreeableness, Conscientiousness
```

## 完全なスコアリングパイプライン

### 例：単一被験者の評価

```python
import json
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI

def assess_personality(diary_text: str, api_key: str) -> dict:
    """
    日記テキストからパーソナリティスコアを計算
    """
    # 初期化
    client = LLMClient(model=GPT_41_MINI, api_key=api_key, verbose=False)
    prompt_builder = PromptBuilder()
    scorer = TraitScorer(IPIP_NEO_120)

    # 全項目に対してLLM評価
    responses = {}
    for item in IPIP_NEO_120.items:
        prompt = prompt_builder.build_ipip_prompt(diary_text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            answer = json.loads(response.choices[0].message.content)['response']
            responses[item.index] = answer
        else:
            responses[item.index] = None

    # スコア計算
    domain_scores = scorer.calculate_domain_scores(responses)
    facet_scores = scorer.calculate_facet_scores(responses)

    return {
        'domains': domain_scores,
        'facets': facet_scores
    }

# 使用例
results = assess_personality(diary_text, api_key)
print(f"神経症傾向: {results['domains']['N']:.2f}")
print(f"外向性: {results['domains']['E']:.2f}")
```

### 例：バッチ処理

```python
import pandas as pd
from personality_llm.scoring import ResponseMapper, TraitScorer
from personality_llm.questionnaires import IPIP_NEO_120

def process_batch_responses(raw_df: pd.DataFrame) -> pd.DataFrame:
    """
    生の回答データをスコアに変換
    """
    mapper = ResponseMapper(scale='ipip')
    scorer = TraitScorer(IPIP_NEO_120)
    reverse_items = set(IPIP_NEO_120.get_reverse_keyed_indices())

    # 回答を数値に変換
    df = raw_df.copy()
    for i in range(1, 121):
        col = f'question_{i}'
        if col in df.columns:
            is_reverse = i in reverse_items
            df[col] = df[col].apply(
                lambda x: mapper.to_numeric(x, reverse=is_reverse)
            )

    # ドメインスコアを計算
    domain_indices = IPIP_NEO_120.get_domain_indices()
    for domain, indices in domain_indices.items():
        cols = [f'question_{i}' for i in indices]
        df[domain] = df[cols].mean(axis=1)

    return df[['subject'] + list(domain_indices.keys())]
```

## スコアの解釈

### スコア範囲

- **平均スコア**: 0.0 - 4.0
- **中央値**: 2.0（理論上のニュートラルポイント）

### 解釈ガイドライン

| スコア範囲 | 解釈 |
|-----------|------|
| 0.0 - 1.0 | 非常に低い |
| 1.0 - 2.0 | 低い |
| 2.0 - 2.5 | 平均よりやや低い |
| 2.5 - 3.0 | 平均よりやや高い |
| 3.0 - 4.0 | 高い |
| > 3.5 | 非常に高い |

**注意**: これらは相対的な解釈であり、規範データとの比較なしには慎重に解釈する必要があります。

## エラーハンドリング

### 欠損データの処理

```python
# NaNを含む回答
responses = {
    1: "Very Accurate",
    2: None,  # 欠損
    3: "Invalid response",  # 無効
    # ...
}

# calculate_domain_scores は NaN を無視して平均を計算
domain_scores = scorer.calculate_domain_scores(responses)
# NaN値は nanmean で除外される
```

### 検証

```python
def validate_responses(responses: dict) -> tuple:
    """回答の検証"""
    valid_count = 0
    invalid_items = []

    for idx, response in responses.items():
        score = mapper.to_numeric(response)
        if np.isnan(score):
            invalid_items.append(idx)
        else:
            valid_count += 1

    return valid_count, invalid_items

valid, invalid = validate_responses(responses)
print(f"有効回答: {valid}/120")
print(f"無効項目: {invalid}")
```

## 関連ページ

- [[Questionnaires|質問紙]]
- [[Analysis|分析]]
- [[Tutorial-Single-Subject|単一被験者チュートリアル]]
