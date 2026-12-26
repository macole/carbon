# 個別受注の機械加工職場のリズム

調査日: 2026-12-26

## 受注から出荷まで

1. RFQ と図面。改訂、材質、数量、公差、仕上げ、検査、希望納期。
2. 見積。材料、鋸、プログラム、段取り、サイクル、バリ取り、検査、外注、梱包。
3. 見積提出。価格と納期。仮定を残す。
4. 顧客の注文書。図面改訂を固定する。
5. 購買。棒材、板材、工具、外注枠。
6. 計画。ルート、能力、外注依存。
7. CAM。ツールパス、治具、セットアップシート。
8. 鋸切断。
9. 段取りと加工。初品確認。
10. バリ取り。
11. 検査。初品、工程内、最終。必要なら CMM。
12. 外注。熱処理、アルマイト、めっき。戻ったら再検査。
13. 出荷と請求。材料証明、処理証明、適合証明。

出典:

- https://uptool.com/resources/typical-machine-shop-rfq-process
- https://customiser.ai/blog/job-shop-quoting-process
- https://lumina-business-advisory.com/answers/how-to-quote-machine-shop-work
- https://www.goscpm.com/post/from-drawing-to-delivered-part-scpm-s-process
- https://www.newaymachining.com/blogs/from-cad-to-finished-part-the-complete-cnc-machining-order-workflow

## 見積の積み方

- プログラム: 新規品番で一度
- 段取り: ロットごと、工程ごと。数量では縮まない
- サイクル: 1個あたり時間 × 数量
- 材料: 棒・板、切断代、端材、最小購入
- 外注: 単価、ロット最低料金、往復運賃、日数
- 検査と書類: 初品、CMM、材料証明、適合証明

## 典型的な仕掛の問題

- 材料待ち。仕事は出ているが、指定材が来ていない
- 段取り待ち。治具、工具、プログラムが揃っていない
- 検査待ち。機械は次へ移り、完成品が検査室に積もる
- 外注待ち。加工は終わったが、処理業者が週1バッチ
- 熱い仕事が列を飛ばす。飛ばされた仕事が次の熱い仕事になる
- 準備不足の仕事を床に出す。途中で止まり、後から特急になる
- 優先が声の大きさで決まる
- 仕掛が多いと、現場は忙しく見える。納期は読めなくなる

出典:

- https://keshraghtech.com/operations-insights/every-job-is-urgent
- https://keshraghtech.com/operations-insights/what-breaks-production-flow-in-cnc-job-shops
- https://ownsteadsystems.com/insights/how-to-schedule-a-hot-job-in-a-job-shop/

## 役割

小さな工場では一人が複数役を兼ねる。

| 役割 | 主な仕事 |
| --- | --- |
| 経営者 | 受ける仕事と価格。優先の最終判断 |
| 見積 | 図面を読み、時間と外注を積む |
| 計画 | 能力、投入順、遅延の監視 |
| プログラム | CAM、治具、工程順 |
| 機械工 | 段取り、加工、初品 |
| 検査 | 図面照合、不適合、記録 |
| 購買 | 材料、工具、外注 |
| 出荷 | 梱包、証明書類 |

小説では、見積・プログラム・検査を独立した人物にする。制約が人に移る話が書きやすい。外注業者は工場の外の制約として描く。

## Carbon への載せ方

このリズムは、Carbon の次の記録に落ちる。

- RFQ / 見積 / 受注
- 品目と Active な method
- 材料の購買
- ジョブと Get Method
- 外注操作と発注
- MES の時間と数量
- 検査ロットと Issue
- 完成入庫、出荷、請求

詳細は `world/carbon-mapping.md`。
