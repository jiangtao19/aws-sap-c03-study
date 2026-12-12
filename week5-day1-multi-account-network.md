<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第5週 Day 1（月 12/7）学習シート：マルチアカウント＋ネットワークの統合設計

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野②（セキュリティ／コンプライアンス／ガバナンス）の統合。第5週の初日で、第2〜4週の要素を「1つのアーキテクチャ」として組み立てる。週末（12/12〜13）の分野①②総仕上げの土台にもなる。

## 0. 復習：第2〜4週とのつなぎ（10分）

- 第2週は「組織の骨格」だった。Organizations の OU 設計と SCP が「組織レベルの上限（ガードレール）」で、管理アカウントには効かない。
- 第4週は「統治の仕組み」だった。Control Tower がランディングゾーンの土台、Audit Manager が証拠、Artifact が証明書。予防・検出・記録の3層を組織として回す。
- 今日は、その骨格と統治の上に「ネットワークと共有サービス」を載せる。キーワードは「**共有サービスアカウント**」「**Transit Gateway**」「**PrivateLink**」。試験では「どのアカウントに何を置くか」「どの接続方法を選ぶか」が、単体のサービスの知識より問われる。
- 今日の覚え方の芯は「**分離するものと、共有するものを分ける**」。分離するのは「責任と blast radius（被害範囲）」、共有するのは「重いものと、みんなが使うもの」である。

## 1. マルチアカウントの骨格：OU・共有サービス・ネットワークの分離（15分）

**マルチアカウントの目的は、分離と統治**。1つのアカウントに全部載せると、開発者のミスが本番に直結し、監査の証拠も混ざる。アカウントを分けると、IAM の境界がそのまま「責任の境界」になる。

- **OU 設計の定番**：**Security OU**（ログアーカイブアカウント、監査アカウント。Control Tower が作る2つの専用アカウント）、**Infrastructure OU**（共有サービス用。ネットワーク、DNS、CI/CD などの共有基盤を置く）、**Workloads OU**（本番用。厳しめの統治）、**Sandbox OU**（開発・実験用。緩めの統治）。OU ごとに SCP と Control Tower のコントロールを変える。「本番は厳しく、実験は緩く」は、OU で分けるからこそできる（第4週 Day 5）。
- **共有サービスアカウント**は、みんなが使う基盤を1か所に集めるアカウントである。置くものの例：共有の VPC（Transit Gateway のハブ）、共有の DNS（Route 53 のプライベートホストゾーン）、共有の ECR／Artifact リポジトリ、中央のログ集約（Security Hub／GuardDuty の委任管理者）。共有する理由は2つある。① **重いものを1回だけ作る**（Transit Gateway や NAT ゲートウェイをアカウントごとに作らない）。② **統治を1か所に集める**（ログや監査の証拠が1か所に集まる）。
- **共有するものと、分離するものの線引き**：共有するのは「基盤」（ネットワーク、DNS、ログ、監査）。分離するのは「ワークロード」（開発と本番、チームごとのアプリケーション）。ワークロードを分けると、1つのワークロードの障害や設定ミスが、他のワークロードに広がらない（blast radius の縮小）。試験では「開発と本番を分けたい」→ アカウントを分ける、「みんなが使う DNS を1か所に」→ 共有サービスアカウント、という出方をする。
- **アカウント間のリソース共有**：Resource Access Manager（RAM）で、Transit Gateway やサブネット、Route 53 のゾーンなどを、別アカウントと共有できる。共有したリソースは、相手のアカウントからは「使える」が「所有」は共有元のままである。所有と利用の分離が、マルチアカウントの基本形である。

## 2. アカウント間ネットワーク：Transit Gateway／VPCピアリング／PrivateLink（10分）

アカウント（と VPC）が分かれたら、次は「どうつなぐか」である。3つの方法は、役割が違う。

