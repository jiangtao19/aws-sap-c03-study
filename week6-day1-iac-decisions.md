<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 Day 1（月 12/14）学習シート：IaCの意思決定 — 配る・縛る・見つけるを分ける

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野⑤（運用上の優秀性とオートメーション）タスク5.1。第2週でOrganizations／SCPという「器と縛り」を、第4週でConfig／CloudTrailという「検出と記録」を作った。今日はその器の中身を**どう配り、どう変え、ズレたらどう気づくか**の回である。新しいサービスを覚える回ではなく、「配る仕組み（StackSets）」「縛る仕組み（SCP）」「見つける仕組み（Config／drift検出）」の役割分担を1つの判断として言えるようにする回。週末チェックポイント1（50アカウントへのベースライン配布）が、今日の通しシナリオそのものになる。明日（火 12/15）はCI/CDと安全なデプロイ。

## 0. 復習：第2週・第4週とのつなぎ（10分）

- 第2週の要点：SCPは「許可を与えない、最大の上限を縛る」。OUに付ければ配下のアカウントすべてに効き、新しいアカウントがOUに入った瞬間から効く。ただしSCPは**リソースを作らない**。「暗号化されていないS3を作るな」は言えても、「暗号化設定済みのバケットを全アカウントに置け」は言えない。
- 第4週の要点：Configは「状態」を見る。マネージドルールで違反を検出し、SSM Automationで自動修復もできる。ただしConfigは**配布の仕組みではない**。あるべき姿を最初に置くのはIaCの仕事で、Configは置いた後がズレていないかを見張る仕事である。
- 今日の芯は「**配る・縛る・見つけるは別物で、3つ揃って初めて統治になる**」。StackSetsが配り、SCPが逸脱を予防し、Configとdrift検出が逸脱を見つける。試験問題はこの3つを混ぜて選択肢に並べてくる。「全アカウントに同じ設定を展開したい」→ 配る話。「管理者でも消せないようにしたい」→ 縛る話。「手作業で変えられたら気づきたい」→ 見つける話。まずどの話かを切り分ける。

## 1. 中核の判断フレームワーク（25分）

### 1.1 IaCツールの選択：CloudFormation vs CDK vs Terraform

まず大前提を1つ。**CDKはCloudFormationの代替ではなく、CloudFormationテンプレートを生成する（synth）フロントエンドである**。デプロイ先はCloudFormationスタックであり、ロールバックもdrift検出もCloudFormationの仕組みがそのまま効く。CDKで書いても、実体はスタックである。この一文が言えれば、選択肢の半分は切れる。

| 観点 | CloudFormation | CDK | Terraform |
|---|---|---|---|
| 書き方 | YAML／JSONの宣言的テンプレート | TypeScript／Python等の汎用言語（Construct） | HCLの宣言的設定 |
| 状態管理 | AWSがスタックとして管理（自前stateなし） | CloudFormationスタック（同左） | stateファイルを自前管理（S3バックエンド＋ロックが定番） |
| 抽象化 | ネストスタック／モジュール（再利用単位） | L1（CFNそのまま）／L2（デフォルト付き）／L3（パターン）Construct | モジュール（再利用単位） |
| 強み | AWSネイティブ統合（StackSets、change set、drift検出）、追加ツール不要 | ループ・条件分岐・型チェック、アプリコードと同じ言語・テスト | マルチクラウド／オンプレ横断、プロバイダの広さ、既存資産 |
| 弱み | YAMLが冗長、ロジックが書きにくい | synth結果の確認が要る、ブートストラップが要る | stateの保護・ロック・競合が自己責任、AWS新機能対応はプロバイダ次第 |
| 勝つ場面 | AWSのみで標準化、StackSetsで組織配布、監査でテンプレートそのものを見せたい | 開発チームがアプリと一体でインフラを書く、条件分岐が多い | マルチクラウド、既にTerraform資産・スキルがある組織 |

