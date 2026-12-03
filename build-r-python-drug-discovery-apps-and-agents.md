author: Chanin Nantasenamat
id: build-r-python-drug-discovery-apps-and-agents
categories: snowflake-site:taxonomy/solution-center/certification/quickstart, snowflake-site:taxonomy/product/ai, snowflake-site:taxonomy/product/applications-and-collaboration, snowflake-site:taxonomy/snowflake-feature/snowpark, snowflake-site:taxonomy/snowflake-feature/cortex-analyst, snowflake-site:taxonomy/snowflake-feature/cortex-search, snowflake-site:taxonomy/industry/healthcare-and-life-sciences
language: en
summary: アロマターゼ阻害を予測する R の QSAR モデルを学習し、Snowpark Container Services 上の R Plumber で提供して、Streamlit、MCP、Cortex Agents から利用できるようにします。
environments: web
status: Published
feedback link: https://github.com/Snowflake-Labs/sfguides/issues

# Snowflake 上で R と Python を活用した創薬アプリとエージェントを構築する

## 概要

創薬チームは分子モデリングやケモインフォマティクスで R を多用していますが、R モデルを構築する場所と、実験科学者（ベンチサイエンティスト）がそれを利用する場所との間には、しばしば隔たりがあります。ヒトアロマターゼ（`CYP19A1`）を例に考えてみましょう。これはアンドロゲン（アンドロステンジオンおよびテストステロン）をエストロゲン（エストロンおよびエストラジオール）に変換するシトクロム P450 酵素です。ホルモン受容体陽性乳がんは増殖にエストロゲンを必要とするため、レトロゾール、アナストロゾール、エキセメスタンなどの阻害薬でアロマターゼを阻害することは主要な治療戦略となっています。

