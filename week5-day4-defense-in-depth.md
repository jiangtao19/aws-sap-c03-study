<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第5週 Day 4（木 12/10）学習シート：防御の深さ（Defense in Depth）を1つのシナリオで通す

所要：60分（復習10分＋シナリオ25分＋落ちる場所10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野②（セキュリティ・コンプライアンス・ガバナンス）の統合。第4週で学んだ WAF／Shield、VPC、IAM、KMS、検出・記録を「1つのアーキテクチャ」として組み立てる回で、新しいサービスを覚える回ではない。週末（12/12〜13）の分野①②総仕上げでは、今日のシナリオがそのままチェックポイント1問目（開発アカウントの Lambda から本番アカウントの KMS 暗号化 S3 を読む）と2問目（公開Webアプリへの DDoS と SQLインジェクション対策）の答えになる。明日（金 12/11）は分野①②の総仕上げ。

## 0. 復習：第4週と Day 1〜3 とのつなぎ（10分）

- 第4週の要点：Day 1 は「許可は積集合（IAM ポリシー ∩ SCP ∩ 権限境界）」、Day 2 は「鍵の許可はキーポリシーが握る」、Day 3 は「防御は1層ではなく重ねる（L7 は WAF、L3/L4 は Shield）」、Day 4 は「予防だけでは足りない（Trail は行動、Config は状態、GuardDuty は脅威）」、Day 5 は「Tower は土台、Audit Manager は証拠、Artifact は証明書、Organizations は器」。
- Day 1（月）の要点：分離するのは「責任と blast radius」、共有するのは「重い基盤」。防御も同じで、分けるのは「どこで止めるか」、共有するのは「検出と記録の集約先」である。
- Day 2（火）の要点：「まずアクセスパターンを聞く」。Day 3（水）の要点：「まず実行の形を聞く」。今日も同じで、防御は「**まず入口から順に、どこで止めるかを聞く**」。入口（CloudFront／WAF／Shield）→ ネットワーク（ALB／SG／NACL）→ 身元（IAM）→ データ（KMS）→ 検出・記録（GuardDuty／Config／CloudTrail）の順に、攻撃がどこまで進んだら何が止めるかを追う。
- 今日の覚え方の芯は「**1層が抜けても、次の層が止める**」。そして「止める層と、見つける層と、証拠を残す層は別物」。WAF が止めても、誰が来たかは CloudTrail が残す。GuardDuty が見つけても、直すのは IAM や Config の修復である。

## 1. シナリオ：公開Webアプリを、入口からデータまで守る（25分）

シナリオはこうする。公開Webアプリ（CloudFront＋ALB＋ECS on Fargate）と、その裏側の API（Lambda）と、KMS で暗号化した S3 の機密データがある。本番アカウントに置き、開発アカウントの Lambda からも読ませる必要がある。攻撃者は、入口からデータまで順に進んでくる。

### 第1層：入口 — CloudFront＋WAF＋Shield（L7 と L3/L4 を分ける）

- **CloudFront** が入口になる。オリジン（ALB／S3）を直接インターネットに晒さず、エッジで受ける。オリジンへのアクセスは CloudFront 経由だけに絞る（オリジンアクセス制御／ALB の SG で送信元を制限する）。
- **WAF** が L7（HTTP リクエストの中身）を見る。マネージドルールグループ（`AWSManagedRulesSQLiRuleSet` で SQLインジェクション、`AWSManagedRulesCommonRuleSet` で既知の悪性パターン）と、レートベースルール（5分間のウィンドウで数え、しきい値（最小100）を超えた送信元 IP を一時ブロック）で、SQLインジェクション・XSS・ブルートフォースを止める。導入時はまず Count で誤検知を確認してから Block にする。スコープは CloudFront 用はグローバル（us-east-1 で作成）、ALB 用はリージョナルで、同じ Web ACL を両方には使えない。
- **Shield Standard**（無料・自動）が L3/L4 の DDoS（SYN フラッド、UDP リフレクションなど）を緩和する。**Shield Advanced**（月 3,000 USD／組織、1年契約）は、高度な検出、Shield Response Team（SRT）への連絡（Business／Enterprise サポートが別途要る）、コスト保護（DDoS による増加分のクレジット、申請が必要）を追加する。ただし加入だけでは守られない。保護対象リソースは1つずつ登録しなければならず、コスト保護も確認された DDoS 攻撃・登録済みリソースに限られる。
- **試験の見分け方**：「SQLインジェクション／XSS」→ WAF。「DDoS で止まらないように」→ Shield。「1つのサービスで両方」→ できない。L7 は WAF、L3/L4 は Shield、と分ける。