- 判断の順序：①マルチクラウド／既存Terraform資産があるか → あればTerraformが有力。②AWSのみで、書くのは開発者か運用者か → 開発者がアプリと一緒に書くならCDK、宣言的テンプレートを標準として配るならCloudFormation。③組織全体への配布が要るか → StackSetsはCloudFormation（CDKもsynthすれば乗る）。Terraformで50アカウントに配るなら、パイプライン側でアカウント分回す設計を自前で作ることになる。
- state管理の試験ポイント：Terraformのstateにはリソースの実値（シークレット含む場合がある）が入るため、S3バックエンドの暗号化・バージョニング・ロック・アクセス制限が設計の一部になる。「stateをGitにコミットする」は誤答。CloudFormation／CDKはこの問題自体が存在しない代わりに、スタック外で作られたリソースは管理対象外になる。
- ネストスタックとモジュールは「再利用と分割」の道具。共通部品（VPC、ログ基盤）を子スタック／モジュール化し、親からパラメータで差分を渡す。ただし分割しすぎるとスタック間の依存（Export／ImportValueやSSMパラメータ経由の受け渡し）が運用の重さになる。分割の単位は「ライフサイクルが同じもの」である。

### 1.2 StackSets：マルチアカウント展開の意思決定

StackSetsは、1つのテンプレートから複数アカウント・複数リージョンにスタックインスタンスを展開する仕組み。管理アカウント（または委任管理者アカウント）から操作し、対象はアカウント単位でもOU単位でも指定できる。

| 観点 | サービスマネージド権限 | セルフマネージド権限 |
|---|---|---|
| 前提 | AWS Organizations統合（信頼されたアクセス有効化） | 各アカウントに管理ロール／実行ロールを自前で作成 |
| 対象指定 | OU単位が自然。新規アカウントの**自動デプロイ**可 | アカウントIDを列挙。自動デプロイなし |
| 管理アカウント自身 | スタックインスタンスを配れない（対象外） | ロールを用意すれば対象にできる |
| 向く場面 | 組織のベースライン配布（今日の本命） | Organizations外のアカウント、特殊な権限設計 |

- **自動デプロイ**がサービスマネージドの決め手である。OUに新しいアカウントが追加されると、StackSetが自動でスタックインスタンスを展開する。「50アカウントに配る」だけでなく「51番目が来ても配り漏らさない」まで含めて要件を読む。手作業の個別デプロイは、配り漏らしと手順のばらつきで必ず負ける。
- **操作設定（operation preferences）**で展開の安全弁を付ける：同時実行アカウント数／割合（max concurrent）、失敗許容数／割合（failure tolerance）、リージョンの同時実行と順序。「1リージョンで失敗したら全体を止める」「同時に10%までしか触らない」といったblast radius制限をここで表現する。これは金曜（Day 5）の自動化の制御と同じ考え方である。
- 更新も同じ経路で配る。テンプレートを更新すれば全スタックインスタンスに順次反映され、失敗したアカウントだけを再実行できる。「配布」と「更新」と「再試行」が1つの仕組みに乗るのがStackSetsの価値である。
- Control Towerとの関係：第4週の通り、Control Towerはランディングゾーン全体の土台で、内部でStackSets等を使う。「アカウント発行から統治まで一式」ならControl Tower、「既存組織にベースラインだけ配る」ならStackSets、と切り分ける。

### 1.3 drift検出と是正：ズレに気づく層

driftとは、スタックが管理するリソースがテンプレート外（コンソール手作業など）で変更され、実態とテンプレートがズレた状態である。

- **CloudFormation drift検出**：スタック単位で実行し、リソースごとにIN_SYNC／DRIFTED／DELETED等を返す。限界を正確に覚える：①対応リソースタイプ・プロパティに限られる（全プロパティが見えるわけではない）、②実行した時点のスナップショットで、常時監視ではない、③検出するだけで自動では直さない。定期実行したければEventBridgeスケジュール＋Lambda等で回す設計を足す。
- **Configルール**：継続的に状態を評価する。「暗号化が無効なバケット」「公開されたセキュリティグループ」のような**ポリシー違反**を見つけるのが得意で、SSM Automationによる自動修復までつなげられる。ただし「テンプレートと実態が一致しているか」というdriftそのものは見ていない。見る対象が違う。
- 是正の選択肢：①テンプレート側を正としてスタック更新で実態を戻す（テンプレートが変わっていない場合、実態を戻すにはパラメータ変更等で更新を発火させる工夫が要ることがある）、②手作業変更が正しければテンプレートに取り込んで更新する、③Config＋SSM Automationで自動修復する。どれが正かは「変更が意図的だったか」で決まる。自動修復を無条件に付けると、意図的な緊急変更まで巻き戻す。
- 予防との組み合わせ：そもそも手作業変更をさせないのがSCPやIAM権限境界の仕事。「本番アカウントではIaC実行ロール以外に変更権限を与えない」まで寄せられれば、driftは検出の問題から予防の問題に変わる。

