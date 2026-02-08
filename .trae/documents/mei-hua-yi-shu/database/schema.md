# 数据库设计 - D1 表结构

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [KV存储设计](./kv-design.md), [数据迁移](./migrations.md), [后端开发](../development/backend.md)

---

## 1. 设计原则

### 1.1 数据库选型

| 特性 | D1 (SQLite) | 说明 |
|------|-------------|------|
| **类型** | Serverless SQLite | 零配置、自动扩展 |
| **存储** | 500MB (免费版) | 适合中小型应用 |
| **限制** | 单表100万行 | 需合理分区 |
| **注意** | 外键约束需应用层实现 | 详见 [数据完整性](#数据完整性) |

### 1.2 设计规范

- **主键**: 使用 UUID v4，避免自增ID
- **时间戳**: 统一使用 ISO 8601 格式字符串
- **软删除**: 使用 `deleted_at` 字段，保留数据可追溯性
- **索引**: 针对查询场景建立必要索引
- **JSON字段**: 复杂结构使用TEXT存储JSON

---

## 2. 表结构定义

### 2.1 用户表 (users)

```sql
-- 用户表
CREATE TABLE users (
  id TEXT PRIMARY KEY,                    -- UUID v4
  email TEXT UNIQUE NOT NULL,             -- 邮箱，唯一
  name TEXT NOT NULL,                     -- 用户名
  password_hash TEXT NOT NULL,            -- 密码哈希
  avatar_url TEXT,                        -- 头像URL
  
  -- 统计信息
  total_hexagrams INTEGER DEFAULT 0,      -- 占卜记录数
  total_dreams INTEGER DEFAULT 0,         -- 解梦记录数
  
  -- 设置
  theme TEXT DEFAULT 'auto',              -- 主题: light/dark/auto
  language TEXT DEFAULT 'zh-CN',          -- 语言
  
  -- 时间戳
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  deleted_at TEXT,                        -- 软删除标记
  
  -- 最后登录
  last_login_at TEXT
);

-- 索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_deleted_at ON users(deleted_at) WHERE deleted_at IS NULL;
```

**TypeScript 类型定义**:

```typescript
interface User {
  id: string;
  email: string;
  name: string;
  passwordHash: string;
  avatarUrl?: string;
  
  // 统计
  totalHexagrams: number;
  totalDreams: number;
  
  // 设置
  theme: 'light' | 'dark' | 'auto';
  language: string;
  
  // 时间戳
  createdAt: string;
  updatedAt: string;
  deletedAt?: string;
  lastLoginAt?: string;
}
```

### 2.2 占卜记录表 (hexagram_records)

```sql
-- 占卜记录表
CREATE TABLE hexagram_records (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  
  -- 基本信息
  title TEXT,                             -- 标题
  question TEXT,                          -- 占问事项
  
  -- 起卦方法
  method TEXT NOT NULL,                   -- 起卦法: time/number/random/sound/direction
  method_params TEXT,                     -- 起卦参数(JSON)
  
  -- 卦象数据
  ben_gua TEXT NOT NULL,                  -- 本卦
  bian_gua TEXT,                          -- 变卦
  hu_gua TEXT,                            -- 互卦
  dong_yao TEXT NOT NULL,                 -- 动爻位置(JSON数组)
  
  -- 解读内容
  interpretation TEXT,                    -- 解读内容(JSON)
  
  -- 四柱信息
  year_ganzhi TEXT,                       -- 年柱
  month_ganzhi TEXT,                      -- 月柱
  day_ganzhi TEXT,                        -- 日柱
  hour_ganzhi TEXT,                       -- 时柱
  
  -- 元数据
  tags TEXT,                              -- 标签(JSON数组)
  notes TEXT,                             -- 用户备注
  is_bookmarked INTEGER DEFAULT 0,        -- 是否收藏
  
  -- 反馈验证
  feedback_status TEXT,                   -- 反馈状态: pending/fulfilled/unfulfilled
  feedback_notes TEXT,                    -- 反馈备注
  
  -- 时间戳
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 索引
CREATE INDEX idx_hexagram_user_created ON hexagram_records(user_id, created_at);
CREATE INDEX idx_hexagram_method ON hexagram_records(method);
CREATE INDEX idx_hexagram_bookmark ON hexagram_records(user_id, is_bookmarked, created_at);
CREATE INDEX idx_hexagram_ben_gua ON hexagram_records(ben_gua);
CREATE INDEX idx_hexagram_feedback ON hexagram_records(user_id, feedback_status);
```

**TypeScript 类型定义**:

```typescript
interface HexagramRecord {
  id: string;
  userId: string;
  
  // 基本信息
  title?: string;
  question?: string;
  
  // 起卦方法
  method: DivinationMethod;
  methodParams?: Record<string, unknown>;
  
  // 卦象
  benGua: string;
  bianGua?: string;
  huGua?: string;
  dongYao: number[];
  
  // 解读
  interpretation?: HexagramInterpretation;
  
  // 四柱
  yearGanZhi?: string;
  monthGanZhi?: string;
  dayGanZhi?: string;
  hourGanZhi?: string;
  
  // 元数据
  tags?: string[];
  notes?: string;
  isBookmarked: boolean;
  
  // 反馈
  feedbackStatus?: 'pending' | 'fulfilled' | 'unfulfilled';
  feedbackNotes?: string;
  
  // 时间戳
  createdAt: string;
  updatedAt: string;
}

type DivinationMethod = 'time' | 'number' | 'random' | 'sound' | 'direction';
```

### 2.3 解梦记录表 (dream_records)

```sql
-- 解梦记录表
CREATE TABLE dream_records (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  
  -- 基本信息
  title TEXT,                             -- 标题
  content TEXT NOT NULL,                  -- 梦境内容
  
  -- 梦境元素
  elements TEXT,                          -- 梦境元素(JSON数组)
  mood TEXT,                              -- 梦境情绪
  
  -- 解读内容
  interpretation TEXT,                    -- 解读内容(JSON)
  
  -- 元数据
  tags TEXT,                              -- 标签(JSON数组)
  notes TEXT,                             -- 用户备注
  is_bookmarked INTEGER DEFAULT 0,        -- 是否收藏
  
  -- 时间戳
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- 索引
CREATE INDEX idx_dream_user_created ON dream_records(user_id, created_at);
CREATE INDEX idx_dream_bookmark ON dream_records(user_id, is_bookmarked, created_at);
```

### 2.4 讨论表 (discussions)

```sql
-- 讨论表
CREATE TABLE discussions (
  id TEXT PRIMARY KEY,
  author_id TEXT NOT NULL,
  
  -- 内容
  type TEXT DEFAULT 'discussion',         -- 类型: question/analysis/discussion
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  
  -- 关联
  record_ref TEXT,                        -- 关联记录ID
  record_type TEXT,                       -- 记录类型: hexagram/dream
  
  -- 互动数据
  replies_count INTEGER DEFAULT 0,
  views_count INTEGER DEFAULT 0,
  likes_count INTEGER DEFAULT 0,
  
  -- 状态
  is_pinned INTEGER DEFAULT 0,            -- 是否置顶
  is_locked INTEGER DEFAULT 0,            -- 是否锁定
  status TEXT DEFAULT 'active',           -- 状态: active/hidden/deleted
  
  -- 时间戳
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (author_id) REFERENCES users(id)
);

-- 索引
CREATE INDEX idx_discussion_type_created ON discussions(type, created_at);
CREATE INDEX idx_discussion_author ON discussions(author_id);
CREATE INDEX idx_discussion_pinned ON discussions(is_pinned, created_at);
```

### 2.5 回复表 (replies)

```sql
-- 回复表
CREATE TABLE replies (
  id TEXT PRIMARY KEY,
  discussion_id TEXT NOT NULL,
  author_id TEXT NOT NULL,
  
  -- 内容
  content TEXT NOT NULL,
  
  -- 嵌套回复
  parent_id TEXT,                         -- 父回复ID（支持嵌套）
  
  -- 互动
  likes_count INTEGER DEFAULT 0,
  
  -- 状态
  status TEXT DEFAULT 'active',           -- 状态: active/hidden/deleted
  
  -- 时间戳
  created_at TEXT DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP,
  
  FOREIGN KEY (discussion_id) REFERENCES discussions(id),
  FOREIGN KEY (author_id) REFERENCES users(id),
  FOREIGN KEY (parent_id) REFERENCES replies(id)
);

-- 索引
CREATE INDEX idx_reply_discussion ON replies(discussion_id);
CREATE INDEX idx_reply_author ON replies(author_id);
CREATE INDEX idx_reply_parent ON replies(parent_id);
```

### 2.6 系统配置表 (app_config)

```sql
-- 系统配置表
CREATE TABLE app_config (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  description TEXT,
  updated_at TEXT DEFAULT CURRENT_TIMESTAMP
);

-- 初始化配置
INSERT INTO app_config (key, value, description) VALUES
('app_version', '1.0.0', '应用版本'),
('maintenance_mode', 'false', '维护模式'),
('max_records_per_user', '1000', '每用户最大记录数'),
('allow_registration', 'true', '允许注册');
```

### 2.7 数据库迁移记录表 (migrations)

```sql
-- 迁移记录表
CREATE TABLE migrations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  version TEXT UNIQUE NOT NULL,           -- 版本号
  name TEXT NOT NULL,                     -- 迁移名称
  applied_at TEXT DEFAULT CURRENT_TIMESTAMP,
  checksum TEXT NOT NULL,                 -- 校验和
  execution_time_ms INTEGER               -- 执行时间
);
```

---

## 3. 数据完整性

### 3.1 外键约束处理

由于 D1 不完全支持外键约束强制执行，需在应用层实现：

```typescript
/**
 * 检查用户是否存在
 */
async function checkUserExists(userId: string, db: D1Database): Promise<boolean> {
  const result = await db
    .prepare('SELECT 1 FROM users WHERE id = ? AND deleted_at IS NULL')
    .bind(userId)
    .first();
  return result !== null;
}

/**
 * 级联删除用户
 */
async function cascadeDeleteUser(userId: string, db: D1Database): Promise<void> {
  const statements = [
    db.prepare('DELETE FROM hexagram_records WHERE user_id = ?').bind(userId),
    db.prepare('DELETE FROM dream_records WHERE user_id = ?').bind(userId),
    db.prepare('DELETE FROM discussions WHERE author_id = ?').bind(userId),
    db.prepare('DELETE FROM replies WHERE author_id = ?').bind(userId),
    db.prepare('DELETE FROM users WHERE id = ?').bind(userId),
  ];
  
  await db.batch(statements);
}

/**
 * 软删除用户（推荐）
 */
async function softDeleteUser(userId: string, db: D1Database): Promise<void> {
  await db.prepare(`
    UPDATE users 
    SET deleted_at = CURRENT_TIMESTAMP, 
        email = NULL,
        name = '[已删除用户]'
    WHERE id = ?
  `).bind(userId).run();
}
```

### 3.2 数据验证

```typescript
import { z } from 'zod';

// 用户数据验证
const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  name: z.string().min(2).max(50),
  passwordHash: z.string(),
  theme: z.enum(['light', 'dark', 'auto']).default('auto'),
  language: z.string().default('zh-CN'),
});

// 占卜记录验证
const HexagramRecordSchema = z.object({
  id: z.string().uuid(),
  userId: z.string().uuid(),
  method: z.enum(['time', 'number', 'random', 'sound', 'direction']),
  benGua: z.string(),
  dongYao: z.array(z.number().int().min(1).max(6)),
  isBookmarked: z.boolean().default(false),
});
```

---

## 4. 查询模式

### 4.1 常见查询示例

```typescript
// 获取用户的占卜记录列表（分页）
async function getHexagramRecords(
  db: D1Database,
  userId: string,
  options: {
    page?: number;
    pageSize?: number;
    bookmarkedOnly?: boolean;
    method?: string;
  } = {}
): Promise<{ records: HexagramRecord[]; total: number }> {
  const { page = 1, pageSize = 20, bookmarkedOnly = false, method } = options;
  const offset = (page - 1) * pageSize;
  
  let whereClause = 'WHERE user_id = ? AND deleted_at IS NULL';
  const params: (string | number)[] = [userId];
  
  if (bookmarkedOnly) {
    whereClause += ' AND is_bookmarked = 1';
  }
  
  if (method) {
    whereClause += ' AND method = ?';
    params.push(method);
  }
  
  // 查询总数
  const countResult = await db
    .prepare(`SELECT COUNT(*) as total FROM hexagram_records ${whereClause}`)
    .bind(...params)
    .first<{ total: number }>();
  
  // 查询数据
  const records = await db
    .prepare(`
      SELECT * FROM hexagram_records 
      ${whereClause}
      ORDER BY created_at DESC
      LIMIT ? OFFSET ?
    `)
    .bind(...params, pageSize, offset)
    .all<HexagramRecord>();
  
  return {
    records: records.results || [],
    total: countResult?.total || 0,
  };
}

// 搜索记录
async function searchRecords(
  db: D1Database,
  userId: string,
  keyword: string
): Promise<HexagramRecord[]> {
  const searchPattern = `%${keyword}%`;
  
  return await db
    .prepare(`
      SELECT * FROM hexagram_records 
      WHERE user_id = ? 
        AND deleted_at IS NULL
        AND (title LIKE ? OR question LIKE ? OR notes LIKE ?)
      ORDER BY created_at DESC
      LIMIT 50
    `)
    .bind(userId, searchPattern, searchPattern, searchPattern)
    .all<HexagramRecord>()
    .then(r => r.results || []);
}
```

### 4.2 统计查询

```typescript
// 用户统计
async function getUserStats(db: D1Database, userId: string): Promise<UserStats> {
  const hexagramStats = await db
    .prepare(`
      SELECT 
        COUNT(*) as total,
        SUM(CASE WHEN is_bookmarked = 1 THEN 1 ELSE 0 END) as bookmarked,
        COUNT(DISTINCT ben_gua) as unique_gua
      FROM hexagram_records 
      WHERE user_id = ? AND deleted_at IS NULL
    `)
    .bind(userId)
    .first();
  
  const dreamStats = await db
    .prepare(`
      SELECT 
        COUNT(*) as total,
        SUM(CASE WHEN is_bookmarked = 1 THEN 1 ELSE 0 END) as bookmarked
      FROM dream_records 
      WHERE user_id = ? AND deleted_at IS NULL
    `)
    .bind(userId)
    .first();
  
  return {
    hexagrams: {
      total: hexagramStats?.total || 0,
      bookmarked: hexagramStats?.bookmarked || 0,
      uniqueGua: hexagramStats?.unique_gua || 0,
    },
    dreams: {
      total: dreamStats?.total || 0,
      bookmarked: dreamStats?.bookmarked || 0,
    },
  };
}
```

---

## 5. 性能优化

### 5.1 索引策略

```sql
-- 复合索引示例
CREATE INDEX idx_hexagram_user_method_created 
ON hexagram_records(user_id, method, created_at);

-- 部分索引（仅索引未删除数据）
CREATE INDEX idx_users_active 
ON users(email) WHERE deleted_at IS NULL;

-- 覆盖索引
CREATE INDEX idx_hexagram_covering 
ON hexagram_records(user_id, created_at, ben_gua, dong_yao, is_bookmarked);
```

### 5.2 查询优化建议

1. **避免SELECT ***: 明确指定需要的字段
2. **使用参数化查询**: 防止SQL注入，提高性能
3. **批量操作**: 使用 `db.batch()` 减少往返次数
4. **分页查询**: 大数据量使用游标分页

---

## 6. 备份与恢复

### 6.1 备份策略

```typescript
// 导出用户数据
async function exportUserData(
  db: D1Database,
  userId: string
): Promise<ExportData> {
  const [hexagrams, dreams, discussions] = await Promise.all([
    db.prepare('SELECT * FROM hexagram_records WHERE user_id = ?').bind(userId).all(),
    db.prepare('SELECT * FROM dream_records WHERE user_id = ?').bind(userId).all(),
    db.prepare('SELECT * FROM discussions WHERE author_id = ?').bind(userId).all(),
  ]);
  
  return {
    version: '1.0',
    exportedAt: new Date().toISOString(),
    data: {
      hexagrams: hexagrams.results,
      dreams: dreams.results,
      discussions: discussions.results,
    },
  };
}
```

---

## 7. 相关文档

- [KV存储设计](./kv-design.md) - 缓存和静态数据存储
- [数据迁移](./migrations.md) - 数据库版本管理
- [后端开发](../development/backend.md) - 数据库操作最佳实践
- [API设计](../api/overview.md) - 数据模型与API对应关系
