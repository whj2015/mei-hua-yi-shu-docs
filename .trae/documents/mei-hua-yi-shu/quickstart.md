# 快速开始

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [项目概述](./overview.md), [开发规范](./development/standards.md), [后端开发](./development/backend.md), [前端开发](./development/frontend.md)

---

## 1. 环境准备

### 1.1 系统要求

| 组件 | 最低版本 | 推荐版本 |
|------|----------|----------|
| Node.js | 18.x | 20.x LTS |
| pnpm | 8.x | 最新 |
| Git | 2.x | 最新 |

### 1.2 安装依赖

```bash
# 安装 Node.js (使用 nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# 安装 pnpm
npm install -g pnpm

# 验证安装
node --version  # v20.x.x
pnpm --version  # 8.x.x
```

---

## 2. 项目初始化

### 2.1 克隆仓库

```bash
# 克隆项目
git clone https://github.com/your-org/mei-hua-yi-shu.git
cd mei-hua-yi-shu

# 安装依赖
pnpm install
```

### 2.2 项目结构

```
mei-hua-yi-shu/
├── apps/
│   ├── web/                 # 前端应用
│   └── api/                 # 后端 API
├── packages/
│   ├── shared/              # 共享类型和工具
│   ├── ui/                  # UI 组件库
│   └── algorithms/          # 算法库
├── docs/                    # 文档
└── package.json
```

---

## 3. 开发环境配置

### 3.1 前端配置

```bash
cd apps/web

# 创建环境配置文件
cp .env.example .env.local

# 编辑 .env.local
VITE_API_URL=http://localhost:8787
VITE_APP_NAME=梅花易数
```

### 3.2 后端配置

```bash
cd apps/api

# 创建环境配置文件
cp .env.example .env.local

# 编辑 wrangler.toml
name = "mei-hua-yi-shu-api"
main = "src/index.ts"
compatibility_date = "2024-01-01"

[vars]
ENVIRONMENT = "development"
JWT_SECRET = "your-secret-key"

[[d1_databases]]
binding = "DB"
database_name = "mei-hua-yi-shu-dev"
database_id = "your-database-id"

[[kv_namespaces]]
binding = "HEXAGRAM_DATA"
id = "your-kv-id"
```

### 3.3 数据库初始化

```bash
# 创建本地 D1 数据库
wrangler d1 create mei-hua-yi-shu-dev

# 执行迁移
wrangler d1 migrations apply mei-hua-yi-shu-dev --local

# 或使用本地 SQLite
wrangler d1 execute mei-hua-yi-shu-dev --local --file=./migrations/0001_init.sql
```

---

## 4. 启动开发服务器

### 4.1 方式一：分别启动

```bash
# 终端 1：启动后端
cd apps/api
pnpm dev
# 服务运行在 http://localhost:8787

# 终端 2：启动前端
cd apps/web
pnpm dev
# 服务运行在 http://localhost:5173
```

### 4.2 方式二：使用 Turborepo

```bash
# 根目录执行
pnpm dev

# 将同时启动前后端服务
```

### 4.3 验证运行

打开浏览器访问 http://localhost:5173，应看到应用首页。

---

## 5. 首次使用

### 5.1 注册账号

1. 点击首页"注册"按钮
2. 输入邮箱和密码
3. 完成邮箱验证

### 5.2 进行首次起卦

1. 登录后进入起卦页面
2. 选择"时间起卦"方法
3. 点击"开始起卦"按钮
4. 查看卦象和解读

### 5.3 查看记录

1. 进入"历史记录"页面
2. 查看刚才的占卜记录
3. 可以添加备注或标签

---

## 6. 常用命令

### 6.1 开发命令

```bash
# 安装所有依赖
pnpm install

# 启动开发环境
pnpm dev

# 构建项目
pnpm build

# 运行测试
pnpm test

# 代码检查
pnpm lint

# 格式化代码
pnpm format
```

### 6.2 数据库命令

```bash
# 创建新的迁移
cd apps/api
wrangler d1 migrations create mei-hua-yi-shu-dev migration_name

# 应用迁移
wrangler d1 migrations apply mei-hua-yi-shu-dev --local

# 查看数据库内容
wrangler d1 execute mei-hua-yi-shu-dev --local --command="SELECT * FROM users"
```

### 6.3 部署命令

```bash
# 部署后端
cd apps/api
wrangler deploy

# 部署前端
cd apps/web
pnpm build
wrangler pages deploy dist
```

---

## 7. 故障排查

### 7.1 常见问题

#### 端口冲突

```bash
# 如果 5173 端口被占用
# 修改 apps/web/vite.config.ts
server: {
  port: 5174,  // 更换端口
}
```

#### 数据库连接失败

```bash
# 检查 wrangler.toml 配置
# 确认 database_id 正确

# 重新创建数据库
wrangler d1 create mei-hua-yi-shu-dev-new
# 更新 wrangler.toml 中的 database_id
```

#### 依赖安装失败

```bash
# 清除缓存重新安装
pnpm store prune
rm -rf node_modules
pnpm install
```

### 7.2 调试技巧

```bash
# 查看后端日志
wrangler tail

# 前端调试
# 打开浏览器开发者工具
# 查看 Console 和 Network 面板
```

---

## 8. 下一步

- [开发规范](./development/standards.md) - 了解代码规范
- [后端开发指南](./development/backend.md) - 学习后端开发
- [前端开发指南](./development/frontend.md) - 学习前端开发
- [算法概述](./algorithms/overview.md) - 了解核心算法