### 1.4 変更のプレビュー・policy as code・シークレット

- **change set**：スタック更新前に「何が追加・変更・削除・置換されるか」をプレビューする。特に**置換（replacement）**はリソースの作り直し＝停止やデータ喪失の入口なので、change setで置換が含まれるかを見るのが運用の要。ただしchange setは成功を保証しない（権限不足や上限超過は実行時に失敗する）。「プレビュー＝安全の証明」ではない。
- **ロールバック挙動**：スタック作成／更新が失敗すると、CloudFormationは自動でロールバックして直前の状態に戻そうとする。データを持つリソースにはDeletionPolicy（Retain／Snapshot）とUpdateReplacePolicyを付け、置換・削除でデータが消えないようにする。「ロールバックで全部元に戻る」と過信しない：置換されたリソースのデータはポリシー次第である。
- **policy as code**は3層で読む：①作成前チェック（cfn-guard／cfn-lintでテンプレートをCIで検証、CloudFormation HooksやConfigのプロアクティブモードで作成前に止める）、②予防（SCP／IAM権限境界で「できないこと」を縛る）、③検出（Configルールで作られた後の違反を見つける）。Day 3のDevSecOpsでパイプライン側からもう一度見る。
- **IaC内のシークレット**：テンプレートに平文で書くのは論外。CloudFormationの動的参照（dynamic references）で、デプロイ時にSecrets Manager（`{{resolve:secretsmanager:...}}`）やSSM Parameter Store（`{{resolve:ssm-secure:...}}`）から解決させる。NoEchoパラメータはコンソール／CLI表示をマスクするだけで、値の受け渡し自体を安全にする仕組みではない、という限界を覚える。もう1つの落とし穴：動的参照はデプロイ時に解決されてリソースに焼き込まれるため、Secrets Manager側でローテーションしても、スタック更新するまでリソース側の値は古いまま、という場合がある。ローテーションとIaC更新の連携まで設計に含める。

### 1.5 通しシナリオ：チェックポイント1「50アカウントのベースライン」

要件：50アカウントに同じベースライン（暗号化・ログ・タグ）を配り、driftに気づき、直せること。

1. **配る**：Organizations統合のStackSets（サービスマネージド権限）で、対象OUにベースラインテンプレート（CloudTrail／Config有効化、暗号化既定、タグ付け用リソース等）を展開する。自動デプロイを有効化し、新規アカウントにも漏れなく配る。操作設定で同時実行と失敗許容を絞り、展開のblast radiusを制限する。管理アカウント自身には配れない点は、別途同等設定を入れる運用で補う。
2. **縛る**：SCPで「ログの無効化」「暗号化なしリソース作成」「許可外リージョン利用」を予防する。StackSetsは置く仕組み、SCPは壊させない仕組み。どちらか一方では足りない：SCPだけでは何も置かれず、StackSetsだけでは置いた後に消されても止められない。
3. **見つける**：Configルール（組織ルールとして配布）で継続評価し、違反はSecurity Hub等に集約する。加えてdrift検出を定期実行し、テンプレートとのズレそのものを点検する。Configはポリシー違反、drift検出はテンプレートとの不一致、と役割を分ける。
4. **直す**：違反の種類で分ける。単純で安全なもの（タグ欠落、暗号化有効化）はConfig＋SSM Automationで自動修復。意図確認が要るものはアラート＋手動是正（スタック更新で戻すか、テンプレートに取り込むか）。自動修復には証跡（CloudTrail）と、暴走を止める制御を付ける（Day 5で深掘り）。
5. **変える**：ベースライン自体の変更は、テンプレート更新→change setで置換の有無を確認→StackSetsで段階展開（まず少数のOU／アカウントで検証してから全体へ）。50アカウント一斉更新は、失敗も50倍になる。

| 役割 | 仕組み | 答える問い | できないこと |
|---|---|---|---|
| 配る | StackSets（＋自動デプロイ） | 全アカウントに同じものを置けたか | 置いた後の変更は止められない |
| 縛る | SCP／IAM権限境界 | そもそも逸脱できるか | リソースは作れない |
| 見つける | Configルール／drift検出 | ズレていないか、違反していないか | Configはテンプレート一致を見ない。drift検出は常時監視ではない |
| 直す | スタック更新／SSM Automation | どうあるべき姿に戻すか | 意図的な変更まで戻す危険がある |


## 2. 試験の落とし穴（10分）

