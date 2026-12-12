<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第5週 Day 5（金 12/11）学習シート：分野①②の総仕上げ

所要：60分（復習10分＋統合シナリオ25分＋自己採点・弱点メモ10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野②（セキュリティ・コンプライアンス・ガバナンス）の統合。第2〜5週で学んだ要素を「1つのアーキテクチャ」として組み立てる最終回で、新しいサービスを覚える回ではない。週末（12/12〜13）の分野①②総仕上げでは、今日の統合シナリオと自己採点がそのままチェックポイントの口頭再現と診断10問の解き直しにつながる。来週（12/14〜）の第6週は分野⑤④③＋生成AI（Bedrock）へ進む。

## 0. 復習：第5週 Day 1〜4 とのつなぎ（10分）

- Day 1（月）の要点：分離するのは「責任と blast radius」、共有するのは「重い基盤」。マルチアカウントは OU で分け、Transit Gateway はハブ、サービス呼び出しは PrivateLink、VPC ピアリングには推移性がない。
- Day 2（火）の要点：「まずアクセスパターンを聞く」。毎秒10万件の書き込みは DynamoDB、複雑な検索・集計は Aurora／RDS、ファイルは S3。書き込みが1か所なら Aurora Global Database、複数リージョンから書くなら DynamoDB グローバルテーブル。キャッシュは「速さと古さの交換」。
- Day 3（水）の要点：「まず実行の形を聞く」。短く・散発的なら Lambda、長く・常駐するならコンテナ、特殊な制御が要るなら EC2。「安い」はサービスの名前ではなく、負荷の形で決まる。
- Day 4（木）の要点：「まず入口から順に、どこで止めるかを聞く」。WAF は L7、Shield は L3/L4、許可は積集合（キーポリシー・IAM ポリシー・バケットポリシー・SCP の4か所）、止める・見つける・証拠を残すは別物。
- 今日の覚え方の芯は「**聞く順番が、答えを決める**」。アクセスパターン → 実行の形 → 入口からの防御 → 分離と共有の順に聞けば、サービスの名前から入らなくても、選ぶ構成はほぼ決まる。逆に、サービス名から入ると、要件に合わない選択をしやすい。
- 第2〜4週との対応：Organizations／SCP（第2週 Day 1〜2、統治の上限）、VPC Lattice／ハイブリッド DNS（第2週 Day 3〜4、接続の選択肢）、Lambda／ECS／Step Functions（第3週 Day 1〜3、実行と分割）、Aurora／DynamoDB／S3（第3週 Day 4〜5、データの形）、IAM／KMS／ネットワーク／検出・監査／統治（第4週 Day 1〜5、許可と証拠）。今日のシナリオは、これらを1つずつ「選んだ理由」とセットで使う。

## 1. 統合シナリオ：1つの注文アプリを、要件から組み立てる（25分）

シナリオはこうする。公開の注文アプリがある。ユーザーは世界中にいて、商品ページの読み取りが毎秒数万件、注文の書き込みがピークで毎秒10万件ある。注文データは KMS で暗号化した場所に置き、開発アカウントの Lambda から本番アカウントのデータを読みたい場面もある。組織は開発・本番・共有サービスの3アカウントで、VPC は今後も増える。1つのアーキテクチャとして、要件ごとに「何を聞いて、何を選んだか」を通す。

### 要件ごとの判断（聞く順番どおり）

