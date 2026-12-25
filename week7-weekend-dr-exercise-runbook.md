<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 週末DR演習ランブック（土 12/26・日 12/27）

作成日：2026-12-23（水）前倒し作成／対象：第7週（12/21〜27）分野④回復力・移行・事業継続性の週末演習
所要：週末合計 2〜3時間（土 60〜90分・日 60〜90分目安）。Day 1〜5の「RTO/RPOは実測で裏付けて初めて要件を満たす」を、小さな範囲で実際に計る検証編で、新しい解説は含まない。
前提：第6週の検出→自動修復→証跡ハンズオンが未実施なら、無理に両方はやらず、どちらか1本に絞る（キックオフの約束どおり）。年末年始（12/28〜1/3）は復習中心の軽めなので、この演習を年内に終えられなくても追い込まない。

今回の題材は「注文アプリの注文データ（ファイル）を想定し、S3バージョニング＋クロスリージョンレプリケーション（CRR）でセカンダリリージョンへ複製し、複製遅延（＝達成できるRPOの目安）と、プライマリが使えない前提でセカンダリから読み始めるまでの時間（＝RTOの一部）を実測する」である。実データは置かず、時刻を書いた小さなテキストファイルだけを使う。

```
プライマリバケット（東京 ap-northeast-1、バージョニング有効）
  → CRR（IAMロール経由、新規オブジェクトのみ複製）
  → セカンダリバケット（例：ソウル ap-northeast-2、バージョニング有効）
計るもの：①書いてからセカンダリに現れるまで（複製遅延）
          ②削除・上書きから旧バージョンを戻すまで（復元時間）
          ③「プライマリ喪失」宣言からセカンダリで注文一覧を読めるまで（切替時間）
```

Day 1〜5の論点が今回どこに入るか、先に表で押さえておく。

| 論点 | 今回の入れ場所 |
| --- | --- |
| RPO＝取得頻度＋コピー遅延（Day 1） | 複製遅延の実測値が、そのまま「失い得るデータ量」の下限になる。目標RPO 1時間（Day 1の注文アプリ）に対して余裕が何倍あるか計算する |
| バックアップがある≠戻せる（Day 1） | 削除・上書きしたオブジェクトを旧バージョンから実際に戻し、時間を計る |
| 4方式の階段と「満たす中で最も安い方式」（Day 2） | 今回はBackup & Restore寄りの構成。Pilot Light／Warm Standbyに上げると何が速くなり、何の待機コストが増えるかを日曜に書き分ける |
| 仮説→注入→観測→停止条件（Day 4） | 演習前に仮説（例：複製遅延は5分以内、切替は15分以内）を数字で書き、外れたら理由を1行残す |
| 要件→方式→コスト→検証（Day 5） | 実測値をDay 5の階層（注文受付RTO 15分・RPOほぼゼロ／帳票は翌営業日）に当てはめ、どの階層ならこの構成で足りるか判定する |

## 始める前の確認（両日共通・10分）

