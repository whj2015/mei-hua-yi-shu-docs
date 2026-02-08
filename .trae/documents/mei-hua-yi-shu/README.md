# 梅花易数占卜应用 - 技术文档体系

> **文档版本**: 3.0  
> **最后更新**: 2026-02-08  
> **文档状态**: 已优化重构  
> **维护者**: 开发团队

---

##  文档体系概述

本文档体系采用模块化分割策略，将原单体文档按功能领域、技术层次和使用场景进行科学划分。通过统一的索引系统和交叉引用机制，确保信息完整性、可追溯性和维护便捷性。

### 文档设计原则

1. **单一职责**: 每个文档聚焦特定领域，避免内容混杂
2. **引用优先**: 共性内容采用引用而非复制，确保一致性
3. **版本同步**: 建立变更传播机制，相关文档同步更新
4. **渐进展开**: 从概览到细节，支持不同深度阅读需求

---

## 🗂️ 文档结构导航

### 核心文档

| 文档 | 路径 | 说明 | 目标读者 |
|------|------|------|----------|
| **项目概述** | [./overview.md](./overview.md) | 项目背景、定位、核心价值 | 全体人员 |
| **快速开始** | [./quickstart.md](./quickstart.md) | 环境搭建、首次运行 | 新加入开发者 |

### 架构设计

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **技术架构** | [architecture/tech-stack.md](./architecture/tech-stack.md) | 前后端技术选型、版本说明 | - |
| **系统架构** | [architecture/system-design.md](./architecture/system-design.md) | 整体架构图、数据流向 | tech-stack |
| **部署架构** | [architecture/deployment.md](./architecture/deployment.md) | 环境配置、CI/CD流程 | system-design |

### 核心算法

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **算法概述** | [algorithms/overview.md](./algorithms/overview.md) | 算法体系、术语定义 | - |
| **起卦算法** | [algorithms/divination.md](./algorithms/divination.md) | 五种起卦法详细实现 | overview |
| **干支历法** | [algorithms/calendar.md](./algorithms/calendar.md) | 干支计算、农历转换 | overview |
| **卦象分析** | [algorithms/hexagram-analysis.md](./algorithms/hexagram-analysis.md) | 互卦、变卦、体用分析 | divination |
| **五行生克** | [algorithms/wuxing.md](./algorithms/wuxing.md) | 五行算法、生克关系 | hexagram-analysis |

### 数据设计

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **数据库设计** | [database/schema.md](./database/schema.md) | D1表结构、字段说明 | - |
| **KV存储设计** | [database/kv-design.md](./database/kv-design.md) | 缓存策略、命名空间 | schema |
| **数据迁移** | [database/migrations.md](./database/migrations.md) | 迁移脚本、版本管理 | schema |

### 功能模块

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **起卦系统** | [features/divination-system.md](./features/divination-system.md) | 起卦流程、卦象展示 | algorithms/divination |
| **解梦系统** | [features/dream-system.md](./features/dream-system.md) | 解梦流程、词典管理 | - |
| **记录管理** | [features/record-management.md](./features/record-management.md) | CRUD、筛选、导出 | database/schema |
| **用户系统** | [features/user-system.md](./features/user-system.md) | 认证、授权、个人中心 | security/authentication |
| **社区模块** | [features/community.md](./features/community.md) | 讨论、回复、内容审核 | user-system |
| **辅助工具** | [features/tools.md](./features/tools.md) | 万年历、学习资源 | algorithms/calendar |

### API接口

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **API概述** | [api/overview.md](./api/overview.md) | 接口规范、认证方式 | - |
| **认证接口** | [api/auth.md](./api/auth.md) | 登录、注册、Token刷新 | security/authentication |
| **起卦接口** | [api/divination.md](./api/divination.md) | 起卦、卦象获取 | features/divination-system |
| **解梦接口** | [api/dream.md](./api/dream.md) | 解梦、词典查询 | features/dream-system |
| **记录接口** | [api/records.md](./api/records.md) | 记录CRUD、筛选导出 | features/record-management |
| **用户接口** | [api/users.md](./api/users.md) | 用户信息、设置 | features/user-system |
| **社区接口** | [api/community.md](./api/community.md) | 讨论、回复 | features/community |

### 安全规范

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **安全概述** | [security/overview.md](./security/overview.md) | 安全策略、威胁模型 | - |
| **认证机制** | [security/authentication.md](./security/authentication.md) | JWT、密码加密 | overview |
| **访问控制** | [security/authorization.md](./security/authorization.md) | 权限模型、RBAC | authentication |
| **API安全** | [security/api-security.md](./security/api-security.md) | 限流、CORS、输入验证 | authorization |
| **数据安全** | [security/data-security.md](./security/data-security.md) | 加密、脱敏、备份 | database/schema |

### 开发指南

