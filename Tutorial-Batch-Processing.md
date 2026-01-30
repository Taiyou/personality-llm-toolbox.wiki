# チュートリアル: バッチ処理 (Batch Processing)

複数の被験者を効率的に並列処理する方法を説明します。

## 概要

大量の被験者データを処理する場合、逐次処理では時間がかかりすぎます。このチュートリアルでは、並列処理を使って効率的にパーソナリティ評価を行う方法を学びます。

## 準備

### 必要なインポート

```python
import os
import json
import pandas as pd
from concurrent.futures import ThreadPoolExecutor, as_completed
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI
from personality_llm.parallel import ParallelProcessor
```

### サンプルデータ

```python
# 複数被験者のデータ
subjects_data = {
    'S001': """
    今日はプレゼンがあった。緊張したが、うまくいった。
    同僚と昼食を取り、楽しい時間を過ごした。
    """,
    'S002': """
    一人で読書をして過ごした。静かな時間が好きだ。
    細かい作業に集中できた。明日の準備も完璧。
    """,
    'S003': """
    友人とパーティーに参加。新しい人とたくさん話した。
    刺激的な一日だったが、少し疲れた。
    """,
    # ... 他の被験者
}
```

## 方法1: ParallelProcessor を使う（推奨）

### 基本的な使い方

```python
from personality_llm.parallel import ParallelProcessor

# 初期化
api_key = os.environ.get('OPENROUTER_API_KEY')
client = LLMClient(model=GPT_41_MINI, api_key=api_key, verbose=False)
processor = ParallelProcessor(client, num_workers=4)

# バッチ処理実行
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120
)

# 結果をDataFrameに変換
df = pd.DataFrame(results)
print(df)
```

### 出力例

```
   subject_id     N     E     O     A     C
0       S001  1.92  3.25  2.88  3.42  3.17
1       S002  2.08  1.75  2.54  2.92  3.83
2       S003  2.33  3.67  3.21  3.08  2.75
```

### 詳細オプション

```python
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    domains_only=False,        # ファセットスコアも計算
    save_responses=True,       # 個別回答も保存
    progress_callback=lambda s, p: print(f"{s}: {p}%")  # 進捗表示
)
```

## 方法2: ThreadPoolExecutor を使う

より細かい制御が必要な場合：

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
from tqdm import tqdm

def assess_subject(subject_id: str, text: str, client: LLMClient) -> dict:
    """単一被験者の評価"""
    prompt_builder = PromptBuilder()
    scorer = TraitScorer(IPIP_NEO_120)
    responses = {}

    for item in IPIP_NEO_120.items:
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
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

    domain_scores = scorer.calculate_domain_scores(responses)
    return {
        'subject_id': subject_id,
        **domain_scores
    }

# 並列実行
def process_batch(subjects_data: dict, max_workers: int = 4) -> list:
    api_key = os.environ.get('OPENROUTER_API_KEY')
    results = []

    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        # 各被験者用のクライアントを作成（レート制限対策）
        futures = {}
        for subject_id, text in subjects_data.items():
            client = LLMClient(
                model=GPT_41_MINI,
                api_key=api_key,
                verbose=False,
                rpm_limit=50  # ワーカーあたりのレート
            )
            future = executor.submit(assess_subject, subject_id, text, client)
            futures[future] = subject_id

        # 結果を収集
        for future in tqdm(as_completed(futures), total=len(futures)):
            subject_id = futures[future]
            try:
                result = future.result()
                results.append(result)
            except Exception as e:
                print(f"Error processing {subject_id}: {e}")

    return results

# 実行
results = process_batch(subjects_data, max_workers=4)
df = pd.DataFrame(results)
```

## 方法3: multiprocessing を使う

CPU集約型の処理や、より強い分離が必要な場合：

```python
from multiprocessing import Pool, Manager
import os

def worker_init():
    """ワーカープロセスの初期化"""
    global client
    api_key = os.environ.get('OPENROUTER_API_KEY')
    client = LLMClient(
        model=GPT_41_MINI,
        api_key=api_key,
        verbose=False
    )

