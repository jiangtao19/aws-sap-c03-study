<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 Day 2（火 12/15）学習シート：CI/CDと安全なデプロイ — 変更を小さく届け、悪ければ自動で戻す

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野⑤（運用上の優秀性とオートメーション）タスク5.2前半。昨日（Day 1）は「あるべき姿をどう配るか」を決めた。今日はその変更を**本番にどう届けるか**の回である。判断の芯は2つ：①変更の露出をどう小さくするか（blue/green・canary・rollingの選択）、②悪化をどう検知して自動で戻すか（アラーム連動ロールバック）。週末チェックポイント2（デプロイ方式の使い分けと自動ロールバック条件）が今日の通しシナリオになる。明日（水 12/16）はDevSecOpsで、パイプラインにセキュリティゲートを足す。

## 0. 復習：Day 1とのつなぎ（10分）

- Day 1の要点：「配る・縛る・見つけるは別物」。StackSetsが配り、SCPが縛り、Configとdrift検出が見つける。今日のパイプラインは「配る」を自動化し、段階的にする仕組みである。IaCの変更もアプリの変更も、同じパイプラインの作法（プレビュー→承認→段階展開→監視→ロールバック）に乗せる。
- Day 1で覚えたchange setは、今日の言葉では「デプロイ前プレビュー」である。パイプラインに組み込めば、インフラ変更の差分確認と承認を人の手順書ではなく仕組みにできる。
- 今日の芯は「**デプロイは一か八かではなく、露出の大きさと戻す速さの設計である**」。全ユーザーに一斉に出す（all-at-once）か、一部だけに出して様子を見る（canary）か、新旧を並べて切り替える（blue/green）か、少しずつ入れ替える（rolling）か。そして、どのメトリクスがどうなったら自動で戻すかを、デプロイ前に決めておく。

## 1. 中核の判断フレームワーク（25分）

### 1.1 マルチアカウントパイプラインの形

- 基本形は「ツール用アカウント（CI/CD専用アカウント）にパイプラインを置き、各環境アカウントへクロスアカウントでデプロイする」。CodePipelineをツール用アカウントに置き、デプロイ先アカウントに用意したデプロイ用ロールを引き受けて（assume）デプロイする。開発・検証・本番がアカウントで分かれている（第5週Day 1の分離の原則）前提で、パイプラインがその境界を越える唯一の正規ルートになる。
- アーティファクトの置き場所：パイプラインのアーティファクトストア（S3）はクロスアカウントで読ませるため、**カスタマーマネージドKMSキー**で暗号化し、デプロイ先アカウントのロールに復号を許可する。AWSマネージドキーや既定暗号化ではクロスアカウント共有ができない、というのが定番の落とし穴である（第4週Day 2の「鍵の許可はキーポリシーが握る」がここでも効く）。
- 権限の設計：デプロイ用ロールは環境ごとに分け、本番用ロールはパイプラインからしか引き受けられないよう信頼ポリシーを絞る。「開発者が本番に直接デプロイできる」状態をなくし、変更経路をパイプラインに一本化することが、監査（CloudTrailで誰が・いつ・何を承認したか追える）と安全の両方に効く。
- アーティファクトは**1回ビルドして、同じものを環境間で昇格（promote）させる**。検証環境でテストしたものと本番に入るものが同一であることが保証の本体である。環境ごとに再ビルドすると「検証したもの」と「本番のもの」が別物になり、検証の意味が消える。コンテナイメージはダイジェストで固定し、ECRのタグ不変性（immutable tags）を有効化して上書きを防ぐ。設定値の環境差分はアーティファクトに焼き込まず、環境側（SSM Parameter Store／Secrets Manager等）から注入する。

### 1.2 デプロイ方式の選択：露出・コスト・戻す速さ

