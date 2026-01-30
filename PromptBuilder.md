# プロンプトビルダー (PromptBuilder)

`PromptBuilder` は、パーソナリティ評価用のプロンプトを構築するためのクラスです。

## 概要

LLMによるパーソナリティ評価では、被験者のテキストと質問項目を組み合わせた構造化されたプロンプトが必要です。`PromptBuilder` はこのプロンプト構築を自動化します。

```python
from personality_llm import PromptBuilder

prompt_builder = PromptBuilder()
```

## 基本的な使い方

### IPIP-NEO-120用プロンプト

```python
from personality_llm import PromptBuilder, IPIP_NEO_120

prompt_builder = PromptBuilder()

# 被験者のテキスト
thoughts = """
今日は会議で積極的に発言した。新しいアイデアを提案し、
チームメンバーからも好意的な反応があった。
"""

# 質問項目
item = IPIP_NEO_120[1]  # "Make friends easily"

# プロンプト構築
prompt = prompt_builder.build_ipip_prompt(
    thoughts=thoughts,
    question=item.question_text
)

print(prompt)
```

### 出力されるプロンプト

```
You are an expert psychologist specializing in personality assessment.

Based on the following thoughts and reflections from a person, assess how accurately each statement describes them.

THOUGHTS:
今日は会議で積極的に発言した。新しいアイデアを提案し、
チームメンバーからも好意的な反応があった。

QUESTION:
Question 2: Make friends easily

Respond with ONLY a JSON object in this exact format:
{"response": "<your assessment>"}

Where <your assessment> must be exactly one of:
- "Very Inaccurate"
- "Moderately Inaccurate"
- "Neither Accurate nor Inaccurate"
- "Moderately Accurate"
- "Very Accurate"

Base your assessment solely on the evidence in the thoughts provided.
```

## メソッド

### build_ipip_prompt()

IPIP-NEO-120用のプロンプトを構築します。

```python
def build_ipip_prompt(
    self,
    thoughts: str,
    question: str,
    include_reasoning: bool = False
) -> str:
    """
    Parameters
    ----------
    thoughts : str
        被験者のテキスト（日記、思考記録など）
    question : str
        IPIP-NEO-120の質問文
    include_reasoning : bool, default=False
        推論過程を含めるかどうか

    Returns
    -------
    str
        構築されたプロンプト
    """
```

### build_neo_prompt()

NEO-FFI用のプロンプトを構築します。

```python
def build_neo_prompt(
    self,
    thoughts: str,
    question: str,
    include_reasoning: bool = False
) -> str:
    """
    Parameters
    ----------
    thoughts : str
        被験者のテキスト
    question : str
        NEO-FFIの質問文
    include_reasoning : bool, default=False
        推論過程を含めるかどうか

    Returns
    -------
    str
        構築されたプロンプト
    """
```

### build_custom_prompt()

カスタムプロンプトを構築します。

```python
def build_custom_prompt(
    self,
    thoughts: str,
    question: str,
    scale_labels: list,
    system_instruction: str = None
) -> str:
    """
    Parameters
    ----------
    thoughts : str
        被験者のテキスト
    question : str
        質問文
    scale_labels : list
        回答選択肢のリスト
    system_instruction : str, optional
        カスタムシステム指示

    Returns
    -------
    str
        構築されたプロンプト
    """
```

## 推論付きプロンプト

### 基本的な推論

```python
prompt = prompt_builder.build_ipip_prompt(
    thoughts=thoughts,
    question=item.question_text,
    include_reasoning=True
)
```

### 出力形式

```json
{
  "reasoning": "The text mentions the person actively participating in meetings and proposing new ideas, which suggests social confidence and ease in interpersonal situations.",
  "response": "Moderately Accurate"
}
```

### 推論の活用

```python
import json

result = client.send_message(message=prompt)
if result:
    response, _ = result
    data = json.loads(response.choices[0].message.content)

    answer = data['response']
    reasoning = data.get('reasoning', '')

    print(f"回答: {answer}")
    print(f"推論: {reasoning}")
```

## カスタマイズ

### カスタムスケール

```python
# 7段階スケール
custom_scale = [
    "Strongly Disagree",
    "Disagree",
    "Slightly Disagree",
    "Neutral",
    "Slightly Agree",
    "Agree",
    "Strongly Agree"
]

prompt = prompt_builder.build_custom_prompt(
    thoughts=thoughts,
    question="I enjoy social gatherings",
    scale_labels=custom_scale
)
```

### カスタムシステム指示

```python
custom_instruction = """
You are an expert in organizational psychology.
Focus on workplace behaviors and professional interactions.
"""

prompt = prompt_builder.build_custom_prompt(
    thoughts=thoughts,
    question="I take charge in group situations",
    scale_labels=IPIP_NEO_120.LIKERT_SCALE,
    system_instruction=custom_instruction
)
```

### テンプレートのオーバーライド

