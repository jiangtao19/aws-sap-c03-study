<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第2週 週末ハンズオン・ランブック（土 11/21・日 11/22）

作成日：2026-11-20（金）／対象：第2週（11/16〜22）の週末ハンズオン
所要：週末合計 3〜4時間（土・日 各1.5〜2時間目安）。平日シート Day 1〜Day 4 の検証編で、新しい解説は含まない。
前提：SAA 取得済み・実務経験少なめの方向けに、手順と「確認すべき結果」を先に書いてある。詰まった点と所要時間はメモしておく（後で効く記録になる）。

## 始める前の確認（両日共通・5分）

- [ ] 予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`：月額コスト予算、実績 50%／80%／100%＋予測 100%、通知メールの承認済みか）。Budgets は通知のみで課金を止めない。
- [ ] 使うのはテスト用のアカウント／OU。ふだん使いのアカウントと混ぜない。root ユーザーでの日常作業はしない。
- [ ] リージョンは東京（ap-northeast-1）で統一する。

## 土曜 11/21：Organizations／OU／SCP の検証

目的：テスト用 OU に SCP を付け、「暗号化なし S3 作成・書き込みが拒否される」ことを実際に確認する。

### 手順

1. Organizations を有効化する（まだの場合のみ。すでに組織がある場合はこの手順は不要）。
2. テスト用 OU を作る（例：`TestOU`）。検証用のアカウントをこの OU に入れる。
3. SCP を1つ作る。Day 1 の CreateBucket 型と Day 2 の PutObject 型を**1つの SCP にまとめる**（暗号化強制は作成＋書き込みの2段構え。片方だけでは穴が残る）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedBucketCreation",
      "Effect": "Deny",
      "Action": "s3:CreateBucket",
      "Resource": "arn:aws:s3:::*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": ["AES256", "aws:kms"]
        },
        "Null": { "s3:x-amz-server-side-encryption": "true" }
      }
    },
    {
      "Sid": "DenyUnencryptedPutObject",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::*/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": ["AES256", "aws:kms"]
        },
        "Null": { "s3:x-amz-server-side-encryption": "true" }
      }
    }
  ]
}
```

4. 作った SCP をテスト用 OU にアタッチする。`FullAWSAccess` は残したままにする（外すと何もできなくなる）。
5. コンソールでポリシーの構文確認をしてからアタッチする。

### 確認すること（期待する結果）

- [ ] 暗号化なしで `CreateBucket` → **拒否される**（AccessDenied）。
- [ ] 暗号化あり（AES256 または aws:kms）で `CreateBucket` → **作れる**。
- [ ] 既存バケットへ暗号化なしで `PutObject` → **拒否される**。
- [ ] 余力があれば：リージョン制限 SCP（Day 2 §1 の型）で、東京以外での EC2 起動が拒否され、IAM ユーザー作成は通ることも確認する（IAM はグローバルサービスで `NotAction` に除外されているため）。

### 一番の落とし穴

- **管理アカウントでは SCP は効かない。**検証は必ずテスト用 OU のメンバーアカウントで行う。管理アカウントで試して「拒否されない」のは、設定ミスではなく仕様。
- メンバーアカウントの root も SCP の制限を受ける。管理アカウントの root は受けない。
- 拒否されなかったら見る順番：① SCP のアタッチ先はテスト用 OU／アカウントか（管理アカウントではないか）② ポリシーの構文・条件キー（`s3:x-amz-server-side-encryption`）③ SCP の反映を数分待つ ④ 成功ケース側は IAM ポリシーでも許可されているか（SCP は許可を与えない）。
- うまくいかない場合の代替：IAM ポリシー＋AWS Config ルールでの検証に切り替える（Day 2 §4 の予防・検出・記録の整理を参照）。

### 土曜の片付け

- [ ] 検証用バケットを削除する（作ったものがあれば）。
- [ ] SCP とテスト用 OU は、日曜の作業と干渉しないため残してよい。来週以降不要になったらデタッチしてから削除する。

## 日曜 11/22：VPC 2つ＋VPC Lattice の疎通確認

目的：VPC を2つ作り、VPC Lattice でサービスを公開して DNS 名で疎通確認する。認証を `NONE` から `AWS_IAM` に切り替えて、拒否されることも確認する。

### 手順

1. VPC を2つ作る。CIDR は重なっていてもよい（例：両方 `10.0.0.0/16`）。Lattice は L7・サービス単位で、CIDR の重なりが問題にならない点の確認にもなる。ピアリングや Transit Gateway なら重なりは不可。
2. サービスネットワークを作り、2つの VPC を関連付ける。1つの VPC が直接関連付けられるサービスネットワークは1つだけ、という点も覚えておく。
3. サービスを作る（リスナー：ポート・プロトコル、ルール、ターゲットグループ）。ターゲットグループの裏側は ALB／EC2／Lambda／IP のいずれか。
4. クライアント側の VPC から、サービスの DNS 名（`xxx.vpc-lattice-svcs.…`）を呼ぶ。クライアント側に相手 VPC へのルートや VPC ピアリングは要らない。

