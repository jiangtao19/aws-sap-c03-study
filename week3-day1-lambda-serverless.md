<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 Day 1（月 11/23・勤労感謝の日）学習シート：Lambda／サーバーレスの基礎

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）。第3週の土台で、週末（11/28〜29）のサーバーレスパイプライン・ハンズオン（S3 → Lambda → DynamoDB を Step Functions でつなぐ）の予習にもなる。今日は祝日のため、時間が取れれば60分＋ハンズオン予習のメモまで進めてよい。

## 0. 復習：Week 2 とのつなぎ（10分）

- SCP は「許可」ではなく「上限（ガードレール）」。IAM で許可されていても、SCP で拒否されれば使えない。管理アカウントには効かない。
- VPC Lattice は L7・サービス単位で、CIDR が重なってもつながる。認証は呼び手の IAM ポリシー＋サービスネットワーク認証ポリシー＋サービス認証ポリシーの3つの門。
- 今日の Lambda も「IAM ロールで何ができるか」が中心になる。Week 2 の「最小権限」と「認証は重ねるもの」という考え方を、そのままサーバーレスに持ち込む。

## 1. Lambda の骨格：イベント駆動で、サーバーを管理しない（15分）

Lambda は、イベントが来たときにだけコードを実行するコンピューティングサービス。サーバーのプロビジョニング、OS のパッチ、スケーリングの土台は AWS 側が持つ。使う側が決めるのは「何がきっかけで（トリガー）、何をして（コード）、どの権限で（実行ロール）」の3点。

- **トリガー（イベントソース）**：S3 のオブジェクト作成、API Gateway／ALB 経由の HTTP、EventBridge のスケジュールやイベント、SQS／DynamoDB Streams／Kinesis からのポーリングなど。呼び出しは同期・非同期・ストリームの3形態に分かれる。
- **実行ロール**：Lambda が AWS のリソースを触るための IAM ロール。最小権限が原則。例：DynamoDB に書く関数には `dynamodb:PutItem` を対象テーブルにだけ許可し、`dynamodb:*` や `*` リソースは付けない。Week 2 の SCP と同じで、広い許可はあとで事故になる。
- **環境変数とレイヤー**：設定値は環境変数に置き、秘密情報は Secrets Manager／Parameter Store から取る。共通ライブラリはレイヤーに切り出すと、関数本体が小さくなり、コールドスタートも抑えやすい。
- **バージョンとエイリアス**：公開するたびにバージョンが付き、エイリアス（`prod` など）で指すバージョンを切り替える。加重エイリアスで新バージョンに少しずつ流すカナリアもできる。試験では「安全に切り戻せるデプロイ」の文脈で出る。

押さえる制限値は3つ（C03 では「この制限に当たったら何に逃げるか」まで問われる）。

1. **タイムアウトは最大15分（900秒）**。それ以上かかる処理は Lambda に置かない。長時間バッチは Step Functions で分割するか、ECS（Fargate）に逃げる。
2. **メモリは 128 MB〜10,240 MB**。CPU はメモリに比例して増える。メモリを上げると速くなるが、課金も増える。`/tmp`（エフェメラルストレージ）は 512 MB〜10,240 MB。`/tmp` はウォームな実行環境では残ることがあるが、永続化の前提にはしない。
3. **デプロイパッケージは .zip 直接アップロード 50 MB、展開後 250 MB（レイヤー込み）まで**。コンテナイメージは最大 10 GB。重い依存関係はレイヤーかコンテナイメージに逃げる。

## 2. 実行モデル：同期・非同期・ストリームと、コールドスタート（10分）

呼び出し形態で、失敗時の動きが変わる。ここが試験の山。

