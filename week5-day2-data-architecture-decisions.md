<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第5週 Day 2（火 12/8）学習シート：データアーキテクチャの意思決定

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野③（コスト最適化）の統合。第3週 Day 4〜5 で学んだ Aurora／RDS、DynamoDB、S3 を「どれを選ぶか」の判断フローに落とし込む回で、新しいサービスを覚える回ではない。週末（12/12〜13）の分野①②総仕上げでは、今日の判断フローがそのままチェックポイント3問目（毎秒10万件の書き込み）の答えになる。

## 0. 復習：第3週 Day 4〜5 とのつなぎ（10分）

- Day 4の要点：Aurora／RDS は「SQLで柔軟に検索・集計・トランザクション」。Multi-AZ は「止まらないこと」、リードレプリカは「速く読むこと」、Serverless v2 は「負荷に合わせること」、Global Database は「別リージョンからの低遅延な読み取り＋DR」。
- Day 5の要点：DynamoDB は「キーで1件ずつ引く・ミリ秒・スケールが読めない」。S3 は「ファイルを置く・静的配信・長期保存」で、ストレージクラスはアクセス頻度で選ぶ。
- 昨日の Day 1 の要点：分離するのは「責任と blast radius」、共有するのは「重い基盤」。データも同じで、分けるのは「アクセスパターン」、共有するのは「キャッシュと読み取り経路」である。
- 今日の覚え方の芯は「**まずアクセスパターンを聞く。サービス名から入らない**」。試験の問題文は、サービスの名前ではなく「毎秒何件」「どこから読む」「書き込み直後に読むか」「どれくらい古くてよいか」という条件で出る。条件を4つに分解できれば、選ぶサービスはほぼ決まる。

## 1. 判断フロー：4つの問い（15分）

データストアを選ぶとき、順番に聞く4つの問い。

- **Q1：データの形は？** 行と列で、JOIN・集計・複雑な条件検索が要る → Aurora／RDS。キー・バリューで、1件ずつ引く → DynamoDB。ファイルそのもの（画像・動画・ログ・バックアップ）→ S3。形が決まれば、候補は1〜2つに絞れる。
- **Q2：アクセスパターンは？** 「キーで1件ずつ、ミリ秒で」→ DynamoDB。「SQLで柔軟に探す」→ Aurora／RDS。「頻繁に読む静的ファイル」→ S3＋CloudFront。「書き込みが毎秒10万件」→ DynamoDB（Aurora の単一ライターでは頭打ちになりやすい）。「読み取りが圧倒的に多く、書き込みは少ない」→ リードレプリカかキャッシュを足す。
- **Q3：一貫性は？** 書き込み直後の読み取りで、古い値が見えてはいけない（強い一貫性）→ ライターに読ませるか、DynamoDB の強整合性読み取りを使う。多少の遅れが許せる（結果整合性）→ リードレプリカ、グローバルテーブル、キャッシュが使える。リードレプリカのラグ、グローバルテーブルのレプリケーション遅延、キャッシュの陳腐化は、すべて「古い値が見える」ことの言い換えである。
- **Q4：スケールとコストは？** 負荷の波が大きく読めない → DynamoDB オンデマンド、Aurora Serverless v2、S3（実質無制限）。定常的な負荷でコストを抑えたい → DynamoDB プロビジョンド、Aurora プロビジョニング。アクセス頻度が読めない長期保存 → S3 Intelligent-Tiering。試験では「安い＝正解」ではなく、「要件に合った最小構成」を選ぶ（分野③）。

| 観点 | DynamoDB | Aurora／RDS | S3 |
|---|---|---|---|
| データの形 | キー・バリュー（アイテム） | 行と列（JOIN・集計可） | オブジェクト（ファイル） |
| 取り出し方 | キーで1件ずつ、クエリで範囲 | SQLで柔軟に検索・集計 | キーで1オブジェクトずつ |
| 書き込みスケール | 毎秒10万件級も可能（パーティション分散が前提） | ライター1台が上限になりやすい | 実質無制限（PUTの並列化はクライアント側） |
| 一貫性 | 結果整合性が既定、強整合性読み取りも選べる | ライター経由なら強い一貫性、レプリカは結果整合性 | 強い一貫性（読み書きとも、2020年12月以降） |
| 向く場面 | セッション、注文、IoT、キー単位の高速アクセス | 複雑な検索・集計・トランザクション | 静的ファイル、データレイク、バックアップ、アーカイブ |

