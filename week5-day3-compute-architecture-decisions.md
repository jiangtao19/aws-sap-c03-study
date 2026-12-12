<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第5週 Day 3（水 12/9）学習シート：コンピュートアーキテクチャの意思決定

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）と分野③（コスト最適化）の統合。第3週 Day 1〜3 で学んだ Lambda、ECS／EKS、EC2 を「どれを選ぶか」の判断フローに落とし込む回で、新しいサービスを覚える回ではない。週末（12/12〜13）の分野①②総仕上げでは、今日の判断フローがそのままチェックポイント1問目（開発アカウントの Lambda から本番アカウントの KMS 暗号化 S3 を読む）の前提になる。明日（木 12/10）は防御の深さ（Defense in Depth）を1つのシナリオで通す。

## 0. 復習：第3週 Day 1〜3 とのつなぎ（10分）

- Day 1の要点：Lambda は「イベントが来たときだけ短く動く・最大15分・サーバー管理なし」。失敗時の動きは呼び出し形態（同期・非同期・ストリーム）で変わり、重複は冪等で防ぐ。
- Day 2の要点：ECS は「タスク定義＋サービス」で、長時間・常駐のコンテナの受け皿。Fargate は基盤管理なし、Fargate Spot は安いが中断あり、EC2 起動タイプは細かい制御ができる。EKS は Kubernetes の経験・マニフェストを活かすとき。
- 昨日の Day 2（データ）の要点：「まずアクセスパターンを聞く。サービス名から入らない」。今日も同じで、コンピュートは「**まず実行の形を聞く。サービス名から入らない**」。イベント駆動か、常駐か、バッチか。実行時間が短いか長いか。負荷が読めるか読めないか。条件を4つに分解できれば、選ぶコンピュートはほぼ決まる。
- 今日の覚え方の芯は「**短く・散発的なら Lambda、長く・常駐するならコンテナ、特殊な制御が要るなら EC2**」。そして「安い」はサービスの名前ではなく、負荷の形で決まる。

## 1. 判断フロー：4つの問い（15分）

コンピュートを選ぶとき、順番に聞く4つの問い。

- **Q1：実行の形は？** イベントが来たときだけ動く（S3 アップロード、API 呼び出し、スケジュール）→ Lambda。ずっと動き続けるサービス（Web API、常駐ワーカー）→ ECS／EKS（Fargate）か EC2。決まった時刻にまとめて走るバッチ → Lambda（短ければ）か ECS（Fargate）のスケジュール実行。
- **Q2：実行時間は？** 15分以内に収まる → Lambda が候補。15分を超える → Step Functions で分割できないか考える。分割できない・したくない長時間処理 → ECS（Fargate）か EC2。Lambda に無理に載せないのが要点（第3週 Day 1 の Q1）。
- **Q3：負荷の形は？** 散発的で、波が大きく読めない → Lambda（使った分だけの課金、アイドル時は $0 に近い）。定常的で、ずっと一定の負荷 → ECS（Fargate）か EC2 の常駐で、予約・Savings Plans を組み合わせる。急なスパイクがある → 自動スケーリングの速さが決め手になる（後述 §2）。
- **Q4：特別な要件は？** 特殊な OS・カーネル・ライセンス、GPU、デーモンの常駐配置、インスタンスタイプの細かい指定 → EC2。Kubernetes のマニフェスト・Helm・運用知識を活かす → EKS。AWS で完結させ、管理を減らす → ECS（Fargate）。どれも当てはまらなければ、まず Lambda か Fargate から考える。

| 観点 | Lambda | ECS／EKS（Fargate） | EC2 |
|---|---|---|---|
| 単位・実行時間 | 関数、最大15分 | コンテナ、長時間・常駐可 | サーバー、自由だが管理が必要 |
| 課金 | 実行回数＋実行時間（ミリ秒単位、メモリ量に比例）。アイドル時はほぼ $0 | タスク起動中の vCPU・メモリ量に応じた従量課金。Fargate Spot はさらに安いが中断あり | インスタンス起動中の料金。オンデマンド／Savings Plans／スポット |
| スケーリング | イベント量に応じて自動（同時実行数の上限あり） | Service Auto Scaling／HPA でタスク・Pod を増減 | Auto Scaling グループで台数を増減 |
| 管理 | サーバー管理なし | コンテナ管理のみ（Fargate は基盤なし） | OS・パッチ・基盤まで管理 |
| 向く場面 | 短いイベント処理、API の裏側、S3 トリガー | 長時間バッチ、常駐サービス、コンテナ化済み | 特殊な OS・長時間・常駐で細かく制御したい場面 |

