<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第1週：現在地診断ミニ問題（10問）

作成日：2026-11-09（月）／第1週 11/9〜15のスタート用
形式：C03形式を模したシナリオ問題（単一選択）。公式問題ではなく、公式試験ガイドの5分野・配分に沿った練習問題です。
分野配分：①アーキテクチャ設計と実装 25%／②セキュリティ・コンプライアンス・ガバナンス 25%／③コスト最適化 15%／④回復力・移行・事業継続性 15%／⑤運用上の優秀性とオートメーション 20%
試験形式（公式ガイドより）：75問（うち採点対象65問）・180分・受験料300 USD・日本語可
合格スコアの訂正：以前「750点」とお伝えしましたが、2026-10-27公開のSAP-C03公式ガイドでは **720点（100〜1,000点換算）** とされています（SAP-C02は750点でした）。二次情報では「ガイドの誤記の可能性も排除できない」との指摘もあるため、予約時に公式ガイドで最終確認してください。

## 使い方
- 答え・解説は一番下にあります。まず10問すべてに答えてから見てください。
- 分野ごとの正答率（①Q1-2、②Q3-4、③Q5-6、④Q7-8、⑤Q9-10）で、インプット期の力の入れどころが分かります。
- 結果を教えてもらえれば、弱い分野から優先して解説とハンズオン課題を用意します。

---

## Q1 — 分野① マルチテナントSaaSの分離
あるSaaS企業は、1つのアプリケーションで数百社のテナントにサービスを提供しています。テナントごとにデータの厳密な分離が求められ、テナント数が増えても運用負荷を抑えたいと考えています。最も適切な設計はどれですか。
- A. テナントごとに専用のVPCとデータベースを用意するサイロモデルで、全テナントを完全に分離する
- B. 共有のアプリケーションとデータベースを使い、Amazon Cognitoのテナントコンテキストと行レベルセキュリティでテナントを分離するプールモデルを採用する
- C. すべてのテナントデータを1つのS3バケットに置き、バケットポリシーだけで分離する
- D. テナントごとにAWSアカウントを分け、アプリケーションは各アカウントに手動でデプロイする

## Q2 — 分野① サーバーレスデータ処理パイプライン
IoTデバイスから毎秒数万件のイベントが届きます。リアルタイムで集計し、後からSQLで分析もしたい要件です。運用負荷を最小にしつつ、最も適切な構成はどれですか。
- A. EC2に常駐のコンシューマーを置き、集計結果をRDSに書き込む
- B. Amazon Kinesis Data Streamsで取り込み、AWS Lambdaで処理し、AWS GlueとAmazon Athenaで分析できる形に整える
- C. イベントを直接Amazon S3に置き、夜間バッチのEC2で集計する
- D. Amazon MQを経由してオンプレミスの分析基盤に送る

## Q3 — 分野② マルチアカウントのガバナンス
AWS Organizationsで数十のアカウントを管理しています。開発用アカウントで暗号化されていないS3バケットの作成を組織全体で禁止し、禁止操作はそもそも実行できないようにしたい。最も適切な方法はどれですか。
- A. 各アカウントのIAMユーザーに注意喚起のメールを送る
- B. AWS Configルールで違反を検出し、後から手動で削除する
- C. 組織のルートにService Control Policy（SCP）を適用し、暗号化なしのS3作成を拒否する
- D. AWS CloudTrailで操作を記録し、月次で監査する

## Q4 — 分野② 生成AIの責任ある利用
Amazon Bedrockで顧客対応のAIエージェントを構築します。不適切な出力をブロックし、高額な処理や外部連携の実行前には人の承認を挟みたい。最も適切な組み合わせはどれですか。
- A. Bedrock Guardrailsで入出力をフィルタし、AWS Step Functionsで人による承認ステップを組み込む
- B. プロンプトに「不適切な回答をしないでください」と書くだけにする
- C. エージェントの出力をそのまま実行し、ログだけCloudWatchに残す
- D. モデルのファインチューニングだけ行い、ガードレールは使わない

