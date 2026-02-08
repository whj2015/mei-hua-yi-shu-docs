# 起卦系统

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [起卦算法](../algorithms/divination.md), [API接口](../api/divination.md)

---

## 1. 功能概述

### 1.1 功能目标

提供完整的起卦功能，支持梅花易数的五种起卦方法，帮助用户进行占卜预测。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **多种起卦法** | 支持时间、数字、随机、声音、方位五种起卦方法 |
| **精确计算** | 基于传统算法，精确计算卦象 |
| **详细解读** | 提供卦辞、爻辞、体用分析等详细解读 |
| **记录保存** | 自动保存占卜记录，支持历史查看 |
| **分享功能** | 支持将卦象结果分享给他人 |

---

## 2. 起卦流程

### 2.1 流程图

```
用户进入起卦页面
      │
      ▼
选择起卦方法
      │
      ├──► 时间起卦 ──► 自动获取当前时间
      │
      ├──► 数字起卦 ──► 输入两个数字
      │
      ├──► 随机起卦 ──► 生成随机数
      │
      ├──► 声音起卦 ──► 输入声音次数
      │
      └──► 方位起卦 ──► 获取GPS方位
      │
      ▼
算法计算卦象
      │
      ▼
显示卦象结果
      │
      ├──► 本卦信息
      ├──► 变卦信息
      ├──► 互卦信息
      └──► 体用分析
      │
      ▼
保存记录（可选）
```

### 2.2 状态管理

```typescript
// 起卦状态
interface DivinationState {
  // 当前步骤
  step: 'method' | 'input' | 'calculating' | 'result';
  
  // 选择的起卦方法
  method: DivinationMethod | null;
  
  // 输入参数
  params: DivinationParams | null;
  
  // 计算结果
  result: DivinationResult | null;
  
  // 加载状态
  isLoading: boolean;
  
  // 错误信息
  error: string | null;
}

// 起卦方法类型
type DivinationMethod = 'time' | 'number' | 'random' | 'sound' | 'direction';

// 起卦参数
interface DivinationParams {
  // 时间起卦
  time?: {
    year: number;
    month: number;
    day: number;
    hour: number;
    minute: number;
  };
  
  // 数字起卦
  numbers?: {
    upper: number;
    lower: number;
  };
  
  // 声音起卦
  sound?: {
    count: number;
    secondCount?: number;
  };
  
  // 方位起卦
  direction?: {
    name: string;
    degree?: number;
  };
}
```

---

## 3. 界面设计

### 3.1 起卦方法选择页

```
┌─────────────────────────────────────┐
│  选择起卦方法                        │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────┐  ┌─────────┐          │
│  │  ⏰    │  │  🔢    │          │
│  │时间起卦 │  │数字起卦 │          │
│  └─────────┘  └─────────┘          │
│                                     │
│  ┌─────────┐  ┌─────────┐          │
│  │  🎲    │  │  🔊    │          │
│  │随机起卦 │  │声音起卦 │          │
│  └─────────┘  └─────────┘          │
│                                     │
│  ┌─────────┐                       │
│  │  🧭    │                       │
│  │方位起卦 │                       │
│  └─────────┘                       │
│                                     │
└─────────────────────────────────────┘
```

### 3.2 卦象结果页

```
┌─────────────────────────────────────┐
│  卦象结果                    [保存] │
├─────────────────────────────────────┤
│                                     │
│  本卦：乾为天 ☰☰                   │
│  变卦：天风姤 ☰☴                   │
│  互卦：乾为天 ☰☰                   │
│                                     │
│  动爻：九三、上九                   │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  体用分析                           │
│  体卦：乾（金）                     │
│  用卦：乾（金）                     │
│  关系：比和                         │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  卦辞                               │
│  元亨利贞...                        │
│                                     │
└─────────────────────────────────────┘
```

---

## 4. 核心组件

### 4.1 起卦方法选择组件

```typescript
// components/DivinationMethodSelector.tsx
import { useState } from 'react';
import { Card } from '@/components/ui/card';

const METHODS = [
  { id: 'time', name: '时间起卦', icon: '⏰', description: '根据当前时间起卦' },
  { id: 'number', name: '数字起卦', icon: '🔢', description: '输入数字起卦' },
  { id: 'random', name: '随机起卦', icon: '🎲', description: '随机生成卦象' },
  { id: 'sound', name: '声音起卦', icon: '🔊', description: '根据声音次数起卦' },
  { id: 'direction', name: '方位起卦', icon: '🧭', description: '根据方位起卦' },
] as const;

interface DivinationMethodSelectorProps {
  onSelect: (method: DivinationMethod) => void;
}

export function DivinationMethodSelector({ onSelect }: DivinationMethodSelectorProps) {
  return (
    <div className="grid grid-cols-2 gap-4">
      {METHODS.map((method) => (
        <Card
          key={method.id}
          className="p-6 cursor-pointer hover:bg-accent transition-colors"
          onClick={() => onSelect(method.id)}
        >
          <div className="text-4xl mb-2">{method.icon}</div>
          <h3 className="font-semibold">{method.name}</h3>
          <p className="text-sm text-muted-foreground">{method.description}</p>
        </Card>
      ))}
    </div>
  );
}
```