| 方式 | 露出の形 | ロールバック | コスト | 検証範囲 | 向く場面 |
|---|---|---|---|---|---|
| all-at-once | 全台・全ユーザーが一度に新版 | 再デプロイが必要で遅い | 最小 | 本番全体が検証台になる | 開発環境、影響が小さい変更 |
| rolling | 一部ずつ順に入れ替え（新旧混在期間あり） | 入れ替えを逆向きに再実行、中程度 | 追加容量がほぼ不要 | 入れ替え中も本番トラフィックで確認 | 容量に余裕がなく、混在を許容できる |
| canary | 小さい割合（例：10%）に先行投入し、監視して拡大 | トラフィックを旧版へ戻すだけ、速い | 小さい追加容量 | 実トラフィックの一部で本番検証 | 本番リスクを最小化したい通常の本番デプロイ |
| blue/green | 新環境（green）を並行構築し、切り替えで一斉移行 | 切り替えを戻すだけ、最速 | 並行稼働分が一時的に2倍 | 切り替え前にgreen単体で検証可能 | 即時ロールバック必須、切り替え前検証をしたい |

- 選び方の順序：①戻す速さの要求はどれくらいか（障害時に分単位で戻したいならblue/greenかcanary）。②並行稼働のコストを払えるか（blue/greenは一時的に2倍。ただし短時間なら許容範囲のことが多い）。③新旧混在を許容できるか（rollingとcanaryは混在期間があり、DBスキーマやAPI互換性が前提になる）。④切り替え前に本番同等環境で検証したいか（blue/greenのgreenがその場所になる）。
- canaryとblue/greenの違いを正確に：canaryは「割合で段階的に寄せる」、blue/greenは「環境を2つ用意して切り替える」。CodeDeployのLambda／ECS向け設定では、canary（例：10%を5分、残りを一斉）やlinear（例：10%ずつ毎分）といったトラフィックシフトの刻み方を指定できる。blue/greenでもシフトを段階化すればcanary的な運用になる。方式名より「露出の刻み方と戻し方」で読む。
- feature flagは「デプロイ」と「リリース（機能の有効化）」を分離する道具である（AppConfigのfeature flag等）。コードは先に全台へ配り、機能のオン／オフはフラグで制御する。問題があればフラグを切るだけで止められ、再デプロイが要らない。代償はコード内の分岐とフラグの後片付け（flag debt）である。「デプロイ方式の代替」ではなく「露出制御のもう1層」と読む。

### 1.3 コンピュート別の実装形

| コンピュート | 段階的デプロイの実装 | 要点 |
|---|---|---|
| Lambda | エイリアスの重み付けルーティング（weighted alias）＋CodeDeploy | エイリアスが新旧バージョンに割合で振り分ける。pre/postトラフィックフック（検証用Lambda）で切り替え前後に自動検証 |
| ECS | CodeDeployによるblue/green（ターゲットグループ2組＋リスナー切り替え） | テスト用リスナーでgreenを事前検証し、切り替え後も旧タスクを一定時間残して即時ロールバック可能にする |
| EC2／ASG | ASGのインスタンスリフレッシュ（rolling）、または新ASG＋ALB重み付け（blue/green／canary） | チェックポイントで段階停止・確認ができる。AMI更新はこの形が定番 |
| EKS | rolling update（既定）、Argo Rollouts等でcanary／blue-green | Kubernetes標準はrolling。段階的露出と自動分析が要るならRollouts系ツールを足す |

- Lambdaの落とし穴：エイリアスの重み付けは「バージョン間の振り分け」であり、未発行の$LATESTには使えない。バージョンを発行し、エイリアスを指す形が前提である。
- ECS blue/greenの落とし穴：切り替え直後に旧タスクセットを消すと、ロールバックは再構築になる。旧版を残す待機時間（bake time／termination wait）の設計が「戻す速さ」の実体である。
- どのコンピュートでも共通するのは「トラフィックの振り分け先を2つ用意し、割合を動かす」という構造である。ALBの重み付けターゲットグループ、Lambdaエイリアスの重み、Route 53の重み付けルーティングは、層が違うだけで同じ考え方である。

### 1.4 自動ロールバック・承認・DBマイグレーション