### 確認すること（期待する結果）

- [ ] 認証 `NONE` で、DNS 名での呼び出しが**通る**。
- [ ] 認証を `AWS_IAM` に切り替える。署名なしの呼び出しが**拒否される**。
- [ ] 署名あり（SigV4、署名名 `vpc-lattice-svcs`）の呼び出しが**通る**。呼び手の IAM ポリシー（`vpc-lattice-svcs:Invoke` の許可）も要る。
- [ ] 余力があれば：Lattice のアクセスログ（CloudWatch Logs／S3）で、誰がどのサービスを呼んだかを確認する。
- [ ] 所要時間と詰まった点をメモする。

### 覚えておく認証の3つの門（どれか1つでも拒否なら通らない）

1. 呼び手の IAM ポリシー（`vpc-lattice-svcs:Invoke`）
2. サービスネットワークの認証ポリシー（粗いガードレール）
3. サービスの認証ポリシー（細かい制御。例：`checkout` ロールだけが `POST /payments` を呼べる）

### 日曜の片付け（忘れずに）

- [ ] サービスを削除する。
- [ ] サービスネットワークを削除する。
- [ ] VPC 2つを削除する。
- [ ] Cost Explorer で当月の実績を1回確認する。
- [ ] 予算アラートのチェックリストで確認する（`week1-hands-on-budget-setup.md`）。

## 週末の自己採点（答えは作らない・キックオフのチェックポイント）

1. SCP で「特定リージョンでのリソース作成を禁止」したい。どのポリシー要素でどう書くか、IAM ポリシーとの違いは何か。
2. 3つの VPC 間でサービスを公開・発見したい。VPC Lattice と Transit Gateway＋PrivateLink の使い分け条件を2つ挙げよ。
3. 開発アカウントで誤って公開 S3 バケットが作られる事故を防ぐ。予防（SCP）・検出（Config）・記録（CloudTrail）の役割分担を説明せよ。

## 関連

- 週次プラン：`week2-kickoff.md`（週末ハンズオンの概要）
- Day 1 シート：`week2-day1-organizations-scp.md`（SCP 評価ロジック、CreateBucket 型）
- Day 2 シート：`week2-day2-scp-examples.md`（リージョン制限、PutObject 型、root への影響）
- Day 3 シート：`week2-day3-vpc-lattice.md`（Lattice の骨格、認証の3つの門、使い分け表）
- Day 4 シート：`week2-day4-hybrid-dns.md`（ハイブリッド接続と DNS。L3 と L7 の対比）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 2 Weekend Hands-On Runbook (Sat 11/21, Sun 11/22)

Created: 2026-11-20 (Fri) / Scope: Weekend hands-on for Week 2 (11/16–22)
Time required: 3–4 hours total over the weekend (about 1.5–2 hours each on Saturday and Sunday). This is the verification companion to the weekday sheets Day 1–Day 4 and contains no new explanations.
Assumptions: Written for someone who has passed SAA but has limited hands-on experience, with the steps and the "results to check" spelled out in advance. Note down where you got stuck and how long it took (that record pays off later).

## Before You Start (both days, 5 minutes)

- [ ] Confirm the budget alert is active (`week1-hands-on-budget-setup.md`: monthly cost budget, actuals at 50% / 80% / 100% + forecast at 100%, and whether the notification email has been approved). Budgets only notifies; it does not stop charges.
- [ ] Use a test account / OU. Do not mix it with your everyday account. Do not do routine work as the root user.
- [ ] Use the Tokyo Region (ap-northeast-1) consistently.

## Saturday 11/21: Verifying Organizations / OU / SCP

Goal: Attach an SCP to a test OU and actually confirm that "creating and writing to an unencrypted S3 bucket is denied."

### Steps

