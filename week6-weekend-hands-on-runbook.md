<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 週末ハンズオン・ランブック（土 12/19・日 12/20）

作成日：2026-12-16（水）／対象：第6週（12/14〜20）分野⑤運用上の優秀性とオートメーションの週末ハンズオン
所要：週末合計 3〜4時間（土 90〜120分・日 60〜90分目安）。Day 5 の「制御付き自動化の5点セット」を、単一アカウントの小さな範囲で実際に1本通す検証編で、新しい解説は含まない。
前提：SAA 取得済み・実務経験少なめの方向けに、手順と「確認すべき結果」を先に書いてある。詰まった点と所要時間はメモしておく（後で効く記録になる）。

今回の題材は「どこにも付いていないテスト用セキュリティグループ（SG）に、わざと無制限の SSH 許可（ポート22を `0.0.0.0/0` に開放）を入れて検出し、SSM Automation runbook でそのルールだけを取り消し、証跡を3層で追う」である。SG は何にもアタッチしないので、実リソースは一切公開されない。ここが安全設計の要である。

```
未アタッチのテストSG（タグ sap-week6-lab、SSHを0.0.0.0/0に開放）
  → AWS Config マネージドルール restricted-ssh が NON_COMPLIANT を出す（検出）
  → SSM Automation runbook が現状を再確認し、そのルールだけを取り消す（自動修復）
  → Config が COMPLIANT に戻る／CloudTrail と Automation 実行記録に残る（証跡）
```

Day 5 の5点セットが今回どこに入るか、先に表で押さえておく。

| 5点セット | 今回の入れ場所 |
| --- | --- |
| blast radius制限 | 対象はタグ `sap-week6-lab` の付いた SG 1つだけ。runbook は実行時にタグと SG ID を再確認し、無制限 SSH ルール以外は触らない |
| サーキットブレーカー | 日曜の設計演習：修復直後に同じルールが何度も戻るなら、直し続けず止めて通知する |
| バックオフ／冪等性 | runbook は最初に現状を読み、既に直っていれば何もせず成功で終わる（no-op）。再実行しても結果が変わらない |
| 承認ステップ | 日曜に `aws:approve` を挟む破壊的バリアントを検討する。今回の「ルール取消」は可逆・狭範囲なので承認なしが妥当、という判断も含めて確認する |
| 証跡 | CloudTrail（誰がどの API を呼んだか）＋ Automation 実行記録（入力・ステップ・結果）＋ Config の準拠遷移（直った裏付け）の3層 |

## 始める前の確認（両日共通・10分）

