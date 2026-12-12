<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 週末ハンズオン・ランブック（土 11/28・日 11/29）

作成日：2026-11-27（金）／対象：第3週（11/23〜29）の週末ハンズオン
所要：週末合計 3〜4時間（土・日 各1.5〜2時間目安）。平日シート Day 1〜Day 5 の検証編で、新しい解説は含まない。
前提：SAA 取得済み・実務経験少なめの方向けに、手順と「確認すべき結果」を先に書いてある。詰まった点と所要時間はメモしておく（後で効く記録になる）。

## 始める前の確認（両日共通・5分）

- [ ] 予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`：月額コスト予算、実績 50%／80%／100%＋予測 100%、通知メールの承認済みか）。Budgets は通知のみで課金を止めない。
- [ ] 使うのはテスト用のアカウント。ふだん使いのアカウントと混ぜない。root ユーザーでの日常作業はしない。
- [ ] リージョンは東京（ap-northeast-1）で統一する。
- [ ] 設計メモ（Day 5 §5 の検証項目）を確認する。パイプラインの形は次の通り。S3 へのアップロードをきっかけに、Step Functions（Standard）が Lambda を呼び、Lambda が DynamoDB に結果を書く。S3 から Step Functions への直接の通知はないため、きっかけは EventBridge のルール（S3 の PutObject を拾う）で渡す。

```
S3 にファイルを置く → EventBridge ルール（PutObject を拾う）
  → Step Functions（Standard）→ Lambda（中身を読み、結果を作る）
  → DynamoDB に結果を書く
