# 並列処理 (Parallel Processing)

大規模なパーソナリティ評価を効率的に実行するための並列処理機能を説明します。

## 概要

personality-llm-toolbox は、大量の被験者データを効率的に処理するための並列処理機能を提供します。

```python
from personality_llm.parallel import ParallelProcessor
```

## ParallelProcessor クラス

### 初期化

```python
from personality_llm import LLMClient
from personality_llm.parallel import ParallelProcessor
from personality_llm.client import GPT_41_MINI
import os

# クライアント初期化
client = LLMClient(
    model=GPT_41_MINI,
    api_key=os.environ.get('OPENROUTER_API_KEY'),
    verbose=False
)

# プロセッサ初期化
processor = ParallelProcessor(
    client=client,
    num_workers=4,           # 並列ワーカー数
    rpm_limit_per_worker=40  # ワーカーあたりのRPM
)
```

### パラメータ

| パラメータ | 型 | デフォルト | 説明 |
|-----------|---|----------|------|
| `client` | LLMClient | 必須 | LLMクライアント |
| `num_workers` | int | 4 | 並列ワーカー数 |
| `rpm_limit_per_worker` | int | 40 | ワーカーあたりのRPM制限 |
| `retry_failed` | bool | True | 失敗時の自動リトライ |
| `max_retries` | int | 3 | 最大リトライ回数 |

## 基本的な使い方

### 複数被験者の処理

```python
from personality_llm import IPIP_NEO_120

# 被験者データ
subjects_data = {
    'S001': "今日は会議で積極的に発言した...",
    'S002': "一人で読書をして過ごした...",
    'S003': "友人とパーティーに参加した...",
}

# 並列処理実行
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120
)

# 結果
for result in results:
    print(f"{result['subject_id']}: N={result['N']:.2f}, E={result['E']:.2f}")
```

### 進捗コールバック

```python
def progress_callback(subject_id: str, progress: float, status: str):
    """進捗表示コールバック"""
    print(f"{subject_id}: {progress:.1f}% - {status}")

results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    progress_callback=progress_callback
)
```

## 高度なオプション

### ドメイン限定処理

特定のドメインのみを評価：

```python
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    domains=['E', 'C']  # 外向性と誠実性のみ
)
```

### ファセット詳細出力

```python
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    include_facets=True,    # ファセットスコアを含める
    include_items=True      # 項目レベルの回答を含める
)

# 結果構造
# {
#     'subject_id': 'S001',
#     'N': 2.5, 'E': 3.2, ...  # ドメインスコア
#     'N1': 2.8, 'N2': 2.3, ... # ファセットスコア
#     'item_1': 'Moderately Accurate', ... # 項目回答
# }
```

### チェックポイント保存

長時間の処理では定期的に結果を保存：

```python
results = processor.process_subjects(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120,
    checkpoint_dir='./checkpoints',  # チェックポイント保存先
    checkpoint_interval=10           # 10被験者ごとに保存
)
```

## レート制限管理

### グローバルレート制限

```python
from personality_llm.parallel import GlobalRateLimiter

# グローバルレート制限を設定
limiter = GlobalRateLimiter(rpm_limit=180)

processor = ParallelProcessor(
    client=client,
    num_workers=4,
    rate_limiter=limiter
)
```

### 動的レート調整

```python
from personality_llm.parallel import AdaptiveRateLimiter

# 429エラーに応じて自動調整
limiter = AdaptiveRateLimiter(
    initial_rpm=180,
    min_rpm=20,
    backoff_factor=0.5
)

processor = ParallelProcessor(
    client=client,
    num_workers=4,
    rate_limiter=limiter
)
```

## エラーハンドリング

### 失敗した被験者の追跡

```python
results, failures = processor.process_subjects_with_status(
    subjects_data=subjects_data,
    questionnaire=IPIP_NEO_120
)

print(f"成功: {len(results)}")
print(f"失敗: {len(failures)}")

# 失敗した被験者の詳細
for failure in failures:
    print(f"  {failure['subject_id']}: {failure['error']}")
```

### 失敗被験者の再処理

```python
# 失敗した被験者を再処理
retry_data = {f['subject_id']: f['text'] for f in failures}
retry_results, _ = processor.process_subjects_with_status(
    subjects_data=retry_data,
    questionnaire=IPIP_NEO_120,
    max_retries=5  # より多くのリトライ
)

# 結果を統合
all_results = results + retry_results
```

