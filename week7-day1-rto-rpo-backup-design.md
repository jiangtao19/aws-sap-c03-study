<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 Day 1（月 12/21）学習シート：RTO/RPOとバックアップ設計 — 「バックアップがある」と「戻せる」は違う

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野④（回復力・移行・事業継続性）で、障害範囲はAZ障害からリージョン障害、アカウント侵害まで広がる。今日は第7週の入口として、RTO（復旧までの時間）とRPO（失ってよいデータ量）から、バックアップ頻度・保持期間・コピー先・不変性・復元テストを逆算する。判断の芯は「バックアップがあることは出発点にすぎない。必要な時点のデータが、攻撃者や誤操作の届かない場所に、復号に必要な鍵と一緒に残っていて、実際に戻して業務が再開できることを測って初めて、RTO/RPOを満たしたと言える」。明日Day 2のDR4方式（backup & restore、pilot light、warm standby、multi-site active/active）は、今日決める数字の上に載る。

## 0. 復習：第6週「検出→自動修復→証跡」とのつなぎ（10分）

- 第6週の検出→自動修復は、「あるべき姿からの逸脱」やユーザー影響を検知して、制御付きで直す仕組みだった。今日のバックアップ／復元は、その修復では直らない事態への備えである。設定の逸脱はConfigとrunbookで閉じられるが、データの削除・破損・暗号化（ランサムウェア）は、設定を戻してもデータは戻らない。自動修復の範囲と、復元が必要な範囲を分けて考える。
- 第6週の証跡は、今日の「復元テストの記録」と「バックアップ監査」に直結する。誰がいつバックアップを取り、どの復旧ポイントがどこにあり、最後に復元テストが成功したのはいつで、実測の復旧時間はどれだけか。これを後から言えないバックアップは、障害の日に初めて成否が分かる賭けである。検出→自動修復→証跡の1本は、今日「取得→コピー→復元テスト→証跡」として形を変えて続く。
- Day 5のblast radius（影響範囲）の考え方は、バックアップの置き場所を決める。バックアップが本番と同じアカウント・同じ管理者権限の届く範囲にあると、本番を壊せる主体（誤操作した運用者、侵害された管理者クレデンシャル、ランサムウェア）はバックアップも壊せる。だから「どこに置くか（別リージョン／別アカウント）」と「誰が消せるか（不変性）」が、頻度と同じくらい設計の中心になる。

## 1. 中核の判断フレームワーク（25分）

### 1.1 RTO/RPOの定義と、頻度・保持期間への逆算

- **RPO（Recovery Point Objective）**は、障害時に失ってよいデータ量を時間で表したものである。「RPO 1時間」は、障害の直前1時間分までのデータ損失を許容するという意味であり、言い換えれば、障害時点から1時間以内に遡れる復旧ポイントが常に存在しなければならない。**RTO（Recovery Time Objective）**は、障害発生（または復旧開始）から業務が再開できるまでの許容時間である。「RTO 4時間」は、4時間以内にアプリが使える状態に戻す約束であり、データの復元だけでなく、インフラ再構築、設定・シークレットの復旧、接続先の切り替え、動作確認までを含む。
- RPOから**バックアップ頻度**を逆算する。離散的なスナップショットだけなら、取得間隔がそのまま最大データ損失になる。日次バックアップのRPOは最大で約24時間分であり、「RPO 1時間」の要件には、少なくとも1時間間隔の復旧ポイントか、継続的バックアップによるポイントインタイムリカバリ（PITR）が要る。さらに、コピーの遅延（クロスリージョン／クロスアカウントコピーが完了するまでの時間）と、直近の復旧ポイントが破損していた場合に1つ前へ遡る余裕を見込む。頻度は要件ちょうどではなく、要件より細かく取るのが原則である。
- 保持期間はRPOとは別の軸で決める。保持期間が守るのは「障害に気づくまでの遅れ」である。誤削除やデータ破損、ランサムウェアの侵入は、発生直後に気づくとは限らない。数日〜数週間後に気づいたとき、破損前の復旧ポイントが保持期間切れで消えていれば戻れない。だから保持期間は「検知までの遅れ＋調査・判断の時間」より長く取る。頻度（RPO）と保持期間（気づくまでの遅れ）は、混同しやすいが別の数字である。
- RTOは「スナップショットがあるか」では決まらない。データ量と復元のスループット、復元先の構築、依存サービス（ネットワーク、認証、シークレット、DNS）の復旧、アプリの起動と検証の時間が積み上がる。大きなDBをコールドストレージから戻す設計は、保管コストは安くてもRTOを満たせないことがある。RTOを満たすかどうかは、設計図ではなく**復元テストの実測**でしか言えない。これが今日の主題「バックアップがある」と「戻せる」の違いである。

| 決める数字 | 意味 | 設計への逆算 |
|---|---|---|
| RPO | 失ってよいデータ量（時間） | 取得間隔・継続的バックアップ・コピー遅延の合計がRPO以内に収まること |
| RTO | 業務再開までの許容時間 | 復元速度・再構築・切り替え・検証の合計を実測し、余裕を持って収まること |
| 保持期間 | 復旧ポイントを残す期間 | 検知までの遅れ＋調査時間より長く。頻度とは別軸 |
| コピー先と不変性 | 誰の手が届かないか | リージョン障害なら別リージョン、アカウント侵害なら別アカウント＋不変性 |

### 1.2 AWS Backup：プラン、ボールト、クロスリージョン／クロスアカウントコピー、Vault Lock

