<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第3週 Day 2（火 11/24）学習シート：ECS／EKSとFargate

所要：60分（復習10分＋概念・実行モデル25分＋使い分け10分＋問題15分）。分野①（アーキテクチャ設計と実装）。Day 1のLambda（最大15分・イベント駆動）の裏側として、「15分を超える／常駐する／コンテナで動かしたい」場合の受け皿を押さえる。週末（11/28〜29）のサーバーレスパイプライン・ハンズオンではLambda中心だが、長時間バッチが出てきたときの逃げ先としてECS（Fargate）が出る。

## 0. 復習：Day 1 とのつなぎ（10分）

- Lambdaはイベント駆動・最大15分。30分かかるバッチは、Step Functionsで分割するか、ECS（Fargate）に逃げる——Day 1のQ1の答え。
- 権限の考え方は同じ。Lambdaの実行ロールと同じく、コンテナにも「何ができるか」を最小権限で付ける。Week 2のSCPはその外側のガードレール。
- 今日のキーワードは「タスク定義」「サービス」「起動タイプ」。Lambdaの「関数・トリガー・実行ロール」に対応する3点として覚える。

## 1. ECSの骨格：タスク定義とサービス（15分）

ECSはAWSマネージドのコンテナオーケストレーション。EC2やFargateの上でコンテナ（タスク）を動かす。管理するのはコンテナの配置・起動・停止までで、制御プレーンはAWS側が持つ。

- **タスク定義**：コンテナの設計図。イメージ、CPU／メモリ、ポート、環境変数、ログ設定、ネットワークモードを書く。1つのタスク定義に複数コンテナ（サイドカー：ログ転送、プロキシなど）を入れられる。
- **2つのロール（試験でよく問われる区別）**：
  - **タスク実行ロール（execution role）**：ECSエージェントが使う。ECRからのイメージプル、CloudWatch Logsへの書き込み、Secrets Manager／Parameter Storeからの取得。
  - **タスクロール（task role）**：コンテナ内のアプリが使う。DynamoDBへのPutItem、S3へのPutObjectなど。Lambdaの実行ロールに相当する。
  - 混同しやすいので、「インフラ側＝実行ロール、アプリ側＝タスクロール」と覚える。
- **サービス**：タスクを「ずっとN個動かす」ための仕組み。希望タスク数を指定し、落ちたタスクを自動で置き換える。デプロイ方式はローリング（デフォルト）、ブルー／グリーン（CodeDeploy連携）、外部デプロイ。ローリング時の `minimumHealthyPercent`（既定100%）と `maximumPercent`（既定200%）が、デプロイ中に最低何個・最大何個動くかを決める。
- **ネットワークモード**：`awsvpc` が現在の標準。各タスクにENIが付き、セキュリティグループをタスク単位で付けられる。ALBのターゲットタイプは `ip` を使う。`bridge`／`host` はEC2起動タイプの旧来方式と覚えておく。
- **スケーリング**：Service Auto Scalingで希望タスク数を増減。ターゲット追跡（例：ALBリクエスト数／CPU使用率を目標値に保つ）、ステップ、スケジュール指定。ALBと組み合わせるときは、ヘルスチェックの猶予期間（healthCheckGracePeriod）を設定し、起動直後のタスクを異常と誤判定しないようにする。

## 2. 起動タイプ：Fargate／Fargate Spot／EC2（10分）

どこでタスクを動かすかの選択。ここがDay 2の山。

| 観点 | Fargate | Fargate Spot | EC2起動タイプ |
|---|---|---|---|
| 管理 | サーバー管理なし（基盤はAWS） | 同左（Fargateと同じ） | EC2インスタンスの管理が必要（AMI、パッチ、Auto Scaling） |
| 課金 | vCPU・メモリ使用量に応じた従量課金（タスク起動中のみ） | Fargateより最大70%安いが、中断あり | インスタンス料金（常駐コスト）。リザーブド／スポット併用可 |
| 向く場面 | 常駐サービス・バッチの標準。管理を減らしたいとき | 中断してよいバッチ・非同期処理 | GPU、特殊なインスタンスタイプ、デーモン配置、細かい制御が必要なとき |
| 制限 | タスクサイズはvCPU 0.25〜16、メモリ 0.5〜120 GBの範囲。エフェメラルストレージは既定20 GB、最大200 GBまで拡張可 | 同左。実行中に中断されうるため、チェックポイント／再実行設計が要る | インスタンスの空き容量・AZに縛られる。キャパシティ管理は自分で行う |

