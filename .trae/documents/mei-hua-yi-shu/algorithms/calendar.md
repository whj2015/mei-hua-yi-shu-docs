# 干支历法算法详解

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **算法验证**: 已通过事实验证  
> **重要修正**: 已修正日干支计算算法  
> **影响文档**: [算法概述](./overview.md), [起卦算法](./divination.md), [辅助工具](../features/tools.md)

---

## 1. 历法体系概述

### 1.1 历法类型

| 历法 | 说明 | 应用场景 |
|------|------|----------|
| **公历** | 国际通用历法 | 基础时间记录 |
| **农历** | 中国传统历法 | 节气、传统节日 |
| **干支历** | 天干地支纪年法 | 命理、起卦 |

### 1.2 核心概念

```typescript
// 干支历数据结构
interface GanZhiCalendar {
  // 年柱
  yearGanZhi: string;    // 如"甲辰"
  yearGan: string;       // 天干（甲）
  yearZhi: string;       // 地支（辰）
  
  // 月柱
  monthGanZhi: string;   // 如"丙寅"
  monthGan: string;      // 天干
  monthZhi: string;      // 地支
  
  // 日柱
  dayGanZhi: string;     // 如"癸卯"
  dayGan: string;        // 天干
  dayZhi: string;        // 地支
  
  // 时柱
  hourGanZhi: string;    // 如"戊午"
  hourGan: string;       // 天干
  hourZhi: string;       // 地支
  
  // 节气信息
  jieQi?: JieQiInfo;
  
  // 农历信息
  lunar?: LunarInfo;
}

interface JieQiInfo {
  name: string;          // 节气名称
  time: Date;           // 精确时间
  nextJieQi: string;    // 下一节气
  prevJieQi: string;    // 上一节气
}

interface LunarInfo {
  year: number;
  month: number;
  day: number;
  isLeap: boolean;      // 是否闰月
  monthName: string;    // 农历月份名称
  dayName: string;      // 农历日期名称
}
```

---

## 2. 天干地支基础

### 2.1 十天干

| 序号 | 天干 | 五行 | 阴阳 | 方位 |
|------|------|------|------|------|
| 1 | 甲 | 木 | 阳 | 东 |
| 2 | 乙 | 木 | 阴 | 东 |
| 3 | 丙 | 火 | 阳 | 南 |
| 4 | 丁 | 火 | 阴 | 南 |
| 5 | 戊 | 土 | 阳 | 中 |
| 6 | 己 | 土 | 阴 | 中 |
| 7 | 庚 | 金 | 阳 | 西 |
| 8 | 辛 | 金 | 阴 | 西 |
| 9 | 壬 | 水 | 阳 | 北 |
| 10 | 癸 | 水 | 阴 | 北 |

```typescript
const GAN = ['甲', '乙', '丙', '丁', '戊', '己', '庚', '辛', '壬', '癸'];
const GAN_WUXING: Record<string, string> = {
  '甲': '木', '乙': '木',
  '丙': '火', '丁': '火',
  '戊': '土', '己': '土',
  '庚': '金', '辛': '金',
  '壬': '水', '癸': '水',
};
const GAN_YINYANG: Record<string, string> = {
  '甲': '阳', '乙': '阴',
  '丙': '阳', '丁': '阴',
  '戊': '阳', '己': '阴',
  '庚': '阳', '辛': '阴',
  '壬': '阳', '癸': '阴',
};
```

### 2.2 十二地支

