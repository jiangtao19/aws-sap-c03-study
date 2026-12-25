<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 Day 4（木 12/24）学習シート：回復力の検証 — FISとGameDayで「戻せる」を実績に変える

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野④（回復力・移行・事業継続性）。今日の芯は「設計した回復力は、試して初めて実績になる。検証とは無計画に壊すことではなく、仮説を立て、小さく障害を注入し、利用者への影響を観測し、止める条件で守り、学びを改善に戻す実験である」。Day 1のRTO/RPO、Day 2のDR方式、Day 3の切り替え・切り戻しは、すべて「そうなるはず」という主張であり、今日はその主張を証拠に変える方法を学ぶ。

## 0. 復習：Day 1〜3とのつなぎ（10分）

- Day 1では、RTOは復元テストの実測で裏付けて初めて意味を持つと学んだ。バックアップが存在することと、必要な時点のデータを鍵と一緒に取り出して業務を再開できることは別である。復元テストは、今日扱う検証の最も基本的な形である。
- Day 2では、DR4方式をRTO/RPOとコストの階段として選び、切替テストとフェイルバックの重要性に触れた。フェイルオーバー手順が文書にあるだけでは、DNSのTTL、接続先の切り替え、複製遅延、権限不足といった現実の穴は見つからない。実際に切り替えて時間を測ることで、設計上のRTOと実測RTOの差が見える。
- Day 3の移行でも、テスト起動と切り戻し確保が型だった。検証は移行後も続く。移した先でAZ障害やインスタンス喪失が起きたとき、想定どおり冗長化が働くかは、移行完了とは別の問いである。

## 1. 中核の判断フレームワーク（25分）

### 1.1 検証の型：仮説、定常状態、小さな注入、停止条件

- 障害注入（fault injection／カオスエンジニアリング）の出発点は「壊してみる」ではなく仮説である。例えば「1つのAZのECSタスクが全て止まっても、残りのAZで注文成功率は99%以上を維持し、5分以内に容量が回復する」のように、利用者から見える定常状態（steady state）の指標で書く。CPU使用率のような内部指標だけでは、利用者が困っているかどうかは分からない。
- 影響範囲（blast radius）は小さく始めて段階的に広げる。1台のインスタンス、1つのタスク、1つのAZ、リージョン切替の順に、前の段階で仮説が成り立ってから次へ進む。最初から最大規模の障害を本番で起こすのは検証ではなく事故である。
- 実験には必ず停止条件（stop condition）と戻し方を用意する。エラー率やレイテンシのアラームが閾値を超えたら自動で実験を止める、担当者がいつでも手動停止できる、影響を受けたリソースの復旧手順が決まっている、の3点が揃って初めて本番でも実施できる。観測（メトリクス、ログ、トレース、アラーム）が整っていない状態での注入は、結果を判定できないため意味が薄い。

### 1.2 AWS Fault Injection Service（FIS）：管理された障害注入

- **AWS Fault Injection Service（FIS）**は、障害注入実験を定義・実行・停止するためのマネージドサービスである。実験テンプレートに、対象（ターゲット：タグやリソースIDで絞る）、アクション（何を起こすか）、停止条件（CloudWatchアラーム）、実行用IAMロールを定義し、実験として実行する。対象をタグで絞ることで、影響範囲を意図した範囲に限定できる。
- 代表的なアクションには、EC2インスタンスの停止・終了、ECSタスクの停止、ネットワーク遅延やパケットロスの注入、EBSのI/O一時停止、RDSのフェイルオーバーなどがある。AZ障害やリージョン間の接続障害を模す既製のシナリオも用意されており、個別アクションを組み立てる手間を減らせる。
- 試験での見分け方は、「障害を意図的に起こして回復力を確かめる」要件にはFIS、「障害を検出して自動修復する」要件には第6週で学んだConfig＋SSM Automation等の自動化、「障害を監視する」要件にはCloudWatch、という役割分担である。FISは直す仕組みではなく、直るかどうかを確かめる仕組みである。
- FIS実験の安全設計は、対象の絞り込み（タグ）、停止条件アラーム、最小権限の実行ロール、実施時間帯と関係者への周知、の組み合わせである。どれか1つでも欠けると、本番実験の前提が崩れる。

### 1.3 GameDay：人と手順まで含めた検証

