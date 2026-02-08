# 卦象分析算法

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [算法概述](./overview.md), [起卦算法](./divination.md), [五行生克](./wuxing.md)

---

## 1. 卦象基础

### 1.1 八卦定义

| 卦名 | 符号 | 自然 | 属性 | 五行 | 数 |
|------|------|------|------|------|-----|
| 乾 ☰ | 三阳爻 | 天 | 刚健 | 金 | 1 |
| 兑 ☱ | 上缺 | 泽 | 喜悦 | 金 | 2 |
| 离 ☲ | 中虚 | 火 | 光明 | 火 | 3 |
| 震 ☳ | 仰盂 | 雷 | 震动 | 木 | 4 |
| 巽 ☴ | 下断 | 风 | 入顺 | 木 | 5 |
| 坎 ☵ | 中满 | 水 | 险陷 | 水 | 6 |
| 艮 ☶ | 覆碗 | 山 | 止静 | 土 | 7 |
| 坤 ☷ | 六断 | 地 | 柔顺 | 土 | 8 |

### 1.2 六十四卦结构

```typescript
// 六爻结构（从下往上）
interface Hexagram {
  name: string;           // 卦名
  upperTrigram: string;   // 上卦（外卦）
  lowerTrigram: string;   // 下卦（内卦）
  yao: number[];          // 六爻数组 [初爻, 二爻, ..., 上爻]
                          // 1 = 阳爻, 0 = 阴爻
}

// 示例：乾卦
const qianGua: Hexagram = {
  name: '乾为天',
  upperTrigram: '乾',
  lowerTrigram: '乾',
  yao: [1, 1, 1, 1, 1, 1],  // 六阳爻
};

// 示例：坤卦
const kunGua: Hexagram = {
  name: '坤为地',
  upperTrigram: '坤',
  lowerTrigram: '坤',
  yao: [0, 0, 0, 0, 0, 0],  // 六阴爻
};
```

---

## 2. 变卦算法

### 2.1 动爻与变卦

动爻是卦象变化的关键，动爻所在位置阴阳互换即得变卦。

```typescript
/**
 * 计算变卦
 * 
 * 规则：动爻位置阴阳互换
 * 阳爻(1)变阴爻(0)，阴爻(0)变阳爻(1)
 * 
 * @param benGuaYao 本卦六爻
 * @param dongYao 动爻位置数组（1-6）
 * @returns 变卦六爻
 */
function calculateBianGua(
  benGuaYao: number[],
  dongYao: number[]
): number[] {
  // 复制本卦
  const bianGuaYao = [...benGuaYao];
  
  // 动爻位置阴阳互换
  for (const yao of dongYao) {
    const index = yao - 1;  // 转换为数组索引
    bianGuaYao[index] = benGuaYao[index] === 1 ? 0 : 1;
  }
  
  return bianGuaYao;
}

// 示例
const benGuaYao = [1, 1, 1, 0, 0, 0];  // 泰卦
const dongYao = [3, 6];                 // 三爻、上爻动
const bianGuaYao = calculateBianGua(benGuaYao, dongYao);
// 结果: [1, 1, 0, 0, 0, 1]  // 临卦
```

### 2.2 变卦卦名获取