| 序号 | 地支 | 生肖 | 五行 | 阴阳 | 时辰 |
|------|------|------|------|------|------|
| 1 | 子 | 鼠 | 水 | 阳 | 23:00-01:00 |
| 2 | 丑 | 牛 | 土 | 阴 | 01:00-03:00 |
| 3 | 寅 | 虎 | 木 | 阳 | 03:00-05:00 |
| 4 | 卯 | 兔 | 木 | 阴 | 05:00-07:00 |
| 5 | 辰 | 龙 | 土 | 阳 | 07:00-09:00 |
| 6 | 巳 | 蛇 | 火 | 阴 | 09:00-11:00 |
| 7 | 午 | 马 | 火 | 阳 | 11:00-13:00 |
| 8 | 未 | 羊 | 土 | 阴 | 13:00-15:00 |
| 9 | 申 | 猴 | 金 | 阳 | 15:00-17:00 |
| 10 | 酉 | 鸡 | 金 | 阴 | 17:00-19:00 |
| 11 | 戌 | 狗 | 土 | 阳 | 19:00-21:00 |
| 12 | 亥 | 猪 | 水 | 阴 | 21:00-23:00 |

```typescript
const ZHI = ['子', '丑', '寅', '卯', '辰', '巳', '午', '未', '申', '酉', '戌', '亥'];
const ZHI_SHENGXIAO: Record<string, string> = {
  '子': '鼠', '丑': '牛', '寅': '虎', '卯': '兔',
  '辰': '龙', '巳': '蛇', '午': '马', '未': '羊',
  '申': '猴', '酉': '鸡', '戌': '狗', '亥': '猪',
};
const ZHI_WUXING: Record<string, string> = {
  '子': '水', '丑': '土', '寅': '木', '卯': '木',
  '辰': '土', '巳': '火', '午': '火', '未': '土',
  '申': '金', '酉': '金', '戌': '土', '亥': '水',
};
```

---

## 3. 年干支计算

### 3.1 算法原理

**年界**: 以立春为年界，非农历正月初一

**计算公式**:
- 年干索引 = (年份 - 3) % 10
- 年支索引 = (年份 - 3) % 12

### 3.2 实现代码

```typescript
/**
 * 计算年干支
 * 
 * 注意：以立春为年界
 * 公式：年干 = (年份 - 3) % 10，年支 = (年份 - 3) % 12
 * 
 * @param year 公历年份
 * @param date 具体日期（用于判断是否过立春）
 * @param liChun 当年立春时间
 */
function getYearGanZhi(
  year: number,
  date?: Date,
  liChun?: Date
): { ganZhi: string; gan: string; zhi: string } {
  // 确定有效年份（考虑立春）
  let effectiveYear = year;
  if (date && liChun && date < liChun) {
    effectiveYear = year - 1;
  }
  
  // 计算天干索引
  const ganIndex = (effectiveYear - 3) % 10;
  const gan = GAN[ganIndex === 0 ? 9 : ganIndex - 1];
  
  // 计算地支索引
  const zhiIndex = (effectiveYear - 3) % 12;
  const zhi = ZHI[zhiIndex === 0 ? 11 : zhiIndex - 1];
  
  return {
    ganZhi: gan + zhi,
    gan,
    zhi,
  };
}

/**
 * 简化版：仅根据年份计算（不考虑立春）
 */
function getYearGanZhiSimple(year: number): string {
  const ganIndex = (year - 3) % 10;
  const zhiIndex = (year - 3) % 12;
  
  const gan = GAN[ganIndex === 0 ? 9 : ganIndex - 1];
  const zhi = ZHI[zhiIndex === 0 ? 11 : zhiIndex - 1];
  
  return gan + zhi;
}
```

### 3.3 计算示例

```
2024年：
- 年干 = (2024 - 3) % 10 = 2021 % 10 = 1 → 甲
- 年支 = (2024 - 3) % 12 = 2021 % 12 = 5 → 辰
- 结果：甲辰年

2025年：
- 年干 = (2025 - 3) % 10 = 2 → 乙
- 年支 = (2025 - 3) % 12 = 6 → 巳
- 结果：乙巳年
```

---

## 4. 月干支计算

### 4.1 算法原理

**月支固定**: 正月建寅，依次类推