### 第2層：ネットワーク — ALB、SG／NACL、プライベートサブネット

- **ALB** はパブリックサブネット、ECS タスクと Lambda は**プライベートサブネット**に置く。EC2／タスクにパブリック IP を付けない。外から直接届くのは ALB だけにする。
- **セキュリティグループは ENI 単位・ステートフル・許可のみ**。ALB の SG は 443 だけを全世界から許可し、ECS タスクの SG は「ALB の SG からだけ」を許可する。IP ではなく SG を送信元に書くのが要点である。**NACL はサブネット単位・ステートレス・許可／拒否・番号順に評価**。SG が「誰と話せるか」、NACL が「サブネットの出入り口の最終チェック」である。置き換えではなく重ねる。
- プライベートサブネットから S3 や KMS、Systems Manager へ行くときは、**VPCエンドポイント**でインターネットに出さない。S3／DynamoDB は**ゲートウェイ型**（無料、ルートテーブルにプレフィックスリスト宛てのルートを追加、エンドポイントポリシーで絞る）。それ以外は**インターフェース型**（ENI が作られ、SG が適用される）。バケットポリシーに `aws:sourceVpce` の条件を書けば、「この VPC エンドポイント経由でなければ拒否」とできる。

### 第3層：身元 — IAM は最小権限で、別アカウントは「許可の積集合」で読む

- ECS タスクロールと Lambda 実行ロールは、**使う API だけ**を許可する。`s3:*` ではなく `s3:GetObject` を、対象バケットだけに絞る。タスク実行ロール（イメージ取得・ログ出力）とタスクロール（アプリの権限）は分ける。
- 開発アカウントの Lambda から本番アカウントの KMS 暗号化 S3 を読ませるには、**4か所すべて**が必要である（週末チェックポイント1問目）。① **キーポリシー**：本番の CMK が、開発アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する（キーポリシーが握る）。② **IAM ポリシー**：開発アカウントのロールに `s3:GetObject` と `kms:Decrypt` を許可する。③ **バケットポリシー**：本番のバケットが、そのロールからの読み取りを許可する。④ **SCP**：両アカウントの SCP が `s3:GetObject` や `kms:Decrypt` を拒否していないこと。1か所だけでは足りない。許可は積集合だからである。
- **試験の見分け方**：「別アカウントから読めない」→ 4か所のうちどこが欠けているかを順に当てる。キーポリシーを忘れるのが定番の落とし穴である。KMS の暗号化はエンベロープ暗号化で、データキーでデータを暗号化し、CMK でデータキーを暗号化する。Lambda が読むときは、KMS にデータキーの復号を頼み、復号したデータキーで S3 オブジェクトを復号する。

### 第4層：データ — KMS 暗号化と、鍵の分離

- S3 は **SSE-KMS** で暗号化する（CMK を指定する）。SSE-S3（AWS 管理の鍵）でも暗号化はされるが、鍵の管理・監査・別アカウントへの許可を自分で握りたいなら SSE-KMS を選ぶ。DynamoDB も KMS の CMK で暗号化できる。
- 鍵は用途とアカウントで分ける。本番のデータを開発の鍵で暗号化しない。鍵のローテーションは自動ローテーション（年1回）で回し、古い鍵は削除せず無効化する（削除すると、その鍵で暗号化したデータが読めなくなる）。
- バケットポリシーで「暗号化されていない Put を拒否」（`s3:x-amz-server-side-encryption` の条件）や「TLS 以外を拒否」（`aws:SecureTransport` の条件）を書けば、暗号化なしの書き込みを予防の層で止められる。SCP でも同じ縛りができる。予防は「起きさせない」層である。

### 第5層：検出・記録 — 防げなかったものを、見つけて証拠に残す

- **GuardDuty** が不審な行動を検出する（盗まれた認証情報の異常な場所からの使用、S3 からの大量ダウンロード、暗号通貨マイニングなど）。基盤データソースは CloudTrail 管理イベント、VPC フローログ、DNS クエリログで、GuardDuty は自分で直接読む。ファインディングは EventBridge に送り、Lambda や SNS と連携できる。
- **Config** が設定の状態を評価する。マネージドルール（`s3-bucket-server-side-encryption-enabled`、`rds-storage-encrypted` など）で、暗号化なしのリソースを検出する。**検出モード**は作られた後に違反を出し、**プロアクティブモード**は作る前に評価して違反するリソースの作成を止める。違反は SSM Automation で自動修復もできる。
- **CloudTrail** が「誰が・いつ・何をしたか」を記録する。管理イベントは既定で記録されるが、S3 オブジェクトの読み取りなどの**データイベントは既定で記録されない**ため、明示的に有効化する。**組織トレイル**で全アカウントのイベントを1つの S3 バケットに集め、書き込みは CloudTrail だけ、読み取りは監査用ロールだけに絞る。ログファイルの整合性検証も有効化する。
- **Security Hub** は GuardDuty・Config・Inspector などの結果を1か所に集める。検出はしない。「集める」だけである。マルチアカウントでは委任管理者アカウントで集約する。**Firewall Manager** は、WAF ルールや Shield Advanced の適用、セキュリティグループ監査ポリシーを全アカウントに一括で配る。SCP が「できないこと」を縛るのに対し、FMS は「つけるべき防御」を配る。