def process_subject_worker(args):
    """ワーカー関数"""
    subject_id, text = args
    global client

    prompt_builder = PromptBuilder()
    scorer = TraitScorer(IPIP_NEO_120)
    responses = {}

    for item in IPIP_NEO_120.items:
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[item.index] = answer
            except:
                pass

    return {
        'subject_id': subject_id,
        **scorer.calculate_domain_scores(responses)
    }

# マルチプロセス実行
if __name__ == '__main__':
    with Pool(processes=4, initializer=worker_init) as pool:
        items = list(subjects_data.items())
        results = pool.map(process_subject_worker, items)

    df = pd.DataFrame(results)
    print(df)
```

## レート制限の管理

### OpenRouterのレート制限

```
無料枠:    20 RPM, 200 RPD
有料枠:   200 RPM, 無制限RPD
```

### 並列処理でのレート管理

```python
from personality_llm.parallel import RateLimitedProcessor

processor = RateLimitedProcessor(
    api_key=api_key,
    model=GPT_41_MINI,
    global_rpm_limit=180,    # 全体のRPM制限
    per_worker_rpm=40,       # ワーカーあたりのRPM
    num_workers=4
)

results = processor.process_batch(subjects_data)
```

### 手動でのレート制限

```python
import time
from threading import Lock

class RateLimiter:
    def __init__(self, rpm_limit: int):
        self.rpm_limit = rpm_limit
        self.requests = []
        self.lock = Lock()

    def wait_if_needed(self):
        with self.lock:
            now = time.time()
            # 1分以上前のリクエストを削除
            self.requests = [t for t in self.requests if now - t < 60]

            if len(self.requests) >= self.rpm_limit:
                sleep_time = 60 - (now - self.requests[0])
                time.sleep(max(0, sleep_time))

            self.requests.append(time.time())

# 使用例
rate_limiter = RateLimiter(rpm_limit=150)

def rate_limited_request(prompt):
    rate_limiter.wait_if_needed()
    return client.send_message(message=prompt)
```

## 進捗管理とログ

### tqdmによる進捗表示

```python
from tqdm import tqdm

def process_with_progress(subjects_data: dict) -> list:
    results = []

    # 被験者レベルの進捗
    for subject_id, text in tqdm(subjects_data.items(), desc="Subjects"):
        responses = {}

        # 項目レベルの進捗
        for item in tqdm(IPIP_NEO_120.items, desc=f"  {subject_id}", leave=False):
            # 評価処理...
            pass

        results.append(...)

    return results
```

### ログファイルへの記録

```python
import logging
from datetime import datetime

