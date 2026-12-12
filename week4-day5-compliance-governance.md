<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 Day 5（金 12/4）学習シート：コンプライアンスとガバナンスの総仕上げ（Control Tower／Audit Manager／Artifact／マルチアカウント戦略）

所要：60分（復習5分＋Control Tower 15分＋Audit Manager 10分＋Artifact 10分＋マルチアカウント戦略と分野②の総整理 5分＋問題15分）。分野②（セキュリティ／コンプライアンス／ガバナンス）。第4週の最終日で、Day 1〜4 の「誰が使えるか」「鍵をどう守るか」「外からの攻撃をどう防ぐか」「防げなかったものをどう見つけて記録するか」に続く「組織として、どう統治するか」の回。分野②の総仕上げであると同時に、週末（12/5〜6）のハンズオンの準備（検証項目メモ）でもある。

## 0. 復習：Day 1〜4 とのつなぎ（5分）

- 今週の流れを一言で言うと、**「許可 → 暗号化 → 防御 → 検出・記録 → 統治」**である。Day 1 の IAM が「誰が使えるか」、Day 2 の KMS が「鍵とデータをどう守るか」、Day 3 の WAF／Shield／Firewall Manager が「外からの攻撃をどう防ぐか」、Day 4 の CloudTrail／Config／GuardDuty が「防げなかったものをどう見つけて記録するか」だった。今日は、その全部を**組織全体で、自動的に、継続的に**回す仕組みである。
- 今日のキーワードは「Control Tower（統治の土台）」「Audit Manager（監査の証拠集め）」「Artifact（AWS 側のコンプライアンス証明）」「マルチアカウント戦略（OU 設計と委任管理）」。覚え方は「**Tower は土台、Audit Manager は証拠、Artifact は証明書、Organizations は器**」である。
- 週末のチェックポイント3問は、今日までで全部答えられるはずである。1問目（別アカウントの Lambda から KMS 暗号化 S3 を読む）は Day 2、2問目（公開Webアプリへの DDoS と SQLインジェクション対策）は Day 3、3問目（暗号化なし RDS の事故防止）は Day 4 である。今日の Q1〜Q3 は、同じ3層（予防・検出・記録）を「組織の統治」の視点から問い直す。

## 1. Control Tower：マルチアカウントの統治の土台（15分）

**Control Tower は、複数の AWS アカウントを統治するためのマネージドサービス**。Organizations の上に乗り、ベストプラクティスに沿った「ランディングゾーン」を自動で作る。手作業でアカウントを作って SCP を貼って CloudTrail を有効化して……とやる代わりに、Control Tower が土台を一括で用意する。

- **ランディングゾーン**は、統治されたマルチアカウント環境の土台である。作ると、**ホームリージョン**（ランディングゾーンの中心リージョン）が決まる。ホームリージョンは**あとから変更できない**ので、試験では「ホームリージョンを変更したい」という設問は「作り直し」が答えになる。ランディングゾーンには、**Security OU** の下に2つの専用アカウントが作られる。**ログアーカイブアカウント**（全アカウントの CloudTrail ログと Config の記録を集める）と**監査アカウント**（Security Hub や GuardDuty の結果を集める、監査チーム用）である。「ログは専用アカウントに集める」は、Day 4 の組織トレイルと同じ考え方で、ここで組織として制度化される。
- **Account Factory** は、アカウントをテンプレートから作る仕組みである。承認済みのテンプレート（ベースライン：どの OU に入れるか、どのコントロールを付けるか）からアカウントを作るので、「作るたびに設定がバラバラになる」ことを防ぐ。カスタマイズもでき、テンプレートに独自のリソースや設定を足せる。
- **コントロール**（旧称ガードレール）は、OU 単位で適用する統治ルールである。**予防的コントロール**（禁止する操作を止める。例：CloudTrail の無効化を禁止）、**検出コントロール**（違反を見つける。Config ルールなどで実装される）、**プロアクティブコントロール**（CloudFormation Hooks で、デプロイ前に非準拠のリソースを止める）の3種類がある。マネージドコントロールは **750 以上**あり、セキュリティ・コスト・耐久性・運用の各分野をカバーする。試験では「どの種類のコントロールか」が問われる。「作らせない」なら予防的またはプロアクティブ、「見つける」なら検出、である。プロアクティブと予防的の違いは、**プロアクティブは「デプロイ前に」CloudFormation のフックで止める**のに対し、**予防的は SCP などで「操作そのもの」を止める**ことである。
- **ドリフト検出**も Control Tower の仕事である。ランディングゾーンの設定が、あとから手作業で変えられていないかを検出する。誰かが監査アカウントの SCP を外したら、ドリフトとして報告される。
- 料金は、**Control Tower 自体に追加料金はない**。課金されるのは、Control Tower が有効化する基盤サービス（Service Catalog、CloudTrail、Config ルールなど）の利用分である。落とし穴は、**Config のコストが増える**ことである。検出コントロールは Config ルールで実装されるため、有効化するコントロールが多いほど Config の記録・評価の件数が増える（Day 4 の Config 料金：CI 0.003 USD／件、ルール評価 0.001 USD／回〜）。「Control Tower は無料だから安心」ではなく、「基盤サービスの課金は別」と整理する。
- 試験の見分け方：「複数アカウントを、ベストプラクティスに沿って自動で統治したい」「アカウント作成をテンプレート化したい」→ Control Tower。「組織全体の最大権限を縛りたい」→ SCP（第2週）。「設定の合否を一覧で出したい」→ Config（Day 4）。Control Tower は SCP や Config を「使う側」で、それらを置き換えるものではない。

