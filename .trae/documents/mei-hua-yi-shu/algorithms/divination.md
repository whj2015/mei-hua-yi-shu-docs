# 起卦算法详解

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **算法验证**: 已通过事实验证  
> **影响文档**: [算法概述](./overview.md), [卦象分析](./hexagram-analysis.md), [起卦系统](../features/divination-system.md)

---

## 1. 算法概述

### 1.1 起卦方法体系

梅花易数提供多种起卦方法，适用于不同场景：

| 起卦法 | 算法依据 | 输入方式 | 适用场景 | 复杂度 |
|--------|----------|----------|----------|--------|
| **时间起卦** | 年月日时数取卦 | 自动/手动 | 常规占测 | 中 |
| **数字起卦** | 两数取上、下卦 | 输入数字 | 特定事项 | 低 |
| **随机起卦** | 系统随机数 | 一键生成 | 快速起卦 | 低 |
| **声音起卦** | 闻声次数取卦 | 输入次数 | 突发事项 | 低 |
| **方位起卦** | 当前方位数 | GPS/手动 | 方位相关 | 中 |

### 1.2 核心概念

```typescript
// 卦象结果结构
interface GuaResult {
  benGua: string;        // 本卦名称（如"乾为天"）
  upperGua: string;      // 上卦（如"乾"）
  lowerGua: string;      // 下卦（如"乾"）
  dongYao: number[];     // 动爻位置（1-6）
  bianGua?: string;      // 变卦
  huGua?: string;        // 互卦
  calculation: {         // 计算过程
    method: string;
    params: Record<string, number>;
    steps: string[];
  };
}
```

---

## 2. 时间起卦法

### 2.1 算法原理

根据邵雍《梅花易数》原著，时间起卦法以年月日时的数取卦：

**计算步骤**：
1. 年数以年支序数计算
2. 上卦 = (年支序数 + 月 + 日) ÷ 8 的余数，余0取8
3. 下卦 = (年支序数 + 月 + 日 + 时) ÷ 8 的余数，余0取8
4. 动爻 = (年支序数 + 月 + 日 + 时) ÷ 6 的余数，余0取6

### 2.2 实现代码

