# IntelAgent | 企业级竞品情报雷达系统

这是一个基于 **Multi-Agent（多智能体）架构** 和 **FastAPI 微服务** 构建的自动化商业情报挖掘系统。系统通过 AI Agent 实现全网竞品动态的自主检索与结构化分析，并通过持久化缓存层与前端可视化界面实现生产级交付。

## 🚀 核心架构设计

本系统采用经典的前后端分离架构，确保高并发下的稳定性与可扩展性：

- **后端 (FastAPI)**: 提供高性能 API 服务，集成 CrewAI 工作流，支持异步任务执行。
- **持久化层 (SQLite + SQLAlchemy)**: 设计了请求拦截缓存层，对已调研竞品进行结构化存储，二次查询延迟从分钟级降至毫秒级。
- **知识增强 (RAG)**: 支持接入本地行业研报，实现“全网实时数据”与“本地专业知识库”的交叉比对。
- **前端 (Streamlit)**: 响应式 Web 仪表盘，提供流畅的用户交互体验。

## 🛠 技术栈
- **核心框架**: CrewAI, FastAPI, SQLAlchemy
- **数据管理**: SQLite (ORM 管理), Pydantic (数据模型校验)
- **AI 能力**: GLM-4 (智谱 AI), Serper (搜索引擎 API)
- **开发提效**: 深度使用 Cursor/Codex 等 AI Coding 工具进行代码生成与重构

## 💡 功能亮点
1. **智能 Agent 链路**: 研究员 Agent (联网搜集) + 分析师 Agent (SWOT 推演)，全链路自动生成深度分析报告。
2. **零 Token 缓存策略**: 创新性引入缓存拦截器，大幅降低 API 调用成本，优化用户响应体验。
3. **极简启动**: 内置 `run.py` 进程编排脚本，实现前后端服务的一键并发拉起与优雅退出。

## ⚙️ 快速开始

1. **环境依赖**:
   ```bash
   pip install fastapi uvicorn crewai crewai-tools sqlalchemy streamlit requests
