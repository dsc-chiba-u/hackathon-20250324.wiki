### 0. Azure のセットアップ

- https://portal.azure.com/ へアクセスします。
- ログイン画面になりますので、配布されたご自身のアカウント名を入力したのち、規定パスワードを入力します。その後、パスワードの変更を求められます。
- 「２段階認証の設定が必要です」というメッセージが出ますので、次に進み、画面の指示に従い設定を行います。

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/182b2ab5-2ae6-4e77-bde6-4c1e8a20c33a" />

### 1. RAG などで利用したいファイルのアップロード

- ログインに成功したら[こちら](https://portal.azure.com/#@datasciencecore.onmicrosoft.com/resource/subscriptions/1130baca-cedb-4084-870b-17d8ab78821e/resourceGroups/hackathon20250324/providers/Microsoft.Storage/storageAccounts/hackathon20250324storage/storagebrowser)にアクセスします。
- 画面中程に `Blob containers` というアイコンがありますのでクリックします。こちらに `アカウント名-datasc` というディレクトリが作成されています。
  - ディレクトリ数が多いですので、 `Search containers by prefix` という検索ボックスにご自身のアカウント名の一部などを入れるとフィルタリングがかかり探しやすくなります。
- 利用したいデータを作成済みの `documents` フォルダ内にアップロードして下さい。
  - 画面上部メニューから `Upload` を選びます。複数ファイルでも大丈夫です。
  - 個別に権限設定が有効になっていますので他者のディレクトリの中身は見れないようになっています。

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/23340717-40a1-43aa-9f56-bacabcc16b99" />


### 2. AI Foundry でプロジェクトを開く

- 画面上部の検索ボックスに `Azure AI Foundry` と入力し、検索された一番上の Azure AI Foundry を選択して下さい。 `アカウント名-datasc-proj` というファイルを選んで下さい。画面に `Launch studio` というリンクが現れますので、それをクリックします。
- (Authenticating... という表示から切り替わらない場合は、ブラウザでリロード→再ログインを試してみてください)

### 3. AI Foundry を開く

- 画面の Jump into a project in Azure AI Foundry という部分の下に、今選んだプロジェクトファイル名がありますので、それをクリックして下さい。

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/d70e0fa9-e147-4637-89bb-46773890c68e" />


### 4. Chat Playgrounds を開く

- 開かれたプロジェクトの左ペインから `Playgrounds` を選択して下さい。いくつかメニューが表示されますが、一番上に出ている `Chat playground` のボタンをクリックして下さい。

### 5. 利用したいデータを投入して Index を作成する

データは PDF, Word, Excel, PPT, txt のデータが利用できます。

- a. 画面中程にある `Add your data` をクリックしてメニューを開きます。`+ Add a new data source` というボタンが現れますので、これをクリックします。
- b. `Data source` のプルダウンメニューから `Azure Blob Storage` を選びます
- c. `Blob store` のプルダウンメニューから、`利用者のアカウント名-datasc-store` を選びます。
- d. 下に現れる対象ディレクトリから利用したいファイルやディレクトリ全体を選択します。
- e. `Next` がクリック出来るようになりますのでクリックします。
- f. `Select Azure AI Search service` プルダウンメニューで `hackathon20250324aisearch` を選択します。
- g. `Vector index` に名称を付けます。デフォルト値でも良いですが、ご自身のメールアドレスを文字列化したものなどが管理上分かりやすくて良いと思います。また複数作成することになりますので、それぞれに分かりやすい接尾詞をつけるなどすると良いでしょう（例: `firstname-lastname-trial-001` など）
- h. `Schedule updates` はそのまま `One time indexing (no scheduled updates)` にします。
- i. 次の画面では何もせず `Next` をクリックします。
- j. 設定検証が終わると `Create vector index` がクリック可能になるのでクリックします。
- k, Index の作成が始まります。数分掛かります。
- l, `Ingestion status` の Step が完了するとRAGを利用する準備は完了です。

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/53536e9e-b7eb-40cd-9df8-74ca6bfcebfe" />

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/72136ce3-b17b-4f2c-8f7e-ae08a0250019" />

<img width="1140" alt="image" src="https://github.com/user-attachments/assets/32297959-ea6e-4a88-b53d-20649bd0380b" />

### 6. RAG の利用

- Index が終わりますとご自身でアップロードしたドキュメントが Index 化され利用可能になっています。Chat playground から画面右下のチャットエリアに何かご自身のアップロードしたドキュメントに関する質問などを投げて下さい。

### 7. Index の更新（追加）

- a. プロジェクト画面を開きます（上記 4 と同じページです）
- b. 左ペイン下方の Data + indexes をクリックします
- c. 更新したい index を選びます
- d. 画面上部に現在のバージョンを示すプルダウンメニューと、+ New version というボタンがありますので、+ New version をクリックします
- e. データソースを選択するプルダウンメニューが表示されますので、上記 5-c で選んだデータソースをここでも選びます
- f. 追加するドキュメントが選択出来ますので、選択をして Create ボタンを押します。
- g. Index の更新が始まります。数分掛かります。
- h. 上記 "5" に戻ります。

### 8. Index の削除

- a. プロジェクト画面を開きます（上記 4 と同じページです）
- b. 左ペイン下方の Data + indexes をクリックします
- c. 削除したい index を選びます
- d. 画面上部メニューから Archive を選びます
- e. Archive 後、１分程度反映に時間が掛かります

### 8. 新しい Project を作る
- a. プロジェクト画面を開きます（上記 4 と同じページです）
- b. 画面最上部に現在の Project 名が表示されていますが、プルダウンメニューになっていますので、選択すると + Create new project というメニューが表示されますので選択します
- c. Project の名前を入力して Create project をクリックします。
- d. 新しいプロジェクトとして "a" の画面になります。"3" と同じ画面ですので、以後はこれまでの説明の通りに適宜操作をして下さい

### 9. Project の削除

- a. 画面最上部に現在の Project 名が表示されていますが、プルダウンメニューになっていますので、選択すると All projects というメニューが一番下に表示されますので選択します
- b. 削除したいプロジェクトを選択し、画面上部のメニューから Delete project をクリックします
- c. 削除後、１分程度反映に時間が掛かります