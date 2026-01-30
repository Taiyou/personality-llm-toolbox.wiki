# 心理測定学的背景 (Psychometrics)

このページでは、LLMによるパーソナリティ評価の理論的背景と心理測定学的概念を説明します。

## Big Fiveモデル

### 概要

Big Five（Five-Factor Model, FFM）は、パーソナリティ心理学で最も広く使用されているモデルです。数十年の研究に基づき、5つの基本的なパーソナリティ次元が特定されています。

### 5つの次元

| 次元 | 英語名 | 高い場合 | 低い場合 |
|------|--------|---------|---------|
| **N** | Neuroticism | 感情的に不安定、ストレスに弱い | 落ち着いている、安定 |
| **E** | Extraversion | 社交的、エネルギッシュ | 内向的、控えめ |
| **O** | Openness | 好奇心旺盛、創造的 | 実用的、伝統的 |
| **A** | Agreeableness | 協力的、信頼的 | 競争的、懐疑的 |
| **C** | Conscientiousness | 組織的、目標志向 | 柔軟、自発的 |

### 歴史的発展

```
1930s: Allport & Odbert - 特性記述語の研究
  ↓
1940s: Cattell - 16因子モデル
  ↓
1960s: Norman - 5因子構造の提案
  ↓
1980s: Costa & McCrae - NEO-PI-R開発
  ↓
1990s: Goldberg - IPIP（パブリックドメイン）
  ↓
2020s: LLMによるゼロショット評価（本研究）
```

## IPIP-NEO-120

### 構造

IPIP-NEO-120は、International Personality Item Pool (IPIP) から派生した120項目の質問紙です。

```
IPIP-NEO-120
├── Neuroticism (24項目)
│   ├── N1: Anxiety (4項目)
│   ├── N2: Anger (4項目)
│   ├── N3: Depression (4項目)
│   ├── N4: Self-Consciousness (4項目)
│   ├── N5: Immoderation (4項目)
│   └── N6: Vulnerability (4項目)
├── Extraversion (24項目)
│   ├── E1: Friendliness → Warmth
│   ├── E2: Gregariousness
│   ├── E3: Assertiveness
│   ├── E4: Activity Level
│   ├── E5: Excitement-Seeking
│   └── E6: Cheerfulness → Positive Emotions
├── Openness (24項目)
│   ├── O1: Imagination → Fantasy
│   ├── O2: Artistic Interests → Aesthetics
│   ├── O3: Emotionality → Feelings
│   ├── O4: Adventurousness → Actions
│   ├── O5: Intellect → Ideas
│   └── O6: Liberalism → Values
├── Agreeableness (24項目)
│   ├── A1: Trust
│   ├── A2: Morality → Straightforwardness
│   ├── A3: Altruism
│   ├── A4: Cooperation → Compliance
│   ├── A5: Modesty
│   └── A6: Sympathy → Tender-Mindedness
└── Conscientiousness (24項目)
    ├── C1: Self-Efficacy → Competence
    ├── C2: Orderliness → Order
    ├── C3: Dutifulness
    ├── C4: Achievement-Striving
    ├── C5: Self-Discipline
    └── C6: Cautiousness → Deliberation
```

### 採点

#### Likertスケール

| 回答 | スコア |
|------|--------|
| Very Inaccurate | 0 |
| Moderately Inaccurate | 1 |
| Neither Accurate nor Inaccurate | 2 |
| Moderately Accurate | 3 |
| Very Accurate | 4 |

#### 逆転項目

約半数の項目は逆転採点されます。例：
- "Use others for my own ends" (A2) → 「非常に正確」= 低いA
- "Cheat to get ahead" (A2) → 「非常に正確」= 低いA

```python
# 逆転採点の例
if item.keyed == 'minus':
    score = 4 - raw_score
else:
    score = raw_score
```

## 信頼性 (Reliability)

### 内的整合性

**Cronbach's α** は、項目間の一貫性を測定します。

数式:
```
α = (k / (k-1)) × (1 - Σσᵢ² / σₜ²)

k = 項目数
σᵢ² = 各項目の分散
σₜ² = 合計スコアの分散
```

#### 解釈基準

| α値 | 解釈 | 推奨 |
|-----|------|------|
| ≥ 0.90 | 優秀 | 臨床使用可 |
| 0.80 - 0.89 | 良好 | 研究使用可 |
| 0.70 - 0.79 | 許容範囲 | 探索的研究 |
| < 0.70 | 疑問あり | 注意が必要 |

### 元論文での結果

