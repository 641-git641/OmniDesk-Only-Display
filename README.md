<p align="center">
  <img src="docs/images/readme/logo.svg" alt="OmniDesk" width="300" />
</p>

<h1 align="center">OmniDesk 智能客服中台</h1>

<p align="center">面向飞书产品咨询场景的全栈智能客服系统</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F" alt="Spring Boot 4.1" />
  <img src="https://img.shields.io/badge/React-19-61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/PGVector-RAG-4169E1" alt="PGVector" />
</p>

OmniDesk 是一套覆盖「客户咨询 → 智能问答 → 业务办理 → 人工接待 → 效果评测」全流程的智能客服系统。项目由 **no-banana-green（禁止焦虑）** 组织开发并持续打磨，配套完整的学习文档。

它不是简单包一层大模型接口，而是把一次客服咨询拆成多条明确的分支：高频标准问题走 FAQ 快速回复；复杂问题走知识库混合检索与重排；图片、视频交给独立的视觉模型；开票和 Bug 反馈走可校验、可追踪的工单流程；机器人解决不了时，再转给人工坐席。

## 核心能力

- **客户会话端**：多轮对话、FAQ 推荐、图片/视频上传、流式回复、工单进度卡片、点赞点踩、转人工。
- **IM 实时通信**：基于 Netty 的 WebSocket 网关，消息保序、断线重连、离线补拉、已读游标与会话持久化。
- **FAQ + RAG 双通道**：高频问题用 Lucene 内存索引直接命中；复杂问题走 PGVector 稠密 + 稀疏混合召回、父块回查与 BGE-Reranker 精排。
- **Agent 编排**：基于 LangGraph4J 的状态图，规则、BERT、轻量模型三级意图路由，最多 3 步 ReAct 工具调用，支持多轮会话记忆。
- **多模态处理**：主 Agent 与视觉子 Agent 协同，图片/视频先提取结构化摘要并缓存，需要时再按需回看原图。
- **业务工单**：覆盖发票 7 个场景与 Bug 反馈，支持字段校验、附件归属校验、重复提交拦截和乐观锁。
- **坐席工作台**：AI 接待、排队、人工接待、已关闭四态流转，支持多会话接待、转交、内部备注与工单处理。
- **知识运营与评测**：FAQ/知识库管理、Prompt 版本管理、线上 Trace 采集，以及 RAGAS 离线评测与线上抽样评测。

## 界面预览

**客户会话端**：FAQ 推荐、AI 问答、转人工与人工回复在同一条会话里衔接。

![客户会话端](docs/images/readme/customer-chat.webp)

**坐席工作台**：左侧接待队列，中间完整会话，右侧客户与会话信息。

![坐席工作台](docs/images/readme/agent-workbench.webp)

**FAQ 管理**：词条维护、待复核、查询日志与用户反馈。

![FAQ 管理](docs/images/readme/faq-management.webp)

## 系统架构

![运行时架构](docs/images/readme/architecture-runtime.png)

同一个 Java 进程同时提供 HTTP 接口与 Netty WebSocket 服务，两者共享会话、消息、工单等业务服务。MySQL 保存业务数据，Redis 保存登录态、在线路由与缓存，PGVector 独立承载知识库切片与索引；本地 BGE 服务负责向量化与精排，Python Sidecar 负责 RAGAS 评测。

后端按使用方分为 `admin`、`api`、`im` 三个顶层包：后台与坐席接口、客户侧及两边共用的业务、非 HTTP 的 WebSocket 协议与网关。IM 的会话和消息只保留一份实现，客户侧、坐席侧和网关都复用同一套服务。

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 后端 | Java 21、Spring Boot 4.1、MyBatis、Netty、Spring AI、LangGraph4J |
| 前端 | React 19、TypeScript、ChatUI、Ant Design Pro、Ant Design X |
| AI / 检索 | DeepSeek、火山方舟视觉模型、BGE-M3、BGE-Reranker-v2-M3、PGVector、Lucene、RAGAS |
| 存储 / 基础设施 | MySQL 8、Redis / Redisson、PostgreSQL + pgvector、七牛云 Kodo、Docker Compose |

