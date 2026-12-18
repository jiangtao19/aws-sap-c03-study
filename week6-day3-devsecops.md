<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第6週 Day 3（水 12/16）学習シート：DevSecOps — セキュリティを左へ寄せ、ゲートで証跡を残す

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野⑤（運用上の優秀性とオートメーション）タスク5.2後半。昨日（Day 2）は変更を**安全に届ける形**（段階的デプロイと自動ロールバック）を作った。今日はそのパイプラインに「**入れてよい変更か**」を判定するセキュリティゲートを足す回である。判断の芯は「セキュリティをパイプラインの最後の関門ではなく、各段階のゲートとして左へ寄せる（shift-left）。ただしゲートは止めるためだけでなく、証跡を残すためにある」。明日（木 12/17）は可観測性で、届けた変更をどう見続けるかに進む。

## 0. 復習：Day 2とのつなぎ（10分）

- Day 2の要点：「デプロイは露出の大きさと戻す速さの設計」。blue/green・canary・rollingで露出を刻み、アラーム連動で自動で戻す。ただしこれは「悪い変更が出た後の被害を小さくする」仕組みであり、「悪い変更をそもそも入れない」仕組みではない。今日のゲートはその前段を担う。
- Day 2で作った前提が今日も効く：アーティファクトは1回ビルドして同一ダイジェストを昇格させ、ECRタグ不変性で上書きを防ぐ。今日はここに「スキャン済みか」「署名済みか」「誰が承認したか」を重ねて、昇格の条件を「検証環境で動いた」から「検証環境で動き、かつセキュリティ判定を通った」に引き上げる。
- 今日の芯は「**ゲートは止めるためだけでなく、証跡を残すためにある**」。スキャン結果・署名・承認・例外の記録が残るから、監査（第4週）で「本番に入ったものが、どの判定を通ったか」を後から示せる。止めるだけのゲートは回避され、証跡だけのゲートは素通りする。両方が要る。

## 1. 中核の判断フレームワーク（25分）

### 1.1 shift-leftとゲートの配置：どこで何を止めるか

- shift-leftの意味は「本番直前の最終チェックで全部見つける」のではなく、「直すコストが一番安い場所で見つける」ことである。コードを書いた直後に見つかるシークレット混入は数分で直るが、本番デプロイ後に見つかればローテーションと影響調査が要る。ゲートはパイプラインの各段階に分散させる。
- 止める（ブロック）か警告に留めるかの判断軸は3つ：①重大度（悪用可能性と影響）、②誤検知率（誤検知が多いゲートを止める設定にすると、開発者が回避策を探し始める）、③直す速さ（その場で直せるものは止めてよい、外部依存で直せないものは期限付き例外と組み合わせる）。
- ゲートの代表的な配置は次の通り。段階が左（早い）ほど直すコストは安く、右（遅い）ほど本番に近い実物で判定できる。

| 段階 | ゲート | 見るもの | 止める／警告の目安 |
|---|---|---|---|
| コミット時 | シークレットスキャン | APIキー・パスワードの混入 | 検出したら止める（例外なし） |
| ビルド時 | SAST（静的解析） | コード内の脆弱なパターン | 重大なものは止める、軽微は警告 |
| ビルド時 | SCA（依存関係スキャン） | ライブラリの既知脆弱性 | Critical/Highで止める |
| ビルド時 | IaCスキャン（policy as code） | 公開S3・広すぎるIAM等の設定 | ポリシー違反は止める |
| イメージ登録時 | コンテナイメージスキャン | OS／パッケージの脆弱性 | Critical/Highで昇格を止める |
| デプロイ前 | 署名検証 | アーティファクトの出所と改ざん | 未署名・検証失敗は止める |
| 検証環境 | DAST（動的解析） | 動いているアプリへの攻撃耐性 | 重大なものは本番昇格を止める |

