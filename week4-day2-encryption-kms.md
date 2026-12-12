<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第4週 Day 2（火 12/1）学習シート：暗号化と鍵管理（KMS）

所要：60分（復習5分＋キーポリシー・グラント15分＋エンベロープ暗号化・マルチリージョンキー・CloudHSM 10分＋サービス側の暗号化とシークレット管理10分＋ポスト量子暗号5分＋問題15分）。分野②（セキュリティ／コンプライアンス／ガバナンス）。第4週の2日目で、Day 1 の IAM の続き。「誰が使えるか」（Day 1）が決まったら、次は「鍵をどう守り、データをどう暗号化するか」になる。週末（12/5〜6）の KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出ハンズオンの中心テーマでもある。

## 0. 復習：Day 1 とのつなぎ（5分）

- Day 1 の要点は「許可は積集合」で、実効権限は IAM ポリシー ∩ SCP ∩ 権限境界だった。KMS でも同じ考え方が出る。鍵を使えるかどうかは、IAM ポリシーだけでは決まらない。**キーポリシーが鍵そのものの許可を決める**。
- S3 のバケットポリシーで別アカウントを許可しても、そのアカウント側の IAM ポリシーでも許可が要る、という話があった。KMS 暗号化 S3 ではさらに「KMS の許可」も要る。今日の Q1 は、まさにこの3層（バケットポリシー・IAM ポリシー・キーポリシー）の問題である。
- 今日のキーワードは「キーポリシー」「グラント」「エンベロープ暗号化」「マルチリージョンキー」「ポスト量子暗号（PQC）」。試験では「鍵の管理をどこに任せるか」「暗号化されていないリソースを作らせないにはどうするか」がよく出る。

## 1. KMS の鍵とキーポリシー、グラント：鍵の許可はキーポリシーが握る（15分）

KMS の鍵には3種類ある。まずこの区別を押さえる。

- **カスタマー管理キー（CMK）**：自分で作る鍵。キーポリシー、自動ローテーション、削除スケジュール、エイリアス、タグを自分で管理できる。試験で「KMS の鍵」といえば、ほぼこれを指す。
- **AWS 管理キー**：`aws/s3`、`aws/rds` のように、サービスごとに AWS が作る鍵。自分のアカウントにあり、CloudTrail で使用は見えるが、ローテーションやキーポリシーの変更はできない（年1回の自動ローテーションは AWS が行う）。
- **AWS 所有キー**：サービスが内部で使う鍵で、自分のアカウントには見えない。管理も監査もできない。CloudFront などの一部サービスで使われる。

**キーポリシーが最重要**。KMS の鍵は、IAM ポリシーだけでは使えない。鍵を使うには、キーポリシー側の許可が要る。

- 作成時の**既定のキーポリシー**は、アカウントのルートユーザーに `kms:*` を与え、「IAM ポリシーによる委任を許可する」という形になっている。これがあるからこそ、IAM ポリシーで各ユーザー／ロールに `kms:Encrypt` や `kms:Decrypt` を与える運用ができる。
- 逆に、キーポリシーで IAM ポリシーへの委任を許可していない場合、IAM ポリシーでいくら許可を書いても鍵は使えない。**「IAM で許可したのに使えない」トラブルの切り分けは、まずキーポリシーを見る**。週末ハンズオンの切り分け順（キーポリシー→IAM ポリシー→バケットポリシー）は、ここから来ている。
- キーポリシーには、鍵の管理者（`kms:Create*`、`kms:PutKeyPolicy` など）と、鍵の利用者（`kms:Encrypt`、`kms:Decrypt`、`kms:GenerateDataKey` など）を分けて書くのが定番。管理と利用を同じ人に渡さない、という最小権限の考え方である。
- クロスアカウントで鍵を使わせるときは、キーポリシーに相手アカウントのプリンシパル（ロールなど）を書き、相手側の IAM ポリシーでも許可する。S3 と同じく、**両方の許可が要る**。

**グラント（Grant）**：AWS のサービスに、一時的に鍵を使う権限を委任する仕組み。キーポリシーや IAM ポリシーを書き換えずに、サービスがユーザーに代わって鍵を使う。

- 向く場面：EC2 が EBS ボリュームを暗号化する、Auto Scaling が暗号化ボリュームを作る、といった「サービスが代わりに鍵を使う」場面。サービスが `CreateGrant` を呼び、グラントを作る。
- グラントの要素：**付与者（Grantor）**、**被付与者（Grantee、サービスなど）**、**操作（Operations、例：`Encrypt`、`Decrypt`、`GenerateDataKey`）**、**制約（Constraints、例：暗号化コンテキストの条件）**、**引退させるプリンシパル（Retiring Principal、グラントを廃止できる人）**。
- グラントは、キーポリシーや IAM ポリシーとは別経路の許可である。グラントがあると、その操作だけ、その被付与者だけが使える。**取り消すときは `RevokeGrant`（取り消し）、使い終わったら `RetireGrant`（引退）**。試験では「サービスに一時的に使わせたい」→ グラント、「恒久的にユーザーに使わせたい」→ キーポリシー／IAM ポリシー、という出方をする。
- 暗号化コンテキスト（Encryption Context）は、暗号化時に付けるキーと値のペアで、復号時にも同じものを提示しないと復号できない。CloudTrail にも記録されるため、「どの用途の暗号化か」を監査する手がかりになる。グラントの制約条件にも使える。