| 要件 | まず聞くこと | 選ぶもの | 選ばないものと理由 |
|---|---|---|---|
| アカウントとネットワーク | 分離する責任と、共有する基盤は？ | 開発・本番・共有サービスをアカウントで分ける。共有サービスアカウントに Transit Gateway のハブと中央ログを置く | VPC ピアリングで全部つなぐのは選ばない。推移性がなく、VPC が増えると組み合わせが爆発する（Day 1 の Q2） |
| 商品ページの読み取り（毎秒数万件、1日に数回しか変わらない） | 書き込み直後の読み取りで、古い値が見えてはいけないか？ | DynamoDB の前段に ElastiCache を置く。TTL を短めに決め、更新時はキャッシュを無効化する | 毎秒数万件を DynamoDB から直接読むのは選ばない。コストもレイテンシも不利になる（Day 2 の Q3） |
| 注文の書き込み（毎秒10万件） | データの形と、書き込みの場所は？ | DynamoDB（オンデマンド）。パーティションキーは書き込みを散らす値（注文ID・顧客ID）にする | Aurora は選ばない。ライター1台が上限になりやすい。S3 も選ばない。毎秒10万件の小さな書き込みのデータストアではない（Day 2 の Q1） |
| 複数リージョンからの書き込みが要る場合 | 書き込みは1か所か、複数リージョンか？ | 複数リージョンから書くなら DynamoDB グローバルテーブル。書き込みが1か所に集まるなら Aurora Global Database（リレーショナル）か S3 の CRR | 書き込みが1か所に集まるのにマルチアクティブを選ばない。一貫性とコストの整理が重くなる（Day 2 の §2） |
| 注文処理の実行 | 実行の形は？ 15分に収まるか？ | 短いイベント処理（注文受付・在庫の確認）は Lambda。30分かかる深夜バッチは ECS（Fargate） | 30分のバッチを Lambda に載せない。15分の壁がある。定常的な負荷を Lambda で受け続けるのも選ばない。実行時間の課金が積み上がる（Day 3 の Q1・Q2） |
| 公開アプリの防御 | 入口から順に、どこで止めるか？ | CloudFront＋WAF（L7 の SQLi・XSS、レートベースルール）、Shield Standard（L3/L4 の DDoS）。ALB はパブリック、ECS タスクはプライベートサブネット、タスクの SG は「ALB の SG からだけ」 | WAF だけで DDoS を防ごうとしない。L7 と L3/L4 は別物。ALB の SG を全世界からの 443 のままにしない。WAF を迂回される（Day 4 の §1） |
| 別アカウントからの読み取り | 許可はどこに書くか？ | キーポリシー・IAM ポリシー・バケットポリシー・SCP の4か所すべて。キーポリシーで開発アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する | バケットポリシーだけ、IAM ポリシーだけでは足りない。許可は積集合で、どれか1つでも欠ければ読めない（Day 1 の Q1、Day 4 の Q2） |
| 検出と記録 | 防げなかったものを、どう見つけて証拠に残すか？ | GuardDuty で不審な行動を検出し、Config で設定違反を検出し、CloudTrail（データイベントも有効化）で操作履歴を残す。結果は Security Hub に集める | GuardDuty に「直す」ことを求めない。止めるのは IAM（キーの無効化）、直すのは Config の修復や手動の暗号化設定である（Day 4 の Q3） |

- **統合の見分け方**：問題文に条件が3つ以上並んだら、1つのサービスで全部を解こうとしない。「書き込みが多い」→ データの問い、「短い処理」→ コンピュートの問い、「別アカウントから読む」→ 許可の問い、と分けてから組み立てる。試験のシナリオ問題は、この「分けて、順に聞く」型で出る。
- **コストの整理（分野③の先取り）**：散発的な負荷は Lambda（使った分だけ）、定常的な負荷は常駐＋Savings Plans、中断してよいバッチは Fargate Spot／EC2 スポット（冪等性とチェックポイントが前提）。Shield Advanced（月 3,000 USD／組織）のような有料の層は、大規模 DDoS のリスクに見合うときだけ検討する。キャッシュも、TTL を決めないと「古い値が見える時間」が管理できない。

## 2. 自己採点と弱点メモ：週末に持ち越すもの（10分）

分野①②のインプット期（第2〜5週）が終わった時点で、答えを見ずに言えるかどうかを自分で採点する。点数ではなく「言えた／曖昧／言えなかった」で分けるのが目的で、言えなかったものが第6週以降の弱点補強の材料になる。

### 自己採点表（答えを見ずに、口頭で言えたら ○、途中で詰まったら △、言えなかったら ×）

| 問い | 出典 | 自己採点 |
|---|---|---|
| 開発アカウントの Lambda から、本番アカウントの KMS 暗号化 S3 を読む。4か所に何を書くか | 第5週キックオフのチェックポイント1、Day 1 の Q1、Day 4 の Q2 | ○／△／× |
| 100のアカウントと50の VPC。すべての VPC を1つの共有サービス VPC につなぐ。ピアリングと Transit Gateway のどちらか | 第5週キックオフのチェックポイント2、Day 1 の Q2 | ○／△／× |
| 毎秒10万件の書き込み。Aurora／DynamoDB／S3 のどれを選び、どれを選ばないか | 第5週キックオフのチェックポイント3、Day 2 の Q1 | ○／△／× |
| データの選び方：まず聞く4つの問い（形・アクセスパターン・一貫性・スケールとコスト） | Day 2 の §1 | ○／△／× |
| コンピュートの選び方：まず聞く4つの問い（実行の形・実行時間・負荷の形・特別な要件） | Day 3 の §1 | ○／△／× |
| 防御の深さ：入口からデータまでの6層と、予防・検出・記録の役割分担 | Day 4 の §1・§2 | ○／△／× |

