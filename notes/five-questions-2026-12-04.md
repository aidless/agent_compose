# 五问 · agent_compose（full 级，2026-12-04）

> 题面：`python3 scripts/five_questions.py prompt --project agent_compose`（五条 + 通用约束）。
> 基线 commit `b165a16`。动手前工作树里有**别人未提交的** `paper/main.tex` 修改（一行 STATUS 注释，README 的 MERGE CANDIDATE 标记），本轮没碰它，也没把它加进 commit。
> `python3 scripts/resource-guard.py --check` → exit 0（首次调用瞬时 rc=2，复测 0）。
> 所有实验都在 `/tmp/fq/compose`（本仓副本，`data/` 与 `results/` 可随意覆盖）里跑；真仓只留最终改动。
> 命令前缀统一：`PYTHONPATH=src`（src-layout，未 `pip install -e .` 时必须加，见基线表第 1 行）。

## 基线（改任何东西之前）

| 命令 | 关键输出原文 | 墙钟 |
|---|---|---|
| `python3 -m pytest tests -q` | `ModuleNotFoundError: No module named 'agent_compose'` ×5，`Interrupted: 5 errors during collection` | 1.0s |
| `PYTHONPATH=src python3 -m pytest tests` | `41 passed, 1 warning in 6.44s`（空载）/ `41 passed, 1 warning in 17.91s`（共享机有并发会话时）；注意 pyproject 的 addopts 已带 `-q`，再传 `-q` 成 `-qq` 会吞掉汇总行 | 8.8s / 20s |
| `python3 eval/run_cases.py` | `20/20 cases passed` | 0.4s |
| 逐步骤（`generate` / 5×`evaluate --split all` / `bootstrap_ci` / `statistical_eval` / `make_cd_diagram` / `make_figures`） | 1.60 / 1.56+0.83+1.73+0.99+1.07 / 3.35 / 4.70 / 2.58 / 6.10 s | **24.51s 合计** |
| `python3 scripts/run_all.py --skip-llm` | `FileNotFoundError: [Errno 2] No such file or directory: 'python'`（修复前，0.32s 即崩） | — |
| 同上（修复后，共享机有其它会话时） | `✓ 10 个 STEP 全 OK`，`TOTAL 70.41 s`，exit 0 | 70.4s |
| `generate.py --seed 42` 后再比 `data/generated/{val,test_productivity}.jsonl` | 与动手前**逐字节相同**（`cmp -s` 无输出） | — |

## 一、性能 ×100

**裁决：不采纳。** 理由：整条复现链路只有 24.5s，100× = 0.245s，物理上不可能；实测最大的真收益是 1.42×（且集中在 JSON 序列化），把它说成 100× 就是第 2 条禁的凑数。

证据：

1. **基线**：单 split 400–600 任务 0.83–1.73s（≈1.5–2.5 ms/任务）；全链路 24.51s（明细见基线表）。
2. **profile（决定性）**：cProfile 下 `evaluate.py --agent react --split test_systematicity` 13.40s，其中 `runner.py:111(save_results)` cum 9.95s = **85%** 的可测量时间花在把整份 trace 序列化：`json.dumps(..., indent=2)`（`json/encoder.py:183(encode)` 9.89s）。真正的评测逻辑（agent + simulator + metrics）只有 ~1.8s。
3. **序列化本身**：对一份真实工件（`results/react_test_systematicity.json`，600 任务、2.47MB）5 次中位：
   - `indent=2` → **503.6 ms / 2.38 MB**
   - `ensure_ascii=False, separators=(",", ":")` → **72.4 ms / 1.32 MB**
   - = **6.95× 快、1.80× 小**（同内容，只是不缩进）。
4. **端到端倍数**：把 `runner.py` 的 dumps 换成 compact 后，`evaluate.py --agent react --split all`（1800 任务、4 个工件）3 次最小 3.71s → **2.62s = 1.42×**。全链路 24.5s → 约 22.7s（1.08×）。
5. 剩余瓶颈：`make_figures` 6.1s + `statistical_eval` 4.7s 基本都是 import matplotlib/scipy 的固定成本，砍不动；再往下就是评测逻辑本身，1.5ms/任务里没有低垂果实。

