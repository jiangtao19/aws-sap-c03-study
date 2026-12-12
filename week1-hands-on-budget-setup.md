<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 第1週の締め：ハンズオン用アカウントの予算ガードレール（10分）

作成日：2026-11-15（日）／第1週（11/9〜15）の最終日
目的：来週末 11/21（土）〜22（日）のハンズオン（Organizations／OU／SCP、VPC 2つ＋VPC Lattice）に入る前に、思わぬ請求を防ぐためのアラートだけ先に仕込む。学習そのものではなく、準備の1ピース。返信不要。

## なぜ今か

- 第1週の計画には「ハンズオン用アカウントと予算アラート準備」が入っていたが、診断・第2週プラン・Day 1シートと違って、手順書として渡せていなかった。
- Budgets は「上限（ハードキャップ）」ではない。アラートのみで、課金自体は止まらない。その前提で、気づける仕組みを先に入れておくのが狙い。

## 手順（コンソール、約10分）

### 1. 月額コスト予算を作る

1. AWS マネジメントコンソールにサインイン → **Billing and Cost Management → Budgets → Create budget**。
2. **Cost budget** を選ぶ。テンプレート（簡易）なら **Monthly cost budget**。
3. 金額を入れる。学習用アカウントの例として **10 USD/月**（自分が許容できる額に変えてよい）。
4. アラートしきい値を入れる（カスタム設定の場合）。目安：実績コスト **50%・80%・100%**、予測コスト **100%**。
5. 通知先メールアドレスを入れ、**Create budget**。
6. 確認メールが届いたら開いて承認する。承認が済むまで通知は届かない。

出典：AWS 公式「Creating a cost budget」https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html — 手順は 2026-11-15 に検索で確認。金額 10 USD は同手順の解説記事の学習用アカウントの例で、必須額ではない。

### 2. ついでに無料の二重化（任意、2分）

- **Billing preferences** で Free Tier アラートを有効化し、メールを登録する。
- 同じ画面で CloudWatch 請求アラートを有効化する（請求メトリクスは us-east-1 でのみ出る）。

## ハンズオン当日の約束（11/21〜22）

- 使うのはテスト用のアカウント／OU。ふだん使いのアカウントと混ぜない。
- root ユーザーでの日常作業はしない。IAM Identity Center／IAM ロールで入る。
- 終わったら VPC Lattice の関連リソースと VPC 2つを削除し、Cost Explorer で当月の実績を1回確認する。
- アラートが届いたら、まず何が動いたままか（VPC Lattice、NAT、EC2 など）を確認する。

## チェック（終わったら ✓）

- [ ] 月額コスト予算を作成した（金額：____ USD）
- [ ] 通知メールを承認した
- [ ] Free Tier アラートを有効化した（任意）
- [ ] ハンズオン用アカウントを決めた（アカウント：____）

## 触れないこと

- 診断10問の分野別スコア、SAA 50% バウチャーの有効期限は、このシートでは聞かない。分かったときに教えてもらえれば、計画に反映する。
- 月曜 11/16 の Day 1 は、11/14 に渡した学習シート（`week2-day1-organizations-scp.md`）のままで始められる。このシートはその前準備。

## 関連

- 第2週プラン：`week2-kickoff.md`
- Day 1 シート：`week2-day1-organizations-scp.md`
- 合格ライン：720/1000（予約時に公式ガイドで再確認）。受験料 300 USD。

</div>
<div class="lang-en" markdown="1">

# SAP-C03 Week 1 Wrap-up: Budget Guardrails for the Hands-On Account (10 minutes)

Created: 2026-11-15 (Sun) / final day of Week 1 (11/9–15)
Purpose: Before next weekend's hands-on on 11/21 (Sat)–22 (Sun) (Organizations / OU / SCP, two VPCs + VPC Lattice), set up just the alerts to prevent unexpected charges. This is not studying itself, just one piece of preparation. No reply needed.

## Why now

- The Week 1 plan included "prepare a hands-on account and budget alerts," but unlike the diagnostic, the Week 2 plan, and the Day 1 sheet, I had not handed it over as a procedure guide.
- Budgets is not a cap (hard cap). It only sends alerts; billing itself does not stop. On that premise, the aim is to put a mechanism in place first so you will notice.

## Procedure (console, about 10 minutes)

### 1. Create a monthly cost budget

1. Sign in to the AWS Management Console → **Billing and Cost Management → Budgets → Create budget**.
2. Choose **Cost budget**. If using a template (simplified), choose **Monthly cost budget**.
3. Enter an amount. As an example for a study account, **10 USD/month** (you may change it to an amount you are comfortable with).
4. Enter alert thresholds (if using custom settings). Guideline: actual cost **50% / 80% / 100%**, forecasted cost **100%**.
5. Enter the email address for notifications, then **Create budget**.
6. When the confirmation email arrives, open it and confirm. Notifications will not arrive until confirmation is complete.

Source: AWS official "Creating a cost budget" https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html — procedure confirmed by search on 2026-11-15. The 10 USD amount is an example for a study account from an explainer article on the same procedure, not a required amount.

### 2. While you're at it, free double coverage (optional, 2 minutes)

- In **Billing preferences**, enable Free Tier alerts and register an email address.
- On the same screen, enable CloudWatch billing alerts (billing metrics are only emitted in us-east-1).

## Commitments for the hands-on days (11/21–22)

- Use a test account / OU. Do not mix it with your everyday account.
- Do not do daily work as the root user. Sign in via IAM Identity Center / an IAM role.
- When finished, delete the VPC Lattice-related resources and the two VPCs, and check the current month's actual cost once in Cost Explorer.
- If an alert arrives, first check what is still running (VPC Lattice, NAT, EC2, etc.).

## Checklist (✓ when done)

- [ ] Created a monthly cost budget (amount: ____ USD)
- [ ] Confirmed the notification email
- [ ] Enabled Free Tier alerts (optional)
- [ ] Decided on the hands-on account (account: ____)

## Things not covered here

- This sheet does not ask about your diagnostic 10-question scores by domain or the expiry date of the SAA 50% voucher. If you let me know when you find out, I will reflect it in the plan.
- Day 1 on Monday 11/16 can start as-is with the study sheet handed over on 11/14 (`week2-day1-organizations-scp.md`). This sheet is preparation for that.

## Related

- Week 2 plan: `week2-kickoff.md`
- Day 1 sheet: `week2-day1-organizations-scp.md`
- Passing score: 720/1000 (reconfirm in the official guide at booking). Exam fee 300 USD.

</div>
<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
