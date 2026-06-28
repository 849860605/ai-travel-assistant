# AI 智能旅行助手 — 操作文档

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术栈](#2-技术栈)
- [3. 项目结构](#3-项目结构)
- [4. 环境准备](#4-环境准备)
- [5. 启动运行](#5-启动运行)
- [6. API 接口文档](#6-api-接口文档)
- [7. 配置参考](#7-配置参考)
- [8. 架构说明](#8-架构说明)
- [9. 常见问题](#9-常见问题)

---

## 1. 项目概述

AI 智能旅行助手是一个基于 **HelloAgents 多智能体框架**的全栈 Web 应用。用户输入目的地城市、出行日期、偏好、预算和交通方式，系统通过 4 个协作的 AI Agent 自动生成一份完整的多日行程计划，包括：

- 每日 2-3 个景点安排（含详细描述和图片）
- 酒店和餐厅推荐
- 天气预报
- 预算明细（景点门票、住宿、餐饮、交通）
- 高德地图交互式标注和路线展示
- 支持导出为 PNG 图片或 PDF 文件
- 支持拖拽/删除调整行程

### 核心流程

```
用户输入行程需求
    → Attraction Agent 搜索景点
    → Weather Agent 查询天气
    → Hotel Agent 搜索酒店
    → Planner Agent 综合生成结构化行程
    → 前端渲染行程卡片 + 高德地图标注
    → 用户可编辑 / 导出
```

---

## 2. 技术栈

### 后端

| 技术 | 版本 | 用途 |
|------|------|------|
| Python | 3.11+ | 运行语言 |
| FastAPI | ≥0.115 | Web 框架 |
| Uvicorn | ≥0.32 | ASGI 服务器 |
| HelloAgents | 0.2.4–0.2.9 | 多智能体编排框架 |
| Pydantic | ≥2.0 | 数据校验 |
| HTTPX / aiohttp | - | HTTP 客户端 |
| MCP (amap-mcp-server) | - | 高德地图工具调用 |

### 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.x (Composition API) | 前端框架 |
| TypeScript | 5.7 | 类型安全 |
| Vite | 6.x | 构建工具 |
| Ant Design Vue | 4.x | UI 组件库 |
| Vue Router | 4.x | 路由 |
| Axios | - | HTTP 请求 |
| @amap/amap-jsapi-loader | - | 高德地图 JS SDK |
| html2canvas + jsPDF | - | 导出功能 |

### 外部服务

| 服务 | 用途 |
|------|------|
| LLM API（DeepSeek 或兼容 OpenAI） | LLM 推理 |
| 高德地图 API | 景点搜索、天气、路线规划 |
| Unsplash API | 景点配图 |

---

## 3. 项目结构

```
ai-travel-assistant/
├── backend/                         # Python 后端
│   ├── app/
│   │   ├── __init__.py              # 版本号: 1.0.0
│   │   ├── config.py                # 配置管理 (pydantic-settings)
│   │   ├── agents/
│   │   │   └── trip_planner_agent.py # 4-Agent 行程规划核心逻辑
│   │   ├── api/
│   │   │   ├── main.py              # FastAPI 应用入口 + CORS
│   │   │   └── routes/
│   │   │       ├── trip.py          # POST /api/trip/plan
│   │   │       ├── map.py           # 地图 POI/天气/路线
│   │   │       └── poi.py           # 景点详情/搜索/图片
│   │   ├── models/
│   │   │   └── schemas.py           # Pydantic 数据模型
│   │   └── services/
│   │       ├── amap_service.py      # 高德 MCP 工具封装
│   │       ├── llm_service.py       # LLM 单例
│   │       └── unsplash_service.py  # Unsplash 图片搜索
│   ├── .env                         # 本地环境变量（不提交）
│   ├── .env.example                 # 环境变量模板
│   ├── requirements.txt             # Python 依赖
│   └── run.py                       # 开发启动脚本
├── frontend/                        # Vue 3 前端
│   ├── src/
│   │   ├── main.ts                  # Vue 启动 + 路由注册
│   │   ├── App.vue                  # 根布局（Ant Design Layout）
│   │   ├── services/
│   │   │   └── api.ts               # Axios 封装
│   │   ├── types/
│   │   │   └── index.ts             # TypeScript 类型定义
│   │   └── views/
│   │       ├── Home.vue             # 行程规划表单页
│   │       └── Result.vue           # 行程展示 + 地图 + 导出
│   ├── .env.example
│   ├── package.json
│   ├── vite.config.ts               # Vite + 开发代理配置
│   └── index.html
└── .vscode/                         # VS Code 配置
```

---

## 4. 环境准备

### 4.1 基础环境

- **Python 3.11+**（后端）
- **Node.js 20+**（前端）

### 4.2 获取 API Key

在启动项目前，需要申请以下 API 密钥：

| 密钥 | 申请地址 | 必须 |
|------|----------|------|
| 高德地图 Web API Key | https://lbs.amap.com → 控制台 → 应用管理 | **是** |
| LLM API Key | https://platform.deepseek.com 或兼容的 OpenAI 端点 | **是** |
| Unsplash Access Key | https://unsplash.com/developers | 否 |

> **注意**：高德地图的 Key 需要在「Web服务 API」和「Web端(JS API)」两个平台分别创建。

### 4.3 配置环境变量

**后端** — 复制模板并填入真实值：

```bash
cd backend
cp .env.example .env
```

编辑 `backend/.env`，填入必要的 API Key：

```bash
# LLM 配置（必填）
LLM_MODEL_ID=deepseek-v4-flash          # 模型名称
LLM_API_KEY=sk-your-api-key-here        # API Key
LLM_BASE_URL=https://api.deepseek.com   # API 地址
LLM_TIMEOUT=60

# 高德地图（必填）
AMAP_API_KEY=your_amap_web_api_key

# Unsplash（可选，用于景点配图）
UNSPLASH_ACCESS_KEY=your_unsplash_access_key
UNSPLASH_SECRET_KEY=your_unsplash_secret_key

# 服务配置（可选）
HOST=0.0.0.0
PORT=8000
CORS_ORIGINS=http://localhost:5173
LOG_LEVEL=INFO
```

**前端** — 复制模板并填入真实值：

```bash
cd frontend
cp .env.example .env
```

编辑 `frontend/.env`：

```bash
VITE_API_BASE_URL=           # 留空即可（使用 Vite 代理）
VITE_AMAP_WEB_KEY=your_amap_web_api_key
VITE_AMAP_WEB_JS_KEY=your_amap_js_api_key
```

---

## 5. 启动运行

### 5.1 启动后端

```bash
cd backend

# 创建虚拟环境
python3 -m venv .venv
source .venv/bin/activate

# 安装依赖（使用清华镜像加速）
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 启动开发服务器（热重载）
python run.py
```

后端启动后：
- API 服务：http://localhost:8000
- Swagger 文档：http://localhost:8000/docs
- ReDoc 文档：http://localhost:8000/redoc
- 健康检查：http://localhost:8000/health

### 5.2 启动前端

打开**另一个终端窗口**：

```bash
cd frontend

# 安装依赖（使用 npmmirror 加速）
npm install --registry=https://registry.npmmirror.com

# 启动开发服务器（热重载）
npm run dev
```

前端启动后：
- 开发页面：http://localhost:5173
- Vite 自动将 `/api` 请求代理到 `http://localhost:8000`

### 5.3 验证

1. 浏览器打开 http://localhost:5173
2. 填写行程表单（城市、日期、偏好等）
3. 点击「生成行程」
4. 等待 10-30 秒（取决于 LLM 响应速度）
5. 查看生成的行程计划、地图标注和预算明细

---

## 6. API 接口文档

### 6.1 行程规划

**POST `/api/trip/plan`** — 生成旅行计划

请求体：

```json
{
  "city": "杭州",
  "start_date": "2026-07-01",
  "end_date": "2026-07-03",
  "travel_days": 3,
  "transportation": "地铁+公交",
  "accommodation": "经济型酒店",
  "preferences": ["自然风光", "美食", "历史文化"],
  "notes": "带小孩，不需要太紧凑",
  "budget": 3000
}
```

响应体：

```json
{
  "success": true,
  "data": {
    "city": "杭州",
    "start_date": "2026-07-01",
    "end_date": "2026-07-03",
    "total_days": 3,
    "transportation": "地铁+公交",
    "accommodation": "经济型酒店",
    "budget_breakdown": { },
    "daily_plans": [ ]
  },
  "message": "行程规划成功"
}
```

### 6.2 地图服务

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/map/poi?keywords=西湖&city=杭州` | POI 搜索 |
| GET | `/api/map/weather?city=杭州` | 天气查询 |
| POST | `/api/map/route` | 路线规划 |

### 6.3 景点服务

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/poi/detail/{poi_id}` | 获取景点详情 |
| GET | `/api/poi/search?keyword=西湖` | 搜索景点 |
| GET | `/api/poi/photo?query=西湖` | 获取景点图片（Unsplash） |

### 6.4 健康检查

**GET `/health`** — 返回 `{ "status": "ok", "version": "1.0.0" }`

---

## 7. 配置参考

### 7.1 后端环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `LLM_MODEL_ID` | - | 模型名称，如 `deepseek-v4-flash`、`gpt-4` |
| `LLM_API_KEY` | - | LLM API 密钥 |
| `LLM_BASE_URL` | - | LLM API 地址 |
| `LLM_TIMEOUT` | `60` | LLM 请求超时（秒） |
| `AMAP_API_KEY` | - | 高德地图 Web 服务 API Key |
| `UNSPLASH_ACCESS_KEY` | - | Unsplash Access Key |
| `UNSPLASH_SECRET_KEY` | - | Unsplash Secret Key |
| `HOST` | `0.0.0.0` | 服务监听地址 |
| `PORT` | `8000` | 服务监听端口 |
| `CORS_ORIGINS` | - | 允许的跨域来源（逗号分隔） |
| `LOG_LEVEL` | `INFO` | 日志级别：DEBUG/INFO/WARNING/ERROR |

### 7.2 前端环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `VITE_API_BASE_URL` | `""` | 后端 API 地址（留空走 Vite 代理） |
| `VITE_AMAP_WEB_KEY` | - | 高德 Web 服务 Key |
| `VITE_AMAP_WEB_JS_KEY` | - | 高德 JS API Key |

### 7.3 Vite 代理配置

`frontend/vite.config.ts` 中开发代理规则：

- `/api` → `http://localhost:8000`

---

## 8. 架构说明

### 8.1 多智能体协作流程

```
TripPlannerAgent.plan_trip()
    │
    ├── 1. Attraction Agent
    │    工具: amap_text_search
    │    任务: 搜索城市景点（关键词 + 用户偏好）
    │    输出: 景点列表
    │
    ├── 2. Weather Agent
    │    工具: amap_weather
    │    任务: 查询目的地每日天气
    │    输出: 天气数据
    │
    ├── 3. Hotel Agent
    │    工具: amap_text_search
    │    任务: 搜索住宿（按住宿类型）
    │    输出: 酒店列表
    │
    └── 4. Planner Agent
         无额外工具（使用前 3 个 Agent 的结果）
         任务: 综合信息 → 结构化 JSON 行程
         输出: 完整 TripPlan JSON
```

### 8.2 MCP 协议集成

后端通过 `amap-mcp-server` 使用 **MCP (Model Context Protocol)** 协议调用高德地图 API，而非直接 HTTP 调用。Agent 通过 `use_mcp_tool` 工具调用：

- `amap_text_search` — POI 文本搜索
- `amap_weather` — 天气查询
- `amap_direction_walking` / `driving` / `transit` — 路线规划

### 8.3 前端数据流

```
Home.vue (表单)
    │ POST /api/trip/plan
    ▼
sessionStorage.setItem('tripPlan', JSON.stringify(result))
    │ router.push('/result')
    ▼
Result.vue (读取 sessionStorage)
    │
    ├── 左侧: 行程概览 + 预算
    ├── 右侧: 高德地图（标记 + 路线）
    ├── 中间: 每日行程卡片（可折叠/编辑）
    └── 底部: 导出按钮 (PNG / PDF)
```

> **注意**: 行程数据仅存储在浏览器 `sessionStorage` 中，关闭标签页即丢失，无后端持久化。

---

## 9. 常见问题

### 9.1 后端启动失败

**Q: `ImportError: No module named 'hello_agents'`**

确保虚拟环境已激活，且安装了正确版本的 hello-agents：

```bash
source .venv/bin/activate
pip install 'hello-agents[protocols]>=0.2.4,<=0.2.9'
```

**Q: `AMAP_API_KEY is not set`**

检查 `backend/.env` 文件是否存在且包含 `AMAP_API_KEY=<你的key>`。

### 9.2 行程生成失败

**Q: 生成行程时提示超时或失败**

1. 确认 LLM API Key 有效且余额充足
2. 检查 `LLM_BASE_URL` 是否能正确访问
3. 调大 `LLM_TIMEOUT`（默认 60 秒对大模型可能不够）
4. 查看后端终端日志输出

**Q: 生成的 JSON 格式异常**

可能是 LLM 返回格式不符合预期。后端已有 fallback 机制（`_generate_fallback_plan()`），若出现问题会自动生成替代行程。

### 9.3 前端地图不显示

**Q: 地图区域空白**

1. 确认 `VITE_AMAP_WEB_JS_KEY` 已正确配置
2. 检查高德控制台中该 Key 是否已启用「Web端(JS API)」平台
3. 打开浏览器开发者工具查看 Console 错误信息

### 9.4 端口冲突

**Q: 端口 8000 或 5173 已被占用**

```bash
# 查找占用进程
lsof -i :8000
lsof -i :5173

# 修改后端端口：编辑 backend/.env 设置 PORT=8001
# 修改前端端口：编辑 frontend/vite.config.ts 中 server.port
```

### 9.5 性能优化建议

- LLM 生成行程是最耗时的环节（通常 10-30 秒），建议使用 turbo/Flash 类模型（如 `deepseek-v4-flash`）以加速响应
- 开发模式已默认开启热重载，修改代码后无需手动重启

---

## 附录

### A. 命令速查

```bash
# 后端
cd backend && source .venv/bin/activate && python run.py

# 前端
cd frontend && npm run dev

# 健康检查
curl http://localhost:8000/health
```

### B. API 文档地址

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI JSON: http://localhost:8000/openapi.json

---

> **版本**: 1.0.0 | **最后更新**: 2026-06-28 | **维护者**: star
