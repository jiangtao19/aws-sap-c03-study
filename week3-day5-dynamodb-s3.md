<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 Day 5（金 11/27）学習シート：DynamoDBとS3の設計

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野③（コスト最適化）の交わり。第3週の平日最終日で、週末（11/28〜29）のサーバーレスパイプライン・ハンズオン（S3 → Lambda → DynamoDB を Step Functions でつなぐ）の直前準備にもなる。今日の内容が、そのままハンズオンの設計判断になる。

## 0. 復習：Day 1〜4 とのつなぎ（10分）

- Day 1の要点：Lambdaは最大15分、イベント駆動。VPC内のLambdaがDynamoDB／S3に届くには、NATかVPCエンドポイント（ゲートウェイ型：S3／DynamoDB用）が要る。VPCエンドポイントを使うと、インターネットを経由せずにS3／DynamoDBへ行ける。
- Day 3の要点：同じイベントが2回届く前提で、受け手は冪等に書く。DynamoDBでは条件付き書き込み（同じキーが無ければ書く）が、冪等性の主役になる。
- Day 4の要点：複雑な条件の検索やトランザクションが必要ならAurora／RDS。キーで1件ずつ引く・スケールが読めない読み取りならDynamoDB、という対比を今日は具体化する。
- 今日のキーワードは「キー設計（パーティションキー）」「アクセスパターン」「ストレージクラス」。試験では「どこに置くか」と「どう取り出すか」をセットで問われる。

## 1. DynamoDB：キー・バリューのマネージドNoSQL（15分）

DynamoDBは、キーで1件ずつ引くアクセスに強い、サーバーレスなNoSQLデータベース。テーブルを作れば、容量の事前確保なしに（オンデマンドなら）使え、レイテンシは1桁ミリ秒が目安。スキーマは柔軟で、アイテムごとに属性が違ってもよい。

- **キー設計がすべて**：パーティションキー（ハッシュキー）で、データがどのパーティションに入るかが決まる。ソートキー（レンジキー）を付けると、同じパーティションキー内でソートキー順に並ぶ。例：注文テーブルでパーティションキー＝顧客ID、ソートキー＝注文日時なら、「ある顧客の注文を日時順に取る」が速い。逆に、パーティションキーを1つの値に集中させると、そのパーティションだけが熱くなる（ホットパーティション）。パーティションは最大10 GB、読み取り3,000 RCU／秒・書き込み1,000 WCU／秒が目安の上限で、超えるとスロットルされる。アクセスが偏らないキーを選ぶのが、DynamoDB設計の第一歩。
- **容量モード**：オンデマンドは、リクエストごとに課金され、事前の容量設定が要らない。負荷の波が大きい・予測しにくい場合に向く。プロビジョンドは、RCU／WCUを事前に設定し、オートスケーリングで増減させる。定常的な負荷で、コストを抑えたい場合に向く。RCUは「4 KBの強整合性読み取り1回／秒」（結果整合性なら8 KB分）、WCUは「1 KBの書き込み1回／秒」が1単位。
- **インデックス**：グローバルセカンダリインデックス（GSI）は、元のテーブルと違うパーティションキー／ソートキーで検索できる。最大20個まで。結果整合性のみで、射影する属性を選べる。ローカルセカンダリインデックス（LSI）は、同じパーティションキーで違うソートキーを付けるもので、最大5個、テーブル作成時にしか作れない。同じパーティションキー値のデータは合計10 GBまで、という制限もある。試験では「GSIとLSIの違い（作るタイミング・キー・制限）」がよく問われる。
- **便利な仕組み**：DynamoDB Streamsは、テーブルの変更を24時間保持する変更ログ。Lambdaとつなげて、書き込みをきっかけに別処理を動かせる。TTLは、指定した時刻を過ぎたアイテムを自動で削除する（セッションや一時データの片付けに使う）。条件付き書き込みは、「同じキーが無ければ書く」「バージョンが一致すれば更新する」といった条件付きの操作で、冪等性と楽観ロックの材料になる。トランザクションは、複数アイテムの読み書きをまとめて成功・失敗させる（最大100アイテム）。
- **グローバルテーブルとバックアップ**：グローバルテーブルは、複数リージョンに同じテーブルを置き、どのリージョンからも読み書きできる（マルチアクティブ）。PITR（ポイントインタイムリカバリ）は35日以内の任意の時点に戻せる。オンデマンドバックアップは、任意のタイミングでフルバックアップを取る。DAXは、DynamoDBの前段に置くインメモリキャッシュで、読み取りをマイクロ秒単位まで速くする。書き込みはDAXを通してDynamoDBへ行く（ライトスルー）。
- **試験の見分け方**：「キーで1件ずつ引く」「ミリ秒のレイテンシ」「スケールが読めない」「セッション・注文・IoTデータのような、スキーマが柔軟なデータ」→ DynamoDB。「複雑な結合（JOIN）」「集計クエリ」「強いトランザクション」→ Aurora／RDS。

