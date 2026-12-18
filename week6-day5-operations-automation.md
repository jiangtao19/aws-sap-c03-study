<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 Day 5（金 12/18）学習シート：運用自動化 — 自動修復は「検出したら直す」ではなく、制御付き自動化である

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野⑤（運用上の優秀性とオートメーション）タスク5.4。Day 1はあるべき姿を配り、Day 2は変更を安全に届け、Day 3は入れてよい変更かを判定し、Day 4は異常をユーザー影響で検出した。今日はその検出を**自動で直す側**へつなげる回であり、第6週の締めである。判断の芯は「自動修復は『検出したら直す』ではない。blast radius（影響範囲）の制限、サーキットブレーカー、バックオフ／冪等性、承認ステップ、証跡が揃って初めて、本番を触ってよい」。週末ハンズオン（検出→自動修復→証跡）と、キックオフのチェックポイント3（自動修復の暴走をどこで止めるか）が、今日の通しシナリオそのものになる。

## 0. 復習：Day 4・Day 1・Day 3とのつなぎ（10分）

- Day 4の検出は、今日の自動化の入力である。SLOのバーンレートやConfigの非準拠（noncompliant）のように、**ユーザー影響か、あるべき姿からの逸脱か**がはっきりした信号だけが、自動修復の起動条件になる。原因候補（CPUが高い等）で自動修復を起動すると、無害な揺れに反応して本番を触り続ける仕組みになる。検出の質が、自動化の安全条件である。
- Day 1のIaCは、今日の修復の「戻り先」である。自動修復が直すのは、IaCとConfigが定義した「あるべき姿」への復帰であり、場当たり的な手作業の自動化ではない。修復内容がIaCの定義と食い違えば、次回のデプロイやdrift検出でまたズレる。だから修復の定義（runbook）自体も、コードとして管理し、レビューとバージョン管理の対象にする。
- Day 3の証跡（スキャン・署名・承認の記録）は「何を入れたか」の記録だった。今日の自動修復の証跡は「機械が本番に何をしたか」の記録である。人が触っていない変更ほど、誰の権限で・何をきっかけに・何を実行し・結果はどうだったかを後から言えることが要る。証跡のない自動化は、監査でも障害調査でも「説明できない変更」になる。

## 1. 中核の判断フレームワーク（25分）

### 1.1 制御付き自動化の5点セット：触ってよい自動化の条件

- 自動修復の危険は、修復そのものより**誤った前提で・広い範囲に・高速で・止まらずに**実行されることにある。人の手作業は遅くて範囲も狭いが、自動化はその歯止めを外す。だから自動化には、人の判断が担っていた歯止めを、仕組みとして組み戻す必要がある。それが次の5点である。
- ①**blast radius制限**：1回の実行が触れる範囲を絞る。対象をタグ・アカウント・リージョンで限定し、同時実行数とエラー許容数に上限を置き（レート制御）、まず小さな範囲で実行して結果を見てから広げる。マルチアカウントでは「全アカウント一斉」が最も危険であり、OUやアカウント単位の段階展開にする。
- ②**サーキットブレーカー**：失敗や異常が続いたら、自動化自体を止める。例えば「短時間に修復が繰り返し失敗する」「修復後もアラームが消えない」「実行回数が通常の水準を大きく超える」場合に、自動修復を無効化して人へ通知する。検出が誤っている場合、修復は正しくても結果は障害の拡大になるため、「直らないなら止まる」が要る。
- ③**バックオフと冪等性**：リトライは間隔を空けて増やし（指数バックオフ＋ジッター）、同じイベントが重複して届いても結果が変わらない（冪等）ようにする。EventBridgeやConfigのイベントは重複・順序前後があり得る前提で、「既に直っているなら何もしない」「同じ修復を二重に実行しない」を設計に入れる。冪等でない修復を自動リトライすると、障害を増幅する。
- ④**承認ステップ**：破壊的・不可逆な操作（削除、停止、権限の剥奪、データに触れる変更）には、実行前の人の承認を挟む。逆に、可逆で影響範囲が狭く、既知パターンの修復（公開設定を閉じる、タグを付ける、既知の再起動）は承認なしで自動実行してよい。判断軸は「戻せるか」「影響範囲は狭いか」「前提は確かか」の3つであり、1つでも崩れれば承認を挟む。
- ⑤**証跡**：起動条件、実行主体（ロール）、実行内容、結果、承認者を記録し、後から追えるようにする。CloudTrail、Automationの実行記録、Configの準拠状態の遷移がその材料になる。証跡は「監査のため」だけでなく、「自動化が正しく働いたか」を後で検証し、サーキットブレーカーの閾値を調整するための材料でもある。

### 1.2 Systems Manager Automation runbook：運用手順をコードにする

