# WorkMind

面向办公场景的 AI 应用开发示例。项目采用 Vue 3 前端与 FastAPI 后端，围绕对话、RAG、工具调用 Agent、LangGraph 工作流、智能填单与 Prompt 调试等模块，演示一套可交互的 AI 办公助手。

> 这是教学与原型项目：Agent 的搜索、通知和报告保存等工具使用模拟实现；会话、知识库、审批记录和监控数据均保存在进程内存中，服务重启后会丢失。

## 功能一览

| 模块 | 页面 | 后端能力 |
| --- | --- | --- |
| 智能对话 | `/chat` | DeepSeek 流式对话、四种角色预设、会话历史、用户画像提取与精确缓存。 |
| 知识库 | `/knowledge` | 上传 TXT、Markdown、PDF 或直接录入文本；切分、内存向量检索与带来源的流式 RAG 问答。 |
| 任务 Agent | `/agent` | LangGraph ReAct Agent，实时展示工具调用和结果。 |
| 内容工作流 | `/workflow` | 周报、会议纪要、邮件润色、PRD 骨架四个工作流；在人工审核节点暂停并支持恢复。 |
| 报销请假 | `/erp` | 自然语言解析为报销/请假结构化表单，再演示多角色审批流。 |
| Prompt 调试 | `/prompt` | 流式 Prompt 单测、A/B 测试和内置模板管理。 |
| 用量看板 | `/monitor` | 查看缓存统计和预算配置；调用、Token、成本指标的数据模型已预留。 |

## 技术栈

- 前端：Vue 3、Vue Router、Pinia、Vite、Element Plus、ECharts
- 后端：Python 3.11+、FastAPI、Uvicorn、Pydantic
- AI 编排：LangChain、LangGraph、LangChain OpenAI 集成
- 模型：DeepSeek（OpenAI 兼容接口）
- RAG Embedding：智谱 AI `embedding-3`，或 OpenAI 兼容 Embedding 服务（默认 SiliconFlow 地址）
- 文档解析：`pypdf`、`langchain-text-splitters`
- 通信：REST JSON 与 Server-Sent Events（SSE）

## 架构与边界

```text
浏览器（Vue 3，:5173）
        │  /api 代理与 SSE
        ▼
FastAPI（:3000）
 ├── Chat       ──► DeepSeek ──► 内存会话 / 画像 / 精确缓存
 ├── Knowledge  ──► Embedding ─► 内存向量库 ─► DeepSeek
 ├── Agent      ──► LangGraph ReAct ─► 6 个演示工具
 ├── Workflow   ──► LangGraph ──► 人工审核暂停与恢复
 ├── ERP        ──► 结构化输出 ──► 模拟审批流
 └── Prompt / Monitor
```

当前 Python 后端的 RAG 向量库是内存实现，不会连接 Chroma、PostgreSQL 或其他持久化数据库。

## 目录结构

```text
workmind/
├── frontend/                         # Vue 前端
│   ├── src/views/                    # 七个一级页面
│   ├── src/stores/                   # 页面状态与 SSE 请求逻辑
│   ├── src/components/               # 对话、RAG、工作流、ERP 等组件
│   ├── src/utils/http.js             # Axios 与 SSE 流封装
│   ├── vite.config.js                # :5173 与 /api -> :3000 代理
│   └── pnpm-lock.yaml
├── server-py/                        # FastAPI 后端
│   ├── app/routes/                   # 八组 API 路由
│   ├── app/services/                 # 模型、RAG、Agent、ERP、Prompt、工作流
│   ├── app/middleware.py             # 追踪、限流、基础 Prompt 注入检测
│   ├── app/config.py                 # 环境变量与启动校验
│   ├── uploads/.gitkeep              # 运行时上传目录占位文件
│   ├── .env.example                  # 安全的配置模板
│   ├── requirements.txt
│   └── Dockerfile
├── docker-compose.yml                # FastAPI 后端 Docker Compose 编排
└── README.md
```

## 前置条件

