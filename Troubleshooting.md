# トラブルシューティング (Troubleshooting)

personality-llm-toolboxで発生する可能性のある問題と解決策をまとめました。

## インストールの問題

### ModuleNotFoundError: No module named 'personality_llm'

**原因**: パッケージがインストールされていない、または間違った環境にインストールされている。

**解決策**:

```bash
# パッケージを再インストール
pip uninstall personality-llm-toolbox
pip install personality-llm-toolbox

# 仮想環境を使用している場合
source venv/bin/activate  # macOS/Linux
# または
venv\Scripts\activate  # Windows

pip install personality-llm-toolbox
```

### 依存関係のエラー

**原因**: 依存パッケージのバージョン競合。

**解決策**:

```bash
# 全ての依存関係を再インストール
pip install --upgrade --force-reinstall personality-llm-toolbox

# 特定のパッケージを更新
pip install --upgrade openai pandas numpy scipy
```

### ImportError: cannot import name 'XXX'

**原因**: パッケージのバージョンが古い。

**解決策**:

```bash
pip install --upgrade personality-llm-toolbox
```

## API接続の問題

### openai.APIConnectionError

**原因**: ネットワーク接続の問題、またはOpenRouterにアクセスできない。

**解決策**:

```python
# 1. ネットワーク接続を確認
import requests
response = requests.get('https://openrouter.ai')
print(f"Status: {response.status_code}")

# 2. プロキシを設定（必要な場合）
import os
os.environ['HTTPS_PROXY'] = 'http://your-proxy:port'
os.environ['HTTP_PROXY'] = 'http://your-proxy:port'

# 3. タイムアウトを延長
from personality_llm import LLMClient
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    timeout=120  # 2分に延長
)
```

### AuthenticationError / Invalid API Key

**原因**: APIキーが無効または設定されていない。

**解決策**:

```python
import os

# 1. APIキーを確認
api_key = os.environ.get('OPENROUTER_API_KEY')
print(f"API Key set: {api_key is not None}")
print(f"Key starts with: {api_key[:15] if api_key else 'N/A'}...")

# 2. キーを再設定
os.environ['OPENROUTER_API_KEY'] = 'sk-or-v1-your-actual-key'

# 3. .envファイルを使用
from dotenv import load_dotenv
load_dotenv()
```

### RateLimitError (429)

**原因**: APIのレート制限に達した。

**解決策**:

```python
from personality_llm import LLMClient
from personality_llm.client import GPT_41_MINI

# 1. RPM制限を下げる
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    rpm_limit=30  # デフォルト100から下げる
)

# 2. リトライ設定を調整
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    max_retries=5,
    retry_wait_min=10,  # 最小待機時間を増やす
    retry_wait_max=120
)

# 3. 並列処理のワーカー数を減らす
from personality_llm.parallel import ParallelProcessor
processor = ParallelProcessor(
    client=client,
    num_workers=2  # 4から2に減らす
)
```

### InsufficientQuotaError

**原因**: APIクレジットが不足している。

