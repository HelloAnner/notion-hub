## 3. 技术架构与数据设计

### 3.1 技术栈选型

#### 3.1.1 后端: Go
| 选择理由 | 说明 |
|----------|------|
| **性能** | 编译型语言，高并发处理能力强，适合同步任务调度 |
| **单二进制** | 单文件部署，无运行时依赖，适合 Docker 打包 |
| **生态** | 丰富的标准库和第三方库 (Gin, GORM, Cron 等) |
| **跨平台** | 支持多平台编译，开发/生产环境一致 |

**核心依赖库:**
- `gin-gonic/gin` - Web 框架
- `gorm.io/gorm` + `gorm.io/driver/sqlite` - ORM 和数据库驱动
- `robfig/cron/v3` - 定时任务调度
- `go-resty/resty/v2` - HTTP 客户端调用外部 API
- `spf13/viper` - 配置管理
- `sirupsen/logrus` - 日志库

#### 3.1.2 前端: Vite + React
| 选择理由 | 说明 |
|----------|------|
| **Vite** | 极速冷启动，HMR 热更新，现代构建工具 |
| **React 18** | 组件化开发，生态成熟 |
| **Ant Design / Chakra UI** | 企业级 UI 组件库，适合 B 端管理界面 |
| **Axios** | HTTP 客户端 |
| **React Query / SWR** | 服务端状态管理，缓存和同步 |

#### 3.1.3 部署: Docker 单镜像
**部署架构:**
```
┌─────────────────────────────────────────────────────────────┐
│                    Docker 容器                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                单容器部署架构                        │   │
│  │                                                      │   │
│  │  ┌─────────────┐    ┌─────────────┐                │   │
│  │  │  Nginx      │    │  Go 后端    │                │   │
│  │  │  (静态文件)  │◄──►│  (API服务)  │                │   │
│  │  │  端口: 8080 │    │  端口: 8081 │                │   │
│  │  └──────┬──────┘    └──────┬──────┘                │   │
│  │         │                  │                        │   │
│  │         └──────────────────┘                        │   │
│  │                    │                                │   │
│  │                    ▼                                │   │
│  │  ┌─────────────────────────────────────────────┐   │   │
│  │  │  SQLite 数据库 (持久化卷挂载)                │   │   │
│  │  │  - /app/data/notion-hub.db                  │   │   │
│  │  │  - /app/data/notion-hub-cache.db            │   │   │
│  │  └─────────────────────────────────────────────┘   │   │
│  │                                                      │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Dockerfile 结构:**
```dockerfile
# 前端构建阶段
FROM node:18-alpine AS frontend-builder
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

# Go 后端构建阶段
FROM golang:1.21-alpine AS backend-builder
WORKDIR /app/backend
COPY backend/go.mod backend/go.sum ./
RUN go mod download
COPY backend/ ./
RUN CGO_ENABLED=1 GOOS=linux go build -o notion-hub .

# 最终运行阶段
FROM alpine:latest
RUN apk --no-cache add ca-certificates sqlite-libs
WORKDIR /app

# 复制前端构建产物
COPY --from=frontend-builder /app/frontend/dist /app/static

# 复制后端二进制
COPY --from=backend-builder /app/backend/notion-hub /app/

# 创建数据目录
RUN mkdir -p /app/data

# Nginx 配置 (反向代理)
COPY nginx.conf /etc/nginx/nginx.conf

# 启动脚本
COPY start.sh /app/
RUN chmod +x /app/start.sh

EXPOSE 8080
VOLUME ["/app/data"]
CMD ["/app/start.sh"]
```

#### 3.1.4 认证策略: 内网免登录
**设计原则:** 运行在内网环境，默认无需登录，所有用户拥有完全权限。

```yaml
认证配置:
  模式: "无认证 (内网模式)"  # 默认
  # 未来可选扩展:
  # 模式: "简单密码"
  # 模式: "LDAP"
  # 模式: "OAuth"