## 2. Audit Manager：監査の証拠を自動で集める（10分）

**Audit Manager は、監査に必要な証拠を自動で集めるサービス**。監査人から「PCI DSS のコントロールが守られている証拠を出してください」と言われたとき、手作業でスクリーンショットを集める代わりに、Audit Manager が証拠を継続的に集めて、フレームワークのコントロールにひも付ける。

- **アセスメント**が作業単位である。**フレームワーク**（PCI DSS、SOC 2、HIPAA、ISO 27001 などのプリビルト、またはカスタム）を選んでアセスメントを作ると、Audit Manager は対象リソースごとに **リソースアセスメント**を実行する。1回のアセスメントが1つの証拠を生む。
- 証拠は3種類ある。**設定のスナップショット**（Config などから、リソースの設定を日次・週次・月次で取得。例：S3 バケットの暗号化ポリシー）、**ユーザーアクティビティ**（CloudTrail から、設定変更の操作履歴を取得。例：ルートテーブルの更新）、**コンプライアンスチェック結果**（Security Hub や Config から、コントロールの合否を取得。例：PCI DSS の Security Hub チェック）。Day 4 の3サービスが、ここで「証拠の供給源」としてつながる。
- **委任管理者**を設定すると、監査チームのアカウントで、複数アカウントのアセスメントを集約できる。**監査人には読み取り専用のアクセス**を渡し、証拠を見せる。**手動の証拠**（社外の書類など）もアップロードできる。アセスメントレポートは S3 バケットに生成され、要約文書と証拠フォルダが入る。
- 料金は、**リソースアセスメント 1,000 件あたり 1.25 USD**である。従量課金で、最低料金や前払いはない。**無料枠**があり、初めて使う顧客は **2か月間、月 35,000 件まで無料**である。ただし、レポートの保存先の **S3 料金は別途**かかり、証拠収集のために有効化した Config や Security Hub の料金も別途かかる。証拠の件数は「リソース数 × コントロール数 × 頻度」で膨らむため、対象リソースとフレームワークを絞ることがコスト管理の要点である（公式の料金例：20アカウント・EC2 100台・S3 60バケットの PCI DSS アセスメントで、月 504,000 件 − 無料枠 35,000 件 → 約 586 USD）。
- 試験の見分け方：「監査の証拠を自動で集めて、フレームワークのコントロールにひも付けたい」→ Audit Manager。「AWS 自身のコンプライアンス報告書がほしい」→ Artifact（次節）。「設定の合否を一覧で出したい」→ Config。Audit Manager は「自分の環境の証拠」を集めるサービスで、AWS 側の証明書を出すサービスではない。

## 3. Artifact：AWS 側のコンプライアンス証明（10分）

**Artifact は、AWS 自身のコンプライアンスに関する報告書と合意書を入手するサービス**。監査人から「AWS の SOC 2 レポートを見せてください」と言われたとき、ここから取る。Audit Manager と対になるサービスで、試験ではこの2つの区別が頻出である。

