# モデル比較 (Model Comparison)

異なるLLMモデル間でのパーソナリティ評価性能を比較する方法を説明します。

## 概要

personality-llm-toolboxは複数のLLMモデルをサポートしており、モデル間の性能比較が可能です。

## サポートモデル

### 利用可能なモデル

```python
from personality_llm.client import (
    GPT_41,           # OpenAI GPT-4.1
    GPT_41_MINI,      # OpenAI GPT-4.1 Mini（推奨）
    CLAUDE_SONNET,    # Anthropic Claude 3.7 Sonnet
    CLAUDE_HAIKU,     # Anthropic Claude 3.7 Haiku
    GEMINI_FLASH,     # Google Gemini 2.5 Flash
    GEMINI_PRO,       # Google Gemini 2.5 Pro
    LLAMA_4_SCOUT,    # Meta Llama 4 Scout
    LLAMA_4_MAVERICK, # Meta Llama 4 Maverick
    QWEN3_235B,       # Alibaba Qwen3 235B
    GROK_3,           # xAI Grok 3
    GROK_3_MINI,      # xAI Grok 3 Mini
)
```

### モデル特性

| モデル | コスト | 速度 | 精度（目安） | 推奨用途 |
|--------|--------|------|-------------|---------|
| GPT-4.1 Mini | $$ | 速い | 高 | 大規模バッチ処理 |
| GPT-4.1 | $$$ | 中 | 非常に高 | 高精度が必要な研究 |
| Claude 3.7 Sonnet | $$$ | 中 | 非常に高 | 推論付き評価 |
| Claude 3.7 Haiku | $$ | 速い | 高 | コスト重視 |
| Gemini 2.5 Flash | $ | 非常に速い | 中-高 | 探索的分析 |
| Llama 4 Scout | $ | 速い | 中-高 | オープンソース重視 |
| Qwen3 235B | $$ | 中 | 高 | 多言語対応 |

## モデル比較の実行

### 基本的な比較

```python
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI, CLAUDE_SONNET, GEMINI_FLASH
import os
import json
import pandas as pd

# テスト被験者のテキスト
test_text = """
今日は新しいプロジェクトのキックオフがあった。
チームメンバーとの初顔合わせで、少し緊張したが、
積極的に自己紹介をして、いくつかのアイデアを提案した。
帰りに同僚とカフェに寄って、仕事の話で盛り上がった。
"""

# 比較するモデル
models = [GPT_41_MINI, CLAUDE_SONNET, GEMINI_FLASH]
api_key = os.environ.get('OPENROUTER_API_KEY')

def evaluate_with_model(model, text: str, items: list) -> dict:
    """特定モデルで評価"""
    client = LLMClient(model=model, api_key=api_key, verbose=False)
    prompt_builder = PromptBuilder()
    responses = {}

    for item in items[:10]:  # テスト用に10項目
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[item.index] = answer
            except:
                responses[item.index] = None

    cost, _, _ = client.get_usage_stats()
    return {
        'model': model.model_id,
        'responses': responses,
        'cost': cost
    }

# 各モデルで評価
results = []
for model in models:
    print(f"評価中: {model.model_id}")
    result = evaluate_with_model(model, test_text, IPIP_NEO_120.items)
    results.append(result)
    print(f"  コスト: ${result['cost']:.4f}")
```

### モデル間の一致度

```python
from itertools import combinations
import numpy as np

def calculate_agreement(responses1: dict, responses2: dict) -> float:
    """2つのモデル間の回答一致率"""
    common_items = set(responses1.keys()) & set(responses2.keys())
    if not common_items:
        return 0.0

    matches = sum(1 for i in common_items if responses1[i] == responses2[i])
    return matches / len(common_items)

# ペアワイズ一致率
print("\nモデル間一致率:")
for (r1, r2) in combinations(results, 2):
    agreement = calculate_agreement(r1['responses'], r2['responses'])
    print(f"  {r1['model']} vs {r2['model']}: {agreement:.1%}")
```

## 体系的なモデル比較

### 比較フレームワーク

