<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 Day 5（金 12/25）学習シート：事業継続の統合判断 — 要件・コスト・検証を1つの答えに束ねる

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野④（回復力・移行・事業継続性）の締めで、分野③（コスト最適化）への橋渡し。今日の芯は「事業継続の答えは、最も強いDR方式ではなく、業務影響から逆算したRTO/RPOを、払えるコストと運用できる複雑さの中で満たし、検証で裏付けた構成である」。Day 1〜4の部品（バックアップ、DR4方式、移行、検証）を、1つの判断手順に束ねる。

## 0. 復習：Day 1〜4とのつなぎ（10分）

- Day 1：RPOは取得頻度＋コピー遅延、保持期間は検知遅れ＋調査時間、RTOは復元テスト実測で裏付ける。バックアップは「攻撃者・誤操作の届かない場所に、鍵と一緒に」残して初めて意味を持つ。
- Day 2：DR4方式はRTO/RPOとコスト・複雑さの階段であり、試験では要件を満たす最も安い方式を選ぶ。データ層（Aurora Global Database、DynamoDB Global Tables、S3 CRR）と切替（Route 53、ARC、Global Accelerator）は別々に設計する。
- Day 3：移行方式は許容ダウンタイム・データ量と回線・変更範囲で決まり、切り戻しを確保したうえで切り替える。移行は事業継続の入口であり、移した先の回復力は別途設計・検証する。
- Day 4：設計した回復力は、仮説→小さな注入→観測→停止条件→改善の実験（FIS）と、人・手順・連絡の演習（GameDay）で実績に変える。未検証のRTO主張は、主張に過ぎない。

## 1. 中核の判断フレームワーク（25分）

### 1.1 出発点は業務影響分析（BIA）と階層分け

- 事業継続の設計は、技術ではなく業務影響分析（Business Impact Analysis）から始める。どの業務が止まると、どれくらいの時間で、どれだけの損失・規制違反・信用毀損になるかを見積もり、そこからシステムごとのRTO/RPOを決める。すべてのシステムに同じRTO/RPOを付けるのは、重要でないものに払い過ぎ、重要なものに払い足りない典型的な誤りである。
- 実務ではワークロードを階層（tier）に分ける。例えば注文受付はRTO数分・RPOほぼゼロ、帳票・分析はRTO数時間〜翌日・RPO数時間、開発環境は再構築でよい、といった具合である。試験問題でも「基幹は厳しく、周辺は緩く」という階層分けが示されたら、階層ごとに方式を変える選択肢が正解になりやすい。
- 依存関係の棚卸しもBIAの一部である。DNS、証明書、外部決済・メール等のサードパーティ、オンプレとの接続、Service Quotasの上限、デプロイ基盤そのもの——どれか1つが単一障害点なら、アプリ層をマルチリージョン化しても事業は止まる。切替先リージョンでクォータが足りずにスケールできない、という失敗は定番である。

### 1.2 統合判断の手順：要件→方式→コスト→検証

| 手順 | 決めること | 使う材料（Day） |
|---|---|---|
| 1. 要件を数字にする | 階層ごとのRTO/RPO、許容できる劣化運転の範囲 | BIA（今日）、Day 1 |
| 2. 方式を選ぶ | バックアップ設計、DR4方式のどこか、移行方式 | Day 1〜3 |
| 3. コストと複雑さで絞る | 要件を満たす中で最も安く、運用できる案 | Day 2、分野③への橋渡し（1.4） |
| 4. 切り替えと切り戻しを設計する | 検知、判断（自動／手動）、切替、フェイルバック | Day 2〜3 |
| 5. 検証で裏付ける | 復元テスト、FIS、GameDay、実測RTO/RPO | Day 4 |

- 手順の順序が重要である。方式から入ると過剰設計か不足のどちらかになり、コストから入ると要件を満たさない案が残る。試験の長文シナリオでは、まず要件の数字（RTO/RPO、ダウンタイム、データ量、予算）を拾い、次にその数字を満たさない選択肢を消し、残りの中で最も安く単純なものを選ぶ、という消去法が効く。
- 自動切替か手動切替かも判断点である。自動は速いが誤検知による不要なフェイルオーバー（とsplit-brain）のリスクがあり、手動は判断を挟めるがRTOに人の反応時間が入る。RTOが分単位なら自動化がほぼ必須であり、RTOが数時間なら、承認を挟む手動切替の方が安全で安い場合が多い。ARCの手動切替のように「判断は人、実行は自動化」という中間も選択肢になる。

