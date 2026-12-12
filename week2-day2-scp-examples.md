<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第2週 Day 2（火 11/17）学習シート：SCP の実例で考える

所要：60分（復習10分＋実例30分＋問題20分）。分野②（セキュリティ/コンプライアンス/ガバナンス）。Day 1 の続きで、週末ハンズオンで使うポリシーを2つ、型として押さえる。

## 0. 復習：Day 1 の3点と診断 Q3（10分）

- SCP は「許可」ではなく「上限（ガードレール）」。IAM で許可されていても、SCP で拒否されれば使えない。
- 明示的拒否（Explicit Deny）が最優先。Allow は全レベルで揃って初めて通る。
- SCP は管理アカウントには効かない。メンバーアカウントにのみ適用される。

診断 Q3（分野②）の振り返り：開発アカウントで「暗号化されていない S3 バケットの作成を組織全体で禁止し、禁止操作はそもそも実行できないようにしたい」——正解は **C. 組織のルートに SCP を適用し、暗号化なしの S3 作成を拒否する**。B の AWS Config は違反の「検出」のみ、D の CloudTrail は「記録」のみで、実行そのものを防げない。今日はこの「予防（SCP）・検出（Config）・記録（CloudTrail）の役割分担」を実例で確認する。

## 1. 実例①：リージョン制限の SCP（15分）

