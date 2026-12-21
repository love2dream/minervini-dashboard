# Minervini RS80 选股看板

美股 + A 股 Minervini 趋势模板（RS ≥ 80）选股结果的静态网页看板，纯原生 HTML/CSS/JS，零构建依赖，托管于 GitHub Pages。

- 在线看板：https://love2dream.github.io/minervini-dashboard/
- 数据文件：`data/us_latest.json`、`data/cn_latest.json`（由选股工作区的 `tools/publish_dashboard.py` 自动生成并推送）

## 功能

- 顶部一键切换 **美股 US / A股 CN**
- 展示数据日期、更新时间、数据源、市场状态、入选总数
- 搜索框（代码 / 名称 / 业务简介）
- 快捷筛选：RS ≥ 80 / 90 / 95，距 52 周高点 ≤ 5% / 10% / 全部
- 点击表头升降序排序（默认按 RS 降序）
- 一键复制当前筛选结果的 TradingView 代码（单行逗号分隔，带交易所前缀）
- 点击每行 TV 代码在新标签页打开 TradingView 图表
- 市值 / 成交额表头单位随市场自动切换（美股：亿美元 / 万美元；A 股：亿元 / 亿元）
- 移动端自适应，表头与代码列吸顶/吸附

## 数据更新

数据由选股工作区 `D:/WorkBuddy.AI/StockScreener_Workspace/tools/publish_dashboard.py` 自动扫描最新 `Tradingview Export/*_Detail_*.xlsx` 生成并推送，无需手动编辑 `data/*.json`。

手动刷新：

```text
C:/Users/wench/.workbuddy-ai/binaries/python/envs/default/Scripts/python.exe tools/publish_dashboard.py
```
