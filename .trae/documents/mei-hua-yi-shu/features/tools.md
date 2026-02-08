# 辅助工具

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [干支历法](../algorithms/calendar.md), [数据库设计](../database/schema.md)

---

## 1. 功能概述

### 1.1 功能目标

提供易学学习和日常使用的辅助工具，增强应用的实用性。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **万年历** | 查询任意日期的干支、节气、农历 |
| **卦象查询** | 查询六十四卦详细信息 |
| **学习资源** | 易学基础知识、经典典籍 |
| **计算工具** | 干支计算、五行查询等 |

---

## 2. 万年历

### 2.1 功能说明

查询任意日期的历法信息：
- 公历日期
- 农历日期
- 干支历（年柱、月柱、日柱、时柱）
- 节气信息
- 宜忌信息

### 2.2 界面设计

```
┌─────────────────────────────────────┐
│  万年历                             │
├─────────────────────────────────────┤
│                                     │
│  [←]  2024年2月  [→]               │
│                                     │
│  日  一  二  三  四  五  六         │
│      1   2   3   4   5   6         │
│  7   8   9  10  11  12  13         │
│  14  15  16  17  18  19  20        │
│  ...                                │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  2024年2月8日                       │
│  农历：癸卯年 腊月廿九              │
│                                     │
│  四柱：                             │
│  年柱：甲辰                         │
│  月柱：丙寅                         │
│  日柱：癸卯                         │
│  （时柱根据选择显示）               │
│                                     │
│  节气：                             │
│  上一节气：大寒 2024-01-20          │
│  下一节气：立春 2024-02-04          │
│                                     │
└─────────────────────────────────────┘
```

### 2.3 核心组件

```typescript
// components/Calendar.tsx
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { calendarApi } from '@/services/calendar';

export function Calendar() {
  const [selectedDate, setSelectedDate] = useState(new Date());
  const [selectedHour, setSelectedHour] = useState(12);

  const { data: calendarInfo } = useQuery({
    queryKey: ['calendar', selectedDate],
    queryFn: () => calendarApi.getCalendarInfo(selectedDate),
  });

  return (
    <div className="space-y-6">
      {/* 日历选择 */}
      <CalendarGrid
        value={selectedDate}
        onChange={setSelectedDate}
      />

      {/* 详细信息 */}
      {calendarInfo && (
        <div className="space-y-4">
          <div className="bg-card p-4 rounded-lg">
            <h3 className="font-semibold mb-2">
              {formatDate(selectedDate)}
            </h3>
            <p className="text-muted-foreground">
              农历：{calendarInfo.lunarYear}年 {calendarInfo.lunarMonth}月{calendarInfo.lunarDay}
            </p>
          </div>

          {/* 四柱 */}
          <div className="bg-card p-4 rounded-lg">
            <h3 className="font-semibold mb-2">四柱</h3>
            <div className="space-y-1">
              <p>年柱：{calendarInfo.yearGanZhi}</p>
              <p>月柱：{calendarInfo.monthGanZhi}</p>
              <p>日柱：{calendarInfo.dayGanZhi}</p>
              
              {/* 时柱选择 */}
              <div className="flex items-center gap-2 mt-2">
                <span>时柱：</span>
                <select
                  value={selectedHour}
                  onChange={(e) => setSelectedHour(Number(e.target.value))}
                  className="border rounded px-2 py-1"
                >
                  {Array.from({ length: 24 }, (_, i) => (
                    <option key={i} value={i}>{i}:00</option>
                  ))}
                </select>
                <span>{calculateHourGanZhi(calendarInfo.dayGan, selectedHour)}</span>
              </div>
            </div>
          </div>

          {/* 节气 */}
          <div className="bg-card p-4 rounded-lg">
            <h3 className="font-semibold mb-2">节气</h3>
            <div className="space-y-1 text-sm">
              <p>上一节气：{calendarInfo.prevJieQi?.name} {calendarInfo.prevJieQi?.date}</p>
              <p>下一节气：{calendarInfo.nextJieQi?.name} {calendarInfo.nextJieQi?.date}</p>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```

---

## 3. 卦象查询

### 3.1 功能说明

查询六十四卦的详细信息：
- 卦象图形
- 卦辞、彖辞、象辞
- 六爻爻辞
- 五行属性

### 3.2 界面设计

