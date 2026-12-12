<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 Day 3（水 12/2）学習シート：ネットワークセキュリティ（WAF／Shield／Firewall Manager／VPCエンドポイント）

所要：60分（復習5分＋WAF・Shield 20分＋Firewall Manager 10分＋VPCエンドポイントとPrivateLink 10分＋問題15分）。分野②（セキュリティ／コンプライアンス／ガバナンス）。第4週の3日目で、Day 1・Day 2 の「誰が使えるか」「鍵をどう守るか」に続く「外からの攻撃と、内側への通り道をどう守るか」の回。週末（12/5〜6）のハンズオンでは直接は使わないが、週末のチェックポイント2問目（公開WebアプリへのDDoSとSQLインジェクション対策）の答えそのものである。

## 0. 復習：Day 1・Day 2 とのつなぎ（5分）

- Day 1 の要点は「許可は積集合」で、実効権限は IAM ポリシー ∩ SCP ∩ 権限境界だった。Day 2 は「鍵の許可はキーポリシーが握る」だった。今日も同じ考え方で、**防御は1層ではなく重ねる**。公開Webアプリなら、CloudFront／WAF／Shield が入口、ALB、セキュリティグループ／NACL が VPC 内、という層になる。1層だけでは、他の層で抜ける。
- 第2週の基礎：**セキュリティグループはインスタンス（ENI）単位、ステートフル、許可のみ**。**NACL はサブネット単位、ステートレス、許可／拒否、番号順に評価**。今日の WAF／Shield は、そのさらに外側（L7 と L3/L4 の攻撃）を見る。SG／NACL が「IP・ポートの出入り」を制御するのに対し、WAF は「HTTP リクエストの中身」を見る。置き換えではなく重ねるもの、というのは第2週の Lattice の回と同じ整理である。
- 今日のキーワードは「WAF（Web ACL）」「Shield Standard／Advanced」「Firewall Manager」「VPCエンドポイント（ゲートウェイ／インターフェース）」「PrivateLink」。試験では「どの層で何を防ぐか」「マルチアカウントでどう一括管理するか」「インターネットに出さずに AWS サービスへ行くにはどうするか」がよく出る。

## 1. WAF と Shield：L7 の攻撃と L3/L4 の DDoS は別物（20分）

**WAF は L7（アプリケーション層）のファイアウォール**。HTTP／HTTPS リクエストの中身を見て、許可・ブロック・カウントする。

- 単位は **Web ACL**。Web ACL にルールを並べ、CloudFront ディストリビューション、ALB、API Gateway（REST）、AppSync、Cognito ユーザープール、App Runner などにアタッチする。スコープは2種類で、**CloudFront 用はグローバル（us-east-1 で作成）**、それ以外は**リージョナル**。同じ Web ACL を両方には使えない。
- ルールの種類：**マネージドルールグループ**（AWS が用意した `AWSManagedRulesCommonRuleSet`、`AWSManagedRulesSQLiRuleSet`、`AWSManagedRulesLinuxRuleSet` など。SQLインジェクション、XSS、既知の悪性 IP などをまとめて防ぐ）、**カスタムルール**（IP セット、地理、ヘッダー、URI、レートベースなど自分で書く）、**レートベースルール**（5分間のウィンドウでカウントし、しきい値（最小100）を超えた送信元 IP を一時ブロックする。ブルートフォースやクレデンシャルスタッフィング対策の定番）。
- ルールには **WCU（Web ACL Capacity Unit）**というコストがあり、Web ACL 1つあたり既定で最大 1,500 WCU（引き上げ申請可）。マネージドルールグループは中身の分だけ WCU を食うため、全部入りにはできない。何を入れるかは「守りたい攻撃」から選ぶ。
- アクションは Allow／Block／Count／CAPTCHA・Challenge。**Count は「ブロックせずに記録だけ」**で、導入時のチューニングに使う。いきなり Block にせず、まず Count で誤検知を確認するのが定番である。Bot Control や Fraud Control（アカウント乗っ取り防止）は有料アドオン。
- ログは S3／CloudWatch Logs／Kinesis Data Firehose に出せる。ブロックされたリクエストの理由を確認するには、ログを見る。料金は Web ACL 1つあたり月 5 USD、ルール 1つあたり月 1 USD、リクエスト 100万件あたり 0.60 USD（マネージドルールグループは別料金）。
- 試験の見分け方：「SQLインジェクション／XSS を防ぎたい」→ WAF（マネージドルール）。「1つの IP から大量のリクエスト」→ レートベースルール。「WAF を入れたのにブロックされない」→ ルールが Count になっていないか、スコープ（CloudFront 用かリージョナルか）を間違えていないか、を確認する。

