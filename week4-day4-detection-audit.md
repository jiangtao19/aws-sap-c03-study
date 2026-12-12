<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 Day 4（木 12/3）学習シート：検出と監査（CloudTrail／Config／GuardDuty／Security Hub／Inspector／Macie）

所要：60分（復習5分＋CloudTrail 15分＋Config 10分＋GuardDuty 10分＋Security Hub・Inspector・Macie 5分＋問題15分）。分野②（セキュリティ／コンプライアンス／ガバナンス）。第4週の4日目で、Day 1〜3 の「誰が使えるか」「鍵をどう守るか」「外からの攻撃をどう防ぐか」に続く「防げなかったものを、どう見つけて記録するか」の回。週末（12/5〜6）のハンズオンで Config の検出と CloudTrail の追跡を実際に使うので、その予習でもある。

## 0. 復習：Day 1〜3 とのつなぎ（5分）

- Day 1 の要点は「許可は積集合」で、Day 2 は「鍵の許可はキーポリシーが握る」、Day 3 は「防御は1層ではなく重ねる」だった。今日はその続きで、**予防だけでは足りない**。SCP で縛っても、設定ミスや盗まれた認証情報による操作は起きる。だから、**予防（preventive）・検出（detective）・記録（audit）**の3層で考える。Day 3 の Firewall Manager が「つけるべき防御を配る」予防寄りだったのに対し、今日の6サービスは検出と記録が中心である。
- 今日のキーワードは「CloudTrail（誰が何をしたか）」「Config（今どうなっているか）」「GuardDuty（何かおかしいことは起きていないか）」「Security Hub（結果を集める）」「Inspector（脆弱性はないか）」「Macie（機密データはどこにあるか）」。覚え方は「**Trail は行動、Config は状態、GuardDuty は脅威、Inspector は脆弱性、Macie は機密データ、Security Hub は集約**」である。
- 週末のチェックポイント3問目（開発アカウントで暗号化なしの RDS が作られた事故を防ぎたい。予防・検出・記録の役割分担を説明せよ）の答えは、今日の整理そのものである。Q1 でそのまま問う。

## 1. CloudTrail：誰が・いつ・何をしたか（15分）

**CloudTrail は API 呼び出しの記録**。誰が、どの認証情報で、いつ、どの API を、どのリソースに対して呼んだかを残す。「あとから調べる」ためのサービスで、リアルタイムの防御ではない。

- 記録されるのは **API イベント**で、大きく2種類ある。**管理イベント**（IAM ユーザーの作成、S3 バケットの削除、EC2 の起動など、コントロールプレーンの操作）と**データイベント**（S3 オブジェクトの Get／Put、Lambda 関数の呼び出しなど、データプレーンの操作）。管理イベントは既定で記録され、**データイベントは既定で記録されない**。S3 の読み取りを追いたいなら、データイベントを明示的に有効化する必要がある。試験では「S3 の誰が読んだか分からない」という設問は、この見落としが原因のことが多い。
- **イベント履歴**は、追加設定なしで直近 **90日分**の管理イベントをコンソールから見られる。無料で、保存も要らない。ただし90日を超えると見えなくなる。**トレイル**を作ると、イベントが S3 バケットに配信され、長期保存と Athena などでの検索ができる。トレイルには **ログファイルの整合性検証**（ログが改ざんされていないか確認できる仕組み）を有効化でき、監査では「記録そのものを信用できるか」が問われるため、検証は入れておくのが定番である。CloudWatch Logs への配信もでき、メトリクスフィルターやアラーム（例：ルートユーザーの使用、コンソールログインの失敗）と組み合わせる。
- **組織トレイル**は、Organizations の管理アカウントから、全メンバーアカウントのイベントを1つの S3 バケットに集める。監査では「各アカウントがバラバラにログを持っている」状態は避けたい。集約先のバケットは、**書き込みは CloudTrail だけ、読み取りは監査用ロールだけ**に絞り、削除防止（オブジェクトロックや MFA Delete、バージョニング）も検討する。ログを消されたら、事故の証拠がなくなる。
- **CloudTrail Insights** は、API 呼び出しの異常な量やパターン（普段と違う時間帯の大量の `DeleteBucket` など）を検出して知らせる。GuardDuty と似ているが、Insights は「API の量・頻度の異常」、GuardDuty は「脅威インテリジェンスと機械学習による不審な行動の検出」で、見るものが違う。
- 試験の見分け方：「誰がこのリソースを消したか調べたい」「ルートユーザーが使われたか確認したい」→ CloudTrail。「設定がどう変わったか知りたい」→ Config（次節）。「リアルタイムで脅威を検出したい」→ GuardDuty（第3節）。CloudTrail は「記録」であり、GuardDuty は「検出」である。混ぜないこと。

