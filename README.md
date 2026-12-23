# Quant-Data-Monitor · 市场监控指标看板

**Market Overall Monitor 📈** —— 从 MySQL `UpdatedData` 库取数，用 pyecharts 画图 + Jinja2 渲染成单文件 `index.html`（ECharts 内嵌，离线可开）。一页看完：成交金额 / 分位数 / 占比、波动率、价值 vs 成长、Barra 风格因子与轮动速度、IF/IC/IM 年化基差。

> 现状：`index.html` 的数据停在 **2025-08-29**；2025-10-20 起 workflow 只剩手动触发，最后实质提交 `75dd23d`。

## 快速开始

```powershell
cd W:\WorkSpace\Quant-Data-Monitor
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 新建 .env（不入库），填只读账号：
# SQL_HOST=...
# SQL_PASSWORDS=...

.\.venv\Scripts\python.exe update_display.py   # 生成 index.html
```

- 连接：`mysql+pymysql://dev:{SQL_PASSWORDS}@{SQL_HOST}:3306/UpdatedData`（`utils.connect_to_database()`），凭据只从 `.env`（本地）或 GitHub Actions secrets（`SQL_HOST` / `SQL_PASSWORDS`）来，不写进文档。
- 依赖 `UpdatedData` 里的 `bench_basic_data`、`cne5`、`IF_data` / `IC_data` / `IM_data`。
- 被注释掉的几个指标还要本地 `data/` 下的 CSV（**未入库**，见「待补数据」）。
- 仓库没有测试套件；改动后本地跑一遍 `update_display.py`，打开 `index.html` 看分页/图表/汇总表。

## 看板里有什么

`index.html` 分两页（`report_template_multipages.html`）：

- 第 1 页：`📊 Market Overview`、`base`、`中证全指`、`沪深300`
- 第 2 页：`中证500`、`中证1000`、`中证2000`

| 区块 | 指标 | 数据源 / 算法（`update_display.py`、`utils.py`） |
|---|---|---|
| 📊 Market Overview | 汇总表「当期 / 上期(T-5) / 变化 / 变化%」+ Barra 因子近 5 日表 | `display_dict` → `display_df`；`cne5.iloc[-5:]` |
| base | Barra 10 因子近 20 日累计净值（首日归零） | `cne5`：beta / book_to_price_ratio / earning_yield / growth / leverage / liquidity / momentum / non_linear_size / residual_volatility / size |
| base | 5 大指数「成交金额 MA5」（近 250 日） | `bench_basic_data.AMT / 1e8`（亿元），`rolling_mean(5)` |
| base | 各指数成交金额堆积图 / 成交金额占比（100% 堆积） | 沪深300 / 中证500 / 中证1000 / 中证2000（不含中证全指）的日成交金额 |
| base | 价值 VS 成长相对强弱（近 100 日） | `399371.SZ`（价值）− `399370.SZ`（成长）的 `PCT_CHG` 差 / 100 |
| base | Barra 轮动速度（月 / 周，近 100 日） | `load_speed_of_barra`：10 个因子日收益 pct rank → 每因子 20 日 / 5 日滚动 std → 当日对 10 个因子取均值 |
| base | IF / IC / IM 年化基差(%) | `IF_data` / `IC_data` / `IM_data` 的 `年化基差(%)` |
| 中证全指 / 沪深300 / 中证500 / 中证1000 / 中证2000 | 成交金额 + 成交金额分位数（双 Y 轴，近 250 日） | `AMT/1e8`；`calculate_percentile(..., 250)` = 过去 250 日内 ≤ 当前值的占比（含当日） |
| 同上 | 20 日滚动年化波动率 + 其 MA5（近 250 日） | `rolling_std(PCT_CHG, 20) * sqrt(252)`（百分数口径，未 /100） |

代码里**已写好但被注释掉**的指标：

| 指标 | 依赖 | 位置 |
|---|---|---|
| 行业轮动速度（月 / 周） | `data/sw1/*.csv`（申万一级行业，列：日期、PCT_CHG） | `utils.load_speed_of_indus()`；`update_display.py`「行业轮动」段 |
| 大小盘相对强弱 | `data/801811.SI.csv`、`data/801813.SI.csv` | `update_display.py`「大小盘相对强弱」段 |
| 成分股波动率分位数 | `data/cons_of_*.csv` + `data/bench_cons_rtn_from_wind.csv` | `utils.load_hist_data_from_wind()` / `load_bench_cons()` |
| 赚钱效应（win ratio） | 同上成分股日收益 CSV | `update_display.py`「赚钱效应」段 |

## 数据源

MySQL `UpdatedData`（只读 `SELECT`）：

