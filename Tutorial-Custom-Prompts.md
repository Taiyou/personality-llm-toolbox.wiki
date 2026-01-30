# チュートリアル: カスタムプロンプト (Custom Prompts)

独自のプロンプトを作成してパーソナリティ評価をカスタマイズする方法を説明します。

## 概要

デフォルトのプロンプトテンプレートは多くの場合で適切ですが、特定のユースケースでは独自のプロンプトが必要になることがあります。このチュートリアルでは、プロンプトのカスタマイズ方法を学びます。

## 基本的なカスタマイズ

### プロンプトテンプレートの構造

```python
# デフォルトのIPIPプロンプト構造
DEFAULT_IPIP_TEMPLATE = """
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

### 簡単なカスタマイズ

```python
from personality_llm import PromptBuilder

class CustomPromptBuilder(PromptBuilder):
    """カスタムプロンプトビルダー"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        # 追加の文脈を加える
        context = kwargs.get('context', '')

        return f"""
You are an expert psychologist specializing in personality assessment.
{context}

Based on the following thoughts and reflections from a person, assess how accurately each statement describes them.

THOUGHTS:
{thoughts}

QUESTION:
{question}

Respond with ONLY a JSON object: {{"response": "<assessment>"}}

Valid responses:
- "Very Inaccurate"
- "Moderately Inaccurate"
- "Neither Accurate nor Inaccurate"
- "Moderately Accurate"
- "Very Accurate"
"""

# 使用例
builder = CustomPromptBuilder()
prompt = builder.build_ipip_prompt(
    thoughts="今日は会議で積極的に発言した...",
    question="Make friends easily",
    context="Focus on workplace behaviors."
)
```

## 日本語プロンプト

### 日本語テンプレート

```python
class JapanesePromptBuilder(PromptBuilder):
    """日本語プロンプトビルダー"""

    TEMPLATE = """
あなたはパーソナリティ評価を専門とする心理学者です。

以下のテキストに基づいて、各ステートメントがこの人物をどの程度正確に表しているかを評価してください。

【テキスト】
{thoughts}

【質問】
{question}

以下の形式でJSONのみで回答してください：
{{"response": "<評価>"}}

評価は以下のいずれかを選択してください：
- "非常に不正確"
- "やや不正確"
- "どちらでもない"
- "やや正確"
- "非常に正確"

テキストに示された証拠のみに基づいて評価してください。
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(thoughts=thoughts, question=question)


# 日本語スケールのマッピング
JAPANESE_SCALE_MAPPING = {
    "非常に不正確": 0,
    "やや不正確": 1,
    "どちらでもない": 2,
    "やや正確": 3,
    "非常に正確": 4
}
```

### 使用例

```python
builder = JapanesePromptBuilder()

# 日本語の質問に翻訳
japanese_questions = {
    "Worry about things": "物事を心配する",
    "Make friends easily": "簡単に友達を作る",
    "Have a vivid imagination": "豊かな想像力を持っている",
}

prompt = builder.build_ipip_prompt(
    thoughts="今日は新しいプロジェクトのキックオフがあった...",
    question=japanese_questions["Make friends easily"]
)

# 回答をスコアに変換
def japanese_to_score(response: str, reverse: bool = False) -> int:
    score = JAPANESE_SCALE_MAPPING.get(response, 2)
    return 4 - score if reverse else score
```

## 推論付きプロンプト

### 詳細な推論を要求

```python
class ReasoningPromptBuilder(PromptBuilder):
    """推論付きプロンプトビルダー"""

    TEMPLATE = """
You are an expert psychologist specializing in personality assessment.

Based on the following thoughts and reflections from a person, assess how accurately each statement describes them.

THOUGHTS:
{thoughts}

QUESTION:
{question}

First, analyze the text and identify specific evidence relevant to the question.
Then, provide your assessment.

Respond with a JSON object in this exact format:
{{
    "evidence": ["quote or observation 1", "quote or observation 2"],
    "reasoning": "your explanation of how the evidence supports your assessment",
    "confidence": "high/medium/low",
    "response": "<your assessment>"
}}

Valid responses for "response":
- "Very Inaccurate"
- "Moderately Inaccurate"
- "Neither Accurate nor Inaccurate"
- "Moderately Accurate"
- "Very Accurate"
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(thoughts=thoughts, question=question)
```

### 推論結果の処理

```python
import json

def parse_reasoning_response(response_text: str) -> dict:
    """推論付き回答をパース"""
    try:
        data = json.loads(response_text)
        return {
            'evidence': data.get('evidence', []),
            'reasoning': data.get('reasoning', ''),
            'confidence': data.get('confidence', 'medium'),
            'response': data.get('response', ''),
            'raw': response_text
        }
    except json.JSONDecodeError:
        return {
            'evidence': [],
            'reasoning': '',
            'confidence': 'low',
            'response': '',
            'raw': response_text,
            'error': 'JSON parse error'
        }

# 使用例
builder = ReasoningPromptBuilder()
prompt = builder.build_ipip_prompt(thoughts, question)
result = client.send_message(message=prompt)

if result:
    response, _ = result
    parsed = parse_reasoning_response(response.choices[0].message.content)

    print(f"回答: {parsed['response']}")
    print(f"信頼度: {parsed['confidence']}")
    print(f"証拠: {parsed['evidence']}")
    print(f"推論: {parsed['reasoning']}")
```

## ドメイン特化プロンプト

### 職場行動に特化

```python
class WorkplaceBehaviorPromptBuilder(PromptBuilder):
    """職場行動評価用プロンプトビルダー"""

    TEMPLATE = """