- Python 3.11 或更高版本
- Node.js 18 或更高版本
- pnpm（项目已提交 `pnpm-lock.yaml`；可通过 Corepack 安装）
- DeepSeek API Key（后端启动和所有大模型功能都需要）
- 智谱 AI API Key，或兼容服务的 Embedding API Key（仅知识库/RAG 需要）

## 本地运行

### 1. 配置并启动后端

在项目根目录执行：

```powershell
cd server-py
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

macOS/Linux 的虚拟环境激活命令为：

```bash
source .venv/bin/activate
```

编辑 `server-py/.env`，至少填写：

| 变量 | 是否必填 | 说明 |
| --- | --- | --- |
| `DEEPSEEK_API_KEY` | 是 | DeepSeek 对话模型 Key；缺失时后端会拒绝启动。 |
| `PRIMARY_MODEL` | 否 | 默认 `deepseek-chat`。 |
| `ZHIPU_API_KEY` | RAG 二选一 | 优先使用的智谱 AI Embedding Key。 |
| `OPENAI_API_KEY` | RAG 二选一 | 未设置智谱 Key 时使用的 OpenAI 兼容 Embedding Key。 |
| `EMBED_MODEL` | 否 | OpenAI 兼容 Embedding 模型名，默认 `BAAI/bge-m3`。 |
| `EMBED_BASE_URL` | 否 | OpenAI 兼容 Embedding 服务地址，默认 SiliconFlow。 |
| `PORT` | 否 | 当前仅用于启动日志；本项目提供的 Uvicorn 与 Docker 命令均监听固定的 `3000` 端口。 |
| `ALLOWED_ORIGINS` | 否 | 允许的前端来源，多个值用逗号分隔。 |
| `CACHE_TTL` | 否 | 精确缓存有效期，单位毫秒，默认 30 分钟。 |

启动 FastAPI：

```powershell
uvicorn app.main:app --reload --port 3000
```

后端健康检查：`http://localhost:3000/health/live`；交互式 API 文档：`http://localhost:3000/docs`。

### 2. 启动前端

另开终端，在项目根目录执行：

```powershell
corepack enable
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

打开 Vite 输出的地址，默认是 `http://localhost:5173`。开发服务器会将 `/api` 请求代理到 `http://localhost:3000`。

## 接口概览

FastAPI 在启动后提供完整 OpenAPI 文档；下面列出主要分组和高频接口。

| 分组 | 主要接口 | 说明 |
| --- | --- | --- |
| 健康检查 | `GET /health/live`、`GET /health/` | 存活状态、运行时长、缓存统计。 |
| 对话 | `POST /api/chat/stream`、`GET /api/chat/roles`、`GET /api/chat/sessions` | SSE 对话、角色预设、会话和画像查询。 |
| 知识库 | `POST /api/knowledge/documents`、`GET /api/knowledge/documents`、`POST /api/knowledge/query/stream` | 上传/管理文档和流式 RAG 问答。 |
| Agent | `POST /api/agent/run`、`GET /api/agent/tools` | 流式执行任务与查看工具元数据。 |
| 工作流 | `GET /api/workflow/templates`、`POST /api/workflow/start/stream`、`POST /api/workflow/resume/stream` | 启动、暂停和恢复工作流。 |
| ERP | `POST /api/erp/parse`、`POST /api/erp/submit/stream` | 解析报销/请假描述并进入审批流。 |
| Prompt | `POST /api/prompt/test/stream`、`POST /api/prompt/ab-test`、`GET /api/prompt/templates` | Prompt 测试、A/B 测试和模板管理。 |
| 监控 | `GET /api/monitor/stats`、`PUT /api/monitor/budget` | 调用统计与预算设置。 |

所有流式接口以 SSE 返回事件：

```text
event: <事件类型>
data: <JSON 数据>
```

### 调用示例

