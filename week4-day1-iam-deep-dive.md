<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 Day 1（月 11/30）学習シート：IAMの深掘り

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野②（セキュリティ／コンプライアンス／ガバナンス）。第4週の土台で、分野②の深掘りの初日。第2週のOrganizations／SCPと突き合わせて、「組織の拒否」と「アカウント内の許可」の役割分担を整理する。週末（12/5〜6）のKMS暗号化S3＋最小権限IAMロール＋Config検出ハンズオンの予習にもなる。

## 0. 復習：Week 2 とのつなぎ（10分）

- SCP は「許可」ではなく「上限（ガードレール）」。IAM で許可されていても、SCP で拒否されれば使えない。管理アカウントには効かない。
- 今日の IAM も「誰が・何に・どこまでできるか」を決める仕組みだが、SCP とは層が違う。SCP が組織レベルの上限なら、IAM ポリシーはアカウント内の許可、権限境界（Permissions Boundary）はそのアカウント内で IAM を作る人に渡す上限、という重ね方になる。
- 今日のキーワードは「フェデレーション」「権限境界」「ABAC」。試験では「1つのポリシーだけでは足りない」場面がよく出る。どの層に何を書くか、をセットで押さえる。

## 1. IAM の評価ロジック：許可は「重ねた上限の積集合」（15分）

IAM の実効権限は、1つのポリシーで決まるのではない。複数のポリシーが重なったとき、使えるのは「すべての上限を通り抜けたもの」になる。評価の順序の要点は次の通り。

- **明示的な拒否（Explicit Deny）が最優先**。どのポリシーに1つでも明示的な拒否があれば、その操作はできない。SCP、権限境界、IAM ポリシー、リソースベースポリシーのいずれでも同じ。
- **許可が1つもなければ、暗黙の拒否（Implicit Deny）**。何も許可されていない操作は、明示的に拒否されていなくても使えない。
- **上限は「与える」のではなく「絞る」**。SCP も権限境界も、それ自体では何も許可しない。IAM ポリシーで許可した範囲のうち、上限が許す範囲だけが残る。つまり実効権限は「IAM ポリシー ∩ SCP ∩ 権限境界（＋セッションポリシー）」の積集合になる。
- **リソースベースポリシーは、同じアカウント内では IAM ポリシーと「どちらかの許可」でよいが、別アカウントのプリンシパルには両方の許可が要る**。S3 バケットポリシーで別アカウントを許可しても、そのアカウント側の IAM ポリシーでも許可されていなければ使えない。クロスアカウントの場面でよく問われる。

**権限境界（Permissions Boundary）**：IAM ユーザー／ロールに付ける、上限専用の管理ポリシー（AWS 管理ポリシーまたはカスタマー管理ポリシー）。境界を付けられたエンティティは、境界が許可する範囲を超えては使えない。境界だけでは何も許可されないため、必ず IAM ポリシーと組み合わせる。

- 向く場面：開発者に「IAM ロールを作る権限」を渡したいが、作ったロールが管理者権限を持たないようにしたいとき。開発者が作るロールの権限境界を必須にし、境界の範囲内でのみロールを作れるようにする。
- SCP との違い：SCP は組織（OU／アカウント）単位の上限で、管理者が決める。権限境界はアカウント内の IAM エンティティ単位の上限で、IAM の委任の場面で使う。どちらも「上限」で、許可は与えない、という点は同じ。
- 試験の見分け方：「開発者に IAM 作成を委任したいが、権限の暴走を防ぎたい」→ 権限境界。「組織全体で暗号化なしの S3 作成を止めたい」→ SCP。

## 2. フェデレーションと IAM Identity Center：外部の身元で AWS に入る（10分）

社内の IdP（Entra ID、Okta など）や外部の認証基盤で認証した人を、IAM ユーザーを作らずに AWS に入れる仕組みがフェデレーション。長期のアクセスキーを配らなくてよいのが利点。

