# 前端开发

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [开发规范](./standards.md)

---

## 1. 技术栈

- React 18
- TypeScript 5
- Vite 5
- Tailwind CSS
- shadcn/ui
- Zustand

---

## 2. 项目结构

```
web/src/
├── components/       # 组件
│   ├── ui/          # UI组件
│   └── features/    # 功能组件
├── pages/           # 页面
├── hooks/           # 自定义Hooks
├── stores/          # 状态管理
├── services/        # API服务
├── utils/           # 工具函数
└── types/           # 类型定义
```

---

## 3. 组件规范

### 3.1 组件结构

```typescript
// 导入
import { useState } from 'react';

// 类型定义
interface Props {
  title: string;
}

// 组件
export function Component({ title }: Props) {
  // 状态
  const [count, setCount] = useState(0);
  
  // 处理函数
  const handleClick = () => {
    setCount(c => c + 1);
  };
  
  // 渲染
  return (
    <div>
      <h1>{title}</h1>
      <button onClick={handleClick}>
        Count: {count}
      </button>
    </div>
  );
}
```

---

## 4. 状态管理

### 4.1 Zustand使用

```typescript
import { create } from 'zustand';

interface Store {
  count: number;
  increment: () => void;
}

export const useStore = create<Store>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));
```

---

## 5. 相关文档

- [开发规范](./standards.md) - 代码规范