## 2. Config：今どうなっているか、あるべき姿と比べる（10分）

**Config はリソースの設定状態の記録と評価**。CloudTrail が「行動」を記録するのに対し、Config は「状態」を記録する。バケットが暗号化されているか、セキュリティグループが開きすぎていないか、という「今の姿」を、あるべき姿（ルール）と比べて合否を出す。

- 仕組みは3つ。**レコーダー**がリソースの変更を検知して **設定項目（CI）**を記録する。CI には、その時点の設定内容と、変更前後の差分が入る。**タイムライン**で「このバケットはいつ暗号化が外れたか」を遡れる。**ルール**が CI を評価する。ルールは **マネージドルール**（AWS が用意したもの。例：`s3-bucket-server-side-encryption-enabled`、`rds-storage-encrypted`、`encrypted-volumes`）と **カスタムルール**（Lambda で自分で書く）がある。
- ルールの評価タイミングは2種類。**検出モード（detective）**は、変更が起きたときや定期的に評価して「今、違反しているか」を出す。**プロアクティブモード（proactive）**は、リソースを作る前に評価して、違反するリソースの作成を止める。CloudFormation のフックと組み合わせると、暗号化なしの RDS を「作らせない」ことができる。予防の層に Config を使う形で、SCP とは別の手段である。
- **修復**も Config の仕事である。ルールに違反したリソースを、**SSM Automation ドキュメント**で自動修復できる（例：暗号化されていない S3 バケットに、既定の暗号化設定を付ける）。修復は「自動」と「手動承認つき」を選べる。試験では「違反を直す」までが Config の範囲で、「違反を防ぐ」のは SCP／プロアクティブモードの範囲、と整理する。
- **コンフォーマンスパック**は、ルールをまとめたパッケージで、フレームワーク（例：CIS ベンチマーク）単位で一括適用できる。**アグリゲーター**は、複数アカウント・複数リージョンの Config の結果を1か所に集める。マルチアカウントでは、委任管理者アカウントでアグリゲーターを作り、監査チームが全アカウントの違反を一覧で見る形が定番である。Firewall Manager と同じく「管理は中央集権、適用は各アカウント」である。
- 料金は、記録した設定項目とルール評価の2軸である。継続的記録は **設定項目1件あたり 0.003 USD**、定期的記録（1日1回）は **1件あたり 0.012 USD**。ルール評価は **最初の10万回まで 1回あたり 0.001 USD**で、量が増えると単価が下がる（10万回超は 0.0008 USD、50万回超は 0.0005 USD）。落とし穴は、継続的記録は**変更のたびに課金**されることで、頻繁に変わるリソース（ENI など）を対象に入れると、件数が膨らむ。記録対象のリソース種別は絞ること。週末ハンズオンでは、Config ルールで「未暗号化バケット」を検出させるが、対象は S3 だけで十分である。
- 試験の見分け方：「暗号化されていないリソースを一覧で出したい」「設定がいつ変わったか遡りたい」→ Config。「誰が変えたか」→ CloudTrail。「不審な行動を検出したい」→ GuardDuty。3つは「状態・行動・脅威」で分かれる。

## 3. GuardDuty：不審な行動を検出する（10分）

**GuardDuty はマネージドの脅威検出サービス**。有効化するだけで、脅威インテリジェンス（既知の悪性 IP・ドメイン・ファイルハッシュのリスト）と機械学習で、不審な行動を見つけて **ファインディング**として出す。エージェントのインストールは要らない。

