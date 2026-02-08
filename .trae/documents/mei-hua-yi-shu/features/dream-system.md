# 解梦系统

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [解梦接口](../api/dream.md), [数据库设计](../database/schema.md)

---

## 1. 功能概述

### 1.1 功能目标

提供基于传统解梦典籍的智能解梦服务，帮助用户理解梦境含义。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **梦境输入** | 支持文本描述梦境内容 |
| **元素提取** | 自动提取梦境中的关键元素 |
| **智能解读** | 基于解梦词典提供多维度解读 |
| **词典查询** | 支持直接查询梦境元素含义 |
| **记录管理** | 保存解梦记录，支持历史查看 |

---

## 2. 解梦流程

### 2.1 流程图

```
用户进入解梦页面
      │
      ▼
输入梦境内容
      │
      ▼
系统自动提取梦境元素
      │
      ▼
匹配解梦词典
      │
      ▼
生成解读结果
      │
      ├──► 元素解读
      ├──► 整体解读
      └──► 建议提示
      │
      ▼
保存记录（可选）
```

### 2.2 数据结构

```typescript
// 解梦请求
interface DreamInterpretationRequest {
  content: string;           // 梦境内容
  title?: string;            // 梦境标题
  mood?: string;             // 梦境情绪
}

// 解梦结果
interface DreamInterpretationResult {
  id: string;
  
  // 提取的元素
  elements: Array<{
    name: string;            // 元素名称
    category: string;        // 元素类别
    frequency: number;       // 出现次数
  }>;
  
  // 解读内容
  interpretation: {
    overview: string;        // 整体解读
    elements: Array<{       // 各元素解读
      element: string;
      meaning: string;
      source: string;        // 来源典籍
    }>;
    suggestions: string[];   // 建议
  };
  
  // 元数据
  createdAt: string;
}

// 梦境元素词典
interface DreamElement {
  name: string;              // 元素名称
  category: string;          // 类别（人物、动物、物品、场景等）
  meanings: Array<{         // 含义列表
    context: string;         // 适用场景
    meaning: string;         // 含义
    source: string;          // 来源
  }>;
  relatedElements: string[]; // 相关元素
}
```

---

## 3. 界面设计

### 3.1 解梦输入页

```
┌─────────────────────────────────────┐
│  解梦                               │
├─────────────────────────────────────┤
│                                     │
│  梦境标题（可选）                    │
│  ┌─────────────────────────────┐   │
│  │ 梦见飞翔...                  │   │
│  └─────────────────────────────┘   │
│                                     │
│  梦境内容 *                          │
│  ┌─────────────────────────────┐   │
│  │ 我梦见自己在天空中飞翔，     │   │
│  │ 周围有白云和鸟儿...          │   │
│  │                              │   │
│  │                              │   │
│  └─────────────────────────────┘   │
│                                     │
│  梦境情绪                            │
│  [开心] [害怕] [焦虑] [平静] [其他] │
│                                     │
│  ┌─────────────────────────────┐   │
│  │         开始解梦            │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### 3.2 解梦结果页

```
┌─────────────────────────────────────┐
│  解梦结果                    [保存] │
├─────────────────────────────────────┤
│                                     │
│  提取的梦境元素                      │
│  ┌─────┐ ┌─────┐ ┌─────┐          │
│  │飞翔 │ │ 云  │ │ 鸟  │          │
│  └─────┘ └─────┘ └─────┘          │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  整体解读                            │
│  此梦预示...                         │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  元素详解                            │
│  ┌─────────────────────────────┐   │
│  │ 飞翔                         │   │
│  │ 预示事业上升，有突破...       │   │
│  │ 来源：《周公解梦》            │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 云                           │   │
│  │ 吉兆，预示好运将至...         │   │
│  │ 来源：《梦林玄解》            │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

---

## 4. 核心组件

### 4.1 梦境输入组件

```typescript
// components/DreamInput.tsx
import { useState } from 'react';
import { Textarea } from '@/components/ui/textarea';
import { Input } from '@/components/ui/input';
import { Button } from '@/components/ui/button';

const MOODS = [
  { id: 'happy', name: '开心', emoji: '😊' },
  { id: 'scared', name: '害怕', emoji: '😨' },
  { id: 'anxious', name: '焦虑', emoji: '😰' },
  { id: 'calm', name: '平静', emoji: '😌' },
  { id: 'other', name: '其他', emoji: '🤔' },
];

interface DreamInputProps {
  onSubmit: (data: DreamInterpretationRequest) => void;
  isLoading: boolean;
}

export function DreamInput({ onSubmit, isLoading }: DreamInputProps) {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [mood, setMood] = useState('');

  const handleSubmit = () => {
    if (!content.trim()) return;
    onSubmit({ title, content, mood });
  };

  return (
    <div className="space-y-4">
      <div>
        <label className="text-sm font-medium">梦境标题（可选）</label>
        <Input
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="给梦境起个标题"
        />
      </div>

      <div>
        <label className="text-sm font-medium">梦境内容 *</label>
        <Textarea
          value={content}
          onChange={(e) => setContent(e.target.value)}
          placeholder="描述你的梦境..."
          rows={6}
        />
      </div>

      <div>
        <label className="text-sm font-medium">梦境情绪</label>
        <div className="flex gap-2 mt-2">
          {MOODS.map((m) => (
            <Button
              key={m.id}
              variant={mood === m.id ? 'default' : 'outline'}
              size="sm"
              onClick={() => setMood(m.id)}
            >
              {m.emoji} {m.name}
            </Button>
          ))}
        </div>
      </div>

      <Button
        onClick={handleSubmit}
        disabled={!content.trim() || isLoading}
        className="w-full"
      >
        {isLoading ? '解梦中...' : '开始解梦'}
      </Button>
    </div>
  );
}
```