```python
class ModelComparator:
    """モデル比較クラス"""

    def __init__(self, models: list, api_key: str):
        self.models = models
        self.api_key = api_key
        self.results = {}

    def run_comparison(
        self,
        subjects_data: dict,
        questionnaire,
        sample_size: int = None
    ) -> pd.DataFrame:
        """複数モデルで比較評価を実行"""

        items = questionnaire.items
        if sample_size:
            items = items[:sample_size]

        for model in self.models:
            print(f"\n処理中: {model.model_id}")
            model_results = {}

            for subject_id, text in subjects_data.items():
                responses = self._evaluate_subject(model, text, items)
                model_results[subject_id] = responses

            self.results[model.model_id] = model_results

        return self._create_comparison_df()

    def _evaluate_subject(self, model, text: str, items: list) -> dict:
        """単一被験者の評価"""
        client = LLMClient(model=model, api_key=self.api_key, verbose=False)
        prompt_builder = PromptBuilder()
        scorer = TraitScorer(IPIP_NEO_120)
        responses = {}

        for item in items:
            prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
            result = client.send_message(message=prompt)

            if result:
                response, _ = result
                try:
                    answer = json.loads(response.choices[0].message.content)['response']
                    responses[item.index] = answer
                except:
                    pass

        return scorer.calculate_domain_scores(responses)

    def _create_comparison_df(self) -> pd.DataFrame:
        """比較結果をDataFrameに変換"""
        rows = []
        for model_id, subjects in self.results.items():
            for subject_id, scores in subjects.items():
                row = {
                    'model': model_id,
                    'subject_id': subject_id,
                    **scores
                }
                rows.append(row)
        return pd.DataFrame(rows)


# 使用例
comparator = ModelComparator(
    models=[GPT_41_MINI, CLAUDE_SONNET, GEMINI_FLASH],
    api_key=api_key
)

df = comparator.run_comparison(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    sample_size=20  # テスト用に20項目
)
```

## 統計的分析

### モデル間相関

```python
from scipy import stats

def compare_models_correlation(df: pd.DataFrame, domain: str) -> pd.DataFrame:
    """モデル間のドメインスコア相関を計算"""
    models = df['model'].unique()
    correlation_matrix = pd.DataFrame(index=models, columns=models)

    for m1 in models:
        for m2 in models:
            scores1 = df[df['model'] == m1].set_index('subject_id')[domain]
            scores2 = df[df['model'] == m2].set_index('subject_id')[domain]

            # 共通被験者のみ
            common = scores1.index.intersection(scores2.index)
            if len(common) > 2:
                r, _ = stats.pearsonr(scores1[common], scores2[common])
                correlation_matrix.loc[m1, m2] = r

    return correlation_matrix.astype(float)

# 各ドメインの相関行列
for domain in ['N', 'E', 'O', 'A', 'C']:
    print(f"\n{domain}ドメインのモデル間相関:")
    corr = compare_models_correlation(df, domain)
    print(corr.round(3))
```

### ICC（級内相関係数）

```python
from personality_llm.analysis import PsychometricAnalyzer

def calculate_icc(df: pd.DataFrame, domain: str) -> float:
    """ICCを計算（モデル間の一致度）"""
    # Wide format に変換
    pivot = df.pivot(index='subject_id', columns='model', values=domain)

    # Two-way random effects, absolute agreement
    analyzer = PsychometricAnalyzer()
    return analyzer.calculate_icc(pivot.values)

# 各ドメインのICC
print("\nICC（モデル間一致度）:")
for domain in ['N', 'E', 'O', 'A', 'C']:
    icc = calculate_icc(df, domain)
    interpretation = "優秀" if icc > 0.9 else "良好" if icc > 0.75 else "中程度" if icc > 0.5 else "低い"
    print(f"  {domain}: {icc:.3f} ({interpretation})")
```

## 可視化

### モデル比較プロット

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_model_comparison(df: pd.DataFrame, domains: list = None):
    """モデル比較のプロット"""
    if domains is None:
        domains = ['N', 'E', 'O', 'A', 'C']

    fig, axes = plt.subplots(1, len(domains), figsize=(15, 4))

    for i, domain in enumerate(domains):
        ax = axes[i]
        sns.boxplot(data=df, x='model', y=domain, ax=ax)
        ax.set_title(f'{domain}ドメイン')
        ax.set_xlabel('')
        ax.tick_params(axis='x', rotation=45)

    plt.tight_layout()
    plt.savefig('model_comparison.png', dpi=300, bbox_inches='tight')
    plt.show()

plot_model_comparison(df)
```

### Bland-Altman プロット

```python
def bland_altman_plot(model1_scores: pd.Series, model2_scores: pd.Series,
                       model1_name: str, model2_name: str, domain: str):
    """Bland-Altmanプロット"""
    mean = (model1_scores + model2_scores) / 2
    diff = model1_scores - model2_scores

    mean_diff = diff.mean()
    std_diff = diff.std()

    fig, ax = plt.subplots(figsize=(8, 6))

    ax.scatter(mean, diff, alpha=0.6)
    ax.axhline(mean_diff, color='red', linestyle='--', label=f'Mean: {mean_diff:.3f}')
    ax.axhline(mean_diff + 1.96*std_diff, color='gray', linestyle=':',
               label=f'+1.96 SD: {mean_diff + 1.96*std_diff:.3f}')
    ax.axhline(mean_diff - 1.96*std_diff, color='gray', linestyle=':',
               label=f'-1.96 SD: {mean_diff - 1.96*std_diff:.3f}')

    ax.set_xlabel(f'Mean of {model1_name} and {model2_name}')
    ax.set_ylabel(f'Difference ({model1_name} - {model2_name})')
    ax.set_title(f'Bland-Altman Plot: {domain}')
    ax.legend()

    plt.tight_layout()
    plt.savefig(f'bland_altman_{domain}.png', dpi=300)
    plt.show()