- **GameDay**は、障害シナリオをチームで実際に演習し、技術だけでなく人・手順・連絡体制まで検証する取り組みである。FISが「システムが自動で回復するか」を確かめるのに対し、GameDayは「アラームに気づけるか、ランブックどおりに動けるか、判断と連絡が滞らないか」を確かめる。
- 形式は段階がある。机上演習（tabletop：シナリオを読み、手順と判断を口頭で確認する）、ステージングでの実演習、本番での小規模な障害注入を含む演習、の順に負荷と得られる証拠が増える。いきなり本番で大規模にやるのではなく、机上で手順の穴を潰してから実地に進むのが定石である。
- GameDayの成果物は「無事に終わった」ことではなく、発見事項（findings）のリストである。アラームが遅い、ランブックの手順が古い、権限が足りずに操作できない、連絡先が分からない、といった発見を、優先順位を付けて改善バックログに入れ、修正後に再演習して閉じる。発見を記録しない演習は、次に同じ穴で止まる。

### 1.4 検証の段階と、得られる証拠

| 段階 | やること | 主に確かめるもの | 得られる証拠 |
|---|---|---|---|
| 復元テスト | バックアップから実際に復元する | データと鍵が揃い、業務を再開できるか | 実測RTO、復元できた時点（実測RPO） |
| 机上演習 | シナリオとランブックを読み合わせる | 手順・判断・連絡の穴 | 手順の修正点、役割の明確化 |
| 小規模な障害注入 | FISで1台・1タスク等を止める | 自動回復、冗長化、アラーム | 回復時間、利用者指標への影響 |
| AZ・リージョン級の演習 | AZ障害模擬、DR切替の実演 | 容量、切替手順、フェイルバック | 実測RTO/RPO、切替の所要時間 |
| GameDay（総合） | 人・手順・連絡まで通して演習 | 組織としての対応力 | 発見事項と改善バックログ |

- 段階を上げるほど証拠は強くなるが、リスクと調整コストも上がる。要件（RTO/RPOの厳しさ、規制、利用者への影響）に応じて、どこまでの段階をどの頻度で回すかを決める。重要なシステムほど、定期的な再検証が要る。設計も依存先も時間とともに変わるため、1年前の演習結果は今の回復力を保証しない。

### 1.5 通しシナリオ：注文アプリのAZ障害を検証する

- 前提：注文アプリはECS（複数AZ）＋Aurora（Multi-AZ）＋S3で構成され、要件は「1つのAZが落ちても注文を受け続け、RTOは実質ゼロ（無停止）、データ損失なし」である。設計上は満たしているはずだが、検証はまだである。
- 進め方：まず仮説を定常状態で書く。「1つのAZのECSタスクを全て停止しても、注文成功率は99%以上、p95レイテンシは通常の1.5倍以内、10分以内にタスク数が回復する」。次にFIS実験を定義する。対象は特定AZのタスクにタグで絞り、アクションはタスク停止、停止条件は注文エラー率のCloudWatchアラーム、実施は利用者の少ない時間帯に、関係者へ周知して行う。並行してGameDay形式にし、オンコール担当がアラーム検知からランブック確認までの動きを演習する。
- 起こり得る発見：残りのAZの容量が不足してタスクが起動できない、DB接続プールが枯渇する、アラームの閾値が緩くて検知が遅れる、ランブックの連絡先が古い。いずれも設計図の上では見えず、実験で初めて分かる。発見ごとに、容量予約やスケーリング設定、アラーム閾値、手順の更新といった改善を行い、同じ実験を再実行して仮説が成り立つことを確認する。
- 要件が変わると検証の重さも変わる。RTOが4時間でよいシステムなら、AZ級の無停止検証ではなく、バックアップ復元テストとDR切替の机上＋実演習で足りる場合が多い。逆に規制要件で定期的なDR演習の証跡が求められるなら、演習記録そのものが成果物になる。

## 2. 試験の落とし穴（10分）

