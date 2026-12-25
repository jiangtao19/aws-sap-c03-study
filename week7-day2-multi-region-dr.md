<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第7週 Day 2（火 12/22）学習シート：マルチリージョンDR4方式 — RTO/RPOを満たす中で最も安い方式を選ぶ

所要：60分（復習10分＋中核25分＋落とし穴10分＋問題15分）。分野④（回復力・移行・事業継続性）。今日は、昨日Day 1で決めた数字（RTO＝業務再開までの許容時間、RPO＝失ってよいデータ量）を、リージョン障害への備えであるDR（ディザスタリカバリ）4方式の選択に変換する。判断の芯は「4方式は優劣の順位ではなく、RTO/RPOの短さと、平常時に払い続けるコスト・複雑さの交換条件である。試験では、要件のRTO/RPOを満たす方式の中で最も安く単純なものを選ぶ」。速い方式ほど、障害が起きていない日もセカンダリリージョンに課金され続けることを忘れない。

## 0. 復習：Day 1「RTO/RPOとバックアップ設計」とのつなぎ（10分）

- Day 1では、RPOからバックアップ頻度を、検知遅れから保持期間を、RTOから復元速度と実測を逆算した。今日のDR4方式は、その数字を「リージョンが丸ごと使えなくなったら、もう一方のリージョンでどう業務を再開するか」に適用する回である。昨日の通しシナリオ（注文アプリ、RPO 1時間・RTO 4時間）が4方式のどこに当たるかを、今日の最後に確かめる。
- バックアップとDRは代替関係ではない。DRは「リージョン障害でも業務を続ける／早く再開する」仕組みであり、レプリケーションは削除・破損・暗号化もセカンダリへ複製する。ランサムウェアや誤削除への備え（別アカウントへの不変コピー、PITR、復元テスト）は、DR方式を選んだ後も別に要る。逆に、バックアップだけではリージョン障害時の再開は遅くなりがちであり、RTOが厳しい要件にはDRの事前配置が要る。
- Day 1のblast radiusの考え方は、今日は「障害の範囲」として効く。マルチAZはAZ障害への備えであり、リージョン障害には効かない。備える範囲をAZ→リージョン→アカウント侵害へ広げるほど、平常時のコストと運用の複雑さが上がる。どこまで備えるかは、要件のRTO/RPOと予算が決めるのであって、「多ければ多いほどよい」ではない。

## 1. 中核の判断フレームワーク（25分）

### 1.1 DR4方式：セカンダリリージョンで何が動いているか

- 4方式の違いは、結局のところ「平常時、セカンダリリージョンで何が起動していて、障害時に何をしなければならないか」である。データの複製を常時回すかどうか、アプリ層が起動しているかどうか、トラフィックを受けているかどうかで、RTOと平常時コストが決まる。
- **Backup & Restore（バックアップ＆リストア）**：セカンダリにはバックアップ（スナップショット、AMI、IaCテンプレート、設定）を置くだけで、アプリもDBも起動していない。障害時にIaC（CloudFormation／Terraform等）でインフラを再構築し、バックアップからデータを復元する。平常時コストは最も安いが、RTOは最も長く（再構築＋復元の実測次第で数時間〜）、RPOはバックアップ間隔そのものになる。日次バックアップならRPOは最大約24時間分であり、Day 1の逆算がそのまま効く。
- **Pilot Light（パイロットライト）**：データ層の複製は常時回し（例：Aurora Global Databaseのセカンダリクラスター、S3 CRR）、中核の最小限のサービスだけをセカンダリに用意しておく（ネットワーク、IAM、DNS等の土台。アプリ層は停止、または最小構成）。障害時にアプリ層を起動・スケールアウトし、DBを昇格させて切り替える。「種火（pilot light）だけ点けておき、必要なときに火を大きくする」イメージであり、データが既にセカンダリにあるため、Backup & RestoreよりRTO/RPOを大きく短縮できる。平常時コストは、主にデータ複製と最小限の土台分である。
- **Warm Standby（ウォームスタンバイ）**：セカンダリに本番と同構成のフルスタックを、縮小したキャパシティで常時起動しておく。データ複製も常時回り、アプリも（小さく）動いているため、障害時はスケールアップとトラフィック切り替えが中心になり、RTOは分単位まで短縮できる。代わりに、セカンダリのコンピュート・DB・ネットワークの常時課金が乗り、デプロイや設定変更を両リージョンに反映し続ける運用も要る。
- **Multi-Site Active/Active（マルチサイト アクティブ／アクティブ）**：両リージョンが平常時から本番トラフィックを受け、両方で読み書きする。片リージョンが落ちても、もう一方へトラフィックを寄せるだけで業務は続くため、RTOはほぼゼロに近づく。ただし、両リージョンで同時に書き込むデータの競合（同じ注文を両方で更新したらどうするか）、整合性の設計、両リージョン分のフルキャパシティ課金という、4方式で最も高いコストと複雑さを引き受ける。データ層がマルチアクティブ対応（DynamoDB Global Tables等）でないと成立しにくい。

| 方式 | 平常時にセカンダリで動いているもの | 障害時にやること | RTO/RPOの目安 | 平常時コスト |
|---|---|---|---|---|
| Backup & Restore | バックアップとIaCテンプレートのみ（アプリ・DBは停止） | インフラ再構築＋データ復元 | RTO数時間〜、RPO＝バックアップ間隔 | 最も安い（保管中心） |
| Pilot Light | データ複製＋中核の最小限の土台（アプリ層は停止／最小） | アプリ起動・スケールアウト、DB昇格、切り替え | RTO数十分〜数時間、RPOは複製遅延次第で小さい | 安い〜中（複製＋最小土台） |
| Warm Standby | フルスタックを縮小キャパシティで常時起動、データ複製 | スケールアップ＋トラフィック切り替え | RTO分単位、RPOは複製遅延次第で小さい | 中〜高（縮小した常時起動分） |
| Multi-Site Active/Active | フルスタックが両リージョンで稼働し、両方で読み書き | トラフィックを残存リージョンへ寄せる | RTOほぼゼロ、RPOほぼゼロ（競合設計が前提） | 最も高い（両リージョンのフル課金） |

