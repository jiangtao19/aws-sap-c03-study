<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 インプット期 第4週（11/30〜12/6）キックオフ

作成日：2026-11-27（金）／対象：インプット期①第3週（計画：11/16〜12/13 の分野①②）
前提：診断10問の分野別スコアは未報告のため、既定順（①アーキテクチャ設計と実装 25%、②セキュリティ/コンプライアンス/ガバナンス 25% の合計50%）で組んでいます。スコアが分かり次第、弱い分野を前に倒して組み替えます。返信不要です。
ペース：平日1時間＋週末3〜4時間（週8〜10時間想定、無理があれば調整可）。

## 今週のテーマ
1. 分野②セキュリティ／コンプライアンス／ガバナンスの深掘り（第2週のOrganizations／SCP、第3週のコンピュート／データに続く、分野①②の残りの柱）
2. 暗号化と鍵管理（KMS、ポスト量子暗号などC03の新規範囲を含む）
3. ハンズオン：暗号化と最小権限・検出の検証

## 平日（各60分）
- 月 11/30：IAMの深掘り（フェデレーション：SAML／OIDC、IAM Identity Center、クロスアカウントロール、権限境界、ABAC）。第2週のSCPと突き合わせて「組織の拒否」と「アカウント内の許可」の役割分担を整理する。
- 火 12/1：暗号化と鍵管理（KMSのCMK・キーポリシー・グラント、マルチリージョンキー、CloudHSM、Secrets Manager／Parameter Store、S3・RDS・EBSの暗号化）。C03新規範囲のポスト量子暗号（PQC）の位置づけも確認する。
- 水 12/2：ネットワークセキュリティ（WAF、Shield Advanced、Firewall Manager、VPCエンドポイントとPrivateLink）。第2週のセキュリティグループ／NACLとの使い分けを整理する。
- 木 12/3：検出と監査（CloudTrail、Config、GuardDuty、Security Hub、Inspector、Macie）。「予防・検出・記録」の3層で、第2週のチェックポイント3問目とつなげる。
- 金 12/4：コンプライアンスとガバナンスの総仕上げ（Control Tower、Audit Manager、Artifact、マルチアカウント戦略）。分野②全体の整理と、週末ハンズオンの準備（検証項目メモ）。

## 週末（3〜4時間、ハンズオン中心）
- 土・日：KMSのCMKで暗号化したS3バケットを作り、最小権限のIAMロールからのみ読み書きできることを確認する。Configルールで「未暗号化バケット」を検出させ、CloudTrailで誰が何をしたか追えることも確かめる。うまくいかない場合は、まずキーポリシー→IAMポリシー→バケットポリシーの順に切り分ける。
- 始める前に予算アラートが有効か確認し（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除してCost Explorerで確認する。所要時間と詰まった点をメモ（実務経験が少なめな分、この記録が後で効きます）。
- 最後に今週のトピックで自作問題を3問解いて自己採点。

## チェックポイント（週末の自己採点用・答えは作りません）
1. 別アカウントのLambdaから、自アカウントのKMSで暗号化したS3オブジェクトを読ませたい。キーポリシー・IAMポリシー・バケットポリシーのどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。
2. 公開WebアプリへのDDoSとSQLインジェクションを防ぎたい。Shield Advanced、WAF、Firewall Manager、セキュリティグループの役割分担を説明せよ。
3. 開発アカウントで暗号化なしのRDSが作られた事故を防ぎたい。予防（SCP／Control Tower）・検出（Config／GuardDuty）・記録（CloudTrail）の役割分担を説明せよ。

## 来週（12/7〜13）予告
分野①②のインプット期の最終週。第2〜4週の進み具合とチェックポイントの結果で、補強する分野を決めて総仕上げに入ります。その後は第6週（12/14〜）から分野⑤④③＋生成AI（Bedrock）に進む予定です。

## メモ
- 合格ラインは 720/1000（C03 公式ガイド記載、予約時に再確認）。
- 受験料 300 USD。SAA 合格時の 50% バウチャーが手元の fallback。毎週月曜のキャンペーン監視（次回 11/30 10:09）は別途、変更があれば知らせます。
- 前週の振り返り：第3週はコンピュート／サーバーレス（Lambda、ECS/EKS、Step Functions）とデータ設計（Aurora、DynamoDB、S3）を扱い、週末ハンズオン（11/28〜29、サーバーレスパイプライン）のランブックは `week3-weekend-hands-on-runbook.md` にあります。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Input Phase Week 4 (11/30–12/6) Kickoff