- **試験の見分け方**：「キーで引く・ミリ秒・スケールが読めない」→ DynamoDB。「SQLで集計・JOIN・トランザクション」→ Aurora／RDS。「ファイルそのものを置く」→ S3。「毎秒10万件の書き込み」→ DynamoDB で、パーティションキーを分散させること（第3週 Day 5 の Q2：パーティションキーを「注文日」にするとホットパーティションになる）。

## 2. マルチリージョン：読み取りの場所と、書き込みの場所（10分）

データが1リージョンだけでは、「別リージョンから速く読みたい」「リージョン障害に備えたい」が満たせない。3つのサービスのマルチリージョンは、役割が違う。

- **Aurora Global Database**：プライマリリージョンのライターに加え、最大5つのセカンダリリージョンに読み取り専用クラスターを置く。クロスリージョンのレプリケーション遅延は通常1秒未満で、セカンダリは1分未満でライターに昇格できる。用途は、別リージョンからの低遅延な読み取りと、リージョン障害時の DR。書き込みはプライマリリージョンのライター1か所に集まる（シングルライター）。
- **DynamoDB グローバルテーブル**：複数リージョンに同じテーブルを置き、どのリージョンからも読み書きできる（マルチアクティブ）。既定では結果整合性で、競合した書き込みは最終書き込み優先（last-writer-wins）で解決される。用途は、複数リージョンから書き込みたいグローバルなアプリ（例：世界中のユーザーのセッション・プロファイル）。書き込みが1リージョンに集まるなら、Aurora Global Database の方が一貫性の整理がしやすい。
- **S3 のマルチリージョン**：クロスリージョンレプリケーション（CRR）で、別リージョンのバケットへ自動でコピーする（DR・低遅延読み取り）。マルチリージョンアクセスポイントは、1つのグローバルなエンドポイントで、最も遅延の低いリージョンのバケットに自動で振り分ける。用途は、静的コンテンツのグローバル配信（CloudFront と組み合わせることも多い）と、リージョン障害時の読み取り継続。
- **3つの使い分け**：「別リージョンから速く読みたい・DR」だけなら Aurora Global Database（リレーショナル）か CRR（S3）。「複数リージョンから書き込みたい」なら DynamoDB グローバルテーブル。書き込みを1か所に集められるなら、マルチアクティブにしない方が、一貫性とコストの整理が楽になる。

| 方法 | 書き込み | 読み取り | 向く場面 |
|---|---|---|---|
| Aurora Global Database | プライマリ1か所 | セカンダリは読み取り専用（通常1秒未満の遅延） | 別リージョンからの低遅延読み取り＋DR |
| DynamoDB グローバルテーブル | どのリージョンからも可（マルチアクティブ） | どのリージョンからも可 | 複数リージョンから書き込むグローバルアプリ |
| S3 CRR＋マルチリージョンアクセスポイント | 元バケット1か所（コピー先へ自動複製） | 最も遅延の低いリージョンから | 静的コンテンツのグローバル配信＋DR |

## 3. キャッシュ：読み取りを速くする、古い値と引き換えに（10分）

読み取りが重いとき、DB を大きくする前にキャッシュを考える。キャッシュは「速さ」と「古い値が見えること」のトレードオフである。

- **ElastiCache（Redis／Memcached）**：DB の前段に置くインメモリキャッシュ。よく読まれるデータをメモリに載せ、DB への読み取りを減らす。Redis はデータ構造（文字列・ハッシュ・リスト・ソート済みセット）や Pub/Sub が使え、セッション管理やランキングにも向く。Memcached はシンプルなキー・バリュー。試験では「読み取りが重い・レイテンシを下げたい」→ ElastiCache、という出方をする。
- **DAX（DynamoDB Accelerator）**：DynamoDB 専用のインメモリキャッシュ。読み取りをマイクロ秒単位まで速くする。書き込みは DAX を通して DynamoDB へ行く（ライトスルー）ため、書き込み側の一貫性は保たれる。用途は、DynamoDB の読み取りレイテンシをさらに下げたいとき。DynamoDB 以外の DB には使えない。
- **CloudFront**：S3 の静的コンテンツや、オリジン（S3／ALB など）の前段に置く CDN。エッジロケーションでキャッシュし、世界中からの読み取りを速くする。動的コンテンツはキャッシュしない（TTL を短くするか、キャッシュしない設定にする）。
- **キャッシュの考え方**：キャッシュアサイド（アプリがキャッシュになければ DB から読んでキャッシュに入れる）が基本形。TTL（有効期限）を決めることが、陳腐化の管理そのものである。TTL が長いほど DB の負荷は下がるが、古い値が見える時間も長くなる。「書き込み直後の読み取りで古い値が見えてはいけない」場面では、キャッシュを使わないか、書き込み時にキャッシュを無効化する。キャッシュは「速くする仕組み」であって、「正しさを保つ仕組み」ではない。