- [ ] 予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`：月額コスト予算、実績 50%／80%／100%＋予測 100%、通知メールの承認済みか）。Budgets は通知のみで課金を止めない。Config と SSM Automation は利用量に応じて少額の課金が発生し得るため、正確な単価を暗記せず、開始前に料金ページと予算アラートで確認する。
- [ ] 使うのはテスト用のアカウント（単一アカウントで完結する）。ふだん使いのアカウントと混ぜない。root ユーザーでの日常作業はしない。実データは一切置かない。
- [ ] リージョンを1つ決めて統一する（例：東京 ap-northeast-1）。Config・SG・runbook・EventBridge はすべて同じリージョンで作る。リージョンをまたぐと「検出されない」「イベントが来ない」の切り分けが難しくなる。
- [ ] 作るものすべてにタグ `sap-week6-lab`（キー `Purpose`、値 `sap-week6-lab` など、決めた形で統一）を付ける。片付けと blast radius の判定はこのタグが頼りになる。
- [ ] **ラボ用 SG は絶対に何にもアタッチしない。** EC2・ENI・ロードバランサー等に付けた瞬間、無制限 SSH が実在の公開になる。アタッチされていないことが今回の安全条件である。
- [ ] Config のレコーダーが既に有効か確認する。有効なら記録対象にセキュリティグループが含まれているかを見る。無効な場合の判断は土曜の手順2で扱う（コストと代替案を比べてから決める）。

## 土曜 12/19：違反を作って検出し、runbook で直して証跡を追う（90〜120分）

目的：「検出→自動修復→証跡」の1本を、承認なしで自動実行してよい条件（可逆・狭範囲・既知パターン）のもとで通す。日曜に制御（承認・サーキットブレーカー・イベント駆動）を足す前に、まず素の1本が冪等に動くことを切り分けておく。

### 手順

1. テスト用 SG を作る。既存 VPC（デフォルト VPC でよい）に、名前は例として `sap-week6-lab-sg`、説明にもラボ用と明記し、タグ `sap-week6-lab` を付ける。インバウンドルールに SSH（TCP 22）をソース `0.0.0.0/0` で1つだけ追加する。**何にもアタッチしない**ことを作成直後にもう一度確認する（アタッチ先が空であること）。
2. Config で検出させる。マネージドルール `restricted-ssh`（無制限の SSH アクセスを許可する SG を非準拠とするルール）を追加する。
   - レコーダーが既に有効な場合：記録対象にセキュリティグループが含まれているか確認し、ルールを追加して評価を待つ。
   - レコーダーが無効な場合：ここで一度止まって判断する。Config は記録する設定項目とルール評価の件数に応じて課金されるため、レコーダーを有効化するなら記録対象をセキュリティグループなど必要な種別だけに絞り、週末の終わりに無効化（または残すならコスト確認）までをセットで考える。課金を避けたい場合は無理に有効化せず、**手動チェックにフォールバック**する：SG のインバウンドルールを目視（または CLI の describe）で確認し、「無制限 SSH がある＝非準拠相当」と記録して手順3へ進む。検出の層が手動でも、修復と証跡の演習は成立する。どちらを選んだかと理由をメモする（これ自体がコストと統治の判断練習である）。
   - Config の評価は即時ではない。ルール追加・SG 作成から結果が出るまで時間がかかることがあるので、設定を何度も変えずに待つ。
3. SSM Automation のカスタム runbook（ドキュメント）を作る。マネージドの修復ドキュメント名を当てにせず、自分のドキュメントとして概念を組み立てるのが今回の狙いである。入力パラメータは対象 SG ID（と、実行用 IAM ロール `AutomationAssumeRole`）とし、ステップは次の順にする。
   - ステップ1（現状の再確認＝冪等性の要）：`aws:executeScript`（Python）等で対象 SG を describe し、(a) タグ `sap-week6-lab` が付いているか、(b) 無制限 SSH ルール（TCP でポート22を含む範囲を `0.0.0.0/0` または `::/0` に開放）が現に存在するか、を読み取る。タグがなければ失敗で止まる（blast radius 外を触らない）。ルールが既になければ「既に修復済み」として何もせず成功で終わる（no-op success）。
   - ステップ2（修復）：ルールがある場合だけ、その無制限 SSH ルール1件を取り消す（`RevokeSecurityGroupIngress` 相当）。他のルール・他の SG には触れない。
   - ステップ3（結果の出力）：何をしたか（取り消した／既に無かった）を出力に残す。これが実行記録と合わせて証跡になる。
   - 実行用 IAM ロールは最小権限にする：対象 SG の読み取り（describe 系）と ingress ルールの取り消しに必要な許可だけを与え、管理者権限は付けない。タグと SG ID の再確認はスクリプト側でも行い、「IAM の許可」と「runbook の前提チェック」の二重で範囲を絞る。
4. runbook を実行する。Automation の実行記録（execution）が作られ、ステップごとの入力・出力・成否が残ることを確認する。実行後、SG のインバウンドルールから無制限 SSH が消えていることをコンソール（または describe）で確認する。
5. 冪等性をわざと確かめる：同じ runbook をもう一度実行する。2回目はステップ1で「ルールなし」と判定し、何も変更せず成功で終わるはずである。エラーで落ちるなら、それは冪等でない設計であり、イベントの重複配信で障害を増幅する側に回る（Day 5）。直し方もメモする。
6. 証跡を3層で追う。
   - Config：評価が COMPLIANT に戻るか確認する（遷移にも時間がかかることがある。手動フォールバックの場合は、ルールが消えたことを目視／describe で再確認し、記録に残す）。
   - CloudTrail：イベント履歴（追加設定なしで直近90日分を検索できる）で `RevokeSecurityGroupIngress` を探し、呼び出し元が runbook の実行用ロールであること、時刻と対象 SG が一致することを確認する。土曜の SG 作成（`CreateSecurityGroup`、ルール追加）も同じ履歴で追える。
   - Automation 実行記録：どの runbook が、どの入力（SG ID）で、どのステップまで進み、結果がどうだったかを後から読めることを確認する。2回目の no-op 実行も記録として残る。

### 確認すること（期待する結果）

- [ ] ラボ用 SG は作成から最後まで何にもアタッチされていない。
- [ ] Config が有効なら、無制限 SSH のある状態で NON_COMPLIANT、修復後に COMPLIANT になる（手動フォールバックなら、その判定と根拠がメモに残っている）。
- [ ] runbook の1回目の実行で無制限 SSH ルールだけが消え、他の設定は変わっていない。
- [ ] runbook の2回目の実行は、何も変更せず成功で終わる（冪等）。
- [ ] CloudTrail のイベント履歴で、取り消し API の呼び出し元ロールと時刻が分かる。
- [ ] Automation の実行記録で、入力・ステップ・結果を後から再現できる。
- [ ] 言葉で言える：なぜこの修復は承認なしで自動実行してよいのか（可逆・影響範囲が狭い・既知パターン、の3条件）。

### 一番の落とし穴

- **ラボ用 SG をアタッチしてしまうこと。** 今回の安全は「未アタッチ」だけに支えられている。既存リソースの SG を間違えて編集する、ラボ用 SG を何かに付ける、といった取り違えが一番の事故である。名前とタグで区別し、編集前に SG ID とタグを声に出して確認する。
- **Config の評価はすぐに出ない。** ルール追加直後や修復直後に結果が変わらなくても、設定をいじり回さず待つ。「検出が遅い」こと自体が、検出→修復の所要時間を設計するときの前提になる。
- **レコーダーを広く有効化するとコストが膨らむ。** 頻繁に変わるリソース種別まで記録対象に入れると、設定項目の件数が増える。必要な種別だけに絞り、終わったら無効化するか残すコストを確認する。正確な単価は料金ページで確認し、暗記した数字で判断しない。
- **冪等でない runbook は、リトライと重複イベントで増幅する。** 「取り消すルールがない」状態をエラーにする設計は、2回目の実行や重複した検出イベントで失敗を量産する。現状を先に読み、既に直っていれば no-op 成功、が型である。
- **runbook の実行ロールに広い権限を付けない。** 自動化のロールは「機械が本番を触る権限」そのものである。必要な API だけに絞り、タグ／ID の前提チェックと合わせる。証跡で「どのロールが何をしたか」を言えることも含めて設計する。
- うまくいかない場合の切り分け：① 対象は本当にタグ付きラボ用 SG か（ID の取り違え） ② Config レコーダーは有効で、記録対象に SG が入っているか ③ runbook の実行ロールの許可は足りているか（不足なら実行記録のステップエラーに残る） ④ CloudTrail のイベント履歴の期間（90日）とリージョンは合っているか。1つずつ確認し、まとめて直さない。

### 土曜の片付け

- [ ] ラボ用 SG・Config ルール・runbook・実行用 IAM ロールは残す（日曜に使う）。ただし無制限 SSH ルールは修復済み（消えた状態）で一晩置く。違反状態のまま放置しない。
- [ ] SG が未アタッチのままであることを最後に確認する。
- [ ] 詰まった点、Config を有効化したか手動フォールバックにしたかとその理由、所要時間をメモする。

## 日曜 12/20：制御を足す — 承認・サーキットブレーカー・イベント駆動（60〜90分）

目的：土曜の素の1本に、Day 5 の残りの制御を足す。承認ステップは実際に挟んでみて「いつ要るか」を体感し、サーキットブレーカーとバックオフは設計演習として言語化し、EventBridge 配線は任意で試す。最後に全部片付ける。

### 手順

1. 承認バリアントを検討し、可能なら試す。runbook の修復ステップの前に `aws:approve` ステップを挟む版を作る（承認者・必要承認数・タイムアウトを指定し、承認されなければ修復に進まない）。無制限 SSH ルールをラボ用 SG に戻してから実行し、承認待ちで止まること、承認して初めて取り消しが走ること、承認者と時刻が実行記録に残ることを確認する。時間がなければ実装はせず、「SG 自体の削除」「本番 SG のルール変更」「権限の剥奪」のような破壊的・不可逆な操作なら承認を挟み、今回のルール取消（可逆・狭範囲）は承認なし、という線引きを言葉で書く。どちらでも、判断軸は「戻せるか」「影響範囲は狭いか」「前提は確かか」の3つである。
2. サーキットブレーカー／バックオフの設計演習（紙の上でよい）。シナリオ：誰か（または別の自動化）が、修復の直後に無制限 SSH ルールを何度も戻し続ける。検出→修復が高速で回り続けると何が起きるか（API 呼び出しの浪費、証跡の洪水、本当の原因の隠蔽、場合によっては他の変更との競合）を書き、そのうえで止め方を設計する。
   - サーキットブレーカー：短時間の修復回数が閾値を超えたら自動修復を止め、人へ通知して原因（戻している主体）を調べる側に切り替える。閾値と観測窓（例：何分で何回）を具体的に書く。
   - バックオフ：リトライ間隔を指数的に空け、ジッターを入れる。ただし今回のように「相手が戻し続ける」場合は、バックオフだけでは止まらず、ブレーカーと通知が要る、という区別を書く。
   - 冪等性との関係：土曜の no-op 設計があるから、重複イベント自体は無害である。危険なのは「状態が実際に往復している」場合であり、検出信号の質（Day 4）と合わせて考える。
3. 任意：EventBridge で検出から修復へ自動でつなぐ。Config を有効化した場合のみ。Config ルールの準拠状態変化（非準拠になったこと）をイベントとして受け、対象を今回のルール名とラボ用 SG のリソース ID に絞ったイベントパターンで runbook 実行へつなぐ構成を、コンソールで確認しながら組む（ターゲット側の IAM ロールも最小権限にする）。パターンを広くすると無関係な非準拠で runbook が走るため、スコープの絞り込みが blast radius 制限そのものである。配線できたら、ラボ用 SG に無制限 SSH を戻し、手を触れずに検出→修復→証跡が回るか観察する。配線が難しければ、イベントパターンの条件と必要なロールをメモに書くところまででよい（無理に完成させない）。手動フォールバックを選んだ場合はこの手順を飛ばし、「検出が手動だと自動修復の起動条件にならない」ことをメモする。
4. 通しで振り返る。土曜・日曜の証跡（Config の遷移、Automation 実行記録、CloudTrail）を並べ、「検出→修復→確認」の1本を後から再現できるか確認する。再現できない部分があれば、それが証跡設計の不足である。

### 確認すること（期待する結果）

- [ ] 承認バリアントを試した場合：承認前に修復が走らず、承認者と時刻が実行記録に残る。試さなかった場合：承認を挟む操作と挟まない操作の線引きが3つの判断軸で書けている。
- [ ] サーキットブレーカーの閾値と観測窓、止まった後の通知先と人の動きが具体的に書けている。
- [ ] バックオフで止まる問題と、ブレーカーでなければ止まらない問題を区別して言える。
- [ ] EventBridge を配線した場合：イベントパターンが今回のルールとラボ用 SG に絞られており、無関係な変更で runbook が走らない。配線しなかった場合：必要なパターン条件とロールがメモに書けている。
- [ ] 言葉で言える：検出の質が自動化の安全条件であること（原因候補ではなく、あるべき姿からの逸脱を起動条件にすること）。

### 一番の落とし穴

- **承認を全部に挟むと自動化の意味が消え、全部外すと破壊的操作が無防備になる。** 線引きは操作の性質（可逆性・影響範囲・前提の確かさ）で決め、「自動化だから承認なし」と一律にしない。
- **サーキットブレーカーのない自動修復は、誤検出と往復状態で障害を広げる。** 「直らないなら止まって人を呼ぶ」が設計に入っていない自動化は、本番を触らせてはいけない（チェックポイント3の核心）。
- **EventBridge のパターンが広すぎると blast radius が崩れる。** 対象ルール・対象リソースに絞らない配線は、想定外の非準拠で修復を走らせる。配線したら、無関係な変更で走らないことも確認する。
- **承認待ち・実行中・イベント待ちのまま放置しない。** 承認ステップにはタイムアウトを持たせ、週末の終わりに中途半端な実行が残っていないことを確認する。
- うまくいかない場合の切り分け：① 承認ステップの承認者指定とタイムアウトは正しいか ② EventBridge のパターンは今回のルール名・リソース ID に一致しているか、リージョンは同じか ③ ターゲット側ロールの許可は足りているか ④ Config の評価自体が出ているか（土曜と同じく、待つことも切り分けの一部）。1つずつ確認し、まとめて直さない。

### 日曜の片付け（忘れずに）

- [ ] 実行中・承認待ちの Automation 実行が残っていないことを確認する（あればキャンセル／却下して終わらせる）。
- [ ] EventBridge ルールを作った場合は削除する（先に無効化してからでもよいが、残さない）。
- [ ] ラボ用 SG を削除する（未アタッチであることを確認してから。無制限 SSH ルールが戻った状態でも、SG ごと消せば違反は残らない）。
- [ ] Config ルール `restricted-ssh` を削除する。レコーダーを今回のために有効化した場合は無効化する。もともと有効だった場合は、記録対象が意図せず広がっていないか確認し、残すならコストを確認する。
- [ ] SSM Automation のカスタム runbook（ドキュメント）を削除する。承認バリアントを作った場合はそちらも。
- [ ] 実行用 IAM ロール（runbook 用、EventBridge ターゲット用）を削除する。ポリシーがアタッチされたままだと削除できないので、先にデタッチする。
- [ ] タグ `sap-week6-lab` の付いたリソースが残っていないか、タグ検索や各コンソールで最後に確認する。
- [ ] Cost Explorer で当月の実績を1回確認する（Config／SSM の少額課金がどう出るかを見る。反映には遅れがある）。
- [ ] 予算アラートのチェックリストで確認する（`week1-hands-on-budget-setup.md`）。

## 週末の自己採点（答えは作らない・キックオフのチェックポイント）

1. 50のアカウントに同じベースライン（暗号化・ログ・タグ）を配りたい。CloudFormation StackSetsと各アカウントへの個別デプロイのどちらを選び、driftが起きたらどう検出・是正するか。SCPとの役割分担も含めて説明せよ。
2. 本番デプロイでblue/green、canary、rollingのどれを選ぶか。ロールバックの速さ、コスト、検証範囲の観点で使い分けと、自動ロールバックの発火条件（どのメトリクスを何分見るか）を説明せよ。
3. 「検出したら自動で直す」仕組みが暴走して障害を広げるシナリオを1つ挙げ、サーキットブレーカー・バックオフ・blast radius制限・承認ステップのどれをどこに入れれば止められるか説明せよ。

自己採点は○／△／×で付け、曖昧だった論点を弱点メモに1行ずつ残す。特にチェックポイント3は、今回のハンズオン（往復シナリオ、承認の線引き、タグによる blast radius 制限）を材料に口頭で再現する。

## 関連

- 週次プラン：`week6-kickoff.md`（週末ハンズオンの概要、チェックポイント3問）
- Day 1 シート：`week6-day1-iac-decisions.md`（あるべき姿の配布、StackSets と drift 検出。チェックポイント1問目の材料）
- Day 4 シート：`week6-day4-observability.md`（検出の質、SLO とアラーム。自動修復の起動条件の前提）
- Day 5 シート：`week6-day5-operations-automation.md`（制御付き自動化の5点セット、SSM Automation runbook、証跡の3層。今回の設計図）
- 第4週 Day 4 シート：`week4-day4-detection-audit.md`（CloudTrail／Config の役割分担。「行動」と「状態」の区別）
- 前回のランブック：`week4-weekend-hands-on-runbook.md`（進め方の型。開始前の予算アラート確認と、終了後の削除チェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Weekend Hands-on Runbook (Sat 12/19 and Sun 12/20)

Created: 2026-12-16 (Wed) / Scope: the weekend hands-on for Week 6 (12/14-20), Domain 5, Operational Excellence and Automation
Time required: 3-4 hours in total over the weekend (about 90-120 minutes on Saturday and 60-90 minutes on Sunday). This is the verification companion that runs Day 5's "five-piece set of controlled automation" as one real thread on a small, single-account scope, and contains no new explanations.
Prerequisites: Written for someone who has passed SAA but has limited hands-on experience, with the steps and the "results to verify" stated up front. Make a note of where you got stuck and how long things took (it will be a useful record later).

This week's subject is: "put an intentionally unrestricted SSH permission (port 22 open to `0.0.0.0/0`) on a test security group (SG) that is attached to nothing, detect it, use an SSM Automation runbook to revoke only that rule, and trace the audit trail in three layers." Because the SG is attached to nothing, no real resource is exposed at all. That is the key to the safety design.

```
Unattached test SG (tagged sap-week6-lab, SSH open to 0.0.0.0/0)
  -> The AWS Config managed rule restricted-ssh reports NON_COMPLIANT (detection)
  -> An SSM Automation runbook re-checks the current state and revokes only that rule (auto-remediation)
  -> Config returns to COMPLIANT / records remain in CloudTrail and the Automation execution record (audit trail)