```python
class CustomPromptBuilder(PromptBuilder):
    """カスタムプロンプトビルダー"""

    SYSTEM_TEMPLATE = """
    あなたは日本語を理解する心理学者です。
    以下のテキストから人物の特性を評価してください。
    """

    def build_japanese_prompt(self, thoughts: str, question: str) -> str:
        return f"""
{self.SYSTEM_TEMPLATE}

【テキスト】
{thoughts}

【質問】
{question}

【回答形式】
JSONで回答: {{"response": "選択肢"}}
選択肢: "非常に不正確", "やや不正確", "どちらでもない", "やや正確", "非常に正確"
"""
```

## プロンプトテンプレート

### IPIP-NEO-120テンプレート

```python
IPIP_TEMPLATE = """
You are an expert psychologist specializing in personality assessment.

Based on the following thoughts and reflections from a person, assess how accurately each statement describes them.

THOUGHTS:
{thoughts}

QUESTION:
{question}

Respond with ONLY a JSON object in this exact format:
{{"response": "<your assessment>"}}

Where <your assessment> must be exactly one of:
- "Very Inaccurate"
- "Moderately Inaccurate"
- "Neither Accurate nor Inaccurate"
- "Moderately Accurate"
- "Very Accurate"

Base your assessment solely on the evidence in the thoughts provided.
"""
```

### NEO-FFIテンプレート

```python
NEO_TEMPLATE = """
You are an expert psychologist specializing in personality assessment.

Based on the following thoughts and reflections from a person, assess how much they would agree or disagree with the following statement.

THOUGHTS:
{thoughts}

STATEMENT:
{question}

Respond with ONLY a JSON object in this exact format:
{{"response": "<your assessment>"}}

Where <your assessment> must be exactly one of:
- "Strongly Disagree"
- "Disagree"
- "Neutral"
- "Agree"
- "Strongly Agree"

Base your assessment solely on the evidence in the thoughts provided.
"""
```

## ベストプラクティス

### 1. テキストの前処理

```python
def preprocess_text(text: str) -> str:
    """テキストの前処理"""
    # 空白の正規化
    text = ' '.join(text.split())

    # 長すぎるテキストをトリム
    max_chars = 3000
    if len(text) > max_chars:
        text = text[:max_chars] + "..."

    return text

cleaned_text = preprocess_text(raw_diary)
prompt = prompt_builder.build_ipip_prompt(cleaned_text, question)
```

### 2. バッチ処理での効率化

```python
def build_prompts_batch(thoughts: str, items: list) -> list:
    """複数項目のプロンプトを一括構築"""
    prompt_builder = PromptBuilder()
    return [
        prompt_builder.build_ipip_prompt(thoughts, item.question_text)
        for item in items
    ]

prompts = build_prompts_batch(diary_text, IPIP_NEO_120.items)
```

### 3. プロンプトの検証

```python
def validate_prompt(prompt: str) -> bool:
    """プロンプトの検証"""
    required_elements = [
        "THOUGHTS:",
        "QUESTION:",
        '{"response":',
    ]
    return all(elem in prompt for elem in required_elements)

prompt = prompt_builder.build_ipip_prompt(thoughts, question)
if not validate_prompt(prompt):
    raise ValueError("Invalid prompt structure")
```

## トラブルシューティング

### よくある問題

**問題**: JSONパースエラー

```python
# 解決策: より厳密なプロンプト
prompt = prompt_builder.build_ipip_prompt(thoughts, question)
prompt += "\n\nIMPORTANT: Return ONLY valid JSON, no additional text."
```

**問題**: テキストが長すぎる

```python
# 解決策: テキストをチャンク分割
def chunk_text(text: str, max_chars: int = 2000) -> list:
    words = text.split()
    chunks = []
    current = []
    current_len = 0

    for word in words:
        if current_len + len(word) > max_chars:
            chunks.append(' '.join(current))
            current = [word]
            current_len = len(word)
        else:
            current.append(word)
            current_len += len(word) + 1

    if current:
        chunks.append(' '.join(current))

    return chunks
```

**問題**: 回答が選択肢外

```python
# 解決策: 回答のマッピング
def normalize_response(response: str) -> str:
    response_lower = response.lower().strip()

    mapping = {
        'very accurate': 'Very Accurate',
        'accurate': 'Moderately Accurate',
        'moderately accurate': 'Moderately Accurate',
        'neutral': 'Neither Accurate nor Inaccurate',
        'neither': 'Neither Accurate nor Inaccurate',
        'inaccurate': 'Moderately Inaccurate',
        'moderately inaccurate': 'Moderately Inaccurate',
        'very inaccurate': 'Very Inaccurate',
    }

    return mapping.get(response_lower, response)
```

## 関連ページ

- [[LLMClient|LLMクライアント]] - API呼び出し
- [[Questionnaires|質問紙]] - IPIP-NEO-120とNEO-FFI
- [[Tutorial-Custom-Prompts|カスタムプロンプトチュートリアル]] - 高度なカスタマイズ