- 試験での選び方は手順が決まっている。①要件のRTO/RPOで方式を絞る（満たせない方式を落とす）。②残った中で最も安く単純なものを選ぶ。③「両リージョンで同時に書き込みを受けなければならない」「障害時も無停止でなければならない」のような追加要件があれば、Active/Activeまで上がる。逆に、RTOが数時間でよいのにActive/Activeを選ぶ選択肢は、要件を満たしていてもコストで落とされる。「最も速い方式」ではなく「要件を満たす中で最も安い方式」が正解になるのが、SAPの典型パターンである。

### 1.2 データ層：複製の仕組みと、マルチAZとの区別

- DRのRPOは、実質データ層の複製遅延で決まる。アプリ層はIaCとコンテナイメージから再構築できるが、データは複製されていなければ戻らない。代表的な仕組みと、その性質を押さえる。

| サービス | マルチリージョンの仕組み | 性質と注意 |
|---|---|---|
| Aurora Global Database | プライマリリージョンからセカンダリリージョンへストレージ層で複製 | 複製遅延は通常1秒未満。計画的な切り替え（switchover）と障害時の昇格（failover）のマネージドな手順があり、RPOは複製遅延分だけ小さくなる。セカンダリは読み取り専用が基本であり、書き込み転送（write forwarding）を使っても書き込みはプライマリへ転送されるため、両リージョンで独立に書き込むActive/Activeにはならない |
| DynamoDB Global Tables | 複数リージョンのテーブル間で双方向に複製 | マルチアクティブであり、どのリージョンでも読み書きできる。競合は最終書き込み優先（last-writer-wins）で解決されるため、同じ項目への同時更新が業務上許容できるか（または競合しないキー設計か）が前提になる。結果整合性である |
| S3 Cross-Region Replication（CRR） | 別リージョンのバケットへオブジェクトを非同期複製 | 非同期であり、複製遅延の分だけRPOが生じる。Replication Time Control（RTC）を付けると、ほとんどのオブジェクトを15分以内に複製する設計にできる。バージョニングが前提であり、削除や破損の伝播・不変性はDay 1の設計（Object Lock等）と分けて考える |
| RDSクロスリージョンリードレプリカ | 別リージョンへ非同期複製した読み取り専用レプリカ | 障害時にレプリカを昇格させて書き込み可能にする。複製遅延分のデータ損失（RPO）があり、昇格は手動／自動化手順が要る |
| ElastiCache Global Datastore | Redisのプライマリ／セカンダリをリージョン間に配置し非同期複製 | キャッシュ層のDRであり、セカンダリを昇格させる。キャッシュは失っても再構築できる場合が多いため、要件次第では複製せず再構築で済ませる判断もある |

- **マルチAZ ≠ マルチリージョンDR**は最重要の区別である。RDS／AuroraのマルチAZは、同一リージョン内の別AZへ同期複製し、AZ障害やインスタンス障害で自動フェイルオーバーする高可用性（HA）の仕組みであり、リージョン全体が使えなくなる事態には効かない。「マルチAZを有効化したからリージョン障害に備えられた」という選択肢は誤答である。逆に、リージョン障害への備えは、Aurora Global Database、クロスリージョンリードレプリカ、DynamoDB Global Tables、S3 CRRのように、リージョンを跨ぐ複製で作る。
- RPOの読み方も押さえる。非同期複製である以上、RPOはゼロにはならず、「複製遅延の分だけ失う可能性がある」。要件が「RPOほぼゼロ」なら、複製遅延が通常1秒未満のAurora Global Databaseや、マルチアクティブのDynamoDB Global Tablesが候補になり、日次スナップショットや遅延の大きい複製は落とされる。要件が「RPO 1時間」なら、1時間より細かいバックアップ間隔や、複製遅延が十分小さい仕組みで満たせるため、より安い方式が残る。

### 1.3 トラフィック切り替え：Route 53、ARC、Global Accelerator、CloudFront

- データがセカンダリにあっても、利用者のトラフィックがセカンダリへ向かなければ業務は再開しない。切り替えの仕組みは、自動化の度合いとDNSの制約で選ぶ。
- **Route 53のヘルスチェック＋フェイルオーバールーティング**：プライマリのエンドポイントをヘルスチェックで監視し、異常を検知したらセカンダリのレコードへ切り替える、DNSベースの定番である。注意は2つ。①フェイルオーバールーティングだけでは自動切り替えにならず、**ヘルスチェックと組み合わせて初めて**障害検知で切り替わる。②DNSはTTLとクライアント側キャッシュの影響を受けるため、切り替えが全利用者に行き渡るまでには時間が掛かる。TTLを短くしておくことが、切り替え速度の前提になる。
- **Application Recovery Controller（ARC）**：マルチリージョン／マルチAZの復旧を統制する仕組みであり、**readiness check（準備状況チェック）**で「セカンダリが本当に切り替え可能な状態か（キャパシティ、設定、複製の状態）」を継続確認し、**routing control（ルーティングコントロール）**という明示的なオン／オフのスイッチでトラフィックの向き先を制御する。ヘルスチェックの自動判定だけに任せず、「切り替えの判断と実行を、準備確認付きで人が（または自動化が）確実に行う」設計に向く。誤った自動フェイルオーバーを避けたい、切り替え手順を統制したい要件で候補になる。
- **Global Accelerator**：静的なAnycast IPアドレスを入口にし、AWSのネットワーク経由で健全なリージョンのエンドポイントへ振り分ける。DNSのTTLやクライアントキャッシュに依存しないため、切り替えが速く確実であり、TCP/UDPのアプリや、固定IPが必要な要件に向く。トラフィック配分（traffic dial）でリージョン間の比率も制御できるため、Active/Activeの寄せ方や、フェイルバック時の段階的な戻しにも使える。
- **CloudFrontのオリジンフェイルオーバー**：オリジングループでプライマリ／セカンダリのオリジンを定義し、プライマリが5xx等のエラーを返したらセカンダリへリクエストを切り替える、CDN層の仕組みである。静的コンテンツや読み取り中心の配信には効くが、アプリ全体のDR（書き込み、DBの昇格、状態の整合）そのものではない。CloudFrontだけを根拠に「マルチリージョンDRが完成した」とする選択肢は、範囲を取り違えている。

### 1.4 フェイルバック、競合、テスト、自動化、コストの落とし穴