- AWS Systems Manager Automationは、運用手順（runbook）をステップの列として定義し、実行・記録する仕組みである。runbookはドキュメントとして定義され、各ステップがAWS APIの呼び出し、スクリプト実行、承認待ちなどを担う。代表的なステップの考え方として、**`aws:approve`**は人の承認が下りるまで実行を止めるステップ、**`aws:executeScript`**はカスタムロジックをスクリプトとして実行するステップ、他にAPI呼び出しや分岐・待機のステップがある。試験では個別の構文より、「承認をrunbookの中に組み込める」「手順がコードとして版管理できる」という位置づけで押さえる。
- runbookの価値は、手順書（人が読む文書）ではなく**実行可能で記録が残る手順**であることにある。実行のたびに、入力パラメータ、各ステップの結果、承認の有無が実行記録として残るため、Day 3の証跡の考え方が運用操作にも及ぶ。よくある運用（再起動、スナップショット取得、設定の是正）をrunbook化しておけば、手作業のばらつきと「誰が何をしたか分からない」が消える。
- 実行時の制御として、対象の絞り込み（タグ・アカウント・リージョン等）と、同時実行・エラー許容の上限（レート制御）を組み合わせるのが定石である。これは1.1のblast radius制限を、Automationの実行パラメータとして具体化したものである。「全対象に一斉実行し、エラーが出ても最後まで進む」設定は、暴走の条件そのものである。
- マルチアカウント展開は2つの経路で考える。runbook自体の配布は、Day 1のStackSetsで各アカウントへ配る（あるべき手順を全アカウントに置く）。実行は、各アカウント内でそのアカウントのロールで実行させるのが基本であり、中央のアカウントから全アカウントへ強い権限で触りに行く形は、blast radiusと権限集中の両面で避ける。集約するのは「見る」側（実行記録・準拠状態）であり、「触る」権限は各アカウントに閉じる、というDay 4の集約の原則がここでも効く。
- パッチ適用とメンテナンスの窓も、運用自動化の一部である。Systems Manager Patch Managerは、パッチベースライン（どのパッチを当てるか）に基づいて対象へパッチを適用し、準拠状態を報告する仕組みであり、**メンテナンスウィンドウ**は「いつ実行してよいか」の時間帯を定めて、その窓の中でタスク（パッチ、runbook等）を実行する。判断の芯は「当てる内容（ベースライン）」と「当てる時刻（ウィンドウ）」を分けて統制することであり、本番のピーク時間に無条件でパッチが当たる設計は避ける。

### 1.3 EventBridge駆動の自動修復と、実行基盤の選び分け

- 典型的な自動修復の配線は、**Configが非準拠を検出 → EventBridgeがイベントを受けてルールで振り分け → SSM Automation runbook（またはLambda）が修復を実行 → Configが準拠に戻ったことを確認**、という流れである。Configは「状態」を見る検出器、EventBridgeは「イベントを届ける配線」、Automation／Lambdaは「直す手」であり、役割が分かれている。CloudWatchアラーム（Day 4）も同じ配線の起動条件にできる。
- この配線で大事なのは、検出と修復の間に**制御を挟む場所**を確保することである。EventBridgeのルールで対象イベントを絞り（どのルール違反に反応するか）、runbook側で承認・レート制御・冪等な確認（直す前に現状を再確認する）を入れる。「非準拠イベントが来たら無条件に直す」配線は、Configルールの誤設定や一時的な状態にも反応してしまう。
- 実行基盤の選び分けは、処理の性質で決める。**Lambda**は短く単純な修復（1つのAPI呼び出しで閉じる是正）に向くが、長時間・多段・承認待ちの処理は不向きである。**SSM Automation**は運用手順の実行と記録、承認ステップ、対象のレート制御が要る修復に向く。**Step Functions**は、長時間にわたる分岐・並行・リトライ・人の承認を状態機械として組み立てるワークフローに向き、複数のサービスをまたぐ複雑な修復や、段階を踏む是正（通知→待機→再確認→修復→検証）に使う。第3週のStep Functions／EventBridgeの使い分けが、そのまま運用自動化の設計判断になる。

| 実行基盤 | 向く修復 | 承認・制御の置き場所 | 向かない使い方 |
|---|---|---|---|
| Lambda | 短く単純な是正（単一APIで閉じる） | 前段の配線とコード内の確認 | 長時間・多段・承認待ちの手順 |
| SSM Automation runbook | 運用手順の実行と記録が要る是正 | `aws:approve`、レート制御、実行記録 | 複雑な分岐を持つ長大な業務ワークフロー |
| Step Functions | 長時間・分岐・並行・待機を含む是正 | 状態機械内の承認待ち・リトライ制御 | 単純な是正への過剰な組み立て |

### 1.4 暴走を止める制御と、運用の周辺：クォータ・スケーリング・インシデント・証跡

- サーキットブレーカーとバックオフは、部品ではなく**運用の約束**として設計する。「何回失敗したら止めるか」「止まったら誰にどう通知するか」「再開は誰がどう判断するか」まで決めて初めて制御になる。止まった自動化を誰も見ていない状態は、手作業に戻ったことにも気づけないため、停止そのものをアラームにする。
- **Service Quotas**は、AWSサービスの利用上限（クォータ）を一元的に見て、引き上げを申請する仕組みである。運用自動化との接続は2つある。①自動スケーリングや自動修復が上限に当たると、修復自体が失敗する（例：タスクを増やしたいのに上限で増えない）。②使用量が上限に近づいたことをアラームで検知し、障害になる前に引き上げ申請を出す。クォータは「申請すれば即座に上がる」とは限らないため、余裕を持った監視と事前申請が設計に入る。具体的な上限値はサービスごとに異なるので、試験では「上限の可視化・使用量アラーム・事前の引き上げ申請」という役割で押さえる。
- スケーリングの自動化では、**予測スケーリング（predictive scaling）**と**ターゲット追跡／ステップスケーリング**の違いが問われる。ターゲット追跡は「CPU使用率を目標値に保つ」ように現在の指標へ反応し、ステップスケーリングは閾値の段階ごとに増減量を変える。どちらも「今起きていること」への反応である。予測スケーリングは、過去のパターンから将来の需要を予測して**事前に**容量を用意する。日次・週次の波がはっきりしたワークロードでは、反応型だけだと需要の立ち上がりに遅れるため、予測で先回りし、反応型で誤差を吸収する組み合わせが定石である。予測は当たらないこともある前提で、最小・最大容量の歯止め（blast radius制限の容量版）を付ける。
- インシデント対応の自動化は、「直す」だけでなく「人を集めて記録する」側も含む。Systems Manager Incident Managerは、インシデントの宣言・対応者の招集・対応計画の実行を支援する仕組みであり、OpsCenterは運用上の問題（OpsItem）を集約して追跡する場所である。位置づけは、自動修復で閉じない事象を、人の対応へ確実に引き継ぎ、経緯を残すための受け皿である。自動化の設計では「自動で直す範囲」と「人に渡す条件」をセットで決める。
- 証跡は3層で残す。①**CloudTrail**：誰（どのロール）がどのAPIを呼んだかの記録。②**Automationの実行記録**：どのrunbookが、どの入力で、どのステップまで進み、承認は誰がしたか。③**Configの準拠状態**：非準拠→準拠の遷移により、修復が効いたことの裏付け。3つが揃うと、「検出→修復→確認」の1本を後から再現できる。これが週末ハンズオンの「証跡」の中身である。