## 2. S3：オブジェクトストレージの設計（10分）

S3は、オブジェクト（ファイル＋メタデータ）をバケットに置くストレージ。容量は実質無制限で、1オブジェクトは最大5 TB、1回のPUTは最大5 GB（それ以上はマルチパートアップロード）。静的サイト、データレイク、バックアップ、アーカイブと、用途が広い。

- **ストレージクラス（試験の山）**：アクセス頻度と取り出し時間・コストで選ぶ。

| ストレージクラス | 向く場面 | 取り出し |
|---|---|---|
| S3 Standard | 頻繁にアクセスするデータ | 即時 |
| S3 Intelligent-Tiering | アクセス頻度が読めないデータ。自動で階層を移動する | 即時 |
| S3 Standard-IA | たまにアクセスするデータ（月1回程度） | 即時（取り出し料金あり） |
| S3 One Zone-IA | 再作成できる、たまにアクセスするデータ（1 AZのみ） | 即時 |
| S3 Glacier Instant Retrieval | 年に数回アクセスするアーカイブ | ミリ秒単位 |
| S3 Glacier Flexible Retrieval | 年に数回、数分〜数時間の取り出しでよいアーカイブ | 数分〜数時間 |
| S3 Glacier Deep Archive | 長期保存で、取り出しは12時間程度でもよいデータ | 12時間程度 |
| S3 Express One Zone | 遅延に敏感で、頻繁にアクセスするデータ（1 AZ） | ミリ秒単位・高速 |

  - Standard-IAやGlacier系は、保管料が安い代わりに取り出し料金と最小保管期間（30日〜180日）がある。短期間で削除すると、かえって高くなる。ライフサイクルで「30日後にStandard-IAへ、90日後にGlacierへ、1年後に削除」のように、自動で移行・削除するのが定番。
- **バージョニングと保護**：バージョニングを有効にすると、同じキーの古い版も残る。誤って上書き・削除したときの戻し先になる。Object Lockは、一定期間の削除・上書きを禁止する（WORM：Write Once Read Many。コンプライアンスの証拠保全などに使う）。ライフサイクルと組み合わせて、古いバージョンの削除期限も決められる。
- **レプリケーションと公開制御**：クロスリージョンレプリケーション（CRR）は、別リージョンのバケットへ自動でコピーする（DR・低遅延読み取り）。同じリージョン内のレプリケーション（SRR）もある。公開の制御は、Block Public Access（アカウント・バケット単位で公開を止める）と、バケットポリシー・IAMポリシー・ACLで行う。試験では「公開バケットの事故を防ぐ」文脈で、Block Public AccessとSCPの組み合わせが出る。
- **アクセスと転送**：署名付きURL（Pre-signed URL）は、認証なしの相手に、期限付きで1オブジェクトへのアクセスを渡す。Transfer Accelerationは、エッジロケーション経由で遠方からのアップロードを速くする。マルチパートアップロードは、大きなファイルを分割して並列に上げる。S3 Selectは、CSV／JSONなどの中身をS3側で絞ってから取り出す（転送量を減らす）。S3 Object Lambdaは、取り出すときにデータを変換する。
- **暗号化**：SSE-S3（S3管理の鍵）、SSE-KMS（KMS管理の鍵、監査・鍵の管理が細かい）、SSE-C（自分で鍵を持ち込む）。バケットの既定の暗号化を設定しておくと、暗号化なしのPutを拒否するバケットポリシーと組み合わせて、暗号化漏れを防げる。Day 2のSCPの暗号化強制と同じ考え方。

## 3. 使い分け：DynamoDB／Aurora／S3（10分）