- **Fargate Spotの中断対策**：処理は冪等にし、途中状態をS3／DynamoDBなどに書き出す。中断されたらキュー（SQS）に戻して再実行する設計にする。Day 1の「同じイベントが2回届く」話と同じ考え方。
- **キャパシティプロバイダー**：クラスターに「Fargate／Fargate Spot／EC2 Auto Scalingグループ」を割り当て、サービスごとに使う比率を決める仕組み。例：基本はFargate、バースト分はFargate Spot。
- **サービスディスカバリ**：Cloud Map連携で、サービス名でタスクを名前解決できる。ALBを使わないサービス間通信（内部API呼び出し）で使う。

## 3. EKS：Kubernetesを使うとき（10分）

EKSはマネージドKubernetes。制御プレーン（APIサーバー等）はAWSが複数AZで管理し、ワーカーは自分で用意する（マネージドノードグループ、セルフマネージド、またはFargateプロファイル）。

- **ECSとEKSの使い分け**：AWSネイティブでシンプルに済ませたいならECS。既存のKubernetesの知識・マニフェスト・ツール（Helmなど）を活かしたい、マルチクラウドで同じ運用にしたい、複雑なオーケストレーションが要るならEKS。試験では「Kubernetesの経験があるチームが移行する」→ EKS、「AWSで完結させたい」→ ECS、という文脈で出る。
- **ノードの置き方**：マネージドノードグループ（EC2の管理をAWSに寄せる）、Fargateプロファイル（ノード管理なし。Pod単位で課金）。FargateプロファイルではDaemonSetが使えない点に注意。
- **IAMの結び付け**：PodにAWS権限を渡す方法は、IRSA（IAM Roles for Service Accounts）と、より新しいEKS Pod Identity。どちらも「Pod＝KubernetesのServiceAccountにIAMロールを結び付ける」仕組みで、ノードのIAMロールを共有しない（最小権限）。試験ではIRSAの名前と目的が出やすい。
- **ALBとの組み合わせ**：AWS Load Balancer Controllerを入れ、IngressリソースでALBを自動作成する。ECSのサービス＋ALBと同じく、ターゲットはPodのIP。EKSではCoreDNSがクラスター内名前解決を担う。
- **スケーリング**：PodはHPA（Horizontal Pod Autoscaler）で増減、ノードはCluster AutoscalerまたはKarpenterで増減。Karpenterは空き容量に応じて最適なインスタンスを素早く選ぶ新しい方式。

## 4. ミニ問題（15分、答えは下）

**Q1**：1件30分かかるバッチをコンテナで毎日深夜に動かしたい。FargateとEC2起動タイプのどちらを選ぶか。コストと管理の観点から理由とともに説明せよ。Fargate Spotを使う場合の注意点も挙げよ。

**Q2**：ECSのタスクからDynamoDBに書き込めない。タスク定義にはタスクロールとタスク実行ロールが両方付いている。どこを確認するか。2つのロールの役割の違いから説明せよ。

**Q3**：Kubernetesの経験があるチームが、既存のマニフェストを活かしてAWSに移行したい。ECSとEKSのどちらを勧めるか。ALBへの公開方法と、PodへのIAM権限の渡し方も含めて説明せよ。

### 答え・解説

- **A1**：深夜1回だけのバッチならFargate。EC2起動タイプだとインスタンスを常駐させるか、起動・停止の管理が要る。Fargateはタスク実行時間分だけの課金で、サーバー管理も不要。Fargate Spotならさらに安いが、中断されうるため、処理は冪等にし、チェックポイントをS3／DynamoDBに書いて、SQSに戻して再実行できる設計にする。30分を超える処理でも、Fargateなら15分の壁はない（Day 1のLambdaとの対比）。
- **A2**：DynamoDBへの書き込みはアプリの権限＝タスクロールの問題。タスク実行ロールはイメージ取得やログ出力のためのもので、DynamoDBの許可を付けてもアプリは使えない。タスクロールに `dynamodb:PutItem` を対象テーブルだけに許可しているか、タスク定義でそのタスクロールを指定しているかを確認する。ネットワーク面では、VPC内のタスクからDynamoDBへはゲートウェイエンドポイントかNATが必要（Day 1のQ3と同じ罠）。
- **A3**：EKSを勧める。既存のマニフェスト・Helm・運用知識をそのまま活かせるから。ALBへの公開はAWS Load Balancer Controller＋Ingressで、PodのIPをターゲットにする。IAM権限はIRSA（またはEKS Pod Identity）でServiceAccountにロールを結び付け、ノードのロールを共有しない。ECSだとマニフェストを作り直すことになり、移行コストが上がる。

## 5. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「ECSはタスク定義＋サービス／実行ロールとタスクロールは別物／長時間・常駐はFargate、K8s経験があればEKS」）。
- 週末ハンズオンとの接続：「Lambdaで15分を超える処理が出たら、Step Functionsで分割するかECS（Fargate）に逃げる」という判断を、ハンズオンの設計メモに1行残す。
- 片付け：ハンズオンで作ったリソースは、終わったら削除してCost Explorerで確認する（予算アラートのシート参照）。

