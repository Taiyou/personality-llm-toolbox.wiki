# 質問紙リファレンス (Questionnaires)

このツールキットでサポートされているパーソナリティ質問紙の詳細ドキュメントです。

## 概要

| 質問紙 | 項目数 | ドメイン | ファセット | Likertスケール |
|--------|-------|---------|-----------|---------------|
| IPIP-NEO-120 | 120 | 5 | 30 | Very Inaccurate → Very Accurate |
| NEO-FFI | 60 | 5 | なし | Strongly Disagree → Strongly Agree |

## IPIP-NEO-120

### 概要

IPIP-NEO-120は、International Personality Item Pool (IPIP) に基づく120項目のパーソナリティ尺度です。Big Fiveの5ドメインと30ファセット（各ドメイン6ファセット）を測定します。

```python
from personality_llm.questionnaires import IPIP_NEO_120

# 総項目数
print(len(IPIP_NEO_120))  # 120

# 特定の項目にアクセス
item = IPIP_NEO_120[0]
print(item.text)      # "Worry about things"
print(item.domain)    # "N"
print(item.facet)     # "N1"
print(item.keyed)     # "plus"
```

### ドメインとファセット

#### 神経症傾向 (Neuroticism - N)

| ファセット | コード | 説明 | サンプル項目 |
|-----------|-------|------|-------------|
| 不安 | N1 | 心配や恐れの傾向 | "Worry about things" |
| 怒り | N2 | 怒りやすさ | "Get angry easily" |
| 抑うつ | N3 | 悲しみ、落ち込み | "Often feel blue" |
| 自意識 | N4 | 社会的不安 | "Find it difficult to approach others" |
| 衝動性 | N5 | 衝動の制御 | "Go on binges" |
| 脆弱性 | N6 | ストレス耐性 | "Panic easily" |

#### 外向性 (Extraversion - E)

| ファセット | コード | 説明 | サンプル項目 |
|-----------|-------|------|-------------|
| 温かさ | E1 | 対人的な親しみ | "Make friends easily" |
| 社交性 | E2 | 社会的交流の好み | "Love large parties" |
| 自己主張 | E3 | リーダーシップ | "Take charge" |
| 活動性 | E4 | エネルギーレベル | "Am always busy" |
| 刺激希求 | E5 | スリルの追求 | "Love excitement" |
| ポジティブ感情 | E6 | 幸福感の経験 | "Radiate joy" |

#### 開放性 (Openness - O)

| ファセット | コード | 説明 | サンプル項目 |
|-----------|-------|------|-------------|
| 空想 | O1 | 想像力の活用 | "Have a vivid imagination" |
| 審美性 | O2 | 芸術への感受性 | "Believe in the importance of art" |
| 感情 | O3 | 感情の豊かさ | "Experience my emotions intensely" |
| 行動 | O4 | 新しい経験への開放 | "Prefer variety to routine" |
| アイデア | O5 | 知的好奇心 | "Love to read challenging material" |
| 価値観 | O6 | 伝統への挑戦 | "Tend to vote for liberal candidates" |

#### 協調性 (Agreeableness - A)

| ファセット | コード | 説明 | サンプル項目 |
|-----------|-------|------|-------------|
| 信頼 | A1 | 他者への信頼 | "Trust others" |
| 正直さ | A2 | 率直さ | "Cheat to get ahead" (逆転) |
| 利他性 | A3 | 他者への関心 | "Love to help others" |
| 従順さ | A4 | 対立の回避 | "Love a good fight" (逆転) |
| 謙虚さ | A5 | 自己評価 | "Believe I am better than others" (逆転) |
| 優しさ | A6 | 共感性 | "Sympathize with the homeless" |

#### 誠実性 (Conscientiousness - C)

| ファセット | コード | 説明 | サンプル項目 |
|-----------|-------|------|-------------|
| 有能感 | C1 | 自己効力感 | "Complete tasks successfully" |
| 秩序 | C2 | 整理整頓 | "Like to tidy up" |
| 義務感 | C3 | 責任感 | "Keep my promises" |
| 達成志向 | C4 | 目標への努力 | "Work hard" |
| 自己規律 | C5 | 継続力 | "Am always prepared" |
| 熟慮 | C6 | 計画性 | "Jump into things without thinking" (逆転) |

### 項目の取得方法