- **試験の見分け方**：「イベントが来たときだけ短く動く」「サーバー管理なし」→ Lambda。「15分を超える／常駐する／コンテナで動かしたい」→ ECS（Fargate）。「Kubernetes の経験があるチーム」→ EKS。「特殊な OS・GPU・ライセンス」→ EC2。問題文に「コストを最小に」とあれば、負荷の形（散発か定常か）とセットで読む。

## 2. スケーリング：速さと、どこまで増えるか（10分）

負荷が急に増えたとき、どれだけ速く、どこまで増えるかが違う。

- **Lambda**：イベントが増えれば、同時実行数が自動で増える。スケールの速さは3つの中で最も速い部類。ただし既定ではアカウント・リージョンあたりの同時実行数に上限（1,000）があり、超えるとスロットルされる。予約された同時実行数（Reserved Concurrency）で上限を確保・制限できる。コールドスタートは、プロビジョニングされた同時実行数（Provisioned Concurrency）で抑えるが、常時コストがかかるため、レイテンシが厳しい API のピーク時間帯などに絞る。
- **ECS（Fargate）**：Service Auto Scaling で希望タスク数を増減する。ターゲット追跡（ALB リクエスト数／CPU 使用率を目標値に保つ）、ステップ、スケジュール指定。タスクの起動には数十秒かかるため、Lambda ほど即座ではない。ALB と組み合わせるときは、ヘルスチェックの猶予期間を設定し、起動直後のタスクを異常と誤判定しないようにする。
- **EKS**：Pod は HPA（Horizontal Pod Autoscaler）で増減し、ノードは Cluster Autoscaler または Karpenter で増減する。Karpenter は空き容量に応じて最適なインスタンスを素早く選ぶ新しい方式。Fargate プロファイルではノード管理が不要だが、DaemonSet は使えない。
- **EC2**：Auto Scaling グループで台数を増減する。ターゲット追跡、ステップ、スケジュール、予測スケーリングがある。インスタンスの起動には数分かかるため、急なスパイクへの即応は Lambda や Fargate より遅い。ウォームプール（事前に起動済みのインスタンスを待機させる）で起動遅延を抑える手もある。
- **スケーリングの考え方**：速さの順はおおむね Lambda ＞ Fargate／EKS ＞ EC2。試験では「急なスパイクに即座に対応したい」→ Lambda か、事前に温めておいた Fargate／EC2。「負荷が読める定常的な増加」→ どの方式でも、ターゲット追跡の Auto Scaling で対応できる。スケーリングの上限（Lambda の同時実行数、ASG の最大台数、Fargate のタスク数上限）を決めておかないと、コストが青天井になる。

## 3. コスト：安さは負荷の形で決まる（10分）

同じ処理でも、負荷の形が違えば「安い」選択肢が変わる。分野③の視点である。

- **散発的な負荷 → Lambda が安い**。リクエストが無い時間は課金がほぼ発生しない。逆に、24時間ずっと一定の高い負荷を Lambda で受け続けると、実行時間の課金が積み上がり、常駐の Fargate／EC2 より高くなることがある。「Lambda＝常に安い」ではない。
- **定常的な負荷 → 常駐＋予約が安い**。EC2 は Savings Plans（1年・3年契約）やリザーブドインスタンスで大幅な割引が得られる。Fargate は Savings Plans（Compute Savings Plans）の対象にもなる。負荷が読めるなら、オンデマンドのままにしない。
- **中断してよいバッチ → スポットが安い**。Fargate Spot は Fargate より大幅に安いが、中断されうるため、処理は冪等にし、チェックポイントを S3／DynamoDB に書いて、SQS に戻して再実行できる設計にする。EC2 スポットインスタンスも同じ考え方で、2分前の中断通知に備える。
- **コストの罠**：プロビジョニングされた同時実行数（Lambda）は常時コストがかかる。常駐の EC2 は、アイドル時間も課金される。Fargate はタスクが動いているあいだ課金される。どれも「使っていないのに払っている」部分があるかどうかで見直す。試験では「コストを最小に」という条件が付いたら、まず「負荷は散発か、定常か、中断してよいか」を聞く。

