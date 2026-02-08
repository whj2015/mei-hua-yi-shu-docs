# 用户系统

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [认证接口](../api/auth.md), [数据库设计](../database/schema.md), [安全规范](../security/authentication.md)

---

## 1. 功能概述

### 1.1 功能目标

提供完整的用户认证和账户管理功能，确保用户数据安全和隐私保护。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **用户注册** | 邮箱注册，密码加密存储 |
| **用户登录** | JWT认证，支持Token刷新 |
| **个人中心** | 查看和编辑个人信息 |
| **密码管理** | 修改密码、重置密码 |
| **主题设置** | 支持亮色/暗色/自动主题 |
| **数据统计** | 个人使用统计 |

---

## 2. 认证流程

### 2.1 注册流程

```
用户输入邮箱和密码
      │
      ▼
前端验证输入格式
      │
      ▼
发送注册请求
      │
      ▼
后端验证邮箱唯一性
      │
      ▼
密码加密存储
      │
      ▼
创建用户记录
      │
      ▼
返回注册成功
```

### 2.2 登录流程

```
用户输入邮箱和密码
      │
      ▼
发送登录请求
      │
      ▼
后端验证用户存在
      │
      ▼
验证密码正确性
      │
      ▼
生成JWT Token
      │
      ├──► Access Token (15分钟)
      └──► Refresh Token (7天)
      │
      ▼
返回Token
      │
      ▼
前端存储Token
```

### 2.3 Token刷新流程

```
Access Token即将过期
      │
      ▼
发送刷新请求（携带Refresh Token）
      │
      ▼
验证Refresh Token有效
      │
      ▼
生成新的Token对
      │
      ▼
返回新Token
```

---

## 3. 界面设计

### 3.1 登录页

```
┌─────────────────────────────────────┐
│                                     │
│           梅花易数                  │
│         欢迎回来 👋                 │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 📧 邮箱                     │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 🔒 密码                     │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │        登 录               │   │
│  └─────────────────────────────┘   │
│                                     │
│  还没有账号？立即注册 →             │
│                                     │
└─────────────────────────────────────┘
```

### 3.2 个人中心页

```
┌─────────────────────────────────────┐
│  个人中心                  [设置]   │
├─────────────────────────────────────┤
│                                     │
│  ┌─────┐                            │
│  │ 👤  │  用户名                     │
│  └─────┘  user@example.com          │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  数据统计                            │
│  ┌─────────┐ ┌─────────┐          │
│  │  128   │ │   56   │          │
│  │ 占卜记录│ │ 解梦记录│          │
│  └─────────┘ └─────────┘          │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  功能菜单                            │
│  ┌─────────────────────────────┐   │
│  │ 编辑资料              >    │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 修改密码              >    │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 主题设置              >    │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │ 数据导出              >    │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │        退出登录            │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

---

## 4. 核心组件

### 4.1 登录表单组件

```typescript
// components/LoginForm.tsx
import { useState } from 'react';
import { useAuth } from '@/hooks/useAuth';
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';
import { Label } from '@/components/ui/label';

export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const { login, isLoading, error } = useAuth();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await login(email, password);
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div className="space-y-2">
        <Label htmlFor="email">邮箱</Label>
        <Input
          id="email"
          type="email"
          placeholder="your@email.com"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>

      <div className="space-y-2">
        <Label htmlFor="password">密码</Label>
        <Input
          id="password"
          type="password"
          placeholder="••••••••"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>

      {error && (
        <div className="text-sm text-red-500">{error}</div>
      )}

      <Button type="submit" className="w-full" disabled={isLoading}>
        {isLoading ? '登录中...' : '登录'}
      </Button>
    </form>
  );
}
```

### 4.2 用户状态管理

```typescript
// stores/userStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface User {
  id: string;
  email: string;
  name: string;
  avatar?: string;
}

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

### 4.3 认证Hook

```typescript
// hooks/useAuth.ts
import { useState, useCallback } from 'react';
import { useUserStore } from '@/stores/userStore';
import { authApi } from '@/services/auth';

export function useAuth() {
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const { setUser } = useUserStore();

  const login = useCallback(async (email: string, password: string) => {
    setIsLoading(true);
    setError(null);

    try {
      const { user, tokens } = await authApi.login(email, password);
      
      // 存储Token
      localStorage.setItem('accessToken', tokens.accessToken);
      localStorage.setItem('refreshToken', tokens.refreshToken);
      
      // 设置用户状态
      setUser(user);
    } catch (err) {
      setError(err instanceof Error ? err.message : '登录失败');
    } finally {
      setIsLoading(false);
    }
  }, [setUser]);

  const register = useCallback(async (email: string, password: string, name: string) => {
    setIsLoading(true);
    setError(null);

    try {
      const { user, tokens } = await authApi.register(email, password, name);
      
      localStorage.setItem('accessToken', tokens.accessToken);
      localStorage.setItem('refreshToken', tokens.refreshToken);
      
      setUser(user);
    } catch (err) {
      setError(err instanceof Error ? err.message : '注册失败');
    } finally {
      setIsLoading(false);
    }
  }, [setUser]);

  const logout = useCallback(() => {
    localStorage.removeItem('accessToken');
    localStorage.removeItem('refreshToken');
    setUser(null);
  }, [setUser]);

  return {
    login,
    register,
    logout,
    isLoading,
    error,
  };
}
```

---

## 5. API集成

### 5.1 认证API

```typescript
// services/auth.ts
import { api } from './api';

export const authApi = {
  async login(email: string, password: string) {
    const response = await api.post('/auth/login', { email, password });
    return response.data;
  },

  async register(email: string, password: string, name: string) {
    const response = await api.post('/auth/register', { email, password, name });
    return response.data;
  },

  async refreshToken(refreshToken: string) {
    const response = await api.post('/auth/refresh', { refreshToken });
    return response.data;
  },

  async logout() {
    await api.post('/auth/logout');
  },

  async getProfile() {
    const response = await api.get('/users/profile');
    return response.data;
  },

  async updateProfile(data: Partial<User>) {
    const response = await api.patch('/users/profile', data);
    return response.data;
  },

  async changePassword(oldPassword: string, newPassword: string) {
    const response = await api.post('/users/change-password', {
      oldPassword,
      newPassword,
    });
    return response.data;
  },
};
```

### 5.2 API拦截器

```typescript
// services/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
});

// 请求拦截器 - 添加Token
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 响应拦截器 - Token刷新
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        const refreshToken = localStorage.getItem('refreshToken');
        const { tokens } = await authApi.refreshToken(refreshToken!);

        localStorage.setItem('accessToken', tokens.accessToken);
        localStorage.setItem('refreshToken', tokens.refreshToken);

        originalRequest.headers.Authorization = `Bearer ${tokens.accessToken}`;
        return api(originalRequest);
      } catch (refreshError) {
        // 刷新失败，登出
        localStorage.removeItem('accessToken');
        localStorage.removeItem('refreshToken');
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export { api };
```

---

## 6. 相关文档

- [认证接口](../api/auth.md) - API接口定义
- [数据库设计](../database/schema.md) - 用户数据模型
- [安全规范](../security/authentication.md) - 认证安全规范