- **弱点メモの作り方**：× と △ だけを書き出す。1行に「論点」「どこが曖昧か」「第6週でどう補うか」を書く。例：「論点：キーポリシーと IAM ポリシーの違い／曖昧な点：どちらが欠けると読めないか、順番が言えない／補う方法：第6週の分野⑤の演習で、クロスアカウントの許可をもう一度、図で言い直す」。弱点メモは週末に作るもので、今日は「×／△ がどこにあるか」だけ分かればよい。
- **診断10問の解き直しとのつなぎ**：診断の分野①は Q1・Q2、分野②は Q3・Q4 である。週末の解き直しで分野別の正答率を出し、今日の自己採点と並べる。自己採点で × だった論点と、診断で間違えた分野が重なれば、そこが第6週以降の最優先の補強箇所になる。診断の分野別スコアはまだ未報告のため、週末の解き直しの結果が初めての分野別スコアになる。

## 3. ミニ問題（15分、答えは下）

**Q1**：公開の注文アプリを設計する。条件は次のとおり。① 開発・本番・共有サービスの3アカウントがあり、VPC は今後も増える。② 商品ページの読み取りは毎秒数万件で、商品情報は1日に数回しか変わらない。③ 注文の書き込みはピークで毎秒10万件ある。④ 注文処理のうち、受付は数秒のイベント処理、深夜バッチは30分かかる。⑤ 開発アカウントの Lambda から、本番アカウントの KMS 暗号化 S3 を読ませたい。ネットワーク・データ・コンピュート・防御・許可の5つについて、それぞれ何を選び、なぜかを説明せよ。

**Q2**：次の設計案には、分野①②の観点で間違っている箇所が3つある。どれが間違っていて、どう直すか説明せよ。設計案：① 50の VPC を VPC ピアリングで全部つなぐ。② 毎秒10万件の書き込みを Aurora のライター1台で受ける。③ 30分かかる深夜バッチを Lambda で動かす。④ 公開アプリの DDoS 対策は WAF（L7）と Shield Standard（L3/L4）で分け、ALB の SG は CloudFront 経由だけに絞る。⑤ 開発アカウントの Lambda から本番の KMS 暗号化 S3 を読ませるのに、キーポリシー・IAM ポリシー・バケットポリシー・SCP の4か所すべてを書く。

**Q3**：世界中のユーザーが使うアプリで、東京・フランクフルト・バージニアの3リージョンからユーザープロファイルを書き込みたい。プロファイルはキーで1件ずつ引く。Aurora Global Database と DynamoDB グローバルテーブルのどちらを選ぶか。さらに、人気商品のページを毎秒数万件の読み取りで表示したい場合、ElastiCache を前段に置くときの古い値のリスクと管理方法も説明せよ。

### 答え・解説

