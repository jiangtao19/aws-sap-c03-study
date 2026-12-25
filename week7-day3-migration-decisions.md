<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 Day 3（水 12/23）学習シート：移行の意思決定 — ダウンタイム・データ量・変える範囲で方式を選ぶ

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野④（回復力・移行・事業継続性）。今日の芯は「移行方式は、ツール名ではなく、許容ダウンタイム・移すデータ量と回線・アプリをどこまで変えるか、の3つで決まる。試験では、要件を満たす中で最も変更が小さく、切り戻しできる案を選ぶ」。Day 1・2で使ったRTO/RPOの考え方は、移行では「切り替え時に止めてよい時間」と「切り替え時点で失ってよい更新量」に姿を変えて効く。

## 0. 復習：Day 2「マルチリージョンDR4方式」とのつなぎ（10分）

- Day 2では、リージョン障害に備える4方式を「セカンダリで何が動いているか」で並べ、RTO/RPOを満たす中で最も安い方式を選んだ。今日は対象が「障害時の再開」から「今のシステムをAWSへ移す」へ変わるが、選び方は同じである。まず要件（ダウンタイム、データ量、期限、変えてよい範囲）で候補を絞り、残った中で最も単純で安いものを選ぶ。
- DRと移行は複製技術を共有する。継続複製（レプリケーション）で移行先を最新に保ち、切り替えの瞬間だけ止める、という設計は、Pilot Lightでデータを先にセカンダリへ置いておく発想と同じである。逆に、移行が終わった後の備え（バックアップ、DR、復元テスト）はDay 1・2の設計がそのまま要る。移行しただけでは回復力は手に入らない。
- 切り戻し（rollback）は、移行版のフェイルバックである。切り替え後に問題が出たら、元の環境へどう戻すか、その間にAWS側で受けた更新をどう扱うかまで決めて初めて移行計画になる。「移せた」ではなく「戻せる状態で移せた」が完成形である。

## 1. 中核の判断フレームワーク（25分）

### 1.1 移行の7つのR：アプリをどこまで変えるか

- まず「そのアプリを移すのか、変えるのか、やめるのか」を決めるのが7つのRである。ツール選択はその後である。変更が小さいほど移行は速くリスクは低いが、AWSのマネージドな利点は得にくい。変更が大きいほど利点は大きいが、時間と検証コストが増える。

| R | 意味 | 向く場面 | 注意 |
|---|---|---|---|
| Retire（廃止） | 使われていないアプリを止める | 利用実態のないシステム | 移行対象を減らす最も安い手。依存先の確認は要る |
| Retain（保持） | 今は移さずオンプレ等に残す | 規制・レイテンシ・期限の都合で移せない | 「永遠に残す」ではなく、再検討時期を決める |
| Rehost（リホスト） | ほぼそのままEC2等へ移す（lift and shift） | 期限が厳しい、大量のサーバー、変更リスクを避けたい | 運用負荷やライセンスはほぼそのまま持ち込む |
| Relocate（リロケート） | VMware等の基盤ごとAWSへ移す | VMware環境を大きく変えずに移したい | 基盤の制約も一緒に移る |
| Replatform（リプラットフォーム） | 小さな変更でマネージド化する（例：DBをRDSへ） | 運用負荷を下げたいが全面改修はしない | 互換性検証が要る。変更範囲を絞る |
| Repurchase（再購入） | SaaS等へ置き換える | CRM等、買った方が安い・速い | データ移行と業務プロセス変更が本体になる |
| Refactor／Re-architect（リファクタ） | クラウドネイティブに作り替える | スケール・俊敏性が事業要件 | 最も時間とコストが掛かる。移行と改修を分ける判断も要る |

- 試験の典型は「期限が短く、変更は最小限に」という条件でRefactorを選ぶ選択肢を落とし、Rehost／Replatformを選ぶ形である。逆に「運用負荷を下げたい」「マネージドに寄せたい」が明示されれば、Rehostのままでは要件を満たさない。

### 1.2 サーバー移行：Application Migration Service（MGN）と切り替え

