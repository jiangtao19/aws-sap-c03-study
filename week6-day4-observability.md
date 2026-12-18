<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 Day 4（木 12/17）学習シート：可観測性 — アラートはユーザー影響で鳴らし、原因はトレースとログへ降りる

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野⑤（運用上の優秀性とオートメーション）タスク5.3。Day 2は変更を安全に届け、Day 3は「入れてよい変更か」を判定した。今日は届けた変更を**どう見続け、異常にどう気づき、原因へどう降りるか**の回である。判断の芯は「ログ・メトリクス・トレースは代替でなく役割分担。アラートは原因でなくユーザー影響（SLO）で鳴らし、原因特定はトレース／ログへ降りる」。明日（金 12/18）は運用自動化で、今日の検出を「自動で直す」側へつなげる。

## 0. 復習：Day 2・Day 3とのつなぎ（10分）

- Day 2の自動ロールバック条件は、実は可観測性の設計そのものである。「どのメトリクスを、何分、どの閾値で見たら戻すか」を決められないデプロイは、安全とは言えない。今日はその「見るもの」を、デプロイ時だけでなく平常時の運用全体へ広げる。
- Day 3の証跡（スキャン・署名・承認の記録）は「何を入れたか」の記録だった。今日のログ・トレースは「入れたものが本番でどう振る舞ったか」の記録である。障害時に「いつ・どの変更から悪くなったか」を言うには、両方が要る。デプロイのマーカー（変更時刻）をダッシュボードに重ねるのはこのためである。
- 週末ハンズオン（検出→自動修復→証跡）の最初の「検出」が今日の主題である。検出がユーザー影響と結びついていなければ、自動修復は「無害な異常に反応して本番を触る」危険な仕組みになる。今日の設計が、明日の自動化と週末のハンズオンの安全条件になる。

## 1. 中核の判断フレームワーク（25分）

### 1.1 三つの信号の役割分担：メトリクス・ログ・トレース

- **メトリクス**は「いつ・どれだけ悪いか」を安く・長く・集計して見る信号である。時系列の数値なのでアラームとダッシュボードの主役になるが、「なぜ」は分からない。**ログ**は「その1件で何が起きたか」の詳細であり、原因の証拠になるが、全件を常時集計するには重く、検索して読む使い方が中心になる。**トレース**は「1リクエストがどのサービスをどう通って、どこで時間を使ったか」をつなぐ信号で、分散システムのボトルネック特定に使う。
- 三者は代替ではなく、降りる順序がある：メトリクス（またはSLOアラーム）で異常に気づき → トレースで遅い／失敗した区間を絞り → ログでその区間の詳細な原因を読む。逆向き（ログを眺めて異常に気づく、メトリクスだけで原因を断定する）は、遅いか当たらない。
- 構造化ログと相関IDが、この降下を可能にする前提である。ログにリクエストID／トレースID、サービス名、結果、所要時間をフィールドとして残しておけば、トレースから該当ログへ1クリックで飛べる。自由文だけのログは、検索できても集計・相関ができない。
- カーディナリティ（ディメンションの組み合わせ数）に注意する。ユーザーIDやリクエストIDをメトリクスのディメンションにすると、メトリクスが爆発してコストと管理が破綻する。個別の識別子はログとトレースに置き、メトリクスはサービス・操作・エンドポイント程度の粗さに留めるのが定石である。

| 信号 | 答える問い | 主なAWSの置き場所 | 向かない使い方 |
|---|---|---|---|
| メトリクス | いつ・どれだけ悪いか（傾向と閾値） | CloudWatchメトリクス、アラーム | 個別リクエストの原因特定 |
| ログ | その1件で何が起きたか（詳細と証拠） | CloudWatch Logs、Logs Insights | 常時集計のアラーム（重く遅い） |
| トレース | どこを通ってどこで遅れたか（区間の特定） | X-Ray／ADOT、Application Signals | 全リクエストの完全な記録（サンプリング前提） |

### 1.2 CloudWatch：メトリクス・ログ・アラームの設計