- **AWS Backup**は、複数サービスのバックアップを一元的に定義・実行・監査する仕組みである。中心は**バックアッププラン**であり、スケジュール（いつ取るか）、保持期間、ライフサイクル（コールドストレージへの移行）、コピー先をルールとして定義し、対象リソースをタグやリソースタイプで割り当てる。サービスごとに手作業でスナップショット設定を散らすのではなく、「このタグの付いた本番データは、毎時取得し、別アカウントへコピーし、定めた期間保持する」というポリシーを1か所で統制できることが価値である。マルチアカウントでは、組織レベルでバックアップポリシーを配る形も取れる。
- 復旧ポイントの保管先が**バックアップボールト（vault）**である。ボールトには暗号化に使うKMSキーと、アクセスポリシーが付く。ボールトポリシーで「このボールトの復旧ポイントは削除できない」といった制限を掛けられるため、ボールトは単なる置き場所ではなく、**権限の境界**として設計する。本番アカウント内のボールトと、バックアップ専用アカウントのボールトでは、守れる相手が違う。
- **クロスリージョンコピー**はリージョン障害に、**クロスアカウントコピー**はアカウント侵害・誤削除に備えるコピーである。どちらもバックアッププランのコピーアクションとして定義し、取得のたびに自動でコピーさせる。アカウント侵害まで想定するなら、コピー先は本番の管理者権限が届かない**バックアップ専用アカウント**に置き、コピー先ボールトのポリシーで削除を拒否する。論理的に隔離されたボールト（logically air-gapped vault）のように、本番アカウントから直接触れない保管形態も選択肢になる。判断軸は第6週と同じblast radiusであり、「本番を壊せる権限で、バックアップも壊せるか」を問う。
- **Backup Vault Lock**は、ボールト内の復旧ポイントを保持期間中削除・変更できないようにする不変性（WORM）の仕組みである。2つのモードの区別が試験の要点になる。**ガバナンスモード（governance mode）**は、十分な権限を持つユーザーはロックを変更・解除できるため、誤操作の防止には効くが、侵害された管理者には効かない。**コンプライアンスモード（compliance mode）**は、猶予期間を過ぎると、ルートユーザーを含め誰も保持期間満了前に復旧ポイントを削除できず、ロック自体も変更できない。ランサムウェアや内部不正への備え、規制対応で「誰にも消せないこと」が要件ならコンプライアンスモードであり、その代わり、保持期間の設定ミスも取り消せないため、期間と対象の事前確認が要る。
- 不変性は暗号化ともレプリケーションとも別物である。暗号化は「読めないようにする」仕組みで、削除は防げない。レプリケーションは「複製を早く作る」仕組みで、削除や破損も早く複製してしまう。不変性は「消せない・書き換えられない」仕組みであり、ランサムウェア対策の中心はここにある。3つを混同した選択肢は、試験の典型的な誤答である。

### 1.3 復元テストと監査、PITRとスナップショット、サービス固有の仕組み

- **復元テスト**は、復旧ポイントから実際に復元し、アプリが使えることを確認して、実測RTOを記録する営みである。AWS Backupの**復元テストプラン（restore testing plan）**は、対象の復旧ポイントを定期的に自動で復元し、検証結果をレポートする仕組みであり、「テストを定期実行する」ことを人の記憶に頼らない形にできる。テストでは、データが戻ることだけでなく、復号に必要なKMSキーの権限、ネットワークや認証などの依存関係、復元先の容量・クォータ、アプリの起動と業務確認までを通す。復元は本番を上書きせず、隔離された環境（別アカウントや検証用VPC）へ戻すのが原則である。
- **Backup Audit Manager**は、バックアップの統制が守られているかを監査する側の仕組みである。「対象リソースがバックアッププランに割り当てられているか」「保持期間やコピー先がポリシー通りか」「復元テストが実施されているか」といったフレームワークで評価し、レポートを出す。第6週の証跡の考え方で言えば、取得の記録（何を取ったか）と監査の記録（ポリシー通りか）と復元テストの記録（戻せるか）の3層が揃って、事業継続の説明ができる。
- **PITR（ポイントインタイムリカバリ）**と**スナップショット**の違いは、戻れる時点の粒度である。スナップショットは取得時点の離散的な復旧ポイントであり、戻れるのは取得した時刻だけである。PITRは継続的バックアップ（トランザクションログ等）により、保持期間内の任意の時点（秒〜分単位）へ戻れる仕組みであり、「誤操作の直前」へ戻すような復旧に向く。RPOが分単位で厳しい、または「直前へ戻したい」要件ではPITRが効き、長期保持や別アカウントへの不変コピーではスナップショット型の復旧ポイントが効く。両者は競合ではなく、役割分担である。
- サービス固有の仕組みは、AWS Backupの統制の下に置くか、固有機能として使うかを判断する。代表例を押さえる。

| サービス | 固有の仕組み | 設計上の注意 |
|---|---|---|
| RDS / Aurora | 自動バックアップによるPITR、手動スナップショット、Auroraの継続的バックアップ | 自動バックアップの保持期間内でのみPITR可能。同じアカウント内の復旧ポイントはアカウント侵害に弱いため、クロスアカウントコピーで補う |
| DynamoDB | PITR（継続的バックアップ）、オンデマンドバックアップ、AWS Backup連携 | 復元は新しいテーブルとして作成される。戻し先の設計（切り替え手順）まで含めてRTOを測る |
| S3 | バージョニング、レプリケーション（CRR/SRR）、Object Lock（ガバナンス／コンプライアンス）、MFA Delete | バージョニングは上書き・削除マーカーからの復旧を可能にするが、不変性はObject Lockの仕事。レプリケーションは削除・破損も伝播しうる |
| EBS | スナップショット（増分）、クロスリージョン／クロスアカウントコピー、スナップショットアーカイブ | アーカイブは保管が安い代わりに復元に時間が掛かる。RTOの厳しいデータには置かない |

