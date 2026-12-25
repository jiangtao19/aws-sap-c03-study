<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# AWS SAP-C03 学習ノート

SAA取得済み・実務経験少なめの前提で、SAP-C03（2026-11-17〜）合格を目指す学習記録です。受験目標：2027年2月中旬（2/8〜14の週）。平日1時間＋週末3〜4時間のペースで進めています。

- 試験形式：75問・180分・受験料 300 USD・日本語可・合格 720/1,000（SAP-C03公式ガイドの記載。予約時に最終確認）
- 分野配分：①アーキテクチャ設計と実装 25%／②セキュリティ・コンプライアンス・ガバナンス 25%／③コスト最適化 15%／④回復力・移行・事業継続性 15%／⑤運用上の優秀性とオートメーション 20%
- 注意：これは個人の学習ノートで、公式問題ではありません。認証情報などは含まれていません。

## 目次

### 第1週（11/9〜15）：現在地診断と準備

| シート | 内容 |
| --- | --- |
| [week1-diagnostic.md](week1-diagnostic.md) | 現在地診断ミニ問題（10問）— 5分野の分野別スコアで弱点を確認 |
| [week1-hands-on-budget-setup.md](week1-hands-on-budget-setup.md) | ハンズオン用アカウントの予算ガードレール（約10分）— Budgetsで月額予算と50%／80%／100%＋予測100%の通知 |

### 第2週（11/16〜22）：Organizations／SCPとネットワーク

| シート | 内容 |
| --- | --- |
| [week2-kickoff.md](week2-kickoff.md) | 第2週キックオフ — 今週のテーマと平日・週末の計画 |
| [week2-day1-organizations-scp.md](week2-day1-organizations-scp.md) | Day 1（11/16）：OrganizationsとSCP — OU設計、SCPの評価ロジック |
| [week2-day2-scp-examples.md](week2-day2-scp-examples.md) | Day 2（11/17）：SCPの実例 — リージョン制限、暗号化強制、ルートユーザーへの影響 |
| [week2-day3-vpc-lattice.md](week2-day3-vpc-lattice.md) | Day 3（11/19）：VPC Lattice — サービスネットワーク、IAM認証の二層構造、PrivateLink等との比較 |
| [week2-day4-hybrid-dns.md](week2-day4-hybrid-dns.md) | Day 4（11/20）：ハイブリッド接続とDNS — Direct Connect／Site-to-Site VPN、Route 53 Resolver |
| [week2-weekend-hands-on-runbook.md](week2-weekend-hands-on-runbook.md) | 週末ハンズオン・ランブック（11/21 SCP・11/22 VPC Lattice）— 今日・明日の検証手順と片付けチェックリスト |

### 第3週（11/23〜29）：コンピュート／サーバーレスとデータ設計

| シート | 内容 |
| --- | --- |
| [week3-kickoff.md](week3-kickoff.md) | 第3週キックオフ — Lambda、ECS／EKS、Step Functions、Aurora／RDS、DynamoDB／S3、週末はサーバーレスパイプラインのハンズオン |
| [week3-day1-lambda-serverless.md](week3-day1-lambda-serverless.md) | Day 1（11/23）：Lambda／サーバーレスの基礎 — 15分制限、同期・非同期・ストリームのリトライと冪等性 |
| [week3-day2-ecs-eks-fargate.md](week3-day2-ecs-eks-fargate.md) | Day 2（11/24）：ECS／EKSとFargate — タスク実行ロールとタスクロールの違い、起動タイプの使い分け |
| [week3-day3-stepfunctions-eventbridge-sqs-sns.md](week3-day3-stepfunctions-eventbridge-sqs-sns.md) | Day 3（11/25）：Step Functions／EventBridge／SQS／SNS — StandardとExpress、Retry／Catch、使い分け表 |
| [week3-day4-aurora-rds.md](week3-day4-aurora-rds.md) | Day 4（11/26）：Aurora／RDS — Multi-AZとリードレプリカ、Serverless v2、Global Database |
| [week3-day5-dynamodb-s3.md](week3-day5-dynamodb-s3.md) | Day 5（11/27）：DynamoDBとS3の設計 — パーティションキー設計、ストレージクラスとライフサイクル、週末ハンズオンの準備メモ |
| [week3-weekend-hands-on-runbook.md](week3-weekend-hands-on-runbook.md) | 週末ハンズオン・ランブック（11/28 S3→Lambda→DynamoDBの部品確認・11/29 Step Functionsでつないで失敗も確認）— 検証手順と片付けチェックリスト |

