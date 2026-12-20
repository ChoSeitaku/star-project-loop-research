# Project Research Loop Assistant

> 长星拓 · 工程调研助手

Project Research Loop Assistant 是一个用于**理解陌生工程和新代码库**的 Loop Engineering 示例项目。系统围绕一个可验证目标持续采集资料、分析项目、记录证据、运行验证器并生成 Project Research Package / 项目调研包。

核心特点：

- **只读调研**：不修改被分析代码、不执行被分析项目脚本、不创建 commit / issue / PR。
- **可恢复 Loop**：基于 LangGraph `StateGraph` 编排，支持 checkpoint、interrupt / resume、取消与重试。
- **LLM 仅做增强**：最终产物必须经过结构化解析、证据引用校验、确定性 verifier 和人工评审；LLM 失败时自动回退到确定性分析。
- **后台任务**：HTTP 请求只负责排队，worker 通过 lease / heartbeat 领取并执行长任务，浏览器断开不影响运行。

## 项目截图

以下为工程调研工作台界面截图。

| 工程调研工作台 | 调研分析 |
| --- | --- |
| ![工程调研工作台](主页.png) | ![调研分析](调研分析.png) |

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 API | Python 3.11+、FastAPI、SQLAlchemy、Alembic |
| Loop 编排 | LangGraph `StateGraph`、自定义 SQLAlchemy Checkpointer |
| 数据库 | MySQL 8+ |
| 后台任务 | 自研 RunJob 队列 + Worker（lease / heartbeat / 租约恢复） |
| 前端 | Next.js 15、React 19、TypeScript |
| 大模型 | OpenAI-compatible 接口，支持 DeepSeek、Qwen / DashScope、自部署 vLLM |

## 系统架构

### Loop 流程

后端通过 LangGraph 编排以下节点（`services/api/app/engine/langgraph_runner.py`）：

```text
load_state
  → build_context            # 加载输入源快照、代码库地图、评审反馈
  → analyze_sources          # 确定性分析：证据 / 发现 / 风险草稿
  → llm_analyze_sources      # LLM 增强分析（输出需通过 schema 与证据引用校验）
  → update_analysis          # 落库证据、发现、风险、问题、建议
  → verify_package           # 6 维质量评分
  → llm_verify_package       # LLM 辅助复核（advisory，不覆盖确定性结论）
  → decide_next_state        # 基于证据与评分决定终态 / 暂停等待输入
  → persist_state
```

- 当存在**高影响开放问题**时，图通过 LangGraph `interrupt` 暂停；用户回答后从 checkpoint 恢复并重新构建上下文。
- 终态由确定性规则决定：`ready_for_review`、`ready_for_review_with_risks`、`paused_for_input`、`failed`。

### 运行模式

- `POST /projects/{project_id}/runs`：登记 run 与 `RunJob`，默认返回 202，由 worker 后台执行（推荐）。
- `POST /projects/{project_id}/runs/stream`：在请求内执行并返回 SSE 事件。
- worker 使用 MySQL `SELECT ... FOR UPDATE SKIP LOCKED` 领取任务，写入租约字段并在节点间续租；过期租约会被恢复或标记失败。
- 运行过程写入 `RunEvent`，前端可通过 `/events` 增量拉取或 `/events/stream` 实时订阅。

## 目录结构

```text
ProjectResearchLoopAssistant/
├── README.md
├── .env.example
├── .gitignore
├── apps/web/                       # Next.js 前端工作台
│   ├── app/
│   │   ├── projects/               # 项目列表、创建、详情及各子页面
│   │   ├── evaluations/            # 评测页面
│   │   └── settings/llm/           # LLM Profile 配置
│   ├── components/                 # 质量面板、运行流面板、导航
│   ├── lib/                        # API 客户端、标签映射、调研模板
│   └── public/brand/               # 品牌标识
└── services/api/                   # FastAPI 后端
    ├── alembic.ini
    ├── pyproject.toml
    ├── app/
    │   ├── main.py                 # 应用入口与路由注册
    │   ├── api/                    # REST / SSE 路由
    │   ├── core/                   # 配置与安全
    │   ├── db/                     # ORM 模型、会话、Alembic 迁移
    │   ├── engine/                 # LangGraph 图、执行器、checkpointer、状态机
    │   ├── llm/                    # Provider 路由、Profile、预算、账本
    │   ├── tools/                  # 只读 ToolGateway、代码扫描、git 读取
    │   ├── verifiers/              # 确定性校验、质量评分、LLM 辅助复核
    │   ├── reports/                # Markdown / PDF 渲染、diff、LLM 报告增强
    │   ├── research/               # 调研 Profile 注册表
    │   ├── evaluations/            # benchmark 评测
    │   ├── workers/                # 后台 worker
    │   └── context/                # 分析上下文构建
    └── tests/                      # 后端测试
```