- **SAML 2.0 フェデレーション**：企業の IdP と AWS の SAML プロバイダーをつなぎ、IdP が発行した SAML アサーションで `AssumeRoleWithSAML` を呼ぶ。信頼ポリシーで、IdP と、SAML の属性（`saml:aud`、グループ属性など）を条件に書く。社員が AWS コンソール／CLI に入る、定番の形。
- **OIDC フェデレーション**：GitHub Actions、Google、Facebook などの OIDC プロバイダーとつなぎ、`AssumeRoleWithWebIdentity` を呼ぶ。信頼ポリシーで、発行者（`token.actions.githubusercontent.com` など）と、リポジトリやブランチなどのクレームを条件に書く。CI/CD から AWS に入る、定番の形。長期のアクセスキーをリポジトリに置かない、というのが試験でもよく出る。
- **IAM Identity Center（旧 AWS SSO）**：複数アカウントのアクセスを一元管理する仕組み。外部 IdP とつなぐことも、Identity Center 自身を IdP にすることもできる。アクセスの単位は「権限セット（Permission Set）」で、IAM ポリシー＋権限境界＋セッション継続時間をまとめたもの。アカウントとユーザー／グループの組み合わせで割り当てる。SCIM で IdP 側のユーザー／グループを同期できる。
- **フェデレーションと Identity Center の使い分け**：1つのアカウントに社員を入れたいだけなら SAML／OIDC フェデレーションで足りる。複数アカウントに、職務ごとの権限セットをまとめて割り当てたいなら Identity Center。試験では「マルチアカウントで、開発者は開発アカウントにだけ、読み取り権限で入れたい」→ Identity Center の権限セット、という出方をする。

**クロスアカウントロール**：別アカウントのリソースにアクセスするとき、アクセスされる側のアカウントにロールを作り、信頼ポリシーで「呼び手のアカウント（またはロール）」をプリンシパルに書く。呼び手は `sts:AssumeRole` で一時的な認証情報をもらう。デフォルトのセッション継続時間は1時間、ロールごとに最大12時間まで伸ばせる。

- **外部 ID（External ID）**：第三者（ベンダーなど）にロールを渡すとき、信頼ポリシーに外部 ID を条件として書く。第三者は AssumeRole のときにその外部 ID を提示しなければならず、他人のロールを勝手に使われる「混乱した代理（Confused Deputy）」問題を防ぐ。
- **リソースベースポリシーとの違い**：S3 バケットポリシーなどで別アカウントを直接許可する方法もある。ロールを使う方法は、呼び手側に一時的な認証情報を渡し、CloudTrail で「誰が AssumeRole したか」が追える点が利点。試験では「別アカウントの Lambda から、自アカウントの KMS 暗号化 S3 を読ませたい」→ ロール＋キーポリシー＋バケットポリシーの3か所、という出方をする（第4週のチェックポイント1問目）。

## 3. ABAC：タグで「誰が・何に」を動的に決める（10分）

ABAC（属性ベースアクセス制御）は、タグなどの属性でアクセスを決める方法。ロールやポリシーを職務ごとに増やさず、「タグが一致すれば許可」で済ませる。

- **使う条件キー**：`aws:PrincipalTag/<タグキー>`（呼び手のタグ）、`aws:ResourceTag/<タグキー>`（対象リソースのタグ）、`aws:RequestTag/<タグキー>`（リクエスト時に付けるタグ）。例：`aws:PrincipalTag/team` と `aws:ResourceTag/team` が一致するときだけ、S3 の読み取りを許可する。
- **セッションタグ**：AssumeRole のときにタグを渡す仕組み。`sts:TagSession` の許可と、信頼ポリシーでの `aws:RequestTag` の条件が要る。フェデレーションで IdP の属性（部署など）をセッションタグに載せ、ABAC の条件に使う、というのが定番。
- **RBAC との違い**：RBAC は「職務（ロール）ごとにポリシーを作る」方法。職務が増えるたびにポリシーが増える。ABAC は「タグのルールを1つ作る」方法で、チームやプロジェクトが増えてもポリシーを増やさずに済む。試験では「チームが増えるたびにロールを作り直したくない」→ ABAC、「職務ごとに固定の権限を割り当てたい」→ RBAC／権限セット、という出方をする。
- **注意点**：タグを変えられる人が、自分の権限を広げられないようにする。タグの変更（`s3:PutObjectTagging` など）や、タグ付けの権限は、ABAC の対象から外すか、別途制限する。タグが付いていないリソースには、ABAC の条件が合わず、暗黙の拒否になる点にも注意する。