You are an industrial-organizational psychologist specializing in workplace personality assessment.

Based on the following work diary entries, assess how accurately each statement describes this employee's typical workplace behavior.

WORK DIARY:
{thoughts}

BEHAVIORAL STATEMENT:
{question}

Consider:
- Interactions with colleagues and supervisors
- Task completion and work habits
- Communication style
- Response to workplace challenges

Respond with ONLY a JSON object:
{{"response": "<assessment>", "workplace_relevance": "high/medium/low"}}

Valid assessments:
- "Very Inaccurate"
- "Moderately Inaccurate"
- "Neither Accurate nor Inaccurate"
- "Moderately Accurate"
- "Very Accurate"
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(thoughts=thoughts, question=question)
```

### 学術環境に特化

```python
class AcademicPromptBuilder(PromptBuilder):
    """学術環境評価用プロンプトビルダー"""

    TEMPLATE = """
You are an educational psychologist assessing student personality traits.

Based on the following learning journal entries, assess how accurately each statement describes this student.

LEARNING JOURNAL:
{thoughts}

TRAIT STATEMENT:
{question}

Consider:
- Study habits and learning approaches
- Interactions with peers and instructors
- Academic motivation and goals
- Response to academic challenges

Respond with ONLY: {{"response": "<assessment>"}}

Assessments: "Very Inaccurate", "Moderately Inaccurate", "Neither Accurate nor Inaccurate", "Moderately Accurate", "Very Accurate"
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(thoughts=thoughts, question=question)
```

## Few-shot プロンプト

### 例示付きプロンプト

```python
class FewShotPromptBuilder(PromptBuilder):
    """Few-shotプロンプトビルダー"""

    EXAMPLES = """
Example 1:
TEXT: "I spent the weekend at home reading. Large gatherings make me uncomfortable."
QUESTION: "Make friends easily"
RESPONSE: {"response": "Moderately Inaccurate"}

Example 2:
TEXT: "I organized a team dinner and everyone had a great time. I love bringing people together."
QUESTION: "Make friends easily"
RESPONSE: {"response": "Very Accurate"}

Example 3:
TEXT: "Work was busy today. I focused on my tasks without much interaction with coworkers."
QUESTION: "Make friends easily"
RESPONSE: {"response": "Neither Accurate nor Inaccurate"}
"""

    TEMPLATE = """
You are an expert psychologist. Based on text samples, assess how accurately statements describe a person.

Here are some examples:
{examples}

Now assess this case:
TEXT: {thoughts}
QUESTION: {question}

Respond with ONLY: {{"response": "<assessment>"}}

Valid: "Very Inaccurate", "Moderately Inaccurate", "Neither Accurate nor Inaccurate", "Moderately Accurate", "Very Accurate"
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(
            examples=self.EXAMPLES,
            thoughts=thoughts,
            question=question
        )
```

## カスタムスケール

### 7段階スケール

```python
class SevenPointScalePromptBuilder(PromptBuilder):
    """7段階スケールプロンプトビルダー"""

    SCALE = [
        "Strongly Disagree",
        "Disagree",
        "Slightly Disagree",
        "Neutral",
        "Slightly Agree",
        "Agree",
        "Strongly Agree"
    ]

    TEMPLATE = """
You are an expert psychologist specializing in personality assessment.

Based on the following text, assess how much this person would agree or disagree with the statement.

TEXT:
{thoughts}

STATEMENT:
{question}

Respond with ONLY: {{"response": "<assessment>"}}

Valid assessments:
{scale_options}
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        scale_str = "\n".join([f'- "{s}"' for s in self.SCALE])
        return self.TEMPLATE.format(
            thoughts=thoughts,
            question=question,
            scale_options=scale_str
        )


# 7段階スケールのマッピング
SEVEN_POINT_MAPPING = {
    "Strongly Disagree": 0,
    "Disagree": 1,
    "Slightly Disagree": 2,
    "Neutral": 3,
    "Slightly Agree": 4,
    "Agree": 5,
    "Strongly Agree": 6
}
```

### 視覚的アナログスケール風

```python
class NumericScalePromptBuilder(PromptBuilder):
    """数値スケールプロンプトビルダー"""

    TEMPLATE = """