- [ ] 予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`）。S3の保存・リクエスト・リージョン間転送は少額だが課金対象。正確な単価は暗記せず、開始前に料金ページと予算アラートで確認する。Replication Time Control（RTC）は15分以内の複製をSLAで保証する有料オプションで、今回は付けない（付けない場合の遅延を計るのが目的）。
- [ ] 使うのはテスト用のアカウント。実データは一切置かない。rootユーザーでの日常作業はしない。
- [ ] リージョンを2つ決める。例：プライマリ東京 `ap-northeast-1`、セカンダリソウル `ap-northeast-2`。オプトインが必要なリージョンは避け、両方とも有効化済みか先に確認する。
- [ ] 作るものすべて（バケット2つ、IAMロール）にタグ `Purpose=sap-week7-lab` を付ける。片付けはこのタグが頼りになる。バケット名は世界で一意なので、自分の名前や日付を入れて衝突を避ける（例：`sap-week7-lab-primary-<日付>`）。
- [ ] 暗号化はまずSSE-S3（S3管理キー）で通す。SSE-KMSを使うと、セカンダリ側のKMSキーとキーポリシーの許可が追加で必要になり、「複製されない」の切り分けが難しくなる（Day 1のKMS鍵の落とし穴を、まず切り分けてから日曜に検討する）。

## 土曜 12/26：複製の仕組みを作り、複製遅延を計る（60〜90分）

目的：CRRが「設定した」ではなく「実際に複製している」状態を作り、書いてからセカンダリに現れるまでの時間を複数回計って、RPOの議論ができる材料にする。

### 手順

1. **仮説を先に書く（5分）**：複製遅延の予想（例：1分以内／5分以内）、削除したオブジェクトを戻すまでの予想時間をメモする。Day 4の型どおり、数字で書いてから始める。
2. **セカンダリバケットを先に作る**：ソウルにバケットを作成し、バージョニングを有効化する。パブリックアクセスは全てブロックのまま。
3. **プライマリバケットを作る**：東京にバケットを作成し、バージョニングを有効化する。**CRRを設定する前に**、試しにオブジェクトを1つ置いておく（後で「既存オブジェクトは複製されない」ことを確認する材料になる）。
4. **CRRを設定する**：プライマリの「管理→レプリケーションルール」で、宛先＝セカンダリバケット、対象＝バケット全体、新規IAMロールを作成して使う。削除マーカーの複製は有効にしておく（削除がセカンダリへどう伝わるかを日曜に確認するため）。
5. **複製遅延を3回計る**：現在時刻（秒まで）を書いた小さなテキストファイルをプライマリに置き、セカンダリに現れるまでの時間を計る。ファイル名か中身に書いた時刻と、セカンダリで確認できた時刻の差を記録する。間隔を空けて3回行い、最小・最大・中央の値を残す。
6. **既存オブジェクトの確認**：手順3で先に置いたオブジェクトがセカンダリに無いことを確認する。既存分を複製するにはS3 Batch Replicationが別途必要、というDay 1・2の落とし穴を目で見る。

### 確認すること（期待する結果）

- セカンダリに新規オブジェクトが現れ、遅延の実測値が3回分残っている。
- CRR設定前に置いたオブジェクトはセカンダリに無い（＝設定しただけでは過去分は守れない）。
- レプリケーションのステータス（PENDING／COMPLETED／FAILED）をオブジェクトのプロパティで確認できる。

### 一番の落とし穴

- **バージョニングが片方でも無効だとCRRは設定できない／複製されない。** 両バケットで有効化が前提。
- **IAMロールの権限不足でFAILEDになる。** コンソールで新規作成したロールなら通常足りるが、手作業で絞ると宛先バケットへの `s3:ReplicateObject` 等が漏れやすい。FAILED時はまずロールと宛先バケットポリシーを見る。
- **「複製遅延が小さい＝RPOほぼゼロ」と言い切らない。** 今回は小さなファイル数個の実測で、本番の書き込み量・オブジェクトサイズでは遅延は伸びる。SLAで保証が要るならRTC、という線引きまで書いて初めて設計になる。

### 土曜の片付け

- バケットとルールは日曜も使うので残してよい。ただしオブジェクトは小さいままにし、置きっぱなしの大きなファイルを作らない。タグ `Purpose=sap-week7-lab` が全てに付いていることだけ確認して終える。

## 日曜 12/27：戻す・切り替えるを計り、要件に当てはめる（60〜90分）

目的：Day 1の「戻せること」とDay 2・5の「切替と階層判定」を実測で確かめ、実測値を要件表に当てはめて終わる。

### 手順

1. **上書きと復元を計る（20分）**：注文ファイル（例：`orders.txt`）を置き、複製を確認してから、内容を壊した版で上書きする。バージョニングの旧バージョンから元の内容に戻し、気づいてから戻し終わるまでの時間を計る。セカンダリ側でも旧バージョンが残っているか確認する。
2. **削除と削除マーカーを確認する（15分）**：オブジェクトを削除し、削除マーカーがセカンダリへ複製されるか、旧バージョン自体は両リージョンに残るかを確認する。「削除が複製される」ことと「データが消える」ことは別、という区別を自分の言葉で1行書く。
3. **切替演習（20分）**：「プライマリリージョンが使えない」と宣言した時刻を記録し、セカンダリバケットから最新の注文一覧を読み、最後に書いた注文が含まれているか確認できた時刻までを計る。これがRTOの一部（検知＋判断＋切替のうち、今回は切替だけ）であることを明記する。検知と判断の時間は実障害ではここに上乗せされる。
4. **要件に当てはめる（20分）**：実測値（複製遅延の最大、復元時間、切替時間）を、Day 5の階層表に当てはめる。注文受付（RTO 15分・RPOほぼゼロ）には何が足りないか、帳票・分析（翌営業日）ならこの構成で十分か、を書き分ける。足りない部分はPilot Light／Warm Standby／RTCのどれで埋めるか、増える待機コストの種類（常時稼働リソース／複製・転送／障害時のみ）も添える。
5. **（任意）SSE-KMSの検討**：時間が余れば、SSE-KMSで複製する場合に必要な追加許可（セカンダリのKMSキー、キーポリシー、IAMロールへの `kms:Encrypt` 等）を紙の上で列挙する。実際に切り替えなくてよい。

### 確認すること（期待する結果）

- 旧バージョンからの復元ができ、復元時間が数字で残っている。
- 削除マーカーと旧バージョンの関係を説明できる。
- 実測値と要件の差が、階層ごとに「足りる／足りない＋埋め方」で書けている。

### 一番の落とし穴

- **切替時間だけをRTOと呼ばない。** 検知・判断・DNSや接続先の切替（Route 53のTTL等）・アプリ再起動が上乗せされる。今回計ったのはその一部。
- **セカンダリにデータがあることと、セカンダリで業務が回ることは別。** アプリ、認証、接続先、クォータ（Day 4）が揃って初めてPilot Light以上になる。
- **フェイルバックを忘れない。** プライマリ復旧後に書き込みを戻す手順と、その間の二重書き込み（split-brain）をどう防ぐかまでがDR設計（Day 2）。

### 日曜の片付け（忘れずに）

削除順で進める。バージョニング有効バケットは、現在のオブジェクトだけでなく全バージョンと削除マーカーを消さないとバケット自体を削除できない。

- [ ] レプリケーションルールを削除する（プライマリ側）。
- [ ] 両バケットの中身を空にする（全バージョン・削除マーカー含む。コンソールの「空にする」が使える）。
- [ ] バケット2つを削除する。
- [ ] CRR用IAMロールを削除する（ポリシーを先にデタッチ）。
- [ ] タグ `Purpose=sap-week7-lab` のリソースが残っていないか確認する（両リージョン）。
- [ ] Cost Explorerを1回確認し、今回の演習分が想定どおり小さいことを見る。

## 週末の自己採点（答えは作らない・キックオフのチェックポイント）

1. RTO 1時間・RPO 5分の要件で、pilot lightとwarm standbyのどちらを選ぶか。データ層（Aurora Global Database等）とアプリ層それぞれの戻し方、月額コストの桁感を含めて説明せよ。
2. オンプレの基幹DBをAWSへ移行する。ダウンタイム4時間まで許容できる場合と、ほぼゼロが必須の場合で、DMSの使い方と切り替え・切り戻し手順がどう変わるか説明せよ。
3. 「マルチAZだから大丈夫」と言い切れない障害を2つ挙げ、それぞれFault Injection ServiceやGameDayでどう検証し、劣化運転（degraded mode）をどう設計するか説明せよ。

自己採点は○／△／×で付け、曖昧だった論点を弱点メモに1行ずつ残す。特にチェックポイント1は、今回の実測値（複製遅延・復元時間・切替時間）を材料に口頭で再現する。来週12/28〜1/3は年末年始のため復習中心の軽め（12/21決定）で、新規インプットは分野③＋生成AIの要点だけに絞り、残りは第1〜7週の弱点トピックとチェックポイントの口頭再現が中心になる。

## 関連

- 週次プラン：`week7-kickoff.md`（週末演習の概要、チェックポイント3問）
- Day 1 シート：`week7-day1-rto-rpo-backup-design.md`（RPO＝取得頻度＋コピー遅延、復元テスト、KMS鍵の落とし穴）
- Day 2 シート：`week7-day2-multi-region-dr.md`（4方式の階段、S3 CRR、フェイルバックとsplit-brain）
- Day 4 シート：`week7-day4-resilience-validation-fis-gameday.md`（仮説→注入→観測→停止条件、blast radius）
- Day 5 シート：`week7-day5-business-continuity-integration.md`（BIAと階層分け、要件→方式→コスト→検証、劣化運転）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Weekend DR Exercise Runbook (Sat 12/26 and Sun 12/27)

Created: Wed 2026-12-23 (prepared ahead) / Scope: the weekend exercise for Week 7 (12/21–27), Domain 4, Resilience, Migration, and Business Continuity
Time: 2–3 hours over the weekend (Sat 60–90 min, Sun 60–90 min). This is the validation companion to Days 1–5: "RTO/RPO are only met once measured restore tests prove them," measured at small scale. It adds no new exposition.
Premise: If the Week 6 detect → auto-remediate → audit-trail hands-on is still undone, do not force both; pick one (as promised in the kickoff). Next week (12/28–1/3) is a lighter, review-centered New Year week, so do not push yourself to finish this exercise within the year.

The exercise: assume order data stored as files, replicate it to a secondary Region with S3 Versioning + Cross-Region Replication (CRR), and measure the replication lag (a guide to the achievable RPO) and the time from declaring the primary unusable to reading from the secondary (part of the RTO). No real data; only small text files with timestamps written in them.

```
Primary bucket (Tokyo ap-northeast-1, Versioning enabled)
  -> CRR (via an IAM role; only new objects replicate)
  -> Secondary bucket (e.g., Seoul ap-northeast-2, Versioning enabled)