- 「FISを使えば障害が自動で直る」→ FISは障害を注入して確かめる仕組みであり、修復は冗長化・自動スケーリング・自動修復の設計が担う。役割を取り違えない。
- 「本番で障害注入は危険だから、ステージングだけで十分」→ ステージングは本番の容量、データ量、依存関係、トラフィックを再現しきれない。停止条件と小さな影響範囲で守りながら、本番でも段階的に検証するのが回復力の考え方である。ただし無計画な本番注入は論外であり、安全設計が前提になる。
- 「最初からリージョン全体の障害を試す」→ 影響範囲は小さく始める。1台で仮説が崩れるシステムに、AZ級・リージョン級の実験は早い。
- 「停止条件なしで実験する」→ エラー率アラーム等による自動停止と、手動停止・復旧手順が揃わない実験は、本番では実施できない。
- 「バックアップがあるので復元テストは不要」→ Day 1の繰り返しである。復元して初めて、データ・鍵・手順が揃っていることが分かる。
- 「GameDayが無事に終わったので完了」→ 成果物は発見事項と改善である。発見をバックログに入れ、修正し、再演習して初めて検証の輪が閉じる。
- 「内部メトリクスが正常だったので成功」→ 判定は利用者から見える指標（成功率、レイテンシ）で行う。インフラが正常でも利用者が失敗していれば仮説は崩れている。
- 「1年前に演習したので今も大丈夫」→ 構成も依存先も変わる。重要なシステムほど定期的に再検証し、証跡を更新する。

## 3. ミニ問題（15分、答えは下）

1. 本番の注文アプリで、1つのAZのECSタスクが止まっても注文を受け続けられるかを検証したい。最も適切な進め方はどれか。
   - A. 利用者が最も多い時間帯に、全AZのタスクを同時に停止して限界を見る
   - B. 仮説を利用者指標で定義し、FISで対象AZのタスクに絞って停止し、エラー率アラームを停止条件として、利用者の少ない時間帯に実施する
   - C. ステージング環境で1回確認できたので、本番では検証しない
   - D. FIS実験を定義するが、停止条件は付けず、問題が起きたら手作業で戻す
2. DR設計ではRTO 4時間を主張しているが、実際にフェイルオーバーしたことは一度もない。次の一手として最も適切なものはどれか。
   - A. DR方式をMulti-Site Active/Activeへ格上げし、RTOの主張をさらに短くする
   - B. GameDayとして切替手順を通して演習し、実測RTOと手順の穴を記録して改善する
   - C. バックアップの取得頻度を上げて、RPOの主張を強める
   - D. 監視ダッシュボードを追加して、障害を早く見えるようにする
3. FISでAZ障害を模した実験を行ったところ、アプリは残りのAZで動き続けたが、DB接続エラーが多発し注文成功率が大きく下がった。調査すると、Auroraが単一AZ構成のままで、接続先の切替も検証されていなかった。この結果の受け止め方として最も適切なものはどれか。
   - A. 実験は失敗なので、二度と本番で障害注入を行わない
   - B. アプリ層は仮説どおりだったため、全体として成功と記録する
   - C. 発見事項として、AuroraのMulti-AZ化と接続切替の検証を改善バックログに入れ、修正後に同じ実験を再実行する
   - D. 停止条件アラームが働いたので、設計変更は不要である

<details>
<summary>答え・解説</summary>

1. **B**。仮説を利用者指標で定義し、影響範囲を1つのAZに絞り、停止条件アラームで守り、時間帯を選ぶのが検証の型である。Aは影響範囲が最大で無計画であり、Cはステージングと本番の差を無視している。Dは停止条件がなく、本番実験の前提を欠く。
2. **B**。主張しているRTOは、実際に切り替えて測るまで実績にならない。GameDayで手順を通し、実測値と発見事項を得て改善するのが次の一手である。Aは検証なしに主張を強めるだけであり、CはRPO側の話で切替の未検証を解消しない。Dの監視は有用だが、切替そのものの証拠にはならない。
3. **C**。実験の目的は穴を見つけることであり、DB層の単一障害点が見つかったのは検証が機能した証拠である。発見を改善に入れ、修正後に再実験して閉じる。Aは検証そのものをやめる誤り、Bは利用者指標が崩れているのに成功とする誤り、Dは停止条件を設計の代わりにする誤りである。

</details>

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①検証の型（仮説→小さな注入→観測→停止条件→改善）を1行。②FIS（システムの自動回復を確かめる）とGameDay（人・手順・連絡を確かめる）の役割分担を1行。③復元テストからリージョン級演習までの段階と、得られる証拠の違いを1行。
- 弱点メモ：停止条件の設計、影響範囲の段階の上げ方、利用者指標での判定、発見事項を改善に閉じる流れのうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：明日Day 5は事業継続の統合判断であり、Day 1〜4のバックアップ・DR・移行・検証を1つの判断に束ね、分野③（コスト最適化）への橋渡しをする。週末の小さなDR演習では、今日の型（仮説、停止条件、実測）を使って実際に時間を測る。