权限控制:
  默认: "完全访问"
  操作审计: 记录所有配置变更到日志
```

**免登录实现:**
- 前端直接调用 API，无 Token 验证
- 后端中间件跳过认证检查
- 操作日志记录客户端 IP 作为操作人标识

### 3.2 数据库选型: SQLite

#### 3.2.1 选型理由
| 特性 | 说明 |
|------|------|
| **零配置** | 无需安装数据库服务器，单文件存储，适合快速部署 |
| **本地缓存** | 完美支持 Notion 文档结构的本地缓存需求 |
| **资源占用低** | 单实例运行，适合中小规模部署 |
| **数据可移植** | 数据库文件可轻松备份、迁移 |
| **并发能力** | 支持多读单写，满足同步任务调度需求 |

#### 3.2.2 数据库文件结构
```
/data
├── notion-hub.db          # 主数据库 (配置、任务、日志)
├── notion-hub-cache.db    # 缓存数据库 (Notion 页面结构缓存)
└── backups/
    ├── notion-hub-20250225.db
    └── notion-hub-20250224.db
```

### 3.3 核心实体关系图
```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   Integration    │────►│   SyncLink       │◄────│   SyncTask       │
│   (集成账号)      │     │   (同步链路)      │     │   (同步任务)      │
├──────────────────┤     ├──────────────────┤     ├──────────────────┤
│ id: PK           │     │ id: PK           │     │ id: PK           │
│ name: String     │     │ name: String     │     │ syncLinkId: FK   │
│ platform: Enum   │     │ sourceId: FK     │     │ status: Enum     │
│ type: Enum       │     │ targetId: FK     │     │ startedAt: Date  │
│ credentials: JSON│     │ direction: Enum  │     │ completedAt: Date│
│ status: Enum     │     │ triggerType: Enum│     │ stats: JSON      │
│ createdBy: FK    │     │ schedule: JSON   │     │ errorLog: Text   │
└──────────────────┘     │ mappingRules:JSON│     └──────────────────┘
                         │ filterRules: JSON│
                         └──────────────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │   SyncRecord     │
                         │   (同步记录)      │
                         ├──────────────────┤
                         │ id: PK           │
                         │ taskId: FK       │
                         │ sourceEntityId   │
                         │ targetEntityId   │
                         │ sourceHash       │
                         │ targetHash       │
                         │ lastSyncAt: Date │
                         └──────────────────┘
```

### 3.4 Notion 文档结构缓存机制

#### 3.4.1 设计目的
由于 Notion API 获取工作空间结构（Workspace Structure）存在以下问题：
- **API 调用耗时**: 获取完整数据库列表需要多次分页请求
- **速率限制**: Notion API 限制每分钟请求数，频繁调用容易触发限流
- **用户体验**: 配置同步规则时，等待 API 响应影响操作流畅性

**解决方案**: 定时将 Notion 工作空间结构同步到本地 SQLite 缓存数据库，配置时直接查询本地数据。

#### 3.4.2 缓存同步策略
| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| 同步间隔 | 15 分钟 | 后台任务定期同步文档结构 |
| 增量更新 | 启用 | 基于 last_edited_time 只同步变更内容 |
| 全量同步 | 每日凌晨 | 每天 2:00 AM 执行一次全量刷新 |
| 手动刷新 | 支持 | 用户在 UI 上可触发即时刷新 |

#### 3.4.3 缓存数据模型
```sql
-- 工作空间信息表
CREATE TABLE notion_workspace (
    id              TEXT PRIMARY KEY,           -- workspace_id
    integration_id  TEXT NOT NULL,              -- 关联的集成账号
    name            TEXT,                       -- 工作空间名称
    icon            TEXT,                       -- 图标 emoji 或 URL
    last_synced_at  DATETIME,                   -- 最后同步时间
    sync_status     TEXT DEFAULT 'idle',        -- idle/syncing/error
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (integration_id) REFERENCES integration(id)
);