- **フェイルバック（戻し方）**まで設計して初めてDRである。障害リージョンが復旧したら、データをどちらへどう同期し直し、どの順序でトラフィックを戻すか。フェイルオーバー中にセカンダリで受けた書き込みを失わないこと、戻す途中で両リージョンが同時に書き込みを受けて競合しないことが要点になる。Aurora Global Databaseの計画的switchoverのように、マネージドな切り替え／戻しの手順がある仕組みは、この運用負担を下げる。
- **split-brainと競合**：Active/Activeや、切り替え判定の誤りで両リージョンが「自分がプライマリだ」と判断すると、同じデータへの書き込みが両側で進み、後で統合できない競合が生じる。DynamoDB Global Tablesの最終書き込み優先は、競合を「後勝ち」で機械的に解決する代わりに、先に書かれた更新が消えることを許容する設計である。注文や残高のように同時更新を失えないデータでは、書き込みを片リージョンに寄せる（Active/Passive）か、競合しないキー設計・業務設計が前提になる。「Active/Activeにすれば整合性の問題は消える」という選択肢は誤答である。
- **テスト**：切り替え手順は、実際に試すまで未検証の仮説である。計画的なswitchover（正常時の切り替え演習）と、障害を想定したfailoverの演習を定期的に行い、実測RTOと、複製遅延・データ損失の実測RPOを記録する。Day 1の復元テストと同じ理屈であり、「セカンダリがある」ことと「切り替えて業務が再開できる」ことは違う。今週末のDR演習は、この実測を小さく行う回である。
- **自動化**：Backup & RestoreとPilot LightのRTOは、手順の自動化度で決まる。インフラはIaC（CloudFormation／Terraform）で再構築し、アプリはCI/CDで再デプロイし、DB昇格とトラフィック切り替えはrunbook／自動化スクリプトで実行する。手作業の多い手順は、障害時の緊張と担当者不在で崩れる。第6週のIaC・CI/CD・運用自動化が、ここでDRのRTOとして効いてくる。
- **コストの落とし穴**：①セカンダリの常時起動分（Warm Standby／Active/ActiveのコンピュートとDB）は、障害が起きない月も課金される。②クロスリージョンのデータ転送（複製、バックアップコピー、フェイルバック時の再同期）にも料金が掛かる。③両リージョンへのデプロイ・設定反映・テストという運用コストも積み上がる。だから「要件を満たす中で最も安い方式」という選択原則は、コスト最適化（分野③）とも直結する。

### 1.5 通しシナリオ：注文アプリ（ECS＋Aurora＋S3）で、要件が締まるにつれて答えが変わる

前提：注文アプリ（ECS on Fargate＋ALB、Aurora、注文データと添付ファイルを置くS3）。Day 1のランサムウェア／誤削除対策（別アカウントへの不変コピー等）は別途あるものとし、ここではリージョン障害への備えだけを考える。要件の締まり方で、選ぶ方式がどう変わるかを見る。

1. **要件A：RTO 4時間、RPO 1時間、コスト重視**。まず落とす方式を考える。日次バックアップだけのBackup & Restoreは、RPOが最大約24時間分となり要件を満たさない。1時間より細かい間隔のバックアップをセカンダリへコピーし、IaCで再構築するBackup & Restoreなら、実測で4時間に収まれば満たせる可能性がある。一方、**Pilot Light**（Aurora Global Databaseで複製遅延は通常1秒未満、S3 CRR、ECSのアプリ層は停止または最小構成で、障害時に起動・スケールアウト）なら、RPOは余裕を持って満たし、RTOもアプリ起動と切り替え中心で4時間に収めやすい。平常時コストは複製と最小土台分であり、Warm StandbyやActive/Activeの常時起動分を払う理由がない。したがって要件Aの答えは、実測で裏付けられるならBackup & Restore、余裕と確実さを取るならPilot Lightであり、いずれにせよ「要件を満たす中で最も安い」側に寄せる。
2. **要件B：RTO数分、RPOほぼゼロ**。Backup & Restore（再構築＋復元）とPilot Light（アプリ起動・スケールアウト待ち）は、RTO数分には届かない。セカンダリにフルスタックを縮小起動しておく**Warm Standby**なら、スケールアップとトラフィック切り替え（Route 53ヘルスチェック＋フェイルオーバー、またはGlobal Accelerator）で分単位の再開が見込め、Aurora Global Databaseの昇格でRPOも複製遅延分まで小さくなる。平常時の常時起動コストは上がるが、要件Bはそのコストを払う理由そのものである。
3. **要件C：両リージョンで常時注文を受け付け、片リージョン障害でも無停止**。Warm Standbyは「障害時に切り替える」方式であり、無停止の要件には届かない。**Multi-Site Active/Active**が要り、データ層も両リージョンで書き込める設計に変える必要がある。注文データがDynamoDB Global Tablesのようなマルチアクティブに向くか、Auroraの単一ライター前提をどう扱うか、同じ注文への同時更新の競合をどう許容・回避するかが設計の中心になる。コストは両リージョンのフル課金であり、要件Cのような明示的な無停止・両系書き込みの要求があるときにだけ正当化される。

| 要件 | 選ぶ方式 | 理由 |
|---|---|---|
| RTO 4時間、RPO 1時間、コスト重視 | Backup & Restore（実測で収まる場合）またはPilot Light | 日次バックアップはRPOで落ちる。複製を回すPilot LightならRPOに余裕があり、常時起動分を払わずに済む |
| RTO数分、RPOほぼゼロ | Warm Standby | アプリ起動待ちの方式はRTOに届かない。縮小起動＋スケールアップ＋切り替えで分単位、RPOは複製遅延分 |
| 両リージョンで常時書き込み、無停止 | Multi-Site Active/Active | 切り替えを前提とする方式では無停止にならない。競合設計と両リージョンのフル課金を引き受ける |
| リージョン障害ではなくAZ障害への備え | マルチAZ（DR方式の選択とは別） | マルチAZは同一リージョン内の高可用性であり、リージョン障害の備えにはならない |
| 誤削除・ランサムウェアへの備え | Day 1の不変コピー、PITR、復元テスト（DRとは別） | 複製は削除・破損も複製する。DR方式を選んでもデータ保護は別に要る |

## 2. 試験の落とし穴（10分）