- CloudWatchメトリクスは、AWSサービスが標準で出すものと、カスタムメトリクス（アプリが自分で出す業務指標）の2層で考える。インフラのCPUやALBの5xxだけでは「注文が完了したか」は分からない。ビジネス上重要な成功／失敗（注文完了率、決済成功率）はカスタムメトリクスか、後述のApplication SignalsのSLOとして明示的に測る。
- CloudWatch Logsの使い分け：**Logs Insights**はログに対するクエリ分析（フィルタ・集計・ソート）で、障害時の調査と傾向把握に使う。**メトリクスフィルター**はログのパターン（例：`ERROR`や特定のエラーコード）からメトリクスを作り、アラームにつなげる仕組みで、「ログにしか出ない異常」をアラーム化したいときに使う。ただしアラームの主役はあくまでメトリクスであり、ログ由来のメトリクスは補助と位置づける。
- アラーム設計の要点は3つ。①**複合アラーム（composite alarm）**：複数のアラームをAND／ORで組み合わせ、「エラー率上昇 AND 遅延悪化」のような条件で鳴らし、単発の揺れによる誤報を減らす。②**異常検出（anomaly detection）**：過去のパターンから期待範囲を学習し、固定閾値では拾えない「いつもと違う」を検出する。日次・週次の波があるメトリクスに向くが、学習期間が要り、説明可能性は固定閾値より低い。③**欠測の扱い**：データが来ないこと自体が異常な場合（エージェント停止、タスク全滅）は、欠測を異常として扱う設定にする。「データなし＝正常」と読むアラームは、最も重い障害で沈黙する。
- アラームのアクション先も設計に含める：通知（SNS経由で人へ）、自動修復の起動（EventBridge／SSM Automation、明日）、デプロイの自動ロールバック（Day 2）。同じ異常でも「人に知らせるだけ」「自動で戻す」「自動で直す」は重大度と確信度で使い分ける。
- Container Insightsは、ECS／EKSのクラスター・サービス・タスク単位のメトリクスとログを集約する仕組みである。「ECSタスクのCPU／メモリ、再起動、サービス単位の集計」を自前で組み立てずに得られる。ただしアプリ内部の遅延やエラー理由は分からないので、アプリのメトリクス・トレースと組み合わせる。

### 1.3 トレースと外側からの視点：X-Ray／ADOT、Synthetics、RUM

- AWS X-Rayは分散トレーシングのサービスで、サービスマップとトレース詳細により「どの区間が遅いか／失敗しているか」を示す。ADOT（AWS Distro for OpenTelemetry）はOpenTelemetry準拠の計装・コレクターで、ベンダー中立な計装からX-RayやCloudWatchへ送る経路になる。「計装はOpenTelemetryで標準化し、送信先はAWS側で受ける」という読み方が試験でも実務でも強い。
- サンプリングはトレースの前提である。全リクエストを記録するとコストと負荷が跳ね上がるため、通常は一部をサンプリングする。設計の要点は、サンプリング率を固定で考えるのではなく、「エラーと遅いリクエストは残りやすい」形にすることと、サンプリングされた前提で「トレースに無い＝起きていない」と読まないことである。集計の正はメトリクス、個別の深掘りがトレース、という分担を崩さない。
- CloudWatch Syntheticsは、外形監視（canary）である。定期的にエンドポイントへ合成リクエストを送り、「外から見て使えるか」を測る。ユーザーが来ない時間帯の障害や、DNS・証明書・経路の問題は、内部メトリクスでは見えにくく、外形監視が拾う。
- CloudWatch RUM（Real User Monitoring）は、実ユーザーのブラウザ側の体験（ページ表示、JSエラー、API呼び出しの成否）を測る。サーバー側が正常でも、フロントの不具合や特定地域の遅延でユーザー体験が壊れることがあり、その層はRUMでしか見えない。Synthetics（合成・能動）とRUM（実ユーザー・受動）は代替ではなく、内側のメトリクス／トレースと合わせて「外から・内から」の両面を持つ。

### 1.4 SLOとエラーバジェット、Application Signals

- SLI（指標）・SLO（目標）・エラーバジェット（許容できる失敗の予算）の考え方：例として「注文APIの成功率を30日で99.9%」をSLOとすると、許容できる失敗は0.1%分だけであり、これがエラーバジェットである。バジェットが十分残っている間は変更速度を優先でき、消費が速い（バーンレートが高い）ときは、機能追加より信頼性回復を優先する、という意思決定の物差しになる。
- アラートは「原因」でなく「バジェットの消費速度」で鳴らすのが芯である。CPU 80%は原因候補であってユーザー影響ではない。短時間で急速に燃えている（速いバーンレート）場合は即時対応、ゆっくり燃えている場合は営業時間内の対応、と緊急度を消費速度で刻む。これにより、無害なインフラ異常で夜中に起こされることも、静かに進むユーザー影響を見逃すことも減る。
- CloudWatch Application Signalsは、アプリのサービス単位で可用性・遅延・エラーを自動的に計測し、SLOを設定・監視するための仕組みである。OpenTelemetry計装を前提に、サービスマップ、SLOの達成状況、エラーバジェットの消費を一つの場所で見る。位置づけは「メトリクス・トレースをSLOという判断の形に束ねる層」であり、個別サービスの詳細仕様を断定するより、この役割で押さえる。
- SLOは厳しすぎても緩すぎても機能しない。100%目標はバジェットがゼロで、変更を止める理由にしかならない。逆にユーザー影響と無関係な指標（内部ジョブの成功率等）をSLOにすると、鳴っても誰も動けない。SLOは「ユーザーが約束されている体験」に紐づけ、アラームには必ず対応手順（ランブック）へのリンクを付ける。

