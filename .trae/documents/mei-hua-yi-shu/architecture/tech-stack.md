# 技术架构 - 技术栈选型

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [系统架构](./system-design.md), [部署架构](./deployment.md), [开发规范](../development/standards.md)

---

## 1. 技术选型概述

### 1.1 选型原则

- **成熟稳定**: 优先选择社区活跃、版本稳定的方案
- **性能优先**: 考虑边缘计算场景下的性能表现
- **开发效率**: 平衡开发效率与运行时性能
- **生态完善**: 丰富的第三方库和工具支持
- **团队熟悉**: 考虑团队技术储备和学习成本

### 1.2 技术栈全景

```
┌─────────────────────────────────────────────────────────────┐
│                        前端层                               │
├──────────────┬──────────────┬──────────────┬────────────────┤
│   React 18   │  TypeScript  │   Vite 5.x   │  Tailwind CSS  │
│   (UI框架)   │   (语言)     │  (构建工具)  │   (样式方案)   │
├──────────────┼──────────────┼──────────────┼────────────────┤
│  Zustand     │ React Router │  shadcn/ui   │   Recharts     │
│ (状态管理)   │   (路由)     │  (组件库)    │   (图表)       │
└──────────────┴──────────────┴──────────────┴────────────────┘
                              │
                              ▼ HTTP/REST
┌─────────────────────────────────────────────────────────────┐
│                        后端层                               │
├──────────────┬──────────────┬──────────────┬────────────────┤
│   Hono       │Cloudflare    │   D1 SQLite  │     KV         │
│  (Web框架)   │   Workers    │  (数据库)    │   (缓存)       │
│              │(边缘运行时)  │              │                │
├──────────────┼──────────────┼──────────────┼────────────────┤
│     R2       │   Web Crypto │    JWT       │   Zod          │
│  (对象存储)  │   (加密API)  │  (认证)      │ (校验库)       │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

---

## 2. 前端技术栈详解

### 2.1 核心框架

#### React 18

| 属性 | 说明 |
|------|------|
| **版本** | 18.2.x |
| **选择理由** | 并发特性、自动批处理、Suspense改进 |
| **主要特性** | Concurrent Mode, Automatic Batching, Transitions |
| **替代方案** | Vue 3, Svelte, Solid.js |

```typescript
// React 18 并发特性示例
import { startTransition } from 'react';

// 使用 transition 标记非紧急更新
startTransition(() => {
  setSearchQuery(input);
});
```

#### TypeScript 5.x

| 属性 | 说明 |
|------|------|
| **版本** | 5.3.x |
| **严格模式** | 已启用 |
| **主要配置** | `strict: true`, `noImplicitAny: true` |
| **类型覆盖** | 要求 >90% |

```json
// tsconfig.json 关键配置
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

### 2.2 构建工具

#### Vite 5.x

| 属性 | 说明 |
|------|------|
| **版本** | 5.0.x |
| **选择理由** | 极速冷启动、即时热更新、原生ESM |
| **主要特性** | Rollup预配置、插件生态、优化构建 |

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react-swc';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@stores': path.resolve(__dirname, './src/stores'),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8787',
        changeOrigin: true,
      },
    },
  },
  build: {
    target: 'es2020',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
          charts: ['recharts'],
        },
      },
    },
  },
});
```

### 2.3 状态管理

#### Zustand

| 属性 | 说明 |
|------|------|
| **版本** | 4.4.x |
| **选择理由** | 极简API、无样板代码、TypeScript友好 |
| **适用场景** | 全局状态、用户状态、主题设置 |

```typescript
// stores/userStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UserState {
  user: User | null;
  isAuthenticated: boolean;
  setUser: (user: User | null) => void;
  logout: () => void;
}

export const useUserStore = create<UserState>()(
  persist(
    (set) => ({
      user: null,
      isAuthenticated: false,
      setUser: (user) => set({ user, isAuthenticated: !!user }),
      logout: () => set({ user: null, isAuthenticated: false }),
    }),
    {
      name: 'user-storage',
      partialize: (state) => ({ user: state.user }),
    }
  )
);
```

### 2.4 样式方案

#### Tailwind CSS 3.x

| 属性 | 说明 |
|------|------|
| **版本** | 3.4.x |
| **选择理由** | 原子化CSS、高度可定制、开发效率高 |
| **配置方式** | tailwind.config.js + CSS变量 |

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: ['class'],
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
        },
        // 易学主题色
        'gua-metal': '#C9B037',
        'gua-wood': '#4CAF50',
        'gua-water': '#2196F3',
        'gua-fire': '#FF5722',
        'gua-earth': '#795548',
      },
      fontFamily: {
        serif: ['Noto Serif SC', 'serif'],
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
};
```