- 「RDS／AuroraのマルチAZを有効化したので、リージョン障害に備えられた」→ マルチAZは同一リージョン内の別AZへの同期複製であり、AZ障害への高可用性である。リージョン障害には、Aurora Global Databaseやクロスリージョンリードレプリカのようなリージョン跨ぎの複製が要る。
- 「Pilot LightとWarm Standbyは同じようなもの」→ Pilot Lightはデータ複製＋最小限の土台で、アプリ層は停止または最小構成であり、障害時に起動・スケールアウトする。Warm Standbyはフルスタックを縮小キャパシティで常時起動しており、障害時はスケールアップと切り替えが中心である。この区別がRTOと平常時コストの差になる。
- 「RTOが数時間でよい要件に、Multi-Site Active/Activeを選ぶ」→ 要件は満たすが、両リージョンのフル課金と競合設計の複雑さを無駄に払う。試験では、要件を満たす中で最も安く単純な方式が正解になる。
- 「Active/Activeにすれば、データの整合性は自動で保たれる」→ 両リージョンで同時に書けば競合が生じる。DynamoDB Global Tablesは最終書き込み優先であり、先の更新が消えることを許容する設計である。競合を失えないデータでは、書き込みを寄せるか競合しない設計が前提になる。
- 「Backup & RestoreのRPOは、復元を速くすれば短くなる」→ Backup & RestoreのRPOはバックアップ間隔そのものである。復元の速さはRTOの話であり、RPOを短くするには取得間隔を細かくするか、複製（Pilot Light以上）に移る。
- 「Route 53のフェイルオーバールーティングを設定すれば、障害時に自動で切り替わる」→ 自動切り替えにはヘルスチェックとの組み合わせが要る。さらにDNSのTTLとクライアントキャッシュのため、切り替えの行き渡りには時間が掛かる。TTLを短くするか、Global AcceleratorのようにDNSに依存しない入口を検討する。
- 「Aurora Global Databaseのセカンダリでも書き込めるので、Active/Activeになる」→ セカンダリは読み取り専用が基本であり、書き込み転送を使っても書き込みはプライマリへ転送される。両リージョンで独立に書き込む設計にはならない。
- 「セカンダリリージョンを用意したので、DRは完成した」→ フェイルバックの手順、切り替えのテスト（実測RTO/RPO）、両リージョンへのデプロイ反映まで含めて初めてDRである。テストしていない切り替えは、障害の日に初めて成否が分かる賭けである。

## 3. ミニ問題（15分、答えは下）

1. 注文アプリ（ECS＋Aurora＋S3）に、リージョン障害時のRTO 4時間、RPO 1時間が求められ、平常時コストはできるだけ抑えたい。最も適切な設計はどれか。
   - A. 日次スナップショットをセカンダリリージョンへコピーし、障害時にIaCで再構築して復元するBackup & Restore
   - B. Aurora Global DatabaseとS3 CRRでデータを常時複製し、セカンダリのアプリ層は停止または最小構成として、障害時に起動・スケールアウトして切り替えるPilot Light
   - C. 両リージョンでフルスタックを常時稼働させ、両方で注文の読み書きを受け付けるMulti-Site Active/Active
   - D. AuroraのマルチAZを有効化し、同一リージョン内の別AZへ同期複製する
2. グローバルな注文受付システムで、両リージョンが平常時から注文の書き込みを受け付け、片リージョンが障害になっても無停止で受付を続けなければならない。同じ注文への同時更新は、キー設計により業務上問題にならない前提である。最も適切な設計はどれか。
   - A. セカンダリにフルスタックを縮小起動しておき、障害時にスケールアップして切り替えるWarm Standby
   - B. DynamoDB Global Tablesで両リージョンのテーブルを双方向複製し、両リージョンのアプリが読み書きを受け付け、トラフィックを健全なリージョンへ寄せられるMulti-Site Active/Active
   - C. Aurora Global Databaseのセカンダリに書き込み転送を設定し、両リージョンで独立に書き込む
   - D. 1時間間隔のバックアップをセカンダリへコピーし、障害時に復元するBackup & Restore
3. セカンダリリージョンでは、Aurora Global Databaseによるデータ複製と、VPC・IAM・DNS等の土台だけが用意されており、ECSのアプリ層は停止している。障害時にはアプリ層を起動・スケールアウトし、DBを昇格させてトラフィックを切り替える。この方式はどれか。
   - A. Backup & Restore
   - B. Pilot Light
   - C. Warm Standby
   - D. Multi-Site Active/Active

<details>
<summary>答え・解説</summary>

1. **B**。Pilot Lightはデータ複製を常時回すため、Aurora Global Databaseの複製遅延（通常1秒未満）でRPO 1時間に余裕を持って収まり、障害時はアプリ起動・スケールアウトと切り替えが中心でRTO 4時間に収めやすい。平常時コストは複製と最小土台分であり、要件を満たす中で安い側である。Aの日次スナップショットは、RPOが最大約24時間分となり要件を満たさない。Cは要件を満たすが、両リージョンのフル課金と競合設計を引き受ける過剰な方式であり、コスト重視の要件で落とされる。DのマルチAZは同一リージョン内の高可用性であり、リージョン障害の備えにはならない。
2. **B**。「両リージョンで常時書き込みを受け付け、片リージョン障害でも無停止」はMulti-Site Active/Activeの要件であり、データ層も両リージョンで書けるマルチアクティブ（DynamoDB Global Tables）である必要がある。競合は最終書き込み優先で解決されるため、同時更新が業務上問題にならない前提が与えられている。AのWarm Standbyは障害時に切り替える方式であり、無停止にはならない。Cの書き込み転送は、セカンダリへの書き込みをプライマリへ転送する仕組みであり、両リージョンで独立に書き込む設計にはならない。Dは復元待ちとなり、RTOもRPOも要件に届かない。
3. **B**。データ複製と中核の最小限の土台だけを用意し、アプリ層は停止していて障害時に起動・スケールアウトするのがPilot Lightである。AのBackup & Restoreは、セカンダリにバックアップとテンプレートだけを置き、データの常時複製は回さない。CのWarm Standbyは、フルスタックを縮小キャパシティで常時起動している。DのMulti-Site Active/Activeは、両リージョンが平常時からトラフィックを受けて読み書きする。