**鍵のライフサイクル**：鍵は、作成→有効→無効化→削除予定→削除、という流れをたどる。

- **無効化（Disable）**：鍵を一時的に使えなくする。暗号化されたデータは読めなくなるが、再有効化すればまた読める。トラブル時の緊急停止に使う。
- **削除（Schedule Key Deletion）**：削除はすぐには行われず、待機期間（7〜30日）の後に削除される。待機期間中ならキャンセルできる。**削除された鍵で暗号化されたデータは、永久に復号できない**。試験では「鍵を削除したらどうなるか」→「暗号化されたデータが読めなくなる」、という出方をする。
- **自動ローテーション**：対称 CMK は、既定で年1回、鍵マテリアルを自動でローテーションする。古い鍵マテリアルは残るため、古い暗号文は新しい鍵マテリアルで復号できる（復号は旧マテリアルで行われる）。ローテーションは「鍵を変える」ことであって、「暗号文を書き換える」ことではない。

## 2. エンベロープ暗号化とマルチリージョンキー、CloudHSM（10分）

**エンベロープ暗号化**：KMS がデータを直接暗号化するのではない。データそのものはデータキーで暗号化し、データキーを CMK で暗号化する、という二重構造である。

- 流れは次の通り。① KMS に `GenerateDataKey` を呼ぶと、**平文のデータキー**と、**CMK で暗号化されたデータキー**の2つが返る。② 平文のデータキーでデータを暗号化する。③ 平文のデータキーは使い終わったら破棄し、暗号化されたデータキーだけを暗号化されたデータと一緒に保存する。④ 復号するときは、KMS に `Decrypt` を呼んでデータキーを平文に戻し、そのデータキーでデータを復号する。
- 平文のデータキーを保存してはいけない、というのが要点。**平文のデータキーはメモリの中だけ**に置く。暗号化されたデータキーと暗号化されたデータを一緒に保存しても、CMK の許可がなければ復号できない。
- こうする理由は、KMS に毎回データを送らなくて済むからである。大きなデータを KMS に送って暗号化するのではなく、データキーを1回だけ KMS で扱い、データ本体はローカルで高速に暗号化する。S3、EBS、RDS などのサービス側の暗号化も、この仕組みで動いている。

**マルチリージョンキー（MRK）**：複数のリージョンに、同じ鍵マテリアルと鍵 ID を持つ鍵を作れる。暗号文を別リージョンに持っていっても、復号のために暗号文を書き換える必要がない。

- プライマリキーとレプリカキーは、**同じ鍵 ID と鍵マテリアル**を持つ。鍵 ARN はリージョンの部分だけが違う。鍵 ID が `mrk-` で始まるのが目印。
- ただし、**キーポリシー・グラント・エイリアス・タグ・有効／無効の状態は、リージョンごとに独立**で、同期されない。レプリカを作っただけでは、レプリカ側のキーポリシーは既定のものになり、グラントも別途作る必要がある。試験の落とし穴はここで、「鍵マテリアルは共有されるが、許可は共有されない」という出方をする。
- マルチリージョンキーは、作成時にシングルリージョンかマルチリージョンかを決め、後から変えることはできない。向く場面は、DynamoDB グローバルテーブルや S3 のクロスリージョンレプリケーションなど、暗号化されたデータをリージョン間で動かす場面である。
- 向かない場面：単に「DR のために別リージョンに鍵がほしい」だけなら、別々の CMK を作る方がシンプルなこともある。マルチリージョンキーは、暗号文の可搬性が必要なときに使う。

**CloudHSM**：専用のハードウェアセキュリティモジュール（HSM）を借りるサービス。KMS が AWS 管理の共有 HSM を使うのに対し、CloudHSM は**専有の HSM クラスター**を自分で管理する。

- FIPS 140-2 Level 3 準拠。鍵の生成・保管・使用を、自分の HSM の中で行う。KMS の CMK よりも、鍵に対する制御が強い。
- **カスタムキーストア**：KMS の CMK の裏側を CloudHSM にする仕組み。KMS の API で鍵を使いながら、鍵マテリアルは自分の CloudHSM に置く、という組み合わせである。
- 試験の見分け方：「鍵を自分で完全に管理したい」「HSM を専有したい」→ CloudHSM。「AWS のマネージドな鍵管理で十分」→ KMS。「KMS の使い勝手は残しつつ、鍵マテリアルを自分の HSM に置きたい」→ カスタムキーストア。