## 本地依赖

建议环境：

- uv 0.11+
- Python 3.11+
- Node.js 20+
- MySQL 8+

安装 uv：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv --version
```

## 配置环境变量

在仓库根目录复制配置文件：

```powershell
Copy-Item .env.example .env
```

按本机情况修改 `.env`：

```env
DATABASE_URL=mysql+pymysql://root:<local-password>@localhost:3306/loop_engineering
WORKSPACE_ROOT=D:/loop-workspace/projects
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000

LLM_PROVIDER=deepseek
LLM_API_KEY=<your-api-key>
LLM_BASE_URL=https://api.deepseek.com
LLM_MODEL=deepseek-chat
LLM_API_KEY_REQUIRED=true
LLM_TIMEOUT_SECONDS=30
```

### Provider 示例

```env
# Qwen / DashScope OpenAI-compatible mode
LLM_PROVIDER=qwen
LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
LLM_MODEL=qwen-plus
LLM_API_KEY_REQUIRED=true

# Self-hosted vLLM OpenAI-compatible server
LLM_PROVIDER=vllm
LLM_BASE_URL=http://127.0.0.1:8001/v1
LLM_MODEL=<served-model-name>
LLM_API_KEY_REQUIRED=false
```

> `.env` 不要提交到 Git，数据库凭证和 LLM 密钥只放本机。

### 主要配置项

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `DATABASE_URL` | MySQL 连接串 | `mysql+pymysql://root@localhost:3306/loop_engineering` |
| `WORKSPACE_ROOT` | 调研工作区目录 | 仓库根目录下 `workspace/projects` |
| `NEXT_PUBLIC_API_BASE_URL` | 前端访问后端 API 的地址 | `http://localhost:8000` |
| `LLM_PROVIDER` | 模型提供商标识 | `openai-compatible` |
| `LLM_API_KEY` | 模型 API Key（不落库） | 空 |
| `LLM_BASE_URL` | OpenAI-compatible 接口地址 | 空 |
| `LLM_MODEL` | 模型名称 | 空 |
| `LLM_API_KEY_REQUIRED` | 是否要求提供 API Key | `true` |
| `LLM_TIMEOUT_SECONDS` | LLM 请求超时（秒） | `30` |

## 创建数据库

```powershell
mysql -uroot -p -e "CREATE DATABASE IF NOT EXISTS loop_engineering CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

## 启动后端 API

```powershell
Set-Location services/api
uv python install 3.11
uv sync --extra dev
uv run alembic upgrade head
uv run python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

后端依赖由 `services/api/pyproject.toml` 声明，由 `services/api/uv.lock` 锁定。`uv sync --extra dev` 会创建并同步本地 `.venv`，不需要手动激活虚拟环境。

健康检查：

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

## 启动后台 Worker

另开一个 PowerShell 终端：

```powershell
Set-Location services/api
$env:PYTHONPATH='.'
uv run python -m app.workers.worker_service --queue default --poll-interval 2
```

## 启动前端

另开一个 PowerShell 终端，在仓库根目录执行：

```powershell
npm --prefix apps/web install
npm --prefix apps/web run dev -- --hostname 127.0.0.1 --port 3000
```

浏览器打开：

```text
http://127.0.0.1:3000/projects
```

## 推荐体验路径

1. 打开 `/projects/new` 创建一个调研项目。
2. 选择调研档位，例如“快速接手”“架构理解”“教学拆解”。
3. 在项目资料页添加本地目录、公开 GitHub URL、网页或 Markdown/PDF 资料。
4. 进入运行页启动调研 Loop，观察后台任务、运行事件和质量评分。
5. 进入报告页生成 Project Research Package。
6. 审阅报告，通过、驳回或要求补充。
7. 在 `/evaluations` 运行调研档位 benchmark，确认核心能力没有退化。

## 调研档位（Research Profile）

| Key | 名称 | 侧重点 |
| --- | --- | --- |
| `quick_onboarding` | 快速接手 | 项目用途、启动入口、依赖与阅读路径 |
| `architecture_understanding` | 架构理解 | 模块边界、主流程、数据流与扩展点 |
| `extension_evaluation` | 二开评估 | 维护成本、改造风险、测试与配置复杂度 |
| `teaching_breakdown` | 教学拆解 | 学习路径、章节、关键代码与练习任务 |
| `delivery_acceptance` | 交付验收 | 完整性、可启动性、文档缺口与待确认项 |