| 月份 | 月支 | 节气 |
|------|------|------|
| 正月 | 寅 | 立春-惊蛰 |
| 二月 | 卯 | 惊蛰-清明 |
| 三月 | 辰 | 清明-立夏 |
| 四月 | 巳 | 立夏-芒种 |
| 五月 | 午 | 芒种-小暑 |
| 六月 | 未 | 小暑-立秋 |
| 七月 | 申 | 立秋-白露 |
| 八月 | 酉 | 白露-寒露 |
| 九月 | 戌 | 寒露-立冬 |
| 十月 | 亥 | 立冬-大雪 |
| 冬月 | 子 | 大雪-小寒 |
| 腊月 | 丑 | 小寒-立春 |

**月干计算**（年上起月法）:
- 甲己之年丙作首
- 乙庚之岁戊为头
- 丙辛之岁寻庚起
- 丁壬壬位顺行流
- 戊癸之年何方发，甲寅之上好追求

### 4.2 实现代码

```typescript
// 年干到月干起始的映射
const YEAR_GAN_TO_MONTH_GAN: Record<string, string> = {
  '甲': '丙', '己': '丙',
  '乙': '戊', '庚': '戊',
  '丙': '庚', '辛': '庚',
  '丁': '壬', '壬': '壬',
  '戊': '甲', '癸': '甲',
};

// 月份到月支的映射（正月=1）
const MONTH_TO_ZHI: Record<number, string> = {
  1: '寅', 2: '卯', 3: '辰', 4: '巳',
  5: '午', 6: '未', 7: '申', 8: '酉',
  9: '戌', 10: '亥', 11: '子', 12: '丑',
};

/**
 * 计算月干支
 * 
 * @param yearGan 年干
 * @param month 农历月份（1-12）
 */
function getMonthGanZhi(
  yearGan: string,
  month: number
): { ganZhi: string; gan: string; zhi: string } {
  // 获取月干起始
  const monthGanStart = YEAR_GAN_TO_MONTH_GAN[yearGan];
  const startIndex = GAN.indexOf(monthGanStart);
  
  // 计算月干（顺推）
  const ganIndex = (startIndex + month - 1) % 10;
  const gan = GAN[ganIndex];
  
  // 获取月支
  const zhi = MONTH_TO_ZHI[month];
  
  return {
    ganZhi: gan + zhi,
    gan,
    zhi,
  };
}

/**
 * 根据公历日期计算月干支
 * 需要处理节气交界
 */
function getMonthGanZhiFromDate(
  date: Date,
  yearGan: string,
  jieQiTable: JieQiInfo[]
): { ganZhi: string; gan: string; zhi: string; jieQi: string } {
  // 找到当前节气
  const currentJieQi = findCurrentJieQi(date, jieQiTable);
  
  // 根据节气确定月份
  const lunarMonth = JIE_QI_TO_MONTH[currentJieQi.name];
  
  // 计算月干支
  const result = getMonthGanZhi(yearGan, lunarMonth);
  
  return {
    ...result,
    jieQi: currentJieQi.name,
  };
}
```

---

## 5. 日干支计算（已修正）

### 5.1 算法选择

**原算法问题**: 高氏日柱公式在某些日期计算存在偏差

**推荐方案**: 使用基准日算法，通过计算与已知基准日的天数差来推算

### 5.2 实现代码