| 仕組み | 鍵の管理 | 向く場面 |
|---|---|---|
| KMS（CMK） | AWS 管理の HSM、KMS の API で管理 | ふつうの暗号化。S3・RDS・EBS などのサービス連携 |
| マルチリージョンキー | 同じ鍵マテリアルを複数リージョンに | 暗号化データをリージョン間で動かす（レプリケーション、グローバルテーブル） |
| CloudHSM | 専有 HSM、自分で管理 | 鍵を完全に自分で管理したい、コンプライアンスで専有 HSM が要る |
| カスタムキーストア | KMS の API＋CloudHSM の裏側 | KMS の使い勝手は残しつつ、鍵マテリアルを自分の HSM に置きたい |
| グラント | 一時的な委任 | サービスが代わりに鍵を使う（EC2／EBS、Auto Scaling など） |

## 3. サービス側の暗号化とシークレット管理（10分）

暗号化は、保存時（at rest）と転送時（in transit）の2つに分けて考える。KMS が担うのは、主に保存時の暗号化である。

**S3 の暗号化**

- **SSE-S3**：S3 が管理する鍵で暗号化する。AES-256。追加の KMS 許可は要らない。S3 の既定の暗号化は SSE-S3 である。
- **SSE-KMS**：自分で指定した CMK で暗号化する。KMS の許可（`kms:Encrypt`／`kms:Decrypt`）が要り、CloudTrail に鍵の使用が記録される。監査や、鍵ごとのアクセス制御が要るときに使う。バケットキー（S3 Bucket Keys）を有効にすると、KMS への呼び出し回数とコストが減る。
- **SSE-C**：自分で用意した鍵で暗号化する。リクエストのたびに鍵を提示しなければならず、S3 は鍵を保存しない。鍵の管理を完全に自分で行う場面で使う。
- **DSSE-KMS**：2層の暗号化（デュアルレイヤー）で、コンプライアンスで2層が求められるときに使う。
- 暗号化されていないオブジェクトの Put を止めたいときは、バケットポリシーで `s3:x-amz-server-side-encryption` の条件を使い、暗号化なしのリクエストを拒否する。週末ハンズオンの Config 検出（未暗号化バケットの検出）とセットで押さえる。

**RDS・EBS の暗号化**

- **RDS**：暗号化は、DB インスタンスの作成時に有効にする。**暗号化されていない既存のインスタンスを、後から暗号化に切り替えることはできない**。暗号化するには、スナップショットを取って暗号化コピーを作り、そこから復元する。暗号化したインスタンスのスナップショットや自動バックアップ、リードレプリカも暗号化される。暗号化したスナップショットを別アカウントと共有するときは、KMS の鍵も共有しなければならない。
- **EBS**：ボリュームとスナップショットを暗号化できる。アカウント・リージョンごとに「既定の暗号化」を有効にすると、新しいボリュームが自動で暗号化される。暗号化したボリュームから作ったスナップショットは暗号化され、別リージョンへのコピー時に別の CMK で再暗号化できる。
- 共通の要点は、「暗号化は作成時に決める」「後から変えるにはスナップショット経由」という2点である。試験では「既存の未暗号化 RDS を暗号化したい」→「スナップショットを暗号化コピーして復元する」、という出方をする。

**Secrets Manager と Systems Manager Parameter Store**：パスワードや API キーなどのシークレットを、コードに直書きせずに管理する仕組み。どちらも KMS で暗号化されるが、使い分けがある。

- **Secrets Manager**：DB の認証情報などのシークレットを管理する。**Lambda による自動ローテーション**が組み込みで使える。シークレットの値を取得するには `GetSecretValue` を呼ぶ。ローテーションが必要な認証情報にはこちらを使う。
- **Parameter Store（SecureString）**：設定値やパラメーターを階層（`/prod/db/password` など）で管理する。SecureString は KMS で暗号化される。**組み込みの自動ローテーションはない**。ローテーションが要らない設定値や、階層で整理したい設定にはこちらを使う。
- 試験の見分け方：「DB のパスワードを自動でローテーションしたい」→ Secrets Manager。「設定値を階層で管理したい、ローテーションは要らない」→ Parameter Store。

## 4. ポスト量子暗号（PQC）：C03 の新規範囲（5分）

量子コンピューターが実用化されると、今の公開鍵暗号（RSA、ECC）は破られる可能性がある。これがポスト量子暗号（PQC）の背景である。