「ap-northeast-1（東京）以外でのリソース作成を禁止する」定番の型。条件キーは `aws:RequestedRegion`。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllOutsideTokyo",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "budgets:*",
        "waf:*",
        "cloudfront:*",
        "globalaccelerator:*",
        "sts:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-northeast-1"
        }
      }
    }
  ]
}
```

押さえるポイントは3つ。

1. **グローバル系サービスは `NotAction` で除外する**。IAM や Route 53、Organizations などリージョンを持たないサービスは `aws:RequestedRegion` が付かないため、除外しないとコンソールへのサインインや権限管理そのものが壊れる。試験でも「リージョン制限を入れたら IAM が使えなくなった、なぜか」という形で問われやすい。
2. **`NotAction` は「この操作以外すべて」が対象**、という指定。`Action` とは逆向きなので、読み間違いに注意。
3. **SCP は上限にすぎない**。この SCP があっても、IAM ポリシーで許可されていない操作はできない。リージョン制限は「東京以外を封じる」だけで、「東京での操作を許可する」わけではない。

## 2. 実例②：暗号化の強制は「作成」と「書き込み」の2段構え（15分）

Day 1 で扱ったのはバケット「作成」の拒否だった。だが既存バケットへの未暗号化の書き込みは、それだけでは防げない。

```json
{
  "Version": "2012-10-17",
  "Statement": [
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

- Day 1 の型（`s3:CreateBucket` を拒否）と条件の書き方は同じ。違うのは対象のアクションとリソース（`arn:aws:s3:::*/*`＝バケット内のオブジェクト）だけ。
- つまり「暗号化なし S3 を防ぐ」には、**作成時（CreateBucket）と書き込み時（PutObject）の両方に Deny が要る**。片方だけでは穴が残る。試験では「バケット作成は防げたのに、既存バケットに未暗号化オブジェクトが置かれた」パターンが狙われやすい。
- 週末ハンズオンでは、Day 1 の CreateBucket 型とこの PutObject 型を1つの SCP にまとめてテスト用 OU に付け、両方とも拒否されることを確認する。

## 3. root ユーザーへの影響（Day 1 の補足）

- **メンバーアカウントの root は SCP の制限を受ける**。SCP はアカウント全体への上限なので、root でも SCP で Deny された操作はできない。
- **管理アカウントの root は SCP の制限を受けない**。SCP 自体が管理アカウントには適用されないため。管理アカウントの root を普段使いしないのは、この「制限が効かない」ことも理由の一つ。
- ただし SCP はサービスリンクロール（SLR）の操作を制限しない、などの例外がある。細かい例外は試験ガイドの該当箇所で確認する。

## 4. ミニ問題（20分、答えは下）

**Q1**：開発 OU に「ap-northeast-1 以外でのリソース作成禁止」の SCP（上記 §1 の型）を付けた。開発アカウントの管理者が IAM ユーザーを新規作成しようとした。作成できるか。理由も。

**Q2**：テスト OU に Day 1 の「暗号化なし CreateBucket を拒否する SCP」だけを付けた。既存のバケットに暗号化なしでオブジェクトを PutObject したらどうなるか。防ぐには何が要るか。

**Q3**：開発アカウントで未暗号化バケットが作られる事故を防ぎたい。AWS Config ルールで検出して後から削除する案と、SCP で作成自体を拒否する案がある。C03 の観点でどちらが適切か。「予防・検出・記録」の役割分担で説明せよ。

### 答え・解説

- **A1**：作成できる。IAM はグローバルサービスで `aws:RequestedRegion` が付かず、上記の型では `NotAction` に `iam:*` が入って除外されているため。リージョン制限の SCP はリージョン系サービスにだけ効く、というのが試験のひっかけ。
- **A2**：PutObject は通ってしまう。CreateBucket の Deny はバケット作成だけが対象で、既存バケットへの書き込みは別アクションだから。防ぐには §2 の `s3:PutObject` への Deny（暗号化ヘッダー条件付き）も同じ SCP に追加する。
- **A3**：SCP が適切。Config は違反を「検出」するだけで、作成そのものは防げない（後から削除するまで未暗号化バケットが存在する）。CloudTrail は「記録」のみ。組織全体で「そもそも実行できない」ようにするには、予防的コントロールの SCP が要る。診断 Q3 の正解 C と同じ考え方。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「リージョン制限は NotAction でグローバル系を除外／暗号化強制は作成＋書き込みの2段／root もメンバーアカウントでは SCP を受ける」）。
- 週末ハンズオンの検証項目を1つ追加する：「東京以外での EC2 起動が拒否され、IAM ユーザー作成は通ることを確認」。

## 関連

- Day 1 シート：`week2-day1-organizations-scp.md`（評価ロジック、CreateBucket 型）
- 診断 Q3：`week1-diagnostic.md`（分野②、答え C）
- 週次プラン：`week2-kickoff.md`（水 11/18 はネットワーク基礎）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 2 Day 2 (Tue 11/17) Study Sheet: Thinking Through SCP Examples

Time required: 60 minutes (10 minutes review + 30 minutes examples + 20 minutes questions). Domain 2 (Security / Compliance / Governance). Continuing from Day 1, learn the two policies you will use in the weekend hands-on as reusable patterns.

## 0. Review: The 3 Points from Day 1 and Diagnostic Q3 (10 minutes)

- An SCP is not a "permission" but a "ceiling (guardrail)". Even if IAM allows an action, it cannot be used if an SCP denies it.
- Explicit Deny takes top priority. An Allow only goes through when it is in place at every level.
- SCPs do not apply to the management account. They apply only to member accounts.

Looking back at diagnostic Q3 (Domain 2): in a development account, "prohibit creating unencrypted S3 buckets across the entire organization, and make the prohibited operation impossible to perform in the first place" — the correct answer is **C. Apply an SCP at the organization root to deny creating S3 buckets without encryption**. B, AWS Config, only "detects" violations, and D, CloudTrail, only "records" them; neither can prevent the action itself. Today, confirm this division of roles — "prevention (SCP), detection (Config), and recording (CloudTrail)" — through examples.

## 1. Example 1: Region Restriction SCP (15 minutes)

The classic pattern: "prohibit creating resources outside ap-northeast-1 (Tokyo)". The condition key is `aws:RequestedRegion`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllOutsideTokyo",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "budgets:*",
        "waf:*",
        "cloudfront:*",
        "globalaccelerator:*",
        "sts:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": "ap-northeast-1"
        }
      }
    }
  ]
}
```

There are 3 points to remember.

1. **Exclude global services with `NotAction`**. Services without a region, such as IAM, Route 53, and Organizations, do not carry `aws:RequestedRegion`, so if you do not exclude them, console sign-in and permission management themselves will break. The exam also likes to ask this in the form: "After adding a region restriction, IAM stopped working — why?"
2. **`NotAction` means "everything except these actions"**. It works in the opposite direction from `Action`, so be careful not to misread it.
3. **An SCP is only a ceiling**. Even with this SCP, you cannot perform actions that your IAM policy does not allow. A region restriction only "blocks everything outside Tokyo"; it does not "allow operations in Tokyo".

## 2. Example 2: Enforcing Encryption Takes Two Layers — "Creation" and "Writes" (15 minutes)

Day 1 covered denying bucket "creation". But that alone cannot prevent unencrypted writes to an existing bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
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

- The way the condition is written is the same as the Day 1 pattern (denying `s3:CreateBucket`). The only differences are the target action and resource (`arn:aws:s3:::*/*` = objects inside a bucket).
- In other words, to "prevent unencrypted S3", you need a Deny at **both creation time (CreateBucket) and write time (PutObject)**. With only one of them, a hole remains. The exam likes to target the pattern: "bucket creation was blocked, but an unencrypted object was placed in an existing bucket".
- In the weekend hands-on, combine the Day 1 CreateBucket pattern and this PutObject pattern into a single SCP, attach it to a test OU, and confirm that both are denied.

## 3. Impact on the Root User (Supplement to Day 1)

- **The root user of a member account is subject to SCP restrictions**. Because an SCP is a ceiling for the entire account, even root cannot perform an action denied by an SCP.
- **The root user of the management account is not subject to SCP restrictions**. This is because SCPs themselves do not apply to the management account. This "restrictions do not take effect" point is one reason not to use the management account root for everyday work.
- However, there are exceptions, such as SCPs not restricting actions by service-linked roles (SLRs). Check the relevant section of the exam guide for the detailed exceptions.

## 4. Mini Questions (20 minutes, answers below)

**Q1**: You attached an SCP prohibiting resource creation outside ap-northeast-1 (the pattern in §1 above) to the development OU. An administrator in a development account tried to create a new IAM user. Can they create it? Give the reason too.

**Q2**: You attached only the Day 1 "deny unencrypted CreateBucket" SCP to the test OU. What happens if you PutObject an object without encryption into an existing bucket? What is needed to prevent it?

**Q3**: You want to prevent incidents where unencrypted buckets are created in a development account. There are two proposals: detect with an AWS Config rule and delete afterwards, or deny the creation itself with an SCP. From a C03 perspective, which is appropriate? Explain using the division of roles: "prevention, detection, and recording".

### Answers and Explanations

- **A1**: They can create it. IAM is a global service and does not carry `aws:RequestedRegion`, and in the pattern above `iam:*` is included in `NotAction` and excluded. The exam trick is that a region-restriction SCP only affects regional services.
- **A2**: The PutObject goes through. The CreateBucket Deny only targets bucket creation, and writing to an existing bucket is a separate action. To prevent it, also add a Deny on `s3:PutObject` (with the encryption-header condition) from §2 to the same SCP.
- **A3**: The SCP is appropriate. Config only "detects" violations and cannot prevent creation itself (the unencrypted bucket exists until it is deleted afterwards). CloudTrail only "records". To make it "impossible to perform in the first place" across the organization, you need the preventive control of an SCP. This is the same thinking as the correct answer C to diagnostic Q3.

## 5. Reflection Notes (remaining time)

- Write today's 3-line summary in your own words (for example: "Region restrictions exclude global services with NotAction / enforcing encryption takes two layers, creation + writes / root is also subject to SCPs in member accounts").
- Add one verification item for the weekend hands-on: "Confirm that launching EC2 outside Tokyo is denied, and that creating an IAM user goes through".

## Related

- Day 1 sheet: `week2-day1-organizations-scp.md` (evaluation logic, CreateBucket pattern)
- Diagnostic Q3: `week1-diagnostic.md` (Domain 2, answer C)
- Weekly plan: `week2-kickoff.md` (Wed 11/18 is network fundamentals)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiry date has not been reported yet.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
