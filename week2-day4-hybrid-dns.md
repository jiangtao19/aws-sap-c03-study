<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第2週 Day 4（金 11/20）学習シート：ハイブリッド接続と DNS 設計

所要：60分（復習10分＋ハイブリッド接続20分＋DNS・Route 53 Resolver 15分＋問題15分）。分野①（アーキテクチャ設計と実装）。週末ハンズオン（土：SCP、日：VPC 2つ＋VPC Lattice）の準備にもなる。

## 0. 復習：今週のつながり（10分）

- Organizations／SCP は「組織全体のガードレール」。ハイブリッド接続や DNS の設計も、どのアカウント・どのリージョンで何を許可するかが SCP と絡む（例：リージョン制限 SCP が DX ゲートウェイ経由の操作に影響しないか、ではなく「そのリージョンでのリソース作成」そのものを縛る点に注意）。
- VPC Lattice は L7・サービス単位で、CIDR の重なりが問題にならない。今日のハイブリッド接続は L3 の話で、CIDR の重なりは**許されない**。この対比が試験の分かれ目。
- 水曜の基礎：セキュリティグループはインスタンス単位、NACL はサブネット単位。オンプレミスとつなぐときも、VPC 側の最後の関門は同じ SG／NACL。

## 1. ハイブリッド接続：Direct Connect と Site-to-Site VPN（20分）

オンプレミスと VPC をつなぐ2つの柱。試験では「要件→どちらか／両方か」を選ばせる。

### Direct Connect（DX）

- 専用線で、インターネットを通らないプライベート接続。速度は 1／10／100 Gbps。DX ロケーションで AWS と物理的につなぐ。
- 接続形態：**専用接続**（自分で 1／10／100 Gbps を引く）と**ホスト型接続**（パートナー経由、50 Mbps〜10 Gbps）。
- VIF（仮想インターフェース）の3種：
  - **プライベート VIF**：VPC へ。1つの VIF は1つの VPC（または DX ゲートウェイ経由で複数 VPC）に接続。
  - **パブリック VIF**：S3 などのパブリック AWS サービスへ。
  - **トランジット VIF**：Transit Gateway へ。DX ゲートウェイ経由で複数リージョンの Transit Gateway につなげる。
- **DX ゲートウェイ**：1つの DX 接続を複数リージョンの VPC／Transit Gateway と共有する中継点。リージョンをまたぐときの合図。
- BGP で経路交換。BFD を有効化すると障害検出が速くなる。
- SLA：単一接続で 99.9%。2本の DX（別ロケーション推奨）で 99.99%。試験で「99.99% が必要」なら冗長化が必須。

### Site-to-Site VPN

- インターネット上の IPsec VPN。カスタマーゲートウェイ（CGW、オンプレ側）と仮想プライベートゲートウェイ（VGW、VPC 側）または Transit Gateway のあいだにトンネルを張る。
- 1トンネルあたり最大 1.25 Gbps。トンネルは2本作られ、片方が障害でももう片方で継続（アクティブ／スタンバイではなく、両方使える設計にするのが定石）。
- ルーティングは BGP または静的。BGP のほうがフェイルオーバーが自動。
- **アクセラレーテッド VPN**：Global Accelerator のエッジ経由でトンネルを張り、遠距離の遅延・ジッタを改善する。

### 使い分けと組み合わせ

| 要件 | 選ぶもの |
|---|---|
| 安定した帯域・低遅延・一貫したスループットが必要 | Direct Connect |
| すぐに・安く・小規模につなぎたい | Site-to-Site VPN |
| DX のバックアップが要る（99.99%） | DX ＋ VPN を併用し、BGP で DX を優先、VPN を待機に |
| 複数 VPC・複数リージョンを1つのハブで集約 | Transit Gateway ＋（トランジット VIF または VPN） |
| DX の上で暗号化もしたい | DX 上のプライベート IP VPN（IPsec over DX）、または MACsec（専用接続 10／100 Gbps） |

