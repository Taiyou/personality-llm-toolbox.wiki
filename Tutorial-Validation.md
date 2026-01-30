# チュートリアル: 妥当性検証 (Validation)

LLMによるパーソナリティ評価の妥当性を検証する方法を説明します。

## 概要

LLM評価の信頼性と妥当性を確認することは、研究利用において非常に重要です。このチュートリアルでは、自己報告との比較、内的整合性の評価、多特性多方法行列（MTMM）による検証方法を学びます。

## 準備

### 必要なインポート

```python
import numpy as np
import pandas as pd
from scipy import stats
from personality_llm.analysis import PsychometricAnalyzer
from personality_llm.questionnaires import IPIP_NEO_120
from personality_llm.scoring import TraitScorer
```

### サンプルデータ

```python
# LLMによる予測スコア
llm_scores = pd.DataFrame({
    'subject_id': ['S001', 'S002', 'S003', 'S004', 'S005'],
    'N': [2.1, 3.2, 1.8, 2.9, 2.5],
    'E': [3.5, 2.1, 3.8, 2.4, 3.0],
    'O': [3.2, 2.8, 3.5, 2.2, 3.1],
    'A': [3.0, 2.5, 3.2, 2.8, 3.4],
    'C': [3.4, 2.9, 3.6, 2.1, 3.2]
})

# 自己報告スコア（ゴールドスタンダード）
self_report = pd.DataFrame({
    'subject_id': ['S001', 'S002', 'S003', 'S004', 'S005'],
    'N': [2.3, 3.0, 1.6, 3.1, 2.4],
    'E': [3.3, 2.3, 3.9, 2.2, 2.8],
    'O': [3.4, 2.5, 3.3, 2.4, 3.0],
    'A': [2.8, 2.7, 3.0, 2.9, 3.2],
    'C': [3.5, 3.1, 3.4, 2.0, 3.0]
})
```

## 1. 収束的妥当性（Convergent Validity）

### ドメインレベルの相関

```python
from personality_llm.analysis import PsychometricAnalyzer

analyzer = PsychometricAnalyzer()

# 各ドメインの相関を計算
domains = ['N', 'E', 'O', 'A', 'C']
correlations = {}

for domain in domains:
    r, ci_low, ci_high, p = analyzer.pearsonr_with_ci(
        llm_scores[domain].values,
        self_report[domain].values
    )
    correlations[domain] = {
        'r': r,
        'ci_95': (ci_low, ci_high),
        'p': p
    }

# 結果表示
print("収束的妥当性: LLM予測 vs 自己報告")
print("=" * 60)
print(f"{'ドメイン':^12} {'r':^8} {'95% CI':^20} {'p値':^10}")
print("-" * 60)
for domain, vals in correlations.items():
    ci = f"[{vals['ci_95'][0]:.2f}, {vals['ci_95'][1]:.2f}]"
    print(f"{domain:^12} {vals['r']:^8.2f} {ci:^20} {vals['p']:^10.4f}")
```

### 出力例

```
収束的妥当性: LLM予測 vs 自己報告
============================================================
  ドメイン       r           95% CI            p値
------------------------------------------------------------
     N        0.92     [0.85, 0.96]         0.0001
     E        0.88     [0.79, 0.94]         0.0003
     O        0.85     [0.74, 0.92]         0.0008
     A        0.78     [0.64, 0.88]         0.0021
     C        0.91     [0.83, 0.95]         0.0002
```

### 解釈基準

| 相関係数 r | 解釈 |
|-----------|------|
| 0.70以上 | 強い収束的妥当性 |
| 0.50-0.69 | 中程度の収束的妥当性 |
| 0.30-0.49 | 弱い収束的妥当性 |
| 0.30未満 | 妥当性に懸念 |

## 2. 内的整合性（Internal Consistency）

### Cronbach's Alpha

```python
# 項目レベルの回答データが必要
item_responses = pd.DataFrame({
    'subject_id': ['S001', 'S002', 'S003', 'S004', 'S005'],
    'item_1': [3, 4, 2, 3, 3],  # N1
    'item_6': [2, 3, 2, 4, 2],  # N1
    'item_11': [2, 4, 1, 3, 3], # N1
    'item_16': [3, 3, 2, 3, 2], # N1
    # ... 他の項目
})

def calculate_alpha_for_domain(df: pd.DataFrame, domain: str) -> float:
    """特定ドメインのCronbach's αを計算"""
    # ドメインの項目インデックスを取得
    indices = IPIP_NEO_120.get_domain_indices()[domain]
    cols = [f'item_{i}' for i in indices if f'item_{i}' in df.columns]

    if len(cols) < 2:
        return np.nan

    data = df[cols].values
    return analyzer.cronbachs_alpha(data)

# 各ドメインのαを計算
alphas = {}
for domain in domains:
    alpha = calculate_alpha_for_domain(item_responses, domain)
    alphas[domain] = alpha

print("\n内的整合性: Cronbach's Alpha")
print("=" * 40)
for domain, alpha in alphas.items():
    interpretation = "優秀" if alpha >= 0.9 else "良好" if alpha >= 0.8 else "許容" if alpha >= 0.7 else "要注意"
    print(f"{domain}: α = {alpha:.3f} ({interpretation})")
```