### 1.5 通しシナリオ：ECS注文アプリの公開設定の自動修復と、暴走シナリオ

要件：Day 2〜Day 4の本番Webアプリ（ECS on Fargate＋ALB、Aurora、blue/green＋段階シフト、SLOアラーム付き）で、注文データを含むS3バケットや、ECSタスクに付くセキュリティグループが、誤って公開状態（パブリックアクセス許可、広い範囲からのインバウンド許可）になった。検出から修復までを、安全に自動化する。

1. **検出（Config→EventBridge）**：Configルールが公開設定を非準拠として検出し、EventBridgeがそのイベントを受けて、対象を絞ったルールで修復runbookを起動する。起動条件は「あるべき姿からの逸脱」であり、Day 4のSLOアラーム（ユーザー影響）とは役割が違う。設定の逸脱はConfig、ユーザー影響はSLO、と検出器を使い分ける。
2. **修復前の再確認（冪等性）**：runbookは直す前に現状を再確認し、既に閉じていれば何もせず正常終了する。重複イベントや、人が先に直した場合にも、二重の変更やエラーにならない。
3. **修復（承認なしでよい範囲）**：公開設定を閉じる操作は、可逆（必要なら再び開けられる）で、影響範囲が対象リソースに閉じ、前提（公開は誤り）が明確であるため、承認なしで自動実行してよい。一方、もし是正が「バケットの削除」や「タスクの停止」を伴うなら、破壊的・不可逆として`aws:approve`で人の承認を挟む。
4. **blast radius制限とサーキットブレーカー**：実行対象は当該アカウント・当該リソースに限定し、同時実行に上限を置く。短時間に同じ修復が繰り返し起動する場合は、根本原因（誰か／何かが公開設定を繰り返し入れている）が別にあるため、サーキットブレーカーで自動修復を止めて人へ通知する。直し続けることは、原因を隠すことでもある。
5. **確認と証跡**：修復後にConfigが準拠へ戻ったことを確認し、CloudTrail・Automation実行記録・Configの遷移をインシデント記録に残す。週末ハンズオンでは、この1本（検出→自動修復→証跡）を小さな範囲で実際に通す。

暴走シナリオ（キックオフ・チェックポイント3の題材）：SLOアラーム（エラー率上昇）をきっかけに「ECSタスクを再起動する」自動修復を組んだところ、根本原因はAurora側の接続枯渇だった。再起動のたびに接続が張り直されて負荷が増え、エラー率がさらに上がり、アラームが再発火して再起動が繰り返され、障害が広がった。止める場所は4つある。①**サーキットブレーカー**：短時間の再起動回数に上限を置き、超えたら自動修復を止めて人へ渡す。②**バックオフ**：再試行の間隔を空け、同時再起動の集中を避ける（ジッターで分散）。③**blast radius制限**：再起動は全タスク一斉ではなく一部ずつに限定し、健全なタスクを残す。④**承認ステップ**：2回目の修復以降は人の承認を要求し、「直っていない」という情報が人の判断に入るようにする。加えて、起動条件自体を見直す：エラー率はユーザー影響の検出には正しいが、「再起動で直る」という前提は原因が特定できて初めて成り立つ。検出の正しさと、修復の前提の正しさは別であり、後者が崩れたときに止まるのが制御付き自動化である。

| 判断 | 選んだもの | 理由（制御の置き場所） |
|---|---|---|
| 設定逸脱の検出 | Config非準拠→EventBridge | あるべき姿からの逸脱はConfigの仕事（Day 1・Day 4と役割分担） |
| 修復の実行 | SSM Automation runbook | 手順の実行・記録・レート制御を1か所に持つ |
| 公開設定を閉じる修復 | 承認なしで自動実行 | 可逆・範囲が狭い・前提が明確 |
| 削除・停止を伴う是正 | `aws:approve`で承認を挟む | 破壊的・不可逆な操作は人の判断を通す |
| 重複イベントへの備え | 修復前の再確認（冪等性） | 既に直っていれば何もしない |
| 繰り返し起動への備え | サーキットブレーカー＋通知 | 直らない／繰り返すなら止めて人へ渡す |
| 長時間・分岐する是正 | Step Functions | 待機・分岐・承認を状態機械で持つ |
| 証跡 | CloudTrail＋実行記録＋Config遷移 | 検出→修復→確認を後から再現できる |

## 2. 試験の落とし穴（10分）

