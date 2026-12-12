<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 週末ハンズオン・ランブック（土 12/5・日 12/6）

作成日：2026-12-04（金）／対象：第4週（11/30〜12/6）の週末ハンズオン
所要：週末合計 3〜4時間（土・日 各1.5〜2時間目安）。平日シート Day 1〜Day 5 の検証編で、新しい解説は含まない。
前提：SAA 取得済み・実務経験少なめの方向けに、手順と「確認すべき結果」を先に書いてある。詰まった点と所要時間はメモしておく（後で効く記録になる）。

## 始める前の確認（両日共通・5分）

- [ ] 予算アラートが有効か確認する（`week1-hands-on-budget-setup.md`：月額コスト予算、実績 50%／80%／100%＋予測 100%、通知メールの承認済みか）。Budgets は通知のみで課金を止めない。
- [ ] 使うのはテスト用のアカウント。ふだん使いのアカウントと混ぜない。root ユーザーでの日常作業はしない。
- [ ] リージョンは東京（ap-northeast-1）で統一する。
- [ ] 検証項目は Day 5 §4 の5つ。① KMS の CMK で暗号化した S3 バケットを作る。② 最小権限の IAM ロールからのみ読み書きできることを確認する。③ Config ルールで「未暗号化バケット」を検出させる。④ CloudTrail で誰が何をしたか追えることを確かめる。⑤ 終わったら作ったリソースを削除し、Cost Explorer で確認する。

```
KMS CMK（自分で作るカスタマー管理キー）
  → SSE-KMS で暗号化した S3 バケット
  → 最小権限の IAM ロールだけが読み書きできる
  → Config ルール s3-bucket-server-side-encryption-enabled が合否を出す
  → CloudTrail のイベント履歴／トレイルに「誰が何をしたか」が残る
```

## 土曜 12/5：CMK で暗号化した S3 を作り、最小権限ロールだけが使えることを確かめる

目的：KMS の CMK、SSE-KMS の S3 バケット、最小権限の IAM ロールをそれぞれ作り、「ロールだけが読み書きできる」ことを確認する。日曜の「検出・記録」の前に、予防の層（許可と暗号化）が正しく組めていることを切り分けておく。

### 手順

1. KMS でカスタマー管理キー（CMK）を作る（対称キー、東京リージョン）。キーポリシーは、鍵の管理者（自分）と鍵の利用者（あとで作る IAM ロール）を分けて書く。利用者には `kms:Encrypt`、`kms:Decrypt`、`kms:GenerateDataKey` を与える。既定のキーポリシー（ルートユーザーに `kms:*`、IAM ポリシーへの委任を許可）から出発し、利用者を絞る形にする。
2. S3 バケットを作る（例：`sap-c03-week4-encrypted-<自分の識別子>`）。既定の暗号化を SSE-KMS にし、作った CMK を指定する。バケットキーを有効にすると KMS への呼び出し回数とコストが減る。Block Public Access は有効のままにする（公開はしない）。バージョニングは有効にしておく。
3. IAM ロールを作る（例：`Week4S3AccessRole`）。付ける許可は次のものだけにする。
   - S3 の対象バケットへの読み書き（`s3:GetObject`、`s3:PutObject`、対象バケットに限定）
   - CMK の利用（`kms:Encrypt`、`kms:Decrypt`、`kms:GenerateDataKey`、対象の CMK に限定）
   - CloudWatch Logs への書き込み（ログ出力用。CLI での確認だけなら不要）
4. テスト用のファイル（例：`{"orderId": "order-101", "amount": 1200}`）を、作ったロールで S3 に置く。コンソールでロールに切り替えるか、CLI でロールを引き受ける（`AssumeRole`）。置いたファイルを同じロールで読み取る。
5. わざと失敗させる（両方とも試す）。
   - 許可のない別の IAM ユーザー／ロールで、同じバケットへの読み書きを試す。拒否されることを確認する。
   - KMS の許可だけを外したロール（S3 の許可は残す）で読み取りを試す。S3 の許可があっても KMS の許可がなければ読めないことを確認する。これが Day 2 の「S3 の許可と KMS の許可の両方が要る」である。

### 確認すること（期待する結果）

- [ ] 最小権限ロールで、ファイルの Put と Get が両方成功する。
- [ ] 許可のないプリンシパルからの Put／Get は拒否される。
- [ ] KMS の許可がないロールからの Get は拒否される（S3 の許可だけでは読めない）。
- [ ] CloudTrail のイベント履歴で、PutObject／GetObject の呼び出しに、使った CMK の `kms:Decrypt`／`kms:GenerateDataKey` が記録されている（日曜の追跡の予習）。