未做的更大收益（有代价，未采纳）：把 trace 的 `results[].output` 从工件里去掉可再省约一半体积，但 `scripts/analyze_errors.py:49-75` 要用 output 重建 trace → 属削功能面，不做。

## 二、删掉一半代码、功能不变

**裁决：不采纳。** 理由：全仓 5977 行、重复函数体只有 1 组，没有可删的一半；唯一成规模的两处是两份 LaTeX 论文和 4 个占 73 行的根目录脚本，删它们属于改研究流程，不是瘦身。

证据：

- AST 普查（`/tmp/fq/census2.py` 同款脚本）：51 个 .py、**5977 行**、分布在 `src/` 2726、`scripts/` 2392、`tests/` 622、根 73。
- 重复函数体（≥3 行、逐字相同）：**1 组** —— `scripts/run_multiseed.py::run` 与 `scripts/external_validity.py::run`。
- `tools/` 37 个 JSON vs `tools_ext/` 21 个 —— 是**不同工具集**（扩展实验），不是副本；`templates/` 只有 1 个 `task_templates.yaml`，没有模板副本。
- 两处真实重复（不建议本轮删）：`paper/main.tex` 468 行 与 `paper_tmlr/main.tex` 435 行（TMLR 版本 + `build_r16/`），合并需论文 owner 决定；根目录 `run_fc_200.py`/`run_react_200.py`/`run_fc_200_robust.py`/`run_llm_multiseed.py` 共 73 行，可并进 `scripts/`。

## 三、找出所有边界与漏洞

**裁决：采纳（2 项已修，4 项新增 + 1 项确认既有记录）。**

### 1）[高] `results/` 里的数字**不能**由当前代码 + 当前数据复现

| 工件 | 仓库里的值 | 我复现的值 | 差异 |
|---|---|---|---|
| `results/react_summary.json` → `test_productivity.tsr` | 0.5417 | **0.5333** | 5/600 个任务从 `tsr=1.0` 翻成 `0.0`；`n_calls` 两边都是 10、总调用数都是 6000 |
| `results/chain_aware_summary.json` → `test_productivity.tsr` | 0.4517 | **0.4433** | — |
| `results/chain_aware_summary.json` → `val.aba` | 0.2199 | **0.2911** | `val` 的 `tsr/tca/coc` 全同，只有 `aba` 不同 |
| `results/chain_aware_val.json` 逐任务 | — | — | `n_calls` 不同的任务 **100/400**（总调用 1132 vs 1112），`aba` 不同 157 个 |

- 先排除了三类“我自己造成的”怀疑：①同机连跑 3 次完全相同（`aba=0.291111111111` ×3）→ 代码确定；②`PYTHONHASHSEED` 0/0/12345 三跑相同 → 与哈希随机无关；③`data/generated/*.jsonl` 与边界前的副本逐字节相同 → 数据没变。④`git log -1` 显示代码与工件都在同一个 import commit（`8597afb`），所以不是“代码改了没重跑”。
- 结论：**工件不是当前 HEAD 代码+数据的输出**（根因未定位：仓里只有 20 个 commit，工件应当是 import 前的旧工作树产物）。影响：`scripts/make_figures.py` 与 paper Table 1 都直接读 `results/*_summary.json`。
- 现测 5 个 agent 的 productivity TSR：react 0.5333 / reflexion 0.5333 / native_fc 0.1917 / plan_execute 0.0983 / chain_aware 0.4433 → 四个 baseline 均值 **0.3392**（论文摘要写 0.37，Table 1 自身均值 0.3475）。定性结论（ChainAware 0.443 < ReAct 0.533）不变。
- 未修：重跑会改论文数字，需 owner 决定。

### 2）[高] TSR 忽略工具顺序、ABA 用子串命中 —— 两个**指标定义**层面的漏洞（复现如下）

```
# 顺序全反的链：tsr 仍判成功，coc 只扣一半
tsr(swapped order): 1.0
coc(swapped order): 0.5

# 参数完全无关的调用：ABA 判 1.0
ABA with unrelated args {'q':'page 12','limit':'100 km'}: 1.0
```

