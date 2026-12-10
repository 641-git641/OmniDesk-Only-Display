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

## 想要了解完整项目，请扫码进群
<img width="206" height="207" alt="image" src="https://github.com/user-attachments/assets/9a8915b0-b570-4340-89d3-dbe008eb948c" />