### 一番の落とし穴

- **キーポリシーが先。**「IAM ポリシーで許可したのに使えない」場合は、まずキーポリシーを見る。キーポリシーで IAM ポリシーへの委任を許可していないと、IAM ポリシーでいくら許可を書いても鍵は使えない。切り分け順は **キーポリシー → IAM ポリシー → バケットポリシー**（Day 2、Day 5 §4）。
- **S3 の許可と KMS の許可は別物。** バケットポリシーと IAM ポリシーで S3 を許可しても、キーポリシーで `kms:Decrypt` がなければ暗号化されたオブジェクトは読めない。3層のうち1か所でも欠けると、暗黙の拒否になる。
- **暗号化は作成時に決める。** バケットの既定の暗号化をあとから変えても、すでにあるオブジェクトの暗号化は変わらない。暗号化されていないオブジェクトが残る場合は、別途コピーし直す。RDS も同じで、暗号化されていない既存インスタンスは後から暗号化に切り替えられず、スナップショットの暗号化コピーからの復元が必要（Day 2）。
- うまくいかない場合の切り分け：① キーポリシーに利用ロールが書かれているか ② IAM ポリシーの許可は対象バケット・対象 CMK に限定されているか（`s3:*` やリソース `*` になっていないか） ③ バケットポリシーで拒否されていないか（暗号化なし Put を拒否する条件を付けた場合は、その条件も見る）。1つずつ確認し、まとめて直さない。

### 土曜の片付け

- [ ] テストで置いたファイルと、作ったバケット・ロール・CMK は残す（日曜に使う）。
- [ ] 詰まった点と所要時間をメモする。

## 日曜 12/6：Config で未暗号化バケットを検出させ、CloudTrail で追跡する

目的：Config のマネージドルールで「未暗号化バケット」を検出させ、CloudTrail で「誰が・いつ・何をしたか」を追えることを確認する。土曜の「予防」に対し、今日は「検出・記録」の層である。

### 手順

1. Config を有効化する。レコーダーの記録対象のリソース種別は S3 だけで十分である（頻繁に変わるリソースを対象に入れると、設定項目の件数＝コストが膨らむ。CI 0.003 USD／件、ルール評価 0.001 USD／回〜）。
2. マネージドルール `s3-bucket-server-side-encryption-enabled` を追加する。評価は検出モード（変更時／定期）でよい。プロアクティブモード（作る前に止める）は今回の検証には使わない。違いを言葉で言えるか確認する。
3. わざと違反を作る：暗号化なし（SSE-S3 の既定のまま、CMK を指定しない）の S3 バケットを1つ作る。しばらく待って、Config のルール評価でそのバケットが NON_COMPLIANT になることを確認する。土曜に作った暗号化バケットは COMPLIANT のままであることを確認する。
4. CloudTrail で追跡する。イベント履歴（追加設定なしで直近 90日分、無料）で、土曜の PutObject／GetObject と、今日のバケット作成（`CreateBucket`）を検索する。誰が（どのプリンシパル／ロールで）、いつ、どの API を呼んだかを確認する。トレイルを作っている場合は、S3 への配信先バケットと、ログファイルの整合性検証が有効かも確認する。
5. 余力があれば：Config のタイムラインで、違反バケットの「いつ暗号化が外れたか（＝作られたときから暗号化なしだったか）」を遡って見る。CloudTrail が「行動」、Config が「状態」を見る、という Day 4 の区別を、自分の手で確かめる。

### 確認すること（期待する結果）

- [ ] 暗号化バケットは COMPLIANT、暗号化なしバケットは NON_COMPLIANT と出る。
- [ ] Config のタイムラインで、違反バケットの設定変更履歴が遡れる。
- [ ] CloudTrail のイベント履歴で、PutObject／GetObject／CreateBucket の呼び出し元（プリンシパル）と時刻が分かる。
- [ ] 言葉で言える：予防（バケットポリシーで暗号化なし Put を拒否）と検出（Config ルール）は別の層である（Day 2 Q2、Day 4 Q1）。

### 一番の落とし穴

- **Config の評価はすぐに出ないことがある。** ルールを追加してから評価結果が出るまで待つ。すぐ NON_COMPLIANT にならなくても、設定を何度も変えずに待つ。
- **GuardDuty はこの検出には使わない。** GuardDuty は「不審な行動」を見るもので、設定の合否は見ない。暗号化なしバケットの検出は Config の仕事である（Day 4 A1）。
- **CloudTrail は記録であって、リアルタイムの防御ではない。** 違反を「止める」のは SCP やバケットポリシー、プロアクティブモードの仕事で、CloudTrail は「あとから調べる」ためのものである。混ぜないこと。
- うまくいかない場合の切り分け：① Config レコーダーが有効か、対象に S3 が入っているか ② ルールが追加されているか、評価モードは検出モードか ③ CloudTrail のイベント履歴の期間（90日）に入っているか。1つずつ確認し、まとめて直さない。

