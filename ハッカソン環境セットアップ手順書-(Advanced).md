## 1. 前提条件

### 1.1 必要なアカウント・サービス
- Azureアカウント
- 以下のAzureリソースへのアクセス権
  - Azure AI Searchサービス
  - Azure Blob Storageアカウント
  - Azure Cognitive Servicesアカウント
  - Azure OpenAIサービス（RAG機能使用時）

### 1.2 想定する読者
このセットアップ手順は、コンピュータの基本的な知識はあるが、特定の開発環境（Python、Azure、WSLなど）に精通していないユーザーを対象としています。

### 1.3 対象リポジトリ
このセットアップ手順は以下のリポジトリを対象としています：
- リポジトリURL: https://github.com/dsc-chiba-u/hackathon-20250324/
- 説明: ハッカソン20250324用の多言語Azure AI Searchアプリケーション

## 2. macOS環境のセットアップ

### 2.1 Homebrewのインストール

Homebrewは、macOSのパッケージマネージャーで、必要なソフトウェアを簡単にインストールできます。

1. ターミナルを開きます（Finderから「アプリケーション」→「ユーティリティ」→「ターミナル」）

2. Homebrewがすでにインストールされているか確認します：
   ```bash
   brew --version
   ```

3. インストールされていない場合は、以下のコマンドを実行してインストールします：
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.HGitHuhubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
   
4. インストール後、指示に従ってPATHを設定します。通常は以下のようなコマンドを実行します：
   ```bash
   echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```

Homebrew公式サイト: https://brew.sh/ja/

### 2.2 Pythonのインストール

1. Homebrewを使用してPython 3.11をインストールします：
   ```bash
   brew install python@3.11
   ```

2. インストールが完了したら、Pythonのバージョンを確認します：
   ```bash
   python3 --version
   ```
   
3. バージョンが3.8以上であることを確認します（3.11.xが表示されるはずです）。

### 2.3 Azure CLIのインストール

1. Homebrewを使用してAzure CLIをインストールします：
   ```bash
   brew install azure-cli
   ```

2. インストールが完了したら、バージョンを確認します：
   ```bash
   az --version
   ```

Azure CLI公式ドキュメント: https://learn.microsoft.com/ja-jp/cli/azure/install-azure-cli-macos

### 2.4 Gitのインストール（未インストールの場合）

1. Gitがインストールされているか確認します：
   ```bash
   git --version
   ```

2. インストールされていない場合は、Homebrewを使用してインストールします：
   ```bash
   brew install git
   ```

Git公式サイト: https://git-scm.com/download/mac

## 3. Windows環境のセットアップ

### 3.1 WSL (Windows Subsystem for Linux)のインストール

WSLを使用すると、Windows上でLinux環境を実行できます。これにより、Linuxベースのツールチェーンを使用した開発が可能になります。

1. 管理者権限でPowerShellを開きます
   - スタートメニューでPowerShellを右クリックし、「管理者として実行」を選択

2. 以下のコマンドを実行してWSLをインストールします：
   ```powershell
   wsl --install
   ```
   
3. コンピュータを再起動します

4. 再起動後、自動的にUbuntuのインストールが開始されます。ユーザー名とパスワードを設定します
   - パスワードは入力時に表示されませんが、正しく入力されています

WSL公式ドキュメント: https://learn.microsoft.com/ja-jp/windows/wsl/install

### 3.2 Ubuntu環境でのPythonセットアップ

1. WSL Ubuntuターミナルを開きます（スタートメニューから「Ubuntu」を検索）

2. パッケージリストを更新します：
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

3. Pythonと必要なパッケージをインストールします：
   ```bash
   sudo apt install -y python3 python3-pip python3-venv
   ```

4. Pythonのバージョンを確認します：
   ```bash
   python3 --version
   ```
   
5. バージョンが3.8以上であることを確認します。

### 3.3 Azure CLIのインストール（Ubuntu環境）

1. 必要なパッケージをインストールします：
   ```bash
   sudo apt install -y ca-certificates curl apt-transport-https lsb-release gnupg
   ```

2. Microsoft署名キーを取得します：
   ```bash
   curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
   ```

3. Azure CLIリポジトリを追加します：
   ```bash
   AZ_REPO=$(lsb_release -cs)
   echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | sudo tee /etc/apt/sources.list.d/azure-cli.list
   ```

4. パッケージリストを更新し、Azure CLIをインストールします：
   ```bash
   sudo apt update && sudo apt install -y azure-cli
   ```