每档 Profile 拥有独立的 checklist、质量权重、verifier 检查项与报告章节。

## 报告与校验

Project Research Package 包含：

```text
Executive Brief
Research Profile
Source Bundle Summary
Engineering Onboarding Guide
Source Inventory
Codebase Map
Architecture Map
Runbook
Findings
Risk Register
Open Questions
Reading Path
Evidence Index
Verifier Result
Run Timeline
LLM Call Summary
Report Snapshot
```

- 支持 Markdown / PDF 导出、报告 diff、人工评审（通过 / 驳回 / 要求补充）。
- LLM 报告增强片段只能引用已存在的 `EvidenceItem.id`，不会凭空新增证据。
- 确定性 verifier 在高影响未答问题、质量分低于 70 等问题上会阻断评审；warning 不会阻断。
- 人工评审反馈会在下一轮 Loop 中作为高可信输入重新纳入分析。

## 主要接口

### 项目与资料

- `POST /projects`、`GET /projects`、`GET /projects/{project_id}`
- `POST /projects/{project_id}/sources`、`GET /projects/{project_id}/sources`
- `POST /projects/{project_id}/source-bundles`、`GET /projects/{project_id}/source-bundles`
- `POST /projects/{project_id}/inventory/collect`、`GET /projects/{project_id}/inventory`
- `POST /demo/projects/code-analysis`：快速创建代码分析演示项目

### 运行 Loop

- `POST /projects/{project_id}/runs`：入队后台运行（202）
- `POST /projects/{project_id}/runs/stream`：同步执行并返回 SSE
- `GET /projects/{project_id}/runs`、`GET /projects/{project_id}/runs/{run_id}`
- `POST /projects/{project_id}/runs/{run_id}/cancel`、`retry`、`resume`
- `GET /projects/{project_id}/runs/{run_id}/events`、`/events/stream`
- `POST /projects/{project_id}/questions/{question_id}/answer`

### 报告

- `POST /projects/{project_id}/reports`、`POST /projects/{project_id}/reports/intelligent`
- `GET /projects/{project_id}/reports/latest`、`GET /projects/{project_id}/reports/{report_id}`
- `GET /projects/{project_id}/reports/{report_id}/markdown`
- `GET /projects/{project_id}/reports/{report_id}/export.md`、`export.pdf`
- `GET /projects/{project_id}/reports/{report_id}/diff`
- `POST /projects/{project_id}/reports/{report_id}/review`

### LLM 与工具

- `GET /llm/provider`、`GET /llm/profiles`、`POST /llm/profiles`、`PATCH /llm/profiles/{profile_id}`
- `POST /llm/profiles/{profile_id}/smoke-test`、`POST /llm/smoke-test`
- `GET /llm/calls`
- `GET /tools`、`GET /projects/{project_id}/runs/{run_id}/tool-calls`

### 评测与基础信息

- `POST /evaluations/run`、`GET /evaluations/latest`
- `GET /research-profiles`、`GET /research-profiles/{profile_key}`
- `GET /projects/{project_id}/events`
- `GET /health`

## 数据模型

数据库表集中在 `services/api/app/db/models.py`，主要包括：

- **项目与输入源**：`projects`、`sources`、`source_bundles`、`source_bundle_items`、`source_snapshots`、`codebase_maps`
- **Loop 运行**：`analysis_runs`、`loop_turns`、`quality_scores`、`run_jobs`、`run_events`、`graph_checkpoints`、`graph_checkpoint_writes`
- **分析产物**：`evidence_items`、`findings`、`risks`、`questions`、`recommendations`
- **报告**：`report_snapshots`
- **LLM 治理**：`llm_profiles`、`llm_calls`、`llm_analysis_artifacts`、`llm_report_artifacts`
- **工具与审计**：`tool_registrations`、`tool_calls`、`audit_events`、`evaluation_runs`

## 常用命令

后端测试：

```powershell
Set-Location services/api
uv run --extra dev python -m pytest tests -q
```

数据库迁移状态：

```powershell
Set-Location services/api
uv run python -m alembic -c alembic.ini current
```

前端构建：

```powershell
npm --prefix apps/web run build
```

运行评估：

```powershell
Invoke-RestMethod -Method POST http://127.0.0.1:8000/evaluations/run
```

## 主要页面

```text
/projects
/projects/new
/projects/:id
/projects/:id/sources
/projects/:id/inventory
/projects/:id/run
/projects/:id/findings
/projects/:id/codebase
/projects/:id/risks
/projects/:id/report
/settings/llm
/evaluations
```