| 観点 | DynamoDB | Aurora／RDS | S3 |
|---|---|---|---|
| データの形 | キー・バリュー（アイテム） | 行と列（テーブル、JOIN可） | オブジェクト（ファイル） |
| 取り出し方 | キーで1件ずつ、クエリで範囲 | SQLで柔軟に検索・集計 | キーで1オブジェクトずつ |
| スケール | サーバーレスに伸びる | インスタンス・レプリカで伸ばす | 実質無制限 |
| トランザクション | 限定的（最大100アイテム） | 強い（ACID） | なし（オブジェクト単位） |
| 向く場面 | セッション、注文、IoT、キー単位の高速アクセス | 複雑な検索・集計・トランザクション | 静的ファイル、データレイク、バックアップ、アーカイブ |

- **試験の見分け方**：「キーで引く・ミリ秒・スケールが読めない」→ DynamoDB。「SQLで集計・JOIN・トランザクション」→ Aurora／RDS。「ファイルそのものを置く・静的配信・長期保存」→ S3。「大きなファイルを、アクセス頻度でコストを抑えながら置く」→ S3＋ライフサイクル。
- **組み合わせの定番**：S3に元データを置き、Lambdaで処理して、結果をDynamoDBに書く。週末ハンズオンがまさにこの形。S3が「置き場」、Lambdaが「処理」、DynamoDBが「結果の置き場」で、Step Functionsが「流れ」を担う。
- **コストの見方**：DynamoDBは、オンデマンドなら使った分だけ、プロビジョンドなら設定した容量分だけ課金される。S3は、保管量・リクエスト数・取り出し量で課金される。アクセス頻度に合わないストレージクラスを選ぶと、取り出し料金や最小保管期間で損をする。分野③（コスト最適化）の視点で、「アクセス頻度に合ったクラスを選ぶ」ことが問われる。

## 4. ミニ問題（15分、答えは下）

**Q1**：ユーザーごとのセッション情報を置きたい。キーで1件ずつ引き、レイテンシはミリ秒単位が要る。アクセスは不定期で、負荷の波が大きい。DynamoDBとAuroraのどちらを選ぶか。容量モードも含めて説明せよ。

**Q2**：注文テーブル（DynamoDB）で、パーティションキーを「注文日」にした。注文が特定の日に集中すると、何が起きるか。どう直すか。

**Q3**：ログファイルをS3に置きたい。直近30日はよく参照するが、それ以降は年に数回しか見ない。5年後に削除したい。ストレージクラスとライフサイクルをどう組むか。取り出し料金の落とし穴も含めて説明せよ。

### 答え・解説

- **A1**：DynamoDBを選ぶ。キーで1件ずつ引くアクセスで、ミリ秒のレイテンシが要るため。容量モードはオンデマンドにする。アクセスが不定期で負荷の波が大きいため、事前に容量を設定するプロビジョンドでは、波に合わせた設定が難しい。Auroraは、SQLでの柔軟な検索やトランザクションが必要な場合の選択肢で、この要件には合わない。セッションの有効期限管理にはTTLも使う。
- **A2**：ホットパーティションが起きる。注文日が同じ値のパーティションにアクセスが集中し、そのパーティションの上限（読み取り3,000 RCU／秒・書き込み1,000 WCU／秒、10 GB）に達してスロットルされる。直し方は、パーティションキーを分散させること。例：パーティションキー＝顧客ID（または注文ID）、ソートキー＝注文日時にする。日付で検索したい場合は、GSIで「注文日」をキーにしたインデックスを作る。パーティションキーは「アクセスが均等に散らばる値」を選ぶ。
- **A3**：最初はS3 Standardに置き、ライフサイクルで30日後にS3 Standard-IA（またはIntelligent-Tiering）へ移行し、90日後にS3 Glacier Flexible Retrievalへ移行し、5年後に削除（有効期限）する。アクセス頻度が読めないなら、Intelligent-Tieringに任せる手もある。落とし穴は、Glacier系の最小保管期間（Flexible Retrievalは90日、Deep Archiveは180日）と取り出し料金。短期間で削除・取り出すと、保管料の節約以上に取り出し料金がかかる。頻繁に取り出すデータはGlacier系に置かない。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「キーで引く＝DynamoDB／SQLで探す＝Aurora・RDS／ファイルを置く＝S3。アクセス頻度でストレージクラスを選ぶ」）。
- 週末ハンズオンの準備メモ（検証項目）：
  - [ ] S3バケットとDynamoDBテーブル（パーティションキー＝何にするか）を決めた。
  - [ ] Lambdaの処理が冪等になるか（条件付き書き込みを使うか）を確認した。
  - [ ] Step FunctionsはStandardを選ぶ理由（実行履歴が見やすい・ちょうど1回の実行）を言える。
  - [ ] 予算アラートが有効か確認した（`week1-hands-on-budget-setup.md`）。