| 表 | 用到的列 | 用途 |
|---|---|---|
| `bench_basic_data` | `code`、`date`、`PCT_CHG`、`AMT` | 指数行情 / 成交金额；code 见 `update_display.py`（000985.CSI / 000300.SH / 000905.SH / 000852.SH / 932000.CSI / 399370.SZ / 399371.SZ） |
| `cne5` | `日期` + 10 个 Barra 因子列 | Barra 因子收益、累计净值、轮动速度 |
| `IF_data` / `IC_data` / `IM_data` | `日期`、`年化基差(%)` 等 | 期指年化基差 |

本地 CSV（`data/`，**仓库里没有**，`git ls-files` 确认）：

- `data/sw1/<行业代码>.csv`：`日期,PCT_CHG`（`load_speed_of_indus` 用 `Path("data/sw1").glob("*.csv")`）
- `data/801811.SI.csv`、`data/801813.SI.csv`
- `data/cons_of_<bench>.csv`（列 `wind_code`）、`data/bench_cons_rtn_from_wind.csv`（`date, code, PCT_CHG, ...`）

## 目录

```
update_display.py                主脚本：取数 → 画图 → display_dict → 模板 → index.html
utils.py                         连接、画图、指标（connect_to_database / plot_* / calculate_percentile / load_speed_of_* / load_bais…）
window.py                        rolling_mean / rolling_std / rolling_sum / rolling_cov / rolling_correlation（来自 YYTZ.ltd）
report_template_multipages.html  当前使用的模板（分两页）
report_template.html             单页旧模板（当前未用）
check_trading.py                 交易日判断（读 Chinese_special_holiday.txt）
Chinese_special_holiday.txt      节假日列表（一行一个 YYYY-MM-DD，只到 2025-06-02）
config.py                        读环境变量（SQL_HOST / SQL_PASSWORDS / APPID / APPKEY）
requirements.txt                 Python 依赖
index.html                       生成产物（单文件，可离线打开）
.github/workflows/update_display.yml  GitHub Actions
```

## 自动化（GitHub Actions）

- `.github/workflows/update_display.yml`：当前只有 `workflow_dispatch`（手动触发）。历史上是交易时段 `*/15` 的 cron，2025-10-20 的 `75dd23d` 删掉了。
- 两个 job：`check`（`check_trading.py` 判断交易日；手动触发时直接 true）→ `build`（`pip install -r requirements.txt` + `python3 update_display.py`）。
- secrets：`SQL_HOST`、`SQL_PASSWORDS`。
- **注意**：workflow 跑完 `update_display.py` 就结束，没有把 `index.html` 提交/发布回去的步骤（`persist-credentials: false`），所以 Actions 跑完并不会更新仓库里的 `index.html`。

## 口径与已知坑

- **as_of**：页面顶部打印「最后更新 / 结束日期」；`END_DATE = np.datetime64(datetime.now())`（依赖运行时区，workflow 里设了 `TZ=Asia/Shanghai`）。
- **上期 = T-5**：`pat = -6` 是倒数第 6 个点；汇总表列名 `上期(T{pat+1})` = `上期(T-5)`。当期或上期为负时「变化%」置空（NaN），是有意为之。
- **成交金额单位是亿元**（`AMT / 1e8`）；分位数、占比单位是 %。
- **波动率**：`rolling_std(PCT_CHG, 20) * sqrt(252)`，`PCT_CHG` 是百分数口径（未除 100），输出是「百分点」；`window.py` 的 `min_periods` 默认等于窗口。
- **基差图**：x 轴直接用 `IC_data["日期"]`，隐含 IF/IC/IM 三表日期对齐；表有缺日会错位（待修）。
- **Barra 累计净值**：取 `cne5` 最近 20 行，`cne5.iloc[0, :] = 0` 把首日收益清零后 `(1+r).cumprod()`。
- **分位数**：`calculate_percentile(data, w)` 输出长度 `len(data)-w+1`；绘图 `x_data` 取 `[-250:]`，样本不够长时 x/y 可能错位（待修）。
- `load_bais()`（tinysoft 抓基差）和 `load_hist_data()`（依赖已注释的 `H5DataBase`）是旧代码，主流程未使用。
- `requirements.txt` 里的 `window==0.0.3` 会被仓内 `window.py` 遮蔽，实际用的是本地 `window.py`。

## 待办 / 交接建议

- [ ] `index.html` 数据停在 2025-08-29：决定恢复方式（本地定时跑 / Actions 跑完 commit 回来 / Pages 发布）。
- [ ] `data/` 的 CSV 没入库：恢复「行业轮动速度」「大小盘相对强弱」「成分股波动率分位数」「赚钱效应」前先补数据源。
- [ ] 行业分散度类新指标：`load_speed_of_indus`（申万一级行业收益 rank 离散度）代码已写好、只差数据；也可加行业成交金额占比、行业收益截面 std 等。
- [ ] `check_trading.py` 的节假日表只到 2025-06-02，恢复 cron 前先更新。
- [ ] 修「基差日期对齐」「分位数 x/y 对齐」，给指标计算补单元测试。