### 1.5 マルチアカウント集約と通しシナリオ：ECS注文アプリの遅延／エラー率上昇

- マルチアカウントでは、各アカウントにダッシュボードが散らばると障害時に横断できない。CloudWatchのクロスアカウントオブザーバビリティでは、**モニタリングアカウント**が**ソースアカウント**群のメトリクス・ログ・トレースを集約して見る。共有（ソース側が何を共有するか）と受け入れ（モニタリング側）の設定で範囲を制御し、運用チームは1つのアカウントから全体を見て、必要時に各アカウントへ降りる。第2週のOrganizations設計や、Day 3のSecurity Hub集約と同じ「集約先を1つ作る」発想である。
- 集約しても権限の分離は崩さない：モニタリングアカウントは「見る」ための場所であり、各アカウントへの変更権限を集中させる場所ではない。見る権限と触る権限を分けるのが、集約設計の安全条件である。

要件：Day 2／Day 3の本番Webアプリ（ECS on Fargate＋ALB、Aurora、blue/green＋段階シフト、セキュリティゲート付き）で、注文APIの遅延とエラー率が上昇した。ユーザー影響を最速で検知し、原因を特定し、必要なら自動で戻す。

1. **検知（SLOで鳴らす）**：Application Signalsで注文APIの成功率と遅延にSLOを設定し、エラーバジェットのバーンレートでアラームを鳴らす。デプロイ直後の段階シフト中は、同じ信号がDay 2の自動ロールバック条件になる（速い燃焼＝即ロールバック）。平常時は、速い燃焼で即時通知、遅い燃焼で営業時間内対応に刻む。
2. **区間の特定（トレースへ降りる）**：アラームからApplication Signals／X-Rayのサービスマップを開き、遅い区間が「注文サービス→Aurora」なのか「注文サービス→決済外部API」なのかを絞る。ADOT／OpenTelemetry計装により、トレースIDがログと相関している。
3. **原因の確定（ログへ降りる）**：該当区間のログをLogs Insightsで検索し、トレースID・エラーコードで絞る。例えば「Auroraの接続待ちタイムアウト」が見えれば、Container Insightsでタスク数・CPU／メモリと、Aurora側の接続数メトリクスを突き合わせ、「タスク増設に対して接続プールが不足」といった原因仮説を立てる。
4. **外側の確認（Synthetics／RUM）**：Syntheticsのcanaryが外からも失敗しているか、RUMで実ユーザーのエラーが増えているかを確認し、影響範囲（全ユーザーか、特定地域・特定画面か）を切り分ける。内側だけ悪く外側が正常なら、影響は限定的かもしれない。
5. **判断と証跡**：直近デプロイが原因と疑われれば、段階シフトを止める／ロールバックする（Day 2）。設定変更で直す場合は、変更をパイプライン経由にし（Day 3のゲートと証跡）、アラーム・トレース・ログのリンクをインシデント記録に残す。週末ハンズオンの「検出→自動修復→証跡」は、この流れのうち安全に自動化できる部分（例：既知パターンの再起動やスケール）を切り取ったものである。

| 判断 | 選んだもの | 理由（役割分担） |
|---|---|---|
| 異常の検知 | SLOのバーンレートアラーム | 原因でなくユーザー影響で鳴らす |
| デプロイ時の停止条件 | 同じSLO信号を自動ロールバック条件に流用 | Day 2の「戻す速さ」を信号の質で担保する |
| 区間の特定 | X-Ray／Application Signalsのトレース | どこで遅れたかはトレースの仕事 |
| 原因の確定 | Logs Insights＋構造化ログ（相関ID付き） | 詳細と証拠はログの仕事 |
| コンテナ層の確認 | Container Insights | タスク／サービス単位の集計を自前で作らない |
| 影響範囲の確認 | Synthetics（外形）＋RUM（実ユーザー） | 内側の正常とユーザー体験の正常は別 |
| 横断の見方 | クロスアカウントオブザーバビリティ | モニタリングアカウントに集約し、見る／触るを分離 |

