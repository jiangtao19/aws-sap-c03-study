<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第2週 Day 1（月 11/16）学習シート：AWS Organizations と SCP

所要：60分（読む20分＋問題20分＋振り返り20分）。分野②（セキュリティ/コンプライアンス/ガバナンス）／週末ハンズオンの土台。

## 1. Organizations の骨格（10分で押さえる）

- **組織（organization）**：管理アカウント（旧マスター）を1つ持ち、メンバーアカウントを束ねる。SCP は「管理アカウントのルートポリシー → ルート → OU（入れ子可）→ アカウント」というツリーで評価される。
- **OU**：アカウントのグループ。SCP は OU にアタッチでき、子 OU とその全アカウントに継承される。設計の原則は「ガバナンス単位＝OU」。例：`Prod / Dev / Sandbox / Security` のように、統制の強さを変えたい単位で切る。
- **アクセス**：管理アカウントは AWS Single Sign-On（IAM Identity Center）で一元管理するのが C03 の定石。メンバーアカウントへの直接の root 利用は避ける。

## 2. SCP の評価ロジック（ここが試験の山）

1. **SCP は「許可」ではなく「上限（ガードレール）」**。SCP が許可しても、IAM ポリシーで許可されなければ使えない。逆に SCP で拒否されれば、IAM が許可していても使えない。
2. **明示的拒否（Explicit Deny）が最優先**。どのレベルの SCP でも Deny が1つでもマッチすれば即拒否。Allow は全レベルで揃って初めて通る（論理 AND）。
3. **既定の FullAWSAccess**：ルートには `FullAWSAccess`（全許可）が最初からアタッチされている。これを外すと何もできなくなるので、実務では「FullAWSAccess を残したまま Deny ポリシーを追加」が基本形。
4. **管理アカウントには SCP が効かない**。SCP はメンバーアカウントにのみ適用される。試験で頻出のひっかけ。
5. **サービスリンクロール（SLR）や一部の例外**：SCP は SLR の操作を制限しない。AWS のドキュメントで例外リストを確認しておく（例：特定のサービスが SCP を回避するケース）。
6. **条件キー**：リージョン制限は `aws:RequestedRegion`、タグ条件は `aws:PrincipalTag` / `aws:ResourceTag` / `aws:TagKeys`、暗号化ヘッダーは `s3:x-amz-server-side-encryption`。

## 3. IAM ポリシーとの違い（対比表）

| 観点 | SCP | IAM ポリシー |
|---|---|---|
| 対象 | アカウント（メンバー）全体 | ユーザー／ロール／グループ |
| 効果 | 制限のみ（許可できない） | 許可・拒否の両方 |
| root ユーザー | 管理アカウントの root には無効 | 適用される |
| 典型用途 | 組織横断の禁止事項（リージョン封じ、暗号化強制） | 業務ごとの権限付与 |

## 4. ポリシーの型（コンソールで検証してから使う）