```typescript
// 八卦到数字的映射
const TRIGRAM_TO_NUMBER: Record<string, number> = {
  '乾': 1, '兑': 2, '离': 3, '震': 4,
  '巽': 5, '坎': 6, '艮': 7, '坤': 8,
};

// 数字到八卦的映射
const NUMBER_TO_TRIGRAM: Record<number, string> = {
  1: '乾', 2: '兑', 3: '离', 4: '震',
  5: '巽', 6: '坎', 7: '艮', 8: '坤',
};

/**
 * 从六爻获取上下卦
 */
function getTrigramsFromYao(yao: number[]): { upper: string; lower: string } {
  // 下卦：初、二、三爻
  const lowerYao = yao.slice(0, 3);
  const lowerNum = yaoToNumber(lowerYao);
  
  // 上卦：四、五、上爻
  const upperYao = yao.slice(3, 6);
  const upperNum = yaoToNumber(upperYao);
  
  return {
    upper: NUMBER_TO_TRIGRAM[upperNum],
    lower: NUMBER_TO_TRIGRAM[lowerNum],
  };
}

/**
 * 三爻转换为数字
 */
function yaoToNumber(yao: number[]): number {
  // 二进制转十进制，阳爻为1，阴爻为0
  // 注意：爻的顺序是从下往上，但计算时高位在前
  const binary = yao[2] * 4 + yao[1] * 2 + yao[0];
  // 映射到1-8
  return binary + 1;
}

// 六十四卦名称映射
const HEXAGRAM_NAME_MAP: Record<string, string> = {
  '乾乾': '乾为天', '乾兑': '天泽履', '乾离': '天火同人', '乾震': '天雷无妄',
  '乾巽': '天风姤', '乾坎': '天水讼', '乾艮': '天山遁', '乾坤': '天地否',
  '兑乾': '泽天夬', '兑兑': '兑为泽', '兑离': '泽火革', '兑震': '泽雷随',
  '兑巽': '泽风大过', '兑坎': '泽水困', '兑艮': '泽山咸', '兑坤': '泽地萃',
  '离乾': '火天大有', '离兑': '火泽睽', '离离': '离为火', '离震': '火雷噬嗑',
  '离巽': '火风鼎', '离坎': '火水未济', '离艮': '火山旅', '离坤': '火地晋',
  '震乾': '雷天大壮', '震兑': '雷泽归妹', '震离': '雷火丰', '震震': '震为雷',
  '震巽': '雷风恒', '震坎': '雷水解', '震艮': '雷山小过', '震坤': '雷地豫',
  '巽乾': '风天小畜', '巽兑': '风泽中孚', '巽离': '风火家人', '巽震': '风雷益',
  '巽巽': '巽为风', '巽坎': '风水涣', '巽艮': '风山渐', '巽坤': '风地观',
  '坎乾': '水天需', '坎兑': '水泽节', '坎离': '水火既济', '坎震': '水雷屯',
  '坎巽': '水风井', '坎坎': '坎为水', '坎艮': '水山蹇', '坎坤': '水地比',
  '艮乾': '山天大畜', '艮兑': '山泽损', '艮离': '山火贲', '艮震': '山雷颐',
  '艮巽': '山风蛊', '艮坎': '山水蒙', '艮艮': '艮为山', '艮坤': '山地剥',
  '坤乾': '地天泰', '坤兑': '地泽临', '坤离': '地火明夷', '坤震': '地雷复',
  '坤巽': '地风升', '坤坎': '地水师', '坤艮': '地山谦', '坤坤': '坤为地',
};

/**
 * 获取卦名
 */
function getHexagramName(upperTrigram: string, lowerTrigram: string): string {
  const key = upperTrigram + lowerTrigram;
  return HEXAGRAM_NAME_MAP[key] || `${upperTrigram}${lowerTrigram}`;
}
```

---

## 3. 互卦算法

### 3.1 互卦原理

互卦是从本卦中抽取特定爻位重新组合而成：
- **下互卦**: 二、三、四爻
- **上互卦**: 三、四、五爻

```typescript
/**
 * 计算互卦
 * 
 * 规则：
 * - 下互卦：取本卦的二、三、四爻
 * - 上互卦：取本卦的三、四、五爻
 * 
 * @param benGuaYao 本卦六爻
 * @returns 互卦六爻
 */
function calculateHuGua(benGuaYao: number[]): number[] {
  // 二、三、四爻组成下互卦
  const lowerHu = [benGuaYao[1], benGuaYao[2], benGuaYao[3]];
  
  // 三、四、五爻组成上互卦
  const upperHu = [benGuaYao[2], benGuaYao[3], benGuaYao[4]];
  
  // 组合成互卦六爻
  return [...lowerHu, ...upperHu];
}

// 示例
const benGuaYao = [1, 0, 0, 1, 0, 1];  // 屯卦
const huGuaYao = calculateHuGua(benGuaYao);
// 结果: [0, 0, 1, 0, 1, 0]  // 剥卦
```