- 落とし穴：DX は**デフォルトで暗号化されない**（専用線＝プライベートだが、暗号化は別）。「DX だけでは暗号化されない」は頻出のひっかけ。
- VPN を DX のバックアップにする場合、BGP の AS パスプリペンドやローカルプリファレンスで DX 経由を優先させる。経路が両方見えていると、意図せず VPN 経由になることがある。

## 2. DNS 設計：Route 53 と Resolver（15分）

ハイブリッド環境の DNS は「VPC 内の名前解決」と「オンプレとの相互解決」の2段構え。

### VPC 内の DNS

- VPC の DNS サーバは、VPC の CIDR のベースアドレス＋2（例：`10.0.0.2`）。`enableDnsHostnames` と `enableDnsSupport` が有効なら、EC2 にパブリック／プライベート DNS ホスト名が付く。
- **プライベートホストゾーン**（Route 53）：VPC 内だけに公開するゾーン。同じ名前をパブリックゾーンと分け持つ**スプリットホライズン DNS**（例：`corp.example.com` を社内用と社外用で別レコードにする）が試験でよく出る。
- プライベートホストゾーンは複数 VPC に関連付けできる（同じリージョンの VPC、または別リージョンも可）。

### Route 53 Resolver（オンプレとの相互解決）

- **インバウンドエンドポイント**：オンプレの DNS サーバから、VPC 内の名前（プライベートホストゾーンや EC2 のプライベート DNS）を引けるようにする。オンプレ側がこのエンドポイントの IP を条件付きフォワーダーに指定する。
- **アウトバウンドエンドポイント**：VPC 内から、オンプレのドメイン（例：`corp.example.com`）をオンプレの DNS サーバに問い合わせる。**フォワーディングルール**（対象ドメイン＋転送先 DNS サーバの IP）を作り、VPC に関連付ける。
- ルールは RAM で別アカウントと共有できる。Organizations 内の複数 VPC に同じルールを配る設計が問われる。
- エンドポイントは最低2つの AZ に置く（高可用性）。試験で「1つの AZ だけ」は減点ポイント。
- 覚え方：**インバウンド＝外から中へ**（オンプレが VPC の名前を引く）、**アウトバウンド＝中から外へ**（VPC がオンプレの名前を引く）。

### 試験の見分け方

- 「オンプレの DNS サーバが VPC のプライベートゾーンを引けない」→ インバウンドエンドポイント＋条件付きフォワーダー。
- 「VPC からオンプレのドメインが引けない」→ アウトバウンドエンドポイント＋フォワーディングルール。
- 「同じドメインを社内と社外で別 IP にしたい」→ スプリットホライズン DNS（パブリックゾーン＋プライベートホストゾーン）。
- 「複数 VPC・複数アカウントで同じ DNS ルールを使いたい」→ Resolver ルールを RAM で共有。

## 3. ミニ問題（15分、答えは下）

**Q1**：オンプレミスのデータセンターと東京リージョンの VPC をつなぎ、夜間のバッチで毎回 5 Gbps の安定した転送が必要。加えて可用性 99.99% が要件。構成を答えよ。VPN だけではなぜ不十分か。

**Q2**：オンプレの DNS サーバ（`10.1.0.53`）が、VPC 内の `db.corp.example.com`（プライベートホストゾーン）を引けるようにしたい。何を作り、オンプレ側で何を設定するか。逆に VPC 内から `corp.example.com` をオンプレの DNS で引きたい場合は何が要るか。

**Q3**：DX を1本だけ引き、暗号化が要件に入った。「DX は専用線だから暗号化されている」と言う同僚の指摘は正しいか。正しくない場合、暗号化を満たす選択肢を2つ挙げよ。

### 答え・解説