- S3の3点セットは混同しやすい。**バージョニング**は「旧バージョンが残る」仕組みで、誤上書き・誤削除から戻れる。**レプリケーション**は「別バケット／別リージョンへ複製する」仕組みで、リージョン障害や別アカウント保管に効くが、削除や破損の伝播は設定と不変性で止める必要がある。**Object Lock**は「保持期間中はバージョンを削除・上書きできない」不変性の仕組みで、ガバナンスモードとコンプライアンスモードの区別はVault Lockと同じである。ランサムウェア対策では、バージョニング＋Object Lock（コンプライアンス）＋別アカウントへの複製、という重ね方が定石になる。

### 1.4 暗号化とKMSの注意、コストの階層

- 暗号化されたバックアップは、**鍵がなければただの読めないデータ**である。クロスリージョンコピーでは、コピー先リージョンのKMSキーで再暗号化する設計が要り、クロスアカウントで暗号化スナップショットを共有・コピーする場合は、鍵の共有やコピー先の鍵での再暗号化が必要になる。鍵を削除・無効化したり、鍵ポリシーが復元先アカウントを許可していなかったりすれば、復旧ポイントが残っていても復元できない。だから鍵はバックアップの一部として管理し、復元テストで「鍵の権限込みで戻ること」を確認する。ボールトの暗号化キーも同じ位置づけである。
- コストは「頻度×保持期間×コピー先の数×ストレージ階層」で積み上がる。取得頻度を上げ、保持期間を長くし、別リージョンと別アカウントの両方へコピーすれば、守りは厚くなるが保管コストも増える。長期保持分はコールドストレージ（S3のGlacier系階層、EBSスナップショットアーカイブ、AWS Backupのライフサイクルによるコールド移行）へ落とすと保管は安くなるが、取り出しに時間が掛かりRTOを圧迫する。設計の型は、直近の復旧ポイントは速く戻せる階層に、古い復旧ポイントは安い階層に、という**時間による階層化**であり、どの時点までをRTO内復旧の対象にするかを先に決める。
- 復元テストにもコストが掛かる。復元先リソースを一時的に起動し、検証後に削除する運用であり、テスト頻度と対象範囲は「変更のたびに全部」ではなく、重要データと代表的な復旧経路に絞る。ただし、テストを削って保管だけ厚くするのは本末転倒であり、「戻せることの確認」は事業継続コストの本体である。コスト最適化（分野③）への橋渡しはDay 5で扱う。

### 1.5 通しシナリオ：注文アプリ（ECS＋Aurora＋S3）のランサムウェア／誤削除対策

要件：第6週の注文アプリ（ECS on Fargate＋ALB、Aurora、注文データと添付ファイルを置くS3）を対象に、RPO 1時間、RTO 4時間とする。想定する事態は2つ。①運用者の誤操作でAuroraのテーブルとS3オブジェクトが削除され、気づいたのは数時間後だった。②管理者クレデンシャルが侵害され、ランサムウェア的にデータが暗号化・削除され、バックアップの削除も試みられた。

1. **RPO 1時間の設計（頻度）**：Auroraの自動バックアップによるPITRで、保持期間内なら分単位の時点へ戻れるため、誤削除の直前への復旧はPITRが担う。ただしPITRの復旧ポイントは同じアカウント内にあるため、②のアカウント侵害では消されうる。そこでAWS Backupのプランで少なくとも1時間間隔の復旧ポイントを取り、バックアップ専用アカウントへクロスアカウントコピーを自動実行する。コピー完了までの遅延を見込み、取得間隔は要件より細かく取る。S3はバージョニングを有効化し、別アカウントのバケットへレプリケーションする。
2. **不変性の設計（誰にも消せない）**：コピー先アカウントのボールトにVault Lockのコンプライアンスモードを掛け、保持期間中はルートユーザー含め削除できないようにする。S3の複製先バケットにはObject Lockのコンプライアンスモードを設定する。侵害された本番管理者の権限では、コピー先アカウントにも不変の復旧ポイントにも手が届かない。ガバナンスモードでは権限者による解除が可能であり、②の想定には不足する。
3. **保持期間の設計（気づくまでの遅れ）**：侵入や破損に気づくまで数日〜数週間かかりうる前提で、保持期間は検知遅れ＋調査時間を上回る長さに取る。直近分は速く戻せる階層に置き、古い分はライフサイクルでコールド階層へ落としてコストを抑える。ただしコンプライアンスモードの保持期間は後から短縮できないため、期間はコスト試算とセットで決める。
4. **RTO 4時間の設計（戻し方と実測）**：ECSのアプリ層はステートレスであり、IaCから再構築し、コンテナイメージを再デプロイする。データ層は、誤削除ならPITRで直前へ、侵害ならコピー先アカウントの不変復旧ポイントから、隔離環境へ復元して検証してから切り替える。S3は旧バージョンの復旧、または複製先バケットへの切り替えで戻す。復元に必要なKMSキーの権限、シークレット、接続設定まで含めた手順をrunbook化し、復元テストプランで定期的に実測する。実測が4時間に収まらなければ、階層（コールドに落としすぎ）か手順（手作業が多い）を見直す。
5. **証跡と監査**：Backup Audit Managerで「対象がプランに割り当てられているか、コピーと保持がポリシー通りか」を継続評価し、復元テストの結果と実測RTOを記録に残す。第6週の証跡3層が、ここでは取得・監査・復元テストの3層になる。