## 2. 試験の落とし穴（10分）

- 「CPUやメモリのアラームを増やせば可観測性は十分」→ 原因候補のアラームは誤報と見逃しの両方を生む。アラートの主役はユーザー影響（SLO／エラー率／遅延）であり、インフラ指標は原因調査の材料である。
- 「ログを全部メトリクスフィルターでアラーム化すればよい」→ ログ由来のアラームは重く遅く、パターン漏れも起きる。主役はメトリクス、ログは詳細と証拠、メトリクスフィルターは補助である。
- 「トレースを全リクエスト記録すれば原因が全部分かる」→ コストと負荷が破綻する。サンプリング前提で設計し、集計はメトリクス、深掘りはトレースと分担する。
- 「ユーザーIDをメトリクスのディメンションにすれば個別に追える」→ カーディナリティ爆発でコストと管理が破綻する。個別識別子はログ／トレースに置く。
- 「データが来ていないアラームは正常とみなしてよい」→ エージェント停止やタスク全滅では、最も重い障害で沈黙する。欠測自体を異常として扱う設計が要る。
- 「サーバー側が正常だからユーザーも正常」→ フロントの不具合や経路の問題は内側から見えない。Synthetics（外形）とRUM（実ユーザー）で外側を持つ。
- 「SLOは100%に設定するのが最も安全」→ エラーバジェットがゼロになり、変更を止める理由にしかならない。SLOは意思決定の物差しであり、現実的な目標と消費速度で運用する。
- 「マルチアカウントでは各アカウントを個別に見ればよい」→ 障害時に横断できず、全体像が見えない。モニタリングアカウントへ集約し、見る権限と触る権限を分離する。

## 3. ミニ問題（15分、答えは下）

1. 注文APIの障害検知を設計する。ユーザー影響を最速かつ誤報少なく検知するために最も適切なのはどれか。
   A. ECSタスクのCPU使用率に固定閾値アラームを設定し、超えたら即時通知する
   B. アプリケーションログのERROR行をすべてメトリクスフィルターでアラーム化する
   C. 注文APIの成功率と遅延にSLOを設定し、エラーバジェットの消費速度（バーンレート）で緊急度を刻んでアラームを鳴らす
   D. 全リクエストのトレースを記録し、遅いトレースが出たら通知する
2. ECS注文アプリで遅延が悪化し、SLOアラームが鳴った。原因特定の進め方として最も適切なのはどれか。
   A. まず全サービスのログを時系列に読み、怪しい行を探す
   B. トレース／サービスマップで遅い区間を絞り、相関ID付き構造化ログをLogs Insightsで検索して原因を確定し、Container Insights等で裏付ける
   C. メトリクスのダッシュボードだけを見て、最も高いグラフのサービスを原因と断定する
   D. Syntheticsのcanaryを増やし、外形監視の結果だけで原因を特定する
3. 複数アカウントで運用するシステムの可観測性設計として最も適切なのはどれか。
   A. クロスアカウントオブザーバビリティでモニタリングアカウントへメトリクス・ログ・トレースを集約し、見る権限と変更権限を分離する
   B. 各アカウントのダッシュボードをブックマークし、障害時に順に開く
   C. 全アカウントのログを1つのアカウントへコピーし、元のログは削除する
   D. 本番アカウントに全アカウントへの変更権限を集中させ、監視と修復を同じ場所で行う

### 答え・解説

1. **C**。アラートは原因でなくユーザー影響で鳴らすのが芯であり、バーンレートで緊急度を刻むことで、急速な悪化は即時、緩やかな消費は計画的対応に振り分けられる。Aは原因候補のアラームで、CPUが高くてもユーザーが無事な場合に誤報し、逆にCPU正常でもエラーが増える障害を見逃す。Bはログ由来アラームへの全面依存で、重く遅くパターン漏れも起きる。Dはサンプリング前提を無視しており、全件記録はコストと負荷で破綻する。
2. **B**。メトリクス／SLOで気づき、トレースで区間を絞り、ログで原因を確定する降下順序である。相関ID付き構造化ログがあるから、トレースから該当ログへ直接降りられる。Aは絞り込みなしのログ読みで遅く当たらない。Cは「高いグラフ＝原因」の短絡で、相関と因果を混同している。Dの外形監視は影響範囲の確認には有効だが、内部の原因特定はできない。
3. **A**。集約先を1つ作り、見る権限と触る権限を分離するのがマルチアカウント可観測性の定石であり、Security Hub集約（Day 3）と同じ発想である。Bは障害時に横断できず全体像が見えない。Cはコピーと削除で証跡と原本性を損ない、集約の仕組み自体も誤解している。Dは変更権限の集中で、集約が攻撃・誤操作の影響範囲（blast radius）を広げてしまう。

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①メトリクス・ログ・トレースの役割分担と降下順序を1行。②SLO／エラーバジェット／バーンレートでアラートを鳴らす考え方を1行。③Synthetics／RUMとクロスアカウント集約の位置づけを1行。
- 弱点メモ：複合アラームと異常検出の使い分け、X-Ray／ADOTとサンプリング、Application Signalsの役割、欠測の扱いのうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は「検出」の形を作った。明日は運用自動化（検出→自動修復の制御：サーキットブレーカー・承認・証跡）に進み、週末ハンズオンで1本通す。

