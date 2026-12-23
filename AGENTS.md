# Quant-Data-Monitor · AGENTS

给在这个仓里干活的 coding agent 的约定。**先读 `README.md`**（指标、数据源、口径都在那儿）。

## 一句话

从 MySQL `UpdatedData` 库取数 → pyecharts 画图 → Jinja2 渲染单文件 `index.html`（Market Overall Monitor 市场监控指标看板）。GitHub Actions 手动/定时跑 `update_display.py`。

## 边界（硬规矩）

- **只读数据**：MySQL 只发 `SELECT`（`UpdatedData` 库）；不写库、不改别人的进程、不动 PyLot。
- **凭据不进 git**：`SQL_HOST` / `SQL_PASSWORDS` 只在 `.env` 或 GitHub Actions secrets；文档、日志、提交信息、回复里不出现密码或 `.env` 原文。
- **不跨仓**：不 import `../<别的仓>`、不读写本仓之外的路径。
- 产物只写本仓：`index.html` 是生成文件（会进 git）。

## 运行

- Python 3.10，依赖 `requirements.txt`。
- 本地：`pip install -r requirements.txt` → 写 `.env`（`SQL_HOST`、`SQL_PASSWORDS`）→ `python update_display.py`。
- 没库连接时跑不了主流程；改模板/CSS 可先改，但提交前要在有库环境跑通。
- 仓库没有测试套件。改动后至少：跑通 `python update_display.py`，打开 `index.html` 检查分页、图表、汇总表没坏。

## 代码地图

| 想改什么 | 改哪里 |
|---|---|
| 新增/删指标、口径 | `update_display.py` |
| 取数、画图工具、指标算法 | `utils.py`（`calculate_percentile` / `load_speed_of_indus` / `load_speed_of_barra` / `plot_*`） |
| 滚动统计 | `window.py`（`rolling_mean` / `rolling_std` / `rolling_sum` / `rolling_cov` / `rolling_correlation`） |
| 页面结构 / 样式 / 分页 | `report_template_multipages.html`（当前用）；`report_template.html` 是旧单页模板 |
| 交易日 / 节假日 | `check_trading.py`、`Chinese_special_holiday.txt` |
| 定时 / CI | `.github/workflows/update_display.yml` |

新增指标固定套路：

1. 取数（`pd.read_sql_query`，只用 `SELECT`）；
2. 当期/上期写进 `display_dict`（键名进「汇总表」）；
3. 图表加进 `combined_fig` 对应 section（`base` 或某个指数名，对应模板的折叠块）；
4. 模板不用改（`report_sections` 自动遍历）。

## 口径（写代码前先对齐）

- 每个数带 `as_of`：页面顶部「最后更新 / 结束日期」由 `last_updated`、`end_date` 渲染；新增内容不要绕开这两个。
- 时区 `Asia/Shanghai`；`END_DATE = np.datetime64(datetime.now())`。
- 空值 ≠ 0：`NaN` / `None` 不补零；`display_df` 的「变化%」在当期或上期为负时置 NaN 是有意为之。
- 上期 = `pat = -6`（倒数第 6 个点，即 T-5）。
- 成交金额单位：亿元（`AMT / 1e8`）。
- 分位数：过去 250 日内 ≤ 当前值的占比（含当日）。
- 波动率：`rolling_std(PCT_CHG, 20) * sqrt(252)`，单位是百分点（`PCT_CHG` 是百分数未除 100；要改成 /100 得同步改展示口径）。
- 价值 vs 成长：`399371.SZ`（价值）− `399370.SZ`（成长）的 `PCT_CHG` 差 / 100。
- 轮动速度（Barra / 行业）：标的日收益 pct rank → 每标的 20 日（月）/ 5 日（周）滚动 std → 当日截面均值，round(3)。
- 涨跌颜色遵循 A 股习惯（红涨绿跌）；ECharts 默认色不要随意改。

## 数据源速查

- MySQL `UpdatedData`：`bench_basic_data`（`code`/`date`/`PCT_CHG`/`AMT`）、`cne5`（`日期` + 10 个 Barra 因子）、`IF_data`/`IC_data`/`IM_data`（`年化基差(%)`）。
- 本地 CSV（**未入库，当前缺失**）：`data/sw1/*.csv`（行业轮动速度）、`data/801811.SI.csv` / `data/801813.SI.csv`（大小盘）、`data/cons_of_*.csv` + `data/bench_cons_rtn_from_wind.csv`（成分股波动率分位 / 赚钱效应）。
- 被注释掉的指标就是「代码在、数据不在」；恢复前先解决数据来源，别硬造数据。

## 现状与已知坑

- 本地 `main` 已对齐 `origin/main`（`75dd23d`，2025-10-20）；旧的本地分支保留在 `backup/main-20250814`（只有一个 index.html 快照）。
- `index.html` 数据停在 2025-08-29。
- Actions 目前仅 `workflow_dispatch` 手动触发，且跑完不 commit `index.html`。
- `Chinese_special_holiday.txt` 节假日只到 2025-06-02；`check_trading.py` 只判工作日 + 节假日表，不含调休。
- `load_bais()`、`load_hist_data()` 是旧代码，主流程未用（`load_hist_data` 依赖被注释的 `H5DataBase`）。
- 基差图 x 轴用 `IC_data["日期"]`，隐含 IF/IC/IM 日期对齐；分位数图在样本不足 250 天时 x/y 可能错位。
- `requirements.txt` 里的 `window==0.0.3` 被仓内 `window.py` 遮蔽，实际用的是本地 `window.py`。