| 仕組み | 単位 | 与えるか・絞るか | 向く場面 |
|---|---|---|---|
| SCP | 組織／OU／アカウント | 絞る（上限） | 組織全体のガードレール（暗号化なし S3 の禁止など） |
| IAM ポリシー | ユーザー／グループ／ロール | 与える（許可） | アカウント内で「何ができるか」を決める |
| 権限境界 | IAM エンティティ | 絞る（上限） | IAM 作成の委任で、作られるロールの権限を絞る |
| リソースベースポリシー | リソース（S3 など） | 与える（許可） | 別アカウントや特定プリンシパルへの直接の許可 |
| ABAC（タグ条件） | 属性（タグ） | 与える条件を動的に決める | チーム／プロジェクトが増えてもポリシーを増やしたくない場面 |
| フェデレーション／Identity Center | 外部の身元 | 入り口を決める | 社員・CI/CD を IAM ユーザーなしで入れる |

## 4. ミニ問題（15分、答えは下）

**Q1**：別アカウントの Lambda から、自アカウントの KMS で暗号化した S3 オブジェクトを読ませたい。キーポリシー・IAM ポリシー・バケットポリシーのどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。

**Q2**：開発者に「IAM ロールを作る権限」を渡したい。ただし、作ったロールが管理者権限を持ってはいけない。SCP と権限境界のどちらを使うか。両者の違いも含めて説明せよ。

**Q3**：チームごとに S3 バケットの読み取り権限を分けたい。チームが増えるたびにロールを作り直したくない。ABAC でどう設計するか。タグを付けるときの注意点も含めて説明せよ。

### 答え・解説

