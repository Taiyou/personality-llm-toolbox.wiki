# クイックスタート (Quick-Start)

5分で最初のパーソナリティ評価を実行しましょう。

## 前提条件

- Python 3.8以上がインストール済み
- OpenRouter APIキーを取得済み

## ステップ1: インストール（1分）

```bash
pip install personality-llm-toolbox
```

## ステップ2: APIキーの設定（1分）

```bash
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"
```

## ステップ3: 最初の評価を実行（3分）

以下のコードを `quick_test.py` として保存し、実行します：

```python
#!/usr/bin/env python3
"""
クイックスタート: 5項目だけで素早くテスト
"""
import os
import json
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120
from personality_llm.client import GPT_41_MINI
from personality_llm.scoring import ResponseMapper

# APIキー
api_key = os.environ.get('OPENROUTER_API_KEY')
if not api_key:
    print("❌ OPENROUTER_API_KEYを設定してください")
    exit(1)

# サンプルテキスト（被験者の日記や思考）
sample_text = """
今日は新しいプロジェクトのキックオフミーティングがあった。
チームメンバーは皆フレンドリーで、活発な議論ができた。
私は積極的に意見を述べ、いくつかのアイデアが採用された。
帰りに同僚とカフェで話をして、とても楽しい一日だった。
夜は読書をして静かに過ごした。
"""

# 初期化
client = LLMClient(model=GPT_41_MINI, api_key=api_key, verbose=True)
prompt_builder = PromptBuilder()
mapper = ResponseMapper(scale='ipip')

# 各ドメインから1項目ずつ選んでテスト（計5項目）
test_items = [
    IPIP_NEO_120[0],   # N: "Worry about things"
    IPIP_NEO_120[1],   # E: "Make friends easily"
    IPIP_NEO_120[2],   # O: "Have a vivid imagination"
    IPIP_NEO_120[3],   # A: "Trust others"
    IPIP_NEO_120[4],   # C: "Complete tasks successfully"
]

print("=" * 50)
print("パーソナリティ評価クイックテスト")
print("=" * 50)

results = {}
for item in test_items:
    print(f"\n評価中: {item.domain} - {item.text}")

    # プロンプト構築
    prompt = prompt_builder.build_ipip_prompt(
        thoughts=sample_text,
        question=item.question_text
    )

    # LLMに送信
    result = client.send_message(message=prompt)

    if result:
        response, _ = result
        try:
            answer = json.loads(response.choices[0].message.content)['response']
            score = mapper.to_numeric(answer, reverse=item.is_reverse_keyed)
            results[item.domain] = {'answer': answer, 'score': score}
            print(f"  回答: {answer} (スコア: {score})")
        except Exception as e:
            print(f"  エラー: {e}")
    else:
        print("  失敗")

# 結果サマリー
print("\n" + "=" * 50)
print("結果サマリー")
print("=" * 50)

domain_names = {
    'N': '神経症傾向',
    'E': '外向性',
    'O': '開放性',
    'A': '協調性',
    'C': '誠実性'
}

for domain, name in domain_names.items():
    if domain in results:
        score = results[domain]['score']
        bar = '█' * int(score) + '░' * (4 - int(score))
        print(f"{name:12} |{bar}| {score:.0f}/4")

# コスト表示
cost, prompt_tokens, completion_tokens = client.get_usage_stats()
print(f"\n総コスト: ${cost:.4f}")
print(f"トークン: {prompt_tokens + completion_tokens:,}")
```

## 実行

```bash
python quick_test.py
```

## 期待される出力

```
==================================================
パーソナリティ評価クイックテスト
==================================================

評価中: N - Worry about things
  回答: Moderately Inaccurate (スコア: 1)

評価中: E - Make friends easily
  回答: Moderately Accurate (スコア: 3)

評価中: O - Have a vivid imagination
  回答: Moderately Accurate (スコア: 3)

評価中: A - Trust others
  回答: Moderately Accurate (スコア: 3)

評価中: C - Complete tasks successfully
  回答: Very Accurate (スコア: 4)

==================================================
結果サマリー
==================================================
神経症傾向     |█░░░| 1/4
外向性         |███░| 3/4
開放性         |███░| 3/4
協調性         |███░| 3/4
誠実性         |████| 4/4

総コスト: $0.0012
トークン: 1,523
```

## 結果の解釈

| スコア | 意味 |
|--------|------|
| 0 | 非常に低い（Very Inaccurate） |
| 1 | 低い（Moderately Inaccurate） |
| 2 | 中立（Neither） |
| 3 | 高い（Moderately Accurate） |
| 4 | 非常に高い（Very Accurate） |

この例では：
- **神経症傾向が低い** → 情緒的に安定している
- **外向性が高い** → 社交的で活動的
- **開放性が高い** → 新しいアイデアや経験に開かれている
- **協調性が高い** → 他者を信頼し協力的
- **誠実性が高い** → タスクを確実に完了する

## 次のステップ

クイックテストが成功したら、以下に進みましょう：

### 全120項目の評価

```python
# 全項目を評価（約$0.05-0.10、5-10分）
for item in IPIP_NEO_120.items:
    # 評価処理...
```

詳細は [[Tutorial-Single-Subject|単一被験者チュートリアル]] を参照。

### バッチ処理

複数の被験者を並列処理：

```python
from personality_llm.parallel import ParallelProcessor

processor = ParallelProcessor(client, num_workers=4)
results = processor.process_batch(subjects_data)
```

詳細は [[Tutorial-Batch-Processing|バッチ処理チュートリアル]] を参照。

### コスト最適化

```python
from personality_llm.client import GPT_41_MINI  # 最も低コスト

client = LLMClient(model=GPT_41_MINI, api_key=api_key)
```

詳細は [[Cost-Optimization|コスト最適化]] を参照。

## よくある質問

**Q: 5項目だけで正確な評価はできる？**

A: いいえ。正確な評価には全120項目（または最低でも各ファセット4項目×30=120項目）が必要です。クイックスタートは動作確認用です。

**Q: コストはどのくらい？**

A: GPT-4.1 Miniで全120項目を評価した場合、約$0.05-0.10です。

**Q: どのモデルがおすすめ？**

A: コスト重視なら `GPT_41_MINI`、精度重視なら `GPT_41` または `CLAUDE_SONNET` です。

## 関連ページ

- [[Installation|インストール]] - 詳細なセットアップ
- [[Getting-Started|はじめに]] - 基本的な使い方
- [[Tutorial-Single-Subject|単一被験者チュートリアル]] - 完全な評価手順