</details>

## 4. 振り返りメモ（残り時間）

- 3行で要約する：①4方式を「セカンダリで何が動いているか」で並べ、RTO/RPOと平常時コストの交換条件を1行。②データ層（Aurora Global Database、DynamoDB Global Tables、S3 CRR、マルチAZとの区別）を1行。③切り替え（Route 53ヘルスチェック＋フェイルオーバー、ARC、Global Accelerator、CloudFrontオリジンフェイルオーバー）とフェイルバック・テストを1行。
- 弱点メモ：Pilot LightとWarm Standbyの区別、マルチAZとマルチリージョンDRの区別、Active/Activeの競合（最終書き込み優先）、Aurora Global Databaseの書き込み転送の位置づけのうち、説明に詰まったものを1行ずつ残す。
- 明日への接続：今日は「リージョン障害にどう備えるか」を方式で選んだ。明日Day 3は移行の意思決定であり、「今のシステムをAWSへどう移すか（移行方式の選択）」に進む。今日の方式選択と同じく、要件とコスト・リスクの交換条件で選ぶ回になる。

## 関連

- `week7-day1-rto-rpo-backup-design.md` — 第7週Day 1：RTO/RPOとバックアップ設計（今日の数字の土台。DRとデータ保護は別、の接続）
- `week7-kickoff.md` — 第7週キックオフ（Day 2の指定と、週末DR演習・チェックポイント）
- `week3-day4-aurora-rds.md` — 第3週：Aurora/RDS（マルチAZ、リードレプリカ、Global Databaseの土台）
- `week3-day5-dynamodb-s3.md` — 第3週：DynamoDB/S3（Global Tables、S3レプリケーションの土台）
- `week6-day1-iac-decisions.md` — 第6週Day 1：IaCの意思決定（Backup & Restore／Pilot Lightの再構築を速くする土台）

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 7 Day 2 (Tue 12/22) Study Sheet: The Four Multi-Region DR Strategies — Choose the Cheapest One That Meets RTO/RPO

Time required: 60 minutes (review 10 min + core 25 min + traps 10 min + questions 15 min). Domain 4 (Resilience, Migration, and Business Continuity). Today you convert the numbers decided yesterday on Day 1 (RTO = allowed time until the business resumes, RPO = tolerable data loss) into a choice among the four DR (disaster recovery) strategies that prepare for a Region failure. The core judgment: "the four strategies are not a ranking from worse to better; they are an exchange between shorter RTO/RPO and the cost and complexity you keep paying in normal times. On the exam, choose the cheapest, simplest strategy among those that meet the required RTO/RPO." Do not forget that the faster the strategy, the more the secondary Region is billed even on days when nothing has failed.

## 0. Review: connecting to Day 1, "RTO/RPO and backup design" (10 min)

- On Day 1 you worked backward from RPO to backup frequency, from detection delay to retention period, and from RTO to restore speed and measurement. Today's four DR strategies apply those numbers to "if a whole Region becomes unusable, how does the business resume in the other Region?" At the end of today, confirm where yesterday's worked scenario (the order app, RPO 1 hour and RTO 4 hours) lands among the four strategies.
- Backups and DR are not substitutes for each other. DR is the mechanism for "keep the business running, or resume it quickly, even through a Region failure," and replication also replicates deletion, corruption, and encryption to the secondary. Defense against ransomware and accidental deletion (immutable copies in another account, PITR, restore testing) is still separately required after choosing a DR strategy. Conversely, backups alone tend to make resumption after a Region failure slow, so a strict RTO requirement needs DR pre-positioning.
- Day 1's blast radius thinking works today as "the scope of the failure." Multi-AZ prepares for an AZ failure and does nothing for a Region failure. The wider the scope you prepare for — AZ → Region → account compromise — the higher the normal-time cost and operational complexity. How far to prepare is decided by the required RTO/RPO and the budget, not by "more is better."

## 1. Core decision framework (25 min)

### 1.1 The four DR strategies: what is running in the secondary Region

- The difference among the four strategies comes down to "in normal times, what is running in the secondary Region, and at failure time, what must you do?" Whether data replication runs continuously, whether the app layer is up, and whether it receives traffic decide both RTO and normal-time cost.
- **Backup & Restore**: the secondary holds only backups (snapshots, AMIs, IaC templates, configuration); neither the app nor the database is running. At failure time, you rebuild the infrastructure from IaC (CloudFormation, Terraform, and similar) and restore the data from backup. Normal-time cost is the cheapest, but RTO is the longest (hours or more, depending on measured rebuild plus restore), and RPO is exactly the backup interval. With daily backups, RPO is up to roughly 24 hours of data, and Day 1's backward calculation applies as-is.
- **Pilot Light**: data-layer replication runs continuously (for example, an Aurora Global Database secondary cluster, S3 CRR), and only the core minimal services are prepared in the secondary (the foundation such as networking, IAM, and DNS; the app layer is stopped or minimal). At failure time, you start and scale out the app layer, promote the database, and switch over. The image is keeping only a pilot light lit and turning the flame up when needed; because the data is already in the secondary, RTO/RPO shrink greatly compared with Backup & Restore. Normal-time cost is mainly the data replication and the minimal foundation.
- **Warm Standby**: the full stack, configured like production, runs continuously in the secondary at reduced capacity. Data replication also runs continuously and the app is (small but) running, so at failure time the work centers on scaling up and switching traffic, and RTO can shrink to minutes. In exchange, the secondary's compute, database, and networking are billed continuously, and deployments and configuration changes must keep being reflected into both Regions.
- **Multi-Site Active/Active**: both Regions receive production traffic in normal times and both read and write. If one Region goes down, shifting traffic to the other keeps the business running, so RTO approaches zero. But you take on the highest cost and complexity of the four strategies: conflicts in data written simultaneously in both Regions (what happens if the same order is updated in both?), consistency design, and full-capacity billing for both Regions. It is hard to establish unless the data layer supports multi-active operation (such as DynamoDB Global Tables).