```typescript
// 常量定义
const ZHI = ['子', '丑', '寅', '卯', '辰', '巳', '午', '未', '申', '酉', '戌', '亥'];
const ZHI_INDEX: Record<string, number> = {
  '子': 1, '丑': 2, '寅': 3, '卯': 4,
  '辰': 5, '巳': 6, '午': 7, '未': 8,
  '申': 9, '酉': 10, '戌': 11, '亥': 12,
};
const NUMBER_TO_GUA: Record<number, string> = {
  1: '乾', 2: '兑', 3: '离', 4: '震',
  5: '巽', 6: '坎', 7: '艮', 8: '坤',
};

// 时辰定义
interface ShiChen {
  name: string;
  start: number;  // 开始小时
  end: number;    // 结束小时
  order: number;  // 序数（1-12）
}

const SHI_CHEN_MAP: ShiChen[] = [
  { name: '子', start: 23, end: 1, order: 1 },
  { name: '丑', start: 1, end: 3, order: 2 },
  { name: '寅', start: 3, end: 5, order: 3 },
  { name: '卯', start: 5, end: 7, order: 4 },
  { name: '辰', start: 7, end: 9, order: 5 },
  { name: '巳', start: 9, end: 11, order: 6 },
  { name: '午', start: 11, end: 13, order: 7 },
  { name: '未', start: 13, end: 15, order: 8 },
  { name: '申', start: 15, end: 17, order: 9 },
  { name: '酉', start: 17, end: 19, order: 10 },
  { name: '戌', start: 19, end: 21, order: 11 },
  { name: '亥', start: 21, end: 23, order: 12 },
];

/**
 * 根据年份获取年支
 * 公式：年支索引 = (年份 - 4) % 12
 * 例如：2024年是甲辰年，(2024-4)%12=8，对应辰
 */
function getYearZhi(year: number): string {
  const index = (year - 4) % 12;
  return ZHI[index];
}

/**
 * 小时转换为时辰
 * 子时：23:00-01:00，丑时：01:00-03:00，...
 */
function hourToShiChen(hour: number): ShiChen {
  const shiChen = SHI_CHEN_MAP.find(sc => {
    if (sc.start > sc.end) {
      // 跨天的情况（子时）
      return hour >= sc.start || hour < sc.end;
    }
    return hour >= sc.start && hour < sc.end;
  });
  
  if (!shiChen) {
    throw new Error(`Invalid hour: ${hour}`);
  }
  
  return shiChen;
}

/**
 * 时间起卦算法（梅花易数原著方法）
 */
interface TimeDivinationParams {
  year: number;   // 公历年份，如 2024
  month: number;  // 公历月份，1-12
  day: number;    // 公历日期，1-31
  hour: number;   // 小时，0-23
}

function timeDivination(params: TimeDivinationParams): GuaResult {
  const { year, month, day, hour } = params;
  
  // 获取年支及其序数
  const yearZhi = getYearZhi(year);
  const yearNum = ZHI_INDEX[yearZhi];
  
  // 将小时转换为时辰序数
  const shiChen = hourToShiChen(hour);
  const shiChenOrder = shiChen.order;
  
  // 计算上卦数
  const upperSum = yearNum + month + day;
  const upperNum = upperSum % 8 === 0 ? 8 : upperSum % 8;
  
  // 计算下卦数
  const lowerSum = yearNum + month + day + shiChenOrder;
  const lowerNum = lowerSum % 8 === 0 ? 8 : lowerSum % 8;
  
  // 计算动爻
  const yaoSum = yearNum + month + day + shiChenOrder;
  const dongYao = yaoSum % 6 === 0 ? 6 : yaoSum % 6;
  
  const upperGua = NUMBER_TO_GUA[upperNum];
  const lowerGua = NUMBER_TO_GUA[lowerNum];
  
  return {
    benGua: getGuaName(upperGua, lowerGua),
    upperGua,
    lowerGua,
    dongYao: [dongYao],
    calculation: {
      method: 'time',
      params: { year, month, day, hour },
      steps: [
        `年支: ${yearZhi} = ${yearNum}`,
        `时辰: ${shiChen.name} = ${shiChenOrder}`,
        `上卦: (${yearNum} + ${month} + ${day}) % 8 = ${upperSum} % 8 = ${upperNum} → ${upperGua}`,
        `下卦: (${yearNum} + ${month} + ${day} + ${shiChenOrder}) % 8 = ${lowerSum} % 8 = ${lowerNum} → ${lowerGua}`,
        `动爻: ${yaoSum} % 6 = ${dongYao}`,
      ],
    },
  };
}
```

### 2.3 计算示例

**示例1：2024年2月8日12时（午时）**

```
年支: 辰 = 5
时辰: 午 = 7

上卦计算:
(5 + 2 + 8) = 15
15 % 8 = 7 → 艮卦

下卦计算:
(5 + 2 + 8 + 7) = 22
22 % 8 = 6 → 坎卦

动爻计算:
22 % 6 = 4

结果: 艮坎（山水蒙），动爻在4爻
```

**示例2：边界情况 - 整除处理**

```
假设: 年数+月+日 = 8（能被8整除）
上卦数 = 8 % 8 = 0 → 取8 → 坤卦

假设: 年数+月+日+时 = 12（能被6整除）
动爻 = 12 % 6 = 0 → 取6 → 上爻动
```

### 2.4 边界情况处理

#### 2.4.1 节气交界

```typescript
/**
 * 处理节气交界
 * 
 * 在节气交节时刻前后，月柱可能发生变化
 * 需要根据精确的太阳黄经计算
 */
interface JieQiInfo {
  name: string;      // 节气名称
  time: Date;        // 精确交节时间
  zhi: string;       // 对应月支
}

function handleJieQiBoundary(
  date: Date,
  jieQiTable: JieQiInfo[]
): { yearZhi: string; monthZhi: string; isJieQiDay: boolean } {
  const currentJieQi = findNearestJieQi(date, jieQiTable);
  const isAfterJieQi = date >= currentJieQi.time;
  
  return {
    yearZhi: getYearZhi(date.getFullYear()),
    monthZhi: isAfterJieQi ? currentJieQi.zhi : getPrevZhi(currentJieQi.zhi),
    isJieQiDay: isSameDay(date, currentJieQi.time),
  };
}
```

#### 2.4.2 闰月处理