### 1.3 劣化運転（degraded mode）と優先順位

- 事業継続は「全部動くか、全部止まるか」の二択ではない。障害時に中核機能だけを残し、周辺機能を止める劣化運転を設計しておくと、同じコストで実質のRTOを大きく改善できる。例えば注文受付は継続し、レコメンド・帳票・バッチは止める。読み取り専用モードで参照だけ可能にする、キューに溜めて後で処理する、といった形がある。
- 劣化運転は試験でも頻出の判断である。「リージョン障害時も注文は受け付けたいが、分析基盤は翌日復旧でよい」という要件では、全システムのActive/Activeではなく、中核だけを強い方式にし、周辺はBackup & Restoreに落とす案が正解になる。階層分け（1.1）と劣化運転は同じ考え方の表裏である。
- 優先順位は事前に決めて文書化し、GameDayで演習しておく。障害の最中に「何を止めてよいか」を議論し始めると、それ自体がRTOを食う。

### 1.4 コストの見方：分野③への橋渡し

- 回復力のコストは主に3つに分かれる。①常時払う待機コスト（セカンダリのコンピュート、複製、クロスリージョン転送）、②保管コスト（バックアップと保持期間、ストレージクラス）、③障害時だけ払うコスト（切替後のスケール、復元時の転送）。DR方式の階段を上がるほど①が増え、Backup & Restoreは①がほぼゼロで③に寄る。
- コスト最適化の第一手は「要件を満たす最も安い方式」であり、これはDay 2の原則そのものである。そのうえで、待機側を最小構成にして切替時にスケールする（Pilot Light／Warm Standbyの考え方）、バックアップの保持とストレージクラスを保持要件に合わせる、使わない複製や古いスナップショットを消す、といった削減が続く。逆に、RTO/RPO要件を満たさない削減は最適化ではなく要件違反である。
- 来週の分野③では、コンピュートの購入オプション（Savings Plans／Reserved Instances／Spot）、ストレージクラス、ネットワーク転送、コストの可視化と配賦を扱う。ただし年末年始は復習中心の軽めで進めるため、新規インプットは要点だけに絞り、第1〜7週の弱点とチェックポイントの口頭再現を中心にする。今日の「要件→方式→コスト」の順序は、分野③でもそのまま判断の軸になる。

### 1.5 通しシナリオ：注文アプリの事業継続を1枚にまとめる

- 前提：注文アプリ（ECS複数AZ＋Aurora＋S3、オンプレ基幹から移行済み）。BIAの結果、注文受付はRTO 15分・RPOほぼゼロ、帳票・分析はRTO翌営業日・RPO数時間、開発環境は再構築可。予算は「Active/Activeの常時二重化は払えない」水準である。
- 判断：注文受付はPilot Light〜Warm Standbyの範囲で設計する。データ層はAurora Global Databaseで継続複製しRPOをほぼゼロに寄せ、アプリ層はセカンダリに最小構成を置いて切替時にスケールする。切替はRoute 53ヘルスチェックとARCを組み合わせ、判断はオンコールの承認、実行は自動化する。帳票・分析はBackup & Restore（AWS Backupのクロスリージョンコピー＋Vault Lock）で十分であり、開発環境はIaCからの再構築に割り切る。劣化運転として、切替中はレコメンドと帳票を止め、注文受付を優先する。
- 裏付け：四半期ごとに復元テストとDR切替のGameDayを行い、実測RTO/RPOを記録する。FISでAZ障害を模し、劣化運転への移行を確認する。切替先リージョンのService Quotasは事前に引き上げておく。ここまで揃って初めて「RTO 15分」は主張ではなく実績になる。
- 要件が変われば答えも変わる。注文受付のRTOが4時間でよければBackup & Restore寄りに落として待機コストを削れる。逆に両リージョンでの書込みが必須になればMulti-Site Active/Activeと競合解決（Global Tablesのlast-writer-wins等）の設計が要り、コストと複雑さは跳ね上がる。試験では、この「要件が締まると答えがどう動くか」を追うことが得点になる。

## 2. 試験の落とし穴（10分）