| Strategy | What runs in the secondary in normal times | What you do at failure time | RTO/RPO guide | Normal-time cost |
|---|---|---|---|---|
| Backup & Restore | Only backups and IaC templates (app and database stopped) | Rebuild infrastructure + restore data | RTO hours or more, RPO = backup interval | Cheapest (storage-centered) |
| Pilot Light | Data replication + core minimal foundation (app layer stopped / minimal) | Start and scale out the app, promote the database, switch over | RTO tens of minutes to hours, RPO small depending on replication lag | Low to medium (replication + minimal foundation) |
| Warm Standby | Full stack running continuously at reduced capacity, data replication | Scale up + switch traffic | RTO minutes, RPO small depending on replication lag | Medium to high (the reduced always-on portion) |
| Multi-Site Active/Active | Full stack operating in both Regions, reading and writing in both | Shift traffic to the surviving Region | RTO near zero, RPO near zero (conflict design is a premise) | Highest (full billing in both Regions) |

- The exam selection procedure is fixed. (1) Narrow the strategies by the required RTO/RPO (drop those that cannot meet them). (2) Among the remainder, choose the cheapest and simplest. (3) If there are additional requirements such as "both Regions must accept writes simultaneously" or "no downtime even during a failure," you go up to Active/Active. Conversely, an option that picks Active/Active when an RTO of hours is acceptable meets the requirement but is dropped on cost. "Not the fastest strategy, but the cheapest one that meets the requirement" is the classic SAP pattern for the correct answer.

### 1.2 The data layer: replication mechanisms and the distinction from Multi-AZ

- In practice, DR's RPO is decided by the data layer's replication lag. The app layer can be rebuilt from IaC and container images, but data that was not replicated does not come back. Hold the representative mechanisms and their properties.

| Service | Multi-Region mechanism | Properties and cautions |
|---|---|---|
| Aurora Global Database | Replicates at the storage layer from the primary Region to secondary Regions | Replication lag is typically under one second. There are managed procedures for planned switchover and for promotion at failure time (failover), and RPO shrinks to the replication lag. The secondary is read-only by default, and even with write forwarding, writes are forwarded to the primary, so it does not become Active/Active with independent writes in both Regions |
| DynamoDB Global Tables | Bidirectional replication between tables in multiple Regions | Multi-active: reads and writes are possible in any Region. Conflicts are resolved by last-writer-wins, so the premise is that simultaneous updates to the same item are acceptable for the business (or that the key design avoids conflicts). It is eventually consistent |
| S3 Cross-Region Replication (CRR) | Asynchronously replicates objects to a bucket in another Region | It is asynchronous, so an RPO equal to the replication lag arises. Adding Replication Time Control (RTC) makes a design that replicates most objects within 15 minutes. Versioning is a prerequisite, and propagation of deletion and corruption, and immutability, are considered separately in Day 1's design (Object Lock and similar) |
| RDS cross-Region read replica | A read-only replica asynchronously replicated to another Region | At failure time, promote the replica to make it writable. There is data loss equal to the replication lag (RPO), and promotion needs a manual or automated procedure |
| ElastiCache Global Datastore | Places a Redis primary/secondary across Regions with asynchronous replication | DR for the cache layer; promote the secondary. Because a cache can often be rebuilt even if lost, depending on requirements there is also the judgment to skip replication and rebuild instead |

- **Multi-AZ ≠ multi-Region DR** is the most important distinction. RDS/Aurora Multi-AZ synchronously replicates to another AZ within the same Region and fails over automatically on an AZ or instance failure; it is a high availability (HA) mechanism and does nothing when the whole Region becomes unusable. An option saying "enabling Multi-AZ prepares us for a Region failure" is a wrong answer. Preparation for a Region failure is instead built from replication that crosses Regions, such as Aurora Global Database, cross-Region read replicas, DynamoDB Global Tables, and S3 CRR.
- Also hold how to read RPO. Because replication is asynchronous, RPO never becomes zero; "you may lose the replication lag's worth." If the requirement is "RPO near zero," candidates are Aurora Global Database, whose replication lag is typically under one second, and multi-active DynamoDB Global Tables, while daily snapshots and high-lag replication are dropped. If the requirement is "RPO 1 hour," backup intervals finer than one hour or mechanisms with sufficiently small replication lag can meet it, so cheaper strategies remain.

### 1.3 Traffic switchover: Route 53, ARC, Global Accelerator, and CloudFront

- Even if the data is in the secondary, the business does not resume unless user traffic points at the secondary. Choose the switchover mechanism by its degree of automation and by DNS constraints.
- **Route 53 health checks + failover routing**: the DNS-based standard — monitor the primary endpoint with a health check and switch to the secondary record when an abnormality is detected. Two cautions. (1) Failover routing alone does not switch automatically; it switches on failure detection **only when combined with health checks**. (2) DNS is affected by TTL and client-side caching, so it takes time for the switchover to reach all users. Keeping TTL short is a premise of switchover speed.
- **Application Recovery Controller (ARC)**: a mechanism that governs multi-Region / multi-AZ recovery. **Readiness checks** continuously confirm "is the secondary truly in a switchable state (capacity, configuration, replication state)?" and **routing controls**, explicit on/off switches, control where traffic points. It suits designs where, rather than leaving everything to automatic health-check judgment, "the switchover decision and execution are performed reliably, with readiness confirmed, by people (or automation)." It becomes a candidate when you want to avoid a mistaken automatic failover or to govern the switchover procedure.
- **Global Accelerator**: static Anycast IP addresses form the entry point, and traffic is distributed over the AWS network to endpoints in healthy Regions. Because it does not depend on DNS TTL or client caching, switchover is fast and reliable, and it suits TCP/UDP apps and requirements needing fixed IPs. Traffic dials also control the ratio between Regions, so it can be used for how Active/Active traffic is shifted and for gradually returning traffic at failback.
- **CloudFront origin failover**: a CDN-layer mechanism — define primary and secondary origins in an origin group, and when the primary returns errors such as 5xx, switch requests to the secondary. It works for static content and read-centered delivery, but it is not DR for the whole app itself (writes, database promotion, state consistency). An option that treats CloudFront alone as "multi-Region DR is complete" has mistaken the scope.

### 1.4 Failback, conflicts, testing, automation, and cost traps