| 層 | 仕組み | 止めるもの・見るもの | できないこと |
|---|---|---|---|
| 入口（L7） | WAF（Web ACL） | SQLi、XSS、悪性 Bot、レート超過 | L3/L4 の DDoS は防げない |
| 入口（L3/L4） | Shield Standard／Advanced | SYN フラッド、UDP リフレクション等 | L7 の攻撃は防げない。加入だけでは守られない |
| ネットワーク | ALB、SG／NACL、プライベートサブネット | 許可した IP・ポート以外、直接の到達 | リクエストの中身は見ない |
| 身元 | IAM（最小権限）、SCP | 許可していない API・リソース | 鍵の許可（キーポリシー）は別に要る |
| データ | KMS（SSE-KMS）、バケットポリシー | 暗号化なしの読み取り・書き込み | 盗まれた認証情報の使用は止められない |
| 検出・記録 | GuardDuty、Config、CloudTrail、Security Hub | 不審な行動、設定違反、操作履歴 | 起きる前に止めるのは予防の層の仕事 |

## 2. どこで落ちるか：1層だけでは足りない理由（10分）

防御の深さは、「1層が抜けても次がある」ことだけではない。「**どの層が、どんな失敗で抜けるか**」を知っておくことである。

- **WAF を入れても、ALB を直接叩かれたら抜ける**。ALB の SG が全世界からの 443 を許可したままだと、攻撃者は CloudFront を迂回して ALB に直接届く。だから ALB の SG は CloudFront 経由だけに絞る。入口の層は、迂回されない設計とセットである。
- **SG を締めても、認証情報が盗まれたら抜ける**。SG はネットワークの層で、盗まれたアクセスキーでの API 呼び出しは止められない。止めるのは IAM（キーの無効化、MFA、短い有効期限のロール）と、GuardDuty の検出である。層が違う失敗は、違う層でしか止められない。
- **KMS で暗号化しても、キーポリシーが広すぎたら読まれる**。暗号化は「鍵を持たない者には読めない」ことであって、「誰でも読める鍵」では意味がない。キーポリシーで許可するプリンシパルを、必要なロールだけに絞る。暗号化と鍵の許可は別物である。
- **GuardDuty が見つけても、対応しなければ意味がない**。GuardDuty は「見つける」だけで、「直す」のは IAM（キーの無効化）や EC2（インスタンスの隔離）、Config の修復である。検出と対応は別々の層である。ファインディングを EventBridge で Lambda／SNS につないでおくのが定番である。
- **予防・検出・記録の整理**：予防（SCP、FMS、WAF、SG、バケットポリシーの拒否条件、Config プロアクティブモード）は「起きさせない」。検出（Config 検出モード、GuardDuty、Inspector、Macie）は「起きたことに気づく」。記録（CloudTrail、Config のタイムライン）は「あとから調べられる証拠を残す」。試験では「防ぎたい」か「見つけたい」か「調べたい」かで、選ぶサービスが決まる。コストの観点では、Shield Advanced（月 3,000 USD／組織）のような有料の層は「大規模 DDoS のリスクに見合うか」で判断し、Shield Standard と WAF だけで足りる場面では無理に入れない。

## 3. ミニ問題（15分、答えは下）

**Q1**：公開Webアプリ（CloudFront＋ALB＋ECS on Fargate、裏側に Lambda と KMS 暗号化 S3）への DDoS と SQLインジェクションを防ぎたい。入口からデータまで、どの層で何を止めるか説明せよ。あわせて、WAF を入れたのに ALB が直接叩かれる場合の対策も述べよ。

**Q2**：開発アカウントの Lambda から、本番アカウントの KMS で暗号化した S3 オブジェクトを読ませたい。キーポリシー・IAM ポリシー・バケットポリシー・SCP のどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。（第5週キックオフのチェックポイント1問目と同じ問題）