- 「検出したら即座に自動修復するのが最も速くて安全」→ 前提が誤っていれば、高速に障害を広げる。blast radius制限・サーキットブレーカー・承認・証跡が揃って初めて本番を触ってよい。
- 「自動化すれば承認は不要になる」→ 破壊的・不可逆な操作には承認を挟む。可逆で範囲が狭く前提が明確な修復だけが、承認なしで自動実行してよい範囲である。
- 「イベントは1回だけ正確に届く前提で修復を書く」→ 重複・順序前後はあり得る。修復前の再確認による冪等性と、バックオフ付きリトライが前提である。
- 「全アカウントへ中央から強い権限で一斉修復するのが効率的」→ blast radiusと権限集中の両面で危険である。runbookはStackSetsで配り、実行は各アカウントのロールに閉じ、集約は「見る」側に置く。
- 「Lambdaで何でも自動修復できる」→ 長時間・多段・承認待ちはLambdaの形に合わない。運用手順と記録はSSM Automation、長時間の分岐・待機はStep Functionsと使い分ける。
- 「クォータは障害が起きてから引き上げ申請すればよい」→ 引き上げが即座に通るとは限らず、自動スケーリングや修復が上限で失敗する。使用量アラームと事前申請が設計に入る。
- 「予測スケーリングがあれば反応型スケーリングは不要」→ 予測は外れることがある。予測で先回りし、ターゲット追跡／ステップで誤差を吸収し、最小・最大容量で歯止めを付ける。
- 「パッチは公開されたら即座に全対象へ当てるのが安全」→ 当てる内容（ベースライン）と当てる時刻（メンテナンスウィンドウ）を分けて統制する。ピーク時間の無条件適用は避ける。

## 3. ミニ問題（15分、答えは下）

1. Configが「S3バケットが公開状態」という非準拠を検出したとき、自動で公開設定を閉じる修復を設計する。最も適切なのはどれか。
   A. 非準拠イベントのたびに、現状確認なしで全アカウントの全バケットへ一斉に是正を実行する
   B. EventBridgeで対象を絞ってSSM Automation runbookを起動し、修復前に現状を再確認して冪等にし、対象範囲と同時実行に上限を置き、実行記録を残す
   C. 検出のたびに運用チームへメールを送り、人が手作業で閉じる手順を徹底する
   D. Lambdaでバケット自体を削除する修復を組み、承認なしで自動実行する
2. エラー率アラームをきっかけにECSタスクを自動再起動する仕組みが、根本原因が別にあるために再起動を繰り返して障害を広げた。再発防止として最も適切なのはどれか。
   A. アラームの閾値を下げて、より早く再起動が始まるようにする
   B. 再起動の同時実行数を増やし、全タスクを一度に再起動して早く終わらせる
   C. 短時間の実行回数に上限を置くサーキットブレーカーとバックオフを入れ、上限超過時は自動修復を止めて人へ通知し、再起動は一部ずつに限定する
   D. 自動修復をやめ、すべての再起動を手作業に戻す
3. 日次で需要の波がはっきりした注文アプリの容量設計として最も適切なのはどれか。
   A. 予測スケーリングで需要の立ち上がり前に容量を用意し、ターゲット追跡で誤差を吸収し、最小・最大容量の歯止めとService Quotasの使用量アラームを付ける
   B. ターゲット追跡だけにし、需要が上がってから容量が追いつくのを待つ
   C. 予測スケーリングだけにし、最小・最大容量の制限は外して予測に任せる
   D. ピーク需要に合わせて常時最大容量で固定し、スケーリングは行わない

### 答え・解説

1. **B**。制御付き自動化の形である：EventBridgeで起動条件を絞り、runbookで修復前の再確認（冪等性）、blast radius制限（対象範囲・同時実行の上限）、実行記録（証跡）を持つ。公開設定を閉じる操作は可逆で範囲が狭く前提が明確なため、承認なしで自動実行してよい。Aは現状確認なし・全範囲一斉で、誤った前提でも高速に広がる暴走の条件である。Cは安全だが、公開状態が人の対応まで残り続けるため、既知パターンの是正を自動化する利点を捨てている。Dは削除という破壊的・不可逆な操作を承認なしで実行しており、是正の範囲も過剰である。
2. **C**。検出（エラー率）は正しくても、修復の前提（再起動で直る）が崩れたときに止まるのが制御付き自動化である。サーキットブレーカーで繰り返しを止め、バックオフで集中を避け、blast radius制限で一部ずつの再起動に限定し、停止を人へ通知する。Aは誤った修復をより早く始めるだけである。Bは影響範囲を最大化し、健全なタスクまで巻き込む。Dは暴走は止まるが、既知パターンの自動修復まで捨てる過剰な後退であり、「制御を付けて自動化する」が正解の形である。
3. **A**。予測スケーリングは過去のパターンから事前に容量を用意し、ターゲット追跡／ステップスケーリングは現在の指標へ反応して誤差を吸収する。最小・最大容量は容量版のblast radius制限であり、Service Quotasの使用量アラームは上限でスケーリング自体が失敗する事態を事前に防ぐ。Bは反応型だけで、需要の立ち上がりに遅れる。Cは予測が外れたときの歯止めがない。Dは可用性は守れるが、波のあるワークロードで常時最大容量はコスト最適化（分野③）に反する。

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①制御付き自動化の5点セット（blast radius制限・サーキットブレーカー・バックオフ／冪等性・承認・証跡）を1行。②Config→EventBridge→SSM Automation／Lambda／Step Functionsの配線と使い分けを1行。③予測スケーリングと反応型スケーリング、Service Quotasの位置づけを1行。
- 弱点メモ：`aws:approve`等のrunbookステップの役割、Patch Managerとメンテナンスウィンドウ、Incident Manager／OpsCenterの位置づけ、証跡3層のうち、説明に詰まったものを1行ずつ残す。
- 週末への接続：今日は「制御付き自動化」の形を作った。週末ハンズオンでは、StackSetまたはSSM Automation runbookで「検出→自動修復→証跡」を小さな範囲で1本通し、チェックポイント3（暴走シナリオと止める場所）を答えを見ずに口頭で再現する。ハンズオン前は予算アラートの確認、後はリソース削除とCost Explorer確認を忘れない。