- **レポート**は、AWS のコンプライアンス報告書である。SOC 2、PCI DSS、ISO 27001 などの第三者監査報告書や、AWS のセキュリティ・コンプライアンスに関する文書が置かれている。監査人に渡すのはこちらである。**合意書**は、AWS との契約文書である。NDA（秘密保持契約）、BAA（HIPAA の事業提携契約）などがここで管理できる。新しい合意書が出たら**通知**が来る。
- **Artifact 自体の利用に追加料金はない**。レポートの閲覧と合意書の管理は無料である。
- Audit Manager との区別はこう覚える。**Artifact は「AWS 側の証明」**（AWS が監査を受けて取得した報告書）、**Audit Manager は「自分側の証拠」**（自分の AWS 利用状況から集めた証拠）である。監査人が「AWS のインフラは大丈夫か」と聞いたら Artifact、「あなたの設定は大丈夫か」と聞いたら Audit Manager、である。混ぜないこと。
- 試験の見分け方：「監査人に AWS の SOC レポートを渡したい」「AWS との BAA を確認したい」→ Artifact。「自分の環境の PCI DSS の証拠を自動で集めたい」→ Audit Manager。「脆弱性はないか」→ Inspector（Day 4）。「機密データはどこにあるか」→ Macie（Day 4）。

## 4. マルチアカウント戦略と分野②の総整理（5分）

- **OU 設計**は、組織の形を決める。定番は、**Security OU**（ログアーカイブ、監査）、**Sandbox OU**（開発・実験用、緩めの統治）、**Workloads OU**（本番用、厳しめの統治）、**Infrastructure OU**（共有サービス用）である。OU ごとに SCP と Control Tower のコントロールを変える。「本番は厳しく、実験は緩く」は、OU で分けるからこそできる。
- **委任管理者パターン**は、分野②のあちこちで出てきた。Config はアグリゲーター、Security Hub は集約、Audit Manager はアセスメントの集約、GuardDuty も委任管理者で集約できる。共通点は「**管理は中央集権、適用は各アカウント**」である。監査チームは1か所で見て、各アカウントは自分のリソースを守る。
- **予防・検出・記録の3層**を、分野②の全体像として整理する。

| 層 | 役割 | 主な仕組み |
|---|---|---|
| 予防 | 起きさせない | SCP、Control Tower の予防的／プロアクティブコントロール、IAM ポリシー（Day 1）、KMS のキーポリシー（Day 2） |
| 検出 | 見つける | Config ルール、GuardDuty、Security Hub、Inspector、Macie、Control Tower の検出コントロール |
| 記録 | あとから調べる | CloudTrail（組織トレイル）、Config のタイムライン、Audit Manager の証拠 |
| 統治 | 組織として回す | Organizations、Control Tower、Artifact |