### 2.5 UI组件库

#### shadcn/ui + Radix UI

| 属性 | 说明 |
|------|------|
| **版本** | shadcn/ui latest, Radix 1.x |
| **选择理由** | 无样式依赖、可完全定制、无障碍支持 |
| **组件来源** | 按需安装，源码可修改 |

```bash
# 安装 shadcn/ui 组件
npx shadcn-ui@latest init
npx shadcn-ui@latest add button
npx shadcn-ui@latest add dialog
npx shadcn-ui@latest add form
npx shadcn-ui@latest add tabs
```

### 2.6 数据可视化

#### Recharts

| 属性 | 说明 |
|------|------|
| **版本** | 2.10.x |
| **选择理由** | React原生、声明式API、响应式 |
| **适用场景** | 统计图表、卦象分布、趋势分析 |

```typescript
// 卦象分布饼图示例
import { PieChart, Pie, Cell, ResponsiveContainer, Tooltip } from 'recharts';

const data = [
  { name: '乾卦', value: 12, color: '#C9B037' },
  { name: '坤卦', value: 8, color: '#795548' },
  // ...
];

export function HexagramDistribution() {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <PieChart>
        <Pie
          data={data}
          cx="50%"
          cy="50%"
          innerRadius={60}
          outerRadius={80}
          dataKey="value"
        >
          {data.map((entry, index) => (
            <Cell key={`cell-${index}`} fill={entry.color} />
          ))}
        </Pie>
        <Tooltip />
      </PieChart>
    </ResponsiveContainer>
  );
}
```

### 2.7 路由管理

#### React Router 6

| 属性 | 说明 |
|------|------|
| **版本** | 6.20.x |
| **主要特性** | 数据API、嵌套路由、懒加载 |

```typescript
// router.tsx
import { createBrowserRouter } from 'react-router-dom';

export const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <HomePage /> },
      {
        path: 'hexagram',
        children: [
          { index: true, element: <HexagramPage /> },
          { path: 'divine', element: <DivinePage /> },
          { path: 'result/:id', element: <HexagramResultPage /> },
        ],
      },
      // ...
    ],
  },
]);
```

---

## 3. 后端技术栈详解

### 3.1 运行时环境

#### Cloudflare Workers

| 属性 | 说明 |
|------|------|
| **运行时** | V8 Isolate |
| **支持语言** | JavaScript, TypeScript, Rust, C++ |
| **执行模型** | 边缘计算、无冷启动、全球分布 |
| **限制** | 50ms CPU时间（免费版）、128MB内存 |

```typescript
// 基本Worker结构
export interface Env {
  DB: D1Database;
  HEXAGRAM_DATA: KVNamespace;
  USER_SESSION: KVNamespace;
  JWT_SECRET: string;
}

export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    // 请求处理逻辑
    return new Response('Hello World!');
  },
};
```

### 3.2 Web框架

#### Hono

| 属性 | 说明 |
|------|------|
| **版本** | 3.11.x |
| **选择理由** | 极速、轻量、中间件生态、TypeScript友好 |
| **性能** | 同类框架中路由性能最优 |

```typescript
// src/index.ts
import { Hono } from 'hono';
import { cors } from 'hono/cors';
import { logger } from 'hono/logger';
import { authRoutes } from './routes/auth';
import { hexagramRoutes } from './routes/hexagram';

const app = new Hono<{ Bindings: Env }>();

// 中间件
app.use('*', logger());
app.use('*', cors({
  origin: ['https://mei-hua-yi-shu.pages.dev', 'http://localhost:5173'],
  credentials: true,
}));

// 路由
app.route('/api/v1/auth', authRoutes);
app.route('/api/v1/hexagram', hexagramRoutes);

export default app;
```

### 3.3 数据库

#### Cloudflare D1

| 属性 | 说明 |
|------|------|
| **类型** | SQLite兼容、Serverless |
| **特性** | 自动备份、全球复制、零配置 |
| **限制** | 500MB存储（免费版）、单表100万行 |
| **注意** | 外键约束需应用层实现 |

```typescript
// 数据库操作示例
async function getUserById(db: D1Database, userId: string): Promise<User | null> {
  const result = await db
    .prepare('SELECT * FROM users WHERE id = ? AND deleted_at IS NULL')
    .bind(userId)
    .first<User>();
  return result;
}

// 批量操作
async function batchInsertRecords(db: D1Database, records: Record[]): Promise<void> {
  const statements = records.map(record =>
    db.prepare('INSERT INTO hexagram_records (id, user_id, ...) VALUES (?, ?, ...)')
      .bind(record.id, record.userId, ...)
  );
  await db.batch(statements);
}
```

### 3.4 缓存存储

#### Cloudflare KV