- 「CDKに移行すればCloudFormationの制約から解放される」→ 誤り。CDKはsynthしてCloudFormationにデプロイする。スタックのロールバック・drift・上限はそのまま残る。
- 「SCPで全アカウントにCloudTrailを有効化する」→ SCPはリソースを作れない。有効化（配布）はStackSets／Control Tower／組織トレイル、無効化の禁止（予防）がSCP。
- 「drift検出を有効化すれば常時監視できる」→ drift検出は実行時点のスナップショットで、対応リソース／プロパティも限られる。継続評価はConfig、定期drift検出はスケジュール実行の設計が要る。
- 「Configルールが準拠ならテンプレートと一致している」→ Configはポリシー（あるべき状態の条件）を見るのであって、テンプレートとの一致は見ていない。両方要る場面がある。
- 「change setで確認したから更新は失敗しない」→ change setは差分のプレビューで、権限・上限・依存関係の実行時失敗までは保証しない。
- 「NoEchoを付けたからシークレットは安全」→ NoEchoは表示マスクにすぎない。値そのものはSecrets Manager／SSM Parameter Storeに置き、動的参照で解決する。ローテーション後の再反映（スタック更新）も忘れない。
- 「StackSetsなら管理アカウントにも同じように配れる」→ サービスマネージド権限では管理アカウントは対象外。ここを問う選択肢が出る。
- 「TerraformのstateはGitで管理すれば履歴も残ってよい」→ stateには実値が入る。暗号化したリモートバックエンド＋ロック＋アクセス制限が前提。

## 3. ミニ問題（15分、答えは下）

1. 50アカウントの組織で、新規アカウントが追加されるたびに、暗号化・ログ・タグのベースラインを自動で適用し、管理者でもログを無効化できないようにしたい。最も適切な組み合わせはどれか。
   A. 各アカウントに個別にCloudFormationスタックをデプロイし、手順書で新規アカウント対応を徹底する
   B. サービスマネージド権限のStackSetsでOUにベースラインを展開し自動デプロイを有効化、SCPでログ無効化を禁止する
   C. SCPでベースラインリソースを作成し、Configルールで新規アカウントを検出する
   D. Terraformのstateをアカウントごとに分け、パイプラインで全アカウントにapplyする
2. 本番スタックのリソースがコンソールから手作業で変更された疑いがある。テンプレートとのズレを確認し、今後も継続的にポリシー違反を見つけたい。最も適切なのはどれか。
   A. drift検出を1回実行すれば、以後は自動で監視と修復が行われる
   B. Configルールが準拠していれば、テンプレートとの一致も保証される
   C. drift検出でテンプレートとの不一致を確認し、Configルールで継続評価、必要に応じてSSM Automationで修復する
   D. スタックを削除して作り直せば、ズレは解消し再発も防げる
3. RDSのマスターパスワードをCloudFormationで扱う。テンプレートをGitで管理し、パスワードは定期ローテーションしたい。最も適切なのはどれか。
   A. パスワードをNoEchoパラメータとしてデプロイ時に手入力し、Gitには残さない
   B. Secrets Managerに保存し、動的参照で解決する。ローテーション後はスタック更新で再反映する運用を含める
   C. パスワードをテンプレートに平文で書き、リポジトリをプライベートにする
   D. SSM Parameter StoreのStringパラメータに平文で保存し、動的参照で解決する

### 答え・解説

1. **B**。配布はStackSets（サービスマネージド＋自動デプロイで新規アカウントにも漏れない）、予防はSCP、という役割分担がそのまま答えになる。Aは配り漏らしとばらつきで運用が破綻する。CはSCPがリソースを作れない時点で誤り。Dは不可能ではないが、新規アカウントの自動適用と「管理者でも無効化できない」予防を自前で作ることになり、要件に対して過剰に重い。
2. **C**。drift検出は「テンプレートとの不一致」を実行時点で確認する道具、Configは「ポリシー違反」を継続評価する道具で、見る対象が違う。Aはdrift検出が常時監視・自動修復だという誤解。BはConfigの評価対象の取り違え。Dは停止とデータ喪失の危険があり、再発防止にもならない。
3. **B**。シークレットはSecrets Managerに置き、テンプレートには参照だけを書くのが基本形。動的参照はデプロイ時に解決されるため、ローテーションの再反映にはスタック更新が要る点まで含めて正解。Aは手入力の運用が残り、ローテーションと連動しない。Cは論外。DはString型が平文保存であり、SecureStringかSecrets Managerを使うべき場面である。

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①配る・縛る・見つけるの分担を自分の言葉で1行。②CDKとCloudFormationの関係を1行。③drift検出とConfigの違いを1行。
- 弱点メモ：サービスマネージド／セルフマネージドの使い分け、change setの限界、動的参照とローテーションの関係のうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日「配る仕組み」を決めた。明日はその変更を「どう安全に本番へ届けるか」（パイプラインと段階的デプロイ）に入る。