5. インストールが完了したら、バージョンを確認します：
   ```bash
   az --version
   ```

Azure CLI公式ドキュメント: https://learn.microsoft.com/ja-jp/cli/azure/install-azure-cli-linux

### 3.4 Gitのインストール（Ubuntu環境）

1. Gitをインストールします：
   ```bash
   sudo apt install -y git
   ```

2. インストールが完了したら、バージョンを確認します：
   ```bash
   git --version
   ```

## 4. プロジェクトセットアップ（共通手順）

### 4.1 リポジトリのクローン

1. コマンドライン（macOSのターミナルまたはWindows WSLのUbuntuターミナル）で、作業ディレクトリに移動します：
   ```bash
   cd ~
   mkdir -p works
   cd works
   ```

2. ハッカソンリポジトリをクローンします：
   ```bash
   git clone https://github.com/dsc-chiba-u/hackathon-20250324.git
   cd hackathon-20250324
   ```

   注意: 
   - このリポジトリはパブリックリポジトリのため、GitHubアカウントがなくても上記コマンドでクローンできます

### 4.2 Python仮想環境のセットアップ

仮想環境は、プロジェクト固有のPythonパッケージをシステムのグローバル環境から分離するために使用します。

1. プロジェクトディレクトリで、仮想環境を作成します：
   ```bash
   python3 -m venv .venv
   ```

2. 仮想環境を有効化します：
   - macOSとWSL (Ubuntu)の場合：
     ```bash
     source .venv/bin/activate
     ```
   - Windows PowerShellの場合（WSLを使用しない場合）：
     ```powershell
     .\.venv\Scripts\activate
     ```

3. 仮想環境が有効化されると、プロンプトの先頭に `(.venv)` が表示されます

4. 必要なパッケージをインストールします：
   ```bash
   pip install -r **requirements.txt**
   ```

仮想環境の詳細: https://docs.python.org/ja/3/library/venv.html

### 4.3 必要なPythonパッケージ

このプロジェクトでは、以下のPythonパッケージが使用されています：
- azure-ai-projects
- azure-ai-inference[prompts]
- azure-identity
- azure-search-documents
- azure-mgmt-resource
- azure-mgmt-storage
- azure-storage-blob
- pandas
- python-dotenv
- opentelemetry-api

## 5. Azure環境の設定

### 5.1 Azureにログイン

1. コマンドラインから、Azureにログインします：
   ```bash
   az login
   ```
   
   このコマンドを実行すると、デフォルトのWebブラウザが開き、Azureログインページが表示されます。
   
2. Azureアカウントの資格情報を入力してログインします。

3. ログイン後、現在のサブスクリプション情報を確認します：
   ```bash
   az account show
   ```

4. 別のサブスクリプションを使用する場合は、以下のコマンドを実行します：
   ```bash
   az account set --subscription <サブスクリプションID>
   ```

Azure CLI認証の詳細: https://learn.microsoft.com/ja-jp/cli/azure/authenticate-azure-cli

### 5.2 環境変数ファイルの生成

プロジェクトで使用するAzureリソースの環境変数ファイルを生成します。

1. プロジェクトディレクトリで、以下のコマンドを実行します：
   ```bash
   python setup_env_unified.py -g <リソースグループ名> -o environment/<出力ファイル名>.env
   ```

2. ハッカソンリソース用の環境ファイルを生成する例：
   ```bash
   python setup_env_unified.py -g hackathon20250324 -o environment/hackathon20250324.env --force
   ```

3. 生成された環境変数ファイルには以下の情報が含まれています：
   - Azure Storage設定
   - Azure Search設定
   - Azure Cognitive Services設定
   - Azure OpenAI設定
   - モデルデプロイメント情報

## 6. 環境の動作確認

### 6.1 環境変数の読み込みと確認

1. 環境変数ファイルを読み込みます：
   - macOSとWSL (Ubuntu)の場合：
     ```bash
     source environment/hackathon20250324.env
     ```
   - Windows PowerShellの場合（WSLを使用しない場合）：
     ```powershell
     # PowerShell用の環境変数読み込みスクリプトが必要です
     # dotenv.ps1 などのスクリプトを使用するか、手動で環境変数を設定します
     ```

2. 重要な環境変数が正しく設定されていることを確認します：
   ```bash
   echo $AZURE_STORAGE_ACCOUNT
   echo $AZURE_OPENAI_ENDPOINT
   echo $AZURE_SEARCH_SERVICE_ENDPOINT
   ```