```
┌─────────────────────────────────────┐
│  卦象查询                           │
├─────────────────────────────────────┤
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 🔍 搜索卦名...              │   │
│  └─────────────────────────────┘   │
│                                     │
│  [乾为天] [坤为地] [水雷屯] ...    │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  乾为天 ☰☰                         │
│                                     │
│  卦辞：                             │
│  元亨利贞。                         │
│                                     │
│  彖曰：                             │
│  大哉乾元，万物资始...              │
│                                     │
│  象曰：                             │
│  天行健，君子以自强不息。           │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  初九：潜龙勿用。                   │
│  九二：见龙在田，利见大人。         │
│  ...                                │
│                                     │
└─────────────────────────────────────┘
```

### 3.3 核心组件

```typescript
// components/HexagramLookup.tsx
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { hexagramApi } from '@/services/hexagram';

const HEXAGRAM_NAMES = [
  '乾为天', '坤为地', '水雷屯', '山水蒙',
  '水天需', '天水讼', '地水师', '水地比',
  // ... 六十四卦
];

export function HexagramLookup() {
  const [selectedHexagram, setSelectedHexagram] = useState('乾为天');
  const [searchQuery, setSearchQuery] = useState('');

  const { data: hexagramInfo } = useQuery({
    queryKey: ['hexagram', selectedHexagram],
    queryFn: () => hexagramApi.getHexagramInfo(selectedHexagram),
  });

  const filteredNames = HEXAGRAM_NAMES.filter(name =>
    name.includes(searchQuery)
  );

  return (
    <div className="space-y-6">
      {/* 搜索 */}
      <Input
        placeholder="搜索卦名..."
        value={searchQuery}
        onChange={(e) => setSearchQuery(e.target.value)}
      />

      {/* 卦名列表 */}
      <div className="flex flex-wrap gap-2">
        {filteredNames.map((name) => (
          <Button
            key={name}
            variant={selectedHexagram === name ? 'default' : 'outline'}
            size="sm"
            onClick={() => setSelectedHexagram(name)}
          >
            {name}
          </Button>
        ))}
      </div>

      {/* 卦象详情 */}
      {hexagramInfo && (
        <div className="space-y-4">
          <div className="bg-card p-4 rounded-lg text-center">
            <h2 className="text-2xl font-bold">{hexagramInfo.name}</h2>
            <div className="text-4xl my-4">{hexagramInfo.guaXiang}</div>
            <p className="text-muted-foreground">
              {hexagramInfo.upperTrigram}上{hexagramInfo.lowerTrigram}下
            </p>
          </div>

          {/* 卦辞 */}
          <div className="bg-card p-4 rounded-lg">
            <h3 className="font-semibold mb-2">卦辞</h3>
            <p className="text-lg">{hexagramInfo.guaCi.text}</p>
            <p className="text-sm text-muted-foreground mt-2">
              {hexagramInfo.guaCi.explanation}
            </p>
          </div>

          {/* 六爻 */}
          <div className="space-y-2">
            <h3 className="font-semibold">六爻</h3>
            {hexagramInfo.yao.map((yao) => (
              <div key={yao.index} className="bg-card p-3 rounded-lg">
                <div className="flex items-center gap-2">
                  <span className="font-medium">{yao.name}</span>
                  <span className="text-muted-foreground">{yao.text}</span>
                </div>
                <p className="text-sm text-muted-foreground mt-1">
                  {yao.explanation}
                </p>
              </div>
            ))}
          </div>
        </div>
      )}
    </div>
  );
}
```

---

## 4. 学习资源

### 4.1 功能说明

提供易学学习资料：
- 基础知识
- 经典典籍
- 学习指南

### 4.2 内容结构

```typescript
// 学习资源
interface LearningResource {
  id: string;
  category: 'basics' | 'classics' | 'guide';
  title: string;
  content: string;
  order: number;
}

const LEARNING_RESOURCES: LearningResource[] = [
  {
    id: '1',
    category: 'basics',
    title: '阴阳五行基础',
    content: '...',
    order: 1,
  },
  {
    id: '2',
    category: 'basics',
    title: '天干地支',
    content: '...',
    order: 2,
  },
  {
    id: '3',
    category: 'classics',
    title: '梅花易数·序',
    content: '...',
    order: 1,
  },
  // ...
];
```

---

## 5. 相关文档

- [干支历法](../algorithms/calendar.md) - 历法计算算法
- [起卦算法](../algorithms/divination.md) - 起卦算法