- **VPC ピアリング**：2つの VPC を1対1で直接つなぐ。設定はシンプルだが、**推移性（transitive）がない**。A と B、A と C をピアリングしても、B と C はつながらない。VPC が増えるたびに、ピアリングの組み合わせが n(n-1)/2 で増える。CIDR が重なるとつなげない。向く場面は「VPC が2〜3個で、固定の組み合わせだけつなぎたい」とき。試験では「VPC が増えてピアリングが爆発した」→ Transit Gateway、という出方をする。
- **Transit Gateway**：複数の VPC とオンプレミスを、ハブアンドスポークでつなぐ。**推移性がある**。スポーク同士は、ハブを経由してつながる。ルートテーブルを分けることで、開発と本番の通信を分けられる（例：開発のルートテーブルには本番へのルートを載せない）。中央で集約するため、共有サービスアカウントに置くのが定番である。料金はアタッチメント単位と処理データ量で、ピアリングより割高になりやすい。向く場面は「VPC が多い」「オンプレミスもつなぎたい」「通信の経路を中央で制御したい」とき。
- **VPC エンドポイントと PrivateLink**：VPC の中から、インターネットに出ずに AWS のサービスや別アカウントのサービスに届く仕組みである。**インターフェイスエンドポイント**（PrivateLink）は、VPC の中に ENI を作り、プライベート IP でサービスに届く。**ゲートウェイエンドポイント**は S3 と DynamoDB 専用で、ルートテーブルに載せる。PrivateLink は「**別アカウントのサービスを、自分の VPC からプライベートに呼ぶ**」ときにも使う。サービス提供側が NLB の前にエンドポイントサービスを作り、利用側がインターフェイスエンドポイントを作る。試験では「S3 にインターネットを経由せずに届きたい」→ ゲートウェイエンドポイント、「別アカウントの API をプライベートに呼びたい」→ PrivateLink、という出方をする。
- **3つの使い分け**：VPC 同士の「網」なら Transit Gateway、2つの VPC の「直結」ならピアリング、サービスへの「私道」なら PrivateLink／エンドポイントである。Transit Gateway と PrivateLink は組み合わせることもある（共有サービス VPC のサービスを、Transit Gateway 経由で各 VPC から呼ぶ、など）。

| 方法 | つなぐもの | 推移性 | 向く場面 |
|---|---|---|---|
| VPC ピアリング | VPC 同士、1対1 | なし | VPC が少なく、組み合わせが固定 |
| Transit Gateway | 複数 VPC＋オンプレミス、ハブアンドスポーク | あり | VPC が多い、経路を中央で制御したい |
| PrivateLink／インターフェイスエンドポイント | VPC → サービス（別アカウント含む） | — | サービスをプライベートに呼びたい |
| ゲートウェイエンドポイント | VPC → S3／DynamoDB | — | S3／DynamoDB にインターネットを経由せず届きたい |

## 3. 設計の判断軸：分離・共有・コスト・運用（10分）

統合設計の問題は、サービスの名前ではなく「何を優先するか」で決まる。4つの軸で整理する。

- **分離（blast radius）**：障害やミスの広がりを小さくする。開発と本番をアカウントで分ける、ネットワークをルートテーブルで分ける、権限を SCP と IAM ポリシーで絞る（第4週 Day 1）。分離を強くするほど、管理する境界が増える。
- **共有（重複の排除）**：重い基盤を1回だけ作る。Transit Gateway、共有 DNS、中央ログ集約は共有サービスアカウントに集める。共有しすぎると、共有基盤の障害が全部に広がる（共有基盤自体の耐障害性が要る）。
- **コスト**：Transit Gateway はアタッチメントと処理データ量で課金され、VPC ピアリングより割高になりやすい。NAT ゲートウェイも共有すれば1個分の料金で済むが、共有基盤の障害が全部に広がる。コストと分離はトレードオフである。「安くしたい」だけならピアリング、「管理を楽にしたい」なら Transit Gateway、という整理が試験でも出る。
- **運用（統治）**：アカウントが増えるほど、統治の仕組みが要る。Control Tower の Account Factory でアカウント作成をテンプレート化し、SCP とコントロールで OU ごとに統治する（第4週 Day 5）。ネットワークの変更も、共有サービスアカウントの担当者が中央で管理する。試験では「アカウントが増えて設定がバラバラになった」→ Account Factory、「通信の経路を中央で制御したい」→ Transit Gateway、という出方をする。

