# チュートリアル: 単一被験者の評価

このチュートリアルでは、一人の被験者のテキストデータからBig Fiveパーソナリティを評価する方法を説明します。

## 目標

- 日記テキストから全120項目のIPIP-NEO-120評価を実行
- ドメインスコア（N, E, O, A, C）を計算
- ファセットスコア（30ファセット）を計算
- 結果を解釈して可視化

## 準備

### 必要なインポート

```python
import os
import json
import numpy as np
import pandas as pd
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI
from personality_llm.scoring import ResponseMapper
from personality_llm.analysis import PsychometricAnalyzer
```

### サンプルデータ

実際の使用では、被験者の日記や思考の記録を使用します：

```python
# サンプル日記テキスト（複数日分）
diary_entries = """
# 1日目
今日は新しいプロジェクトが始まった。チームメンバーとの顔合わせがあり、
少し緊張したが、みんなフレンドリーで安心した。夜は一人で読書をして過ごした。

# 2日目
プレゼンの準備で一日中忙しかった。細部まで確認しないと気が済まない性格なので、
何度も資料を見直した。明日のプレゼンがうまくいくか心配だ。

# 3日目
プレゼンは思ったより好評だった！質問にもしっかり答えられて自信がついた。
帰りに同僚と飲みに行って、いろんな話ができて楽しかった。

# 4日目
休日。美術館に行って印象派の展示を見た。モネの絵の前で長時間過ごした。
芸術に触れると心が豊かになる気がする。夕方は瞑想をした。

# 5日目
今日は少し落ち込んだ。些細なミスをして自分を責めてしまった。
でも夜に友人と電話で話して気分が良くなった。人と話すことの大切さを実感。
"""
```

## ステップ1: クライアントの初期化

```python
# APIキーの取得
api_key = os.environ.get('OPENROUTER_API_KEY')
if not api_key:
    raise ValueError("OPENROUTER_API_KEYを設定してください")

# クライアントの初期化
client = LLMClient(
    model=GPT_41_MINI,  # コスト効率重視
    api_key=api_key,
    verbose=True,
    halt_on_error=False,
    rpm_limit=100  # 安全なレート
)

# その他のコンポーネント
prompt_builder = PromptBuilder()
scorer = TraitScorer(IPIP_NEO_120)
mapper = ResponseMapper(scale='ipip')
```

## ステップ2: 全項目の評価

```python
def assess_all_items(text: str, client: LLMClient, prompt_builder: PromptBuilder) -> dict:
    """
    全120項目を評価してLLM回答を取得
    """
    responses = {}
    total_items = len(IPIP_NEO_120)

    print(f"評価開始: {total_items}項目")
    print("-" * 50)

    for i, item in enumerate(IPIP_NEO_120.items):
        # 進捗表示
        if (i + 1) % 10 == 0:
            print(f"進捗: {i + 1}/{total_items} ({(i + 1) / total_items * 100:.0f}%)")

        # プロンプト構築
        prompt = prompt_builder.build_ipip_prompt(
            thoughts=text,
            question=item.question_text
        )

        # LLMに送信
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[item.index] = answer
            except:
                print(f"  警告: 項目{item.index}のパースに失敗")
                responses[item.index] = None
        else:
            print(f"  警告: 項目{item.index}の取得に失敗")
            responses[item.index] = None

    print("-" * 50)
    print(f"完了: {len([r for r in responses.values() if r])}/{total_items}項目成功")

    return responses

# 評価実行
responses = assess_all_items(diary_entries, client, prompt_builder)
```

## ステップ3: スコアの計算

```python
# ドメインスコアを計算
domain_scores = scorer.calculate_domain_scores(responses)

# ファセットスコアを計算
facet_scores = scorer.calculate_facet_scores(responses)

# 結果を表示
print("\n" + "=" * 50)
print("ドメインスコア（0-4スケール）")
print("=" * 50)

domain_names = {
    'N': '神経症傾向 (Neuroticism)',
    'E': '外向性 (Extraversion)',
    'O': '開放性 (Openness)',
    'A': '協調性 (Agreeableness)',
    'C': '誠実性 (Conscientiousness)'
}

for domain, name in domain_names.items():
    score = domain_scores.get(domain, float('nan'))
    bar = '█' * int(score * 5) + '░' * (20 - int(score * 5))
    print(f"{name:35} {score:.2f} |{bar}|")
```

## ステップ4: ファセットの詳細分析