| 判断 | 選んだもの | 理由 |
|---|---|---|
| 誤削除の直前へ戻す | Aurora自動バックアップのPITR、S3バージョニング | 任意時点・旧バージョンへの復旧はPITRとバージョニングの仕事 |
| アカウント侵害への備え | バックアップ専用アカウントへのクロスアカウントコピー | 本番管理者のblast radiusの外に復旧ポイントを置く |
| ランサムウェアへの備え | Vault Lock／Object Lockのコンプライアンスモード | 保持期間中、誰にも削除・変更できない不変性 |
| RPO 1時間の担保 | 1時間より細かい取得間隔＋コピー遅延の見込み | 頻度とコピー完了までがRPOの実体 |
| 保持期間 | 検知遅れ＋調査時間を上回る長さ、古い分はコールド階層へ | 気づくのが遅れても破損前へ遡れることと、コストの両立 |
| アプリ層の復旧 | IaCから再構築（バックアップ対象にしない） | ステートレスな層は再構築が速く確実 |
| RTO 4時間の担保 | 復元テストプランによる定期実測＋runbook | 「戻せる」は実測でしか言えない |
| 統制の確認 | Backup Audit Manager | 割り当て・保持・コピーがポリシー通りかを継続監査 |

## 2. 試験の落とし穴（10分）

- 「日次バックアップがあるからRPO 1時間を満たす」→ 離散スナップショットでは取得間隔が最大データ損失になる。日次なら最大約24時間分を失う。頻度かPITRで要件に合わせる。
- 「マルチAZ／レプリケーションがあるからバックアップは不要」→ 可用性の仕組みは削除・破損・暗号化も忠実に複製する。障害対策とデータ保護は別であり、復旧ポイントと不変性が要る。
- 「バックアップを同じアカウントに暗号化して置けばランサムウェア対策になる」→ 暗号化は読めなくする仕組みで、削除は防げない。同じアカウントでは侵害された管理者の手が届く。別アカウント＋不変性（コンプライアンスモード）が要る。
- 「Vault Lockのガバナンスモードで誰にも消せない」→ ガバナンスモードは権限者が解除できる。誰にも消せないのはコンプライアンスモードであり、その代わり設定ミスも取り消せない。
- 「S3バージョニングを有効化すれば不変になる」→ バージョニングは旧バージョンを残す仕組みであり、権限があれば旧バージョンも削除できる。不変性はObject Lockの仕事である。
- 「保持期間はRPOに合わせて短くすればコストが最適」→ 保持期間が守るのは検知までの遅れである。短すぎると、気づいたときには破損前の復旧ポイントが消えている。
- 「復旧ポイントが残っていれば必ず復元できる」→ KMSキーの削除・無効化、鍵ポリシーの許可不足、依存関係の欠落で復元は失敗する。鍵と依存関係込みで復元テストをする。
- 「コールドストレージに全部置けば安くて安全」→ 保管は安いが取り出しに時間が掛かり、RTOを満たせないことがある。直近分は速い階層、古い分は安い階層と時間で階層化する。

## 3. ミニ問題（15分、答えは下）

1. 注文アプリにRPO 1時間、RTO 4時間が求められ、管理者クレデンシャルの侵害によるバックアップ削除まで想定する。最も適切な設計はどれか。
   A. 本番アカウント内で日次スナップショットを取り、暗号化して同じアカウントのボールトに保管する
   B. AuroraのPITRに加え、1時間より細かい間隔で復旧ポイントを取り、バックアップ専用アカウントへクロスアカウントコピーし、コピー先ボールトにVault Lockのコンプライアンスモードを掛け、復元テストで実測RTOを確認する
   C. マルチAZ構成とS3レプリケーションを有効化し、可用性を高めることでデータ保護を代替する
   D. バックアップ頻度を毎分に上げ、保持期間を24時間に短縮して、同じアカウント内に保管する
2. 誤削除やデータ破損は、発生から数週間後に気づくことがあるという前提で、バックアップ設計を見直す。最も適切なのはどれか。
   A. 取得頻度を上げれば、保持期間は短くても破損前へ戻れる
   B. 保持期間を検知までの遅れと調査時間を上回る長さに取り、直近分は速く戻せる階層に、古い分はコールド階層に置く
   C. PITRを有効化すれば、保持期間を過ぎた時点へも戻れる
   D. レプリケーション先があれば、破損前の状態が自動で保持される
3. 規制対応として「保持期間中は、ルートユーザーを含め誰もバックアップを削除できないこと」が要件になった。最も適切なのはどれか。
   A. バックアップボールトにVault Lockのガバナンスモードを設定し、運用者に削除禁止を周知する
   B. ボールトポリシーで削除を拒否し、必要時に管理者がポリシーを変更できるようにしておく
   C. バックアップボールトにVault Lockのコンプライアンスモードを設定し、保持期間と対象を事前に確認してから適用する
   D. バックアップを暗号化し、鍵へのアクセスを運用チームに限定する

<details>
<summary>答え・解説</summary>

1. **B**。RPO 1時間には1時間より細かい取得間隔（とコピー遅延の見込み）が要り、アカウント侵害の想定では復旧ポイントを本番管理者のblast radiusの外（バックアップ専用アカウント）に置き、Vault Lockのコンプライアンスモードで誰にも消せなくする。RTO 4時間は復元テストの実測で担保する。Aは日次でRPOを満たさず、同じアカウント内では侵害された管理者に消され、暗号化は削除を防げない。CのマルチAZとレプリケーションは可用性の仕組みであり、削除・破損も複製するためデータ保護の代替にならない。Dは頻度は足りても保持期間24時間では検知遅れに耐えず、同じアカウント内保管では侵害に弱い。
2. **B**。保持期間が守るのは検知までの遅れであり、数週間後に気づく前提では、破損前の復旧ポイントがその時点でも残っている長さが要る。古い分をコールド階層へ落とすことで、長期間保持とコストを両立させる。Aは頻度と保持期間の混同であり、頻度を上げても保持期間切れの復旧ポイントは戻らない。CのPITRは保持期間内の任意時点へ戻る仕組みであり、保持期間の外へは戻れない。Dのレプリケーションは破損も伝播するため、破損前の状態の保持はバージョニングと不変性の仕事である。
3. **C**。「誰にも消せない」不変性はVault Lockのコンプライアンスモードであり、猶予期間後はルートユーザーを含め保持期間満了前の削除やロック変更ができない。その代わり設定ミスも取り消せないため、保持期間と対象の事前確認が前提になる。Aのガバナンスモードは権限者が解除でき、周知は仕組みによる強制ではない。Bのボールトポリシーは管理者が変更できるため、「誰にも」の要件を満たさない。Dの暗号化は読めなくする仕組みであり、削除の防止にはならない。