### 第4週（11/30〜12/6）：セキュリティ／コンプライアンス／ガバナンスの深掘り

| シート | 内容 |
| --- | --- |
| [week4-kickoff.md](week4-kickoff.md) | 第4週キックオフ — 分野②の深掘り、IAM・KMS・ネットワーク・検出・統治、週末はKMS暗号化S3＋最小権限IAM＋Config検出のハンズオン |
| [week4-day1-iam-deep-dive.md](week4-day1-iam-deep-dive.md) | Day 1（11/30）：IAMの深掘り — 評価ロジック、フェデレーション、ABAC |
| [week4-day2-encryption-kms.md](week4-day2-encryption-kms.md) | Day 2（12/1）：暗号化と鍵管理 — KMS、マルチリージョンキー、ポスト量子暗号 |
| [week4-day3-network-security.md](week4-day3-network-security.md) | Day 3（12/2）：ネットワークセキュリティ — WAF、Shield、Firewall Manager、VPCエンドポイント |
| [week4-day4-detection-audit.md](week4-day4-detection-audit.md) | Day 4（12/3）：検出と監査 — CloudTrail、Config、GuardDuty、Security Hub |
| [week4-day5-compliance-governance.md](week4-day5-compliance-governance.md) | Day 5（12/4）：コンプライアンスとガバナンスの総仕上げ — Control Tower、Audit Manager、Artifact、週末ハンズオンの準備メモ |
| [week4-weekend-hands-on-runbook.md](week4-weekend-hands-on-runbook.md) | 週末ハンズオン・ランブック（12/5〜6 KMS暗号化S3＋最小権限IAM＋Config検出）— 検証手順と片付けチェックリスト |

### 第5週（12/7〜13）：分野①②の統合 — 判断の軸を固める

| シート | 内容 |
| --- | --- |
| [week5-kickoff.md](week5-kickoff.md) | 第5週キックオフ — 分野①②インプットの最終週、マルチアカウント＋データ＋コンピュート＋防御の統合、週末はチェックポイントの口頭再現と診断10問の解き直し |
| [week5-day1-multi-account-network.md](week5-day1-multi-account-network.md) | Day 1（12/7）：マルチアカウント＋ネットワークの統合設計 — OU設計、共有サービスアカウント、Transit Gateway／VPCピアリング／PrivateLinkの使い分け |
| [week5-day2-data-architecture-decisions.md](week5-day2-data-architecture-decisions.md) | Day 2（12/8）：データアーキテクチャの意思決定 — Aurora／DynamoDB／S3の選び方、マルチリージョン、キャッシュ |
| [week5-day3-compute-architecture-decisions.md](week5-day3-compute-architecture-decisions.md) | Day 3（12/9）：コンピュートアーキテクチャの意思決定 — Lambda／ECS・EKS／EC2の選び方、スケーリングとコストのトレードオフ |
| [week5-day4-defense-in-depth.md](week5-day4-defense-in-depth.md) | Day 4（12/10）：防御の深さ — 公開Webアプリの1シナリオで、WAF／Shield → ネットワーク → IAM → KMS → 検出・記録まで通す |
| [week5-day5-domains-1-2-review.md](week5-day5-domains-1-2-review.md) | Day 5（12/11）：分野①②の総仕上げ — 統合シナリオ問題と自己採点、弱点メモの作成、週末の総仕上げ計画 |

### 第6週（12/14〜20）：分野⑤運用上の優秀性とオートメーション