- **自動ロールバックの発火条件**はデプロイ前に決める：見るメトリクス（5xxエラー率、レイテンシp99、ターゲットの異常数、ビジネスKPIに近い合成監視）、しきい値、評価期間（何分・何データポイント連続で悪化したら戻すか）。CodeDeployはCloudWatchアラームと連動して自動ロールバックでき、デプロイ失敗時にも戻せる。アラームが「データ不足（INSUFFICIENT_DATA）」のときにどう扱うかも決めておく。トラフィックが少ないcanaryでは、エラー率の分母が小さく誤判定しやすい。
- **bake time（様子見時間）**：canaryの各段階やblue/green切り替え後に、一定時間監視してから次へ進む／旧版を消す。この時間が短すぎると遅れて出る障害（メモリリーク、キャッシュ汚染、バッチ連動）を見逃し、長すぎるとデプロイが遅くなる。「何分見るか」は障害の出方から逆算する。
- **承認・手動ゲート**：CodePipelineの手動承認アクションで、本番デプロイ前に人の確認を挟む。承認者と実行者を分ける職務分離、承認通知（SNS）、承認の記録が監査証跡になる。全部に承認を付けるとパイプラインが詰まるので、「本番への昇格」と「破壊的変更（DBマイグレーション、インフラの置換）」に絞るのが定石である。
- **DBマイグレーションの安全策（expand-contract）**：スキーマ変更は「拡張（expand：列追加など後方互換な変更）→新旧両対応のコードをデプロイ→データ移行／バックフィル→読み取り切り替え→収縮（contract：旧列削除など破壊的変更は後のリリースで）」と分ける。新旧混在期間（rolling／canary）に旧コードが新スキーマでも動くことが前提であり、破壊的変更を同じリリースに入れると、ロールバックした旧コードが新スキーマで壊れる。「ロールバック可能性」はコードだけでなくデータ側でも設計する。

### 1.5 通しシナリオ：チェックポイント2「本番デプロイの方式と自動ロールバック」

要件：本番Webアプリ（ECS on Fargate＋ALB、Aurora）を、障害時に数分で戻せる形でデプロイしたい。

1. **方式**：ECSのblue/green（CodeDeploy）を選ぶ。greenタスクセットを並行起動し、テスト用リスナーでヘルスチェックとスモークテストを通してから、本番リスナーを段階的に（例：10%→50%→100%）寄せる。露出の刻みはcanary的、戻し方はblue/green的、という組み合わせである。並行稼働のコストはデプロイ時間分だけと割り切る。
2. **自動ロールバック条件**：各シフト段階でbake time（例：10分）を置き、CloudWatchアラーム（ALB 5xx率、ターゲット応答時間p99、ECSタスクの異常終了）をCodeDeployに連動させる。アラーム発火で自動ロールバック（トラフィックをblueへ戻す）。アラーム評価は「5分間で3データポイント中2つがしきい値超過」のように、瞬間的なスパイクで誤発火しない形にする。
3. **旧版の保持**：切り替え完了後もblueタスクセットを一定時間（例：30分）残し、その間のロールバックは切り替え戻しだけで済むようにする。保持時間を過ぎたら旧版を終了する。
4. **DB変更が伴う場合**：expand-contractで分け、今回のリリースは後方互換な拡張のみ。旧コード（blue）でも新スキーマで動くことを保証してからデプロイし、破壊的な収縮は次リリース以降に回す。
5. **承認と証跡**：検証環境で同一アーティファクト（同一イメージダイジェスト）をテストし、本番昇格の前に手動承認を1つ置く。承認・シフト・アラーム・ロールバックの記録はCloudTrailとパイプライン実行履歴に残る。

| 判断 | 選んだもの | 理由（露出・コスト・戻す速さ） |
|---|---|---|
| 方式 | ECS blue/green＋段階シフト | 切り替え前検証ができ、戻しは切り替え戻しのみ |
| 露出の刻み | 10%→50%→100%、各段階bake 10分 | 障害の露出を最大でも段階分に抑える |
| 自動ロールバック | 5xx率／p99レイテンシのアラーム連動 | 人の判断を待たずに分単位で戻す |
| 旧版保持 | blueを30分保持 | 遅れて出る障害でも即時ロールバック可能 |
| DB変更 | expand-contractで分離 | ロールバックした旧コードが壊れない |