- IaCスキャンはDay 1のpolicy as codeの実践である。cfn-guardのようなポリシーチェックをパイプラインに入れ、「暗号化なしのS3バケット」「0.0.0.0/0へのSSH開放」といった設定をデプロイ前に止める。Day 1の「配る・縛る・見つける」で言えば、SCPが縛る（そもそも許可しない）のに対し、IaCスキャンは配る前に見つけて止める層である。
- SASTとDASTは代替関係にない。SASTはコードを見て早く・広く見つけるが誤検知も出る。DASTは動いているアプリを外から叩くので実態に近いが、検証環境が要り遅い。左にSAST、右にDASTを置くのが定石である。
- AWSのサービス名は正確に使う：静的解析やコードレビュー支援にはAmazon CodeGuru系のサービスがあるが、提供状況や名称は変わりうるため、試験対策としては「SAST／SCA／シークレットスキャン」という一般名で判断できるようにしておく。サービス名の暗記より「どの段階で何を見るか」が問われる。

### 1.2 脆弱性スキャン：InspectorとECR、重大度によるゲート設計

- Amazon Inspectorは、EC2インスタンス、Lambda関数、コンテナイメージ（ECR内）を継続的にスキャンして脆弱性を検出するサービスである。「継続的」が要点で、デプロイ後に新しく公表された脆弱性（CVE）も、再デプロイなしに検出対象になる。パイプラインのゲート（入れる前の判定）と、実行中の継続監視（入れた後の発見）の両方に使える。
- ECRのイメージスキャンには2つの形がある。**プッシュ時スキャン（基本スキャン）**はイメージをプッシュしたタイミングでスキャンする。**拡張スキャン**はInspectorと連携し、プッシュ時だけでなく継続的に再スキャンして、後から公表された脆弱性も拾う。「プッシュ時に1回見たから安全」ではなく、置いてあるイメージの判定は時間とともに古くなる、という読み方が重要である。
- ゲート設計は重大度で刻むのが定石である：Critical／Highは昇格を止める、Medium以下は警告＋チケット化して期限内に直す。全重大度で止めると、直せない脆弱性（修正版が未提供のベースイメージ等）でパイプライン全体が詰まり、やがてゲート自体が無効化される。
- 例外（抑制）には必ず「理由・承認者・期限」を付ける。修正版がない、到達可能性がない（そのコードパスが実行されない）といった理由で一時的に通す場合も、期限が来たら再判定する。期限なしの例外は、実質「永久に無視」と同じであり、監査でも説明がつかない。
- スキャン結果はSecurity Hubへ集約し、他の検出（GuardDuty、Config等）と並べて優先順位を付ける（1.4）。パイプラインの中で止める判定と、組織全体で見る一覧は、同じデータの2つの使い方である。

### 1.3 アーティファクト署名・サプライチェーン・シークレット管理

- AWS Signerは、Lambdaのコードやコンテナイメージに署名するためのサービスである。ビルド時に署名し、デプロイ前に署名を検証するゲートを置くことで、「パイプラインが作ったもの以外は本番に入らない」を仕組みにできる。署名は「誰が・どのビルドで作ったか」の出所証明であり、Day 2のダイジェスト固定（中身の同一性）と組み合わせて初めて「検証したものと同一で、かつ正規の経路で作られたもの」が保証される。
- サプライチェーンの読み方：攻撃対象は自社コードだけではない。依存ライブラリ、ベースイメージ、ビルド環境、デプロイ経路のどれが汚染されても本番に入る。SCA（依存関係の脆弱性）、イメージスキャン（ベースイメージ含む）、署名検証（出所）、ダイジェスト固定＋タグ不変性（すり替え防止）は、この連鎖の各リンクに対応する。
- SBOM（ソフトウェア部品表）は「このアーティファクトに何が入っているか」の一覧である。新しい脆弱性が公表されたとき、影響を受けるアーティファクトをSBOMで即座に特定できる。ゲートそのものではなく、インシデント時の影響範囲特定と監査説明のための証跡として位置づける。
- シークレット管理の原則：パイプライン定義やリポジトリに平文のシークレットを置かない。アプリ用のシークレットはSecrets Manager（ローテーション付き）やSSM Parameter Store（SecureString）に置き、実行時に取得する。Day 2の「環境差分は設定注入で吸収する」の、秘匿版である。
- CIの認証はOIDCによる短期クレデンシャルが定石である。外部CIからAWSへは、OIDCフェデレーションでIAMロールを引き受け、短命のトークンで認証する。長期アクセスキーをCI側に保存すると、漏れたときに無期限に使われ、ローテーションも忘れられる。「鍵を置かない」が最も強い対策であり、置く場合は短期・最小権限・自動ローテーションを揃える。