## 4. ミニ問題（15分、答えは下）

**Q1**：毎秒10万件の書き込みがあるワークロードのデータストアを選ぶ。Aurora、DynamoDB、S3 のどれを選び、どれを選ばないか。アクセスパターンと一貫性・コストの観点から説明せよ。（第5週キックオフのチェックポイント3問目と同じ問題）

**Q2**：世界中のユーザーが使うアプリで、東京・フランクフルト・バージニアの3リージョンから書き込みたい。ユーザープロファイルはキーで1件ずつ引く。Aurora Global Database と DynamoDB グローバルテーブルのどちらを選ぶか。理由とともに説明せよ。

**Q3**：人気商品のページを、毎秒数万件の読み取りで表示したい。商品情報は1日に数回しか変わらない。DynamoDB から直接読む構成と、ElastiCache を前段に置く構成のどちらを選ぶか。古い値が見えるリスクと、どう管理するかも含めて説明せよ。

### 答え・解説

- **A1**：**DynamoDB** を選ぶ。キーで1件ずつ書くアクセスで、パーティションを分散させれば毎秒10万件級の書き込みにスケールする。容量モードはオンデマンドにする（負荷の波が大きく、事前の容量設定が難しいため）。Aurora は選ばない。ライターが1台で、書き込みのスケールが頭打ちになりやすい。S3 も選ばない。オブジェクト単位の置き場で、毎秒10万件の小さな書き込み・読み取りのデータストアには向かない（S3 は静的ファイルやデータレイクの置き場）。ただし、パーティションキーの選び方が肝心で、書き込みが1つの値に集中するキー（例：注文日）ではホットパーティションでスロットルされる。書き込みを均等に散らすキー（例：注文ID・顧客ID）を選ぶ。コストは、オンデマンドなら使った分だけだが、書き込み量が多いほど課金も増えるため、不要な書き込み（重複イベントの再処理など）は冪等性で抑える（第3週 Day 3）。
- **A2**：**DynamoDB グローバルテーブル**を選ぶ。3リージョンすべてから書き込みたいため、シングルライターの Aurora Global Database では、書き込みがプライマリリージョンに集まり、遠いリージョンからの書き込みレイテンシが大きくなる。グローバルテーブルなら、どのリージョンからも読み書きでき、ユーザーは最寄りのリージョンに書ける。代償は一貫性で、既定では結果整合性になり、競合した書き込みは最終書き込み優先で解決される。ユーザープロファイルのように「キーで1件ずつ引く」アクセスなら、DynamoDB の形にも合う。Aurora Global Database は、書き込みが1リージョンに集まる場合（例：本社システムの注文DBを、別リージョンから読む・DR に備える）の選択肢である。
- **A3**：**ElastiCache を前段に置く**構成を選ぶ。商品情報は1日に数回しか変わらないため、TTL を例えば数分〜1時間に設定すれば、ほとんどの読み取りをキャッシュでさばけ、DynamoDB への読み取りを大幅に減らせる。古い値が見えるリスクは、TTL のあいだ古い商品情報（価格・在庫）が表示されることである。管理方法は、① TTL を短めに設定して、古い値が見える時間を区切る、② 商品情報の更新時にキャッシュを無効化（または上書き）して、更新直後から新しい値を出す、のどちらか、または両方である。DynamoDB から直接読む構成は、書き込み直後の読み取りで正しい値が要る場面（例：注文直後の確認画面）の選択肢で、毎秒数万件の読み取りを全部 DB で受けるのはコストもレイテンシも不利になる。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「まずアクセスパターンを聞く／書き込みは1か所か、複数リージョンかで分ける／キャッシュは速さと古さの交換」）。
- 週末の総仕上げに向けたメモ：今日の Q1〜Q3 は、キックオフのチェックポイント3問目と、Day 1 の Q1〜Q3 と重なる。答えを見ずに言えるか、週末に確認する。特に Q1（毎秒10万件の書き込み）は、チェックポイントの口頭再現でそのまま出る。
- 明日（水 12/9）はコンピュートの意思決定（Lambda／ECS・EKS／EC2の選び方）。第3週 Day 1〜3 の内容を、判断フローに落とし込む。今日の「まずアクセスパターンを聞く」と同じで、明日は「まず実行の形（イベント駆動か、常駐か）を聞く」。