- **基盤データソースは3つ**。**CloudTrail 管理イベント**、**VPC フローログ**、**DNS クエリログ**である。重要なのは、GuardDuty はこれらを**自分で直接読む**ことで、ユーザーが VPC フローログや Route 53 のクエリログを有効化する必要はない。CloudTrail のトレイルを作っていなくても、GuardDuty は管理イベントを見ている。ただし、GuardDuty は検出器であって記録庫ではない。見つけたファインディングは残るが、元のログは GuardDuty の中には残らない。あとから調べるには、別途 CloudTrail のトレイルや VPC フローログの保存が必要である。
- **保護プラン**で対象を広げられる。**S3 Protection**（S3 のデータイベントを見て、不審な読み取り・持ち出し・削除を検出）、**EKS Protection**（EKS 監査ログとランタイム）、**RDS Protection**（Aurora のログインイベント）、**Lambda Protection**（ネットワーク活動ログ）、**マルウェア対策**（EC2 の EBS ボリュームと S3 の新規オブジェクトのスキャン）、**ランタイムモニタリング**（EC2／ECS／EKS のランタイム活動）、**AI Protection**（Bedrock／SageMaker のデータイベント）。試験では「どのプランで何が見えるか」が問われる。例えば「S3 からの大量ダウンロード」は S3 Protection、「暗号通貨マイニング」は基盤データソースの VPC フローログと DNS ログ、「盗まれた認証情報の異常な場所からの使用」は CloudTrail 管理イベント、である。
- ファインディングには **重要度（Low／Medium／High／Critical）**が付く。**Extended Threat Detection** は、複数のシグナルを時間軸で結びつけて多段階攻撃として報告する **アタックシーケンス**のファインディング（Critical）で、GuardDuty の有効化と同時に自動で有効になり、追加料金は要らない。S3 Protection を有効化しておくことが推奨されている。
- **30日間の無料トライアル**があり、新規アカウントは全機能を使える。トライアル中、コンソールの使用量ページでトライアル後のコスト見積もりが見られる。料金は分析したデータ量と有効化したプランによる。ハンズオンで試すなら、トライアル期間中にコスト見積もりを確認するのが定番である。
- 見つけた後の対応も GuardDuty の範囲である。ファインディングは **EventBridge** に送られ、Lambda や SSM Automation、SNS 通知と連携できる。典型的な対応は、盗まれた認証情報なら IAM のアクセスキーを無効化し、EC2 の侵害ならインスタンスを隔離する。GuardDuty は「見つける」だけで、「直す」のは IAM／EC2／Lambda などの操作である。検出と対応は別々の層、というのは Day 1 の「許可は積集合」と同じ考え方である。
- 試験の見分け方：「何かおかしいことは起きていないか、常に監視したい」→ GuardDuty。「脆弱性はないか」→ Inspector（次節）。「設定が正しいか」→ Config。「誰が何をしたか」→ CloudTrail。

## 4. Security Hub・Inspector・Macie：結果を集め、弱点と機密データを探す（5分）

- **Security Hub** は、GuardDuty・Inspector・Config・Firewall Manager などの結果を **1か所に集める**サービスである。ファインディングは **ASFF（AWS Security Finding Format）**という共通形式で集約され、**標準**（AWS 基礎セキュリティベストプラクティス、**CIS** ベンチマークなど）に対するコントロールの合否も一覧で出る。マルチアカウントでは、委任管理者アカウントで集約し、全アカウントのセキュリティ状況を1画面で見る。Security Hub 自体は検出しない。「集める」だけである。試験では「各サービスの結果を1か所で見たい」「コンプライアンスの準拠状況を一覧で出したい」→ Security Hub、である。
- **Inspector** は、**脆弱性のスキャン**である。EC2 インスタンス、ECR のコンテナイメージ、Lambda 関数に対して、CVE などの既知の脆弱性と、ネットワーク到達可能性（インターネットから到達できるか）を評価する。GuardDuty が「今起きている不審な行動」を見るのに対し、Inspector は「攻撃される前に残っている弱点」を見る。EC2 のスキャンには SSM エージェントが要る。
- **Macie** は、**S3 の機密データの発見**である。機械学習とパターンマッチングで、個人情報や認証情報などの機密データを S3 バケットから見つける。**マネージドデータ識別子**（例：クレジットカード番号、メールアドレス）で何を探すかを指定し、**ジョブ**で対象バケットをスキャンする。GuardDuty が「S3 からの不審な持ち出し」を見るのに対し、Macie は「S3 の中に何があるか」を見る。バケットを外部に公開する前に、Macie で中身を確認するのが定番である。
- 6サービスの整理はこうなる。

| サービス | 見るもの | 問うこと | 料金の要点 |
|---|---|---|---|
| CloudTrail | 行動（API 呼び出し） | 誰が何をしたか | イベント履歴 90日は無料、トレイルは S3 保存分 |
| Config | 状態（設定） | あるべき姿と合っているか | CI 0.003 USD／件、ルール評価 0.001 USD／回〜 |
| GuardDuty | 脅威（不審な行動） | 何かおかしいことは起きていないか | 30日無料トライアル、分析データ量による |
| Security Hub | 集約（各サービスの結果） | 全体の準拠状況はどうか | 集約するだけ、検出はしない |
| Inspector | 脆弱性（CVE・到達可能性） | 攻撃される弱点はないか | スキャン対象のリソースによる |
| Macie | 機密データ（S3 の中身） | 個人情報などはどこにあるか | スキャンしたデータ量による |

