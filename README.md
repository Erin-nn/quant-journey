# quant-journey

Python 学习仓库，方向是量化。

本仓库记录我从 Python 基础语法，到独立完成股价路径模拟的全过程。每个知识点对应一个 .py 文件，全部亲手敲过，不复制粘贴。

> **本学期范围（2026-11-15 修订）**：
> ① 新内容到 **第 6 周（11/16–11/22，GBM 出图）为止**；② **收尾也压进 11/22 当晚**（A4 书面存档、README、最后一次 commit），不留尾巴；
> ③ **11/23 起全面停排**，转入期末复习，直到 12/27 考完；④ **停排期间保留每周 30 分钟闭卷 A4**（只做检索、不学新内容、不产生新代码），防止已学 15 条概念退化；⑤ 寒假接 pandas（Ch5–Ch10）与因子回测闭环；⑥ Ch4 的 4.5 线性代数推到**明年**，本学期不做。
>
> 期末安排（2026-11-15 核对）：**12/12 四级（第一次考）** ｜ **12/14 那周** 大英 1、大英 2 ｜ **12/18** 数学科学导论 ｜ **12/23** 程序设计 ｜ **12/27** 习概。
> 11/23–12/27 共五周，三块独立任务：**英语**（四级 + 大英 1/2，能力重叠、合并复习）、**数学**（导论）、**代码**（程序设计，复习材料即 week01–week06）。

## 文件说明

| 文件 | 周次 | 内容 |
|---|---|---|
| `week01_def_practice.py` | 第 1 周 | 星座判断封装成函数（def、return、身份证日期切片、日期真实性校验） |
| `week02_file_io.py` | 第 2 周 | 读 `ids.txt` 的身份证号，批量算星座并写入 `result.txt`（`try / except / else` 三段式异常处理） |
| `week03_grade_stats.py` | 第 3 周 | 成绩统计脚本：读 `grades.csv` → 算总分/平均分 → 按平均分排名 → 写 `grades_result.csv` |
| `week03_list_practice.py` | 第 3 周 | 列表操作七项练习（索引与切片、`len`、`append`/推导式、`sum`、平均分、排序、字符串排序陷阱） |
| `week04_numpy_basics.py` | 第 4 周 | NumPy 入门：数组创建（`np.array` / 数据 vs 形状）、四个属性、dtype 提升、`reshape`、逗号索引、视图 vs 拷贝、布尔索引、花式索引、转置 `.T`、ufunc（`sqrt`/`log1p`/`maximum`）、`np.where` |
| `week04_numpy_random.py` | 第 4 周 | 伪随机数（第 2 版 Ch4.6）：`RandomState` 的可重复性（同种子同结果）、`random_sample`/`randint`/`normal`/`choice`/`permutation`、`mean`/`std` 与年化、蒙特卡洛估 π |
| `week05_numpy_io.py` | 第 5 周 | 统计方法与文件 IO：`cumsum`/`cumprod` 与净值口径、`axis` 方向、线性加总 vs 复利的偏差、`np.save`/`np.load`/`np.savez`、matplotlib 出图与 `savefig` |
| `week06_gbm_mc.py` | 第 6 周 | 随机漫步 + GBM：±1 步长与 `cumsum`、多路径与 √N 验证、对数收益 `(μ−0.5σ²)dt + σ√dt·z` → `exp(cumsum)` → 价格、一万条路径期末分布、`0.5σ²` 对照实验、两张图 |
| `random练习.py` | 计划外 | random 库练习（randint / randrange / choice） |
| `ids.txt` | — | 第 2 周测试输入：11 条合法 + 2 条非法（长度不足、日期越界） |
| `result.txt` | — | 第 2 周输出，运行 `week02_file_io.py` 生成（生成物，已 gitignore） |
| `grades.csv` | — | 第 3 周测试输入：10 名学生 × 3 门科目（含 92.5 这类小数成绩） |
| `grades_result.csv` | — | 第 3 周输出，运行 `week03_grade_stats.py` 生成（生成物，已 gitignore） |
| `nav.npy` / `*.npz` | — | 第 5 周产物，运行 `week05_numpy_io.py` 生成（已 gitignore） |
| `nav_curve.png` | — | 第 5 周交付物，净值曲线图（生成物，已 gitignore；约 27 KB） |
| `gbm_paths.png` | — | 第 6 周交付物，50 条 GBM 路径扇形图（生成物，已 gitignore；约 254 KB） |
| `gbm_hist.png` | — | 第 6 周交付物，期末价右偏分布 + 理论均值线（生成物，已 gitignore；约 19 KB） |