## スレッドプールの直接使用

より細かい制御が必要な場合：

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
from tqdm import tqdm

def process_single_subject(subject_id: str, text: str) -> dict:
    """単一被験者の処理"""
    # クライアントは関数内で作成（スレッドセーフ）
    client = LLMClient(
        model=GPT_41_MINI,
        api_key=os.environ.get('OPENROUTER_API_KEY'),
        verbose=False,
        rpm_limit=40
    )

    responses = {}
    for item in IPIP_NEO_120.items:
        prompt = prompt_builder.build_ipip_prompt(text, item.question_text)
        result = client.send_message(message=prompt)
        if result:
            # 回答を処理
            pass

    return {'subject_id': subject_id, ...}

# ThreadPoolExecutorで並列実行
with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {
        executor.submit(process_single_subject, sid, text): sid
        for sid, text in subjects_data.items()
    }

    results = []
    for future in tqdm(as_completed(futures), total=len(futures)):
        try:
            result = future.result()
            results.append(result)
        except Exception as e:
            print(f"Error: {e}")
```

## マルチプロセッシング

CPU集約型タスクやより強い分離が必要な場合：

```python
from multiprocessing import Pool
import os

def init_worker():
    """ワーカープロセスの初期化"""
    global worker_client
    worker_client = LLMClient(
        model=GPT_41_MINI,
        api_key=os.environ.get('OPENROUTER_API_KEY'),
        verbose=False
    )

def process_worker(args):
    """ワーカー関数"""
    subject_id, text = args
    # worker_clientを使用して処理
    ...

if __name__ == '__main__':
    with Pool(processes=4, initializer=init_worker) as pool:
        items = list(subjects_data.items())
        results = pool.map(process_worker, items)
```

## パフォーマンスチューニング

### 最適なワーカー数

```python
import multiprocessing

# CPUコア数に基づく推奨
cpu_count = multiprocessing.cpu_count()
recommended_workers = min(cpu_count, 8)  # 最大8

# レート制限に基づく推奨
total_rpm = 180  # OpenRouterの制限
rpm_per_worker = 40
rate_limited_workers = total_rpm // rpm_per_worker
```

### バッチサイズの調整

```python
processor = ParallelProcessor(
    client=client,
    num_workers=4,
    batch_size=10  # 10項目ずつバッチ処理
)
```

### メモリ使用量の最適化

```python
processor = ParallelProcessor(
    client=client,
    num_workers=4,
    stream_results=True,  # 結果をストリーミング
    max_queue_size=100    # キューサイズを制限
)

# イテレータとして結果を取得
for result in processor.process_subjects_iter(subjects_data, IPIP_NEO_120):
    # 結果を即座に処理/保存
    save_result(result)
```

## モニタリング

### 処理統計

```python
# 処理後に統計を取得
stats = processor.get_stats()

print(f"処理被験者数: {stats['total_subjects']}")
print(f"成功率: {stats['success_rate']:.1f}%")
print(f"平均処理時間: {stats['avg_time_per_subject']:.1f}秒")
print(f"総APIコール数: {stats['total_api_calls']}")
print(f"総コスト: ${stats['total_cost']:.4f}")
```

### リアルタイムモニタリング

```python
from personality_llm.parallel import ProcessingMonitor

monitor = ProcessingMonitor()

processor = ParallelProcessor(
    client=client,
    num_workers=4,
    monitor=monitor
)

# 別スレッドでモニタリング
import threading

def display_stats():
    while not monitor.is_complete():
        stats = monitor.get_current_stats()
        print(f"\r進捗: {stats['progress']:.1f}% | "
              f"RPM: {stats['current_rpm']} | "
              f"エラー: {stats['errors']}", end='')
        time.sleep(1)

monitor_thread = threading.Thread(target=display_stats)
monitor_thread.start()

# 処理実行
results = processor.process_subjects(subjects_data, IPIP_NEO_120)

monitor_thread.join()
```

## 関連ページ

- [[Tutorial-Batch-Processing|バッチ処理チュートリアル]]
- [[Cost-Optimization|コスト最適化]]
- [[LLMClient|LLMクライアント]]