| 負荷の形 | 安くなりやすい選択肢 | 注意点 |
|---|---|---|
| 散発的・波が大きい | Lambda（使った分だけ） | 常駐負荷を Lambda で受けると高くなる |
| 定常的・読める | EC2＋Savings Plans、Fargate＋Compute Savings Plans | 予約はコミットメント。負荷が減ると無駄になる |
| 中断してよいバッチ | Fargate Spot、EC2 スポット | 冪等性とチェックポイント、再実行設計が必須 |
| 急なスパイク | Lambda、事前に温めた Fargate／EC2 | スケーリング上限を決めないとコストが青天井になる |

## 4. ミニ問題（15分、答えは下）

**Q1**：レイテンシが厳しい API の裏側で、1件あたり数秒の処理をする。トラフィックは日中に急なスパイクがあり、夜間はほぼ無い。Lambda と ECS（Fargate）のどちらを選ぶか。コールドスタートとコストの観点から説明せよ。

**Q2**：毎日深夜に30分かかるバッチと、日中ずっと一定の負荷で動く Web サービスがある。バッチと Web サービスで、それぞれどのコンピュートを選ぶか。コストの観点から理由とともに説明せよ。

**Q3**：Kubernetes の経験があるチームが、定常的な負荷の Web サービスを AWS に移行したい。ECS（Fargate）と EKS のどちらを勧めるか。さらにコストを抑える方法を1つ挙げよ。

### 答え・解説

- **A1**：**Lambda** を選ぶ。夜間はほぼリクエストが無いため、アイドル時の課金がほぼ発生しない Lambda が安い。日中の急なスパイクにも、同時実行数が自動で増える Lambda が即座に対応できる。コールドスタートが心配なら、プロビジョニングされた同時実行数をピーク時間帯に絞って使う。ただし常時コストがかかるため、夜間まで温めておく必要はない。Fargate を選ぶと、夜間もタスクを動かし続けるか、スケールイン／アウトの遅れ（タスク起動に数十秒）を考える必要があり、スパイクへの即応とコストの両方で不利になる。なお、同時実行数の上限（既定1,000）に当たるほどバーストするなら、予約された同時実行数で上限を確保する。
- **A2**：バッチは **ECS（Fargate）**、Web サービスは **ECS（Fargate）か EC2 の常駐＋Savings Plans** を選ぶ。バッチは30分かかるため Lambda には載らない（15分の壁）。深夜1回だけなら Fargate が適しており、タスク実行時間分だけの課金で済む。中断してよければ Fargate Spot でさらに安くできるが、その場合は冪等性とチェックポイント、SQS への再実行設計が要る。Web サービスは日中ずっと一定の負荷なので、Lambda で受け続けると実行時間の課金が積み上がる。常駐の Fargate か EC2 にし、負荷が読める分は Compute Savings Plans／Savings Plans で割引を受ける。2つのワークロードでコンピュートを分けるのが要点で、「1つのサービスで全部」を選ばない。
- **A3**：**EKS** を勧める。既存のマニフェスト・Helm・運用知識をそのまま活かせるから。ECS だとマニフェストを作り直すことになり、移行コストが上がる。ALB への公開は AWS Load Balancer Controller＋Ingress で、Pod の IP をターゲットにする。IAM 権限は IRSA（または EKS Pod Identity）で ServiceAccount にロールを結び付け、ノードのロールを共有しない。コストを抑える方法は、定常的な負荷の分を Compute Savings Plans（1年・3年契約）でカバーすること。または、Pod のリクエスト（CPU／メモリ）を実測に合わせて見直し、過剰なリソース要求を削ること。ノード側は Karpenter で、空き容量に応じて最適なインスタンスを選ばせるのも有効である。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「短く・散発的なら Lambda／長く・常駐するならコンテナ／安さは負荷の形で決まる」）。
- 週末の総仕上げに向けたメモ：今日の Q1〜Q3 は、チェックポイント1問目（開発アカウントの Lambda から本番アカウントの KMS 暗号化 S3 を読む）の前提になる。Lambda を選ぶ理由と、15分の壁・同時実行数の上限を、答えを見ずに言えるか週末に確認する。
- 明日（木 12/10）は防御の深さ（Defense in Depth）を1つのシナリオで通す。入口からデータまで、WAF／Shield、VPC、IAM、KMS、検出・記録を設計の言葉で言い直す。今日の「まず実行の形を聞く」と同じで、明日は「まず入口から順に、どこで止めるかを聞く」。

## 関連