| シート | 内容 |
| --- | --- |
| [week6-kickoff.md](week6-kickoff.md) | 第6週キックオフ — 分野⑤を1週間で通す：IaC、CI/CD、DevSecOps、可観測性、運用自動化、週末は検出→自動修復→証跡の小さなハンズオン |
| [week6-day1-iac-decisions.md](week6-day1-iac-decisions.md) | Day 1（12/14）：IaCの意思決定 — CloudFormation／CDK／Terraform、StackSetsのマルチアカウント展開、drift検出とConfig、SCPとの役割分担 |
| [week6-day2-cicd-safe-deployment.md](week6-day2-cicd-safe-deployment.md) | Day 2（12/15）：CI/CDと安全なデプロイ — マルチアカウントパイプライン、blue/green・canary・rollingの使い分け、自動ロールバック条件 |
| [week6-day3-devsecops.md](week6-day3-devsecops.md) | Day 3（12/16）：DevSecOps — shift-leftとセキュリティゲートの配置、Inspector／ECRスキャンと重大度ゲート、アーティファクト署名とサプライチェーン、予防・検出・証跡の三層 |
| [week6-day4-observability.md](week6-day4-observability.md) | Day 4（12/17）：可観測性 — メトリクス・ログ・トレースの役割分担、CloudWatchと複合アラーム・異常検出、X-Ray／ADOTとサンプリング、Synthetics／RUM、Application SignalsとSLO／エラーバジェット、マルチアカウント集約 |
| [week6-day5-operations-automation.md](week6-day5-operations-automation.md) | Day 5（12/18）：運用自動化 — 制御付き自動化の5点セット（blast radius制限・サーキットブレーカー・バックオフ／冪等性・承認・証跡）、SSM Automation runbookとEventBridge駆動の自動修復、実行基盤の使い分け、Service Quotas、予測スケーリング、週末ハンズオンの準備メモ |
| [week6-weekend-hands-on-runbook.md](week6-weekend-hands-on-runbook.md) | 週末ハンズオン・ランブック（12/19〜20 未アタッチSGの無制限SSHをConfigで検出→SSM Automation runbookで自動修復→証跡、承認・サーキットブレーカー・EventBridge配線）— 検証手順と片付けチェックリスト |

### 第7週（12/21〜27）：分野④回復力・移行・事業継続性

| シート | 内容 |
| --- | --- |
| [week7-kickoff.md](week7-kickoff.md) | 第7週キックオフ — RTO/RPOからバックアップ／DR方式とコストを逆算する週、週末は実測RTO/RPOを計る小さなDR演習 |
| [week7-day1-rto-rpo-backup-design.md](week7-day1-rto-rpo-backup-design.md) | Day 1（12/21）：RTO/RPOとバックアップ設計 — AWS Backup、Vault Lock、クロスリージョン／クロスアカウントコピー、復元テスト |
| [week7-day2-multi-region-dr.md](week7-day2-multi-region-dr.md) | Day 2（12/22）：マルチリージョンDR4方式 — Backup & Restore／Pilot Light／Warm Standby／Multi-Site Active-Active、データ層と切替 |
| [week7-day3-migration-decisions.md](week7-day3-migration-decisions.md) | Day 3（12/23）：移行の意思決定 — 7つのR、MGN、DMS＋CDCとSCT、DataSyncとSnowball Edgeの境目 |
| [week7-day4-resilience-validation-fis-gameday.md](week7-day4-resilience-validation-fis-gameday.md) | Day 4（12/24）：回復力の検証 — FISとGameDay、仮説・停止条件・blast radius、検証段階と証拠 |
| [week7-day5-business-continuity-integration.md](week7-day5-business-continuity-integration.md) | Day 5（12/25）：事業継続の統合判断 — BIAと階層分け、要件→方式→コスト→切替→検証、劣化運転、分野③への橋渡し |
| [week7-weekend-dr-exercise-runbook.md](week7-weekend-dr-exercise-runbook.md) | 週末（12/26〜27）：DR演習ランブック — S3バージョニング＋CRRで複製遅延・復元・切替を実測し、要件の階層に当てはめる |