- `src/agent_compose/eval/metrics.py:135-152(_trace_satisfies_task)` 用 `expected_set.issubset(actual_set)` → 顺序、重复都不管；论文把 TSR 写成 "end-to-end task success"（`metrics.py:5` 注释），实际是“所有期望工具都出现过”（召回）。
- `src/agent_compose/eval/metrics.py:178-196(_argument_binding_score)`：`args_str = str(call.arguments).lower()` 后做 **`str(param_val) in args_str`** → 参数值 `1` 命中 `"page 12"`、`10` 命中 `"100 km"`、`"km"` 命中 `"100 km"`。上面的复现里三个参数全中，于是 ABA=1.0。
- 建议（未改，会改论文 ABA/TSR 数字）：ABA 改成逐参数精确匹配（值相等或规范化后相等）；TSR 另报 `tsr_strict`（顺序精确）与现有召回口径并列。

### 3）[中] `evaluate.py` 单 split 跑一次会把 4-split 汇总截成 1 条（**已修，有前后对照**）

- 原因：`scripts/evaluate.py:160-163` 直接 `summary_path.write_text(json.dumps(results_summary, ...))`，`results_summary` 只含本次跑的 split。
- 复现与修复验证（副本里）：
  ```
  BEFORE  --split all 再 --split val → summary keys after all+val: ['val']
  AFTER   --split all 再 --split val → summary keys after all+val: ['test_productivity', 'test_substitutability', 'test_systematicity', 'val']
  ```
- 修法：写盘前读入旧 summary 并 `update`，CGG 打印改用合并后的字典。同类缺陷仍在 `scripts/evaluate_llm.py:140-141`（未改：需要 API 才能验）。

### 4）[中] `scripts/run_all.py` 硬编码 `python`，一键复现第一行就崩（**已修，端到端验证**）

- 修复前：`FileNotFoundError: [Errno 2] No such file or directory: 'python'`（本机 `command -v python` 为空，只有 `python3`；Debian/Ubuntu 默认如此）。
- 修法：`STEPS_FULL` 里 13 条命令改用 `f'"{sys.executable}" …'`。
- 验证：`run_all.py --skip-llm` → `✓ 10 个 STEP 全 OK / TOTAL 70.41 s / exit 0`（共享机有其它会话时；空载分步合计 24.5s）。

### 5）[中] Table 1 的 “Chain-Aware (Ours) sub = 0.25” 用 CLI 复现不出来

| 命令 | substitutability TSR 实测 |
|---|---|
| `evaluate.py --agent chain_aware --split test_substitutability`（默认） | **1.0000** |
| 加 `--no-equiv-detector` | **1.0000** |
| 加 `--no-equiv-eval` | **0.2050** |
| 两个都加 | **0.2050** |

论文/README 写 0.25（= 50/200），实测只有 1.0000 或 0.2050（41/200）。另注意：该行由**评测侧**开关决定，关 agent 侧检测器不影响 —— 与论文 S5 自己承认的“evaluator-side routing rule”一致，但表里仍写成 agent 能力行。已在 README 补“Table 1 复算开关”一段（见五）。

### 6）[低·确认既有记录] 摘要里 “maximum of 0.452 on productivity (ChainAware)” 与 Table 1 自相矛盾

`paper/main.tex:34` 说 productivity 最大值是 ChainAware 的 0.452，但同文件 Table 1（`:171-176`）里 ReAct / Reflexion 都是 0.54。这条**已经**记在 `REVIEW_CARD.md:7`（“A 证据 6：…为假”），说明“已知但未改”。我没改 `.tex`（另一会话正在编辑它，且这是论断变更，需 owner 定稿）。

### 分类扫描的其余项（判据 + 结论）

- **并发**：全仓 `threading|multiprocessing|asyncio` 0 命中，评测是单进程串行 → 无命中。
- **资源上限**：3000 任务工件 <3MB/文件，无累积结构 → 无命中。
- **时序**：`bootstrap_ci.py:25,48` 固定 `default_rng(42)`；其余无时钟依赖 → 无命中。
- **权限/网络**：模板 agent 全离线；LLM 路径走 `os.getenv`（`agents/llm_react.py:106`），不在本轮范围 → 未测量。

## 四、假设有无限时间，重审方案