### ファセットレベルのα

```python
facet_alphas = {}
facet_indices = IPIP_NEO_120.get_facet_indices()

for facet_code, indices in facet_indices.items():
    cols = [f'item_{i}' for i in indices if f'item_{i}' in item_responses.columns]
    if len(cols) >= 2:
        data = item_responses[cols].values
        facet_alphas[facet_code] = analyzer.cronbachs_alpha(data)

# ドメインごとにグループ化して表示
for domain in domains:
    print(f"\n【{domain}ドメイン】")
    for i in range(1, 7):
        facet = f"{domain}{i}"
        if facet in facet_alphas:
            print(f"  {facet}: α = {facet_alphas[facet]:.3f}")
```

## 3. 多特性多方法行列（MTMM）

### MTMM行列の生成

```python
# 複数のLLMモデルでの評価結果
model_results = {
    'GPT-4.1': llm_scores[domains].values,
    'Claude-3.7': pd.DataFrame({
        'N': [2.0, 3.1, 1.9, 2.8, 2.6],
        'E': [3.4, 2.0, 3.7, 2.5, 3.1],
        'O': [3.3, 2.9, 3.4, 2.3, 3.0],
        'A': [3.1, 2.4, 3.1, 2.7, 3.3],
        'C': [3.3, 2.8, 3.5, 2.2, 3.1]
    })[domains].values,
    'Self-Report': self_report[domains].values
}

# MTMM行列を生成
mtmm_matrix = analyzer.generate_mtmm_matrix(
    data_dict=model_results,
    trait_names=domains
)

print("\n多特性多方法行列 (MTMM)")
print(mtmm_matrix.round(2))
```

### MTMM行列の視覚化

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_mtmm_matrix(mtmm: pd.DataFrame, save_path: str = None):
    """MTMM行列のヒートマップを作成"""
    fig, ax = plt.subplots(figsize=(12, 10))

    # ヒートマップ
    sns.heatmap(
        mtmm,
        annot=True,
        fmt='.2f',
        cmap='RdYlGn',
        center=0,
        vmin=-1,
        vmax=1,
        ax=ax
    )

    ax.set_title('Multi-Trait Multi-Method Matrix', fontsize=14)
    plt.tight_layout()

    if save_path:
        plt.savefig(save_path, dpi=300, bbox_inches='tight')

    plt.show()

plot_mtmm_matrix(mtmm_matrix, 'mtmm_matrix.png')
```

### MTMM分析の解釈

```python
def analyze_mtmm(mtmm: pd.DataFrame, methods: list, traits: list) -> dict:
    """MTMM行列から妥当性指標を抽出"""
    results = {
        'convergent_validity': [],  # 同特性異方法（対角）
        'discriminant_validity_heterotrait_monomethod': [],  # 異特性同方法
        'discriminant_validity_heterotrait_heteromethod': []  # 異特性異方法
    }

    n_methods = len(methods)
    n_traits = len(traits)

    # 収束的妥当性（同特性異方法の相関）
    for i, trait in enumerate(traits):
        for m1 in range(n_methods):
            for m2 in range(m1 + 1, n_methods):
                row = f"{methods[m1]}_{trait}"
                col = f"{methods[m2]}_{trait}"
                if row in mtmm.index and col in mtmm.columns:
                    results['convergent_validity'].append(mtmm.loc[row, col])

    # 弁別的妥当性
    for m1 in range(n_methods):
        for m2 in range(n_methods):
            for t1 in range(n_traits):
                for t2 in range(t1 + 1, n_traits):
                    row = f"{methods[m1]}_{traits[t1]}"
                    col = f"{methods[m2]}_{traits[t2]}"
                    if row in mtmm.index and col in mtmm.columns:
                        r = mtmm.loc[row, col]
                        if m1 == m2:
                            results['discriminant_validity_heterotrait_monomethod'].append(r)
                        else:
                            results['discriminant_validity_heterotrait_heteromethod'].append(r)

    return {
        'mean_convergent': np.mean(results['convergent_validity']),
        'mean_discriminant_mono': np.mean(results['discriminant_validity_heterotrait_monomethod']),
        'mean_discriminant_hetero': np.mean(results['discriminant_validity_heterotrait_heteromethod'])
    }