- 「最も強いDR方式が最も良い」→ 要件を超えた方式は過剰設計であり、コストと複雑さで不正解になる。要件を満たす最も安い方式が正解である。
- 「全システムに同じRTO/RPO」→ BIAと階層分けを無視している。中核と周辺で方式を変える選択肢を疑う。
- 「マルチAZだから事業継続は万全」→ リージョン障害、アカウント侵害、誤削除、依存先の停止には効かない。障害の範囲ごとに設計する。
- 「自動フェイルオーバーにすればRTOはゼロ」→ 検知時間、DNS TTL、接続切替、複製遅延、誤検知のリスクが残る。実測と検証が要る。
- 「バックアップの保持を伸ばせばRPOが良くなる」→ 保持期間は「どこまで遡れるか」、RPOは「どれだけ失うか」であり別物である（Day 1）。
- 「コスト削減のため複製を止める」→ RPO要件を満たさなくなる削減は最適化ではない。要件の中で削る。
- 「切替先のクォータは障害時に申請すればよい」→ 上限緩和は即時とは限らない。事前に引き上げ、GameDayで確認する。
- 「劣化運転は手抜きである」→ 中核を守るための設計判断であり、要件に合えば正解になる。

## 3. ミニ問題（15分、答えは下）

1. 注文受付はRTO 15分・RPOほぼゼロ、帳票・分析はRTO翌営業日・RPO数時間、開発環境は再構築可という要件である。予算の制約で常時二重化はできない。最も適切な構成はどれか。
   - A. 全システムをMulti-Site Active/Activeにし、統一した方式で運用する
   - B. 注文受付はAurora Global Database＋セカンダリ最小構成のWarm Standby寄り、帳票・分析はBackup & Restore、開発環境はIaC再構築と階層ごとに方式を変える
   - C. 全システムをBackup & Restoreにし、待機コストをゼロにする
   - D. 注文受付だけをマルチAZ化し、リージョン障害は想定しない
2. DR切替のGameDayで、セカンダリリージョンでECSタスクがスケールできず、実測RTOが目標を大きく超えた。原因は切替先リージョンのService Quotasが不足していたことだった。次の一手として最も適切なものはどれか。
   - A. DR方式をActive/Activeに格上げして、切替そのものを不要にする
   - B. 切替先リージョンのクォータを事前に引き上げ、次回GameDayで実測RTOを再確認する
   - C. RTO目標を実測値に合わせて緩め、設計は変えない
   - D. バックアップ頻度を上げてRPOを改善する
3. リージョン障害時も注文受付は継続したいが、レコメンドと帳票は止まってもよい。コストを抑えつつ要件を満たす考え方として最も適切なものはどれか。
   - A. 全機能をActive/Activeにして、どの機能も止まらないようにする
   - B. 中核の注文受付だけを強いDR方式にし、周辺機能は劣化運転として止める前提で設計する
   - C. 全機能をBackup & Restoreにし、復旧まで全て止める
   - D. 障害時にその場で、止めてよい機能を会議で決める

<details>
<summary>答え・解説</summary>

1. **B**。BIAによる階層分けが芯であり、階層ごとに要件を満たす最も安い方式を選ぶ。Aは予算制約に反する過剰設計、Cは注文受付のRTO/RPOを満たさず、Dはリージョン障害という障害範囲を落としている。
2. **B**。発見事項は改善して再演習で閉じる（Day 4）。クォータは事前に引き上げるものであり、障害時の申請に頼らない。Aは根本原因と無関係な格上げ、Cは要件を実測に合わせる本末転倒、DはRPO側の話でRTO超過を解消しない。
3. **B**。劣化運転は中核を守るための設計判断であり、階層分けと同じ考え方である。Aは要件を超えた過剰設計、Cは注文受付の継続要件を満たさず、Dは事前に決めて演習しておくべき優先順位を障害時に決める誤りである。

</details>

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①BIAと階層分け（全システム同一RTO/RPOの誤り）を1行。②統合判断の手順（要件→方式→コスト→切替→検証）を1行。③劣化運転とコストの見方（待機・保管・障害時の3分類）を1行。
- 弱点メモ：自動／手動切替の線引き、クォータ等の依存関係、要件が締まったときに答えがどう動くか、のうち説明に詰まったものを1行ずつ残す。
- 週末への接続：週末の小さなDR演習では、今日の手順をそのまま使う。仮説と停止条件を決め、復元または切替を実際に計測し、実測RTO/RPOをメモする。来週（12/28〜1/3）は年末年始のため復習中心の軽めとし、分野③＋生成AIの新規インプットは要点だけ、第1〜7週の弱点とチェックポイントの口頭再現を中心にする。

