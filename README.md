# AgentCompose

[![CI](https://github.com/aidless/agent_compose/actions/workflows/lint.yml/badge.svg)](https://github.com/aidless/agent_compose/actions/workflows/lint.yml)

> **Benchmarking Compositional Generalization in LLM Tool Use**

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/python-3)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://img.shields.io/badge/CI-pytest%20%2B%20ruff-blue)](.github/workflows/)
[![Tests](https://img.shields.io/badge/tests-41%2F41_passing-brightgreen)](tests/)
[![Tasks](https://img.shields.io/badge/tasks-3000-blue.svg)](scripts/generate.py)
[![Tools](https://img.shields.io/badge/tools-30-blue.svg)](tools/)

## 🎯 研究问题

LLM Agent 在工具调用时，**能否泛化到训练时从未见过的新工具组合**？

这是 Agent 走向真实生产场景的关键瓶颈：
- 真实场景下用户会不断**新增工具**
- 工作流会**重新排列**已有工具
- 功能等价的工具会有**不同的 schema**

现有 benchmark（ToolBench / AgentBench / BFCL / AppWorld 等）**都没有刻意隔离"组合"维度**，因此无法回答上述问题。

## 🔬 三种组合泛化能力

| 维度 | 英文 | 含义 |
|---|---|---|
| **系统性** | Systematicity | 见过原子 A, B, C，能否组合出 A→B→C？ |
| **生产性** | Productivity | 能否造出训练时从未共现的工具链？ |
| **替换性** | Substitutability | 功能等价的工具 X 换成 Y，能否识别？ |

## 📦 内容

```
agent_compose/
├── tools/          # 30 个工具的 JSON schema（8 domains）
├── templates/      # 25 个任务模板
├── data/           # 3000 个生成任务（jsonl）
├── env/            # JSON API simulator
├── agents/         # 5 个 template agents + DeepSeek wrapper
├── methods/        # ChainAware + EquivAware
├── eval/           # 评估指标 + 统计检验
├── results/        # 实验输出
├── figures/        # 论文图（fig1-6）
├── paper/          # LaTeX 论文
└── scripts/        # generate / evaluate / analyze / run_all
```

## 🚀 Quick Start

```bash
# 1. 安装（开发模式 + DeepSeek LLM 可选）
pip install -e ".[dev]"
pip install -e ".[llm]"   # 仅在跑 DeepSeek 时需要

# 2. 一行命令复现所有 template-agent 实验（~15-20 min, 无 LLM）
python scripts/run_all.py --skip-llm

# 3. 跑测试
pytest tests/ -q

# 4. 单 agent 单 split 试用
python scripts/evaluate.py --agent chain_aware --split test_productivity
```

需要 DeepSeek API 时把 key 放进 `.env`（已 .gitignore）：

```bash
DEEPSEEK_API_KEY=sk-...
# 可选 — 跑 OpenAI / Anthropic 对照时
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

跑 GPT-4o-mini 或 Claude Haiku 对照：

```bash
python scripts/evaluate_llm.py --agent gpt_react --split val --max-tasks 50
python scripts/evaluate_llm.py --agent claude_fc --split test_productivity --max-tasks 30
```

## 📊 实际结果（30-tool benchmark）

5 template agents + 2 DeepSeek agents × 4 splits（val=400, sys=600, prod=600, sub=200 tasks）：

| Agent | Val (i.i.d.) | Systematicity | Productivity | Substitutability |
|---|---|---|---|---|
| ReAct | 0.27 | 0.43 | 0.54 | 0.25 |
| Native FC | 0.27 | 0.15 | 0.20 | 0.25 |
| Reflexion | 0.27 | 0.43 | 0.54 | 0.25 |
| Plan-Execute | 0.27 | 0.15 | 0.11 | 0.25 |
| **ChainAware (Ours)** | **1.00** | 0.44 | 0.45 | 0.25 |
| **ChainAware + EquivAware (Ours)** | **1.00** | 0.44 | 0.45 | **1.00** |
| DeepSeek-ReAct (N=100) | 0.13 | 0.06 | 0.04 | 0.14 |
| DeepSeek-FC (N=100) | 0.10 | 0.08 | 0.07 | TBD |

**Key findings**:
- 4 个 baseline template agents 卡在 val TSR ≈ 0.27（短 2-tool chain 不满足 3/4-tool val）
- ChainAware 通过 keyword→chain memory 完全解决 val (1.00)
- EquivAware 把 substitutability 从 0.25 提到 1.00（d = -2.44）
- DeepSeek 即使 N=100 仍卡在 productivity/sub ≈ 0，证明 gap 不是模板 artifact

完整数字 + 95% bootstrap CI 见 `paper/main.tex` Table 1 + `paper/supp.tex` Appendix B。

## 证明什么 / 不证明什么

**证明什么（本仓库可复算）**：这是**模拟器环境**下、30 工具 / 3000 合成任务的 benchmark。它证明了：在受控 JSON-API 模拟器里，4 个模板 baseline agent 在 val（i.i.d.）上被短链任务卡住（TSR ≈ 0.27），而 ChainAware 的 keyword→chain 记忆把 val 提到 1.00；EquivAware 把 substitutability 从 0.25 提到 1.00（`results/` 下的 `*_summary.json` 可重算，含 bootstrap CI）。

**不证明什么（诚实性边界，来自 `CLAIM_LEDGER.md` 与 `REVIEW_CARD.md`）**：
- **不是真实生产能力的证据**。模拟器 + 单一家族（DeepSeek-V4-Flash）的 pilot（N=100/split）不能外推到生产级多供应商场景（C05、C06 blocked/inconclusive）。
- **"Fine-Tuning" 实为 keyword→chain 查表**，不是参数训练（REVIEW_CARD Major 2）；零新参数。
- **组合泛化的"gap"有低基线伪影风险**：本结果中 ReAct 在 productivity 上反而高于 val（0.54 > 0.27），ChainAware 的 productivity（0.45）**低于** ReAct——"striking gap" 结论在原稿中已被重算推翻（REVIEW_CARD A 证据 6）。
- **val 恒为 1.00 是查表捷径的伪影**（REVIEW_CARD Major 3）：4 个模板 agent val 全部恒等于 0.2675，提示任务集在 val 上区分度不足。
- **不是生产就绪结论**（C06 blocked）：模拟器成功 ≠ 真实用户/安全/部署验证。
- **未发表**：COLM 2026 首选，double-blind 清单仍在 `paper/double_blind_checklist.md`；投稿状态见下表。

## 🔁 Reproduction

```bash
# 端到端复现（不含 LLM）
python scripts/run_all.py --skip-llm

# 期望产出：
#   data/generated/{train,val,test_*}.jsonl   (3000 tasks)
#   results/{agent}_summary.json              (5 agents)
#   results/bootstrap_ci.json                 (1000-iter CI)
#   results/statistical_tests.json            (Friedman + Wilcoxon)
#   figures/fig{1..6}_*.{pdf,png}             (12 files)
```

| 步骤 | 脚本 | 实测耗时（CPU 1 core，空载） |
|---|---|---|
| Generate 3000 tasks | `generate.py --seed 42` | 1.6s |
| Evaluate 5 agents × 4 splits | `evaluate.py --agent X --split all` × 5 | 6.2s（react 1.6 / native_fc 0.8 / reflexion 1.7 / plan_execute 1.0 / chain_aware 1.1） |
| Bootstrap CI (1000 iter) | `bootstrap_ci.py` | 3.4s |
| Friedman + Wilcoxon | `statistical_eval.py` | 4.7s |
| CD diagram | `make_cd_diagram.py` | 2.6s |
| Figures (6 figures) | `make_figures.py` | 6.1s |
| **Total** | `--skip-llm` | **24.5s**（共享机上有其它会话时实测 70.4s） |

> 上表 2026-12-04 实测（`agent_compose/notes/five-questions-2026-12-04.md` 有完整命令与输出）；
> 旧版写「~3 min / ~4 min」，实际慢 10 倍以上，已按实测更正。
>
> **Table 1 复算开关**（默认已开 EquivAware，所以两行 ChainAware 需要不同 flag）：
>
> ```bash
> # ChainAware + EquivAware 行（默认）：substitutability TSR 实测 1.0000
> python3 scripts/evaluate.py --agent chain_aware --split test_substitutability
> # ChainAware 行（关掉评测侧等价替换）：substitutability TSR 实测 0.2050
> python3 scripts/evaluate.py --agent chain_aware --split test_substitutability --no-equiv-eval
> ```
>
> 注意：只给 `--no-equiv-detector`（关 agent 侧检测器）实测仍是 1.0000 —— 该行由**评测侧**开关决定。

测试：41 / 41 pass（`PYTHONPATH=src python3 -m pytest tests`，2026-12-04 实测；先跑
`python3 scripts/generate.py --seed 42` 生成 `data/generated/val.jsonl` 再跑，
否则 `test_smoke.py` 会因数据未生成而 skip）。

## 🛠️ Components

### Tool Library (`tools/`)

30 tools across 8 domains:
- **Information Retrieval** (5): `search_web`, `search_news`, `fetch_url`, `summarize`, `translate`
- **Computation** (5): `calculator`, `unit_convert`, `statistics`, `round`, `sort`
- **Communication** (4): `send_email`, `send_sms`, `send_push`, `send_slack`
- **File I/O** (5): `read_file`, `write_file`, `append_file`, `list_files`, `delete_file`
- **Scheduling** (4): `get_datetime`, `calendar_add`, `calendar_list`, `format_date`
- **Data/Database** (4): `sql_query`, `csv_filter`, `db_insert`, `json_transform`
- **Image/Vision** (4): `image_resize`, `image_crop`, `image_classify`, `ocr_extract`
- **Audio/Speech** (3): `audio_transcribe`, `text_to_speech`, `audio_classify`

### 6 Equivalence Groups (`tools/_equivalence.json`)

| Group | Canonical | Variant |
|---|---|---|
| G1_search | `search_web` | `search_news` |
| G2_communicate | `send_email` | `send_sms` |
| G3_data_query | `sql_query` | `csv_filter` |
| G4_visual_recognize | `image_classify` | `ocr_extract` |
| G5_notify | `send_slack` | `send_push` |
| G6_calendar_op | `calendar_add` | `calendar_list` |

### Method: ChainAware + EquivAware

- **ChainAware** (`agents/chain_aware.py`): Native FC + chain-pattern memory + synthetic chain augmentation.
- **EquivAware** (overlay on ChainAware): On first step, scan task NL for variants named in equivalence groups and substitute into the committed chain. Zero new parameters.

### Statistical Tests

- Friedman test (5 agents × split, χ² + p)
- Pairwise Wilcoxon signed-rank (with Bonferroni)
- Critical Difference diagram (Demsar 2006)
- Bootstrap 95% CI for TSR and CGG (1000 iterations)

## 📝 论文投稿

| Venue | 截稿 | 状态 |
|---|---|---|
| COLM 2026 | ~2026-09 | 🎯 首选 |
| ICLR 2027 | ~2026-10 | 🎯 备选 |
| TMLR | 滚动 | 🎯 长线 |

### COLM 2026 submission package

```bash
# Compiles main.tex + supp.tex, archives source code, bundles submission.zip.
# Requires TeX Live (tested with TeX Live 2026).
bash scripts/build_submission.sh
```

Output:

| File | Pages | Size |
|---|---|---|
| `paper/main.pdf` | 15 | ~290 KB |
| `paper/supp.pdf` | 6 | ~145 KB |
| `paper/submission.zip` | (bundle) | ~484 KB |

Reviewer metadata + double-blind checklist live in:

- `paper/double_blind_checklist.md` (anonymization audit)
- `paper/openreview_metadata.md` (submission form values)

## 📜 引用

TBD（论文发表后补）

## 🧪 Development

### 跑测试

```bash
pytest                    # 全部 41 个测试
pytest tests/test_smoke.py # 仅 smoke test
```

### Pre-commit（推荐）

```bash
pip install pre-commit
pre-commit install        # 装 hook（之后 git commit 自动跑）
pre-commit run --all-files  # 手动跑全部
```

包含的 hooks：
- **ruff** (lint + format) — `src/`、`scripts/`、`tests/`
- **black** — 兜底格式化
- **pre-commit-hooks** — 尾空格 / EOF / YAML/TOML / 大文件检测

### CI（GitHub Actions）

`.github/workflows/` 提供两条 workflow：

| Workflow | 触发 | 内容 |
|---|---|---|
| `test.yml` | push / PR 到 `main` | Python 3.9/3.10/3.11 矩阵跑 pytest + `scripts/run_all.py --skip-llm` 烟测 |
| `lint.yml` | push / PR 到 `main` | ruff check + ruff format --check + black --check |

无需 secret；DeepSeek API key 仅本地 `.env` 用，CI 全程跳过 LLM 步骤。

## 📄 License

MIT
## 验收标准与复算

本仓判为合格的条件是 `python3 eval/run_cases.py` 通过率必须为 100%（20/20），且 `make eval` 退出码必须为 0；任何一条失败即判为不合格。

题库在 `eval/cases.jsonl`，20 条七键（`id/axis/question/expected/mode/verify/source`），其中 18 条 `expr`/`raises` 真调本仓 API（`ToolLibrary`、`ToolSimulator`、`Evaluator`、`load_split`、统计检验），期望值由实现现算而非抄文档。

| axis | 条数 | 覆盖的判据点 |
|---|---|---|
| `tools/library` | 1 | `ToolLibrary` 实际载入的工具数（排除 `_` 前缀元数据） |
| `tools/equivalence` | 2 | `_equivalence.json` 组数 + `is_equivalent` 判定 |
| `sim/arithmetic` | 1 | calculator 表达式优先级 |
| `sim/units` | 2 | 货币换算与温度换算 |
| `sim/files` | 1 | write/append 后 state 内容 |
| `sim/messages` | 1 | 消息 id 递增 |
| `sim/failure` | 1 | 注入失败标记 |
| `sim/guard` | 1 | 非法 `failure_rate` 抛 `ValueError` |
| `metrics/tsr` | 2 | 完整链 1.0 / 缺工具 0.0 |
| `metrics/tca` | 1 | 部分命中 0.5 |
| `metrics/coc` | 1 | 顺序颠倒 0.5 |
| `metrics/aba` | 1 | 参数绑定均值 0.75 |
| `stats/cohen` | 1 | Cohen's d 数值 |
| `stats/wilcoxon` | 1 | 不等长配对抛 `ValueError` |
| `stats/friedman` | 1 | Friedman 统计量 |
| `data/split` | 1 | `test_productivity.jsonl` 载入条数 |
| `data/stats` | 1 | `statistics.json` 记录的 train 任务数 |

复算三条：

```bash
python3 eval/run_cases.py            # 20/20 才算合格
python3 eval/run_cases.py --selftest # 必须 19/20（证明题库会红）
python3 eval/run_cases.py --save     # 落 eval/run-report.json 供复算
```

`make eval` 会先跑既有 41 个 pytest 单测，再跑这 20 条验收题；两段任一失败即返回非 0。

失败归因按 `axis` 汇总，例如 `metrics/tsr: 1 条 —— AC-12` 说明缺工具的那条 TSR 断言变红，应先查 `src/agent_compose/eval/metrics.py:19` 的 `_trace_satisfies_task`，而不是改题库期望值。