### 4.2 解梦结果组件

```typescript
// components/DreamResult.tsx
import { DreamInterpretationResult } from '@/types';
import { Card } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';

interface DreamResultProps {
  result: DreamInterpretationResult;
}

export function DreamResult({ result }: DreamResultProps) {
  const { elements, interpretation } = result;

  return (
    <div className="space-y-6">
      {/* 提取的元素 */}
      <div>
        <h3 className="font-semibold mb-3">提取的梦境元素</h3>
        <div className="flex flex-wrap gap-2">
          {elements.map((element) => (
            <Badge key={element.name} variant="secondary">
              {element.name}
              {element.frequency > 1 && ` (${element.frequency})`}
            </Badge>
          ))}
        </div>
      </div>

      {/* 整体解读 */}
      <Card className="p-4">
        <h3 className="font-semibold mb-2">整体解读</h3>
        <p className="text-muted-foreground">{interpretation.overview}</p>
      </Card>

      {/* 元素详解 */}
      <div>
        <h3 className="font-semibold mb-3">元素详解</h3>
        <div className="space-y-3">
          {interpretation.elements.map((item, index) => (
            <Card key={index} className="p-4">
              <h4 className="font-medium">{item.element}</h4>
              <p className="text-sm text-muted-foreground mt-1">
                {item.meaning}
              </p>
              <p className="text-xs text-muted-foreground mt-2">
                来源：{item.source}
              </p>
            </Card>
          ))}
        </div>
      </div>

      {/* 建议 */}
      {interpretation.suggestions.length > 0 && (
        <Card className="p-4">
          <h3 className="font-semibold mb-2">建议</h3>
          <ul className="list-disc list-inside space-y-1">
            {interpretation.suggestions.map((suggestion, index) => (
              <li key={index} className="text-sm text-muted-foreground">
                {suggestion}
              </li>
            ))}
          </ul>
        </Card>
      )}
    </div>
  );
}
```

---

## 5. 解梦词典

### 5.1 词典结构

```typescript
// 解梦词典数据
const DREAM_DICTIONARY: Record<string, DreamElement> = {
  '飞翔': {
    name: '飞翔',
    category: '动作',
    meanings: [
      {
        context: '一般',
        meaning: '预示事业上升，有突破，愿望即将实现',
        source: '周公解梦',
      },
      {
        context: '飞得很高',
        meaning: '志向远大，但需注意脚踏实地',
        source: '梦林玄解',
      },
    ],
    relatedElements: ['天空', '翅膀', '鸟'],
  },
  '水': {
    name: '水',
    category: '自然',
    meanings: [
      {
        context: '清水',
        meaning: '财运亨通，事业顺利',
        source: '周公解梦',
      },
      {
        context: '浑水',
        meaning: '可能遇到麻烦，需谨慎行事',
        source: '梦林玄解',
      },
    ],
    relatedElements: ['河', '海', '雨'],
  },
  // ... 更多元素
};
```

### 5.2 元素提取算法

```typescript
/**
 * 从梦境文本中提取元素
 */
function extractDreamElements(content: string): Array<{
  name: string;
  frequency: number;
}> {
  const elements: Record<string, number> = {};
  
  // 遍历词典，查找匹配的元素
  for (const [name, element] of Object.entries(DREAM_DICTIONARY)) {
    const regex = new RegExp(name, 'g');
    const matches = content.match(regex);
    
    if (matches) {
      elements[name] = matches.length;
    }
    
    // 检查相关元素
    for (const related of element.relatedElements) {
      const relatedRegex = new RegExp(related, 'g');
      const relatedMatches = content.match(relatedRegex);
      
      if (relatedMatches) {
        elements[related] = (elements[related] || 0) + relatedMatches.length;
      }
    }
  }
  
  // 转换为数组并排序
  return Object.entries(elements)
    .map(([name, frequency]) => ({ name, frequency }))
    .sort((a, b) => b.frequency - a.frequency);
}
```

---

## 6. 相关文档

- [解梦接口](../api/dream.md) - API接口定义
- [数据库设计](../database/schema.md) - 数据模型设计
