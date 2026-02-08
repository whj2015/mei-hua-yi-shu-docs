# 部署架构

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [技术架构](./tech-stack.md), [系统架构](./system-design.md), [开发规范](../development/standards.md)

---

## 1. 部署架构概述

### 1.1 环境划分

| 环境 | 用途 | 域名 | 数据 |
|------|------|------|------|
| **开发** | 本地开发 | localhost | 本地SQLite |
| **测试** | 功能测试 | test.mei-hua-yi-shu.pages.dev | 独立D1 |
| **预发布** | 上线前验证 | staging.mei-hua-yi-shu.pages.dev | 生产数据副本 |
| **生产** | 正式服务 | mei-hua-yi-shu.pages.dev | 生产D1 |

### 1.2 部署架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         开发环境                                 │
├─────────────────────────────────────────────────────────────────┤
│  Localhost:5173  │  Wrangler Dev:8787  │  Local D1 (SQLite)   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼ Git Push
┌─────────────────────────────────────────────────────────────────┐
│                         CI/CD Pipeline                          │
├─────────────────────────────────────────────────────────────────┤
│  Lint → Test → Build → Deploy to Staging → E2E Test → Deploy    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         生产环境                                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │   Pages     │    │   Workers   │    │     D1      │         │
│  │   (Web)     │    │   (API)     │    │  (SQLite)   │         │
│  │  全球边缘    │    │  全球边缘    │    │  边缘复制    │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. CI/CD 流程

### 2.1 GitHub Actions 配置

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm test

  build:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm build

  deploy-staging:
    runs-on: ubuntu-latest
    needs: [build]
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - name: Deploy API to Staging
        run: cd apps/api && wrangler deploy --env staging
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      - name: Deploy Web to Staging
        run: cd apps/web && wrangler pages deploy dist --project-name mei-hua-yi-shu-staging
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}

  deploy-production:
    runs-on: ubuntu-latest
    needs: [build]
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - run: pnpm install
      - name: Deploy API to Production
        run: cd apps/api && wrangler deploy --env production
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      - name: Deploy Web to Production
        run: cd apps/web && wrangler pages deploy dist --project-name mei-hua-yi-shu
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

### 2.2 部署流程图

```
代码提交
    │
    ▼
┌───────────┐
│   Lint    │
└─────┬─────┘
      │
      ▼
┌───────────┐
│   Test    │
└─────┬─────┘
      │
      ▼
┌───────────┐
│   Build   │
└─────┬─────┘
      │
      ├──► 失败 → 通知开发者
      │
      ▼
┌───────────┐
│  Staging  │
└─────┬─────┘
      │
      ▼
┌───────────┐
│  E2E Test │
└─────┬─────┘
      │
      ├──► 失败 → 回滚
      │
      ▼
┌───────────┐
│Production │
└───────────┘
```

---

## 3. 环境配置

### 3.1 Wrangler 配置

```toml
# wrangler.toml (根配置)
name = "mei-hua-yi-shu-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

# 环境变量
[vars]
ENVIRONMENT = "development"

# D1 数据库
[[env.production.d1_databases]]
binding = "DB"
database_name = "mei-hua-yi-shu-prod"
database_id = "your-production-db-id"

[[env.staging.d1_databases]]
binding = "DB"
database_name = "mei-hua-yi-shu-staging"
database_id = "your-staging-db-id"

# KV 命名空间
[[env.production.kv_namespaces]]
binding = "HEXAGRAM_DATA"
id = "your-production-kv-id"

[[env.staging.kv_namespaces]]
binding = "HEXAGRAM_DATA"
id = "your-staging-kv-id"

# 密钥
[env.production.secrets]
JWT_SECRET = "your-production-secret"

[env.staging.secrets]
JWT_SECRET = "your-staging-secret"
```

### 3.2 环境变量

```bash
# .env.example

# 应用配置
APP_NAME=梅花易数
APP_VERSION=1.0.0
ENVIRONMENT=development

# 数据库
D1_DATABASE_ID=your-database-id

# KV存储
KV_NAMESPACE_ID=your-kv-id

# 认证
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# 限流
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW=60

# 日志
LOG_LEVEL=info
```

---

## 4. 数据库迁移

### 4.1 迁移策略

```bash
# 创建迁移
wrangler d1 migrations create mei-hua-yi-shu-prod add_user_table

# 本地执行
wrangler d1 migrations apply mei-hua-yi-shu-prod --local

# 生产环境执行
wrangler d1 migrations apply mei-hua-yi-shu-prod --remote
```

### 4.2 迁移文件示例

```sql
-- migrations/0001_init.sql
-- 初始化数据库

-- 用户表
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- 占卜记录表
CREATE TABLE IF NOT EXISTS hexagram_records (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  ben_gua TEXT NOT NULL,
  dong_yao TEXT NOT NULL,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 索引
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_records_user ON hexagram_records(user_id);
```

---

## 5. 回滚策略

### 5.1 代码回滚

```bash
# 回滚到上一个版本
git revert HEAD

# 回滚到指定版本
git revert <commit-hash>

# 强制回滚（谨慎使用）
git reset --hard <commit-hash>
git push --force
```

### 5.2 数据库回滚

```bash
# 备份当前数据
wrangler d1 export mei-hua-yi-shu-prod --remote --output=backup.sql

# 回滚迁移
wrangler d1 execute mei-hua-yi-shu-prod --remote --file=rollback.sql
```

---

## 6. 监控与告警

### 6.1 监控配置

```typescript
// 监控指标上报
async function reportMetrics(metrics: Metrics) {
  await fetch('https://analytics.cloudflare.com/api', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${ANALYTICS_TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      timestamp: new Date().toISOString(),
      ...metrics,
    }),
  });
}
```

### 6.2 告警规则

| 指标 | 阈值 | 级别 | 通知方式 |
|------|------|------|----------|
| 错误率 | > 5% | P0 | 电话+短信 |
| 响应时间 | > 500ms | P1 | 邮件+Slack |
| 5xx错误 | > 10/分钟 | P0 | 电话+短信 |
| 4xx错误 | > 100/分钟 | P2 | Slack |

---

## 7. 相关文档

- [技术架构](./tech-stack.md) - 技术选型说明
- [系统架构](./system-design.md) - 整体架构设计
- [开发规范](../development/standards.md) - 开发流程规范
- [故障排查](../development/troubleshooting.md) - 常见问题处理