### 1.4 三層の整理：予防・検出・証跡と、Bedrock Evaluationsの位置づけ

- 第4週の検出・監査とつなげると、セキュリティは三層で読める。**予防（ゲート）**：今日の主題。入れる前に止める。**検出（実行時）**：GuardDuty（脅威検出）、Inspectorの継続スキャン、Config（設定の逸脱）など、入った後に見つける。**証跡（監査）**：CloudTrail（誰が何をしたか）、パイプラインの実行履歴、スキャン・署名・承認の記録。Security Hubは検出結果の集約先であり、三層の「見る場所」を一本化する。
- 役割分担を混同しない：GuardDutyはパイプラインのゲートにはならない（実行時の脅威を見る）。Configは設定が逸脱したことを見つけるが、デプロイ前に止めるのはIaCスキャンの仕事である。「どのサービスがどの層か」を言えることが試験の読み方になる。
- ゲートで止めた記録も証跡である。「Criticalが見つかって昇格が止まった」「例外を承認して期限付きで通した」という履歴が残るから、監査で説明でき、ゲートの有効性（何をどれだけ止めているか）も測れる。
- Bedrock Evaluationsは、生成AIアプリの品質・安全性を評価するための仕組みであり、今日の文脈では「**セキュリティゲートの生成AI版**」と位置づける。プロンプトやモデルを変更したときに、回答品質や安全性（有害な出力等）の評価をデプロイ前のゲートとして回し、基準を下回ったら昇格を止める、という考え方である。詳細仕様を断定せず、「モデル／プロンプトの変更も、コード変更と同じくゲートを通してから本番へ」という原則で押さえる。

### 1.5 通しシナリオ：Day 2のECSパイプラインにセキュリティゲートを足す

要件：Day 2の本番Webアプリ（ECS on Fargate＋ALB、Aurora、blue/green＋段階シフト）のパイプラインに、開発速度を殺さずにセキュリティゲートを足したい。

1. **左側のゲート（コミット／ビルド時）**：シークレットスキャンは検出で即停止（例外なし）。SASTとSCAはCritical／Highで止め、それ以下は警告＋チケット化。IaCスキャン（policy as code）で、暗号化なし・公開設定・広すぎるIAMを含む変更はデプロイ前に止める。
2. **イメージのゲート**：ECRへプッシュしたら拡張スキャン（Inspector連携）で判定し、Critical／Highがあれば検証環境への昇格を止める。修正版が未提供の場合は、理由・承認者・期限を付けた例外で通し、期限到来で再判定する。イメージはダイジェスト固定＋タグ不変性（Day 2）を維持する。
3. **署名と出所**：ビルド時にAWS Signerでイメージに署名し、本番昇格前に署名検証を必須ゲートにする。未署名・検証失敗は理由を問わず止める。SBOMをアーティファクトに添付し、脆弱性公表時の影響特定に使えるようにする。
4. **認証とシークレット**：CIからAWSへはOIDCでIAMロールを引き受ける短期クレデンシャルにし、長期アクセスキーを置かない。アプリのシークレットはSecrets Managerから実行時に取得し、パイプライン定義にもイメージにも焼き込まない。
5. **右側と証跡**：検証環境でDASTを回し、重大な指摘があれば本番昇格を止める。スキャン結果はSecurity Hubへ集約し、実行時はGuardDuty／Inspector継続スキャン／Configで検出し、CloudTrailとパイプライン履歴で「誰が・何を・どの判定で通したか」を追えるようにする。生成AI機能を含む変更では、Bedrock Evaluationsによる品質・安全性評価も昇格条件に加える。

| 判断 | 選んだもの | 理由（止める／警告・証跡） |
|---|---|---|
| シークレット混入 | 検出で即停止、例外なし | 直すコストが最小で、漏洩の影響が最大 |
| 脆弱性（SCA／イメージ） | Critical/Highで停止、以下は警告＋期限 | 全部止めると詰まり、ゲートが無効化される |
| 例外の扱い | 理由・承認者・期限付き抑制 | 期限なし例外は永久無視と同じ |
| 出所の証明 | Signer署名＋昇格前の検証必須 | ダイジェスト固定と合わせてすり替えを防ぐ |
| CI認証 | OIDC短期クレデンシャル | 長期キーを置かないことが最強の対策 |
| 検出と証跡 | Security Hub集約、GuardDuty/Config/CloudTrail | 予防・検出・証跡の三層を分担させる |