## 関連

- 週次プラン：`week3-kickoff.md`（火 11/24 は ECS／EKS と Fargate、水 11/25 は Step Functions・EventBridge・SQS／SNS）
- Day 1 シート：`week3-day1-lambda-serverless.md`（Lambdaの15分制限、同期・非同期・ストリームのリトライと冪等性、VPC内Lambdaの罠）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 3 Day 2 (Tue 11/24) Study Sheet: ECS / EKS and Fargate

Time required: 60 minutes (review 10 minutes + concepts and execution model 25 minutes + choosing between options 10 minutes + questions 15 minutes). Domain 1 (Architectural design and implementation). As the flip side of Day 1's Lambda (maximum 15 minutes, event-driven), get a grip on the fallback for cases where processing "takes more than 15 minutes / runs continuously / should run in a container." The weekend (11/28–29) serverless pipeline hands-on centers on Lambda, but ECS (Fargate) comes up as the escape route when a long-running batch appears.

## 0. Review: Connecting to Day 1 (10 minutes)

- Lambda is event-driven with a maximum of 15 minutes. For a batch that takes 30 minutes, either split it with Step Functions or escape to ECS (Fargate) — that was the answer to Day 1 Q1.
- The approach to permissions is the same. Just like Lambda's execution role, give containers "what they can do" with least privilege. Week 2's SCPs are the guardrails outside that.
- Today's keywords are "task definition," "service," and "launch type." Remember them as the trio corresponding to Lambda's "function, trigger, execution role."

## 1. The Skeleton of ECS: Task Definitions and Services (15 minutes)

ECS is AWS's managed container orchestration. It runs containers (tasks) on EC2 or Fargate. What you manage is the placement, starting, and stopping of containers; the control plane is held by AWS.

- **Task definition**: The blueprint for a container. It specifies the image, CPU/memory, ports, environment variables, log configuration, and network mode. A single task definition can contain multiple containers (sidecars: log forwarding, proxies, etc.).
- **Two roles (a distinction often tested)**:
  - **Task execution role (execution role)**: Used by the ECS agent. Pulling images from ECR, writing to CloudWatch Logs, and retrieving from Secrets Manager / Parameter Store.
  - **Task role (task role)**: Used by the application inside the container. PutItem to DynamoDB, PutObject to S3, etc. This corresponds to Lambda's execution role.
  - They are easy to confuse, so remember: "infrastructure side = execution role, application side = task role."
- **Service**: The mechanism for keeping "N tasks running at all times." You specify the desired task count, and failed tasks are automatically replaced. Deployment methods are rolling (the default), blue/green (CodeDeploy integration), and external deployment. During a rolling deployment, `minimumHealthyPercent` (default 100%) and `maximumPercent` (default 200%) determine the minimum and maximum number of tasks running during deployment.
- **Network mode**: `awsvpc` is the current standard. Each task gets an ENI, and security groups can be attached per task. Use `ip` as the ALB target type. Remember `bridge` / `host` as the legacy methods for the EC2 launch type.
- **Scaling**: Service Auto Scaling increases or decreases the desired task count: target tracking (e.g., keeping ALB request count / CPU utilization at a target value), step scaling, and scheduled scaling. When combining with an ALB, set the health check grace period (healthCheckGracePeriod) so that tasks are not mistakenly judged unhealthy right after startup.

## 2. Launch Types: Fargate / Fargate Spot / EC2 (10 minutes)

Choosing where to run tasks. This is the crux of Day 2.

