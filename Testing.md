# テスト (Testing)

personality-llm-toolboxのテスト方法と、テストスイートの詳細を説明します。

## テストの実行

### 基本的な実行方法

```bash
# リポジトリをクローン
git clone https://github.com/Taiyou/personality-llm-toolbox.git
cd personality-llm-toolbox

# パッケージをインストール
pip install -e .

# テストを実行
python tests/test_all.py
```

### 期待される出力

```
============================================================
personality-llm-toolbox Test Suite
============================================================
=== Test 1: Basic Imports ===
✓ Main package imports successful
✓ PsychometricAnalyzer imported
✓ ParallelProcessor imported
✓ Model configs imported
✓ ResponseMapper imported

=== Test 2: IPIP-NEO-120 Questionnaire ===
✓ Total items: 120
✓ Domains: ['N', 'E', 'O', 'A', 'C']
  ✓ N: 24 items
  ✓ E: 24 items
  ✓ O: 24 items
  ✓ A: 24 items
  ✓ C: 24 items
✓ Total facets: 30
✓ All facets have 4 items

...

============================================================
Test Summary
============================================================
  ✓ PASSED: test_imports
  ✓ PASSED: test_ipip_neo_120
  ✓ PASSED: test_neo_ffi
  ✓ PASSED: test_prompt_builder
  ✓ PASSED: test_response_mapper
  ✓ PASSED: test_trait_scorer
  ✓ PASSED: test_psychometric_analyzer
  ✓ PASSED: test_llm_client_init
  ✓ PASSED: test_model_configs

Total: 9/9 tests passed
```

## テストスイートの構成

### Test 1: Basic Imports

全モジュールが正しくインポートできることを確認します。

```python
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, NEO_FFI, TraitScorer
from personality_llm.analysis import PsychometricAnalyzer
from personality_llm.parallel import ParallelProcessor
from personality_llm.client import GPT_41_MINI, CLAUDE_SONNET, GEMINI_FLASH
from personality_llm.scoring import ResponseMapper
```

### Test 2: IPIP-NEO-120 Questionnaire

IPIP-NEO-120質問紙の構造を検証します。

| チェック項目 | 期待値 |
|-------------|--------|
| 総項目数 | 120 |
| ドメイン数 | 5 (N, E, O, A, C) |
| 各ドメインの項目数 | 24 |
| ファセット数 | 30 |
| 各ファセットの項目数 | 4 |

### Test 3: NEO-FFI Questionnaire

NEO-FFI質問紙の構造を検証します。

| チェック項目 | 期待値 |
|-------------|--------|
| 総項目数 | 60 |
| ドメイン数 | 5 (N, E, O, A, C) |
| 各ドメインの項目数 | 12 |

### Test 4: PromptBuilder

プロンプト生成機能を検証します。

```python
builder = PromptBuilder()
prompt = builder.build_ipip_prompt(sample_text, question_text)

# チェック項目
# - プロンプトが生成される
# - サンプルテキストがプロンプトに含まれる
# - 質問テキストがプロンプトに含まれる
```

### Test 5: ResponseMapper

Likertスケールの数値変換を検証します。

| 回答 | 通常スコア | 逆転スコア |
|------|-----------|-----------|
| Very Accurate | 4 | 0 |
| Moderately Accurate | 3 | 1 |
| Neither Accurate nor Inaccurate | 2 | 2 |
| Moderately Inaccurate | 1 | 3 |
| Very Inaccurate | 0 | 4 |

### Test 6: TraitScorer

ドメインスコアとファセットスコアの計算を検証します。

```python
scorer = TraitScorer(IPIP_NEO_120)

# シミュレートした回答でテスト
responses = {1: 'Very Accurate', 2: 'Moderately Accurate', ...}

domain_scores = scorer.calculate_domain_scores(responses)
# {'N': 2.38, 'E': 2.46, 'O': 2.25, 'A': 1.83, 'C': 1.58}

facet_scores = scorer.calculate_facet_scores(responses)
# {'N1': 3.00, 'N2': 3.00, ..., 'C6': 1.50}
```

### Test 7: PsychometricAnalyzer

心理測定学的分析機能を検証します。

**Cronbach's Alpha:**
```python
analyzer = PsychometricAnalyzer()
alpha = analyzer.cronbachs_alpha(data)
# 期待値: 0.8 <= alpha <= 1.0 （信頼性のあるスケール）
```

