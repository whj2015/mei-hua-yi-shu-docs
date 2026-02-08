# 社区模块

> **更新状态**: ✅ 已同步  
> **最后更新**: 2026-02-08  
> **影响文档**: [社区接口](../api/community.md), [数据库设计](../database/schema.md)

---

## 1. 功能概述

### 1.1 功能目标

构建易学爱好者交流社区，支持讨论发布、回复互动、案例分享等功能。

### 1.2 功能特性

| 特性 | 说明 |
|------|------|
| **讨论发布** | 发布占卜案例、学习心得等 |
| **回复互动** | 支持嵌套回复，形成讨论串 |
| **点赞功能** | 对讨论和回复点赞 |
| **内容审核** | 敏感词过滤，违规内容处理 |
| **置顶功能** | 重要讨论置顶展示 |
| **关联记录** | 讨论可关联占卜/解梦记录 |

---

## 2. 数据模型

### 2.1 讨论数据结构

```typescript
// 讨论类型
type DiscussionType = 'question' | 'analysis' | 'discussion';

// 讨论状态
type DiscussionStatus = 'active' | 'hidden' | 'deleted';

// 讨论
interface Discussion {
  id: string;
  authorId: string;
  author: User;              // 作者信息
  
  type: DiscussionType;      // 讨论类型
  title: string;             // 标题
  content: string;           // 内容
  
  // 关联记录
  recordRef?: string;        // 关联记录ID
  recordType?: 'hexagram' | 'dream';  // 记录类型
  
  // 统计数据
  repliesCount: number;
  viewsCount: number;
  likesCount: number;
  
  // 状态
  isPinned: boolean;
  isLocked: boolean;
  status: DiscussionStatus;
  
  // 时间戳
  createdAt: string;
  updatedAt: string;
}

// 回复
interface Reply {
  id: string;
  discussionId: string;
  authorId: string;
  author: User;
  
  content: string;
  parentId?: string;         // 父回复ID（支持嵌套）
  
  likesCount: number;
  status: DiscussionStatus;
  
  createdAt: string;
  updatedAt: string;
}
```

### 2.2 讨论类型说明

| 类型 | 说明 | 示例 |
|------|------|------|
| **question** | 提问求助 | "这个卦怎么解？" |
| **analysis** | 案例分析 | "分享一个有趣的案例" |
| **discussion** | 一般讨论 | "关于体用的理解" |

---

## 3. 界面设计

### 3.1 讨论列表页

```
┌─────────────────────────────────────┐
│  社区讨论              [发布 ▼]     │
├─────────────────────────────────────┤
│                                     │
│  [全部] [提问] [案例] [讨论]        │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 📌 置顶：梅花易数学习指南    │   │
│  │ 讨论 · 100浏览 · 20回复     │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ ❓ 问事业，得乾卦怎么解？    │   │
│  │ 提问 · 50浏览 · 8回复       │   │
│  │ 👤 张三 · 2小时前           │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 📊 分享一个应验的案例        │   │
│  │ 案例 · 200浏览 · 15回复     │   │
│  │ 👤 李四 · 5小时前           │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

### 3.2 讨论详情页

```
┌─────────────────────────────────────┐
│  < 返回      讨论详情               │
├─────────────────────────────────────┤
│                                     │
│  问事业，得乾卦怎么解？              │
│  👤 张三 · 2小时前 · 50浏览         │
│                                     │
│  今天占问事业发展，得乾卦...         │
│  请各位老师指点。                    │
│                                     │
│  [关联记录：乾为天 - 2024-02-08]    │
│                                     │
│  👍 5  💬 8                         │
│                                     │
│  ─────────────────────────────     │
│                                     │
│  回复 (8)                           │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 👤 李四                      │   │
│  │ 乾卦为刚健之象，事业...       │   │
│  │ 👍 3 · 1小时前               │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 👤 王五                      │   │
│  │ └─ 回复李四：说得对...       │   │
│  │ 👍 1 · 30分钟前              │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │ 输入回复...         [发送]  │   │
│  └─────────────────────────────┘   │
│                                     │
└─────────────────────────────────────┘
```

---

## 4. 核心组件

### 4.1 讨论列表组件

```typescript
// components/DiscussionList.tsx
import { useState } from 'react';
import { useInfiniteQuery } from '@tanstack/react-query';
import { DiscussionCard } from './DiscussionCard';
import { communityApi } from '@/services/community';

const TABS = [
  { id: 'all', name: '全部' },
  { id: 'question', name: '提问' },
  { id: 'analysis', name: '案例' },
  { id: 'discussion', name: '讨论' },
];