- **A1**：5つに分けて答える。① **ネットワーク**：**Transit Gateway** を共有サービスアカウントのハブに置く。VPC が増えても各 VPC はハブに1本ずつアタッチするだけで、スポーク同士はハブ経由でつながる。VPC ピアリングは推移性がなく、組み合わせが爆発するため選ばない。共有サービスの API を呼ぶときは **PrivateLink** を使う。② **データ（読み取り）**：商品ページは **DynamoDB＋ElastiCache**。商品情報は1日に数回しか変わらないため、TTL を短めに決めてキャッシュでさばき、更新時はキャッシュを無効化する。③ **データ（書き込み）**：注文は **DynamoDB（オンデマンド）**。パーティションキーは書き込みを散らす値（注文ID・顧客ID）にし、「注文日」のような1つの値に集中するキーは選ばない。Aurora はライター1台が上限になりやすく、S3 は毎秒10万件の小さな書き込みのデータストアではない。④ **コンピュート**：受付は **Lambda**（短く・散発的、使った分だけ）。深夜バッチは **ECS（Fargate）**（30分かかるため Lambda には載らない）。⑤ **防御と許可**：入口は **CloudFront＋WAF**（L7）と **Shield Standard**（L3/L4）で分け、ALB の SG は CloudFront 経由だけに絞る。別アカウントからの読み取りは **キーポリシー・IAM ポリシー・バケットポリシー・SCP の4か所すべて**が必要で、キーポリシーで開発アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する。検出・記録は GuardDuty／Config／CloudTrail で、結果は Security Hub に集める。
- **A2**：間違っているのは **①・②・③** の3つである。① **ピアリング → Transit Gateway**：VPC ピアリングには推移性がなく、50の VPC を全部つなぐには 50×49/2 = 1,225 本が必要になり、運用が破綻する。Transit Gateway なら各 VPC はハブに1本ずつアタッチするだけで、スポーク同士はハブ経由でつながる。② **Aurora → DynamoDB**：Aurora はライター1台が上限になりやすく、毎秒10万件の書き込みが頭打ちになる。DynamoDB でパーティションを分散させ、パーティションキーは書き込みを散らす値にする。③ **Lambda → ECS（Fargate）**：30分かかるバッチは Lambda の15分の壁を超えるため、載らない。長時間のバッチは ECS（Fargate）で動かす。④ と ⑤ は正しい。④ は WAF を L7、Shield を L3/L4 と分け、ALB の SG を CloudFront 経由だけに絞っている。⑤ はキーポリシー・IAM ポリシー・バケットポリシー・SCP の4か所すべてを書いている。試験で「間違っている箇所を選べ」と出たら、正しい箇所に惑わされず、箇所ごとに正誤を当ててから数える。
- **A3**：**DynamoDB グローバルテーブル**を選ぶ。3リージョンすべてから書き込みたいため、シングルライターの Aurora Global Database では書き込みがプライマリリージョンに集まり、遠いリージョンからの書き込みレイテンシが大きくなる。グローバルテーブルなら、どのリージョンからも読み書きでき、ユーザーは最寄りのリージョンに書ける。代償は一貫性で、既定では結果整合性になり、競合した書き込みは最終書き込み優先で解決される。ユーザープロファイルのように「キーで1件ずつ引く」アクセスなら、DynamoDB の形にも合う。Aurora Global Database は、書き込みが1リージョンに集まる場合（別リージョンからの低遅延な読み取り＋DR）の選択肢である。人気商品のページは **ElastiCache を前段に置く**。商品情報は1日に数回しか変わらないため、TTL を例えば数分〜1時間に設定すれば、ほとんどの読み取りをキャッシュでさばける。古い値が見えるリスクは、TTL のあいだ古い商品情報（価格・在庫）が表示されることである。管理方法は、① TTL を短めに設定して古い値が見える時間を区切る、② 商品情報の更新時にキャッシュを無効化（または上書き）して更新直後から新しい値を出す、のどちらか、または両方である。

## 4. 週末の計画（12/12〜13、3〜4時間）と振り返りメモ（残り時間）

- **土曜（12/12）**：① 第2〜4週のチェックポイント（キックオフの3問）を、答えを見ずに口頭で再現する（§2 の自己採点表を使う）。② 言えなかった論点を、今日の §1 の表と Day 1〜4 のシートで確認し、弱点メモに書き出す。③ 時間があれば、VPC＋PrivateLink＋KMS 暗号化 S3 の小さな統合構成を1つ作って、疎通と暗号化・検出を確認する。始める前に予算アラートの確認を忘れずに（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除して Cost Explorer で確認する。
- **日曜（12/13）**：① 診断10問を解き直し、分野別の正答率を出す（分野①は Q1・Q2、分野②は Q3・Q4、分野③は Q5・Q6、分野④は Q7・Q8、分野⑤は Q9・Q10）。② 今日の自己採点と並べ、重なった弱点を第6週の最優先にする。③ 第4週の週末ハンズオン（12/5〜6）の記録（所要時間と詰まった点）があれば、週末の振り返りに活かす。
- 今日の3行サマリーを自分の言葉で書く（例：「聞く順番が答えを決める／分けて、順に聞いて、組み立てる／言えなかったものが第6週の材料」）。
- 来週（12/14〜）は第6週で、分野⑤④③＋生成AI（Bedrock）に入る。第5週の週末に作る弱点メモ（分野①②で曖昧なままの論点）が、第6週以降の補強の出発点になる。キャンペーン監視は月曜（12/14）10:09に次回チェックがあり、SAP 対象の新しいキャンペーンが見つかった場合のみ通知する。

## 関連