- DR is only DR once **failback (the way back)** is also designed. When the failed Region recovers, how do you re-synchronize the data in which direction, and in what order do you return traffic? The key points are not losing writes accepted in the secondary during failover, and not letting both Regions accept writes simultaneously during the return, creating conflicts. Mechanisms with managed switchover/failback procedures, such as Aurora Global Database's planned switchover, lower this operational burden.
- **Split-brain and conflicts**: in Active/Active, or when switchover judgment errs and both Regions conclude "I am the primary," writes to the same data proceed on both sides and produce conflicts that cannot be merged afterwards. DynamoDB Global Tables' last-writer-wins mechanically resolves conflicts as "last one wins," in exchange for accepting that the earlier update disappears. For data where simultaneous updates cannot be lost, such as orders and balances, the premise is either concentrating writes in one Region (Active/Passive) or a key design and business design that avoid conflicts. An option saying "with Active/Active, consistency problems disappear" is a wrong answer.
- **Testing**: until actually tried, a switchover procedure is an unverified hypothesis. Periodically perform planned switchover (a switchover exercise in normal times) and failover exercises that assume a failure, and record the measured RTO and the measured RPO from replication lag and data loss. It is the same logic as Day 1's restore testing: "the secondary exists" and "switching over resumes the business" are different things. This weekend's DR exercise performs this measurement at small scale.
- **Automation**: the RTO of Backup & Restore and Pilot Light is decided by how automated the procedure is. Rebuild infrastructure from IaC (CloudFormation / Terraform), redeploy the app through CI/CD, and execute database promotion and traffic switchover with runbooks and automation scripts. Procedures with many manual steps collapse under incident stress and absent staff. Week 6's IaC, CI/CD, and operations automation take effect here as DR's RTO.
- **Cost traps**: (1) The secondary's always-on portion (Warm Standby / Active/Active compute and databases) is billed even in months with no failure. (2) Cross-Region data transfer (replication, backup copies, re-synchronization at failback) also costs money. (3) The operational cost of deploying, reflecting configuration, and testing in both Regions also stacks up. That is why the selection principle "the cheapest strategy that meets the requirement" connects directly to cost optimization (Domain 3).

### 1.5 Worked scenario: the order app (ECS + Aurora + S3), where the answer changes as requirements tighten

Premise: the order app (ECS on Fargate + ALB, Aurora, and S3 holding order data and attachments). Day 1's ransomware / accidental-deletion defense (immutable copies in another account, and similar) is assumed to exist separately; here we consider only preparation for a Region failure. Watch how the chosen strategy changes as the requirements tighten.

1. **Requirement A: RTO 4 hours, RPO 1 hour, cost-conscious**. First consider which strategies drop out. Backup & Restore with only daily backups has an RPO of up to roughly 24 hours and does not meet the requirement. Backup & Restore that copies backups at intervals finer than one hour to the secondary and rebuilds from IaC could meet it, if measurement shows it fits in four hours. Meanwhile, **Pilot Light** (replication lag typically under one second with Aurora Global Database, S3 CRR, and the ECS app layer stopped or minimal, started and scaled out at failure time) meets RPO with headroom and fits RTO within four hours more easily, since the work centers on app startup and switchover. Normal-time cost is the replication and minimal foundation, and there is no reason to pay Warm Standby's or Active/Active's always-on portion. So the answer for Requirement A is Backup & Restore if measurement backs it, or Pilot Light if you take headroom and certainty — in either case, lean to the "cheapest that meets the requirement" side.
2. **Requirement B: RTO minutes, RPO near zero**. Backup & Restore (rebuild + restore) and Pilot Light (waiting for app startup and scale-out) cannot reach an RTO of minutes. With **Warm Standby**, where the full stack runs reduced in the secondary, scale-up plus traffic switchover (Route 53 health checks + failover, or Global Accelerator) can resume in minutes, and promoting Aurora Global Database shrinks RPO to the replication lag. Normal-time always-on cost rises, but Requirement B is itself the reason to pay that cost.
3. **Requirement C: accept orders continuously in both Regions, with no downtime even if one Region fails**. Warm Standby is a strategy of "switching at failure time" and does not reach a no-downtime requirement. **Multi-Site Active/Active** is required, and the data layer must also change to a design writable in both Regions. The center of the design becomes whether the order data suits multi-active operation such as DynamoDB Global Tables, how to handle Aurora's single-writer premise, and how to accept or avoid conflicts from simultaneous updates to the same order. Cost is full billing in both Regions, justified only when there is an explicit requirement like Requirement C's no-downtime, both-sides-writing demand.

| Requirement | Chosen strategy | Reason |
|---|---|---|
| RTO 4 hours, RPO 1 hour, cost-conscious | Backup & Restore (if measurement fits) or Pilot Light | Daily backups drop out on RPO. Pilot Light, which runs replication, has RPO headroom and avoids paying the always-on portion |
| RTO minutes, RPO near zero | Warm Standby | Strategies that wait for app startup cannot reach the RTO. Reduced running + scale-up + switchover gives minutes, and RPO is the replication lag |
| Continuous writes in both Regions, no downtime | Multi-Site Active/Active | Strategies premised on switchover cannot be downtime-free. Take on conflict design and full billing in both Regions |
| Preparation not for a Region failure but for an AZ failure | Multi-AZ (separate from choosing a DR strategy) | Multi-AZ is high availability within the same Region and does not prepare for a Region failure |
| Preparation for accidental deletion and ransomware | Day 1's immutable copies, PITR, and restore testing (separate from DR) | Replication also replicates deletion and corruption. Data protection is separately required even after choosing a DR strategy |

## 2. Exam traps (10 min)