- **週末ハンズオンの準備**：検証項目をメモしておく。① KMS の CMK で暗号化した S3 バケットを作る。② 最小権限の IAM ロールからのみ読み書きできることを確認する（キーポリシー→IAM ポリシー→バケットポリシーの順に切り分ける。Day 2）。③ Config ルールで「未暗号化バケット」を検出させる（Day 4）。④ CloudTrail で誰が何をしたか追えることを確かめる（Day 4）。⑤ 終わったら作ったリソースを削除し、Cost Explorer で確認する。開始前に予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`）。

## 5. ミニ問題（15分、答えは下）

**Q1**：30のアカウントがあり、監査人が PCI DSS の証拠を継続的に求めている。Audit Manager を使って、監査チームが1か所で証拠を見られるようにしたい。どう設計するか。証拠の供給源（Config／Security Hub／CloudTrail）と、監査人への見せ方も含めて説明せよ。

**Q2**：新しいアカウントを作るとき、必ず「CloudTrail 有効、GuardDuty 有効、Config 有効、S3 のパブリックアクセス禁止」というベースラインを付けたい。Control Tower の Account Factory とコントロール、SCP、Config のプロアクティブモードを、それぞれどの場面で使うか説明せよ。

**Q3**：外部の監査人が「AWS の SOC 2 レポート」と「あなたの S3 バケットが暗号化されている証拠」の2つを求めてきた。それぞれどこから出すか。Artifact と Audit Manager の違いを説明せよ。

### 答え・解説

- **A1**：① 監査チームのアカウントを **Audit Manager の委任管理者**にし、PCI DSS のプリビルトフレームワークでアセスメントを作る。② 証拠は3つの供給源から自動で集まる。**設定のスナップショット**は Config などから（例：S3 バケットの暗号化ポリシー）、**ユーザーアクティビティ**は CloudTrail から（例：設定変更の操作履歴）、**コンプライアンスチェック結果**は Security Hub や Config から（例：PCI DSS のチェック結果）である。③ 監査人には **読み取り専用**のアクセスを渡し、アセスメントレポート（S3 に生成される要約文書と証拠フォルダ）を見せる。手動の証拠があればアップロードする。料金はリソースアセスメント 1,000 件あたり 1.25 USD で、初めての顧客は2か月間、月 35,000 件まで無料。対象リソースとフレームワークを絞らないと、件数が膨らむ。
- **A2**：役割分担はこうなる。① **Account Factory**：テンプレートからアカウントを作る。ベースライン（どの OU に入れるか、どのコントロールを付けるか）をテンプレートにしておくことで、「作るたびに設定がバラバラになる」ことを防ぐ。② **Control Tower のコントロール**：OU 単位で適用する。予防的コントロールで「CloudTrail の無効化を禁止」し、検出コントロールで「GuardDuty が無効なアカウント」を見つける。③ **SCP**：組織全体の最大権限を縛る。例：「S3 のパブリックアクセスを許可する操作を禁止」は SCP でも書ける。④ **Config のプロアクティブモード**：リソースを作る前に評価して、違反するリソースの作成を止める。例：暗号化なしの S3 バケットを「作らせない」。Account Factory が「作るときの型」、コントロールと SCP が「組織の縛り」、プロアクティブモードが「作る前の検査」である。
- **A3**：① **AWS の SOC 2 レポートは Artifact から**出す。Artifact は AWS 自身のコンプライアンス報告書（SOC 2、PCI DSS、ISO 27001 など）の置き場で、利用は無料である。② **自分の S3 バケットが暗号化されている証拠は Audit Manager から**出す。Audit Manager は自分の AWS 利用状況から証拠を集めるサービスで、Config の設定スナップショット（S3 バケットの暗号化ポリシー）や Security Hub のチェック結果が証拠になる。③ 区別は「**Artifact は AWS 側の証明、Audit Manager は自分側の証拠**」である。監査人が「AWS のインフラは大丈夫か」と聞いたら Artifact、「あなたの設定は大丈夫か」と聞いたら Audit Manager、である。

## 6. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「Tower は土台、Audit Manager は証拠、Artifact は証明書／予防・検出・記録の3層を組織として回す／管理は中央集権、適用は各アカウント」）。
- 分野②の全体像を、Day 1〜5 の流れで言えるか確認する。「許可（IAM）→ 暗号化（KMS）→ 防御（WAF／Shield）→ 検出・記録（CloudTrail／Config／GuardDuty）→ 統治（Control Tower／Audit Manager／Artifact）」である。
- 週末のチェックポイント3問を、今日までの答えで言えるか確認する。1問目は Day 2 の A1、2問目は Day 3 の A1、3問目は Day 4 の A1 である。3問とも答えられれば、分野②の「予防・検出・記録」の整理はできている。
- 週末ハンズオン（12/5〜6）の検証項目メモ（第4節）を手元に置く。開始前に予算アラートが有効か確認し（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除して Cost Explorer で確認する。所要時間と詰まった点をメモする。
- 来週（12/7〜13）は分野①②のインプット期の最終週である。第2〜4週の進み具合とチェックポイントの結果で、補強する分野を決めて総仕上げに入る。その後は第6週（12/14〜）から分野⑤④③＋生成AI（Bedrock）に進む予定である。

## 関連

- 週次プラン：`week4-kickoff.md`（金 12/4 はコンプライアンスとガバナンスの総仕上げ、週末は KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出のハンズオン）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、フェデレーション、ABAC。「許可は積集合」の考え方）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、グラント、エンベロープ暗号化、ポスト量子暗号）
- Day 3 シート：`week4-day3-network-security.md`（WAF／Shield／Firewall Manager／VPCエンドポイント。チェックポイント2問目の答え）
- Day 4 シート：`week4-day4-detection-audit.md`（CloudTrail／Config／GuardDuty／Security Hub／Inspector／Macie。チェックポイント3問目の答え）
- 第2週：`week2-kickoff.md`（Organizations／SCP の基礎。予防の層）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（今週末 12/5〜6 のハンズオンの進め方の参考。開始前の予算アラート確認と、終了後の削除チェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。
- 料金の出典：AWS Audit Manager 料金ページ（https://aws.amazon.com/audit-manager/pricing/、2026-11-30 確認。リソースアセスメント 1,000 件あたり 1.25 USD、無料枠は初回 2か月間・月 35,000 件まで）。Control Tower は追加料金なし（AWS 公式 FAQ、基盤サービスの利用分は別途課金）。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Day 5 (Fri 12/4) Study Sheet: Wrapping Up Compliance and Governance (Control Tower / Audit Manager / Artifact / Multi-Account Strategy)

Time required: 60 minutes (review 5 min + Control Tower 15 min + Audit Manager 10 min + Artifact 10 min + multi-account strategy and Domain 2 wrap-up 5 min + questions 15 min). Domain 2 (Security / Compliance / Governance). This is the final day of Week 4, and following Day 1–4 — "who can use it," "how to protect the keys," "how to defend against external attacks," and "how to find and record what could not be prevented" — this session covers "how to govern as an organization." It is both the wrap-up of Domain 2 and preparation for the weekend (12/5–6) hands-on (verification checklist notes).

## 0. Review: Connecting with Day 1–4 (5 min)

- In one phrase, this week's flow is **"permit → encrypt → defend → detect/record → govern."** Day 1 IAM was "who can use it," Day 2 KMS was "how to protect keys and data," Day 3 WAF / Shield / Firewall Manager was "how to defend against external attacks," and Day 4 CloudTrail / Config / GuardDuty was "how to find and record what could not be prevented." Today is about the mechanisms that run all of that **organization-wide, automatically, and continuously**.
- Today's keywords are "Control Tower (the foundation of governance)," "Audit Manager (collecting audit evidence)," "Artifact (compliance proof on the AWS side)," and "multi-account strategy (OU design and delegated administration)." A mnemonic: "**Tower is the foundation, Audit Manager is the evidence, Artifact is the certificate, Organizations is the container**."
- You should now be able to answer all three weekend checkpoint questions. Question 1 (reading a KMS-encrypted S3 bucket from Lambda in another account) is Day 2, Question 2 (DDoS and SQL injection countermeasures for a public web app) is Day 3, and Question 3 (preventing an unencrypted RDS incident) is Day 4. Today's Q1–Q3 revisit the same three layers (prevent, detect, record) from the perspective of "organizational governance."

## 1. Control Tower: The Foundation for Governing Multiple Accounts (15 min)

**Control Tower is a managed service for governing multiple AWS accounts.** It sits on top of Organizations and automatically builds a "landing zone" aligned with best practices. Instead of manually creating accounts, attaching SCPs, enabling CloudTrail, and so on, Control Tower sets up the foundation all at once.

- The **landing zone** is the foundation of a governed multi-account environment. When you create one, a **home Region** (the central Region of the landing zone) is decided. The home Region **cannot be changed later**, so on the exam, a question asking to "change the home Region" has "rebuild it" as the answer. In the landing zone, two dedicated accounts are created under the **Security OU**: the **log archive account** (collects CloudTrail logs and Config records from all accounts) and the **audit account** (collects Security Hub and GuardDuty findings, for the audit team). "Collect logs in a dedicated account" is the same idea as Day 4's organization trail, institutionalized here at the organizational level.
- **Account Factory** is the mechanism for creating accounts from templates. Because accounts are created from an approved template (the baseline: which OU to place the account in, which controls to attach), it prevents "settings varying every time an account is created." Customization is also possible; you can add your own resources and settings to the template.
- **Controls** (formerly called guardrails) are governance rules applied per OU. There are three types: **preventive controls** (stop prohibited operations, e.g., prohibiting disabling CloudTrail), **detective controls** (find violations, implemented with Config rules and the like), and **proactive controls** (use CloudFormation Hooks to stop non-compliant resources before deployment). There are **750 or more** managed controls, covering security, cost, durability, and operations. The exam asks "which type of control is it?" If it is "don't let it be created," it is preventive or proactive; if it is "find it," it is detective. The difference between proactive and preventive is that **proactive stops it "before deployment" with a CloudFormation hook**, whereas **preventive stops "the operation itself" with an SCP or similar**.
- **Drift detection** is also Control Tower's job. It detects whether the landing zone configuration has been changed manually afterwards. If someone removes the SCP from the audit account, it is reported as drift.
- For pricing, **Control Tower itself has no additional charge**. What is billed is usage of the underlying services Control Tower enables (Service Catalog, CloudTrail, Config rules, etc.). The pitfall is that **Config costs increase**. Because detective controls are implemented with Config rules, the more controls you enable, the more Config recordings and evaluations there are (Day 4 Config pricing: configuration item USD 0.003 each, rule evaluation from USD 0.001 each). Don't think "Control Tower is free, so no worries"; organize it as "the underlying services are billed separately."
- How to distinguish on the exam: "I want to govern multiple accounts automatically, aligned with best practices" or "I want to templatize account creation" → Control Tower. "I want to cap maximum permissions organization-wide" → SCP (Week 2). "I want a list of configuration pass/fail results" → Config (Day 4). Control Tower is on the "using" side of SCPs and Config; it does not replace them.

## 2. Audit Manager: Automatically Collecting Audit Evidence (10 min)

**Audit Manager is a service that automatically collects the evidence needed for an audit.** When an auditor says, "Please provide evidence that the PCI DSS controls are being followed," instead of manually collecting screenshots, Audit Manager continuously collects evidence and maps it to the framework's controls.

- An **assessment** is the unit of work. When you select a **framework** (prebuilt ones such as PCI DSS, SOC 2, HIPAA, and ISO 27001, or a custom one) and create an assessment, Audit Manager runs a **resource assessment** for each target resource. One assessment produces one piece of evidence.
- There are three types of evidence. **Configuration snapshots** (from Config and the like, obtaining resource configurations daily, weekly, or monthly; e.g., an S3 bucket's encryption policy), **user activity** (from CloudTrail, obtaining the history of configuration-change operations; e.g., route table updates), and **compliance check results** (from Security Hub and Config, obtaining control pass/fail results; e.g., PCI DSS Security Hub checks). Day 4's three services connect here as "sources of evidence."
- If you set up a **delegated administrator**, assessments across multiple accounts can be aggregated in the audit team's account. **Auditors are given read-only access** to view the evidence. **Manual evidence** (such as external documents) can also be uploaded. The assessment report is generated in an S3 bucket and contains a summary document and an evidence folder.
- Pricing is **USD 1.25 per 1,000 resource assessments**. It is pay-as-you-go, with no minimum fee or upfront payment. There is a **free tier**: first-time customers get **up to 35,000 per month free for 2 months**. However, **S3 charges** for storing reports are separate, and charges for Config and Security Hub enabled for evidence collection are also separate. Because the number of evidence items grows as "number of resources × number of controls × frequency," narrowing the target resources and framework is the key to cost management (official pricing example: a PCI DSS assessment with 20 accounts, 100 EC2 instances, and 60 S3 buckets comes to 504,000 per month − 35,000 free tier → about USD 586).
- How to distinguish on the exam: "I want to automatically collect audit evidence and map it to framework controls" → Audit Manager. "I want AWS's own compliance reports" → Artifact (next section). "I want a list of configuration pass/fail results" → Config. Audit Manager collects "evidence about your own environment"; it is not a service that issues certificates on the AWS side.

## 3. Artifact: Compliance Proof on the AWS Side (10 min)

**Artifact is a service for obtaining reports and agreements concerning AWS's own compliance.** When an auditor says, "Please show me AWS's SOC 2 report," you get it from here. It pairs with Audit Manager, and distinguishing these two comes up frequently on the exam.

- **Reports** are AWS's compliance reports. Third-party audit reports such as SOC 2, PCI DSS, and ISO 27001, as well as documents concerning AWS security and compliance, are stored there. This is what you hand to the auditor. **Agreements** are contract documents with AWS. NDAs (non-disclosure agreements), BAAs (HIPAA business associate addenda), and the like can be managed here. When a new agreement is issued, you receive a **notification**.
- **There is no additional charge for using Artifact itself.** Viewing reports and managing agreements is free.
- Remember the distinction from Audit Manager like this: **Artifact is "proof on the AWS side"** (reports AWS obtained by being audited), and **Audit Manager is "evidence on your side"** (evidence collected from your own AWS usage). If the auditor asks, "Is AWS's infrastructure OK?" it's Artifact; if they ask, "Is your configuration OK?" it's Audit Manager. Don't mix them up.
- How to distinguish on the exam: "I want to give the auditor AWS's SOC report" or "I want to check the BAA with AWS" → Artifact. "I want to automatically collect PCI DSS evidence for my own environment" → Audit Manager. "Are there vulnerabilities?" → Inspector (Day 4). "Where is the sensitive data?" → Macie (Day 4).

## 4. Multi-Account Strategy and Domain 2 Wrap-Up (5 min)

- **OU design** determines the shape of the organization. The standard pattern is a **Security OU** (log archive, audit), a **Sandbox OU** (for development and experimentation, with looser governance), a **Workloads OU** (for production, with stricter governance), and an **Infrastructure OU** (for shared services). SCPs and Control Tower controls are varied per OU. "Strict for production, loose for experimentation" is possible precisely because they are separated by OU.
- The **delegated administrator pattern** appeared all over Domain 2. Config has aggregators, Security Hub has aggregation, Audit Manager aggregates assessments, and GuardDuty can also be aggregated with a delegated administrator. The common thread is "**management is centralized, enforcement is in each account**." The audit team views everything in one place, and each account protects its own resources.
- Organize the **three layers of prevent, detect, and record** as the overall picture of Domain 2.

| Layer | Role | Main mechanisms |
|---|---|---|
| Prevent | Don't let it happen | SCPs, Control Tower preventive/proactive controls, IAM policies (Day 1), KMS key policies (Day 2) |
| Detect | Find it | Config rules, GuardDuty, Security Hub, Inspector, Macie, Control Tower detective controls |
| Record | Investigate afterwards | CloudTrail (organization trail), Config timeline, Audit Manager evidence |
| Govern | Run it as an organization | Organizations, Control Tower, Artifact |

- **Weekend hands-on preparation**: note down the verification items. (1) Create an S3 bucket encrypted with a KMS CMK. (2) Verify that only a least-privilege IAM role can read and write (isolate in the order key policy → IAM policy → bucket policy; Day 2). (3) Have a Config rule detect an "unencrypted bucket" (Day 4). (4) Confirm that CloudTrail lets you trace who did what (Day 4). (5) When finished, delete the resources you created and check in Cost Explorer. Before starting, confirm that the budget alert is enabled (`week1-hands-on-budget-setup.md`).

## 5. Mini Questions (15 min, answers below)

**Q1**: There are 30 accounts, and the auditor is continuously requesting PCI DSS evidence. Using Audit Manager, you want the audit team to be able to view evidence in one place. How would you design this? Explain including the sources of evidence (Config / Security Hub / CloudTrail) and how to show it to the auditor.

**Q2**: When creating a new account, you always want to attach the baseline "CloudTrail enabled, GuardDuty enabled, Config enabled, S3 public access prohibited." Explain in which situations you would use each of Control Tower's Account Factory and controls, SCPs, and Config proactive mode.

**Q3**: An external auditor has requested two things: "AWS's SOC 2 report" and "evidence that your S3 buckets are encrypted." Where do you get each from? Explain the difference between Artifact and Audit Manager.

### Answers and Explanations

- **A1**: (1) Make the audit team's account the **Audit Manager delegated administrator** and create an assessment with the prebuilt PCI DSS framework. (2) Evidence is automatically collected from three sources: **configuration snapshots** from Config and the like (e.g., an S3 bucket's encryption policy), **user activity** from CloudTrail (e.g., the history of configuration-change operations), and **compliance check results** from Security Hub and Config (e.g., PCI DSS check results). (3) Give the auditor **read-only** access and show them the assessment report (the summary document and evidence folder generated in S3). If there is manual evidence, upload it. Pricing is USD 1.25 per 1,000 resource assessments, and first-time customers get up to 35,000 per month free for 2 months. If you don't narrow the target resources and framework, the count balloons.
- **A2**: The division of roles is as follows. (1) **Account Factory**: creates accounts from a template. By making the baseline (which OU to place the account in, which controls to attach) part of the template, it prevents "settings varying every time an account is created." (2) **Control Tower controls**: applied per OU. A preventive control "prohibits disabling CloudTrail," and a detective control finds "accounts where GuardDuty is disabled." (3) **SCPs**: cap maximum permissions organization-wide. For example, "prohibit operations that allow S3 public access" can also be written as an SCP. (4) **Config proactive mode**: evaluates before a resource is created and stops creation of violating resources. For example, "don't let an unencrypted S3 bucket be created." Account Factory is "the mold at creation time," controls and SCPs are "the organizational constraints," and proactive mode is "the inspection before creation."
- **A3**: (1) **AWS's SOC 2 report comes from Artifact.** Artifact is the repository for AWS's own compliance reports (SOC 2, PCI DSS, ISO 27001, etc.), and using it is free. (2) **Evidence that your own S3 buckets are encrypted comes from Audit Manager.** Audit Manager is a service that collects evidence from your own AWS usage, and Config configuration snapshots (an S3 bucket's encryption policy) and Security Hub check results serve as evidence. (3) The distinction is "**Artifact is proof on the AWS side, Audit Manager is evidence on your side**." If the auditor asks, "Is AWS's infrastructure OK?" it's Artifact; if they ask, "Is your configuration OK?" it's Audit Manager.

## 6. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (e.g., "Tower is the foundation, Audit Manager is the evidence, Artifact is the certificate / run the three layers of prevent, detect, and record as an organization / management is centralized, enforcement is in each account").
- Check whether you can state the overall picture of Domain 2 in the Day 1–5 flow: "permit (IAM) → encrypt (KMS) → defend (WAF / Shield) → detect/record (CloudTrail / Config / GuardDuty) → govern (Control Tower / Audit Manager / Artifact)."
- Check whether you can answer the three weekend checkpoint questions with what you have learned up to today. Question 1 is Day 2's A1, Question 2 is Day 3's A1, and Question 3 is Day 4's A1. If you can answer all three, your organization of Domain 2's "prevent, detect, record" is in place.
- Keep the weekend hands-on (12/5–6) verification checklist notes (Section 4) at hand. Before starting, confirm that the budget alert is enabled (`week1-hands-on-budget-setup.md`), and when finished, delete the resources you created and check in Cost Explorer. Note the time required and any points where you got stuck.
- Next week (12/7–13) is the final week of the input phase for Domains 1 and 2. Based on progress in Weeks 2–4 and the checkpoint results, decide which domains to reinforce and move into the wrap-up. After that, from Week 6 (12/14–), the plan is to move on to Domains 5, 4, and 3 plus generative AI (Bedrock).

## Related

- Weekly plan: `week4-kickoff.md` (Fri 12/4 is the compliance and governance wrap-up; the weekend is a hands-on with KMS-encrypted S3 + least-privilege IAM role + Config detection)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, federation, ABAC; the "permissions are an intersection" idea)
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, grants, envelope encryption, post-quantum cryptography)
- Day 3 sheet: `week4-day3-network-security.md` (WAF / Shield / Firewall Manager / VPC endpoints; the answer to checkpoint Question 2)
- Day 4 sheet: `week4-day4-detection-audit.md` (CloudTrail / Config / GuardDuty / Security Hub / Inspector / Macie; the answer to checkpoint Question 3)
- Week 2: `week2-kickoff.md` (Organizations / SCP fundamentals; the prevent layer)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (reference for how to proceed with this weekend's 12/5–6 hands-on; budget alert check before starting and deletion checklist after finishing)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee USD 300; the SAA 50% voucher expiry has not been reported. Diagnostic test scores by domain have also not been reported, so we are proceeding in the default order.
- Pricing sources: AWS Audit Manager pricing page (https://aws.amazon.com/audit-manager/pricing/, checked 2026-11-30; USD 1.25 per 1,000 resource assessments, free tier up to 35,000 per month for the first 2 months). Control Tower has no additional charge (AWS official FAQ; underlying service usage is billed separately).

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
