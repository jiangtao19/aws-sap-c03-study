<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 Day 3（水 11/25）学習シート：Step Functions／EventBridge／SQS／SNS

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）。Day 1のLambda（最大15分・イベント駆動）とDay 2のECS（長時間・常駐）のあいだをつなぐ「つなぎ方」の回。週末（11/28〜29）のサーバーレスパイプライン・ハンズオン（S3 → Lambda → DynamoDB を Step Functions でつなぐ）の中心になるため、今日の内容がそのままハンズオンの設計図になる。

## 0. 復習：Day 1・Day 2 とのつなぎ（10分）

- Day 1の要点：Lambdaはイベント駆動・最大15分。失敗時の動きは呼び出し形態で変わる（同期は呼び手がリトライ、非同期は最大2回自動リトライ＋DLQ／Destination、SQS等からのポーリングは可視性タイムアウト後にキューへ戻る）。同じイベントが2回届く前提で、処理は冪等に書く。
- Day 2の要点：15分を超える・常駐する処理はECS（Fargate）に逃げる。権限は「インフラ側＝実行ロール、アプリ側＝タスクロール」で分ける。
- 今日のキーワードは「オーケストレーション」「イベント」「キュー」。Lambdaが「1つの処理」なら、Step Functionsは「処理の流れ」、EventBridgeは「出来事の配達」、SQS／SNSは「仕事の受け渡し」。試験では「何をどうつなぐか」がそのまま問われる。
- 週末ハンズオンとの接続：S3へのアップロードをきっかけにLambdaが動き、DynamoDBに結果を書く流れを、Step Functionsでつなぐ。今日のRetry／Catchと、Standard／Expressの選択が、そのままハンズオンの設計判断になる。

## 1. Step Functions：処理の流れを状態機械で表す（15分）

Step Functionsは、複数の処理を順番・分岐・並列でつなぐオーケストレーションサービス。LambdaやECSタスク、SQS、DynamoDBなど200以上のAWSサービスを、コードを書かずに（Amazon States Language／Workflow Studioで）つなげられる。各ステップが「状態（State）」で、状態機械全体が「ワークフロー」。

- **主な状態の種類**：
  - **Task**：実際の処理（Lambda呼び出し、ECSタスク実行、DynamoDBへの書き込みなど）。
  - **Choice**：条件分岐（if）。例：「決済が成功したら在庫引き、失敗したらキャンセルへ」。
  - **Parallel**：複数の処理を並列実行。例：注文後に「在庫引き」と「メール送信」を同時に走らせる。
  - **Map**：リストの各要素に同じ処理を繰り返す。分散モード（Distributed Map）ではS3の大量データを並列処理できる。
  - **Wait／Pass／Succeed／Fail**：待ち、素通し、正常終了、異常終了。
- **2つのワークフロー種別（試験でよく問われる区別）**：

| 観点 | Standardワークフロー | Expressワークフロー |
|---|---|---|
| 実行時間 | 最大1年 | 最大5分 |
| 実行の意味 | ちょうど1回（exactly-once）の実行 | 少なくとも1回（at-least-once）の実行 |
| 課金 | 状態遷移の回数ごと | リクエスト数＋実行時間ごと |
| 向く場面 | 長時間・確実に1回だけ実行したい業務フロー（注文処理、承認フロー） | 短時間・高頻度・大量のイベント処理（IoTデータの変換、ストリーミング処理） |
| 実行履歴 | 詳細に残る（最大25,000イベント） | CloudWatch Logsへの出力が中心 |

  - 週末ハンズオンのパイプライン（S3 → Lambda → DynamoDB）は短いが、学習・確認のしやすさではStandardを選ぶ。Expressは「5分以内・大量・重複してもよい処理」に使う、と覚える。
