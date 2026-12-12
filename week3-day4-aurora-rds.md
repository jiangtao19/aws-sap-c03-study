<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 Day 4（木 11/26）学習シート：Aurora／RDS

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野④（回復力・移行・事業継続性）の交わり。リレーショナルデータの回で、金曜（11/27）のDynamoDB／S3と対になる。週末（11/28〜29）のサーバーレスパイプライン・ハンズオンではリレーショナルDBは使わないが、「なぜこのパイプラインにDynamoDBを選ぶのか」を説明する材料が今日の内容になる。

## 0. 復習：Day 1〜3 とのつなぎ（10分）

- Day 1の要点：Lambdaは最大15分。VPC内のLambdaがDynamoDB／S3に届くにはNATかVPCエンドポイントが要る。RDS／AuroraにLambdaからつなぐ場合も同じで、LambdaをVPC内に置き、セキュリティグループでDBのポート（MySQL 3306、PostgreSQL 5432）だけを開ける。
- Day 2の要点：長時間・常駐はECS／Fargate。ECSタスクからDBへの接続数が増えると、DB側のコネクション枯渇が起きやすい。今日のRDS Proxyは、その受け皿になる。
- Day 3の要点：Step FunctionsはStandard（ちょうど1回・最大1年）とExpress（少なくとも1回・最大5分）。DBへの書き込みが2回走る可能性を考えるなら、冪等性はDB側でも担保する。DynamoDBなら条件付き書き込み、RDS／Auroraなら主キー・一意制約とトランザクションがその役目を果たす。
- 今日のキーワードは「可用性（Multi-AZ）」「読み取りの分散（リードレプリカ）」「バックアップと復旧（PITR）」。試験では「止まらない」「読める」「戻せる」を分けて問われる。

## 1. RDS：マネージドなリレーショナルデータベース（15分）

RDSは、MySQL／PostgreSQL／MariaDB／Oracle／SQL Serverを、OS・パッチ・バックアップ込みでマネージドに動かすサービス。EC2にDBを自分で入れる場合と比べ、運用の土台（パッチ当て、バックアップ、フェイルオーバー）をAWS側が持つ。使う側が決めるのは、エンジンとバージョン、インスタンスクラス、ストレージ種別、Multi-AZの有無、バックアップ保持期間。

- **Multi-AZ（高可用性）**：プライマリとは別のAZにスタンバイを置き、同期レプリケーションする。障害時は自動でスタンバイにフェイルオーバーする（DNSの切り替えで、アプリ側の接続先は変わらない）。スタンバイは読み取りには使わない。目的は「止まらないこと」であって、「速く読むこと」ではない。ここが試験の分かれ目。
- **リードレプリカ（読み取りの分散）**：プライマリから非同期レプリケーションでコピーを作り、読み取りを分散させる。最大5台まで（エンジンによる）、クロスリージョンも作れる。レプリカラグ（遅れ）はあるため、書き込み直後の読み取りに使うと古い値が見えることがある。目的は「読み取りのスケール」であって、フェイルオーバー先ではない。ただし、リードレプリカをプライマリに昇格させることはできる（昇格後は独立したDBになる）。
- **バックアップと復旧**：自動バックアップの保持期間は0〜35日。保持期間内なら、任意の時点への復旧（PITR：ポイントインタイムリカバリ）が秒単位でできる。手動スナップショットは保持期間の制限を受けず、削除するまで残る。DB削除時には最終スナップショットを取るのが定番。復旧は「新しいDBインスタンスとして復元する」形で、元のインスタンスを上書きはしない。
- **ストレージ**：汎用SSD（gp3）、プロビジョンドIOPS SSD（io2 Block Express）、マグネティック。ストレージの自動スケーリングで、容量不足による停止を避けられる。暗号化はKMSで行い、作成時に有効化する（あとからの変更はスナップショット経由になる）。
- **RDS Proxy**：DBへの接続をプールして中継するプロキシ。Lambdaのように接続数が爆発しやすい呼び出し元と、コネクション数に上限のあるDBのあいだに入る。IAM認証での接続もでき、フェイルオーバー時の切り替えも速くなる。試験では「Lambdaが大量にRDSへつなぐ」文脈で出る。
- **Performance Insightsと拡張モニタリング**：Performance Insightsは、どのSQLが負荷の中心かを見るダッシュボード。拡張モニタリングはOSレベルの指標を細かい間隔で取る。遅いクエリの切り分けは、まずここから。