## 関連

- `week7-day3-migration-decisions.md` — 第7週Day 3：移行の意思決定（テスト起動と切り戻しの土台）
- `week7-day2-multi-region-dr.md` — 第7週Day 2：マルチリージョンDR4方式（切替テストの対象）
- `week7-day1-rto-rpo-backup-design.md` — 第7週Day 1：RTO/RPOとバックアップ設計（復元テストの土台）
- `week7-kickoff.md` — 第7週キックオフ（Day 4の指定と、週末DR演習・チェックポイント）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Day 4 (Thu 12/24) Study Sheet: Validating Resilience — Turning "We Can Recover" into Evidence with FIS and GameDays

Time required: 60 minutes (review 10 + core 25 + traps 10 + questions 15). Domain 4 (resilience, migration, and business continuity). Today's core idea: "Designed resilience only becomes a track record once you test it. Validation is not breaking things at random; it is an experiment — state a hypothesis, inject a small failure, observe the user impact, guard it with stop conditions, and feed what you learn back into improvements." The RTO/RPO of Day 1, the DR strategies of Day 2, and the cutover and rollback of Day 3 are all claims of the form "this should happen"; today is about turning those claims into evidence.

## 0. Review: connecting to Days 1–3 (10 min)

- On Day 1, an RTO only means something once a restore test has measured it. A backup existing and being able to retrieve the data from the point you need, together with its keys, and resume the business are two different things. A restore test is the most basic form of the validation covered today.
- On Day 2, the four DR strategies were chosen as a staircase of RTO/RPO versus cost, with failover testing and failback flagged as essential. A failover procedure that only exists in a document will not reveal DNS TTLs, connection switching, replication lag, or missing permissions. Actually switching over and timing it exposes the gap between the designed RTO and the measured RTO.
- Migration on Day 3 followed the same pattern of test launches and keeping a rollback path. Validation continues after the move: whether redundancy behaves as expected when an AZ fails or an instance is lost in the new home is a separate question from the migration being complete.

## 1. Core decision framework (25 min)

### 1.1 The shape of validation: hypothesis, steady state, small injection, stop conditions

- Fault injection (chaos engineering) starts not with "let's break it" but with a hypothesis. Write it in terms of user-visible steady-state indicators, for example: "Even if every ECS task in one AZ stops, the order success rate stays at or above 99% on the remaining AZs, and capacity recovers within five minutes." Internal metrics such as CPU utilization alone cannot tell you whether users are actually suffering.
- Start with a small blast radius and widen it in stages: one instance, one task, one AZ, then a Region switchover, advancing only after the hypothesis holds at the previous stage. Causing the largest possible failure in production first is not validation; it is an incident.
- Every experiment needs stop conditions and a way back. An alarm on error rate or latency that halts the experiment automatically, an operator who can stop it manually at any time, and a defined recovery procedure for affected resources — only with all three in place can you run it in production. Injecting faults without observability (metrics, logs, traces, alarms) in place produces results you cannot judge, so it teaches little.

### 1.2 AWS Fault Injection Service (FIS): managed fault injection

- **AWS Fault Injection Service (FIS)** is the managed service for defining, running, and stopping fault-injection experiments. In an experiment template you define the targets (narrowed by tags or resource IDs), the actions (what happens), the stop conditions (CloudWatch alarms), and the IAM role used to run it, then execute it as an experiment. Narrowing targets by tag keeps the blast radius to exactly the intended scope.
- Representative actions include stopping or terminating EC2 instances, stopping ECS tasks, injecting network latency or packet loss, pausing EBS I/O, and forcing an RDS failover. Ready-made scenarios that mimic an AZ impairment or cross-Region connectivity loss are also provided, saving you from assembling individual actions.
- For the exam, keep the roles straight: "deliberately cause a failure to verify resilience" points to FIS; "detect a failure and remediate automatically" points to the automation from Week 6, such as Config plus SSM Automation; "monitor for failures" points to CloudWatch. FIS is not the mechanism that fixes things; it is the mechanism that checks whether they get fixed.
- Safe FIS experiment design is a combination of narrow targeting (tags), stop-condition alarms, a least-privilege execution role, and choosing the time window with stakeholders notified. Missing any one of these undermines the premise of running the experiment in production.

### 1.3 GameDays: validating people and procedures too