## 関連

- `week6-kickoff.md` — 第6週キックオフ（Day 4の指定）
- `week6-day2-cicd-safe-deployment.md` — Day 2：CI/CDと安全なデプロイ（自動ロールバック条件＝今日の信号の使い先）
- `week6-day3-devsecops.md` — Day 3：DevSecOps（証跡とSecurity Hub集約、今日のログ／トレースと対になる記録）
- `week3-day2-ecs-eks-fargate.md` — 第3週：ECS／EKSとFargate（Container Insightsの対象）
- `week4-day4-detection-audit.md` — 第4週：検出と監査（CloudTrail等の証跡、集約の発想）

</div>


<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Day 4 (Thu 12/17) Study Sheet: Observability — Alert on User Impact, Then Descend into Traces and Logs for the Cause

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 5 (Operational Excellence and Automation), Task 5.3. Day 2 delivered changes safely; Day 3 judged "is this change allowed in?" Today is about **how to keep watching delivered changes, how to notice anomalies, and how to descend to the cause**. The core judgment: "logs, metrics, and traces divide labor; they do not substitute for each other. Alert on user impact (SLO), not on causes, and descend into traces and logs to identify the cause." Tomorrow (Fri 12/18) is operations automation, connecting today's detection to "fixing it automatically."

## 0. Review: connecting to Day 2 and Day 3 (10 min)

- Day 2's automatic rollback conditions are, in fact, observability design itself. A deployment that cannot answer "which metric, watched for how many minutes, at what threshold, triggers a rollback?" cannot be called safe. Today widens that "what to watch" from deployment time to everyday operations as a whole.
- Day 3's audit trail (records of scans, signatures, and approvals) documented "what was let in." Today's logs and traces document "how what was let in behaved in production." To say during an incident "when, and from which change, did it get worse?" you need both. That is why deployment markers (change times) are overlaid on dashboards.
- The first step of the weekend hands-on (detect → auto-remediate → audit trail) — "detect" — is today's topic. If detection is not tied to user impact, auto-remediation becomes a dangerous mechanism that "reacts to harmless anomalies and touches production." Today's design is the safety condition for tomorrow's automation and the weekend hands-on.

## 1. Core decision framework (25 min)

### 1.1 Division of labor among the three signals: metrics, logs, traces

- **Metrics** are the signal for seeing "when, and how bad" cheaply, over long periods, in aggregate. As time-series numbers they headline alarms and dashboards, but they do not tell you "why." **Logs** are the detail of "what happened in that one case" and become evidence for the cause, but they are heavy to aggregate continuously; searching and reading them is the main mode. **Traces** connect "which services one request passed through and where it spent time," and are used to pinpoint bottlenecks in distributed systems.
- The three are not substitutes; there is an order of descent: notice the anomaly with metrics (or an SLO alarm) → narrow the slow or failing segment with traces → read the detailed cause in that segment's logs. The reverse direction (noticing anomalies by staring at logs, or asserting a cause from metrics alone) is either slow or wrong.
- Structured logs and correlation IDs are the premise that makes this descent possible. If logs carry fields such as request ID / trace ID, service name, outcome, and duration, you can jump from a trace to the matching logs in one click. Free-text-only logs can be searched but cannot be aggregated or correlated.
- Watch cardinality (the number of dimension combinations). Put a user ID or request ID in a metric dimension and the metrics explode, breaking cost and manageability. The standard is to keep individual identifiers in logs and traces, and keep metrics coarse — service, operation, endpoint level.