- 週次プラン：`week5-kickoff.md`（金 12/11 は分野①②の総仕上げ、週末はチェックポイントの口頭再現と診断10問の解き直し）
- Day 1 シート：`week5-day1-multi-account-network.md`（マルチアカウント＋ネットワークの統合設計、分離と共有の判断軸）
- Day 2 シート：`week5-day2-data-architecture-decisions.md`（データアーキテクチャの意思決定、「まずアクセスパターンを聞く」）
- Day 3 シート：`week5-day3-compute-architecture-decisions.md`（コンピュートアーキテクチャの意思決定、「まず実行の形を聞く」）
- Day 4 シート：`week5-day4-defense-in-depth.md`（防御の深さ、入口からデータまでの6層、許可は積集合）
- 診断テスト：`week1-diagnostic.md`（10問、分野別は ①Q1-2、②Q3-4、③Q5-6、④Q7-8、⑤Q9-10）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 5 Day 5 (Fri 12/11) Study Sheet: Domains ①② Wrap-Up

Time required: 60 minutes (review 10 min + integrated scenario 25 min + self-scoring / weakness memo 10 min + problems 15 min). This integrates Domain ① (architecture design and implementation) and Domain ② (security, compliance, and governance). It is the final session in which the elements learned in Weeks 2–5 are assembled into "one architecture"; it is not a session for memorizing new services. In the weekend (12/12–13) Domains ①② wrap-up, today's integrated scenario and self-scoring lead directly into oral recitation of the checkpoints and re-solving the 10 diagnostic questions. Next week (from 12/14), Week 6 moves on to Domains ⑤④③ + generative AI (Bedrock).

## 0. Review: Connecting to Week 5 Days 1–4 (10 min)

- Day 1 (Mon) key points: what you separate is "responsibility and blast radius"; what you share is "heavy infrastructure." Multi-account is divided by OU, Transit Gateway is the hub, service calls use PrivateLink, and VPC peering has no transitivity.
- Day 2 (Tue) key points: "Ask about the access pattern first." 100,000 writes per second means DynamoDB, complex search and aggregation means Aurora / RDS, and files mean S3. If writes are in one place, Aurora Global Database; if you write from multiple Regions, DynamoDB global tables. Caching is "trading speed for staleness."
- Day 3 (Wed) key points: "Ask about the shape of execution first." Short and sporadic means Lambda, long and always-on means containers, and if you need special control, EC2. "Cheap" is not decided by the service name, but by the shape of the load.
- Day 4 (Thu) key points: "Ask, in order from the entry point, where you stop things." WAF is L7, Shield is L3/L4, permissions are the intersection (four places: key policy, IAM policy, bucket policy, SCP), and stopping, finding, and leaving evidence are different things.
- Today's memory core is "**The order in which you ask decides the answer**." If you ask in the order access pattern → execution shape → defense from the entry point → separation and sharing, the configuration to choose is almost decided even without starting from service names. Conversely, starting from a service name makes it easy to make a choice that does not fit the requirements.
- Correspondence with Weeks 2–4: Organizations / SCP (Week 2 Days 1–2, the ceiling of governance), VPC Lattice / hybrid DNS (Week 2 Days 3–4, connectivity options), Lambda / ECS / Step Functions (Week 3 Days 1–3, execution and decomposition), Aurora / DynamoDB / S3 (Week 3 Days 4–5, the shape of data), IAM / KMS / networking / detection and audit / governance (Week 4 Days 1–5, permissions and evidence). In today's scenario, each of these is used together with the "reason for choosing it."

## 1. Integrated Scenario: Building One Order App from the Requirements (25 min)

Here is the scenario. There is a public order app. Users are all over the world, product page reads are tens of thousands per second, and order writes peak at 100,000 per second. Order data is placed in a KMS-encrypted location, and there are situations where you want to read production account data from a Lambda function in the development account. The organization has three accounts — development, production, and shared services — and the number of VPCs will keep growing. As one architecture, we work through, for each requirement, "what you ask and what you choose."

### Decisions by Requirement (in the order you ask)

