# はじめに (Getting Started)

このガイドでは、Personality LLM Toolboxのインストールから最初のパーソナリティ評価までを説明します。

## 前提条件

- Python 3.8以上
- pip (Pythonパッケージマネージャー)
- OpenRouter APIキー ([取得方法](#openrouter-apiキーの取得))

## インストール

### 方法1: pipでインストール（推奨）

```bash
pip install git+https://github.com/Taiyou/personality-llm-toolbox.git
```

### 方法2: ソースからインストール

```bash
# リポジトリをクローン
git clone https://github.com/Taiyou/personality-llm-toolbox.git
cd personality-llm-toolbox

# 依存関係をインストール
pip install -r requirements.txt

# 開発モードでインストール
pip install -e .
```

### 依存関係

主要な依存パッケージ：

| パッケージ | バージョン | 用途 |
|-----------|-----------|------|
| openai | ≥1.0.0 | LLM API通信 |
| tiktoken | ≥0.5.0 | トークンカウント |
| tenacity | ≥8.0.0 | リトライロジック |
| numpy | ≥1.20.0 | 数値計算 |
| pandas | ≥1.3.0 | データ処理 |
| scipy | ≥1.7.0 | 統計分析 |

## OpenRouter APIキーの取得

1. [OpenRouter](https://openrouter.ai/) にアクセス
2. アカウントを作成（Google/GitHubでサインイン可能）
3. [Keys](https://openrouter.ai/keys) ページで新しいAPIキーを作成
4. キーをコピーして安全に保管

### APIキーの設定

環境変数として設定（推奨）:

```bash
# macOS/Linux
export OPENROUTER_API_KEY='sk-or-v1-xxxxxxxxxxxx'

# Windows (PowerShell)
$env:OPENROUTER_API_KEY='sk-or-v1-xxxxxxxxxxxx'

# Windows (コマンドプロンプト)
set OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxx
```

`.env` ファイルを使用する場合:

```bash
# .env ファイルを作成
echo "OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxx" > .env
```

## 最初の評価を実行

### ステップ1: インポート

```python
import os
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI
```

### ステップ2: クライアントの初期化

```python
# APIキーを取得
api_key = os.environ.get('OPENROUTER_API_KEY')

# クライアントを初期化
client = LLMClient(
    model=GPT_41_MINI,  # コスト効率の良いモデル
    api_key=api_key,
    verbose=True
)
```

### ステップ3: テキストデータの準備

```python
# サンプルの日記テキスト
diary_text = """
今日は大変な一日だった。朝からプレゼンの準備で緊張していた。
何度も資料を確認して、失敗しないか心配だった。
でも実際にプレゼンをしたら、思ったよりうまくいった。
同僚からも良いフィードバックをもらえて嬉しかった。
夜は家族と過ごしてリラックスできた。
"""
```

### ステップ4: 評価の実行

```python
# プロンプトビルダーを初期化
prompt_builder = PromptBuilder()

# 神経症傾向の最初の項目を取得
item = IPIP_NEO_120[0]  # "Worry about things"
print(f"評価項目: {item.question_text}")

# プロンプトを構築
prompt = prompt_builder.build_ipip_prompt(
    thoughts=diary_text,
    question=item.question_text
)

# LLMに送信
result = client.send_message(message=prompt)

if result:
    response, _ = result
    import json
    answer = json.loads(response.choices[0].message.content)['response']
    print(f"LLMの回答: {answer}")
```

### ステップ5: スコアの計算

```python
from personality_llm.scoring import ResponseMapper

# 回答を数値に変換
mapper = ResponseMapper(scale='ipip')
score = mapper.to_numeric(answer, reverse=item.is_reverse_keyed)
print(f"数値スコア: {score} (0-4スケール)")
```

### 完全な例

```python
#!/usr/bin/env python3
"""最初のパーソナリティ評価の例"""

import os
import json
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120
from personality_llm.client import GPT_41_MINI
from personality_llm.scoring import ResponseMapper

def main():
    # 設定
    api_key = os.environ.get('OPENROUTER_API_KEY')
    if not api_key:
        print("エラー: OPENROUTER_API_KEYを設定してください")
        return

    # 初期化
    client = LLMClient(model=GPT_41_MINI, api_key=api_key)
    prompt_builder = PromptBuilder()
    mapper = ResponseMapper(scale='ipip')

    # テキスト
    diary = "今日は不安で落ち着かなかった。明日の面接が心配で..."

    # 評価
    item = IPIP_NEO_120[0]  # "Worry about things"
    prompt = prompt_builder.build_ipip_prompt(diary, item.question_text)

    result = client.send_message(message=prompt)
    if result:
        response, _ = result
        answer = json.loads(response.choices[0].message.content)['response']
        score = mapper.to_numeric(answer, reverse=item.is_reverse_keyed)

        print(f"項目: {item.text}")
        print(f"回答: {answer}")
        print(f"スコア: {score}/4")

        # 使用統計
        cost, prompt_tokens, completion_tokens = client.get_usage_stats()
        print(f"コスト: ${cost:.4f}")

if __name__ == '__main__':
    main()
```

## 次のステップ

- [[Tutorial-Single-Subject|単一被験者の完全評価]] - 全120項目を評価
- [[Tutorial-Batch-Processing|バッチ処理]] - 複数被験者の並列処理
- [[LLMClient|APIリファレンス]] - 詳細なAPIドキュメント
- [[Cost-Optimization|コスト最適化]] - 費用を抑えるテクニック

## トラブルシューティング

### よくある問題

#### APIキーエラー

```
Error: Invalid API key
```

**解決策**: APIキーが正しく設定されているか確認
```bash
echo $OPENROUTER_API_KEY
```

#### レート制限エラー

```
RateLimitError: Rate limit exceeded
```

**解決策**: クライアントの `rpm_limit` を下げる
```python
client = LLMClient(model=GPT_41_MINI, api_key=api_key, rpm_limit=100)
```

#### タイムアウトエラー

```
APITimeoutError: Request timed out
```

**解決策**: タイムアウト時間を延長
```python
client = LLMClient(model=GPT_41_MINI, api_key=api_key, timeout=180)
```

詳細は [[Troubleshooting|トラブルシューティング]] を参照してください。
