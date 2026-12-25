<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週（12/21〜27）キックオフ

作成日：2026-12-18（金）前倒し作成／対象：第7週（分野④回復力・移行・事業継続性 15%）
前提：第6週週末ハンズオンとDay 5タップ式チェックの結果はまだのため、既定順で組んでいます。弱点が分かれば、該当論点を今週のどこかへ差し込みます。
ペース：平日1時間＋週末3〜4時間。来週（12/28〜1/3）は年末年始のため、軽めにするか通常ペースかは週の初めに決めます。

## 今週のテーマ
1. 「壊れたらどう戻すか」を数字で決める週。RTO（復旧までの時間）とRPO（失ってよいデータ量）から、バックアップ／DR方式とコストを逆算する
2. 判断の軸は3つ：障害の範囲（AZ／リージョン／アカウント）、データの戻し方（バックアップ・レプリケーション・再構築）、切り替えの自動化と検証（フェイルオーバーを試したことがあるか）
3. 分野⑤との接続：先週の検出→自動修復→証跡は、今週のフェイルオーバー検知と切り替え判断の土台になる

## 平日（各60分）
- 月 12/21 Day 1：RTO／RPOとバックアップ設計（AWS Backup、Backup Vault Lock、クロスリージョン／クロスアカウントコピー、復元テスト）。「バックアップがある」と「戻せる」の違いを押さえる。
- 火 12/22 Day 2：マルチリージョンDRの4方式（backup & restore、pilot light、warm standby、multi-site active/active）。RTO／RPO・コスト・複雑さのトレードオフと、Route 53／Global Acceleratorの切り替え。
- 水 12/23 Day 3：移行の意思決定（Application Migration Service、DMS、DataSync、Snowball系、移行の7つのR）。オンライン移行とダウンタイム許容の境目、切り戻し計画。
- 木 12/24 Day 4：回復力の検証（Fault Injection Service、AZ障害の想定、GameDay、Service Quotasと上限緩和、依存サービスの劣化運転）。「設計した」から「試した」へ。
- 金 12/25 Day 5：事業継続の統合判断（DR＋移行＋運用自動化の複合シナリオ、コスト最適化＝分野③への橋渡し）。週次GitHubバッチ日（当週シートを承認1回で一括アップロード）。

## 週末（3〜4時間、小さなハンズオン中心）
- 土・日：小さなDR演習を1本。例：S3バージョニング＋クロスリージョンレプリケーション、またはRDSスナップショットからの復元を実際に計測し、実測RTO／RPOをメモする。始める前に予算アラート確認（`week1-hands-on-budget-setup.md`）、終わったらリソース削除とCost Explorer確認。
- 第6週の検出→自動修復→証跡ハンズオンが未実施なら、無理に両方はやらず、どちらか1本に絞る。
- 仕上げに下のチェックポイント3問を答えを見ずに口頭で再現し、曖昧だった論点を弱点メモに1行ずつ残す。

## チェックポイント（週末の自己採点用・答えは作りません）
1. RTO 1時間・RPO 5分の要件で、pilot lightとwarm standbyのどちらを選ぶか。データ層（Aurora Global Database等）とアプリ層それぞれの戻し方、月額コストの桁感を含めて説明せよ。
2. オンプレの基幹DBをAWSへ移行する。ダウンタイム4時間まで許容できる場合と、ほぼゼロが必須の場合で、DMSの使い方と切り替え・切り戻し手順がどう変わるか説明せよ。
3. 「マルチAZだから大丈夫」と言い切れない障害を2つ挙げ、それぞれFault Injection ServiceやGameDayでどう検証し、劣化運転（degraded mode）をどう設計するか説明せよ。

## 来週（12/28〜）予告
第8週は分野③コスト最適化（15%）＋生成AI（Bedrock）へ進む予定。年末年始のため、通常ペースか、復習中心の軽めペースかは今週の初めに決めます。

## メモ
- 合格ラインは 720/1000（SAP-C03公式ガイド記載、予約時に再確認）。受験料 300 USD、SAA合格時の50%バウチャーがfallback。
- SAP対象キャンペーンの週次監視は月曜午前に別途行い、新しい対象キャンペーンが見つかった場合のみ知らせます。
- 前週の振り返り：第6週は分野⑤（IaC、CI/CD、DevSecOps、可観測性、運用自動化）。Day 3・4チェックは5/6で、弱点はOIDC短期クレデンシャルの1点でした。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 (12/21–27) Kickoff