## 関連

- `week7-day4-resilience-validation-fis-gameday.md` — 第7週Day 4：回復力の検証（FIS／GameDay）
- `week7-day3-migration-decisions.md` — 第7週Day 3：移行の意思決定
- `week7-day2-multi-region-dr.md` — 第7週Day 2：マルチリージョンDR4方式
- `week7-day1-rto-rpo-backup-design.md` — 第7週Day 1：RTO/RPOとバックアップ設計
- `week7-kickoff.md` — 第7週キックオフ（週末DR演習とチェックポイント3問）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Day 5 (Fri 12/25) Study Sheet: Integrated Business-Continuity Judgment — Binding Requirements, Cost, and Validation into One Answer

Time: 60 minutes (review 10 + core 25 + traps 10 + questions 15). The close of Domain 4 (resilience, migration, and business continuity) and a bridge into Domain 3 (cost optimization). Today's core: "the right business-continuity answer is not the strongest DR strategy, but a configuration that meets the RTO/RPO derived from business impact, within a cost you can pay and complexity you can operate, backed by validation." We bind the parts from Days 1–4 (backup, the four DR strategies, migration, validation) into one decision procedure.

## 0. Review: connecting to Days 1–4 (10 min)

- Day 1: RPO comes from backup frequency plus copy lag, retention from detection lag plus investigation time, and RTO is backed by measured restore tests. A backup only counts when it survives somewhere the attacker and the mistaken operator cannot reach, together with its keys.
- Day 2: The four DR strategies are a staircase of RTO/RPO versus cost and complexity, and on the exam you pick the cheapest strategy that meets the requirement. Design the data layer (Aurora Global Database, DynamoDB Global Tables, S3 CRR) and the switchover (Route 53, ARC, Global Accelerator) separately.
- Day 3: The migration approach is decided by tolerated downtime, data volume versus bandwidth, and how much you change, and you cut over with rollback secured. Migration is the entrance to business continuity; resilience at the destination is designed and validated separately.
- Day 4: Designed resilience becomes evidence through experiments (hypothesis → small injection → observation → stop conditions → improvement, with FIS) and exercises covering people, procedures, and communication (GameDays). An unvalidated RTO claim is only a claim.

## 1. Core decision framework (25 min)

### 1.1 Start from business impact analysis (BIA) and tiering

- Business-continuity design starts not from technology but from a Business Impact Analysis: which business stops, for how long, and with what loss, regulatory breach, or reputational damage — and from that, each system's RTO/RPO. Giving every system the same RTO/RPO is the classic error of overpaying for what does not matter and underpaying for what does.
- In practice, workloads are split into tiers. For example: order intake at RTO of minutes and RPO near zero, reporting and analytics at RTO of hours to next day and RPO of hours, and development environments that can simply be rebuilt. On the exam, when a scenario shows "strict for the core, loose for the periphery," the option that varies the strategy by tier is usually the right one.
- Inventorying dependencies is part of BIA. DNS, certificates, third parties such as payment and email, connectivity to on-premises, Service Quotas limits, the deployment platform itself — if any one of these is a single point of failure, the business stops even with a multi-Region app layer. Failing to scale in the failover Region because quotas are too low is a classic.

### 1.2 The integrated decision procedure: requirements → strategy → cost → validation

| Step | What you decide | Material (Day) |
|---|---|---|
| 1. Put requirements in numbers | RTO/RPO per tier, acceptable degraded operation | BIA (today), Day 1 |
| 2. Choose the strategy | Backup design, where on the four DR strategies, migration approach | Days 1–3 |
| 3. Narrow by cost and complexity | The cheapest, operable option that meets the requirement | Day 2, bridge to Domain 3 (1.4) |
| 4. Design switchover and failback | Detection, decision (automatic/manual), switch, failback | Days 2–3 |
| 5. Back it with validation | Restore tests, FIS, GameDays, measured RTO/RPO | Day 4 |