## 2. Aurora：クラウド向けに作り直されたリレーショナルDB（10分）

Auroraは、MySQL／PostgreSQLと互換性のある、Aurora専用のストレージ基盤の上に作られたDB。RDSと同じ「マネージドなリレーショナルDB」だが、ストレージの作りとスケールの考え方が違う。

- **ストレージの作り**：データは3つのAZに6コピーで分散保存され、10 GB単位で最大128 TBまで自動で伸びる。書き込みは6コピーのうち4コピーへの書き込みで確定し、読み取りは3コピーのうち1コピーから読む。コピーが壊れても、残りのコピーから自己修復する。RDSのように「インスタンスに付いたEBS」を意識しない。
- **レプリカとフェイルオーバー**：ライター1台に対し、リードレプリカは最大15台まで。レプリカはストレージを共有するため、レプリケーションの遅れが小さい。フェイルオーバーは通常30秒以内で、レプリカの昇格順（フェイルオーバーの優先順位）をティアで指定できる。
- **Aurora Serverless v2**：ACU（Aurora Capacity Unit）単位で、負荷に合わせて自動でスケールする。最小・最大ACUを設定し、秒単位で伸縮する。アクセスがまばらな開発環境や、負荷の波が大きいワークロードに向く。v1は「使わないときは一時停止する」設計だったが、v2は常時稼働しながらスケールする。試験ではv1とv2の違い（v2はマルチAZ・リードレプリカ・グローバルDBに対応）も問われやすい。
- **Aurora Global Database**：プライマリリージョンに加え、最大5つのセカンダリリージョンに読み取り専用クラスターを置く。クロスリージョンのレプリケーション遅延は通常1秒未満で、セカンダリは1分未満でライターに昇格できる。用途は、別リージョンからの低遅延な読み取りと、リージョン障害時のDR（ディザスタリカバリ）。
- **バックアップと巻き戻し**：自動バックアップとPITRはRDSと同様。Aurora独自の機能として、クローン（ストレージをコピーせずに、同じデータを持つ新しいクラスターをすぐ作る）と、Backtrack（Aurora MySQLで、指定した時点までDBを巻き戻す。最大72時間）がある。クローンはテスト環境の作成、Backtrackは誤った書き込みの取り消しに使う。
- **AuroraとRDSの位置づけ**：どちらも「リレーショナルDBをマネージドで」だが、Auroraは「ストレージが分散・自動拡張」「レプリカが最大15台」「グローバルDB」「Serverless v2」といった、クラウド向けのスケールと可用性を重視した設計。既存のDBをそのまま移行したい、エンジンの細かい挙動を変えたくない場合はRDS、高い可用性と読み取りスケールを求めるならAurora、というのが大まかな見分け方。

## 3. 使い分け：Multi-AZ／リードレプリカ／Aurora／Serverless（10分）

| 観点 | Multi-AZ（RDS） | リードレプリカ（RDS／Aurora） | Aurora Serverless v2 | Aurora Global Database |
|---|---|---|---|---|
| 目的 | 障害時の自動フェイルオーバー（可用性） | 読み取りの分散（スケール） | 負荷に合わせた自動スケール | 別リージョンからの低遅延読み取り＋DR |
| 読み取りに使えるか | スタンバイは使わない | 使える | 使える | セカンダリは読み取り専用 |
| レプリケーション | 同期 | 非同期 | （ストレージ共有） | 非同期（通常1秒未満の遅延） |
| 向く場面 | 「止まってはいけない」基幹DB | 読み取りが多く、多少の遅れが許せる | 負荷の波が大きく、予測しにくい | グローバル展開・リージョンDR |