</details>

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①RPO→頻度、保持期間→検知遅れ、RTO→実測、の逆算を1行。②AWS Backupのプラン／ボールト、クロスリージョン／クロスアカウントコピー、Vault Lockの2モードを1行。③PITRとスナップショット、サービス固有（RDS/Aurora、DynamoDB、S3、EBS）の役割分担を1行。
- 弱点メモ：ガバナンス／コンプライアンスモードの区別、バージョニング／レプリケーション／Object Lockの区別、KMS鍵と復元の関係、Backup Audit Managerと復元テストプランの位置づけのうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は「データの戻し方」を数字で決めた。明日Day 2は、その数字（RTO/RPO）とコストからDR4方式を選ぶ回であり、今日の通しシナリオ（RPO 1時間、RTO 4時間）がどの方式に当たるかを考えておくとつながる。

## 関連

- `week7-kickoff.md` — 第7週キックオフ（Day 1の指定と、週末DR演習・チェックポイント）
- `week6-day5-operations-automation.md` — 第6週Day 5：運用自動化（検出→自動修復→証跡、blast radiusの考え方の土台）
- `week3-day4-aurora-rds.md` — 第3週：Aurora/RDS（自動バックアップとPITRの土台）
- `week3-day5-dynamodb-s3.md` — 第3週：DynamoDB/S3（PITR、バージョニング、レプリケーションの土台）
- `week4-day2-encryption-kms.md` — 第4週：暗号化とKMS（鍵がなければ復元できない、の土台）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Day 1 (Mon 12/21) Study Sheet: RTO/RPO and Backup Design — "We Have Backups" Is Not "We Can Restore"

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 4 (Resilience, Migration, and Business Continuity), where the failure scope widens from an AZ failure to a Region failure to account compromise. Today, as the entry point to Week 7, you work backward from RTO (time to recover) and RPO (data loss you can tolerate) to backup frequency, retention period, copy destinations, immutability, and restore testing. The core judgment: "having backups is only the starting point. Only when the data at the point you need survives somewhere an attacker or a mistaken operation cannot reach, together with the keys needed to decrypt it, and you have measured that restoring it actually resumes the business, can you say RTO/RPO are met." Tomorrow's Day 2, the four DR strategies (backup & restore, pilot light, warm standby, multi-site active/active), sits on top of the numbers decided today.

## 0. Review: connecting to Week 6's "detect → auto-remediate → audit trail" (10 min)

- Week 6's detect → auto-remediate detected "deviation from the desired state" and user impact, and fixed them under control. Today's backup and restore prepare for situations that remediation cannot fix. A configuration deviation can be closed with Config and a runbook, but deleted, corrupted, or encrypted (ransomware) data does not come back when you restore the configuration. Think separately about the scope of auto-remediation and the scope that requires restore.
- Week 6's audit trail connects directly to today's "restore test records" and "backup auditing." Who took which backup when, where each recovery point lives, when the last restore test succeeded, and what the measured recovery time was. A backup that cannot answer these afterwards is a bet whose outcome you learn on the day of the incident. The one thread of detect → auto-remediate → audit trail continues today in a new shape: take → copy → restore-test → audit trail.
- Day 5's blast radius thinking decides where backups live. If backups sit in the same account, within reach of the same administrator privileges as production, then whoever can break production (an operator who makes a mistake, compromised administrator credentials, ransomware) can also break the backups. That is why "where to put them (another Region / another account)" and "who can delete them (immutability)" sit at the center of the design, alongside frequency.

## 1. Core decision framework (25 min)

### 1.1 Defining RTO/RPO and working backward to frequency and retention

- **RPO (Recovery Point Objective)** expresses, in time, how much data loss a failure may cause. "RPO 1 hour" means tolerating the loss of up to the last hour of data before the failure; in other words, a recovery point no more than one hour behind the failure point must always exist. **RTO (Recovery Time Objective)** is the allowed time from the failure (or the start of recovery) until the business can resume. "RTO 4 hours" is a promise to return the app to a usable state within four hours, and it includes not only restoring data but also rebuilding infrastructure, recovering configuration and secrets, switching connection targets, and verifying operation.
- Work backward from RPO to **backup frequency**. With discrete snapshots alone, the capture interval is itself the maximum data loss. A daily backup has an RPO of up to roughly 24 hours of data, so an "RPO 1 hour" requirement needs recovery points at least every hour, or point-in-time recovery (PITR) from continuous backups. On top of that, allow for copy lag (the time until a cross-Region / cross-account copy completes) and headroom to fall back one more point if the most recent recovery point is corrupted. The principle is to set frequency finer than the requirement, not exactly at it.
- The retention period is decided on a different axis from RPO. What retention protects against is "the delay until you notice the failure." An accidental deletion, data corruption, or a ransomware intrusion is not necessarily noticed immediately. If you notice days or weeks later and the pre-corruption recovery point has already expired out of retention, you cannot go back. Retention is therefore set longer than "time to detect + time to investigate and decide." Frequency (RPO) and retention (detection delay) are easily confused but are different numbers.
- RTO is not decided by "whether a snapshot exists." Data volume and restore throughput, building the restore target, recovering dependent services (network, authentication, secrets, DNS), and app startup and verification all stack up. A design that restores a large database from cold storage may be cheap to store yet unable to meet RTO. Whether RTO is met can only be stated from **measured restore tests**, not from a design diagram. This is today's theme: the difference between "we have backups" and "we can restore."