- 片付け：ハンズオンで作ったリソースは、終わったら削除してCost Explorerで確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week3-kickoff.md`（金 11/27 は DynamoDB と S3、週末はサーバーレスパイプラインのハンズオン）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambdaの15分制限、VPC内Lambdaのネットワーク、VPCエンドポイント）
- Day 2 シート：`week3-day2-ecs-eks-fargate.md`（長時間・常駐はECS／Fargate）
- Day 3 シート：`week3-day3-stepfunctions-eventbridge-sqs-sns.md`（Step FunctionsのRetry／Catch、冪等性、SQS／SNS）
- Day 4 シート：`week3-day4-aurora-rds.md`（Aurora／RDS、Multi-AZとリードレプリカ、Serverless v2、Global Database）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（S3 → Step Functions → Lambda → DynamoDB の検証手順と片付けチェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Day 5 (Fri 11/27) Study Sheet: Designing DynamoDB and S3

Time: 60 minutes (review 10 min + concepts/execution model 25 min + choosing between services 10 min + questions 15 min). This sits at the intersection of Domain 1 (architecture design and implementation) and Domain 3 (cost optimization). It is the last weekday of Week 3, and also immediate preparation for the weekend (11/28–29) serverless pipeline hands-on (connecting S3 → Lambda → DynamoDB with Step Functions). Today's content will become the design decisions for that hands-on as-is.

## 0. Review: Connecting to Days 1–4 (10 min)

- Day 1 key points: Lambda runs for a maximum of 15 minutes and is event-driven. For a Lambda function inside a VPC to reach DynamoDB/S3, it needs either a NAT or a VPC endpoint (gateway type: for S3/DynamoDB). Using a VPC endpoint lets you reach S3/DynamoDB without going through the internet.
- Day 3 key points: Assume the same event may be delivered twice, and write the receiver to be idempotent. In DynamoDB, conditional writes (write only if the same key does not exist) are the star player for idempotency.
- Day 4 key points: If you need complex conditional searches or transactions, use Aurora/RDS. Today we make concrete the contrast: DynamoDB when you fetch items one at a time by key and the read scale is unpredictable.
- Today's keywords are "key design (partition key)," "access patterns," and "storage classes." On the exam, "where to put it" and "how to retrieve it" are asked as a set.

## 1. DynamoDB: A Managed Key-Value NoSQL Database (15 min)

DynamoDB is a serverless NoSQL database that excels at access patterns that fetch items one at a time by key. Once you create a table, you can use it without pre-provisioning capacity (with on-demand), and latency on the order of single-digit milliseconds is the guideline. The schema is flexible, and attributes may differ from item to item.

- **Key design is everything**: The partition key (hash key) determines which partition data goes into. Adding a sort key (range key) orders items by sort key within the same partition key. Example: In an orders table with partition key = customer ID and sort key = order date/time, "fetch a given customer's orders in date/time order" is fast. Conversely, if you concentrate the partition key on a single value, only that partition gets hot (a hot partition). A partition has a maximum of 10 GB, with guideline limits of 3,000 RCU/sec for reads and 1,000 WCU/sec for writes; exceeding them causes throttling. Choosing a key that does not skew access is the first step in DynamoDB design.
- **Capacity modes**: On-demand is billed per request and requires no advance capacity setting. It suits workloads with large, hard-to-predict load swings. Provisioned sets RCU/WCU in advance and scales them up and down with auto scaling. It suits steady loads where you want to keep costs down. One RCU is "one strongly consistent read of 4 KB per second" (8 KB for eventually consistent), and one WCU is "one write of 1 KB per second."
- **Indexes**: A global secondary index (GSI) lets you search with a different partition key/sort key from the base table. Up to 20. Eventually consistent only, and you can choose which attributes to project. A local secondary index (LSI) uses the same partition key with a different sort key; up to 5, and they can only be created when the table is created. There is also a limit that data with the same partition key value totals at most 10 GB. On the exam, "the difference between GSI and LSI (when they are created, keys, limits)" is often asked.
- **Useful features**: DynamoDB Streams is a change log that retains table changes for 24 hours. Connect it to Lambda to run separate processing triggered by a write. TTL automatically deletes items after a specified time (used for cleaning up sessions and temporary data). Conditional writes are operations with conditions such as "write if the same key does not exist" or "update if the version matches," and they serve as building blocks for idempotency and optimistic locking. Transactions make reads/writes of multiple items succeed or fail together (up to 100 items).
- **Global tables and backup**: Global tables place the same table in multiple Regions, and you can read and write from any Region (multi-active). PITR (point-in-time recovery) can restore to any point within 35 days. On-demand backup takes a full backup at any timing. DAX is an in-memory cache placed in front of DynamoDB that speeds reads to microsecond levels. Writes go through DAX to DynamoDB (write-through).
- **How to tell on the exam**: "Fetch items one at a time by key," "millisecond latency," "unpredictable scale," "flexibly schematized data such as sessions, orders, and IoT data" → DynamoDB. "Complex joins (JOIN)," "aggregation queries," "strong transactions" → Aurora/RDS.

## 2. S3: Designing Object Storage (10 min)

S3 is storage that places objects (file + metadata) in buckets. Capacity is effectively unlimited; one object is up to 5 TB, and a single PUT is up to 5 GB (larger than that requires multipart upload). Uses are broad: static sites, data lakes, backups, and archives.

- **Storage classes (an exam mountain)**: Choose by access frequency, retrieval time, and cost.

| Storage class | Suitable scenario | Retrieval |
|---|---|---|
| S3 Standard | Frequently accessed data | Immediate |
| S3 Intelligent-Tiering | Data whose access frequency is unpredictable; automatically moves between tiers | Immediate |
| S3 Standard-IA | Infrequently accessed data (about once a month) | Immediate (retrieval fee applies) |
| S3 One Zone-IA | Re-creatable, infrequently accessed data (single AZ only) | Immediate |
| S3 Glacier Instant Retrieval | Archives accessed a few times a year | Milliseconds |
| S3 Glacier Flexible Retrieval | Archives accessed a few times a year where retrieval taking minutes to hours is acceptable | Minutes to hours |
| S3 Glacier Deep Archive | Long-term storage where retrieval taking about 12 hours is acceptable | About 12 hours |
| S3 Express One Zone | Latency-sensitive, frequently accessed data (single AZ) | Milliseconds, high speed |

  - Standard-IA and the Glacier family have cheap storage fees but in exchange have retrieval fees and minimum storage durations (30 to 180 days). Deleting after a short period ends up costing more. The standard pattern is to use lifecycle rules to automatically transition and delete, e.g., "to Standard-IA after 30 days, to Glacier after 90 days, delete after 1 year."
- **Versioning and protection**: Enabling versioning keeps old versions of the same key. They become the restore point if you accidentally overwrite or delete. Object Lock prohibits deletion/overwrite for a set period (WORM: Write Once Read Many; used for compliance evidence preservation, etc.). Combined with lifecycle rules, you can also set deletion deadlines for old versions.
- **Replication and public-access control**: Cross-Region Replication (CRR) automatically copies to a bucket in another Region (DR, low-latency reads). There is also replication within the same Region (SRR). Public access is controlled with Block Public Access (stopping public access at the account/bucket level) and bucket policies, IAM policies, and ACLs. On the exam, the combination of Block Public Access and SCPs appears in the context of "preventing public bucket accidents."
- **Access and transfer**: A pre-signed URL hands access to one object, with an expiry, to a party without authentication. Transfer Acceleration speeds uploads from far away via edge locations. Multipart upload splits a large file and uploads it in parallel. S3 Select filters the contents of CSV/JSON, etc., on the S3 side before retrieval (reducing transfer volume). S3 Object Lambda transforms data at retrieval time.
- **Encryption**: SSE-S3 (S3-managed keys), SSE-KMS (KMS-managed keys, finer auditing and key management), SSE-C (you bring your own keys). Setting the bucket's default encryption and combining it with a bucket policy that denies unencrypted Puts prevents missed encryption. This is the same idea as the SCP encryption enforcement from Day 2.

## 3. Choosing Between DynamoDB / Aurora / S3 (10 min)

| Aspect | DynamoDB | Aurora/RDS | S3 |
|---|---|---|---|
| Data shape | Key-value (items) | Rows and columns (tables, JOIN possible) | Objects (files) |
| How you retrieve | One item at a time by key, ranges via query | Flexible search and aggregation with SQL | One object at a time by key |
| Scale | Scales serverlessly | Scales with instances/replicas | Effectively unlimited |
| Transactions | Limited (up to 100 items) | Strong (ACID) | None (per object) |
| Suitable scenarios | Sessions, orders, IoT, fast per-key access | Complex search, aggregation, transactions | Static files, data lakes, backups, archives |

- **How to tell on the exam**: "Fetch by key, milliseconds, unpredictable scale" → DynamoDB. "Aggregate/JOIN/transact with SQL" → Aurora/RDS. "Store the file itself, static delivery, long-term storage" → S3. "Store large files while keeping costs down according to access frequency" → S3 + lifecycle.
- **Standard combination**: Put the source data in S3, process it with Lambda, and write the results to DynamoDB. The weekend hands-on is exactly this shape. S3 is the "storage place," Lambda is the "processing," DynamoDB is the "results storage place," and Step Functions handles the "flow."
- **How to view cost**: DynamoDB is billed only for what you use with on-demand, or for the capacity you set with provisioned. S3 is billed by storage volume, number of requests, and retrieval volume. Choosing a storage class that does not match the access frequency loses money through retrieval fees and minimum storage durations. From the Domain 3 (cost optimization) viewpoint, "choosing a class that matches access frequency" is what is asked.

## 4. Mini Questions (15 min, answers below)

**Q1**: You want to store per-user session information. You fetch items one at a time by key, and millisecond-level latency is required. Access is irregular with large load swings. Which do you choose, DynamoDB or Aurora? Explain including the capacity mode.

**Q2**: In an orders table (DynamoDB), you set the partition key to "order date." If orders concentrate on a particular day, what happens? How do you fix it?

**Q3**: You want to store log files in S3. For the most recent 30 days they are referenced often, but after that only a few times a year. You want to delete them after 5 years. How do you combine storage classes and lifecycle rules? Explain including the retrieval-fee pitfall.

### Answers and Explanations

- **A1**: Choose DynamoDB, because the access pattern fetches items one at a time by key and millisecond latency is required. Use on-demand for the capacity mode. Because access is irregular with large load swings, provisioned—which sets capacity in advance—makes it hard to set capacity matching the swings. Aurora is the choice when flexible SQL search or transactions are needed, and does not fit this requirement. Also use TTL for session expiry management.
- **A2**: A hot partition occurs. Access concentrates on the partition with the same order-date value, hitting that partition's limits (3,000 RCU/sec reads, 1,000 WCU/sec writes, 10 GB) and causing throttling. The fix is to distribute the partition key. Example: partition key = customer ID (or order ID), sort key = order date/time. If you want to search by date, create an index with a GSI keyed on "order date." Choose a partition key value over which "access spreads evenly."
- **A3**: Start in S3 Standard, use lifecycle rules to transition to S3 Standard-IA (or Intelligent-Tiering) after 30 days, transition to S3 Glacier Flexible Retrieval after 90 days, and delete (expire) after 5 years. If access frequency is unpredictable, you could also leave it to Intelligent-Tiering. The pitfall is the Glacier family's minimum storage durations (90 days for Flexible Retrieval, 180 days for Deep Archive) and retrieval fees. Deleting or retrieving after a short period costs more in retrieval fees than the storage savings. Do not put frequently retrieved data in the Glacier family.

## 5. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (example: "Fetch by key = DynamoDB / search with SQL = Aurora/RDS / store files = S3. Choose the storage class by access frequency").
- Weekend hands-on preparation notes (verification items):
  - [ ] Decided the S3 bucket and DynamoDB table (what the partition key will be).
  - [ ] Confirmed whether the Lambda processing will be idempotent (whether to use conditional writes).
  - [ ] Can state the reason for choosing Step Functions Standard (execution history is easy to see, exactly-once execution).
  - [ ] Confirmed that the budget alert is enabled (`week1-hands-on-budget-setup.md`).
- Cleanup: Delete resources created in the hands-on when finished and confirm in Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week3-kickoff.md` (Fri 11/27 is DynamoDB and S3; the weekend is the serverless pipeline hands-on)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, networking for Lambda in a VPC, VPC endpoints)
- Day 2 sheet: `week3-day2-ecs-eks-fargate.md` (long-running/always-on workloads go to ECS/Fargate)
- Day 3 sheet: `week3-day3-stepfunctions-eventbridge-sqs-sns.md` (Step Functions Retry/Catch, idempotency, SQS/SNS)
- Day 4 sheet: `week3-day4-aurora-rds.md` (Aurora/RDS, Multi-AZ and read replicas, Serverless v2, Global Database)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (verification steps and cleanup checklist for S3 → Step Functions → Lambda → DynamoDB)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD; the SAA 50% voucher expiry has not been reported. Domain scores from the diagnostic test have also not been reported, so we are proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
