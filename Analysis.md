# 分析 (Analysis)

心理測定学的分析と妥当性検証のためのユーティリティを説明します。

## PsychometricAnalyzer

`PsychometricAnalyzer` は、パーソナリティ評価の信頼性と妥当性を分析するためのメソッドを提供します。

```python
from personality_llm.analysis import PsychometricAnalyzer

analyzer = PsychometricAnalyzer()
```

## 信頼性分析

### Cronbach's Alpha（クロンバックのα係数）

内的整合性の指標として最も広く使用される尺度です。

```python
import pandas as pd
import numpy as np

# 項目スコアのDataFrame（行=被験者、列=項目）
items_df = pd.DataFrame({
    'item_1': [3, 4, 2, 3, 4],
    'item_2': [4, 3, 3, 4, 4],
    'item_3': [2, 3, 2, 2, 3],
    'item_4': [3, 4, 3, 3, 4],
})

# αを計算
alpha = analyzer.cronbachs_alpha(items_df)
print(f"Cronbach's alpha: {alpha:.3f}")
```

#### 解釈ガイドライン

| α値 | 解釈 |
|-----|------|
| ≥ 0.90 | 優秀 |
| 0.80 - 0.89 | 良好 |
| 0.70 - 0.79 | 許容範囲 |
| 0.60 - 0.69 | 疑問あり |
| < 0.60 | 不十分 |

### ドメインごとのα計算

```python
from personality_llm.analysis import compute_domain_alphas
from personality_llm.questionnaires import IPIP_NEO_120

# 数値変換済みの回答DataFrame
df = pd.read_csv('responses_numeric.csv')

# ドメインインデックスを取得
domain_indices = IPIP_NEO_120.get_domain_indices()

# 各ドメインのαを計算
alphas = compute_domain_alphas(
    df,
    domain_indices,
    question_prefix='question_'
)

for domain, alpha in alphas.items():
    print(f"{domain}: α = {alpha:.3f}")
```

## 妥当性分析

### 収束的妥当性（Convergent Validity）

LLM予測と自己報告の相関を分析します。

```python
# LLM予測スコア
predicted = np.array([2.5, 3.2, 2.8, 3.5, 2.9, ...])

# 自己報告スコア（基準）
self_report = np.array([2.8, 3.0, 2.6, 3.6, 2.7, ...])

# 相関と信頼区間を計算
r, ci_low, ci_high, p = analyzer.pearsonr_with_ci(predicted, self_report)

print(f"r = {r:.3f}")
print(f"95% CI: [{ci_low:.3f}, {ci_high:.3f}]")
print(f"p = {p:.4f}")
```

#### 相関係数の解釈

| r値 | 解釈 |
|-----|------|
| 0.50 - 1.00 | 強い相関 |
| 0.30 - 0.49 | 中程度の相関 |
| 0.10 - 0.29 | 弱い相関 |
| < 0.10 | 無視できる相関 |

### 妥当性相関の一括計算

```python
# LLM予測DataFrameと自己報告DataFrame
predicted_df = pd.read_csv('llm_predictions.csv')
criterion_df = pd.read_csv('self_report.csv')

# 妥当性相関を計算
validity_results = analyzer.compute_validity_correlations(
    predicted_df,
    criterion_df,
    trait_columns=['N', 'E', 'O', 'A', 'C'],
    id_column='subject'
)

print(validity_results)
# DataFrame with columns: trait, r, ci_lower, ci_upper, p_value, p_formatted
```

## プロファイル分析

### プロファイル相関

個人のパーソナリティプロファイル全体の類似性を評価します。

```python
# 被験者1のプロファイル [N, E, O, A, C]
profile1 = np.array([2.5, 3.2, 3.0, 2.8, 3.5])

# 被験者2のプロファイル（または同一被験者の予測値）
profile2 = np.array([2.7, 3.0, 2.8, 2.9, 3.3])

# プロファイル相関
r = analyzer.profile_correlation(profile1, profile2)
print(f"Profile r = {r:.3f}")
```

### バッチプロファイル相関

```python
# 全被験者のプロファイル相関を計算
profile_rs = []
for i in range(len(predicted_df)):
    pred_profile = predicted_df[['N', 'E', 'O', 'A', 'C']].iloc[i].values
    true_profile = criterion_df[['N', 'E', 'O', 'A', 'C']].iloc[i].values
    r = analyzer.profile_correlation(pred_profile, true_profile)
    profile_rs.append(r)

mean_r = np.mean(profile_rs)
std_r = np.std(profile_rs)
print(f"Mean profile r = {mean_r:.3f} (SD = {std_r:.3f})")
```

## MTMM分析

### Multi-Trait Multi-Method (MTMM) マトリックス

複数の測定方法間の相関を分析します。