| Number to decide | Meaning | Working backward into the design |
|---|---|---|
| RPO | Tolerable data loss (in time) | Capture interval + continuous backup + copy lag must fit within the RPO |
| RTO | Allowed time until the business resumes | Restore speed + rebuild + switchover + verification, measured, must fit with headroom |
| Retention period | How long recovery points are kept | Longer than detection delay + investigation time; a separate axis from frequency |
| Copy destination and immutability | Whose hands cannot reach it | Another Region for a Region failure; another account plus immutability for account compromise |

### 1.2 AWS Backup: plans, vaults, cross-Region / cross-account copies, and Vault Lock

- **AWS Backup** defines, executes, and audits backups across multiple services in one place. At its center is the **backup plan**, which defines schedule (when to take), retention period, lifecycle (transition to cold storage), and copy destinations as rules, and assigns target resources by tag or resource type. Its value is governing in one place a policy such as "production data with this tag is captured hourly, copied to another account, and retained for the defined period," instead of scattering per-service snapshot settings by hand. In multi-account setups, backup policies can also be distributed at the organization level.
- Recovery points are stored in a **backup vault**. A vault carries the KMS key used for encryption and an access policy. Because a vault policy can impose restrictions such as "recovery points in this vault cannot be deleted," a vault is designed not as a mere container but as a **permission boundary**. A vault inside the production account and a vault in a backup-only account protect against different actors.
- A **cross-Region copy** prepares for a Region failure; a **cross-account copy** prepares for account compromise and accidental deletion. Both are defined as copy actions in the backup plan and execute automatically on every capture. If account compromise is in scope, place the copy destination in a **backup-only account** that production administrator privileges cannot reach, and deny deletion in the destination vault's policy. Storage forms that the production account cannot touch directly, such as a logically air-gapped vault, are also an option. The decision axis is the same blast radius as Week 6: ask "can the privileges that can break production also break the backups?"
- **Backup Vault Lock** is the immutability (WORM) mechanism that prevents recovery points in a vault from being deleted or changed during the retention period. Distinguishing its two modes is an exam key point. In **governance mode**, users with sufficient privileges can change or remove the lock, so it works against accidental operations but not against a compromised administrator. In **compliance mode**, once the grace period passes, nobody — including the root user — can delete recovery points before the retention period expires, nor change the lock itself. For ransomware, insider misuse, or a regulatory requirement that "nobody can delete it," compliance mode is the answer; in exchange, a mistaken retention setting cannot be undone either, so the period and targets must be confirmed in advance.
- Immutability is a different thing from both encryption and replication. Encryption makes data unreadable; it does not prevent deletion. Replication makes copies quickly; it also quickly replicates deletion and corruption. Immutability makes data undeletable and unchangeable, and it is the center of ransomware defense. Options that confuse these three are a classic exam wrong answer.

### 1.3 Restore testing and auditing, PITR vs. snapshots, and service-native mechanisms

- **Restore testing** is the practice of actually restoring from a recovery point, confirming the app is usable, and recording the measured RTO. AWS Backup **restore testing plans** periodically restore target recovery points automatically and report validation results, so "testing on a regular cadence" does not depend on human memory. A test covers not only the data coming back, but also KMS key permissions needed for decryption, dependencies such as network and authentication, capacity and quotas at the restore target, and app startup and business verification. As a rule, restore into an isolated environment (another account or a verification VPC), not over production.
- **Backup Audit Manager** is the auditing side: it evaluates whether backup governance is being upheld, using frameworks such as "are target resources assigned to a backup plan," "do retention and copy destinations match policy," and "are restore tests being performed," and produces reports. In Week 6's audit-trail terms, three layers together make business continuity explainable: capture records (what was taken), audit records (whether it matches policy), and restore test records (whether it can be restored).
- The difference between **PITR (point-in-time recovery)** and a **snapshot** is the granularity of the point you can return to. A snapshot is a discrete recovery point at capture time; you can only return to moments you captured. PITR uses continuous backups (transaction logs and similar) to return to any point within the retention period (second-to-minute granularity), which suits recovery such as "back to just before the mistaken operation." When RPO is strict at the minute level, or the requirement is "return to just before," PITR is effective; for long-term retention and immutable copies to another account, snapshot-style recovery points are effective. The two are not competitors but a division of labor.
- For service-native mechanisms, judge whether to place them under AWS Backup governance or use them as native features. Hold the representative examples.

| Service | Native mechanism | Design notes |
|---|---|---|
| RDS / Aurora | PITR from automated backups, manual snapshots, Aurora continuous backups | PITR is possible only within the automated backup retention period. Recovery points in the same account are weak against account compromise, so supplement with cross-account copies |
| DynamoDB | PITR (continuous backups), on-demand backups, AWS Backup integration | A restore is created as a new table. Measure RTO including the design of where it lands (the switchover procedure) |
| S3 | Versioning, replication (CRR/SRR), Object Lock (governance / compliance), MFA Delete | Versioning enables recovery from overwrites and delete markers, but immutability is Object Lock's job. Replication can also propagate deletion and corruption |
| EBS | Snapshots (incremental), cross-Region / cross-account copies, snapshot archive | Archive is cheap to store but slow to restore. Do not place data with a strict RTO there |