- **試験の見分け方**：「障害時に自動で切り替わってほしい」→ Multi-AZ。「読み取りが重い」→ リードレプリカ。「書き込み直後の読み取りで古い値が見えてはいけない」→ リードレプリカは避けてライターに読ませる。「負荷が読めない」→ Serverless v2。「別リージョンからも速く読みたい・リージョン障害に備えたい」→ Global Database。
- **RPO／RTOの整理**：自動バックアップ＋PITRは「戻せる時点」（RPOは保持期間内の任意の時点、復旧は新しいインスタンスとして数十分）。Multi-AZのフェイルオーバーは「止まる時間」（RTOは通常1〜2分）。Global Databaseの昇格は「リージョン障害時のRTO」（1分未満）。「どのくらい止まってよいか」「どこまで戻せばよいか」で選ぶ。
- **コストの見方**：Multi-AZはスタンバイ分も課金される。リードレプリカも台数分課金される。Serverless v2は使ったACU分だけだが、常時アクセスがあるならプロビジョニングの方が安いこともある。試験では「コスト最適化」の分野③とも絡むため、「安い＝正解」ではなく「要件に合った最小構成」を選ぶ。

## 4. ミニ問題（15分、答えは下）

**Q1**：ECサイトの注文DB（MySQL）がある。読み取りが増えてプライマリが重くなってきたが、書き込み直後の注文確認画面で古い注文内容が表示されては困る。どう構成するか。Multi-AZとリードレプリカのどちらが、この問題の答えになるか。

**Q2**：基幹システムのDBを、リージョン全体の障害にも備えたい。RTOを1分未満にしたい。Aurora Global Databaseと、RDSのクロスリージョン・リードレプリカのどちらを選ぶか。理由とともに説明せよ。

**Q3**：LambdaからRDSに大量の同時接続が発生し、コネクション枯渇でエラーが出ている。Lambdaの同時実行数を下げる以外に、どのような対策があるか。2つ挙げよ。

### 答え・解説