1. Enable Organizations (only if not already enabled; skip this step if an organization already exists).
2. Create a test OU (e.g., `TestOU`). Put the verification account in this OU.
3. Create one SCP. Combine the Day 1 CreateBucket pattern and the Day 2 PutObject pattern **into a single SCP** (enforcing encryption is a two-stage defense: creation + writes. Either one alone leaves a hole).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedBucketCreation",
      "Effect": "Deny",
      "Action": "s3:CreateBucket",
      "Resource": "arn:aws:s3:::*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": ["AES256", "aws:kms"]
        },
        "Null": { "s3:x-amz-server-side-encryption": "true" }
      }
    },
    {
      "Sid": "DenyUnencryptedPutObject",
      "Effect": "Deny",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::*/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": ["AES256", "aws:kms"]
        },
        "Null": { "s3:x-amz-server-side-encryption": "true" }
      }
    }
  ]
}
```

4. Attach the SCP you created to the test OU. Leave `FullAWSAccess` in place (removing it leaves you unable to do anything).
5. Check the policy syntax in the console before attaching it.

### What to Check (expected results)

- [ ] `CreateBucket` without encryption → **denied** (AccessDenied).
- [ ] `CreateBucket` with encryption (AES256 or aws:kms) → **succeeds**.
- [ ] `PutObject` without encryption to an existing bucket → **denied**.
- [ ] If you have time: with a Region-restriction SCP (the Day 2 §1 pattern), confirm that launching EC2 outside Tokyo is denied while creating an IAM user goes through (IAM is a global service and is excluded via `NotAction`).

### The Biggest Pitfall

- **SCPs do not apply to the management account.** Always verify in a member account in the test OU. Trying it in the management account and finding "it's not denied" is not a misconfiguration — it's by design.
- The root user of a member account is also subject to SCP restrictions. The root user of the management account is not.
- If it isn't denied, check in this order: ① Is the SCP attached to the test OU / account (not the management account)? ② Policy syntax and condition keys (`s3:x-amz-server-side-encryption`) ③ Wait a few minutes for the SCP to propagate ④ For the success case, is it also allowed by the IAM policy (an SCP grants no permissions)?
- Fallback if it doesn't work: switch to verifying with an IAM policy + AWS Config rule (see the prevention / detection / recording breakdown in Day 2 §4).

### Saturday Cleanup

- [ ] Delete the verification bucket (if you created one).
- [ ] The SCP and test OU can stay, as they won't interfere with Sunday's work. When they're no longer needed after next week, detach before deleting.

## Sunday 11/22: Two VPCs + VPC Lattice Connectivity Check

Goal: Create two VPCs, publish a service with VPC Lattice, and confirm connectivity via its DNS name. Switch authentication from `NONE` to `AWS_IAM` and confirm that requests are denied.

### Steps

1. Create two VPCs. Their CIDRs may overlap (e.g., both `10.0.0.0/16`). Lattice is L7 and service-based, so this also confirms that overlapping CIDRs are not a problem. With peering or Transit Gateway, overlap is not allowed.
2. Create a service network and associate the two VPCs with it. Also remember that a VPC can be directly associated with only one service network.
3. Create a service (listener: port and protocol, rules, target group). Behind the target group is one of ALB / EC2 / Lambda / IP.
4. From the client-side VPC, call the service's DNS name (`xxx.vpc-lattice-svcs.…`). The client side needs no route to the other VPC and no VPC peering.

### What to Check (expected results)

- [ ] With authentication set to `NONE`, calling via the DNS name **succeeds**.
- [ ] Switch authentication to `AWS_IAM`. An unsigned call is **denied**.
- [ ] A signed call (SigV4, signing name `vpc-lattice-svcs`) **succeeds**. The caller's IAM policy (permission for `vpc-lattice-svcs:Invoke`) is also required.
- [ ] If you have time: in the Lattice access logs (CloudWatch Logs / S3), check who called which service.
- [ ] Note down how long it took and where you got stuck.

### The Three Authentication Gates to Remember (a deny at any one of them blocks the call)

1. The caller's IAM policy (`vpc-lattice-svcs:Invoke`)
2. The service network auth policy (a coarse guardrail)
3. The service auth policy (fine-grained control; e.g., only the `checkout` role can call `POST /payments`)

### Sunday Cleanup (don't forget)

- [ ] Delete the service.
- [ ] Delete the service network.
- [ ] Delete the two VPCs.
- [ ] Check the current month's actuals once in Cost Explorer.
- [ ] Check against the budget alert checklist (`week1-hands-on-budget-setup.md`).

## Weekend Self-Check (no answers provided — kickoff checkpoints)

1. You want to use an SCP to "prohibit creating resources in a specific Region." Which policy elements do you use and how do you write it, and how does it differ from an IAM policy?
2. You want to publish and discover services across three VPCs. Give two criteria for choosing between VPC Lattice and Transit Gateway + PrivateLink.
3. Prevent accidents where a public S3 bucket is mistakenly created in a development account. Explain the division of roles among prevention (SCP), detection (Config), and recording (CloudTrail).

## Related

- Weekly plan: `week2-kickoff.md` (overview of the weekend hands-on)
- Day 1 sheet: `week2-day1-organizations-scp.md` (SCP evaluation logic, CreateBucket pattern)
- Day 2 sheet: `week2-day2-scp-examples.md` (Region restriction, PutObject pattern, effect on root)
- Day 3 sheet: `week2-day3-vpc-lattice.md` (Lattice framework, the three authentication gates, comparison table)
- Day 4 sheet: `week2-day4-hybrid-dns.md` (hybrid connectivity and DNS; L3 vs. L7 contrast)
- Budget alert: `week1-hands-on-budget-setup.md` (pre-hands-on guardrails, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee: 300 USD.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
