# ⚠️ Legacy snapshot — superseded

**This repository is an archived snapshot (single commit, 2026-09-05) of an early A-share factor-falsification record. It is kept as a pointer only. Do not cite numbers from this snapshot.**

➡️ **Current, corrected release: [ON9z/factor-falsification-release](https://github.com/ON9z/factor-falsification-release)**

[English](#english) | [中文](#zh-cn) | [日本語](#ja)

---

<a id="english"></a>
## English

**What this snapshot is.** The 2026-09-05 first public dump: a Chinese README, `validation-standard.md`, `factor-graveyard.md`, `factor_backtester.py`, `factor_library.py`, and eight aggregate JSON files under `data/`. One commit (`218e12e`); no package check, no manifest, no English/Japanese docs.

**Why it is superseded.** The maintained release re-publishes the same material as `docs/`, `scripts/`, `data/` with trilingual READMEs, `verify.py` + `MANIFEST.json`, and `docs/ERRATA.md` — which corrects this snapshot's wording (e.g. the "~2×" adjustment-bug inflation is stated there as h20 test-t ratio 1.44× / full-sample t ≈ 2.6×; 39 evaluable cells, not 42).

**The result in one line.** 14 A-share cross-sectional factors × 3 horizons = 42 prespecified cells; 39 evaluable (`analyst_rating` has no sample); 3 pass the ten-gate screen (`size` h=10 and h=20; `analyst_upside` h=20); after post-protocol checks, **0 survive**.

**Go here instead →** https://github.com/ON9z/factor-falsification-release

Not investment advice. This archived snapshot receives no support and no updates.

---

<a id="zh-cn"></a>
## 中文

**这份快照是什么。** 2026-09-05 第一次公开的版本：一份中文 README、`validation-standard.md`、`factor-graveyard.md`、`factor_backtester.py`、`factor_library.py`，以及 `data/` 下 8 个聚合 JSON。只有一次提交（`218e12e`）；没有包校验、没有 manifest、没有英文/日文文档。

**为什么被取代。** 维护中的发布仓库把同一批材料重新发布为 `docs/`、`scripts/`、`data/`，并附三语 README、`verify.py` + `MANIFEST.json` 和 `docs/ERRATA.md` —— 后者更正了本快照里的旧写法（例如“复权 bug 虚高约 2 倍”在 ERRATA 中记为 h20 test t 之比 1.44 倍 / full-sample t 约 2.6 倍；可评单元是 39 个，不是 42 个）。

**一句话结论。** 14 个 A 股横截面因子 × 3 个持有期 = 42 个预先指定单元；39 个可评估（`analyst_rating` 无样本）；3 个通过十道闸门初筛（`size` h=10、h=20；`analyst_upside` h=20）；经事后核查后**存活 0 个**。

**请移步 →** https://github.com/ON9z/factor-falsification-release

不是投资建议。本归档快照不再维护、不提供支持。

---

<a id="ja"></a>
## 日本語

**このスナップショットは何か。** 2026-09-05 に初めて公開された版です：中国語 README、`validation-standard.md`、`factor-graveyard.md`、`factor_backtester.py`、`factor_library.py`、`data/` 以下の 8 つの集計 JSON。コミットは 1 つ（`218e12e`）のみで、パッケージ検証も MANIFEST も英語・日本語の文書もありません。

**なぜ置き換えられたか。** 現在メンテナンスされているリリースリポジトリが、同じ資料を `docs/`・`scripts/`・`data/` として再公開し、3 言語 README、`verify.py` + `MANIFEST.json`、`docs/ERRATA.md` を添えています。ERRATA は本スナップショットの古い表現を訂正しています（例：「調整バグで約 2 倍の過大評価」は h20 test t の比 1.44 倍／full-sample t 約 2.6 倍、評価可能セルは 42 ではなく 39）。

**一行の結論。** A 株クロスセクションファクター 14 個 × 保有期間 3 つ = 事前指定 42 セル。評価可能 39（`analyst_rating` はサンプルなし）、10 ゲート初回通過 3（`size` h=10・h=20、`analyst_upside` h=20）、事後検査後は**生存 0**。

**移行先 →** https://github.com/ON9z/factor-falsification-release

投資助言ではありません。このアーカイブ済みスナップショットは更新もサポートもありません。