```

## 土曜 11/28：部品を1つずつ作って、Lambda単体で確かめる

目的：S3バケット、DynamoDBテーブル、Lambda関数をそれぞれ作り、Lambda単体で「S3から読んでDynamoDBに書く」が動くことを確認する。日曜の「つなぎ」の前に、部品の動作を切り分けておく。

### 手順

1. S3バケットを作る（例：`sap-c03-week3-pipeline-<自分の識別子>`）。バージョニングは有効にしておく。Block Public Access は有効のままにする（公開はしない）。
2. DynamoDBテーブルを作る（例：`Week3Results`）。パーティションキーは `fileId`（文字列）、ソートキーは付けない。容量モードはオンデマンドにする。テーブル名とキー名は、Lambdaのコードと一致させる。
3. Lambda関数を作る（Python 3.x、実行ロールは最小権限）。ロールに付ける許可は次の3つだけにする。
   - S3の対象バケットからの読み取り（`s3:GetObject`、対象バケットに限定）
   - DynamoDBの対象テーブルへの書き込み（`dynamodb:PutItem`、対象テーブルに限定）
   - CloudWatch Logsへの書き込み（ログ出力用）
4. Lambdaの処理は、次の3ステップだけにする（複雑にしない）。
   - イベントからS3のバケット名とキーを受け取る。
   - S3からオブジェクトを読み、内容を確認する（例：JSONの `orderId` と `amount` を読む）。
   - DynamoDBへ条件付き書き込み（`ConditionExpression: attribute_not_exists(fileId)`）で結果を書く。同じファイルが2回処理されても、2回目は書き込まれない（冪等性）。
5. テスト用のJSONファイル（例：`{"orderId": "order-001", "amount": 1200}`）をS3に置く。Lambdaのテストイベントで、S3のバケット名とキーを渡して実行する。

### 確認すること（期待する結果）

- [ ] Lambdaの実行が成功し、CloudWatch Logsに「読み取った内容」が出る。
- [ ] DynamoDBに、キー `fileId`＝置いたファイルのキーで、1件のアイテムが書かれている。
- [ ] 同じテストイベントをもう一度実行すると、条件付き書き込みで2回目は失敗する（または、書き込みがスキップされる）。結果が2件にならない。Day 1・Day 3の「同じイベントが2回届く」話の、DynamoDB側の答え。
- [ ] 余力があれば：わざと存在しないキーを渡し、Lambdaがエラーを返すことを確認する。エラーの出方が分かると、日曜のRetry／Catchの意味が分かる。

### 一番の落とし穴

- **Lambdaの実行ロールに、広い許可を付けない。** `s3:*` や `dynamodb:*`、リソース `*` は付けない。対象のバケット・テーブルに限定する。Day 1の「最小権限」の話そのもの。
- **VPC内にLambdaを置く必要はない。** DynamoDBとS3は、VPCエンドポイント（ゲートウェイ型）か、VPCの外からでも届く。今回はVPCの外に置き、ネットワークの罠を避ける。VPC内に置く場合は、Day 1の「NATかVPCエンドポイントが必要」という話を思い出す。
- **DynamoDBのキー名と、Lambdaのコードのキー名が一致しているか。** 一致していないと、書き込みは成功しても、読み取りで見つからない。まずコンソールでテーブルの中身を直接見る。
- うまくいかない場合の切り分け：① Lambdaのログ（CloudWatch Logs）を開く ② S3のオブジェクトが読めているか（権限・キー名） ③ DynamoDBへの書き込みが通っているか（権限・キー名・条件式）④ 実行ロールの許可は対象リソースに限定されているか。1つずつ確認し、まとめて直さない。

### 土曜の片付け

- [ ] テストで作ったDynamoDBのアイテムは、残してよい（日曜の確認で使う）。テーブル自体は残す。
- [ ] S3バケットとLambda関数は残す（日曜に使う）。

## 日曜 11/29：Step Functionsでつないで、失敗も確かめる

目的：EventBridge → Step Functions（Standard）→ Lambda → DynamoDB の流れを作り、S3へのアップロードだけでパイプラインが動くことを確認する。わざと失敗させて、Retry／Catchの動きも確かめる。

### 手順

1. Step Functionsのステートマシンを作る。種別はStandardにする（実行履歴が見やすく、ちょうど1回の実行になる。学習・確認のしやすさを優先する。Expressは「5分以内・大量・重複してもよい処理」に使う）。
2. ステートマシンは、次の2つの状態だけにする（複雑にしない）。
   - **Task（Lambda呼び出し）**：土曜に作ったLambdaを呼ぶ。入力は、EventBridgeから渡されたS3のバケット名とキー。
   - **Retry／Catch**：TaskにRetryを付ける（例：`Lambda.ServiceException` を3回まで、指数バックオフで再試行）。Catchで、再試行しても失敗した場合の行き先を決める（例：Fail状態へ進み、実行を失敗として記録する）。
3. EventBridgeのルールを作る。イベントパターンで、S3の `PutObject` だけを拾う。ターゲットは、作ったステートマシンにする。S3のイベント通知を有効にし、EventBridgeへの通知をオンにする（S3のバケット設定で、EventBridgeへの通知を有効化する）。
4. 新しいテストファイル（例：`order-002.json`）をS3に置く。アップロードだけで、パイプラインが動くはず。

### 確認すること（期待する結果）

- [ ] S3へのアップロードをきっかけに、Step Functionsの実行が始まる。
- [ ] 実行履歴で、Taskが成功し、DynamoDBに結果が1件書かれている。
- [ ] わざと失敗させる：内容が壊れたJSON（例：`{壊れた内容`）をS3に置く。Lambdaがエラーを返し、Step FunctionsがRetryで3回まで再試行し、CatchでFail状態へ進むことを、実行履歴で確認する。DynamoDBに結果が書かれていないことも確認する。
- [ ] 失敗のあと、正しいJSONをもう一度置くと、パイプラインが成功する。失敗した実行と成功した実行が、実行履歴で別々に残る。
- [ ] 余力があれば：Step Functionsの入力に、S3のキーだけを渡していることを確認する。大きなデータはS3に置き、Step Functionsにはキーだけを渡す、というDay 3の設計が守られているか。

### 一番の落とし穴

- **S3のイベント通知が、EventBridgeへ向いていない。** S3のバケット設定で、EventBridgeへの通知を有効化しないと、ルールが動かない。アップロードしても実行が始まらない場合、まずここを見る。
- **EventBridgeのイベントパターンが、拾うイベントと合っていない。** `source` が `aws.s3` で、`detail.eventName` が `PutObject` のものだけ拾う、というパターンを確認する。
- **Step Functionsの実行ロールに、Lambdaの呼び出し許可がない。** ステートマシン用の実行ロールに、`lambda:InvokeFunction` の許可が要る。Lambdaの実行ロールとは別物。
- **ペイロードの上限（256 KB）**。Step Functionsに大きなデータを渡さない。S3のキーだけを渡す設計を守る。
- うまくいかない場合の切り分け：① S3にファイルが置かれたか ② EventBridgeのルールが動いたか（ルールの実行履歴・CloudWatch Logs） ③ Step Functionsの実行が始まったか（実行履歴） ④ Lambdaが呼ばれたか（Lambdaのログ）⑤ DynamoDBに書かれたか。1つずつ確認し、まとめて直さない。

### 日曜の片付け（忘れずに）

- [ ] ステートマシンを削除する。
- [ ] EventBridgeのルールを削除する。
- [ ] Lambda関数を削除する。
- [ ] DynamoDBテーブルを削除する。
- [ ] S3バケットを空にしてから削除する（バージョニングを有効にしている場合、古いバージョンも削除する）。
- [ ] Cost Explorer で当月の実績を1回確認する。
- [ ] 予算アラートのチェックリストで確認する（`week1-hands-on-budget-setup.md`）。

## 週末の自己採点（答えは作らない・キックオフのチェックポイント）

1. バッチ処理をLambdaで動かしたい。LambdaとECS（Fargate）の使い分け条件を2つ挙げよ。
2. 注文処理で「決済が終わってから在庫を引く」流れを作りたい。Step FunctionsとSQSのどちらを中心に組むか、理由とともに説明せよ。
3. 読み取りが多く、キーで1件ずつ引くアクセスが中心のデータを置きたい。AuroraとDynamoDBのどちらを選ぶか、パーティションキー設計の注意点とともに説明せよ。

## 関連

- 週次プラン：`week3-kickoff.md`（週末ハンズオンの概要）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambdaの15分制限、同期・非同期・ストリームのリトライと冪等性、VPC内Lambdaのネットワーク）
- Day 2 シート：`week3-day2-ecs-eks-fargate.md`（長時間・常駐はECS／Fargate、タスク実行ロールとタスクロールの違い）
- Day 3 シート：`week3-day3-stepfunctions-eventbridge-sqs-sns.md`（Step FunctionsのStandard／Express、Retry／Catch、EventBridgeのイベントパターン）
- Day 4 シート：`week3-day4-aurora-rds.md`（Aurora／RDS。なぜこのパイプラインにDynamoDBを選ぶのか、の対比）
- Day 5 シート：`week3-day5-dynamodb-s3.md`（DynamoDBのパーティションキー設計、条件付き書き込み、S3のストレージクラス、週末ハンズオンの準備メモ）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Weekend Hands-on Runbook (Sat 11/28 and Sun 11/29)

Created: 2026-11-27 (Fri) / Scope: the weekend hands-on for Week 3 (11/23–29)
Time required: 3–4 hours total over the weekend (about 1.5–2 hours each on Saturday and Sunday). This is the verification companion to the weekday sheets Day 1–Day 5 and contains no new explanations.
Assumptions: Written for someone who has already passed SAA but has limited hands-on experience, with the steps and the "results to check" spelled out up front. Make a note of where you got stuck and how long things took (it becomes a useful record later).

## Checks before you start (both days, 5 minutes)

- [ ] Check that your budget alert is active (`week1-hands-on-budget-setup.md`: monthly cost budget, actuals at 50% / 80% / 100% plus forecast at 100%, and whether the notification email has been approved). Budgets only notifies you; it does not stop billing.
- [ ] Use a test account. Do not mix it up with your everyday account. Do not do day-to-day work as the root user.
- [ ] Use the Tokyo Region (ap-northeast-1) consistently.
- [ ] Review your design notes (the verification items in Day 5 §5). The pipeline shape is as follows. An upload to S3 triggers Step Functions (Standard), which invokes Lambda, and Lambda writes the result to DynamoDB. There is no direct notification from S3 to Step Functions, so the trigger is passed via an EventBridge rule (which picks up the S3 PutObject).

```
Put a file in S3 → EventBridge rule (picks up PutObject)
  → Step Functions (Standard) → Lambda (reads the contents and builds the result)
  → Write the result to DynamoDB
```

## Saturday 11/28: Build the parts one at a time and verify Lambda on its own

Goal: Create the S3 bucket, DynamoDB table, and Lambda function, and confirm that Lambda on its own can "read from S3 and write to DynamoDB." Isolate the behavior of each part before wiring them together on Sunday.

### Steps

1. Create an S3 bucket (e.g., `sap-c03-week3-pipeline-<your-identifier>`). Enable versioning. Leave Block Public Access enabled (do not make it public).
2. Create a DynamoDB table (e.g., `Week3Results`). The partition key is `fileId` (string), with no sort key. Use on-demand capacity mode. Make sure the table name and key name match the Lambda code.
3. Create a Lambda function (Python 3.x, least-privilege execution role). Attach only the following three permissions to the role.
   - Read from the target S3 bucket (`s3:GetObject`, limited to the target bucket)
   - Write to the target DynamoDB table (`dynamodb:PutItem`, limited to the target table)
   - Write to CloudWatch Logs (for log output)
4. Keep the Lambda processing to the following three steps only (do not make it complicated).
   - Receive the S3 bucket name and key from the event.
   - Read the object from S3 and check its contents (e.g., read `orderId` and `amount` from the JSON).
   - Write the result to DynamoDB with a conditional write (`ConditionExpression: attribute_not_exists(fileId)`). Even if the same file is processed twice, the second write does not go through (idempotency).
5. Put a test JSON file (e.g., `{"orderId": "order-001", "amount": 1200}`) in S3. Run Lambda with a test event that passes the S3 bucket name and key.

### What to check (expected results)

- [ ] The Lambda execution succeeds, and the "contents that were read" appear in CloudWatch Logs.
- [ ] One item is written to DynamoDB, with key `fileId` equal to the key of the file you placed.
- [ ] Running the same test event again causes the second attempt to fail on the conditional write (or the write is skipped). The result does not become two items. This is the DynamoDB-side answer to the "same event delivered twice" story from Day 1 and Day 3.
- [ ] If you have time: deliberately pass a non-existent key and confirm that Lambda returns an error. Understanding how errors surface makes the meaning of Sunday's Retry / Catch clear.

### The biggest pitfalls

- **Do not attach broad permissions to the Lambda execution role.** Do not attach `s3:*`, `dynamodb:*`, or resource `*`. Limit it to the target bucket and table. This is exactly the "least privilege" story from Day 1.
- **There is no need to put Lambda inside a VPC.** DynamoDB and S3 are reachable via a VPC endpoint (gateway type) or from outside a VPC. This time, place it outside a VPC and avoid the networking traps. If you do place it inside a VPC, remember the Day 1 point that "a NAT gateway or VPC endpoint is required."
- **Check that the DynamoDB key name matches the key name in the Lambda code.** If they do not match, the write may succeed but reads will not find it. First look at the table contents directly in the console.
- How to isolate problems when things do not work: (1) open the Lambda logs (CloudWatch Logs); (2) check whether the S3 object can be read (permissions, key name); (3) check whether the write to DynamoDB goes through (permissions, key name, condition expression); (4) check whether the execution role's permissions are limited to the target resources. Check one thing at a time; do not fix everything at once.

### Saturday cleanup

- [ ] The DynamoDB item created in testing may be left in place (you will use it for Sunday's checks). Keep the table itself.
- [ ] Keep the S3 bucket and Lambda function (you will use them on Sunday).

## Sunday 11/29: Wire it together with Step Functions and verify failure too

Goal: Build the EventBridge → Step Functions (Standard) → Lambda → DynamoDB flow and confirm that the pipeline runs on an S3 upload alone. Deliberately cause a failure and check how Retry / Catch behave.

### Steps

1. Create a Step Functions state machine. Use the Standard type (the execution history is easy to read, and execution is exactly-once. Prioritize ease of learning and verification. Express is for "within 5 minutes, high volume, processing where duplicates are acceptable").
2. Keep the state machine to the following two states only (do not make it complicated).
   - **Task (Lambda invocation)**: Invoke the Lambda you created on Saturday. The input is the S3 bucket name and key passed from EventBridge.
   - **Retry / Catch**: Attach a Retry to the Task (e.g., retry `Lambda.ServiceException` up to 3 times with exponential backoff). Use Catch to decide where to go if it still fails after retrying (e.g., proceed to a Fail state and record the execution as failed).
3. Create an EventBridge rule. In the event pattern, pick up only S3 `PutObject`. Set the target to the state machine you created. Enable S3 event notifications and turn on notification to EventBridge (in the S3 bucket settings, enable sending notifications to EventBridge).
4. Put a new test file (e.g., `order-002.json`) in S3. The pipeline should run on the upload alone.

### What to check (expected results)

- [ ] The S3 upload triggers the start of a Step Functions execution.
- [ ] In the execution history, the Task succeeds and one result is written to DynamoDB.
- [ ] Deliberately cause a failure: put broken JSON (e.g., `{broken content`) in S3. Confirm in the execution history that Lambda returns an error, Step Functions retries up to 3 times via Retry, and then proceeds to the Fail state via Catch. Also confirm that no result is written to DynamoDB.
- [ ] After the failure, put correct JSON in again and the pipeline succeeds. The failed execution and the successful execution remain separately in the execution history.
- [ ] If you have time: confirm that only the S3 key is passed as input to Step Functions. Check that the Day 3 design — keep large data in S3 and pass only the key to Step Functions — is being followed.

### The biggest pitfalls

- **The S3 event notification is not directed to EventBridge.** If you do not enable notifications to EventBridge in the S3 bucket settings, the rule will not fire. If an upload does not start an execution, look here first.
- **The EventBridge event pattern does not match the events you want to pick up.** Check the pattern that picks up only events where `source` is `aws.s3` and `detail.eventName` is `PutObject`.
- **The Step Functions execution role has no permission to invoke Lambda.** The execution role for the state machine needs the `lambda:InvokeFunction` permission. It is a different thing from the Lambda execution role.
- **Payload limit (256 KB)**. Do not pass large data to Step Functions. Stick to the design of passing only the S3 key.
- How to isolate problems when things do not work: (1) was the file placed in S3; (2) did the EventBridge rule fire (rule execution history, CloudWatch Logs); (3) did the Step Functions execution start (execution history); (4) was Lambda invoked (Lambda logs); (5) was it written to DynamoDB. Check one thing at a time; do not fix everything at once.

### Sunday cleanup (do not forget)

- [ ] Delete the state machine.
- [ ] Delete the EventBridge rule.
- [ ] Delete the Lambda function.
- [ ] Delete the DynamoDB table.
- [ ] Empty the S3 bucket and then delete it (if versioning is enabled, delete the old versions too).
- [ ] Check the current month's actuals once in Cost Explorer.
- [ ] Check against the budget alert checklist (`week1-hands-on-budget-setup.md`).

## Weekend self-scoring (no answers provided — the kickoff checkpoints)

1. You want to run batch processing on Lambda. Give two criteria for choosing between Lambda and ECS (Fargate).
2. For order processing, you want to build a flow where "inventory is deducted after payment completes." Explain whether you would build it around Step Functions or SQS, and why.
3. You want to store data that is read-heavy, with access centered on fetching one item at a time by key. Explain whether you would choose Aurora or DynamoDB, along with the cautions for partition key design.

## Related

- Weekly plan: `week3-kickoff.md` (overview of the weekend hands-on)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, retries and idempotency for synchronous, asynchronous, and stream invocations, networking for Lambda inside a VPC)
- Day 2 sheet: `week3-day2-ecs-eks-fargate.md` (long-running and always-on workloads go to ECS / Fargate, the difference between the task execution role and the task role)
- Day 3 sheet: `week3-day3-stepfunctions-eventbridge-sqs-sns.md` (Step Functions Standard / Express, Retry / Catch, EventBridge event patterns)
- Day 4 sheet: `week3-day4-aurora-rds.md` (Aurora / RDS; the contrast for why DynamoDB is chosen for this pipeline)
- Day 5 sheet: `week3-day5-dynamodb-s3.md` (DynamoDB partition key design, conditional writes, S3 storage classes, preparation notes for the weekend hands-on)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee: 300 USD.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