---

## 4. 体用分析

### 4.1 体用确定

体用是梅花易数断卦的核心概念：
- **体卦**: 代表求测者、主体
- **用卦**: 代表所测之事、客体

```typescript
/**
 * 确定体用关系
 * 
 * 规则：
 * - 无动爻之卦为体
 * - 有动爻之卦为用
 * - 上卦动：上卦为用，下卦为体
 * - 下卦动：下卦为用，上卦为体
 * - 上下都动：以动爻多的为用，或按具体规则
 * 
 * @param upperTrigram 上卦
 * @param lowerTrigram 下卦
 * @param dongYao 动爻位置
 * @returns 体用关系
 */
function determineTiYong(
  upperTrigram: string,
  lowerTrigram: string,
  dongYao: number[]
): { ti: string; yong: string; tiPosition: 'upper' | 'lower' } {
  // 判断动爻在上卦还是下卦
  const upperDong = dongYao.filter(y => y >= 4).length;  // 四、五、上爻
  const lowerDong = dongYao.filter(y => y <= 3).length;  // 初、二、三爻
  
  if (upperDong > 0 && lowerDong === 0) {
    // 只有上卦动，上卦为用，下卦为体
    return { ti: lowerTrigram, yong: upperTrigram, tiPosition: 'lower' };
  } else if (lowerDong > 0 && upperDong === 0) {
    // 只有下卦动，下卦为用，上卦为体
    return { ti: upperTrigram, yong: lowerTrigram, tiPosition: 'upper' };
  } else if (upperDong > lowerDong) {
    // 上卦动爻多，上卦为用
    return { ti: lowerTrigram, yong: upperTrigram, tiPosition: 'lower' };
  } else if (lowerDong > upperDong) {
    // 下卦动爻多，下卦为用
    return { ti: upperTrigram, yong: lowerTrigram, tiPosition: 'upper' };
  } else {
    // 动爻相等，默认上体下用
    return { ti: upperTrigram, yong: lowerTrigram, tiPosition: 'upper' };
  }
}
```

### 4.2 体用生克分析

```typescript
// 五行属性
const TRIGRAM_WUXING: Record<string, string> = {
  '乾': '金', '兑': '金',
  '离': '火',
  '震': '木', '巽': '木',
  '坎': '水',
  '艮': '土', '坤': '土',
};

// 生克关系
const WUXING_SHENG_KE: Record<string, { sheng: string; ke: string; beiSheng: string; beiKe: string }> = {
  '金': { sheng: '水', ke: '木', beiSheng: '土', beiKe: '火' },
  '木': { sheng: '火', ke: '土', beiSheng: '水', beiKe: '金' },
  '水': { sheng: '木', ke: '火', beiSheng: '金', beiKe: '土' },
  '火': { sheng: '土', ke: '金', beiSheng: '木', beiKe: '水' },
  '土': { sheng: '金', ke: '水', beiSheng: '火', beiKe: '木' },
};

/**
 * 分析体用生克关系
 */
function analyzeTiYongShengKe(
  ti: string,
  yong: string
): { relation: string; description: string; auspicious: boolean } {
  const tiWuxing = TRIGRAM_WUXING[ti];
  const yongWuxing = TRIGRAM_WUXING[yong];
  
  const relation = WUXING_SHENG_KE[tiWuxing];
  
  if (relation.sheng === yongWuxing) {
    return {
      relation: '体生用',
      description: `${ti}(${tiWuxing})生${yong}(${yongWuxing})，泄气之象，事难成`,
      auspicious: false,
    };
  } else if (relation.ke === yongWuxing) {
    return {
      relation: '体克用',
      description: `${ti}(${tiWuxing})克${yong}(${yongWuxing})，我克者为我所制，事可成`,
      auspicious: true,
    };
  } else if (relation.beiSheng === yongWuxing) {
    return {
      relation: '用生体',
      description: `${yong}(${yongWuxing})生${ti}(${tiWuxing})，进气之象，事易成`,
      auspicious: true,
    };
  } else if (relation.beiKe === yongWuxing) {
    return {
      relation: '用克体',
      description: `${yong}(${yongWuxing})克${ti}(${tiWuxing})，受制之象，事不成`,
      auspicious: false,
    };
  } else {
    return {
      relation: '比和',
      description: `${ti}与${yong}同为${tiWuxing}，比和之象，事顺遂`,
      auspicious: true,
    };
  }
}
```

