# 记录管理

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [记录接口](../api/records.md), [数据库设计](../database/schema.md)

---

## 1. 功能概述

### 1.1 功能目标

提供完整的占卜记录生命周期管理，支持记录的创建、查看、编辑、删除、筛选和导出。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **列表展示** | 分页展示历史记录 |
| **多维度筛选** | 按时间、方法、卦象等筛选 |
| **收藏管理** | 支持收藏重要记录 |
| **标签系统** | 为记录添加自定义标签 |
| **搜索功能** | 支持关键词搜索 |
| **数据导出** | 支持JSON/CSV格式导出 |
| **反馈验证** | 记录占卜结果验证 |

---

## 2. 功能设计

### 2.1 记录类型

```typescript
// 记录类型联合
type RecordType = 'hexagram' | 'dream';

// 基础记录接口
interface BaseRecord {
  id: string;
  userId: string;
  title?: string;
  tags?: string[];
  notes?: string;
  isBookmarked: boolean;
  createdAt: string;
  updatedAt: string;
}

// 占卜记录
interface HexagramRecord extends BaseRecord {
  type: 'hexagram';
  question?: string;
  method: DivinationMethod;
  benGua: string;
  bianGua?: string;
  dongYao: number[];
  interpretation?: string;
  feedbackStatus?: 'pending' | 'fulfilled' | 'unfulfilled';
}

// 解梦记录
interface DreamRecord extends BaseRecord {
  type: 'dream';
  content: string;
  mood?: string;
  elements?: string[];
  interpretation?: string;
}
```

### 2.2 筛选条件

```typescript
// 记录筛选条件
interface RecordFilter {
  type?: RecordType;
  startDate?: string;
  endDate?: string;
  method?: DivinationMethod;  // 仅占卜记录
  isBookmarked?: boolean;
  tags?: string[];
  keyword?: string;
}

// 分页参数
interface PaginationParams {
  page: number;
  pageSize: number;
  sortBy: 'createdAt' | 'updatedAt';
  sortOrder: 'asc' | 'desc';
}
```

---

## 3. 界面设计

### 3.1 记录列表页

```
┌─────────────────────────────────────┐
│  历史记录              [筛选 ▼]     │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 🔍 搜索记录...              │   │
│  └─────────────────────────────┘   │
│                                     │
│  [全部] [占卜] [解梦] [收藏]        │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ ⭐ 乾为天 - 问事业           │   │
│  │ 时间起卦 · 2024-02-08       │   │
│  │ 体用比和，事可成             │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 坤为地 - 问感情              │   │
│  │ 数字起卦 · 2024-02-07       │   │
│  │ 用克体，事不成               │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 梦见飞翔                    │   │
│  │ 解梦 · 2024-02-06          │   │
│  │ 事业上升之兆                 │   │
│  └─────────────────────────────┘   │
│                                     │
│  [1] [2] [3] ... [10]  >           │
│                                     │
└─────────────────────────────────────┘
```

### 3.2 记录详情页

```
┌─────────────────────────────────────┐
│  < 返回      记录详情      [编辑]   │
├─────────────────────────────────────┤
│                                     │
│  乾为天 ☰☰                         │
│  时间起卦 · 2024年2月8日           │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  占问事项                            │
│  问事业发展                          │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  卦象信息                            │
│  本卦：乾为天                        │
│  变卦：天风姤                        │
│  动爻：九三、上九                    │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  解读                                │
│  体用比和，事可成...                 │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  标签                                │
│  [事业] [重要]                       │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  备注                                │
│  当时求测时心情平静...               │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  反馈验证                            │
│  [已应验] [未应验] [待验证]         │
│                                     │
└─────────────────────────────────────┘
```

---

## 4. 核心组件

### 4.1 记录列表组件

```typescript
// components/RecordList.tsx
import { useState } from 'react';
import { useInfiniteQuery } from '@tanstack/react-query';
import { RecordCard } from './RecordCard';
import { RecordFilter } from './RecordFilter';
import { recordsApi } from '@/services/records';

export function RecordList() {
  const [filter, setFilter] = useState<RecordFilter>({});
  
  const { data, fetchNextPage, hasNextPage } = useInfiniteQuery({
    queryKey: ['records', filter],
    queryFn: ({ pageParam }) => recordsApi.getRecords({
      ...filter,
      page: pageParam,
    }),
    getNextPageParam: (lastPage) => lastPage.nextPage,
  });

  const records = data?.pages.flatMap(page => page.records) ?? [];

  return (
    <div className="space-y-4">
      <RecordFilter value={filter} onChange={setFilter} />
      
      <div className="space-y-3">
        {records.map((record) => (
          <RecordCard key={record.id} record={record} />
        ))}
      </div>
      
      {hasNextPage && (
        <Button
          onClick={() => fetchNextPage()}
          variant="outline"
          className="w-full"
        >
          加载更多
        </Button>
      )}
    </div>
  );
}
```