**Shield は L3/L4 の DDoS 対策**。WAF とは見る層が違う。

- **Shield Standard**：すべての AWS 利用者に自動で付く、無料の保護。CloudFront、Route 53、ELB、Global Accelerator などを対象に、SYN フラッドや UDP リフレクションといったインフラ層の攻撃を自動で緩和する。設定は要らない。**Shield Standard だけでは L7 の攻撃は防げない**。
- **Shield Advanced**：有料の追加保護。**月 3,000 USD／組織、1年契約**で、保護対象リソースからのデータ転送量に応じた従量料金が別途かかる。追加されるのは、① リソースごとのトラフィックのベースラインに基づく**高度な検出**、② **Shield Response Team（SRT）への 24時間365日の連絡**（攻撃中の緩和支援。連絡には Business／Enterprise サポートが別途要る）、③ **コスト保護**（DDoS によって EC2 のオートスケーリングや CloudFront の転送量が増えた分の料金を、申請によりクレジットで補填する。自動ではなく、サポートへの申請が必要）、④ L7 の DDoS 対策としての WAF との連携（Advanced 加入者は保護リソースの WAF 料金が含まれる）。
- 落とし穴が2つある。**加入だけでは保護されない**。CloudFront、ALB、Route 53 ホストゾーン、Global Accelerator、Elastic IP といったリソースは、1つずつ `CreateProtection` で登録しなければならない。もう1つ、**コスト保護は「確認された DDoS 攻撃」に限られ、対象は登録済みリソースだけ**である。攻撃でないトラフィック増は対象外。
- 試験の見分け方：「DDoS でサービスが止まらないようにしたい」→ Shield（Standard は自動、Advanced は有料で SRT・コスト保護付き）。「DDoS の最中に AWS の専門家に助けてほしい」→ Shield Advanced＋SRT。「SQLインジェクションも DDoS も、1つのサービスで」→ できない。L7 は WAF、L3/L4 は Shield、と分ける。

| 仕組み | 見る層 | 防ぐもの | 料金 |
|---|---|---|---|
| WAF | L7（HTTP） | SQLi、XSS、悪性 Bot、レート超過 | Web ACL 月5 USD＋ルール＋リクエスト課金 |
| Shield Standard | L3/L4 | SYN フラッド、UDP リフレクション等 | 無料・自動 |
| Shield Advanced | L3/L4＋L7 連携 | 大規模 DDoS、コスト増 | 月3,000 USD／組織＋従量（1年契約） |
| セキュリティグループ | L3/L4（ENI 単位） | 許可した IP・ポート以外 | 無料 |
| NACL | L3/L4（サブネット単位） | 許可／拒否の通信 | 無料 |

## 2. Firewall Manager：マルチアカウントのルールを一括で管理する（10分）

WAF や Shield を1つのアカウントで設定するのは簡単だが、アカウントが数十になると、ルールのばらつきと設定漏れが出る。**Firewall Manager（FMS）は、Organizations の管理アカウントから、複数のアカウント・OU に同じセキュリティポリシーを一括適用する**仕組みである。