```python
# 方法1: 自己報告
self_report_df = pd.DataFrame({
    'N': self_report_n, 'E': self_report_e, 'O': self_report_o,
    'A': self_report_a, 'C': self_report_c
})

# 方法2: LLM予測
llm_df = pd.DataFrame({
    'N': llm_n, 'E': llm_e, 'O': llm_o, 'A': llm_a, 'C': llm_c
})

# 方法3: 他者評価（オプション）
informant_df = pd.DataFrame({
    'N': informant_n, 'E': informant_e, 'O': informant_o,
    'A': informant_a, 'C': informant_c
})

# MTMMマトリックスを生成
mtmm = analyzer.generate_mtmm_matrix(
    method_dfs=[self_report_df, llm_df, informant_df],
    method_names=['Self-Report', 'LLM', 'Informant'],
    lower_triangle_only=True
)

# Excelに保存
mtmm.to_excel('mtmm_matrix.xlsx')
```

### MTMMの解釈

MTMMマトリックスは以下を検証します：

1. **収束的妥当性（対角要素）**
   - 同じ特性の異なる測定間の相関
   - 高いほど良い（r > 0.30が望ましい）

2. **弁別的妥当性（非対角要素）**
   - 異なる特性の同じ/異なる測定間の相関
   - 収束的妥当性より低いほど良い

```
           Self-Report        LLM
           N    E    O    N    E    O
Self-N    1.0
Self-E   -0.2  1.0
Self-O    0.1  0.1  1.0
LLM-N    *0.5* 0.1  0.0  1.0       <- 収束的妥当性（高い）
LLM-E     0.0 *0.4* 0.1  -0.2 1.0   <- 収束的妥当性
LLM-O     0.0  0.1 *0.5* 0.1  0.1  1.0  <- 収束的妥当性
```

## 予測的妥当性

### 交差検証OLS回帰

```python
# 予測子（LIWC特徴量など）
X = liwc_features.values  # (n_samples, n_features)

# ターゲット（パーソナリティスコア）
y = domain_scores['N'].values  # (n_samples,)

# 5分割交差検証
mean_r, std_err = analyzer.cross_validate_ols(
    X, y,
    n_splits=5,
    random_state=42
)

print(f"Cross-validated R = {mean_r:.3f} (SE = {std_err:.3f})")
```

## 結果のフォーマット

### p値のフォーマット

```python
p = 0.00023
formatted = analyzer.format_p_value(p)
print(formatted)  # "p<0.001"

p = 0.034
formatted = analyzer.format_p_value(p)
print(formatted)  # "p=0.034"
```

### 結果テーブルの作成

```python
# 全ドメインの妥当性結果
results = []
for domain in ['N', 'E', 'O', 'A', 'C']:
    x = predicted_df[domain].values
    y = criterion_df[domain].values
    r, lo, hi, p = analyzer.pearsonr_with_ci(x, y)

    results.append({
        'Domain': domain,
        'r': f"{r:.3f}",
        '95% CI': f"[{lo:.3f}, {hi:.3f}]",
        'p': analyzer.format_p_value(p)
    })

results_df = pd.DataFrame(results)
print(results_df.to_string(index=False))
```

出力例：
```
Domain      r          95% CI         p
     N  0.514  [0.382, 0.627]   p<0.001
     E  0.601  [0.485, 0.698]   p<0.001
     O  0.462  [0.320, 0.585]   p<0.001
     A  0.309  [0.154, 0.447]   p=0.001
     C  0.294  [0.138, 0.435]   p=0.002
```

## ベンチマーク比較

### 参照データ（Vazire, 2006より）

LLM予測を他の評価方法と比較する際の参考値：

| 比較 | 典型的な r |
|------|-----------|
| 自己-家族 | 0.40 - 0.48 |
| 自己-友人 | 0.30 - 0.40 |
| 家族-友人 | 0.25 - 0.35 |
| 自己-LLM（本研究）| 0.30 - 0.60 |

```python
# ベンチマークとの比較をプロット
import matplotlib.pyplot as plt

domains = ['N', 'E', 'O', 'A', 'C']
llm_rs = [0.51, 0.60, 0.46, 0.31, 0.29]
family_rs = [0.43, 0.48, 0.43, 0.37, 0.42]
friend_rs = [0.33, 0.40, 0.37, 0.29, 0.38]

x = np.arange(len(domains))
width = 0.25

fig, ax = plt.subplots(figsize=(10, 6))
ax.bar(x - width, llm_rs, width, label='LLM')
ax.bar(x, family_rs, width, label='Family')
ax.bar(x + width, friend_rs, width, label='Friend')

ax.set_ylabel('Correlation (r)')
ax.set_xticks(x)
ax.set_xticklabels(domains)
ax.legend()
ax.set_ylim(0, 0.7)

plt.title('LLM vs. Traditional Informant Validity')
plt.tight_layout()
plt.savefig('validity_comparison.png')
```

## 関連ページ

- [[Scoring|スコアリング]]
- [[Psychometrics|心理測定学的背景]]
- [[Tutorial-Validation|妥当性検証チュートリアル]]