- **同期呼び出し**（API Gateway、ALB、直接 Invoke）：呼び手が応答を待つ。Lambda がエラーを返したら、呼び手側がリトライを決める。Lambda 側の自動リトライはない。
- **非同期呼び出し**（S3 イベント、EventBridge、SNS など）：Lambda が受け取ったらすぐ 202 を返し、実行は裏で走る。失敗時は AWS が最大2回まで自動リトライし、それでも失敗したらデッドレターキュー（DLQ：SQS／SNS）または送信先（Destination：成功・失敗時の行き先）に送る。
- **ストリーム／キューからのポーリング**（SQS、DynamoDB Streams、Kinesis）：Lambda がイベントソースマッピングでポーリングする。SQS では、処理に失敗したメッセージは可視性タイムアウト後にキューに戻り、設定回数を超えると DLQ に送られる。**同じイベントが2回届くことがある**ため、処理は冪等（べきとう）に書く。例：DynamoDB への書き込みは条件付き Put や一意キーで重複を弾く。

**コールドスタート**：新しい実行環境の初期化（ランタイム起動＋初期化コード＋VPC の ENI 接続など）にかかる遅延。ウォームな環境が残っていれば起きない。悪化要因は、大きなパッケージ、重い初期化コード、VPC 接続、Java など起動の重いランタイム。緩和策は次の通り。

- **プロビジョニングされた同時実行数（Provisioned Concurrency）**：初期化済みの実行環境を事前に用意し、コールドスタートを抑える。常時コストがかかるため、レイテンシが厳しい API のピーク時間帯などに絞る。
- **予約された同時実行数（Reserved Concurrency）**：その関数の同時実行数の上限を確保・制限する。上限を超えた呼び出しはスロットルされる。他の関数のバーストからこの関数を守る目的でも使う。
- **SnapStart**（Java ランタイム）：初期化済み環境のスナップショットから復元し、起動を速くする。すべてのランタイムにあるわけではない点に注意。
- 設計側の対策：初期化コードを軽くする、VPC に置く必然がなければ置かない、依存関係をレイヤーに分ける。

**VPC に置くときの注意**：Lambda を VPC 内に置くと、VPC 内のリソース（RDS など）には直接届くが、インターネットや VPC 外の AWS サービスには NAT ゲートウェイか VPC エンドポイント経由で出る必要がある。DynamoDB や S3 へはゲートウェイエンドポイント／インターフェイスエンドポイントを使うのが定石。VPC に置いたのに NAT もエンドポイントも無い、というのが典型的な詰まり方で、週末ハンズオンでも確認する。

## 3. 使い分け：Lambda／ECS（Fargate）／EC2（10分）

| 観点 | Lambda | ECS／EKS（Fargate） | EC2 |
|---|---|---|---|
| 単位・実行時間 | イベント駆動、最大15分 | コンテナ、長時間・常駐可 | サーバー、自由だが管理が必要 |
| スケーリング | イベント量に応じて自動 | タスク数を増減（Service Auto Scaling） | Auto Scaling グループで台数を増減 |
| 管理 | サーバー管理なし | コンテナ管理のみ（Fargate は基盤なし） | OS・パッチ・基盤まで管理 |
| 向く場面 | 短いイベント処理、API の裏側、S3 トリガー | 長時間バッチ、常駐サービス、コンテナ化済み | 特殊な OS・長時間・常駐で細かく制御したい場面 |

試験の見分け方：**「イベントが来たときだけ短く動く」「サーバー管理なし」**なら Lambda。**「15分を超える／常駐する／コンテナで動かしたい」**なら ECS（Fargate）。**「Lambda の制限に当たるが、マネージドで済ませたい」**ときは、まず Step Functions で分割できないか、ECS に逃げられないかを考える。

## 4. ミニ問題（15分、答えは下）

**Q1**：1件あたり30分かかるバッチ処理を Lambda で動かしたい。どう設計し直すか。Lambda のままにする場合と、ECS（Fargate）に逃げる場合の2案を挙げよ。

**Q2**：S3 へのアップロードをきっかけに Lambda が DynamoDB に結果を書く。同じ S3 イベントが2回届いたら、DynamoDB に重複行ができてしまう。どう防ぐか。非同期呼び出しの失敗時の動きも含めて説明せよ。