## 5. ミニ問題（15分、答えは下）

**Q1**：開発アカウントで暗号化なしの RDS が作られた事故を防ぎたい。予防（SCP／Control Tower）・検出（Config／GuardDuty）・記録（CloudTrail）の役割分担を説明せよ。あわせて、Config のプロアクティブモードと検出モードの違いも述べよ。

**Q2**：GuardDuty で「盗まれた認証情報が普段と違う場所から使われた」という High のファインディングが出た。まず何を確認し、次に何をするか。あわせて、GuardDuty がこの検出に使ったデータソースを述べよ。

**Q3**：Organizations に 30 のアカウントがある。全アカウントの Config ルール違反と Security Hub の準拠状況を、監査チームが1か所で見られるようにしたい。どう設計するか。CloudTrail の組織トレイルも含めて説明せよ。

### 答え・解説

- **A1**：3層で分ける。① **予防**：SCP で「暗号化なしの RDS を作れない」ように縛る。Control Tower の予防的ガードレールでも同じことができる。予防は「起きさせない」層である。② **検出**：Config のマネージドルール `rds-storage-encrypted` で、暗号化なしの RDS を検出する。違反が出たら SSM Automation で自動修復（暗号化を有効化する、または削除する）もできる。GuardDuty はこの事故の検出には使わない。GuardDuty は「不審な行動」を見るもので、設定の合否は見ない。③ **記録**：CloudTrail で「誰が、いつ、どの RDS を作ったか」を残す。あとからの調査と、再発防止の証拠になる。Config のモードの違いは、**プロアクティブモードは「作る前に」評価して違反するリソースの作成を止める**のに対し、**検出モードは「作られた後に」評価して違反を出す**ことである。プロアクティブモードは予防寄り、検出モードは検出寄りである。CloudFormation のフックと組み合わせると、プロアクティブモードで作成を止められる。
- **A2**：まずファインディングの詳細を確認する。使われた認証情報（どの IAM ユーザー／ロールのアクセスキーか）、アクセス元の IP と場所、呼び出された API を見る。次に、**アクセスキーを無効化する**（IAM で該当のキーを無効化し、必要なら削除する）。あわせて、その認証情報で何が行われたかを **CloudTrail** で調べる（GuardDuty は検出器であって記録庫ではないため、詳細な操作履歴は CloudTrail のトレイルで確認する）。EC2 の侵害が疑われる場合は、インスタンスの隔離も検討する。GuardDuty がこの検出に使ったデータソースは、**CloudTrail 管理イベント**である。盗まれた認証情報の使用は、API 呼び出しのパターン（普段と違う場所・時間帯からの呼び出し）で見つかる。VPC フローログや DNS ログは、この検出には直接は使われない。
- **A3**：① **Config**：各アカウントでレコーダーとルールを有効化し、委任管理者アカウントに **アグリゲーター**を作って、全アカウント・全リージョンの結果を集める。コンフォーマンスパックで、フレームワーク単位のルールを一括適用する。② **Security Hub**：委任管理者アカウントで集約を有効化し、全アカウントのファインディングと標準（AWS 基礎セキュリティベストプラクティス、CIS）の準拠状況を1画面で見る。③ **CloudTrail**：**組織トレイル**で、全アカウントのイベントを1つの S3 バケットに集める。集約先のバケットは、書き込みは CloudTrail だけ、読み取りは監査用ロールだけに絞る。3つを組み合わせると、監査チームは「設定の合否（Config）」「セキュリティの準拠（Security Hub）」「誰が何をしたか（CloudTrail）」を1か所で見られる。Firewall Manager（Day 3）と組み合わせると、「つけるべき防御の配布」まで含めた全体像になる。