## 関連

- 週次プラン：`week5-kickoff.md`（火 12/8 はデータアーキテクチャの意思決定、水 12/9 はコンピュートの意思決定、週末は分野①②の総仕上げ）
- Day 1 シート：`week5-day1-multi-account-network.md`（マルチアカウント＋ネットワークの統合設計、分離と共有の判断軸）
- Day 4 シート：`week3-day4-aurora-rds.md`（Aurora／RDS、Multi-AZとリードレプリカ、Serverless v2、Global Database）
- Day 5 シート：`week3-day5-dynamodb-s3.md`（DynamoDBのキー設計・容量モード・GSI／LSI、S3のストレージクラスとライフサイクル）
- Day 3 シート：`week3-day3-stepfunctions-eventbridge-sqs-sns.md`（冪等性、条件付き書き込み）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 5 Day 2 (Tue 12/8) Study Sheet: Data Architecture Decisions

Time: 60 minutes (review 10 min + concepts / execution model 25 min + choosing between options 10 min + questions 15 min). Integration of Domain 1 (architecture design and implementation) and Domain 3 (cost optimization). This session turns Aurora / RDS, DynamoDB, and S3, covered in Week 3 Day 4-5, into a decision flow for "which one to choose"; it is not a session for memorizing new services. In the weekend (12/12-13) wrap-up of Domains 1 and 2, today's decision flow becomes the answer to checkpoint question 3 (100,000 writes per second) as-is.

## 0. Review: Connecting to Week 3 Day 4-5 (10 min)

- Day 4 key points: Aurora / RDS is for "flexible search, aggregation, and transactions with SQL." Multi-AZ is about "not going down," read replicas are about "reading fast," Serverless v2 is about "matching the load," and Global Database is about "low-latency reads from another region + DR."
- Day 5 key points: DynamoDB is for "fetching one item at a time by key, in milliseconds, with unpredictable scale." S3 is for "storing files, static delivery, and long-term storage," and you choose the storage class by access frequency.
- Yesterday's Day 1 key points: what you separate is "responsibility and blast radius," and what you share is "heavy infrastructure." Data is the same: what you separate is "access patterns," and what you share is "caches and read paths."
- The core of today's memorization is "**Ask about the access pattern first. Don't start from the service name**." Exam questions are presented not by service name but by conditions: "how many requests per second," "where do you read from," "do you read right after writing," and "how stale is acceptable." If you can break the conditions down into four, the service to choose is almost decided.

## 1. Decision Flow: Four Questions (15 min)

Four questions to ask in order when choosing a data store.

- **Q1: What is the shape of the data?** Rows and columns, needing JOINs, aggregation, and complex conditional search → Aurora / RDS. Key-value, fetching one item at a time → DynamoDB. The file itself (images, videos, logs, backups) → S3. Once the shape is decided, the candidates narrow to one or two.
- **Q2: What is the access pattern?** "One item at a time by key, in milliseconds" → DynamoDB. "Search flexibly with SQL" → Aurora / RDS. "Frequently read static files" → S3 + CloudFront. "100,000 writes per second" → DynamoDB (a single Aurora writer tends to hit a ceiling). "Reads overwhelmingly outnumber writes" → add read replicas or a cache.
- **Q3: What about consistency?** If a read right after a write must not see a stale value (strong consistency) → have the writer serve the read, or use DynamoDB strongly consistent reads. If some delay is acceptable (eventual consistency) → read replicas, global tables, and caches are available. Read replica lag, global table replication delay, and cache staleness are all just other ways of saying "you may see a stale value."
- **Q4: What about scale and cost?** Large, unpredictable load swings → DynamoDB on-demand, Aurora Serverless v2, S3 (effectively unlimited). Steady load where you want to keep costs down → DynamoDB provisioned, Aurora provisioned. Long-term storage with unpredictable access frequency → S3 Intelligent-Tiering. On the exam, the answer is not "cheap = correct"; choose "the smallest configuration that meets the requirements" (Domain 3).