## 4. ミニ問題（15分、答えは下）

**Q1**：開発・本番・共有サービスの3アカウントがある。開発アカウントの Lambda から、本番アカウントの KMS で暗号化した S3 オブジェクトを読ませたい。キーポリシー・IAM ポリシー・バケットポリシー・SCP のどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。

**Q2**：100のアカウントと50の VPC がある組織で、すべての VPC を1つの共有サービス VPC につなぎたい。VPC ピアリングと Transit Gateway のどちらを選ぶか。推移性（transitive）の違いと、運用コストの観点から説明せよ。

**Q3**：共有サービスアカウントに置いた社内 API を、各ワークロードアカウントの VPC からプライベートに呼びたい。インターネットを経由してはいけない。PrivateLink と Transit Gateway のどちらを使うか。両者の役割の違いも含めて説明せよ。

### 答え・解説

- **A1**：4つの層すべてが要る。① **バケットポリシー**で、開発アカウントの Lambda 実行ロールをプリンシパルに書き、`s3:GetObject` を許可する。② **Lambda 実行ロール側の IAM ポリシー**でも、対象バケットへの `s3:GetObject` を許可する（別アカウントのプリンシパルには、リソース側とアイデンティティ側の両方の許可が要る。第4週 Day 1）。③ **KMS のキーポリシー**で、開発アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する（KMS の鍵は、キーポリシーの許可がないと、IAM ポリシーだけでは使えない。第4週 Day 2）。④ **SCP** は「許可」ではなく「上限」である。開発アカウントの SCP で `s3:GetObject` や `kms:Decrypt` が拒否されていれば、上の3つの許可があっても使えない。SCP で拒否されていないことを確認する。1か所だけでは、他の層で暗黙の拒否になり、読み取れない。暗号化した S3 を読むには「S3 の許可」と「KMS の許可」の両方が要る、というのが要点（第4週のチェックポイント1問目と同じ構造）。
- **A2**：**Transit Gateway** を選ぶ。VPC ピアリングには推移性がないため、50の VPC を全部つなぐには 50×49/2 = 1,225 本のピアリングが必要になり、運用が破綻する。Transit Gateway なら、各 VPC はハブに1本ずつアタッチするだけで、スポーク同士はハブ経由でつながる。ルートテーブルを分ければ、開発と本番の通信を分けられる。料金はアタッチメントと処理データ量で、ピアリングより割高になりやすいが、50の VPC では運用コストの削減が上回る。共有サービスアカウントにハブを置くのが定番である。
- **A3**：**PrivateLink** を使う。Transit Gateway は「VPC 同士をつなぐ網」で、サービスを呼び出す仕組みではない。PrivateLink は、サービス提供側（共有サービスアカウント）が NLB の前にエンドポイントサービスを作り、利用側（各ワークロードアカウント）が自分の VPC にインターフェイスエンドポイントを作ることで、プライベート IP で API を呼び出せる。インターネットを経由しない。Transit Gateway は、利用側の VPC と共有サービス VPC をつなぐときに使うことはあるが、サービス呼び出しそのものは PrivateLink の役割である。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「分離するのは責任と blast radius、共有するのは重い基盤／ピアリングは直結で推移性なし、Transit Gateway はハブで推移性あり／サービス呼び出しは PrivateLink」）。
- 週末の総仕上げに向けたメモ：今日の Q1〜Q3 は、キックオフのチェックポイント1〜2問目と重なる。答えを見ずに言えるか、週末に確認する。
- 明日（火 12/8）はデータアーキテクチャの意思決定（Aurora／DynamoDB／S3の選び方）。第3週 Day 4〜5 の内容を、判断フローに落とし込む。

## 関連