## 6. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「Trail は行動、Config は状態、GuardDuty は脅威／予防・検出・記録の3層／結果は Security Hub に集める」）。
- 週末のチェックポイント3問目（暗号化なし RDS の事故防止）を、今日の A1 で答えられるか確認する。チェックポイント1問目（別アカウントの Lambda から KMS 暗号化 S3 を読む）は Day 2 の A1、2問目（公開Webアプリへの DDoS と SQLインジェクション対策）は Day 3 の A1 である。3問とも答えられれば、分野②の「予防・検出・記録」の整理はできている。
- 週末ハンズオン（12/5〜6）の検証項目を思い出す：KMS の CMK で暗号化した S3 バケットを作り、最小権限の IAM ロールからのみ読み書きできることを確認する。**Config ルールで「未暗号化バケット」を検出させる**（今日の第2節）。**CloudTrail で誰が何をしたか追える**ことも確かめる（今日の第1節）。キーポリシー→IAM ポリシー→バケットポリシーの順に切り分ける。

## 関連

- 週次プラン：`week4-kickoff.md`（木 12/3 は検出と監査、金 12/4 はコンプライアンスとガバナンスの総仕上げ、週末は KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出のハンズオン）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、フェデレーション、ABAC。「許可は積集合」の考え方）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、グラント、エンベロープ暗号化、ポスト量子暗号）
- Day 3 シート：`week4-day3-network-security.md`（WAF／Shield／Firewall Manager／VPCエンドポイント。チェックポイント2問目の答え）
- 第2週：`week2-kickoff.md`（Organizations／SCP の基礎。予防の層）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（今週末 12/5〜6 のハンズオンの進め方の参考。開始前の予算アラート確認と、終了後の削除チェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Day 4 (Thu 12/3) Study Sheet: Detection and Audit (CloudTrail / Config / GuardDuty / Security Hub / Inspector / Macie)

Time required: 60 minutes (review 5 min + CloudTrail 15 min + Config 10 min + GuardDuty 10 min + Security Hub, Inspector, Macie 5 min + questions 15 min). Domain 2 (Security / Compliance / Governance). This is Day 4 of Week 4, following Day 1–3's "who can use it," "how to protect keys," and "how to defend against external attacks" with "how to find and record what could not be prevented." The weekend (12/5–6) hands-on actually uses Config detection and CloudTrail tracing, so this is also preparation for that.

## 0. Review: Connecting to Day 1–3 (5 min)

- The key point of Day 1 was "permissions are an intersection," Day 2 was "key permissions are controlled by the key policy," and Day 3 was "defense is layered, not a single layer." Today continues from there: **prevention alone is not enough**. Even if you constrain with SCPs, misconfigurations and operations using stolen credentials still happen. So think in three layers: **preventive, detective, and audit**. Whereas Day 3's Firewall Manager was prevention-leaning, "distributing the defenses that should be applied," today's six services center on detection and recording.
- Today's keywords are "CloudTrail (who did what)," "Config (what is the current state)," "GuardDuty (is anything suspicious happening)," "Security Hub (collecting results)," "Inspector (are there vulnerabilities)," and "Macie (where is sensitive data)." A way to remember them: "**Trail is behavior, Config is state, GuardDuty is threats, Inspector is vulnerabilities, Macie is sensitive data, Security Hub is aggregation**."
- The answer to weekend checkpoint question 3 (you want to prevent an incident where an unencrypted RDS was created in a development account; explain the division of roles among prevention, detection, and recording) is exactly today's organization. Q1 asks it directly.

## 1. CloudTrail: Who Did What, and When (15 min)

**CloudTrail is a record of API calls**. It leaves a record of who, with which credentials, when, called which API against which resource. It is a service for "investigating afterward," not real-time defense.

- What is recorded is **API events**, broadly of two types. **Management events** (control-plane operations such as creating an IAM user, deleting an S3 bucket, launching EC2) and **data events** (data-plane operations such as S3 object Get/Put and Lambda function invocations). Management events are recorded by default, and **data events are not recorded by default**. If you want to track S3 reads, you must explicitly enable data events. On the exam, questions like "we don't know who read S3" are often caused by this oversight.
- **Event history** lets you view the most recent **90 days** of management events in the console with no additional setup. It is free and requires no storage. However, after 90 days they are no longer visible. When you create a **trail**, events are delivered to an S3 bucket, enabling long-term retention and searching with Athena and similar tools. A trail can enable **log file integrity validation** (a mechanism to verify that logs have not been tampered with), and because audits ask "can the record itself be trusted," enabling validation is standard practice. Delivery to CloudWatch Logs is also possible, combined with metric filters and alarms (e.g., root user usage, console login failures).
- An **organization trail** collects events from all member accounts into a single S3 bucket from the Organizations management account. In auditing, you want to avoid a state where "each account holds logs separately." Restrict the aggregation bucket so that **only CloudTrail can write and only the audit role can read**, and also consider deletion protection (Object Lock, MFA Delete, versioning). If logs are deleted, the evidence of an incident disappears.
- **CloudTrail Insights** detects and notifies you of abnormal volume or patterns of API calls (such as a large number of `DeleteBucket` calls at an unusual time). It resembles GuardDuty, but Insights is about "anomalies in API volume and frequency," while GuardDuty is "detection of suspicious behavior using threat intelligence and machine learning"; what they look at differs.
- How to distinguish on the exam: "I want to investigate who deleted this resource" / "I want to check whether the root user was used" → CloudTrail. "I want to know how the configuration changed" → Config (next section). "I want to detect threats in real time" → GuardDuty (Section 3). CloudTrail is "recording" and GuardDuty is "detection." Do not mix them up.