mtmm_stats = analyze_mtmm(mtmm_matrix, list(model_results.keys()), domains)
print("\nMTMM分析結果:")
print(f"  収束的妥当性（平均）: {mtmm_stats['mean_convergent']:.3f}")
print(f"  弁別的妥当性（同方法）: {mtmm_stats['mean_discriminant_mono']:.3f}")
print(f"  弁別的妥当性（異方法）: {mtmm_stats['mean_discriminant_hetero']:.3f}")
```

### 妥当性の基準

良好なMTMM結果の条件：
1. **収束的妥当性** > 弁別的妥当性（同方法）
2. **収束的妥当性** > 弁別的妥当性（異方法）
3. 収束的妥当性が統計的に有意

## 4. プロファイル類似性

### 個人レベルのプロファイル比較

```python
def profile_correlation(profile1: np.ndarray, profile2: np.ndarray) -> float:
    """2つのプロファイル間の相関"""
    return np.corrcoef(profile1, profile2)[0, 1]

# 各被験者のプロファイル類似性
profile_similarities = []
for i, subject_id in enumerate(llm_scores['subject_id']):
    llm_profile = llm_scores[domains].iloc[i].values
    self_profile = self_report[domains].iloc[i].values

    r = profile_correlation(llm_profile, self_profile)
    profile_similarities.append({
        'subject_id': subject_id,
        'profile_r': r
    })

df_profiles = pd.DataFrame(profile_similarities)
print("\nプロファイル類似性:")
print(df_profiles)
print(f"\n平均プロファイル相関: {df_profiles['profile_r'].mean():.3f}")
```

### 平均絶対差（MAD）

```python
def mean_absolute_difference(pred: np.ndarray, actual: np.ndarray) -> float:
    """平均絶対差を計算"""
    return np.mean(np.abs(pred - actual))

# 各ドメインのMAD
mad_scores = {}
for domain in domains:
    mad = mean_absolute_difference(
        llm_scores[domain].values,
        self_report[domain].values
    )
    mad_scores[domain] = mad

print("\n平均絶対差 (MAD):")
for domain, mad in mad_scores.items():
    print(f"  {domain}: {mad:.3f}")
print(f"  全体: {np.mean(list(mad_scores.values())):.3f}")
```

## 5. 検証レポートの生成

### 完全な検証レポート

```python
def generate_validation_report(
    llm_scores: pd.DataFrame,
    self_report: pd.DataFrame,
    item_responses: pd.DataFrame = None,
    output_file: str = 'validation_report.txt'
):
    """検証レポートを生成"""
    domains = ['N', 'E', 'O', 'A', 'C']
    analyzer = PsychometricAnalyzer()

    lines = []
    lines.append("=" * 60)
    lines.append("パーソナリティ評価 妥当性検証レポート")
    lines.append("=" * 60)
    lines.append(f"被験者数: {len(llm_scores)}")
    lines.append("")

    # 1. 収束的妥当性
    lines.append("1. 収束的妥当性 (LLM vs 自己報告)")
    lines.append("-" * 40)
    for domain in domains:
        r, ci_low, ci_high, p = analyzer.pearsonr_with_ci(
            llm_scores[domain].values,
            self_report[domain].values
        )
        lines.append(f"  {domain}: r = {r:.3f} [{ci_low:.3f}, {ci_high:.3f}], p = {p:.4f}")
    lines.append("")

    # 2. 内的整合性
    if item_responses is not None:
        lines.append("2. 内的整合性 (Cronbach's Alpha)")
        lines.append("-" * 40)
        for domain in domains:
            indices = IPIP_NEO_120.get_domain_indices()[domain]
            cols = [f'item_{i}' for i in indices if f'item_{i}' in item_responses.columns]
            if len(cols) >= 2:
                alpha = analyzer.cronbachs_alpha(item_responses[cols].values)
                lines.append(f"  {domain}: α = {alpha:.3f}")
        lines.append("")

    # 3. プロファイル類似性
    lines.append("3. プロファイル類似性")
    lines.append("-" * 40)
    profile_rs = []
    for i in range(len(llm_scores)):
        llm_p = llm_scores[domains].iloc[i].values
        self_p = self_report[domains].iloc[i].values
        r = np.corrcoef(llm_p, self_p)[0, 1]
        profile_rs.append(r)
    lines.append(f"  平均プロファイル相関: {np.mean(profile_rs):.3f}")
    lines.append(f"  標準偏差: {np.std(profile_rs):.3f}")
    lines.append(f"  最小値: {np.min(profile_rs):.3f}")
    lines.append(f"  最大値: {np.max(profile_rs):.3f}")
    lines.append("")

    # 4. MAD
    lines.append("4. 平均絶対差 (MAD)")
    lines.append("-" * 40)
    for domain in domains:
        mad = np.mean(np.abs(llm_scores[domain] - self_report[domain]))
        lines.append(f"  {domain}: {mad:.3f}")
    lines.append("")

    # レポート出力
    report = "\n".join(lines)
    print(report)

    with open(output_file, 'w') as f:
        f.write(report)

    return report

# レポート生成
report = generate_validation_report(llm_scores, self_report)
```

## 次のステップ

- [[Analysis|分析ツール]] - 詳細な分析機能
- [[Psychometrics|心理測定学]] - 理論的背景
- [[Model-Comparison|モデル比較]] - LLMモデル間の比較