- 管理できるポリシーの種類：**WAF ルール**（共通の Web ACL を全アカウントの ALB／CloudFront に適用）、**Shield Advanced**（保護対象リソースへの自動適用）、**セキュリティグループ**（監査ポリシー：使ってはいけないルール、例えば 0.0.0.0/0 からの SSH を検出して自動修復）、**Network Firewall ポリシー**、**DNS Firewall ポリシー**。Network Firewall は VPC 内のステートフルなファイアウォールで、Suricata 互換のルールでドメインのフィルタリングなどができる。FMS はそのポリシーの配布も担う。
- 対象の指定は、OU／アカウント／タグで行う。**新しいアカウントやリソースが追加されても、ポリシーが自動で適用される**。これが FMS の要点で、「設定したはずなのに、新しい ALB に WAF が付いていなかった」という事故を防ぐ。
- コンプライアンスの確認も FMS の仕事である。ポリシーに違反するリソース（WAF が付いていない ALB、監査ポリシーに違反するセキュリティグループなど）を一覧で出し、**自動修復**（違反するセキュリティグループルールを自動で削除する、など）もできる。違反の検出には Config と連動する場面がある。
- 前提として、Organizations の管理アカウントで有効化し、対象を OU／アカウント／タグで指定する。Day 1 の SCP と同じく、**管理は中央集権、適用は各アカウント**という形である。SCP が「できないこと」を組織で縛るのに対し、FMS は「つけるべき防御」を組織で配る。役割が違う。
- 試験の見分け方：「全アカウントの ALB に同じ WAF ルールを付けたい」「新しいアカウントにも自動で付けたい」→ Firewall Manager。「1つのアカウントの ALB だけ」→ WAF を直接付ける。「0.0.0.0/0 からの SSH を全アカウントで禁止したい」→ FMS のセキュリティグループ監査ポリシー（＋ SCP での予防と組み合わせると、木曜の「予防・検出・記録」の整理につながる）。

## 3. VPCエンドポイントと PrivateLink：インターネットに出さずに AWS サービスへ行く（10分）

プライベートサブネットの EC2 や Lambda から S3 や DynamoDB、Systems Manager などを使いたいとき、NAT ゲートウェイ経由でインターネットに出る方法もあるが、**VPCエンドポイントを使えば、トラフィックは AWS のネットワーク内だけを通り、インターネットに出ない**。試験では「インターネットに出さずに」という条件が合図である。

- **ゲートウェイ型エンドポイント**：対象は **S3 と DynamoDB だけ**。料金は無料。VPC のルートテーブルに、対象サービスのプレフィックスリスト宛てのルートを追加する。ENI は作られないため、セキュリティグループは関係ない。制御は**エンドポイントポリシー**（どのプリンシパルが、どのバケット／テーブルに、何をできるか）で行う。
- **インターフェース型エンドポイント**：ほとんどの AWS サービス（Systems Manager、Secrets Manager、ECR、KMS など）と、PrivateLink 対応のサードパーティ製サービスが対象。サブネット内に **ENI** が作られ、プライベート IP でサービスに届く。セキュリティグループが適用され、時間課金＋データ処理量課金がある。既定ではプライベート DNS が有効になり、サービスの DNS 名が ENI のプライベート IP に解決される。
- **PrivateLink**：インターフェース型エンドポイントの仕組みを、自分のサービス（NLB の背後にあるサービス）にも使えるようにしたもの。提供側は NLB＋エンドポイントサービスを作り、**許可するプリンシパル（アカウント／IAM）を許可リストに載せる**。利用側はインターフェース型エンドポイントを作る。提供側と利用側は VPC ピアリングも Transit Gateway も要らず、CIDR が重なっていてもよい。SaaS を VPC 内から使うときの定番である。
- 制御は3か所ある。**エンドポイントポリシー**（エンドポイント経由で何ができるか）、**セキュリティグループ**（インターフェース型の ENI に付ける。許可する送信元は VPC 内の CIDR など）、**リソース側のポリシー**（S3 バケットポリシーで `aws:sourceVpce` や `aws:sourceVpc` の条件を使い、「この VPC エンドポイント経由でなければ拒否」と書く）。3つは別々の層で、1か所だけでは足りない。Day 1 の「許可は積集合」と同じ考え方である。
- 試験の見分け方：「S3 にインターネットに出さずにアクセスしたい」→ ゲートウェイ型エンドポイント（無料）。「Systems Manager や Secrets Manager にプライベートサブネットからアクセスしたい」→ インターフェース型エンドポイント。「自社のサービスを別アカウントの VPC から使わせたい、CIDR は重なっている」→ PrivateLink。「バケットは VPC 内からだけ読ませたい」→ バケットポリシーに `aws:sourceVpce` の条件を書く。

## 4. ミニ問題（15分、答えは下）