### 日曜の片付け（忘れずに）

- [ ] 違反確認用に作った暗号化なしバケットを削除する。
- [ ] 土曜に作った暗号化バケットを空にしてから削除する（バージョニングを有効にしている場合、古いバージョンも削除する）。
- [ ] IAM ロールを削除する。
- [ ] CMK は、暗号化したデータがもう残っていないことを確認してから、削除のスケジュールに入れる（待機期間 7〜30日、期間中はキャンセル可）。**削除された鍵で暗号化したデータは永久に読めなくなる**ため、削除する鍵を間違えないこと。急がない場合は無効化だけにしておくのもよい。
- [ ] Config のルールとレコーダーを無効化するか、残す場合はコスト（CI とルール評価）を確認する。残す場合は、記録対象が S3 だけに絞られているか確認する。
- [ ] Cost Explorer で当月の実績を1回確認する。
- [ ] 予算アラートのチェックリストで確認する（`week1-hands-on-budget-setup.md`）。

## 週末の自己採点（答えは作らない・キックオフのチェックポイント）

1. 別アカウントの Lambda から、自アカウントの KMS で暗号化した S3 オブジェクトを読ませたい。キーポリシー・IAM ポリシー・バケットポリシーのどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。
2. 公開 Web アプリへの DDoS と SQL インジェクションを防ぎたい。Shield Advanced、WAF、Firewall Manager、セキュリティグループの役割分担を説明せよ。
3. 開発アカウントで暗号化なしの RDS が作られた事故を防ぎたい。予防（SCP／Control Tower）・検出（Config／GuardDuty）・記録（CloudTrail）の役割分担を説明せよ。

## 関連

- 週次プラン：`week4-kickoff.md`（週末ハンズオンの概要、チェックポイント3問）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、最小権限。「許可は積集合」）
- Day 2 シート：`week4-day2-encryption-kms.md`（KMS のキーポリシー、グラント、エンベロープ暗号化、SSE-KMS、切り分け順）
- Day 3 シート：`week4-day3-network-security.md`（WAF／Shield／Firewall Manager。チェックポイント2問目の答え）
- Day 4 シート：`week4-day4-detection-audit.md`（CloudTrail／Config／GuardDuty。チェックポイント3問目の答え。ルール `s3-bucket-server-side-encryption-enabled`）
- Day 5 シート：`week4-day5-compliance-governance.md`（§4 の検証項目メモ、§6 の振り返り。分野②の総整理）
- 前週のランブック：`week3-weekend-hands-on-runbook.md`（進め方の型。開始前の予算アラート確認と、終了後の削除チェックリスト）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Weekend Hands-on Runbook (Sat 12/5 and Sun 12/6)

Created: 2026-12-04 (Fri) / Scope: the weekend hands-on for Week 4 (11/30-12/6)
Time required: 3-4 hours in total over the weekend (about 1.5-2 hours each on Saturday and Sunday). This is the verification companion to the weekday Day 1-Day 5 sheets and contains no new explanations.
Prerequisites: Written for someone who has passed SAA but has limited hands-on experience, with the steps and the "results to verify" stated up front. Make a note of where you got stuck and how long things took (it will be a useful record later).

## Pre-start checks (common to both days, 5 minutes)

- [ ] Confirm that the budget alert is active (`week1-hands-on-budget-setup.md`: monthly cost budget, actuals at 50% / 80% / 100% plus forecast at 100%, and whether the notification email has been confirmed). Budgets only notifies; it does not stop billing.
- [ ] Use a test account. Do not mix it with your everyday account. Do not do day-to-day work as the root user.
- [ ] Use the Tokyo Region (ap-northeast-1) consistently.
- [ ] The items to verify are the five in Day 5 §4. ① Create an S3 bucket encrypted with a KMS CMK. ② Confirm that only a least-privilege IAM role can read and write. ③ Have a Config rule detect an "unencrypted bucket." ④ Confirm that CloudTrail lets you trace who did what. ⑤ When finished, delete the resources you created and check in Cost Explorer.

```
KMS CMK (a customer managed key you create yourself)
  -> S3 bucket encrypted with SSE-KMS
  -> Only a least-privilege IAM role can read and write
  -> The Config rule s3-bucket-server-side-encryption-enabled reports pass/fail
  -> CloudTrail event history / trail records "who did what"
```