- **AWS Application Migration Service（MGN）**は、オンプレ／他クラウドのサーバーをAWSへ継続複製し、切り替え時にEC2として起動するRehostの主力である。エージェントがブロックレベルで複製を続けるため、移行先はほぼ最新の状態に保たれ、切り替え時の停止は短くできる。テスト起動（test launch）で本番切り替え前に検証できる点が、切り戻し計画とセットで効く。
- 手順の型は、①複製開始→②テスト起動で動作・性能・依存関係を検証→③切り替え窓で最終同期→④本番起動とDNS／接続先の切り替え→⑤旧環境は切り戻し用に一定期間保持、である。旧環境をすぐ消すと、問題が出たときの戻り先がなくなる。
- 依存関係の見落としが移行失敗の定番である。アプリ単体が動いても、認証、ファイル共有、バッチ連携、ライセンスサーバー、固定IP前提の接続が残っていると切り替えは止まる。**Application Discovery Service**や**Migration Hub**で依存関係と進捗を可視化し、依存の強いもの同士を同じ移行ウェーブ（wave）にまとめるのが定石である。

### 1.3 DB移行：DMS、SCT、ダウンタイムの境目

- **AWS DMS（Database Migration Service）**は、DBの移行と継続複製（CDC：変更データキャプチャ）を担う。移行元を止めずに初期ロード＋差分適用を続け、切り替えの瞬間に接続先を替えることで、ダウンタイムを数分程度まで縮められる。ダウンタイムを数時間許容できるなら、ダンプ／リストアやスナップショット移行のような単純な方法で足りる場合もあり、ここが「要件を満たす中で最も単純な案」の分かれ目になる。
- 同種DB間（例：MySQL→RDS for MySQL）は移行が素直である。異種DB間（例：Oracle→Aurora PostgreSQL）では、スキーマ・ストアドプロシージャ・SQL方言の変換が要り、**AWS SCT（Schema Conversion Tool）**で変換し、手作業で直す部分を見積もる。変換できない要素が多いほど、ReplatformのつもりがRefactor級の工数になる。
- DMSの落とし穴は、①初期ロード中の移行元への負荷、②主キーのないテーブルやLOB等の複製制約、③切り替え後の検証（件数・整合性チェック）を省くこと、である。移行は「コピー完了」ではなく「検証済みで切り替え、戻せる」までが完了である。

| 許容ダウンタイム | DB移行の選び方 | 切り替え・切り戻しの要点 |
|---|---|---|
| 数時間〜（夜間窓で足りる） | ダンプ／リストア、スナップショット、DMSのフルロードのみ | 停止中に移し、検証してから開ける。戻しは旧DBを再開するだけ |
| 数分程度まで | DMSのフルロード＋CDCで継続複製し、接続先を切り替え | 複製遅延がゼロに近いことを確認して切り替える。切り替え後の更新の戻し方を決めておく |
| ほぼゼロ／無停止 | DMS継続複製＋アプリ側の二重書き込みや段階切り替え等の設計 | ツールだけでは無停止にならない。アプリ改修と検証の工数を引き受ける |

### 1.4 データ移行：DataSync、Snow系、回線の計算

- ファイル／オブジェクトの移行は**AWS DataSync**が主力で、NFS／SMB／S3／EFS／FSx等の間で、検証付きの高速転送とスケジュール実行ができる。オンライン移行が基本であり、回線帯域が足りるかが前提になる。
- 回線で運ぶと期限に間に合わない大量データ（数十TB〜PB級、回線が細い、期限が短い）では、**AWS Snowball Edge**等の物理輸送が候補になる。判断は感覚ではなく計算である。「データ量÷実効帯域＝転送時間」を出し、期限と比べる。例えば100TBを実効100Mbpsで運ぶと約93日掛かり、オンラインは成立しない。逆に数TBで回線が太ければ、物理輸送の手配・往復時間の方が遅い。
- 転送中もデータは更新され続ける点に注意する。物理輸送では「輸送中の差分をどう追いつかせるか」（オンラインの差分同期を併用する等）が要り、オンライン移行でも初期転送と差分追随の2段階で考える。S3へのアップロード高速化にはTransfer Acceleration、SFTP等の入口にはTransfer Family、という使い分けも押さえる。