## 如何运行

第 1–3 周只用标准库，任意 Python 3 都能跑。**第 4 周起依赖 numpy**，必须用仓库内的虚拟环境 `.venv`（已 gitignore，不随仓库分发，克隆后需自建）。

方式一：先激活，再跑（推荐，之后的 `pip install` 也会装进这里）

```bash
cd quant-journey
source .venv/bin/activate
python week04_numpy_basics.py
```

方式二：不激活，直接用环境里的解释器

```bash
.venv/bin/python week04_numpy_basics.py
```

各脚本用途：

```bash
python week01_def_practice.py   # 单条身份证号 → 星座
python week02_file_io.py        # 批量：ids.txt → result.txt
python week03_grade_stats.py    # 成绩统计：grades.csv → grades_result.csv
python week04_numpy_basics.py   # NumPy 数组创建、属性、索引切片、ufunc 与 where
python week04_numpy_random.py   # 伪随机数：可重复性、分布抽样、蒙特卡洛估 π
```

克隆后重建环境（一次性）：

```bash
python3 -m venv .venv
.venv/bin/python -m pip install numpy pandas matplotlib -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## 学习进度

- [x] **第 1 周**：def 函数、return 返回值、身份证日期切片、日期合法性校验（`datetime.date`）
- [x] **第 2 周**：文件读写（`with open`）、异常处理（`try / except / else`）
- [x] **第 3 周**：成绩统计脚本（读 CSV → 总分与平均分 → 按平均分排名 → 写 CSV）—— 10/28 完成，10/29 补充小数成绩支持并扩至 10 人
  - [x] Ch6 6.2 列表：索引与切片、`len`、`append` 与列表推导式、`sum` 与类型转换、平均分 `round`
  - [x] Ch6 6.2 排序：元组列表 + `reverse=True`；多级排序 `key=lambda x: (x[0], -x[1])`
  - [x] Ch6 6.3 实例9 基本统计值计算（阅读）
  - [x] Ch6 6.4 字典类型和操作（阅读；字典练习从简，正式脚本用列表即可）
  - [x] Ch7 7.4 / 7.5 CSV 读写（`csv.reader` / `csv.writer`，含表头分离与 `newline=""`）
  - [x] 正式脚本：`grades.csv` → 排名 → `grades_result.csv`

> 第 4 周起换教材：改用 Wes McKinney《Python for Data Analysis》**第 2 版**（中文在线版 `wizardforcel.gitbooks.io/pyda-2e`，章号体系与前面的嵩天教材不同，以下一律标该书第 2 版章号）。注意第 2 版与第 3 版的 Ch4 小节编号不同：第 3 版把伪随机数从 4.6 提前到 4.2，并与 ufunc 对调。**进 Ch5（pandas）前换第 3 版**，因为第 2 版对应 pandas 0.20，`df.append`、`.ix` 在本机 pandas 3.1.0 已不存在。

- [x] **第 4 周**：NumPy 基础（Ch4，第 2 版编号）—— 11/09 收尾，余下 4.3 统计方法 / 4.4 文件 IO / 4.5 线性代数 / 4.7 随机漫步拆入第 5–7 周
  - [x] 4.1 创建与属性：`np.array` 吃**数据**不吃形状（形状给 `zeros`/`ones`/`arange`/`eye`），`shape`/`ndim`/`size`/`dtype` 四属性，dtype 统一提升，`reshape` 返回新数组
  - [x] 4.1 索引与取值：基本切片、二维逗号索引 `b[:, 1]`、布尔索引 `r[r > 0]`、花式索引 `a[[0, 2]]`
  - [x] 4.1 视图与拷贝：切片和 `.T` 是视图（改它原数组跟着变），布尔索引与花式索引是拷贝；`.copy()` 可断开
  - [x] 4.2 通用函数：`np.sqrt`（负数 → `nan` + RuntimeWarning）、`np.maximum`（逐元素截断，区别于聚合的 `np.max`）、`np.abs`；`np.log1p(x)` ≡ `ln(1+x)`，x 在 1e-16 量级时 `log(1+x)` 归零而 `log1p` 正确
  - [x] 4.3 将条件逻辑表述为数组运算：`np.where(ret > 0, 1, -1)`；单参数返回**元组** `(array([0, 3]),)`；非短路——两分支先完整求值再挑选，故 `1/ret` 仍触发除零 Warning
  - [x] 4.6 伪随机数生成：`RandomState(seed)` 可重复（同种子同结果，`np.array_equal` 验证）、`random_sample`/`randint`/`normal`/`choice`/`permutation`；`mean`/`std` 与年化（收益 ×252、波动 ×√252）；蒙特卡洛估 π（`4 × inside.mean()`）

- [x] **第 5 周（11/09–11/15）NumPy 收尾 A：统计方法 + 数组文件 IO + 第一张图** —— 文件 `week05_numpy_io.py`（11/14 完成）
  - [x] 概念 1 `cumsum` / `cumprod`：累计和 vs 连乘，`axis` 在二维下的方向；累计收益 ↔ 复利净值
  - [x] 概念 2 数组文件 IO：`np.save` / `np.load`（`.npy` 二进制，保形状与 dtype）、`np.savez` / `np.savez_compressed`（多数组打包成 `.npz`，按键取值）；`np.save` 自动补 `.npy` 后缀而 `np.load` 必须写全名
  - [x] 概念 3 matplotlib 第一次出图：`figure` / `plot` / `title` / `xlabel` / `savefig` / `plt.close()`；标签用英文（默认字体无中文字形）；`show` 阻塞、脚本化出图只用 `savefig`
  - [x] 交付物 `nav_curve.png`：一组日收益率 → `cumprod(1 + r)` → 净值曲线（`figsize=(8,4)`、`linewidth=2`、`marker="o"`、`grid`）→ `savefig(dpi=100)`，实测 27,154 字节
  - 验收：净值末值 = `∏(1+r)`（手算对照）；`.npy` 存后读回 `np.array_equal` 为 True；`.npz` 能按 `arch["b"]` 取回且 `arch.files` 列出全部键；png 生成且带标题坐标轴

- [x] **第 6 周（11/16–11/22）NumPy 收尾 B：随机漫步 + GBM + 期末分布** —— 文件 `week06_gbm_mc.py`（11/21 完成，本学期编程收尾）
  - [x] 概念 1 随机漫步（4.7 教材版）：±1 步长 + `cumsum`；1000 步终值 `std = 31.01`，对照理论 `√1000 = 31.62`
  - [x] 概念 2 GBM 股价路径：对数收益 `(μ−0.5σ²)·dt + σ·√dt·z` → `cumsum` → `exp`，`S_t = S0·exp(...)`；路径恒正（实测最小 47.80）
  - [x] 概念 3 期末价格分布：`plt.hist(bins=70)`，右偏 = 对数正态；对照理论均值 `S0·exp(μT)`（均值 110.56 > 中位数 108.21）
  - [x] 交付物 `gbm_paths.png`（253,585 字节）+ `gbm_hist.png`（19,081 字节），含红色虚线标理论均值 110.52
  - 验收（11/10 定稿）：直方图**明显右偏**；实测期末均值与理论 `S0·exp(μT)` 误差 **< 3%**；**任一路径最小值 > 0**；漂移项必须减 `0.5σ²`（不减会偏高约 2%）

- [ ] **第 7 周及以后（明年，本学期不做）**：4.5 线性代数（`np.dot` / `inv` / `solve` / `svd`）—— 协方差矩阵、回归都依赖它

## 周小结（第 5 周，11/09–11/15）

- **最大收获**：接触到一批新的数组运算函数（`cumsum` / `cumprod` 这类"累积"操作），弄清了它们和聚合函数（`sum` / `mean`）的区别。
- **最大漏洞**：**调用函数时不知道括号里能填什么参数**。之前全靠别人报参数名，一旦没人报就写不出来。
  对策：第 6 周起，每一步都先用 `help(函数名)` 看签名与 `Parameters`，不再由 AI 逐条报参数名。
- **闭卷 A4（首次，11/15）**：概念 3.5/5、坑 1.5/3、例子 0/1，合计约 5/9。空白项集中在「偏差来源」与「相对路径 / cwd」两处——都是反复讲过、亲手调过代码，但独立复述时写不出来的点。
- 11/15 当日自查重测了上述 5 条缺口，自评通过；因未留下书面内容，掌握度表本轮**不升级**，待下次 A4 书面验证后再改 ✅。

## 周小结（第 6 周，11/16–11/22，本学期编程收尾）

- **交付**：`gbm_paths.png`（50 条路径扇形图）、`gbm_hist.png`（期末价右偏分布 + 理论均值线），以及 111 行的 `week06_gbm_mc.py`（四段：随机漫步 → 多路径 √N → GBM 单路径 → 多路径 + 对照实验）。
- **核心验证**：带 `0.5σ²` 修正的期末均值 **110.557**，相对理论值 `S0·exp(μT) = 110.517` 误差 **+0.04%**；故意漏掉该项后均值 **112.791**，误差 **+2.06%**。两者差 2.234，与理论预测 `exp(0.5σ²T)−1 = 2.02%` 吻合。
- **最大收获**：从"能跑通"走到"知道它代表什么"。两张图分别回答「可能怎么走」（过程）与「最后会在哪」（终局）；分位数把模型变成风险度量（5% 分位 78.51 = VaR；预期收益 +10% 但一年后仍有 33.7% 概率亏钱）。
- **最大漏洞**：**能用数字验证，但还不能主动解释业务含义**——直到自己发问"这些数代表什么"才被迫想通。今后每完成一个模型，先问一句「它回答什么业务问题」。
- **踩坑**：`plt.plot(price4[:50])` 把二维数组按列画（横轴变行号），应为 `.T` 或逐条循环；变量改名 `path1→path2` 漏改使用处导致 `IndexError`（第三次同类问题）。

## 知识掌握度表

三态：✅ 已验证（闭卷复述准确）/ 🟡 部分掌握（复述过但不完整，或只有代码未复述）/ ⬜ 未验证。**「能闭卷复述」只有在周日 A4 闭卷测过之后才能打勾**，否则一律 ⬜。

| 概念 | 能写 | 能闭卷复述 | 最近复习 | 证据来源 |
|---|---|---|---|---|
| ndarray 创建与属性（数据 vs 形状） | ✅ | ⬜ | 11/04 | `week04_numpy_basics.py` |
| `reshape` 返回新数组 | ✅ | ⬜ | 11/04 | `week04_numpy_basics.py` |
| 索引切片 / 逗号索引 / 降维 | ✅ | ⬜ | 11/04 | `week04_numpy_basics.py` |
| 视图 vs 拷贝（切片、布尔、花式） | ✅ | ⬜ | 11/04 | `week04_numpy_basics.py` |
| ufunc（`sqrt`/`log1p`/`maximum`）与 `nan` 静默 | ✅ | ⬜ | 11/05 | `week04_numpy_basics.py` |
| `np.where`（条件赋值、非短路、返回元组） | ✅ | ⬜ | 11/05 | `week04_numpy_basics.py` |
| 伪随机数与可重复性（`RandomState`） | ✅ | ⬜ | 11/06 | `week04_numpy_random.py` |
| 分布抽样（`normal`/`choice`/`permutation`） | ✅ | ⬜ | 11/06 | `week04_numpy_random.py` |
| `mean`/`std` 与年化（×252、×√252） | ✅ | ⬜ | 11/06 | `week04_numpy_random.py` |
| 蒙特卡洛（`4 × inside.mean()`） | ✅ | ⬜ | 11/06 | `week04_numpy_random.py` |
| `cumsum` / `cumprod` 与净值口径 | ✅ | 🟡 | 11/15 | `week05_numpy_io.py` |
| `axis` 方向（消掉第 k 维） | ✅ | 🟡 | 11/15 | `week05_numpy_io.py` |
| 数组文件 IO（`np.save`/`np.load`/`np.savez`） | ✅ | 🟡 | 11/15 | `week05_numpy_io.py` |
| matplotlib 出图（`figure`/`plot`/`savefig`） | ✅ | ✅ | 11/14 | `week05_numpy_io.py` |
| 线性加总 vs 复利净值的偏差来源 | ✅ | ⬜ | 11/15 | `week05_numpy_io.py` |
| 随机漫步与 √N（多路径 `cumsum`） | ✅ | 🟡 | 11/22 | `week06_gbm_mc.py` |
| GBM 路径（`exp(cumsum)` 还原价格） | ✅ | ⬜ | 11/21 | `week06_gbm_mc.py` |
| `0.5σ²` 漂移修正与对照实验 | ✅ | ⬜ | 11/22 | `week06_gbm_mc.py` |
| 期末价右偏分布与分位数（VaR） | ✅ | ⬜ | 11/21 | `week06_gbm_mc.py` |
| `sum` 与 `cumsum`：聚合 vs 累积 | ✅ | 🟡 | 11/22 | `week06_gbm_mc.py` |
| 波动损耗（`r²/2` ↔ `σ²/2`） | ✅ | 🟡 | 11/22 | `week06_gbm_mc.py` |

「能写」的判定标准：该文件跑通且验收项全过。「能闭卷复述」的判定标准：周日 A4 上不查资料能写出定义 + 一个最小可跑例子。二者分开记，不互相顶替。

**A4 记录**：11/15 首次 5/9（概念 3.5/5、坑 1.5/3、例子 0/1）；11/22 第二次 2.5/4（①🟡 ②🟡 ③⬜ ④✅）；**停排期 W1（11/29）1.5/5**（①🟡 ②⬜ ③🟡 ④🟡 ⑤⬜）。得分只用于定位缺口，不折算平时分。

**W1 主要失分点**：`np.array((2,3))` 仍被当成 2×3 矩阵（实为一维 `[2 3]`，即易错点第 1 条）；`reshape` 未答；切片只写“用 `[]` 切片”，未提逗号分隔维度。

**W2（12/05）1.5/5**：①🟡 ②⬜ ③🟡 ④⬜ ⑤⬜。空白集中在「花式索引」「ufunc」「例子」。
**连续两周卡在同一个位置，根因不是记不住知识，而是「术语 ↔ 内容」没绑上**：看易错点表时知道 `log1p` 的坑，但想不起“ufunc 这个词指的是哪一类函数”。→ 已新增「术语对照」小节，做 A4 前先扫它，再看易错点。

**W3（12/13）2.5/5**：①✅（`np.where` 三参数 + 单参数返回元组，完整）②⬜（可重复性未答）③✅（状态推进准确）④🟡（分布抽样表述含糊）⑤🟡。
**进步点：术语对照起作用，`np.where` 与「状态推进」两条答得干净。**
**仍存问题：⑤ 例子写成了「同一生成器连抽两次」（`5, 0` 不同），演示的是状态推进；题目要的是「两个同种子生成器各抽一次」（`5, 5` 相同），验证可重复性。→ 概念边界（可重复 vs 状态推进）分得清单个，但放到例子里会用错。

## 停排期 A4 轮转表（11/23–12/27，每周 30 分钟）

目的：五周不碰 NumPy 手感会掉，而寒假接 pandas 时最大的坑正是「不知道函数参数」。A4 只做**闭卷检索**，不学新内容、不写新代码，因此不违反「编程降速」。

节奏：20 分钟写 + 10 分钟对照；写不出的标红，下周回看 5 分钟。

| 周次 | 日期 | 考点（5 题） |
|---|---|---|
| W1 | 11/23–11/29 | ndarray 创建与属性 · `reshape` · 基本索引切片 · 视图 vs 拷贝 · **例子**：造 2×3 数组并取整列 |
| W2 | 11/30–12/06 | 布尔索引 · 花式索引 · 转置 `.T` · ufunc（`sqrt`/`log1p`/`maximum`）· **例子**：把含负数的数组截断为零 |
| W3 | 12/07–12/13 | `np.where`（含非短路） · `RandomState` 可重复性 · 状态推进 · 分布抽样 · **例子**：同种子两次抽样比对 |
| W4 | 12/14–12/20 | `mean`/`std` 与年化 · `cumsum`/`cumprod` 口径 · `.npy`/`.npz` · 相对路径 vs `BASE` · **例子**：三天收益算净值与累计收益 |
| W5 | 12/21–12/27 | 蒙特卡洛估 π · `savefig` vs `show` · 偏差来源（−r²/2） · `axis` 消维 · **例子**：`cumsum` 与 `cumprod` 末值对比 |

容错：考试当周（12/12 四级、12/14 大英、12/18 导论、12/23 程序设计、12/27 习概）可顺延到次日，但**不允许跳过整周**——跳过一周之后基本就断了。

## 异常处理的三条实践原则

教材只讲语法，这三条是踩坑之后总结的：

1. **优先捕获具体类型，不要用 `except Exception` 一把兜**。宽捕获会把「代码里的 bug」伪装成「数据有问题」——实测：`int(x) / 0` 抛 `ZeroDivisionError`，窄捕获让它穿透、立刻暴露 bug；宽捕获返回「输入不是数字」，把 bug 藏起来。
2. **一个 `try` 只放「逻辑上不可分割的一步」**。判断标准：这几句是否要么全成功、要么全失败；失败后我是否知道下一步做什么；`try` 里有没有不会抛目标异常的语句。
3. **成功路径放 `else`，不要堆在 `try` 末尾**。`else` 只在 `try` 未抛异常时执行，这样 `try` 里只剩真正可能出错的那一句，定位零成本。

`week02_file_io.py` 就是这三条的应用：长度校验用 `if ... continue` 提前拦掉（不依赖异常），`try` 里只有 `con = constellation(sid)` 一句，成功走 `else`，失败走 `except`。

## TODO

- [x] `constellation()` 加日期**范围**校验（13 月、1 月 32 日等）—— 已完成
- [x] `constellation()` 加日期**真实性**校验（2 月 29 日、4 月 31 日等）—— 已完成，实际用 `datetime.date(year, month, day)`，比 calendar 更简洁
- [ ] random 深化留到 numpy 阶段（第 6–8 周）
- [x] 生成 `grades_result.csv` 后，将其加入 `.gitignore`（生成物不提交）—— 已完成
- [ ] `week03_grade_stats.py` 加字段数校验（`len(r) != len(header)` 时跳过该行），防止 CSV 缺列导致整行静默错位

## 七个易错点备忘

1. **列表的 `+=` 是 `extend` 不是 `append`** —— `names += "张三"` 会把字符串拆成 `['张','三']`，必须用 `append()` 或 `+= ["张三"]`。
2. **二维列表两层索引** —— 第一个方括号选「行」，第二个选「字段」。表头只影响**行索引**，列索引 `0` 永远是第一列。`rows[0][1:]` 是第一个人的三科成绩，`rows[1:4]` 是第 2 行到末尾的所有行。
3. **字符串排序按字典序** —— `sorted(["92","88","100"])` 得到 `['100','88','92']`。任何比较、求和、排序前必须先 `int()` 或 `float()`。
4. **容器与临时变量要起明显不同的名字** —— `scored` 与 `scores` 只差一个字母，极易看错并导致打印错变量。累积用 `ranking` / `result`，单轮临时用 `scores` / `row`。另外 `list.sort()` 原地修改并返回 `None`，写成 `x = x.sort()` 会把列表冲成 `None`。
5. **结果行以姓名开头时，排序必须用 `key`** —— `result.sort(reverse=True)` 会按姓名字典序排，不报错但结果错。须写 `key=lambda x: x[-1]`。
6. **`TypeError` 与 `ValueError` 是并列类型，互不继承** —— `except ValueError` 抓不到 `TypeError`（如参数个数不对、类型不匹配），会导致程序直接崩溃。调用库函数前先确认参数个数：`datetime.date` 需要 3 个参数 `(year, month, day)`。
7. **CSV 少一列会导致整行静默错位** —— `csv.writer` 不做列数校验，某行字段数比表头少时，该行后续列全部左移，不报错。读 CSV 后应先校验 `len(r) == len(header)`。

## 术语对照（英文 ↔ 中文 ↔ 一眼认出）

做 A4 或读报错时先扫这张表：**先认出词，再想内容**。很多“想不起来”其实是卡在词上，不是卡在知识上。

| 术语 | 中文 | 一眼认出 |
|---|---|---|
| ndarray | N 维数组对象 | `np.array([1,2,3])` 的类型，不是 Python 的 list |
| dtype | 数据类型 | `float64` / `int64`；有浮点就整体升级 |
| **ufunc** | **通用函数（逐元素运算）** | `np.sqrt` / `np.log1p` / `np.maximum` / `np.abs`；形状不变 |
| aggregation | 聚合（压掉一维） | `sum` / `mean` / `max` / `std` |
| accumulation | 累积（长度不变） | `cumsum` / `cumprod` |
| view | 视图（共享内存） | 基本切片、`.T`；改它原数组跟着变 |
| copy | 拷贝（独立内存） | 布尔索引、花式索引、`.copy()` |
| fancy indexing | 花式索引 | `a[[0, 2]]`，可乱序可重复，**返回拷贝** |
| broadcasting | 广播 | `(3,1) + (1,4)` 自动扩成 `(3,4)` |
| axis | 轴 / 维度方向 | `axis=0` 消掉行，`axis=1` 消掉列 |
| drift | 漂移（趋势项） | GBM 里 `(μ − 0.5σ²)dt` |
| volatility | 波动率 | `σ`；年化 0.20 对应日波动 `σ/√252` |
| log return | 对数收益 | `ln(P_t / P_{t-1})`，可加，所以能 `cumsum` |
| GBM | 几何布朗运动 | 股价按比例随机游走，价格恒正 |
| VaR | 在险价值 | 期末价的 5% 分位（本例 78.51） |

## NumPy 的十五条易错点（第 4–6 周）

1. **`np.array()` 的参数是数据，不是形状** —— `np.array((2, 3))` 得到一维 `[2 3]`，不是 2×3 矩阵。要 2×3 得传嵌套列表 `np.array([[1,2,3],[4,5,6]])`；只有 `zeros`/`ones`/`empty`/`random.randn` 才接收形状元组。
2. **`reshape` 返回新数组，不修改原数组** —— `a.reshape(2,3)` 单独一行等于空转，必须 `print(...)` 或赋值接住。注意方向相反的例子：列表的 `.sort()` 原地改并返回 `None`，numpy 的 `.sort()` 原地改、`np.sort()` 返回副本，两套语义不要混。
3. **0 维 ≠ 1 维** —— `np.array(10)` 是 0 维标量数组，打印为 `10`（无方括号）；`np.array([10])` 才是长度为 1 的一维数组，打印为 `[10]`。
4. **不要用内置名当变量名** —— `list = np.array(10)` 之后，内置 `list` 类型被覆盖，后续 `list(...)` 全部失效。同理别用 `sum`、`max`、`dict`、`id`、`type`。
5. **三类索引的「视图 / 拷贝」语义不同，必须分开记** —— `np.shares_memory` 实测：

   | 写法 | 返回 | 改它会不会动原数组 |
   |---|---|---|
   | `a[1:4]` 基本切片 | 视图 | **会** |
   | `a[a > 5]` 布尔索引 | 拷贝 | 不会 |
   | `a[[0, 2]]` 花式索引 | 拷贝 | 不会 |

   要断开视图一律 `.copy()`。`.T` 也是视图，属同一类问题。

6. **取整列会降维，`(3,)` 不是 `(3, 1)`** —— `b[:, 1]` 形状是 `(3,)`（1 维，长度 3），`b[:, 1:2]` 才是 `(3, 1)`（2 维，3 行 1 列）。后果实测：`(3,1) + (3,)` 会广播成 `(3, 3)` 矩阵，本来只想加一列却得到一个外积表。要保持二维身份就用切片 `b[:, 1:2]`。

7. **ufunc 对非法输入返回 `nan`，只发 Warning 不抛异常** —— `np.sqrt(-1)` → `nan` + `RuntimeWarning: invalid value encountered in sqrt`；`np.log(0)` → `-inf`（除以零 Warning）、`np.log(-1)` → `nan`。`try/except` 抓不到任何东西，程序继续跑，结果被 `nan`/`-inf` 污染（求均值、排序、净值曲线全崩）。**唯一有效的防线是不让非法值进数组。**

8. **`np.where` 不是 `if`，两个分支都会先算完** —— `np.where(ret != 0, 1/ret, 0)` 里 `1/ret` 会先对整个数组求值（含 0），所以结果虽对，`RuntimeWarning: divide by zero` 照样出。要真防除零，必须先把分母的 0 换掉。另：单参数 `np.where(cond)` 返回**元组** `(array([...]),)`，不是数组，一维取下标要写 `[0]`。

9. **`log1p(x)` 是 `ln(1+x)`，不是 `ln(x)`** —— 比较两种算法必须写成 `np.log(1 + x)` vs `np.log1p(x)`。实测 x=1e-16 时：`np.log(1 + 1e-16)` = `0.0`（`1+1e-16` 被舍入成 `1.0`），`np.log1p(1e-16)` = `1e-16`，相对误差 100%。x=0.05 这种常规量级两者只差在第 16 位小数，看不出差别。

10. **生成器和抽样结果必须是两个变量** —— `rng = np.random.RandomState(42).normal(0, 0.01, 1000)` 之后 `rng` 已经是**数组**，再写 `rng.randint(...)` 报 `'numpy.ndarray' object has no attribute 'randint'`。正确写法：`rng = np.random.RandomState(42)` 留作生成器，`returns = rng.normal(...)` 存结果。这是「变量名被复用去装别的东西」的第三次（前两次：`list = np.array(10)`、`rng1` 装数组）。

11. **同一个生成器连续抽样，结果必然不同（状态会推进）** —— 想复现书上/参考的输出，必须**新建**生成器从初始状态出发。实测 `RandomState(0)`：直接 `randint` 得 `[44 47 64 67 67 …]`，先抽过 1000 个 normal 再 `randint` 得 `[96 38 31 22 91 …]`。种子只决定起点，不决定第几次调用。

12. **numpy 和 pandas 的 `std()` 分母不同** —— numpy 默认除以 `n`（总体标准差），pandas 默认除以 `n-1`（样本标准差，`ddof=1`）。实测同一组 5 个数：`np.std` = 0.027276，`pd.Series.std()` = 0.030496，差 12%。numpy 要样本标准差写 `std(ddof=1)`。

13. **相对路径依赖「当前工作目录」，不是脚本所在目录** —— 脚本里写 `"nav.npy"`、`"grades.csv"`，路径相对 cwd 解析。从 `/` 启动时：写落到只读根卷报 `OSError: [Errno 30] Read-only file system`，读则在 `/` 下找不到文件报 `FileNotFoundError`。**同一病根，两个症状**；判断前先跑 `pwd`。彻底解法是 `BASE = Path(__file__).parent` 再用 `BASE / "name"` 拼路径。

14. **`np.` 还是 `rng.`？看它产不产生随机数** —— **会产生随机数（抽样）的挂在生成器上**：`rng.normal` / `rng.choice` / `rng.randint` / `rng.random_sample` / `rng.permutation`；**纯计算的放 `np` 下**：`np.cumsum` / `np.exp` / `np.sqrt` / `np.where`。第三类是数组方法（`a.mean()` / `a.sum()`），与 `np.xxx(a)` 通常等价。
    三个抽样函数怎么选：**要连续任意值 → `normal`；要从几个固定选项里挑 → `choice`；要整数区间（左闭右开）→ `randint`**。
    不确定时 `help(函数名)` 看第一句：以 “Draw samples from…” 开头的是抽样（属 `rng`），以 “Return the…” 开头的是计算（属 `np`）。

15. **`randint` 在 numpy 和内置 `random` 里语义不同：一个右开、一个闭** —— numpy 的 `rng.randint(low, high)` 是**左闭右开**，实测 `randint(-1, 1)` 只得到 `[-1 0]`，`randint(0, 1)` 只得到 `[0]`（退化成单一值）；Python 内置 `random.randint(a, b)` 是**两端都闭**，`randint(-1, 1)` 得到 `-1 0 1`。
    别单独记这一点，记**全局规则**：numpy 里凡是"区间"右端一律不含 —— `arange(5)` 给 0–4、`a[:5]` 取 5 个元素、`randint(0, 2)` 给 0/1，三处同一规则。

## 目录约定

练习文件放仓库根目录，命名 `weekNN_主题.py`，`weekNN_` 为周次前缀（`week01_def_practice.py`、`week02_file_io.py`、`week03_grade_stats.py` …）。

用 `week` 前缀而不是纯数字，是因为数字开头的文件名无法被 `import`，以后复用函数会报 SyntaxError。

计划外练习不占编号（如 `random练习.py`）。

**输入提交，输出忽略**：`ids.txt`、`grades.csv` 是输入，要提交；`result.txt`、`grades_result.csv` 是程序产物，已 gitignore。

## 关于

作者：erin_nn（GitHub: [Erin-nn](https://github.com/Erin-nn)）