**Q3**：VPC 内の Lambda から DynamoDB に書きたい。Lambda を VPC に置いたが、DynamoDB への書き込みがタイムアウトする。考えられる原因と、NAT ゲートウェイを使わない解決策を挙げよ。

### 答え・解説

- **A1**：Lambda のままなら、処理を Step Functions で分割する（1回の実行を15分以内に収め、状態を Step Functions が持つ）。または SQS に分割した仕事を積み、Lambda が1件ずつ短く処理する。ECS（Fargate）に逃げる案は、コンテナで30分走らせっぱなしにし、EventBridge スケジュールで起動する。どちらも「15分の壁を Lambda 単体で超えようとしない」が要点。
- **A2**：処理を冪等にする。DynamoDB の Put に条件式（同じキーが無ければ書く）や、S3 オブジェクトキーを主キーにして重複を弾く。非同期呼び出しは失敗時に最大2回自動リトライされ、それでも失敗すれば DLQ／Destination に送られるため、「リトライで2回届く」前提で書くのが正解。重複を許す設計は、リトライのたびに壊れる。
- **A3**：VPC 内の Lambda は、VPC 外の DynamoDB に直接出られない。インターネット経由なら NAT ゲートウェイが要るが、NAT を使わない解決策は DynamoDB 用のゲートウェイエンドポイント（またはインターフェイスエンドポイント）を VPC に作り、ルートテーブルに載せること。エンドポイントポリシーで対象テーブルを絞るのも最小権限の実践になる。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「Lambda はイベント駆動・最大15分／失敗時の動きは呼び出し形態で変わる／重複は冪等で防ぐ」）。
- 週末ハンズオンの検証項目を決める：「S3 アップロード → Lambda → DynamoDB の流れで、Lambda の実行ロールは対象テーブルへの PutItem だけに絞る。VPC に置くかどうかと、エンドポイントの要否もメモする」。
- 片付け：ハンズオンで作ったリソースは、終わったら削除して Cost Explorer で確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week3-kickoff.md`（月 11/23 は Lambda／サーバーレス、火 11/24 は ECS／EKS と Fargate、水 11/25 は Step Functions・EventBridge・SQS／SNS）
- Day 3 シート：`week2-day3-vpc-lattice.md`（L7・サービス単位の接続、認証は3つの門）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Day 1 (Mon 11/23, Labor Thanksgiving Day) Study Sheet: Lambda / Serverless Basics

Time required: 60 minutes (review 10 minutes + concepts and execution model 25 minutes + choosing the right service 10 minutes + questions 15 minutes). Domain 1 (Architecture Design and Implementation). This is the foundation for Week 3, and also preparation for the weekend (11/28–29) serverless pipeline hands-on (connecting S3 → Lambda → DynamoDB with Step Functions). Today is a public holiday, so if you have time, you may go beyond 60 minutes and continue through notes in preparation for the hands-on.

## 0. Review: Connecting to Week 2 (10 minutes)

- An SCP is not a "permission" but a "ceiling (guardrail)." Even if IAM allows something, if an SCP denies it, it cannot be used. It does not apply to the management account.
- VPC Lattice works at L7, per service, and can connect even when CIDRs overlap. Authentication has three gates: the caller's IAM policy + the service network auth policy + the service auth policy.
- Today's Lambda topic also centers on "what can be done with an IAM role." Carry Week 2's ideas of "least privilege" and "authentication is layered" directly into serverless.

## 1. The Skeleton of Lambda: Event-Driven, No Servers to Manage (15 minutes)

Lambda is a compute service that runs code only when an event arrives. AWS handles server provisioning, OS patching, and the scaling foundation. What the user decides is three things: "what triggers it (trigger), what it does (code), and with what permissions (execution role)."

- **Trigger (event source)**: S3 object creation, HTTP via API Gateway / ALB, EventBridge schedules and events, polling from SQS / DynamoDB Streams / Kinesis, and so on. Invocation falls into three forms: synchronous, asynchronous, and stream.
- **Execution role**: The IAM role Lambda uses to touch AWS resources. Least privilege is the principle. Example: for a function that writes to DynamoDB, allow only `dynamodb:PutItem` on the target table; do not attach `dynamodb:*` or a `*` resource. As with Week 2's SCPs, broad permissions cause incidents later.
- **Environment variables and layers**: Put configuration values in environment variables, and get secrets from Secrets Manager / Parameter Store. Extracting shared libraries into layers keeps the function itself small and makes cold starts easier to suppress.
- **Versions and aliases**: Each time you publish, a version is assigned, and you switch which version an alias (such as `prod`) points to. A weighted alias can also gradually shift traffic to a new version for a canary release. In the exam, this appears in the context of "deployments that can be safely rolled back."

There are three limits to remember (in C03, you are also asked "what do you escape to when you hit this limit?").

1. **Timeout is a maximum of 15 minutes (900 seconds)**. Do not put processing that takes longer than that on Lambda. Split long-running batches with Step Functions, or escape to ECS (Fargate).
2. **Memory is 128 MB to 10,240 MB**. CPU increases in proportion to memory. Raising memory makes it faster, but also increases cost. `/tmp` (ephemeral storage) is 512 MB to 10,240 MB. `/tmp` may remain in a warm execution environment, but do not assume it persists.
3. **The deployment package is up to 50 MB for direct .zip upload, and 250 MB after extraction (including layers)**. Container images are up to 10 GB. Escape heavy dependencies to layers or container images.

## 2. Execution Model: Synchronous, Asynchronous, Stream, and Cold Starts (10 minutes)

Failure behavior changes depending on the invocation form. This is a key exam topic.

- **Synchronous invocation** (API Gateway, ALB, direct Invoke): The caller waits for the response. If Lambda returns an error, the caller decides whether to retry. There is no automatic retry on the Lambda side.
- **Asynchronous invocation** (S3 events, EventBridge, SNS, etc.): Once Lambda receives the event, it immediately returns 202, and execution runs in the background. On failure, AWS automatically retries up to 2 times, and if it still fails, sends it to a dead-letter queue (DLQ: SQS / SNS) or a destination (Destination: where successes and failures go).
- **Polling from streams / queues** (SQS, DynamoDB Streams, Kinesis): Lambda polls using an event source mapping. With SQS, a message that fails processing returns to the queue after the visibility timeout, and if it exceeds the configured count, it is sent to the DLQ. **The same event may be delivered twice**, so write processing to be idempotent. Example: for writes to DynamoDB, reject duplicates with a conditional Put or a unique key.

**Cold start**: The delay from initializing a new execution environment (runtime startup + initialization code + VPC ENI attachment, etc.). It does not occur if a warm environment remains. Aggravating factors are large packages, heavy initialization code, VPC attachment, and runtimes with heavy startup such as Java. Mitigations are as follows.

- **Provisioned Concurrency**: Prepares pre-initialized execution environments in advance to suppress cold starts. It incurs constant cost, so limit it to cases such as peak hours for latency-sensitive APIs.
- **Reserved Concurrency**: Reserves and limits the maximum concurrency for that function. Invocations exceeding the limit are throttled. It is also used to protect this function from bursts of other functions.
- **SnapStart** (Java runtime): Restores from a snapshot of a pre-initialized environment to speed up startup. Note that it is not available for all runtimes.
- Design-side measures: keep initialization code light, do not put the function in a VPC unless there is a necessity, and separate dependencies into layers.

**Caution when placing in a VPC**: If you place Lambda inside a VPC, it can reach resources inside the VPC (such as RDS) directly, but to reach the internet or AWS services outside the VPC, it must go via a NAT gateway or VPC endpoints. For DynamoDB and S3, using a gateway endpoint / interface endpoint is the standard approach. Placing it in a VPC with neither a NAT gateway nor endpoints is a typical way to get stuck, and we will check this in the weekend hands-on as well.

## 3. Choosing Between Lambda / ECS (Fargate) / EC2 (10 minutes)

| Aspect | Lambda | ECS / EKS (Fargate) | EC2 |
|---|---|---|---|
| Unit / runtime | Event-driven, maximum 15 minutes | Container, long-running and always-on possible | Server, flexible but requires management |
| Scaling | Automatic based on event volume | Scale task count up/down (Service Auto Scaling) | Scale instance count up/down with an Auto Scaling group |
| Management | No server management | Container management only (Fargate has no infrastructure to manage) | Manage everything down to OS, patches, and infrastructure |
| Suitable scenarios | Short event processing, behind APIs, S3 triggers | Long-running batches, always-on services, already containerized | Special OS, long-running, always-on scenarios where you want fine-grained control |

How to tell them apart in the exam: if it is **"runs briefly only when an event arrives" / "no server management,"** it is Lambda. If it is **"exceeds 15 minutes / stays running / want to run it in a container,"** it is ECS (Fargate). When **"it hits a Lambda limit but you want to keep it managed,"** first consider whether you can split it with Step Functions or escape to ECS.

## 4. Mini Questions (15 minutes, answers below)

**Q1**: You want to run a batch process that takes 30 minutes per item on Lambda. How would you redesign it? Give two options: one that stays on Lambda, and one that escapes to ECS (Fargate).

**Q2**: An upload to S3 triggers Lambda to write results to DynamoDB. If the same S3 event is delivered twice, duplicate rows will be created in DynamoDB. How do you prevent this? Explain including the failure behavior of asynchronous invocation.

**Q3**: You want to write to DynamoDB from Lambda inside a VPC. You placed Lambda in the VPC, but writes to DynamoDB time out. Give a possible cause and a solution that does not use a NAT gateway.

### Answers and Explanations

- **A1**: If staying on Lambda, split the processing with Step Functions (keep each execution within 15 minutes, with Step Functions holding the state). Or, pile the split work into SQS and have Lambda process items one at a time, briefly. The option that escapes to ECS (Fargate) is to let a container run for the full 30 minutes, started on an EventBridge schedule. In both cases, the key point is "do not try to break through the 15-minute wall with Lambda alone."
- **A2**: Make the processing idempotent. Use a condition expression on the DynamoDB Put (write only if the same key does not exist), or use the S3 object key as the primary key to reject duplicates. Asynchronous invocation is automatically retried up to 2 times on failure, and if it still fails, it is sent to the DLQ / Destination, so the correct approach is to write assuming "it may be delivered twice due to retries." A design that allows duplicates breaks with every retry.
- **A3**: Lambda inside a VPC cannot reach DynamoDB outside the VPC directly. Going via the internet would require a NAT gateway, but the solution without NAT is to create a gateway endpoint for DynamoDB (or an interface endpoint) in the VPC and add it to the route table. Narrowing the target table with an endpoint policy is also least privilege in practice.

## 5. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (example: "Lambda is event-driven with a 15-minute maximum / failure behavior depends on the invocation form / prevent duplicates with idempotency").
- Decide what to verify in the weekend hands-on: "In the S3 upload → Lambda → DynamoDB flow, narrow Lambda's execution role to only PutItem on the target table. Also note whether to place it in a VPC and whether endpoints are needed."
- Cleanup: delete resources created in the hands-on when finished, and check in Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week3-kickoff.md` (Mon 11/23 is Lambda / serverless, Tue 11/24 is ECS / EKS and Fargate, Wed 11/25 is Step Functions, EventBridge, SQS / SNS)
- Day 3 sheet: `week2-day3-vpc-lattice.md` (L7, per-service connectivity, authentication has three gates)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD, SAA 50% voucher expiry not yet reported. Diagnostic test scores by domain are also not yet reported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