```python
print("\n" + "=" * 50)
print("ファセットスコア詳細")
print("=" * 50)

# ドメインごとにファセットを表示
facet_names = IPIP_NEO_120.FACET_NAMES

for domain in ['N', 'E', 'O', 'A', 'C']:
    print(f"\n【{domain_names[domain]}】")
    print("-" * 40)

    for i in range(1, 7):
        facet_code = f"{domain}{i}"
        facet_name = facet_names.get(facet_code, facet_code)
        score = facet_scores.get(facet_code, float('nan'))
        bar = '█' * int(score * 5) + '░' * (20 - int(score * 5))
        print(f"  {facet_code} {facet_name:25} {score:.2f} |{bar}|")
```

## ステップ5: 結果の保存

```python
# 結果をDataFrameにまとめる
results = {
    'subject_id': 'subject_001',
    **{f'domain_{d}': v for d, v in domain_scores.items()},
    **{f'facet_{f}': v for f, v in facet_scores.items()}
}

# 項目ごとの回答も保存
item_results = {
    'subject_id': 'subject_001',
    **{f'item_{k}': v for k, v in responses.items()}
}

# CSVに保存
pd.DataFrame([results]).to_csv('domain_facet_scores.csv', index=False)
pd.DataFrame([item_results]).to_csv('item_responses.csv', index=False)

print("\n結果を保存しました:")
print("  - domain_facet_scores.csv")
print("  - item_responses.csv")
```

## ステップ6: 使用統計

```python
# API使用統計を確認
cost, prompt_tokens, completion_tokens = client.get_usage_stats()

print("\n" + "=" * 50)
print("API使用統計")
print("=" * 50)
print(f"総コスト: ${cost:.4f}")
print(f"プロンプトトークン: {prompt_tokens:,}")
print(f"完了トークン: {completion_tokens:,}")
print(f"合計トークン: {prompt_tokens + completion_tokens:,}")
print(f"項目あたりコスト: ${cost / 120:.5f}")
```

## 完全なスクリプト

```python
#!/usr/bin/env python3
"""
単一被験者のパーソナリティ評価 - 完全版
"""

import os
import json
import numpy as np
import pandas as pd
from datetime import datetime
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI
from personality_llm.scoring import ResponseMapper


def main():
    # 設定
    api_key = os.environ.get('OPENROUTER_API_KEY')
    if not api_key:
        print("エラー: OPENROUTER_API_KEYを設定してください")
        return

    # 日記データ（実際は外部ファイルから読み込み）
    diary_text = """
    [ここに被験者の日記テキストを入力]
    """

    # 初期化
    client = LLMClient(
        model=GPT_41_MINI,
        api_key=api_key,
        verbose=False,
        halt_on_error=False
    )
    prompt_builder = PromptBuilder()
    scorer = TraitScorer(IPIP_NEO_120)

    # 評価実行
    print(f"評価開始: {datetime.now()}")
    responses = {}

    for i, item in enumerate(IPIP_NEO_120.items):
        if (i + 1) % 20 == 0:
            print(f"進捗: {i + 1}/120")

        prompt = prompt_builder.build_ipip_prompt(diary_text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[item.index] = answer
            except:
                responses[item.index] = None
        else:
            responses[item.index] = None

    # スコア計算
    domain_scores = scorer.calculate_domain_scores(responses)
    facet_scores = scorer.calculate_facet_scores(responses)

    # 結果表示
    print("\n=== 結果 ===")
    for d, s in domain_scores.items():
        print(f"{d}: {s:.2f}")

    # 統計
    cost, _, _ = client.get_usage_stats()
    print(f"\n総コスト: ${cost:.4f}")
    print(f"完了: {datetime.now()}")


if __name__ == '__main__':
    main()
```

## 次のステップ

- [[Tutorial-Batch-Processing|バッチ処理]] - 複数被験者の並列処理
- [[Tutorial-Validation|妥当性検証]] - 結果の検証方法
- [[Cost-Optimization|コスト最適化]] - 費用を抑えるテクニック

## トラブルシューティング

### よくある問題

**一部の項目で回答が取得できない**
```python
# 失敗した項目を再試行
failed_items = [k for k, v in responses.items() if v is None]
for item_idx in failed_items:
    item = IPIP_NEO_120[item_idx - 1]
    # 再試行...
```

**コストが高すぎる**
- `GPT_41_MINI` を使用（最もコスト効率が良い）
- 特定のドメインのみ評価：
```python
n_items = IPIP_NEO_120.get_items_by_domain('N')  # 神経症傾向のみ
```

**処理時間が長い**
- [[Parallel-Processing|並列処理]] を参照