- 週次プラン：`week5-kickoff.md`（水 12/9 はコンピュートの意思決定、木 12/10 は防御の深さ、金 12/11 は分野①②の総仕上げ）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambda の15分制限、同期・非同期・ストリームのリトライと冪等性、VPC 内 Lambda の罠）
- Day 2 シート：`week3-day2-ecs-eks-fargate.md`（ECS のタスク定義・タスクロールとタスク実行ロール、Fargate／Fargate Spot／EC2、EKS と IRSA）
- Day 3 シート：`week3-day3-stepfunctions-eventbridge-sqs-sns.md`（長時間処理の分割、冪等性、条件付き書き込み）
- Day 2 シート（第5週）：`week5-day2-data-architecture-decisions.md`（「まずアクセスパターンを聞く」判断フロー、マルチリージョン、キャッシュ）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 5 Day 3 (Wed 12/9) Study Sheet: Compute Architecture Decisions

Time required: 60 minutes (review 10 min + concepts / execution models 25 min + how to choose 10 min + questions 15 min). Integration of Domain 1 (architecture design and implementation) and Domain 3 (cost optimization). This session turns Lambda, ECS/EKS, and EC2 — covered in Week 3 Days 1–3 — into a decision flow for "which one to choose"; it is not about memorizing new services. In the weekend (12/12–13) Domains 1+2 wrap-up, today's decision flow becomes the premise for checkpoint question 1 (reading a KMS-encrypted S3 bucket in the production account from a Lambda function in the development account). Tomorrow (Thu 12/10) walks through Defense in Depth in a single scenario.

## 0. Review: Connecting to Week 3 Days 1–3 (10 min)

- Day 1 key point: Lambda "runs briefly only when an event arrives, max 15 minutes, no server management." Failure behavior changes with the invocation type (synchronous, asynchronous, stream), and duplicates are prevented with idempotency.
- Day 2 key point: ECS is "task definition + service," the home for long-running, always-on containers. Fargate needs no infrastructure management, Fargate Spot is cheap but can be interrupted, and the EC2 launch type allows fine-grained control. EKS is for when you want to leverage Kubernetes experience and manifests.
- Yesterday's Day 2 (data) key point: "Ask about the access pattern first. Don't start from the service name." Today is the same: for compute, "**ask about the execution shape first. Don't start from the service name**." Is it event-driven, always-on, or batch? Is the runtime short or long? Is the load predictable or not? If you can break the conditions down into four, the compute choice is almost decided.
- Today's core mnemonic: "**Short and sporadic → Lambda; long and always-on → containers; special control needed → EC2**." And "cheap" is determined not by the service name, but by the shape of the load.

## 1. Decision Flow: Four Questions (15 min)

Four questions to ask in order when choosing compute.

- **Q1: What is the execution shape?** Runs only when an event arrives (S3 upload, API call, schedule) → Lambda. A service that runs continuously (Web API, always-on worker) → ECS/EKS (Fargate) or EC2. A batch that runs together at a set time → Lambda (if short) or scheduled execution on ECS (Fargate).
- **Q2: How long does it run?** Fits within 15 minutes → Lambda is a candidate. Exceeds 15 minutes → consider whether Step Functions can split it up. Long-running processing that can't or shouldn't be split → ECS (Fargate) or EC2. The key point is not to force it onto Lambda (Week 3 Day 1, Q1).
- **Q3: What is the load shape?** Sporadic, with large, unpredictable waves → Lambda (pay only for what you use; near $0 when idle). Steady, constant load all the time → always-on ECS (Fargate) or EC2, combined with reservations / Savings Plans. Sudden spikes → scaling speed is the deciding factor (see §2 below).
- **Q4: Any special requirements?** Special OS/kernel/license, GPU, always-on daemon placement, fine-grained instance type selection → EC2. Leveraging Kubernetes manifests, Helm, and operational knowledge → EKS. Staying within AWS and reducing management → ECS (Fargate). If none of these apply, start by considering Lambda or Fargate.

| Aspect | Lambda | ECS/EKS (Fargate) | EC2 |
|---|---|---|---|
| Unit / runtime | Function, max 15 minutes | Container, long-running / always-on OK | Server, flexible but requires management |
| Billing | Requests + execution time (per millisecond, proportional to memory). Near $0 when idle | Pay-as-you-go based on vCPU/memory while the task runs. Fargate Spot is even cheaper but can be interrupted | Charged while the instance runs. On-Demand / Savings Plans / Spot |
| Scaling | Automatic based on event volume (concurrency limit applies) | Service Auto Scaling / HPA scales tasks and Pods | Auto Scaling group scales instance count |
| Management | No server management | Container management only (Fargate: no infrastructure) | Manage everything down to OS, patches, and infrastructure |
| Good fit | Short event processing, behind APIs, S3 triggers | Long-running batch, always-on services, already containerized | Special OS, long-running, always-on where fine control is needed |