## Q5 — 分野③ Bedrockのコスト最適化
Bedrockを使った要約サービスで、毎月大量の定型ドキュメントを処理しています。レイテンシの要件は緩く、コストを最も抑えたい。最も適切な方法はどれですか。
- A. すべてオンデマンド推論のまま、最大のモデルを使い続ける
- B. 定型の大量処理にはBatch Inferenceを使い、繰り返し使うプロンプトにはPrompt Cachingを併用し、要件に合う最小のモデルを選ぶ
- C. Provisioned Throughputを常時最大で確保する
- D. モデルを毎回ファインチューニングしてから使う

## Q6 — 分野③ ストレージとデータ転送のコスト
分析用データをS3に長期保存しています。アクセス頻度は低いが、取得時の遅延は許容できます。データ転送費も含めてコストを抑えるには、どれが最も適切ですか。
- A. すべてS3 Standardに置き続ける
- B. ライフサイクルポリシーでS3 Glacier Deep Archiveなど低コストクラスへ移行し、リージョンをまたぐ転送を避ける
- C. データをEC2のEBSボリュームに移す
- D. 毎日全データを別リージョンにコピーする

## Q7 — 分野④ 移行戦略
オンプレミスの3層WebアプリケーションをAWSへ移行します。ダウンタイムを最小にし、移行後もオンプレミスとAWSを一定期間並行稼働させたい。最も適切な進め方はどれですか。
- A. サーバーを停止して一度に全データをコピーし、切り替える（ビッグバン移行）
- B. AWS Application Migration Serviceでサーバーをレプリケーションし、テスト用の起動確認を行ってから段階的にカットオーバーする
- C. アプリケーションを書き直さず、データだけ手動でS3に上げる
- D. 移行せずオンプレミスに残し、CloudFrontだけ前段に置く

## Q8 — 分野④ マルチリージョンの事業継続
決済システムは、リージョン障害時でもRTO 1時間・RPO 15分以内で復旧しなければなりません。最も適切な構成はどれですか。
- A. 単一リージョンのマルチAZ構成だけにする
- B. Amazon Aurora Global DatabaseとRoute 53によるフェイルオーバー、AWS Backupによる定期バックアップを組み合わせ、AWS Resilience HubでRTO/RPOを評価する
- C. 毎日手動でスナップショットを別リージョンにコピーする
- D. 障害が起きてから新しいリージョンに環境を構築する

## Q9 — 分野⑤ マルチアカウントのデプロイパイプライン
本番・検証・開発の複数アカウントへ、同じアプリケーションを安全にデプロイしたい。デプロイ前にコンテナイメージの脆弱性検査と署名も行いたい。最も適切な構成はどれですか。
- A. 各アカウントで手動でデプロイする
- B. クロスアカウントのAWS CodePipelineを構築し、Amazon ECRのイメージスキャンとAmazon Inspectorによる検査、署名をパイプラインに組み込む
- C. イメージを検査せず、最新タグをそのまま本番に流す
- D. 1つのアカウントにだけデプロイし、他はコピーする

## Q10 — 分野⑤ AI出力の品質監視と運用
Bedrockを使ったサービスの応答品質を継続的に評価し、悪化したらアラートを出したい。最も適切な方法はどれですか。
- A. たまに手動で応答を読んで確認する
- B. Amazon Bedrock Evaluationsで定期的に応答品質を評価し、Amazon CloudWatchでメトリクスとアラームを設定する
- C. モデルのバージョンを固定し、評価は一切しない
- D. エラーログだけを見て、品質は推測する

---

## 答えと解説