| Requirement | What to ask first | What to choose | What not to choose, and why |
|---|---|---|---|
| Accounts and networking | What responsibility do you separate, and what infrastructure do you share? | Separate development, production, and shared services by account. Place the Transit Gateway hub and central logging in the shared services account | Do not connect everything with VPC peering. It has no transitivity, and as VPCs grow the combinations explode (Day 1 Q2) |
| Product page reads (tens of thousands per second, changes only a few times a day) | In a read right after a write, is it acceptable for a stale value to be visible? | Place ElastiCache in front of DynamoDB. Set a fairly short TTL, and invalidate the cache on update | Do not read tens of thousands per second directly from DynamoDB. It is unfavorable in both cost and latency (Day 2 Q3) |
| Order writes (100,000 per second) | What is the shape of the data, and where are the writes? | DynamoDB (on-demand). Make the partition key a value that spreads writes (order ID, customer ID) | Do not choose Aurora. A single writer tends to become the ceiling. Do not choose S3 either. It is not a data store for 100,000 small writes per second (Day 2 Q1) |
| When writes from multiple Regions are required | Are writes in one place, or in multiple Regions? | If writing from multiple Regions, DynamoDB global tables. If writes converge in one place, Aurora Global Database (relational) or S3 CRR | Do not choose multi-active when writes converge in one place. Consistency and cost become harder to manage (Day 2 §2) |
| Order processing execution | What is the shape of execution? Does it fit within 15 minutes? | Short event processing (order intake, inventory checks) goes to Lambda. The 30-minute overnight batch goes to ECS (Fargate) | Do not put a 30-minute batch on Lambda. There is the 15-minute wall. Do not keep receiving steady load on Lambda either. Execution-time billing piles up (Day 3 Q1, Q2) |
| Defense of the public app | In order from the entry point, where do you stop things? | CloudFront + WAF (L7 SQLi and XSS, rate-based rules), Shield Standard (L3/L4 DDoS). The ALB is public, ECS tasks are in private subnets, and the task SG allows "only from the ALB SG" | Do not try to prevent DDoS with WAF alone. L7 and L3/L4 are different things. Do not leave the ALB SG open to 443 from the whole world. WAF would be bypassed (Day 4 §1) |
| Reading from another account | Where do you write the permissions? | All four places: key policy, IAM policy, bucket policy, and SCP. In the key policy, allow `kms:Decrypt` to the Lambda execution role in the development account | A bucket policy alone or an IAM policy alone is not enough. Permissions are the intersection, and if even one is missing, you cannot read (Day 1 Q1, Day 4 Q2) |
| Detection and recording | How do you find what could not be prevented and leave it as evidence? | Detect suspicious behavior with GuardDuty, detect configuration violations with Config, and leave an operation history with CloudTrail (enable data events too). Collect the results in Security Hub | Do not ask GuardDuty to "fix" things. Stopping is IAM (disabling keys), and fixing is Config remediation or manual encryption settings (Day 4 Q3) |

- **How to spot the integration**: If three or more conditions are lined up in the problem statement, do not try to solve everything with one service. Split it first — "many writes" → a data question, "short processing" → a compute question, "read from another account" → a permissions question — and then assemble. Exam scenario questions come in this "split, ask in order" form.
- **Cost organization (a preview of Domain ③)**: Sporadic load goes to Lambda (pay only for what you use), steady load goes to always-on + Savings Plans, and batches that may be interrupted go to Fargate Spot / EC2 Spot (assuming idempotency and checkpointing). A paid layer such as Shield Advanced (3,000 USD per month per organization) is considered only when it is worth the risk of a large-scale DDoS. With caching too, if you do not decide the TTL, you cannot manage "how long stale values are visible."

## 2. Self-Scoring and Weakness Memo: What to Carry into the Weekend (10 min)

At the point where the Domains ①② input phase (Weeks 2–5) has ended, score yourself on whether you can say it without looking at the answers. The purpose is not points, but dividing into "could say it / vague / could not say it"; what you could not say becomes material for strengthening weaknesses from Week 6 onward.

### Self-Scoring Table (without looking at the answers: ○ if you could say it out loud, △ if you got stuck partway, × if you could not say it)

| Question | Source | Self-score |
|---|---|---|
| Read a KMS-encrypted S3 in the production account from a Lambda function in the development account. What do you write in the four places? | Week 5 kickoff checkpoint 1, Day 1 Q1, Day 4 Q2 | ○ / △ / × |
| 100 accounts and 50 VPCs. Connect all VPCs to one shared services VPC. Peering or Transit Gateway? | Week 5 kickoff checkpoint 2, Day 1 Q2 | ○ / △ / × |
| 100,000 writes per second. Which of Aurora / DynamoDB / S3 do you choose, and which do you not choose? | Week 5 kickoff checkpoint 3, Day 2 Q1 | ○ / △ / × |
| How to choose data: the four questions to ask first (shape, access pattern, consistency, scale and cost) | Day 2 §1 | ○ / △ / × |
| How to choose compute: the four questions to ask first (execution shape, execution time, load shape, special requirements) | Day 3 §1 | ○ / △ / × |
| Defense in depth: the six layers from entry point to data, and the division of roles among prevention, detection, and recording | Day 4 §1, §2 | ○ / △ / × |