```python
from personality_llm.questionnaires import IPIP_NEO_120

# 全項目
all_items = IPIP_NEO_120.items

# ドメイン別
n_items = IPIP_NEO_120.get_items_by_domain('N')  # 神経症傾向の24項目
e_items = IPIP_NEO_120.get_items_by_domain('E')  # 外向性の24項目

# ファセット別
anxiety_items = IPIP_NEO_120.get_items_by_facet('N1')  # 不安の4項目

# 質問テキストのリスト
question_texts = IPIP_NEO_120.get_question_texts()  # 全120項目
n_questions = IPIP_NEO_120.get_question_texts(domain='N')  # Nの24項目

# ドメインごとの項目インデックス
domain_indices = IPIP_NEO_120.get_domain_indices()
# {'N': [1, 6, 11, ...], 'E': [2, 7, 12, ...], ...}

# ファセットごとの項目インデックス
facet_indices = IPIP_NEO_120.get_facet_indices()
# {'N1': [1, 31, 61, 91], 'N2': [6, 36, 66, 96], ...}

# 逆転項目のインデックス
reverse_items = IPIP_NEO_120.get_reverse_keyed_indices()
# [9, 19, 24, 29, 30, ...]
```

### 項目オブジェクトの属性

```python
item = IPIP_NEO_120[0]

item.index           # 1（1ベースのインデックス）
item.text            # "Worry about things"
item.question_text   # "Question 1: Worry about things"
item.domain          # "N"
item.facet           # "N1"
item.keyed           # "plus" または "minus"
item.is_reverse_keyed  # False（keyedが"minus"の場合True）
```

### Likertスケール

```python
IPIP_NEO_120.LIKERT_SCALE = [
    "Very Inaccurate",        # 0
    "Moderately Inaccurate",  # 1
    "Neither Accurate nor Inaccurate",  # 2
    "Moderately Accurate",    # 3
    "Very Accurate",          # 4
]
```

## NEO-FFI

### 概要

NEO-FFI（NEO Five-Factor Inventory）は60項目のBig Five尺度です。各ドメインに12項目が含まれます。

**注意**: NEO-FFIの項目テキストは著作権で保護されているため、このライブラリにはプレースホルダーが含まれています。実際の項目は正規のソースから取得してください。

```python
from personality_llm.questionnaires import NEO_FFI

# 総項目数
print(len(NEO_FFI))  # 60

# ドメインインデックス
domain_indices = NEO_FFI.get_domain_indices()
# {'N': [1, 6, 11, 16, 21, 26, 31, 36, 41, 46, 51, 56], ...}

# 逆転項目
reverse_items = NEO_FFI.get_reverse_keyed_indices()
# [1, 16, 31, 46, 12, 27, 42, 57, ...]
```

### ドメイン項目番号

| ドメイン | 項目番号 |
|---------|---------|
| N (神経症傾向) | 1, 6, 11, 16, 21, 26, 31, 36, 41, 46, 51, 56 |
| E (外向性) | 2, 7, 12, 17, 22, 27, 32, 37, 42, 47, 52, 57 |
| O (開放性) | 3, 8, 13, 18, 23, 28, 33, 38, 43, 48, 53, 58 |
| A (協調性) | 4, 9, 14, 19, 24, 29, 34, 39, 44, 49, 54, 59 |
| C (誠実性) | 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60 |

### 逆転項目

標準的なNEO-FFI採点に基づく逆転項目：

- **N**: 1, 16, 31, 46
- **E**: 12, 27, 42, 57
- **O**: 3, 8, 18, 23, 38, 48
- **A**: 9, 14, 24, 29, 39, 44, 54, 59
- **C**: 15, 30, 45, 55

### Likertスケール

```python
NEO_FFI.LIKERT_SCALE = [
    "Strongly Disagree",  # 0
    "Disagree",           # 1
    "Neutral",            # 2
    "Agree",              # 3
    "Strongly Agree",     # 4
]
```

## スコアリングとの統合

質問紙定義は `TraitScorer` と統合して使用します：

```python
from personality_llm.questionnaires import IPIP_NEO_120
from personality_llm.scoring import TraitScorer

# スコアラーを初期化
scorer = TraitScorer(IPIP_NEO_120)

# 回答データ（項目インデックス -> 回答テキスト）
responses = {
    1: "Very Accurate",
    2: "Moderately Inaccurate",
    3: "Very Accurate",
    # ... 全120項目
}

# ドメインスコアを計算
domain_scores = scorer.calculate_domain_scores(responses)
# {'N': 2.5, 'E': 3.1, 'O': 3.4, 'A': 2.8, 'C': 3.2}

# ファセットスコアを計算（IPIP-NEO-120のみ）
facet_scores = scorer.calculate_facet_scores(responses)
# {'N1': 2.8, 'N2': 2.2, ..., 'C6': 3.1}
```

## 関連ページ

- [[Scoring|スコアリング]]
- [[PromptBuilder|プロンプトビルダー]]
- [[Psychometrics|心理測定学的背景]]