## 2. 試験の落とし穴（10分）

- 「最後にセキュリティチェックを1回入れればよい」→ 直すコストが最大の場所で見つけることになる。ゲートは各段階に分散させる（shift-left）。
- 「全重大度の脆弱性でパイプラインを止めれば安全」→ 直せない脆弱性で全体が詰まり、ゲートが無効化される。Critical/Highで止め、以下は警告＋期限が定石。
- 「プッシュ時スキャンで問題なかったイメージは安全なまま」→ 後から公表される脆弱性がある。拡張スキャン／Inspectorの継続スキャンで判定を更新し続ける。
- 「タグが同じだから中身も同じ」→ タグは上書きされうる。ダイジェスト固定とタグ不変性、さらに署名検証で出所まで担保する。
- 「例外を付けて通したから対応済み」→ 期限なしの例外は永久無視である。理由・承認者・期限を付け、期限で再判定する。
- 「CIに長期アクセスキーを置いて、権限を絞れば十分」→ 漏れたら無期限に使われる。OIDCの短期クレデンシャルで「鍵を置かない」形にする。
- 「GuardDutyがあるからパイプラインのゲートは不要」→ GuardDutyは実行時の検出であり、入れる前の予防とは層が違う。三層は代替ではなく分担である。
- 「シークレットは環境変数に平文で焼き込めばリポジトリに残らない」→ イメージやタスク定義に残り、取得できる範囲が広がる。Secrets Manager等から実行時に取得する。

## 3. ミニ問題（15分、答えは下）

1. コンテナイメージの脆弱性ゲートを設計する。開発速度を維持しながら、本番に重大な脆弱性を持ち込まないために最も適切なのはどれか。
   A. 重大度を問わず、脆弱性が1件でもあれば昇格を止める
   B. Critical/Highで昇格を止め、それ以下は警告とチケット化で期限内に直し、例外には理由・承認者・期限を付ける
   C. プッシュ時スキャンで問題がなければ、そのイメージは以後スキャンしない
   D. スキャンは本番デプロイ後に行い、見つかったらロールバックする
2. 外部CIサービスからAWSへデプロイする認証方式として最も適切なのはどれか。
   A. IAMユーザーの長期アクセスキーをCIのシークレットストアに保存し、年1回ローテーションする
   B. OIDCフェデレーションでIAMロールを引き受け、短期クレデンシャルで認証する
   C. ルートユーザーのアクセスキーを使い、MFAを有効化する
   D. アクセスキーをリポジトリの暗号化ファイルに置き、ビルド時に復号する
3. パイプラインのゲートと実行時検出の役割分担として最も適切なのはどれか。
   A. GuardDutyを有効化すれば、イメージスキャンのゲートは不要になる
   B. IaCスキャンでデプロイ前に止め、ConfigとGuardDutyで実行時の逸脱と脅威を検出し、結果をSecurity Hubへ集約してCloudTrail等で証跡を残す
   C. Configが設定の逸脱を検出するので、IaCスキャンは二重チェックで無駄である
   D. Security Hubが検出を集約するので、パイプライン側に記録を残す必要はない

### 答え・解説