- 脅威は「今すぐ」ではなく「今、盗み取っておいて、後で解く」ことにある。**Harvest Now, Decrypt Later（今、収穫して、後で解読する）**：今、暗号化された通信を記録しておき、量子コンピューターが使えるようになったら解読する、という攻撃である。だから、量子コンピューターが来る前から、対策を始める必要がある。
- 対称暗号（AES-256）とハッシュ（SHA-256）は、量子コンピューターでも比較的強いとされる。Grover のアルゴリズムで実効的な強度は半分になると言われるが、AES-256 なら十分な強度が残る。**危ないのは、RSA や ECC のような公開鍵暗号**で、Shor のアルゴリズムで破られる。
- NIST は 2024年8月に、PQC の標準を発表した。**FIPS 203 ML-KEM**（鍵カプセル化、鍵交換用）、**FIPS 204 ML-DSA**（デジタル署名用）、**FIPS 205 SLH-DSA**（デジタル署名用）である。ML-KEM は、以前の CRYSTALS-Kyber の標準化版である。
- AWS の対応は、まず転送路の暗号化（TLS）から進んでいる。KMS、ACM、Secrets Manager のエンドポイントは、**ハイブリッド PQC TLS（X25519MLKEM768）**に対応している。ハイブリッドとは、従来の楕円曲線（X25519）と、PQC の ML-KEM-768 を組み合わせる方法で、どちらか一方が破られても、もう一方が守る、という考え方である。ただし、サーバー側が対応していても、**クライアント側が ML-KEM を提示しなければ、ハイブリッドにはならない**。SDK やクライアントの更新が要る。
- さらに 2026年10月26日、KMS は **ML-KEM の鍵カプセル化**に対応した。ML-KEM-512／768／1024 の鍵ペアを作り、`Encapsulate`（共有シークレットと暗号文を生成）と `Decapsulate`（暗号文から共有シークレットを復元）という API で使える。ML-KEM の秘密鍵は、FIPS 140-3 Level 3 の HSM に保護される。対応リージョンは、KMS が使えるリージョンのうち、中東（UAE／バーレーン）と中国リージョンを除く。
- 試験での押さえ方は、細かい API よりも考え方である。① 脅威は Harvest Now, Decrypt Later、② 危ないのは公開鍵暗号、対称暗号は比較的強い、③ 移行はハイブリッドで、段階的に行う（Crypto-agility：暗号アルゴリズムを入れ替えられる設計にしておく）、④ どこで公開鍵暗号を使っているか、棚卸しをする、という4点である。ML-KEM の鍵カプセル化は「鍵交換」のためのもので、データを直接暗号化するものではない、という点にも注意する。

## 5. ミニ問題（15分、答えは下）

**Q1**：別アカウントの Lambda から、自アカウントの KMS で暗号化した S3 オブジェクトを読ませたい。キーポリシー・IAM ポリシー・バケットポリシーのどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。

**Q2**：既存の暗号化されていない RDS インスタンスを、暗号化されたものにしたい。どうすればよいか。あわせて、暗号化した S3 バケットに、暗号化されていないオブジェクトが Put されないようにするにはどうするか、説明せよ。

**Q3**：DB のパスワードを、コードに直書きせずに管理し、定期的に自動でローテーションしたい。Secrets Manager と Parameter Store のどちらを使うか。あわせて、量子コンピューターの脅威に対して、なぜ「今から」PQC の準備をするのか、Harvest Now, Decrypt Later の観点から説明せよ。

### 答え・解説

- **A1**：3か所すべてに書く。Day 1 の A1 と同じ3層である。① バケットポリシーで、別アカウントの Lambda 実行ロールをプリンシパルに書き、`s3:GetObject` を許可する。② Lambda 実行ロール側の IAM ポリシーでも、対象バケットへの `s3:GetObject` を許可する（別アカウントのプリンシパルには、リソース側とアイデンティティ側の両方の許可が要る）。③ KMS のキーポリシーで、別アカウントの Lambda 実行ロールに `kms:Decrypt` を許可する（KMS の鍵は、キーポリシーの許可がないと、IAM ポリシーだけでは使えない）。1か所だけでは、他の層で暗黙の拒否になり、読み取れない。暗号化した S3 を読むには「S3 の許可」と「KMS の許可」の両方が要る、というのが要点。週末ハンズオンの切り分け順（キーポリシー→IAM ポリシー→バケットポリシー）は、この3層に対応している。
- **A2**：暗号化されていない既存の RDS インスタンスを、後から暗号化に切り替えることはできない。スナップショットを取って暗号化コピーを作り、その暗号化スナップショットから新しいインスタンスを復元する。暗号化したインスタンスのスナップショットや自動バックアップ、リードレプリカも暗号化される。S3 側は、バケットポリシーで `s3:x-amz-server-side-encryption` の条件を使い、暗号化なしの Put を拒否する。予防（バケットポリシー）と検出（Config ルールで未暗号化バケットを検出）は、別の層である。週末ハンズオンでは、予防と検出の両方を確かめる。
- **A3**：Secrets Manager を使う。Lambda による自動ローテーションが組み込みで使えるからである。Parameter Store（SecureString）は、組み込みの自動ローテーションがなく、ローテーションが要らない設定値に向く。PQC の準備を「今から」するのは、Harvest Now, Decrypt Later のためである。今、暗号化された通信を記録しておき、量子コンピューターが使えるようになったら解読する、という攻撃がある。量子コンピューターが来てから対策を始めても、すでに記録された通信は守れない。だから、ハイブリッド PQC TLS のように、段階的に対策を始める必要がある。ML-KEM の鍵カプセル化は、鍵交換のためのもので、データを直接暗号化するものではない。