## 関連

- `week6-kickoff.md` — 第6週キックオフ（チェックポイント1が今日の通しシナリオ）
- `week6-day2-cicd-safe-deployment.md` — 明日：CI/CDと安全なデプロイ
- `week2-day1-organizations-scp.md` / `week2-day2-scp-examples.md` — OrganizationsとSCP（縛る層の復習）
- `week4-day4-detection-audit.md` — Config／CloudTrail（見つける層の復習）
- `week4-day5-compliance-governance.md` — Control Towerと統治の総仕上げ
- `week5-day1-multi-account-network.md` — マルチアカウント設計の統合

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Day 1 (Mon 12/14) Study Sheet: IaC Decisions — Separate Distributing, Constraining, and Detecting

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 5 (Operational Excellence and Automation), Task 5.1. In Week 2 you built Organizations/SCPs as the "container and constraints," and in Week 4 Config/CloudTrail as "detection and recording." Today is about **how to distribute what goes inside that container, how to change it, and how to notice when it drifts**. This is not a session for memorizing new services; it is about being able to state, as one decision, the division of roles among the distributing mechanism (StackSets), the constraining mechanism (SCPs), and the detecting mechanisms (Config / drift detection). Weekend checkpoint 1 (distributing a baseline to 50 accounts) is exactly today's worked scenario. Tomorrow (Tue 12/15) is CI/CD and safe deployment.

## 0. Review: connecting Week 2 and Week 4 (10 min)

- Week 2 in one line: an SCP "grants nothing; it caps the maximum." Attach it to an OU and it applies to every account under it, from the moment a new account joins the OU. But an SCP **creates no resources**. It can say "do not create an unencrypted S3 bucket," but it cannot say "place an encryption-configured bucket in every account."
- Week 4 in one line: Config watches "state." Managed rules detect violations, and SSM Automation can auto-remediate them. But Config is **not a distribution mechanism**. Putting the desired state in place in the first place is IaC's job; Config's job is to watch that what was put in place has not drifted.
- Today's core: "**distributing, constraining, and detecting are different things, and governance exists only when all three are present**." StackSets distribute, SCPs prevent deviation, and Config plus drift detection find deviation. Exam questions line these three up side by side as options. "Roll the same settings out to all accounts" is a distributing question. "Make it so even an administrator cannot delete it" is a constraining question. "Notice if someone changes it by hand" is a detecting question. First decide which question is being asked.

## 1. Core decision framework (25 min)

### 1.1 Choosing an IaC tool: CloudFormation vs. CDK vs. Terraform

One premise first. **CDK is not a replacement for CloudFormation; it is a front end that generates (synthesizes) CloudFormation templates.** The deployment target is a CloudFormation stack, and rollback and drift detection work exactly as CloudFormation provides them. Even when written in CDK, the substance is a stack. If you can say that sentence, half the options fall away.

| Aspect | CloudFormation | CDK | Terraform |
|---|---|---|---|
| How you write it | Declarative templates in YAML/JSON | General-purpose languages such as TypeScript/Python (constructs) | Declarative configuration in HCL |
| State management | Managed by AWS as a stack (no state file of your own) | CloudFormation stack (same as left) | State file managed by you (S3 backend + locking is the standard) |
| Abstraction | Nested stacks / modules (reuse units) | L1 (raw CFN) / L2 (with defaults) / L3 (patterns) constructs | Modules (reuse units) |
| Strengths | Native AWS integration (StackSets, change sets, drift detection), no extra tooling | Loops, conditionals, type checking, same language and tests as app code | Crosses multi-cloud/on-premises, broad provider coverage, existing assets |
| Weaknesses | Verbose YAML, logic is hard to write | Synthesized output needs checking, bootstrapping required | Protecting, locking, and avoiding conflicts in state is on you; new AWS features depend on the provider |
| Wins when | Standardizing on AWS only, distributing via StackSets, showing the template itself for audit | Developers write infrastructure together with the app, many conditionals | Multi-cloud, or an organization with existing Terraform assets and skills |