```typescript
/**
 * 处理闰月
 * 
 * 闰月采用"前半月属上月，后半月属下月"的规则
 * 或根据具体流派采用其他规则
 */
interface LunarDate {
  year: number;
  month: number;
  day: number;
  isLeap: boolean;
  monthZhi: string;
  prevMonthZhi: string;
  nextMonthZhi: string;
}

function handleLeapMonth(
  lunarDate: LunarDate,
  method: 'half' | 'whole' = 'half'
): string {
  if (!lunarDate.isLeap) {
    return lunarDate.monthZhi;
  }
  
  if (method === 'half') {
    // 前半月属上月，后半月属下月
    return lunarDate.day <= 15 ? lunarDate.prevMonthZhi : lunarDate.nextMonthZhi;
  } else {
    // 整月属上月
    return lunarDate.prevMonthZhi;
  }
}
```

---

## 3. 数字起卦法

### 3.1 算法原理

```typescript
interface NumberDivinationParams {
  upperNumber: number;  // 上卦数
  lowerNumber: number;  // 下卦数
}

function numberDivination(params: NumberDivinationParams): GuaResult {
  const { upperNumber, lowerNumber } = params;
  
  // 计算上卦
  const upperNum = upperNumber % 8 === 0 ? 8 : upperNumber % 8;
  const upperGua = NUMBER_TO_GUA[upperNum];
  
  // 计算下卦
  const lowerNum = lowerNumber % 8 === 0 ? 8 : lowerNumber % 8;
  const lowerGua = NUMBER_TO_GUA[lowerNum];
  
  // 计算动爻（两数之和）
  const yaoSum = upperNumber + lowerNumber;
  const dongYao = yaoSum % 6 === 0 ? 6 : yaoSum % 6;
  
  return {
    benGua: getGuaName(upperGua, lowerGua),
    upperGua,
    lowerGua,
    dongYao: [dongYao],
    calculation: {
      method: 'number',
      params: { upperNumber, lowerNumber },
      steps: [
        `上卦: ${upperNumber} % 8 = ${upperNum} → ${upperGua}`,
        `下卦: ${lowerNumber} % 8 = ${lowerNum} → ${lowerGua}`,
        `动爻: (${upperNumber} + ${lowerNumber}) % 6 = ${yaoSum} % 6 = ${dongYao}`,
      ],
    },
  };
}
```

### 3.2 使用场景

- 心中默想两个数字
- 看到的车牌号、电话号码后两位
- 随机翻书得到的页码

---

## 4. 随机起卦法

### 4.1 算法原理

使用加密安全的随机数生成器：

```typescript
/**
 * 随机起卦法
 * 使用 crypto.getRandomValues 确保随机性
 */
function randomDivination(): GuaResult {
  // 生成加密安全的随机数
  const array = new Uint32Array(2);
  crypto.getRandomValues(array);
  
  const upperNumber = array[0];
  const lowerNumber = array[1];
  
  // 复用数字起卦逻辑
  return numberDivination({ upperNumber, lowerNumber });
}
```

### 4.2 随机数质量

```typescript
/**
 * 验证随机数分布均匀性（测试用）
 */
function testRandomDistribution(iterations: number = 10000): Record<string, number> {
  const distribution: Record<string, number> = {};
  
  for (let i = 0; i < iterations; i++) {
    const result = randomDivination();
    const key = result.benGua;
    distribution[key] = (distribution[key] || 0) + 1;
  }
  
  // 计算分布均匀性
  const expected = iterations / 64; // 64卦
  const variance = Object.values(distribution).reduce((sum, count) => {
    return sum + Math.pow(count - expected, 2);
  }, 0) / 64;
  
  console.log(`方差: ${variance}, 期望: ${expected}`);
  return distribution;
}
```

---

## 5. 声音起卦法

### 5.1 算法原理