**Q1**：公開Webアプリ（CloudFront＋ALB＋EC2）への DDoS と SQLインジェクションを防ぎたい。Shield Standard／Shield Advanced、WAF、Firewall Manager、セキュリティグループの役割分担を説明せよ。あわせて、Shield Advanced に加入しただけで安心できない理由を述べよ。

**Q2**：プライベートサブネットの Lambda から、S3 の特定バケットだけを読ませたい。インターネットには出さない。ゲートウェイ型とインターフェース型のどちらを使い、どこに何を書くか説明せよ。バケットポリシーに書く条件も含めること。

**Q3**：Organizations に 30 のアカウントがある。全アカウントの ALB に同じ WAF ルールを付け、新しいアカウントにも自動で付けたい。また、0.0.0.0/0 からの SSH を許可するセキュリティグループを全アカウントで検出・修復したい。どうするか。WAF を各アカウントで直接付ける方法と比べて、何が違うか説明せよ。

### 答え・解説

- **A1**：層ごとに分ける。① **Shield Standard**（無料・自動）が L3/L4 の DDoS を緩和する。② **Shield Advanced**（月3,000 USD／組織、1年契約）は、高度な検出、SRT への連絡（Business／Enterprise サポートが別途要る）、コスト保護（申請によりクレジット）を追加する。③ **WAF** が L7 の SQLインジェクションや XSS を、マネージドルールグループ（`AWSManagedRulesSQLiRuleSet` など）とレートベースルールで防ぐ。導入時は Count で誤検知を確認してから Block にする。④ **Firewall Manager** は、WAF ルールや Shield Advanced の適用を全アカウントに一括で配る。⑤ **セキュリティグループ**は EC2／ALB の ENI 単位で、許可する IP・ポートだけを通す。Shield Advanced に加入しただけでは安心できない。保護対象リソースは1つずつ登録しなければならず、加入だけでは何も守られない。コスト保護も、確認された DDoS 攻撃・登録済みリソースに限られ、申請が必要である。
- **A2**：**ゲートウェイ型エンドポイント**を使う。対象が S3 で、料金は無料だからである。① VPC のルートテーブルに、S3 のプレフィックスリスト宛てのルートを追加する。② **エンドポイントポリシー**で、読み取りを許可するバケットを特定バケットだけに絞る（既定はフルアクセスのため、絞らないと他のバケットにも行けてしまう）。③ **バケットポリシー**に `aws:sourceVpce` の条件を書き、「この VPC エンドポイント経由のリクエストだけを許可（または、それ以外を拒否）」とする。④ Lambda 実行ロール側の IAM ポリシーでも、対象バケットへの `s3:GetObject` を許可する。インターフェース型は S3 には使わず、Systems Manager や Secrets Manager など、ゲートウェイ型の対象外のサービスに使う。ゲートウェイ型には ENI がないため、セキュリティグループは関係ない。
- **A3**：**Firewall Manager** を使う。管理アカウントで、WAF ルールのポリシーとセキュリティグループ監査ポリシーを作り、対象を OU／アカウント／タグで指定する。新しいアカウントや ALB が追加されても、ポリシーが自動で適用される。セキュリティグループ監査ポリシーは、0.0.0.0/0 からの SSH を許可するルールを検出し、自動修復（違反ルールの削除）もできる。各アカウントで WAF を直接付ける方法との違いは、**ばらつきと設定漏れ**である。直接付ける方法では、新しいアカウントや ALB に付け忘れが起き、ルールの変更も各アカウントで繰り返す必要がある。FMS では、ルールの変更は1か所で済み、適用漏れはコンプライアンスの一覧で確認できる。なお、SCP は「できないこと」を縛る予防の層で、FMS は「つけるべき防御」を配る層であり、両者は置き換えではなく組み合わせるものである（木曜の「予防・検出・記録」の整理につながる）。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「L7 は WAF、L3/L4 は Shield／防御は層で重ねる／マルチアカウントは FMS で一括」）。
- 週末のチェックポイント2問目（公開WebアプリへのDDoSとSQLインジェクション対策）を、今日の A1 で答えられるか確認する。チェックポイント1問目（別アカウントの Lambda から KMS 暗号化 S3 を読む）は Day 2 の A1、3問目（暗号化なし RDS の事故防止）は木曜の「予防・検出・記録」でつなげる。
- 週末ハンズオン（12/5〜6）の検証項目を思い出す：KMS の CMK で暗号化した S3 バケットを作り、最小権限の IAM ロールからのみ読み書きできることを確認する。キーポリシー→IAM ポリシー→バケットポリシーの順に切り分ける。Config ルールで未暗号化バケットを検出させる。

