# Plan: Issue #33

## 方案

1. `src/collect/rss.py`：新增 `_parse_metrics(text)`，标准库 `re` 取首个 `Points:\s*\d+` 与
   `Comments:\s*\d+`（忽略大小写），映射 `likes` / `replies`；匹配失败返回 `Metrics()`。
2. `src/collect/rss.py::parse_feed`：构造 `Post` 时传 `metrics=_parse_metrics(summary)`。
3. `src/agent/report.py`：`ReportMeta` 增 `metric_source: str = ""`；新增 `_metric_source(post)`
   在 Rss 主瓜互动非零时返回「RSS 摘要解析」，`build_report` / `build_degraded_report` 写入 meta。
4. `src/agent/render.py`：采集说明段在解析路径后渲染 `- 指标来源：{metric_source}`（空串跳过）。
5. `tests/test_collect.py`：HN 指标抽取 + 指数 40 用例、零指标回归用例、指标来源渲染用例。

## 测试 seam

- `parse_feed` 纯函数，固定 XML 样本文档。
- `melon_index` 固定时钟 `FIXED_NOW`，断言确定性分值。
- `build_degraded_report` + `render_markdown` 断言来源标注。

## 风险

- 正则误匹配正文 `Points:` 字样 → 限定 `Points:\s*\d+` 且仅取首个匹配。
- HN 摘要格式变更 → 静默保持零指标，不写硬编码兜底数字。
- `ReportMeta` 新字段反序列化 → 默认 `""`，既有构造点不受影响。