You are an expert psychologist. Rate how accurately the statement describes the person on a scale of 0-100.

TEXT:
{thoughts}

STATEMENT:
{question}

Respond with ONLY: {{"score": <number>, "response": "<category>"}}

Score interpretation:
- 0-20: Very Inaccurate
- 21-40: Moderately Inaccurate
- 41-60: Neither Accurate nor Inaccurate
- 61-80: Moderately Accurate
- 81-100: Very Accurate

Provide both the numeric score and the categorical response.
"""

    def build_ipip_prompt(self, thoughts: str, question: str, **kwargs) -> str:
        return self.TEMPLATE.format(thoughts=thoughts, question=question)
```

## プロンプトの検証

### プロンプトバリデーター

```python
class PromptValidator:
    """プロンプトの検証"""

    REQUIRED_ELEMENTS = [
        '{thoughts}',  # テキストプレースホルダー
        '{question}',  # 質問プレースホルダー
        'response',    # 回答キーワード
    ]

    @classmethod
    def validate_template(cls, template: str) -> tuple:
        """テンプレートを検証"""
        errors = []
        warnings = []

        for elem in cls.REQUIRED_ELEMENTS:
            if elem not in template:
                errors.append(f"Missing required element: {elem}")

        if 'JSON' not in template and 'json' not in template:
            warnings.append("Template doesn't mention JSON format")

        if len(template) > 4000:
            warnings.append("Template is very long, may cause token issues")

        return errors, warnings

    @classmethod
    def test_prompt(cls, builder, sample_text: str, sample_question: str) -> dict:
        """プロンプトをテスト"""
        try:
            prompt = builder.build_ipip_prompt(sample_text, sample_question)
            return {
                'success': True,
                'prompt_length': len(prompt),
                'prompt_preview': prompt[:500] + '...' if len(prompt) > 500 else prompt
            }
        except Exception as e:
            return {
                'success': False,
                'error': str(e)
            }


# 使用例
validator = PromptValidator()

# テンプレート検証
errors, warnings = validator.validate_template(CustomPromptBuilder.TEMPLATE)
if errors:
    print("Errors:", errors)
if warnings:
    print("Warnings:", warnings)

# 実際のプロンプト生成テスト
result = validator.test_prompt(
    CustomPromptBuilder(),
    "Sample text...",
    "Sample question"
)
print(result)
```

## ベストプラクティス

### 1. プロンプトの明確性

```python
# 良い例: 明確で具体的
GOOD_PROMPT = """
Respond with ONLY a JSON object: {"response": "<assessment>"}
Valid values: "Very Inaccurate", "Moderately Inaccurate", "Neither", "Moderately Accurate", "Very Accurate"
"""

# 悪い例: 曖昧
BAD_PROMPT = """
Please respond appropriately based on the text.
"""
```

### 2. 出力フォーマットの強制

```python
# JSONフォーマットを強制するプロンプト末尾
FORMAT_ENFORCEMENT = """

IMPORTANT:
1. Return ONLY valid JSON
2. No additional text before or after the JSON
3. Use exactly one of the valid response options
"""
```

### 3. エッジケースの処理

```python
def build_robust_prompt(thoughts: str, question: str) -> str:
    """エッジケースを考慮したプロンプト"""

    # 空のテキストの処理
    if not thoughts or not thoughts.strip():
        thoughts = "[No text provided]"

    # 長すぎるテキストの切り詰め
    max_length = 3000
    if len(thoughts) > max_length:
        thoughts = thoughts[:max_length] + "... [truncated]"

    return f"""
Based on the text below (or lack thereof), assess the statement.
If insufficient information is available, respond with "Neither Accurate nor Inaccurate".

TEXT:
{thoughts}

STATEMENT:
{question}

Response: {{"response": "<assessment>"}}
"""
```

## 関連ページ

- [[PromptBuilder|プロンプトビルダー]] - 基本的なプロンプト構築
- [[LLMClient|LLMクライアント]] - API呼び出し
- [[Scoring|スコアリング]] - 回答の数値変換