- **A1**：3か所すべてに書く。① バケットポリシーで、別アカウントの Lambda 実行ロールをプリンシパルに書き、`s3:GetObject` を許可する。② Lambda 実行ロール側の IAM ポリシーでも、対象バケットへの `s3:GetObject` を許可する（別アカウントのプリンシパルには、リソース側とアイデンティティ側の両方の許可が要る）。③ KMS のキーポリシーで、別アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する（KMS の鍵は、キーポリシーの許可がないと、IAM ポリシーだけでは使えない）。1か所だけでは、他の層で暗黙の拒否になり、読み取れない。暗号化した S3 を読むには「S3 の許可」と「KMS の許可」の両方が要る、というのが要点。
- **A2**：権限境界を使う。開発者が作るロールに、権限境界として管理者権限を含まない管理ポリシーを必須にする。開発者は境界の範囲内でのみロールを作れるため、作ったロールが管理者権限を持つことはない。SCP は組織／アカウント単位の上限で、「開発者が作るロールの権限を絞る」という IAM 委任の場面には向かない。SCP は「組織全体で使ってはいけない操作」を止めるもの、権限境界は「アカウント内で IAM を作る人に渡す上限」という使い分けが要点。
- **A3**：ABAC で設計する。S3 バケット（またはオブジェクト）に `team` タグを付け、呼び手のセッションタグ（または IAM ロールのタグ）にも `team` を付ける。IAM ポリシーで、`aws:PrincipalTag/team` と `aws:ResourceTag/team` が一致するときだけ `s3:GetObject` を許可する、という条件を書く。チームが増えても、タグを付けるだけで済み、ポリシーを増やさずに済む。注意点は、タグの変更権限を制限すること。`s3:PutObjectTagging` などを誰でも変えられると、自分の `team` タグを書き換えて他チームのバケットが読めてしまう。タグ付けの権限は、ABAC の対象から外すか、管理者のみに絞る。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「許可は積集合／上限は与えない／タグで動的に決める」）。
- 週末ハンズオンの検証項目を決める：「KMS で暗号化した S3 バケットを作り、最小権限の IAM ロールからのみ読み書きできることを確認する。キーポリシー→IAM ポリシー→バケットポリシーの順に切り分ける」。
- 片付け：ハンズオンで作ったリソースは、終わったら削除して Cost Explorer で確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week4-kickoff.md`（月 11/30 は IAM の深掘り、火 12/1 は暗号化と KMS、週末は KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出のハンズオン）
- Day 1 シート：`week2-day1-organizations-scp.md`（Organizations の骨格、SCP の評価ロジック、SCP と IAM の対比）
- Day 2 シート：`week2-day2-scp-examples.md`（SCP の実例、暗号化なし S3 作成の拒否）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（今週末 11/28〜29 のサーバーレスパイプライン・ハンズオン。今日の IAM の考え方は、その Lambda 実行ロールの最小権限にもつながる）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Day 1 (Mon 11/30) Study Sheet: IAM Deep Dive

Time required: 60 minutes (review 10 minutes + concepts and execution model 25 minutes + choosing the right approach 10 minutes + questions 15 minutes). Domain 2 (security / compliance / governance). This is the foundation for Week 4 and the first day of the Domain 2 deep dive. Cross-check it against Organizations / SCPs from Week 2 to sort out the division of roles between "denial at the organization level" and "permission within an account." It also serves as preparation for the weekend (12/5–6) hands-on exercise on KMS-encrypted S3 + least-privilege IAM roles + Config detection.

## 0. Review: Connecting to Week 2 (10 minutes)

- An SCP is not a "permission" but a "ceiling (guardrail)." Even if IAM allows something, it cannot be used if an SCP denies it. SCPs do not apply to the management account.
- Today's IAM is also a mechanism that decides "who can do what, and how far," but it operates at a different layer from SCPs. If an SCP is an organization-level ceiling, then an IAM policy is a permission within an account, and a permissions boundary is a ceiling handed to someone who creates IAM entities within that account — that is how the layers stack.
- Today's keywords are "federation," "permissions boundary," and "ABAC." The exam often presents situations where "a single policy is not enough." Learn as a set which layer each rule belongs in.

## 1. IAM Evaluation Logic: Permission Is the "Intersection of Stacked Ceilings" (15 minutes)

Effective IAM permissions are not decided by a single policy. When multiple policies stack, what can be used is only "what passes through every ceiling." The key points of the evaluation order are as follows.

- **An explicit deny takes top priority.** If even one policy contains an explicit deny, that operation cannot be performed. This applies equally to SCPs, permissions boundaries, IAM policies, and resource-based policies.
- **If there is no allow at all, it is an implicit deny.** An operation that nothing allows cannot be used, even if it is not explicitly denied.
- **Ceilings "narrow" rather than "grant."** Neither an SCP nor a permissions boundary allows anything by itself. Of the scope allowed by the IAM policy, only the scope the ceiling permits remains. In other words, effective permissions are the intersection "IAM policy ∩ SCP ∩ permissions boundary (+ session policy)."
- **With a resource-based policy, within the same account an allow from either the IAM policy or the resource-based policy is enough, but a principal in a different account needs allows from both.** Even if an S3 bucket policy allows another account, it cannot be used unless the IAM policy on that account's side also allows it. This is frequently tested in cross-account scenarios.

**Permissions boundary**: A managed policy (an AWS managed policy or a customer managed policy) attached to an IAM user/role solely as a ceiling. An entity with a boundary attached cannot operate beyond the scope the boundary allows. Because a boundary alone allows nothing, it must always be combined with an IAM policy.

- Suitable scenario: when you want to give developers "permission to create IAM roles" but do not want the roles they create to have administrator permissions. Require a permissions boundary on the roles developers create, so they can create roles only within the boundary's scope.
- Difference from SCPs: an SCP is a ceiling at the organization (OU/account) level, decided by administrators. A permissions boundary is a ceiling at the IAM entity level within an account, used when delegating IAM. Both are "ceilings" and grant no permission — that point is the same.
- How to tell them apart on the exam: "I want to delegate IAM creation to developers but prevent permission runaway" → permissions boundary. "I want to stop creation of unencrypted S3 buckets across the whole organization" → SCP.

## 2. Federation and IAM Identity Center: Entering AWS with an External Identity (10 minutes)

Federation is the mechanism for letting people authenticated by an internal IdP (Entra ID, Okta, etc.) or an external authentication platform into AWS without creating IAM users. Its advantage is that you do not need to distribute long-term access keys.

- **SAML 2.0 federation**: Connect the corporate IdP to an AWS SAML provider and call `AssumeRoleWithSAML` with the SAML assertion issued by the IdP. In the trust policy, write conditions on the IdP and SAML attributes (`saml:aud`, group attributes, etc.). This is the standard form for employees entering the AWS console/CLI.
- **OIDC federation**: Connect to an OIDC provider such as GitHub Actions, Google, or Facebook and call `AssumeRoleWithWebIdentity`. In the trust policy, write conditions on the issuer (`token.actions.githubusercontent.com`, etc.) and claims such as repository and branch. This is the standard form for entering AWS from CI/CD. Not placing long-term access keys in the repository is a point that often appears on the exam.
- **IAM Identity Center (formerly AWS SSO)**: A mechanism for centrally managing access across multiple accounts. It can connect to an external IdP, or Identity Center itself can serve as the IdP. The unit of access is a "permission set," which bundles an IAM policy + permissions boundary + session duration. Permission sets are assigned by combination of account and user/group. Users/groups on the IdP side can be synchronized via SCIM.
- **Choosing between federation and Identity Center**: If you only need to let employees into a single account, SAML/OIDC federation is enough. If you want to assign job-based permission sets in bulk across multiple accounts, use Identity Center. On the exam this appears as: "In a multi-account setup, I want developers to enter only the development account, with read-only permission" → Identity Center permission sets.

**Cross-account role**: When accessing resources in another account, create a role in the account being accessed and write the "caller's account (or role)" as the principal in the trust policy. The caller receives temporary credentials via `sts:AssumeRole`. The default session duration is 1 hour and can be extended per role up to a maximum of 12 hours.

- **External ID**: When handing a role to a third party (such as a vendor), write an external ID as a condition in the trust policy. The third party must present that external ID when calling AssumeRole, which prevents the "confused deputy" problem of someone else's role being used without authorization.
- **Difference from resource-based policies**: Another method is to directly allow another account in an S3 bucket policy, etc. The advantage of using a role is that it hands temporary credentials to the caller and lets you trace "who assumed the role" in CloudTrail. On the exam this appears as: "I want Lambda in another account to read KMS-encrypted S3 in my account" → three places: role + key policy + bucket policy (the first Week 4 checkpoint question).

## 3. ABAC: Dynamically Deciding "Who Can Access What" with Tags (10 minutes)

ABAC (attribute-based access control) is a method of deciding access based on attributes such as tags. Instead of increasing roles and policies for each job function, "allow if the tags match" is enough.

- **Condition keys used**: `aws:PrincipalTag/<tag key>` (the caller's tag), `aws:ResourceTag/<tag key>` (the target resource's tag), `aws:RequestTag/<tag key>` (a tag attached at request time). Example: allow S3 reads only when `aws:PrincipalTag/team` and `aws:ResourceTag/team` match.
- **Session tags**: A mechanism for passing tags when calling AssumeRole. It requires permission for `sts:TagSession` and an `aws:RequestTag` condition in the trust policy. The standard pattern is to load IdP attributes (such as department) into session tags through federation and use them in ABAC conditions.
- **Difference from RBAC**: RBAC is the method of "creating a policy for each job function (role)." Policies increase every time a job function is added. ABAC is the method of "creating one tag rule," so policies do not need to increase even as teams and projects grow. On the exam this appears as: "I don't want to recreate roles every time a team is added" → ABAC; "I want to assign fixed permissions by job function" → RBAC / permission sets.
- **Cautions**: Make sure people who can change tags cannot broaden their own permissions. Exclude tag changes (`s3:PutObjectTagging`, etc.) and tagging permissions from the scope of ABAC, or restrict them separately. Also note that for resources without tags, the ABAC condition will not match and the result is an implicit deny.

| Mechanism | Unit | Grants or narrows? | Suitable scenario |
|---|---|---|---|
| SCP | Organization / OU / account | Narrows (ceiling) | Organization-wide guardrails (e.g., prohibiting unencrypted S3) |
| IAM policy | User / group / role | Grants (permission) | Deciding "what can be done" within an account |
| Permissions boundary | IAM entity | Narrows (ceiling) | Delegating IAM creation while narrowing the permissions of roles created |
| Resource-based policy | Resource (S3, etc.) | Grants (permission) | Direct permission for another account or a specific principal |
| ABAC (tag conditions) | Attribute (tag) | Dynamically decides the conditions for granting | Scenarios where you do not want policies to increase as teams/projects grow |
| Federation / Identity Center | External identity | Decides the entry point | Letting employees / CI/CD in without IAM users |

## 4. Mini Questions (15 minutes, answers below)

**Q1**: You want Lambda in another account to read S3 objects encrypted with KMS in your account. Explain where to write what across the key policy, IAM policy, and bucket policy, together with why a single place is not enough.

**Q2**: You want to give developers "permission to create IAM roles." However, the roles they create must not have administrator permissions. Which do you use, an SCP or a permissions boundary? Explain, including the difference between the two.

**Q3**: You want to separate S3 bucket read permissions by team. You do not want to recreate roles every time a team is added. How do you design this with ABAC? Explain, including cautions when attaching tags.

### Answers and Explanations

- **A1**: Write in all three places. (1) In the bucket policy, write the other account's Lambda execution role as the principal and allow `s3:GetObject`. (2) In the IAM policy on the Lambda execution role side as well, allow `s3:GetObject` on the target bucket (a principal in another account needs allows from both the resource side and the identity side). (3) In the KMS key policy, allow `kms:Decrypt` for the other account's Lambda execution role (a KMS key cannot be used with an IAM policy alone without an allow in the key policy). With only one place, another layer produces an implicit deny and the object cannot be read. The key point is that reading encrypted S3 requires both "S3 permission" and "KMS permission."
- **A2**: Use a permissions boundary. Require, as a permissions boundary on the roles developers create, a managed policy that does not include administrator permissions. Because developers can create roles only within the boundary's scope, the roles they create never have administrator permissions. An SCP is a ceiling at the organization/account level and is not suited to the IAM delegation scenario of "narrowing the permissions of roles developers create." The key distinction: an SCP stops "operations that must not be used anywhere in the organization," while a permissions boundary is "a ceiling handed to someone who creates IAM within an account."
- **A3**: Design it with ABAC. Attach a `team` tag to the S3 bucket (or objects), and attach `team` to the caller's session tags (or IAM role tags) as well. In the IAM policy, write a condition allowing `s3:GetObject` only when `aws:PrincipalTag/team` and `aws:ResourceTag/team` match. Even as teams grow, attaching tags is enough and policies do not need to increase. The caution is to restrict tag-change permissions. If anyone can change `s3:PutObjectTagging`, etc., they could rewrite their own `team` tag and read another team's bucket. Exclude tagging permissions from the scope of ABAC, or narrow them to administrators only.

## 5. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (example: "Permission is an intersection / ceilings do not grant / decide dynamically with tags").
- Decide the verification items for the weekend hands-on: "Create an S3 bucket encrypted with KMS and confirm it can be read and written only from a least-privilege IAM role. Isolate issues in the order: key policy → IAM policy → bucket policy."
- Cleanup: delete resources created in the hands-on when finished and confirm in Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week4-kickoff.md` (Mon 11/30 is the IAM deep dive, Tue 12/1 is encryption and KMS, and the weekend is the KMS-encrypted S3 + least-privilege IAM role + Config detection hands-on)
- Day 1 sheet: `week2-day1-organizations-scp.md` (Organizations framework, SCP evaluation logic, SCP vs. IAM comparison)
- Day 2 sheet: `week2-day2-scp-examples.md` (SCP examples, denying creation of unencrypted S3)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (this weekend 11/28–29 serverless pipeline hands-on. Today's IAM thinking also connects to least privilege for that Lambda execution role)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiration date has not been reported. Domain scores from the diagnostic test have also not been reported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