| Aspect | Fargate | Fargate Spot | EC2 launch type |
|---|---|---|---|
| Management | No server management (infrastructure is AWS's) | Same as left (same as Fargate) | EC2 instance management required (AMI, patching, Auto Scaling) |
| Billing | Pay-as-you-go based on vCPU and memory usage (only while the task is running) | Up to 70% cheaper than Fargate, but subject to interruption | Instance charges (always-on cost). Can be combined with Reserved / Spot |
| Good fit | The standard for always-on services and batches. When you want to reduce management | Batches and asynchronous processing that can tolerate interruption | When you need GPUs, special instance types, daemon placement, or fine-grained control |
| Limitations | Task size range: vCPU 0.25–16, memory 0.5–120 GB. Ephemeral storage is 20 GB by default, expandable up to 200 GB | Same as left. Can be interrupted during execution, so checkpoint / re-execution design is required | Constrained by instance free capacity and AZs. You manage capacity yourself |

- **Handling Fargate Spot interruptions**: Make processing idempotent and write intermediate state to S3 / DynamoDB or similar. Design so that if interrupted, the work goes back to a queue (SQS) and is re-executed. This is the same thinking as Day 1's "the same event arrives twice."
- **Capacity providers**: A mechanism for assigning "Fargate / Fargate Spot / EC2 Auto Scaling group" to a cluster and deciding the ratio each service uses. Example: Fargate for the baseline, Fargate Spot for the burst portion.
- **Service discovery**: With Cloud Map integration, tasks can be resolved by service name. Used for service-to-service communication without an ALB (internal API calls).

## 3. EKS: When to Use Kubernetes (10 minutes)

EKS is managed Kubernetes. The control plane (API server, etc.) is managed by AWS across multiple AZs, and you provide the workers yourself (managed node groups, self-managed nodes, or Fargate profiles).

- **Choosing between ECS and EKS**: If you want to keep it simple and AWS-native, use ECS. If you want to leverage existing Kubernetes knowledge, manifests, and tools (such as Helm), run the same operations across multiple clouds, or need complex orchestration, use EKS. On the exam, this appears in contexts like "a team with Kubernetes experience migrating" → EKS, and "want to keep everything within AWS" → ECS.
- **How to place nodes**: Managed node groups (shift EC2 management toward AWS), Fargate profiles (no node management; billed per Pod). Note that DaemonSets cannot be used with Fargate profiles.
- **Binding IAM**: Ways to pass AWS permissions to Pods are IRSA (IAM Roles for Service Accounts) and the newer EKS Pod Identity. Both are mechanisms that "bind an IAM role to a Pod = a Kubernetes ServiceAccount," without sharing the node's IAM role (least privilege). On the exam, the name and purpose of IRSA come up easily.
- **Combining with an ALB**: Install the AWS Load Balancer Controller and automatically create an ALB from an Ingress resource. As with an ECS service + ALB, the targets are Pod IPs. In EKS, CoreDNS handles name resolution within the cluster.
- **Scaling**: Pods scale with HPA (Horizontal Pod Autoscaler), and nodes scale with Cluster Autoscaler or Karpenter. Karpenter is a newer approach that quickly selects the optimal instance based on free capacity.

## 4. Mini Questions (15 minutes, answers below)

**Q1**: You want to run a batch that takes 30 minutes per item in a container every night. Which do you choose, Fargate or the EC2 launch type? Explain with reasons from the cost and management perspectives. Also mention points to note if using Fargate Spot.

**Q2**: An ECS task cannot write to DynamoDB. The task definition has both a task role and a task execution role attached. Where do you check? Explain based on the difference in roles between the two.

**Q3**: A team with Kubernetes experience wants to migrate to AWS while leveraging its existing manifests. Which do you recommend, ECS or EKS? Explain including how to expose it via an ALB and how to pass IAM permissions to Pods.

### Answers and Explanations

- **A1**: For a batch that runs only once a night, Fargate. With the EC2 launch type, you would have to keep instances running continuously or manage starting and stopping them. Fargate bills only for the task execution time and requires no server management. Fargate Spot is even cheaper, but it can be interrupted, so make the processing idempotent, write checkpoints to S3 / DynamoDB, and design it so work can be returned to SQS and re-executed. Even for processing over 30 minutes, Fargate has no 15-minute wall (contrast with Day 1's Lambda).
- **A2**: Writing to DynamoDB is an application permission = a task role issue. The task execution role is for image retrieval and log output; even if you attach DynamoDB permissions to it, the application cannot use them. Check whether the task role allows `dynamodb:PutItem` only on the target table, and whether that task role is specified in the task definition. On the network side, from a task inside a VPC to DynamoDB you need a gateway endpoint or a NAT (the same trap as Day 1 Q3).
- **A3**: Recommend EKS, because the existing manifests, Helm, and operational knowledge can be leveraged as-is. Exposing via an ALB uses the AWS Load Balancer Controller + Ingress, with Pod IPs as targets. IAM permissions are bound to the ServiceAccount with IRSA (or EKS Pod Identity), without sharing the node's role. With ECS, the manifests would have to be rebuilt, raising migration costs.

## 5. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (e.g., "ECS is task definitions + services / the execution role and task role are different things / long-running and always-on go to Fargate, and if you have K8s experience, EKS").
- Connection to the weekend hands-on: Leave one line in the hands-on design notes with the judgment "if processing exceeds 15 minutes on Lambda, split it with Step Functions or escape to ECS (Fargate)."
- Cleanup: Delete resources created in the hands-on when finished and confirm in Cost Explorer (see the budget alert sheet).

## Related

- Weekly plan: `week3-kickoff.md` (Tue 11/24 is ECS / EKS and Fargate, Wed 11/25 is Step Functions, EventBridge, and SQS / SNS)
- Day 1 sheet: `week3-day1-lambda-serverless.md` (Lambda's 15-minute limit, retries and idempotency for synchronous / asynchronous / stream invocation, the VPC-internal Lambda trap)
- Budget alerts: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiry date has not been reported. Domain-by-domain diagnostic test scores have also not been reported, so we are proceeding in the default order.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