1. **B**。重大度で刻むことで、重大なものは確実に止め、直せない軽微な脆弱性でパイプライン全体が詰まる事態を避ける。例外の期限管理が「通しっぱなし」を防ぐ。Aは詰まりを招き、やがてゲート無効化につながる。Cは後から公表される脆弱性を拾えない（継続スキャンが必要）。Dは予防ではなく事後対応で、本番に露出してから気づく形になる。
2. **B**。OIDCによる短期クレデンシャルは「長期の鍵を置かない」形であり、漏洩時の有効期間も短い。Aは権限を絞っても長期キーが残り、ローテーション漏れのリスクがある。Cはルートユーザーの日常利用自体が原則違反。Dは鍵の置き場所を変えただけで、復号できれば使える長期キーが残る。
3. **B**。予防（ゲート）・検出（実行時）・証跡（監査）の三層分担であり、Security Hubは集約先である。Aは層の混同で、GuardDutyは入れる前の判定をしない。Cは「配る前に止める」と「入った後に見つける」を同一視している。Dは集約と証跡を混同しており、誰がどの判定で通したかの記録はパイプライン側に残す必要がある。

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①shift-leftとゲート配置（どこで何を止めるか）を1行。②重大度によるゲート設計と例外の扱いを1行。③予防・検出・証跡の三層と担当サービスを1行。
- 弱点メモ：Inspector／ECRスキャンの形、Signerとダイジェスト固定の違い、OIDC短期クレデンシャル、SBOMの位置づけのうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は「入れてよい変更か」を判定する形を作った。明日は届けた変更をどう見続けるか（可観測性：メトリクス・ログ・トレースとSLO）に進む。

## 関連

- `week6-kickoff.md` — 第6週キックオフ（Day 3の指定）
- `week6-day2-cicd-safe-deployment.md` — 昨日：CI/CDと安全なデプロイ（今日のゲートを足す土台）
- `week6-day1-iac-decisions.md` — Day 1：IaCの意思決定（policy as code、配る・縛る・見つける）
- `week4-day4-detection-audit.md` — 第4週：検出と監査（GuardDuty、Config、Security Hub、CloudTrail）
- `week4-day1-iam-deep-dive.md` — 第4週：IAMの深掘り（フェデレーションと短期クレデンシャル）

</div>


<div class="lang-en" markdown="1">

# SAP-C03 Week 6 Day 3 (Wed 12/16) Study Sheet: DevSecOps — Shift Security Left, and Let Gates Leave an Audit Trail

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 5 (Operational Excellence and Automation), second half of Task 5.2. Yesterday (Day 2) built the shape for **delivering changes safely** (progressive deployment and automatic rollback). Today adds security gates to that pipeline to judge "**is this change allowed in?**" The core judgment: "security is not the final checkpoint of the pipeline; shift it left as a gate at each stage. And a gate exists not only to stop things, but also to leave an audit trail." Tomorrow (Thu 12/17) is observability: how to keep watching the changes you delivered.

## 0. Review: connecting to Day 2 (10 min)

- Day 2 in one line: "deployment is the design of exposure size and rollback speed." Blue/green, canary, and rolling step the exposure; alarm-linked rollback undoes bad changes automatically. But that mechanism "shrinks the damage after a bad change ships" — it does not "keep bad changes out in the first place." Today's gates cover that earlier stage.
- Day 2's premises still apply today: build the artifact once, promote the identical digest, and prevent overwrites with ECR tag immutability. Today layers "was it scanned," "was it signed," and "who approved it" on top, raising the promotion condition from "it ran in staging" to "it ran in staging and passed the security judgment."
- Today's core: "**a gate exists not only to stop things, but also to leave an audit trail**." Because scan results, signatures, approvals, and exceptions are recorded, you can later show in an audit (Week 4) which judgments the thing in production passed. A gate that only stops gets circumvented; a gate that only records gets walked through. You need both.

## 1. Core decision framework (25 min)

### 1.1 Shift-left and gate placement: what to stop, where

- Shift-left does not mean "find everything in one final check just before production." It means "find it where fixing it is cheapest." A secret committed to the repo, caught right after it is written, takes minutes to fix; found after production deployment, it requires rotation and impact investigation. Distribute gates across the stages of the pipeline.
- Three axes decide whether to block or merely warn: (1) severity (exploitability and impact), (2) false-positive rate (make a noisy gate blocking and developers start looking for workarounds), and (3) fixability (things fixable on the spot can block; things blocked on external dependencies need time-boxed exceptions).
- Typical gate placement is as follows. The further left (earlier) a stage is, the cheaper the fix; the further right (later), the closer to production the thing being judged is.

| Stage | Gate | What it examines | Block vs. warn guideline |
|---|---|---|---|
| At commit | Secret scanning | Committed API keys and passwords | Block on detection (no exceptions) |
| At build | SAST (static analysis) | Vulnerable patterns in code | Block on serious findings, warn on minor ones |
| At build | SCA (dependency scanning) | Known vulnerabilities in libraries | Block on Critical/High |
| At build | IaC scanning (policy as code) | Public S3, overly broad IAM, etc. | Block on policy violations |
| At image registration | Container image scanning | OS / package vulnerabilities | Block promotion on Critical/High |
| Before deployment | Signature verification | Artifact provenance and tampering | Block if unsigned or verification fails |
| In staging | DAST (dynamic analysis) | Resistance of the running app to attack | Block production promotion on serious findings |