## 2. 試験の落とし穴（10分）

- 「canaryにすれば障害は起きない」→ canaryは露出を小さくするだけで、障害自体は防がない。検知（アラーム）と自動ロールバックが揃って初めて意味を持つ。
- 「blue/greenはコストが2倍だから選べない」→ 2倍になるのは並行稼働の時間分だけである。短時間のデプロイなら、即時ロールバックの価値と比べて許容できることが多い。恒常的な2倍と混同しない。
- 「環境ごとにビルドし直せば環境差分を吸収できる」→ 検証したものと本番のものが別物になり、検証が無効になる。1回ビルドして昇格させ、環境差分は設定注入で吸収する。
- 「アーティファクトストアは既定暗号化でクロスアカウント共有できる」→ クロスアカウントではカスタマーマネージドKMSキーとキーポリシーでの許可が要る。
- 「Lambdaの$LATESTに重み付けしてcanaryする」→ 重み付けは発行済みバージョン間のエイリアス振り分けである。$LATESTは対象外。
- 「DBの列削除と新コードを同じリリースに入れて一気に切り替える」→ ロールバックした旧コードが壊れる。expand-contractで破壊的変更を分離する。
- 「feature flagを付ければデプロイ方式は不要」→ フラグは機能の露出制御、デプロイ方式はコード配布の露出制御で、層が違う。併用するものである。
- 「承認ゲートを全段階に付ければ安全」→ パイプラインが詰まり、承認が形骸化する。本番昇格と破壊的変更に絞る。

## 3. ミニ問題（15分、答えは下）

1. 本番ECSサービスで、切り替え前に新版を本番同等条件で検証し、問題があれば数分以内に旧版へ戻したい。並行稼働のコストはデプロイ時間分なら許容できる。最も適切なのはどれか。
   A. rolling更新でタスクを少しずつ入れ替える
   B. CodeDeployによるblue/greenで、テスト用リスナーで検証してから切り替え、旧タスクセットを一定時間保持する
   C. all-at-onceで全タスクを一斉に入れ替え、問題があれば再デプロイする
   D. feature flagで新機能を無効化したままデプロイし、後で有効化する
2. マルチアカウントパイプラインで、検証環境でテストしたコンテナイメージを本番へ昇格させる。最も適切なのはどれか。
   A. 本番用にイメージを再ビルドし、本番設定を焼き込んでからデプロイする
   B. 同一イメージダイジェストを昇格させ、環境差分は設定注入で吸収し、ECRタグ不変性で上書きを防ぐ
   C. latestタグを指し続け、デプロイのたびに最新イメージを取得する
   D. 検証環境のタスク定義をコピーし、イメージ名だけ本番用に書き換える
3. canaryデプロイで自動ロールバックを設計する。最も適切なのはどれか。
   A. デプロイ完了後に人がダッシュボードを見て、問題があれば手動で戻す
   B. 5xxエラー率とp99レイテンシのCloudWatchアラームをCodeDeployに連動させ、各段階にbake timeを置いて発火時に自動で戻す
   C. エラーが1件でも出たら即座にロールバックするアラームにする
   D. ロールバック条件は障害が起きてから、その都度判断する

### 答え・解説