Measure: 1) write -> appears in secondary (replication lag)
         2) delete/overwrite -> old version restored (restore time)
         3) "primary lost" declared -> order list readable from secondary (switchover time)
```

Where the Days 1–5 points land in this exercise:

| Point | Where it lands here |
| --- | --- |
| RPO = backup frequency + copy lag (Day 1) | The measured replication lag is the floor for "data you could lose." Compute how many times over it fits inside the Day 1 order-app target RPO of 1 hour |
| Having backups ≠ being able to restore (Day 1) | Actually restore a deleted/overwritten object from its old version, and time it |
| The four-strategy staircase; cheapest that meets the target (Day 2) | This build sits near Backup & Restore. On Sunday, write out what Pilot Light / Warm Standby would speed up and what standby cost they add |
| Hypothesis → inject → observe → stop condition (Day 4) | Write a numeric hypothesis first (e.g., lag under 5 min, switchover under 15 min); if it misses, leave one line on why |
| Requirements → strategy → cost → validation (Day 5) | Apply the measurements to the Day 5 tiers (order intake RTO 15 min / RPO near zero; reports next business day) and judge which tiers this build satisfies |

## Pre-start checks (common to both days, 10 minutes)

- [ ] Confirm the budget alert is active (`week1-hands-on-budget-setup.md`). S3 storage, requests, and inter-Region transfer are small but billable. Do not memorize unit prices; check the pricing page and the budget alert before starting. Replication Time Control (RTC), the paid option guaranteeing replication within 15 minutes under an SLA, stays off this time — measuring lag without it is the point.
- [ ] Use a test account. No real data at all. No daily work as root.
- [ ] Pick two Regions, e.g., primary Tokyo `ap-northeast-1`, secondary Seoul `ap-northeast-2`. Avoid Regions that need opt-in, and confirm both are enabled first.
- [ ] Tag everything you create (two buckets, the IAM role) with `Purpose=sap-week7-lab`. Cleanup relies on this tag. Bucket names are globally unique, so include your name or the date to avoid collisions (e.g., `sap-week7-lab-primary-<date>`).
- [ ] Use SSE-S3 (S3-managed keys) first. SSE-KMS adds a destination KMS key and key-policy permissions, which makes "not replicating" harder to debug (Day 1's KMS-key pitfall; isolate it first, consider it on Sunday).

## Saturday 12/26: Build the replication and measure the lag (60–90 minutes)

Goal: reach a state where CRR is not merely configured but actually replicating, and measure write-to-appear time several times so the RPO discussion has material.

### Steps

1. **Write the hypothesis first (5 min)**: predicted replication lag (e.g., under 1 min / under 5 min) and predicted time to restore a deleted object. Numbers before hands, per the Day 4 pattern.
2. **Create the secondary bucket first**: in Seoul, with Versioning enabled. Keep Block Public Access fully on.
3. **Create the primary bucket**: in Tokyo, with Versioning enabled. **Before configuring CRR**, put one test object in it (material for confirming that pre-existing objects do not replicate).
4. **Configure CRR**: on the primary, Management → Replication rules; destination = the secondary bucket, scope = whole bucket, create a new IAM role. Enable delete-marker replication (so Sunday can check how deletes propagate).
5. **Measure the lag three times**: put a small text file with the current time (to the second) into the primary and time until it appears in the secondary. Record the difference between the written time and the confirmed time. Repeat three times with gaps; keep min, max, and the middle value.
6. **Check the pre-existing object**: confirm the object from step 3 is absent from the secondary. Existing objects need S3 Batch Replication separately — see the Day 1/2 pitfall with your own eyes.

### What to verify (expected results)

- New objects appear in the secondary, with three recorded lag measurements.
- The object placed before CRR was configured is not in the secondary (configuring replication does not protect the past).
- You can see each object's replication status (PENDING / COMPLETED / FAILED) in its properties.

### The biggest pitfalls

- **If Versioning is off on either bucket, CRR cannot be set up or will not replicate.** Both buckets need it.
- **An under-permissioned IAM role yields FAILED.** A console-created role is usually sufficient; hand-trimmed roles tend to miss permissions such as `s3:ReplicateObject` on the destination. On FAILED, look at the role and destination bucket policy first.
- **Do not equate "small measured lag" with "RPO near zero."** This is a few small files; production write volume and object sizes stretch the lag. If a guarantee is required, that is RTC — the design is only complete once that line is drawn.

### Saturday wrap-up

- The buckets and rule carry over to Sunday, so they may stay. Keep objects small; do not leave large files behind. Just confirm the `Purpose=sap-week7-lab` tag is on everything.

## Sunday 12/27: Measure restore and switchover, then judge against requirements (60–90 minutes)

Goal: verify Day 1's "being able to restore" and Days 2/5's switchover and tier judgment with measurements, and finish by applying the numbers to the requirements table.

### Steps

1. **Overwrite and restore, timed (20 min)**: place an order file (e.g., `orders.txt`), confirm replication, then overwrite it with a corrupted version. Restore the original from the old version and time from noticing to restored. Check the old version also survives on the secondary side.
2. **Delete and delete markers (15 min)**: delete an object and check whether the delete marker replicates to the secondary and whether the old versions remain in both Regions. Write one line, in your own words, distinguishing "the delete replicates" from "the data is gone."
3. **Switchover exercise (20 min)**: record the time you declare "the primary Region is unusable," then read the latest order list from the secondary bucket and record when you have confirmed the last-written order is present. Note explicitly that this is only part of the RTO (the switchover slice of detect + decide + switch); detection and decision time add on top in a real incident.
4. **Judge against requirements (20 min)**: apply the measurements (max lag, restore time, switchover time) to the Day 5 tier table. Write out what is missing for order intake (RTO 15 min, RPO near zero) and whether this build suffices for reports/analytics (next business day). For the gaps, name which of Pilot Light / Warm Standby / RTC fills them and what kind of standby cost grows (always-on resources / replication and transfer / incident-only).
5. **(Optional) SSE-KMS on paper**: if time remains, list the extra permissions SSE-KMS replication needs (destination KMS key, key policy, `kms:Encrypt` etc. on the IAM role). No need to actually switch.

### What to verify (expected results)

- Restore from an old version works, with a recorded restore time.
- You can explain the relationship between delete markers and old versions.
- The gap between measurements and requirements is written per tier as "sufficient / insufficient + how to fill it."

### The biggest pitfalls

- **Do not call switchover time alone the RTO.** Detection, decision, endpoint switching (Route 53 TTL etc.), and app restart add on top. Today you measured one slice.
- **Data in the secondary is not the same as the business running in the secondary.** App, auth, endpoints, and quotas (Day 4) must all be present before it counts as Pilot Light or above.
- **Do not forget failback.** How writes return after the primary recovers, and how double-writes (split-brain) are prevented meanwhile, are part of DR design (Day 2).

### Sunday wrap-up (do not forget)

Delete in order. A Versioning-enabled bucket cannot be deleted until every version and delete marker is gone, not just current objects.

- [ ] Delete the replication rule (primary side).
- [ ] Empty both buckets (all versions and delete markers; the console "Empty" action works).
- [ ] Delete both buckets.
- [ ] Delete the CRR IAM role (detach policies first).
- [ ] Confirm no resources tagged `Purpose=sap-week7-lab` remain (both Regions).
- [ ] Check Cost Explorer once and confirm this exercise cost as little as expected.

## Weekend self-scoring (do not create answers; the kickoff checkpoints)

1. With requirements of RTO 1 hour and RPO 5 minutes, choose between pilot light and warm standby. Explain how the data layer (e.g., Aurora Global Database) and the app layer each come back, including the order of magnitude of monthly cost.
2. You are migrating an on-premises core database to AWS. Explain how DMS usage and the cutover/rollback procedure change between allowing up to 4 hours of downtime and requiring near-zero downtime.
3. Name two failures where "it's Multi-AZ, so we're fine" does not hold, and explain how you would test each with Fault Injection Service or a GameDay, and how you would design degraded-mode operation.

Score yourself ○/△/× and leave one line per fuzzy point in your weakness memo. For checkpoint 1 especially, recite it using today's measurements (replication lag, restore time, switchover time) as material. Next week (12/28–1/3) is a lighter, review-centered New Year week (decided 12/21): new input is limited to Domain 3 + generative AI essentials, and the rest centers on weak topics and oral recall of the Week 1–7 checkpoints.

## Related

- Weekly plan: `week7-kickoff.md` (weekend exercise overview, three checkpoints)
- Day 1 sheet: `week7-day1-rto-rpo-backup-design.md` (RPO = frequency + copy lag, restore testing, KMS-key pitfalls)
- Day 2 sheet: `week7-day2-multi-region-dr.md` (the four-strategy staircase, S3 CRR, failback and split-brain)
- Day 4 sheet: `week7-day4-resilience-validation-fis-gameday.md` (hypothesis → inject → observe → stop condition, blast radius)
- Day 5 sheet: `week7-day5-business-continuity-integration.md` (BIA and tiering, requirements → strategy → cost → validation, degraded mode)
- Budget alert: `week1-hands-on-budget-setup.md` (pre-hands-on guardrails, cleanup checklist)
- Passing score: 720/1000 (recheck in the official guide at booking). Exam fee: 300 USD.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();</script>