export function DiscussionList() {
  const [activeTab, setActiveTab] = useState('all');
  
  const { data, fetchNextPage } = useInfiniteQuery({
    queryKey: ['discussions', activeTab],
    queryFn: ({ pageParam }) => communityApi.getDiscussions({
      type: activeTab === 'all' ? undefined : activeTab,
      page: pageParam,
    }),
    getNextPageParam: (lastPage) => lastPage.nextPage,
  });

  const discussions = data?.pages.flatMap(page => page.discussions) ?? [];

  return (
    <div className="space-y-4">
      <div className="flex gap-2">
        {TABS.map((tab) => (
          <Button
            key={tab.id}
            variant={activeTab === tab.id ? 'default' : 'outline'}
            size="sm"
            onClick={() => setActiveTab(tab.id)}
          >
            {tab.name}
          </Button>
        ))}
      </div>

      <div className="space-y-3">
        {discussions.map((discussion) => (
          <DiscussionCard key={discussion.id} discussion={discussion} />
        ))}
      </div>
    </div>
  );
}
```

### 4.2 讨论卡片组件

```typescript
// components/DiscussionCard.tsx
import { Discussion } from '@/types';
import { Card } from '@/components/ui/card';
import { Badge } from '@/components/ui/badge';
import { Pin, MessageCircle, Eye, ThumbsUp } from 'lucide-react';

interface DiscussionCardProps {
  discussion: Discussion;
}

export function DiscussionCard({ discussion }: DiscussionCardProps) {
  const typeLabels: Record<string, string> = {
    question: '提问',
    analysis: '案例',
    discussion: '讨论',
  };

  return (
    <Card className="p-4 cursor-pointer hover:bg-accent transition-colors">
      <div className="flex items-start gap-3">
        {discussion.isPinned && (
          <Pin className="w-4 h-4 text-primary mt-1" />
        )}
        
        <div className="flex-1">
          <div className="flex items-center gap-2 mb-1">
            <Badge variant="secondary" className="text-xs">
              {typeLabels[discussion.type]}
            </Badge>
            <h3 className="font-semibold">{discussion.title}</h3>
          </div>
          
          <p className="text-sm text-muted-foreground line-clamp-2">
            {discussion.content}
          </p>
          
          <div className="flex items-center gap-4 mt-2 text-xs text-muted-foreground">
            <span>{discussion.author.name}</span>
            <span>·</span>
            <span>{formatTime(discussion.createdAt)}</span>
            <span className="flex items-center gap-1">
              <Eye className="w-3 h-3" />
              {discussion.viewsCount}
            </span>
            <span className="flex items-center gap-1">
              <MessageCircle className="w-3 h-3" />
              {discussion.repliesCount}
            </span>
            <span className="flex items-center gap-1">
              <ThumbsUp className="w-3 h-3" />
              {discussion.likesCount}
            </span>
          </div>
        </div>
      </div>
    </Card>
  );
}
```

### 4.3 回复组件

```typescript
// components/ReplyList.tsx
import { Reply } from '@/types';
import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { Textarea } from '@/components/ui/textarea';

interface ReplyListProps {
  discussionId: string;
  replies: Reply[];
}

export function ReplyList({ discussionId, replies }: ReplyListProps) {
  const [replyContent, setReplyContent] = useState('');
  const [replyTo, setReplyTo] = useState<string | null>(null);

  const handleSubmit = async () => {
    if (!replyContent.trim()) return;
    
    await communityApi.createReply(discussionId, {
      content: replyContent,
      parentId: replyTo,
    });
    
    setReplyContent('');
    setReplyTo(null);
  };

  return (
    <div className="space-y-4">
      <h3 className="font-semibold">回复 ({replies.length})</h3>
      
      <div className="space-y-4">
        {replies.map((reply) => (
          <ReplyItem
            key={reply.id}
            reply={reply}
            onReply={() => setReplyTo(reply.id)}
          />
        ))}
      </div>

      <div className="space-y-2">
        {replyTo && (
          <div className="text-sm text-muted-foreground">
            回复某条评论
            <Button
              variant="ghost"
              size="sm"
              onClick={() => setReplyTo(null)}
            >
              取消
            </Button>
          </div>
        )}
        <Textarea
          placeholder="写下你的回复..."
          value={replyContent}
          onChange={(e) => setReplyContent(e.target.value)}
        />
        <Button onClick={handleSubmit}>发送</Button>
      </div>
    </div>
  );
}
```

---

## 5. 内容审核

### 5.1 敏感词过滤

```typescript
// utils/contentModeration.ts

// 敏感词列表
const SENSITIVE_WORDS = [
  '敏感词1',
  '敏感词2',
  // ...
];

/**
 * 检查内容是否包含敏感词
 */
export function containsSensitiveWords(content: string): boolean {
  const lowerContent = content.toLowerCase();
  return SENSITIVE_WORDS.some(word => 
    lowerContent.includes(word.toLowerCase())
  );
}

/**
 * 过滤敏感词
 */
export function filterSensitiveWords(content: string): string {
  let filtered = content;
  SENSITIVE_WORDS.forEach(word => {
    const regex = new RegExp(word, 'gi');
    filtered = filtered.replace(regex, '*'.repeat(word.length));
  });
  return filtered;
}
```

### 5.2 审核流程

```
用户提交内容
      │
      ▼
自动审核
      │
      ├──► 包含敏感词 ──► 拒绝发布
      │
      └──► 通过 ──► 发布
      │
      ▼
人工审核（抽查）
      │
      ├──► 违规 ──► 隐藏/删除
      │
      └──► 正常 ──► 保持
```

---

## 6. 相关文档

- [社区接口](../api/community.md) - API接口定义
- [数据库设计](../database/schema.md) - 数据模型设计