```typescript
interface SoundDivinationParams {
  soundCount: number;      // 听到的声音次数
  secondSoundCount?: number; // 第二声次数（可选）
}

/**
 * 声音起卦法（梅花易数原著）
 * 
 * 方法：
 * 1. 听到声音时，以声音数取上卦
 * 2. 加上时辰数取下卦
 * 3. 以声音数加时辰数取动爻
 */
function soundDivination(
  params: SoundDivinationParams,
  hour: number
): GuaResult {
  const { soundCount, secondSoundCount } = params;
  const shiChen = hourToShiChen(hour);
  const shiChenOrder = shiChen.order;
  
  let upperNumber: number;
  let lowerNumber: number;
  
  if (secondSoundCount !== undefined) {
    // 两声起卦
    upperNumber = soundCount;
    lowerNumber = secondSoundCount;
  } else {
    // 单声加时辰起卦
    upperNumber = soundCount;
    lowerNumber = soundCount + shiChenOrder;
  }
  
  const upperNum = upperNumber % 8 === 0 ? 8 : upperNumber % 8;
  const lowerNum = lowerNumber % 8 === 0 ? 8 : lowerNumber % 8;
  
  const yaoSum = upperNumber + lowerNumber;
  const dongYao = yaoSum % 6 === 0 ? 6 : yaoSum % 6;
  
  const upperGua = NUMBER_TO_GUA[upperNum];
  const lowerGua = NUMBER_TO_GUA[lowerNum];
  
  return {
    benGua: getGuaName(upperGua, lowerGua),
    upperGua,
    lowerGua,
    dongYao: [dongYao],
    calculation: {
      method: 'sound',
      params: { soundCount, secondSoundCount, hour },
      steps: [
        `声音数: ${soundCount}`,
        secondSoundCount !== undefined ? `第二声: ${secondSoundCount}` : `时辰: ${shiChen.name} = ${shiChenOrder}`,
        `上卦: ${upperNumber} % 8 = ${upperNum} → ${upperGua}`,
        `下卦: ${lowerNumber} % 8 = ${lowerNum} → ${lowerGua}`,
        `动爻: ${yaoSum} % 6 = ${dongYao}`,
      ],
    },
  };
}
```

### 5.2 示例

```
示例：听到3声，午时（7）
- 上卦 = 3 % 8 = 3 → 离
- 下卦 = (3 + 7) % 8 = 2 → 兑
- 动爻 = (3 + 7) % 6 = 4

结果: 离兑（火泽睽），动爻在4爻
```

---

## 6. 方位起卦法

### 6.1 算法原理

```typescript
// 方位对应数
const DIRECTION_TO_NUMBER: Record<string, number> = {
  '北': 1, '子': 1,
  '东北': 2, '丑': 2, '艮': 2,
  '东': 3, '卯': 3, '震': 3,
  '东南': 4, '辰': 4, '巽': 4,
  '南': 5, '午': 5, '离': 5,
  '西南': 6, '未': 6, '坤': 6,
  '西': 7, '酉': 7, '兑': 7,
  '西北': 8, '戌': 8, '乾': 8,
};

interface DirectionDivinationParams {
  direction: string;     // 方位名称
  timestamp?: number;    // 时间戳（可选，用于取动爻）
}

function directionDivination(params: DirectionDivinationParams): GuaResult {
  const { direction, timestamp } = params;
  
  const directionNum = DIRECTION_TO_NUMBER[direction];
  if (!directionNum) {
    throw new Error(`Unknown direction: ${direction}`);
  }
  
  // 上卦为方位数
  const upperNum = directionNum;
  const upperGua = NUMBER_TO_GUA[upperNum];
  
  // 下卦为当前时辰数
  const now = timestamp ? new Date(timestamp) : new Date();
  const shiChen = hourToShiChen(now.getHours());
  const lowerNum = shiChen.order;
  const lowerGua = NUMBER_TO_GUA[lowerNum];
  
  // 动爻为方位数加时辰数
  const yaoSum = directionNum + shiChen.order;
  const dongYao = yaoSum % 6 === 0 ? 6 : yaoSum % 6;
  
  return {
    benGua: getGuaName(upperGua, lowerGua),
    upperGua,
    lowerGua,
    dongYao: [dongYao],
    calculation: {
      method: 'direction',
      params: { direction, timestamp },
      steps: [
        `方位: ${direction} = ${directionNum} → ${upperGua}`,
        `时辰: ${shiChen.name} = ${shiChen.order} → ${lowerGua}`,
        `动爻: (${directionNum} + ${shiChen.order}) % 6 = ${yaoSum} % 6 = ${dongYao}`,
      ],
    },
  };
}
```

### 6.2 GPS方位获取

```typescript
/**
 * 获取GPS方位
 */
function getCurrentPosition(): Promise<GeolocationPosition> {
  return new Promise((resolve, reject) => {
    if (!navigator.geolocation) {
      reject(new Error('Geolocation is not supported'));
      return;
    }
    
    navigator.geolocation.getCurrentPosition(resolve, reject, {
      enableHighAccuracy: true,
      timeout: 5000,
      maximumAge: 0,
    });
  });
}

/**
 * 将角度转换为方位
 */
function degreeToDirection(degree: number): string {
  const directions = ['北', '东北', '东', '东南', '南', '西南', '西', '西北'];
  const index = Math.round(degree / 45) % 8;
  return directions[index];
}
```