## 2. Config: What Is the Current State, Compared with the Desired State (10 min)

**Config is recording and evaluation of resource configuration state**. While CloudTrail records "behavior," Config records "state." It compares the "current form"—whether a bucket is encrypted, whether a security group is too open—against the desired form (rules) and produces a pass/fail result.

- The mechanism has three parts. The **recorder** detects resource changes and records a **configuration item (CI)**. A CI contains the configuration at that point and the differences before and after the change. With the **timeline**, you can trace back to "when was encryption removed from this bucket." **Rules** evaluate CIs. Rules include **managed rules** (provided by AWS, e.g., `s3-bucket-server-side-encryption-enabled`, `rds-storage-encrypted`, `encrypted-volumes`) and **custom rules** (written yourself in Lambda).
- There are two rule evaluation timings. **Detective mode** evaluates when a change occurs or periodically and reports "is it currently noncompliant." **Proactive mode** evaluates before a resource is created and stops creation of a noncompliant resource. Combined with CloudFormation hooks, you can prevent an unencrypted RDS from being created at all. This is a form of using Config in the prevention layer, a different means from SCPs.
- **Remediation** is also Config's job. A resource that violates a rule can be automatically remediated with an **SSM Automation document** (e.g., applying default encryption settings to an unencrypted S3 bucket). Remediation can be "automatic" or "with manual approval." On the exam, organize it as: "fixing a violation" is within Config's scope, while "preventing a violation" is within the scope of SCPs / proactive mode.
- A **conformance pack** is a package bundling rules, which can be applied in bulk by framework (e.g., CIS Benchmarks). An **aggregator** collects Config results from multiple accounts and multiple Regions in one place. In multi-account setups, the standard pattern is to create an aggregator in a delegated administrator account so the audit team can view violations across all accounts in a list. Like Firewall Manager, it is "centralized management, application in each account."
- Pricing has two axes: recorded configuration items and rule evaluations. Continuous recording is **0.003 USD per configuration item**, and periodic recording (once per day) is **0.012 USD per item**. Rule evaluations are **0.001 USD per evaluation for the first 100,000 evaluations**, with the unit price decreasing as volume increases (0.0008 USD beyond 100,000, 0.0005 USD beyond 500,000). The pitfall is that continuous recording is **charged on every change**, so including frequently changing resources (such as ENIs) in scope inflates the count. Narrow the resource types to record. In the weekend hands-on, a Config rule will detect an "unencrypted bucket," but targeting S3 alone is sufficient.
- How to distinguish on the exam: "I want a list of unencrypted resources" / "I want to trace when a configuration changed" → Config. "Who changed it" → CloudTrail. "I want to detect suspicious behavior" → GuardDuty. The three are separated by "state, behavior, threat."

## 3. GuardDuty: Detecting Suspicious Behavior (10 min)

**GuardDuty is a managed threat detection service**. Simply by enabling it, it uses threat intelligence (lists of known malicious IPs, domains, and file hashes) and machine learning to find suspicious behavior and report it as **findings**. No agent installation is required.

