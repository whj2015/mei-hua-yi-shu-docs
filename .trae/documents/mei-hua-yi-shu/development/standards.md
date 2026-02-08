# 开发规范

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [前端开发](./frontend.md), [后端开发](./backend.md), [测试策略](./testing.md)

---

## 1. 代码规范

### 1.1 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 变量 | camelCase | `userName` |
| 常量 | UPPER_SNAKE_CASE | `MAX_COUNT` |
| 函数 | camelCase | `getUserInfo` |
| 类 | PascalCase | `UserService` |
| 接口 | PascalCase | `UserInterface` |
| 文件 | kebab-case | `user-service.ts` |

### 1.2 代码格式

- 使用2空格缩进
- 最大行宽100字符
- 使用单引号
- 末尾逗号

---

## 2. Git规范

### 2.1 分支模型

```
main ──► 生产分支
  │
  ├──► develop ──► 开发分支
  │      │
  │      ├──► feature/xxx ──► 功能分支
  │      │
  │      └──► bugfix/xxx ──► 修复分支
  │
  └──► hotfix/xxx ──► 热修复分支
```

### 2.2 提交规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

类型：
- feat: 新功能
- fix: 修复
- docs: 文档
- style: 格式
- refactor: 重构
- test: 测试
- chore: 构建

---

## 3. 相关文档

- [前端开发](./frontend.md) - 前端规范
- [后端开发](./backend.md) - 后端规范
- [测试策略](./testing.md) - 测试规范