### 1.5 通しシナリオ：注文アプリのオンプレ基幹を移す

- 前提：オンプレの注文アプリ（Web／アプリサーバー複数台＋Oracle DB＋ファイル共有の帳票データ約20TB）。要件は「3か月以内に移行、切り替えの停止は日曜深夜の2時間まで、アプリ改修は最小限、運用負荷は下げたい」。
- 選び方：アプリサーバーは変更最小限のためMGNでRehostし、テスト起動で検証する。DBは運用負荷を下げるためRDS／AuroraへのReplatformを狙うが、Oracle→PostgreSQL系は異種変換になるため、SCTで変換可否と手直し量を先に見積もる。変換が重ければ、同種系（RDS for Oracle）へのReplatformに留め、異種変換は移行後の別プロジェクトに分ける判断があり得る。停止2時間の窓があるため、DMSのフルロード＋CDCで複製遅延を潰してから切り替えれば余裕があり、無停止のための二重書き込み改修は不要である。帳票20TBは回線次第であり、実効帯域で計算して期限に収まればDataSync、収まらなければSnowball Edge＋差分同期を検討する。
- 要件が締まると答えが変わる。停止が「ほぼゼロ」になれば、DMS継続複製に加えてアプリ側の段階切り替え設計が要る。期限が「2週間」になれば、DBの異種変換は諦めてRehost中心に寄せる。「移行後に両拠点で書き込みたい」となれば、それは移行ではなくDay 2のActive/Active設計の話になる。

## 2. 試験の落とし穴（10分）

- 「移行ツールを使えば、ダウンタイムは自動でゼロになる」→ MGNもDMSも、切り替えの瞬間の停止と検証は残る。無停止が要件なら、継続複製に加えてアプリ側の切り替え設計が要る。
- 「ダウンタイムを数時間許容できるのに、無停止移行の複雑な設計を選ぶ」→ 要件を満たしても過剰である。停止窓があるなら、単純な移行＋検証＋切り戻し確保が正解になりやすい。
- 「異種DB移行はDMSだけで完結する」→ スキーマとコードの変換（SCT＋手直し）が本体であり、変換できない要素の見積もりなしに期限を約束できない。
- 「大量データはとにかくSnowball」／「とにかくオンライン」→ データ量÷実効帯域の計算で決める。期限に収まるか、輸送中の差分をどう追うかまで含めて選ぶ。
- 「Rehostすれば運用負荷も下がる」→ Rehostはほぼそのまま移すため、パッチや運用の負荷も持ち込む。運用負荷を下げたいならReplatform以上が要る。
- 「切り替えが終わったら旧環境をすぐ削除する」→ 切り戻し先を消すことになる。検証と安定確認の期間、旧環境と戻し手順を保持する。
- 「アプリ単体のテスト起動が成功したので切り替えられる」→ 認証・連携・ファイル共有・ライセンス等の依存関係が残ると本番で止まる。ウェーブ単位で依存をまとめて検証する。
- 「移行すれば回復力も手に入る」→ 移行は置き場所を変えるだけである。バックアップ、DR、復元テストはDay 1・2の設計を別途入れる。

## 3. ミニ問題（15分、答えは下）

1. オンプレの基幹DB（Oracle）をAWSへ移行する。切り替え時の停止は日曜深夜に最大2時間まで許容でき、運用負荷を下げたいが、アプリ改修は最小限にしたい。最も適切な進め方はどれか。
   - A. DMSの継続複製とアプリの二重書き込みを実装し、無停止で切り替える
   - B. SCTで変換可否と手直し量を見積もったうえで、DMSのフルロード＋CDCで複製遅延を潰し、2時間の停止窓で検証して切り替える。旧DBは切り戻し用に保持する
   - C. OracleをそのままEC2へRehostし、運用も現状どおり続ける
   - D. DBをDynamoDBへ作り替えるRefactorを移行と同時に実施する