- IaC scanning is Day 1's policy as code in practice. Put a policy check such as cfn-guard in the pipeline and stop configurations like "an S3 bucket without encryption" or "SSH open to 0.0.0.0/0" before deployment. In Day 1's terms of "distribute, constrain, detect": an SCP constrains (never permits it in the first place), while IaC scanning detects and stops before distributing.
- SAST and DAST are not substitutes. SAST reads code and finds issues early and broadly, but produces false positives. DAST attacks the running app from outside, so it is closer to reality, but it needs a staging environment and is slow. The standard is SAST on the left, DAST on the right.
- Use AWS service names precisely: there are Amazon CodeGuru-family services for static analysis and code review assistance, but availability and names can change, so for exam purposes be able to judge by the generic names — SAST, SCA, secret scanning. What is tested is "what is examined at which stage," not memorized service names.

### 1.2 Vulnerability scanning: Inspector and ECR, severity-based gate design

- Amazon Inspector continuously scans EC2 instances, Lambda functions, and container images (in ECR) to detect vulnerabilities. "Continuously" is the key word: a vulnerability (CVE) published after deployment becomes a detection target without redeployment. It serves both as a pipeline gate (judgment before letting something in) and as ongoing monitoring of what is running (discovery after it is in).
- ECR image scanning comes in two forms. **Scan on push (basic scanning)** scans when the image is pushed. **Enhanced scanning** integrates with Inspector and rescans continuously, not only at push time, catching vulnerabilities published later. The important reading is not "it was checked once at push, so it is safe," but "the judgment on a stored image goes stale over time."
- The standard gate design steps by severity: Critical/High block promotion; Medium and below warn and become tickets to fix within a deadline. Block on every severity and an unfixable vulnerability (for example, a base image with no patched version yet) clogs the whole pipeline, until eventually the gate itself gets disabled.
- Every exception (suppression) carries a reason, an approver, and an expiry. Even when you let something through temporarily — no fix available, or the vulnerable code path is unreachable — re-judge it when the expiry arrives. An exception without expiry is effectively "ignore forever," and it cannot be explained in an audit.
- Scan results aggregate into Security Hub, where they are prioritized alongside other findings (GuardDuty, Config, etc.; see 1.4). The blocking judgment inside the pipeline and the organization-wide list are two uses of the same data.

### 1.3 Artifact signing, supply chain, and secret management

- AWS Signer signs Lambda code and container images. Sign at build time and place a signature-verification gate before deployment, and "nothing enters production except what the pipeline built" becomes a mechanism rather than a hope. A signature proves provenance — who built it, in which build — and combined with Day 2's digest pinning (identity of contents), it guarantees "identical to what was tested, and built through the legitimate path."
- How to read the supply chain: your own code is not the only attack surface. A compromised dependency library, base image, build environment, or deployment path all end up in production. SCA (dependency vulnerabilities), image scanning (including the base image), signature verification (provenance), and digest pinning plus tag immutability (swap prevention) each correspond to one link in that chain.
- An SBOM (software bill of materials) is the inventory of "what is inside this artifact." When a new vulnerability is published, the SBOM lets you immediately identify affected artifacts. Position it not as a gate itself, but as evidence for scoping impact during incidents and for audit explanations.
- The principle of secret management: do not put plaintext secrets in pipeline definitions or repositories. Application secrets belong in Secrets Manager (with rotation) or SSM Parameter Store (SecureString), fetched at runtime. This is the confidential version of Day 2's "absorb environment differences through configuration injection."
- For CI authentication, short-lived credentials via OIDC are the standard. From an external CI system, assume an IAM role through OIDC federation and authenticate with short-lived tokens. Store a long-term access key on the CI side and, if it leaks, it can be used indefinitely — and its rotation gets forgotten. "Do not store a key at all" is the strongest measure; where a key is unavoidable, combine short lifetime, least privilege, and automatic rotation.