- The order matters. Starting from the strategy leads to over- or under-design; starting from cost leaves options that miss the requirement. In long exam scenarios, first extract the numbers (RTO/RPO, downtime, data volume, budget), eliminate options that miss them, then pick the cheapest and simplest of what remains.
- Automatic versus manual switchover is also a decision point. Automatic is fast but risks needless failover on false detection (and split-brain); manual lets a human judge but adds reaction time to the RTO. An RTO in minutes almost forces automation, while an RTO of hours often makes an approved manual switch safer and cheaper. A middle path, like ARC's manual switchover — human decides, automation executes — is also an option.

### 1.3 Degraded mode and priorities

- Business continuity is not a binary of "everything runs or everything stops." Designing degraded operation — keeping only core functions during a failure and stopping peripheral ones — can greatly improve the effective RTO at the same cost. For example, keep order intake running while stopping recommendations, reporting, and batch jobs; or offer read-only reference; or queue work for later processing.
- Degraded mode is a frequent exam judgment. Given "order intake must continue through a Region failure, but analytics can recover next day," the answer is not Active/Active for everything, but a strong strategy for the core only and Backup & Restore for the periphery. Tiering (1.1) and degraded mode are two sides of the same idea.
- Decide priorities in advance, document them, and rehearse them in a GameDay. Starting to debate "what may we stop?" during the incident itself eats the RTO.

### 1.4 How to see cost: a bridge to Domain 3

- The cost of resilience falls into three buckets: (1) always-on standby cost (secondary compute, replication, cross-Region transfer), (2) storage cost (backups, retention, storage classes), and (3) cost paid only during a failure (scaling after switchover, transfer during restore). Climbing the DR staircase grows (1); Backup & Restore keeps (1) near zero and shifts cost to (3).
- The first move in cost optimization is "the cheapest strategy that meets the requirement" — exactly the Day 2 principle. After that come reductions such as keeping the standby side minimal and scaling at switchover (the Pilot Light / Warm Standby idea), matching backup retention and storage class to the retention requirement, and deleting unused replication and old snapshots. Conversely, a cut that breaks the RTO/RPO requirement is not optimization; it is a requirement violation.
- Next week's Domain 3 covers compute purchasing options (Savings Plans / Reserved Instances / Spot), storage classes, network transfer, and cost visibility and allocation. Because the year-end/New Year week runs light and review-focused, new input stays to the essentials, centered on weak topics and oral recall of the checkpoints from Weeks 1–7. Today's order — requirements → strategy → cost — remains the decision axis in Domain 3 as well.

### 1.5 Worked scenario: the order application's business continuity on one page