**Pearson相関:**
```python
r, ci_low, ci_high, p = analyzer.pearsonr_with_ci(x, y)
# r: 相関係数
# ci_low, ci_high: 95%信頼区間
# p: p値
```

### Test 8: LLMClient Initialization

LLMクライアントの初期化を検証します（API呼び出しなし）。

```python
from personality_llm import LLMClient
from personality_llm.client import GPT_41_MINI, CLAUDE_SONNET, GEMINI_FLASH

# 各モデルでクライアントを初期化
client = LLMClient(model=GPT_41_MINI, api_key='test', verbose=False)
client = LLMClient(model=CLAUDE_SONNET, api_key='test', verbose=False)
client = LLMClient(model=GEMINI_FLASH, api_key='test', verbose=False)
```

### Test 9: Model Configurations

利用可能なモデル設定を検証します。

| モデル名 | Model ID |
|---------|----------|
| GPT-4.1 | openai/gpt-4.1 |
| GPT-4.1 Mini | openai/gpt-4.1-mini |
| Claude Sonnet | anthropic/claude-3.7-sonnet |
| Gemini Flash | google/gemini-2.5-flash-preview-05-20:thinking |
| Llama Maverick | meta-llama/llama-4-maverick |
| Qwen 235B | qwen/qwen3-235b-a22b |
| Grok 3 | x-ai/grok-3-beta |

## API接続テスト

APIキーが設定されている場合、実際のAPI接続をテストできます。

```python
import os
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120
from personality_llm.client import GPT_41_MINI

# 環境変数からAPIキーを取得
api_key = os.environ.get('OPENROUTER_API_KEY')

if api_key:
    client = LLMClient(model=GPT_41_MINI, api_key=api_key, verbose=True)
    builder = PromptBuilder()

    # テストプロンプト
    sample_text = "I love meeting new people and going to parties."
    item = IPIP_NEO_120[1]  # "Make friends easily"
    prompt = builder.build_ipip_prompt(sample_text, item.question_text)

    # API呼び出し
    result = client.send_message(message=prompt)

    if result:
        response, _ = result
        print(f"Response: {response.choices[0].message.content}")

        cost, prompt_tokens, completion_tokens = client.get_usage_stats()
        print(f"Cost: ${cost:.6f}")
        print(f"Tokens: {prompt_tokens + completion_tokens}")
```

## テストの追加

新しいテストを追加する場合：

```python
def test_new_feature():
    """Test X: New Feature"""
    print("\n=== Test X: New Feature ===")
    errors = []

    # テストロジック
    try:
        # 機能をテスト
        result = some_function()
        if result == expected:
            print("✓ Test passed")
        else:
            errors.append(f"Expected {expected}, got {result}")
    except Exception as e:
        errors.append(f"Exception: {e}")

    return len(errors) == 0, errors
```

`run_all_tests()` 関数の `tests` リストに追加：

```python
def run_all_tests():
    tests = [
        test_imports,
        test_ipip_neo_120,
        # ... 既存のテスト
        test_new_feature,  # 新しいテスト
    ]
```

## pytest での実行（オプション）

pytest を使用する場合：

```bash
pip install pytest

# テストを実行
pytest tests/test_all.py -v
```

pytest 形式に変換する場合：

```python
# tests/test_pytest.py
import pytest
from personality_llm import IPIP_NEO_120

def test_ipip_item_count():
    assert len(IPIP_NEO_120) == 120

def test_ipip_domains():
    domains = IPIP_NEO_120.get_domain_indices()
    assert list(domains.keys()) == ['N', 'E', 'O', 'A', 'C']

def test_ipip_items_per_domain():
    domains = IPIP_NEO_120.get_domain_indices()
    for domain, indices in domains.items():
        assert len(indices) == 24, f"Domain {domain} should have 24 items"
```

## CI/CD 統合

GitHub Actions での自動テスト：

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'

      - name: Install dependencies
        run: |
          pip install -e .

      - name: Run tests
        run: |
          python tests/test_all.py
```

## トラブルシューティング

### ImportError

```bash
# パッケージを再インストール
pip uninstall personality-llm-toolbox
pip install -e .
```

### テストが失敗する場合

1. Python バージョンを確認（3.8以上必要）
2. 依存関係を更新：`pip install -r requirements.txt`
3. パッケージを再インストール：`pip install -e .`

## 関連ページ

- [はじめに](Getting-Started) - 基本的な使い方
- [インストール](Installation) - セットアップ手順
- [トラブルシューティング](Troubleshooting) - 問題解決
