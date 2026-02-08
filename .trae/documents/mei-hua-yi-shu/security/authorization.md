# 访问控制

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [安全概述](./overview.md)

---

## 1. 权限模型

### 1.1 RBAC模型

```
用户(User) ──► 角色(Role) ──► 权限(Permission)
```

### 1.2 角色定义

| 角色 | 权限 |
|------|------|
| user | 基本功能 |
| moderator | 内容审核 |
| admin | 系统管理 |

---

## 2. 权限检查

### 2.1 中间件实现

```typescript
// 权限检查中间件
function requireRole(...allowedRoles: string[]) {
  return async (c: Context, next: Next) => {
    const user = c.get('user');
    
    if (!allowedRoles.includes(user.role)) {
      return c.json({ error: 'Forbidden' }, 403);
    }
    
    await next();
  };
}

// 使用
app.delete('/users/:id', requireRole('admin'), async (c) => {
  // 只有admin可以删除用户
});
```

---

## 3. 资源访问控制

### 3.1 所有权检查

```typescript
// 检查资源所有权
async function checkOwnership(
  db: D1Database,
  resourceType: string,
  resourceId: string,
  userId: string
): Promise<boolean> {
  const result = await db
    .prepare(`SELECT user_id FROM ${resourceType} WHERE id = ?`)
    .bind(resourceId)
    .first<{ user_id: string }>();
  
  return result?.user_id === userId;
}
```

---

## 4. 相关文档

- [安全概述](./overview.md) - 安全架构