- **There are three foundational data sources**: **CloudTrail management events**, **VPC Flow Logs**, and **DNS query logs**. Importantly, GuardDuty **reads these directly itself**, so users do not need to enable VPC Flow Logs or Route 53 query logs. Even if you have not created a CloudTrail trail, GuardDuty is watching management events. However, GuardDuty is a detector, not a record store. The findings it discovers remain, but the original logs do not remain inside GuardDuty. To investigate afterward, you separately need to retain a CloudTrail trail or VPC Flow Logs.
- **Protection plans** expand the scope. **S3 Protection** (watches S3 data events to detect suspicious reads, exfiltration, and deletions), **EKS Protection** (EKS audit logs and runtime), **RDS Protection** (Aurora login events), **Lambda Protection** (network activity logs), **Malware Protection** (scanning EC2 EBS volumes and new S3 objects), **Runtime Monitoring** (runtime activity of EC2/ECS/EKS), and **AI Protection** (Bedrock/SageMaker data events). On the exam, "which plan makes what visible" is tested. For example, "mass downloads from S3" is S3 Protection, "cryptocurrency mining" is the foundational VPC Flow Logs and DNS logs, and "use of stolen credentials from an unusual location" is CloudTrail management events.
- Findings have a **severity (Low / Medium / High / Critical)**. **Extended Threat Detection** is an **attack sequence** finding (Critical) that connects multiple signals over time and reports them as a multi-stage attack; it is automatically enabled when GuardDuty is enabled and requires no additional charge. Enabling S3 Protection is recommended.
- There is a **30-day free trial**, and new accounts can use all features. During the trial, the console usage page shows a cost estimate for after the trial. Pricing depends on the volume of data analyzed and the plans enabled. If you try it in a hands-on, checking the cost estimate during the trial period is standard practice.
- Responding after detection is also within GuardDuty's scope. Findings are sent to **EventBridge** and can be integrated with Lambda, SSM Automation, and SNS notifications. Typical responses are disabling IAM access keys if credentials were stolen, and isolating the instance if EC2 is compromised. GuardDuty only "finds"; "fixing" is done through IAM/EC2/Lambda and similar operations. Detection and response being separate layers is the same thinking as Day 1's "permissions are an intersection."
- How to distinguish on the exam: "I want to constantly monitor whether anything suspicious is happening" → GuardDuty. "Are there vulnerabilities" → Inspector (next section). "Is the configuration correct" → Config. "Who did what" → CloudTrail.

## 4. Security Hub, Inspector, Macie: Collecting Results, Finding Weaknesses and Sensitive Data (5 min)

- **Security Hub** is a service that **collects in one place** the results of GuardDuty, Inspector, Config, Firewall Manager, and others. Findings are aggregated in a common format, **ASFF (AWS Security Finding Format)**, and pass/fail status of controls against **standards** (AWS Foundational Security Best Practices, **CIS** Benchmarks, etc.) is also shown in a list. In multi-account setups, aggregation is done in a delegated administrator account, viewing the security posture of all accounts on one screen. Security Hub itself does not detect. It only "collects." On the exam: "I want to view each service's results in one place" / "I want a list of compliance status" → Security Hub.
- **Inspector** is **vulnerability scanning**. For EC2 instances, ECR container images, and Lambda functions, it evaluates known vulnerabilities such as CVEs and network reachability (whether reachable from the internet). While GuardDuty watches "suspicious behavior happening now," Inspector watches "weaknesses remaining before an attack." EC2 scanning requires the SSM Agent.
- **Macie** is **discovery of sensitive data in S3**. Using machine learning and pattern matching, it finds sensitive data such as personal information and credentials in S3 buckets. You specify what to look for with **managed data identifiers** (e.g., credit card numbers, email addresses) and scan target buckets with **jobs**. While GuardDuty watches "suspicious exfiltration from S3," Macie watches "what is inside S3." Checking the contents with Macie before making a bucket public is standard practice.
- The six services can be organized as follows.

| Service | What it watches | Question it asks | Pricing key points |
|---|---|---|---|
| CloudTrail | Behavior (API calls) | Who did what | Event history 90 days is free; trails cost S3 storage |
| Config | State (configuration) | Does it match the desired form | CI 0.003 USD/item, rule evaluation from 0.001 USD/evaluation |
| GuardDuty | Threats (suspicious behavior) | Is anything suspicious happening | 30-day free trial; depends on volume of data analyzed |
| Security Hub | Aggregation (results from each service) | What is the overall compliance status | Only aggregates; does not detect |
| Inspector | Vulnerabilities (CVEs, reachability) | Are there weaknesses that could be attacked | Depends on resources scanned |
| Macie | Sensitive data (contents of S3) | Where is personal information and the like | Depends on volume of data scanned |

## 5. Mini Questions (15 min, answers below)

**Q1**: You want to prevent an incident where an unencrypted RDS was created in a development account. Explain the division of roles among prevention (SCP / Control Tower), detection (Config / GuardDuty), and recording (CloudTrail). Also describe the difference between Config's proactive mode and detective mode.