### 1.4 The three layers: prevention, detection, audit trail — and where Bedrock Evaluations fits

- Connected to Week 4's detection and audit, security reads in three layers. **Prevention (gates)**: today's topic; stop it before it gets in. **Detection (runtime)**: GuardDuty (threat detection), Inspector's continuous scanning, Config (configuration drift) — find it after it is in. **Audit trail**: CloudTrail (who did what), pipeline execution history, and records of scans, signatures, and approvals. Security Hub is where findings aggregate, unifying the "place you look" across the three layers.
- Do not confuse the roles: GuardDuty cannot serve as a pipeline gate (it watches runtime threats). Config detects that a configuration has drifted, but stopping it before deployment is IaC scanning's job. Being able to say "which service belongs to which layer" is how the exam is read.
- Records of what a gate stopped are also audit trail. Because history remains — "a Critical finding blocked promotion," "an exception was approved and let through with an expiry" — you can explain it in an audit and measure the gate's effectiveness (what it stops, and how much).
- Bedrock Evaluations evaluates the quality and safety of generative AI applications, and in today's context it is positioned as "**the generative AI version of a security gate**." When a prompt or model changes, run quality and safety evaluation (for example, harmful outputs) as a pre-deployment gate, and block promotion if it falls below the bar. Do not over-assert detailed specifications; hold the principle: "model and prompt changes, like code changes, pass a gate before production."

### 1.5 Worked scenario: adding security gates to Day 2's ECS pipeline

Requirement: add security gates to Day 2's production web app pipeline (ECS on Fargate + ALB, Aurora, blue/green with staged shifting) without killing development speed.

1. **Left-side gates (commit / build time)**: secret scanning stops immediately on detection, no exceptions. SAST and SCA block on Critical/High; below that, warn and ticket. IaC scanning (policy as code) stops changes containing unencrypted or public configurations or overly broad IAM before deployment.
2. **Image gate**: on push to ECR, judge with enhanced scanning (Inspector integration) and block promotion to staging if Critical/High findings exist. If no patched version is available yet, let it through with an exception carrying a reason, approver, and expiry, and re-judge at expiry. Keep digest pinning and tag immutability (Day 2).
3. **Signature and provenance**: sign the image with AWS Signer at build time, and make signature verification a mandatory gate before production promotion. Unsigned or failed verification blocks unconditionally. Attach an SBOM to the artifact so impact can be scoped when a vulnerability is published.
4. **Authentication and secrets**: from CI to AWS, use short-lived credentials by assuming an IAM role via OIDC; store no long-term access keys. Fetch application secrets from Secrets Manager at runtime; bake them into neither the pipeline definition nor the image.
5. **Right side and audit trail**: run DAST in staging and block production promotion on serious findings. Aggregate scan results into Security Hub; detect at runtime with GuardDuty, Inspector continuous scanning, and Config; and keep "who passed what, under which judgment" traceable through CloudTrail and pipeline history. For changes involving generative AI features, add Bedrock Evaluations quality and safety evaluation to the promotion conditions.

| Decision | Chosen | Reason (block / warn, audit trail) |
|---|---|---|
| Secret committed | Stop immediately on detection, no exceptions | Cheapest to fix, most damaging if leaked |
| Vulnerabilities (SCA / image) | Block on Critical/High, warn + deadline below | Blocking everything clogs the pipeline and the gate gets disabled |
| Exception handling | Suppression with reason, approver, expiry | An exception without expiry is ignoring forever |
| Provenance | Signer signature + mandatory verification before promotion | With digest pinning, prevents artifact swapping |
| CI authentication | OIDC short-lived credentials | Not storing a long-term key is the strongest measure |
| Detection and audit trail | Security Hub aggregation; GuardDuty/Config/CloudTrail | Divide prevention, detection, and audit trail across the three layers |


## 2. Exam traps (10 min)