| Signal | Question it answers | Main AWS home | Poor use |
|---|---|---|---|
| Metrics | When, and how bad (trend and threshold) | CloudWatch metrics, alarms | Identifying the cause of an individual request |
| Logs | What happened in that one case (detail and evidence) | CloudWatch Logs, Logs Insights | Continuously aggregated alarms (heavy and slow) |
| Traces | Where it went and where it slowed (segment pinpointing) | X-Ray / ADOT, Application Signals | A complete record of every request (sampling is assumed) |

### 1.2 CloudWatch: designing metrics, logs, and alarms

- Think of CloudWatch metrics in two layers: what AWS services emit by default, and custom metrics (business indicators the application emits itself). Infrastructure CPU and ALB 5xx alone do not tell you "did the order complete?" Measure business-critical success and failure (order completion rate, payment success rate) explicitly, as custom metrics or as SLOs in Application Signals, covered below.
- How CloudWatch Logs features divide: **Logs Insights** is query analysis over logs (filter, aggregate, sort), used for incident investigation and understanding trends. A **metric filter** builds a metric from a log pattern (for example, `ERROR` or a specific error code) and connects it to an alarm; use it when an anomaly only appears in logs and needs alarming. Still, metrics headline alarms, and log-derived metrics are supporting actors.
- Three essentials of alarm design. (1) **Composite alarms**: combine multiple alarms with AND/OR — for example, "error rate up AND latency degraded" — to reduce false alarms from one-off wobbles. (2) **Anomaly detection**: learns the expected range from past patterns and detects "different from usual," which fixed thresholds miss. It suits metrics with daily or weekly waves, but needs a learning period and is less explainable than a fixed threshold. (3) **Handling missing data**: when the absence of data is itself the anomaly (agent stopped, all tasks dead), configure missing data to be treated as alarming. An alarm that reads "no data = healthy" stays silent during the most severe failures.
- The alarm action is also part of the design: notify (to people via SNS), trigger auto-remediation (EventBridge / SSM Automation, tomorrow), or trigger automatic deployment rollback (Day 2). For the same anomaly, choose among "just tell a human," "roll back automatically," and "fix automatically" based on severity and confidence.
- Container Insights aggregates metrics and logs at the cluster, service, and task level for ECS/EKS. You get "ECS task CPU/memory, restarts, and per-service aggregation" without assembling it yourself. But it does not reveal latency or error reasons inside the application, so combine it with application metrics and traces.

### 1.3 Traces and the outside view: X-Ray/ADOT, Synthetics, RUM

- AWS X-Ray is the distributed tracing service; its service map and trace details show "which segment is slow or failing." ADOT (AWS Distro for OpenTelemetry) is OpenTelemetry-based instrumentation and collection, the path from vendor-neutral instrumentation to X-Ray and CloudWatch. The strong reading, for the exam and in practice, is "standardize instrumentation on OpenTelemetry, and receive it on the AWS side."
- Sampling is a premise of tracing. Recording every request makes cost and load explode, so normally only a portion is sampled. The design essentials: do not think of the sampling rate as fixed only — shape it so errors and slow requests are more likely to be kept — and, given sampling, do not read "not in the traces" as "did not happen." Keep the division: metrics are the truth for aggregation; traces are for individual deep dives.
- CloudWatch Synthetics is outside-in monitoring (canaries). It periodically sends synthetic requests to endpoints and measures "is it usable from the outside?" Outages during hours with no users, and DNS, certificate, or path problems, are hard to see in internal metrics; outside-in monitoring catches them.
- CloudWatch RUM (Real User Monitoring) measures real users' browser-side experience (page rendering, JS errors, API call success and failure). Even when the server side is healthy, a front-end bug or regional latency can break the user experience, and that layer is only visible in RUM. Synthetics (synthetic, active) and RUM (real users, passive) are not substitutes; together with internal metrics and traces they give both the outside and inside views.

### 1.4 SLOs, error budgets, and Application Signals