- **Q1：B** — プールモデル＋Cognitoのテナントコンテキストと行レベルセキュリティが、C03で追加されたマルチテナント分離パターンの定番です。Aの完全サイロは分離は強いが運用コストが高く、数百テナントには不向きです。
- **Q2：B** — Kinesis Data Streams＋Lambda＋Glue／Athenaは、サーバーレスでリアルタイム処理とSQL分析を両立するC03らしい構成です。Aは常駐EC2の運用負荷が高く、Cはリアルタイム要件を満たしません。
- **Q3：C** — SCPは組織単位で操作自体を禁止する予防的ガバナンスです。BのConfigは検出のみ、DのCloudTrailは記録のみで、実行を防げません。
- **Q4：A** — Bedrock Guardrailsによるフィルタと、Step Functionsの人による承認（human-in-the-loop）が、C03の責任あるAIコントロールの組み合わせです。
- **Q5：B** — Batch Inference（レイテンシが緩い大量処理向け）、Prompt Caching、モデル選択の組み合わせが最もコストを抑えます。CのProvisioned Throughputは定常トラフィック向けで、ここでは過剰です。
- **Q6：B** — 低頻度アクセスの長期保存は低コストストレージクラスへのライフサイクル移行が基本で、リージョン間転送の削減もコスト最適化の要点です。
- **Q7：B** — Application Migration Serviceによるレプリケーション＋起動テスト＋段階的カットオーバーが、ダウンタイム最小・並行稼働の要件に合います。
- **Q8：B** — Aurora Global Databaseによる低RPOのレプリケーション、Route 53フェイルオーバー、Resilience HubでのRTO/RPO評価の組み合わせです。Aの単一リージョンではリージョン障害に対応できません。
- **Q9：B** — クロスアカウントCodePipelineに、ECRスキャン／Inspectorと署名を組み込むDevSecOpsパイプラインがC03の分野⑤の要点です。
- **Q10：B** — Bedrock Evaluationsによる継続的な品質評価と、CloudWatchによる監視・アラートの組み合わせです。Aの手動確認では継続性がありません。

## 分野別ふりかえり用
- ① Q1・Q2：___ /2
- ② Q3・Q4：___ /2
- ③ Q5・Q6：___ /2
- ④ Q7・Q8：___ /2
- ⑤ Q9・Q10：___ /2
- 合計：___ /10

## 第1週の残りのチェックリスト
- [ ] 公式SAP-C03試験ガイドを精読する（分野・配分の確認）
- [ ] 50%割引バウチャーの確認：AWS認定アカウントにサインイン →「特典（Benefits）」→ バウチャーの有無と有効期限を確認する。残っていればSAP受験料300 USDが150 USDに（半額）。単回利用で、他の割引との併用は不可。有効期限を教えてもらえれば、こちらで受験計画に反映します。
- [ ] ハンズオン用AWSアカウントの用意と、AWS Budgetsでの予算アラート設定
- [ ] 診断結果をもとに、第2週以降のインプット順序を決める

## 出典・注意
- 分野・配分・試験形式は2026-10-27公開のSAP-C03公式試験ガイドに基づく（二次情報による要約で確認。合格スコア720点については誤記の可能性を指摘する声もあり、予約時に公式ガイドで最終確認すること）。
- 本ファイルの問題は公式問題ではなく、ガイドの出題範囲に沿って作成した練習問題です。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 1: Baseline Diagnostic Mini-Quiz (10 Questions)

Created: 2026-11-09 (Mon) / For the start of Week 1, 11/9-15
Format: Scenario questions modeled on the C03 format (single choice). These are not official questions; they are practice questions aligned with the five domains and weightings in the official exam guide.
Domain weightings: ① Architecture design and implementation 25% / ② Security, compliance, and governance 25% / ③ Cost optimization 15% / ④ Resilience, migration, and business continuity 15% / ⑤ Operational excellence and automation 20%
Exam format (from the official guide): 75 questions (65 scored), 180 minutes, exam fee 300 USD, available in Japanese
Correction on the passing score: I previously said "750 points," but the SAP-C03 official guide published on 2026-10-27 states **720 points (scaled from 100 to 1,000)** (SAP-C02 was 750 points). Some secondary sources note that "the possibility of a typo in the guide cannot be ruled out," so please confirm against the official guide when you book.

## How to Use This
- The answers and explanations are at the very bottom. Answer all 10 questions first, then look at them.
- Your accuracy by domain (① Q1-2, ② Q3-4, ③ Q5-6, ④ Q7-8, ⑤ Q9-10) shows where to focus during the input phase.
- If you share your results, I will prepare explanations and hands-on exercises starting with your weakest domains.

---