**Q3**：GuardDuty で「盗まれた認証情報が普段と違う場所から使われた」という High のファインディングが出て、同時に Config で「暗号化されていない S3 バケットがある」という違反も出た。まず何をし、次に何を調べ、何を直すか。予防・検出・記録の役割分担も含めて説明せよ。

### 答え・解説

- **A1**：層ごとに分ける。① **入口**：CloudFront の前段で **WAF** が L7 の SQLインジェクション・XSS をマネージドルールグループで防ぎ、レートベースルールで1つの IP からの大量リクエストを止める。導入時は Count で誤検知を確認してから Block にする。**Shield Standard**（無料・自動）が L3/L4 の DDoS を緩和し、大規模な攻撃で SRT・コスト保護が要るなら **Shield Advanced** を検討する。② **ネットワーク**：ALB はパブリックサブネット、ECS タスクはプライベートサブネットに置く。ECS タスクの SG は「ALB の SG からだけ」を許可する。③ **身元・データ**：タスクロールと Lambda 実行ロールは最小権限にし、S3 は SSE-KMS で暗号化する。④ **検出・記録**：GuardDuty で不審な行動を検出し、CloudTrail で操作履歴を残す。ALB が直接叩かれる対策は、ALB の SG を CloudFront 経由だけに絞ることである。ALB の SG が全世界からの 443 を許可したままだと、WAF を迂回して ALB に直接届いてしまう。入口の層は、迂回されない設計とセットである。
- **A2**：**4か所すべて**が必要である。① **キーポリシー**：本番の CMK が、開発アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する。キーポリシーが許可しなければ、IAM ポリシーだけでは復号できない。② **IAM ポリシー**：開発アカウントのロールに、対象バケットへの `s3:GetObject` と、CMK への `kms:Decrypt` を許可する。③ **バケットポリシー**：本番のバケットが、そのロールからの読み取りを許可する。④ **SCP**：両アカウントの SCP が `s3:GetObject` や `kms:Decrypt` を拒否していないこと。1か所だけでは足りない理由は、**許可は積集合**だからである。IAM ポリシー・キーポリシー・バケットポリシー・SCP のすべてが許可して、はじめて読める。どれか1つでも拒否・未許可があれば読めない。なお、S3 への到達は VPCエンドポイント（ゲートウェイ型）でインターネットに出さず、バケットポリシーに `aws:sourceVpce` の条件を足すと、経路も絞れる。
- **A3**：順番は「**止める → 調べる → 直す → 防ぐ**」である。① **まず止める（対応）**：盗まれた認証情報のアクセスキーを **IAM で無効化**する（必要なら削除する）。これが最優先で、GuardDuty は見つけるだけで、止めるのは IAM の操作である。② **次に調べる（記録）**：**CloudTrail** で、その認証情報で何が行われたか（どの API を、どのリソースに対して呼んだか）を調べる。GuardDuty は検出器であって記録庫ではないため、詳細な操作履歴は CloudTrail のトレイルで確認する。③ **直す（修復）**：暗号化されていない S3 バケットは、**Config の修復**（SSM Automation で既定の暗号化設定を付ける）か、手動で SSE-KMS を有効化する。④ **防ぐ（予防）**：再発防止として、SCP やバケットポリシーで「暗号化されていない Put を拒否」する条件を入れ、Config のプロアクティブモードで「暗号化なしのリソースを作らせない」ようにする。役割分担は、GuardDuty が検出、CloudTrail が記録、Config が状態の検出と修復、SCP／バケットポリシーが予防である。Security Hub では、GuardDuty と Config の結果を1か所で追える。

## 4. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「入口から順に、どこで止めるか／許可は積集合、1か所では足りない／止める・見つける・証拠を残すは別物」）。
- 週末の総仕上げに向けたメモ：今日の Q1〜Q3 は、キックオフのチェックポイント1問目（別アカウントの Lambda から KMS 暗号化 S3 を読む）と2問目（公開Webアプリへの DDoS と SQLインジェクション対策）の答えそのものである。答えを見ずに言えるか、週末に確認する。特に Q2 の4か所（キーポリシー・IAM ポリシー・バケットポリシー・SCP）は、口頭で順に言えるようにしておく。
- 明日（金 12/11）は分野①②の総仕上げ。統合シナリオ問題と自己採点、弱点メモの作成である。今日のシナリオ（入口→データ）が、明日の統合問題の土台になる。

## 関連