## 6. 振り返りメモ（残り時間）

- 今日の3行サマリーを自分の言葉で書く（例：「鍵の許可はキーポリシーが握る／暗号化は作成時に決める／PQC は今からハイブリッドで」）。
- 週末ハンズオンの検証項目を決める：「KMS の CMK で暗号化した S3 バケットを作り、最小権限の IAM ロールからのみ読み書きできることを確認する。キーポリシー→IAM ポリシー→バケットポリシーの順に切り分ける。Config ルールで未暗号化バケットを検出させる」。
- 片付け：ハンズオンで作ったリソースは、終わったら削除して Cost Explorer で確認する（予算アラートのシート参照）。鍵を削除すると、その鍵で暗号化したデータは永久に読めなくなるため、削除する鍵は間違えないこと。

## 関連

- 週次プラン：`week4-kickoff.md`（火 12/1 は暗号化と KMS、水 12/2 はネットワークセキュリティ、週末は KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出のハンズオン）
- Day 1 シート：`week4-day1-iam-deep-dive.md`（IAM の評価ロジック、フェデレーション、ABAC。Q1 は Day 1 の A1 と同じ3層の問題）
- Day 2 シート（第2週）：`week2-day2-scp-examples.md`（SCP の実例、暗号化なし S3 作成の拒否）
- 週末ハンズオン・ランブック：`week3-weekend-hands-on-runbook.md`（今週末 11/28〜29 のサーバーレスパイプライン・ハンズオン。今日の KMS の考え方は、その Lambda 実行ロールの最小権限にもつながる）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。診断テストの分野別スコアも未報告のため、既定順で進めている。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 4 Day 2 (Tue 12/1) Study Sheet: Encryption and Key Management (KMS)

Time required: 60 minutes (review 5 minutes + key policies and grants 15 minutes + envelope encryption, multi-Region keys, and CloudHSM 10 minutes + service-side encryption and secrets management 10 minutes + post-quantum cryptography 5 minutes + questions 15 minutes). Domain 2 (Security / Compliance / Governance). This is Day 2 of Week 4, following on from Day 1 on IAM. Once "who can use it" (Day 1) is settled, the next question is "how do we protect keys and encrypt data?" It is also the central theme of the weekend (12/5–6) hands-on exercise: KMS-encrypted S3 + a least-privilege IAM role + Config detection.

## 0. Review: Connecting to Day 1 (5 minutes)

- The key point from Day 1 was that "permissions are an intersection": effective permissions were IAM policy ∩ SCP ∩ permissions boundary. The same idea appears in KMS. Whether a key can be used is not decided by IAM policies alone. **The key policy decides the permissions on the key itself**.
- We discussed how even if an S3 bucket policy allows another account, that account's IAM policy must also allow it. With KMS-encrypted S3, "KMS permission" is required as well. Today's Q1 is exactly a problem about these three layers (bucket policy, IAM policy, and key policy).
- Today's keywords are "key policy," "grant," "envelope encryption," "multi-Region key," and "post-quantum cryptography (PQC)." On the exam, questions often ask "where should key management be delegated?" and "how do you prevent unencrypted resources from being created?"

## 1. KMS Keys, Key Policies, and Grants: The Key Policy Controls Key Permissions (15 minutes)

There are three types of KMS keys. Start by getting this distinction clear.

- **Customer managed key (CMK)**: A key you create yourself. You can manage its key policy, automatic rotation, deletion schedule, aliases, and tags yourself. When the exam says "KMS key," it almost always means this.
- **AWS managed key**: A key AWS creates for each service, such as `aws/s3` or `aws/rds`. It lives in your account and its use is visible in CloudTrail, but you cannot change its rotation or key policy (AWS performs automatic rotation once a year).
- **AWS owned key**: A key a service uses internally that is not visible in your account. You can neither manage nor audit it. It is used by some services, such as CloudFront.

**The key policy is the most important thing**. A KMS key cannot be used with IAM policies alone. Using a key requires permission on the key policy side.

