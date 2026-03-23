# AI Hub 架构设计文档

## 1. 概述

AI Hub 是一个企业级 AI 协作平台，基于 OpenClaw 和 gstack 的多 Agent 架构理念构建。系统采用分层架构设计，将复杂的 AI 协作问题分解为可管理的模块。

## 2. 整体架构

### 2.1 架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Interface                           │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────────┐  │
│  │ Company     │  │ Department  │  │ Personal Dashboard    │  │
│  │ Dashboard   │  │ Kanban      │  │                       │  │
│  └─────────────┘  └─────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API Gateway                              │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────────┐  │
│  │ Task API    │  │ Memory API  │  │ Notification API      │  │
│  └─────────────┘  └─────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────▼───────┐   ┌───────▼───────┐   ┌───────▼───────┐
│  Agent Layer  │   │ Memory Layer  │   │ Integration   │
│               │   │               │   │ Layer         │
└───────────────┘   └───────────────┘   └───────────────┘
        │                     │                     │
┌───────▼───────┐   ┌───────▼───────┐   ┌───────▼───────┐
│  Data Layer   │   │  Cache Layer  │   │ External      │
│               │   │               │   │ Services      │
└───────────────┘   └───────────────┘   └───────────────┘
```

### 2.2 架构原则

1. **分层解耦**：各层之间通过明确定义的接口通信，降低耦合度
2. **异步优先**：采用异步消息队列处理耗时操作，保证系统响应性
3. **可观测性**：内置完整的监控、日志和追踪能力
4. **可扩展性**：支持水平扩展，适应不同规模的企业需求
5. **向后兼容**：保持与 OpenClaw 现有生态的兼容性

## 3. 核心模块设计

### 3.1 Agent 层

Agent 层实现了 gstack 的 16 个专业 Agent 角色，每个 Agent 都是一个独立的服务。

#### 3.1.1 Agent 基类

```typescript
abstract class BaseAgent {
  protected config: AgentConfig;
  protected memory: MemoryService;
  protected logger: Logger;
  
  constructor(config: AgentConfig) {
    this.config = config;
    this.memory = new MemoryService();
    this.logger = createLogger(this.constructor.name);
  }
  
  abstract async execute(task: Task): Promise<AgentResult>;
  
  protected async validateInput(task: Task): Promise<boolean> {
    // 输入验证逻辑
  }
  
  protected async persistResult(result: AgentResult): Promise<void> {
    // 结果持久化逻辑
  }
  
  protected async notifyCompletion(taskId: string, result: AgentResult): Promise<void> {
    // 完成通知逻辑
  }
}
```

#### 3.1.2 Agent 分类

| Agent 类型 | 数量 | 职责 | 技术特点 |
|------------|------|------|----------|
| **战略层** | 2 | 需求验证、战略规划 | LLM 推理、决策分析 |
| **执行层** | 7 | 架构设计、代码实现、质量保障 | 代码生成、测试执行 |
| **交付层** | 3 | 发布管理、文档维护、项目回顾 | 自动化脚本、文档处理 |
| **支持层** | 4 | 安全防护、状态管理、浏览器自动化 | 系统集成、安全控制 |

### 3.2 Memory 层

Memory 层实现了三层记忆持久化架构，提供统一的记忆访问接口。

#### 3.2.1 记忆分层策略

| 记忆类型 | 存储引擎 | TTL | 用途 | 访问模式 |
|----------|----------|-----|------|----------|
| **会话记忆** | Redis | 1-24小时 | 临时上下文、会话状态 | 高频读写 |
| **结构化记忆** | PostgreSQL | 永久 | 长期记忆、重要决策 | 复杂查询 |
| **非结构化记忆** | MongoDB | 永久 | 学习日志、错误记录 | 文档存储 |

#### 3.2.2 统一记忆服务

```typescript
class UnifiedMemoryService {
  private redis: RedisMemory;
  private postgres: PostgresMemory; 
  private mongo: MongoMemory;
  