- Order of decision: (1) Is there multi-cloud or existing Terraform assets? If so, Terraform is a strong candidate. (2) AWS only — and who writes it, developers or operators? Developers writing alongside the app points to CDK; distributing declarative templates as the standard points to CloudFormation. (3) Is organization-wide distribution required? StackSets are CloudFormation (CDK rides along once synthesized). Distributing to 50 accounts with Terraform means building the per-account pipeline loop yourself.
- Exam point on state: Terraform state contains actual resource values (sometimes including secrets), so encrypting, versioning, locking, and restricting access to the S3 backend are part of the design. "Commit state to Git" is a wrong answer. CloudFormation/CDK do not have this problem at all; in exchange, resources created outside the stack are outside management.
- Nested stacks and modules are tools for "reuse and decomposition." Turn shared parts (VPC, logging foundation) into child stacks/modules and pass differences as parameters from the parent. But over-decomposing makes cross-stack dependencies (Export/ImportValue, or passing values via SSM parameters) an operational burden. The unit of decomposition is "things with the same lifecycle."

### 1.2 StackSets: decisions for multi-account rollout

A StackSet deploys stack instances to multiple accounts and Regions from one template. You operate it from the management account (or a delegated administrator account), and targets can be specified per account or per OU.

| Aspect | Service-managed permissions | Self-managed permissions |
|---|---|---|
| Prerequisite | AWS Organizations integration (trusted access enabled) | You create the administration/execution roles in each account yourself |
| Targeting | OU-based targeting is natural. **Automatic deployment** to new accounts is available | List account IDs. No automatic deployment |
| The management account itself | Stack instances cannot be deployed to it (excluded) | Can be a target if you prepare the roles |
| Fits when | Distributing an organizational baseline (today's main case) | Accounts outside Organizations, special permission designs |

- **Automatic deployment** is the deciding factor for service-managed. When a new account is added to the OU, the StackSet automatically deploys a stack instance to it. Read the requirement as not just "distribute to 50 accounts" but "do not miss the 51st when it arrives." Deploying individually by hand always loses to missed accounts and inconsistent procedures.
- **Operation preferences** add safety valves to the rollout: maximum concurrent accounts/percentage, failure tolerance count/percentage, and Region concurrency and ordering. This is where you express blast radius limits such as "stop everything if one Region fails" or "touch at most 10% at a time." It is the same thinking as the automation controls on Friday (Day 5).
- Updates travel the same path. Update the template and it is applied to all stack instances in sequence, and only the failed accounts need to be retried. The value of StackSets is that "distribute," "update," and "retry" ride on one mechanism.
- Relationship to Control Tower: as in Week 4, Control Tower is the foundation for the whole landing zone and uses StackSets and more internally. "Everything from account vending to governance" points to Control Tower; "just distribute a baseline into an existing organization" points to StackSets.

### 1.3 Drift detection and remediation: the layer that notices deviation

Drift is the state where resources managed by a stack have been changed outside the template (for example, by hand in the console), so reality and the template no longer match.

- **CloudFormation drift detection**: run per stack; it returns IN_SYNC / DRIFTED / DELETED and similar per resource. Learn its limits precisely: (1) it covers only supported resource types and properties (not every property is visible), (2) it is a snapshot at execution time, not continuous monitoring, (3) it detects but does not fix automatically. If you want it run periodically, add a design that schedules it, e.g. EventBridge schedule + Lambda.
- **Config rules**: evaluate state continuously. They are good at finding **policy violations** such as "a bucket with encryption disabled" or "a publicly exposed security group," and can connect through to auto-remediation with SSM Automation. But they do not check drift itself — "does reality match the template?" The target being watched is different.
- Remediation choices: (1) treat the template as truth and revert reality with a stack update (if the template has not changed, you may need a trick such as changing a parameter to trigger the update that reverts reality), (2) if the manual change was correct, fold it into the template and update, (3) auto-remediate with Config + SSM Automation. Which is right depends on "was the change intentional?" Attaching auto-remediation unconditionally will roll back even intentional emergency changes.
- Combining with prevention: not letting manual changes happen in the first place is the job of SCPs and IAM permissions boundaries. If you can get to "in production accounts, only the IaC execution role has change permissions," drift turns from a detection problem into a prevention problem.

### 1.4 Change preview, policy as code, and secrets

- **Change sets**: preview "what will be added, changed, deleted, or replaced" before a stack update. **Replacement** in particular means recreating a resource — an entry point to downtime and data loss — so checking whether a change set contains replacements is the heart of operations. But a change set does not guarantee success (insufficient permissions or exceeded limits fail at execution time). "Previewed" is not "proven safe."
- **Rollback behavior**: when stack creation/update fails, CloudFormation automatically rolls back toward the previous state. Put DeletionPolicy (Retain/Snapshot) and UpdateReplacePolicy on resources that hold data so replacement or deletion does not erase data. Do not over-trust "rollback restores everything": data in a replaced resource depends on those policies.
- Read **policy as code** in three layers: (1) pre-creation checks (validate templates in CI with cfn-guard/cfn-lint; stop creation beforehand with CloudFormation Hooks or Config proactive mode), (2) prevention (SCPs / IAM permissions boundaries constrain "what cannot be done"), (3) detection (Config rules find violations after creation). Day 3's DevSecOps looks at this again from the pipeline side.
- **Secrets in IaC**: writing them in plaintext in a template is out of the question. Use CloudFormation dynamic references to resolve them at deploy time from Secrets Manager (`{{resolve:secretsmanager:...}}`) or SSM Parameter Store (`{{resolve:ssm-secure:...}}`). Remember the limit of NoEcho parameters: they only mask console/CLI display; they do not make the value transfer itself safe. One more trap: a dynamic reference is resolved at deploy time and baked into the resource, so even if Secrets Manager rotates the secret, the value on the resource side can stay old until the stack is updated. Include the link between rotation and IaC updates in the design.

### 1.5 Worked scenario: checkpoint 1, "a baseline for 50 accounts"

Requirement: distribute the same baseline (encryption, logging, tags) to 50 accounts, notice drift, and be able to fix it.

1. **Distribute**: use StackSets with Organizations integration (service-managed permissions) to deploy the baseline template (enabling CloudTrail/Config, encryption defaults, tagging resources, etc.) to the target OUs. Enable automatic deployment so new accounts are covered without misses. Use operation preferences to limit concurrency and failure tolerance, capping the rollout's blast radius. Compensate for the management account being excluded by applying equivalent settings there separately.
2. **Constrain**: use SCPs to prevent "disabling logging," "creating unencrypted resources," and "using non-approved Regions." StackSets are the mechanism that places things; SCPs are the mechanism that keeps them from being broken. Either alone is insufficient: SCPs alone place nothing, and StackSets alone cannot stop something being deleted after placement.
3. **Detect**: evaluate continuously with Config rules (distributed as organization rules) and aggregate violations in Security Hub or similar. In addition, run drift detection periodically to check deviation from the template itself. Divide the roles: Config for policy violations, drift detection for mismatch with the template.
4. **Fix**: split by violation type. Simple, safe ones (missing tags, enabling encryption) get auto-remediation via Config + SSM Automation. Ones needing intent confirmation get an alert plus manual remediation (revert via stack update, or fold into the template). Attach an audit trail (CloudTrail) and runaway controls to auto-remediation (deep dive on Day 5).
5. **Change**: changing the baseline itself goes template update → check for replacements in a change set → staged rollout via StackSets (validate on a small OU/account set first, then the whole). Updating all 50 accounts at once multiplies failure by 50 as well.

| Role | Mechanism | Question it answers | What it cannot do |
|---|---|---|---|
| Distribute | StackSets (+ automatic deployment) | Was the same thing placed in every account? | Cannot stop changes after placement |
| Constrain | SCPs / IAM permissions boundaries | Can deviation happen at all? | Cannot create resources |
| Detect | Config rules / drift detection | Is anything deviating or in violation? | Config does not check template match; drift detection is not continuous monitoring |
| Fix | Stack update / SSM Automation | How do we return to the desired state? | Risks reverting intentional changes too |


## 2. Exam traps (10 min)

- "Migrating to CDK frees us from CloudFormation's constraints" → Wrong. CDK synthesizes and deploys to CloudFormation. Stack rollback, drift, and limits all remain.
- "Use an SCP to enable CloudTrail in all accounts" → SCPs cannot create resources. Enabling (distribution) is StackSets / Control Tower / an organization trail; prohibiting disabling (prevention) is the SCP.
- "Enable drift detection and you get continuous monitoring" → Drift detection is a snapshot at execution time, and supported resources/properties are limited. Continuous evaluation is Config; periodic drift detection needs a scheduled-execution design.
- "If Config rules are compliant, the template matches reality" → Config evaluates policy (conditions for the desired state), not match with the template. Some situations need both.
- "We checked the change set, so the update cannot fail" → A change set previews the diff; it does not guarantee against runtime failures from permissions, limits, or dependencies.
- "We set NoEcho, so the secret is safe" → NoEcho is only display masking. Put the value itself in Secrets Manager / SSM Parameter Store and resolve it with a dynamic reference. Do not forget re-applying after rotation (stack update).
- "With StackSets we can distribute to the management account the same way" → With service-managed permissions the management account is excluded. Options will probe exactly this.
- "Managing Terraform state in Git is good because history is preserved" → State contains actual values. An encrypted remote backend + locking + access restriction is the premise.

## 3. Mini-questions (15 min, answers below)

1. In an organization of 50 accounts, every time a new account is added you want a baseline of encryption, logging, and tags applied automatically, and you want logging to be impossible to disable even for administrators. Which combination is most appropriate?
   A. Deploy a CloudFormation stack individually to each account and enforce new-account handling through a runbook
   B. Deploy the baseline to OUs with a service-managed StackSet with automatic deployment enabled, and prohibit disabling logging with an SCP
   C. Create the baseline resources with an SCP and detect new accounts with Config rules
   D. Split Terraform state per account and apply to all accounts from a pipeline
2. A production stack's resources are suspected to have been changed by hand in the console. You want to check deviation from the template and keep finding policy violations continuously from now on. Which is most appropriate?
   A. Run drift detection once and monitoring and remediation happen automatically thereafter
   B. If Config rules are compliant, match with the template is also guaranteed
   C. Check mismatch with the template using drift detection, evaluate continuously with Config rules, and remediate with SSM Automation as needed
   D. Delete and recreate the stack; that resolves the deviation and prevents recurrence
3. You handle an RDS master password in CloudFormation. Templates are managed in Git, and the password must rotate periodically. Which is most appropriate?
   A. Enter the password by hand at deploy time as a NoEcho parameter and keep it out of Git
   B. Store it in Secrets Manager and resolve it with a dynamic reference, including an operation to re-apply via stack update after rotation
   C. Write the password in plaintext in the template and make the repository private
   D. Store it in plaintext in an SSM Parameter Store String parameter and resolve it with a dynamic reference

### Answers and explanations

1. **B**. Distribution is StackSets (service-managed + automatic deployment so new accounts are not missed) and prevention is the SCP; that division of roles is the answer itself. A breaks down operationally through missed accounts and inconsistency. C is wrong the moment it claims SCPs create resources. D is not impossible, but automatic application to new accounts and the "even administrators cannot disable it" prevention would have to be built by hand — far heavier than the requirement.
2. **C**. Drift detection is the tool that checks "mismatch with the template" at execution time; Config is the tool that continuously evaluates "policy violations." They watch different targets. A misunderstands drift detection as continuous monitoring with auto-remediation. B confuses what Config evaluates. D risks downtime and data loss and does not prevent recurrence.
3. **B**. The basic shape is: keep the secret in Secrets Manager and write only a reference in the template. Because a dynamic reference resolves at deploy time, re-applying after rotation requires a stack update — that is included in the correct answer. A leaves manual entry in the operation and does not tie into rotation. C is out of the question. D stores plaintext in a String parameter; this is a case for SecureString or Secrets Manager.

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the distributing/constraining/detecting division in your own words, one line. (2) The relationship between CDK and CloudFormation, one line. (3) The difference between drift detection and Config, one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — service-managed vs. self-managed, the limits of change sets, and the relationship between dynamic references and rotation.
- Connection to tomorrow: today you chose the "distributing mechanism." Tomorrow moves to "how to deliver that change safely to production" (pipelines and progressive deployment).

## Related

- `week6-kickoff.md` — Week 6 kickoff (checkpoint 1 is today's worked scenario)
- `week6-day2-cicd-safe-deployment.md` — Tomorrow: CI/CD and safe deployment
- `week2-day1-organizations-scp.md` / `week2-day2-scp-examples.md` — Organizations and SCPs (review of the constraining layer)
- `week4-day4-detection-audit.md` — Config / CloudTrail (review of the detecting layer)
- `week4-day5-compliance-governance.md` — Control Tower and the governance wrap-up
- `week5-day1-multi-account-network.md` — Integrated multi-account design

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