## 関連

- `week6-kickoff.md` — 第6週キックオフ（Day 5の指定と、週末ハンズオン・チェックポイント3）
- `week6-day1-iac-decisions.md` — Day 1：IaCの意思決定（あるべき姿の配布、StackSets、drift検出とConfig）
- `week6-day2-cicd-safe-deployment.md` — Day 2：CI/CDと安全なデプロイ（自動ロールバックも制御付き自動化の一例）
- `week6-day3-devsecops.md` — Day 3：DevSecOps（承認と証跡の考え方、今日の自動修復の証跡と対になる記録）
- `week6-day4-observability.md` — Day 4：可観測性（SLOアラームと検出、今日の自動化の入力）
- `week3-day3-stepfunctions-eventbridge-sqs-sns.md` — 第3週：Step Functions／EventBridge／SQS／SNS（実行基盤の使い分けの土台）
- `week4-day4-detection-audit.md` — 第4週：検出と監査（Config、CloudTrail、証跡の土台）

</div>


<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Day 5 (Fri 12/18) Study Sheet: Operations Automation — Auto-Remediation Is Not "Detect and Fix"; It Is Controlled Automation

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 5 (Operational Excellence and Automation), Task 5.4. Day 1 distributed the desired state, Day 2 delivered changes safely, Day 3 judged whether a change may go in, and Day 4 detected anomalies by user impact. Today connects that detection to the **fixing-it-automatically side**, and closes Week 6. The core judgment: "auto-remediation is not 'detect and fix.' Only when blast radius limits, a circuit breaker, backoff and idempotency, approval steps, and an audit trail are all in place may it touch production." The weekend hands-on (detect → auto-remediate → audit trail) and kickoff checkpoint 3 (where to stop a runaway auto-remediation) are today's worked scenario itself.

## 0. Review: connecting to Day 4, Day 1, and Day 3 (10 min)

- Day 4's detection is today's automation input. Only signals where it is clear whether this is **user impact or deviation from the desired state** — such as an SLO burn rate or a Config noncompliant finding — qualify as auto-remediation triggers. Trigger auto-remediation on a cause candidate (such as high CPU) and you build a mechanism that reacts to harmless wobbles and keeps touching production. Detection quality is the safety condition for automation.
- Day 1's IaC is the "return destination" of today's remediation. What auto-remediation restores is the desired state defined by IaC and Config, not an ad hoc manual fix. If the remediation disagrees with the IaC definition, the next deployment or drift detection will diverge again. That is why the remediation definition itself (the runbook) is also managed as code, subject to review and version control.
- Day 3's audit trail (records of scans, signatures, and approvals) documented "what was let in." Today's auto-remediation audit trail documents "what a machine did to production." The less a human touched a change, the more you need to be able to say afterwards under whose authority, triggered by what, it executed what, and with what result. Automation without an audit trail becomes an "unexplainable change" in both audits and incident investigations.

## 1. Core decision framework (25 min)

### 1.1 The five-piece set of controlled automation: conditions for automation allowed to touch production

- The danger of auto-remediation lies less in the fix itself than in executing it **on a wrong premise, over a wide scope, at high speed, without stopping**. Manual work is slow and narrow in scope, but automation removes those brakes. Automation therefore has to build back in, as mechanisms, the brakes that human judgment used to provide. Those are the following five pieces.
- (1) **Blast radius limits**: narrow what one execution can touch. Limit targets by tag, account, and Region; cap concurrency and the number of tolerated errors (rate control); execute first on a small scope, look at the result, then widen. In multi-account setups, "all accounts at once" is the most dangerous form; stage the rollout by OU or account.
- (2) **Circuit breaker**: if failures or anomalies continue, stop the automation itself. For example, when "remediation keeps failing in a short window," "the alarm does not clear after remediation," or "execution counts far exceed normal levels," disable auto-remediation and notify a human. If detection is wrong, the fix can be correct and still spread the outage, so "if it does not fix it, it stops" is required.
- (3) **Backoff and idempotency**: space retries out with increasing intervals (exponential backoff plus jitter), and make the result unchanged even if the same event arrives duplicated (idempotent). Assume EventBridge and Config events can be duplicated or arrive out of order, and design in "if it is already fixed, do nothing" and "do not execute the same remediation twice." Automatically retrying a non-idempotent remediation amplifies the failure.
- (4) **Approval steps**: insert human approval before destructive or irreversible operations (deletion, stopping, revoking permissions, changes that touch data). Conversely, reversible, narrow-scope, known-pattern remediation (closing a public setting, adding a tag, a known restart) may run automatically without approval. The decision axes are three: "can it be undone?", "is the scope narrow?", and "is the premise certain?" If any one collapses, insert approval.
- (5) **Audit trail**: record the trigger, the executing identity (role), what was executed, the result, and the approver, so it can be traced afterwards. CloudTrail, Automation execution records, and Config compliance state transitions are the material. The audit trail is not only "for audit"; it is also the material for verifying afterwards whether the automation worked correctly and for tuning the circuit breaker's thresholds.