- The SLI (indicator), SLO (objective), and error budget (the budget of allowable failure) idea: if the SLO is "order API success rate of 99.9% over 30 days," the allowable failure is just 0.1%, and that is the error budget. While plenty of budget remains, change speed can take priority; when consumption is fast (a high burn rate), restoring reliability takes priority over adding features. It becomes the yardstick for that decision.
- The core is to alert not on "causes" but on "the rate at which the budget is burning." CPU at 80% is a cause candidate, not user impact. Step the urgency by burn rate: burning fast in a short window means respond immediately; burning slowly means handle it during business hours. This reduces both being woken at night for harmless infrastructure anomalies and missing user impact that progresses quietly.
- CloudWatch Application Signals automatically measures availability, latency, and errors per application service, and lets you set and monitor SLOs. On the premise of OpenTelemetry instrumentation, you see the service map, SLO attainment, and error budget consumption in one place. Position it as "the layer that bundles metrics and traces into the judgment form called an SLO"; hold that role rather than asserting detailed specifications of individual features.
- An SLO that is too strict or too loose does not function. A 100% objective means zero budget and becomes nothing but a reason to stop changes. Conversely, an SLO on an indicator unrelated to user impact (such as an internal job's success rate) rings with nobody able to act. Tie SLOs to "the experience promised to users," and always attach a link to the response procedure (runbook) on the alarm.

### 1.5 Multi-account aggregation and worked scenario: latency and error rate rise in the ECS order app

- In multi-account setups, dashboards scattered across accounts cannot be traversed during an incident. With CloudWatch cross-account observability, a **monitoring account** aggregates and views metrics, logs, and traces from a set of **source accounts**. Sharing settings (what the source side shares) and acceptance (on the monitoring side) control the scope; the operations team sees the whole from one account and descends into individual accounts when needed. It is the same "build one aggregation point" idea as Week 2's Organizations design and Day 3's Security Hub aggregation.
- Aggregation does not dissolve permission separation: the monitoring account is a place for "seeing," not a place to concentrate change permissions over each account. Separating the permission to see from the permission to touch is the safety condition of aggregation design.

Requirement: in the Day 2 / Day 3 production web app (ECS on Fargate + ALB, Aurora, blue/green with staged shifting, security gates attached), the order API's latency and error rate have risen. Detect user impact as fast as possible, identify the cause, and roll back automatically if needed.

1. **Detection (alert on the SLO)**: set SLOs on the order API's success rate and latency in Application Signals, and alarm on the error budget burn rate. During a staged shift right after deployment, the same signal becomes Day 2's automatic rollback condition (fast burn = immediate rollback). In steady state, step it: fast burn notifies immediately; slow burn is handled during business hours.
2. **Pinpointing the segment (descend into traces)**: from the alarm, open the Application Signals / X-Ray service map and narrow whether the slow segment is "order service → Aurora" or "order service → external payment API." ADOT / OpenTelemetry instrumentation correlates trace IDs with logs.
3. **Confirming the cause (descend into logs)**: search that segment's logs in Logs Insights, filtering by trace ID and error code. If, for example, "Aurora connection wait timeouts" appear, cross-check task count and CPU/memory in Container Insights against Aurora-side connection metrics, and form a causal hypothesis such as "the connection pool is insufficient for the scaled-out task count."
4. **Checking the outside (Synthetics / RUM)**: confirm whether Synthetics canaries are also failing from outside and whether real-user errors are rising in RUM, to separate the impact scope (all users, or a specific region or screen). If only the inside is bad and the outside is normal, the impact may be limited.
5. **Judgment and audit trail**: if the latest deployment is suspected, stop the staged shift or roll back (Day 2). If the fix is a configuration change, route it through the pipeline (Day 3's gates and audit trail), and leave links to the alarm, traces, and logs in the incident record. The weekend hands-on's "detect → auto-remediate → audit trail" carves out the safely automatable part of this flow (for example, restarting or scaling for a known pattern).

| Decision | Chosen | Reason (division of labor) |
|---|---|---|
| Anomaly detection | SLO burn-rate alarm | Alert on user impact, not on causes |
| Deployment stop condition | Reuse the same SLO signal as the automatic rollback condition | Day 2's "rollback speed" is backed by signal quality |
| Segment pinpointing | X-Ray / Application Signals traces | "Where it slowed" is the trace's job |
| Cause confirmation | Logs Insights + structured logs (with correlation IDs) | Detail and evidence are the log's job |
| Container layer check | Container Insights | Do not hand-build per-task/per-service aggregation |
| Impact scope check | Synthetics (outside-in) + RUM (real users) | Internal health and user-experience health are different things |
| Cross-account view | Cross-account observability | Aggregate into a monitoring account; separate seeing from touching |

## 2. Exam traps (10 min)

- "More CPU and memory alarms mean observability is sufficient" → Alarms on cause candidates produce both false alarms and misses. The headline of alerting is user impact (SLO / error rate / latency); infrastructure indicators are material for cause investigation.
- "Turn all logs into alarms with metric filters" → Log-derived alarms are heavy, slow, and prone to pattern gaps. Metrics headline; logs provide detail and evidence; metric filters support.
- "Record traces for every request and every cause becomes clear" → Cost and load break down. Design on the premise of sampling: aggregation in metrics, deep dives in traces.
- "Put the user ID in a metric dimension to track individuals" → Cardinality explosion breaks cost and manageability. Individual identifiers belong in logs and traces.
- "An alarm with no data can be treated as healthy" → With a stopped agent or all tasks dead, it stays silent during the most severe failure. Design missing data itself as an anomaly.
- "The server side is healthy, so users are fine" → Front-end bugs and path problems are invisible from inside. Hold the outside view with Synthetics (outside-in) and RUM (real users).
- "Setting the SLO to 100% is safest" → The error budget becomes zero and it turns into nothing but a reason to stop changes. An SLO is a decision yardstick; operate it with a realistic objective and burn rate.
- "In multi-account setups, just look at each account individually" → You cannot traverse accounts during an incident and never see the whole picture. Aggregate into a monitoring account and separate seeing from touching permissions.

## 3. Mini-questions (15 min, answers below)

1. You design failure detection for an order API. To detect user impact as fast as possible with few false alarms, which is most appropriate?
   A. Set a fixed-threshold alarm on ECS task CPU utilization and notify immediately when exceeded
   B. Turn every ERROR line in the application log into an alarm via metric filters
   C. Set SLOs on the order API's success rate and latency, and alarm with urgency stepped by the error budget consumption rate (burn rate)
   D. Record traces for all requests and notify when a slow trace appears
2. Latency degrades in the ECS order app and the SLO alarm fires. Which approach to identifying the cause is most appropriate?
   A. First read all services' logs in chronological order and look for suspicious lines
   B. Narrow the slow segment with traces / the service map, search structured logs with correlation IDs in Logs Insights to confirm the cause, and corroborate with Container Insights and similar signals
   C. Look only at the metrics dashboard and declare the service with the highest graph to be the cause
   D. Add more Synthetics canaries and identify the cause from outside-in monitoring results alone
3. Which observability design is most appropriate for a system operated across multiple accounts?
   A. Use cross-account observability to aggregate metrics, logs, and traces into a monitoring account, separating seeing permissions from change permissions
   B. Bookmark each account's dashboard and open them in turn during an incident
   C. Copy all accounts' logs into one account and delete the original logs
   D. Concentrate change permissions over all accounts in the production account and do monitoring and remediation in the same place

### Answers and explanations

1. **C**. The core is alerting on user impact, not causes, and stepping urgency by burn rate routes rapid degradation to immediate response and slow consumption to planned handling. A alarms on a cause candidate: it false-alarms when CPU is high but users are fine, and misses failures where errors rise while CPU is normal. B depends entirely on log-derived alarms, which are heavy, slow, and prone to pattern gaps. D ignores the sampling premise; recording everything breaks down on cost and load.
2. **B**. This is the descent order: notice with metrics/SLO, narrow the segment with traces, confirm the cause with logs. Structured logs with correlation IDs let you descend directly from a trace to the matching logs. A is unfiltered log reading — slow and unlikely to hit. C short-circuits "highest graph = cause," confusing correlation with causation. D's outside-in monitoring is effective for confirming impact scope but cannot identify internal causes.
3. **A**. Building one aggregation point and separating seeing from touching permissions is the standard for multi-account observability, the same idea as Security Hub aggregation (Day 3). B cannot traverse accounts during an incident and never shows the whole picture. C damages the audit trail and originality through copying and deletion, and misunderstands the aggregation mechanism itself. D concentrates change permissions, so aggregation widens the blast radius of attacks and mistakes.

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the division of labor among metrics, logs, and traces and the descent order, one line. (2) Alerting by SLO / error budget / burn rate, one line. (3) Where Synthetics/RUM and cross-account aggregation fit, one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — choosing between composite alarms and anomaly detection, X-Ray/ADOT and sampling, the role of Application Signals, and handling missing data.
- Connection to tomorrow: today you built the shape of "detection." Tomorrow moves to operations automation (controlling detect → auto-remediate: circuit breakers, approvals, audit trail), and the weekend hands-on runs it end to end.

## Related

- `week6-kickoff.md` — Week 6 kickoff (the Day 4 specification)
- `week6-day2-cicd-safe-deployment.md` — Day 2: CI/CD and safe deployment (automatic rollback conditions = where today's signals are used)
- `week6-day3-devsecops.md` — Day 3: DevSecOps (audit trail and Security Hub aggregation, the record paired with today's logs/traces)
- `week3-day2-ecs-eks-fargate.md` — Week 3: ECS/EKS and Fargate (the target of Container Insights)
- `week4-day4-detection-audit.md` — Week 4: detection and audit (CloudTrail and other audit trails, the aggregation idea)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