### 4.2 卦象展示组件

```typescript
// components/HexagramDisplay.tsx
import { HexagramAnalysis } from '@/types';

interface HexagramDisplayProps {
  analysis: HexagramAnalysis;
}

export function HexagramDisplay({ analysis }: HexagramDisplayProps) {
  const { benGua, bianGua, huGua, tiYong, dongYao } = analysis;
  
  return (
    <div className="space-y-6">
      {/* 本卦 */}
      <div className="bg-card p-4 rounded-lg">
        <h3 className="font-semibold mb-2">本卦</h3>
        <div className="text-2xl">
          {benGua.name} {renderGuaXiang(benGua.yao)}
        </div>
      </div>
      
      {/* 变卦 */}
      {bianGua && (
        <div className="bg-card p-4 rounded-lg">
          <h3 className="font-semibold mb-2">变卦</h3>
          <div className="text-2xl">
            {bianGua.name} {renderGuaXiang(bianGua.yao)}
          </div>
        </div>
      )}
      
      {/* 互卦 */}
      {huGua && (
        <div className="bg-card p-4 rounded-lg">
          <h3 className="font-semibold mb-2">互卦</h3>
          <div className="text-2xl">
            {huGua.name} {renderGuaXiang(huGua.yao)}
          </div>
        </div>
      )}
      
      {/* 体用分析 */}
      <div className="bg-card p-4 rounded-lg">
        <h3 className="font-semibold mb-2">体用分析</h3>
        <div className="space-y-1">
          <p>体卦：{tiYong.ti}</p>
          <p>用卦：{tiYong.yong}</p>
          <p>关系：{tiYong.relation}</p>
          <p className="text-sm text-muted-foreground">{tiYong.description}</p>
        </div>
      </div>
      
      {/* 动爻 */}
      <div className="bg-card p-4 rounded-lg">
        <h3 className="font-semibold mb-2">动爻</h3>
        <p>{dongYao.map(y => `第${y}爻`).join('、')}</p>
      </div>
    </div>
  );
}

// 渲染卦象符号
function renderGuaXiang(yao: number[]): string {
  const yaoSymbols = ['⚋', '⚊'];  // 阴爻、阳爻
  return yao.map(y => yaoSymbols[y]).join('');
}
```

---

## 5. API集成

### 5.1 起卦API调用

```typescript
// services/divination.ts
import { api } from './api';

export async function performDivination(
  method: DivinationMethod,
  params: DivinationParams
): Promise<DivinationResult> {
  const response = await api.post('/divination', {
    method,
    params,
  });
  return response.data;
}

export async function saveDivinationRecord(
  result: DivinationResult,
  metadata?: {
    title?: string;
    question?: string;
    notes?: string;
  }
): Promise<void> {
  await api.post('/records/hexagram', {
    ...result,
    ...metadata,
  });
}
```

### 5.2 错误处理

```typescript
// hooks/useDivination.ts
import { useState, useCallback } from 'react';

export function useDivination() {
  const [state, setState] = useState<DivinationState>({
    step: 'method',
    method: null,
    params: null,
    result: null,
    isLoading: false,
    error: null,
  });

  const selectMethod = useCallback((method: DivinationMethod) => {
    setState(prev => ({
      ...prev,
      method,
      step: method === 'time' || method === 'random' ? 'calculating' : 'input',
    }));
  }, []);

  const performDivination = useCallback(async (params: DivinationParams) => {
    setState(prev => ({ ...prev, isLoading: true, error: null }));
    
    try {
      const result = await divinationApi.performDivination(
        state.method!,
        params
      );
      setState(prev => ({
        ...prev,
        result,
        step: 'result',
        isLoading: false,
      }));
    } catch (error) {
      setState(prev => ({
        ...prev,
        error: error instanceof Error ? error.message : '起卦失败',
        isLoading: false,
      }));
    }
  }, [state.method]);

  return {
    state,
    selectMethod,
    performDivination,
  };
}
```

---

## 6. 相关文档

- [起卦算法](../algorithms/divination.md) - 起卦算法详细说明
- [卦象分析](../algorithms/hexagram-analysis.md) - 卦象分析算法
- [API接口](../api/divination.md) - 起卦API定义