# 2モデル間の比較
m1_scores = df[df['model'] == 'openai/gpt-4.1-mini'].set_index('subject_id')['E']
m2_scores = df[df['model'] == 'anthropic/claude-3.7-sonnet'].set_index('subject_id')['E']
bland_altman_plot(m1_scores, m2_scores, 'GPT-4.1-Mini', 'Claude-3.7-Sonnet', 'E')
```

## コストパフォーマンス分析

### コスト効率の比較

```python
def analyze_cost_performance(models: list, api_key: str, test_text: str) -> pd.DataFrame:
    """コストパフォーマンス分析"""
    results = []

    for model in models:
        client = LLMClient(model=model, api_key=api_key, verbose=False)
        prompt_builder = PromptBuilder()

        # 10項目でテスト
        import time
        start_time = time.time()

        for item in IPIP_NEO_120.items[:10]:
            prompt = prompt_builder.build_ipip_prompt(test_text, item.question_text)
            client.send_message(message=prompt)

        elapsed = time.time() - start_time
        cost, prompt_tokens, completion_tokens = client.get_usage_stats()

        results.append({
            'model': model.model_id,
            'cost_per_10_items': cost,
            'cost_per_120_items': cost * 12,
            'time_per_10_items': elapsed,
            'time_per_120_items': elapsed * 12,
            'tokens_per_item': (prompt_tokens + completion_tokens) / 10
        })

    return pd.DataFrame(results)

cost_df = analyze_cost_performance(models, api_key, test_text)
print("\nコストパフォーマンス分析:")
print(cost_df.round(4))
```

### ROI計算

```python
def calculate_roi(comparison_df: pd.DataFrame, cost_df: pd.DataFrame,
                   baseline_model: str, domain: str = 'E') -> pd.DataFrame:
    """精度向上に対するコスト増加のROIを計算"""

    # ベースラインモデルとの相関（精度の代理指標）
    baseline_scores = comparison_df[comparison_df['model'] == baseline_model]
    baseline_scores = baseline_scores.set_index('subject_id')[domain]

    results = []
    baseline_cost = cost_df[cost_df['model'] == baseline_model]['cost_per_120_items'].values[0]

    for model in comparison_df['model'].unique():
        if model == baseline_model:
            continue

        model_scores = comparison_df[comparison_df['model'] == model]
        model_scores = model_scores.set_index('subject_id')[domain]

        common = baseline_scores.index.intersection(model_scores.index)
        if len(common) > 2:
            corr, _ = stats.pearsonr(baseline_scores[common], model_scores[common])

            model_cost = cost_df[cost_df['model'] == model]['cost_per_120_items'].values[0]
            cost_ratio = model_cost / baseline_cost

            results.append({
                'model': model,
                'correlation_with_baseline': corr,
                'cost_ratio': cost_ratio,
                'performance_per_cost': corr / cost_ratio
            })

    return pd.DataFrame(results)
```

## ベストプラクティス

### モデル選択ガイドライン

```python
def recommend_model(
    budget: str,          # 'low', 'medium', 'high'
    accuracy_priority: str,  # 'low', 'medium', 'high'
    speed_priority: str      # 'low', 'medium', 'high'
) -> str:
    """用途に応じたモデル推奨"""

    recommendations = {
        ('low', 'low', 'high'): 'google/gemini-2.5-flash',
        ('low', 'medium', 'medium'): 'openai/gpt-4.1-mini',
        ('medium', 'high', 'medium'): 'anthropic/claude-3.7-sonnet',
        ('high', 'high', 'low'): 'openai/gpt-4.1',
    }

    key = (budget, accuracy_priority, speed_priority)
    return recommendations.get(key, 'openai/gpt-4.1-mini')

# 使用例
model = recommend_model(
    budget='medium',
    accuracy_priority='high',
    speed_priority='medium'
)
print(f"推奨モデル: {model}")
```

## 関連ページ

- [[LLMClient|LLMクライアント]] - モデル設定
- [[Cost-Optimization|コスト最適化]] - コスト削減戦略
- [[Tutorial-Validation|妥当性検証]] - 精度の検証方法