Created: 2026-11-27 (Fri) / Target: Input Phase ① Week 3 (plan: Domains ①② from 11/16 to 12/13)
Assumption: Since the domain-by-domain scores for the 10 diagnostic questions have not yet been reported, this is organized in the default order (① Architecture design and implementation 25%, ② Security/compliance/governance 25%, for a total of 50%). As soon as the scores are known, weaker domains will be moved earlier and the plan rearranged. No reply is needed.
Pace: 1 hour on weekdays + 3–4 hours on the weekend (assuming 8–10 hours per week; adjustable if that is too much).

## This Week's Themes
1. A deep dive into Domain ② Security / Compliance / Governance (the remaining pillar of Domains ①②, following Week 2's Organizations / SCPs and Week 3's compute / data)
2. Encryption and key management (including new C03 scope such as KMS and post-quantum cryptography)
3. Hands-on: Verifying encryption, least privilege, and detection

## Weekdays (60 minutes each)
- Mon 11/30: IAM deep dive (federation: SAML / OIDC, IAM Identity Center, cross-account roles, permissions boundaries, ABAC). Compare this with Week 2's SCPs and organize the division of roles between "organization-level denial" and "permission within an account."
- Tue 12/1: Encryption and key management (KMS CMKs, key policies, and grants, multi-Region keys, CloudHSM, Secrets Manager / Parameter Store, and encryption for S3, RDS, and EBS). Also confirm where post-quantum cryptography (PQC), new scope in C03, fits in.
- Wed 12/2: Network security (WAF, Shield Advanced, Firewall Manager, VPC endpoints and PrivateLink). Organize how these are used differently from Week 2's security groups / NACLs.
- Thu 12/3: Detection and auditing (CloudTrail, Config, GuardDuty, Security Hub, Inspector, Macie). Connect this to Question 3 of the Week 2 checkpoint through the three layers of "prevention, detection, and recording."
- Fri 12/4: Final wrap-up of compliance and governance (Control Tower, Audit Manager, Artifact, multi-account strategy). Organize Domain ② as a whole and prepare for the weekend hands-on (notes on items to verify).

## Weekend (3–4 hours, hands-on focused)
- Sat–Sun: Create an S3 bucket encrypted with a KMS CMK and confirm that it can be read from and written to only from a least-privilege IAM role. Have a Config rule detect an "unencrypted bucket," and also verify that CloudTrail lets you trace who did what. If things do not work, troubleshoot in the order of key policy → IAM policy → bucket policy first.
- Before starting, confirm that the budget alert is enabled (`week1-hands-on-budget-setup.md`); when finished, delete the resources you created and check in Cost Explorer. Note how long it took and where you got stuck (given limited hands-on experience, this record will pay off later).
- Finally, solve 3 self-made questions on this week's topics and grade yourself.

## Checkpoint (for weekend self-grading; no answers will be provided)
1. You want a Lambda function in another account to read an S3 object encrypted with KMS in your own account. Explain what to write where in the key policy, IAM policy, and bucket policy, together with why just one place is not enough.
2. You want to protect a public web application from DDoS and SQL injection. Explain the division of roles among Shield Advanced, WAF, Firewall Manager, and security groups.
3. You want to prevent an incident in which an unencrypted RDS instance is created in a development account. Explain the division of roles among prevention (SCPs / Control Tower), detection (Config / GuardDuty), and recording (CloudTrail).

## Preview of Next Week (12/7–13)
The final week of the input phase for Domains ①②. Based on progress in Weeks 2–4 and the checkpoint results, decide which domains to reinforce and move into the final wrap-up. After that, from Week 6 (12/14 onward), the plan is to move on to Domains ⑤④③ + generative AI (Bedrock).

## Notes
- The passing score is 720/1000 (as stated in the official C03 guide; reconfirm when booking).
- The exam fee is 300 USD. The 50% voucher from passing SAA is the fallback on hand. The campaign watch every Monday (next run 11/30 10:09) is separate; you will be notified if anything changes.
- Review of the previous week: Week 3 covered compute / serverless (Lambda, ECS/EKS, Step Functions) and data design (Aurora, DynamoDB, S3), and the runbook for the weekend hands-on (11/28–29, serverless pipeline) is in `week3-weekend-hands-on-runbook.md`.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