### 1.2 Systems Manager Automation runbooks: turning operating procedures into code

- AWS Systems Manager Automation defines an operating procedure (a runbook) as a sequence of steps and executes and records it. A runbook is defined as a document, and each step handles an AWS API call, script execution, waiting for approval, and so on. As representative step concepts, **`aws:approve`** stops execution until a human approves, and **`aws:executeScript`** runs custom logic as a script; there are also API call, branching, and wait steps. For the exam, hold the positioning — "approval can be built into the runbook" and "the procedure is version-controlled as code" — rather than individual syntax.
- The value of a runbook is that it is not a procedure manual (a document humans read) but an **executable procedure that leaves a record**. Each execution leaves input parameters, each step's result, and whether approval happened, as an execution record, so Day 3's audit-trail thinking extends to operations actions. Turning common operations (restarts, taking snapshots, correcting settings) into runbooks removes both manual variation and "nobody knows who did what."
- For execution-time control, the standard is to combine target narrowing (tag, account, Region, and similar) with caps on concurrency and tolerated errors (rate control). This is 1.1's blast radius limit made concrete as Automation execution parameters. A setting of "execute on all targets at once and proceed to the end even if errors occur" is the runaway condition itself.
- Think of multi-account rollout in two paths. Distributing the runbook itself is done with Day 1's StackSets to each account (placing the desired procedure in every account). Execution, as a rule, happens inside each account under that account's role; reaching in from a central account to all accounts with strong permissions is avoided on both blast radius and permission-concentration grounds. What you aggregate is the "seeing" side (execution records, compliance state), while "touching" permissions stay closed inside each account — Day 4's aggregation principle applies here too.
- Patching and maintenance windows are also part of operations automation. Systems Manager Patch Manager applies patches to targets based on a patch baseline (which patches to apply) and reports compliance state, while a **maintenance window** defines the time band in which execution is allowed and runs tasks (patching, runbooks, and similar) inside that window. The core judgment is to govern "what to apply (the baseline)" and "when to apply it (the window)" separately, and to avoid designs where patches land unconditionally during production peak hours.

### 1.3 EventBridge-driven auto-remediation and choosing the execution substrate

- The typical auto-remediation wiring is: **Config detects noncompliance → EventBridge receives the event and routes it by rule → an SSM Automation runbook (or Lambda) executes the remediation → Config confirms the return to compliance**. Config is the detector that sees "state," EventBridge is the wiring that delivers events, and Automation/Lambda are the "hands that fix"; the roles are separate. A CloudWatch alarm (Day 4) can serve as a trigger on the same wiring.
- What matters in this wiring is securing **places to insert control** between detection and remediation. Narrow the target events in the EventBridge rule (which rule violations to react to), and put approval, rate control, and idempotent confirmation (re-checking the current state before fixing) on the runbook side. Wiring that "fixes unconditionally whenever a noncompliant event arrives" also reacts to Config rule misconfigurations and transient states.
- Choose the execution substrate by the nature of the processing. **Lambda** suits short, simple remediation (a correction that closes with one API call), but not long-running, multi-stage, approval-waiting processing. **SSM Automation** suits remediation that needs operating-procedure execution and records, approval steps, and target rate control. **Step Functions** suits workflows that assemble branching, parallelism, retries, and human approval over a long period as a state machine, and is used for complex remediation spanning multiple services or staged correction (notify → wait → re-check → remediate → verify). Week 3's Step Functions / EventBridge selection becomes, as-is, the design judgment for operations automation.

| Execution substrate | Remediation it suits | Where approval and control live | Poor use |
|---|---|---|---|
| Lambda | Short, simple correction (closes with a single API) | The wiring in front and checks in code | Long-running, multi-stage, approval-waiting procedures |
| SSM Automation runbook | Correction needing operating-procedure execution and records | `aws:approve`, rate control, execution records | Long business workflows with complex branching |
| Step Functions | Correction involving long duration, branching, parallelism, waiting | Approval waits and retry control inside the state machine | Over-building for a simple correction |

### 1.4 Controls that stop runaways, and the operations periphery: quotas, scaling, incidents, audit trail

- Design the circuit breaker and backoff not as parts but as an **operations promise**. It only becomes control once you have decided "how many failures before it stops," "who is notified how when it stops," and "who decides how to resume." If nobody is watching a stopped automation, you cannot even notice you are back to manual work, so make the stop itself an alarm.
- **Service Quotas** is the mechanism for viewing AWS service usage limits (quotas) in one place and requesting increases. It connects to operations automation in two ways. (1) When auto scaling or auto-remediation hits a limit, the remediation itself fails (for example, you want more tasks but cannot get them because of the limit). (2) Alarms detect usage approaching a limit, and you file an increase request before it becomes an outage. A quota increase does not necessarily take effect immediately upon request, so monitoring with headroom and advance requests belong in the design. Specific limit values differ by service, so for the exam hold the role: "limit visibility, usage alarms, and advance increase requests."
- In scaling automation, the distinction asked about is **predictive scaling** versus **target tracking / step scaling**. Target tracking reacts to current metrics to "keep CPU utilization at a target value," and step scaling changes the adjustment size by threshold stage. Both react to "what is happening now." Predictive scaling forecasts future demand from past patterns and prepares capacity **in advance**. For workloads with clear daily or weekly waves, reactive scaling alone lags the demand ramp, so the standard combination is to get ahead with prediction and absorb the error with reactive scaling. On the premise that predictions can miss, attach minimum and maximum capacity brakes (the capacity version of a blast radius limit).
- Incident response automation includes not only "fixing" but also "gathering people and recording." Systems Manager Incident Manager supports declaring an incident, engaging responders, and executing response plans, while OpsCenter is the place that aggregates and tracks operational issues (OpsItems). Their positioning is the receptacle that reliably hands events auto-remediation cannot close over to human response and leaves the history. In automation design, decide "the scope fixed automatically" and "the conditions for handing over to a human" as a set.
- Leave the audit trail in three layers. (1) **CloudTrail**: the record of who (which role) called which API. (2) **Automation execution records**: which runbook, with what input, progressed to which step, and who approved. (3) **Config compliance state**: the noncompliant → compliant transition, backing that the remediation worked. With all three, one thread of "detect → remediate → confirm" can be replayed afterwards. This is the substance of the weekend hands-on's "audit trail."

