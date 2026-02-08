# 测试策略

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [开发规范](./standards.md)

---

## 1. 测试类型

### 1.1 单元测试

测试单个函数或组件。

```typescript
import { describe, it, expect } from 'vitest';
import { getYearGanZhi } from './calendar';

describe('年干支计算', () => {
  it('应正确计算2024年', () => {
    const result = getYearGanZhi(2024);
    expect(result.ganZhi).toBe('甲辰');
  });
});
```

### 1.2 集成测试

测试多个模块的协作。

### 1.3 E2E测试

测试完整用户流程。

---

## 2. 测试工具

- Vitest: 单元测试
- Playwright: E2E测试
- MSW: API模拟

---

## 3. 测试规范

- 测试覆盖率 > 80%
- 每个功能至少一个测试
- 边界条件必须测试

---

## 4. 相关文档

- [开发规范](./standards.md) - 代码规范