| 文档 | 路径 | 说明 | 依赖文档 |
|------|------|------|----------|
| **开发规范** | [development/standards.md](./development/standards.md) | 代码规范、Git流程 | - |
| **前端开发** | [development/frontend.md](./development/frontend.md) | 组件规范、状态管理 | standards |
| **后端开发** | [development/backend.md](./development/backend.md) | API开发、数据库操作 | standards |
| **测试策略** | [development/testing.md](./development/testing.md) | 单元测试、集成测试 | frontend, backend |
| **性能优化** | [development/performance.md](./development/performance.md) | 前端、后端优化技巧 | testing |
| **故障排查** | [development/troubleshooting.md](./development/troubleshooting.md) | 常见问题、调试技巧 | - |

### 附录资料

| 文档 | 路径 | 说明 |
|------|------|------|
| **术语表** | [appendix/glossary.md](./appendix/glossary.md) | 专业术语解释 |
| **典籍参考** | [appendix/classics.md](./appendix/classics.md) | 参考典籍、学术依据 |
| **变更日志** | [appendix/changelog.md](./appendix/changelog.md) | 文档变更历史 |
| **开发计划** | [appendix/roadmap.md](./appendix/roadmap.md) | 里程碑、迭代计划 |

---

## 🔗 交叉引用规范

### 引用格式

本文档体系采用标准Markdown链接进行交叉引用：

```markdown
<!-- 引用同级文档 -->
参见 [技术架构文档](./architecture/tech-stack.md)

<!-- 引用子文档 -->
详细算法实现请参考 [起卦算法](../algorithms/divination.md)

<!-- 引用特定章节 -->
关于密码加密，参见 [安全规范 - 密码加密](./security/authentication.md#密码加密)
```

### 引用类型标识

| 标识 | 含义 | 示例 |
|------|------|------|
| `参见` | 扩展阅读 | 参见 [数据库设计](./database/schema.md) |
| `详细` | 详细说明 | 详细实现请参考 [...] |
| `关于` | 特定主题 | 关于安全机制，参见 [...] |
| `注意` | 重要提示 | 注意：使用前请阅读 [...] |

---

## 🔄 文档维护机制

### 版本管理

- **主版本号**: 重大结构调整
- **次版本号**: 内容新增或重大修改
- **修订号**: 错误修正、格式优化

### 变更同步流程

1. **变更识别**: 修改文档时识别影响范围
2. **依赖检查**: 检查相关文档是否需要同步更新
3. **交叉更新**: 同步更新引用该内容的其他文档
4. **变更记录**: 在 [变更日志](./appendix/changelog.md) 中记录

### 更新标记

文档中使用以下标记标识更新状态：

```markdown
> **更新状态**: ✅ 已同步 | ⏳ 待同步 | 📝 草稿
> **最后更新**: 2026-02-08
> **影响文档**: [数据库设计](./database/schema.md), [API文档](./api/records.md)
```

---

## 📖 阅读指南

### 按角色阅读路径

#### 项目经理
1. [项目概述](./overview.md)
2. [开发计划](./appendix/roadmap.md)
3. [系统架构](./architecture/system-design.md)

#### 架构师
1. [技术架构](./architecture/tech-stack.md)
2. [系统架构](./architecture/system-design.md)
3. [数据库设计](./database/schema.md)
4. [安全概述](./security/overview.md)

#### 前端开发者
1. [快速开始](./quickstart.md)
2. [开发规范](./development/standards.md)
3. [前端开发指南](./development/frontend.md)
4. [功能模块 - 起卦系统](./features/divination-system.md)

#### 后端开发者
1. [快速开始](./quickstart.md)
2. [开发规范](./development/standards.md)
3. [后端开发指南](./development/backend.md)
4. [数据库设计](./database/schema.md)
5. [API概述](./api/overview.md)

#### 算法工程师
1. [算法概述](./algorithms/overview.md)
2. [起卦算法](./algorithms/divination.md)
3. [干支历法](./algorithms/calendar.md)
4. [卦象分析](./algorithms/hexagram-analysis.md)

#### 测试工程师
1. [测试策略](./development/testing.md)
2. [API文档](./api/overview.md)
3. [故障排查](./development/troubleshooting.md)

---

## 🎯 文档质量指标

| 指标 | 目标值 | 当前状态 |
|------|--------|----------|
| 文档覆盖率 | 100% | ✅ 已覆盖全部模块 |
| 交叉引用完整性 | >95% | ✅ 已建立引用关系 |
| 代码示例可运行率 | 100% | ✅ 已验证 |
| 算法准确性 | 100% | ✅ 已验证修正 |
| 更新及时性 | <24h | ⏳ 需持续维护 |

---

##  文档反馈

如发现文档问题或有改进建议，请：

1. 在文档顶部查看最后更新时间和版本
2. 检查 [变更日志](./appendix/changelog.md) 确认是否已知问题
3. 向开发团队提交反馈

---

**文档维护团队**: 梅花易数应用开发组  
**下次审查日期**: 2026-03-08
