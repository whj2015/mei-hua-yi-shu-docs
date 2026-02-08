# 算法概述

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [起卦算法](./divination.md), [干支历法](./calendar.md), [卦象分析](./hexagram-analysis.md), [五行生克](./wuxing.md)

---

## 1. 算法体系架构

### 1.1 算法分层

```
┌─────────────────────────────────────────────────────────────┐
│                      应用算法层                              │
├─────────────────────────────────────────────────────────────┤
│  起卦算法  │  卦象分析  │  解梦算法  │  推荐算法              │
├─────────────────────────────────────────────────────────────┤
│                      核心算法层                              │
├─────────────────────────────────────────────────────────────┤
│  干支历法  │  五行生克  │  八卦运算  │  阴阳转换              │
├─────────────────────────────────────────────────────────────┤
│                      基础算法层                              │
├─────────────────────────────────────────────────────────────┤
│  数学运算  │  日期处理  │  字符串处理  │  数据校验             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 算法依赖关系

```
基础算法层
    │
    ├── 干支历法算法
    │       ├── 年干支计算
    │       ├── 月干支计算
    │       ├── 日干支计算
    │       └── 时干支计算
    │
    ├── 五行生克算法
    │       ├── 五行属性判定
    │       ├── 生克关系计算
    │       └── 旺衰分析
    │
    └── 八卦基础算法
            ├── 卦象编码
            ├── 爻位运算
            └── 卦名转换

核心算法层
    │
    ├── 起卦算法
    │       ├── 时间起卦
    │       ├── 数字起卦
    │       ├── 随机起卦
    │       ├── 声音起卦
    │       └── 方位起卦
    │
    └── 卦象分析算法
            ├── 本卦分析
            ├── 变卦推导
            ├── 互卦计算
            └── 体用分析
```

---

## 2. 核心算法模块

### 2.1 干支历法算法

负责公历与干支历的转换计算。

**主要功能**:
- 年干支计算（考虑立春分界）
- 月干支计算（基于节气）
- 日干支计算（基准日算法）
- 时干支计算（日上起时）

**技术要点**:
- 使用基准日算法确保日干支计算准确性
- 支持1900-2100年范围
- 精确处理节气交界时刻

[详细文档 →](./calendar.md)

### 2.2 起卦算法

实现梅花易数的五种起卦方法。

**主要功能**:
- 时间起卦（年月日时）
- 数字起卦（两数取卦）
- 随机起卦（加密随机数）
- 声音起卦（闻声次数）
- 方位起卦（结合GPS）

**技术要点**:
- 遵循《梅花易数》原著算法
- 处理整除边界情况
- 支持多动爻场景

[详细文档 →](./divination.md)

### 2.3 卦象分析算法

对起卦结果进行深入分析。

**主要功能**:
- 本卦分析（卦辞、卦象）
- 变卦推导（动爻变化）
- 互卦计算（二三四、三四五爻）
- 体用分析（确定体用关系）

**技术要点**:
- 六十四卦完整数据
- 爻位变化规则
- 体用生克关系

[详细文档 →](./hexagram-analysis.md)

### 2.4 五行生克算法

实现五行之间的生克关系计算。

**主要功能**:
- 五行属性判定
- 生克关系计算
- 旺衰分析
- 生克力量评估

**技术要点**:
- 五行相生：木→火→土→金→水→木
- 五行相克：木→土→水→火→金→木
- 旺相休囚死状态判定

[详细文档 →](./wuxing.md)

---

## 3. 算法实现规范

### 3.1 代码规范

```typescript
// 算法函数命名规范
// 1. 使用动词+名词形式
// 2. 参数类型明确
// 3. 返回值类型明确
// 4. 添加详细注释

/**
 * 计算年干支
 * 
 * 公式：年干 = (年份 - 3) % 10，年支 = (年份 - 3) % 12
 * 注意：以立春为年界
 * 
 * @param year 公历年份
 * @param date 具体日期（用于判断是否过立春）
 * @param liChun 当年立春时间
 * @returns 年干支信息
 */
