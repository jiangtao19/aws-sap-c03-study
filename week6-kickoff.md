<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週（12/14〜20）キックオフ

作成日：2026-12-14（月）／対象：第6週（第6〜9週で分野⑤④③＋生成AI（Bedrock）へ進む、その1週目）
前提：第5週週末の自己採点・診断スコアはまだ届いていないため、既定順で組んでいます。後から送ってもらえれば、自己採点×と診断誤答が重なった論点を最優先に補強へ反映します。
ペース：平日1時間＋週末3〜4時間（週8〜10時間想定、無理があれば調整可）。

## 今週のテーマ
1. 分野⑤運用上の優秀性とオートメーション（20%）を1週間で通す。第2〜5週で設計したものを「どう安全に変え、どう見て、どう直すか」の週
2. 判断の軸は3つ：変更の安全性（IaC・CI/CD・段階的デプロイ）、見える化（メトリクス／ログ／トレースとSLO）、制御付き自動化（自動修復にサーキットブレーカーと証跡を付ける）
3. 分野①②との接続を意識する：StackSetsはOrganizations、DevSecOpsは検出・監査、自動修復は統治の延長として読む

## 平日（各60分）
- 月 12/14 Day 1：IaCの意思決定（タスク5.1。CloudFormation vs CDK、StackSetsのマルチアカウント展開、drift検出、policy as code、IaC内のシークレットの置き場所）。第2週Organizations／SCP・第4週統治と接続する。
- 火 12/15 Day 2：CI/CDと安全なデプロイ（タスク5.2前半。マルチアカウントパイプライン、blue/green・canary・rollingの選び方、自動ロールバック条件）。
- 水 12/16 Day 3：DevSecOps（タスク5.2後半。Inspector／ECRスキャン、アーティファクト署名、パイプライン内のセキュリティゲート、Bedrock Evaluationsの位置づけ）。第4週検出・監査と接続する。
- 木 12/17 Day 4：可観測性（タスク5.3。CloudWatch、X-Ray／ADOT、Container Insights、Synthetics／RUM、Application SignalsとSLO、マルチアカウント集約）。
- 金 12/18 Day 5：運用自動化（タスク5.4。Systems Manager Automation runbook、EventBridge駆動の自動修復と制御：サーキットブレーカー・バックオフ・blast radius制限・承認ステップ・証跡、Service Quotas、予測スケーリング）。週次GitHubバッチ日（当週シートを承認1回で一括アップロード）。

## 週末（3〜4時間、小さなハンズオン中心）
- 土・日：CloudFormation StackSetまたはSSM Automation runbookで「検出→自動修復→証跡」を1本通す小さなハンズオン。始める前に予算アラートの確認を忘れずに（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除してCost Explorerで確認する。
- 分野①②の任意ハンズオン（VPC＋PrivateLink＋KMS暗号化S3）が未実施なら、今週の題材と統合するか順延するかは、使える時間で決める。無理に両方はやらない。
- 仕上げに、下のチェックポイント3問を答えを見ずに口頭で再現し、曖昧だった論点を弱点メモに1行ずつ残す。

## チェックポイント（週末の自己採点用・答えは作りません）
1. 50のアカウントに同じベースライン（暗号化・ログ・タグ）を配りたい。CloudFormation StackSetsと各アカウントへの個別デプロイのどちらを選び、driftが起きたらどう検出・是正するか。SCPとの役割分担も含めて説明せよ。
2. 本番デプロイでblue/green、canary、rollingのどれを選ぶか。ロールバックの速さ、コスト、検証範囲の観点で使い分けと、自動ロールバックの発火条件（どのメトリクスを何分見るか）を説明せよ。
3. 「検出したら自動で直す」仕組みが暴走して障害を広げるシナリオを1つ挙げ、サーキットブレーカー・バックオフ・blast radius制限・承認ステップのどれをどこに入れれば止められるか説明せよ。

## 来週（12/21〜）予告
第7週は分野④回復力・移行・事業継続性へ進む予定。第6週の弱点メモと、届いた自己採点・診断スコア次第で、分野③④の順序や厚みは組み替える。年末年始は軽めでも可。

## メモ
- 合格ラインは 720/1000（SAP-C03公式ガイド記載、予約時に再確認）。
- 受験料 300 USD。SAA合格時の50%バウチャーが手元のfallback。SAP対象キャンペーンの週次監視は月曜午前に別途行い、新しい対象キャンペーンが見つかった場合のみ知らせます。
- 前週の振り返り：第5週は分野①②の統合（マルチアカウント＋ネットワーク、データ、コンピュート、防御の深さ、総仕上げ）。今週からは設計したものを運用する側の判断に入る。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 6 (12/14–20) Kickoff

