# 后端开发

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [开发规范](./standards.md), [数据库设计](../database/schema.md)

---

## 1. 技术栈

- Hono
- Cloudflare Workers
- D1 Database
- KV Storage
- TypeScript

---

## 2. 项目结构

```
api/src/
├── routes/          # 路由
├── middleware/      # 中间件
├── services/        # 业务逻辑
├── utils/           # 工具函数
├── types/           # 类型定义
└── index.ts         # 入口
```

---

## 3. 路由规范

### 3.1 路由定义

```typescript
// routes/users.ts
import { Hono } from 'hono';

const app = new Hono<{ Bindings: Env }>();

app.get('/', async (c) => {
  const users = await getUsers(c.env.DB);
  return c.json({ success: true, data: users });
});

app.get('/:id', async (c) => {
  const id = c.req.param('id');
  const user = await getUser(c.env.DB, id);
  
  if (!user) {
    return c.json({ success: false, error: 'Not found' }, 404);
  }
  
  return c.json({ success: true, data: user });
});

export default app;
```

---

## 4. 数据库操作

### 4.1 D1操作

```typescript
// 查询
async function getUser(db: D1Database, id: string): Promise<User | null> {
  return await db
    .prepare('SELECT * FROM users WHERE id = ?')
    .bind(id)
    .first<User>();
}

// 插入
async function createUser(
  db: D1Database,
  user: CreateUserDTO
): Promise<void> {
  await db
    .prepare('INSERT INTO users (id, email, name) VALUES (?, ?, ?)')
    .bind(user.id, user.email, user.name)
    .run();
}
```

---

## 5. 相关文档

- [开发规范](./standards.md) - 代码规范
- [数据库设计](../database/schema.md) - 数据模型