2. オンプレのファイルサーバーにある帳票データ約100TBを、4週間以内にS3へ移行しなければならない。回線の実効帯域は約100Mbpsしかない。最も適切な方法はどれか。
   - A. DataSyncでオンライン転送する
   - B. Snowball Edgeで物理輸送し、輸送中の差分はオンライン同期で追いつかせる
   - C. S3 Transfer Accelerationでアップロードを高速化する
   - D. DMSでDBとして複製する
3. 期限は6週間、サーバーは数百台、アプリ変更は最小限という条件で、オンプレのサーバー群をAWSへ移行する。最も適切な方式はどれか。
   - A. 全アプリをクラウドネイティブに作り替えるRefactor
   - B. MGNで継続複製するRehostを中心に、依存関係でウェーブ分けし、テスト起動で検証してから切り替える
   - C. 全システムをSaaSへ置き換えるRepurchase
   - D. 移行せず全てRetainする

<details>
<summary>答え・解説</summary>

1. **B**。停止2時間の窓があるため、DMSのフルロード＋CDCで遅延を潰してから切り替えれば要件を満たし、無停止のための二重書き込み改修（A）は過剰である。異種変換の可否はSCTで先に見積もり、旧DBを切り戻し用に保持するのが型である。Cは運用負荷が下がらず要件を満たさない。Dは改修最小限の条件に反し、期限リスクも大きい。
2. **B**。100TBを実効100Mbpsで運ぶと約93日掛かり、4週間の期限にオンラインでは間に合わない。物理輸送（Snowball Edge）を使い、輸送中に生じた差分はオンライン同期で追いつかせる。AとCはどちらも同じ回線を通るため、帯域の壁は越えられない。Dはファイルデータの移行手段ではない。
3. **B**。期限が短く変更最小限なら、MGNによるRehostが中心になる。依存関係でウェーブ分けし、テスト起動で検証してから切り替えることで、切り戻し可能性も確保する。AとCは期限内に全台へ適用できる変更量ではなく、Dは移行要件そのものを満たさない。

</details>

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①7つのRを「変える範囲」で並べ、変更量と得られる利点の交換条件を1行。②MGN（サーバー）／DMS＋SCT（DB）／DataSync・Snow系（データ）の使い分けを1行。③ダウンタイム許容で移行設計がどう変わるかと、切り戻し確保を1行。
- 弱点メモ：RehostとReplatformの区別、DMSのCDCと停止窓の関係、異種変換でSCTが担う範囲、回線計算（データ量÷実効帯域）のうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は「どう移すか」を選んだ。明日Day 4は回復力の検証（FIS／GameDay）であり、Day 1〜3で設計したバックアップ・DR・移行を「試して確かめる」回になる。

## 関連

- `week7-day2-multi-region-dr.md` — 第7週Day 2：マルチリージョンDR4方式（複製と切り替えの発想の土台）
- `week7-day1-rto-rpo-backup-design.md` — 第7週Day 1：RTO/RPOとバックアップ設計（停止許容とデータ損失許容の数字の土台）
- `week7-kickoff.md` — 第7週キックオフ（Day 3の指定と、週末DR演習・チェックポイント）
- `week3-day4-aurora-rds.md` — 第3週：Aurora/RDS（Replatform先のマネージドDBの土台）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Day 3 (Wed 12/23) Study Sheet: Migration Decisions — Choose by Downtime, Data Volume, and How Much You Change

Time: 60 minutes (review 10 + core 25 + traps 10 + questions 15). Domain 4 (Resilience, Migration, and Business Continuity). Today's core: "A migration approach is decided not by tool names but by three things — tolerated downtime, data volume versus bandwidth, and how much of the application you change. On the exam, choose the smallest change that meets the requirements and can be rolled back." The RTO/RPO thinking from Days 1–2 reappears here as "how long you may stop at cutover" and "how much update you may lose at cutover."

## 0. Review: connecting to Day 2, "The four multi-Region DR strategies" (10 min)