## 関連

- 週次プラン：`week4-kickoff.md`（水 12/2 はネットワークセキュリティ、木 12/3 は検出と監査、金 12/4 はコンプライアンスとガバナンスの総仕上げ、週末は KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出のハンズオン）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、フェデレーション、ABAC。「許可は積集合」の考え方）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、グラント、エンベロープ暗号化、ポスト量子暗号。Q1 は Day 1・Day 2 の A1 と同じ3層の問題）
- 第2週：`week2-kickoff.md`（水 11/18 はネットワーク基礎の再確認。セキュリティグループと NACL の使い分け）、`week2-day3-vpc-lattice.md`（セキュリティグループ／NACL と Lattice の認証ポリシーの重ね方）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（今週末 12/5〜6 のハンズオンの進め方の参考。開始前の予算アラート確認と、終了後の削除チェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Day 3 (Wed 12/2) Study Sheet: Network Security (WAF / Shield / Firewall Manager / VPC Endpoints)

Time required: 60 minutes (review 5 min + WAF and Shield 20 min + Firewall Manager 10 min + VPC endpoints and PrivateLink 10 min + questions 15 min). Domain 2 (Security / Compliance / Governance). Day 3 of Week 4, following Day 1 and Day 2's "who can use it" and "how to protect keys" with "how to protect against external attacks and the pathways inward." It is not used directly in the weekend (12/5–6) hands-on, but it is exactly the answer to weekend checkpoint question 2 (DDoS and SQL injection countermeasures for a public web app).

## 0. Review: Connecting to Day 1 and Day 2 (5 min)

- The key point of Day 1 was "permissions are an intersection," with effective permissions being IAM policy ∩ SCP ∩ permissions boundary. Day 2 was "the key policy controls key permissions." Today's thinking is the same: **defense is layered, not a single layer**. For a public web app, CloudFront / WAF / Shield are the entrance, then the ALB, then security groups / NACLs inside the VPC. With only one layer, attacks slip through at other layers.
- Week 2 basics: **security groups are per instance (ENI), stateful, allow-only**. **NACLs are per subnet, stateless, allow/deny, evaluated in number order**. Today's WAF / Shield look further out (L7 and L3/L4 attacks). While SGs / NACLs control "IP and port traffic in and out," WAF looks at "the contents of HTTP requests." They are layered, not replacements, the same framing as the Week 2 Lattice session.
- Today's keywords are "WAF (Web ACL)," "Shield Standard / Advanced," "Firewall Manager," "VPC endpoints (gateway / interface)," and "PrivateLink." On the exam, "what to prevent at which layer," "how to manage centrally across multiple accounts," and "how to reach AWS services without going to the internet" come up often.

## 1. WAF and Shield: L7 Attacks and L3/L4 DDoS Are Different Things (20 min)

**WAF is an L7 (application layer) firewall**. It inspects the contents of HTTP/HTTPS requests and allows, blocks, or counts them.

