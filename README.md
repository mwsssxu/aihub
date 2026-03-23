# AI Hub - AI 时代企业级协作平台

AI Hub 是一个基于 OpenClaw 和 gstack 架构的企业级 AI 协作平台，旨在帮助企业构建 AI 原生的组织架构，实现人类与 AI Agent 的高效协作。

## 🚀 核心特性

### 多 Agent 指挥中心
- **16 个专业 AI Agent 角色**：从产品思考者到发布专家的完整角色体系
- **标准化工作流**：预定义的产品开发、快速原型、紧急修复等工作流
- **智能决策治理**：关键节点的人工确认机制，确保安全可控

### 混合记忆持久化
- **三层记忆架构**：Redis（会话缓存）、PostgreSQL（结构化记忆）、MongoDB（非结构化日志）
- **自动同步**：文件系统与数据库的双向同步，保持 OpenClaw 兼容性
- **智能检索**：基于语义的跨层记忆检索

### 实时可视化监控
- **多层级仪表板**：公司级、部门级、岗位级、任务级的完整可视化
- **实时状态更新**：WebSocket 驱动的实时任务状态推送
- **智能告警**：基于规则的异常检测和告警

### 自主学习改进
- **Self-Improving Agent**：自动记录学习、错误和功能请求
- **持续优化**：基于历史数据的流程和质量改进
- **知识沉淀**：重要学习自动提升到长期记忆

## 🏗️ 技术架构

```
AI Hub
├── frontend/              # 可视化仪表板前端
├── backend/               # API 服务和业务逻辑
├── agents/                # AI Agent 实现
│   ├── strategic/         # 战略层 Agent
│   ├── execution/         # 执行层 Agent  
│   ├── delivery/          # 交付层 Agent
│   └── support/           # 支持层 Agent
├── memory/                # 记忆持久化模块
│   ├── redis/             # Redis 集成
│   ├── postgresql/        # PostgreSQL 集成
│   └── mongodb/           # MongoDB 集成
├── integration/           # 第三方集成
│   ├── openclaw/          # OpenClaw 集成
│   └── gstack/            # gstack 集成
├── docs/                  # 开发文档
└── scripts/               # 运维脚本
```

## 📋 快速开始

### 环境要求
- Node.js 18+
- Docker (用于数据库服务)
- OpenClaw CLI
- Git

### 安装步骤

```bash
# 1. 克隆仓库
git clone git@github.com:mwsssxu/aihub.git
cd aihub

# 2. 安装依赖
npm install

# 3. 启动数据库服务
docker-compose up -d

# 4. 初始化数据库
npm run db:init

# 5. 启动开发服务器
npm run dev
```

### 配置说明

创建 `.env` 文件：

```env
# 数据库配置
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=0okm9ijn
POSTGRES_DB=aihub

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=re2019

MONGODB_URL=mongodb://localhost:27017/aihub

# OpenClaw 配置
OPENCLAW_WORKSPACE=/path/to/openclaw/workspace
```

## 🎯 使用场景

### 企业级 AI 组织建设
- **CEO**：通过 AI 战略官验证业务想法，管理 AI 团队
- **CTO/CPO**：设计和优化 AI 工作流，确保质量门控
- **工程师**：管理个人 AI Agent 团队，提升生产力 10-100 倍
- **设计师**：使用 AI 设计专家进行用户体验优化

### 项目管理
- **标准产品开发**：完整的 9 阶段工作流
- **快速原型验证**：4 阶段快速验证流程  
- **紧急问题修复**：4 阶段应急响应流程

### 持续改进
- **自动学习记录**：记录所有错误、纠正和最佳实践
- **知识沉淀**：重要的学习自动提升到长期记忆
- **流程优化**：基于数据的持续流程改进

## 📊 监控和运维

### 仪表板功能
- **公司总览**：整体任务健康度、部门对比、AI 协作比例
- **部门看板**：任务流状态、岗位负载、质量指标、效率趋势
- **个人工作台**：任务队列、AI Agent 状态、协作视图、学习洞察
- **任务详情**：完整生命周期、AI 决策日志、质量审查记录

### 运维命令
```bash
# 启动服务
npm start

# 运行测试
npm test

# 生成文档
npm run docs

# 数据库迁移
npm run db:migrate

# 性能监控
npm run monitor
```

## 🤝 贡献指南

我们欢迎任何形式的贡献！请查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解详细的贡献流程。

## 📄 许可证

MIT License - 详情请见 [LICENSE](LICENSE)

## 📞 支持

遇到问题？请在 [Issues](https://github.com/mwsssxu/aihub/issues) 中提交问题，我们会尽快回复。