## 進め方

- 各Dayシートは60分フォーマット（読む＋問題＋振り返り）です。
- ハンズオンの前には予算アラートの確認、後にはリソース削除とCost Explorer確認をします。
- 診断の分野別スコアが分かり次第、弱い分野を前に倒して計画を組み替えます。

</div>

<div class="lang-en" markdown="1">

# AWS SAP-C03 Study Notes

Study notes aimed at passing SAP-C03 (from 2026-11-17), written from the standpoint of someone who has passed SAA but has limited hands-on AWS experience. Exam target: mid-February 2027 (the week of 2/8–14). Pace: 1 hour on weekdays plus 3–4 hours on weekends.

- Exam format: 75 questions, 180 minutes, exam fee 300 USD, available in Japanese, passing score 720/1,000 (as stated in the official SAP-C03 guide; to be confirmed at booking)
- Domain weighting: ① Architecture design and implementation 25% / ② Security, compliance and governance 25% / ③ Cost optimization 15% / ④ Resilience, migration and business continuity 15% / ⑤ Operational excellence and automation 20%
- Note: these are personal study notes, not official exam questions. They contain no credentials or similar information.

## Contents

### Week 1 (11/9–15): Baseline diagnostic and preparation

| Sheet | Contents |
| --- | --- |
| [week1-diagnostic.md](week1-diagnostic.md) | Baseline diagnostic mini-questions (10 questions) — check weak spots with per-domain scores across the 5 domains |
| [week1-hands-on-budget-setup.md](week1-hands-on-budget-setup.md) | Budget guardrails for the hands-on account (about 10 minutes) — monthly budget in Budgets with notifications at 50% / 80% / 100% plus forecast 100% |

### Week 2 (11/16–22): Organizations / SCP and networking

| Sheet | Contents |
| --- | --- |
| [week2-kickoff.md](week2-kickoff.md) | Week 2 kickoff — this week's theme and the weekday/weekend plan |
| [week2-day1-organizations-scp.md](week2-day1-organizations-scp.md) | Day 1 (11/16): Organizations and SCP — OU design, SCP evaluation logic |
| [week2-day2-scp-examples.md](week2-day2-scp-examples.md) | Day 2 (11/17): SCP examples — region restriction, encryption enforcement, impact on the root user |
| [week2-day3-vpc-lattice.md](week2-day3-vpc-lattice.md) | Day 3 (11/19): VPC Lattice — service networks, the two-layer structure of IAM authentication, comparison with PrivateLink and others |
| [week2-day4-hybrid-dns.md](week2-day4-hybrid-dns.md) | Day 4 (11/20): Hybrid connectivity and DNS — Direct Connect / Site-to-Site VPN, Route 53 Resolver |
| [week2-weekend-hands-on-runbook.md](week2-weekend-hands-on-runbook.md) | Weekend hands-on runbook (11/21 SCP, 11/22 VPC Lattice) — verification steps for today/tomorrow and cleanup checklist |

### Week 3 (11/23–29): Compute / serverless and data design

| Sheet | Contents |
| --- | --- |
| [week3-kickoff.md](week3-kickoff.md) | Week 3 kickoff — Lambda, ECS / EKS, Step Functions, Aurora / RDS, DynamoDB / S3, and a serverless pipeline hands-on on the weekend |
| [week3-day1-lambda-serverless.md](week3-day1-lambda-serverless.md) | Day 1 (11/23): Lambda / serverless basics — the 15-minute limit, retries and idempotency for synchronous, asynchronous and stream invocations |
| [week3-day2-ecs-eks-fargate.md](week3-day2-ecs-eks-fargate.md) | Day 2 (11/24): ECS / EKS and Fargate — task execution role vs. task role, choosing a launch type |
| [week3-day3-stepfunctions-eventbridge-sqs-sns.md](week3-day3-stepfunctions-eventbridge-sqs-sns.md) | Day 3 (11/25): Step Functions / EventBridge / SQS / SNS — Standard vs. Express, Retry / Catch, selection table |
| [week3-day4-aurora-rds.md](week3-day4-aurora-rds.md) | Day 4 (11/26): Aurora / RDS — Multi-AZ and read replicas, Serverless v2, Global Database |
| [week3-day5-dynamodb-s3.md](week3-day5-dynamodb-s3.md) | Day 5 (11/27): DynamoDB and S3 design — partition key design, storage classes and lifecycle, preparation notes for the weekend hands-on |
| [week3-weekend-hands-on-runbook.md](week3-weekend-hands-on-runbook.md) | Weekend hands-on runbook (11/28 component checks for S3→Lambda→DynamoDB, 11/29 connect with Step Functions and verify failure cases too) — verification steps and cleanup checklist |

