# 五行生克算法

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [算法概述](./overview.md), [卦象分析](./hexagram-analysis.md), [起卦算法](./divination.md)

---

## 1. 五行基础

### 1.1 五行属性

| 五行 | 特性 | 方位 | 季节 | 天干 | 地支 |
|------|------|------|------|------|------|
| 木 | 生发、条达 | 东 | 春 | 甲、乙 | 寅、卯 |
| 火 | 炎热、向上 | 南 | 夏 | 丙、丁 | 巳、午 |
| 土 | 长养、化育 | 中 | 长夏 | 戊、己 | 辰、戌、丑、未 |
| 金 | 清静、收杀 | 西 | 秋 | 庚、辛 | 申、酉 |
| 水 | 寒冷、向下 | 北 | 冬 | 壬、癸 | 亥、子 |

### 1.2 数据定义

```typescript
// 五行类型
const WUXING = ['木', '火', '土', '金', '水'] as const;
type WuXing = typeof WUXING[number];

// 天干五行
const GAN_WUXING: Record<string, WuXing> = {
  '甲': '木', '乙': '木',
  '丙': '火', '丁': '火',
  '戊': '土', '己': '土',
  '庚': '金', '辛': '金',
  '壬': '水', '癸': '水',
};

// 地支五行
const ZHI_WUXING: Record<string, WuXing> = {
  '寅': '木', '卯': '木',
  '巳': '火', '午': '火',
  '辰': '土', '戌': '土', '丑': '土', '未': '土',
  '申': '金', '酉': '金',
  '亥': '水', '子': '水',
};

// 八卦五行
const GUA_WUXING: Record<string, WuXing> = {
  '震': '木', '巽': '木',
  '离': '火',
  '艮': '土', '坤': '土',
  '乾': '金', '兑': '金',
  '坎': '水',
};
```

---

## 2. 生克关系

### 2.1 相生关系

```
木 → 火 → 土 → 金 → 水 → 木
```

```typescript
// 相生关系映射
const WUXING_SHENG: Record<WuXing, WuXing> = {
  '木': '火',
  '火': '土',
  '土': '金',
  '金': '水',
  '水': '木',
};

// 被生关系（反向）
const WUXING_BEI_SHENG: Record<WuXing, WuXing> = {
  '木': '水',
  '火': '木',
  '土': '火',
  '金': '土',
  '水': '金',
};

/**
 * 判断五行相生关系
 * @param from 生方
 * @param to 被生方
 * @returns 是否相生
 */
function isSheng(from: WuXing, to: WuXing): boolean {
  return WUXING_SHENG[from] === to;
}

/**
 * 获取所生五行
 * @param wuxing 五行
 * @returns 所生五行
 */
function getSheng(wuxing: WuXing): WuXing {
  return WUXING_SHENG[wuxing];
}

/**
 * 获取生我五行
 * @param wuxing 五行
 * @returns 生我五行
 */
function getBeiSheng(wuxing: WuXing): WuXing {
  return WUXING_BEI_SHENG[wuxing];
}
```

### 2.2 相克关系

```
木 → 土 → 水 → 火 → 金 → 木
```

```typescript
// 相克关系映射
const WUXING_KE: Record<WuXing, WuXing> = {
  '木': '土',
  '土': '水',
  '水': '火',
  '火': '金',
  '金': '木',
};

// 被克关系（反向）
const WUXING_BEI_KE: Record<WuXing, WuXing> = {
  '木': '金',
  '土': '木',
  '水': '土',
  '火': '水',
  '金': '火',
};

/**
 * 判断五行相克关系
 * @param from 克方
 * @param to 被克方
 * @returns 是否相克
 */
function isKe(from: WuXing, to: WuXing): boolean {
  return WUXING_KE[from] === to;
}

/**
 * 获取所克五行
 * @param wuxing 五行
 * @returns 所克五行
 */
function getKe(wuxing: WuXing): WuXing {
  return WUXING_KE[wuxing];
}

/**
 * 获取克我五行
 * @param wuxing 五行
 * @returns 克我五行
 */
function getBeiKe(wuxing: WuXing): WuXing {
  return WUXING_BEI_KE[wuxing];
}
```

### 2.3 完整关系查询

```typescript
interface WuXingRelation {
  sheng: WuXing;      // 我生
  beiSheng: WuXing;   // 生我
  ke: WuXing;         // 我克
  beiKe: WuXing;      // 克我
}

/**
 * 获取五行的完整关系
 * @param wuxing 五行
 * @returns 完整关系
 */
function getWuXingRelation(wuxing: WuXing): WuXingRelation {
  return {
    sheng: WUXING_SHENG[wuxing],
    beiSheng: WUXING_BEI_SHENG[wuxing],
    ke: WUXING_KE[wuxing],
    beiKe: WUXING_BEI_KE[wuxing],
  };
}

/**
 * 判断两个五行的关系
 * @param a 五行A
 * @param b 五行B
 * @returns 关系描述
 */
function getRelationBetween(a: WuXing, b: WuXing): string {
  if (isSheng(a, b)) return `${a}生${b}`;
  if (isSheng(b, a)) return `${b}生${a}`;
  if (isKe(a, b)) return `${a}克${b}`;
  if (isKe(b, a)) return `${b}克${a}`;
  return `${a}与${b}比和`;
}
```

---

## 3. 旺衰分析

### 3.1 旺相休囚死

五行在不同季节有不同的状态：