- **How to make the weakness memo**: Write out only the × and △ items. On one line, write "topic," "what is vague," and "how you will shore it up in Week 6." Example: "Topic: the difference between a key policy and an IAM policy / What is vague: I cannot say in order which missing piece makes it unreadable / How to shore it up: in the Week 6 Domain ⑤ exercises, restate cross-account permissions once more with a diagram." The weakness memo is made over the weekend; today it is enough to know "where the × / △ are."
- **Connection to re-solving the 10 diagnostic questions**: In the diagnostic, Domain ① is Q1 and Q2, and Domain ② is Q3 and Q4. In the weekend re-solve, compute the accuracy rate by domain and place it next to today's self-scoring. If a topic that was × in self-scoring overlaps with a domain you got wrong in the diagnostic, that becomes the top priority for strengthening from Week 6 onward. The diagnostic domain scores have not yet been reported, so the results of the weekend re-solve will be the first domain scores.

## 3. Mini Problems (15 min, answers below)

**Q1**: Design a public order app. The conditions are as follows. ① There are three accounts — development, production, and shared services — and the number of VPCs will keep growing. ② Product page reads are tens of thousands per second, and product information changes only a few times a day. ③ Order writes peak at 100,000 per second. ④ Of the order processing, intake is event processing of a few seconds, and the overnight batch takes 30 minutes. ⑤ You want a Lambda function in the development account to read a KMS-encrypted S3 in the production account. For each of the five areas — networking, data, compute, defense, and permissions — explain what you choose and why.

**Q2**: The following design proposal has three places that are wrong from the standpoint of Domains ①②. Explain which ones are wrong and how to fix them. Design proposal: ① Connect all 50 VPCs with VPC peering. ② Receive 100,000 writes per second with a single Aurora writer. ③ Run the 30-minute overnight batch on Lambda. ④ Split DDoS protection for the public app between WAF (L7) and Shield Standard (L3/L4), and restrict the ALB SG to CloudFront only. ⑤ To let a Lambda function in the development account read the KMS-encrypted S3 in production, write all four places: key policy, IAM policy, bucket policy, and SCP.

**Q3**: In an app used by users worldwide, you want to write user profiles from three Regions: Tokyo, Frankfurt, and Virginia. Profiles are fetched one at a time by key. Which do you choose, Aurora Global Database or DynamoDB global tables? In addition, if you want to display a popular product page with tens of thousands of reads per second, explain the risk of stale values when placing ElastiCache in front, and how to manage it.

### Answers and Explanations

- **A1**: Answer by splitting into five. ① **Networking**: Place **Transit Gateway** as the hub in the shared services account. Even as VPCs grow, each VPC attaches to the hub with just one connection, and spokes connect to each other via the hub. VPC peering has no transitivity and the combinations explode, so do not choose it. When calling shared services APIs, use **PrivateLink**. ② **Data (reads)**: The product page is **DynamoDB + ElastiCache**. Product information changes only a few times a day, so set a fairly short TTL, serve from cache, and invalidate the cache on update. ③ **Data (writes)**: Orders go to **DynamoDB (on-demand)**. Make the partition key a value that spreads writes (order ID, customer ID), and do not choose a key that concentrates on a single value such as "order date." With Aurora, a single writer tends to become the ceiling, and S3 is not a data store for 100,000 small writes per second. ④ **Compute**: Intake goes to **Lambda** (short and sporadic, pay only for what you use). The overnight batch goes to **ECS (Fargate)** (it takes 30 minutes, so it does not fit on Lambda). ⑤ **Defense and permissions**: Split the entry point between **CloudFront + WAF** (L7) and **Shield Standard** (L3/L4), and restrict the ALB SG to CloudFront only. Reading from another account requires **all four places: key policy, IAM policy, bucket policy, and SCP**, and in the key policy you allow `kms:Decrypt` to the Lambda execution role in the development account. Detection and recording use GuardDuty / Config / CloudTrail, with results collected in Security Hub.
- **A2**: The wrong ones are the three: **①, ②, and ③**. ① **Peering → Transit Gateway**: VPC peering has no transitivity, and connecting all 50 VPCs requires 50×49/2 = 1,225 peerings, which breaks down operationally. With Transit Gateway, each VPC attaches to the hub with just one connection, and spokes connect to each other via the hub. ② **Aurora → DynamoDB**: With Aurora, a single writer tends to become the ceiling, and 100,000 writes per second will hit that ceiling. Distribute partitions with DynamoDB, and make the partition key a value that spreads writes. ③ **Lambda → ECS (Fargate)**: A batch that takes 30 minutes exceeds Lambda's 15-minute wall, so it does not fit. Run long batches on ECS (Fargate). ④ and ⑤ are correct. ④ splits WAF as L7 and Shield as L3/L4, and restricts the ALB SG to CloudFront only. ⑤ writes all four places: key policy, IAM policy, bucket policy, and SCP. When the exam asks you to "choose the wrong places," do not be misled by the correct places; judge each place right or wrong first, and then count.
- **A3**: Choose **DynamoDB global tables**. Because you want to write from all three Regions, with the single-writer Aurora Global Database, writes converge on the primary Region and write latency from distant Regions becomes large. With global tables, you can read and write from any Region, and users can write to the nearest Region. The cost is consistency: by default it is eventual consistency, and conflicting writes are resolved last-writer-wins. For an access pattern like a user profile, "fetched one at a time by key," it also fits the shape of DynamoDB. Aurora Global Database is the option when writes converge in one Region (low-latency reads from other Regions + DR). For the popular product page, **place ElastiCache in front**. Product information changes only a few times a day, so if you set the TTL to, for example, a few minutes to one hour, most reads can be served from cache. The risk of stale values is that during the TTL, old product information (price, inventory) is displayed. The management methods are: ① set a fairly short TTL to bound how long stale values are visible, and ② invalidate (or overwrite) the cache when product information is updated so that new values appear right after the update — either one, or both.