## 快速开始

**环境要求**：JDK 21、Maven 3.9+、Node.js 22+、Docker Desktop。

1. **启动基础组件**

   ```bash
   cd devops
   docker compose up -d mysql redis pgvector
   cd ..
   ```

   > MySQL 只会在数据卷为空的第一次启动时执行建表与 FAQ 导入。如果之前启动失败过，先在 `devops` 下执行 `docker compose down -v` 清空旧数据再重来。

2. **导入知识库快照（可选，体验 RAG 问答时使用）**

   从 [GitHub Releases](https://github.com/no-banana-green/OmniDesk/releases) 下载 `rag-index-v1` 的 `.dump` 文件，放到项目根目录的 `data/customer_service_rag.dump`，然后在项目根目录执行：

   ```bash
   docker exec -i pgvector pg_restore -U rag_user -d customer_service_rag \
     --clean --if-exists --no-owner < ./data/customer_service_rag.dump
   ```

3. **启动本地 BGE 模型服务（可选）**

   ```bash
   cd devops
   docker compose --profile rag-models up -d
   cd ..
   ```

   macOS Apple Silicon 也可以按 `tools/rag-models/README.md` 在宿主机用 `uv` 启动。

4. **配置模型密钥并启动后端**

   参考 `rag-local.yml.example`、`qiniu-local.yml.example` 填写对话模型、视觉模型和对象存储配置，然后：

   ```bash
   mvn spring-boot:run -Dspring-boot.run.profiles=rag
   ```

   HTTP 监听 `8091`，WebSocket 监听 `8092`。

5. **启动两个前端**

   分别新开两个终端，都在项目根目录执行：

   ```bash
   # 终端 1：客户会话端
   cd frontend/api && npm install && npm run dev

   # 终端 2：坐席管理后台
   cd frontend/admin && npm install && npm run start:no-mock
   ```

   浏览器打开 `http://localhost:5173`（客户）和 `http://localhost:8000`（后台）。客户侧首次登录会自动注册；后台使用邮箱验证码登录。

> 后台联调真实后端必须使用 `npm run start:no-mock`，直接用 `npm run dev` 会走前端 mock 数据。

## 目录结构

```text
.
├── src/main/java/no/banana/green
│   ├── admin/       后台与坐席接口、服务
│   ├── api/         客户接口与共享业务（IM、Agent、RAG、工单、FAQ、评测）
│   └── im/          WebSocket 协议与 Netty 网关
├── frontend/api     客户会话端（React + ChatUI）
├── frontend/admin   坐席管理后台（Ant Design Pro）
├── tools/rag-models 本地 BGE 向量化与精排服务
├── tools/rag-eval   RAGAS 评测 Sidecar
├── devops           Docker Compose、MySQL 建表与初始化 SQL
├── docs             设计与技术文档
└── data             本地向量库快照目录
```

## 文档

- 完整学习文档：[OmniDesk 项目文档](https://my.feishu.cn/wiki/Q2iiwAzA5ir4tokzcl1cKI15nVf)
- 仓库内的设计文档：
  - [智能客服 Agent 设计](docs/智能客服Agent设计.md)
  - [客服 FAQ 与 RAG 问答技术说明](docs/客服FAQ与RAG问答技术说明.md)
  - [客服 IM 实现说明](docs/客服IM实现说明.md)
  - [客服工单工具技术方案](docs/客服工单工具技术方案.md)
  - [智能客服上下文与会话记忆技术设计](docs/智能客服上下文与会话记忆技术设计.md)
  - [RAG 可观测性与 RAGAS 评测设计方案](docs/RAG可观测性与RAGAS评测设计方案.md)
- 代码分层与包结构规范见 [AGENTS.md](AGENTS.md)。