- 週次プラン：`week5-kickoff.md`（月 12/7 はマルチアカウント＋ネットワークの統合設計、火 12/8 はデータアーキテクチャの意思決定、週末は分野①②の総仕上げ）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、クロスアカウントの3か所の許可）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、エンベロープ暗号化）
- Day 5 シート：`week4-day5-compliance-governance.md`（Control Tower、OU 設計、委任管理者パターン）
- 第2週：`week2-day1-organizations-scp.md`（Organizations の骨格、SCP の評価ロジック）、`week2-day3-vpc-lattice.md`（VPC Lattice。サービス間接続のもう1つの選択肢）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 5 Day 1 (Mon 12/7) Study Sheet: Integrated Multi-Account + Network Design

Time required: 60 minutes (review 10 min + concepts/execution model 25 min + choosing between options 10 min + questions 15 min). This integrates Domain 1 (architecture design and implementation) and Domain 2 (security / compliance / governance). It is the first day of Week 5, assembling the elements from Weeks 2–4 into "one architecture." It also lays the groundwork for the Domains 1–2 wrap-up over the weekend (12/12–13).

## 0. Review: Connecting to Weeks 2–4 (10 min)

- Week 2 was about "the skeleton of the organization." The OU design and SCPs in Organizations are "organization-level guardrails (upper limits)," and they do not apply to the management account.
- Week 4 was about "the governance mechanism." Control Tower is the foundation of the landing zone, Audit Manager is the evidence, and Artifact is the certificate. The three layers of prevention, detection, and recording are run as an organization.
- Today we put "networking and shared services" on top of that skeleton and governance. The keywords are "**shared services account**," "**Transit Gateway**," and "**PrivateLink**." On the exam, "what goes in which account" and "which connectivity method to choose" are tested more than knowledge of individual services.
- Today's core takeaway is "**separate what you isolate from what you share**." What you isolate is "responsibility and blast radius"; what you share is "the heavy things and the things everyone uses."

## 1. The Multi-Account Skeleton: Separating OUs, Shared Services, and Networking (15 min)

**The purpose of multi-account is isolation and governance.** If you put everything in one account, a developer's mistake directly affects production, and audit evidence gets mixed together. When you separate accounts, the IAM boundary becomes the "boundary of responsibility."