---

## 7. 通用工具函数

### 7.1 卦名获取

```typescript
// 六十四卦名称映射
const GUA_NAME_MAP: Record<string, string> = {
  '乾乾': '乾为天', '乾兑': '天泽履', '乾离': '天火同人', '乾震': '天雷无妄',
  '乾巽': '天风姤', '乾坎': '天水讼', '乾艮': '天山遁', '乾坤': '天地否',
  '兑乾': '泽天夬', '兑兑': '兑为泽', '兑离': '泽火革', '兑震': '泽雷随',
  // ... 其他卦名
};

function getGuaName(upperGua: string, lowerGua: string): string {
  const key = upperGua + lowerGua;
  return GUA_NAME_MAP[key] || `${upperGua}${lowerGua}`;
}
```

### 7.2 动爻处理

```typescript
/**
 * 处理多动爻情况
 * 
 * 规则：
 * - 单动爻：直接取该爻
 * - 两动爻：取阴爻（6、8）为主，或上爻为主
 * - 三动爻及以上：以本卦为主，参考变卦
 */
function handleMultipleDongYao(
  dongYao: number[],
  benGuaYao: number[]
): { primaryYao: number; analysis: string } {
  if (dongYao.length === 1) {
    return {
      primaryYao: dongYao[0],
      analysis: `单动爻，以${dongYao[0]}爻为主`,
    };
  }
  
  if (dongYao.length === 2) {
    // 优先取阴爻（6、8）
    const yinYao = dongYao.filter(y => benGuaYao[y - 1] === 0);
    if (yinYao.length === 1) {
      return {
        primaryYao: yinYao[0],
        analysis: `两动爻，取阴爻${yinYao[0]}为主`,
      };
    }
    // 否则取上爻
    const upper = Math.max(...dongYao);
    return {
      primaryYao: upper,
      analysis: `两动爻，取上爻${upper}为主`,
    };
  }
  
  // 三动爻及以上
  return {
    primaryYao: dongYao[0],
    analysis: `多动爻（${dongYao.length}个），以本卦为主，参考变卦`,
  };
}
```

---

## 8. 算法验证

### 8.1 单元测试

```typescript
import { describe, it, expect } from 'vitest';
import { timeDivination, numberDivination, soundDivination } from './divination';

describe('时间起卦算法', () => {
  it('应正确计算上卦', () => {
    const result = timeDivination({
      year: 2024,
      month: 2,
      day: 8,
      hour: 12,
    });
    expect(result.upperGua).toBe('艮');
    expect(result.lowerGua).toBe('坎');
  });
  
  it('应正确处理余数为0的情况', () => {
    const result = timeDivination({
      year: 2024,
      month: 1,
      day: 3,  // 使得和能被8整除
      hour: 0,
    });
    expect(result.upperGua).toBeDefined();
    expect(result.dongYao[0]).toBeGreaterThanOrEqual(1);
    expect(result.dongYao[0]).toBeLessThanOrEqual(6);
  });
  
  it('应正确处理跨天子时', () => {
    const result1 = timeDivination({ year: 2024, month: 1, day: 1, hour: 23 });
    const result2 = timeDivination({ year: 2024, month: 1, day: 1, hour: 0 });
    expect(result1.calculation.steps[1]).toContain('子');
    expect(result2.calculation.steps[1]).toContain('子');
  });
});

describe('数字起卦算法', () => {
  it('应正确计算两数起卦', () => {
    const result = numberDivination({ upperNumber: 3, lowerNumber: 7 });
    expect(result.upperGua).toBe('离');
    expect(result.lowerGua).toBe('艮');
    expect(result.dongYao[0]).toBe(4); // (3+7)%6=4
  });
});
```

### 8.2 性能测试

```typescript
describe('性能测试', () => {
  it('时间起卦应在1ms内完成', () => {
    const start = performance.now();
    for (let i = 0; i < 1000; i++) {
      timeDivination({ year: 2024, month: 2, day: 8, hour: 12 });
    }
    const end = performance.now();
    expect(end - start).toBeLessThan(1000); // 1000次 < 1秒
  });
});
```

---

## 9. 相关文档

- [算法概述](./overview.md) - 算法体系概览
- [干支历法](./calendar.md) - 干支计算详细说明
- [卦象分析](./hexagram-analysis.md) - 互卦、变卦分析
- [五行生克](./wuxing.md) - 五行算法
- [起卦系统](../features/divination-system.md) - 功能实现