| 属性 | 说明 |
|------|------|
| **类型** | 键值存储、全球分布式 |
| **特性** | 边缘缓存、低延迟、高吞吐 |
| **限制** | 25MB值大小、每日10万次读取（免费版） |
| **适用场景** | 会话、配置、静态数据缓存 |

```typescript
// KV操作示例
async function getHexagramData(kv: KVNamespace, guaName: string): Promise<HexagramData | null> {
  const cached = await kv.get(`hexagram:${guaName}`, { type: 'json' });
  if (cached) return cached;
  
  // 从数据库获取
  const data = await fetchFromDatabase(guaName);
  
  // 缓存30天
  await kv.put(`hexagram:${guaName}`, JSON.stringify(data), {
    expirationTtl: 60 * 60 * 24 * 30,
  });
  
  return data;
}
```

### 3.5 对象存储

#### Cloudflare R2

| 属性 | 说明 |
|------|------|
| **类型** | S3兼容对象存储 |
| **特性** | 零出口费用、全球可用、大文件支持 |
| **适用场景** | 用户上传图片、静态资源 |

```typescript
// R2操作示例
async function uploadImage(r2: R2Bucket, file: File, key: string): Promise<string> {
  const object = await r2.put(key, file.stream(), {
    httpMetadata: {
      contentType: file.type,
    },
  });
  return object.key;
}
```

---

## 4. 工具链与开发环境

### 4.1 包管理器

#### pnpm

| 属性 | 说明 |
|------|------|
| **版本** | 8.x |
| **选择理由** | 磁盘空间优化、安装速度快、Monorepo友好 |

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### 4.2 Monorepo管理

#### Turborepo

| 属性 | 说明 |
|------|------|
| **版本** | 1.11.x |
| **选择理由** | 任务管道、远程缓存、并行执行 |

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["^build"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

### 4.3 代码质量工具

| 工具 | 用途 | 配置 |
|------|------|------|
| ESLint | 代码规范 | @typescript-eslint, react-hooks |
| Prettier | 代码格式化 | 统一配置 |
| Husky | Git钩子 | pre-commit 检查 |
| lint-staged | 暂存区检查 | 仅检查修改文件 |

```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react-hooks/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint"],
  "rules": {
    "@typescript-eslint/no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "@typescript-eslint/explicit-function-return-type": "off",
  }
}
```

---

## 5. 版本兼容性矩阵

### 5.1 前端依赖版本

| 包名 | 版本 | 兼容性 | 更新策略 |
|------|------|--------|----------|
| react | 18.2.x | ✅ 稳定 | 跟随 minor 更新 |
| react-dom | 18.2.x | ✅ 稳定 | 跟随 react 更新 |
| typescript | 5.3.x | ✅ 稳定 | 跟随 minor 更新 |
| vite | 5.0.x | ✅ 稳定 | 跟随 minor 更新 |
| tailwindcss | 3.4.x | ✅ 稳定 | 跟随 minor 更新 |
| zustand | 4.4.x | ✅ 稳定 | 跟随 minor 更新 |

### 5.2 后端依赖版本

| 包名 | 版本 | 兼容性 | 更新策略 |
|------|------|--------|----------|
| hono | 3.11.x | ✅ 稳定 | 跟随 minor 更新 |
| zod | 3.22.x | ✅ 稳定 | 跟随 minor 更新 |
| @cloudflare/workers-types | 4.x | ✅ 稳定 | 跟随 Workers 更新 |

### 5.3 Cloudflare 平台版本

| 服务 | 版本/日期 | 说明 |
|------|-----------|------|
| Workers Runtime | 2024-01-01 | 建议更新至最新 |
| D1 | Beta | 关注GA发布 |
| KV | GA | 稳定可用 |
| R2 | GA | 稳定可用 |

---

## 6. 技术债务与升级规划

### 6.1 已知限制

1. **D1 外键约束**: 需应用层实现数据完整性检查
2. **Workers CPU限制**: 复杂计算需优化或拆分
3. **KV 最终一致性**: 写入后读取可能有延迟

### 6.2 升级路线图

| 时间 | 升级项 | 影响评估 |
|------|--------|----------|
| 2026 Q1 | Workers Runtime 更新 | 低 |
| 2026 Q2 | D1 GA 迁移 | 中 |
| 2026 Q2 | React 19 评估 | 中 |
| 2026 Q3 | TypeScript 5.4+ | 低 |

---

## 7. 相关文档

- [系统架构](./system-design.md) - 整体架构设计
- [部署架构](./deployment.md) - 环境配置和部署流程
- [后端开发指南](../development/backend.md) - 后端开发规范
- [前端开发指南](../development/frontend.md) - 前端开发规范
- [数据库设计](../database/schema.md) - 数据模型设计