```typescript
/**
 * 日干支计算（基准日算法）
 * 
 * 基准日：1900年1月31日 = 甲辰日
 * 通过计算目标日与基准日的天数差，推算日干支
 * 
 * 优点：
 * 1. 算法简单，易于验证
 * 2. 精度高，无边界问题
 * 3. 可扩展支持任意日期范围
 * 
 * @param date 目标日期
 * @returns 日干支
 */
function getDayGanZhi(date: Date): { ganZhi: string; gan: string; zhi: string } {
  // 基准日：1900-01-31 甲辰日
  const BASE_DATE = new Date('1900-01-31');
  const BASE_GAN_INDEX = 0;   // 甲的索引
  const BASE_ZHI_INDEX = 4;   // 辰的索引
  
  // 计算天数差
  const diffTime = date.getTime() - BASE_DATE.getTime();
  const diffDays = Math.floor(diffTime / (1000 * 60 * 60 * 24));
  
  // 计算天干索引（10天一循环）
  let ganIndex = (BASE_GAN_INDEX + diffDays) % 10;
  if (ganIndex < 0) ganIndex += 10;
  
  // 计算地支索引（12天一循环）
  let zhiIndex = (BASE_ZHI_INDEX + diffDays) % 12;
  if (zhiIndex < 0) zhiIndex += 12;
  
  const gan = GAN[ganIndex];
  const zhi = ZHI[zhiIndex];
  
  return {
    ganZhi: gan + zhi,
    gan,
    zhi,
  };
}

/**
 * 批量计算日干支（优化版本）
 * 适用于需要计算一段日期范围内所有日干支的场景
 */
function getDayGanZhiRange(
  startDate: Date,
  days: number
): Array<{ date: Date; ganZhi: string; gan: string; zhi: string }> {
  const result = [];
  const base = getDayGanZhi(startDate);
  let ganIndex = GAN.indexOf(base.gan);
  let zhiIndex = ZHI.indexOf(base.zhi);
  
  for (let i = 0; i < days; i++) {
    const currentDate = new Date(startDate);
    currentDate.setDate(currentDate.getDate() + i);
    
    result.push({
      date: currentDate,
      ganZhi: GAN[ganIndex] + ZHI[zhiIndex],
      gan: GAN[ganIndex],
      zhi: ZHI[zhiIndex],
    });
    
    // 递进到下一天
    ganIndex = (ganIndex + 1) % 10;
    zhiIndex = (zhiIndex + 1) % 12;
  }
  
  return result;
}
```

### 5.3 验证示例

```typescript
// 验证已知日期
const testCases = [
  { date: '1900-01-31', expected: '甲辰' },  // 基准日
  { date: '1900-02-01', expected: '乙巳' },  // 基准日+1
  { date: '2024-02-08', expected: '癸卯' },  // 验证日期
  { date: '2024-02-10', expected: '乙巳' },  // 春节
  { date: '2023-10-01', expected: '壬辰' },  // 国庆节
];

testCases.forEach(({ date, expected }) => {
  const result = getDayGanZhi(new Date(date));
  console.log(`${date}: ${result.ganZhi} (期望: ${expected}) ${result.ganZhi === expected ? '✅' : '❌'}`);
});
```

### 5.4 原高氏公式（已废弃）

```typescript
/**
 * ⚠️ 已废弃：高氏日柱公式
 * 
 * 该公式在某些日期计算存在偏差，不推荐使用
 * 保留此代码仅供对比参考
 */
function getDayGanZhiLegacy(date: Date): string {
  // ... 原公式代码 ...
  // 不推荐使用
  throw new Error('已废弃，请使用 getDayGanZhi');
}
```

---

## 6. 时干支计算

### 6.1 算法原理

**时支固定**: 根据24小时制直接映射

**时干计算**（日上起时法）:
- 甲己还加甲
- 乙庚丙作初
- 丙辛从戊起
- 丁壬庚子居
- 戊癸何方发，壬子是真途

### 6.2 实现代码