### 1.5 Worked scenario: auto-remediating a public setting in the ECS order app, and a runaway scenario

Requirement: in the Day 2–Day 4 production web app (ECS on Fargate + ALB, Aurora, blue/green with staged shifting, SLO alarms attached), an S3 bucket holding order data, or the security group attached to ECS tasks, has mistakenly become public (public access allowed, inbound allowed from a wide range). Automate from detection to remediation, safely.

1. **Detection (Config → EventBridge)**: a Config rule detects the public setting as noncompliant, and EventBridge receives that event and starts the remediation runbook through a rule with narrowed targets. The trigger is "deviation from the desired state," a different role from Day 4's SLO alarm (user impact). Use the detectors by division of labor: configuration deviation is Config; user impact is the SLO.
2. **Re-check before remediation (idempotency)**: the runbook re-checks the current state before fixing, and if it is already closed, does nothing and ends normally. Duplicate events, or a human having fixed it first, do not cause double changes or errors.
3. **Remediation (the scope allowed without approval)**: closing a public setting is reversible (it can be opened again if needed), its scope is closed within the target resource, and its premise (public is a mistake) is clear, so it may run automatically without approval. Conversely, if the correction involved "deleting the bucket" or "stopping the tasks," insert human approval with `aws:approve` as a destructive, irreversible operation.
4. **Blast radius limits and circuit breaker**: limit execution targets to the account and resource in question, and cap concurrency. If the same remediation fires repeatedly in a short window, the root cause (someone or something keeps re-applying the public setting) lies elsewhere, so stop auto-remediation with the circuit breaker and notify a human. Continuing to fix it also means hiding the cause.
5. **Confirmation and audit trail**: after remediation, confirm Config has returned to compliant, and leave CloudTrail, the Automation execution record, and the Config transition in the incident record. In the weekend hands-on, you run this one thread (detect → auto-remediate → audit trail) for real, on a small scope.

Runaway scenario (the subject of kickoff checkpoint 3): an auto-remediation was built to "restart ECS tasks" triggered by an SLO alarm (rising error rate), but the root cause was connection exhaustion on the Aurora side. Each restart re-established connections and added load, the error rate rose further, the alarm re-fired, restarts repeated, and the outage spread. There are four places to stop it. (1) **Circuit breaker**: cap the number of restarts in a short window; beyond the cap, stop auto-remediation and hand over to a human. (2) **Backoff**: space retries out and avoid concentrated simultaneous restarts (disperse with jitter). (3) **Blast radius limits**: limit restarts to a portion at a time rather than all tasks at once, keeping healthy tasks alive. (4) **Approval steps**: require human approval from the second remediation onward, so the information "it is not fixed" enters human judgment. In addition, revisit the trigger itself: the error rate is correct for detecting user impact, but the premise "a restart will fix it" only holds once the cause is identified. Correctness of detection and correctness of the remediation premise are different things, and stopping when the latter collapses is controlled automation.

| Decision | Chosen | Reason (where the control lives) |
|---|---|---|
| Detecting configuration deviation | Config noncompliant → EventBridge | Deviation from the desired state is Config's job (division of labor with Day 1 and Day 4) |
| Executing the remediation | SSM Automation runbook | Holds procedure execution, records, and rate control in one place |
| Remediation that closes a public setting | Automatic execution without approval | Reversible, narrow scope, clear premise |
| Correction involving deletion or stopping | Insert approval with `aws:approve` | Destructive, irreversible operations pass through human judgment |
| Preparing for duplicate events | Re-check before remediation (idempotency) | If already fixed, do nothing |
| Preparing for repeated firing | Circuit breaker plus notification | If it does not fix it or keeps repeating, stop and hand over to a human |
| Long-running, branching correction | Step Functions | Holds waiting, branching, and approval in a state machine |
| Audit trail | CloudTrail + execution record + Config transition | Detect → remediate → confirm can be replayed afterwards |

## 2. Exam traps (10 min)

- "Remediating immediately upon detection is fastest and safest" → If the premise is wrong, it spreads the outage at high speed. Only when blast radius limits, a circuit breaker, approval, and an audit trail are all in place may it touch production.
- "Once automated, approval is unnecessary" → Insert approval for destructive, irreversible operations. Only reversible, narrow-scope remediation with a clear premise may run automatically without approval.
- "Write remediation assuming events arrive exactly once, correctly" → Duplication and out-of-order arrival can happen. Idempotency through re-checking before remediation, and retries with backoff, are the premise.
- "Remediating all accounts at once from the center with strong permissions is efficient" → Dangerous on both blast radius and permission-concentration grounds. Distribute runbooks with StackSets, keep execution closed within each account's role, and aggregate on the "seeing" side.
- "Lambda can auto-remediate anything" → Long-running, multi-stage, approval-waiting processing does not fit Lambda's shape. Operating procedures and records go to SSM Automation; long branching and waiting go to Step Functions.
- "Request a quota increase after the outage happens" → An increase does not necessarily go through immediately, and auto scaling or remediation fails at the limit. Usage alarms and advance requests belong in the design.
- "With predictive scaling, reactive scaling is unnecessary" → Predictions can miss. Get ahead with prediction, absorb error with target tracking / step scaling, and attach minimum and maximum capacity brakes.
- "Applying a patch to all targets immediately upon release is safest" → Govern what to apply (the baseline) and when to apply it (the maintenance window) separately. Avoid unconditional application during peak hours.

