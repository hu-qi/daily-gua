# Spec: Issue #33 — 解析 RSS/HN 摘要互动指标（Points/Comments）

## Objective

降级期（无 LLM 凭据）采集通道为 `rss` 时，从已下载的 RSS/Atom 摘要文本抽取 HN 公开互动数字
（`Points: N` / `Comments: M`），映射为 `Post.metrics.likes` / `replies`，随 `state/snapshots.json`
落盘，让「吃瓜指数」反映真实热度而非恒为 10/100。

## Scope

- In：`src/collect/rss.py` 新增 `_parse_metrics` 并在 `parse_feed` 写入 `metrics`；
  `ReportMeta` 增 `metric_source`；采集说明段渲染指标来源；新增 HN 指标与零指标回归用例。
- Out：不改 `melon_index()` 公式与 `Metrics` 字段集；不新增网络请求；不引入凭据依赖；
  不改 X API / X 镜像采集路径。

## Acceptance Criteria

- [x] 含 `Points: 1 # Comments: 1` 的 HN 条目解析后 `likes == 1`、`replies == 1`、`engagement == 3`
- [x] 该条目 `melon_index()` 复算 40/100（传播面 0 / 讨论热度 5 / 争议度 25 / 新鲜度 10）
- [x] 不含指标条目全零、指数 10/100（回归）
- [x] 抓取失败或字段缺省不抛异常、不降级整份报告
- [x] 采集说明可见「指标来源：RSS 摘要解析」
- [x] 既有测试全部通过

## 关键决策

- 抽取放在采集层，指标属于 `Post.metrics` 语义。
- 字段缺失/匹配失败返回全零 `Metrics()`，不猜测、不补数。
- `metric_source` 由主瓜来源派生（`source == "rss"` 且互动非零时标注），不覆盖 `parsed_from`。