### Week 4 (11/30–12/6): Deep dive into security / compliance / governance

| Sheet | Contents |
| --- | --- |
| [week4-kickoff.md](week4-kickoff.md) | Week 4 kickoff — deep dive into domain ②: IAM, KMS, networking, detection, governance; weekend hands-on with KMS-encrypted S3 + least-privilege IAM + Config detection |
| [week4-day1-iam-deep-dive.md](week4-day1-iam-deep-dive.md) | Day 1 (11/30): IAM deep dive — evaluation logic, federation, ABAC |
| [week4-day2-encryption-kms.md](week4-day2-encryption-kms.md) | Day 2 (12/1): Encryption and key management — KMS, multi-Region keys, post-quantum cryptography |
| [week4-day3-network-security.md](week4-day3-network-security.md) | Day 3 (12/2): Network security — WAF, Shield, Firewall Manager, VPC endpoints |
| [week4-day4-detection-audit.md](week4-day4-detection-audit.md) | Day 4 (12/3): Detection and audit — CloudTrail, Config, GuardDuty, Security Hub |
| [week4-day5-compliance-governance.md](week4-day5-compliance-governance.md) | Day 5 (12/4): Compliance and governance wrap-up — Control Tower, Audit Manager, Artifact, preparation notes for the weekend hands-on |
| [week4-weekend-hands-on-runbook.md](week4-weekend-hands-on-runbook.md) | Weekend hands-on runbook (12/5–6 KMS-encrypted S3 + least-privilege IAM + Config detection) — verification steps and cleanup checklist |

### Week 5 (12/7–13): Integrating domains ①② — solidifying the decision axes

| Sheet | Contents |
| --- | --- |
| [week5-kickoff.md](week5-kickoff.md) | Week 5 kickoff — final week of domain ①② input, integrating multi-account + data + compute + defense; weekend: oral recitation of the checkpoints and re-taking the 10 diagnostic questions |
| [week5-day1-multi-account-network.md](week5-day1-multi-account-network.md) | Day 1 (12/7): Integrated multi-account + network design — OU design, shared services account, choosing among Transit Gateway / VPC peering / PrivateLink |
| [week5-day2-data-architecture-decisions.md](week5-day2-data-architecture-decisions.md) | Day 2 (12/8): Data architecture decisions — how to choose among Aurora / DynamoDB / S3, multi-Region, caching |
| [week5-day3-compute-architecture-decisions.md](week5-day3-compute-architecture-decisions.md) | Day 3 (12/9): Compute architecture decisions — how to choose among Lambda / ECS·EKS / EC2, scaling and cost trade-offs |
| [week5-day4-defense-in-depth.md](week5-day4-defense-in-depth.md) | Day 4 (12/10): Defense in depth — one public web app scenario, from WAF / Shield → networking → IAM → KMS → detection and recording |
| [week5-day5-domains-1-2-review.md](week5-day5-domains-1-2-review.md) | Day 5 (12/11): Domains ①② wrap-up — integrated scenario questions and self-scoring, creating weakness notes, weekend wrap-up plan |

### Week 6 (12/14–20): Domain ⑤ Operational excellence and automation