```bash
# 健康检查
curl http://localhost:3000/health/live

# 基础流式对话
curl -N -X POST http://localhost:3000/api/chat/stream \
  -H "Content-Type: application/json" \
  -d '{"message":"帮我把这段工作计划整理成三条重点","role":"default","sessionId":"demo"}'

# 查看 Agent 可用工具
curl http://localhost:3000/api/agent/tools

# 启动周报工作流
curl -N -X POST http://localhost:3000/api/workflow/start/stream \
  -H "Content-Type: application/json" \
  -d '{"workflowId":"weekly_report","input":{"points":"完成知识库检索功能\n修复登录页样式","dept":"研发组"}}'
```

使用 `curl` 调用 SSE 接口时请保留 `-N`，以关闭输出缓冲并实时看到事件。

## Agent 工具与工作流

任务 Agent 可选择以下工具：

- `web_search`：返回内置的模拟搜索结果，不访问真实互联网。
- `read_doc`：从当前内存知识库检索文档片段。
- `calculate`：对经过字符白名单过滤的数值表达式计算。
- `get_date`：日期查询、日期差与加减计算。
- `write_report`：生成报告文本并返回，不写入持久化存储。
- `send_notify`：返回模拟通知结果，不真正发送邮件、飞书或钉钉消息。

四个预置工作流都会在人工审核节点暂停。客户端收到 `paused` 事件后，使用返回的 `threadId` 调用 `/api/workflow/resume/stream`，可选传入 `feedback` 再继续生成最终结果。

## Docker

当前 FastAPI 后端可通过 `server-py/Dockerfile` 单独构建：

```powershell
docker build -t workmind-server .\server-py
docker run --rm -p 3000:3000 `
  --env-file .\server-py\.env `
  -v "${PWD}/server-py/uploads:/app/uploads" `
  workmind-server
```

也可在根目录通过 Compose 启动同一后端服务：

```powershell
docker compose up --build
```

运行 Compose 前，先按“配置并启动后端”一节从 `.env.example` 创建 `server-py/.env`。Compose 从该文件读取凭据、以 production 模式运行后端，并将运行时上传目录挂载到宿主机。当前 RAG 使用内存向量库，因此不需要额外启动 Chroma 服务。

## GitHub 发布清单

适合提交：

- `frontend/` 源码、`package.json` 和 `pnpm-lock.yaml`
- `server-py/app/` 源码、`requirements.txt`、`Dockerfile`
- `server-py/.env.example`、`server-py/uploads/.gitkeep`
- 根 `.gitignore`、`README.md` 与 `docker-compose.yml`

必须忽略：

- 真实 `.env`、API Key、服务账号、证书和私钥
- `frontend/node_modules/`、`dist/`、Python 虚拟环境与 `__pycache__/`
- 上传的知识库原文件、日志、数据库/向量库数据、测试缓存与 IDE 私有配置

首次发布前可执行：

```powershell
git init -b main
git add .
git status
git diff --cached --check
```

确认暂存区没有真实凭据后，再提交和推送。项目根 `.gitignore` 已覆盖上述常见运行时与敏感文件；`.env.example` 会被明确保留。

## 当前限制与安全提示

- 没有用户认证、授权、持久化数据库或多租户隔离；不要直接暴露到公网或接入真实员工数据。
- 会话、用户画像、缓存、知识库索引、审批记录、工作流实例、预算和监控数据模型都是单进程内存状态，重启会清空；多实例部署也不会共享。
- 监控接口已返回缓存统计与预算，但当前业务路由尚未调用调用量/Token/成本的记录函数，因此这些指标会保持为零，直到补齐埋点。
- 上传接口限制文件类型为 TXT、Markdown、PDF，单文件最大 10 MB；上传文件应视为敏感数据并保持在 Git 忽略范围内。
- Prompt 注入检测和令牌桶限流是基础演示实现，且限流器为单进程全局状态；生产环境应补充身份认证、持久化限流、审计和更严格的输入/文件安全策略。
- 前端开发代理固定为本机 3000 端口；部署时需要设置正确的反向代理与 `ALLOWED_ORIGINS`。
- `docker compose` 仅编排 FastAPI 后端；前端开发服务器或静态站点部署需单独配置。
- 仓库当前未附带 `LICENSE`。公开开源前请根据使用意图补充许可证。