### 4.2 记录卡片组件

```typescript
// components/RecordCard.tsx
import { HexagramRecord, DreamRecord } from '@/types';
import { Card } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Star, Calendar } from 'lucide-react';

interface RecordCardProps {
  record: HexagramRecord | DreamRecord;
}

export function RecordCard({ record }: RecordCardProps) {
  const isHexagram = record.type === 'hexagram';

  return (
    <Card className="p-4 cursor-pointer hover:bg-accent transition-colors">
      <div className="flex items-start justify-between">
        <div className="flex-1">
          <div className="flex items-center gap-2">
            {record.isBookmarked && (
              <Star className="w-4 h-4 fill-yellow-400 text-yellow-400" />
            )}
            <h3 className="font-semibold">
              {isHexagram ? record.benGua : record.title || '解梦记录'}
            </h3>
          </div>
          
          <div className="flex items-center gap-2 mt-1 text-sm text-muted-foreground">
            <Calendar className="w-3 h-3" />
            <span>{formatDate(record.createdAt)}</span>
            {isHexagram && (
              <>
                <span>·</span>
                <span>{getMethodName(record.method)}</span>
              </>
            )}
          </div>
          
          {record.tags && record.tags.length > 0 && (
            <div className="flex gap-1 mt-2">
              {record.tags.map((tag) => (
                <Badge key={tag} variant="secondary" className="text-xs">
                  {tag}
                </Badge>
              ))}
            </div>
          )}
        </div>
      </div>
    </Card>
  );
}
```

### 4.3 筛选组件

```typescript
// components/RecordFilter.tsx
import { useState } from 'react';
import { RecordFilter as FilterType } from '@/types';
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select';
import { Input } from '@/components/ui/input';

interface RecordFilterProps {
  value: FilterType;
  onChange: (filter: FilterType) => void;
}

export function RecordFilter({ value, onChange }: RecordFilterProps) {
  return (
    <div className="space-y-3">
      <Input
        placeholder="搜索记录..."
        value={value.keyword || ''}
        onChange={(e) => onChange({ ...value, keyword: e.target.value })}
      />
      
      <div className="flex gap-2">
        <Select
          value={value.type || 'all'}
          onValueChange={(v) => onChange({
            ...value,
            type: v === 'all' ? undefined : v as RecordType,
          })}
        >
          <SelectTrigger className="w-[120px]">
            <SelectValue placeholder="类型" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="all">全部</SelectItem>
            <SelectItem value="hexagram">占卜</SelectItem>
            <SelectItem value="dream">解梦</SelectItem>
          </SelectContent>
        </Select>

        <Select
          value={value.isBookmarked === true ? 'bookmarked' : 'all'}
          onValueChange={(v) => onChange({
            ...value,
            isBookmarked: v === 'bookmarked' ? true : undefined,
          })}
        >
          <SelectTrigger className="w-[120px]">
            <SelectValue placeholder="收藏" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="all">全部</SelectItem>
            <SelectItem value="bookmarked">已收藏</SelectItem>
          </SelectContent>
        </Select>
      </div>
    </div>
  );
}
```

---

## 5. 数据导出

### 5.1 导出功能

```typescript
// services/export.ts
import { HexagramRecord, DreamRecord } from '@/types';

export function exportToJSON(records: (HexagramRecord | DreamRecord)[]): Blob {
  const data = {
    exportDate: new Date().toISOString(),
    version: '1.0',
    records,
  };
  
  return new Blob([JSON.stringify(data, null, 2)], {
    type: 'application/json',
  });
}

export function exportToCSV(records: (HexagramRecord | DreamRecord)[]): Blob {
  const headers = ['ID', '类型', '标题', '创建时间', '标签', '备注'];
  
  const rows = records.map((record) => [
    record.id,
    record.type,
    record.title || '',
    record.createdAt,
    record.tags?.join(',') || '',
    record.notes || '',
  ]);
  
  const csv = [headers, ...rows]
    .map((row) => row.map((cell) => `"${cell}"`).join(','))
    .join('\n');
  
  return new Blob(['\ufeff' + csv], { type: 'text/csv;charset=utf-8;' });
}

export function downloadBlob(blob: Blob, filename: string) {
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = filename;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);
}
```

---

## 6. 相关文档

- [记录接口](../api/records.md) - API接口定义
- [数据库设计](../database/schema.md) - 数据模型设计