- 週次プラン：`week5-kickoff.md`（木 12/10 は防御の深さ、金 12/11 は分野①②の総仕上げ、週末はチェックポイントの口頭再現と診断10問の解き直し）
- Day 1 シート：`week5-day1-multi-account-network.md`（マルチアカウント＋ネットワークの統合設計、分離と共有の判断軸）
- Day 2 シート：`week5-day2-data-architecture-decisions.md`（データアーキテクチャの意思決定、「まずアクセスパターンを聞く」）
- Day 3 シート：`week5-day3-compute-architecture-decisions.md`（コンピュートアーキテクチャの意思決定、「まず実行の形を聞く」）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、「許可は積集合」、フェデレーション、ABAC）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、グラント、エンベロープ暗号化、ポスト量子暗号）
- Day 3 シート：`week4-day3-network-security.md`（WAF／Shield／Firewall Manager／VPCエンドポイント。チェックポイント2問目の答え）
- Day 4 シート：`week4-day4-detection-audit.md`（CloudTrail／Config／GuardDuty／Security Hub／Inspector／Macie。予防・検出・記録の整理）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 5 Day 4 (Thu 12/10) Study Sheet: Running Defense in Depth Through One Scenario

Time: 60 minutes (review 10 min + scenario 25 min + failure points 10 min + questions 15 min). This integrates Domain 1 (architecture design and implementation) and Domain 2 (security, compliance, and governance). It assembles what Week 4 covered — WAF/Shield, VPC, IAM, KMS, detection and logging — into "one architecture"; it is not a session for memorizing new services. In the weekend (12/12–13) Domains 1–2 wrap-up, today's scenario becomes the answer to checkpoint question 1 (reading KMS-encrypted S3 in the production account from Lambda in the development account) and question 2 (countermeasures against DDoS and SQL injection on a public web app). Tomorrow (Fri 12/11) is the Domains 1–2 wrap-up.

## 0. Review: connecting Week 4 and Days 1–3 (10 min)

- Week 4 in one line each: Day 1, "permissions are an intersection (IAM policy ∩ SCP ∩ permission boundary)"; Day 2, "the key policy controls permission to the key"; Day 3, "defense is layered, not a single layer (L7 is WAF, L3/L4 is Shield)"; Day 4, "prevention alone is not enough (Trail is actions, Config is state, GuardDuty is threats)"; Day 5, "Tower is the foundation, Audit Manager is evidence, Artifact is the certificate, Organizations is the container."
- Day 1 (Mon) in one line: what you separate is "responsibility and blast radius"; what you share is "heavy infrastructure." Defense is the same: what you separate is "where you stop it," and what you share is "where detection and logging are aggregated."
- Day 2 (Tue) in one line: "ask about the access pattern first." Day 3 (Wed) in one line: "ask about the execution shape first." Today is the same: for defense, "**ask where you stop it, in order from the entry point**." Follow the order entry point (CloudFront/WAF/Shield) → network (ALB/SG/NACL) → identity (IAM) → data (KMS) → detection and logging (GuardDuty/Config/CloudTrail), and track what stops the attack at each step of its progress.
- Today's core phrase is "**even if one layer is bypassed, the next layer stops it**." And "the layer that stops, the layer that finds, and the layer that leaves evidence are different things." Even if WAF stops an attack, CloudTrail is what records who came. Even if GuardDuty finds something, IAM or Config remediation is what fixes it.

## 1. Scenario: protecting a public web app from the entry point to the data (25 min)

Here is the scenario. There is a public web app (CloudFront + ALB + ECS on Fargate), an API behind it (Lambda), and sensitive data in S3 encrypted with KMS. It lives in the production account, and Lambda in the development account also needs to read it. The attacker advances in order, from the entry point to the data.

### Layer 1: Entry point — CloudFront + WAF + Shield (separate L7 from L3/L4)

- **CloudFront** is the entry point. You do not expose the origin (ALB/S3) directly to the internet; you receive traffic at the edge. Restrict access to the origin to CloudFront only (origin access control / restricting the source in the ALB security group).
- **WAF** inspects L7 (the contents of HTTP requests). Managed rule groups (`AWSManagedRulesSQLiRuleSet` for SQL injection, `AWSManagedRulesCommonRuleSet` for known malicious patterns) and rate-based rules (counting over a 5-minute window and temporarily blocking source IPs that exceed a threshold, minimum 100) stop SQL injection, XSS, and brute force. When introducing it, first use Count to check for false positives, then switch to Block. The scope for CloudFront is global (created in us-east-1) and for an ALB it is regional; you cannot use the same Web ACL for both.
- **Shield Standard** (free, automatic) mitigates L3/L4 DDoS (SYN floods, UDP reflection, etc.). **Shield Advanced** (3,000 USD/month per organization, 1-year term) adds advanced detection, access to the Shield Response Team (SRT; Business/Enterprise Support is separately required), and cost protection (credits for DDoS-driven cost increases; you must apply). But subscribing alone does not protect you. Protected resources must be registered one by one, and cost protection is limited to confirmed DDoS attacks on registered resources.
- **How to tell them apart on the exam**: "SQL injection / XSS" → WAF. "Don't let DDoS take it down" → Shield. "One service for both" → not possible. Separate them: L7 is WAF, L3/L4 is Shield.

