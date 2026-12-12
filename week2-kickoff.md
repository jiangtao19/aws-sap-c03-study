<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 インプット期 第2週（11/16〜22）キックオフ

作成日：2026-11-13（金）／対象：インプット期①第1週（計画：11/16〜12/13 の分野①②）
前提：診断10問の分野別スコアは未報告のため、既定順（①アーキテクチャ設計と実装 25%、②セキュリティ/コンプライアンス/ガバナンス 25% の合計50%）で組んでいます。スコアが分かり次第、弱い分野を前に倒して組み替えます。返信不要です。
ペース：平日1時間＋週末3〜4時間（週8〜10時間想定、無理があれば調整可）。

## 今週のテーマ
1. AWS Organizations と SCP（組織全体のガバナンス、拒否ポリシーの設計）
2. ネットワーク設計（VPC、VPC Lattice、ハイブリッド接続、DNS）
3. ハンズオン：SCP とネットワークの検証

## 平日（各60分）
- 月 11/16：Organizations の概念整理（OU 設計、SCP の評価ロジック＝明示的拒否が最優先、フルマネージドポリシー）。公式試験ガイドの分野②該当箇所を読む。
- 火 11/17：SCP の実例で考える（暗号化なし S3 作成の拒否、リージョン制限、root への影響）。診断 Q3 の解説と突き合わせ。
- 水 11/18：ネットワーク基礎の再確認（VPC サブネット設計、NAT/IGW、セキュリティグループと NACL の使い分け）。分野①の土台。
- 木 11/19：VPC Lattice（サービス間通信、マルチアカウント/マルチ VPC）。C03 の新規範囲として重点。
- 金 11/20：ハイブリッド接続（Direct Connect / VPN、Route 53 Resolver）と DNS 設計。週末ハンズオンの準備（検証項目メモ）。

## 週末（3〜4時間、ハンズオン中心）
- 土：Organizations を有効化し、テスト用 OU と SCP を1つ作る。「暗号化なしの S3 バケット作成が拒否される」ことを実際に確認。うまくいかない場合は IAM ポリシー＋AWS Config ルールでの代替検証に切り替え。
- 日：VPC を2つ作り、VPC Lattice でサービスを公開して疎通確認。所要時間と詰まった点をメモ（実務経験が少なめな分、この記録が後で効きます）。最後に今週のトピックで自作問題を3問解いて自己採点。

## チェックポイント（週末の自己採点用・答えは作りません）
1. SCP で「特定リージョンでのリソース作成を禁止」したい。どのポリシー要素でどう書くか、IAM ポリシーとの違いは何か。
2. 3つの VPC 間でサービスを公開・発見したい。VPC Lattice と Transit Gateway＋PrivateLink の使い分け条件を2つ挙げよ。
3. 開発アカウントで誤って公開 S3 バケットが作られる事故を防ぐ。予防（SCP）・検出（Config）・記録（CloudTrail）の役割分担を説明せよ。

## 来週（11/23〜29）予告
分野①の続き：コンピュート/コンテナ/サーバーレス（ECS/EKS/Lambda、Step Functions）とデータ（Aurora、DynamoDB、S3 設計）。ハンズオンはサーバーレスパイプラインの構築を予定。

## メモ
- 合格ラインは 720/1000（C03 公式ガイド記載、予約時に再確認）。
- 受験料 300 USD。SAA 合格時の 50% バウチャーと毎週月曜のキャンペーン監視（次回 11/16）は別途、変更があれば知らせます。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Input Phase Week 2 (11/16-22) Kickoff

Created: 2026-11-13 (Fri) / Target: Input Phase 1, Week 1 (plan: Domains 1 and 2, 11/16-12/13)
Premise: Since the domain-by-domain scores from the 10-question diagnostic have not yet been reported, this is organized in the default order (Domain 1: Architecture Design and Implementation, 25%, and Domain 2: Security / Compliance / Governance, 25%, for a combined 50%). Once the scores are known, weaker domains will be moved earlier and the plan rearranged. No reply is needed.
Pace: 1 hour on weekdays + 3-4 hours on weekends (assuming 8-10 hours per week; adjustable if that is too much).

## This Week's Themes
1. AWS Organizations and SCPs (organization-wide governance and designing deny policies)
2. Network design (VPC, VPC Lattice, hybrid connectivity, DNS)
3. Hands-on: Verifying SCPs and networking

## Weekdays (60 minutes each)
- Mon 11/16: Organize the concepts of Organizations (OU design, SCP evaluation logic = explicit deny takes top priority, fully managed policies). Read the relevant Domain 2 sections of the official exam guide.
- Tue 11/17: Think through practical SCP examples (denying creation of unencrypted S3 buckets, region restrictions, impact on root). Compare against the explanation for diagnostic Q3.
- Wed 11/18: Review network fundamentals (VPC subnet design, NAT/IGW, when to use security groups vs. NACLs). The foundation for Domain 1.
- Thu 11/19: VPC Lattice (service-to-service communication, multi-account / multi-VPC). A focus area as new scope in C03.
- Fri 11/20: Hybrid connectivity (Direct Connect / VPN, Route 53 Resolver) and DNS design. Prepare for the weekend hands-on (notes on items to verify).

## Weekend (3-4 hours, hands-on focused)
- Sat: Enable Organizations and create a test OU and one SCP. Actually verify that "creation of an unencrypted S3 bucket is denied." If that does not work, switch to alternative verification using an IAM policy + AWS Config rule.
- Sun: Create two VPCs, publish a service with VPC Lattice, and verify connectivity. Note how long it took and where you got stuck (since hands-on AWS experience is limited, this record will pay off later). Finally, solve 3 self-made questions on this week's topics and grade yourself.

## Checkpoints (for weekend self-grading; no answers provided)
1. You want to use an SCP to "prohibit resource creation in a specific region." Which policy elements would you use and how would you write it, and how does it differ from an IAM policy?
2. You want to publish and discover services across 3 VPCs. Give 2 criteria for choosing between VPC Lattice and Transit Gateway + PrivateLink.
3. Prevent an incident where a public S3 bucket is accidentally created in a development account. Explain the division of roles among prevention (SCP), detection (Config), and recording (CloudTrail).

## Preview of Next Week (11/23-29)
Continuation of Domain 1: Compute / containers / serverless (ECS/EKS/Lambda, Step Functions) and data (Aurora, DynamoDB, S3 design). The hands-on is planned to be building a serverless pipeline.

## Notes
- The passing score is 720/1000 (as stated in the official C03 guide; reconfirm at booking).
- The exam fee is 300 USD. The 50% voucher from passing SAA and the weekly Monday campaign watch (next on 11/16) are handled separately; you will be notified if anything changes.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