## 3. Mini-questions (15 min, answers below)

1. You design remediation that automatically closes a public setting when Config detects the noncompliance "an S3 bucket is public." Which is most appropriate?
   A. On every noncompliant event, execute the correction on all buckets in all accounts at once, without checking the current state
   B. Use EventBridge to narrow the targets and start an SSM Automation runbook, re-check the current state before remediation to make it idempotent, cap the target scope and concurrency, and leave an execution record
   C. Send an email to the operations team on every detection and enforce a manual procedure for closing it
   D. Build remediation in Lambda that deletes the bucket itself, and execute it automatically without approval
2. A mechanism that automatically restarts ECS tasks triggered by an error-rate alarm kept restarting because the root cause lay elsewhere, and spread the outage. Which recurrence prevention is most appropriate?
   A. Lower the alarm threshold so restarts begin sooner
   B. Increase restart concurrency and restart all tasks at once to finish sooner
   C. Add a circuit breaker capping executions in a short window and backoff; when the cap is exceeded, stop auto-remediation and notify a human, and limit restarts to a portion at a time
   D. Abandon auto-remediation and return all restarts to manual work
3. Which capacity design is most appropriate for an order app with a clear daily demand wave?
   A. Prepare capacity before the demand ramp with predictive scaling, absorb error with target tracking, and attach minimum/maximum capacity brakes and Service Quotas usage alarms
   B. Use target tracking only and wait for capacity to catch up after demand rises
   C. Use predictive scaling only, removing minimum and maximum capacity limits and leaving it to the forecast
   D. Fix capacity at the peak level at all times and do no scaling

### Answers and explanations

1. **B**. This is the shape of controlled automation: EventBridge narrows the trigger, and the runbook holds re-checking before remediation (idempotency), blast radius limits (caps on target scope and concurrency), and an execution record (audit trail). Closing a public setting is reversible, narrow in scope, and clear in premise, so it may run automatically without approval. A has no state check and covers all scope at once — the runaway condition that spreads even on a wrong premise. C is safe, but the public state remains until a human responds, discarding the benefit of automating a known-pattern correction. D executes deletion, a destructive and irreversible operation, without approval, and the correction scope is excessive.
2. **C**. Even when detection (the error rate) is correct, stopping when the remediation premise (a restart will fix it) collapses is controlled automation. The circuit breaker stops repetition, backoff avoids concentration, blast radius limits confine restarts to a portion at a time, and the stop is notified to a human. A only starts the wrong remediation sooner. B maximizes the scope and drags in healthy tasks. D stops the runaway but is an excessive retreat that also discards known-pattern auto-remediation; "automate with controls attached" is the correct shape.
3. **A**. Predictive scaling prepares capacity in advance from past patterns, while target tracking / step scaling reacts to current metrics and absorbs error. Minimum and maximum capacity are the capacity version of a blast radius limit, and Service Quotas usage alarms prevent in advance the situation where scaling itself fails at a limit. B is reactive only and lags the demand ramp. C has no brake when the forecast misses. D protects availability, but constant maximum capacity for a wavy workload contradicts cost optimization (Domain 3).

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the five-piece set of controlled automation (blast radius limits, circuit breaker, backoff/idempotency, approval, audit trail), one line. (2) The Config → EventBridge → SSM Automation / Lambda / Step Functions wiring and selection, one line. (3) Where predictive scaling, reactive scaling, and Service Quotas fit, one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — the role of runbook steps such as `aws:approve`, Patch Manager and maintenance windows, where Incident Manager / OpsCenter fit, and the three audit-trail layers.
- Connection to the weekend: today you built the shape of "controlled automation." In the weekend hands-on, run one thread of "detect → auto-remediate → audit trail" on a small scope with a StackSet or an SSM Automation runbook, and recite checkpoint 3 (the runaway scenario and where to stop it) out loud without looking at any answers. Before the hands-on, check the budget alert; afterwards, do not forget resource deletion and the Cost Explorer check.

## Related

- `week6-kickoff.md` — Week 6 kickoff (the Day 5 specification, the weekend hands-on, and checkpoint 3)
- `week6-day1-iac-decisions.md` — Day 1: IaC decisions (distributing the desired state, StackSets, drift detection and Config)
- `week6-day2-cicd-safe-deployment.md` — Day 2: CI/CD and safe deployment (automatic rollback is also an example of controlled automation)
- `week6-day3-devsecops.md` — Day 3: DevSecOps (the approval and audit-trail thinking, the record paired with today's auto-remediation audit trail)
- `week6-day4-observability.md` — Day 4: Observability (SLO alarms and detection, today's automation input)
- `week3-day3-stepfunctions-eventbridge-sqs-sns.md` — Week 3: Step Functions / EventBridge / SQS / SNS (the foundation for execution-substrate selection)
- `week4-day4-detection-audit.md` — Week 4: detection and audit (Config, CloudTrail, the audit-trail foundation)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