```

First, pin down where Day 5's five-piece set goes this time, in a table.

| Five-piece set | Where it goes this time |
| --- | --- |
| Blast radius limits | The target is exactly one SG tagged `sap-week6-lab`. At run time the runbook re-checks the tag and the SG ID, and touches nothing except the unrestricted SSH rule |
| Circuit breaker | Sunday's design exercise: if the same rule keeps coming back right after remediation, stop fixing it and notify instead of looping |
| Backoff / idempotency | The runbook first reads the current state; if it is already fixed, it does nothing and ends in success (no-op). Re-running it does not change the result |
| Approval step | On Sunday, consider a destructive variant with an `aws:approve` step inserted. This includes confirming the judgment that this week's "revoke the rule" is reversible and narrow in scope, so no approval is appropriate |
| Audit trail | Three layers: CloudTrail (who called which API) + the Automation execution record (input, steps, result) + Config's compliance transition (evidence that it was fixed) |

## Pre-start checks (common to both days, 10 minutes)

- [ ] Confirm that the budget alert is active (`week1-hands-on-budget-setup.md`: monthly cost budget, actuals at 50% / 80% / 100% plus forecast at 100%, and whether the notification email has been confirmed). Budgets only notifies; it does not stop billing. Config and SSM Automation can incur small charges depending on usage, so do not rely on memorized unit prices; check the pricing pages and the budget alert before starting.
- [ ] Use a test account (everything fits in a single account). Do not mix it with your everyday account. Do not do day-to-day work as the root user. Do not put any real data anywhere.
- [ ] Pick one Region and use it consistently (for example, Tokyo, ap-northeast-1). Create Config, the SG, the runbook, and EventBridge all in the same Region. Spanning Regions makes "not detected" and "the event never arrives" hard to troubleshoot.
- [ ] Tag everything you create with `sap-week6-lab` (for example, key `Purpose`, value `sap-week6-lab`; settle on one form and use it consistently). Cleanup and the blast radius decision both depend on this tag.
- [ ] **Never attach the lab SG to anything.** The moment it is attached to an EC2 instance, an ENI, a load balancer, or anything else, the unrestricted SSH becomes a real exposure. Being unattached is this exercise's safety condition.
- [ ] Check whether the Config recorder is already enabled. If it is, check whether security groups are included in the recorded scope. If it is not, the decision is handled in Saturday step 2 (compare the cost and the fallback before deciding).

## Saturday 12/19: Create a violation, detect it, fix it with a runbook, and trace the audit trail (90-120 minutes)

Purpose: Run one thread of "detect → auto-remediate → audit trail" under the conditions where automatic execution without approval is acceptable (reversible, narrow scope, known pattern). Before adding controls on Sunday (approval, circuit breaker, event-driven triggering), isolate and verify that the plain thread works idempotently.

### Steps

1. Create the test SG. In an existing VPC (the default VPC is fine), name it for example `sap-week6-lab-sg`, state clearly in the description that it is for the lab, and tag it `sap-week6-lab`. Add exactly one inbound rule: SSH (TCP 22) from source `0.0.0.0/0`. Immediately after creating it, confirm once more that it is **attached to nothing** (the attachment list is empty).
2. Have Config detect it. Add the managed rule `restricted-ssh` (the rule that marks an SG allowing unrestricted SSH access as noncompliant).
   - If the recorder is already enabled: confirm that security groups are included in the recorded scope, add the rule, and wait for the evaluation.
   - If the recorder is not enabled: stop here and decide. Config is billed according to the number of configuration items recorded and rule evaluations, so if you enable the recorder, narrow the recorded scope to only the resource types you need, such as security groups, and treat disabling it at the end of the weekend (or checking the cost if you keep it) as part of the package. If you want to avoid the charge, do not force it on; **fall back to a manual check**: inspect the SG's inbound rules visually (or with a CLI describe), record "unrestricted SSH present = equivalent to noncompliant," and move on to step 3. Even if the detection layer is manual, the remediation and audit-trail exercise still works. Note which you chose and why (this itself is practice in cost and governance judgment).
   - Config evaluation is not instant. It can take time after adding the rule or creating the SG for results to appear, so wait without repeatedly changing the configuration.
3. Create a custom SSM Automation runbook (document). The point this time is to assemble the concept as your own document, not to rely on a managed remediation document name. The input parameters are the target SG ID (and the execution IAM role, `AutomationAssumeRole`), and the steps go in this order.
   - Step 1 (re-check the current state = the key to idempotency): use `aws:executeScript` (Python) or similar to describe the target SG and read (a) whether the tag `sap-week6-lab` is present, and (b) whether an unrestricted SSH rule (a TCP range including port 22, open to `0.0.0.0/0` or `::/0`) actually exists right now. If the tag is missing, fail and stop (do not touch anything outside the blast radius). If the rule is already gone, end in success having done nothing, as "already remediated" (no-op success).
   - Step 2 (remediation): only if the rule exists, revoke that one unrestricted SSH rule (the equivalent of `RevokeSecurityGroupIngress`). Touch no other rules and no other SGs.
   - Step 3 (output the result): leave in the output what was done (revoked / already absent). Together with the execution record, this becomes the audit trail.
   - Make the execution IAM role least-privilege: grant only the permissions needed to read the target SG (describe-type actions) and to revoke the ingress rule; do not attach administrator access. Also perform the tag and SG ID re-check on the script side, so the scope is narrowed twice over, by "the IAM permissions" and by "the runbook's precondition checks."
4. Run the runbook. Confirm that an Automation execution record is created and that the input, output, and success/failure of each step remain. After the run, confirm in the console (or with describe) that the unrestricted SSH rule has disappeared from the SG's inbound rules.
5. Deliberately verify idempotency: run the same runbook again. The second run should judge "no rule" at step 1 and end in success without changing anything. If it falls over with an error, that is a non-idempotent design, and it belongs on the side that amplifies an outage under duplicate event delivery (Day 5). Note how you would fix it, too.
6. Trace the audit trail in three layers.
   - Config: confirm that the evaluation returns to COMPLIANT (the transition can also take time. If you used the manual fallback, re-confirm visually or with describe that the rule is gone, and leave it in your notes).
   - CloudTrail: in the event history (searchable for the last 90 days with no additional setup), look for `RevokeSecurityGroupIngress` and confirm that the caller is the runbook's execution role and that the time and target SG match. Saturday's SG creation (`CreateSecurityGroup`, adding the rule) can be traced in the same history.
   - Automation execution record: confirm that you can read afterwards which runbook ran, with what input (the SG ID), how far through the steps it got, and what the result was. The second, no-op execution also remains as a record.

### What to verify (expected results)

- [ ] The lab SG is attached to nothing from creation to the end.
- [ ] If Config is enabled, it shows NON_COMPLIANT while the unrestricted SSH is present and COMPLIANT after remediation (if you used the manual fallback, that judgment and its basis remain in your notes).
- [ ] The first runbook execution removes only the unrestricted SSH rule, and nothing else changes.
- [ ] The second runbook execution ends in success without changing anything (idempotent).
- [ ] In the CloudTrail event history, you can see the caller role and time of the revoke API call.
- [ ] In the Automation execution record, you can replay the input, steps, and result afterwards.
- [ ] You can say it in words: why this remediation may run automatically without approval (the three conditions: reversible, narrow blast radius, known pattern).

### The biggest pitfalls

- **Attaching the lab SG to something.** This exercise's safety rests entirely on "unattached." Editing an existing resource's SG by mistake, or attaching the lab SG to something, is the number one accident. Distinguish it by name and tag, and read the SG ID and tag out loud before editing.
- **Config evaluation does not appear right away.** Even if the result does not change immediately after adding the rule or right after remediation, wait without fiddling with the configuration. "Detection is slow" is itself a premise when designing the time from detection to remediation.
- **Enabling the recorder broadly inflates cost.** If frequently changing resource types are included in the recorded scope, the number of configuration items grows. Narrow it to only the types you need, and when finished, disable it or check the cost of keeping it. Check exact unit prices on the pricing pages; do not decide based on memorized numbers.
- **A non-idempotent runbook amplifies under retries and duplicate events.** A design that treats "there is no rule to revoke" as an error mass-produces failures on the second run or on a duplicated detection event. The pattern is: read the current state first, and if it is already fixed, no-op success.
- **Do not give the runbook's execution role broad permissions.** An automation role is, in itself, "the permission for a machine to touch production." Narrow it to only the APIs needed, and combine it with the tag/ID precondition checks. Design it so that the audit trail can also state "which role did what."
- Troubleshooting when it does not work: (1) Is the target really the tagged lab SG (an ID mix-up)? (2) Is the Config recorder enabled, and are SGs in its recorded scope? (3) Are the runbook execution role's permissions sufficient (if not, it remains as a step error in the execution record)? (4) Do the CloudTrail event history period (90 days) and Region match? Check one at a time; do not fix everything at once.

### Saturday wrap-up

- [ ] Keep the lab SG, the Config rule, the runbook, and the execution IAM role (you will use them on Sunday). However, leave the unrestricted SSH rule remediated (in the removed state) overnight. Do not leave it sitting in the violating state.
- [ ] Confirm at the end that the SG is still unattached.
- [ ] Note where you got stuck, whether you enabled Config or used the manual fallback and why, and how long it took.

## Sunday 12/20: Add the controls — approval, circuit breaker, event-driven triggering (60-90 minutes)

Purpose: Add Day 5's remaining controls to Saturday's plain thread. Actually insert the approval step and feel "when it is needed," put the circuit breaker and backoff into words as a design exercise, and optionally try the EventBridge wiring. Then clean everything up at the end.

### Steps

1. Consider the approval variant, and try it if you can. Create a version of the runbook with an `aws:approve` step inserted before the remediation step (specify the approvers, the number of approvals required, and a timeout, so that without approval it does not proceed to remediation). Put the unrestricted SSH rule back on the lab SG, run it, and confirm that it stops waiting for approval, that the revoke runs only after you approve, and that the approver and time remain in the execution record. If time is short, skip the implementation and write out the line-drawing in words: insert approval for destructive, irreversible operations such as "deleting the SG itself," "changing a production SG's rules," or "revoking permissions," and no approval for this week's rule revoke (reversible, narrow scope). Either way, the decision axes are the three: "can it be undone," "is the blast radius narrow," and "is the premise certain."
2. Circuit breaker / backoff design exercise (on paper is fine). Scenario: someone (or another automation) keeps putting the unrestricted SSH rule back immediately after each remediation. Write down what happens if detect → remediate keeps cycling at high speed (wasted API calls, a flood of audit records, hiding the real cause, and possibly contention with other changes), then design how to stop it.
   - Circuit breaker: if the number of remediations in a short window exceeds a threshold, stop the auto-remediation, notify a human, and switch to investigating the cause (the actor putting it back). Write the threshold and observation window concretely (for example, how many times in how many minutes).
   - Backoff: space out retry intervals exponentially and add jitter. But write down the distinction that in a case like this one, where "the other side keeps putting it back," backoff alone does not stop it; a breaker and notification are needed.
   - Relationship to idempotency: because Saturday's no-op design exists, duplicate events themselves are harmless. The danger is when "the state is actually oscillating," which you consider together with the quality of the detection signal (Day 4).
3. Optional: connect detection to remediation automatically with EventBridge. Only if you enabled Config. Assemble, while checking in the console, a configuration that receives the Config rule's compliance-state change (becoming noncompliant) as an event and connects it to a runbook execution through an event pattern narrowed to this week's rule name and the lab SG's resource ID (make the target-side IAM role least-privilege as well). If the pattern is broad, the runbook runs on unrelated noncompliance, so narrowing the scope is itself the blast radius limit. If you get it wired, put the unrestricted SSH back on the lab SG and observe whether detect → remediate → audit trail cycles without you touching it. If the wiring is difficult, writing the event pattern conditions and the required role in your notes is enough (do not force it to completion). If you chose the manual fallback, skip this step and note that "if detection is manual, it cannot serve as the trigger condition for auto-remediation."
4. Review the whole thread. Line up Saturday's and Sunday's audit trail (the Config transitions, the Automation execution records, CloudTrail) and confirm whether one thread of "detect → remediate → confirm" can be replayed afterwards. If any part cannot be replayed, that is a gap in the audit-trail design.

### What to verify (expected results)

- [ ] If you tried the approval variant: remediation does not run before approval, and the approver and time remain in the execution record. If you did not try it: the line between operations that get approval and those that do not is written using the three decision axes.
- [ ] The circuit breaker threshold and observation window, and who is notified and what the human does after it stops, are written concretely.
- [ ] You can distinguish, in words, problems that backoff stops from problems that only a breaker stops.
- [ ] If you wired EventBridge: the event pattern is narrowed to this week's rule and the lab SG, and the runbook does not run on unrelated changes. If you did not wire it: the required pattern conditions and role are written in your notes.
- [ ] You can say it in words: the quality of detection is a safety condition for automation (use deviation from the desired state, not a candidate cause, as the trigger condition).

### The biggest pitfalls

- **Inserting approval everywhere erases the point of automation, and removing it everywhere leaves destructive operations undefended.** Draw the line by the nature of the operation (reversibility, blast radius, certainty of the premise); do not apply a blanket "automation, so no approval."
- **Auto-remediation without a circuit breaker spreads an outage under false detection and oscillating state.** Automation whose design does not include "if it does not get fixed, stop and call a human" must not be allowed to touch production (the core of checkpoint 3).
- **An overly broad EventBridge pattern collapses the blast radius.** Wiring that is not narrowed to the target rule and target resource runs remediation on unexpected noncompliance. If you wire it, also confirm that it does not run on unrelated changes.
- **Do not leave anything sitting in approval-waiting, running, or event-waiting states.** Give the approval step a timeout, and confirm at the end of the weekend that no half-finished execution remains.
- Troubleshooting when it does not work: (1) Are the approval step's approver specification and timeout correct? (2) Does the EventBridge pattern match this week's rule name and resource ID, and is the Region the same? (3) Are the target-side role's permissions sufficient? (4) Is the Config evaluation itself appearing (as on Saturday, waiting is also part of troubleshooting)? Check one at a time; do not fix everything at once.

### Sunday wrap-up (do not forget)

- [ ] Confirm that no Automation execution remains running or waiting for approval (if any does, cancel or reject it to bring it to an end).
- [ ] If you created an EventBridge rule, delete it (disabling it first is fine, but do not leave it behind).
- [ ] Delete the lab SG (after confirming it is unattached. Even if the unrestricted SSH rule is back, deleting the whole SG leaves no violation behind).
- [ ] Delete the Config rule `restricted-ssh`. If you enabled the recorder for this exercise, disable it. If it was already enabled beforehand, confirm that the recorded scope has not widened unintentionally, and check the cost if you keep it.
- [ ] Delete the custom SSM Automation runbook (document). If you created the approval variant, that one too.
- [ ] Delete the execution IAM roles (for the runbook, and for the EventBridge target). A role cannot be deleted while policies are attached, so detach them first.
- [ ] Finally, check with a tag search or in each console that no resource tagged `sap-week6-lab` remains.
- [ ] Check the current month's actuals once in Cost Explorer (see how the small Config/SSM charges appear; there is a lag in reflection).
- [ ] Check against the budget alert checklist (`week1-hands-on-budget-setup.md`).

## Weekend self-scoring (do not create answers; the kickoff checkpoints)

1. You want to distribute the same baseline (encryption, logging, tags) to 50 accounts. Choose between CloudFormation StackSets and deploying to each account individually, and explain how you would detect and correct drift, including the division of roles with SCPs.
2. For a production deployment, choose between blue/green, canary, and rolling. Explain how to choose among them in terms of rollback speed, cost, and validation scope, plus the trigger conditions for automatic rollback (which metrics, watched for how many minutes).
3. Give one scenario where a "detect and automatically fix" mechanism runs away and spreads an outage, and explain where you would insert circuit breakers, backoff, blast radius limits, and approval steps to stop it.

Score yourself with ○ / △ / ×, and leave one line per fuzzy point in your weakness memo. For checkpoint 3 in particular, recite it out loud using this hands-on as material (the oscillating scenario, the approval line-drawing, and the tag-based blast radius limit).

## Related

- Weekly plan: `week6-kickoff.md` (overview of the weekend hands-on, the 3 checkpoint questions)
- Day 1 sheet: `week6-day1-iac-decisions.md` (distributing the desired state, StackSets and drift detection. Material for checkpoint question 1)
- Day 4 sheet: `week6-day4-observability.md` (quality of detection, SLOs and alarms. The premise for auto-remediation trigger conditions)
- Day 5 sheet: `week6-day5-operations-automation.md` (the five-piece set of controlled automation, SSM Automation runbooks, the three layers of audit trail. This exercise's blueprint)
- Week 4 Day 4 sheet: `week4-day4-detection-audit.md` (the division of roles between CloudTrail and Config. The distinction between "actions" and "state")
- Previous runbook: `week4-weekend-hands-on-runbook.md` (the format for proceeding. The pre-start budget alert check and the post-finish deletion checklist)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, the wrap-up checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