## Q1 — Domain ① Multi-Tenant SaaS Isolation
A SaaS company provides services to hundreds of tenants from a single application. Strict data isolation per tenant is required, and the company wants to keep operational overhead low as the number of tenants grows. Which design is most appropriate?
- A. A silo model that provides a dedicated VPC and database for each tenant, completely isolating all tenants
- B. A pool model that uses a shared application and database, isolating tenants with Amazon Cognito tenant context and row-level security
- C. Put all tenant data in a single S3 bucket and isolate it using only the bucket policy
- D. Separate AWS accounts per tenant and deploy the application manually to each account

## Q2 — Domain ① Serverless Data Processing Pipeline
Tens of thousands of events per second arrive from IoT devices. The requirements are to aggregate them in real time and also analyze them later with SQL. Which configuration is most appropriate while minimizing operational overhead?
- A. Place an always-on consumer on EC2 and write the aggregation results to RDS
- B. Ingest with Amazon Kinesis Data Streams, process with AWS Lambda, and prepare the data so it can be analyzed with AWS Glue and Amazon Athena
- C. Put the events directly in Amazon S3 and aggregate them with a nightly batch job on EC2
- D. Send them via Amazon MQ to an on-premises analytics platform

## Q3 — Domain ② Multi-Account Governance
You manage dozens of accounts with AWS Organizations. You want to prohibit the creation of unencrypted S3 buckets across the entire organization in development accounts, and make it so the prohibited operation cannot be performed in the first place. Which method is most appropriate?
- A. Send an advisory email to the IAM users in each account
- B. Detect violations with AWS Config rules and delete them manually afterward
- C. Apply a Service Control Policy (SCP) to the organization root to deny creating S3 buckets without encryption
- D. Record operations with AWS CloudTrail and audit them monthly

## Q4 — Domain ② Responsible Use of Generative AI
You are building a customer-support AI agent with Amazon Bedrock. You want to block inappropriate output and insert human approval before expensive processing or external integrations are executed. Which combination is most appropriate?
- A. Filter input and output with Bedrock Guardrails and incorporate a human approval step with AWS Step Functions
- B. Only write "Please do not give inappropriate answers" in the prompt
- C. Execute the agent's output as-is and only leave logs in CloudWatch
- D. Only fine-tune the model and not use guardrails

## Q5 — Domain ③ Bedrock Cost Optimization
A summarization service using Bedrock processes large volumes of standardized documents every month. Latency requirements are relaxed, and you want to minimize cost. Which method is most appropriate?
- A. Keep everything on on-demand inference and continue using the largest model
- B. Use Batch Inference for large-scale standardized processing, combine it with Prompt Caching for repeatedly used prompts, and choose the smallest model that meets the requirements
- C. Always reserve Provisioned Throughput at the maximum level
- D. Fine-tune the model every time before using it

## Q6 — Domain ③ Storage and Data Transfer Costs
You store analytics data in S3 for the long term. Access frequency is low, but retrieval latency is acceptable. Including data transfer fees, which option is most appropriate for reducing costs?
- A. Keep everything in S3 Standard
- B. Use a lifecycle policy to transition data to low-cost classes such as S3 Glacier Deep Archive and avoid cross-Region transfers
- C. Move the data to EBS volumes on EC2
- D. Copy all the data to another Region every day

## Q7 — Domain ④ Migration Strategy
You are migrating an on-premises three-tier web application to AWS. You want to minimize downtime and run on-premises and AWS in parallel for a period after the migration. Which approach is most appropriate?
- A. Stop the servers, copy all the data at once, and switch over (big-bang migration)
- B. Replicate the servers with AWS Application Migration Service, verify test launches, and then cut over in stages
- C. Upload only the data manually to S3 without rewriting the application
- D. Do not migrate; keep it on-premises and only put CloudFront in front

## Q8 — Domain ④ Multi-Region Business Continuity
A payment system must recover within an RTO of 1 hour and an RPO of 15 minutes even in the event of a Region failure. Which configuration is most appropriate?
- A. Use only a multi-AZ configuration in a single Region
- B. Combine Amazon Aurora Global Database with Route 53 failover and regular backups with AWS Backup, and evaluate RTO/RPO with AWS Resilience Hub
- C. Manually copy snapshots to another Region every day
- D. Build the environment in a new Region after a failure occurs