- **エラー処理：RetryとCatch**：Taskが失敗したときの動きを、状態ごとに宣言する。
  - **Retry**：指定したエラーで再試行する。`ErrorEquals`（対象エラー）、`IntervalSeconds`（初回までの待ち）、`MaxAttempts`（回数）、`BackoffRate`（待ち時間の倍率＝指数バックオフ）。例：`Lambda.ServiceException` なら3回まで再試行し、待ち時間を2倍ずつ延ばす。
  - **Catch**：再試行しても失敗した（または再試行しない）場合の行き先。`ErrorEquals` でエラーを分け、`Next` でフォールバック状態（例：DLQに送る、失敗を記録して終了する）へ進む。
  - RetryもCatchも書かなければ、失敗した時点でワークフロー全体が失敗する。「何が起きたら、どう逃げるか」を設計に含めるのがStep Functionsの使い方。
- **外部との待ち合わせ**：`.sync` パターン（ECSタスクやBatchジョブの完了を待つ）や `.waitForTaskToken`（コールバックパターン：外部システムがタスクトークンを返してきたら再開する）がある。承認フロー（人が承認するまで待つ）ではタスクトークンを使う。
- **制限値**：1回の実行の入出力ペイロードは最大256 KB。大きなデータはS3に置き、Step FunctionsにはS3のキーだけを渡す設計にする。実行履歴は最大25,000イベントまで。

## 2. EventBridgeとSQS／SNS：出来事を届ける3つの仕組み（10分）

### EventBridge：イベントバスで「出来事」を配信する

- **モデル**：イベントソース（AWSサービス、SaaS、自作アプリ）がイベントバスにイベントを送り、ルールがイベントパターンに合うものを選び、ターゲット（Lambda、Step Functions、SQS、SNSなど）に届ける。送り手と受け手は互いを知らない（疎結合）。
- **イベントパターン**：JSONで「どのイベントに反応するか」を書く。例：`source` が `aws.s3` で `detail.eventName` が `PutObject` のものだけ拾う。完全一致ではなく、パターンに合うものだけが届く。
- **バスの種類**：デフォルトバス（AWSサービスのイベント）、カスタムバス（自作アプリ用）、パートナーバス（SaaS連携）。クロスアカウントのイベント配信もできる。
- **便利な機能**：アーカイブ（イベントを保存し、あとからリプレイ＝再送できる）、スキーマレジストリ（イベントの型を登録・共有する）、EventBridge Scheduler（時刻指定・定期実行。スケジューラーはEventBridgeとは別サービスで、1回限り・繰り返しの実行を大量に作れる）。
- **EventBridge Pipes**：ソース（SQS、Kinesis、DynamoDB Streamsなど）→ フィルタ・変換（エンリッチメント）→ ターゲット、をコードなしでつなぐ。ポーリングと変換をPipesに任せられる。

### SQS：キューで「仕事」をためて渡す

- **モデル**：送り手がメッセージをキューに入れ、受け手が取り出して処理する。受け手が止まってもメッセージはキューに残る（バッファ）。ポーリングは受け手（Lambdaのイベントソースマッピング等）が行う。
- **2つのキュー種別（試験でよく問われる区別）**：

| 観点 | 標準キュー | FIFOキュー |
|---|---|---|
| 配信 | 少なくとも1回（at-least-once）。重複がありうる | ちょうど1回（exactly-once）の処理。重複を除く |
| 順序 | 保証なし | メッセージグループIDごとに順序を保証する |
| スループット | ほぼ無制限 | 300メッセージ／秒（バッチ利用で最大3,000／秒） |
| 向く場面 | 順序・重複を気にしない大量処理 | 注文処理など「順番と重複なし」が必須の処理 |

  - FIFOでは、同じメッセージグループIDのメッセージは順番に処理される。重複排除は、重複排除ID（または内容ベースの重複排除）で、5分以内の同じメッセージを弾く。
- **覚える仕組み**：可視性タイムアウト（処理中に他の受け手から見えなくする時間。処理が終わらなければキューに戻る）、ロングポーリング（最大20秒待ってから空応答を返す。空の呼び出しを減らせる）、遅延キュー（最大15分の遅延）、デッドレターキュー（DLQ：指定回数受け取られなかったメッセージの行き先。`maxReceiveCount` で回数を決める）、メッセージ保持期間（最大14日、既定4日）、メッセージサイズ上限256 KB。