-- 页面/数据库缓存表
CREATE TABLE notion_page (
    id              TEXT PRIMARY KEY,           -- page_id 或 database_id
    integration_id  TEXT NOT NULL,              -- 所属集成账号
    workspace_id    TEXT,                       -- 所属工作空间
    parent_id       TEXT,                       -- 父页面/数据库 ID
    type            TEXT NOT NULL,              -- 'page' | 'database' | 'block'
    title           TEXT,                       -- 页面/数据库标题
    icon            TEXT,                       -- 图标
    url             TEXT,                       -- Notion 原始链接
    archived        BOOLEAN DEFAULT 0,          -- 是否已归档

    -- 仅 database 类型有效
    schema_json     TEXT,                       -- 数据库属性结构的 JSON

    -- 同步元数据
    last_edited_time DATETIME,                  -- Notion 端最后修改时间
    last_synced_at   DATETIME,                  -- 本地最后同步时间
    sync_version     INTEGER DEFAULT 0,         -- 同步版本号，用于增量判断

    FOREIGN KEY (integration_id) REFERENCES integration(id)
);

-- 创建索引优化查询
CREATE INDEX idx_notion_page_integration ON notion_page(integration_id);
CREATE INDEX idx_notion_page_parent ON notion_page(parent_id);
CREATE INDEX idx_notion_page_type ON notion_page(type);
CREATE INDEX idx_notion_page_sync_time ON notion_page(last_edited_time);
```

#### 3.4.4 缓存同步流程
```
┌─────────────────────────────────────────────────────────────────────┐
│                     文档结构缓存同步流程                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────────────┐  │
│  │ 定时任务触发 │ ───► │ 获取变更列表 │ ───► │ 增量更新本地缓存     │  │
│  │ (每15分钟)  │      │ (search API)│      │                     │  │
│  └─────────────┘      └─────────────┘      └─────────────────────┘  │
│         │                                              │             │
│         │                                              ▼             │
│         │                                     ┌─────────────────────┐│
│         │                                     │ 递归获取子页面       ││
│         │                                     │ 构建层级结构         ││
│         │                                     └─────────────────────┘│
│         │                                              │             │
│         ▼                                              ▼             │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                     缓存数据库 (SQLite)                        │  │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐│  │
│  │  │  workspace  │    │ notion_page │    │ notion_database     ││  │
│  │  │   (meta)    │    │ (tree)      │    │ (schema cache)      ││  │
│  │  └─────────────┘    └─────────────┘    └─────────────────────┘│  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                  同步规则配置界面                               │  │
│  │  用户选择数据源时，直接查询本地缓存，毫秒级响应                    │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

#### 3.4.5 增量同步算法
```python
# 伪代码：增量同步逻辑
def sync_workspace_structure(integration_id):
    last_sync = get_last_sync_time(integration_id)

    # 1. 获取 Notion 中自上次同步以来变更的页面
    changed_pages = notion.search(
        filter={'timestamp': 'last_edited_time', 'last_edited_time': {'after': last_sync}}
    )

    # 2. 处理变更
    for page in changed_pages:
        if page.archived:
            mark_deleted_in_cache(page.id)
        else:
            # 获取详细信息
            detail = notion.pages.retrieve(page.id) if page.type == 'page' \
                     else notion.databases.retrieve(page.id)

            # 如果是 database，额外获取 schema
            schema = None
            if page.type == 'database':
                schema = notion.databases.retrieve(page.id)

            # 更新或插入缓存
            upsert_cache(integration_id, page, detail, schema)

    # 3. 递归同步子页面（仅针对新增或变更的页面）
    for page in changed_pages:
        if has_children(page.id):
            sync_children_recursive(page.id)

    # 4. 更新同步时间戳
    update_last_sync_time(integration_id)
```