- A **GameDay** is a team exercise that rehearses a failure scenario and validates not only the technology but also the people, procedures, and communication paths. Where FIS checks "does the system recover automatically," a GameDay checks "do we notice the alarm, can we follow the runbook, and do decisions and communication keep flowing."
- The format comes in stages: a tabletop exercise (read the scenario and walk through procedures and decisions verbally), a hands-on exercise in staging, and an exercise that includes small-scale fault injection in production, in increasing order of load and of evidence obtained. The standard path is to close procedural holes at the table first, then move to live exercises, rather than starting large in production.
- The deliverable of a GameDay is not "it ended safely" but a list of findings. Alarms that fire late, runbook steps that are out of date, missing permissions that block an operation, unknown contact points — each finding goes into an improvement backlog with a priority, and is closed by fixing it and re-running the exercise. An exercise whose findings are not recorded will stall on the same hole next time.

### 1.4 Stages of validation and the evidence each produces

| Stage | What you do | Mainly verifies | Evidence obtained |
|---|---|---|---|
| Restore test | Actually restore from a backup | Data and keys are complete; the business can resume | Measured RTO; the point restored to (measured RPO) |
| Tabletop exercise | Read through the scenario and runbook together | Holes in procedures, decisions, communication | Procedure fixes; clarified roles |
| Small-scale fault injection | Use FIS to stop one instance, one task, etc. | Automatic recovery, redundancy, alarms | Recovery time; impact on user indicators |
| AZ/Region-level exercise | Simulate an AZ impairment; perform a DR switchover | Capacity, switchover procedure, failback | Measured RTO/RPO; switchover duration |
| GameDay (full) | Exercise people, procedures, and communication end to end | The organization's response capability | Findings and an improvement backlog |

- Higher stages produce stronger evidence but also higher risk and coordination cost. Decide how far to go, and how often, based on the requirements: how strict the RTO/RPO is, regulatory obligations, and user impact. The more important the system, the more it needs periodic revalidation. Designs and dependencies change over time, so an exercise from a year ago does not guarantee today's resilience.

### 1.5 Worked scenario: validating an AZ failure for the order application

- Premise: the order application runs on ECS across multiple AZs, Aurora in Multi-AZ, and S3, with the requirement "keep accepting orders even if one AZ goes down; effectively zero RTO (no downtime) and no data loss." The design should satisfy this, but it has never been validated.
- Approach: first write the hypothesis in steady-state terms: "Even if every ECS task in one AZ is stopped, the order success rate stays at or above 99%, p95 latency stays within 1.5× normal, and the task count recovers within ten minutes." Then define the FIS experiment: target only the tasks in one AZ by tag, use the stop-task action, set a CloudWatch alarm on the order error rate as the stop condition, and run it in a low-traffic window with stakeholders notified. Run it in GameDay form in parallel, so the on-call engineer rehearses the path from alarm detection to checking the runbook.
- Likely findings: the remaining AZs lack capacity so tasks cannot start; the database connection pool is exhausted; the alarm threshold is too loose so detection is slow; the runbook's contact list is stale. None of these are visible on a design diagram; the experiment is what reveals them. For each finding, make the improvement — capacity reservations or scaling settings, alarm thresholds, procedure updates — then re-run the same experiment to confirm the hypothesis now holds.
- If the requirements change, so does the weight of validation. For a system where a four-hour RTO is acceptable, a backup restore test plus a tabletop and live DR switchover exercise often suffice, rather than AZ-level no-downtime validation. Conversely, if regulations require evidence of periodic DR exercises, the exercise record itself becomes a deliverable.

## 2. Exam traps (10 min)

- "Using FIS fixes failures automatically" → FIS injects failures to verify; recovery is the job of redundancy, auto scaling, and automated remediation design. Do not swap the roles.
- "Fault injection in production is dangerous, so staging alone is enough" → Staging cannot fully reproduce production capacity, data volume, dependencies, and traffic. The resilience mindset is to validate in production too, in stages, guarded by stop conditions and a small blast radius. Unplanned production injection is out of the question; the safety design is the premise.
- "Test a whole-Region failure first" → Start with a small blast radius. For a system whose hypothesis already breaks with one instance, AZ- or Region-level experiments are premature.
- "Run the experiment without stop conditions" → Without automatic stopping via error-rate alarms and the like, plus manual stop and recovery procedures, an experiment cannot be run in production.
- "Backups exist, so restore tests are unnecessary" → Day 1 again. Only restoring proves that the data, keys, and procedure are all in place.
- "The GameDay ended safely, so we are done" → The deliverable is findings and improvements. The validation loop only closes when findings enter the backlog, get fixed, and are re-exercised.
- "Internal metrics looked normal, so it succeeded" → Judge by user-visible indicators such as success rate and latency. If users are failing while the infrastructure looks healthy, the hypothesis is broken.
- "We exercised a year ago, so we are still fine" → Configurations and dependencies change. Important systems need periodic revalidation and refreshed evidence.