## Saturday 12/5: Create S3 encrypted with a CMK and confirm that only the least-privilege role can use it

Purpose: Create a KMS CMK, an SSE-KMS S3 bucket, and a least-privilege IAM role, and confirm that "only the role can read and write." Before Sunday's "detection and recording," isolate and verify that the preventive layer (permissions and encryption) is put together correctly.

### Steps

1. Create a customer managed key (CMK) in KMS (a symmetric key, Tokyo Region). In the key policy, write the key administrator (yourself) and the key user (the IAM role you will create later) separately. Give the user `kms:Encrypt`, `kms:Decrypt`, and `kms:GenerateDataKey`. Start from the default key policy (`kms:*` for the root user, allowing delegation to IAM policies) and narrow down the users.
2. Create an S3 bucket (for example: `sap-c03-week4-encrypted-<your-identifier>`). Set the default encryption to SSE-KMS and specify the CMK you created. Enabling a bucket key reduces the number of calls to KMS and the cost. Leave Block Public Access enabled (do not make it public). Enable versioning.
3. Create an IAM role (for example: `Week4S3AccessRole`). Attach only the following permissions.
   - Read/write access to the target S3 bucket (`s3:GetObject`, `s3:PutObject`, limited to the target bucket)
   - Use of the CMK (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`, limited to the target CMK)
   - Write access to CloudWatch Logs (for log output; not needed if you only verify with the CLI)
4. Put a test file (for example: `{"orderId": "order-101", "amount": 1200}`) into S3 using the role you created. Either switch to the role in the console or assume the role with the CLI (`AssumeRole`). Read the file back with the same role.
5. Deliberately make it fail (try both).
   - Try reading and writing the same bucket with a different IAM user/role that has no permission. Confirm that it is denied.
   - Try reading with a role from which only the KMS permission has been removed (keep the S3 permission). Confirm that even with the S3 permission, you cannot read without the KMS permission. This is Day 2's "you need both the S3 permission and the KMS permission."

### What to verify (expected results)

- [ ] With the least-privilege role, both Put and Get of the file succeed.
- [ ] Put/Get from a principal without permission is denied.
- [ ] Get from a role without the KMS permission is denied (the S3 permission alone is not enough to read).
- [ ] In the CloudTrail event history, the PutObject/GetObject calls record `kms:Decrypt`/`kms:GenerateDataKey` for the CMK used (a preview of Sunday's tracing).

### The biggest pitfalls

- **The key policy comes first.** If "I allowed it in the IAM policy but still can't use it," look at the key policy first. If the key policy does not allow delegation to IAM policies, no amount of permission written in an IAM policy will let you use the key. The troubleshooting order is **key policy -> IAM policy -> bucket policy** (Day 2, Day 5 §4).
- **The S3 permission and the KMS permission are different things.** Even if you allow S3 in the bucket policy and the IAM policy, without `kms:Decrypt` in the key policy you cannot read an encrypted object. If any one of the three layers is missing, the result is an implicit deny.
- **Encryption is decided at creation time.** Changing a bucket's default encryption later does not change the encryption of objects that already exist. If unencrypted objects remain, copy them again separately. RDS is the same: an existing unencrypted instance cannot be switched to encrypted later; you must restore from an encrypted copy of a snapshot (Day 2).
- Troubleshooting when it does not work: ① Is the user role written in the key policy? ② Are the IAM policy permissions limited to the target bucket and target CMK (not `s3:*` or resource `*`)? ③ Are you being denied by the bucket policy (if you added a condition denying unencrypted Put, check that condition too)? Check one at a time; do not fix everything at once.

### Saturday wrap-up

- [ ] Keep the test file you put in, and the bucket, role, and CMK you created (you will use them on Sunday).
- [ ] Note where you got stuck and how long it took.

## Sunday 12/6: Have Config detect an unencrypted bucket and trace with CloudTrail

Purpose: Have a Config managed rule detect an "unencrypted bucket," and confirm that CloudTrail lets you trace "who did what, and when." In contrast to Saturday's "prevention," today is the "detection and recording" layer.

### Steps

1. Enable Config. For the recorder's recorded resource types, S3 alone is enough (if you include frequently changing resources, the number of configuration items = cost balloons. CI 0.003 USD/item, rule evaluation from 0.001 USD/evaluation).
2. Add the managed rule `s3-bucket-server-side-encryption-enabled`. Detective-mode evaluation (on change / periodic) is fine. Do not use proactive mode (stopping it before it is created) for this verification. Check that you can explain the difference in words.
3. Deliberately create a violation: create one S3 bucket with no encryption (leave the SSE-S3 default as is, do not specify a CMK). Wait a while and confirm in the Config rule evaluation that the bucket becomes NON_COMPLIANT. Confirm that the encrypted bucket you created on Saturday remains COMPLIANT.
4. Trace with CloudTrail. In the event history (the last 90 days with no additional setup, free), search for Saturday's PutObject/GetObject and today's bucket creation (`CreateBucket`). Check who (which principal/role), when, and which API they called. If you have created a trail, also check the delivery destination bucket in S3 and whether log file integrity validation is enabled.
5. If you have capacity to spare: in the Config timeline, look back at "when the encryption came off the violating bucket (= whether it was unencrypted from when it was created)." Confirm with your own hands the Day 4 distinction that CloudTrail looks at "actions" and Config looks at "state."

### What to verify (expected results)

- [ ] The encrypted bucket shows COMPLIANT and the unencrypted bucket shows NON_COMPLIANT.
- [ ] In the Config timeline, you can trace back through the violating bucket's configuration change history.
- [ ] In the CloudTrail event history, you can see the caller (principal) and time of the PutObject/GetObject/CreateBucket calls.
- [ ] You can say it in words: prevention (denying unencrypted Put in the bucket policy) and detection (the Config rule) are different layers (Day 2 Q2, Day 4 Q1).

### The biggest pitfalls

- **Config evaluation may not appear right away.** Wait after adding the rule until the evaluation result appears. Even if it does not become NON_COMPLIANT immediately, wait without repeatedly changing the configuration.
- **Do not use GuardDuty for this detection.** GuardDuty looks at "suspicious behavior"; it does not look at configuration pass/fail. Detecting an unencrypted bucket is Config's job (Day 4 A1).
- **CloudTrail is a record, not real-time defense.** "Stopping" a violation is the job of SCPs, bucket policies, and proactive mode; CloudTrail is for "investigating afterward." Do not mix them up.
- Troubleshooting when it does not work: ① Is the Config recorder enabled, and is S3 included in its scope? ② Has the rule been added, and is the evaluation mode detective mode? ③ Is it within the CloudTrail event history period (90 days)? Check one at a time; do not fix everything at once.

### Sunday wrap-up (do not forget)

- [ ] Delete the unencrypted bucket you created for violation checking.
- [ ] Empty the encrypted bucket you created on Saturday and then delete it (if versioning is enabled, delete the old versions too).
- [ ] Delete the IAM role.
- [ ] For the CMK, first confirm that no encrypted data remains, then schedule it for deletion (waiting period 7-30 days, cancellable during the period). **Data encrypted with a deleted key can never be read again**, so do not delete the wrong key. If you are not in a hurry, disabling it only is also fine.
- [ ] Disable the Config rule and recorder, or if you keep them, check the cost (CI and rule evaluations). If you keep them, confirm that the recorded scope is narrowed to S3 only.
- [ ] Check the current month's actuals once in Cost Explorer.
- [ ] Check against the budget alert checklist (`week1-hands-on-budget-setup.md`).

## Weekend self-scoring (do not create answers; the kickoff checkpoints)

1. You want a Lambda in another account to read an S3 object encrypted with KMS in your own account. Explain where you write what in the key policy, IAM policy, and bucket policy, together with why one place alone is not enough.
2. You want to prevent DDoS and SQL injection against a public web application. Explain the division of roles among Shield Advanced, WAF, Firewall Manager, and security groups.
3. You want to prevent an incident where an unencrypted RDS is created in a development account. Explain the division of roles among prevention (SCP / Control Tower), detection (Config / GuardDuty), and recording (CloudTrail).

## Related

- Weekly plan: `week4-kickoff.md` (overview of the weekend hands-on, the 3 checkpoint questions)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, least privilege. "Permissions are the intersection")
- Day 2 sheet: `week4-day2-encryption-kms.md` (KMS key policies, grants, envelope encryption, SSE-KMS, troubleshooting order)
- Day 3 sheet: `week4-day3-network-security.md` (WAF / Shield / Firewall Manager. The answer to checkpoint question 2)
- Day 4 sheet: `week4-day4-detection-audit.md` (CloudTrail / Config / GuardDuty. The answer to checkpoint question 3. The rule `s3-bucket-server-side-encryption-enabled`)
- Day 5 sheet: `week4-day5-compliance-governance.md` (the §4 verification item notes, the §6 reflection. Overall wrap-up of Domain 2)
- Previous week's runbook: `week3-weekend-hands-on-runbook.md` (the format for proceeding. The pre-start budget alert check and the post-finish deletion checklist)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, the wrap-up checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