#### 3.4.6 缓存数据使用场景
```
用户创建同步规则时:

1. 选择 Notion 集成账号
   ↓ 查询本地缓存 (sub-millisecond)

2. 显示 Workspace 树形结构
   ├─ 📁 产品团队
   │   ├─ 📄 需求文档 (Page)
   │   └─ 📊 Sprint 看板 (Database) ← 用户选择
   ├─ 📁 研发团队
   │   └─ 📊 Bug 追踪 (Database) ← 用户选择
   └─ 📁 知识库
       └─ 📄 会议纪要 (Page)

3. 选择 Database 后，加载缓存的 schema
   自动显示可用字段:
   - 任务名 (Title)
   - 状态 (Select)
   - 负责人 (Person)
   - 优先级 (Select)
   - 故事点 (Number)
```

#### 3.4.7 刷新控制界面
```
┌─────────────────────────────────────────────────────────────────────┐
│  集成账号: 公司 Notion Workspace                           [刷新 ↻]  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  缓存状态                                                            │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  ✅ 上次同步: 3分钟前                                          │  │
│  │  📊 缓存统计: 数据库 12 个 | 页面 156 个 | 总条目 168          │  │
│  │  ⏱️  同步耗时: 2.3 秒                                          │  │
│  │  🔄 同步模式: 增量同步 (每 15 分钟)                            │  │
│  │                                                                │  │
│  │  [立即刷新]  [全量重建]  [自动同步设置]                        │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  数据源选择                                                          │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ 📁 产品团队                                                    │  │
│  │   ├─ 📄 需求文档                                              │  │
│  │   └─ 📊 Sprint 看板                              [选择]       │  │
│  │ 📁 研发团队                                                    │  │
│  │   └─ 📊 Bug 追踪                                 [选择]       │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.5 关键数据模型定义

#### Integration (集成账号)
| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| name | String | 账号名称，如"公司 Jira" |
| platform | Enum | 平台类型：NOTION, JIRA, CONFLUENCE, GITHUB |
| authType | Enum | 认证类型：OAUTH, API_TOKEN, BASIC_AUTH |
| credentials | JSON | 加密存储的凭证信息 |
| workspaceId | String | 对应平台的工作空间ID |
| status | Enum | 状态：ACTIVE, EXPIRED, REVOKED |
| createdAt | DateTime | 创建时间 |
| updatedAt | DateTime | 更新时间 |

**Notion 集成特有字段:**
| 字段 | 类型 | 说明 |
|------|------|------|
| cacheLastSyncAt | DateTime | 文档结构最后缓存时间 |
| cacheStatus | Enum | 缓存状态: idle/syncing/error |
| cacheAutoSync | Boolean | 是否启用自动缓存同步 |
| cacheSyncInterval | Integer | 自动同步间隔(分钟)，默认15 |

#### SyncLink (同步链路)
| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| name | String | 链路名称 |
| sourceIntegrationId | UUID | 源平台集成账号ID |
| targetIntegrationId | UUID | 目标平台集成账号ID |
| sourceResource | String | 源资源标识，如 Jira Project Key |
| targetResource | String | 目标资源标识，如 Notion Database ID |
| direction | Enum | 同步方向：A_TO_B, B_TO_A, BIDIRECTIONAL |
| triggerType | Enum | 触发类型：MANUAL, SCHEDULED, WEBHOOK |
| schedule | JSON | 定时配置，如 {"type":"cron","expression":"0 */5 * * * *"} |
| status | Enum | 状态：ACTIVE, PAUSED, ERROR |

#### MappingRule (字段映射规则)
```json
{
  "rules": [
    {
      "sourceField": "summary",
      "targetField": "title",
      "sourceType": "TEXT",
      "targetType": "TITLE",
      "transform": "NONE",
      "writable": true
    },
    {
      "sourceField": "status",
      "targetField": "status",
      "sourceType": "SELECT",
      "targetType": "SELECT",
      "transform": "VALUE_MAP",
      "valueMap": {
        "To Do": "未开始",
        "In Progress": "进行中",
        "Done": "已完成"
      },
      "writable": true
    }
  ]
}
```