- The unit is a **Web ACL**. You line up rules in a Web ACL and attach it to a CloudFront distribution, ALB, API Gateway (REST), AppSync, Cognito user pool, App Runner, and so on. There are two scopes: **for CloudFront it is global (created in us-east-1)**, and otherwise it is **regional**. The same Web ACL cannot be used for both.
- Rule types: **managed rule groups** (provided by AWS, such as `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesSQLiRuleSet`, and `AWSManagedRulesLinuxRuleSet`, collectively preventing SQL injection, XSS, known malicious IPs, and so on), **custom rules** (written yourself, such as IP sets, geography, headers, URI, and rate-based rules), and **rate-based rules** (count over a 5-minute window and temporarily block source IPs exceeding a threshold (minimum 100). A staple against brute force and credential stuffing).
- Rules have a cost called **WCU (Web ACL Capacity Units)**, with a default maximum of 1,500 WCU per Web ACL (increases can be requested). Managed rule groups consume WCU for their contents, so you cannot include everything. Choose what to include based on "the attacks you want to prevent."
- Actions are Allow / Block / Count / CAPTCHA and Challenge. **Count is "record only, without blocking"** and is used for tuning during rollout. The standard approach is not to start with Block, but to first check for false positives with Count. Bot Control and Fraud Control (account takeover prevention) are paid add-ons.
- Logs can be sent to S3 / CloudWatch Logs / Kinesis Data Firehose. To check why a request was blocked, look at the logs. Pricing is 5 USD per month per Web ACL, 1 USD per month per rule, and 0.60 USD per million requests (managed rule groups are charged separately).
- How to tell on the exam: "I want to prevent SQL injection / XSS" → WAF (managed rules). "A large volume of requests from a single IP" → rate-based rule. "I deployed WAF but nothing is blocked" → check whether the rule is set to Count, and whether the scope (for CloudFront or regional) is wrong.

**Shield is L3/L4 DDoS protection**. It looks at a different layer from WAF.

- **Shield Standard**: free protection automatically included for all AWS users. It automatically mitigates infrastructure-layer attacks such as SYN floods and UDP reflection for CloudFront, Route 53, ELB, Global Accelerator, and so on. No configuration is needed. **Shield Standard alone cannot prevent L7 attacks**.
- **Shield Advanced**: paid additional protection. **3,000 USD per month per organization, 1-year contract**, plus usage-based charges based on data transfer from protected resources. What it adds is: ① **advanced detection** based on per-resource traffic baselines, ② **24/7 access to the Shield Response Team (SRT)** (mitigation support during an attack; contacting them separately requires Business / Enterprise support), ③ **cost protection** (fees for increased EC2 Auto Scaling or CloudFront transfer caused by DDoS are reimbursed as credits upon application; it is not automatic and requires applying to Support), and ④ integration with WAF for L7 DDoS protection (WAF fees for protected resources are included for Advanced subscribers).
- There are two pitfalls. **Subscribing alone does not protect you**. Resources such as CloudFront, ALB, Route 53 hosted zones, Global Accelerator, and Elastic IPs must each be registered with `CreateProtection`. The other is that **cost protection is limited to "confirmed DDoS attacks" and only for registered resources**. Traffic increases that are not attacks are not covered.
- How to tell on the exam: "I want to keep the service up during DDoS" → Shield (Standard is automatic; Advanced is paid and includes SRT and cost protection). "I want AWS experts to help during a DDoS" → Shield Advanced + SRT. "SQL injection and DDoS with a single service" → not possible. Separate them: L7 is WAF, L3/L4 is Shield.

| Mechanism | Layer inspected | What it prevents | Price |
|---|---|---|---|
| WAF | L7 (HTTP) | SQLi, XSS, malicious bots, rate excess | Web ACL 5 USD/month + rules + request charges |
| Shield Standard | L3/L4 | SYN floods, UDP reflection, etc. | Free, automatic |
| Shield Advanced | L3/L4 + L7 integration | Large-scale DDoS, cost increases | 3,000 USD/month per organization + usage (1-year contract) |
| Security group | L3/L4 (per ENI) | Anything other than allowed IPs/ports | Free |
| NACL | L3/L4 (per subnet) | Allowed/denied traffic | Free |

## 2. Firewall Manager: Managing Rules Across Multiple Accounts Centrally (10 min)

Configuring WAF or Shield in a single account is easy, but with dozens of accounts, rule inconsistencies and configuration gaps appear. **Firewall Manager (FMS) applies the same security policy to multiple accounts and OUs from the Organizations management account**.