1. **B**。「切り替え前検証」と「数分以内のロールバック」はblue/greenの得意分野で、テスト用リスナーと旧タスクセット保持がその実体である。Aは新旧混在で切り替え前検証の場所がなく、戻しも入れ替えの再実行になる。Cは露出が最大で戻しが最も遅い。Dは機能露出の制御であり、コード配布自体の検証と戻しにはならない（併用は有効）。
2. **B**。アーティファクト不変性と「1回ビルドして昇格」が本体で、ダイジェスト固定とタグ不変性がその担保になる。AとDは検証したものと本番のものが別物になる。Cはlatestが指す先が変わりうるため、再現性もロールバックの確実性も失われる。
3. **B**。見るメトリクス・しきい値・評価期間・bake timeを事前に決め、アラーム連動で人の判断なしに戻すのが自動ロールバックの設計である。Aは検知と判断が人依存で遅い。Cは瞬間的なエラーで誤発火し、デプロイが進まなくなる。Dは条件を事前に決めていない時点で自動化になっていない。

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①blue/green・canary・rollingの使い分けを露出・コスト・戻す速さで1行。②自動ロールバックの発火条件に必要な要素を1行。③「1回ビルドして昇格」の理由を1行。
- 弱点メモ：コンピュート別の実装形（Lambdaエイリアス／ECS blue/green／ASGリフレッシュ／EKS）、expand-contract、クロスアカウントのアーティファクト暗号化のうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は変更を安全に届ける形を作った。明日はそのパイプラインに「入れてよい変更か」を判定するセキュリティゲート（DevSecOps）を足す。

## 関連

- `week6-kickoff.md` — 第6週キックオフ（チェックポイント2が今日の通しシナリオ）
- `week6-day1-iac-decisions.md` — 昨日：IaCの意思決定（配る・縛る・見つける）
- `week5-day1-multi-account-network.md` — マルチアカウント分離の原則（パイプラインの前提）
- `week4-day2-encryption-kms.md` — KMSとキーポリシー（クロスアカウントのアーティファクト暗号化）
- `week3-day2-ecs-eks-fargate.md` — ECS／EKSの基礎（今日の実装形の土台）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Day 2 (Tue 12/15) Study Sheet: CI/CD and Safe Deployment — Deliver Changes Small, Roll Back Automatically When They Turn Bad

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 5 (Operational Excellence and Automation), first half of Task 5.2. Yesterday (Day 1) decided "how to distribute the desired state." Today is about **how to deliver that change to production**. The core judgments are two: (1) how to keep the exposure of a change small (choosing blue/green, canary, or rolling), and (2) how to detect deterioration and roll back automatically (alarm-linked rollback). Weekend checkpoint 2 (choosing among deployment strategies and automatic rollback conditions) is today's worked scenario. Tomorrow (Wed 12/16) is DevSecOps, adding security gates to the pipeline.

## 0. Review: connecting to Day 1 (10 min)

- Day 1 in one line: "distributing, constraining, and detecting are different things." StackSets distribute, SCPs constrain, Config and drift detection detect. Today's pipeline is the mechanism that automates "distributing" and makes it progressive. Put both infrastructure changes and application changes on the same pipeline discipline: preview → approve → progressive rollout → monitor → roll back.
- The change set from Day 1 is, in today's words, a "pre-deployment preview." Built into a pipeline, diff review and approval for infrastructure changes become a mechanism rather than a human runbook.
- Today's core: "**deployment is not a gamble; it is the design of exposure size and rollback speed**." Release to everyone at once (all-at-once), to a small slice first while watching (canary), build old and new side by side and switch (blue/green), or replace a few at a time (rolling). And decide before deploying which metrics, turning how bad, trigger an automatic rollback.

## 1. Core decision framework (25 min)

### 1.1 The shape of a multi-account pipeline