- On Day 2 you lined up the four Region-failure strategies by "what is running in the secondary" and chose the cheapest one meeting RTO/RPO. Today the subject changes from "recovering from failure" to "moving the current system to AWS," but the selection method is the same: narrow candidates by requirements (downtime, data volume, deadline, how much change is allowed), then pick the simplest and cheapest of what remains.
- DR and migration share replication technology. Keeping the target current with continuous replication and stopping only at the cutover moment is the same idea as placing data in the secondary ahead of time with Pilot Light. Conversely, the protection you need after migration (backups, DR, restore testing) still requires the Day 1–2 designs. Migrating alone does not give you resilience.
- Rollback is the migration version of failback. A migration plan is complete only when it also decides how to return to the original environment if problems appear after cutover, and how to handle updates received on the AWS side in the meantime. Not "we moved it," but "we moved it while keeping a way back."

## 1. Core decision framework (25 min)

### 1.1 The 7 Rs of migration: how much of the application do you change

- First decide "move it, change it, or stop it" — that is the 7 Rs. Tool selection comes after. Smaller changes migrate faster with less risk but gain fewer managed-service benefits; larger changes gain more but cost more time and validation.

| R | Meaning | Fits when | Watch out |
|---|---|---|---|
| Retire | Stop applications nobody uses | Systems with no real usage | The cheapest way to shrink scope; still check dependents |
| Retain | Keep it on-premises for now | Regulation, latency, or timing prevents moving | Not "keep forever" — set a review point |
| Rehost | Move as-is to EC2 etc. (lift and shift) | Tight deadlines, many servers, avoid change risk | Operational burden and licenses come along as-is |
| Relocate | Move the platform itself (e.g., VMware) to AWS | VMware estates you do not want to change much | Platform constraints move with it |
| Replatform | Small changes to go managed (e.g., DB to RDS) | Cut operational burden without a full rewrite | Compatibility validation needed; keep the change small |
| Repurchase | Replace with SaaS etc. | CRM-like systems where buying beats moving | Data migration and process change become the real work |
| Refactor / Re-architect | Rebuild cloud-native | Scale and agility are business requirements | Most time and cost; consider separating migration from rebuild |

- The typical exam pattern: conditions say "short deadline, minimal change," so you eliminate Refactor and choose Rehost/Replatform. Conversely, if "reduce operational burden" or "go managed" is explicit, plain Rehost does not meet the requirement.

### 1.2 Server migration: Application Migration Service (MGN) and cutover

- **AWS Application Migration Service (MGN)** is the main Rehost tool: it continuously replicates on-premises or other-cloud servers to AWS and launches them as EC2 at cutover. An agent replicates at block level, so the target stays nearly current and the cutover stop can be short. Test launches let you validate before the production cutover, which works together with the rollback plan.
- The standard sequence: (1) start replication, (2) validate behavior, performance, and dependencies with a test launch, (3) final sync in the cutover window, (4) launch production and switch DNS/endpoints, (5) keep the old environment for a period as the rollback target. Deleting the old environment immediately removes your way back.
- Missed dependencies are the classic migration failure. Even if the app itself runs, authentication, file shares, batch integrations, license servers, or fixed-IP connections left behind will stall the cutover. Use **Application Discovery Service** and **Migration Hub** to visualize dependencies and progress, and group strongly dependent systems into the same migration wave.

### 1.3 Database migration: DMS, SCT, and where downtime divides

- **AWS DMS (Database Migration Service)** handles database migration and continuous replication (CDC, change data capture). It runs the initial load plus change application without stopping the source, and switching the endpoint at cutover shrinks downtime to minutes. If several hours of downtime are acceptable, simpler methods such as dump/restore or snapshot migration may suffice — that is where "the simplest approach that meets the requirement" divides.
- Homogeneous migrations (e.g., MySQL to RDS for MySQL) are straightforward. Heterogeneous ones (e.g., Oracle to Aurora PostgreSQL) require converting schema, stored procedures, and SQL dialect: convert with **AWS SCT (Schema Conversion Tool)** and estimate the manual fixes. The more that cannot convert automatically, the more a supposed Replatform costs like a Refactor.
- DMS traps: (1) load on the source during the initial load, (2) replication constraints such as tables without primary keys and LOBs, (3) skipping post-cutover validation (row counts, consistency checks). Migration is complete not at "copy finished" but at "validated, cut over, and able to roll back."