| Aspect | DynamoDB | Aurora / RDS | S3 |
|---|---|---|---|
| Data shape | Key-value (items) | Rows and columns (JOINs and aggregation possible) | Objects (files) |
| How you retrieve | One item at a time by key, ranges by query | Flexible search and aggregation with SQL | One object at a time by key |
| Write scale | 100,000 writes per second class is possible (partition distribution is a prerequisite) | A single writer tends to become the ceiling | Effectively unlimited (parallelizing PUTs is on the client side) |
| Consistency | Eventual consistency by default; strongly consistent reads also selectable | Strong consistency via the writer; replicas are eventually consistent | Strong consistency (both reads and writes, since December 2020) |
| Good fit | Sessions, orders, IoT, high-speed key-based access | Complex search, aggregation, transactions | Static files, data lakes, backups, archives |

- **How to tell them apart on the exam**: "Fetch by key, milliseconds, unpredictable scale" → DynamoDB. "Aggregation, JOINs, and transactions with SQL" → Aurora / RDS. "Store the file itself" → S3. "100,000 writes per second" → DynamoDB, and distribute the partition key (Week 3 Day 5 Q2: using "order date" as the partition key creates a hot partition).

## 2. Multi-Region: Where You Read, and Where You Write (10 min)

With data in only one region, you cannot satisfy "read fast from another region" or "prepare for a regional failure." The three services' multi-region features have different roles.

- **Aurora Global Database**: In addition to the writer in the primary region, you place read-only clusters in up to 5 secondary regions. Cross-region replication lag is typically under 1 second, and a secondary can be promoted to writer in under 1 minute. Use cases are low-latency reads from another region and DR in case of a regional failure. Writes converge on the single writer in the primary region (single writer).
- **DynamoDB global tables**: The same table is placed in multiple regions, and you can read and write from any region (multi-active). By default it is eventually consistent, and conflicting writes are resolved by last-writer-wins. The use case is global apps that need to write from multiple regions (for example, sessions and profiles of users around the world). If writes converge on one region, Aurora Global Database makes consistency easier to reason about.
- **S3 multi-region**: Cross-Region Replication (CRR) automatically copies to a bucket in another region (DR and low-latency reads). Multi-Region Access Points use a single global endpoint and automatically route to the bucket in the region with the lowest latency. Use cases are global delivery of static content (often combined with CloudFront) and continuing reads during a regional failure.
- **Choosing among the three**: If you only need "fast reads from another region + DR," use Aurora Global Database (relational) or CRR (S3). If you need to "write from multiple regions," use DynamoDB global tables. If writes can converge on one place, not going multi-active makes consistency and cost easier to reason about.

| Method | Writes | Reads | Good fit |
|---|---|---|---|
| Aurora Global Database | One place, the primary | Secondaries are read-only (typically under 1 second of lag) | Low-latency reads from another region + DR |
| DynamoDB global tables | From any region (multi-active) | From any region | Global apps that write from multiple regions |
| S3 CRR + Multi-Region Access Points | One place, the source bucket (automatically replicated to the destination) | From the region with the lowest latency | Global delivery of static content + DR |

## 3. Caching: Faster Reads in Exchange for Stale Values (10 min)

When reads are heavy, think about a cache before making the DB bigger. A cache is a trade-off between "speed" and "seeing stale values."

- **ElastiCache (Redis / Memcached)**: An in-memory cache placed in front of the DB. Frequently read data is loaded into memory to reduce reads against the DB. Redis supports data structures (strings, hashes, lists, sorted sets) and Pub/Sub, and also fits session management and rankings. Memcached is simple key-value. On the exam, it shows up as "reads are heavy, want to lower latency" → ElastiCache.
- **DAX (DynamoDB Accelerator)**: An in-memory cache dedicated to DynamoDB. It speeds reads up to the microsecond level. Writes go through DAX to DynamoDB (write-through), so consistency on the write side is maintained. The use case is when you want to lower DynamoDB read latency further. It cannot be used with DBs other than DynamoDB.
- **CloudFront**: A CDN placed in front of S3 static content or an origin (S3 / ALB, etc.). It caches at edge locations and speeds up reads from around the world. Dynamic content is not cached (shorten the TTL or configure it not to cache).
- **How to think about caching**: Cache-aside (if it is not in the cache, the app reads from the DB and puts it in the cache) is the basic form. Deciding the TTL (time to live) is itself the management of staleness. The longer the TTL, the lower the DB load, but the longer stale values may be visible. In situations where "a read right after a write must not see a stale value," either don't use a cache or invalidate the cache at write time. A cache is "a mechanism for speed," not "a mechanism for correctness."

## 4. Mini-Questions (15 min, answers below)