**解決策**:
1. [OpenRouter](https://openrouter.ai/credits) でクレジットを追加
2. より低コストのモデルに切り替え

```python
from personality_llm.client import GEMINI_FLASH  # 最も低コスト
client = LLMClient(model=GEMINI_FLASH, api_key=api_key)
```

## レスポンス処理の問題

### json.JSONDecodeError

**原因**: LLMの出力が正しいJSON形式でない。

**解決策**:

```python
import json
import re

def robust_parse_response(response_text: str) -> str:
    """堅牢なレスポンスパーサー"""
    # 方法1: 直接パース
    try:
        data = json.loads(response_text)
        return data.get('response', '')
    except json.JSONDecodeError:
        pass

    # 方法2: JSONを抽出
    try:
        match = re.search(r'\{[^}]+\}', response_text)
        if match:
            data = json.loads(match.group())
            return data.get('response', '')
    except:
        pass

    # 方法3: 回答を直接抽出
    valid_responses = [
        "Very Accurate", "Moderately Accurate",
        "Neither Accurate nor Inaccurate",
        "Moderately Inaccurate", "Very Inaccurate"
    ]
    for resp in valid_responses:
        if resp.lower() in response_text.lower():
            return resp

    return ''

# 使用例
answer = robust_parse_response(response.choices[0].message.content)
```

### 回答が選択肢外

**原因**: LLMが指定された選択肢以外の回答を返した。

**解決策**:

```python
def normalize_response(response: str) -> str:
    """回答を正規化"""
    response_lower = response.lower().strip()

    # マッピング
    mappings = {
        'very accurate': 'Very Accurate',
        'highly accurate': 'Very Accurate',
        'accurate': 'Moderately Accurate',
        'moderately accurate': 'Moderately Accurate',
        'somewhat accurate': 'Moderately Accurate',
        'neutral': 'Neither Accurate nor Inaccurate',
        'neither': 'Neither Accurate nor Inaccurate',
        'uncertain': 'Neither Accurate nor Inaccurate',
        'inaccurate': 'Moderately Inaccurate',
        'moderately inaccurate': 'Moderately Inaccurate',
        'somewhat inaccurate': 'Moderately Inaccurate',
        'very inaccurate': 'Very Inaccurate',
        'highly inaccurate': 'Very Inaccurate',
    }

    for key, value in mappings.items():
        if key in response_lower:
            return value

    return 'Neither Accurate nor Inaccurate'  # デフォルト
```

### 空のレスポンス

**原因**: APIが空のレスポンスを返した、またはエラーが発生した。

**解決策**:

```python
def safe_send_message(client, prompt: str, max_retries: int = 3) -> str:
    """安全なメッセージ送信"""
    for attempt in range(max_retries):
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            content = response.choices[0].message.content
            if content and content.strip():
                return content

        print(f"  Attempt {attempt + 1} failed, retrying...")
        time.sleep(2 ** attempt)  # 指数バックオフ

    return ''
```

## スコアリングの問題

### NaN スコア

**原因**: 一部の項目で回答が取得できなかった。

**解決策**:

```python
import numpy as np

# 欠損データの確認
def check_missing_responses(responses: dict, total_items: int = 120):
    """欠損回答を確認"""
    missing = [i for i in range(1, total_items + 1) if i not in responses or responses[i] is None]
    print(f"欠損項目数: {len(missing)}/{total_items}")
    if missing:
        print(f"欠損項目: {missing[:10]}..." if len(missing) > 10 else f"欠損項目: {missing}")
    return missing

# 欠損項目の再取得
def retry_missing_items(client, text: str, missing_indices: list) -> dict:
    """欠損項目を再評価"""
    prompt_builder = PromptBuilder()
    responses = {}

    for idx in missing_indices:
        item = IPIP_NEO_120[idx - 1]
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[idx] = answer
            except:
                pass

    return responses
```

### スコアが範囲外

**原因**: マッピングエラーまたはデータの問題。

**解決策**:

```python
def validate_scores(scores: dict) -> dict:
    """スコアを検証してクリップ"""
    validated = {}
    for key, value in scores.items():
        if np.isnan(value):
            validated[key] = np.nan
        else:
            # 0-4の範囲にクリップ
            validated[key] = np.clip(value, 0, 4)
    return validated
```

## 並列処理の問題

### デッドロック / ハング

**原因**: スレッド間の競合またはリソース枯渇。

**解決策**:

```python
from concurrent.futures import ThreadPoolExecutor, as_completed, TimeoutError

def process_with_timeout(subjects_data: dict, timeout_per_subject: int = 300):
    """タイムアウト付き並列処理"""
    results = []

    with ThreadPoolExecutor(max_workers=4) as executor:
        futures = {
            executor.submit(assess_subject, sid, text): sid
            for sid, text in subjects_data.items()
        }

        for future in as_completed(futures, timeout=timeout_per_subject * len(futures)):
            subject_id = futures[future]
            try:
                result = future.result(timeout=timeout_per_subject)
                results.append(result)
            except TimeoutError:
                print(f"Timeout: {subject_id}")
            except Exception as e:
                print(f"Error {subject_id}: {e}")

    return results
```

### メモリ不足

**原因**: 大量のデータを同時に処理しようとしている。

**解決策**:

```python
def process_in_batches(subjects_data: dict, batch_size: int = 10):
    """バッチ処理でメモリを節約"""
    all_results = []
    items = list(subjects_data.items())

    for i in range(0, len(items), batch_size):
        batch = dict(items[i:i + batch_size])
        print(f"Processing batch {i // batch_size + 1}...")

        results = process_batch(batch)
        all_results.extend(results)

        # メモリを解放
        import gc
        gc.collect()

    return all_results
```

## ファイル・データの問題

### FileNotFoundError

**原因**: 指定されたファイルが存在しない。

**解決策**:

```python
import os

def safe_read_csv(file_path: str) -> pd.DataFrame:
    """安全なCSV読み込み"""
    if not os.path.exists(file_path):
        raise FileNotFoundError(f"ファイルが見つかりません: {file_path}")

    return pd.read_csv(file_path)

# 絶対パスを使用
file_path = os.path.abspath('data/subjects.csv')
df = safe_read_csv(file_path)
```

### エンコーディングエラー

**原因**: ファイルのエンコーディングが異なる（特に日本語）。

**解決策**:

```python
import pandas as pd

# 複数のエンコーディングを試す
def read_csv_with_encoding(file_path: str) -> pd.DataFrame:
    """エンコーディングを自動検出"""
    encodings = ['utf-8', 'shift_jis', 'cp932', 'euc-jp', 'iso-2022-jp']

    for encoding in encodings:
        try:
            return pd.read_csv(file_path, encoding=encoding)
        except UnicodeDecodeError:
            continue

    raise ValueError(f"適切なエンコーディングが見つかりません: {file_path}")
```

## デバッグ方法

### 詳細ログを有効にする

```python
import logging

# ロギングを設定
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    filename='debug.log'
)

# クライアントのverboseモードを有効化
client = LLMClient(
    model=GPT_41_MINI,
    api_key=api_key,
    verbose=True
)
```

### テスト実行

```python
def test_single_item():
    """単一項目でテスト"""
    client = LLMClient(model=GPT_41_MINI, api_key=api_key, verbose=True)
    prompt_builder = PromptBuilder()

    test_text = "今日は会議で発言した。"
    item = IPIP_NEO_120[0]

    prompt = prompt_builder.build_ipip_prompt(test_text, item.question_text)
    print(f"Prompt:\n{prompt}\n")

    result = client.send_message(message=prompt)
    if result:
        response, _ = result
        print(f"Response:\n{response.choices[0].message.content}")
    else:
        print("Failed to get response")

test_single_item()
```

## サポートを求める

問題が解決しない場合：

1. **GitHub Issues**: [バグ報告](https://github.com/Taiyou/personality-llm-toolbox/issues)

報告時に含める情報：
- Python バージョン (`python --version`)
- パッケージバージョン (`pip show personality-llm-toolbox`)
- 完全なエラーメッセージ
- 再現コード（最小限）
- OS 情報

## 関連ページ

- [[FAQ|よくある質問]]
- [[Getting-Started|はじめに]]
- [[Installation|インストール]]