- "One security check at the end is enough" → You find problems where fixing them costs the most. Distribute gates across stages (shift-left).
- "Block the pipeline on vulnerabilities of every severity and you are safe" → Unfixable vulnerabilities clog everything and the gate gets disabled. Block on Critical/High; warn with a deadline below that.
- "An image that passed scan-on-push stays safe" → Vulnerabilities get published later. Keep the judgment current with enhanced scanning / Inspector continuous scanning.
- "Same tag means same contents" → Tags can be overwritten. Pin by digest, enable tag immutability, and verify signatures for provenance.
- "We added an exception, so it is handled" → An exception without expiry is ignoring forever. Attach a reason, approver, and expiry, and re-judge at expiry.
- "Store a long-term access key in CI and just scope its permissions" → If it leaks, it works indefinitely. Use OIDC short-lived credentials so no key is stored.
- "We have GuardDuty, so pipeline gates are unnecessary" → GuardDuty is runtime detection, a different layer from pre-deployment prevention. The three layers divide labor; they do not substitute for each other.
- "Bake secrets into environment variables in plaintext and they stay out of the repo" → They remain in the image and task definition, widening who can obtain them. Fetch from Secrets Manager or similar at runtime.

## 3. Mini-questions (15 min, answers below)

1. You design a vulnerability gate for container images. To keep development speed while keeping serious vulnerabilities out of production, which is most appropriate?
   A. Block promotion if even one vulnerability exists, regardless of severity
   B. Block promotion on Critical/High; warn and ticket lower severities to fix within a deadline; attach a reason, approver, and expiry to exceptions
   C. If scan-on-push shows no problems, never scan that image again
   D. Scan after production deployment and roll back if something is found
2. Which authentication method is most appropriate for deploying to AWS from an external CI service?
   A. Store an IAM user's long-term access key in the CI secret store and rotate it once a year
   B. Assume an IAM role through OIDC federation and authenticate with short-lived credentials
   C. Use the root user's access key with MFA enabled
   D. Store the access key in an encrypted file in the repository and decrypt it at build time
3. Which division of roles between pipeline gates and runtime detection is most appropriate?
   A. Enabling GuardDuty makes the image-scanning gate unnecessary
   B. Stop issues before deployment with IaC scanning, detect runtime drift and threats with Config and GuardDuty, aggregate results into Security Hub, and leave an audit trail with CloudTrail and similar records
   C. Config detects configuration drift, so IaC scanning is redundant double-checking
   D. Security Hub aggregates findings, so the pipeline side need not keep records

### Answers and explanations

1. **B**. Stepping by severity reliably stops the serious findings while avoiding a clogged pipeline from unfixable minor vulnerabilities, and expiry-managed exceptions prevent "let through forever." A invites clogging and eventual gate disablement. C misses vulnerabilities published later (continuous scanning is needed). D is after-the-fact response, not prevention; you notice only after production exposure.
2. **B**. OIDC short-lived credentials mean no long-term key is stored, and even if leaked, the usable window is short. A leaves a long-term key in place despite scoping, with rotation-forgetting risk. C violates the principle against everyday root user use in the first place. D merely moves where the key sits; a usable long-term key remains once decrypted.
3. **B**. This is the three-layer division — prevention (gates), detection (runtime), audit trail — with Security Hub as the aggregation point. A confuses layers; GuardDuty does not judge before deployment. C equates "stop before distributing" with "find after it is in." D confuses aggregation with audit trail; who passed what under which judgment must be recorded on the pipeline side.

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) shift-left and gate placement (what to stop, where), one line. (2) Severity-based gate design and exception handling, one line. (3) The three layers — prevention, detection, audit trail — and which services own them, one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — the forms of Inspector/ECR scanning, the difference between Signer and digest pinning, OIDC short-lived credentials, and where SBOM fits.
- Connection to tomorrow: today you built the shape for judging "is this change allowed in?" Tomorrow moves to how to keep watching delivered changes (observability: metrics, logs, traces, and SLOs).

## Related

- `week6-kickoff.md` — Week 6 kickoff (the Day 3 specification)
- `week6-day2-cicd-safe-deployment.md` — Yesterday: CI/CD and safe deployment (the foundation today's gates attach to)
- `week6-day1-iac-decisions.md` — Day 1: IaC decisions (policy as code; distribute, constrain, detect)
- `week4-day4-detection-audit.md` — Week 4: detection and audit (GuardDuty, Config, Security Hub, CloudTrail)
- `week4-day1-iam-deep-dive.md` — Week 4: IAM deep dive (federation and short-lived credentials)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
