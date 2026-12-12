<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 インプット期 第3週（11/23〜29）キックオフ

作成日：2026-11-20（金）／対象：インプット期①第2週（計画：11/16〜12/13 の分野①②）
前提：診断10問の分野別スコアは未報告のため、既定順（①アーキテクチャ設計と実装 25%、②セキュリティ/コンプライアンス/ガバナンス 25% の合計50%）で組んでいます。スコアが分かり次第、弱い分野を前に倒して組み替えます。返信不要です。
ペース：平日1時間＋週末3〜4時間（週8〜10時間想定、無理があれば調整可）。

## 今週のテーマ
1. コンピュート／コンテナ／サーバーレス（Lambda、ECS/EKS、Step Functions）
2. データ設計（Aurora、DynamoDB、S3）
3. ハンズオン：サーバーレスパイプラインの構築

## 平日（各60分）
- 月 11/23（勤労感謝の日）：Lambda／サーバーレスの基礎（イベント駆動、実行モデル、コールドスタートとその緩和、IAMロールと最小権限）。分野①の土台。
- 火 11/24：コンテナ（ECS／EKS、FargateとEC2起動タイプの使い分け、タスク定義とサービス、ALBとの組み合わせ）。
- 水 11/25：オーケストレーションと疎結合（Step Functions、EventBridge、SQS／SNSの使い分け、冪等性と再試行の考え方）。
- 木 11/26：リレーショナルデータ（Aurora／RDS、Multi-AZとリードレプリカ、Aurora Serverless、バックアップと復旧の考え方）。
- 金 11/27：NoSQLとオブジェクトストレージ（DynamoDBのパーティションキー設計、S3のストレージクラスとライフサイクル、データ配置の使い分け）。週末ハンズオンの準備（検証項目メモ）。

## 週末（3〜4時間、ハンズオン中心）
- 土・日：サーバーレスパイプラインを1つ作る。例：S3へのアップロードをきっかけにLambdaが動き、DynamoDBに結果を書く流れを、Step Functionsでつないで確認する。うまくいかない場合は、まずLambda単体→S3→DynamoDBの順に切り分ける。
- 始める前に予算アラートが有効か確認し（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除してCost Explorerで確認する。所要時間と詰まった点をメモ（実務経験が少なめな分、この記録が後で効きます）。
- 最後に今週のトピックで自作問題を3問解いて自己採点。

## チェックポイント（週末の自己採点用・答えは作りません）
1. バッチ処理をLambdaで動かしたい。LambdaとECS（Fargate）の使い分け条件を2つ挙げよ。
2. 注文処理で「決済が終わってから在庫を引く」流れを作りたい。Step FunctionsとSQSのどちらを中心に組むか、理由とともに説明せよ。
3. 読み取りが多く、キーで1件ずつ引くアクセスが中心のデータを置きたい。AuroraとDynamoDBのどちらを選ぶか、パーティションキー設計の注意点とともに説明せよ。

## 来週（11/30〜12/6）予告
分野①②のインプット期の続き。第3週の進み具合とチェックポイントの結果で、補強する分野を決めます。

## メモ
- 合格ラインは 720/1000（C03 公式ガイド記載、予約時に再確認）。
- 受験料 300 USD。SAA 合格時の 50% バウチャーが手元の fallback。毎週月曜のキャンペーン監視（次回 11/23 10:09、月曜は祝日ですが監視は予定通り）は別途、変更があれば知らせます。
- 前週の振り返り：第2週は Organizations／SCP、VPC Lattice、ハイブリッド接続とDNSを扱い、週末ハンズオン（土曜SCP・日曜Lattice）のランブックは `week2-weekend-hands-on-runbook.md` にあります。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Input Phase Week 3 (11/23–29) Kickoff

Created: 2026-11-20 (Fri) / Scope: Input Phase ①, Week 2 (plan: Domains ① and ② from 11/16 to 12/13)
Assumption: Because the per-domain scores from the 10-question diagnostic have not been reported yet, this is organized in the default order (① Architecture design and implementation 25%, ② Security/compliance/governance 25%, for a combined 50%). Once the scores are known, weaker domains will be moved earlier and the plan rearranged. No reply is needed.
Pace: 1 hour on weekdays + 3–4 hours on the weekend (assuming 8–10 hours per week; adjustable if that is too much).

## This Week's Themes
1. Compute / containers / serverless (Lambda, ECS/EKS, Step Functions)
2. Data design (Aurora, DynamoDB, S3)
3. Hands-on: Building a serverless pipeline

## Weekdays (60 minutes each)
- Mon 11/23 (Labor Thanksgiving Day): Lambda / serverless fundamentals (event-driven design, execution model, cold starts and how to mitigate them, IAM roles and least privilege). The foundation for Domain ①.
- Tue 11/24: Containers (ECS / EKS, choosing between the Fargate and EC2 launch types, task definitions and services, combining with an ALB).
- Wed 11/25: Orchestration and loose coupling (Step Functions, EventBridge, choosing between SQS / SNS, and the concepts of idempotency and retries).
- Thu 11/26: Relational data (Aurora / RDS, Multi-AZ and read replicas, Aurora Serverless, and backup and recovery concepts).
- Fri 11/27: NoSQL and object storage (DynamoDB partition key design, S3 storage classes and lifecycle, and choosing where to place data). Prepare for the weekend hands-on (notes on items to verify).

## Weekend (3–4 hours, hands-on focused)
- Sat–Sun: Build one serverless pipeline. Example: connect a flow in which an upload to S3 triggers Lambda, which writes the result to DynamoDB, using Step Functions, and verify it. If it does not work, isolate the problem in the order: Lambda alone first → S3 → DynamoDB.
- Before starting, confirm that the budget alert is enabled (`week1-hands-on-budget-setup.md`); when finished, delete the resources you created and check in Cost Explorer. Note how long it took and where you got stuck (with limited hands-on experience, this record will pay off later).
- Finally, solve 3 self-made questions on this week's topics and grade yourself.

## Checkpoints (for weekend self-grading; no answers provided)
1. You want to run batch processing on Lambda. Name two conditions for choosing between Lambda and ECS (Fargate).
2. For order processing, you want to build a flow where inventory is deducted after payment is completed. Explain whether you would build it around Step Functions or SQS, and why.
3. You want to store data that is read-heavy, with access centered on looking up one item at a time by key. Explain whether you would choose Aurora or DynamoDB, together with points to watch in partition key design.

## Next Week (11/30–12/6) Preview
The input phase for Domains ① and ② continues. Which areas to reinforce will be decided based on Week 3 progress and the checkpoint results.

## Notes
- The passing score is 720/1000 (as stated in the official C03 guide; reconfirm when booking).
- Exam fee: 300 USD. The 50% voucher from passing SAA is the fallback on hand. The weekly Monday campaign watch (next run 11/23 10:09; Monday is a holiday, but the watch will run as scheduled) is separate, and you will be notified if anything changes.
- Previous week recap: Week 2 covered Organizations / SCP, VPC Lattice, hybrid connectivity, and DNS, and the runbook for the weekend hands-on (SCP on Saturday, Lattice on Sunday) is in `week2-weekend-hands-on-runbook.md`.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