  async store(key: string, data: any, options: MemoryOptions): Promise<void> {
    // 根据数据类型和访问模式选择合适的存储引擎
    if (options.ttl && options.ttl <= 86400) {
      await this.redis.store(key, data, options.ttl);
    } else if (this.isStructuredData(data)) {
      await this.postgres.store(key, data);
    } else {
      await this.mongo.store(key, data);
    }
    
    // 同步到文件系统（OpenClaw 兼容）
    if (options.syncToFilesystem) {
      await this.syncToFilesystem(key, data);
    }
  }
  
  async retrieve(key: string): Promise<any> {
    // 优先从 Redis 缓存获取
    const cached = await this.redis.get(key);
    if (cached) return cached;
    
    // 尝试从 PostgreSQL 获取
    const structured = await this.postgres.get(key);
    if (structured) {
      await this.redis.setex(key, 3600, structured); // 缓存1小时
      return structured;
    }
    
    // 最后尝试 MongoDB
    const unstructured = await this.mongo.get(key);
    if (unstructured) {
      await this.redis.setex(key, 1800, unstructured); // 缓存30分钟
      return unstructured;
    }
    
    return null;
  }
}
```

### 3.3 Integration 层

Integration 层负责与外部系统的集成，包括 OpenClaw 和 gstack。

#### 3.3.1 OpenClaw 集成

```typescript
class OpenClawIntegration {
  private workspacePath: string;
  private sessionManager: SessionManager;
  
  async syncTaskStatus(sessionId: string, taskStatus: TaskStatus): Promise<void> {
    // 更新 OpenClaw 会话状态
    await this.sessionManager.updateSessionStatus(sessionId, taskStatus);
    
    // 同步到 AI Hub 任务系统
    await this.taskService.updateTaskFromOpenClaw(sessionId, taskStatus);
  }
  
  async triggerAgentInSession(sessionId: string, agentName: string, task: any): Promise<void> {
    // 在 OpenClaw 会话中触发特定 Agent
    await this.sessionManager.sendMessage(sessionId, `/trigger ${agentName} ${JSON.stringify(task)}`);
  }
}
```

#### 3.3.2 gstack 集成

```typescript
class GStackIntegration {
  private gstackPath: string;
  
  async executeWorkflow(workflowType: string, context: any): Promise<WorkflowResult> {
    // 根据工作流类型选择对应的 gstack 技能
    const skillMap = {
      'product-development': ['office-hours', 'plan-ceo-review', 'plan-eng-review', 'ship'],
      'rapid-prototype': ['office-hours', 'browse', 'qa'],
      'emergency-fix': ['investigate', 'review', 'ship']
    };
    
    const skills = skillMap[workflowType] || [];
    const results = [];
    
    for (const skill of skills) {
      const result = await this.executeGStackSkill(skill, context);
      results.push(result);
      
      // 检查是否需要人工确认
      if (result.requiresHumanConfirmation) {
        await this.waitForHumanConfirmation(result);
      }
    }
    
    return { results, workflowType };
  }
}
```

### 3.4 Data Layer

Data 层提供统一的数据访问接口，封装底层数据库的具体实现。

#### 3.4.1 任务数据模型

```sql
-- 任务表
CREATE TABLE tasks (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  description TEXT,
  department VARCHAR(50) NOT NULL,
  role VARCHAR(50) NOT NULL,
  agent_type VARCHAR(20) NOT NULL DEFAULT 'human',
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  priority INTEGER NOT NULL DEFAULT 1 CHECK (priority BETWEEN 1 AND 5),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  started_at TIMESTAMP WITH TIME ZONE,
  completed_at TIMESTAMP WITH TIME ZONE,
  parent_task_id UUID REFERENCES tasks(id),
  project_id VARCHAR(100),
  tags TEXT[],
  metadata JSONB
);