## 4. Weekend Plan (12/12–13, 3–4 hours) and Reflection Memo (remaining time)

- **Saturday (12/12)**: ① Recite the Week 2–4 checkpoints (the three kickoff questions) out loud without looking at the answers (use the self-scoring table in §2). ② Check the topics you could not say against today's table in §1 and the Day 1–4 sheets, and write them into the weakness memo. ③ If you have time, build one small integrated configuration of VPC + PrivateLink + KMS-encrypted S3 and check connectivity, encryption, and detection. Before starting, do not forget to check the budget alert (`week1-hands-on-budget-setup.md`), and when finished, delete the resources you created and check in Cost Explorer.
- **Sunday (12/13)**: ① Re-solve the 10 diagnostic questions and compute the accuracy rate by domain (Domain ① is Q1 and Q2, Domain ② is Q3 and Q4, Domain ③ is Q5 and Q6, Domain ④ is Q7 and Q8, Domain ⑤ is Q9 and Q10). ② Place it next to today's self-scoring, and make the overlapping weaknesses the top priority for Week 6. ③ If you have records from the Week 4 weekend hands-on (12/5–6) (time taken and where you got stuck), put them to use in the weekend reflection.
- Write today's three-line summary in your own words (example: "The order in which you ask decides the answer / Split, ask in order, and assemble / What you could not say is the material for Week 6").
- Next week (from 12/14) is Week 6, entering Domains ⑤④③ + generative AI (Bedrock). The weakness memo made over the Week 5 weekend (topics in Domains ①② that remain vague) becomes the starting point for strengthening from Week 6 onward. The campaign watch has its next check on Monday (12/14) at 10:09, and notifies only if a new campaign covering SAP is found.

## Related

- Weekly plan: `week5-kickoff.md` (Fri 12/11 is the Domains ①② wrap-up; the weekend is oral recitation of the checkpoints and re-solving the 10 diagnostic questions)
- Day 1 sheet: `week5-day1-multi-account-network.md` (integrated design of multi-account + networking, the decision axis of separation and sharing)
- Day 2 sheet: `week5-day2-data-architecture-decisions.md` (data architecture decisions, "ask about the access pattern first")
- Day 3 sheet: `week5-day3-compute-architecture-decisions.md` (compute architecture decisions, "ask about the shape of execution first")
- Day 4 sheet: `week5-day4-defense-in-depth.md` (defense in depth, the six layers from entry point to data, permissions are the intersection)
- Diagnostic test: `week1-diagnostic.md` (10 questions, by domain: ①Q1-2, ②Q3-4, ③Q5-6, ④Q7-8, ⑤Q9-10)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (recheck in the official guide at booking). Exam fee 300 USD; the SAA 50% voucher expiry is unreported. The diagnostic domain scores are also unreported, so we are proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
