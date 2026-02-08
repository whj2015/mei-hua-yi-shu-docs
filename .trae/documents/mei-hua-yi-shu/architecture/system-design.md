# 系统架构设计

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [技术架构](./tech-stack.md), [部署架构](./deployment.md), [数据库设计](../database/schema.md)

---

## 1. 架构概述

### 1.1 设计原则

- **边缘优先**: 利用 Cloudflare 全球边缘网络
- **无服务器**: 按需计算，自动扩展
- **数据就近**: 数据存储在边缘节点
- **安全可靠**: 多层次安全防护

### 1.2 架构全景

```
┌─────────────────────────────────────────────────────────────────┐
│                         客户端层                                 │
├─────────────────────────────────────────────────────────────────┤
│  Web App (React)  │  Mobile (PWA)  │  Mini Program             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼ HTTPS
┌─────────────────────────────────────────────────────────────────┐
│                      Cloudflare 边缘层                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │   Workers   │    │   Workers   │    │   Workers   │         │
│  │   (Hono)    │◄──►│   (Hono)    │◄──►│   (Hono)    │         │
│  │  全球节点    │    │  全球节点    │    │  全球节点    │         │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘         │
│         │                  │                  │                │
│         └──────────────────┼──────────────────┘                │
│                            │                                   │
│         ┌──────────────────┼──────────────────┐                │
│         ▼                  ▼                  ▼                │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │     D1      │    │     KV      │    │     R2      │         │
│  │  (SQLite)   │    │  (Key-Value)│    │  (Object)   │         │
│  │  关系数据    │    │  缓存数据    │    │  文件存储    │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 系统分层

### 2.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                      表现层 (Presentation)                   │
├─────────────────────────────────────────────────────────────┤
│  React Components  │  Pages  │  Hooks  │  Stores            │
├─────────────────────────────────────────────────────────────┤
│                      应用层 (Application)                    │
├─────────────────────────────────────────────────────────────┤
│  Services  │  Utils  │  Algorithms  │  Validators           │
├─────────────────────────────────────────────────────────────┤
│                      接口层 (API)                            │
├─────────────────────────────────────────────────────────────┤
│  REST API  │  Auth Middleware  │  Rate Limiting             │
├─────────────────────────────────────────────────────────────┤
│                      数据层 (Data)                           │
├─────────────────────────────────────────────────────────────┤
│  D1 Database  │  KV Cache  │  R2 Storage                    │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 模块划分

```
apps/
├── web/                          # 前端应用
│   ├── src/
│   │   ├── components/           # UI组件
│   │   │   ├── common/           # 通用组件
│   │   │   ├── divination/       # 起卦组件
│   │   │   ├── dream/            # 解梦组件
│   │   │   └── user/             # 用户组件
│   │   ├── pages/                # 页面
│   │   ├── hooks/                # 自定义Hooks
│   │   ├── stores/               # 状态管理
│   │   ├── services/             # API服务
│   │   └── utils/                # 工具函数
│   └── package.json
│
└── api/                          # 后端API
    ├── src/
    │   ├── routes/               # 路由
    │   │   ├── auth.ts           # 认证路由
    │   │   ├── hexagram.ts       # 起卦路由
    │   │   ├── dream.ts          # 解梦路由
    │   │   ├── records.ts        # 记录路由
    │   │   └── community.ts      # 社区路由
    │   ├── middleware/           # 中间件
    │   │   ├── auth.ts           # 认证中间件
    │   │   ├── rateLimit.ts      # 限流中间件
    │   │   └── errorHandler.ts   # 错误处理
    │   ├── services/             # 业务逻辑
    │   ├── utils/                # 工具函数
    │   └── index.ts              # 入口
    └── package.json
```

---

## 3. 数据流向

### 3.1 起卦流程

```
用户输入 → 前端验证 → API请求 → 算法计算 → 数据存储 → 结果返回
   │           │           │           │           │           │
   ▼           ▼           ▼           ▼           ▼           ▼
┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
│选择起│   │检查参│   │Workers│   │起卦算│   │D1存储│   │JSON响│
│卦方法│──►│数有效│──►│接收请│──►│法计算│──►│记录  │──►│应结果│
│输入参│   │性    │   │求    │   │卦象  │   │      │   │      │
│数    │   │      │   │      │   │      │   │      │   │      │
└──────┘   └──────┘   └──────┘   └──────┘   └──────┘   └──────┘
```

### 3.2 数据流图

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│  Client │────►│  Worker │────►│   D1    │
│   (Web) │◄────│  (API)  │◄────│ (SQL)   │
└────┬────┘     └────┬────┘     └─────────┘
     │               │
     │         ┌─────┴─────┐
     │         │           │
     │         ▼           ▼
     │     ┌───────┐   ┌───────┐
     └────►│  KV   │   │  R2   │
           │(Cache)│   │(Files)│
           └───────┘   └───────┘
```

---

## 4. 核心模块设计

### 4.1 认证模块

```typescript
// 认证流程
interface AuthFlow {
  // 注册
  register(email: string, password: string): Promise<User>;
  
  // 登录
  login(email: string, password: string): Promise<Tokens>;
  
  // Token刷新
  refreshToken(refreshToken: string): Promise<Tokens>;
  
  // 登出
  logout(userId: string): Promise<void>;
}

// Token结构
interface Tokens {
  accessToken: string;   // 短期有效（15分钟）
  refreshToken: string;  // 长期有效（7天）
}

// JWT Payload
interface JWTPayload {
  sub: string;        // 用户ID
  email: string;      // 邮箱
  iat: number;        // 签发时间
  exp: number;        // 过期时间
}
```