- The **default key policy** at creation gives the account root user `kms:*` and "allows delegation through IAM policies." It is precisely because of this that you can operate by granting `kms:Encrypt` and `kms:Decrypt` to individual users/roles through IAM policies.
- Conversely, if the key policy does not allow delegation to IAM policies, no amount of permission written in an IAM policy will let you use the key. **When troubleshooting "I allowed it in IAM but it still doesn't work," look at the key policy first**. The troubleshooting order for the weekend hands-on (key policy → IAM policy → bucket policy) comes from this.
- In a key policy, the standard practice is to write key administrators (`kms:Create*`, `kms:PutKeyPolicy`, etc.) separately from key users (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`, etc.). This is the least-privilege idea of not giving management and use to the same person.
- When letting another account use a key cross-account, write the other account's principal (such as a role) in the key policy, and also allow it in that account's IAM policy. Just as with S3, **both permissions are required**.

**Grant**: A mechanism for temporarily delegating permission to use a key to an AWS service. Without rewriting key policies or IAM policies, a service uses the key on behalf of a user.

- Suitable situations: "a service uses the key on your behalf," such as EC2 encrypting an EBS volume or Auto Scaling creating encrypted volumes. The service calls `CreateGrant` to create a grant.
- Elements of a grant: **Grantor**, **Grantee (such as a service)**, **Operations (e.g., `Encrypt`, `Decrypt`, `GenerateDataKey`)**, **Constraints (e.g., encryption context conditions)**, and **Retiring Principal (the person who can retire the grant)**.
- A grant is a permission path separate from key policies and IAM policies. With a grant, only that operation can be used, and only by that grantee. **To revoke it, use `RevokeGrant` (revoke); when finished using it, use `RetireGrant` (retire)**. On the exam, this appears as: "want to let a service use it temporarily" → grant; "want to let a user use it permanently" → key policy / IAM policy.
- An encryption context is a key-value pair attached at encryption time, and decryption is impossible unless the same one is presented at decryption time. It is also recorded in CloudTrail, so it serves as a clue for auditing "what purpose was this encryption for?" It can also be used as a grant constraint condition.

**Key lifecycle**: A key follows the flow: creation → enabled → disabled → scheduled for deletion → deleted.

- **Disable**: Temporarily makes the key unusable. Encrypted data becomes unreadable, but re-enabling the key makes it readable again. Use this as an emergency stop when something goes wrong.
- **Deletion (Schedule Key Deletion)**: Deletion does not happen immediately; the key is deleted after a waiting period (7–30 days). It can be canceled during the waiting period. **Data encrypted with a deleted key can never be decrypted again**. On the exam, this appears as: "what happens if you delete the key?" → "the encrypted data becomes unreadable."
- **Automatic rotation**: For symmetric CMKs, the key material is automatically rotated once a year by default. The old key material remains, so old ciphertext can still be decrypted (decryption is performed with the old material). Rotation means "changing the key," not "rewriting the ciphertext."

## 2. Envelope Encryption, Multi-Region Keys, and CloudHSM (10 minutes)

**Envelope encryption**: KMS does not encrypt data directly. It is a two-layer structure: the data itself is encrypted with a data key, and the data key is encrypted with the CMK.

- The flow is as follows. ① Calling `GenerateDataKey` on KMS returns two things: a **plaintext data key** and a **data key encrypted with the CMK**. ② Encrypt the data with the plaintext data key. ③ Once finished, discard the plaintext data key, and store only the encrypted data key together with the encrypted data. ④ When decrypting, call `Decrypt` on KMS to restore the data key to plaintext, then decrypt the data with that data key.
- The key point is that you must never store the plaintext data key. **The plaintext data key stays only in memory**. Even if the encrypted data key and the encrypted data are stored together, they cannot be decrypted without permission for the CMK.
- The reason for doing this is that you do not have to send data to KMS every time. Rather than sending large data to KMS to encrypt it, you handle the data key with KMS just once and encrypt the data itself locally at high speed. Service-side encryption in S3, EBS, RDS, and so on also works with this mechanism.

**Multi-Region key (MRK)**: You can create keys in multiple Regions that have the same key material and key ID. Even if you take ciphertext to another Region, there is no need to rewrite the ciphertext in order to decrypt it.

- The primary key and replica keys have the **same key ID and key material**. Their key ARNs differ only in the Region portion. A key ID starting with `mrk-` is the telltale sign.
- However, **key policies, grants, aliases, tags, and enabled/disabled state are independent per Region** and are not synchronized. Merely creating a replica leaves the replica's key policy as the default one, and grants must be created separately. This is the exam trap: "key material is shared, but permissions are not shared."
- Whether a multi-Region key is single-Region or multi-Region is decided at creation and cannot be changed later. Suitable situations are moving encrypted data between Regions, such as DynamoDB global tables and S3 Cross-Region Replication.
- Unsuitable situations: if you simply "want a key in another Region for DR," creating separate CMKs may be simpler. Use multi-Region keys when portability of ciphertext is needed.

**CloudHSM**: A service for renting a dedicated hardware security module (HSM). Whereas KMS uses AWS-managed shared HSMs, CloudHSM lets you manage your own **dedicated HSM cluster**.

- Compliant with FIPS 140-2 Level 3. Key generation, storage, and use all happen inside your own HSM. You have stronger control over keys than with a KMS CMK.
- **Custom key store**: A mechanism that puts CloudHSM behind a KMS CMK. It is a combination where you use the key through the KMS API while the key material sits in your own CloudHSM.
- How to tell them apart on the exam: "want to manage keys completely myself" / "want a dedicated HSM" → CloudHSM. "AWS-managed key management is enough" → KMS. "Want to keep the convenience of KMS while putting key material in my own HSM" → custom key store.

| Mechanism | Key management | Suitable situations |
|---|---|---|
| KMS (CMK) | AWS-managed HSM, managed via the KMS API | Ordinary encryption. Service integration with S3, RDS, EBS, etc. |
| Multi-Region key | Same key material across multiple Regions | Moving encrypted data between Regions (replication, global tables) |
| CloudHSM | Dedicated HSM, managed by yourself | Want to manage keys completely yourself; compliance requires a dedicated HSM |
| Custom key store | KMS API + CloudHSM behind it | Want to keep the convenience of KMS while putting key material in your own HSM |
| Grant | Temporary delegation | A service uses the key on your behalf (EC2/EBS, Auto Scaling, etc.) |

## 3. Service-Side Encryption and Secrets Management (10 minutes)

Think of encryption in two categories: at rest and in transit. What KMS handles is mainly encryption at rest.

**S3 encryption**

- **SSE-S3**: Encrypts with a key managed by S3. AES-256. No additional KMS permission is needed. S3's default encryption is SSE-S3.
- **SSE-KMS**: Encrypts with a CMK you specify. KMS permission (`kms:Encrypt` / `kms:Decrypt`) is required, and key usage is recorded in CloudTrail. Use it when you need auditing or per-key access control. Enabling S3 Bucket Keys reduces the number of calls to KMS and the cost.
- **SSE-C**: Encrypts with a key you provide yourself. You must present the key with every request, and S3 does not store the key. Use it when you manage keys completely yourself.
- **DSSE-KMS**: Two-layer encryption (dual-layer), used when compliance requires two layers.
- When you want to stop Puts of unencrypted objects, use the `s3:x-amz-server-side-encryption` condition in the bucket policy to deny requests without encryption. Learn this together with the Config detection in the weekend hands-on (detecting unencrypted buckets).

**RDS and EBS encryption**

- **RDS**: Encryption is enabled when the DB instance is created. **An existing unencrypted instance cannot be switched to encrypted later**. To encrypt it, take a snapshot, create an encrypted copy, and restore from that. Snapshots, automated backups, and read replicas of an encrypted instance are also encrypted. When sharing an encrypted snapshot with another account, you must also share the KMS key.
- **EBS**: Volumes and snapshots can be encrypted. Enabling "default encryption" per account and Region makes new volumes encrypted automatically. Snapshots created from an encrypted volume are encrypted, and when copying to another Region you can re-encrypt with a different CMK.
- The common key points are two: "encryption is decided at creation time" and "changing it later goes through a snapshot." On the exam, this appears as: "want to encrypt an existing unencrypted RDS" → "make an encrypted copy of a snapshot and restore from it."

**Secrets Manager and Systems Manager Parameter Store**: Mechanisms for managing secrets such as passwords and API keys without hardcoding them in code. Both are encrypted with KMS, but they have different uses.

- **Secrets Manager**: Manages secrets such as DB credentials. **Automatic rotation using Lambda** is built in. To retrieve a secret value, call `GetSecretValue`. Use this for credentials that need rotation.
- **Parameter Store (SecureString)**: Manages configuration values and parameters in a hierarchy (such as `/prod/db/password`). SecureString is encrypted with KMS. **There is no built-in automatic rotation**. Use this for configuration values that do not need rotation, or settings you want to organize hierarchically.
- How to tell them apart on the exam: "want to automatically rotate a DB password" → Secrets Manager. "Want to manage configuration values hierarchically; no rotation needed" → Parameter Store.

## 4. Post-Quantum Cryptography (PQC): New Scope in C03 (5 minutes)

Once quantum computers become practical, today's public-key cryptography (RSA, ECC) may be broken. This is the background to post-quantum cryptography (PQC).

- The threat is not "right now" but "steal it now, decrypt it later." **Harvest Now, Decrypt Later**: an attack in which encrypted communications are recorded now and decrypted once quantum computers become usable. That is why countermeasures need to start before quantum computers arrive.
- Symmetric cryptography (AES-256) and hashing (SHA-256) are considered relatively strong even against quantum computers. Grover's algorithm is said to halve the effective strength, but AES-256 still retains sufficient strength. **What is at risk is public-key cryptography such as RSA and ECC**, which Shor's algorithm breaks.
- In August 2024, NIST published the PQC standards: **FIPS 203 ML-KEM** (key encapsulation, for key exchange), **FIPS 204 ML-DSA** (for digital signatures), and **FIPS 205 SLH-DSA** (for digital signatures). ML-KEM is the standardized version of the former CRYSTALS-Kyber.
- AWS's response is progressing first in transport encryption (TLS). The endpoints of KMS, ACM, and Secrets Manager support **hybrid PQC TLS (X25519MLKEM768)**. Hybrid means combining the conventional elliptic curve (X25519) with PQC ML-KEM-768, so that even if one is broken, the other still protects you. However, even if the server side supports it, **if the client side does not present ML-KEM, it does not become hybrid**. SDKs and clients need to be updated.
- Furthermore, on October 26, 2026, KMS added support for **ML-KEM key encapsulation**. You can create ML-KEM-512/768/1024 key pairs and use them through the `Encapsulate` (generates a shared secret and ciphertext) and `Decapsulate` (recovers the shared secret from the ciphertext) APIs. ML-KEM private keys are protected by FIPS 140-3 Level 3 HSMs. Supported Regions are all Regions where KMS is available, except the Middle East (UAE/Bahrain) and China Regions.
- For the exam, grasp the concepts rather than the detailed APIs. The four points are: ① the threat is Harvest Now, Decrypt Later; ② what is at risk is public-key cryptography, while symmetric cryptography is relatively strong; ③ migration is done gradually with hybrid approaches (crypto-agility: design so that cryptographic algorithms can be swapped out); and ④ take an inventory of where public-key cryptography is used. Also note that ML-KEM key encapsulation is for "key exchange," not for encrypting data directly.

## 5. Mini Questions (15 minutes, answers below)

**Q1**: You want a Lambda function in another account to read S3 objects encrypted with KMS in your own account. Explain what to write where in the key policy, IAM policy, and bucket policy, together with why writing in only one place is not enough.

**Q2**: You want to turn an existing unencrypted RDS instance into an encrypted one. What should you do? Also explain how to prevent unencrypted objects from being Put into an encrypted S3 bucket.

**Q3**: You want to manage a DB password without hardcoding it in code, and rotate it automatically on a regular basis. Which do you use, Secrets Manager or Parameter Store? Also explain, from the Harvest Now, Decrypt Later perspective, why PQC preparations are made "starting now" against the quantum computer threat.

### Answers and Explanations

- **A1**: Write in all three places. This is the same three layers as Day 1's A1. ① In the bucket policy, write the other account's Lambda execution role as the principal and allow `s3:GetObject`. ② In the IAM policy on the Lambda execution role side, also allow `s3:GetObject` on the target bucket (a principal in another account needs permission on both the resource side and the identity side). ③ In the KMS key policy, allow `kms:Decrypt` for the other account's Lambda execution role (a KMS key cannot be used with IAM policies alone unless the key policy allows it). With only one place written, the other layers implicitly deny, and the object cannot be read. The key point is that reading encrypted S3 requires both "S3 permission" and "KMS permission." The troubleshooting order for the weekend hands-on (key policy → IAM policy → bucket policy) corresponds to these three layers.
- **A2**: An existing unencrypted RDS instance cannot be switched to encrypted later. Take a snapshot, create an encrypted copy, and restore a new instance from that encrypted snapshot. Snapshots, automated backups, and read replicas of an encrypted instance are also encrypted. On the S3 side, use the `s3:x-amz-server-side-encryption` condition in the bucket policy to deny Puts without encryption. Prevention (bucket policy) and detection (detecting unencrypted buckets with a Config rule) are different layers. In the weekend hands-on, you will verify both prevention and detection.
- **A3**: Use Secrets Manager, because automatic rotation using Lambda is built in. Parameter Store (SecureString) has no built-in automatic rotation and suits configuration values that do not need rotation. PQC preparations are made "starting now" because of Harvest Now, Decrypt Later. There is an attack in which encrypted communications are recorded now and decrypted once quantum computers become usable. Even if you start countermeasures after quantum computers arrive, communications that have already been recorded cannot be protected. That is why countermeasures need to begin gradually, as with hybrid PQC TLS. ML-KEM key encapsulation is for key exchange, not for encrypting data directly.

## 6. Reflection Notes (remaining time)

- Write today's three-line summary in your own words (e.g., "the key policy controls key permissions / encryption is decided at creation time / PQC starts now, with hybrid").
- Decide the verification items for the weekend hands-on: "Create an S3 bucket encrypted with a KMS CMK and confirm that only a least-privilege IAM role can read and write it. Troubleshoot in the order: key policy → IAM policy → bucket policy. Have a Config rule detect an unencrypted bucket."
- Cleanup: delete the resources created in the hands-on when finished and confirm in Cost Explorer (see the budget alert sheet). If you delete a key, data encrypted with that key becomes permanently unreadable, so be careful not to delete the wrong key.

## Related

- Weekly plan: `week4-kickoff.md` (Tue 12/1 is encryption and KMS, Wed 12/2 is network security, and the weekend is the KMS-encrypted S3 + least-privilege IAM role + Config detection hands-on)
- Day 1 sheet: `week4-day1-iam-deep-dive.md` (IAM evaluation logic, federation, ABAC. Q1 is the same three-layer problem as Day 1's A1)
- Day 2 sheet (Week 2): `week2-day2-scp-examples.md` (SCP examples, denying creation of unencrypted S3)
- Weekend hands-on runbook: `week3-weekend-hands-on-runbook.md` (this weekend 11/28–29 serverless pipeline hands-on. Today's KMS concepts also connect to the least privilege of that Lambda execution role)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide at booking time). Exam fee 300 USD; the SAA 50% voucher expiry date has not been reported. Diagnostic test scores by domain have also not been reported, so we are proceeding in the default order.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
