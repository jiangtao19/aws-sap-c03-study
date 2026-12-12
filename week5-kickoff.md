<style>
.lang-toggle{margin:0 0 1em 0}
.lang-toggle button{padding:.3em .9em;margin-right:.4em;border:1px solid #888;border-radius:4px;background:transparent;cursor:pointer;font-size:.9em}
.lang-toggle button.active{background:#0366d6;color:#fff;border-color:#0366d6}
.lang-en{display:none}
</style>
<div class="lang-toggle"><button data-lang="ja">日本語</button><button data-lang="en">English</button><button data-lang="both">JP + EN</button></div>

<div class="lang-ja" markdown="1">

# SAP-C03 インプット期 第5週（12/7〜13）キックオフ

作成日：2026-12-04（金）／対象：インプット期①第5週（計画：11/16〜12/13 の分野①②）
前提：診断10問の分野別スコアは未報告のため、既定順で組んでいます。スコアが分かり次第、弱い分野を前に倒して組み替えます。返信不要です。
ペース：平日1時間＋週末3〜4時間（週8〜10時間想定、無理があれば調整可）。

## 今週のテーマ
1. 分野①②のインプット期の最終週。第2〜4週で学んだ要素を「1つのアーキテクチャ」として組み立てる統合の週
2. 新しいサービスを増やすのではなく、判断の軸を固める：分離と共有、コストと性能、予防と検出
3. 週末に分野①②の総仕上げ：チェックポイントの口頭再現と、診断10問の解き直し

## 平日（各60分）
- 月 12/7：マルチアカウント＋ネットワークの統合設計（OU設計、共有サービスアカウント、Transit Gateway／VPCピアリング／PrivateLinkの使い分け）。第2週のOrganizations／SCPと第4週の統治をつなげる。
- 火 12/8：データアーキテクチャの意思決定（Aurora／DynamoDB／S3の選び方、マルチリージョン、キャッシュ）。第3週Day 4〜5の整理と、判断フローへの落とし込み。
- 水 12/9：コンピュートの意思決定（Lambda／ECS・EKS／EC2の選び方、スケーリングとコストのトレードオフ）。第3週Day 1〜3の整理と、判断フローへの落とし込み。
- 木 12/10：防御の深さ（Defense in Depth）を1つのシナリオで通す（入口からデータまで：WAF／Shield、VPC、IAM、KMS、検出・記録）。第4週の「予防・検出・記録」を設計の言葉で言い直す。
- 金 12/11：分野①②の総仕上げ（統合シナリオ問題と自己採点、弱点メモの作成）。第6週（12/14〜）は分野⑤④③＋生成AI（Bedrock）へ進む。

## 週末（3〜4時間、統合の確認中心）
- 土・日：分野①②の総仕上げ。① 第2〜4週のチェックポイント（計9問）を、答えを見ずに口頭で再現する。② 診断10問を解き直し、分野別の正答率を出す（これが第6週以降の弱点補強の材料になる）。③ 時間があれば、VPC＋PrivateLink＋KMS暗号化S3の小さな統合構成を1つ作って、疎通と暗号化・検出を確認する。始める前に予算アラートの確認を忘れずに（`week1-hands-on-budget-setup.md`）、終わったら作ったリソースを削除してCost Explorerで確認する。
- 第4週の週末ハンズオン（12/5〜6、KMS暗号化S3＋最小権限IAMロール＋Config検出）の記録（所要時間と詰まった点）があれば、週末の振り返りに活かす。

## チェックポイント（週末の自己採点用・答えは作りません）
1. 開発・本番・共有サービスの3アカウントがある。開発アカウントのLambdaから、本番アカウントのKMSで暗号化したS3オブジェクトを読ませたい。キーポリシー・IAMポリシー・バケットポリシー・SCPのどこに何を書くか、1か所だけでは足りない理由とともに説明せよ。
2. 100のアカウントと50のVPCがある組織で、すべてのVPCを1つの共有サービスVPCにつなぎたい。VPCピアリングとTransit Gatewayのどちらを選ぶか。推移性（transitive）の違いと、運用コストの観点から説明せよ。
3. 毎秒10万件の書き込みがあるワークロードのデータストアを選ぶ。Aurora、DynamoDB、S3のどれを選び、どれを選ばないか。アクセスパターンと一貫性・コストの観点から説明せよ。

## 来週（12/14〜）予告
第6週から分野⑤④③＋生成AI（Bedrock）に入る。第5週の週末に作る弱点メモ（分野①②で曖昧なままの論点）が、第6週以降の補強の出発点になる。

## メモ
- 合格ラインは 720/1000（C03 公式ガイド記載、予約時に再確認）。
- 受験料 300 USD。SAA 合格時の 50% バウチャーが手元の fallback。毎週月曜のキャンペーン監視（次回 12/7 10:09）は別途、変更があれば知らせます。
- 前週の振り返り：第4週は分野②の深掘り（IAM、KMS、ネットワークセキュリティ、検出と監査、コンプライアンスとガバナンス）。週末ハンズオンは KMS 暗号化 S3＋最小権限 IAM ロール＋Config 検出で、12/5〜6 に実施予定。

</div>

<div class="lang-en" markdown="1">

# SAP-C03 Input Phase, Week 5 (12/7–13) Kickoff

Created: 2026-12-04 (Fri) / Scope: Week 5 of Input Phase 1 (plan: Domains 1 and 2, 11/16–12/13)
Premise: Per-domain scores from the 10-question diagnostic have not been reported yet, so this week follows the default order. Once the scores are known, weaker domains will be moved earlier and the plan rearranged. No reply needed.
Pace: 1 hour on weekdays + 3–4 hours on the weekend (8–10 hours per week assumed; adjustable if that is too much).

## Themes for this week
1. The final week of the input phase for Domains 1 and 2. An integration week: assembling the elements learned in Weeks 2–4 into "one architecture."
2. Rather than adding new services, firm up the decision axes: separation vs. sharing, cost vs. performance, prevention vs. detection.
3. Wrap up Domains 1 and 2 over the weekend: oral recitation of the checkpoints and re-solving the 10 diagnostic questions.

## Weekdays (60 minutes each)
- Mon 12/7: Integrated design of multi-account + networking (OU design, shared services account, choosing between Transit Gateway / VPC peering / PrivateLink). Connects Week 2's Organizations/SCP with Week 4's governance.
- Tue 12/8: Data architecture decisions (how to choose between Aurora / DynamoDB / S3, multi-region, caching). Organizes Week 3 Days 4–5 and turns them into a decision flow.
- Wed 12/9: Compute decisions (how to choose between Lambda / ECS·EKS / EC2, scaling and cost trade-offs). Organizes Week 3 Days 1–3 and turns them into a decision flow.
- Thu 12/10: Defense in Depth through a single scenario (from entry point to data: WAF/Shield, VPC, IAM, KMS, detection and recording). Restates Week 4's "prevention, detection, recording" in design language.
- Fri 12/11: Wrap-up of Domains 1 and 2 (integrated scenario problems, self-scoring, creating a weakness memo). Week 6 (from 12/14) moves on to Domains 5, 4, and 3 plus generative AI (Bedrock).

## Weekend (3–4 hours, focused on integration checks)
- Sat–Sun: Wrap-up of Domains 1 and 2. (1) Recite the checkpoints from Weeks 2–4 (9 questions in total) out loud without looking at the answers. (2) Re-solve the 10 diagnostic questions and compute the accuracy rate per domain (this becomes the material for shoring up weaknesses from Week 6 onward). (3) If time allows, build one small integrated setup — VPC + PrivateLink + KMS-encrypted S3 — and verify connectivity, encryption, and detection. Before starting, don't forget to check the budget alert (`week1-hands-on-budget-setup.md`); when finished, delete the resources you created and confirm in Cost Explorer.
- If you have records from the Week 4 weekend hands-on (12/5–6, KMS-encrypted S3 + least-privilege IAM role + Config detection) — time spent and points where you got stuck — use them in the weekend review.

## Checkpoints (for weekend self-scoring; no answers provided)
1. There are three accounts: development, production, and shared services. You want a Lambda function in the development account to read S3 objects encrypted with KMS in the production account. Explain what to write where — key policy, IAM policy, bucket policy, and SCP — and why any single one of them is not enough.
2. In an organization with 100 accounts and 50 VPCs, you want to connect every VPC to one shared services VPC. Choose between VPC peering and Transit Gateway, and explain your choice in terms of transitivity and operational cost.
3. Choose a data store for a workload with 100,000 writes per second. Which of Aurora, DynamoDB, and S3 do you pick, and which do you reject? Explain in terms of access patterns, consistency, and cost.

## Preview of next week (from 12/14)
Week 6 moves into Domains 5, 4, and 3 plus generative AI (Bedrock). The weakness memo created over the Week 5 weekend (points in Domains 1 and 2 that remain fuzzy) becomes the starting point for reinforcement from Week 6 onward.

## Notes
- The passing score is 720/1000 (as stated in the official C03 guide; recheck at booking time).
- Exam fee: 300 USD. The 50% voucher from passing SAA is the fallback on hand. The weekly Monday campaign watch (next run 12/7 10:09) runs separately; you will be notified if anything changes.
- Look back at last week: Week 4 was a deep dive into Domain 2 (IAM, KMS, network security, detection and audit, compliance and governance). The weekend hands-on — KMS-encrypted S3 + least-privilege IAM role + Config detection — is scheduled for 12/5–6.

</div>

<script>
(function(){var k='sap-lang';function apply(m){document.querySelectorAll('.lang-ja').forEach(function(e){e.style.display=(m==='en')?'none':'block'});document.querySelectorAll('.lang-en').forEach(function(e){e.style.display=(m==='ja')?'none':'block'});document.querySelectorAll('.lang-toggle button').forEach(function(b){b.classList.toggle('active',b.dataset.lang===m)});try{localStorage.setItem(k,m)}catch(e){}}var saved='ja';try{saved=localStorage.getItem(k)||'ja'}catch(e){}document.querySelectorAll('.lang-toggle button').forEach(function(b){b.addEventListener('click',function(){apply(b.dataset.lang)})});apply(saved);})();
</script>