### SNS：トピックで「通知」を拡散する

- **モデル**：パブリッシュ／サブスクライブ。送り手がトピックに1回発行すると、購読しているすべての受け手（SQS、Lambda、HTTP/S、メール、SMSなど）に届く。ファンアウト（1つの出来事を複数の処理に広げる）の主役。
- **フィルタポリシー**：メッセージ属性で「この属性の値のものだけ受け取る」と購読側で絞れる。例：注文トピックで「地域＝東京」のものだけ東京担当のキューに届ける。
- **FIFOトピック**：FIFOキューと組み合わせて、順序・重複排除つきのファンアウトができる。標準トピックとFIFOトピックは対応するキュー種別と組み合わせる。
- **SNSとSQSの違い**：「届ける先が決まっている・ためて処理する」ならSQS、「届ける先が複数・すぐ通知する」ならSNS。組み合わせ（SNSトピック → 複数のSQSキュー）がファンアウトの定番。

## 3. 使い分け：Step Functions／EventBridge／SQS／SNS（10分）

| 観点 | Step Functions | EventBridge | SQS | SNS |
|---|---|---|---|---|
| 役割 | 処理の流れを制御する（順番・分岐・再試行） | 出来事を条件で選んで届ける | 仕事をためて順に渡す | 通知を複数の受け手に広げる |
| 送り手と受け手 | 密に結ぶ（流れを設計する） | 疎結合（互いを知らない） | 疎結合（キューを介する） | 疎結合（トピックを介する） |
| 失敗時の動き | Retry／Catchで流れの中で対処 | ターゲットが失敗すればDLQへ（ルール単位で設定可） | 可視性タイムアウト後に戻る、回数超過でDLQへ | 配信失敗は再試行後、DLQへ（購読単位で設定可） |
| 向く場面 | 決済→在庫→発送のような「手順のある業務フロー」 | 「この出来事が起きたら、あの処理を」 | 処理が追いつかないときのバッファ、順序つき処理 | 1つの出来事を複数の処理に知らせたいとき |

- **試験の見分け方**：「手順・分岐・承認がある」→ Step Functions。「出来事が起きたら反応する」→ EventBridge。「処理が追いつかない・あとで処理する」→ SQS。「複数の受け手に知らせる」→ SNS。
- **組み合わせの定番**：EventBridge（出来事）→ Step Functions（流れ）→ SQS（各処理への受け渡し）→ Lambda（処理）。週末ハンズオンでは、S3イベント → Step Functions → Lambda → DynamoDB の形で、このうち「流れ」の部分をStep Functionsが担う。
- **冪等性のつなぎ**：Day 1の「同じイベントが2回届く」話は、今日のどの仕組みでも生きる。SQS標準キュー・SNS・EventBridgeはいずれも少なくとも1回の配信になりうるため、受け手（Lambda）の処理は冪等に書く。FIFOキューとStep Functions Standardの「ちょうど1回」は、その負担を減らすための選択肢。

## 4. ミニ問題（15分、答えは下）

**Q1**：注文処理で「決済が終わってから在庫を引く」流れを作りたい。Step FunctionsとSQSのどちらを中心に組むか。理由とともに説明せよ。決済の呼び出しが一時的に失敗したときの対処も含めよ。

**Q2**：注文メッセージをSQSで処理する。「同じ注文を2回処理してはいけない」「注文は受け付けた順に処理したい」という要件がある。どのキュー種別を選び、どの設定で実現するか。Lambdaの処理側でほかに必要な工夫も挙げよ。

**Q3**：EC2の起動・停止、S3へのアップロードなど、複数のAWSサービスの出来事をきっかけに、いくつかの処理（Lambdaでの集計、担当者への通知、別アカウントのキューへの転送）を動かしたい。受け手ごとに「どの出来事に反応するか」を変えたい。EventBridgeとSNSのどちらを中心に組むか。理由とともに説明せよ。

