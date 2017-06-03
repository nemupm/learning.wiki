# Documentation

- [Hadoop Wiki/Hive/Developer Guide](https://cwiki.apache.org/confluence/display/Hive/DeveloperGuide#DeveloperGuide-Introduction)
  - 基本的にこれみとけば良さそう
- [hive anatomy](https://www.slideshare.net/nzhang/hive-anatomy)
  - QLについて。codeベースで詳しい
- [internal-hive](https://www.slideshare.net/recruitcojp/internal-hive)
  - QLについて。

# Architecture

## Components

カッコ内はソースコードのディレクトリ名

- Serializers/Deserializers(serde)
- MetaStore(metastore)
- Query Processor(ql)
- CommandLineInterface(cli)
- HiveServer(service)
  - JDBCドライバなどの他クライアントからHiveを使う為のAPIを提供する
- Common(common)
  - その他のコード部分で共通の処理
- Scripts(bin)
  - hive-cliを走らせるスクリプト(bin/hive)など、distributionで提供されるすべてのスクリプト

# Hive SerDe Architecture

SerDe(Serializer,Deserializer)はtableのrow objectを読み書きするために使う

```
- HDFS files --> InputFileFormat --> <key, value> --> Deserializer --> Row object
- Row object --> Serializer --> <key, value> --> OutputFileFormat --> HDFS files
```

## FileFormat classes

- MetadataTypedColumnsetSerDe
  - CSV,tab-separated recordsなどを読み書き
- LazySimpleSerDe
  - 同じくCSV,tab-separated recordsなどを読み書き
  - より良いパフォーマンスを得るために、オブジェクトの生成を遅らせている
- ThriftSerDe
  - Thrift serialized objectを読み書き
- DynamicSerDe
  - 同じくThrift serialized objectを読み書き
  - Thrift DDLも理解できるので、実行時にオブジェクトのスキーマも提供可能
  - Thrift以外にも、TBinaryProtocol, TJSONProtocolなどもサポートしている
- JSONSerDe, ORCSerDe, ParquetSerDe, CSVSerDe

# MetaStore Architecture

テーブル、パーティション、データベースなどのメタデータを提供する。
Query Processorがプランを生成するときに使う

## Components

- Metastore Server
  - メタデータを提供するThrift server
    - metastore/if/hive_metastore.ifでinterfaceが定義されている
- Object Store
  - metadataが実際に入っているSQL storeへのアクセスハンドラ
- Metastore Client
  - python, java, phpなどでmetastoreにアクセスするThrift client

# Query Processor Architecture

## Components

- Parse and SemanticAnalysis(ql/parse)
  - SQLをAST, Operator Plans, PhysicalTaskへと変換していくコンパイラー
  - Driver.javaがメイン
- Optimizer(ql/optimizer)
  - 正規表現ルールベースでoperator treeなどを最適化するコンパイラー
- Plan Components(ql/plan)
- MetaData Layer(ql/metadata)
  - コンパイラーがMetaStoreから情報を取得するために使われる
- Map/Reduce Execution Engine(ql/exec)
- Hadoop Record Readers, IOFormatters for Hive(ql/io)
- Sessions(ql/session)
- Type interfaces(ql/typeinfo)
  - テーブルのカラムの型。MetaStoreやSerDeから分離されたもの
- Hive Function Framework(ql/udf)
  - Hiveのoperatorやfunctionなどのフレームワークと実装
- Tools(ql/tools)
  - クエリをパースしてクエリのsrc, destテーブルを提供するツールなどがある

<img src="https://image.slidesharecdn.com/hiveanatomy-091223163224-phpapp02/95/hive-anatomy-4-728.jpg?cb=1261586308">

## Workflow

|処理するコンポーネント|クエリの状態|
|:--|:--|
||HiveQL|
|Parser|->AST(abstruct syntax tree)|
|Logical Plan Generator(?)|(->QueryBlockに分割)|
|Logical Plan Generator|->OperatorTree|
|Logical Optimizer|->最適化されたOperatorTree|
|Physical Plan Generator|->TaskTree(MapReduce)|
|Physical Optimizer|->最適化されたTaskTree(MapReduce)|

### Parser

- ANTLR: parser generator
- Hive.gでHiveQL->ASTの変換規則が定義されている
  - HIVE_SRC/ql/src/java/org/apache/hadoop/hive/ql/parse/Hive.g

### Logical Plan Generation

- main function: SemanticAnalyzer.analyzeInternal()
  - genPlan(): QBやQBParseInfo、ASTなどを元にoperator treeを作る
  - genPlanは以下の順にoperatorを作成していく
    - FROM->WHERE->GROUP_BY->ORDER_BY->SELECT
  - FROM句でTableScanOperatorが各テーブルに対して生成される
  - genLateralView(), genJoinPlan()が呼ばれる
  - genBodyPlan()が呼ばれる

### Optimizer

- 正規表現ルールベースでoperator treeが置換される

### Physical Plan Generation

- genMapRedWorks
- ExecMaper/ExecReducer(operator)
  - modeが2つある
    - local mode: そのノードですぐにplan.xmlを発行して実行を済ませてしまう
    - distributed mode: job trackerにプロセスを送信する

### Preparing Execution

- Driver.executeはDriver.compileから今までの流れの結果を受取り、
  - local modeであれば、hadoop command lineを準備
  - remote modeであれば、ExecDriver.executeを呼び出す
  - 流れ
    - sessionスタート
    - PreExecutionHooks
    - 色々task処理
    - PostExecutionHooks
- hadoop jobはの走らせ方
  - MapRedTask.executeでstart
  - physical planはxml fileにserializeされる
  - ExecDriverはxmlからphysical planをdeserializeし、ExecMapper, ExecReducerをstartし、jobをhadoop.mapred.JobClientを使ってsubmitする
  - planは再びfileにserializeされ、jobがスタートする前にmappers/reducersに渡す為にDistributedCacheに置かれる

### Operator

- 処理の最小単位
- 実態はHDFSの操作 or MRのジョブ
- operatorのinterfaceは以下
  - initialize()
    - 初期化。1度のみ
  - startGroup(), endGroup()
    - 各グループ(groupby/join)で1回呼ばれる
  - process()
    - 各入力行に対して1回呼ばれる
  - close()
    - 終了。1度のみ

## Notes

### explaing時のstage planの例

https://gist.github.com/nemupm/a555fbd59942f5745ced965aebac78db#file-hive-explain