| Tolerated downtime | Database migration choice | Cutover / rollback points |
|---|---|---|
| Hours or more (a night window suffices) | Dump/restore, snapshots, or DMS full load only | Move while stopped, validate, then open. Rollback is restarting the old DB |
| Down to a few minutes | DMS full load + CDC continuous replication, then switch the endpoint | Confirm replication lag is near zero before switching. Decide in advance how post-cutover updates would be brought back |
| Near zero / no stop | DMS continuous replication plus app-side dual writes or phased cutover design | Tools alone do not make it zero-downtime; you take on app changes and validation effort |

### 1.4 Data migration: DataSync, the Snow family, and bandwidth math

- For file/object migration, **AWS DataSync** is the main tool: fast, validated transfers with scheduling between NFS/SMB/S3/EFS/FSx and more. It is online migration, so sufficient bandwidth is the premise.
- For data volumes that cannot make the deadline over the network (tens of TB to PB scale, thin links, short deadlines), physical transport such as **AWS Snowball Edge** becomes a candidate. Decide by calculation, not feel: "data volume ÷ effective bandwidth = transfer time," compared against the deadline. For example, 100 TB at an effective 100 Mbps takes about 93 days, so online transfer does not work. Conversely, for a few TB on a fat link, arranging physical transport and its round trip is slower.
- Remember data keeps changing during transfer. Physical transport needs a plan for catching up the delta created in transit (e.g., combined online delta sync), and online migration is also two stages: initial transfer, then delta catch-up. Also keep the distinctions: Transfer Acceleration speeds uploads to S3; Transfer Family provides SFTP-style endpoints.

### 1.5 Worked scenario: migrating the on-premises order system

- Premise: an on-premises order application (several web/app servers, an Oracle database, and about 20 TB of report data on a file share). Requirements: migrate within 3 months, cutover stop up to 2 hours on Sunday night, minimal app changes, and lower operational burden.
- Choosing: app servers go Rehost with MGN for minimal change, validated by test launches. For the database, aim for Replatform to RDS/Aurora to cut operational burden, but Oracle to a PostgreSQL-family target is heterogeneous, so first estimate convertibility and manual fixes with SCT. If conversion is heavy, staying with a homogeneous-family Replatform (RDS for Oracle) and splitting the heterogeneous conversion into a separate post-migration project is a valid call. With a 2-hour stop window, DMS full load + CDC to drain replication lag before cutover leaves comfortable margin, and dual-write changes for zero downtime are unnecessary. The 20 TB of reports depends on bandwidth: calculate with effective bandwidth — DataSync if it fits the deadline, Snowball Edge plus delta sync if not.
- Tightening requirements changes the answer. If the stop must be "near zero," phased cutover design on the app side is needed on top of DMS continuous replication. If the deadline becomes "2 weeks," drop the heterogeneous DB conversion and lean Rehost. If the requirement becomes "write from both sites after migration," that is no longer migration but Day 2's Active/Active design.

## 2. Exam traps (10 min)

- "Using a migration tool makes downtime automatically zero" — MGN and DMS still leave a cutover stop and validation. Zero downtime requires app-side cutover design on top of continuous replication.
- "Choosing a complex zero-downtime design when hours of downtime are acceptable" — it meets the requirement but is overkill. With a stop window, simple migration plus validation plus a kept rollback path is usually the answer.
- "Heterogeneous DB migration is handled by DMS alone" — schema and code conversion (SCT plus manual fixes) is the real work; you cannot promise a deadline without estimating what will not convert.
- "Big data always means Snowball" / "always online" — decide by data volume ÷ effective bandwidth, including whether it fits the deadline and how transit-time deltas are caught up.
- "Rehosting also reduces operational burden" — Rehost moves things as-is, including patching and operations. Reducing burden requires Replatform or beyond.
- "Delete the old environment right after cutover" — that deletes your rollback target. Keep the old environment and the way back through validation and stabilization.
- "The app's test launch succeeded, so we can cut over" — leftover dependencies (auth, integrations, file shares, licenses) stall production. Validate by wave, dependencies included.
- "Migrating gives you resilience" — migration only changes where things run. Backups, DR, and restore testing from Days 1–2 still need to be added separately.