- **A1**：Direct Connect を2本（別ロケーション推奨）引き、プライベート VIF で VPC に接続。99.99% は DX 単体では 99.9% しか出ないため、2本化が必須。VPN だけでは、1トンネル 1.25 Gbps の上限があり 5 Gbps の安定転送を満たせず、インターネット経由で遅延・帯域も保証されない。VPN は DX のバックアップとして併用するのが筋。
- **A2**：Route 53 Resolver の**インバウンドエンドポイント**を VPC に作り、オンプレの DNS サーバに条件付きフォワーダー（`corp.example.com` → インバウンドエンドポイントの IP）を設定する。逆方向は**アウトバウンドエンドポイント**＋フォワーディングルール（`corp.example.com` → `10.1.0.53`）を VPC に関連付ける。両方向でエンドポイントの種類が違う点が試験のポイント。
- **A3**：正しくない。DX はインターネットを通らないプライベート接続だが、デフォルトでは暗号化されない。選択肢は（1）DX 上のプライベート IP VPN（IPsec over DX）、（2）専用接続 10／100 Gbps での MACsec 暗号化。どちらも「DX＋暗号化の層を足す」考え方。

## 4. 週末ハンズオンの準備（残り時間）

- **土曜（SCP）の確認項目**：テスト用 OU を作り、「暗号化なし S3 作成を拒否」する SCP を付ける。拒否されることをコンソールで確認し、拒否されなかった場合は SCP の適用先（OU／アカウント）と IAM ポリシーの許可範囲を Day 2 シートで見直す。予算アラートが有効かも、始める前に確認（`week1-hands-on-budget-setup.md`）。
- **日曜（Lattice）の確認項目**：VPC を2つ作り、サービスネットワークに関連付けて DNS 名で疎通確認。認証はまず `NONE`、余力があれば `AWS_IAM` に切り替える。片付けはサービス、サービスネットワーク、VPC 2つを削除し、予算アラートのチェックリストで確認する。
- **今週の3行サマリー**を自分の言葉で書く（例：「DX は専用線・暗号化なしが既定／VPN は 1.25 Gbps・2トンネル／Resolver はインバウンド＝外から中、アウトバウンド＝中から外」）。

## 関連

- 週次プラン：`week2-kickoff.md`（金 11/20 はハイブリッド接続と DNS 設計、週末は SCP と VPC Lattice のハンズオン）
- Day 3 シート：`week2-day3-vpc-lattice.md`（L7・サービス単位。今日の L3 ハイブリッド接続と対比すると覚えやすい）
- Day 1・Day 2 シート：`week2-day1-organizations-scp.md`／`week2-day2-scp-examples.md`（SCP の評価ロジック、暗号化強制の型）
- 予算アラート：`week1-hands-on-budget-setup.md`（ハンズオン前のガードレール、片付けチェックリスト）
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD、SAA 50% バウチャー期限は未報告。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Week 2 Day 4 (Fri 11/20) Study Sheet: Hybrid Connectivity and DNS Design

Time required: 60 minutes (review 10 minutes + hybrid connectivity 20 minutes + DNS and Route 53 Resolver 15 minutes + questions 15 minutes). Domain 1 (architecture design and implementation). This also serves as preparation for the weekend hands-on (Sat: SCP, Sun: two VPCs + VPC Lattice).

## 0. Review: How This Week Connects (10 minutes)

- Organizations and SCPs are "guardrails for the whole organization." Hybrid connectivity and DNS design also intersect with SCPs in terms of which accounts and regions are allowed to do what (for example, note that a region-restriction SCP does not affect operations via a Direct Connect gateway as such; it restricts "resource creation in that region" itself).
- VPC Lattice operates at L7 and at the service level, so overlapping CIDRs are not a problem. Today's hybrid connectivity is an L3 topic, and overlapping CIDRs are **not allowed**. This contrast is a key dividing line on the exam.
- Wednesday's basics: security groups are per instance, NACLs are per subnet. When connecting to on-premises, the final gate on the VPC side is the same SG/NACL combination.

## 1. Hybrid Connectivity: Direct Connect and Site-to-Site VPN (20 minutes)

The two pillars for connecting on-premises to a VPC. On the exam, you are asked to choose "which one, or both, given the requirements."

### Direct Connect (DX)