-- 任务依赖关系
CREATE TABLE task_dependencies (
  task_id UUID REFERENCES tasks(id),
  depends_on_task_id UUID REFERENCES tasks(id),
  dependency_type VARCHAR(20) DEFAULT 'sequential',
  PRIMARY KEY (task_id, depends_on_task_id)
);

-- 任务历史记录
CREATE TABLE task_history (
  id SERIAL PRIMARY KEY,
  task_id UUID REFERENCES tasks(id),
  event_type VARCHAR(50) NOT NULL,
  event_data JSONB NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### 3.4.2 数据访问服务

```typescript
class TaskService {
  private db: Pool;
  
  async createTask(task: CreateTaskDTO): Promise<Task> {
    const query = `
      INSERT INTO tasks (title, description, department, role, agent_type, priority, project_id, tags, metadata)
      VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
      RETURNING *;
    `;
    
    const result = await this.db.query(query, [
      task.title, task.description, task.department, task.role,
      task.agent_type, task.priority, task.project_id, task.tags, task.metadata
    ]);
    
    return result.rows[0];
  }
  
  async updateTaskStatus(taskId: string, status: string, metadata?: any): Promise<void> {
    const query = `
      UPDATE tasks 
      SET status = $1, 
          ${status === 'in_progress' ? 'started_at = COALESCE(started_at, NOW()), ' : ''}
          ${status === 'completed' ? 'completed_at = NOW(), ' : ''}
          metadata = metadata || $2
      WHERE id = $3;
    `;
    
    await this.db.query(query, [status, metadata || {}, taskId]);
    
    // 记录历史事件
    await this.recordTaskEvent(taskId, 'status_change', { status, metadata });
  }
  
  async getDashboardOverview(): Promise<DashboardOverview> {
    const query = `
      SELECT 
        department,
        COUNT(*) as total_tasks,
        COUNT(*) FILTER (WHERE status = 'completed') as completed_tasks,
        COUNT(*) FILTER (WHERE status = 'blocked') as blocked_tasks,
        AVG(EXTRACT(EPOCH FROM (completed_at - created_at))) as avg_completion_time
      FROM tasks 
      GROUP BY department;
    `;
    
    const result = await this.db.query(query);
    return result.rows;
  }
}
```

### 3.5 Cache Layer

Cache 层使用 Redis 实现高性能缓存，提升系统响应速度。

#### 3.5.1 缓存策略

| 缓存类型 | Key 模式 | TTL | 更新策略 |
|----------|----------|-----|----------|
| **任务状态** | `task:status:{taskId}` | 5分钟 | 写时更新 |
| **部门概览** | `dashboard:dept:{dept}` | 10分钟 | 定时刷新 |
| **用户会话** | `session:{sessionId}` | 1小时 | 访问续期 |
| **API 响应** | `api:{endpoint}:{params}` | 2分钟 | 写失效 |

#### 3.5.2 缓存服务

```typescript
class CacheService {
  private redis: Redis;
  
  async get<T>(key: string): Promise<T | null> {
    const data = await this.redis.get(key);
    return data ? JSON.parse(data) : null;
  }
  
  async set<T>(key: string, value: T, ttl: number = 3600): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }
  
  async invalidate(pattern: string): Promise<void> {
    // 批量删除匹配模式的缓存
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
  }
  
  // 缓存装饰器
  cache(ttl: number = 3600) {
    return (target: any, propertyKey: string, descriptor: PropertyDescriptor) => {
      const originalMethod = descriptor.value;
      
      descriptor.value = async function(...args: any[]) {
        const cacheKey = `${propertyKey}:${JSON.stringify(args)}`;
        const cached = await this.cacheService.get(cacheKey);
        
        if (cached) {
          return cached;
        }
        
        const result = await originalMethod.apply(this, args);
        await this.cacheService.set(cacheKey, result, ttl);
        
        return result;
      };
      
      return descriptor;
    };
  }
}
```

## 4. API 设计

### 4.1 RESTful API

#### 4.1.1 任务管理 API

| Endpoint | Method | Description | Auth Required |
|----------|--------|-------------|---------------|
| `/api/tasks` | POST | 创建新任务 | ✅ |
| `/api/tasks/{id}` | GET | 获取任务详情 | ✅ |
| `/api/tasks/{id}/status` | PUT | 更新任务状态 | ✅ |
| `/api/tasks` | GET | 查询任务列表 | ✅ |
| `/api/tasks/{id}/dependencies` | POST | 添加任务依赖 | ✅ |

#### 4.1.2 仪表板 API

| Endpoint | Method | Description | Auth Required |
|----------|--------|-------------|---------------|
| `/api/dashboard/company` | GET | 获取公司总览 | ✅ |
| `/api/dashboard/department/{dept}` | GET | 获取部门详情 | ✅ |
| `/api/dashboard/role/{role}` | GET | 获取岗位任务 | ✅ |
| `/api/dashboard/notifications` | GET | 获取实时通知 | ✅ |

### 4.2 WebSocket API

#### 4.2.1 实时事件

| Event Type | Payload | Description |
|------------|---------|-------------|
| `task_update` | `{ taskId, status, progress }` | 任务状态更新 |
| `task_blocked` | `{ taskId, reason, assignee }` | 任务被阻塞 |
| `agent_status` | `{ agentName, status, message }` | Agent 状态变化 |
| `notification` | `{ type, message, timestamp }` | 系统通知 |

## 5. 部署架构

### 5.1 Docker Compose 配置

```yaml
version: '3.8'
services:
  # 数据库服务
  postgres:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: 0okm9ijn
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7
    command: redis-server --requirepass re2019
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
  
  mongo:
    image: mongo:8
    volumes:
      - mongo_data:/data/db
    ports:
      - "27017:27017"
  
  # 应用服务
  aihub-api:
    build: .
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:0okm9ijn@postgres:5432/aihub
      - REDIS_URL=redis://:re2019@redis:6379
      - MONGODB_URL=mongodb://mongo:27017/aihub
    ports:
      - "3000:3000"
    depends_on:
      - postgres
      - redis
      - mongo
  
  aihub-web:
    build: ./frontend
    ports:
      - "8080:80"
    depends_on:
      - aihub-api

volumes:
  postgres_data:
  redis_data:
  mongo_data:
```

### 5.2 Kubernetes 配置（可选）

对于大规模部署，提供 Kubernetes 配置：

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: aihub-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: aihub-api
  template:
    metadata:
      labels:
        app: aihub-api
    spec:
      containers:
      - name: api
        image: aihub/api:latest
        envFrom:
        - configMapRef:
            name: aihub-config
        - secretRef:
            name: aihub-secrets
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: aihub-api
spec:
  selector:
    app: aihub-api
  ports:
  - protocol: TCP
    port: 3000
    targetPort: 3000
```

## 6. 监控和运维

### 6.1 监控指标

| 指标类别 | 具体指标 | 告警阈值 |
|----------|----------|----------|
| **系统健康** | CPU 使用率、内存使用率、磁盘空间 | >80% |
| **应用性能** | API 响应时间、错误率、吞吐量 | 响应时间>2s, 错误率>1% |
| **业务指标** | 任务完成率、阻塞任务数、AI 协作比例 | 阻塞任务>10, 完成率<80% |
| **数据库** | 连接数、查询延迟、缓存命中率 | 连接数>80%, 延迟>100ms |

### 6.2 日志策略

- **结构化日志**：使用 JSON 格式，包含 traceId 用于链路追踪
- **日志级别**：DEBUG（开发）、INFO（生产）、ERROR（告警）
- **日志轮转**：按天轮转，保留 30 天
- **敏感信息**：自动脱敏处理

### 6.3 备份策略

- **数据库备份**：每日全量备份 + 每小时增量备份
- **配置备份**：Git 版本控制 + 定期快照
- **文件系统备份**：关键文件定期同步到对象存储

## 7. 安全设计

### 7.1 认证授权

- **JWT Token**：基于角色的访问控制（RBAC）
- **OAuth 2.0**：支持第三方登录集成
- **API 密钥**：机器对机器通信的安全认证

### 7.2 数据安全

- **传输加密**：HTTPS + TLS 1.3
- **存储加密**：敏感数据字段级加密
- **审计日志**：所有敏感操作的完整审计跟踪

### 7.3 安全扫描

- **依赖扫描**：自动检测第三方依赖的安全漏洞
- **代码扫描**：静态代码分析发现安全问题
- **渗透测试**：定期进行安全渗透测试

## 8. 扩展性设计

### 8.1 水平扩展

- **无状态服务**：API 服务可以水平扩展
- **数据库读写分离**：支持只读副本分担查询负载
- **缓存集群**：Redis 集群支持大容量缓存

### 8.2 插件架构

- **Agent 插件**：支持自定义 Agent 实现
- **集成插件**：支持新的第三方系统集成
- **可视化插件**：支持自定义仪表板组件

### 8.3 多租户支持

- **数据隔离**：按租户隔离数据存储
- **资源配额**：限制每个租户的资源使用
- **定制化**：支持租户级别的品牌和功能定制

## 9. 性能优化

### 9.1 数据库优化

- **索引策略**：为常用查询字段创建复合索引
- **查询优化**：避免 N+1 查询，使用批量操作
- **连接池**：合理配置数据库连接池大小

### 9.2 缓存优化

- **多级缓存**：本地缓存 + Redis 缓存
- **缓存预热**：启动时预加载热点数据
- **缓存穿透防护**：空值缓存防止恶意攻击

### 9.3 异步处理

- **消息队列**：使用 RabbitMQ/Kafka 处理耗时任务
- **批处理**：合并小操作减少数据库压力
- **懒加载**：按需加载非关键数据

## 10. 测试策略

### 10.1 测试金字塔

- **单元测试**：覆盖核心业务逻辑（目标覆盖率 80%+）
- **集成测试**：验证模块间集成（目标覆盖率 60%+）
- **端到端测试**：模拟真实用户场景（关键路径 100% 覆盖）
- **性能测试**：验证系统在负载下的表现

### 10.2 CI/CD 流程

```mermaid
graph LR
A[代码提交] --> B[单元测试]
B --> C[集成测试]
C --> D[代码质量检查]
D --> E[容器构建]
E --> F[部署到测试环境]
F --> G[端到端测试]
G --> H[部署到生产环境]
```

## 11. 未来演进

### 11.1 短期计划（1-3个月）

- 完善核心 Agent 功能
- 实现基础可视化仪表板
- 集成 OpenClaw 和 gstack

### 11.2 中期计划（3-6个月）

- 支持多租户架构
- 实现高级分析功能
- 优化性能和可扩展性

### 11.3 长期计划（6-12个月）

- 支持更多 AI 模型和平台
- 实现预测性分析和智能推荐
- 构建开放的插件生态系统

## 12. 附录

### 12.1 术语表

- **Agent**：专业的 AI 角色，负责特定领域的任务
- **工作流**：预定义的任务执行序列
- **记忆持久化**：将 AI 学习和经验持久化存储
- **质量门控**：确保任务质量的检查点

### 12.2 参考资料

- [gstack 多 Agent 指挥中心](https://github.com/garrytan/gstack)
- [OpenClaw 文档](https://docs.openclaw.ai)
- [PostgreSQL 性能调优指南](https://www.postgresql.org/docs/current/performance-tips.html)
- [Redis 最佳实践](https://redis.io/topics/best-practices)

---

本文档将持续更新，以反映系统的最新架构和设计决策。