- **How to spot it on the exam**: "runs briefly only when an event arrives" / "no server management" → Lambda. "Exceeds 15 minutes / always-on / want to run containers" → ECS (Fargate). "A team with Kubernetes experience" → EKS. "Special OS / GPU / license" → EC2. If the question says "minimize cost," read it together with the load shape (sporadic or steady).

## 2. Scaling: Speed and How Far It Grows (10 min)

When load suddenly increases, how fast and how far each option scales differs.

- **Lambda**: As events increase, concurrency grows automatically. Its scaling speed is among the fastest of the three. However, by default there is a concurrency limit per account/region (1,000), and exceeding it causes throttling. Reserved Concurrency can secure or cap that limit. Cold starts can be suppressed with Provisioned Concurrency, but it carries a constant cost, so limit it to cases like peak hours for latency-sensitive APIs.
- **ECS (Fargate)**: Service Auto Scaling adjusts the desired task count. Target tracking (keeping ALB request count / CPU utilization at a target value), step scaling, and scheduled scaling are available. Task startup takes tens of seconds, so it is not as instant as Lambda. When combining with an ALB, set the health check grace period so newly started tasks aren't misjudged as unhealthy.
- **EKS**: Pods scale with HPA (Horizontal Pod Autoscaler), and nodes scale with Cluster Autoscaler or Karpenter. Karpenter is the newer approach that quickly picks the optimal instance based on available capacity. Fargate profiles eliminate node management, but DaemonSets cannot be used.
- **EC2**: An Auto Scaling group adjusts the instance count. Target tracking, step, scheduled, and predictive scaling are available. Instance startup takes several minutes, so response to sudden spikes is slower than Lambda or Fargate. Warm pools (keeping pre-launched instances on standby) can reduce startup delay.
- **Scaling mindset**: Speed order is roughly Lambda > Fargate/EKS > EC2. On the exam, "respond instantly to sudden spikes" → Lambda, or pre-warmed Fargate/EC2. "Predictable, steady growth" → target-tracking Auto Scaling works with any approach. If you don't set scaling limits (Lambda concurrency, ASG maximum size, Fargate task count limit), costs can spiral without bound.

## 3. Cost: Cheapness Is Determined by Load Shape (10 min)

Even for the same processing, the "cheap" option changes with the load shape. This is the Domain 3 perspective.

- **Sporadic load → Lambda is cheap**. Almost no charges accrue during times with no requests. Conversely, if Lambda continuously serves a constant high load 24 hours a day, execution-time charges pile up and can exceed always-on Fargate/EC2. "Lambda = always cheap" is not true.
- **Steady load → always-on + reservations is cheap**. EC2 gets large discounts with Savings Plans (1-year / 3-year commitments) or Reserved Instances. Fargate is also eligible for Savings Plans (Compute Savings Plans). If the load is predictable, don't leave it On-Demand.
- **Interruptible batch → Spot is cheap**. Fargate Spot is much cheaper than Fargate but can be interrupted, so make processing idempotent, write checkpoints to S3/DynamoDB, and design it to return work to SQS for re-execution. EC2 Spot Instances follow the same idea; prepare for the 2-minute interruption notice.
- **Cost traps**: Provisioned Concurrency (Lambda) carries a constant cost. Always-on EC2 is billed even during idle time. Fargate is billed while tasks run. Review each for "paying for something you're not using." On the exam, when a "minimize cost" condition appears, first ask "is the load sporadic, steady, or interruptible?"

| Load shape | Option likely to be cheaper | Caution |
|---|---|---|
| Sporadic, large waves | Lambda (pay for what you use) | Serving always-on load with Lambda gets expensive |
| Steady, predictable | EC2 + Savings Plans, Fargate + Compute Savings Plans | Reservations are commitments. If load drops, they go to waste |
| Interruptible batch | Fargate Spot, EC2 Spot | Idempotency, checkpoints, and re-execution design are mandatory |
| Sudden spikes | Lambda, pre-warmed Fargate/EC2 | Without scaling limits, costs spiral without bound |