- A dedicated line providing a private connection that does not traverse the internet. Speeds are 1/10/100 Gbps. You connect physically to AWS at a DX location.
- Connection types: **dedicated connection** (you provision 1/10/100 Gbps yourself) and **hosted connection** (via a partner, 50 Mbps to 10 Gbps).
- The three types of VIF (virtual interface):
  - **Private VIF**: to a VPC. One VIF connects to one VPC (or to multiple VPCs via a DX gateway).
  - **Public VIF**: to public AWS services such as S3.
  - **Transit VIF**: to a Transit Gateway. Via a DX gateway, it can connect to Transit Gateways in multiple Regions.
- **DX gateway**: a relay point that shares one DX connection with VPCs/Transit Gateways in multiple Regions. It is the signal for crossing Regions.
- Routes are exchanged via BGP. Enabling BFD speeds up failure detection.
- SLA: 99.9% for a single connection. 99.99% with two DX connections (separate locations recommended). If the exam says "99.99% is required," redundancy is mandatory.

### Site-to-Site VPN

- An IPsec VPN over the internet. Tunnels are established between a customer gateway (CGW, on the on-premises side) and a virtual private gateway (VGW, on the VPC side) or a Transit Gateway.
- Maximum 1.25 Gbps per tunnel. Two tunnels are created, so if one fails, the other continues (the standard design is to use both, rather than active/standby).
- Routing is BGP or static. BGP provides automatic failover.
- **Accelerated VPN**: establishes tunnels via Global Accelerator edge locations to improve latency and jitter over long distances.

### Choosing Between Them and Combining Them

| Requirement | What to choose |
|---|---|
| Stable bandwidth, low latency, and consistent throughput are required | Direct Connect |
| Want to connect quickly, cheaply, and at small scale | Site-to-Site VPN |
| A DX backup is needed (99.99%) | Use DX + VPN together, prefer DX via BGP, keep VPN on standby |
| Aggregate multiple VPCs and Regions into a single hub | Transit Gateway + (transit VIF or VPN) |
| Want encryption on top of DX as well | Private IP VPN over DX (IPsec over DX), or MACsec (dedicated connection 10/100 Gbps) |

- Pitfall: DX is **not encrypted by default** (a dedicated line is private, but encryption is separate). "DX alone does not provide encryption" is a frequent trap.
- When using VPN as a DX backup, use BGP AS path prepending or local preference to prefer the DX path. If both routes are visible, traffic may unintentionally go over the VPN.

## 2. DNS Design: Route 53 and Resolver (15 minutes)

DNS in a hybrid environment has a two-tier structure: "name resolution within the VPC" and "mutual resolution with on-premises."

### DNS Within the VPC

- The VPC DNS server is at the VPC CIDR base address + 2 (for example, `10.0.0.2`). If `enableDnsHostnames` and `enableDnsSupport` are enabled, EC2 instances get public/private DNS hostnames.
- **Private hosted zone** (Route 53): a zone published only within the VPC. **Split-horizon DNS**, where the same name is held separately in a public zone (for example, `corp.example.com` has different records for internal and external use), appears often on the exam.
- A private hosted zone can be associated with multiple VPCs (VPCs in the same Region, or in different Regions as well).

### Route 53 Resolver (Mutual Resolution with On-Premises)

- **Inbound endpoint**: allows an on-premises DNS server to resolve names within the VPC (private hosted zones and EC2 private DNS). The on-premises side specifies this endpoint's IP in a conditional forwarder.
- **Outbound endpoint**: allows queries from within the VPC for an on-premises domain (for example, `corp.example.com`) to be sent to the on-premises DNS server. Create a **forwarding rule** (target domain + IP of the destination DNS server) and associate it with the VPC.
- Rules can be shared with other accounts via RAM. Designs that distribute the same rule to multiple VPCs within Organizations are tested.
- Place endpoints in at least two AZs (high availability). On the exam, "only one AZ" is a point deduction.
- Mnemonic: **inbound = from outside to inside** (on-premises resolves VPC names), **outbound = from inside to outside** (the VPC resolves on-premises names).

### How to Tell Them Apart on the Exam