**裁决：部分采纳。** 当前最贵的决定是**“工件即事实”但不带溯源**：每个 `results/{agent}_{split}.json` 只存数字和 trace，不记 commit、不记命令行开关、不记数据哈希。代价已经在第三节 1 兑现了——这轮 5/600 的变化没法归因，只能猜。次贵的是**评测口径藏在 CLI flag 里**（`--no-equiv-eval` 决定论文一整行）。

- **真该改**：工件加 `meta`（`commit`、`argv`、`data_sha256`、`schema_version`），`make_figures.py`/聚合脚本读 meta 校验后再生图。迁移成本 ~半天，回滚点清楚（旧工件缺 meta 时降级为警告）。
- **只是更优雅**：把 10 个 STEP 的 `subprocess` 编排换成 Python 函数调用——省不了时间，还丢掉“每个步骤独立进程”的隔离。
- **与一/二交叉**：meta 化不影响第一问的 1.42×；如果把 trace 挪到 `runs/` 分文件存（每条任务一个文件），第二问的“瘦身”就有实际对象了，但那要重做 `analyze_errors.py` 的读取路径，本轮不做。

## 五、顶级工程师视角打磨

**裁决：采纳（3 项已做，其余列待办）。**

| 现状证据 | 改法 | 验证方式 | 状态 |
|---|---|---|---|
| `run_all.py` 13 处硬编码 `python`，一键复现直接崩 | `sys.executable` | `run_all.py --skip-llm` → 10 STEP OK / 70.41s / exit 0 | **已改** |
| `evaluate.py` 单 split 覆盖 summary | 读旧 summary 合并 | 前后对照：`['val']` → 4 键 | **已改** |
| README 复现表写 `~3 min`/`~4 min`，实测 24.5s；Table 1 两行缺 flag 说明；测试命令缺 `PYTHONPATH=src` | 按实测改正 + 补复算开关 | 表格数字逐条对应本轮实测 | **已改** |
| `results/` 与 HEAD 代码对不上 | 重跑 + 加 provenance | 同上第三节 1 | 待办（需 owner） |
| `evaluate_llm.py:140` 同一个 summary 覆盖缺陷 | 同 evaluate.py | 需 API，未验 | 待办 |
| ABA 子串匹配 / TSR 无视顺序 | 改指标定义 | 复现示例会变红 | 待办（改论文数字） |
| `paper/` 与 `paper_tmlr/` 两份 LaTeX | 合并或明确“哪份是提交版” | — | 待办（需 owner） |

## 待办 / 未做

1. **[高]** 重跑 `scripts/run_all.py --skip-llm` 并用新 `results/` 更新 Table 1 / 摘要（当前数字差 0.008–0.03，摘要 “0.452” 与 Table 1 自相矛盾）——需论文 owner 决定。
2. **[高]** 给工件加 `meta`（commit / argv / data_sha256），否则下一轮还是没法归因。
3. **[中]** `evaluate_llm.py:140-141` 的 summary 覆盖（同 evaluate.py 的修法，本轮无 API 未验）。
4. **[中]** ABA 改逐参数精确匹配、TSR 增设顺序严格口径（会改论文 ABA 列，需一起重算）。
5. **[低]** `paper/` 与 `paper_tmlr/` 双份 LaTeX 未合并；根目录 4 个 `run_*.py`（73 行）可并入 `scripts/`。
6. 未测量：LLM agent（DeepSeek/OpenAI/Anthropic）路径、并发/多机复现。

## 收尾

- 五条裁决：一 不采纳（24.5s 链路，实测只能 1.42×，100× 不可能）；二 不采纳（5977 行、重复 1 组，无可删一半）；三 采纳（2 项已修，4 项新增，1 项确认既有记录）；四 部分采纳（工件缺溯源是当前最贵的决定）；五 采纳（3 项已做，其余待办）。
- 本次改动：`scripts/run_all.py`（13 条命令改用 `sys.executable`）、`scripts/evaluate.py`（summary 合并 + CGG 用合并值）、`README.md`（复现表实测值 + Table 1 复算开关 + 测试命令）。**没动** `paper/main.tex`（他人未提交修改，且论断变更需 owner）。
- **最值得先做的一件事**：给 `results/` 工件加 commit/argv/data_sha256 溯源并全部重跑一次——它是“论文数字到底能不能复算”的唯一入口，也是这一轮所有数字差异的根因所在。
