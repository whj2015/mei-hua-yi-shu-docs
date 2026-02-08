# 数据迁移

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [数据库设计](./schema.md), [部署架构](../architecture/deployment.md)

---

## 1. 迁移策略

### 1.1 迁移原则

- **版本控制**: 每个迁移文件对应一个版本
- **幂等性**: 迁移脚本可重复执行
- **可回滚**: 每个迁移都有对应的回滚脚本
- **原子性**: 单个迁移应尽量原子化

### 1.2 迁移文件命名

```
格式: {sequence}_{description}.sql

示例:
- 0001_init.sql
- 0002_add_user_indexes.sql
- 0003_add_hexagram_records.sql
```

---

## 2. 迁移工具

### 2.1 Wrangler CLI

```bash
# 创建新迁移
wrangler d1 migrations create <database-name> <migration-name>

# 应用迁移（本地）
wrangler d1 migrations apply <database-name> --local

# 应用迁移（远程）
wrangler d1 migrations apply <database-name> --remote

# 查看迁移状态
wrangler d1 migrations list <database-name>
```

### 2.2 迁移配置

```toml
# wrangler.toml
[[d1_databases]]
binding = "DB"
database_name = "mei-hua-yi-shu"
database_id = "your-database-id"
migrations_dir = "migrations"
```

---

## 3. 迁移文件示例

### 3.1 初始化迁移 (0001_init.sql)

```sql
-- 0001_init.sql
-- 初始化数据库表结构

-- 用户表
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  password_hash TEXT NOT NULL,
  avatar_url TEXT,
  total_hexagrams INTEGER DEFAULT 0,
  total_dreams INTEGER DEFAULT 0,
  theme TEXT DEFAULT 'auto',
  language TEXT DEFAULT 'zh-CN',
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  deleted_at TEXT,
  last_login_at TEXT
);

-- 用户表索引
CREATE INDEX IF NOT EXISTS idx_users_email ON users(email);
CREATE INDEX IF NOT EXISTS idx_users_deleted_at ON users(deleted_at) WHERE deleted_at IS NULL;

-- 占卜记录表
CREATE TABLE IF NOT EXISTS hexagram_records (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  title TEXT,
  question TEXT,
  method TEXT NOT NULL,
  method_params TEXT,
  ben_gua TEXT NOT NULL,
  bian_gua TEXT,
  hu_gua TEXT,
  dong_yao TEXT NOT NULL,
  interpretation TEXT,
  year_ganzhi TEXT,
  month_ganzhi TEXT,
  day_ganzhi TEXT,
  hour_ganzhi TEXT,
  tags TEXT,
  notes TEXT,
  is_bookmarked INTEGER DEFAULT 0,
  feedback_status TEXT,
  feedback_notes TEXT,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 占卜记录表索引
CREATE INDEX IF NOT EXISTS idx_hexagram_user_created ON hexagram_records(user_id, created_at);
CREATE INDEX IF NOT EXISTS idx_hexagram_method ON hexagram_records(method);
CREATE INDEX IF NOT EXISTS idx_hexagram_bookmark ON hexagram_records(user_id, is_bookmarked, created_at);

-- 解梦记录表
CREATE TABLE IF NOT EXISTS dream_records (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  title TEXT,
  content TEXT NOT NULL,
  elements TEXT,
  mood TEXT,
  interpretation TEXT,
  tags TEXT,
  notes TEXT,
  is_bookmarked INTEGER DEFAULT 0,
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 解梦记录表索引
CREATE INDEX IF NOT EXISTS idx_dream_user_created ON dream_records(user_id, created_at);

-- 系统配置表
CREATE TABLE IF NOT EXISTS app_config (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  description TEXT,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- 初始化配置
INSERT OR IGNORE INTO app_config (key, value, description) VALUES
('app_version', '1.0.0', '应用版本'),
('maintenance_mode', 'false', '维护模式'),
('max_records_per_user', '1000', '每用户最大记录数'),
('allow_registration', 'true', '允许注册');

-- 迁移记录表
CREATE TABLE IF NOT EXISTS migrations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  version TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  applied_at TEXT DEFAULT CURRENT_TIMESTAMP,
  checksum TEXT NOT NULL,
  execution_time_ms INTEGER
);
```

### 3.2 添加讨论功能 (0002_add_discussions.sql)

```sql
-- 0002_add_discussions.sql
-- 添加社区讨论功能

-- 讨论表
CREATE TABLE IF NOT EXISTS discussions (
  id TEXT PRIMARY KEY,
  author_id TEXT NOT NULL,
  type TEXT DEFAULT 'discussion',
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  record_ref TEXT,
  record_type TEXT,
  replies_count INTEGER DEFAULT 0,
  views_count INTEGER DEFAULT 0,
  likes_count INTEGER DEFAULT 0,
  is_pinned INTEGER DEFAULT 0,
  is_locked INTEGER DEFAULT 0,
  status TEXT DEFAULT 'active',
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (author_id) REFERENCES users(id)
);

-- 讨论表索引
CREATE INDEX IF NOT EXISTS idx_discussion_type_created ON discussions(type, created_at);
CREATE INDEX IF NOT EXISTS idx_discussion_author ON discussions(author_id);
CREATE INDEX IF NOT EXISTS idx_discussion_pinned ON discussions(is_pinned, created_at);

-- 回复表
CREATE TABLE IF NOT EXISTS replies (
  id TEXT PRIMARY KEY,
  discussion_id TEXT NOT NULL,
  author_id TEXT NOT NULL,
  content TEXT NOT NULL,
  parent_id TEXT,
  likes_count INTEGER DEFAULT 0,
  status TEXT DEFAULT 'active',
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (discussion_id) REFERENCES discussions(id),
  FOREIGN KEY (author_id) REFERENCES users(id),
  FOREIGN KEY (parent_id) REFERENCES replies(id)
);

-- 回复表索引
CREATE INDEX IF NOT EXISTS idx_reply_discussion ON replies(discussion_id);
CREATE INDEX IF NOT EXISTS idx_reply_author ON replies(author_id);
```