- Premise: the order application (ECS across AZs + Aurora + S3, already migrated from the on-premises core). BIA results: order intake RTO 15 minutes and RPO near zero, reporting/analytics RTO next business day and RPO of hours, development environments rebuildable. The budget cannot pay for always-on Active/Active duplication.
- Decision: design order intake in the Pilot Light to Warm Standby range. The data layer replicates continuously with Aurora Global Database, pushing RPO toward zero; the app layer keeps a minimal footprint in the secondary and scales at switchover. Switchover combines Route 53 health checks with ARC: the on-call approves, automation executes. Reporting/analytics are fine with Backup & Restore (AWS Backup cross-Region copies plus Vault Lock), and development environments are rebuilt from IaC. As degraded operation, recommendations and reporting stop during switchover while order intake is prioritized.
- Backing: quarterly restore tests and DR switchover GameDays, recording measured RTO/RPO. FIS simulates an AZ failure to confirm the move into degraded mode. Service Quotas in the failover Region are raised in advance. Only with all of this does "RTO 15 minutes" become evidence rather than a claim.
- Change the requirement and the answer moves. If order intake could tolerate RTO of 4 hours, you could slide toward Backup & Restore and cut standby cost. If writes in both Regions became mandatory, Multi-Site Active/Active plus conflict resolution (such as Global Tables' last-writer-wins) would be required, and cost and complexity jump. On the exam, tracking how the answer moves as requirements tighten is where the points are.

## 2. Exam traps (10 min)

- "The strongest DR strategy is the best" → A strategy beyond the requirement is over-design and wrong on cost and complexity. The cheapest strategy that meets the requirement is correct.
- "The same RTO/RPO for every system" → This ignores BIA and tiering. Suspect the option that varies the strategy between core and periphery.
- "It's Multi-AZ, so business continuity is covered" → That does nothing for Region failure, account compromise, accidental deletion, or a dependency outage. Design per failure scope.
- "Automatic failover makes RTO zero" → Detection time, DNS TTL, connection switchover, replication lag, and false-detection risk remain. Measurement and validation are required.
- "Longer backup retention improves RPO" → Retention is "how far back you can go"; RPO is "how much you lose." They are different (Day 1).
- "Stop replication to cut cost" → A cut that breaks the RPO requirement is not optimization. Cut within the requirement.
- "We can request quota increases in the failover Region during the incident" → Limit increases are not guaranteed to be instant. Raise them in advance and confirm in a GameDay.
- "Degraded mode is cutting corners" → It is a design judgment to protect the core, and when it fits the requirement it is the correct answer.

## 3. Mini-questions (15 min, answers below)

1. Requirements: order intake RTO 15 minutes and RPO near zero, reporting/analytics RTO next business day and RPO of hours, development environments rebuildable. The budget cannot pay for always-on duplication. Which configuration is most appropriate?
   - A. Put every system on Multi-Site Active/Active and operate one uniform strategy
   - B. Vary the strategy by tier: order intake toward Warm Standby with Aurora Global Database and a minimal secondary, reporting/analytics on Backup & Restore, development rebuilt from IaC
   - C. Put every system on Backup & Restore and bring standby cost to zero
   - D. Make only order intake Multi-AZ and do not plan for Region failure
2. In a DR switchover GameDay, ECS tasks could not scale in the secondary Region and measured RTO far exceeded the target. The cause was insufficient Service Quotas in the failover Region. What is the most appropriate next step?
   - A. Upgrade the DR strategy to Active/Active so switchover itself becomes unnecessary
   - B. Raise quotas in the failover Region in advance and re-confirm measured RTO in the next GameDay
   - C. Relax the RTO target to match the measured value and leave the design unchanged
   - D. Increase backup frequency to improve RPO
3. Order intake must continue through a Region failure, but recommendations and reporting may stop. Which approach meets the requirement while controlling cost?
   - A. Make every function Active/Active so nothing ever stops
   - B. Give only the core order intake a strong DR strategy and design peripheral functions to stop as degraded operation
   - C. Put every function on Backup & Restore and stop everything until recovery
   - D. Decide in a meeting during the incident which functions may stop

<details>
<summary>Answers and explanations</summary>

1. **B**. Tiering from BIA is the core, choosing the cheapest strategy that meets each tier's requirement. A is over-design against the budget constraint, C misses order intake's RTO/RPO, and D drops the Region-failure scope.
2. **B**. Findings are fixed and closed by re-exercising (Day 4). Quotas are raised in advance; you do not rely on requesting them during an incident. A is an upgrade unrelated to the root cause, C puts the cart before the horse by fitting the requirement to the measurement, and D addresses RPO, not the RTO overrun.
3. **B**. Degraded operation is a design judgment to protect the core, the same idea as tiering. A is over-design beyond the requirement, C fails the order-intake continuity requirement, and D decides during the incident what should have been decided and rehearsed in advance.

</details>

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) BIA and tiering (the error of one RTO/RPO for everything); (2) the integrated decision procedure (requirements → strategy → cost → switchover → validation); (3) degraded mode and the three cost buckets (standby, storage, during-failure).
- Weakness memo: leave one line each for anything you stumbled explaining — the automatic/manual switchover line, dependencies such as quotas, and how the answer moves as requirements tighten.
- Connection to the weekend: the small weekend DR exercise uses today's procedure as-is. Set the hypothesis and stop conditions, actually time a restore or switchover, and note the measured RTO/RPO. Next week (12/28–1/3) runs light and review-focused for the year-end/New Year holidays: Domain 3 plus generative AI new input stays to the essentials, centered on weak topics and oral recall of the checkpoints from Weeks 1–7.

## Related

- `week7-day4-resilience-validation-fis-gameday.md` — Week 7 Day 4: Validating resilience (FIS / GameDays)
- `week7-day3-migration-decisions.md` — Week 7 Day 3: Migration decisions
- `week7-day2-multi-region-dr.md` — Week 7 Day 2: The four multi-Region DR strategies
- `week7-day1-rto-rpo-backup-design.md` — Week 7 Day 1: RTO/RPO and backup design
- `week7-kickoff.md` — Week 7 kickoff (weekend DR exercise and the three checkpoints)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();</script>