暗号化なし S3 バケット作成を拒否する型（週末ハンズオンで使う）：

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
    }
  ]
}
```

読み方：暗号化ヘッダーが「無い（Null）」か「AES256/aws:kms のどちらでもない」場合に Deny。タグやリージョンの型も同じ構造（`aws:RequestedRegion` に `StringNotEquals`）で書ける。※ポリシーは Organizations コンソールで構文検証してからアタッチすること。

## 5. ミニ問題（20分、答えは下）

**Q1**：開発 OU に「ap-northeast-1 以外でのリソース作成禁止」の SCP をアタッチした。開発アカウントの管理者が IAM で AdministratorAccess を付けても、us-east-1 で EC2 を起動できない。なぜか。

**Q2**：管理アカウントの root ユーザーが SCP の制限を回避できるのはなぜか。メンバーアカウントの root ユーザーも同じか。

**Q3**：OU に SCP を2つ（ポリシーA：S3 許可、ポリシーB：特定バケットへの Deny）アタッチした。対象バケットへの PutObject はどうなるか。理由も。

### 答え・解説

- **A1**：SCP は IAM の許可を上書きする上限だから。SCP が Deny（または許可の欠落）なら、IAM の Allow は無効。リージョン制限は `aws:RequestedRegion` への StringNotEquals で実装するのが定石。
- **A2**：SCP はメンバーアカウントにのみ適用され、管理アカウント（とその root）には一切効かないため。メンバーアカウントの root は SCP の制限を受ける（ただし root の利用自体を避けるのがベストプラクティス）。
- **A3**：拒否される。複数の SCP は論理 AND で評価され、どれか1つでも Deny がマッチすれば明示的拒否が最優先で勝つ。ポリシーA の Allow は他の条件を満たす操作にのみ効く。

## 6. 振り返りメモ（残り20分）

- 今日の3行サマリーを自分の言葉で書く（例：「SCP は許可しない、拒否だけ／管理アカウントは対象外／Deny が最優先」）。
- 週末ハンズオンの検証項目を1つ決める：「テスト OU に上の暗号化 Deny を付け、暗号化なしで CreateBucket が拒否されることを確認」。

## 関連
- 週次プラン：`week2-kickoff.md`
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 2 Day 1 (Mon 11/16) Study Sheet: AWS Organizations and SCPs

Time required: 60 minutes (20 minutes reading + 20 minutes questions + 20 minutes review). Domain 2 (Security / Compliance / Governance) / Foundation for the weekend hands-on.

## 1. The Structure of Organizations (Cover It in 10 Minutes)

- **Organization**: Has one management account (formerly the master account) and groups member accounts together. SCPs are evaluated in a tree: "management account root policy → root → OU (can be nested) → account."
- **OU**: A group of accounts. An SCP can be attached to an OU and is inherited by child OUs and all of their accounts. The design principle is "governance unit = OU." For example, divide them by the units where you want to vary the strength of controls, such as `Prod / Dev / Sandbox / Security`.
- **Access**: The standard approach for C03 is to manage access centrally from the management account with AWS Single Sign-On (IAM Identity Center). Avoid directly using root in member accounts.

## 2. SCP Evaluation Logic (This Is the Crux of the Exam)

1. **An SCP is not a "permission" but a "ceiling (guardrail)."** Even if an SCP allows something, it cannot be used unless an IAM policy also allows it. Conversely, if an SCP denies it, it cannot be used even if IAM allows it.
2. **Explicit Deny takes top priority.** If even one Deny matches in an SCP at any level, the request is denied immediately. An Allow only goes through when it is present at every level (logical AND).
3. **The default FullAWSAccess**: `FullAWSAccess` (allow all) is attached to the root from the start. Removing it makes everything impossible, so in practice the basic pattern is to "leave FullAWSAccess in place and add Deny policies."
4. **SCPs do not apply to the management account.** SCPs apply only to member accounts. A frequent trap on the exam.
5. **Service-linked roles (SLRs) and some exceptions**: SCPs do not restrict operations by SLRs. Check the list of exceptions in the AWS documentation (for example, cases where certain services bypass SCPs).
6. **Condition keys**: `aws:RequestedRegion` for region restrictions, `aws:PrincipalTag` / `aws:ResourceTag` / `aws:TagKeys` for tag conditions, and `s3:x-amz-server-side-encryption` for the encryption header.

## 3. Differences from IAM Policies (Comparison Table)

| Aspect | SCP | IAM Policy |
|---|---|---|
| Scope | The entire account (member) | Users / roles / groups |
| Effect | Restriction only (cannot grant permission) | Both allow and deny |
| Root user | Has no effect on the management account root | Applies |
| Typical use | Organization-wide prohibitions (locking down regions, enforcing encryption) | Granting permissions per workload |

## 4. Policy Pattern (Validate in the Console Before Using)

A pattern that denies creating an S3 bucket without encryption (used in the weekend hands-on):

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
    }
  ]
}
```

How to read it: Deny when the encryption header is "absent (Null)" or "neither AES256 nor aws:kms." Patterns for tags and regions can be written with the same structure (`StringNotEquals` on `aws:RequestedRegion`). *Validate the policy syntax in the Organizations console before attaching it.

## 5. Mini Questions (20 Minutes, Answers Below)

**Q1**: You attached an SCP to the development OU that says "resource creation is prohibited outside ap-northeast-1." Even if an administrator of a development account attaches AdministratorAccess in IAM, they cannot launch EC2 in us-east-1. Why?

**Q2**: Why can the root user of the management account bypass SCP restrictions? Is the same true for the root user of a member account?

**Q3**: You attached two SCPs to an OU (Policy A: allows S3, Policy B: Deny for a specific bucket). What happens to PutObject to that bucket? Give the reason as well.

### Answers and Explanations

- **A1**: Because an SCP is a ceiling that overrides IAM permissions. If the SCP is a Deny (or lacks an allow), an IAM Allow is ineffective. The standard way to implement a region restriction is with StringNotEquals on `aws:RequestedRegion`.
- **A2**: Because SCPs apply only to member accounts and have no effect at all on the management account (and its root). The root of a member account is subject to SCP restrictions (although avoiding use of root itself is a best practice).
- **A3**: It is denied. Multiple SCPs are evaluated with a logical AND, and if even one Deny matches, the explicit deny wins with top priority. The Allow in Policy A only takes effect for operations that satisfy the other conditions.

## 6. Review Notes (Remaining 20 Minutes)

- Write today's three-line summary in your own words (for example: "SCPs don't grant permission, they only deny / the management account is out of scope / Deny takes top priority").
- Decide on one item to verify in the weekend hands-on: "Attach the encryption Deny above to a test OU and confirm that CreateBucket without encryption is denied."

## Related
- Weekly plan: `week2-kickoff.md`
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the expiry of the SAA 50% voucher has not been reported.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