- The basic shape is "put the pipeline in a tooling account (a CI/CD-only account) and deploy cross-account into each environment account." Place CodePipeline in the tooling account; it assumes a deployment role prepared in the target account to deploy. On the premise that dev, staging, and production are separated by account (the separation principle from Week 5 Day 1), the pipeline becomes the single legitimate route across that boundary.
- Where artifacts live: to let other accounts read the pipeline's artifact store (S3), encrypt it with a **customer managed KMS key** and allow the target accounts' roles to decrypt in the key policy. The classic trap is that AWS managed keys or default encryption cannot be shared cross-account (Week 4 Day 2's "the key policy holds the permission" applies here too).
- Permission design: separate deployment roles per environment, and scope the trust policy so the production role can be assumed only from the pipeline. Eliminating "developers can deploy directly to production" and funneling changes through the pipeline serves both auditability (CloudTrail shows who approved what, when) and safety.
- **Build the artifact once and promote the same artifact across environments.** The substance of the guarantee is that what was tested in staging is identical to what enters production. Rebuilding per environment makes "what was tested" and "what is in production" different things, and testing loses its meaning. Pin container images by digest and enable ECR tag immutability to prevent overwrites. Do not bake environment-specific configuration into the artifact; inject it from the environment side (SSM Parameter Store / Secrets Manager, etc.).

### 1.2 Choosing a deployment strategy: exposure, cost, rollback speed

| Strategy | Shape of exposure | Rollback | Cost | Validation scope | Fits when |
|---|---|---|---|---|---|
| All-at-once | All hosts and users get the new version at once | Requires redeployment; slow | Minimal | All of production is the test bed | Dev environments, low-impact changes |
| Rolling | Replaced a few at a time (old/new coexist for a while) | Re-run the replacement in reverse; medium | Almost no extra capacity | Verified on production traffic during replacement | No spare capacity, coexistence acceptable |
| Canary | Small share first (e.g. 10%), watch, then expand | Just shift traffic back to the old version; fast | Small extra capacity | Production validation on a slice of real traffic | Normal production deployments minimizing risk |
| Blue/green | New environment (green) built in parallel, switch over all at once | Just switch back; fastest | Parallel running temporarily doubles cost | Green can be validated alone before switching | Immediate rollback required, pre-switch validation wanted |

- Order of decision: (1) How fast must rollback be? (If minutes matter in an incident, blue/green or canary.) (2) Can you pay for parallel running? (Blue/green temporarily doubles cost, but for a short time it is often acceptable.) (3) Is old/new coexistence acceptable? (Rolling and canary have coexistence periods, which presuppose DB schema and API compatibility.) (4) Do you want to validate in a production-equivalent environment before switching? (Blue/green's green is that place.)
- Be precise about canary vs. blue/green: canary "shifts by percentage in stages," blue/green "prepares two environments and switches." In CodeDeploy configurations for Lambda/ECS you can specify traffic-shift steps such as canary (e.g. 10% for 5 minutes, then the rest at once) or linear (e.g. 10% every minute). Stage the shift in blue/green and it behaves like a canary. Read by "how exposure is stepped and how you go back," not by strategy name.
- A feature flag is a tool that separates "deployment" from "release (enabling a feature)" (e.g. AppConfig feature flags). Ship the code to all hosts first, and control the feature on/off with the flag. If something goes wrong, flipping the flag stops it with no redeployment. The price is branching in code and flag cleanup (flag debt). Read it not as "a substitute for a deployment strategy" but as "one more layer of exposure control."

### 1.3 Implementation shape per compute type

| Compute | Progressive deployment implementation | Key points |
|---|---|---|
| Lambda | Weighted alias routing + CodeDeploy | The alias splits traffic by percentage between old and new versions. Pre/post traffic hooks (validation Lambdas) verify automatically before and after the shift |
| ECS | Blue/green via CodeDeploy (two target groups + listener switching) | Validate green beforehand on a test listener; keep old tasks for a while after switching so rollback is immediate |
| EC2/ASG | ASG instance refresh (rolling), or new ASG + ALB weighting (blue/green/canary) | Checkpoints allow staged pauses and confirmation. The standard shape for AMI updates |
| EKS | Rolling update (default); canary/blue-green with Argo Rollouts etc. | Kubernetes standard is rolling. Add a Rollouts-style tool when staged exposure and automated analysis are needed |

- Lambda trap: alias weighting is "splitting between versions" and cannot be used with the unpublished $LATEST. Publishing versions and pointing the alias at them is the premise.
- ECS blue/green trap: delete the old task set right after switching and rollback becomes a rebuild. The design of how long the old version is kept (bake time / termination wait) is the substance of "rollback speed."
- Common to every compute type is the structure "prepare two traffic destinations and move the percentage." ALB weighted target groups, Lambda alias weights, and Route 53 weighted routing are the same idea at different layers.

### 1.4 Automatic rollback, approvals, and DB migrations

- **Automatic rollback trigger conditions** are decided before deploying: which metrics to watch (5xx error rate, p99 latency, unhealthy target count, synthetic monitoring close to business KPIs), thresholds, and evaluation period (how many minutes / consecutive data points of deterioration before rolling back). CodeDeploy can roll back automatically in response to CloudWatch alarms, and also on deployment failure. Decide in advance how to treat alarms in INSUFFICIENT_DATA. In a low-traffic canary, the error-rate denominator is small and misjudgment is easy.
- **Bake time**: after each canary stage or a blue/green switch, monitor for a set time before proceeding or deleting the old version. Too short and you miss late-appearing failures (memory leaks, cache poisoning, batch interactions); too long and deployments slow down. Work backward from how failures manifest to decide "how many minutes to watch."
- **Approvals / manual gates**: use CodePipeline manual approval actions to insert human confirmation before production deployment. Separation of duties between approver and executor, approval notifications (SNS), and approval records become the audit trail. Putting approval on everything clogs the pipeline, so the standard is to limit it to "promotion to production" and "destructive changes (DB migrations, infrastructure replacement)."
- **DB migration safety (expand-contract)**: split schema changes into "expand (backward-compatible changes such as adding a column) → deploy code that works with both old and new → data migration/backfill → switch reads → contract (destructive changes such as dropping the old column go in a later release)." During old/new coexistence (rolling/canary), old code must run on the new schema; putting a destructive change in the same release breaks rolled-back old code on the new schema. Design "rollback-ability" on the data side too, not just the code side.

### 1.5 Worked scenario: checkpoint 2, "production deployment strategy and automatic rollback"

Requirement: deploy a production web app (ECS on Fargate + ALB, Aurora) in a form that can be rolled back within minutes of an incident.

1. **Strategy**: choose ECS blue/green (CodeDeploy). Start the green task set in parallel, pass health checks and smoke tests on the test listener, then shift the production listener in stages (e.g. 10% → 50% → 100%). Exposure stepping is canary-like; the way back is blue/green-like. Accept the parallel-running cost as limited to deployment time.
2. **Automatic rollback conditions**: place a bake time (e.g. 10 minutes) at each shift stage, and link CloudWatch alarms (ALB 5xx rate, target response time p99, abnormal ECS task exits) to CodeDeploy. On alarm, roll back automatically (return traffic to blue). Shape alarm evaluation so momentary spikes do not misfire, e.g. "2 of 3 data points over threshold within 5 minutes."
3. **Keeping the old version**: after the switch completes, keep the blue task set for a set time (e.g. 30 minutes) so rollback during that window is just switching back. Terminate the old version after the retention period.
4. **If a DB change is involved**: split it with expand-contract; this release contains only the backward-compatible expansion. Guarantee that old code (blue) runs on the new schema before deploying, and defer the destructive contraction to a later release.
5. **Approval and audit trail**: test the identical artifact (same image digest) in staging, and place one manual approval before production promotion. Records of approval, shifting, alarms, and rollback remain in CloudTrail and the pipeline execution history.

| Decision | Chosen | Reason (exposure, cost, rollback speed) |
|---|---|---|
| Strategy | ECS blue/green + staged shift | Pre-switch validation possible; rollback is just switching back |
| Exposure steps | 10% → 50% → 100%, 10-min bake per stage | Incident exposure capped at one stage's share |
| Automatic rollback | Alarms on 5xx rate / p99 latency | Roll back in minutes without waiting for human judgment |
| Old version retention | Keep blue for 30 minutes | Immediate rollback even for late-appearing failures |
| DB change | Separated via expand-contract | Rolled-back old code does not break |


## 2. Exam traps (10 min)

- "Use canary and incidents won't happen" → Canary only shrinks exposure; it does not prevent the incident itself. It means something only together with detection (alarms) and automatic rollback.
- "Blue/green doubles cost, so it cannot be chosen" → The doubling applies only to the parallel-running time. For a short deployment it is often acceptable weighed against immediate rollback. Do not confuse it with a permanent doubling.
- "Rebuilding per environment absorbs environment differences" → What was tested and what is in production become different things, invalidating the test. Build once, promote, and absorb environment differences through configuration injection.
- "The artifact store can be shared cross-account with default encryption" → Cross-account requires a customer managed KMS key and permission in the key policy.
- "Weight $LATEST in Lambda to canary" → Weighting is alias splitting between published versions. $LATEST is not eligible.
- "Put the DB column drop and the new code in the same release and switch all at once" → Rolled-back old code breaks. Separate destructive changes with expand-contract.
- "Add feature flags and deployment strategy becomes unnecessary" → Flags control feature exposure; deployment strategy controls code-distribution exposure. Different layers; use them together.
- "Approval gates at every stage make it safe" → The pipeline clogs and approvals become theater. Limit them to production promotion and destructive changes.

## 3. Mini-questions (15 min, answers below)

1. For a production ECS service, you want to validate the new version under production-equivalent conditions before switching, and return to the old version within minutes if there is a problem. Parallel-running cost is acceptable for the deployment duration. Which is most appropriate?
   A. Replace tasks a few at a time with a rolling update
   B. Blue/green via CodeDeploy: validate on a test listener before switching, and keep the old task set for a set time
   C. Replace all tasks at once (all-at-once) and redeploy if there is a problem
   D. Deploy with the new feature disabled by a feature flag and enable it later
2. In a multi-account pipeline, you promote a container image tested in staging to production. Which is most appropriate?
   A. Rebuild the image for production, baking in production configuration, then deploy
   B. Promote the identical image digest, absorb environment differences through configuration injection, and prevent overwrites with ECR tag immutability
   C. Keep pointing at the latest tag and fetch the newest image at each deployment
   D. Copy the staging task definition and rewrite only the image name for production
3. You design automatic rollback for a canary deployment. Which is most appropriate?
   A. After deployment completes, a person watches a dashboard and rolls back manually if there is a problem
   B. Link CloudWatch alarms on 5xx error rate and p99 latency to CodeDeploy, place a bake time at each stage, and roll back automatically when an alarm fires
   C. Make an alarm that rolls back immediately if even one error occurs
   D. Decide rollback conditions case by case after an incident happens

### Answers and explanations

1. **B**. "Pre-switch validation" and "rollback within minutes" are blue/green's strengths, and the test listener plus old task set retention are their substance. A has old/new coexistence with no place for pre-switch validation, and rollback means re-running the replacement. C has maximum exposure and the slowest rollback. D controls feature exposure and does not validate or roll back the code distribution itself (using it together is valid).
2. **B**. Artifact immutability and "build once and promote" are the substance; digest pinning and tag immutability are the guarantee. In A and D, what was tested and what is in production become different things. In C, what latest points to can change, losing both reproducibility and rollback certainty.
3. **B**. Deciding the metrics, thresholds, evaluation period, and bake time in advance and rolling back on alarm without human judgment is the design of automatic rollback. A depends on human detection and judgment and is slow. C misfires on momentary errors and deployments stop progressing. D has not decided conditions in advance, so it is not automation at all.

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) how to choose among blue/green, canary, and rolling by exposure, cost, and rollback speed, one line. (2) The elements needed in automatic rollback trigger conditions, one line. (3) Why "build once and promote," one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — implementation shape per compute type (Lambda alias / ECS blue/green / ASG refresh / EKS), expand-contract, and cross-account artifact encryption.
- Connection to tomorrow: today you built the shape for delivering changes safely. Tomorrow adds security gates to that pipeline to judge "is this change allowed in?" (DevSecOps).

## Related

- `week6-kickoff.md` — Week 6 kickoff (checkpoint 2 is today's worked scenario)
- `week6-day1-iac-decisions.md` — Yesterday: IaC decisions (distribute, constrain, detect)
- `week5-day1-multi-account-network.md` — Multi-account separation principles (the pipeline's premise)
- `week4-day2-encryption-kms.md` — KMS and key policies (cross-account artifact encryption)
- `week3-day2-ecs-eks-fargate.md` — ECS/EKS basics (the foundation for today's implementation shapes)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