- **Standard OU design**: **Security OU** (log archive account, audit account — the two dedicated accounts Control Tower creates), **Infrastructure OU** (for shared services: shared infrastructure such as networking, DNS, and CI/CD), **Workloads OU** (for production; stricter governance), **Sandbox OU** (for development and experimentation; looser governance). You vary the SCPs and Control Tower controls by OU. "Strict for production, loose for experimentation" is only possible because you separate by OU (Week 4 Day 5).
- The **shared services account** is an account that gathers the infrastructure everyone uses in one place. Examples of what goes there: a shared VPC (the Transit Gateway hub), shared DNS (Route 53 private hosted zones), shared ECR/Artifact repositories, and centralized log aggregation (delegated administrator for Security Hub/GuardDuty). There are two reasons to share. 1. **Build heavy things only once** (don't create a Transit Gateway or NAT gateway per account). 2. **Centralize governance in one place** (logs and audit evidence collect in one place).
- **Where to draw the line between what to share and what to isolate**: share "infrastructure" (networking, DNS, logs, auditing); isolate "workloads" (development vs. production, each team's applications). Separating workloads keeps one workload's failure or misconfiguration from spreading to other workloads (reducing the blast radius). On the exam, "we want to separate development and production" → separate the accounts; "we want the DNS everyone uses in one place" → shared services account.
- **Sharing resources across accounts**: with Resource Access Manager (RAM), you can share a Transit Gateway, subnets, Route 53 zones, and more with other accounts. A shared resource can be "used" from the other account, but "ownership" remains with the sharing side. Separating ownership from use is the basic pattern of multi-account.

## 2. Cross-Account Networking: Transit Gateway / VPC Peering / PrivateLink (10 min)

Once accounts (and VPCs) are separated, the next question is "how to connect them." The three methods have different roles.

- **VPC peering**: connects two VPCs directly, one-to-one. It is simple to set up, but it has **no transitivity**. Even if you peer A with B and A with C, B and C are not connected. Every time you add a VPC, the number of peering combinations grows as n(n-1)/2. It cannot connect VPCs with overlapping CIDRs. It fits when "there are 2–3 VPCs and you only want to connect fixed combinations." On the exam, "the number of VPCs grew and peering exploded" → Transit Gateway.
- **Transit Gateway**: connects multiple VPCs and on-premises networks in a hub-and-spoke topology. **It is transitive.** Spokes connect to each other through the hub. By separating route tables, you can separate development and production traffic (for example, don't put a route to production in the development route table). Because it centralizes connectivity, the standard practice is to place it in the shared services account. Pricing is per attachment plus data processed, so it tends to be more expensive than peering. It fits when "there are many VPCs," "you also want to connect on-premises," or "you want to control traffic paths centrally."
- **VPC endpoints and PrivateLink**: mechanisms for reaching AWS services or services in other accounts from inside a VPC without going out to the internet. An **interface endpoint** (PrivateLink) creates an ENI inside your VPC and reaches the service over a private IP. A **gateway endpoint** is only for S3 and DynamoDB and is added to the route table. PrivateLink is also used when you want to "**call a service in another account privately from your own VPC**." The service provider creates an endpoint service in front of an NLB, and the consumer creates an interface endpoint. On the exam, "we want to reach S3 without going through the internet" → gateway endpoint; "we want to call another account's API privately" → PrivateLink.
- **Choosing among the three**: for a "mesh" between VPCs, Transit Gateway; for a "direct connection" between two VPCs, peering; for a "private path" to a service, PrivateLink/endpoints. Transit Gateway and PrivateLink are sometimes combined (for example, calling a service in the shared services VPC from each VPC via Transit Gateway).

| Method | What it connects | Transitivity | When it fits |
|---|---|---|---|
| VPC peering | VPC to VPC, one-to-one | No | Few VPCs, fixed combinations |
| Transit Gateway | Multiple VPCs + on-premises, hub-and-spoke | Yes | Many VPCs, want central control of traffic paths |
| PrivateLink / interface endpoint | VPC → service (including other accounts) | — | Want to call a service privately |
| Gateway endpoint | VPC → S3 / DynamoDB | — | Want to reach S3/DynamoDB without going through the internet |

## 3. Design Decision Axes: Isolation, Sharing, Cost, Operations (10 min)

Integrated design questions are decided not by service names but by "what you prioritize." Organize them along four axes.

- **Isolation (blast radius)**: keep failures and mistakes from spreading. Separate development and production by account, separate networking by route table, and narrow permissions with SCPs and IAM policies (Week 4 Day 1). The stronger the isolation, the more boundaries you have to manage.
- **Sharing (eliminating duplication)**: build heavy infrastructure only once. Gather Transit Gateway, shared DNS, and centralized log aggregation in the shared services account. Share too much, and a failure of the shared infrastructure spreads everywhere (the shared infrastructure itself needs fault tolerance).
- **Cost**: Transit Gateway is billed per attachment and by data processed, so it tends to be more expensive than VPC peering. A NAT gateway, if shared, costs only one gateway's price, but a failure of the shared infrastructure spreads everywhere. Cost and isolation are a trade-off. "We just want it cheap" → peering; "we want management to be easy" → Transit Gateway. This framing also appears on the exam.
- **Operations (governance)**: the more accounts you have, the more you need a governance mechanism. Template account creation with Control Tower Account Factory, and govern by OU with SCPs and controls (Week 4 Day 5). Network changes are also managed centrally by the people responsible for the shared services account. On the exam, "accounts multiplied and configurations became inconsistent" → Account Factory; "we want to control traffic paths centrally" → Transit Gateway.

## 4. Mini-Questions (15 min, answers below)

**Q1**: There are three accounts: development, production, and shared services. You want a Lambda function in the development account to read an S3 object in the production account that is encrypted with KMS. Explain what to write in each of the key policy, IAM policy, bucket policy, and SCP, and why writing in only one place is not enough.

**Q2**: In an organization with 100 accounts and 50 VPCs, you want to connect all VPCs to one shared services VPC. Choose between VPC peering and Transit Gateway, and explain your choice in terms of the difference in transitivity and operational cost.

**Q3**: You want to call an internal API placed in the shared services account privately from the VPCs of each workload account. Traffic must not go through the internet. Which do you use, PrivateLink or Transit Gateway? Explain, including the difference in their roles.

### Answers and Explanations

- **A1**: All four layers are required. 1. In the **bucket policy**, write the development account's Lambda execution role as the principal and allow `s3:GetObject`. 2. In the **IAM policy on the Lambda execution role side**, also allow `s3:GetObject` on the target bucket (for a principal in another account, you need permission on both the resource side and the identity side; Week 4 Day 1). 3. In the **KMS key policy**, allow `kms:Decrypt` for the development account's Lambda execution role (a KMS key cannot be used with an IAM policy alone if the key policy does not allow it; Week 4 Day 2). 4. An **SCP** is not a "permission" but an "upper limit." If the development account's SCP denies `s3:GetObject` or `kms:Decrypt`, the three permissions above still won't let you use it. Confirm that the SCP does not deny it. With only one place written, another layer implicitly denies access and the object cannot be read. The key point is that reading an encrypted S3 object requires both "S3 permission" and "KMS permission" (the same structure as checkpoint question 1 from Week 4).
- **A2**: Choose **Transit Gateway**. VPC peering has no transitivity, so connecting all 50 VPCs would require 50×49/2 = 1,225 peerings, and operations would break down. With Transit Gateway, each VPC attaches to the hub with just one attachment, and spokes connect through the hub. Separating route tables lets you separate development and production traffic. Pricing is per attachment and by data processed, so it tends to be more expensive than peering, but with 50 VPCs the operational cost savings outweigh that. Placing the hub in the shared services account is the standard practice.
- **A3**: Use **PrivateLink**. Transit Gateway is a "mesh that connects VPCs to each other," not a mechanism for calling a service. With PrivateLink, the service provider (shared services account) creates an endpoint service in front of an NLB, and the consumer (each workload account) creates an interface endpoint in its own VPC, so the API can be called over a private IP. Traffic does not go through the internet. Transit Gateway may be used to connect the consumer VPCs to the shared services VPC, but the service call itself is PrivateLink's role.

## 5. Review Memo (remaining time)

- Write today's three-line summary in your own words (for example: "Isolate responsibility and blast radius; share heavy infrastructure / Peering is a direct connection with no transitivity, Transit Gateway is a hub with transitivity / Service calls are PrivateLink").
- Memo for the weekend wrap-up: today's Q1–Q3 overlap with checkpoint questions 1–2 from the kickoff. Check over the weekend whether you can answer them without looking.
- Tomorrow (Tue 12/8) is data architecture decisions (how to choose among Aurora / DynamoDB / S3). We will turn the Week 3 Day 4–5 content into a decision flow.

## Related

- Weekly plan: `week5-kickoff.md` (Mon 12/7 is integrated multi-account + network design, Tue 12/8 is data architecture decisions, the weekend is the Domains 1–2 wrap-up)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, the three places permissions are needed for cross-account access)
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, envelope encryption)
- Day 5 sheet: `week4-day5-compliance-governance.md` (Control Tower, OU design, delegated administrator pattern)
- Week 2: `week2-day1-organizations-scp.md` (the skeleton of Organizations, SCP evaluation logic), `week2-day3-vpc-lattice.md` (VPC Lattice, another option for service-to-service connectivity)
- Budget alerts: `week1-hands-on-budget-setup.md` (guardrails before hands-on work, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiry has not been reported. Domain scores from the diagnostic test have also not been reported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