### 答え・解説

- **A1**：Step Functionsを中心に組む。「決済→在庫引き」という順番と、「決済が失敗したら在庫を引かない」という分岐が、業務フローそのものだから。TaskのRetryで、決済呼び出しの一時的な失敗（例：`Lambda.ServiceException`）を3回まで指数バックオフで再試行し、Catchで再試行しても失敗した場合の行き先（注文を失敗として記録し、担当者に通知する状態）を決める。SQS中心だと、順番と分岐を自分で管理することになり、流れの見通しが悪くなる。SQSは、決済後の「在庫引きの仕事」をためて渡す部品として、Step Functionsの中から使うのがよい。
- **A2**：FIFOキューを選ぶ。メッセージグループIDを注文ID（または顧客ID）にし、同じグループ内の順序を保証する。重複排除IDを注文IDにし（または内容ベースの重複排除を有効にし）、5分以内の重複メッセージを弾く。Lambda側でも冪等にする：DynamoDBへの書き込みに条件式（同じ注文IDが無ければ書く）を使い、処理が2回走っても結果が1回分になるようにする。FIFOのスループット上限（300／秒、バッチで3,000／秒）も、注文量に対して足りるか確認する。
- **A3**：EventBridgeを中心に組む。イベントパターンで、受け手ごとに「どのサービスの、どの出来事に反応するか」を細かく分けられる（例：集計用LambdaはS3のPutObjectだけ、通知はEC2の状態変化だけ）。アーカイブとリプレイで、後から出来事を再送して処理をやり直せる点も、業務の監査・再処理に向く。SNS中心だと、トピックへの発行とフィルタポリシーで絞ることはできるが、「複数のサービスの出来事を、種類ごとに振り分ける」というEventBridgeの得意分野にはならない。SNSは、1つの出来事を複数の受け手にすぐ知らせるファンアウトの部品として、EventBridgeのターゲットから使うのがよい。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「手順のある流れはStep Functions／出来事の振り分けはEventBridge／ためて渡すのはSQS、広げるのはSNS」）。
- 週末ハンズオンの設計メモを1行残す：「S3 → Step Functions（Standard）→ Lambda → DynamoDB。Lambdaの失敗はStep FunctionsのRetryで3回まで再試行し、Catchで失敗を記録する状態へ。ペイロードはS3のキーだけを渡す」。
- 片付け：ハンズオンで作ったリソースは、終わったら削除してCost Explorerで確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week3-kickoff.md`（水 11/25 は Step Functions・EventBridge・SQS／SNS、木 11/26 は Aurora／RDS、金 11/27 は DynamoDB と S3）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambdaの15分制限、同期・非同期・ストリームのリトライと冪等性）
- Day 2 シート：`week3-day2-ecs-eks-fargate.md`（長時間・常駐はECS／Fargate、タスク実行ロールとタスクロールの違い）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Day 3 (Wed 11/25) Study Sheet: Step Functions / EventBridge / SQS / SNS

Time required: 60 minutes (review 10 min + concepts/execution model 25 min + choosing between services 10 min + questions 15 min). Domain 1 (architecture design and implementation). This session covers "how to connect things," bridging Day 1's Lambda (max 15 minutes, event-driven) and Day 2's ECS (long-running, always-on). It is central to the weekend (11/28–29) serverless pipeline hands-on (connecting S3 → Lambda → DynamoDB with Step Functions), so today's content becomes the blueprint for that hands-on.

## 0. Review: Connecting to Day 1 and Day 2 (10 min)

- Day 1 key points: Lambda is event-driven with a 15-minute maximum. Failure behavior depends on the invocation type (synchronous: the caller retries; asynchronous: up to 2 automatic retries + DLQ/Destination; polling from SQS etc.: the message returns to the queue after the visibility timeout). Assume the same event may arrive twice and write processing to be idempotent.
- Day 2 key points: Processing that exceeds 15 minutes or runs continuously moves to ECS (Fargate). Separate permissions into "infrastructure side = execution role, application side = task role."
- Today's keywords are "orchestration," "events," and "queues." If Lambda is "a single unit of processing," Step Functions is "the flow of processing," EventBridge is "delivery of events," and SQS/SNS are "handing off work." The exam asks directly "what do you connect, and how."
- Connection to the weekend hands-on: An upload to S3 triggers Lambda, which writes results to DynamoDB, and Step Functions connects this flow. Today's Retry/Catch and the Standard/Express choice become the design decisions for the hands-on.

## 1. Step Functions: Representing Processing Flow as a State Machine (15 min)

Step Functions is an orchestration service that connects multiple units of processing in sequence, branches, and parallel paths. It can connect 200+ AWS services such as Lambda, ECS tasks, SQS, and DynamoDB without writing code (using Amazon States Language / Workflow Studio). Each step is a "state," and the whole state machine is a "workflow."

- **Main state types**:
  - **Task**: Actual processing (invoking Lambda, running an ECS task, writing to DynamoDB, etc.).
  - **Choice**: Conditional branching (if). Example: "If payment succeeds, reserve inventory; if it fails, go to cancellation."
  - **Parallel**: Runs multiple units of processing in parallel. Example: After an order, run "inventory reservation" and "email sending" at the same time.
  - **Map**: Repeats the same processing for each element of a list. In distributed mode (Distributed Map), large amounts of data in S3 can be processed in parallel.
  - **Wait / Pass / Succeed / Fail**: Wait, pass through, normal termination, abnormal termination.
- **Two workflow types (a distinction frequently tested)**:

| Aspect | Standard workflow | Express workflow |
|---|---|---|
| Execution duration | Up to 1 year | Up to 5 minutes |
| Execution semantics | Exactly-once execution | At-least-once execution |
| Pricing | Per state transition | Per request + execution duration |
| Suitable scenarios | Long-running business flows that must execute exactly once (order processing, approval flows) | Short, high-frequency, high-volume event processing (IoT data transformation, streaming processing) |
| Execution history | Kept in detail (up to 25,000 events) | Mainly output to CloudWatch Logs |

  - The weekend hands-on pipeline (S3 → Lambda → DynamoDB) is short, but Standard is chosen for ease of learning and verification. Remember: Express is for "within 5 minutes, high volume, processing that tolerates duplication."
- **Error handling: Retry and Catch**: Declare what happens when a Task fails, per state.
  - **Retry**: Retries on specified errors. `ErrorEquals` (target errors), `IntervalSeconds` (wait before the first retry), `MaxAttempts` (number of attempts), `BackoffRate` (wait-time multiplier = exponential backoff). Example: For `Lambda.ServiceException`, retry up to 3 times, doubling the wait each time.
  - **Catch**: The destination when retries still fail (or when not retrying). Separate errors with `ErrorEquals` and proceed via `Next` to a fallback state (e.g., send to a DLQ, record the failure and end).
  - If neither Retry nor Catch is written, the whole workflow fails at the point of failure. Including "what happens, and how do we escape" in the design is how Step Functions is meant to be used.
- **Waiting on external systems**: There is the `.sync` pattern (wait for an ECS task or Batch job to complete) and `.waitForTaskToken` (callback pattern: resume when an external system returns the task token). Use task tokens for approval flows (wait until a person approves).
- **Limits**: Input/output payload per execution is up to 256 KB. Put large data in S3 and design so Step Functions only passes the S3 key. Execution history is up to 25,000 events.

## 2. EventBridge and SQS/SNS: Three Mechanisms for Delivering Events (10 min)

### EventBridge: Delivering "Events" via an Event Bus

- **Model**: Event sources (AWS services, SaaS, custom apps) send events to an event bus, rules select those matching an event pattern, and deliver them to targets (Lambda, Step Functions, SQS, SNS, etc.). Sender and receiver do not know each other (loose coupling).
- **Event pattern**: Written in JSON to specify "which events to react to." Example: Pick up only events where `source` is `aws.s3` and `detail.eventName` is `PutObject`. It is not exact matching; only events matching the pattern are delivered.
- **Bus types**: Default bus (AWS service events), custom bus (for custom apps), partner bus (SaaS integration). Cross-account event delivery is also possible.
- **Useful features**: Archive (store events and replay = resend them later), schema registry (register and share event types), EventBridge Scheduler (scheduled and recurring execution. Scheduler is a separate service from EventBridge and can create large numbers of one-time and recurring executions).
- **EventBridge Pipes**: Connects source (SQS, Kinesis, DynamoDB Streams, etc.) → filter/transformation (enrichment) → target, without code. Polling and transformation can be left to Pipes.

### SQS: Queuing "Work" to Hand It Off

- **Model**: The sender puts a message in the queue, and the receiver takes it out and processes it. Even if the receiver stops, messages remain in the queue (buffer). Polling is done by the receiver (such as Lambda's event source mapping).
- **Two queue types (a distinction frequently tested)**:

| Aspect | Standard queue | FIFO queue |
|---|---|---|
| Delivery | At-least-once. Duplicates can occur | Exactly-once processing. Duplicates are removed |
| Ordering | No guarantee | Order guaranteed per message group ID |
| Throughput | Nearly unlimited | 300 messages/second (up to 3,000/second with batching) |
| Suitable scenarios | High-volume processing that does not care about ordering or duplication | Processing where "order and no duplicates" are mandatory, such as order processing |

  - In FIFO, messages with the same message group ID are processed in order. Deduplication uses a deduplication ID (or content-based deduplication) to reject identical messages within 5 minutes.
- **Mechanisms to remember**: Visibility timeout (time during processing when the message is hidden from other receivers; if processing does not finish, it returns to the queue), long polling (wait up to 20 seconds before returning an empty response; reduces empty calls), delay queue (delay up to 15 minutes), dead-letter queue (DLQ: destination for messages not received after a specified count; the count is set with `maxReceiveCount`), message retention period (up to 14 days, default 4 days), message size limit 256 KB.

### SNS: Spreading "Notifications" via Topics

- **Model**: Publish/subscribe. When the sender publishes once to a topic, it is delivered to all subscribed receivers (SQS, Lambda, HTTP/S, email, SMS, etc.). The star of fan-out (spreading one event to multiple units of processing).
- **Filter policy**: On the subscriber side, filter by message attributes: "receive only those with this attribute value." Example: On an order topic, deliver only "region = Tokyo" messages to the Tokyo team's queue.
- **FIFO topic**: Combined with FIFO queues, enables fan-out with ordering and deduplication. Standard and FIFO topics are combined with the corresponding queue type.
- **Difference between SNS and SQS**: If "the destination is fixed and work is queued for processing," use SQS; if "there are multiple destinations and immediate notification is needed," use SNS. The combination (SNS topic → multiple SQS queues) is the classic fan-out pattern.

## 3. Choosing Between Them: Step Functions / EventBridge / SQS / SNS (10 min)

| Aspect | Step Functions | EventBridge | SQS | SNS |
|---|---|---|---|---|
| Role | Controls processing flow (order, branching, retries) | Selects events by condition and delivers them | Queues work and hands it off in order | Spreads notifications to multiple receivers |
| Sender and receiver | Tightly connected (design the flow) | Loosely coupled (do not know each other) | Loosely coupled (via a queue) | Loosely coupled (via a topic) |
| Failure behavior | Handled within the flow via Retry/Catch | If the target fails, goes to a DLQ (configurable per rule) | Returns after visibility timeout; to DLQ when count exceeded | Delivery failures retried, then to DLQ (configurable per subscription) |
| Suitable scenarios | "Business flows with steps" such as payment → inventory → shipping | "When this event happens, run that processing" | Buffering when processing cannot keep up, ordered processing | When one event must be announced to multiple units of processing |

- **How to tell them apart on the exam**: "Steps, branching, approvals" → Step Functions. "React when an event happens" → EventBridge. "Processing cannot keep up / process later" → SQS. "Notify multiple receivers" → SNS.
- **Classic combination**: EventBridge (event) → Step Functions (flow) → SQS (handoff to each unit of processing) → Lambda (processing). In the weekend hands-on, the shape is S3 event → Step Functions → Lambda → DynamoDB, with Step Functions handling the "flow" part.
- **Idempotency connection**: Day 1's "the same event arrives twice" applies to every mechanism here. SQS standard queues, SNS, and EventBridge can all deliver at least once, so receiver (Lambda) processing must be written idempotently. The "exactly once" of FIFO queues and Step Functions Standard is an option to reduce that burden.

## 4. Mini Questions (15 min, answers below)

**Q1**: In order processing, you want to build a flow of "reserve inventory only after payment completes." Should Step Functions or SQS be at the center? Explain with reasons. Include how to handle a temporary failure of the payment call.

**Q2**: Order messages are processed with SQS. Requirements: "the same order must not be processed twice" and "orders must be processed in the order received." Which queue type do you choose, and with what settings? Also list other measures needed on the Lambda processing side.

**Q3**: Triggered by events from multiple AWS services, such as EC2 start/stop and uploads to S3, you want to run several units of processing (aggregation in Lambda, notification to staff, forwarding to a queue in another account). You want to vary "which events to react to" per receiver. Should EventBridge or SNS be at the center? Explain with reasons.

### Answers and Explanations

- **A1**: Build around Step Functions. The order "payment → inventory reservation" and the branch "if payment fails, do not reserve inventory" are the business flow itself. Use the Task's Retry to retry temporary failures of the payment call (e.g., `Lambda.ServiceException`) up to 3 times with exponential backoff, and Catch to decide the destination if retries still fail (a state that records the order as failed and notifies staff). Centering on SQS means managing order and branching yourself, making the flow hard to follow. SQS is better used from within Step Functions as a component to queue and hand off the "inventory reservation work" after payment.
- **A2**: Choose a FIFO queue. Set the message group ID to the order ID (or customer ID) to guarantee order within the same group. Set the deduplication ID to the order ID (or enable content-based deduplication) to reject duplicate messages within 5 minutes. Also make the Lambda side idempotent: use a condition expression on the DynamoDB write (write only if the same order ID does not exist) so that even if processing runs twice, the result equals one run. Also check whether FIFO's throughput limit (300/second, 3,000/second with batching) is sufficient for the order volume.
- **A3**: Build around EventBridge. With event patterns, you can finely separate per receiver "which service's which event to react to" (e.g., the aggregation Lambda only for S3 PutObject, notifications only for EC2 state changes). Archive and replay also let you resend events later and redo processing, suiting business audit and reprocessing. Centering on SNS, you could filter with topic publishing and filter policies, but routing "events from multiple services by type" is not SNS's strength — it is EventBridge's specialty. SNS is better used as a fan-out component from an EventBridge target to immediately notify multiple receivers of one event.

## 5. Reflection Notes (remaining time)

- Write today's 3-line summary in your own words (e.g., "Flows with steps are Step Functions / routing events is EventBridge / queueing and handing off is SQS, spreading is SNS").
- Leave a 1-line design note for the weekend hands-on: "S3 → Step Functions (Standard) → Lambda → DynamoDB. Lambda failures are retried up to 3 times by Step Functions Retry, and Catch moves to a state that records the failure. Pass only the S3 key as the payload."
- Cleanup: After the hands-on, delete the resources you created and check with Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week3-kickoff.md` (Wed 11/25 is Step Functions, EventBridge, SQS/SNS; Thu 11/26 is Aurora/RDS; Fri 11/27 is DynamoDB and S3)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, synchronous/asynchronous/stream retries and idempotency)
- Day 2 sheet: `week3-day2-ecs-eks-fargate.md` (long-running/always-on goes to ECS/Fargate, difference between task execution role and task role)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before hands-on, cleanup checklist)
- Passing score: 720/1000 (recheck in the official guide at booking). Exam fee 300 USD; SAA 50% voucher expiry not yet reported. Diagnostic test scores by domain also not yet reported, so proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
