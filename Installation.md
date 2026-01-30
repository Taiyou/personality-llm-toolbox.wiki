# インストール (Installation)

personality-llm-toolboxの詳細なインストール手順を説明します。

## 動作要件

### 必須要件

- **Python**: 3.8以上
- **pip**: 最新版推奨
- **インターネット接続**: API呼び出しに必要

### 推奨環境

- **OS**: macOS, Linux, Windows 10/11
- **メモリ**: 4GB以上
- **Python環境**: venv または conda

## インストール方法

### 方法1: pipでインストール（推奨）

```bash
pip install personality-llm-toolbox
```

### 方法2: GitHubからインストール

最新の開発版をインストール：

```bash
pip install git+https://github.com/Taiyou/personality-llm-toolbox.git
```

### 方法3: ソースからインストール

```bash
# リポジトリをクローン
git clone https://github.com/Taiyou/personality-llm-toolbox.git
cd personality-llm-toolbox

# 開発モードでインストール
pip install -e .
```

## 依存関係

### 自動インストールされるパッケージ

```
openai>=1.0.0        # OpenRouter API互換クライアント
pandas>=1.5.0        # データ処理
numpy>=1.21.0        # 数値計算
scipy>=1.9.0         # 統計分析
tenacity>=8.0.0      # リトライロジック
tqdm>=4.64.0         # プログレスバー
```

### オプションの依存関係

```bash
# 可視化機能を追加
pip install matplotlib seaborn

# Jupyter Notebook対応
pip install jupyter ipywidgets

# 全機能をインストール
pip install personality-llm-toolbox[all]
```

## API キーの設定

### OpenRouter APIキーの取得

1. [OpenRouter](https://openrouter.ai/) にアクセス
2. アカウントを作成またはログイン
3. [API Keys](https://openrouter.ai/keys) ページでキーを生成

### 環境変数の設定

#### macOS / Linux

```bash
# 一時的に設定
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"

# 永続的に設定（~/.bashrc または ~/.zshrc に追加）
echo 'export OPENROUTER_API_KEY="sk-or-v1-your-key-here"' >> ~/.bashrc
source ~/.bashrc
```

#### Windows (PowerShell)

```powershell
# 一時的に設定
$env:OPENROUTER_API_KEY = "sk-or-v1-your-key-here"

# 永続的に設定
[Environment]::SetEnvironmentVariable("OPENROUTER_API_KEY", "sk-or-v1-your-key-here", "User")
```

#### Windows (コマンドプロンプト)

```cmd
set OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

### .envファイルの使用（推奨）

プロジェクトルートに `.env` ファイルを作成：

```bash
# .env
OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

Pythonで読み込み：

```python
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv('OPENROUTER_API_KEY')
```

**注意**: `.env` ファイルは `.gitignore` に追加してください。

## インストールの確認

### バージョン確認

```python
import personality_llm
print(personality_llm.__version__)
```

### 基本的な動作確認

```python
from personality_llm import LLMClient, IPIP_NEO_120
import os

# クライアント初期化テスト
api_key = os.getenv('OPENROUTER_API_KEY')
if api_key:
    print("✓ APIキーが設定されています")
else:
    print("✗ APIキーが設定されていません")

# 質問紙の読み込みテスト
print(f"✓ IPIP-NEO-120: {len(IPIP_NEO_120)}項目")

# クライアント作成テスト
try:
    client = LLMClient(api_key=api_key, verbose=False)
    print("✓ LLMClientの初期化成功")
except Exception as e:
    print(f"✗ LLMClientの初期化失敗: {e}")
```

### APIテスト

```python
from personality_llm import LLMClient
from personality_llm.client import GPT_41_MINI
import os

client = LLMClient(
    model=GPT_41_MINI,
    api_key=os.getenv('OPENROUTER_API_KEY'),
    verbose=True
)

# テストメッセージ送信
result = client.send_message(
    message="Respond with only the word 'OK' if you receive this message."
)

if result:
    print("✓ API接続成功")
else:
    print("✗ API接続失敗")
```

## 仮想環境の設定

### venv（推奨）

```bash
# 仮想環境の作成
python -m venv personality_env

# 有効化（macOS/Linux）
source personality_env/bin/activate

# 有効化（Windows）
personality_env\Scripts\activate

# パッケージのインストール
pip install personality-llm-toolbox
```

### conda

```bash
# 環境の作成
conda create -n personality python=3.10

# 有効化
conda activate personality

# パッケージのインストール
pip install personality-llm-toolbox
```

## Docker（オプション）

```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

RUN pip install personality-llm-toolbox

COPY . .

CMD ["python", "your_script.py"]
```

```bash
# ビルドと実行
docker build -t personality-app .
docker run -e OPENROUTER_API_KEY=$OPENROUTER_API_KEY personality-app
```

## トラブルシューティング

### よくある問題

**問題**: `ModuleNotFoundError: No module named 'personality_llm'`

```bash
# 解決策: パッケージを再インストール
pip uninstall personality-llm-toolbox
pip install personality-llm-toolbox
```

**問題**: `openai.APIConnectionError`

```bash
# 解決策: ネットワーク接続を確認し、プロキシ設定を確認
export HTTPS_PROXY=http://your-proxy:port
```

**問題**: `Invalid API Key`

```python
# 解決策: APIキーを確認
import os
key = os.getenv('OPENROUTER_API_KEY')
print(f"Key starts with: {key[:20] if key else 'NOT SET'}...")
```

詳細は [[Troubleshooting|トラブルシューティング]] を参照してください。

## 次のステップ

- [[Quick-Start|クイックスタート]] - 5分で最初の評価
- [[Getting-Started|はじめに]] - 基本的な使い方
- [[LLMClient|LLMクライアント]] - APIリファレンス