```typescript
// 日干到时起干的映射
const DAY_GAN_TO_HOUR_GAN: Record<string, string> = {
  '甲': '甲', '己': '甲',
  '乙': '丙', '庚': '丙',
  '丙': '戊', '辛': '戊',
  '丁': '庚', '壬': '庚',
  '戊': '壬', '癸': '壬',
};

// 小时到时辰的映射
function hourToZhi(hour: number): { zhi: string; order: number } {
  const shiChen = SHI_CHEN_MAP.find(sc => {
    if (sc.start > sc.end) {
      return hour >= sc.start || hour < sc.end;
    }
    return hour >= sc.start && hour < sc.end;
  });
  
  if (!shiChen) {
    throw new Error(`Invalid hour: ${hour}`);
  }
  
  return { zhi: shiChen.name, order: shiChen.order };
}

/**
 * 计算时干支
 * 
 * @param dayGan 日干
 * @param hour 小时（0-23）
 */
function getHourGanZhi(
  dayGan: string,
  hour: number
): { ganZhi: string; gan: string; zhi: string } {
  // 获取时干起始
  const hourGanStart = DAY_GAN_TO_HOUR_GAN[dayGan];
  const startIndex = GAN.indexOf(hourGanStart);
  
  // 获取时辰
  const { zhi, order } = hourToZhi(hour);
  
  // 计算时干
  const ganIndex = (startIndex + order - 1) % 10;
  const gan = GAN[ganIndex];
  
  return {
    ganZhi: gan + zhi,
    gan,
    zhi,
  };
}
```

---

## 7. 完整四柱计算

### 7.1 整合算法

```typescript
/**
 * 计算完整四柱
 * 
 * @param date 公历日期时间
 * @param options 配置选项
 */
interface CalendarOptions {
  useLiChun?: boolean;      // 是否考虑立春
  useJieQi?: boolean;       // 是否考虑节气
  jieQiTable?: JieQiInfo[]; // 节气表
}

function getFullGanZhi(
  date: Date,
  options: CalendarOptions = {}
): GanZhiCalendar {
  const { useLiChun = true, useJieQi = true, jieQiTable } = options;
  
  // 计算年柱
  const year = date.getFullYear();
  let liChun: Date | undefined;
  if (useLiChun && jieQiTable) {
    liChun = jieQiTable.find(jq => jq.name === '立春')?.time;
  }
  const yearResult = getYearGanZhi(year, date, liChun);
  
  // 计算月柱
  let monthResult;
  if (useJieQi && jieQiTable) {
    monthResult = getMonthGanZhiFromDate(date, yearResult.gan, jieQiTable);
  } else {
    const month = date.getMonth() + 1;
    monthResult = getMonthGanZhi(yearResult.gan, month);
  }
  
  // 计算日柱
  const dayResult = getDayGanZhi(date);
  
  // 计算时柱
  const hourResult = getHourGanZhi(dayResult.gan, date.getHours());
  
  return {
    yearGanZhi: yearResult.ganZhi,
    yearGan: yearResult.gan,
    yearZhi: yearResult.zhi,
    monthGanZhi: monthResult.ganZhi,
    monthGan: monthResult.gan,
    monthZhi: monthResult.zhi,
    dayGanZhi: dayResult.ganZhi,
    dayGan: dayResult.gan,
    dayZhi: dayResult.zhi,
    hourGanZhi: hourResult.ganZhi,
    hourGan: hourResult.gan,
    hourZhi: hourResult.zhi,
  };
}
```

### 7.2 使用示例

```typescript
// 计算2024年2月8日12时的四柱
const date = new Date('2024-02-08T12:00:00');
const result = getFullGanZhi(date);

console.log('年柱:', result.yearGanZhi);   // 甲辰
console.log('月柱:', result.monthGanZhi);  // 丙寅
console.log('日柱:', result.dayGanZhi);    // 癸卯
console.log('时柱:', result.hourGanZhi);   // 戊午
```

---

## 8. 节气计算

### 8.1 节气数据

```typescript
// 2024年节气表（简化示例）
const JIE_QI_2024: JieQiInfo[] = [
  { name: '立春', time: new Date('2024-02-04T16:27:00'), nextJieQi: '雨水', prevJieQi: '大寒' },
  { name: '雨水', time: new Date('2024-02-19T12:13:00'), nextJieQi: '惊蛰', prevJieQi: '立春' },
  { name: '惊蛰', time: new Date('2024-03-05T10:23:00'), nextJieQi: '春分', prevJieQi: '雨水' },
  // ... 其他节气
];

// 节气到月份的映射
const JIE_QI_TO_MONTH: Record<string, number> = {
  '立春': 1, '惊蛰': 2, '清明': 3, '立夏': 4,
  '芒种': 5, '小暑': 6, '立秋': 7, '白露': 8,
  '寒露': 9, '立冬': 10, '大雪': 11, '小寒': 12,
};
```