- "We enabled RDS/Aurora Multi-AZ, so we are prepared for a Region failure" → Multi-AZ is synchronous replication to another AZ within the same Region, high availability against AZ failures. A Region failure needs replication that crosses Regions, such as Aurora Global Database or a cross-Region read replica.
- "Pilot Light and Warm Standby are about the same thing" → Pilot Light is data replication plus a minimal foundation, with the app layer stopped or minimal, started and scaled out at failure time. Warm Standby runs the full stack continuously at reduced capacity, and at failure time the work centers on scale-up and switchover. This distinction is the difference in RTO and normal-time cost.
- "Choosing Multi-Site Active/Active for a requirement where an RTO of hours is acceptable" → It meets the requirement but wastefully pays full billing in both Regions and the complexity of conflict design. On the exam, the cheapest, simplest strategy that meets the requirement is the correct answer.
- "With Active/Active, data consistency is automatically maintained" → Writing simultaneously in both Regions creates conflicts. DynamoDB Global Tables is last-writer-wins, a design that accepts the earlier update disappearing. For data whose conflicts cannot be lost, the premise is concentrating writes or a conflict-free design.
- "Backup & Restore's RPO shortens if you restore faster" → Backup & Restore's RPO is the backup interval itself. Restore speed is an RTO matter; to shorten RPO, make the capture interval finer or move to replication (Pilot Light or above).
- "Setting Route 53 failover routing switches automatically at failure time" → Automatic switchover requires combination with health checks. Furthermore, because of DNS TTL and client caching, the switchover takes time to reach everyone. Shorten TTL, or consider an entry point that does not depend on DNS, such as Global Accelerator.
- "You can write in an Aurora Global Database secondary too, so it becomes Active/Active" → The secondary is read-only by default, and even with write forwarding, writes are forwarded to the primary. It does not become a design with independent writes in both Regions.
- "We prepared a secondary Region, so DR is complete" → DR is complete only including the failback procedure, switchover testing (measured RTO/RPO), and reflecting deployments into both Regions. An untested switchover is a bet whose outcome you learn on the day of the failure.

## 3. Mini-questions (15 min, answers below)

1. An order app (ECS + Aurora + S3) requires RTO 4 hours and RPO 1 hour for a Region failure, and normal-time cost should be kept as low as possible. Which design is most appropriate?
   - A. Backup & Restore: copy daily snapshots to the secondary Region, and at failure time rebuild from IaC and restore
   - B. Pilot Light: continuously replicate data with Aurora Global Database and S3 CRR, keep the secondary's app layer stopped or minimal, and at failure time start and scale it out and switch over
   - C. Multi-Site Active/Active: run the full stack continuously in both Regions and accept order reads and writes in both
   - D. Enable Aurora Multi-AZ and synchronously replicate to another AZ within the same Region
2. In a global order-acceptance system, both Regions must accept order writes in normal times, and acceptance must continue with no downtime even if one Region fails. Simultaneous updates to the same order are, by key design, not a business problem. Which design is most appropriate?
   - A. Warm Standby: run the full stack reduced in the secondary, and at failure time scale up and switch over
   - B. Multi-Site Active/Active: replicate tables bidirectionally with DynamoDB Global Tables, have the apps in both Regions accept reads and writes, and be able to shift traffic to a healthy Region
   - C. Set write forwarding on an Aurora Global Database secondary and write independently in both Regions
   - D. Backup & Restore: copy hourly backups to the secondary and restore at failure time
3. In the secondary Region, only data replication via Aurora Global Database and the foundation such as VPC, IAM, and DNS are prepared, and the ECS app layer is stopped. At failure time, the app layer is started and scaled out, the database is promoted, and traffic is switched over. Which strategy is this?
   - A. Backup & Restore
   - B. Pilot Light
   - C. Warm Standby
   - D. Multi-Site Active/Active

<details>
<summary>Answers and explanations</summary>

1. **B**. Pilot Light runs data replication continuously, so Aurora Global Database's replication lag (typically under one second) fits RPO 1 hour with headroom, and at failure time the work centers on app startup, scale-out, and switchover, fitting RTO 4 hours more easily. Normal-time cost is the replication and minimal foundation — the cheap side among strategies that meet the requirement. A's daily snapshots make RPO up to roughly 24 hours and do not meet the requirement. C meets the requirement but is an excessive strategy that takes on full billing in both Regions and conflict design, and is dropped under the cost-conscious requirement. D's Multi-AZ is high availability within the same Region and does not prepare for a Region failure.
2. **B**. "Accept writes continuously in both Regions, with no downtime even if one Region fails" is a Multi-Site Active/Active requirement, and the data layer must also be multi-active, writable in both Regions (DynamoDB Global Tables). Conflicts are resolved by last-writer-wins, which is why the premise that simultaneous updates are not a business problem is given. A's Warm Standby is a strategy of switching at failure time and cannot be downtime-free. C's write forwarding forwards writes to the secondary on to the primary and does not become a design with independent writes in both Regions. D waits for restore and reaches neither the RTO nor the RPO requirement.
3. **B**. Preparing only data replication and the core minimal foundation, with the app layer stopped and started and scaled out at failure time, is Pilot Light. A's Backup & Restore places only backups and templates in the secondary and does not run continuous data replication. C's Warm Standby runs the full stack continuously at reduced capacity. D's Multi-Site Active/Active has both Regions receiving traffic and reading and writing in normal times.

</details>

## 4. Reflection memo (remaining time)

- Summarize in three lines: (1) line up the four strategies by "what is running in the secondary" and state the exchange between RTO/RPO and normal-time cost, in one line. (2) The data layer (Aurora Global Database, DynamoDB Global Tables, S3 CRR, and the distinction from Multi-AZ), in one line. (3) Switchover (Route 53 health checks + failover, ARC, Global Accelerator, CloudFront origin failover) and failback and testing, in one line.
- Weakness memo: leave one line each for whichever of these you stumbled explaining — the Pilot Light vs. Warm Standby distinction, the Multi-AZ vs. multi-Region DR distinction, Active/Active conflicts (last-writer-wins), and where Aurora Global Database write forwarding fits.
- Connection to tomorrow: today you chose by strategy "how to prepare for a Region failure." Tomorrow's Day 3 is migration decision-making, moving to "how to move the current system to AWS (choosing a migration strategy)." Like today's strategy choice, it is a session of choosing by the exchange among requirements, cost, and risk.

## Related

- `week7-day1-rto-rpo-backup-design.md` — Week 7 Day 1: RTO/RPO and backup design (the foundation of today's numbers; the connection that DR and data protection are separate)
- `week7-kickoff.md` — Week 7 kickoff (the Day 2 specification, the weekend DR exercise, and the checkpoints)
- `week3-day4-aurora-rds.md` — Week 3: Aurora/RDS (the foundation of Multi-AZ, read replicas, and Global Database)
- `week3-day5-dynamodb-s3.md` — Week 3: DynamoDB/S3 (the foundation of Global Tables and S3 replication)
- `week6-day1-iac-decisions.md` — Week 6 Day 1: IaC decisions (the foundation that makes Backup & Restore / Pilot Light rebuilds fast)

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