- S3's trio is easy to confuse. **Versioning** keeps old versions, so you can recover from accidental overwrites and deletions. **Replication** copies to another bucket or Region, which helps against Region failures and other-account storage, but propagation of deletion and corruption must be stopped with settings and immutability. **Object Lock** is the immutability mechanism — versions cannot be deleted or overwritten during the retention period — and its governance vs. compliance mode distinction matches Vault Lock's. For ransomware defense, the standard layering is versioning + Object Lock (compliance) + replication to another account.

### 1.4 Encryption and KMS caveats, and cost tiers

- An encrypted backup without its **key is just unreadable data**. A cross-Region copy needs a design that re-encrypts with a KMS key in the destination Region, and sharing or copying an encrypted snapshot cross-account requires sharing the key or re-encrypting with a key at the destination. If a key is deleted or disabled, or the key policy does not allow the restore-target account, the restore fails even though the recovery point survives. Keys are therefore managed as part of the backup, and restore tests confirm "it comes back, key permissions included." The vault's encryption key holds the same position.
- Cost stacks up as "frequency × retention period × number of copy destinations × storage tier." Raising frequency, lengthening retention, and copying to both another Region and another account thickens the defense but also grows storage cost. Moving long-retention points to cold storage (S3 Glacier tiers, EBS snapshot archive, cold transition via AWS Backup lifecycle) makes storage cheap but retrieval slow, pressuring RTO. The design pattern is **tiering by age**: recent recovery points in a tier that restores quickly, old recovery points in a cheap tier — deciding first how far back RTO-bound recovery must reach.
- Restore testing also costs money: restore-target resources run temporarily and are deleted after verification, so test frequency and scope are narrowed to important data and representative recovery paths rather than "everything on every change." But cutting tests to thicken storage alone is putting the cart before the horse; "confirming that it can be restored" is the substance of business-continuity cost. The bridge into cost optimization (Domain 3) is handled on Day 5.

### 1.5 Worked scenario: ransomware and accidental-deletion defense for the order app (ECS + Aurora + S3)

Requirement: for the Week 6 order app (ECS on Fargate + ALB, Aurora, and S3 holding order data and attachments), set RPO 1 hour and RTO 4 hours. Two situations are assumed. (1) An operator's mistaken operation deletes an Aurora table and S3 objects, noticed hours later. (2) Administrator credentials are compromised, data is encrypted and deleted ransomware-style, and deletion of the backups is also attempted.

1. **Designing RPO 1 hour (frequency)**: PITR from Aurora automated backups can return to a minute-level point within the retention period, so recovery to just before the accidental deletion is PITR's job. But PITR recovery points live in the same account, so under (2), account compromise, they can be deleted. An AWS Backup plan therefore captures recovery points at intervals finer than one hour and automatically copies them cross-account to a backup-only account. Allowing for copy-completion lag, the capture interval is set finer than the requirement. S3 has versioning enabled and replicates to a bucket in another account.
2. **Designing immutability (nobody can delete it)**: the destination account's vault gets Vault Lock in compliance mode, so during the retention period nobody, including the root user, can delete the recovery points. The S3 replica bucket gets Object Lock in compliance mode. Compromised production administrator privileges reach neither the destination account nor the immutable recovery points. Governance mode allows removal by a privileged user and is insufficient for assumption (2).
3. **Designing retention (detection delay)**: on the premise that intrusion or corruption may take days to weeks to notice, retention is set longer than detection delay plus investigation time. Recent points sit in a tier that restores quickly; older points move to a cold tier via lifecycle to contain cost. Because a compliance-mode retention period cannot be shortened afterwards, the period is decided together with the cost estimate.
4. **Designing RTO 4 hours (how it comes back, and measuring it)**: the ECS app layer is stateless, so it is rebuilt from IaC and the container image is redeployed. The data layer returns via PITR to just before, for accidental deletion; for compromise, it is restored from the immutable recovery points in the destination account into an isolated environment, verified, and then switched over. S3 comes back by restoring old versions or switching to the replica bucket. The procedure, including KMS key permissions, secrets, and connection settings needed for restore, is written as a runbook, and a restore testing plan measures it periodically. If the measurement does not fit in four hours, revisit the tiers (too much pushed to cold) or the procedure (too many manual steps).
5. **Audit trail and auditing**: Backup Audit Manager continuously evaluates "are targets assigned to the plan, and do copies and retention match policy," and restore test results and measured RTO are left as records. Week 6's three audit layers become, here, the three layers of capture, audit, and restore testing.

| Decision | Chosen | Reason |
|---|---|---|
| Returning to just before an accidental deletion | PITR from Aurora automated backups; S3 versioning | Recovery to an arbitrary point / an old version is PITR's and versioning's job |
| Preparing for account compromise | Cross-account copy to a backup-only account | Places recovery points outside the production administrator's blast radius |
| Preparing for ransomware | Vault Lock / Object Lock in compliance mode | Immutability: nobody can delete or change during the retention period |
| Guaranteeing RPO 1 hour | Capture intervals finer than one hour + allowance for copy lag | Frequency and copy completion together are the substance of RPO |
| Retention period | Longer than detection delay + investigation time; older points to a cold tier | Balances going back before the corruption even when detection is late, with cost |
| Recovering the app layer | Rebuild from IaC (not a backup target) | A stateless layer is faster and surer to rebuild |
| Guaranteeing RTO 4 hours | Periodic measurement via a restore testing plan + runbook | "We can restore" can only be stated from measurement |
| Confirming governance | Backup Audit Manager | Continuously audits whether assignment, retention, and copies match policy |

## 2. Exam traps (10 min)

