# ⚠️ Legacy snapshot — superseded

**This repository is an archived snapshot of an early A-share factor-falsification record (snapshot tree: one commit, 2026-09-05; this pointer README was added on 2027-01-01; dates in this file are UTC+8). It is kept as a pointer only. Do not cite numbers from this snapshot.**

➡️ **Current, corrected release: [ON9z/factor-falsification-release](https://github.com/ON9z/factor-falsification-release)**

[English](#english) | [中文](#zh-cn) | [日本語](#ja)

---

<a id="english"></a>
## English

**What this snapshot is.** The 2026-09-05 first public dump: a Chinese README, `validation-standard.md`, `factor-graveyard.md`, `factor_backtester.py`, `factor_library.py`, and eight aggregate JSON files under `data/`. The snapshot tree is a single commit (`218e12e`, 2026-09-05); the only later changes are two small author follow-ups (`4c9ce79`, 2026-09-06, a README section; `b8b7979`, 2026-09-15, a preregistry supersede note) and this pointer README (2027-01-01). It has no package check, no manifest, and no English/Japanese source docs.

**Why it is superseded.** The maintained release re-publishes the same material as `docs/`, `scripts/`, `data/` with trilingual READMEs, `verify.py` + `MANIFEST.json`, and `docs/ERRATA.md` — which corrects this snapshot's wording (e.g. the "~2×" adjustment-bug inflation is stated there as h20 test-t ratio 1.44× / full-sample t ≈ 2.6×; 39 evaluable cells, not 42).

**Go here instead →** https://github.com/ON9z/factor-falsification-release

**For reference only — the maintained release states:** 14 A-share cross-sectional factors × 3 horizons = 42 prespecified cells; 39 evaluable (`analyst_rating` has no sample); 3 pass the ten-gate screen (`size` h=10 and h=20; `analyst_upside` h=20); after post-protocol checks, **0 survive**.

**License.** Code is released under the MIT License (`LICENSE`); documentation is released under CC BY 4.0 (`LICENSE-CC-BY-4.0`); scope and disclaimers are in `LICENSING.md`. GitHub detects the root `LICENSE` as MIT.

Not investment advice. The snapshot content receives no support and no updates; the pointer README records the 2027-01-01 clarification.

---

<a id="zh-cn"></a>
## 中文

**这份快照是什么。** 2026-09-05 第一次公开的版本（本文件日期口径为 UTC+8）：一份中文 README、`validation-standard.md`、`factor-graveyard.md`、`factor_backtester.py`、`factor_library.py`，以及 `data/` 下 8 个聚合 JSON。快照本体是单次提交（`218e12e`，2026-09-05）；此后的改动只有作者两次小补充（`4c9ce79`，2026-09-06，README 一节；`b8b7979`，2026-09-15，预注册 #PR-002 的替代说明）以及本指针 README（2027-01-01）。没有包校验、没有 manifest、没有英文/日文文档。

**为什么被取代。** 维护中的发布仓库把同一批材料重新发布为 `docs/`、`scripts/`、`data/`，并附三语 README、`verify.py` + `MANIFEST.json` 和 `docs/ERRATA.md` —— 后者更正了本快照里的旧写法（例如“复权 bug 虚高约 2 倍”在 ERRATA 中记为 h20 test t 之比 1.44 倍 / full-sample t 约 2.6 倍；可评单元是 39 个，不是 42 个）。

**请移步 →** https://github.com/ON9z/factor-falsification-release

**仅供参考——维护中的发布仓声明：** 14 个 A 股横截面因子 × 3 个持有期 = 42 个预先指定单元；39 个可评估（`analyst_rating` 无样本）；3 个通过十道闸门初筛（`size` h=10、h=20；`analyst_upside` h=20）；经事后核查后**存活 0 个**。

**许可。** 代码采用 MIT License（`LICENSE`）；文档采用 CC BY 4.0（`LICENSE-CC-BY-4.0`）；范围与免责声明见 `LICENSING.md`。GitHub 会把根目录 `LICENSE` 识别为 MIT。

不是投资建议。本归档快照不再维护、不提供支持。

---

<a id="ja"></a>
## 日本語

**このスナップショットは何か。** 2026-09-05 に初めて公開された版です（本ファイルの日付は UTC+8）：中国語 README、`validation-standard.md`、`factor-graveyard.md`、`factor_backtester.py`、`factor_library.py`、`data/` 以下の 8 つの集計 JSON。スナップショット本体は 1 コミット（`218e12e`、2026-09-05）のみです。その後の変更は著者による小さな追記 2 件（`4c9ce79`、2026-09-06、README の一節；`b8b7979`、2026-09-15、事前登録 #PR-002 の上書きメモ）と、このポインタ README（2027-01-01）だけです。パッケージ検証も MANIFEST も英語・日本語の文書もありません。

**なぜ置き換えられたか。** 現在メンテナンスされているリリースリポジトリが、同じ資料を `docs/`・`scripts/`・`data/` として再公開し、3 言語 README、`verify.py` + `MANIFEST.json`、`docs/ERRATA.md` を添えています。ERRATA は本スナップショットの古い表現を訂正しています（例：「調整バグで約 2 倍の過大評価」は h20 test t の比 1.44 倍／full-sample t 約 2.6 倍、評価可能セルは 42 ではなく 39）。

**移行先 →** https://github.com/ON9z/factor-falsification-release

**参考までに——メンテナンス中のリリースの記載：** A 株クロスセクションファクター 14 個 × 保有期間 3 つ = 事前指定 42 セル。評価可能 39（`analyst_rating` はサンプルなし）、10 ゲート初回通過 3（`size` h=10・h=20、`analyst_upside` h=20）、事後検査後は**生存 0**。

**ライセンス。** コードは MIT License（`LICENSE`）、文書は CC BY 4.0（`LICENSE-CC-BY-4.0`）、適用範囲と免責は `LICENSING.md` を参照。GitHub はルートの `LICENSE` を MIT として認識します。

投資助言ではありません。このアーカイブ済みスナップショットは更新もサポートもありません。