## 4. Mini-Questions (15 min, answers below)

**Q1**: Behind a latency-sensitive API, each request takes a few seconds to process. Traffic spikes sharply during the day and is almost nonexistent at night. Choose between Lambda and ECS (Fargate), and explain from the perspectives of cold starts and cost.

**Q2**: There is a batch that takes 30 minutes every night, and a Web service running under constant load all day. Which compute do you choose for the batch and for the Web service, respectively? Explain with reasons from a cost perspective.

**Q3**: A team with Kubernetes experience wants to migrate a Web service with steady load to AWS. Do you recommend ECS (Fargate) or EKS? Also name one way to reduce cost further.

### Answers / Explanations

- **A1**: Choose **Lambda**. With almost no requests at night, Lambda — which charges almost nothing when idle — is cheaper. For sudden daytime spikes, Lambda's automatically growing concurrency responds instantly. If cold starts are a concern, use Provisioned Concurrency limited to peak hours. But it carries a constant cost, so there's no need to keep it warm through the night. Choosing Fargate means either keeping tasks running all night or dealing with scale-in/out lag (task startup takes tens of seconds), putting you at a disadvantage on both spike response and cost. Note that if bursts would hit the concurrency limit (default 1,000), secure capacity with Reserved Concurrency.
- **A2**: Choose **ECS (Fargate)** for the batch, and **always-on ECS (Fargate) or EC2 + Savings Plans** for the Web service. The batch takes 30 minutes, so it doesn't fit on Lambda (the 15-minute wall). Running once a night, Fargate fits well, billed only for task execution time. If interruption is acceptable, Fargate Spot is even cheaper, but then idempotency, checkpoints, and re-execution design via SQS are required. The Web service has constant load all day, so serving it continuously with Lambda piles up execution-time charges. Use always-on Fargate or EC2, and get discounts via Compute Savings Plans / Savings Plans for the predictable portion. The key point is splitting compute across the two workloads — don't pick "one service for everything."
- **A3**: Recommend **EKS**. Existing manifests, Helm charts, and operational knowledge carry over as-is. With ECS, manifests would have to be rebuilt, raising migration cost. Expose it via ALB using the AWS Load Balancer Controller + Ingress, targeting Pod IPs. For IAM permissions, bind a role to the ServiceAccount with IRSA (or EKS Pod Identity) and don't share the node role. One way to reduce cost is covering the steady-load portion with Compute Savings Plans (1-year / 3-year commitments). Alternatively, right-size Pod requests (CPU/memory) based on actual measurements to cut excessive resource requests. On the node side, using Karpenter to pick optimal instances based on available capacity is also effective.

## 5. Review Memo (remaining time)

- Write today's 3-line summary in your own words (e.g., "Short and sporadic → Lambda / long and always-on → containers / cheapness is determined by load shape").
- Memo for the weekend wrap-up: Today's Q1–Q3 become the premise for checkpoint question 1 (reading a KMS-encrypted S3 bucket in the production account from a Lambda function in the development account). Over the weekend, check whether you can state, without looking at the answers, why Lambda is chosen, plus the 15-minute wall and the concurrency limit.
- Tomorrow (Thu 12/10) walks through Defense in Depth in a single scenario. From entry point to data, restate WAF/Shield, VPC, IAM, KMS, and detection/recording in design language. Just as today was "ask about the execution shape first," tomorrow is "ask, in order from the entry point, where to stop things."

## Related

- Weekly plan: `week5-kickoff.md` (Wed 12/9 is compute decisions, Thu 12/10 is Defense in Depth, Fri 12/11 is the Domains 1+2 wrap-up)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, synchronous/asynchronous/stream retries and idempotency, Lambda-in-VPC pitfalls)
- Day 2 sheet: `week3-day2-ecs-eks-fargate.md` (ECS task definitions, task role vs. task execution role, Fargate / Fargate Spot / EC2, EKS and IRSA)
- Day 3 sheet: `week3-day3-stepfunctions-eventbridge-sqs-sns.md` (splitting long-running processing, idempotency, conditional writes)
- Day 2 sheet (Week 5): `week5-day2-data-architecture-decisions.md` (the "ask about the access pattern first" decision flow, multi-region, caching)
- Budget alerts: `week1-hands-on-budget-setup.md` (guardrails before hands-on work, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking time). Exam fee 300 USD; SAA 50% voucher expiry unreported. Diagnostic per-domain scores also unreported, so proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