- Policy types it can manage: **WAF rules** (apply a common Web ACL to ALBs / CloudFront in all accounts), **Shield Advanced** (automatic application to protected resources), **security groups** (audit policies: detect and automatically remediate rules that must not be used, for example SSH from 0.0.0.0/0), **Network Firewall policies**, and **DNS Firewall policies**. Network Firewall is a stateful firewall inside the VPC that can do domain filtering and more with Suricata-compatible rules. FMS also handles distribution of those policies.
- Targets are specified by OU / account / tag. **Even when new accounts or resources are added, the policy is applied automatically**. This is the key point of FMS, preventing incidents like "I thought I had configured it, but the new ALB had no WAF attached."
- Compliance checking is also FMS's job. It lists resources violating policies (ALBs without WAF, security groups violating audit policies, and so on) and can perform **automatic remediation** (for example, automatically deleting violating security group rules). Violation detection sometimes works together with Config.
- As a prerequisite, it is enabled in the Organizations management account, with targets specified by OU / account / tag. Like Day 1's SCP, the form is **centralized management, applied in each account**. While SCP restricts "what cannot be done" across the organization, FMS distributes "the defenses that should be attached" across the organization. Their roles differ.
- How to tell on the exam: "I want to attach the same WAF rules to ALBs in all accounts" / "I want it attached automatically to new accounts too" → Firewall Manager. "Only the ALB in a single account" → attach WAF directly. "I want to prohibit SSH from 0.0.0.0/0 in all accounts" → FMS security group audit policy (+ combining it with prevention via SCP connects to Thursday's "prevent, detect, record" framing).

## 3. VPC Endpoints and PrivateLink: Reaching AWS Services Without Going to the Internet (10 min)

When you want to use S3, DynamoDB, Systems Manager, and so on from EC2 or Lambda in a private subnet, one option is going out to the internet via a NAT gateway, but **with VPC endpoints, traffic stays within the AWS network and never goes to the internet**. On the exam, the condition "without going to the internet" is the signal.

- **Gateway endpoints**: targets are **S3 and DynamoDB only**. Free of charge. A route to the target service's prefix list is added to the VPC route table. No ENI is created, so security groups are irrelevant. Control is via the **endpoint policy** (which principal can do what to which bucket/table).
- **Interface endpoints**: targets are most AWS services (Systems Manager, Secrets Manager, ECR, KMS, and so on) and PrivateLink-enabled third-party services. An **ENI** is created in the subnet, and the service is reached via a private IP. Security groups apply, and there are hourly charges plus data processing charges. Private DNS is enabled by default, so the service's DNS name resolves to the ENI's private IP.
- **PrivateLink**: extends the interface endpoint mechanism to your own service (a service behind an NLB). The provider creates an NLB + endpoint service and **puts the allowed principals (accounts/IAM) on an allowlist**. The consumer creates an interface endpoint. Neither VPC peering nor Transit Gateway is needed between provider and consumer, and CIDRs may overlap. This is the standard way to use SaaS from inside a VPC.
- There are three places for control. The **endpoint policy** (what can be done via the endpoint), the **security group** (attached to the interface endpoint's ENI; allowed sources are CIDRs inside the VPC, etc.), and the **resource-side policy** (using `aws:sourceVpce` or `aws:sourceVpc` conditions in an S3 bucket policy to write "deny unless via this VPC endpoint"). The three are separate layers, and one alone is not enough. This is the same thinking as Day 1's "permissions are an intersection."
- How to tell on the exam: "I want to access S3 without going to the internet" → gateway endpoint (free). "I want to access Systems Manager or Secrets Manager from a private subnet" → interface endpoint. "I want another account's VPC to use our service, and CIDRs overlap" → PrivateLink. "I want the bucket readable only from inside the VPC" → write an `aws:sourceVpce` condition in the bucket policy.

## 4. Mini Questions (15 min, answers below)

**Q1**: You want to prevent DDoS and SQL injection against a public web app (CloudFront + ALB + EC2). Explain the division of roles among Shield Standard / Shield Advanced, WAF, Firewall Manager, and security groups. Also state why subscribing to Shield Advanced alone is not enough to feel safe.

**Q2**: From Lambda in a private subnet, you want to allow reading only a specific S3 bucket, without going to the internet. Explain whether to use a gateway or interface endpoint and what to write where, including the condition to write in the bucket policy.

**Q3**: There are 30 accounts in Organizations. You want to attach the same WAF rules to ALBs in all accounts and have them attached automatically to new accounts. You also want to detect and remediate security groups allowing SSH from 0.0.0.0/0 in all accounts. What do you do? Explain how this differs from attaching WAF directly in each account.

### Answers and Explanations

- **A1**: Separate by layer. ① **Shield Standard** (free, automatic) mitigates L3/L4 DDoS. ② **Shield Advanced** (3,000 USD/month per organization, 1-year contract) adds advanced detection, access to the SRT (Business / Enterprise support separately required), and cost protection (credits upon application). ③ **WAF** prevents L7 SQL injection and XSS with managed rule groups (such as `AWSManagedRulesSQLiRuleSet`) and rate-based rules. During rollout, check for false positives with Count before switching to Block. ④ **Firewall Manager** distributes the application of WAF rules and Shield Advanced to all accounts centrally. ⑤ **Security groups** pass only allowed IPs and ports, per ENI of EC2/ALB. Subscribing to Shield Advanced alone is not enough to feel safe. Protected resources must each be registered; subscribing alone protects nothing. Cost protection is also limited to confirmed DDoS attacks and registered resources, and requires an application.
- **A2**: Use a **gateway endpoint**, because the target is S3 and it is free. ① Add a route to the S3 prefix list in the VPC route table. ② In the **endpoint policy**, restrict readable buckets to only the specific bucket (the default is full access, so without restricting, other buckets could also be reached). ③ In the **bucket policy**, write an `aws:sourceVpce` condition to "allow only requests via this VPC endpoint (or deny all others)." ④ In the IAM policy of the Lambda execution role, also allow `s3:GetObject` on the target bucket. Interface endpoints are not used for S3; they are for services outside the gateway endpoint scope, such as Systems Manager and Secrets Manager. Gateway endpoints have no ENI, so security groups are irrelevant.
- **A3**: Use **Firewall Manager**. In the management account, create a WAF rule policy and a security group audit policy, specifying targets by OU / account / tag. Even when new accounts or ALBs are added, the policies are applied automatically. The security group audit policy can detect rules allowing SSH from 0.0.0.0/0 and perform automatic remediation (deleting violating rules). The difference from attaching WAF directly in each account is **inconsistency and configuration gaps**. With direct attachment, new accounts or ALBs get missed, and rule changes must be repeated in each account. With FMS, rule changes are made in one place, and missed applications can be checked in the compliance list. Note that SCP is a prevention layer restricting "what cannot be done," while FMS is a layer distributing "the defenses that should be attached"; they are combined, not replacements for each other (connecting to Thursday's "prevent, detect, record" framing).

## 5. Reflection Notes (remaining time)

- Write today's 3-line summary in your own words (for example: "L7 is WAF, L3/L4 is Shield / layer your defenses / multi-account is FMS centrally").
- Confirm you can answer weekend checkpoint question 2 (DDoS and SQL injection countermeasures for a public web app) with today's A1. Checkpoint question 1 (reading KMS-encrypted S3 from Lambda in another account) is Day 2's A1, and question 3 (preventing unencrypted RDS incidents) connects to Thursday's "prevent, detect, record."
- Recall the weekend hands-on (12/5–6) verification items: create an S3 bucket encrypted with a KMS CMK and confirm it can be read/written only from a least-privilege IAM role. Isolate issues in the order key policy → IAM policy → bucket policy. Have a Config rule detect an unencrypted bucket.

## Related

- Weekly plan: `week4-kickoff.md` (Wed 12/2 is network security, Thu 12/3 is detection and audit, Fri 12/4 is the compliance and governance wrap-up, and the weekend is the KMS-encrypted S3 + least-privilege IAM role + Config detection hands-on)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, federation, ABAC. The "permissions are an intersection" thinking)
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, grants, envelope encryption, post-quantum cryptography. Q1 is the same 3-layer question as Day 1 and Day 2's A1)
- Week 2: `week2-kickoff.md` (Wed 11/18 is a network basics review. Using security groups vs. NACLs), `week2-day3-vpc-lattice.md` (how to layer security groups / NACLs with Lattice auth policies)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (reference for how to proceed with this weekend's 12/5–6 hands-on. Budget alert check before starting and deletion checklist after finishing)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD; the SAA 50% voucher expiry has not been reported. Domain scores from the diagnostic test have also not been reported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