**Q1**: Choose a data store for a workload with 100,000 writes per second. Which of Aurora, DynamoDB, and S3 do you choose, and which do you not choose? Explain from the perspectives of access pattern, consistency, and cost. (The same question as checkpoint question 3 in the Week 5 kickoff)

**Q2**: In an app used by users around the world, you want to write from three regions: Tokyo, Frankfurt, and Virginia. User profiles are fetched one at a time by key. Which do you choose, Aurora Global Database or DynamoDB global tables? Explain with your reasoning.

**Q3**: You want to display a popular product page with tens of thousands of reads per second. Product information changes only a few times a day. Which do you choose, reading directly from DynamoDB or placing ElastiCache in front? Explain, including the risk of seeing stale values and how to manage it.

### Answers and Explanations

- **A1**: Choose **DynamoDB**. The access pattern is writing one item at a time by key, and if partitions are distributed, it scales to the 100,000 writes per second class. Use on-demand capacity mode (load swings are large and setting capacity in advance is difficult). Do not choose Aurora: it has a single writer, and write scale tends to hit a ceiling. Do not choose S3 either: it is a place for object-level storage and does not fit a data store with 100,000 small writes and reads per second (S3 is a place for static files and data lakes). However, the choice of partition key is crucial: with a key where writes concentrate on a single value (for example, order date), a hot partition will throttle you. Choose a key that spreads writes evenly (for example, order ID or customer ID). On cost, on-demand charges only for what you use, but the more you write, the more you are charged, so suppress unnecessary writes (such as reprocessing duplicate events) with idempotency (Week 3 Day 3).
- **A2**: Choose **DynamoDB global tables**. Because you want to write from all three regions, with the single-writer Aurora Global Database, writes converge on the primary region and write latency from distant regions becomes large. With global tables, you can read and write from any region, and users can write to the nearest region. The price is consistency: by default it is eventually consistent, and conflicting writes are resolved by last-writer-wins. If the access pattern is "fetch one item at a time by key," as with user profiles, it also fits DynamoDB's shape. Aurora Global Database is the option when writes converge on one region (for example, reading a headquarters system's order DB from another region and preparing for DR).
- **A3**: Choose the configuration with **ElastiCache in front**. Product information changes only a few times a day, so if you set the TTL to, say, a few minutes to one hour, most reads can be served from the cache, greatly reducing reads against DynamoDB. The risk of seeing stale values is that old product information (price and inventory) is displayed during the TTL. Management methods are: (1) set a shorter TTL to bound the time stale values are visible, and (2) invalidate (or overwrite) the cache when product information is updated, so new values appear right after the update — either one, or both. Reading directly from DynamoDB is the option for situations where a read right after a write needs the correct value (for example, a confirmation screen right after ordering); serving tens of thousands of reads per second entirely from the DB is disadvantageous in both cost and latency.

## 5. Review Memo (remaining time)

- Write today's three-line summary in your own words (for example: "Ask about the access pattern first / separate by whether writes go to one place or multiple regions / a cache is an exchange of speed for staleness").
- Memo for the weekend wrap-up: today's Q1-Q3 overlap with checkpoint question 3 in the kickoff and with Day 1 Q1-Q3. Check over the weekend whether you can say them without looking at the answers. Q1 in particular (100,000 writes per second) comes up as-is in the checkpoint oral recitation.
- Tomorrow (Wed 12/9) is compute decisions (how to choose among Lambda / ECS and EKS / EC2). It turns the Week 3 Day 1-3 content into a decision flow. Just as today was "ask about the access pattern first," tomorrow is "ask about the shape of execution first (event-driven or always-on)."

## Related

- Weekly plan: `week5-kickoff.md` (Tue 12/8 is data architecture decisions, Wed 12/9 is compute decisions, and the weekend is the Domains 1 and 2 wrap-up)
- Day 1 sheet: `week5-day1-multi-account-network.md` (integrated design of multi-account + network, the decision axis of separation and sharing)
- Day 4 sheet: `week3-day4-aurora-rds.md` (Aurora / RDS, Multi-AZ and read replicas, Serverless v2, Global Database)
- Day 5 sheet: `week3-day5-dynamodb-s3.md` (DynamoDB key design, capacity modes, GSI / LSI, S3 storage classes and lifecycle)
- Day 3 sheet: `week3-day3-stepfunctions-eventbridge-sqs-sns.md` (idempotency, conditional writes)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before hands-on work, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking time). Exam fee 300 USD, SAA 50% voucher expiry unreported. Diagnostic test scores by domain are also unreported, so we are proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