アロマターゼ阻害薬に関する既発表の定量的構造活性相関（QSAR）およびプロテオケモメトリクス研究（[Worachartcheewan et al., 2014](https://www.sciencedirect.com/science/article/abs/pii/S0169743914001646); [Shoombuatong et al., 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4614109/); [Simeon et al., 2016](https://peerj.com/articles/1979/); [Shoombuatong et al., 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6123608/)）を踏まえ、本チュートリアルで構築するワークフローでは、R の QSAR モデルを学習・デプロイし、分子の化学構造から直接その阻害活性（`pIC50`：モル濃度 `IC50` の常用対数に負号を付けた値で、`pIC50 >= 6.5` は Active な阻害剤を示します）を推定します。下図の左側（パネル A）はエストロゲン生合成経路と QSAR の阻害標的を、右側（パネル B）はヒト胎盤アロマターゼの実験的 X 線結晶構造（RCSB Protein Data Bank エントリ [3EQM](https://www.rcsb.org/structure/3EQM)、分解能 2.90 オングストローム。アンドロステンジオンおよびヘム補因子と結合した `CYP19A1` の複合体）を示しています。

![Two-panel diagram showing (A) the estrogen biosynthesis pathway from androgens via aromatase CYP19A1 to estrogens and its blockade by aromatase inhibitors, and (B) the experimental X-ray crystal structure of human placental aromatase RCSB PDB 3EQM at 2.90 angstrom resolution with bound androstenedione and heme cofactor](assets/aromatase-pathway-structure.png)

多くのラボでは、動作する R モデルがローカルの CSV ファイルを読み込むノート PC や、オンプレミスのハイパフォーマンスコンピューティング（HPC）ラックに閉じ込められたままになっており、本番環境へ移行するにはパイプラインを別の言語で書き直す必要があると考えられがちです。本ガイドではその代わりに、Snowflake 上で R と Python を組み合わせ、再現可能でテスト可能なステージ構成にします（[Schaduangrat et al., 2020](https://link.springer.com/article/10.1186/s13321-020-0408-x)）。R では、`rcdk` が Chemistry Development Kit（CDK）を用いて 1,024 ビットの Extended-Connectivity Fingerprints（ECFP4）を計算し、`caret` が分散がほぼゼロのビットを除外し、`ranger` が 500 本の木からなる分位点ランダムフォレストを学習し、R Plumber API が Snowpark Container Services 上でモデルを提供します。Python と Snowflake は、Snowflake Notebooks での ChEMBL データのキュレーション、SQL サービス関数、対話型の Streamlit in Snowflake アプリ、Model Context Protocol（MCP）サーバー、そして Cortex Agent を担います。

具体的には、7,040 件の生の ChEMBL 活性レコードを 2,751 件のユニークな化合物にキュレーションし、レトロゾール（`CHEMBL1444`、実測 `pIC50` は `9.15`）を、その Simplified Molecular Input Line Entry System（SMILES）文字列から R によるライブ予測（`7.89`、未較正のモデル分位点で 5 〜 95 パーセンタイルは `5.79` 〜 `9.22`）まで、SQL、Streamlit、MCP、Cortex Agents を通して追跡します。次のセクションでは、この過程で習得できる具体的なスキルをまとめます。

### 前提条件
- R、Python、SQL の基本的な知識
- ローカルターミナルでのコマンド実行に慣れていること

これらの前提知識を踏まえ、本チュートリアルで扱うスキルを確認しましょう。

### 学習内容
- Snowflake Notebook でヒトアロマターゼの ChEMBL 生物活性レコードをキュレーションし、標準化する方法
- R で `rcdk` を使って SMILES 文字列を 1,024 ビットの ECFP4 円形フィンガープリントにエンコードし、`ranger` で分位点ランダムフォレストを学習する方法
- 分散がほぼゼロのフィンガープリントビットを除外する前に学習セットとテストセットを分割し、特徴量選択によるリークを防ぐ方法
- R モデル、その順序付き特徴量リスト、Plumber API を Snowpark Container Services 上のコンテナサービスとしてパッケージ化する方法
- プログラマティックアクセストークン（PAT）を使用して、パブリックな Snowpark Container Services エンドポイントに認証する方法
- R サービスを SQL サービス関数、マルチページの Streamlit in Snowflake アプリ、外部 MCP クライアント、Cortex Agent に接続する方法
- 他の研究者がサービスに依存する前に確認すべき、統計面・運用面・ガバナンス面の制約

本チュートリアルで扱うスキルを把握したら、ご自身の環境でワークフローを実行するために必要なアカウントとツールを準備しましょう。

### 必要なもの
- 初回セットアップ用に `ACCOUNTADMIN` 権限を持つ [Snowflake アカウント](https://signup.snowflake.com/?utm_source=snowflake-devrel&utm_medium=developer-guides&utm_cta=developer-guides)へのアクセス
- `linux/amd64` ビルドに対応した [Docker](https://www.docker.com/)
- ご自身のアカウントへの接続が設定済みの [Snowflake CLI](https://docs.snowflake.com/en/developer-guide/snowflake-cli/index)
- `requests`、`pandas`、`pyyaml`、`toml`、`rdkit`、`snowflake-connector-python` がインストールされた Python 3.11 以降

これらの前提条件が揃ったら、これから組み立てるアーキテクチャとコンポーネントを見ていきましょう。

### 構築するもの
ヒトアロマターゼ阻害を予測する、R と Python によるエンドツーエンドの創薬アプリケーションを構築します。

- Snowflake Notebook 上の生物学的標的とキュレーションのワークフロー。ヒトアロマターゼ（`CHEMBL1978`）の生の ChEMBL レコードを、探索的分析と Lipinski の Rule-of-Five 記述子を備えた重複排除済みの 2,751 化合物に変換します
- CDK ECFP4 フィンガープリントを計算し、情報量の多いビットを選択し、500 本の木からなる `ranger` 分位点ランダムフォレストを学習して、モデルと特徴量のアーティファクトをペアでエクスポートする R 学習スクリプト
- `/health`、`/predict`、`/sf/*` の SQL サービス関数ルート、および `/mcp` を公開し、MCP を介して外部 AI チャットクライアントと直接接続する、Snowpark Container Services 上の R Plumber コンテナサービス
- 共有 SQL 関数（`PREDICT_PIC50`、`ECFP4`、`SIMILAR_COMPOUNDS`、`EXPLAIN_PREDICTION`、および RDKit の `RO5`）と、2,751 化合物をバッチスコアリングする 2 つ目の Snowflake Notebook
- Dashboard、Single Prediction、Batch Prediction、About、Ask an Agent の各ページを持つマルチページの Streamlit in Snowflake アプリ
- Apache Ossie セマンティックビュー（`AROMATASE_SV`）、Cortex Search サービス（`ASSAY_SEARCH`）、候補トリアージプロシージャ（`TRIAGE_COMPOUNDS`）を基盤とする Cortex Agent（`AROMATASE_AGENT`）

以下の 4 レーン構成のアーキテクチャ図は、システム全体のすべてのデータ受け渡しと呼び出し経路を示しており、本チュートリアルの各セクションはこの 4 つのレーンの順に進みます。

![Architecture of the R and Python drug discovery app across four lanes: data preparation and model training, model serving and compound scoring, exploring results in Streamlit, and research Q&A and candidate triage with Cortex Agents](assets/methodology-architecture.png)

1. **データ準備 + モデル学習。** Notebook 01（`01_PREPARE_TRAINING_DATA`）が `CHEMBL1978` の ChEMBL 生物活性レコードを取得し、重複のない 2,751 化合物を `CHEMBL1978_COMPOUNDS` にキュレーションして、`chembl1978_cleaned.csv` を `@QSAR_STAGE` にエクスポートします。R 学習スクリプト（`docker/train_rcdk.R`）がその CSV を読み込み、1,024 ビットの CDK ECFP4 フィンガープリントを計算し、情報量の多いビットを選択して、500 本の木からなる `ranger` 分位点ランダムフォレスト（`R MODEL ARTIFACTS`）を学習します。
2. **モデル提供 + 化合物スコアリング。** 保存された `.rds` モデル、順序付きの `kept_bits.csv` リスト、実測化合物のフィンガープリントは、Snowpark Container Services 上の R Plumber サービス（`QSAR_PLUMBER_SVC`）にパッケージ化されます。外部 AI チャットクライアント（`MCP CLIENT`）は PAT を使って HTTPS 経由で `/mcp` に接続し、6 つの R ツールを直接呼び出します。一方、共有 SQL 関数（`sql/functions.sql`）は `/sf/*` をラップしており、Notebook 02（`02_SCORE_COMPOUNDS`）が 2,751 化合物すべてをバッチスコアリングできるようにします。
3. **結果の探索。** Notebook 02 はスコアリング済みテーブル（`PREDICTIONS + DESCRIPTORS`）を書き込み、ステージ用のサマリー（`dashboard_eda.csv`、`dashboard_ro5.csv`、`dashboard_predictions.csv`、`top_features.csv`、`training_metrics.json`）を `@QSAR_STAGE` にエクスポートします。Streamlit in Snowflake アプリ（`QSAR_AROMATASE_APP`）は Dashboard ページと About ページのために `@QSAR_STAGE` を読み込み、Single Prediction と Batch Prediction では `QSAR_PLUMBER_SVC` の `/predict` を呼び出します。
4. **研究 Q&A + 候補トリアージ。** `AROMATASE_AGENT` は Cortex Analyst（`AROMATASE_SV`）、Cortex Search（`ASSAY_SEARCH`）、候補トリアージプロシージャ（`TRIAGE_COMPOUNDS`、上限 20 SMILES）、および共有 SQL 関数をオーケストレーションし、対話型の Q&A と候補の優先順位付け（`ASK AN AGENT`）を実現します。実線の矢印はレーン内のステップを、破線の矢印はレーンをまたぐアーティファクトやサービスの呼び出しを表します。

アーキテクチャの全体像が把握できたら、プロジェクトファイルを作成し、Snowflake 環境をプロビジョニングしましょう。

## セットアップ

ノートブックやコンテナのビルドを実行する前に、プロジェクトファイルのローカルコピーと、ワークフローをホストする Snowflake のロール、ウェアハウス、データベース、コンピュートプール、外部アクセス統合が必要です。

### 作業ディレクトリの作成

セットアップスクリプトは、38 個のプロジェクトファイルすべて（`data/`、`docker/`、`streamlit/`、`notebooks/`、`native_app/`、`scripts/`、`sql/`、`agent/`、`docs/`）を、お使いのコンピューター上の `bioinformatics/r-python-drug-discovery` 内に直接作成します。スクリプトにはソースファイルと学習済みの `.rds` モデルが埋め込まれており、2 つの学習データ CSV（`chembl1978_cleaned.csv` と `train_fingerprints.csv`）を本ガイドの [`assets/data/`](https://github.com/Snowflake-Labs/sfquickstarts/tree/master/site/sfguides/src/build-r-python-drug-discovery-apps-and-agents/assets/data) フォルダからダウンロードして、それぞれの SHA-256 チェックサムを検証します。そのため、別のリポジトリをクローンする必要はありません。`curl` とインターネット接続が必要です。

[setup_r_python_drug_discovery.sh](https://raw.githubusercontent.com/Snowflake-Labs/sfquickstarts/master/site/sfguides/src/build-r-python-drug-discovery-apps-and-agents/src/setup_r_python_drug_discovery.sh) を開き、任意のローカル作業ディレクトリに保存します（例：ブラウザの **Save Page As**（名前を付けてページを保存）コマンドを使用）。このスクリプトは本ガイドの `assets/` と並ぶ `src/` フォルダに同梱されています。すでにガイドのファイルをダウンロード済みの場合は、代わりに `src/setup_r_python_drug_discovery.sh` を作業ディレクトリにコピーしてください。

**このステップを実行します：** `setup_r_python_drug_discovery.sh` があるディレクトリでターミナルを開いてセットアップスクリプトを実行し、`bioinformatics/r-python-drug-discovery` に移動します。

```bash
bash setup_r_python_drug_discovery.sh
cd bioinformatics/r-python-drug-discovery
pwd
```

**期待される出力：** 以下の期待されるセットアップ出力を確認してください（操作は不要です。この時点では Snowflake のステートメントやコンテナのビルドはまだ実行されておらず、本ガイドで以降に登場する相対ファイルパスはすべて `bioinformatics/r-python-drug-discovery` から実行します）。

```text
Created 38 project files in bioinformatics/r-python-drug-discovery.
No Snowflake statements or container builds were executed.
```

`r-python-drug-discovery` ディレクトリは、アーキテクチャのレイヤーごとに構成されています。

| フォルダ | 内容 |
|---|---|
| `data/` | 同梱モデルに使用した、クリーニング済み `CHEMBL1978` データセット（2,751 化合物）のスナップショット |
| `docker/` | R 学習スクリプト（`train_rcdk.R`）、Plumber API（`plumber_api.R`）、`Dockerfile.plumber`、SPCS 仕様、同梱のモデルアーティファクト |
| `streamlit/` | マルチページ Streamlit アプリ（`app.py`、`_shared.py`、各ページモジュール） |
| `notebooks/` | `01_prepare_training_data.ipynb`（キュレーションと EDA）および `02_score_compounds.ipynb`（バッチスコアリングとエージェント用テーブル） |
| `native_app/` | コンシューマーごとの MCP デプロイ用のオプションの Snowflake Native App パッケージ |
| `scripts/` | エンドポイントのスモークテスト（`test_endpoint.py`）、ダッシュボードデータ生成スクリプト、エージェントのデプロイスクリプト（`deploy_agent.py`） |
| `sql/` | Snowflake のセットアップ（`setup.sql`）、共有 SQL 関数（`functions.sql`）、エージェントの DDL（`agent.sql`） |
| `agent/` | Cortex Agent 仕様（`aromatase_agent.yaml`）、Apache Ossie セマンティック仕様（`aromatase_sv_ossie.yaml`）、15 ケースの評価用フィクスチャ |
| `docs/` | 単体の MCP クライアントウォークスルー（`mcp-walkthrough.md`） |

リポジトリがディスク上に用意できたら、次はパイプラインを所有・実行する Snowflake オブジェクトを作成します。

### Snowflake オブジェクトの作成

**このステップを実行します：** Snowsight の SQL ワークシートで `sql/setup.sql` を開き、`<your_user>` をご自身の Snowflake ユーザー名に置き換えて、ステップ 1 〜 4 を実行します。このスクリプトは以下をプロビジョニングします。

- `QSAR_ROLE`：すべてのプロジェクトオブジェクトを所有し、`SYSADMIN` に付与される専用ロール
- `QSAR_WH`：SQL クエリ用の X-Small ウェアハウス
- `QSAR_DB`：ステージ `QSAR_STAGE`、イメージリポジトリ `QSAR_REPO`、監査テーブル `QSAR_PREDICTIONS_LOG` を含むデータベース
- `QSAR_CPU_POOL`：R Plumber サービス用の単一ノード `CPU_X64_S` コンピュートプール
- `QSAR_ST_POOL`：Streamlit のコンテナランタイムとノートブック実行用の小規模な `CPU_X64_XS` コンピュートプール
- `QSAR_APP_EAI`：アプリが PyPI からパッケージをインストールし、必要に応じて PubChem に問い合わせることを許可する外部アクセス統合
- `QSAR_NB_EAI`：ノートブックが ChEMBL の生物活性データを取得し、`rdkit` をインストールすることを許可する外部アクセス統合

以下の **sql/setup.sql** から、中核となるロール、コンピュートプール、権限付与の部分を確認してください（Snowsight では `sql/setup.sql` スクリプト全体を実行します）。

```sql
USE ROLE ACCOUNTADMIN;

CREATE ROLE IF NOT EXISTS QSAR_ROLE;
GRANT ROLE QSAR_ROLE TO USER <your_user>;
-- SYSADMIN (and so ACCOUNTADMIN) inherits QSAR_ROLE, so admin CLI connections can use its objects
GRANT ROLE QSAR_ROLE TO ROLE SYSADMIN;

CREATE COMPUTE POOL IF NOT EXISTS QSAR_CPU_POOL
    MIN_NODES = 1
    MAX_NODES = 1
    INSTANCE_FAMILY = CPU_X64_S
    AUTO_RESUME = TRUE
    AUTO_SUSPEND_SECS = 3600
    COMMENT = 'QSAR aromatase SPCS inference';
GRANT USAGE, MONITOR ON COMPUTE POOL QSAR_CPU_POOL TO ROLE QSAR_ROLE;
GRANT BIND SERVICE ENDPOINT ON ACCOUNT TO ROLE QSAR_ROLE;
GRANT DATABASE ROLE SNOWFLAKE.PYPI_REPOSITORY_USER TO ROLE QSAR_ROLE;
```

本ガイドで作成するものはすべて `QSAR_ROLE` が所有します。`sql/setup.sql` は `QSAR_ROLE` を `SYSADMIN` に付与するため、デフォルトロールが `SYSADMIN` または `ACCOUNTADMIN` の接続からでも Snowflake CLI コマンドを実行できます。

**確認：** Snowsight ワークシートで以下の検証クエリを実行し、`QSAR_ROLE` が必要なウェアハウス、コンピュートプール、統合、エンドポイントの権限を保持していることを確認します。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
SHOW GRANTS TO ROLE QSAR_ROLE;
SELECT "privilege", "granted_on", "name"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
WHERE "granted_on" IN ('WAREHOUSE', 'COMPUTE_POOL', 'INTEGRATION', 'ACCOUNT')
ORDER BY 2, 3, 1;
```

このフィルタ結果には 8 行が表示されるはずです。アカウントに対する `BIND SERVICE ENDPOINT`、`QSAR_CPU_POOL` と `QSAR_ST_POOL` に対する `USAGE` と `MONITOR`、`QSAR_APP_EAI` と `QSAR_NB_EAI` に対する `USAGE`、そして `QSAR_WH` に対する `USAGE` です。`SNOWFLAKE.PYPI_REPOSITORY_USER` データベースロールは別個の付与であり、これにより `RO5()` がノートブックの RDKit バージョンを固定できます。`sql/setup.sql` の最後にある `SHOW IMAGE REPOSITORIES` が返す `repository_url` を記録しておいてください。R のコンテナイメージはその URL にプッシュします。

Snowflake のロール、プール、ステージ、外部アクセス統合の準備ができたら、R モデルの基盤となる ChEMBL の実験的な生物活性レコードのキュレーションに進みます。

## データ準備 + モデル学習

このステージでは、human aromatase の raw ChEMBL bioactivity records をクリーンな modeling table に整備し、R で 500-tree の `ranger` quantile random forest を学習します。

### 学習データを準備する

モデルを学習する前に、どの experimental measurements を採用するかを決め、それらを単一の非冗長な table に標準化する必要があります。`IC50` 値は、assay において 50% inhibition に対応する濃度です。一方、model prediction は新しい測定値ではなく推定値です。

#### コホートを整備する

`notebooks/01_prepare_training_data.ipynb` は、human aromatase (`CHEMBL1978`) の public ChEMBL records に対して、4段階の curation funnel を適用します。

1. **Source (`7,040` activity records):** target `CHEMBL1978` に関連付けられたすべての bioactivity records を ChEMBL REST API からクエリします。
2. **Select (`3,960` `IC50` records):** binding assays (`assay_type = 'B'`) のうち、正確な potency measurements (`standard_type = 'IC50'` and `standard_relation = '='`) に絞り込み、`Ki`、`Kd`、`EC50`、および censoring された inequalities を除外します。そして 313 件の assay descriptions (`CHEMBL1978_ASSAYS`) と 198 件の publication records (`CHEMBL1978_DOCUMENTS`) とともに `CHEMBL1978_RAW_ACTIVITIES` に保存します。
3. **Standardize (`pIC50`):** valid canonical SMILES string と `pChEMBL` value（molar potency の `-log10`。ここでは `IC50` records のみを選択しているため `pIC50` と等価）をどちらも持つ nanomolar (`nM`) records を保持します。
4. **Remove redundancy (`2,751` compounds):** `molecule_chembl_id` ごとの重複測定値を、測定された `pIC50` が最も高いものを残して deduplicate します。そして `pIC50 >= 6.5`（約 `316 nM` 以下）を Active (`1`)、`6.5` 未満を Inactive (`0`) として compounds にラベルを付け、`1,061` active molecules と `1,690` inactive molecules を `CHEMBL1978_COMPOUNDS` に保存します。

> **Note:** 分子ごとに測定された `pIC50` の最高値を保持することは、この tutorial における modeling choice であり、heterogeneous cell-based and recombinant enzyme assays 全体で報告されたより強い activity を過度に代表させる可能性があります。これは universal assay-reconciliation rule ではありません。

4つの curation decisions を理解したので、Notebook 01 を Snowflake に upload して実行します。

#### Notebook を実行する

**Run this step:** Snowsight SQL worksheet で、notebook files を保持する stage を作成します。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
USE SCHEMA QSAR_DB.PUBLIC;
CREATE STAGE IF NOT EXISTS NB_PROJECT_STAGE;
```

**Run this step:** local terminal で project root (`bioinformatics/r-python-drug-discovery`) から、両方の notebooks を `@QSAR_DB.PUBLIC.NB_PROJECT_STAGE` に upload します（`PUT` は local files を読み取るため、Snowsight worksheet ではなく terminal から実行してください）。

```bash
snow sql -q "PUT file://notebooks/*.ipynb @QSAR_DB.PUBLIC.NB_PROJECT_STAGE AUTO_COMPRESS=FALSE OVERWRITE=TRUE"
```

**Run this step:** Snowsight SQL worksheet に戻り、`@NB_PROJECT_STAGE` から notebook project を作成し、`QSAR_NB_EAI` を attach した状態で `QSAR_ST_POOL` 上で `01_prepare_training_data.ipynb` を実行します。

```sql
CREATE OR REPLACE NOTEBOOK PROJECT QSAR_NOTEBOOKS FROM '@NB_PROJECT_STAGE';

EXECUTE NOTEBOOK PROJECT QSAR_NOTEBOOKS
    MAIN_FILE = '01_prepare_training_data.ipynb'
    COMPUTE_POOL = 'QSAR_ST_POOL'
    QUERY_WAREHOUSE = 'QSAR_WH'
    RUNTIME = 'V2-CPU-PY3.12'
    EXTERNAL_ACCESS_INTEGRATIONS = (QSAR_NB_EAI);
```

実行には約3分かかり、`chembl1978_cleaned.csv`、`dashboard_eda.csv`、`dashboard_ro5.csv` を `@QSAR_STAGE` に書き込みます。探索的な plots を cell ごとに確認する場合は、Snowsight Workspaces で Container Runtime (`V2-CPU-PY3.12`) を使用し、`QSAR_NB_EAI` を有効にして notebook を対話的に開くこともできます。

notebook run が完了したら、curated table counts と stage outputs を検証します。

#### 結果を確認する

**Check:** Snowsight で以下の query を実行し、Notebook 01 の curation pipeline が `3,960` raw `IC50` records、`2,751` deduplicated compounds、`1,061` active molecules、`313` assays、`198` publications を投入したことを確認します（ChEMBL 37 に基づく値です。より新しい ChEMBL release ではこれらの counts が変わる可能性があります）。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
SELECT
    (SELECT COUNT(*) FROM QSAR_DB.PUBLIC.CHEMBL1978_RAW_ACTIVITIES)      AS RAW_RECORDS,
    (SELECT COUNT(*) FROM QSAR_DB.PUBLIC.CHEMBL1978_COMPOUNDS)           AS COMPOUNDS,
    (SELECT SUM(ACTIVITY_CLASS) FROM QSAR_DB.PUBLIC.CHEMBL1978_COMPOUNDS) AS ACTIVE,
    (SELECT COUNT(*) FROM QSAR_DB.PUBLIC.CHEMBL1978_ASSAYS)              AS ASSAYS,
    (SELECT COUNT(*) FROM QSAR_DB.PUBLIC.CHEMBL1978_DOCUMENTS)           AS PUBLICATIONS;
```

**Expected output:** 以下の expected query output を確認します（操作は不要です）。

```text
RAW_RECORDS  COMPOUNDS  ACTIVE  ASSAYS  PUBLICATIONS
-----------  ---------  ------  ------  ------------
       3960       2751    1061     313           198
```

Notebook 01 はさらに、RDKit を使用して Lipinski Rule-of-Five physicochemical properties (`MW <= 500 Da`, `LogP <= 5`, `HBD <= 5`, `HBA <= 10`) を計算し、`dashboard_eda.csv` と `dashboard_ro5.csv` を `@QSAR_STAGE` に export します。これにより Streamlit Dashboard（Explore Results 内）は、ChEMBL を再クエリせずに activity と descriptor distributions を描画できます。

`2,751` 件の curated aromatase compounds と、Snowflake に staged された `chembl1978_cleaned.csv` が用意できたので、molecular structures を encode し、R で quantile random forest を学習する準備が整いました。

### R Model を学習する

random forest は raw SMILES text を直接扱うことはできません。このセクションでは、`docker/train_rcdk.R` が各 molecule を binary fingerprint に変換し、test-set leakage を避けるために feature selection の前に dataset を分割し、500-tree の `ranger` quantile random forest を fit する方法を確認します。

#### 学習データを取得する

**Run this step:** staged export を確認するために `@QSAR_DB.PUBLIC.QSAR_STAGE` から `chembl1978_cleaned.csv` を `/tmp/chembl1978_stage.csv` に download します。その一方で、training run が reference snapshot の正確な row order を使用できるように、`data/chembl1978_cleaned.csv` はそのまま維持します。

```bash
snow sql -q "GET @QSAR_DB.PUBLIC.QSAR_STAGE/chembl1978_cleaned.csv file:///tmp/"
head -n 2 data/chembl1978_cleaned.csv
```

R が利用する schema を確認するため、以下の **data/chembl1978_cleaned.csv** の最初の row を確認します（操作は不要です）。

```text
molecule_chembl_id,canonical_smiles,standard_value,pchembl_value,activity_class
CHEMBL4632445,CCC#CCOc1ccc2c(=O)c3ccc(Cn4ccnc4)cc3oc2c1,0.01,11.0,1
```

次に、`rcdk` が各 `canonical_smiles` string を model features に変換する方法を確認します。

#### Fingerprints を計算する

> **Note:** この subsection と次の subsection にある R snippets は、disk 上の `docker/train_rcdk.R` にすでに含まれています。training container を実行する前に、feature contract を理解するために確認してください。

CDK が各 SMILES string を parse し、bond depth 2 (`ECFP4`) までの circular atom neighborhoods を hash して、`1` と `0` で構成される 1,024-position vector にする方法を確認するため、以下の **docker/train_rcdk.R** の fingerprint calculation を確認します（操作は不要です）。

```r
fps <- lapply(mols, function(mol) {
  fp <- get.fingerprint(mol, type = "circular", circular.type = "ECFP4",
                        depth = 2, size = 1024)
  v  <- integer(1024)
  v[fp@bits] <- 1L
  v
})
```

circular substructures は hashing によって 1,024 個の固定位置に folded されるため、bit は1つ以上の local atom patterns の存在を示します（hash collisions が発生する可能性もあります）。test set から feature selection への data leakage を防ぐため、`docker/train_rcdk.R` はまず molecules を 80/20（`2,203` training rows と `548` test rows）に分割し、その後 training matrix のみに対して `caret::nearZeroVar()` を実行します。そして保持された bit names の順序付き list (`kept_bits_rcdk.csv`) を保存し、test matrix でもその正確な columns を選択します。

以下の **docker/train_rcdk.R** の split-first feature filter を確認します（操作は不要です）。

```r
train_idx <- as.vector(createDataPartition(df$pchembl_value, p = 0.8, list = FALSE))
train_x   <- fp_matrix[ train_idx, , drop = FALSE]
test_x    <- fp_matrix[-train_idx, , drop = FALSE]

nzv_idx <- nearZeroVar(train_x, saveMetrics = FALSE)
if (length(nzv_idx) > 0) train_x <- train_x[, -nzv_idx, drop = FALSE]
kept <- colnames(train_x)
test_x <- test_x[, kept, drop = FALSE]
stopifnot(identical(colnames(train_x), colnames(test_x)))
```

training matrix を有益な bits に絞り込んだら、script は quantile random forest を fit します。

#### Quantile Forest を学習する

500-tree regression forest が `quantreg = TRUE` と regression impurity (`variance`) feature importance を使ってどのように学習されるかを確認するため、以下の **docker/train_rcdk.R** の `ranger` call を確認します（操作は不要です）。

```r
model <- ranger(
  target ~ .,
  data       = train_df,
  num.trees  = 500,
  importance = "impurity",
  quantreg   = TRUE,
  seed       = 42
)
```

これは連続値の `pIC50` に対する regression model であり、別個の binary classifier ではない点に注意してください。`Active` (`pIC50 >= 6.5`) と `Inactive` (`< 6.5`) の labels は、予測された median `pIC50` を thresholding することで導出されます。`quantreg = TRUE` を設定すると、serving API は各 query molecule について forest 全体の 5th、50th（median）、95th percentiles を出力できます。

では、serving に使用するものと同じ Docker image 内で training script を実行し、Java、CDK、`rcdk`、`ranger` の versions が byte for byte で一致するようにします。

#### Docker で学習を実行する

**Run this step:** project root から local R Plumber image を build し、`data/`、`output/`、`docker/` を mount した container 内で `docker/train_rcdk.R` を実行します。

```bash
docker build --platform linux/amd64 -f docker/Dockerfile.plumber -t r-qsar-plumber:local docker
mkdir -p output
docker run --rm --platform linux/amd64 \
  -v "$PWD/data:/data" -v "$PWD/output:/output" -v "$PWD/docker:/work" \
  r-qsar-plumber:local Rscript /work/train_rcdk.R
```

**Check:** container が終了したら `output/training_metrics.json` を確認します。比較のため、R Plumber service に同梱されている `docker/training_metrics.json` には、`178`-bit model を生成した run が記録されています。

```json
{
  "oob_r2": 0.649,
  "test_r2": 0.6855,
  "test_rmse": 0.7708,
  "n_compounds": 2751,
  "n_active": 1061,
  "n_train": 2203,
  "n_test": 548,
  "n_bits": 178,
  "n_trees": 500,
  "fingerprint": "CDK ECFP4 (rcdk 3.8.2)",
  "model": "ranger quantile RF"
}
```

実行すると、同じ fields が異なる values で書き込まれます。80/20 split は row position によって行われ、split-first `nearZeroVar()` filter は training molecules のみから bits を選択するため、Review Model Limitations で説明しているように、kept-bit count と metrics は異なることが想定されます。

> **Note:** `qsar_aromatase_model.rds` と `kept_bits.csv` は、必ず matched pair として deploy し、ある run の model file と別の run の bit list を混在させないでください。repository に pre-bundled されている `docker/` artifacts（`178` bits、`test_r2: 0.6855`、`test_rmse: 0.7708`）はすでに配置済みであり、Serve Model + Score Compounds、Explore Results、Research Q&A + Candidate Triage、および Evaluate the Agent の 15-question agent evaluation で使用される exact expected predictions（letrozole の `7.89`）と一致します。この walkthrough では pre-bundled `docker/` files を保持してください。後で新たに学習した `output/` artifacts を `docker/` に昇格させたい場合は、5つの files をまとめて copy してください（`cp output/qsar_aromatase_model_rcdk.rds docker/qsar_aromatase_model.rds && cp output/kept_bits_rcdk.csv docker/kept_bits.csv && cp output/top_features_rcdk.csv output/training_metrics.json output/train_fingerprints.csv docker/`）。

> **Note:** setup script は binary file である `docker/qsar_aromatase_model.rds` を base64 block として埋め込みます。同梱 binary を信頼するのではなく再生成するには、上記の training container を `data/chembl1978_cleaned.csv`（この guide の `assets/data/` folder で公開されているものと同じ snapshot）に対して実行し、上記の `cp` command で5つの `output/` files を `docker/` に昇格させます。再学習した model は同梱の `178`-bit artifacts と bit for bit では一致せず、predictions も異なります。そのため、この guide と `agent/eval_questions.sql` 内のすべての expected values は同梱 model のみに適用されます。これらの expectations を再生成する準備ができるまでは、同梱 artifacts を保持してください。

quantile random forest を学習し、それが順序付き bit list とどのようにペアになるかを確認したので、次に R model を package し、Snowpark Container Services 上で API として serve できます。
## モデルのサービング + 化合物のスコアリング

学習済みのモデル成果物が `docker/` にそろった状態で、このステージでは R モデルを Snowpark Container Services 上の R Plumber サービスとしてパッケージ化し、MCP 経由で外部 AI アシスタントを接続し、共有 SQL 関数を通じて `2,751` 件のキュレーション済み化合物すべてをバッチスコアリングします。

### R Plumber によるサービング

保存した R モデルを、誰も R や Java をローカルにインストールすることなく、同僚・SQL クエリ・アプリ・AI アシスタントから呼び出せるようにするため、`docker/plumber_api.R` がモデルを Snowpark Container Services 上の HTTP サービスとしてラップします。

#### API の確認

`docker/plumber_api.R` は、コンテナ起動時に `qsar_aromatase_model.rds`、`kept_bits.csv`、`training_metrics.json`、`train_fingerprints.csv` を一度だけ読み込み、`rcdk` の Java Virtual Machine (JVM) をウォームアップします。主なエンドポイントは次のとおりです。

| Endpoint | 用途 |
|---|---|
| `GET /health` | ステータス、ツリー数、特徴量数を返すコンテナの readiness probe |
| `POST /predict` | Streamlit アプリとスモークテストで使用する直接バッチ予測エンドポイント |
| `POST /sf/predict`, `/sf/fingerprint`, `/sf/similar`, `/sf/explain` | SQL から R を呼び出すための Snowflake サービス関数用ルート |
| `POST /mcp` | 6 つの R ツールを公開する JSON-RPC 2.0 ベースのスタンドアロン MCP サーバー |

SMILES 文字列を受け取ると、サービスは次の 4 段階の推論コントラクトを実行します。

1. **Parse（解析）:** CDK が SMILES 文字列を分子グラフに解析し、構文が無効な場合は明示的なエラーを返します。
2. **Encode（エンコード）:** `get.fingerprint()` が 1,024 ビットの ECFP4 ベクトルを計算し、`fp_df[, kept_bits, drop = FALSE]` がフォレストの期待する列を正確な順序で選択します。
3. **Predict（予測）:** `predict(model, data = fp_df, type = "quantiles", quantiles = c(0.05, 0.5, 0.95))` が 500 本のツリー全体にわたる 5 パーセンタイル、中央値（`pIC50`）、95 パーセンタイルを返します。
4. **Label（ラベル付け）:** 予測中央値が `pIC50 >= 6.5` の場合は `Active`、`< 6.5` の場合は `Inactive` とラベル付けされます。

以下の **docker/plumber_api.R** から、特徴量の整合性（feature parity）と分位点予測の行を確認してください（操作は不要です）。

```r
fp_obj <- get.fingerprint(mol, type = "circular",
  circular.type = "ECFP4", depth = 2, size = 1024)
fp_vec <- integer(1024)
fp_vec[fp_obj@bits] <- 1L
fp_df  <- as.data.frame(t(fp_vec))
colnames(fp_df) <- paste0("bit_", seq_len(1024))
fp_df  <- fp_df[, kept_bits, drop = FALSE]
pred   <- predict(model, data = fp_df, type = "quantiles",
                  quantiles = c(0.05, 0.5, 0.95))
```

次に、コンテナイメージをビルドし、Snowflake のイメージリポジトリにプッシュします。

#### ビルドとプッシュ

**このステップを実行します:** Docker を Snowflake のイメージレジストリに認証し、`linux/amd64` 向けに `Dockerfile.plumber` をビルドして、イメージを `<repository_url>/r-qsar-plumber:v1` にプッシュします（`<repository_url>` は `SHOW IMAGE REPOSITORIES` で取得した URL に置き換えてください）。

```bash
cd docker
snow spcs image-registry login
docker build --platform linux/amd64 -f Dockerfile.plumber \
  -t <repository_url>/r-qsar-plumber:v1 .
docker push <repository_url>/r-qsar-plumber:v1
cd ..
```

イメージが `QSAR_REPO` にプッシュされたら、Snowpark Container Services のサービスを起動できます。

#### サービスの作成

**このステップを実行します:** Snowsight の SQL ワークシートで、インライン仕様（`docker/plumber_spec.yaml` と同一）から `QSAR_CPU_POOL` 上に `QSAR_PLUMBER_SVC` を作成します。

```sql
USE ROLE QSAR_ROLE;
USE SCHEMA QSAR_DB.PUBLIC;

CREATE SERVICE QSAR_PLUMBER_SVC
    IN COMPUTE POOL QSAR_CPU_POOL
    FROM SPECIFICATION $$
spec:
  containers:
    - name: qsar-r-plumber
      image: /qsar_db/public/qsar_repo/r-qsar-plumber:v1
      env:
        PORT: "5000"
      readinessProbe:
        port: 5000
        path: /health
      resources:
        requests:
          memory: 0.5Gi
          cpu: 0.5
        limits:
          memory: 13Gi
          cpu: 3
  endpoints:
    - name: api
      port: 5000
      public: true
    $$
    MIN_INSTANCES = 1
    MAX_INSTANCES = 1;
```

> **Note:** 4 MB の `.rds` モデルと `kept_bits.csv` をイメージに焼き込むのが最もシンプルな構成です。後で再学習し、Docker イメージを再ビルドせずにモデルのバージョンを差し替えたい場合、Snowpark Container Services ではサービス仕様でバージョン管理された内部ステージフォルダ（`@QSAR_DB.PUBLIC.QSAR_STAGE/v2/` など）を `/model` にマウントすることもできます。この場合、コンテナ起動時にイメージに焼き込まれた `/model` ディレクトリはマスクされます。

**確認:** コンテナのステータスが `READY` になるまで待ち、パブリックな `ingress_url` を取得します。

```sql
USE ROLE QSAR_ROLE;
SHOW SERVICE CONTAINERS IN SERVICE QSAR_DB.PUBLIC.QSAR_PLUMBER_SVC;
SHOW ENDPOINTS IN SERVICE QSAR_DB.PUBLIC.QSAR_PLUMBER_SVC;
```

**確認:** コンテナの起動ログを確認し、`ranger` モデル、特徴量リスト（同梱の成果物では `178` 個。再学習した成果物をコピーした場合は異なる数）、`rcdk` JVM が正常に読み込まれたことを確認します。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
SELECT SYSTEM$GET_SERVICE_LOGS('QSAR_DB.PUBLIC.QSAR_PLUMBER_SVC', 0, 'qsar-r-plumber', 20);
```

**期待される出力:** 以下の期待されるログ出力を確認してください（操作は不要です）。

```text
Loading model artifacts...
  ranger model: 500 trees, 178 features
  training fingerprints: 2751 compounds
Warming up rcdk JVM...
  rcdk JVM ready
Plumber API ready — listening on port 5000
```

サービスが稼働し、パブリックな ingress URL が利用可能になったら、スモークテストスクリプトで外部からの HTTPS アクセスを検証します。

#### エンドポイントの呼び出し

Snowpark Container Services のパブリックエンドポイントには Snowflake 認証が必要です。プログラムから利用するクライアントでは、Snowsight のユーザープロファイルで `QSAR_ROLE` にスコープを限定した PAT を生成し、以下に示す `Snowflake Token` 形式どおりに `Authorization` ヘッダーで渡します（`Bearer <your-PAT>` を送信すると、代わりにブラウザのログインページへリダイレクトされます）。

```text
Authorization: Snowflake Token="<your-PAT>"
```

`/predict` は、`{"data": [[row_index, smiles]]}` 形式の行からなる JSON ペイロードを想定しています。`{"smiles": "..."}` のようなインデックスなしのボディを送信すると、HTTP 200 で `{"data": []}` が返されます。

**このステップを実行します:** ターミナルで `ingress_url` と PAT をエクスポートし、`scripts/test_endpoint.py` を実行します。

```bash
export QSAR_ENDPOINT="<ingress_url from SHOW ENDPOINTS>"
export SNOWFLAKE_PAT="<your-PAT>"
python scripts/test_endpoint.py
```

**確認:** 以下の期待されるターミナル出力を確認してください。同梱の `docker/` モデルをサービングしている場合、5 つのテスト行は次の結果を返します。

```text
health: 200 {"status":"ok","trees":500,"features":178}

compound      pIC50  class        q05   q95
letrozole      7.89  Active      5.79  9.22
anastrozole    8.64  Active      7.03 10.00
exemestane     7.00  Active      5.42  7.82
ethanol        5.11  Inactive    4.22  6.92
invalid           -  Invalid SMILES: not_a_smiles     -     -
```

Letrozole（`N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1`）は `7.89`（`Active`、分位点 `5.79`〜`9.22`。おおよその `IC50` は `12.9 nM` に相当し、`CHEMBL1978_COMPOUNDS` における選択済みの実測 `pIC50` は `9.15`）を返し、exemestane は `7.00` を返します（代わりに Notebook 01 の行順序で学習したモデルを採用した場合、letrozole は `8.26`、exemestane は `6.21` を返します）。いずれの場合も、4 つの有効な分子はすべて数値の予測値を返し、`not_a_smiles` は CDK による明示的な検証エラーを返します。

`QSAR_PLUMBER_SVC` が稼働したので、同じ ingress URL と PAT を使って外部 MCP クライアントを `/mcp` に接続し、その後、共有 SQL 関数を作成してコホートをバッチスコアリングできます。

### MCP を AI アシスタントに接続する

`QSAR_PLUMBER_SVC` は `/predict` と `/sf/*` に加えて、JSON-RPC 2.0 ベースのスタンドアロン MCP サーバーを `/mcp` で公開しています。これにより、AI アシスタント（Cortex Code や Claude Desktop など）が自然言語のプロンプトから R モデルのツールを直接呼び出せます。

#### MCP ツールの確認

`/mcp` ルートは、稼働中の R コンテナをバックエンドとする 6 つのツールを公開します。

| Tool | 用途 | プロンプト例 |
|---|---|---|
| `predict_pic50` | SMILES 文字列に対して `pIC50`、活性クラス（`>= 6.5`）、未較正の 5〜95 分位点、`nM` 単位のおおよその `IC50` を予測します | "Predict the aromatase pIC50 for letrozole: `N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1`" |
| `validate_smiles` | CDK パーサーで SMILES 文字列を検証し、重原子数を返します | "Is `c1ccccc1` a valid SMILES?" |
| `get_dataset_stats` | 化合物の総数（`2,751`）、活性/非活性の件数、分割サイズを要約します | "How many compounds are in the training data, and how many are active?" |
| `get_model_info` | 推定器のメタデータ（`500` 本のツリー、保持ビット、ホールドアウトの `test_r2` と `test_rmse`）を返します | "What model is this and how well does it do on the test set?" |
| `get_feature_importance` | 回帰の不純度重要度でランク付けした上位 `N` 個の ECFP4 フィンガープリントビットを返します | "Which fingerprint bits matter most?" |
| `get_ro5_stats` | 活性クラスごとの Lipinski Rule-of-Five 適合状況と物性値の中央値を報告します | "How do Active and Inactive compounds compare on Lipinski's Rule of Five?" |

MCP は R サービスから構造化されたツールデータを直接返すため、AI クライアントは記述子を推測したり活性値をでっち上げたりすることなく、モデルとデータセットの正確な値を報告します。次に、クライアント設定に `/mcp` エンドポイントを登録します。

#### クライアントを R モデルに登録する

`~/.snowflake/cortex/mcp.json`（または使用する MCP クライアントの設定ファイル）に `qsar-aromatase` サーバーのエントリを追加します。`<your-ingress-url>` は `SHOW ENDPOINTS IN SERVICE QSAR_DB.PUBLIC.QSAR_PLUMBER_SVC` で取得したホストに、`<your-PAT>` は `QSAR_ROLE` に限定した PAT に置き換えてください。

```json
{
  "mcpServers": {
    "qsar-aromatase": {
      "transport": "http",
      "url": "https://<your-ingress-url>/mcp",
      "headers": {
        "Authorization": "Snowflake Token=\"<your-PAT>\""
      }
    }
  }
}
```

サーバー設定を保存したら、MCP クライアントを再接続し、チャットから R ツールを直接呼び出せます。

#### MCP ツールの実行

サーバーを再接続し（Cortex Code では `cortex mcp reconnect qsar-aromatase` を実行し、6 つのツールが読み込まれることを確認します）、AI アシスタントに次のプロンプトを送信します。

```text
Predict the aromatase activity of letrozole, SMILES N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1
```

**期待される出力:** 以下の期待される `predict_pic50` ツールの出力を確認してください（同梱モデルの場合。Notebook 01 の行順序で学習したモデルでは `8.26` が返されます）。

```text
SMILES: N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1
pIC50:  7.89  (Active)
90% CI: [5.79, 9.22]
IC50 ~  12.9 nM
```

追加のクライアント例と、オプションの Snowflake Native App パッケージングパターン（`native_app/`）については、セットアップスクリプトが作成したプロジェクトファイル内の `docs/mcp-walkthrough.md` を参照してください。次に、共有 SQL 関数を通じて `QSAR_PLUMBER_SVC` を公開し、`2,751` 件のキュレーション済み化合物をバッチスコアリングします。

### 化合物のスコアリング

`/mcp` が対話型の AI クライアントにサービスを提供する一方で、Snowflake の SQL サービス関数を使うと、ノートブック、SQL クエリ、Cortex Agents が Snowflake 内で同じ R コンテナを呼び出し、`CHEMBL1978_COMPOUNDS` コホート全体をバッチスコアリングできます。

#### SQL 関数の作成

以下の **sql/functions.sql** にある `PREDICT_PIC50` の宣言を確認し（操作は不要です）、Snowflake のサービス関数が SQL 呼び出しを `QSAR_PLUMBER_SVC` の `/sf/predict` にどのようにバインドするかを確認してください。

```sql
CREATE OR REPLACE FUNCTION PREDICT_PIC50(smiles VARCHAR)
  RETURNS VARIANT STRICT SERVICE = QSAR_PLUMBER_SVC
  ENDPOINT = api MAX_BATCH_ROWS = 50 AS '/sf/predict';
```

**このステップを実行します:** Snowsight の SQL ワークシートで `sql/functions.sql` を開き、`QSAR_ROLE` でスクリプト全体を実行します。これにより、R をバックエンドとする 4 つのサービス関数（`PREDICT_PIC50`、`ECFP4`、`SIMILAR_COMPOUNDS`、`EXPLAIN_PREDICTION`）と、RDKit の Python ユーザー定義関数（`RO5`。Snowflake の PyPI アーティファクトリポジトリ経由で `rdkit==2025.09.3` に固定）が作成されます。

**確認:** Snowsight で以下のクエリを実行し、`PREDICT_PIC50` と `EXPLAIN_PREDICTION` が R コンテナサービスから letrozole の予測 `pIC50`、分位点区間、上位 ECFP4 ビットの説明を返すことを確認します。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
SELECT
    PREDICT_PIC50('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1'):pIC50::FLOAT             AS PIC50,
    PREDICT_PIC50('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1'):activity::STRING          AS CLASS,
    PREDICT_PIC50('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1'):q05::FLOAT                AS Q05,
    PREDICT_PIC50('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1'):q95::FLOAT                AS Q95,
    EXPLAIN_PREDICTION('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1', 3):top_features[0]:bit::STRING      AS TOP_FEATURE,
    EXPLAIN_PREDICTION('N#Cc1ccc(cc1)C(n1cncn1)c1ccc(C#N)cc1', 3):top_features[0]:fragment::STRING AS FRAGMENT;
```

**期待される出力:** 同梱モデルをサービングしている場合の、以下の期待されるクエリ出力を確認してください（操作は不要です）。

```text
PIC50  CLASS   Q05   Q95   TOP_FEATURE  FRAGMENT
-----  ------  ----  ----  -----------  --------
 7.89  Active  5.79  9.22  bit_319      [N]C=[N]
```

共有 SQL 関数の検証が完了したら、Notebook 02 を実行して `2,751` 個の分子すべてをバッチスコアリングします。

#### スコアリングノートブックの実行

**このステップを実行します:** Snowsight で `02_score_compounds.ipynb` を実行し、SQL 関数を使って `CHEMBL1978_COMPOUNDS` の `2,751` 件の化合物すべてをスコアリングし、`CHEMBL1978_PREDICTIONS`、`CHEMBL1978_FINGERPRINTS`、`CHEMBL1978_DESCRIPTORS` にデータを投入して、`dashboard_predictions.csv` を `@QSAR_STAGE` に書き出します。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
EXECUTE NOTEBOOK PROJECT QSAR_DB.PUBLIC.QSAR_NOTEBOOKS
    MAIN_FILE = '02_score_compounds.ipynb'
    COMPUTE_POOL = 'QSAR_ST_POOL'
    QUERY_WAREHOUSE = 'QSAR_WH'
    RUNTIME = 'V2-CPU-PY3.12'
    EXTERNAL_ACCESS_INTEGRATIONS = (QSAR_NB_EAI);
```

**確認:** Snowsight で以下の検証クエリを実行し、`2,751` 件の化合物すべてが null 予測ゼロでスコアリングされ、Lipinski Rule-of-Five の合格が `2,652` 件であることを確認します。

```sql
SELECT
    COUNT(*) AS SCORED,
    COUNT_IF(PRED_PIC50 IS NULL) AS FAILED,
    ROUND(SQRT(AVG(SQUARE(ERROR))), 3) AS RMSE_ALL,
    (SELECT COUNT(*) FROM QSAR_DB.PUBLIC.CHEMBL1978_FINGERPRINTS) AS FINGERPRINTS,
    (SELECT COUNT_IF(RO5_PASS) FROM QSAR_DB.PUBLIC.CHEMBL1978_DESCRIPTORS) AS RO5_PASS
FROM QSAR_DB.PUBLIC.CHEMBL1978_PREDICTIONS;
```

**期待される出力:** 以下の期待されるクエリ出力を確認してください（操作は不要です。`RMSE_ALL` は `2,751` 個の分子すべてについて学習行とテスト行を合算した値であり、ホールドアウトのテスト指標ではありません）。

```text
SCORED  FAILED  RMSE_ALL  FINGERPRINTS  RO5_PASS
------  ------  --------  ------------  --------
  2751       0     0.469          2751      2652
```

`CHEMBL1978_PREDICTIONS`、`CHEMBL1978_FINGERPRINTS`、`CHEMBL1978_DESCRIPTORS` にデータが投入されたので、残りのダッシュボード用ファイルをステージに配置し、`QSAR_AROMATASE_APP` をデプロイして、ベンチサイエンティストが結果を対話的に探索できるようにします。

## 結果を確認する

Streamlit アプリ（`QSAR_AROMATASE_APP`）は、ラボの同僚向けにブラウザインターフェースを提供します。まずキュレーション済みかつスコアリング済みの ChEMBL コホートを確認し、その後、R スクリプトをローカルで実行することなく、単一またはバッチの SMILES 文字列をオンデマンドで送信できます。

### ダッシュボード用ファイルをステージに配置する

Notebook 01 と 02 では、すでに `dashboard_eda.csv`、`dashboard_ro5.csv`、`dashboard_predictions.csv` を `@QSAR_STAGE` にエクスポートしています。残りのモデル成果物をアップロードして、Dashboard ページと About ページでスコアリング済みの予測結果とあわせて特徴量重要度とホールドアウトの学習メトリクスを表示できるようにします。

**このステップを実行します:** ローカルのターミナルから、`top_features.csv` と `training_metrics.json` を `@QSAR_DB.PUBLIC.QSAR_STAGE` にアップロードします。

```bash
cp docker/top_features_rcdk.csv /tmp/top_features.csv
snow sql -q "PUT file:///tmp/top_features.csv @QSAR_DB.PUBLIC.QSAR_STAGE AUTO_COMPRESS=FALSE OVERWRITE=TRUE"
snow sql -q "PUT file://docker/training_metrics.json @QSAR_DB.PUBLIC.QSAR_STAGE AUTO_COMPRESS=FALSE OVERWRITE=TRUE"
```

> **Note:** ステージは静的なファイル受け渡しの場であり、自動更新パイプラインではない点に注意してください。新しい R モデルを再学習して昇格させた場合は、必ず Notebook 02 を再実行し、`top_features.csv` と `training_metrics.json` を再アップロードして、ダッシュボードのサマリーを稼働中のモデルと一致させてください。両方のノートブックをスキップして同梱モデルを提供した場合は、`README.md` に記載のとおり、`scripts/generate_dashboard_data.py` を使ってローカル PC からステージ用 CSV を生成できます。

`@QSAR_STAGE` にデータが揃ったら、Streamlit アプリケーションがステージのサマリーと R のリアルタイム予測をどのように結び付けているかを確認します。

### アプリを確認する

> **Note:** `streamlit/` 内の Streamlit アプリケーションファイルは、セットアップスクリプトが作成したプロジェクトファイルにすでに含まれています。デプロイする前に、アプリが事前準備されたステージのサマリーと R のリアルタイム予測をどのように分離しているかを確認してください。

`streamlit/` ディレクトリには、コンテナランタイム上の Streamlit in Snowflake で動作するよう設計されたマルチページアプリが含まれています。

- **Dashboard**（`streamlit/pages/dashboard.py`）は、事前準備されたステージのサマリー（`dashboard_eda.csv`、`dashboard_ro5.csv`、`dashboard_predictions.csv`、`top_features.csv`、`training_metrics.json`）を読み込み、クラスバランス、Lipinski Rule-of-Five（リピンスキーの5の法則）への適合状況、モデル評価メトリクスを表示します。
- **Single Prediction**（`streamlit/pages/single_prediction.py`）は、SMILES 文字列（または 5 つのプリセット分子: letrozole、anastrozole、exemestane、aspirin、caffeine のいずれか）を R サービスの `/predict` エンドポイントに送信し、RDKit で 2D 構造を描画して、予測された `pIC50` とモデルの分位点を表示し、その呼び出しを `QSAR_PREDICTIONS_LOG` に記録します。
- **Batch Prediction**（`streamlit/pages/batch_prediction.py`）は、複数の SMILES 文字列をスコアリングし、テーブルで並べて比較できるほか、CSV としてダウンロードできます。
- **About**（`streamlit/pages/about.py`）は、生物学的ターゲット（`CYP19A1` / `CHEMBL1978`）、データセットのキュレーション、ECFP4 特徴量、`ranger` 推定器、Snowpark Container Services へのデプロイについて記載しており、研究者がスコアを信頼する前にモデルの来歴を確認できます。
- **Ask an Agent**（`streamlit/pages/ask_agent.py`）は、`QSAR_DB.PUBLIC.AROMATASE_AGENT`（次のセクションで作成）に接続し、アプリ内で対話形式の Q&A と候補化合物のトリアージを行います。

以下の **streamlit/_shared.py** にあるリクエスト呼び出しを確認してください（操作は不要です）。Python がモデルを Python で再実装することなく、Snowpark Container Services の内部 DNS を介して SMILES 文字列を R サービスに転送し、レスポンスを展開する方法がわかります。

```python
resp = requests.post(
    get_predict_url(),
    headers=headers,
    json={"data": [[0, smiles]]},
    timeout=60,
)
resp.raise_for_status()
rows = resp.json().get("data", [])
if not rows:
    st.error("Service returned no results.")
    return None
_, pic50, activity, ci_lo, ci_hi = rows[0]
```

Snowflake 上で実行する場合、`streamlit/_shared.py` は `SHOW SERVICES` を使ってサービスの内部 DNS 名を自動的に検出するため、URL をハードコードする必要はありません。次に、Streamlit アプリケーションをデプロイします。

### アプリをデプロイする

以下の **streamlit/snowflake.yml** にあるランタイム設定を確認してください（操作は不要です）。アプリがコンテナランタイム、`QSAR_ST_POOL`、`QSAR_APP_EAI` をどのように指定しているかがわかります。

```yaml
    runtime_name: SYSTEM$ST_CONTAINER_RUNTIME_PY3_11
    compute_pool: QSAR_ST_POOL
    external_access_integrations:
      - QSAR_APP_EAI
```

**このステップを実行します:** ターミナルで `streamlit/` ディレクトリに移動し、Snowflake CLI を使ってアプリを Snowflake にデプロイします。

```bash
cd streamlit
snow streamlit deploy --replace
cd ..
```

**確認:** `snow streamlit deploy` が出力した URL を開き（初回読み込み時はコンテナの依存関係をインストールするため 1〜2 分かかります）、各ページを確認します。

1. **Dashboard:** 測定された活性の分布とクラスバランス（`2,751` 化合物、活性 `1,061` 対 非活性 `1,690`）、Lipinski Rule-of-Five の記述子への適合状況（`MW <= 500 Da`、`LogP <= 5`、`HBD <= 5`、`HBA <= 10`）、ランダムフォレストの評価メトリクス、残差分布、回帰の不純度重要度でランク付けされた上位の ECFP4 フィンガープリントビットを確認します。

![Dataset Overview section on the Dashboard showing 2,751 compounds, 1,061 active, pIC50 distribution, and activity class breakdown](assets/dataset-overview-local-preview.png)

![Lipinski Rule of Five section on the Dashboard showing median physicochemical descriptors and compliance by activity class](assets/rule-of-five-local-preview.png)

![Model Performance and Feature Importance sections on the Dashboard showing R2, RMSE, predicted-versus-actual scatter, residual distribution, and top ECFP4 bits](assets/model-performance-local-preview.png)

2. **Single Prediction:** **letrozole** や **aspirin** などのサンプル分子を選択し（または SMILES 文字列を貼り付け）、**Predict pIC50**（pIC50 を予測）をクリックします。下の 1 枚目の画像は、letrozole（`CHEMBL1444`）が `7.89`（`Active`、未較正の分位点 `5.79`〜`9.22`）とスコアリングされた例で、続く画像は aspirin が `5.21`（`Inactive`、未較正の分位点 `4.26`〜`6.92`）とスコアリングされた例です。

![Local preview of a bundled-model letrozole pIC50 prediction, molecular structure and uncalibrated quantiles](assets/single-prediction-local-preview.png)

![Single Prediction view showing aspirin at predicted pIC50 5.21 with its 2D structure and uncalibrated quantiles](assets/app-single.png)

3. **Batch Prediction:** 複数の SMILES 文字列を一度に送信し、予測された `pIC50`、活性ラベル、分位点の範囲を 1 つのテーブルで比較します。以下は、5 化合物のバッチ実行と、aspirin（`5.21`）と caffeine（`5.96`）を比較した 2 化合物の実行例です。

![Local preview of five batch predictions from bundled-model examples](assets/batch-prediction-local-preview.png)

![Batch Prediction view comparing aspirin and caffeine](assets/app-batch.png)

4. **About:** About ページで、ターゲットの生物学的情報（`CYP19A1` / `CHEMBL1978`）、データセットの概要、1,024 ビットの ECFP4 フィンガープリントエンコーディング、`ranger` 分位点フォレストのパラメータ、Snowpark Container Services のアーキテクチャを確認します。

![About page showing target, dataset, fingerprint, and model details](assets/app-about.png)

> **Note:** Single Prediction では、オプションの PubChem による化合物名検索およびフォールバック画像検索は、デフォルトでオフ（未チェック）になっています。これらを有効にすると、SMILES から導出した InChIKey（場合によっては SMILES 文字列そのもの）が Snowflake の外部に送信されるためです。独自（プロプライエタリ）の構造を評価する場合は、このオプションをオフのままにしてください。

Streamlit アプリが稼働したら、対話形式の研究 Q&A と複数化合物のトリアージを担う Cortex Agent をデプロイできます。

## 研究 Q&A と候補化合物のトリアージ

> **Note:** このセクションは、Notebook 01（`CHEMBL1978_RAW_ACTIVITIES`、`CHEMBL1978_COMPOUNDS`、`CHEMBL1978_ASSAYS`、`CHEMBL1978_DOCUMENTS`）と Notebook 02（`CHEMBL1978_PREDICTIONS`、`CHEMBL1978_FINGERPRINTS`、`CHEMBL1978_DESCRIPTORS`）の**両方**で作成された Snowflake テーブル、および `sql/functions.sql` を前提としています。ローカル PC だけでダッシュボード用 CSV を生成しても、これらのテーブルは作成されません。

モデルのスコアから「コホート内で活性と測定された化合物はいくつあるか？」「letrozole（`CHEMBL1444`）の測定にはどのようなアッセイ条件が使われたか？」「letrozole、caffeine、aspirin をレビュー用にランク付けして」といった追加の疑問が生じた場合、プラットフォーム内の Cortex Agent（`AROMATASE_AGENT`）が、予測値と測定値を混同することなく、各質問を適切なエビデンスソースへルーティングします。

### エージェントのツールを作成する

`sql/agent.sql` は、R ベースの SQL 関数を補完する 3 つのガバナンスが効いた機能を構築します。

1. **測定コホートの分析（`AROMATASE_SV`）:** [Apache Ossie](https://github.com/apache/ossie)（`version: 0.1.1`、`agent/aromatase_sv_ossie.yaml` に格納）と Snowflake 組み込みの `SYSTEM$CREATE_SEMANTIC_VIEW_FROM_OSSIE_YAML` ローダーを使い、`CHEMBL1978_COMPOUNDS`、`CHEMBL1978_PREDICTIONS`、`CHEMBL1978_DESCRIPTORS`、`CHEMBL1978_ASSAYS`、`CHEMBL1978_DOCUMENTS`、`CHEMBL1978_FINGERPRINTS`、`QSAR_PREDICTIONS_LOG` を対象とした Snowflake Semantic View を作成します。`AROMATASE_SV` をオープンな Apache Ossie 仕様として定義することで、Cortex Analyst は測定された活性／非活性の件数や活性強度の統計を、モデル呼び出しから推定するのではなく、決定論的な SQL で回答できます。
2. **アッセイと文献のコンテキスト（`ASSAY_SEARCH`）:** アッセイの説明と、リンクされた論文のアブストラクトをインデックス化する Cortex Search サービスを作成します。これにより、エージェントは実験条件を取得し、特定の `ASSAY_CHEMBL_ID` と `DOCUMENT_CHEMBL_ID` を引用できます（たとえば、letrozole `CHEMBL1444` が細胞ベースのアッセイ `CHEMBL988317` と、蛍光測定による酵素アッセイ `CHEMBL1828368` および `CHEMBL1958525` に登場することを示せます）。
3. **候補化合物のトリアージ（`TRIAGE_COMPOUNDS`）:** 改行区切りで最大 20 個の SMILES 文字列を受け付けるストアドプロシージャを作成します。各分子の予測 `pIC50`、最も近い測定済み化合物との Tanimoto 類似度（`SIMILAR_COMPOUNDS`）、Lipinski Rule-of-Five への適合状況（`RO5`）を組み合わせ、行ごとに明示的な根拠を付けたランク付きレビューテーブルを返します（類似度が低いものは不確かな外挿としてフラグを立てます）。

以下の **sql/agent.sql** から抜粋した、Apache Ossie によるセマンティックビューの作成と検証クエリを確認してください（操作は不要です）。`SYSTEM$CREATE_SEMANTIC_VIEW_FROM_OSSIE_YAML` が `AROMATASE_SV` をどのように登録するか、また測定コホートの件数が `PREDICT_PIC50` とは別にどのようにクエリされるかがわかります。

```sql
CALL SYSTEM$CREATE_SEMANTIC_VIEW_FROM_OSSIE_YAML('QSAR_DB.PUBLIC', $$
version: 0.1.1
semantic_model:
  - name: AROMATASE_SV
...
$$);

SELECT * FROM SEMANTIC_VIEW(QSAR_DB.PUBLIC.AROMATASE_SV
  METRICS compound_count, active_count);
```

**このステップを実行します:** Snowsight の SQL ワークシートで `sql/agent.sql` を開き、`QSAR_ROLE` で実行して `AROMATASE_SV`、`ASSAY_SEARCH`、`TRIAGE_COMPOUNDS` を作成します。

セマンティックビュー、検索インデックス、トリアージ用プロシージャの準備ができたら、Cortex Agent をデプロイします。

### エージェントをデプロイする

**このステップを実行します:** ターミナルでプロジェクトのルートから `scripts/deploy_agent.py` を実行し、`agent/aromatase_agent.yaml` から `QSAR_DB.PUBLIC.AROMATASE_AGENT` を作成して Snowflake CoWork に登録します（`~/.snowflake/config.toml` にある接続名を `--connection <your_connection>` で指定するか、`--connection` を省略して `default_connection_name` を使用します）。

```bash
python scripts/deploy_agent.py --connection <your_connection>
```

**確認:** ブラウザで Streamlit アプリのタブを再読み込みしてサイドバーに **Ask an Agent** ページが表示されることを確認し、「How many measured aromatase compounds are active and inactive?（測定されたアロマターゼ化合物のうち、活性と非活性はそれぞれいくつですか？）」と質問します。Cortex Analyst が `AROMATASE_SV` をクエリし、合計 `2,751` 化合物のうち、測定上の活性が `1,061`、非活性が `1,690` であると回答します。

以下のスクリーンショットは、**Ask an Agent** ページが測定された活性・非活性化合物の件数に関する質問に回答している様子です。

![Ask an Agent page showing AROMATASE_AGENT answering the measured active and inactive compound count question](assets/agent-answer-local-preview.png)

エージェントに letrozole（`7.89 Active`、`CHEMBL1444` との類似度 `1.00`、Rule of Five に適合）、caffeine（`5.96 Inactive`、類似度 `0.24`、低類似度としてフラグ）、aspirin（`5.21 Inactive`、類似度 `0.35`、低類似度としてフラグ）のランク付けを依頼して、候補化合物のトリアージをテストすることもできます。次に、15 ケースの評価スイートを実行して、エージェントのルーティングと回答の品質を測定します。

### エージェントを評価する

`AROMATASE_AGENT` を体系的に評価するため、リポジトリには `agent/eval_questions.sql` に 15 個のベンチマーク質問、`agent/eval_config.yaml` に評価設定が用意されています（`agent/eval_questions.sql` の想定予測値は同梱モデルに合わせてあるため、Notebook 01 の行順序で学習した場合は値を調整してください）。

**このステップを実行します:** Snowsight で `ACCOUNTADMIN` として、`EXECUTE_AI_EVALUATION` に必要な Cortex Agent のデータベースロールと `EXECUTE TASK` 権限を `QSAR_ROLE` に付与します。

```sql
USE ROLE ACCOUNTADMIN;
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER TO ROLE QSAR_ROLE;
GRANT EXECUTE TASK ON ACCOUNT TO ROLE QSAR_ROLE;
```

**このステップを実行します:** Snowsight のワークシートで `agent/eval_questions.sql` を実行して `AGENT_EVAL_QUESTIONS` にデータを投入し、その後ターミナルから `agent/eval_config.yaml` を `@QSAR_DB.PUBLIC.QSAR_STAGE` にアップロードします。

```bash
snow sql -q "PUT file://agent/eval_config.yaml @QSAR_DB.PUBLIC.QSAR_STAGE AUTO_COMPRESS=FALSE OVERWRITE=TRUE"
```

**このステップを実行します:** Snowsight のワークシートから評価の実行を開始し、ステータスをポーリングします。

```sql
USE ROLE QSAR_ROLE;
USE WAREHOUSE QSAR_WH;
CALL EXECUTE_AI_EVALUATION('START', OBJECT_CONSTRUCT('run_name', 'aromatase-guide-eval'),
  '@QSAR_DB.PUBLIC.QSAR_STAGE/eval_config.yaml');
CALL EXECUTE_AI_EVALUATION('STATUS', OBJECT_CONSTRUCT('run_name', 'aromatase-guide-eval'),
  '@QSAR_DB.PUBLIC.QSAR_STAGE/eval_config.yaml');
```

**確認:** `STATUS` が `COMPLETED` を返したら、SQL で評価メトリクスをクエリします（同じデータセットで繰り返し実行する場合は、`eval_config.yaml` から `dataset` ブロックを削除し、新しい `run_name` を指定してください）。

```sql
SELECT
    METRIC_NAME,
    COUNT(*) AS SCORED,
    ROUND(AVG(EVAL_AGG_SCORE), 3) AS MEAN_SCORE
FROM TABLE(SNOWFLAKE.LOCAL.GET_AI_EVALUATION_DATA(
  'QSAR_DB', 'PUBLIC', 'AROMATASE_AGENT', 'CORTEX AGENT', 'aromatase-guide-eval'))
WHERE METRIC_NAME IS NOT NULL
GROUP BY METRIC_NAME
ORDER BY METRIC_NAME;
```

**想定される出力:** 15 ケースの評価実行が完了した際に想定されるサマリー出力を以下に示します（操作は不要です。これらのスコアは、基盤となる QSAR フォレストの化学的な精度ではなく、エージェントのツールルーティングと回答の忠実性を測定するものです）。

```text
METRIC_NAME              SCORED  MEAN_SCORE
-----------------------  ------  ----------
answer_correctness           15       0.956
logical_consistency          15       0.956
tool_selection_accuracy      15       0.967
```

アプリ、MCP サーバー、エージェントを他の研究者と共有する前に、このシステムの統計的・運用的・ガバナンス上の限界を確認してください。

## モデルの限界を確認する

デモは一度成功すれば十分ですが、他の研究者が依存するシステムでは、統計的な限界を開示し、機密性の高い化学構造を保護し、長期にわたって可観測性を維持する必要があります。

### 科学的・統計的な限界

予測値を表示または共有する場所では、以下のモデリング上の注意事項を必ず開示してください。

- **モデルと特徴量の対応関係（ペア契約）:** フィンガープリントビットは学習時に SMILES から計算され、データセットには保存されません。`data/chembl1978_cleaned.csv` に対して `docker/train_rcdk.R` を実行すると、化合物を 80/20 に分割した後、学習用の分子にのみ `nearZeroVar()` を適用します。ある実行では 1,024 ビットのうち `180` ビットが保持されました（ホールドアウトの `test_r2: 0.6843`、`test_rmse: 0.7721`）。事前に同梱されている `docker/` のモデルは、分割前に `nearZeroVar()` を適用して構築されており、`178` ビットが保持されています（`test_r2: 0.6855`、`test_rmse: 0.7708`）。保持ビットのリストは学習の出力であるため、ある実行の `.rds` モデルファイルと別の実行の `kept_bits.csv` リストを決して混在させないでください。
- **行順序に依存する単一の分割:** 80/20 の分割は、固定シード（`42`）を用いて行の位置で決まります。同じ `2,751` 化合物を Notebook 01 の順序で並べると、`test_r2: 0.6537`、`test_rmse: 0.7949` となります。単一のランダム分割では、新しい化学スキャフォールドへの汎化性能を検証できません。リリース品質の評価には、スキャフォールド分割と交差検証を使用してください。
- **報告される R2 は相関係数の二乗:** `test_r2` は `cor(pred, y)^2` として計算されており、一般的な決定係数 `1 - SSE/SST` ではありません。
- **未較正のモデル分位点:** 分位点フォレストによる 5〜95 パーセンタイルの範囲（API レスポンスでは `90% CI` とラベル付け）は、木の経験的なばらつきを反映したものであり、ホールドアウト分子に対する統計的カバレッジの較正は行われていません。
- **正式な適用領域（applicability domain）のゲートがない:** ethanol のような適用領域外の分子も、棄却されずに数値の `pIC50` 予測（`5.21`）を受け取ります。`SIMILAR_COMPOUNDS` と `TRIAGE_COMPOUNDS` における最も近い測定済み化合物との Tanimoto 類似度は、レビュー用のヒューリスティックであり、検証済みの適用領域の境界ではありません。
- **ステロイド系阻害剤でのホールドアウト予測の外れ:** ステロイドは `2,751` 化合物のうち `682` を占めます（活性率は全体の `39%` に対し `31%`）。exemestane（`CHEMBL1200374`、測定 `pIC50` `7.82`）は、Notebook 01 の出力で学習した場合にホールドアウトのテスト分割に入り、`6.21`（`Inactive`）と予測されます。一方、同梱モデルの分割では exemestane が学習データに含まれており、`7.00` と予測されます。予測値は必ず ChEMBL の測定記録と照合してください。

これらの統計的な限界に加えて、より広い利用を促す前に、5 つの運用・ガバナンスチェックを適用してください。

### ガバナンスとリリースのチェック

規制の厳しい創薬環境で AI を提供するには、調達やプラットフォームの制約に対応し、独自の化学情報をガバナンスの効いた境界内に保ち、継続的な運用とコストを計画する必要があります。以下の 5 つのチェックを再現可能なブループリントとして活用し、教育用プロトタイプから、実際の研究者が日々依存できる本番システムへと移行してください。

1. **データと再現性:** ガバナンスの効いたエンタープライズテーブル、ChEMBL のスナップショット、キュレーションルール（最も高い `pIC50` による重複排除など）、活性のカットオフ値（`6.5`）、アッセイ／文献の来歴をバージョン管理し、前処理からスコアリングまでのすべての段階を後から再現・監査できるようにします。
2. **科学と検証:** 順序付きの特徴量ビットリスト（`kept_bits.csv`）を固定し、不確実性の区間を較正し、行順序に依存する単一の分割に頼るのではなく、未使用の化学スキャフォールドで評価します。
3. **成果物とアーキテクチャ上のトレードオフ:** R パッケージのリポジトリ、コンテナのダイジェスト、モデルファイルをまとめて固定し、モデルが変更されるたびにステージ用 CSV（`dashboard_predictions.csv`、`top_features.csv`、`training_metrics.json`）を再生成します。R モデルを Python で書き直したり、R Shiny のフロントエンドをゼロから構築したりする代わりに、R Plumber をコンテナ化して Python の Streamlit UI と MCP エンドポイントの背後に配置することで、`rcdk` と `ranger` の完全な一致を維持しつつ、エンタープライズプラットフォームの制約を満たせます（また、アカウントをまたいでコンシューマーごとの分離が必要な場合は、`native_app/` が Snowflake Native App としてパッケージ化する手段を提供します）。
4. **アクセス、ガードレール、プライベートな化学情報:** 外部の PubChem 検索はオプトイン（デフォルトでオフ）のままにし、ネットワークルールを適用して、独自の化学構造がエンタープライズのデータプラットフォームおよびプライベートまたはマネージドモデルの内部に留まるようにします。バッチやトリアージの入力には上限を設けます（`TRIAGE_COMPOUNDS` の呼び出しあたり 20 個の SMILES など）。また、Streamlit in Snowflake における `QSAR_PREDICTIONS_LOG.USER_NAME` は、呼び出し元の ID を明示的に取得しない限り、個々の閲覧者ではなくサービスの ID を記録する点に注意してください。
5. **オーナーシップ、モニタリング、コスト管理:** オーナーを割り当て、コンテナの準備状態、API のレイテンシ、新しいウェットラボのアッセイに対するモデルやパイプラインのドリフトを監視します（`/health` が確認するのはコンテナの稼働状態であり、化学的な妥当性ではありません）。また、利用の拡大に合わせて、コンピュートプールの適正なサイジング（`CPU_X64_S` と `CPU_X64_XS`）、自動サスペンドの設定（`AUTO_SUSPEND_SECS = 3600`）、ウェアハウスと Cortex Search のクレジット消費の追跡により、コンピュートの支出を管理します。

アプリケーションとその評価チェックの確認が終わったら、Snowflake のリソースを削除してコンピュートプールの課金を停止してください。

## クリーンアップ

コンピュートプールは、アクティブなノードがある間は課金されます。以下のステートメントを実行して、このガイドで作成したすべてのオブジェクトを削除してください。

**このステップを実行します:** まず Snowflake CoWork から `AROMATASE_AGENT` を削除し、エージェント、検索サービス、評価用オブジェクトを削除します。以下の DDL では、従来の `SNOWFLAKE INTELLIGENCE` キーワードと `SNOWFLAKE_INTELLIGENCE_OBJECT_DEFAULT` オブジェクト名を引き続き使用しています。

```sql
USE ROLE QSAR_ROLE;
ALTER SNOWFLAKE INTELLIGENCE SNOWFLAKE_INTELLIGENCE_OBJECT_DEFAULT
  DROP AGENT QSAR_DB.PUBLIC.AROMATASE_AGENT;
DROP AGENT IF EXISTS QSAR_DB.PUBLIC.AROMATASE_AGENT;
DROP CORTEX SEARCH SERVICE IF EXISTS QSAR_DB.PUBLIC.ASSAY_SEARCH;
DROP DATASET IF EXISTS QSAR_DB.PUBLIC.AROMATASE_EVAL_DATASET;
DROP TABLE IF EXISTS QSAR_DB.PUBLIC.AGENT_EVAL_QUESTIONS;
```

**このステップを実行します:** Streamlit アプリ、R Plumber サービス、ノートブックプロジェクト、コンピュートプール、インテグレーション、データベース、ウェアハウス、`QSAR_ROLE` を削除します。

```sql
USE ROLE QSAR_ROLE;
DROP STREAMLIT IF EXISTS QSAR_DB.PUBLIC.QSAR_AROMATASE_APP;
DROP SERVICE IF EXISTS QSAR_DB.PUBLIC.QSAR_PLUMBER_SVC;
DROP NOTEBOOK PROJECT IF EXISTS QSAR_DB.PUBLIC.QSAR_NOTEBOOKS;
DROP STAGE IF EXISTS QSAR_DB.PUBLIC.NB_PROJECT_STAGE;

USE ROLE ACCOUNTADMIN;
DROP COMPUTE POOL IF EXISTS QSAR_CPU_POOL;
DROP COMPUTE POOL IF EXISTS QSAR_ST_POOL;
DROP INTEGRATION IF EXISTS QSAR_APP_EAI;
DROP INTEGRATION IF EXISTS QSAR_NB_EAI;
DROP DATABASE IF EXISTS QSAR_DB;
DROP WAREHOUSE IF EXISTS QSAR_WH;
DROP ROLE IF EXISTS QSAR_ROLE;
```

Snowsight Workspaces でノートブックを対話的に実行した場合は、`QSAR_ST_POOL` を削除する前にそのノートブックサービスを停止してください。また、このチュートリアル用に作成した PAT があれば、Snowsight のユーザープロファイルから取り消してください。

環境のクリーンアップが完了したら、以下の主なポイントと参考資料を確認してください。

## 補足: Snowflake Notebook で R を手軽に使う（日本語版追記）

> この章は日本語版独自の追記で、原文には含まれていません。

本ガイドでは R を Snowpark Container Services 上で動かしていますが、探索的な分析やプロトタイピングであれば、コミュニティプロジェクトの [snowflake-notebook-multilang](https://github.com/Snowflake-Labs/snowflake-notebook-multilang) を使って、Snowflake Workspace Notebook 内で R を直接実行することもできます。R ランタイムとパッケージをインストールし、`%%R` マジックを登録するため、Python セルと R セルを同じノートブック内で併用できます（Scala/Java、Julia にも対応）。

> **注意:** snowflake-notebook-multilang は Snowflake Labs のコミュニティプロジェクトであり、Snowflake の公式サポート対象ではありません。プロトタイピングや検証用途での利用を想定しています。

**前提:** ノートブックのサービスに、外部アクセス統合（EAI。例: `ALLOW_ALL_INTEGRATION`）が付与されていること。

### 1. ツールキットのインストール

```python
# multilang ツールキットのインストール
%pip install git+https://github.com/Snowflake-Labs/snowflake-notebook-multilang.git
```

インストール後、カーネルの再起動を求められる場合があります。

### 2. R ランタイムのインストールと `%%R` マジックの登録

```python
# R ランタイムをインストールし %%R マジックを登録
import os
from sfnb_multilang import install

# 再実行時の install() はツールキットのバグで失敗するため、環境が既にあればスキップ
if not os.path.exists("/root/micromamba/envs/workspace_env/bin/R"):
    install(languages=["r"], apply_eai=False)

from r_helpers import setup_r_environment
setup_r_environment()
```

### 3. R で統計計算

```r
%%R
x <- c(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
print(R.version.string)
summary(x)
```

出力例:

```
[1] "R version 4.5.3 (2026-03-11)"
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
   1.00    3.25    5.50    5.50    7.75   10.00
```

### 4. 乱数生成と t 検定

```r
%%R
set.seed(42)
df <- data.frame(g = rep(c("A", "B"), each = 50), v = c(rnorm(50, 0), rnorm(50, 1)))
print(aggregate(v ~ g, data = df, FUN = mean))
t.test(v ~ g, data = df)
```

出力例（抜粋）:

```
  g           v
1 A -0.03567178
2 B  1.10070141

        Welch Two Sample t-test

data:  v by g
t = -5.4404, df = 93.647, p-value = 4.232e-07
```

`%%R -o <変数名>` で R の結果を Python 側に渡すこともできます。ノートブック上で R のモデルを試作し、本番運用では本ガイドのように Snowpark Container Services へ載せる、という使い分けが可能です。詳細はリポジトリの README を参照してください。

## まとめとリソース

おめでとうございます！R ベースの創薬モデルを、探索的なラボのコードから Snowflake 上のガバナンスが効いたコンテナ化アプリケーションへと移行することに成功しました。再現可能な R パイプライン（`rcdk` による ECFP4 フィンガープリント、`ranger` による分位点ランダムフォレスト、Snowpark Container Services 上の R Plumber）に、Python によるデータキュレーション、Streamlit フロントエンド、6 つのツールを備えた MCP サーバー、Cortex Agent を組み合わせることで、ベンチの研究者や AI アシスタントがコードに触れることなく、解釈可能な予測をクエリできるようになりました。

### 学んだこと
- ローカルの CSV ではなく、ガバナンスの効いたエンタープライズテーブルを対象に、R の機械学習パイプラインを決定論的かつテスト可能な段階（データ前処理、分子特徴量エンジニアリング、モデル学習、スコアリング）に構造化する方法
- R をケモインフォマティクスとモデリングの第一級言語として維持しつつ、Python と Streamlit で直感的な Web インターフェースを提供する、R と Python を調和させて組み合わせる方法
- R モデル、固定された依存関係、順序付きの特徴量ビットリストを Snowpark Container Services 上でコンテナ化し、PAT で外部リクエストを認証する方法
- 同じコンテナ化された R パイプラインを、SQL サービス関数、マルチページの Streamlit アプリ、対話型の MCP エンドポイント、そして測定コホートデータ・取得したアッセイ文献・モデル予測を区別する Cortex Agent を通じて提供する方法
- 規制対象領域向けの再現可能な本番ブループリントを適用する方法: 独自の化学情報を社内に留め、モデルとパイプラインの健全性を監視し、コンピュートコストを管理し、統計的な限界を開示することで、R パイプラインの再現性・監査可能性・信頼性を維持します

次に、以下の Snowflake ドキュメントと、公開されているアロマターゼ QSAR の文献を参照して、このワークフローをさらに発展させてください。

### 関連リソース

**プロジェクトと生物学的データ**
- [ChEMBL Bioactivity Database (Target CHEMBL1978)](https://www.ebi.ac.uk/chembl/)
- [RCSB Protein Data Bank Structure 3EQM: Human Placental Aromatase](https://www.rcsb.org/structure/3EQM)

**Snowflake ドキュメント**
- [Snowpark Container Services Overview](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/overview)
- [Access a Public Endpoint Programmatically](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/tutorials/advanced/tutorial-8-access-public-endpoint-programmatically)
- [Programmatic Access Tokens](https://docs.snowflake.com/en/user-guide/programmatic-access-tokens)
- [Streamlit in Snowflake Documentation](https://docs.snowflake.com/en/developer-guide/streamlit/about-streamlit)
- [Cortex Agents Documentation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)
- [Cortex Analyst Semantic Views](https://docs.snowflake.com/en/user-guide/views-semantic/overview)
- [Create Semantics Anywhere with Apache Ossie (Incubating)](https://www.snowflake.com/en/blog/engineering/dbt-snowflake-semantic-views-apache-ossie/)
- [Apache Ossie Repository](https://github.com/apache/ossie)
- [Cortex Search Overview](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview)

**研究論文**
- [Schaduangrat N, Lampa S, Simeon S, Gleeson MP, Spjuth O, Nantasenamat C. Towards reproducible computational drug discovery. J Cheminform (2020)](https://link.springer.com/article/10.1186/s13321-020-0408-x)
- [Shoombuatong W, Schaduangrat N, Nantasenamat C. Towards understanding aromatase inhibitory activity via QSAR modeling. EXCLI J (2018)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6123608/)
- [Simeon S, et al. Origin of aromatase inhibitory activity via proteochemometric modeling. PeerJ (2016)](https://peerj.com/articles/1979/)
- [Shoombuatong W, et al. Prediction of aromatase inhibitory activity using the efficient linear method (ELM). EXCLI J (2015)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4614109/)
- [Worachartcheewan A, et al. Large-scale QSAR study of aromatase inhibitors using SMILES-based descriptors. Chemom Intell Lab Syst (2014)](https://www.sciencedirect.com/science/article/abs/pii/S0169743914001646)