- **A1**：リードレプリカを増やして読み取りを分散させる。ただし、注文直後の確認画面のような「書き込み直後の読み取り」は、レプリカラグで古い値が見えるため、ライター（プライマリ）に読ませる。Multi-AZはこの問題の答えにならない。スタンバイは読み取りに使えず、目的が「止まらないこと」だから。読み取りの分散と可用性は、別の仕組みで解決する。
- **A2**：Aurora Global Databaseを選ぶ。セカンダリリージョンへのレプリケーション遅延が通常1秒未満で、セカンダリを1分未満でライターに昇格できるため、RTO 1分未満の要件に合う。RDSのクロスリージョン・リードレプリカは、昇格はできるが、Aurora Global Databaseほど速い昇格と低い遅延は前提にしない。なお、Auroraを選ぶにはエンジンがAurora MySQL／PostgreSQLであることが前提になる。
- **A3**：① RDS Proxyを間に入れて接続をプールする。Lambdaの接続をProxyが集約し、DBへの同時接続数を抑える。② Lambdaの実行ロールにIAMデータベース認証を使い、接続のたびにパスワードを管理する負担を減らす（コネクション数そのものを減らすわけではないが、運用の定番）。ほかに、LambdaをVPC内に置く場合は、セキュリティグループとサブネットの設計を見直し、DBの最大接続数（インスタンスクラスで決まる）に対して同時実行数の上限を設ける、という整理も有効。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「止まらない＝Multi-AZ／速く読む＝リードレプリカ／負荷に合わせる＝Serverless v2／別リージョン＝Global Database」）。
- 明日（金 11/27）のDynamoDB／S3との対比を1行残す：「キーで1件ずつ引く・スケールが読めない読み取りはDynamoDB、複雑な条件の検索やトランザクションが必要ならAurora／RDS」。
- 週末ハンズオンの設計メモを1行残す：「パイプラインの結果置き場にDynamoDBを選ぶ理由は、Lambdaからのキー単位の書き込み・読み取りが速く、サーバーレスでスケールするため。RDS／Auroraは、複雑な結合やトランザクションが必要な場面の選択肢」。
- 片付け：ハンズオンで作ったリソースは、終わったら削除してCost Explorerで確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week3-kickoff.md`（木 11/26 は Aurora／RDS、金 11/27 は DynamoDB と S3）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambdaの15分制限、VPC内Lambdaのネットワーク）
- Day 2 シート：`week3-day2-ecs-eks-fargate.md`（長時間・常駐はECS／Fargate）
- Day 3 シート：`week3-day3-stepfunctions-eventbridge-sqs-sns.md`（Step FunctionsのRetry／Catch、冪等性）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Day 4 (Thu 11/26) Study Sheet: Aurora / RDS

Time required: 60 minutes (review 10 minutes + concepts and execution model 25 minutes + how to choose 10 minutes + questions 15 minutes). This is where Domain 1 (architecture design and implementation) and Domain 4 (resilience, migration, and business continuity) intersect. This is the relational data session, paired with Friday's (11/27) DynamoDB / S3 session. The weekend (11/28–29) serverless pipeline hands-on does not use a relational DB, but today's content will give you the material to explain "why choose DynamoDB for this pipeline."

## 0. Review: Connecting to Days 1–3 (10 minutes)

- Day 1 key points: Lambda has a maximum duration of 15 minutes. For a Lambda function inside a VPC to reach DynamoDB / S3, you need a NAT gateway or a VPC endpoint. The same applies when connecting from Lambda to RDS / Aurora: place Lambda inside the VPC and open only the DB port (MySQL 3306, PostgreSQL 5432) in the security group.
- Day 2 key points: Long-running, always-on workloads belong on ECS / Fargate. As the number of connections from ECS tasks to the DB grows, connection exhaustion on the DB side becomes likely. Today's RDS Proxy is the answer to that.
- Day 3 key points: Step Functions comes in Standard (exactly once, up to 1 year) and Express (at least once, up to 5 minutes). If a write to the DB might run twice, idempotency must also be ensured on the DB side. For DynamoDB that means conditional writes; for RDS / Aurora, primary keys, unique constraints, and transactions play that role.
- Today's keywords are "availability (Multi-AZ)," "read distribution (read replicas)," and "backup and recovery (PITR)." The exam asks about "doesn't stop," "can be read," and "can be restored" separately.

## 1. RDS: A Managed Relational Database (15 minutes)

RDS runs MySQL / PostgreSQL / MariaDB / Oracle / SQL Server as a managed service, including the OS, patching, and backups. Compared with installing a DB yourself on EC2, AWS takes care of the operational foundation (patching, backups, failover). What you decide is the engine and version, instance class, storage type, whether to use Multi-AZ, and the backup retention period.

- **Multi-AZ (high availability)**: A standby is placed in a different AZ from the primary, with synchronous replication. On failure, it automatically fails over to the standby (via a DNS switch, so the application's connection target does not change). The standby is not used for reads. The purpose is "not stopping," not "reading fast." This is where the exam draws the line.
- **Read replicas (read distribution)**: Copies are created from the primary via asynchronous replication to distribute reads. Up to 5 replicas (depending on the engine), and cross-Region replicas are also possible. Because there is replica lag (delay), using a replica for a read immediately after a write may show stale values. The purpose is "read scaling," not being a failover target. That said, a read replica can be promoted to primary (after promotion it becomes an independent DB).
- **Backup and recovery**: The automated backup retention period is 0–35 days. Within the retention period, point-in-time recovery (PITR) to any point in time is possible, down to the second. Manual snapshots are not subject to the retention period limit and remain until deleted. Taking a final snapshot when deleting a DB is standard practice. Recovery takes the form of "restoring as a new DB instance"; it does not overwrite the original instance.
- **Storage**: General Purpose SSD (gp3), Provisioned IOPS SSD (io2 Block Express), and magnetic. Storage autoscaling helps avoid outages due to running out of capacity. Encryption is done with KMS and is enabled at creation time (changing it later goes through a snapshot).
- **RDS Proxy**: A proxy that pools and relays connections to the DB. It sits between callers whose connection counts can explode, such as Lambda, and a DB with a limit on the number of connections. It also supports connections with IAM authentication and speeds up switching during failover. On the exam it appears in the context of "Lambda connecting to RDS in large numbers."
- **Performance Insights and Enhanced Monitoring**: Performance Insights is a dashboard for seeing which SQL is at the center of the load. Enhanced Monitoring collects OS-level metrics at fine intervals. Start here when isolating slow queries.

## 2. Aurora: A Relational DB Rebuilt for the Cloud (10 minutes)

Aurora is a DB compatible with MySQL / PostgreSQL, built on top of a storage foundation dedicated to Aurora. It is the same "managed relational DB" as RDS, but the storage design and approach to scaling are different.

- **Storage design**: Data is distributed across 3 AZs in 6 copies and grows automatically in 10 GB increments up to a maximum of 128 TB. A write is committed once written to 4 of the 6 copies, and reads read from 1 of 3 copies. Even if a copy is corrupted, it self-heals from the remaining copies. Unlike RDS, you don't think about "the EBS volume attached to the instance."
- **Replicas and failover**: For 1 writer, there can be up to 15 read replicas. Because replicas share storage, replication lag is small. Failover is typically within 30 seconds, and you can specify the replica promotion order (failover priority) using tiers.
- **Aurora Serverless v2**: Scales automatically with load in ACU (Aurora Capacity Unit) increments. You set minimum and maximum ACUs, and it scales in seconds. It suits development environments with sparse access and workloads with large swings in load. v1 was designed to "pause when not in use," but v2 scales while running continuously. The exam also tends to ask about the differences between v1 and v2 (v2 supports Multi-AZ, read replicas, and Global Database).
- **Aurora Global Database**: In addition to the primary Region, read-only clusters are placed in up to 5 secondary Regions. Cross-Region replication lag is typically under 1 second, and a secondary can be promoted to writer in under 1 minute. Use cases are low-latency reads from another Region and DR (disaster recovery) in the event of a Region failure.
- **Backup and backtracking**: Automated backups and PITR are the same as RDS. Aurora-specific features include cloning (quickly creating a new cluster with the same data without copying storage) and Backtrack (for Aurora MySQL, rewinding the DB to a specified point in time, up to 72 hours). Cloning is used to create test environments, and Backtrack is used to undo erroneous writes.
- **Positioning of Aurora vs. RDS**: Both are "managed relational DBs," but Aurora emphasizes cloud-oriented scale and availability, with "distributed, auto-expanding storage," "up to 15 replicas," "Global Database," and "Serverless v2." As a rough guide: choose RDS when you want to migrate an existing DB as-is without changing fine engine behavior, and Aurora when you want high availability and read scaling.

## 3. How to Choose: Multi-AZ / Read Replicas / Aurora / Serverless (10 minutes)

| Perspective | Multi-AZ (RDS) | Read replicas (RDS / Aurora) | Aurora Serverless v2 | Aurora Global Database |
|---|---|---|---|---|
| Purpose | Automatic failover on failure (availability) | Read distribution (scale) | Automatic scaling with load | Low-latency reads from another Region + DR |
| Usable for reads? | Standby is not used | Usable | Usable | Secondaries are read-only |
| Replication | Synchronous | Asynchronous | (Shared storage) | Asynchronous (typically under 1 second of lag) |
| Suitable situations | Core DBs that "must not stop" | Read-heavy workloads that can tolerate some lag | Large, hard-to-predict load swings | Global deployment / Region DR |

- **How to tell them apart on the exam**: "I want automatic switching on failure" → Multi-AZ. "Reads are heavy" → read replicas. "A read immediately after a write must not show stale values" → avoid read replicas and read from the writer. "Load is unpredictable" → Serverless v2. "I want fast reads from another Region too / I want to prepare for a Region failure" → Global Database.
- **Organizing RPO / RTO**: Automated backups + PITR are about "the point you can restore to" (RPO is any point within the retention period; recovery takes tens of minutes as a new instance). Multi-AZ failover is about "downtime" (RTO is typically 1–2 minutes). Global Database promotion is about "RTO in a Region failure" (under 1 minute). Choose based on "how long can it be down" and "how far back must we be able to restore."
- **How to view cost**: Multi-AZ charges for the standby as well. Read replicas are charged per replica. Serverless v2 charges only for the ACUs used, but if there is constant access, provisioned capacity can be cheaper. On the exam this also ties into Domain 3, "cost optimization," so choose "the minimum configuration that meets the requirements," not "cheap = correct."

## 4. Mini Questions (15 minutes, answers below)

**Q1**: There is an e-commerce site's order DB (MySQL). Reads have increased and the primary is getting overloaded, but the order confirmation screen immediately after a write must not display stale order details. How should this be configured? Which of Multi-AZ and read replicas is the answer to this problem?

**Q2**: You want to prepare a core system's DB even for a failure of an entire Region. You want an RTO of under 1 minute. Which do you choose, Aurora Global Database or an RDS cross-Region read replica? Explain with your reasoning.

**Q3**: A large number of simultaneous connections from Lambda to RDS is causing errors due to connection exhaustion. Other than lowering Lambda's concurrency, what countermeasures are there? Name two.

### Answers and Explanations

- **A1**: Add read replicas to distribute reads. However, "reads immediately after a write," such as the confirmation screen right after ordering, should read from the writer (primary), because replica lag could show stale values. Multi-AZ is not the answer to this problem: the standby cannot be used for reads, and its purpose is "not stopping." Read distribution and availability are solved by separate mechanisms.
- **A2**: Choose Aurora Global Database. Replication lag to the secondary Region is typically under 1 second, and the secondary can be promoted to writer in under 1 minute, meeting the requirement of an RTO under 1 minute. An RDS cross-Region read replica can be promoted, but it does not assume promotion as fast or lag as low as Aurora Global Database. Note that choosing Aurora requires the engine to be Aurora MySQL / PostgreSQL.
- **A3**: (1) Put RDS Proxy in between to pool connections. The proxy aggregates Lambda's connections and keeps down the number of simultaneous connections to the DB. (2) Use IAM database authentication for the Lambda execution role to reduce the burden of managing passwords for each connection (this does not itself reduce the number of connections, but it is standard operational practice). In addition, when Lambda is placed inside a VPC, reviewing the security group and subnet design and setting a concurrency limit relative to the DB's maximum number of connections (determined by instance class) is also a valid approach.

## 5. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (e.g., "Not stopping = Multi-AZ / Reading fast = read replicas / Matching load = Serverless v2 / Another Region = Global Database").
- Leave one line contrasting with tomorrow's (Fri 11/27) DynamoDB / S3: "Looking up one item at a time by key, with unpredictable read scaling, is DynamoDB; if you need searches with complex conditions or transactions, Aurora / RDS."
- Leave one line of design notes for the weekend hands-on: "The reason for choosing DynamoDB as the place to store pipeline results is that key-based writes and reads from Lambda are fast and it scales serverlessly. RDS / Aurora are the options for situations needing complex joins or transactions."
- Cleanup: Delete resources created in the hands-on when finished and check in Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week3-kickoff.md` (Thu 11/26 is Aurora / RDS, Fri 11/27 is DynamoDB and S3)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, networking for Lambda inside a VPC)
- Day 2 sheet: `week3-day2-ecs-eks-fargate.md` (long-running / always-on is ECS / Fargate)
- Day 3 sheet: `week3-day3-stepfunctions-eventbridge-sqs-sns.md` (Step Functions Retry / Catch, idempotency)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD; the SAA 50% voucher expiry date has not been reported. Diagnostic test scores by domain have also not been reported, so we are proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