### Layer 2: Network — ALB, SG/NACL, private subnets

- Put the **ALB** in a public subnet and ECS tasks and Lambda in **private subnets**. Do not attach public IPs to EC2 instances or tasks. The ALB is the only thing directly reachable from outside.
- **Security groups are per-ENI, stateful, and allow-only**. The ALB security group allows only 443 from the whole world, and the ECS task security group allows only "from the ALB security group." The key point is to write a security group, not an IP, as the source. **NACLs are per-subnet, stateless, allow/deny, and evaluated in number order**. A security group answers "who can it talk to"; a NACL is "the final check at the subnet entrance." They are layered, not substitutes.
- When going from a private subnet to S3, KMS, or Systems Manager, use **VPC endpoints** so traffic does not go out to the internet. S3/DynamoDB use **gateway endpoints** (free; a route to a prefix list is added to the route table; restrict with an endpoint policy). Everything else uses **interface endpoints** (an ENI is created and a security group applies). Writing an `aws:sourceVpce` condition in the bucket policy lets you say "deny unless it comes through this VPC endpoint."

### Layer 3: Identity — IAM least privilege; cross-account reads are an "intersection of permissions"

- ECS task roles and Lambda execution roles allow **only the APIs they use**. Not `s3:*` but `s3:GetObject`, scoped to the target bucket only. Separate the task execution role (pulling images, writing logs) from the task role (the application's permissions).
- For Lambda in the development account to read KMS-encrypted S3 in the production account, **all four places** are required (weekend checkpoint question 1). (1) **Key policy**: the production CMK allows `kms:Decrypt` to the development account's Lambda execution role (the key policy controls this). (2) **IAM policy**: the development account's role is allowed `s3:GetObject` and `kms:Decrypt`. (3) **Bucket policy**: the production bucket allows reads from that role. (4) **SCP**: neither account's SCP denies `s3:GetObject` or `kms:Decrypt`. One place alone is not enough, because permissions are an intersection.
- **How to tell on the exam**: "can't read from another account" → check each of the four places in order to find which one is missing. Forgetting the key policy is the classic trap. KMS encryption is envelope encryption: data is encrypted with a data key, and the data key is encrypted with the CMK. When Lambda reads, it asks KMS to decrypt the data key, then decrypts the S3 object with the decrypted data key.

### Layer 4: Data — KMS encryption and key separation

- Encrypt S3 with **SSE-KMS** (specifying a CMK). SSE-S3 (AWS-managed keys) also encrypts, but choose SSE-KMS when you want to control key management, auditing, and cross-account permission yourself. DynamoDB can also be encrypted with a KMS CMK.
- Separate keys by purpose and by account. Do not encrypt production data with a development key. Rotate keys with automatic rotation (once a year), and disable old keys instead of deleting them (deleting a key makes data encrypted with it unreadable).
- Writing "deny unencrypted Puts" (the `s3:x-amz-server-side-encryption` condition) or "deny non-TLS" (the `aws:SecureTransport` condition) in the bucket policy stops unencrypted writes at the prevention layer. SCPs can impose the same constraint. Prevention is the layer that "doesn't let it happen."

### Layer 5: Detection and logging — find what you couldn't prevent, and leave evidence

- **GuardDuty** detects suspicious behavior (stolen credentials used from an unusual location, mass downloads from S3, cryptocurrency mining, etc.). Its foundational data sources are CloudTrail management events, VPC Flow Logs, and DNS query logs, which GuardDuty reads directly itself. Findings can be sent to EventBridge and integrated with Lambda or SNS.
- **Config** evaluates the state of configurations. Managed rules (`s3-bucket-server-side-encryption-enabled`, `rds-storage-encrypted`, etc.) detect unencrypted resources. **Detective mode** reports violations after resources are created; **proactive mode** evaluates before creation and stops non-compliant resources from being created. Violations can also be auto-remediated with SSM Automation.
- **CloudTrail** records "who did what, when." Management events are logged by default, but **data events** such as S3 object reads **are not logged by default**, so enable them explicitly. An **organization trail** collects events from all accounts into one S3 bucket, with writes restricted to CloudTrail only and reads restricted to an audit role only. Enable log file integrity validation too.
- **Security Hub** collects results from GuardDuty, Config, Inspector, and others in one place. It does not detect; it only "collects." In multi-account setups, aggregate in a delegated administrator account. **Firewall Manager** distributes WAF rules, Shield Advanced enablement, and security group audit policies across all accounts at once. Where an SCP constrains "what you cannot do," FMS distributes "the defenses you should have on."

| Layer | Mechanism | What it stops / watches | What it cannot do |
|---|---|---|---|
| Entry point (L7) | WAF (Web ACL) | SQLi, XSS, malicious bots, rate excess | Cannot prevent L3/L4 DDoS |
| Entry point (L3/L4) | Shield Standard / Advanced | SYN floods, UDP reflection, etc. | Cannot prevent L7 attacks; subscribing alone does not protect you |
| Network | ALB, SG/NACL, private subnets | Anything other than allowed IPs/ports, direct reachability | Does not inspect request contents |
| Identity | IAM (least privilege), SCP | APIs/resources that are not allowed | Key permission (key policy) is separately required |
| Data | KMS (SSE-KMS), bucket policy | Unencrypted reads and writes | Cannot stop use of stolen credentials |
| Detection / logging | GuardDuty, Config, CloudTrail, Security Hub | Suspicious behavior, configuration violations, operation history | Stopping things before they happen is the prevention layer's job |

## 2. Where it fails: why one layer is not enough (10 min)

Defense in depth is not only "if one layer is bypassed, there is a next one." It is also knowing "**which layer fails, and how**."

- **Even with WAF in place, if the ALB is hit directly, it is bypassed**. If the ALB security group still allows 443 from the whole world, an attacker can bypass CloudFront and reach the ALB directly. That is why the ALB security group is restricted to CloudFront only. The entry-point layer comes as a set with a design that cannot be bypassed.
- **Even with tight security groups, stolen credentials bypass them**. Security groups are a network layer; they cannot stop API calls made with a stolen access key. What stops that is IAM (disabling the key, MFA, short-lived roles) and GuardDuty detection. A failure in one layer can only be stopped by a different layer.
- **Even with KMS encryption, an overly broad key policy lets data be read**. Encryption means "those without the key cannot read it"; a key that anyone can use is meaningless. Restrict the principals allowed in the key policy to only the roles that need it. Encryption and key permission are different things.
- **Even if GuardDuty finds something, it means nothing without a response**. GuardDuty only "finds"; "fixing" is IAM (disabling keys), EC2 (isolating instances), or Config remediation. Detection and response are separate layers. The standard pattern is to connect findings via EventBridge to Lambda/SNS.
- **Organizing prevention, detection, and logging**: prevention (SCPs, FMS, WAF, security groups, deny conditions in bucket policies, Config proactive mode) "doesn't let it happen." Detection (Config detective mode, GuardDuty, Inspector, Macie) "notices that it happened." Logging (CloudTrail, the Config timeline) "leaves evidence you can investigate later." On the exam, whether you want to "prevent," "find," or "investigate" determines which service you choose. On cost, a paid layer like Shield Advanced (3,000 USD/month per organization) is judged by "is it worth it for the large-scale DDoS risk"; where Shield Standard and WAF alone are enough, do not force it in.

## 3. Mini-questions (15 min, answers below)

**Q1**: You want to prevent DDoS and SQL injection against a public web app (CloudFront + ALB + ECS on Fargate, with Lambda and KMS-encrypted S3 behind it). Explain which layer stops what, from the entry point to the data. Also state the countermeasure when WAF is in place but the ALB is hit directly.

**Q2**: You want Lambda in the development account to read an S3 object encrypted with KMS in the production account. Explain what to write in the key policy, IAM policy, bucket policy, and SCP, together with why one place alone is not enough. (Same question as checkpoint question 1 in the Week 5 kickoff.)

**Q3**: GuardDuty produces a High finding, "stolen credentials were used from an unusual location," and at the same time Config reports a violation, "there is an unencrypted S3 bucket." What do you do first, what do you investigate next, and what do you fix? Include the division of roles among prevention, detection, and logging.

### Answers and explanations

- **A1**: Separate by layer. (1) **Entry point**: in front of CloudFront, **WAF** prevents L7 SQL injection and XSS with managed rule groups, and rate-based rules stop large volumes of requests from a single IP. When introducing it, check false positives with Count before switching to Block. **Shield Standard** (free, automatic) mitigates L3/L4 DDoS; consider **Shield Advanced** if you need the SRT and cost protection for large-scale attacks. (2) **Network**: put the ALB in a public subnet and ECS tasks in private subnets. The ECS task security group allows only "from the ALB security group." (3) **Identity and data**: keep task roles and Lambda execution roles at least privilege, and encrypt S3 with SSE-KMS. (4) **Detection and logging**: detect suspicious behavior with GuardDuty and keep an operation history with CloudTrail. The countermeasure for the ALB being hit directly is to restrict the ALB security group to CloudFront only. If the ALB security group still allows 443 from the whole world, traffic reaches the ALB directly, bypassing WAF. The entry-point layer comes as a set with a design that cannot be bypassed.
- **A2**: **All four places** are required. (1) **Key policy**: the production CMK allows `kms:Decrypt` to the development account's Lambda execution role. If the key policy does not allow it, the IAM policy alone cannot decrypt. (2) **IAM policy**: the development account's role is allowed `s3:GetObject` on the target bucket and `kms:Decrypt` on the CMK. (3) **Bucket policy**: the production bucket allows reads from that role. (4) **SCP**: neither account's SCP denies `s3:GetObject` or `kms:Decrypt`. One place alone is not enough because **permissions are an intersection**. The IAM policy, key policy, bucket policy, and SCP must all allow it before the object can be read; if any one of them denies or does not allow, it cannot be read. Note that reaching S3 should go through a VPC endpoint (gateway type) so traffic does not go out to the internet, and adding an `aws:sourceVpce` condition to the bucket policy also restricts the path.
- **A3**: The order is "**stop → investigate → fix → prevent**." (1) **Stop first (response)**: **disable the stolen credential's access key in IAM** (delete it if necessary). This is the top priority; GuardDuty only finds, and IAM operations are what stop it. (2) **Investigate next (logging)**: use **CloudTrail** to investigate what was done with that credential (which APIs were called against which resources). GuardDuty is a detector, not a record store, so check the detailed operation history in the CloudTrail trail. (3) **Fix (remediation)**: for the unencrypted S3 bucket, use **Config remediation** (applying the default encryption setting via SSM Automation) or enable SSE-KMS manually. (4) **Prevent (prevention)**: to stop recurrence, add a "deny unencrypted Puts" condition in an SCP or the bucket policy, and use Config proactive mode so "unencrypted resources cannot be created." The division of roles: GuardDuty detects, CloudTrail logs, Config detects state and remediates, and SCPs/bucket policies prevent. In Security Hub, you can track the GuardDuty and Config results in one place.

## 4. Reflection memo (remaining time)

- Write today's 3-line summary in your own words (e.g., "in order from the entry point, where do you stop it / permissions are an intersection, one place is not enough / stopping, finding, and leaving evidence are different things").
- Memo for the weekend wrap-up: today's Q1–Q3 are exactly the answers to the kickoff's checkpoint question 1 (reading KMS-encrypted S3 from Lambda in another account) and question 2 (countermeasures against DDoS and SQL injection on a public web app). Check on the weekend whether you can say them without looking at the answers. In particular, get Q2's four places (key policy, IAM policy, bucket policy, SCP) to the point where you can recite them in order out loud.
- Tomorrow (Fri 12/11) is the Domains 1–2 wrap-up: integrated scenario questions, self-scoring, and writing a weakness memo. Today's scenario (entry point → data) is the foundation for tomorrow's integrated questions.

## Related

- Weekly plan: `week5-kickoff.md` (Thu 12/10 is defense in depth, Fri 12/11 is the Domains 1–2 wrap-up, the weekend is oral recitation of the checkpoints and re-taking the 10 diagnostic questions)
- Day 1 sheet: `week5-day1-multi-account-network.md` (integrated design of multi-account + network, the separate-vs-share decision axis)
- Day 2 sheet: `week5-day2-data-architecture-decisions.md` (data architecture decisions, "ask about the access pattern first")
- Day 3 sheet: `week5-day3-compute-architecture-decisions.md` (compute architecture decisions, "ask about the execution shape first")
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, "permissions are an intersection," federation, ABAC)
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, grants, envelope encryption, post-quantum cryptography)
- Day 3 sheet: `week4-day3-network-security.md` (WAF/Shield/Firewall Manager/VPC endpoints; the answer to checkpoint question 2)
- Day 4 sheet: `week4-day4-detection-audit.md` (CloudTrail/Config/GuardDuty/Security Hub/Inspector/Macie; organizing prevention, detection, and logging)
- Budget alerts: `week1-hands-on-budget-setup.md` (guardrails before hands-on work, cleanup checklist)
- Passing score: 720/1000 (re-confirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiry is unreported. Diagnostic scores by domain are also unreported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