Wright et al. (2025) の報告:

| ドメイン | 自己報告α | LLM予測α |
|---------|----------|----------|
| N | 0.92 | 0.89 |
| E | 0.90 | 0.87 |
| O | 0.85 | 0.82 |
| A | 0.88 | 0.85 |
| C | 0.89 | 0.86 |

## 妥当性 (Validity)

### 収束的妥当性

同じ構成概念を測定する異なる方法間の相関。

```
         方法2
         ↙
構成概念 → 高相関が期待される
         ↘
         方法1
```

#### LLM予測 vs 自己報告

| ドメイン | r | 解釈 |
|---------|---|------|
| N | 0.51 | 中-強 |
| E | 0.60 | 強 |
| O | 0.46 | 中 |
| A | 0.31 | 中 |
| C | 0.29 | 中 |

### 弁別的妥当性

異なる構成概念間では低い相関が期待される。

```
構成概念A ←→ 低相関が期待される ←→ 構成概念B
```

### 基準関連妥当性

外的基準との関連。

| 外的基準 | 関連するドメイン | 期待される関係 |
|---------|-----------------|--------------|
| うつ傾向 | N | 正の相関 |
| 社会的活動 | E | 正の相関 |
| 創造性 | O | 正の相関 |
| 対人関係の質 | A | 正の相関 |
| 学業成績 | C | 正の相関 |

## 他者評価との比較

### 情報提供者研究

Vazire (2006) のメタ分析:

| 比較 | 平均r | 範囲 |
|------|-------|------|
| 自己-家族 | 0.43 | 0.37-0.48 |
| 自己-友人 | 0.35 | 0.29-0.40 |
| 家族-友人 | 0.30 | 0.25-0.35 |
| **自己-LLM** | **0.43** | **0.29-0.60** |

### 解釈

LLMによる予測は：
- 家族による評価と同程度の妥当性
- 友人による評価よりやや高い妥当性
- 特に外向性(E)で高い精度

## プロファイル類似性

### プロファイル相関

個人のパーソナリティプロファイル全体の類似性を評価。

```python
# 2つのプロファイル
profile_A = [N_A, E_A, O_A, A_A, C_A]
profile_B = [N_B, E_B, O_B, A_B, C_B]

# Pearson相関で比較
r_profile = pearsonr(profile_A, profile_B)
```

### 意義

- 高いプロファイル相関 = パーソナリティの「形」が一致
- 低い平均差 = パーソナリティの「レベル」が一致

## LLMの利点と限界

### 利点

1. **スケーラビリティ**
   - 大量のテキストデータを処理可能
   - ファインチューニング不要

2. **一貫性**
   - 評価者の疲労がない
   - 同じプロンプトで一貫した評価

3. **透明性**
   - 推論過程を取得可能（reasoning機能）
   - 引用に基づく説明

### 限界

1. **テキスト依存**
   - 記録されていない側面は評価できない
   - 自己呈示バイアスの影響

2. **文脈理解**
   - 皮肉・ユーモアの解釈に限界
   - 文化的ニュアンス

3. **プライバシー**
   - 個人テキストの外部送信
   - データ保護の考慮

## 推奨される使用方法

### 適切な使用

- 研究目的での大規模スクリーニング
- 自己報告の補完情報
- 縦断的変化のモニタリング
- 言語に基づくパーソナリティ研究

### 不適切な使用

- 臨床診断の単独根拠
- 採用・選抜の決定
- 法的手続きでの証拠
- 同意なしの評価

## 参考文献

### 主要論文

1. Wright, A. G. C., et al. (2025). Assessing Personality Using Zero-Shot Generative AI Scoring of Brief Open-Ended Text. *PsyArXiv*.

2. Costa, P. T., & McCrae, R. R. (1992). Revised NEO Personality Inventory (NEO-PI-R) and NEO Five-Factor Inventory (NEO-FFI) professional manual.

3. Goldberg, L. R. (1999). A broad-bandwidth, public-domain, personality inventory measuring the lower-level facets of several five-factor models. *Personality Psychology in Europe*, 7, 7-28.

4. Vazire, S. (2006). Informant reports: A cheap, fast, and easy method for personality assessment. *Journal of Research in Personality*, 40, 472-481.

### 追加リソース

- [IPIP公式サイト](https://ipip.ori.org/)
- [Open Psychometrics](https://openpsychometrics.org/)

## 関連ページ

- [[Questionnaires|質問紙]]
- [[Analysis|分析]]
- [[Original-Research|元論文の解説]]