# ログ設定
logging.basicConfig(
    filename=f'batch_processing_{datetime.now():%Y%m%d_%H%M%S}.log',
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

def log_progress(subject_id: str, status: str, details: str = ""):
    logging.info(f"{subject_id} - {status} - {details}")

# 使用例
log_progress("S001", "START")
# ... 処理 ...
log_progress("S001", "COMPLETE", f"N={scores['N']:.2f}, E={scores['E']:.2f}")
```

## エラーハンドリング

### リトライロジック

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=4, max=60)
)
def robust_assess_item(client, prompt):
    """リトライ付きの項目評価"""
    result = client.send_message(message=prompt)
    if not result:
        raise Exception("API call failed")
    return result
```

### 失敗した被験者の再処理

```python
def process_with_recovery(subjects_data: dict) -> tuple:
    """失敗した被験者を追跡"""
    successful = []
    failed = []

    for subject_id, text in subjects_data.items():
        try:
            result = assess_subject(subject_id, text, client)
            successful.append(result)
        except Exception as e:
            failed.append({
                'subject_id': subject_id,
                'error': str(e),
                'text': text
            })

    return successful, failed

# 実行
results, failures = process_with_recovery(subjects_data)

# 失敗した被験者を再処理
if failures:
    retry_data = {f['subject_id']: f['text'] for f in failures}
    retry_results, _ = process_with_recovery(retry_data)
    results.extend(retry_results)
```

## 結果の保存

### CSVファイルへの保存

```python
# ドメインスコア
df_domains = pd.DataFrame(results)
df_domains.to_csv('domain_scores.csv', index=False)

# ファセットスコア
df_facets = pd.DataFrame(facet_results)
df_facets.to_csv('facet_scores.csv', index=False)

# 個別回答（詳細）
df_responses = pd.DataFrame(all_responses)
df_responses.to_csv('item_responses.csv', index=False)
```

### チェックポイント保存

```python
import pickle

def save_checkpoint(results: list, checkpoint_file: str):
    """途中結果を保存"""
    with open(checkpoint_file, 'wb') as f:
        pickle.dump(results, f)

def load_checkpoint(checkpoint_file: str) -> list:
    """途中結果を読み込み"""
    if os.path.exists(checkpoint_file):
        with open(checkpoint_file, 'rb') as f:
            return pickle.load(f)
    return []

# 使用例
checkpoint_file = 'batch_checkpoint.pkl'
results = load_checkpoint(checkpoint_file)
processed_ids = {r['subject_id'] for r in results}

for subject_id, text in subjects_data.items():
    if subject_id in processed_ids:
        continue  # スキップ

    result = assess_subject(subject_id, text, client)
    results.append(result)

    # 10人ごとにチェックポイント保存
    if len(results) % 10 == 0:
        save_checkpoint(results, checkpoint_file)
```

## 完全なバッチ処理スクリプト

```python
#!/usr/bin/env python3
"""
バッチ処理の完全な例
"""
import os
import json
import pandas as pd
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed
from tqdm import tqdm
from personality_llm import LLMClient, PromptBuilder, IPIP_NEO_120, TraitScorer
from personality_llm.client import GPT_41_MINI


def load_subjects(file_path: str) -> dict:
    """CSVから被験者データを読み込み"""
    df = pd.read_csv(file_path)
    return dict(zip(df['subject_id'], df['text']))


def assess_subject(subject_id: str, text: str, api_key: str) -> dict:
    """単一被験者の評価"""
    client = LLMClient(
        model=GPT_41_MINI,
        api_key=api_key,
        verbose=False,
        rpm_limit=50
    )
    prompt_builder = PromptBuilder()
    scorer = TraitScorer(IPIP_NEO_120)
    responses = {}

    for item in IPIP_NEO_120.items:
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
        result = client.send_message(message=prompt)

        if result:
            response, _ = result
            try:
                answer = json.loads(response.choices[0].message.content)['response']
                responses[item.index] = answer
            except:
                responses[item.index] = None

    domain_scores = scorer.calculate_domain_scores(responses)
    facet_scores = scorer.calculate_facet_scores(responses)

    return {
        'subject_id': subject_id,
        **{f'domain_{k}': v for k, v in domain_scores.items()},
        **{f'facet_{k}': v for k, v in facet_scores.items()}
    }


def main():
    # 設定
    api_key = os.environ.get('OPENROUTER_API_KEY')
    if not api_key:
        print("OPENROUTER_API_KEYを設定してください")
        return

    # データ読み込み
    subjects_data = load_subjects('subjects.csv')
    print(f"被験者数: {len(subjects_data)}")

    # 並列処理
    results = []
    with ThreadPoolExecutor(max_workers=4) as executor:
        futures = {
            executor.submit(assess_subject, sid, text, api_key): sid
            for sid, text in subjects_data.items()
        }

        for future in tqdm(as_completed(futures), total=len(futures)):
            subject_id = futures[future]
            try:
                result = future.result()
                results.append(result)
            except Exception as e:
                print(f"Error: {subject_id} - {e}")

    # 結果保存
    df = pd.DataFrame(results)
    output_file = f'results_{datetime.now():%Y%m%d_%H%M%S}.csv'
    df.to_csv(output_file, index=False)
    print(f"保存完了: {output_file}")


if __name__ == '__main__':
    main()
```

## 次のステップ

- [[Parallel-Processing|並列処理の詳細]] - 高度な並列処理テクニック
- [[Cost-Optimization|コスト最適化]] - 大規模処理のコスト削減
- [[Tutorial-Validation|妥当性検証]] - 結果の検証方法