Created: Fri 2026-12-18 (prepared ahead) / Scope: Week 7 (Domain 4, Resilience, Migration, and Business Continuity, 15%)
Premise: The Week 6 weekend hands-on and Day 5 tap-check results are not in yet, so this week follows the default order. Once weak points are known, they will be slotted into this week.
Pace: 1 hour on weekdays + 3–4 hours on the weekend. Next week (12/28–1/3) spans the year-end/New Year holidays, so whether to go light or keep the normal pace will be decided at the start of this week.

## Themes for this week
1. A week of deciding "how we come back when it breaks" in numbers: work backward from RTO (time to recover) and RPO (data loss you can tolerate) to the backup/DR approach and its cost.
2. Three decision axes: blast radius of the failure (AZ / Region / account), how data comes back (backup, replication, rebuild), and automating and rehearsing the switch (have you ever actually failed over?).
3. Connection to Domain 5: last week's detect → auto-remediate → audit trail is the foundation for this week's failover detection and switchover decisions.

## Weekdays (60 minutes each)
- Mon 12/21 Day 1: RTO/RPO and backup design (AWS Backup, Backup Vault Lock, cross-Region/cross-account copies, restore testing). Pin down the difference between "we have backups" and "we can restore."
- Tue 12/22 Day 2: The four multi-Region DR strategies (backup & restore, pilot light, warm standby, multi-site active/active). RTO/RPO, cost, and complexity trade-offs, plus Route 53 / Global Accelerator switchover.
- Wed 12/23 Day 3: Migration decisions (Application Migration Service, DMS, DataSync, the Snow family, the 7 Rs of migration). Where online migration vs. tolerated downtime divides, and rollback planning.
- Thu 12/24 Day 4: Proving resilience (Fault Injection Service, AZ-failure assumptions, GameDays, Service Quotas and limit increases, degraded operation when dependencies fail). From "designed" to "tested."
- Fri 12/25 Day 5: Integrated business-continuity judgment (combined DR + migration + operations-automation scenarios, and a bridge into Domain 3, cost optimization). Weekly GitHub batch day (this week's sheets are uploaded together with a single approval).

## Weekend (3–4 hours, centered on a small hands-on)
- Sat–Sun: One small DR exercise. For example, S3 Versioning + cross-Region replication, or actually timing a restore from an RDS snapshot and noting the measured RTO/RPO. Check the budget alert first (`week1-hands-on-budget-setup.md`); when finished, delete the resources and confirm in Cost Explorer.
- If the Week 6 detect → auto-remediate → audit-trail hands-on is still undone, do not force both; pick one.
- To wrap up, recite the three checkpoints below out loud without looking at any answers, and leave one line per fuzzy point in your weakness memo.

## Checkpoints (for weekend self-scoring; no answers provided)
1. With requirements of RTO 1 hour and RPO 5 minutes, choose between pilot light and warm standby. Explain how the data layer (e.g., Aurora Global Database) and the app layer each come back, including the order of magnitude of monthly cost.
2. You are migrating an on-premises core database to AWS. Explain how DMS usage and the cutover/rollback procedure change between allowing up to 4 hours of downtime and requiring near-zero downtime.
3. Name two failures where "it's Multi-AZ, so we're fine" does not hold, and explain how you would test each with Fault Injection Service or a GameDay, and how you would design degraded-mode operation.

## Preview of next week (from 12/28)
Week 8 is planned to move into Domain 3, Cost Optimization (15%), plus generative AI (Bedrock). Because of the year-end/New Year holidays, whether to keep the normal pace or go light with review-focused sheets will be decided at the start of this week.

## Notes
- The passing score is 720/1000 (as stated in the official SAP-C03 guide; recheck at booking time). Exam fee: 300 USD, with the 50% voucher from passing SAA as the fallback.
- The weekly watch for SAP-eligible campaigns runs separately on Monday mornings; you will be notified only if a new eligible campaign is found.
- Look back at last week: Week 6 covered Domain 5 (IaC, CI/CD, DevSecOps, observability, operations automation). The Day 3–4 check was 5/6, with the single weak point being OIDC short-term credentials.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