## Q9 — Domain ⑤ Multi-Account Deployment Pipeline
You want to safely deploy the same application to multiple accounts for production, staging, and development. You also want to scan container images for vulnerabilities and sign them before deployment. Which configuration is most appropriate?
- A. Deploy manually in each account
- B. Build a cross-account AWS CodePipeline and incorporate Amazon ECR image scanning, inspection with Amazon Inspector, and signing into the pipeline
- C. Do not inspect images and promote the latest tag directly to production
- D. Deploy to only one account and copy it to the others

## Q10 — Domain ⑤ AI Output Quality Monitoring and Operations
You want to continuously evaluate the response quality of a service using Bedrock and raise an alert if it deteriorates. Which method is most appropriate?
- A. Occasionally read the responses manually to check them
- B. Regularly evaluate response quality with Amazon Bedrock Evaluations and set up metrics and alarms with Amazon CloudWatch
- C. Pin the model version and do no evaluation at all
- D. Only look at error logs and guess at quality

---

## Answers and Explanations

- **Q1: B** — The pool model with Cognito tenant context and row-level security is the standard multi-tenant isolation pattern added in C03. Option A's complete silo provides strong isolation but has high operational costs and is unsuitable for hundreds of tenants.
- **Q2: B** — Kinesis Data Streams + Lambda + Glue/Athena is a quintessential C03 configuration that combines real-time processing and SQL analysis in a serverless way. Option A has the high operational overhead of an always-on EC2 instance, and option C does not meet the real-time requirement.
- **Q3: C** — An SCP is preventive governance that prohibits the operation itself at the organization level. Option B's Config only detects, and option D's CloudTrail only records; neither can prevent execution.
- **Q4: A** — Filtering with Bedrock Guardrails combined with human approval (human-in-the-loop) in Step Functions is the C03 combination for responsible AI controls.
- **Q5: B** — The combination of Batch Inference (for large-scale processing with relaxed latency), Prompt Caching, and model selection minimizes cost. Option C's Provisioned Throughput is for steady traffic and is excessive here.
- **Q6: B** — For long-term storage with infrequent access, lifecycle transition to a low-cost storage class is the basic approach, and reducing cross-Region transfers is also a key point of cost optimization.
- **Q7: B** — Replication with Application Migration Service, launch testing, and staged cutover fit the requirements of minimal downtime and parallel operation.
- **Q8: B** — This combines low-RPO replication with Aurora Global Database, Route 53 failover, and RTO/RPO evaluation with Resilience Hub. Option A's single Region cannot handle a Region failure.
- **Q9: B** — A DevSecOps pipeline that incorporates ECR scanning/Inspector and signing into a cross-account CodePipeline is a key point of C03 Domain ⑤.
- **Q10: B** — This combines continuous quality evaluation with Bedrock Evaluations and monitoring/alerting with CloudWatch. Option A's manual checks lack continuity.

## For Review by Domain
- ① Q1, Q2: ___ /2
- ② Q3, Q4: ___ /2
- ③ Q5, Q6: ___ /2
- ④ Q7, Q8: ___ /2
- ⑤ Q9, Q10: ___ /2
- Total: ___ /10

## Checklist for the Rest of Week 1
- [ ] Read the official SAP-C03 exam guide carefully (confirm domains and weightings)
- [ ] Check the 50% discount voucher: sign in to your AWS Certification account → "Benefits" → check whether a voucher exists and its expiration date. If it remains, the SAP exam fee of 300 USD becomes 150 USD (half price). It is single-use and cannot be combined with other discounts. If you tell me the expiration date, I will reflect it in your exam plan.
- [ ] Prepare an AWS account for hands-on practice and set up budget alerts with AWS Budgets
- [ ] Based on the diagnostic results, decide the input order from Week 2 onward

## Sources and Notes
- The domains, weightings, and exam format are based on the SAP-C03 official exam guide published on 2026-10-27 (confirmed via summaries from secondary sources. Some voices point out the possibility of a typo regarding the 720-point passing score, so confirm against the official guide when booking).
- The questions in this file are not official questions; they are practice questions created in line with the scope of the guide.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