---

## 5. 综合分析

### 5.1 完整分析流程

```typescript
interface HexagramAnalysis {
  // 本卦
  benGua: {
    name: string;
    upperTrigram: string;
    lowerTrigram: string;
    yao: number[];
  };
  
  // 变卦
  bianGua: {
    name: string;
    upperTrigram: string;
    lowerTrigram: string;
    yao: number[];
  };
  
  // 互卦
  huGua: {
    name: string;
    upperTrigram: string;
    lowerTrigram: string;
    yao: number[];
  };
  
  // 体用
  tiYong: {
    ti: string;
    yong: string;
    tiPosition: 'upper' | 'lower';
    relation: string;
    description: string;
    auspicious: boolean;
  };
  
  // 动爻
  dongYao: number[];
}

/**
 * 完整卦象分析
 */
function analyzeHexagram(
  upperTrigram: string,
  lowerTrigram: string,
  dongYao: number[]
): HexagramAnalysis {
  // 获取本卦六爻
  const benGuaYao = [
    ...trigramToYao(lowerTrigram),
    ...trigramToYao(upperTrigram),
  ];
  
  // 计算变卦
  const bianGuaYao = calculateBianGua(benGuaYao, dongYao);
  const bianTrigrams = getTrigramsFromYao(bianGuaYao);
  
  // 计算互卦
  const huGuaYao = calculateHuGua(benGuaYao);
  const huTrigrams = getTrigramsFromYao(huGuaYao);
  
  // 确定体用
  const tiYong = determineTiYong(upperTrigram, lowerTrigram, dongYao);
  const tiYongAnalysis = analyzeTiYongShengKe(tiYong.ti, tiYong.yong);
  
  return {
    benGua: {
      name: getHexagramName(upperTrigram, lowerTrigram),
      upperTrigram,
      lowerTrigram,
      yao: benGuaYao,
    },
    bianGua: {
      name: getHexagramName(bianTrigrams.upper, bianTrigrams.lower),
      upperTrigram: bianTrigrams.upper,
      lowerTrigram: bianTrigrams.lower,
      yao: bianGuaYao,
    },
    huGua: {
      name: getHexagramName(huTrigrams.upper, huTrigrams.lower),
      upperTrigram: huTrigrams.upper,
      lowerTrigram: huTrigrams.lower,
      yao: huGuaYao,
    },
    tiYong: {
      ...tiYong,
      ...tiYongAnalysis,
    },
    dongYao,
  };
}

/**
 * 八卦转换为三爻数组
 */
function trigramToYao(trigram: string): number[] {
  const trigramYao: Record<string, number[]> = {
    '乾': [1, 1, 1],
    '兑': [1, 1, 0],
    '离': [1, 0, 1],
    '震': [1, 0, 0],
    '巽': [0, 1, 1],
    '坎': [0, 1, 0],
    '艮': [0, 0, 1],
    '坤': [0, 0, 0],
  };
  return trigramYao[trigram];
}
```

---

## 6. 相关文档

- [算法概述](./overview.md) - 算法体系概览
- [起卦算法](./divination.md) - 起卦方法详细说明
- [五行生克](./wuxing.md) - 五行算法
- [辅助工具](../features/tools.md) - 万年历功能实现