### 3.3 添加用户统计字段 (0003_add_user_stats.sql)

```sql
-- 0003_add_user_stats.sql
-- 添加用户统计字段

-- 添加新字段
ALTER TABLE users ADD COLUMN total_discussions INTEGER DEFAULT 0;
ALTER TABLE users ADD COLUMN total_replies INTEGER DEFAULT 0;

-- 创建触发器：更新用户统计
CREATE TRIGGER IF NOT EXISTS update_user_hexagram_count
AFTER INSERT ON hexagram_records
BEGIN
  UPDATE users 
  SET total_hexagrams = total_hexagrams + 1
  WHERE id = NEW.user_id;
END;

CREATE TRIGGER IF NOT EXISTS update_user_dream_count
AFTER INSERT ON dream_records
BEGIN
  UPDATE users 
  SET total_dreams = total_dreams + 1
  WHERE id = NEW.user_id;
END;
```

---

## 4. 回滚脚本

### 4.1 回滚初始化 (0001_init_rollback.sql)

```sql
-- 0001_init_rollback.sql
-- 回滚初始化迁移

DROP TABLE IF EXISTS replies;
DROP TABLE IF EXISTS discussions;
DROP TABLE IF EXISTS dream_records;
DROP TABLE IF EXISTS hexagram_records;
DROP TABLE IF EXISTS app_config;
DROP TABLE IF EXISTS migrations;
DROP TABLE IF EXISTS users;
```

### 4.2 回滚讨论功能 (0002_add_discussions_rollback.sql)

```sql
-- 0002_add_discussions_rollback.sql
-- 回滚讨论功能

DROP TABLE IF EXISTS replies;
DROP TABLE IF EXISTS discussions;
```

---

## 5. 数据迁移最佳实践

### 5.1 迁移前准备

```bash
# 1. 备份数据
wrangler d1 export mei-hua-yi-shu --remote --output=backup_$(date +%Y%m%d).sql

# 2. 在本地测试迁移
wrangler d1 migrations apply mei-hua-yi-shu --local

# 3. 验证数据完整性
wrangler d1 execute mei-hua-yi-shu --local --command="SELECT COUNT(*) FROM users"
```

### 5.2 迁移执行

```bash
# 1. 选择低峰期执行
# 2. 先执行到预发布环境
wrangler d1 migrations apply mei-hua-yi-shu-staging --remote

# 3. 验证无误后执行到生产环境
wrangler d1 migrations apply mei-hua-yi-shu --remote
```

### 5.3 迁移后验证

```typescript
// 迁移验证脚本
async function verifyMigration(db: D1Database): Promise<boolean> {
  const checks = [
    // 检查表是否存在
    { name: 'users', sql: "SELECT name FROM sqlite_master WHERE type='table' AND name='users'" },
    { name: 'hexagram_records', sql: "SELECT name FROM sqlite_master WHERE type='table' AND name='hexagram_records'" },
    // 检查索引是否存在
    { name: 'idx_users_email', sql: "SELECT name FROM sqlite_master WHERE type='index' AND name='idx_users_email'" },
  ];
  
  for (const check of checks) {
    const result = await db.prepare(check.sql).first();
    if (!result) {
      console.error(`验证失败: ${check.name}`);
      return false;
    }
  }
  
  console.log('所有验证通过');
  return true;
}
```

---

## 6. 数据种子

### 6.1 卦象数据种子

```sql
-- seeds/hexagram_data.sql
-- 六十四卦基础数据

INSERT INTO app_config (key, value, description) VALUES
('hexagram_data_version', '1.0.0', '卦象数据版本');

-- 注意：实际卦象数据较大，建议通过脚本批量导入
-- 或使用KV存储卦象数据
```

### 6.2 种子脚本

```typescript
// scripts/seed.ts
import { HexagramData } from '../types';

const hexagrams: HexagramData[] = [
  // 六十四卦数据
  // ...
];

async function seedHexagramData(kv: KVNamespace): Promise<void> {
  for (const hexagram of hexagrams) {
    await kv.put(
      `hexagram:${hexagram.name}:info`,
      JSON.stringify(hexagram),
      { expirationTtl: 60 * 60 * 24 * 30 }  // 30天
    );
  }
  console.log(`已导入 ${hexagrams.length} 个卦象数据`);
}
```

---

## 7. 相关文档

- [数据库设计](./schema.md) - D1数据库设计
- [KV存储设计](./kv-design.md) - KV存储设计
- [部署架构](../architecture/deployment.md) - 部署流程