- "The on-premises DNS server cannot resolve the VPC's private zone" → inbound endpoint + conditional forwarder.
- "The on-premises domain cannot be resolved from the VPC" → outbound endpoint + forwarding rule.
- "Want the same domain to resolve to different IPs internally and externally" → split-horizon DNS (public zone + private hosted zone).
- "Want to use the same DNS rule across multiple VPCs and accounts" → share the Resolver rule via RAM.

## 3. Mini Questions (15 minutes, answers below)

**Q1**: Connect an on-premises data center to a VPC in the Tokyo Region, with a requirement for stable 5 Gbps transfers every night for a batch job. In addition, 99.99% availability is required. State the configuration. Why is VPN alone insufficient?

**Q2**: You want the on-premises DNS server (`10.1.0.53`) to be able to resolve `db.corp.example.com` (private hosted zone) within the VPC. What do you create, and what do you configure on the on-premises side? Conversely, what is needed to resolve `corp.example.com` from within the VPC using the on-premises DNS?

**Q3**: You have provisioned a single DX connection, and encryption has become a requirement. A colleague says, "DX is a dedicated line, so it is encrypted." Is that correct? If not, name two options that satisfy the encryption requirement.

### Answers and Explanations

- **A1**: Provision two Direct Connect connections (separate locations recommended) and connect to the VPC via private VIFs. 99.99% cannot be achieved with a single DX, which provides only 99.9%, so two connections are mandatory. VPN alone has a 1.25 Gbps limit per tunnel and cannot meet the stable 5 Gbps transfer requirement, and because it traverses the internet, neither latency nor bandwidth is guaranteed. The sound approach is to use VPN in combination as a DX backup.
- **A2**: Create a Route 53 Resolver **inbound endpoint** in the VPC, and configure a conditional forwarder on the on-premises DNS server (`corp.example.com` → the inbound endpoint's IP). For the reverse direction, associate an **outbound endpoint** + forwarding rule (`corp.example.com` → `10.1.0.53`) with the VPC. The exam point is that the endpoint type differs by direction.
- **A3**: Incorrect. DX is a private connection that does not traverse the internet, but it is not encrypted by default. The options are (1) private IP VPN over DX (IPsec over DX), and (2) MACsec encryption on a dedicated connection at 10/100 Gbps. Both follow the idea of "DX plus an added encryption layer."

## 4. Preparing for the Weekend Hands-On (remaining time)

- **Saturday (SCP) checklist**: Create a test OU and attach an SCP that "denies creating S3 buckets without encryption." Confirm in the console that it is denied; if it is not denied, review the SCP attachment target (OU/account) and the scope of IAM policy permissions using the Day 2 sheet. Also confirm before starting that the budget alert is enabled (`week1-hands-on-budget-setup.md`).
- **Sunday (Lattice) checklist**: Create two VPCs, associate them with a service network, and verify connectivity using DNS names. Start with authentication set to `NONE`, and if you have capacity, switch to `AWS_IAM`. For cleanup, delete the service, the service network, and the two VPCs, and verify with the budget alert checklist.
- Write **this week's three-line summary** in your own words (for example: "DX is a dedicated line with no encryption by default / VPN is 1.25 Gbps with two tunnels / Resolver inbound = outside to inside, outbound = inside to outside").

## Related

- Weekly plan: `week2-kickoff.md` (Fri 11/20 is hybrid connectivity and DNS design; the weekend is SCP and VPC Lattice hands-on)
- Day 3 sheet: `week2-day3-vpc-lattice.md` (L7, service-level. Contrasting it with today's L3 hybrid connectivity makes it easier to remember)
- Day 1 and Day 2 sheets: `week2-day1-organizations-scp.md` / `week2-day2-scp-examples.md` (SCP evaluation logic, patterns for enforcing encryption)
- Budget alert: `week1-hands-on-budget-setup.md` (guardrails before the hands-on, cleanup checklist)
- Passing score: 720/1000 (reconfirm in the official guide when booking). Exam fee 300 USD; the SAA 50% voucher expiry date has not yet been reported.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