| Sheet | Contents |
| --- | --- |
| [week6-kickoff.md](week6-kickoff.md) | Week 6 kickoff — covering Domain 5 in one week: IaC, CI/CD, DevSecOps, observability, operations automation; weekend: a small detect → auto-remediate → audit trail hands-on |
| [week6-day1-iac-decisions.md](week6-day1-iac-decisions.md) | Day 1 (12/14): IaC decisions — CloudFormation / CDK / Terraform, multi-account rollout with StackSets, drift detection and Config, division of roles with SCPs |
| [week6-day2-cicd-safe-deployment.md](week6-day2-cicd-safe-deployment.md) | Day 2 (12/15): CI/CD and safe deployment — multi-account pipelines, choosing among blue/green, canary, and rolling, automatic rollback conditions |
| [week6-day3-devsecops.md](week6-day3-devsecops.md) | Day 3 (12/16): DevSecOps — shift-left and security gate placement, Inspector/ECR scanning and severity gates, artifact signing and supply chain, the three layers of prevention, detection, and audit trail |
| [week6-day4-observability.md](week6-day4-observability.md) | Day 4 (12/17): Observability — division of labor among metrics, logs, and traces; CloudWatch with composite alarms and anomaly detection; X-Ray/ADOT and sampling; Synthetics/RUM; Application Signals with SLOs and error budgets; multi-account aggregation |
| [week6-day5-operations-automation.md](week6-day5-operations-automation.md) | Day 5 (12/18): Operations automation — the five-piece set of controlled automation (blast radius limits, circuit breaker, backoff/idempotency, approval, audit trail); SSM Automation runbooks and EventBridge-driven auto-remediation; execution-substrate selection; Service Quotas; predictive scaling; preparation notes for the weekend hands-on |
| [week6-weekend-hands-on-runbook.md](week6-weekend-hands-on-runbook.md) | Weekend hands-on runbook (12/19–20: detect unrestricted SSH on an unattached SG with Config → auto-remediate with an SSM Automation runbook → audit trail, plus approval, circuit breaker, and EventBridge wiring) — verification steps and cleanup checklist |

### Week 7 (12/21–27): Domain ④ Resilience, migration, and business continuity

| Sheet | Contents |
| --- | --- |
| [week7-kickoff.md](week7-kickoff.md) | Week 7 kickoff — working backward from RTO/RPO to backup/DR strategy and cost; weekend: a small DR exercise measuring actual RTO/RPO |
| [week7-day1-rto-rpo-backup-design.md](week7-day1-rto-rpo-backup-design.md) | Day 1 (12/21): RTO/RPO and backup design — AWS Backup, Vault Lock, cross-Region/cross-account copies, restore testing |
| [week7-day2-multi-region-dr.md](week7-day2-multi-region-dr.md) | Day 2 (12/22): The four multi-Region DR strategies — Backup & Restore / Pilot Light / Warm Standby / Multi-Site Active-Active, data layer and switchover |
| [week7-day3-migration-decisions.md](week7-day3-migration-decisions.md) | Day 3 (12/23): Migration decisions — the 7 Rs, MGN, DMS + CDC and SCT, the DataSync vs. Snowball Edge line |
| [week7-day4-resilience-validation-fis-gameday.md](week7-day4-resilience-validation-fis-gameday.md) | Day 4 (12/24): Validating resilience — FIS and GameDays, hypothesis, stop conditions, blast radius, validation stages and evidence |
| [week7-day5-business-continuity-integration.md](week7-day5-business-continuity-integration.md) | Day 5 (12/25): Integrated business-continuity judgment — BIA and tiering, requirements → strategy → cost → switchover → validation, degraded mode, bridge to Domain 3 |
| [week7-weekend-dr-exercise-runbook.md](week7-weekend-dr-exercise-runbook.md) | Weekend (12/26–27): DR exercise runbook — measure replication lag, restore, and switchover with S3 Versioning + CRR, then judge against the requirement tiers |

## How this works

- Each Day sheet follows a 60-minute format (read + questions + reflection).
- Before a hands-on, check the budget alert; afterwards, delete the resources and check Cost Explorer.
- Once the per-domain diagnostic scores are known, the plan will be rearranged to bring weak domains forward.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