| 季节 | 旺 | 相 | 休 | 囚 | 死 |
|------|-----|-----|-----|-----|-----|
| 春 | 木 | 火 | 水 | 金 | 土 |
| 夏 | 火 | 土 | 木 | 水 | 金 |
| 长夏 | 土 | 金 | 火 | 木 | 水 |
| 秋 | 金 | 水 | 土 | 火 | 木 |
| 冬 | 水 | 木 | 金 | 土 | 火 |

```typescript
// 季节五行状态
const SEASON_WUXING_STATE: Record<string, Record<WuXing, string>> = {
  '春': { '木': '旺', '火': '相', '水': '休', '金': '囚', '土': '死' },
  '夏': { '火': '旺', '土': '相', '木': '休', '水': '囚', '金': '死' },
  '长夏': { '土': '旺', '金': '相', '火': '休', '木': '囚', '水': '死' },
  '秋': { '金': '旺', '水': '相', '土': '休', '火': '囚', '木': '死' },
  '冬': { '水': '旺', '木': '相', '金': '休', '土': '囚', '火': '死' },
};

// 状态权重
const STATE_WEIGHT: Record<string, number> = {
  '旺': 5,
  '相': 4,
  '休': 3,
  '囚': 2,
  '死': 1,
};

/**
 * 获取五行在指定季节的状态
 * @param wuxing 五行
 * @param season 季节
 * @returns 状态
 */
function getWuXingState(wuxing: WuXing, season: string): string {
  return SEASON_WUXING_STATE[season]?.[wuxing] || '平';
}

/**
 * 获取状态权重
 * @param state 状态
 * @returns 权重值
 */
function getStateWeight(state: string): number {
  return STATE_WEIGHT[state] || 3;
}
```

### 3.2 月令旺衰

```typescript
// 月份到季节的映射
const MONTH_TO_SEASON: Record<number, string> = {
  1: '冬', 2: '春', 3: '春',
  4: '春', 5: '夏', 6: '夏',
  7: '夏', 8: '长夏', 9: '秋',
  10: '秋', 11: '秋', 12: '冬',
};

/**
 * 根据月份获取五行旺衰
 * @param wuxing 五行
 * @param month 月份（1-12）
 * @returns 旺衰状态
 */
function getWuXingStateByMonth(wuxing: WuXing, month: number): string {
  const season = MONTH_TO_SEASON[month];
  return getWuXingState(wuxing, season);
}
```

---

## 4. 综合应用

### 4.1 体用生克分析

```typescript
interface TiYongAnalysis {
  relation: string;
  description: string;
  auspicious: boolean;
  strength: number;
}

/**
 * 分析体用生克关系
 * @param ti 体卦五行
 * @param yong 用卦五行
 * @param month 当前月份（用于判断旺衰）
 * @returns 分析结果
 */
function analyzeTiYong(
  ti: WuXing,
  yong: WuXing,
  month?: number
): TiYongAnalysis {
  // 基础关系
  let relation: string;
  let description: string;
  let auspicious: boolean;
  
  if (isSheng(ti, yong)) {
    relation = '体生用';
    description = '体生用，泄气之象，事难成，有损耗';
    auspicious = false;
  } else if (isKe(ti, yong)) {
    relation = '体克用';
    description = '体克用，我克者为我所制，事可成，但费力';
    auspicious = true;
  } else if (isSheng(yong, ti)) {
    relation = '用生体';
    description = '用生体，进气之象，事易成，有收获';
    auspicious = true;
  } else if (isKe(yong, ti)) {
    relation = '用克体';
    description = '用克体，受制之象，事不成，有损害';
    auspicious = false;
  } else {
    relation = '比和';
    description = '体用比和，事顺遂，多吉';
    auspicious = true;
  }
  
  // 计算力量对比
  let strength = 3; // 基础值
  
  if (month) {
    const tiState = getWuXingStateByMonth(ti, month);
    const yongState = getWuXingStateByMonth(yong, month);
    
    const tiWeight = getStateWeight(tiState);
    const yongWeight = getStateWeight(yongState);
    
    // 力量对比影响吉凶程度
    strength = tiWeight - yongWeight + 3;
  }
  
  return {
    relation,
    description,
    auspicious,
    strength: Math.max(1, Math.min(5, strength)),
  };
}
```

### 4.2 多五行关系分析

```typescript
/**
 * 分析多个五行之间的关系
 * @param wuxingList 五行列表
 * @returns 关系矩阵
 */
function analyzeWuXingRelations(wuxingList: WuXing[]): {
  relations: Array<{ from: WuXing; to: WuXing; relation: string }>;
  summary: string;
} {
  const relations: Array<{ from: WuXing; to: WuXing; relation: string }> = [];
  
  for (let i = 0; i < wuxingList.length; i++) {
    for (let j = i + 1; j < wuxingList.length; j++) {
      const from = wuxingList[i];
      const to = wuxingList[j];
      
      relations.push({
        from,
        to,
        relation: getRelationBetween(from, to),
      });
    }
  }
  
  // 统计生克数量
  const shengCount = relations.filter(r => r.relation.includes('生')).length;
  const keCount = relations.filter(r => r.relation.includes('克')).length;
  
  let summary: string;
  if (shengCount > keCount) {
    summary = `生多克少(${shengCount}生${keCount}克)，气场和谐`;
  } else if (keCount > shengCount) {
    summary = `克多生少(${shengCount}生${keCount}克)，气场冲突`;
  } else {
    summary = `生克平衡(${shengCount}生${keCount}克)，气场平稳`;
  }
  
  return { relations, summary };
}
```

---

## 5. 相关文档

- [算法概述](./overview.md) - 算法体系概览
- [卦象分析](./hexagram-analysis.md) - 卦象分析方法
- [起卦算法](./divination.md) - 起卦算法详细说明
- [干支历法](./calendar.md) - 干支计算