function getYearGanZhi(
  year: number,
  date?: Date,
  liChun?: Date
): { ganZhi: string; gan: string; zhi: string } {
  // 实现代码
}
```

### 3.2 测试规范

```typescript
// 每个算法必须包含单元测试
import { describe, it, expect } from 'vitest';

describe('年干支计算', () => {
  // 标准情况测试
  it('应正确计算2024年', () => {
    const result = getYearGanZhiSimple(2024);
    expect(result).toBe('甲辰');
  });
  
  // 边界情况测试
  it('应正确处理立春交界', () => {
    const beforeLiChun = new Date('2024-02-03');
    const afterLiChun = new Date('2024-02-05');
    
    const result1 = getYearGanZhi(2024, beforeLiChun, new Date('2024-02-04'));
    const result2 = getYearGanZhi(2024, afterLiChun, new Date('2024-02-04'));
    
    expect(result1.ganZhi).toBe('癸卯'); // 立春前
    expect(result2.ganZhi).toBe('甲辰'); // 立春后
  });
  
  // 异常情况测试
  it('应抛出无效年份错误', () => {
    expect(() => getYearGanZhiSimple(1899)).toThrow();
  });
});
```

### 3.3 性能规范

```typescript
// 性能测试要求

describe('性能测试', () => {
  it('单次计算应在1ms内完成', () => {
    const start = performance.now();
    getYearGanZhiSimple(2024);
    const end = performance.now();
    expect(end - start).toBeLessThan(1);
  });
  
  it('批量计算1000次应在100ms内完成', () => {
    const start = performance.now();
    for (let i = 0; i < 1000; i++) {
      getYearGanZhiSimple(2024);
    }
    const end = performance.now();
    expect(end - start).toBeLessThan(100);
  });
});
```

---

## 4. 算法验证

### 4.1 验证方法

1. **历史数据验证**: 与已知的干支历对照
2. **交叉验证**: 不同算法计算结果对比
3. **边界测试**: 节气交界、闰月等特殊情况
4. **性能测试**: 确保满足性能要求

### 4.2 验证数据

| 日期 | 期望年柱 | 期望月柱 | 期望日柱 | 期望时柱 |
|------|----------|----------|----------|----------|
| 2024-02-08 12:00 | 甲辰 | 丙寅 | 癸卯 | 戊午 |
| 2024-02-04 16:27 | 甲辰 | 丙寅 | 戊戌 | 辛酉 |
| 1984-01-01 00:00 | 癸亥 | 甲子 | 甲午 | 甲子 |

---

## 5. 算法优化

### 5.1 缓存策略

```typescript
// 使用记忆化缓存频繁计算结果
const cache = new Map<string, string>();

function getYearGanZhiCached(year: number): string {
  const key = `year:${year}`;
  if (cache.has(key)) {
    return cache.get(key)!;
  }
  
  const result = getYearGanZhiSimple(year);
  cache.set(key, result);
  return result;
}
```

### 5.2 批量计算

```typescript
// 批量计算优化
function getDayGanZhiRangeOptimized(
  startDate: Date,
  days: number
): Array<{ date: Date; ganZhi: string }> {
  // 计算起始日干支
  const base = getDayGanZhi(startDate);
  let ganIndex = GAN.indexOf(base.gan);
  let zhiIndex = ZHI.indexOf(base.zhi);
  
  const result = [];
  for (let i = 0; i < days; i++) {
    const currentDate = new Date(startDate);
    currentDate.setDate(currentDate.getDate() + i);
    
    result.push({
      date: currentDate,
      ganZhi: GAN[ganIndex] + ZHI[zhiIndex],
    });
    
    // 递进到下一天
    ganIndex = (ganIndex + 1) % 10;
    zhiIndex = (zhiIndex + 1) % 12;
  }
  
  return result;
}
```

---

## 6. 相关文档

- [起卦算法](./divination.md) - 五种起卦方法详细实现
- [干支历法](./calendar.md) - 干支计算详细说明
- [卦象分析](./hexagram-analysis.md) - 互卦、变卦分析
- [五行生克](./wuxing.md) - 五行算法
- [辅助工具](../features/tools.md) - 万年历功能实现