## 3. Mini-questions (15 min, answers below)

1. You are migrating an on-premises core database (Oracle) to AWS. Cutover downtime of up to 2 hours on Sunday night is acceptable; you want lower operational burden but minimal app changes. What is the best approach?
   - A. Implement DMS continuous replication plus app dual writes and cut over with zero downtime
   - B. Estimate convertibility and manual fixes with SCT, use DMS full load + CDC to drain replication lag, validate and cut over inside the 2-hour window, and keep the old DB for rollback
   - C. Rehost Oracle as-is to EC2 and keep operations unchanged
   - D. Refactor the database to DynamoDB at the same time as the migration
2. About 100 TB of report data on an on-premises file server must move to S3 within 4 weeks. Effective link bandwidth is only about 100 Mbps. What is the best method?
   - A. Online transfer with DataSync
   - B. Physical transport with Snowball Edge, catching up transit-time deltas with online sync
   - C. Speed up uploads with S3 Transfer Acceleration
   - D. Replicate it as a database with DMS
3. Deadline 6 weeks, hundreds of servers, minimal app changes: migrate the on-premises server estate to AWS. What is the best approach?
   - A. Refactor every application to cloud-native
   - B. Center on Rehost with MGN continuous replication, group by dependencies into waves, and validate with test launches before cutover
   - C. Replace every system with SaaS (Repurchase)
   - D. Retain everything and do not migrate

<details>
<summary>Answers and explanations</summary>

1. **B**. With a 2-hour stop window, DMS full load + CDC to drain lag before cutover meets the requirement, and dual-write changes for zero downtime (A) are overkill. Estimate heterogeneous conversion with SCT first and keep the old DB for rollback — that is the standard shape. C does not reduce operational burden. D violates minimal change and carries large deadline risk.
2. **B**. 100 TB at an effective 100 Mbps takes about 93 days, so online transfer cannot meet a 4-week deadline. Use physical transport (Snowball Edge) and catch up deltas created in transit with online sync. A and C both traverse the same link and cannot beat the bandwidth wall. D is not a file-data migration method.
3. **B**. With a short deadline and minimal change, Rehost via MGN is the center. Grouping into dependency waves and validating with test launches before cutover also preserves rollback. A and C are more change than can be applied to every server in the deadline, and D fails the migration requirement itself.

</details>

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the 7 Rs lined up by "how much you change," with the trade-off between change volume and benefits gained; (2) the division of labor — MGN (servers), DMS + SCT (databases), DataSync / Snow family (data); (3) how tolerated downtime changes the migration design, plus keeping rollback.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — Rehost vs. Replatform, DMS CDC versus the stop window, what SCT covers in heterogeneous conversion, and the bandwidth calculation (data volume ÷ effective bandwidth).
- Connection to tomorrow: today you chose "how to move." Tomorrow's Day 4 is proving resilience (FIS / GameDay) — testing and verifying the backups, DR, and migration you designed on Days 1–3.

## Related

- `week7-day2-multi-region-dr.md` — Week 7 Day 2: the four multi-Region DR strategies (the foundation for replication and switchover thinking)
- `week7-day1-rto-rpo-backup-design.md` — Week 7 Day 1: RTO/RPO and backup design (the foundation for tolerated stop and data-loss numbers)
- `week7-kickoff.md` — Week 7 kickoff (the Day 3 specification, weekend DR exercise, and checkpoints)
- `week3-day4-aurora-rds.md` — Week 3: Aurora/RDS (the foundation for managed-DB Replatform targets)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();</script>