Created: 2026-12-14 (Mon) / Scope: Week 6 (the first of Weeks 6–9, which move into Domains 5, 4, and 3 plus generative AI (Bedrock))
Premise: The Week 5 weekend self-scores and diagnostic scores have not arrived yet, so this week follows the default order. If you send them later, the points where a self-score × overlaps with a diagnostic miss will be reflected in reinforcement with top priority.
Pace: 1 hour on weekdays + 3–4 hours on the weekend (8–10 hours per week assumed; adjustable if that is too much).

## Themes for this week
1. Cover Domain 5, Operational Excellence and Automation (20%), in one week. This is the week of "how to change it safely, how to see it, and how to fix it" for what was designed in Weeks 2–5.
2. Three decision axes: safety of change (IaC, CI/CD, progressive deployment), visibility (metrics / logs / traces and SLOs), and controlled automation (adding circuit breakers and an audit trail to auto-remediation).
3. Keep the connections to Domains 1 and 2 in mind: read StackSets as an extension of Organizations, DevSecOps as an extension of detection and audit, and auto-remediation as an extension of governance.

## Weekdays (60 minutes each)
- Mon 12/14 Day 1: IaC decisions (Task 5.1. CloudFormation vs. CDK, multi-account rollout with StackSets, drift detection, policy as code, where secrets belong in IaC). Connects to Week 2's Organizations/SCP and Week 4's governance.
- Tue 12/15 Day 2: CI/CD and safe deployment (first half of Task 5.2. Multi-account pipelines, choosing between blue/green, canary, and rolling, and automatic rollback conditions).
- Wed 12/16 Day 3: DevSecOps (second half of Task 5.2. Inspector / ECR scanning, artifact signing, security gates inside the pipeline, and where Bedrock Evaluations fits). Connects to Week 4's detection and audit.
- Thu 12/17 Day 4: Observability (Task 5.3. CloudWatch, X-Ray / ADOT, Container Insights, Synthetics / RUM, Application Signals and SLOs, multi-account aggregation).
- Fri 12/18 Day 5: Operations automation (Task 5.4. Systems Manager Automation runbooks, EventBridge-driven auto-remediation and its controls: circuit breakers, backoff, blast radius limits, approval steps, and audit trails; Service Quotas; predictive scaling). Weekly GitHub batch day (this week's sheets are uploaded together with a single approval).

## Weekend (3–4 hours, centered on a small hands-on)
- Sat–Sun: A small hands-on that runs one thread of "detect → auto-remediate → audit trail" using a CloudFormation StackSet or an SSM Automation runbook. Before starting, don't forget to check the budget alert (`week1-hands-on-budget-setup.md`); when finished, delete the resources you created and confirm in Cost Explorer.
- If the optional Domains 1–2 hands-on (VPC + PrivateLink + KMS-encrypted S3) has not been done yet, decide based on the time available whether to merge it with this week's topic or postpone it. Don't force both.
- To wrap up, recite the three checkpoints below out loud without looking at any answers, and leave one line per fuzzy point in your weakness memo.

## Checkpoints (for weekend self-scoring; no answers provided)
1. You want to distribute the same baseline (encryption, logging, tags) to 50 accounts. Choose between CloudFormation StackSets and deploying to each account individually, and explain how you would detect and correct drift, including the division of roles with SCPs.
2. For a production deployment, choose between blue/green, canary, and rolling. Explain how to choose among them in terms of rollback speed, cost, and validation scope, plus the trigger conditions for automatic rollback (which metrics, watched for how many minutes).
3. Give one scenario where a "detect and automatically fix" mechanism runs away and spreads an outage, and explain where you would insert circuit breakers, backoff, blast radius limits, and approval steps to stop it.

## Preview of next week (from 12/21)
Week 7 is planned to move into Domain 4, Resilience, Migration, and Business Continuity. Depending on this week's weakness memo and any self-scores and diagnostic scores that arrive, the order and depth of Domains 3 and 4 may be rearranged. A lighter pace over the year-end and New Year period is fine.

## Notes
- The passing score is 720/1000 (as stated in the official SAP-C03 guide; recheck at booking time).
- Exam fee: 300 USD. The 50% voucher from passing SAA is the fallback on hand. The weekly watch for SAP-eligible campaigns runs separately on Monday mornings; you will be notified only if a new eligible campaign is found.
- Look back at last week: Week 5 integrated Domains 1 and 2 (multi-account + networking, data, compute, defense in depth, and the wrap-up). From this week, the focus shifts to the decisions involved in operating what was designed.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