## 3. Mini-questions (15 min, answers below)

1. You want to validate that the production order application keeps accepting orders even if the ECS tasks in one AZ stop. Which approach is most appropriate?
   - A. During the busiest hour, stop the tasks in all AZs simultaneously to find the limit
   - B. Define the hypothesis in user indicators, use FIS to stop only the tasks in the target AZ, set an error-rate alarm as the stop condition, and run it in a low-traffic window
   - C. It was confirmed once in staging, so do not validate in production
   - D. Define the FIS experiment without stop conditions, and recover manually if something goes wrong
2. The DR design claims a four-hour RTO, but an actual failover has never been performed. Which next step is most appropriate?
   - A. Upgrade the DR strategy to Multi-Site Active/Active and claim an even shorter RTO
   - B. Run the switchover procedure end to end as a GameDay, record the measured RTO and the holes in the procedure, and improve them
   - C. Increase backup frequency to strengthen the RPO claim
   - D. Add a monitoring dashboard so failures become visible sooner
3. An FIS experiment simulating an AZ impairment showed the application kept running on the remaining AZs, but database connection errors surged and the order success rate dropped sharply. Investigation found Aurora was still single-AZ and connection switching had never been validated. Which interpretation is most appropriate?
   - A. The experiment failed, so never inject faults in production again
   - B. The application layer behaved as hypothesized, so record the whole thing as a success
   - C. Treat it as a finding: put Aurora Multi-AZ and connection-switching validation into the improvement backlog, fix them, and re-run the same experiment
   - D. The stop-condition alarm worked, so no design change is needed

<details>
<summary>Answers and explanations</summary>

1. **B**. Defining the hypothesis in user indicators, narrowing the blast radius to one AZ, guarding it with a stop-condition alarm, and choosing the time window is the shape of validation. A maximizes the blast radius without a plan, C ignores the gap between staging and production, and D lacks stop conditions, a premise of production experiments.
2. **B**. A claimed RTO is not a track record until you actually switch over and measure it. Running the procedure as a GameDay to obtain measured values and findings, then improving, is the next step. A merely strengthens the claim without validation, C addresses RPO and does not resolve the untested switchover, and D's monitoring is useful but is not evidence about the switchover itself.
3. **C**. The purpose of the experiment is to find holes, and uncovering a single point of failure in the database layer is proof the validation worked. Put the finding into improvements, fix it, and re-run the experiment to close the loop. A wrongly abandons validation itself, B calls it a success while user indicators are broken, and D treats the stop condition as a substitute for design.

</details>

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the shape of validation (hypothesis → small injection → observation → stop conditions → improvement); (2) the division of roles between FIS (verifies automatic system recovery) and GameDays (verify people, procedures, and communication); (3) the stages from restore tests to Region-level exercises and how the evidence differs.
- Weakness memo: note, one line each, whichever of stop-condition design, how to widen the blast radius in stages, judging by user indicators, or closing findings into improvements you stumbled over explaining.
- Connection to tomorrow: Day 5 is integrated business-continuity judgment, bundling Days 1–4 — backup, DR, migration, and validation — into a single decision and bridging to Domain 3 (cost optimization). In the weekend's small DR exercise, you will actually measure time using today's pattern: hypothesis, stop conditions, and measurement.

## Related

- `week7-day3-migration-decisions.md` — Week 7 Day 3: Migration decisions (the basis of test launches and rollback)
- `week7-day2-multi-region-dr.md` — Week 7 Day 2: The four multi-Region DR strategies (what switchover tests exercise)
- `week7-day1-rto-rpo-backup-design.md` — Week 7 Day 1: RTO/RPO and backup design (the basis of restore tests)
- `week7-kickoff.md` — Week 7 kickoff (the Day 4 assignment, the weekend DR exercise, and checkpoints)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