**Q2**: GuardDuty produced a High finding: "stolen credentials were used from an unusual location." What do you check first, and what do you do next? Also state the data source GuardDuty used for this detection.

**Q3**: There are 30 accounts in Organizations. You want the audit team to be able to view Config rule violations and Security Hub compliance status across all accounts in one place. How do you design this? Include CloudTrail's organization trail in your explanation.

### Answers and Explanations

- **A1**: Divide into three layers. ① **Prevention**: Constrain with an SCP so that "an unencrypted RDS cannot be created." Control Tower preventive guardrails can do the same. Prevention is the "do not let it happen" layer. ② **Detection**: Use Config's managed rule `rds-storage-encrypted` to detect an unencrypted RDS. When a violation appears, SSM Automation can automatically remediate it (enable encryption, or delete it). GuardDuty is not used to detect this incident. GuardDuty watches "suspicious behavior" and does not check configuration pass/fail. ③ **Recording**: Use CloudTrail to record "who created which RDS, and when." This becomes evidence for later investigation and recurrence prevention. The difference between Config modes is that **proactive mode evaluates "before creation" and stops creation of a noncompliant resource**, whereas **detective mode evaluates "after creation" and reports the violation**. Proactive mode leans toward prevention; detective mode leans toward detection. Combined with CloudFormation hooks, proactive mode can stop creation.
- **A2**: First check the finding details. Look at the credentials used (which IAM user/role access key), the source IP and location, and the APIs called. Next, **disable the access key** (disable the relevant key in IAM, and delete it if necessary). Also investigate what was done with those credentials using **CloudTrail** (because GuardDuty is a detector, not a record store, detailed operation history is checked in the CloudTrail trail). If EC2 compromise is suspected, also consider isolating the instance. The data source GuardDuty used for this detection is **CloudTrail management events**. Use of stolen credentials is found from API call patterns (calls from an unusual location or time of day). VPC Flow Logs and DNS logs are not directly used for this detection.
- **A3**: ① **Config**: Enable the recorder and rules in each account, and create an **aggregator** in the delegated administrator account to collect results from all accounts and all Regions. Use conformance packs to apply rules in bulk by framework. ② **Security Hub**: Enable aggregation in the delegated administrator account and view findings and compliance status against standards (AWS Foundational Security Best Practices, CIS) for all accounts on one screen. ③ **CloudTrail**: Use an **organization trail** to collect events from all accounts into a single S3 bucket. Restrict the aggregation bucket so only CloudTrail can write and only the audit role can read. Combining the three, the audit team can view "configuration pass/fail (Config)," "security compliance (Security Hub)," and "who did what (CloudTrail)" in one place. Combined with Firewall Manager (Day 3), you get the full picture including "distribution of defenses that should be applied."

## 6. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (e.g., "Trail is behavior, Config is state, GuardDuty is threats / the three layers of prevention, detection, recording / results are collected in Security Hub").
- Confirm whether you can answer weekend checkpoint question 3 (preventing the unencrypted RDS incident) with today's A1. Checkpoint question 1 (reading KMS-encrypted S3 from Lambda in another account) is Day 2's A1, and question 2 (DDoS and SQL injection countermeasures for a public web app) is Day 3's A1. If you can answer all three, your organization of Domain 2's "prevention, detection, recording" is in place.
- Recall the verification items for the weekend hands-on (12/5–6): create an S3 bucket encrypted with a KMS CMK and confirm that only a least-privilege IAM role can read and write it. **Use a Config rule to detect an "unencrypted bucket"** (today's Section 2). Also verify that **CloudTrail lets you trace who did what** (today's Section 1). Isolate issues in the order: key policy → IAM policy → bucket policy.

## Related

- Weekly plan: `week4-kickoff.md` (Thu 12/3 is detection and audit, Fri 12/4 is the compliance and governance wrap-up, and the weekend is a hands-on with KMS-encrypted S3 + least-privilege IAM role + Config detection)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, federation, ABAC. The "permissions are an intersection" thinking)
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, grants, envelope encryption, post-quantum cryptography)
- Day 3 sheet: `week4-day3-network-security.md` (WAF / Shield / Firewall Manager / VPC endpoints. Answer to checkpoint question 2)
- Week 2: `week2-kickoff.md` (Organizations / SCP basics. The prevention layer)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (reference for how to proceed with this weekend's 12/5–6 hands-on. Budget alert check before starting and deletion checklist after finishing)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD; SAA 50% voucher expiry not yet reported. Diagnostic test scores by domain also not yet reported, so proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