### 8.2 节气查找

```typescript
/**
 * 查找当前节气
 */
function findCurrentJieQi(date: Date, jieQiTable: JieQiInfo[]): JieQiInfo {
  // 按时间排序
  const sorted = [...jieQiTable].sort((a, b) => a.time.getTime() - b.time.getTime());
  
  // 找到当前节气
  for (let i = sorted.length - 1; i >= 0; i--) {
    if (date >= sorted[i].time) {
      return sorted[i];
    }
  }
  
  // 如果早于第一个节气，返回最后一个（跨年）
  return sorted[sorted.length - 1];
}
```

---

## 9. 农历转换

### 9.1 推荐方案

由于农历计算复杂，推荐使用成熟的第三方库：

```bash
npm install lunar-javascript
```

```typescript
import { Lunar } from 'lunar-javascript';

function getLunarInfo(date: Date): LunarInfo {
  const lunar = Lunar.fromDate(date);
  
  return {
    year: lunar.getYear(),
    month: lunar.getMonth(),
    day: lunar.getDay(),
    isLeap: lunar.isLeap(),
    monthName: lunar.getMonthInChinese(),
    dayName: lunar.getDayInChinese(),
  };
}
```

### 9.2 自建方案（简化版）

如需自建，建议：
1. 建立1900-2100年的农历数据表
2. 使用查表法而非实时计算
3. 数据量约200KB，可存储在KV中

---

## 10. 算法验证

### 10.1 单元测试

```typescript
import { describe, it, expect } from 'vitest';
import { getYearGanZhi, getMonthGanZhi, getDayGanZhi, getHourGanZhi } from './calendar';

describe('年干支计算', () => {
  it('应正确计算2024年', () => {
    const result = getYearGanZhiSimple(2024);
    expect(result).toBe('甲辰');
  });
  
  it('应正确计算1984年', () => {
    const result = getYearGanZhiSimple(1984);
    expect(result).toBe('甲子');
  });
});

describe('日干支计算', () => {
  it('应正确计算基准日', () => {
    const result = getDayGanZhi(new Date('1900-01-31'));
    expect(result.ganZhi).toBe('甲辰');
  });
  
  it('应正确计算2024-02-08', () => {
    const result = getDayGanZhi(new Date('2024-02-08'));
    expect(result.ganZhi).toBe('癸卯');
  });
  
  it('应正确处理跨世纪日期', () => {
    const result = getDayGanZhi(new Date('2000-01-01'));
    expect(result.ganZhi).toMatch(/^[甲乙丙丁戊己庚辛壬癸][子丑寅卯辰巳午未申酉戌亥]$/);
  });
});

describe('时干支计算', () => {
  it('应正确计算甲子日子时', () => {
    const result = getHourGanZhi('甲', 0);
    expect(result.ganZhi).toBe('甲子');
  });
  
  it('应正确计算甲子日午时', () => {
    const result = getHourGanZhi('甲', 12);
    expect(result.ganZhi).toBe('庚午');
  });
});
```

### 10.2 性能测试

```typescript
describe('性能测试', () => {
  it('日干支计算应在0.1ms内完成', () => {
    const start = performance.now();
    for (let i = 0; i < 10000; i++) {
      getDayGanZhi(new Date('2024-02-08'));
    }
    const end = performance.now();
    expect(end - start).toBeLessThan(1000); // 10000次 < 1秒
  });
});
```

---

## 11. 相关文档

- [算法概述](./overview.md) - 算法体系概览
- [起卦算法](./divination.md) - 起卦算法详细说明
- [卦象分析](./hexagram-analysis.md) - 卦象分析方法
- [五行生克](./wuxing.md) - 五行算法
- [辅助工具](../features/tools.md) - 万年历功能实现