### 4.2 起卦模块

```typescript
// 起卦服务
interface DivinationService {
  // 时间起卦
  timeDivination(params: TimeParams): Promise<DivinationResult>;
  
  // 数字起卦
  numberDivination(params: NumberParams): Promise<DivinationResult>;
  
  // 随机起卦
  randomDivination(): Promise<DivinationResult>;
  
  // 声音起卦
  soundDivination(params: SoundParams): Promise<DivinationResult>;
  
  // 方位起卦
  directionDivination(params: DirectionParams): Promise<DivinationResult>;
}

// 起卦结果
interface DivinationResult {
  id: string;
  userId: string;
  method: DivinationMethod;
  params: Record<string, unknown>;
  
  // 卦象
  benGua: HexagramInfo;
  bianGua?: HexagramInfo;
  huGua?: HexagramInfo;
  
  // 分析
  tiYong: TiYongAnalysis;
  interpretation: string;
  
  // 时间戳
  createdAt: string;
}
```

### 4.3 记录模块

```typescript
// 记录服务
interface RecordService {
  // 创建记录
  create(record: CreateRecordDTO): Promise<Record>;
  
  // 查询记录
  findById(id: string): Promise<Record | null>;
  findByUser(userId: string, options: QueryOptions): Promise<Record[]>;
  
  // 更新记录
  update(id: string, data: UpdateRecordDTO): Promise<Record>;
  
  // 删除记录
  delete(id: string): Promise<void>;
  
  // 搜索
  search(userId: string, keyword: string): Promise<Record[]>;
  
  // 导出
  export(userId: string, format: 'json' | 'csv'): Promise<Blob>;
}
```

---

## 5. 安全设计

### 5.1 安全架构

```
┌─────────────────────────────────────────────────────────────┐
│                        安全层                                │
├─────────────────────────────────────────────────────────────┤
│  HTTPS/TLS  │  WAF  │  DDoS Protection  │  Bot Management   │
├─────────────────────────────────────────────────────────────┤
│                        应用层                                │
├─────────────────────────────────────────────────────────────┤
│  JWT Auth  │  Rate Limit  │  Input Validation  │  CORS      │
├─────────────────────────────────────────────────────────────┤
│                        数据层                                │
├─────────────────────────────────────────────────────────────┤
│  Encryption  │  Access Control  │  Audit Log               │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 防护措施

| 层级 | 措施 | 实现 |
|------|------|------|
| 网络层 | HTTPS | Cloudflare SSL |
| 应用层 | 限流 | 每分钟100请求 |
| 应用层 | 认证 | JWT + Refresh Token |
| 应用层 | 输入验证 | Zod Schema |
| 数据层 | 加密 | AES-256 |
| 数据层 | 访问控制 | RBAC |

---

## 6. 性能设计

### 6.1 缓存策略

```typescript
// 缓存层级
interface CacheStrategy {
  // 浏览器缓存
  browser: {
    staticAssets: '1 year';
    apiResponses: '5 minutes';
  };
  
  // CDN缓存
  cdn: {
    staticAssets: '1 year';
    apiResponses: '1 minute';
  };
  
  // KV缓存
  kv: {
    hexagramData: '30 days';
    userSession: '7 days';
    rateLimit: '1 minute';
  };
}

// 缓存键命名
const CACHE_KEYS = {
  hexagram: (name: string) => `hexagram:${name}`,
  user: (id: string) => `user:${id}`,
  session: (token: string) => `session:${token}`,
  rateLimit: (ip: string) => `ratelimit:${ip}`,
};
```

### 6.2 优化策略

| 策略 | 实现 | 效果 |
|------|------|------|
| 边缘缓存 | Cloudflare Cache API | 减少延迟 |
| 数据预取 | 常用数据预加载 | 提升体验 |
| 懒加载 | 组件按需加载 | 减少首屏时间 |
| 代码分割 | 路由级分割 | 减少包体积 |

---

## 7. 监控与日志

### 7.1 监控指标

```typescript
// 性能指标
interface PerformanceMetrics {
  // 响应时间
  responseTime: {
    p50: number;  // 50分位
    p95: number;  // 95分位
    p99: number;  // 99分位
  };
  
  // 错误率
  errorRate: {
    total: number;
    byEndpoint: Record<string, number>;
  };
  
  // 吞吐量
  throughput: {
    requestsPerMinute: number;
    requestsPerHour: number;
  };
}

// 业务指标
interface BusinessMetrics {
  // 用户指标
  users: {
    dailyActive: number;
    monthlyActive: number;
    newUsers: number;
  };
  
  // 功能使用
  features: {
    divinationCount: number;
    dreamCount: number;
    communityPosts: number;
  };
}
```

### 7.2 日志规范

```typescript
// 日志级别
enum LogLevel {
  DEBUG = 'debug',
  INFO = 'info',
  WARN = 'warn',
  ERROR = 'error',
}

// 日志结构
interface LogEntry {
  timestamp: string;
  level: LogLevel;
  message: string;
  context: {
    requestId: string;
    userId?: string;
    endpoint?: string;
    duration?: number;
  };
  metadata?: Record<string, unknown>;
}
```

---

## 8. 相关文档

- [技术架构](./tech-stack.md) - 技术选型说明
- [部署架构](./deployment.md) - 部署和CI/CD流程
- [数据库设计](../database/schema.md) - 数据模型设计
- [安全规范](../security/overview.md) - 安全策略