- "We have daily backups, so RPO 1 hour is met" → With discrete snapshots, the capture interval is the maximum data loss. Daily means losing up to roughly 24 hours. Match the requirement with frequency or PITR.
- "We have Multi-AZ / replication, so backups are unnecessary" → Availability mechanisms faithfully replicate deletion, corruption, and encryption too. Failure defense and data protection are different things; recovery points and immutability are required.
- "Storing encrypted backups in the same account is a ransomware defense" → Encryption makes data unreadable; it does not prevent deletion. In the same account, a compromised administrator can reach them. Another account plus immutability (compliance mode) is required.
- "Vault Lock in governance mode means nobody can delete it" → Governance mode can be removed by a privileged user. "Nobody can delete it" is compliance mode — and in exchange, a mistaken setting cannot be undone either.
- "Enabling S3 versioning makes it immutable" → Versioning keeps old versions, and with the privileges, old versions can be deleted too. Immutability is Object Lock's job.
- "Matching retention to RPO, short, is cost-optimal" → What retention protects against is detection delay. Too short, and by the time you notice, the pre-corruption recovery point is gone.
- "If the recovery point survives, the restore will always work" → A deleted or disabled KMS key, insufficient key-policy permissions, or missing dependencies make restores fail. Restore-test with keys and dependencies included.
- "Putting everything in cold storage is cheap and safe" → Storage is cheap but retrieval is slow, and RTO may not be met. Tier by age: recent points in a fast tier, old points in a cheap tier.

## 3. Mini-questions (15 min, answers below)

1. An order app requires RPO 1 hour and RTO 4 hours, and deletion of backups through compromised administrator credentials is in scope. Which design is most appropriate?
   A. Take daily snapshots in the production account, encrypt them, and store them in a vault in the same account
   B. In addition to Aurora PITR, capture recovery points at intervals finer than one hour, copy them cross-account to a backup-only account, apply Vault Lock in compliance mode to the destination vault, and confirm measured RTO through restore testing
   C. Enable a Multi-AZ configuration and S3 replication, and let higher availability substitute for data protection
   D. Raise backup frequency to every minute, shorten retention to 24 hours, and store the backups in the same account
2. You revisit the backup design on the premise that accidental deletions and data corruption may be noticed weeks after they occur. Which is most appropriate?
   A. If you raise capture frequency, you can return to before the corruption even with short retention
   B. Set retention longer than the detection delay plus investigation time, keep recent points in a tier that restores quickly, and place older points in a cold tier
   C. If you enable PITR, you can return to points beyond the retention period as well
   D. If a replication destination exists, the pre-corruption state is automatically retained
3. A regulatory requirement states that "during the retention period, nobody, including the root user, may delete the backups." Which is most appropriate?
   A. Set Vault Lock in governance mode on the backup vault and instruct operators not to delete
   B. Deny deletion in the vault policy, keeping it possible for an administrator to change the policy when needed
   C. Set Vault Lock in compliance mode on the backup vault, confirming the retention period and targets in advance before applying it
   D. Encrypt the backups and limit key access to the operations team

<details>
<summary>Answers and explanations</summary>

1. **B**. RPO 1 hour requires capture intervals finer than one hour (with allowance for copy lag), and under the account-compromise assumption, recovery points are placed outside the production administrator's blast radius (a backup-only account) and made undeletable by anyone with Vault Lock in compliance mode. RTO 4 hours is guaranteed by measured restore testing. A is daily, so it misses the RPO; in the same account a compromised administrator can delete the backups; and encryption does not prevent deletion. C's Multi-AZ and replication are availability mechanisms that also replicate deletion and corruption, so they do not substitute for data protection. D has sufficient frequency, but 24-hour retention does not survive detection delay, and same-account storage is weak against compromise.
2. **B**. What retention protects against is detection delay, and on the premise of noticing weeks later, retention must be long enough that the pre-corruption recovery point still exists at that moment. Moving older points to a cold tier balances long retention with cost. A confuses frequency with retention; raising frequency does not bring back recovery points that have expired out of retention. C's PITR returns to arbitrary points within the retention period, not beyond it. D's replication also propagates corruption, so retaining the pre-corruption state is versioning's and immutability's job.
3. **C**. "Nobody can delete it" immutability is Vault Lock in compliance mode: after the grace period, deletion before retention expiry and changes to the lock are impossible, including for the root user. In exchange, a mistaken setting cannot be undone either, so confirming the retention period and targets in advance is the premise. A's governance mode can be removed by a privileged user, and an instruction is not enforcement by mechanism. B's vault policy can be changed by an administrator, so it does not meet the "nobody" requirement. D's encryption makes data unreadable and does not prevent deletion.

</details>

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) the backward calculation — RPO → frequency, retention → detection delay, RTO → measurement — in one line. (2) AWS Backup plans/vaults, cross-Region / cross-account copies, and Vault Lock's two modes, in one line. (3) The division of labor between PITR and snapshots, and the service-native mechanisms (RDS/Aurora, DynamoDB, S3, EBS), in one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — the governance vs. compliance mode distinction, the versioning / replication / Object Lock distinction, the relationship between KMS keys and restore, and where Backup Audit Manager and restore testing plans fit.
- Connection to tomorrow: today you decided "how data comes back" in numbers. Tomorrow's Day 2 chooses among the four DR strategies from those numbers (RTO/RPO) and cost, so it connects to think about which strategy today's worked scenario (RPO 1 hour, RTO 4 hours) corresponds to.

## Related

- `week7-kickoff.md` — Week 7 kickoff (the Day 1 specification, the weekend DR exercise, and the checkpoints)
- `week6-day5-operations-automation.md` — Week 6 Day 5: operations automation (detect → auto-remediate → audit trail; the foundation of the blast radius thinking)
- `week3-day4-aurora-rds.md` — Week 3: Aurora/RDS (the foundation of automated backups and PITR)
- `week3-day5-dynamodb-s3.md` — Week 3: DynamoDB/S3 (the foundation of PITR, versioning, and replication)
- `week4-day2-encryption-kms.md` — Week 4: encryption and KMS (the foundation of "without the key, no restore")

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