### 6.2 Azure Storageへの接続確認

1. ストレージアカウントの情報を確認します：
   ```bash
   az storage account show --name $AZURE_STORAGE_ACCOUNT
   ```

2. Blobコンテナの一覧を表示します：
   ```bash
   az storage container list --account-name $AZURE_STORAGE_ACCOUNT --account-key $AZURE_STORAGE_KEY -o table
   ```

3. 特定のコンテナ内のBlobを一覧表示します：
   ```bash
   az storage blob list --container-name documents --account-name $AZURE_STORAGE_ACCOUNT --account-key $AZURE_STORAGE_KEY -o table
   ```

### 6.3 Python SDKを使用した接続確認

1. Pythonを使用して接続をテストします：
   ```bash
   python -c "from azure.storage.blob import BlobServiceClient; conn_str=open('environment/hackathon20250324.env').read().split('AZURE_STORAGE_CONNECTION_STRING=')[1].split('\n')[0].strip('\"'); client=BlobServiceClient.from_connection_string(conn_str); print([c.name for c in client.list_containers()])"
   ```

## 7. アプリケーションの実行

### 7.1 Blobストレージ管理

```bash
# ファイルのアップロード（階層構造を維持）
python blob_manager.py --action upload --container documents --path contents/csv/products.csv --prefix contents/csv

# Blobの一覧表示
python blob_manager.py --action list --container documents
```

### 7.2 インデックスの作成

```bash
# PDFファイルからインデックスを作成
python create_pdf_index.py --index-name technical-docs --container documents --prefix contents/technical --use-skillset --env-file environment/hackathon20250324.env

# CSVファイルからインデックスを作成
python create_csv_index.py --use-skillset --index-name products-index --sample-file contents/csv/products.csv --id-as-string
```

### 7.3 PDFチャットの実行

```bash
# PDFドキュメントを使用したチャット
python chat_with_pdf.py --index-name pdf-docs-index --env-file environment/hackathon20250324.env
```

## 8. トラブルシューティング

### 8.1 仮想環境の問題

1. 仮想環境が正しく有効化されていない場合：
   - 仮想環境を再度有効化します：
     ```bash
     # macOSとWSL (Ubuntu)の場合
     source .venv/bin/activate
     
     # Windows PowerShellの場合
     # .\.venv\Scripts\activate
     ```

2. パッケージのインストールエラーが発生した場合：
   - pipを最新バージョンに更新してから再試行します：
     ```bash
     pip install --upgrade pip
     pip install -r requirements.txt
     ```

### 8.2 認証エラー

Azureリソースへのアクセスに問題がある場合：

1. 認証を再確認します：
   ```bash
   az login
   ```

2. 環境変数を再確認します：
   ```bash
   source environment/hackathon20250324.env
   echo $AZURE_OPENAI_ENDPOINT
   echo $AZURE_SEARCH_SERVICE_ENDPOINT
   ```

### 8.3 ソフトデリート状態のリソース管理

リソースの削除後に問題が発生した場合、ソフトデリート状態のリソースを確認・管理します：

```bash
# ソフトデリート状態のリソースを一覧表示
python purge_hackathon_resources.py --list

# ソフトデリート状態のリソースを完全に削除
python purge_hackathon_resources.py
```

### 8.4 GitHubのアクセス問題

プライベートリポジトリへのアクセスに問題がある場合：

1. GitHubアカウントが必要です（パブリックリポジトリの閲覧・クローンのみであればアカウント不要）

2. Gitの設定情報を確認します：
   ```bash
   git config --list
   ```

3. プライベートリポジトリにアクセスするための権限が付与されているか確認します
   - リポジトリ管理者に連絡し、アクセス権を要求してください

## 9. 便利なリソースとリンク

- Azure CLI ドキュメント: https://learn.microsoft.com/ja-jp/cli/azure/
- Python 公式ドキュメント: https://docs.python.org/ja/3/
- WSL 公式ドキュメント: https://learn.microsoft.com/ja-jp/windows/wsl/
- Homebrew 公式サイト: https://brew.sh/ja/
- GitHub ドキュメント: https://docs.github.com/ja
- Azure OpenAI Service: https://learn.microsoft.com/ja-jp/azure/ai-services/openai/
- Azure AI Search: https://learn.microsoft.com/ja-jp/azure/search/

この手順書に従うことで、macOSまたはWindows環境でAzureリソースを活用したAI Searchアプリケーションの環境を簡単にセットアップし、基本的な機能をテストすることができます。 