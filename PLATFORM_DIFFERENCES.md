# Twitter 和 Reddit 平台差异详解

## 1. 提示词（Prompts）差异

### 1.1 人设生成提示词（Profile Generation）
**两个平台共享相同的人设生成提示词**，不区分平台：

```python
# oasis_profile_generator.py:671-673
system_prompt = "你是社交媒体用户画像生成专家。生成详细、真实的人设用于舆论模拟..."
```

- **个人实体**：生成2000字详细人设，包括基本信息、人物背景、性格特征、社交媒体行为、立场观点等
- **群体/机构实体**：生成官方账号设定，包括机构基本信息、账号定位、发言风格等

**人设是通用的**，生成后同时用于两个平台。

### 1.2 OASIS 引擎内部决策提示词
OASIS 框架内部为每个平台的 Agent 提供**不同的系统提示词**（但源码不在本项目中）。

根据可用动作推测，平台提示词可能的差异：
- **Twitter**: 强调"简短发言"、"快速传播"、"转发与引用"
- **Reddit**: 强调"深度讨论"、"社区规则"、"评论互动"

---

## 2. 用户行为（可用动作）差异

### 2.1 Twitter 平台动作（6种）
```python
# run_parallel_simulation.py:141-148
TWITTER_ACTIONS = [
    ActionType.CREATE_POST,     # 发帖
    ActionType.LIKE_POST,       # 点赞
    ActionType.REPOST,          # 转发
    ActionType.QUOTE_POST,      # 引用转发
    ActionType.FOLLOW,          # 关注
    ActionType.DO_NOTHING,      # 什么都不做
]
```

**特点**：
- **短平快传播**：转发（REPOST）和引用（QUOTE_POST）是核心动作
- **无踩功能**：只有点赞，没有 DISLIKE
- **无评论系统**：评论通过引用帖子实现

### 2.2 Reddit 平台动作（13种）
```python
# run_parallel_simulation.py:151-165
REDDIT_ACTIONS = [
    ActionType.LIKE_POST,        # 点赞帖子
    ActionType.DISLIKE_POST,     # 踩帖子
    ActionType.CREATE_POST,      # 发帖
    ActionType.CREATE_COMMENT,   # 发表评论 ⭐
    ActionType.LIKE_COMMENT,     # 点赞评论
    ActionType.DISLIKE_COMMENT,  # 踩评论
    ActionType.SEARCH_POSTS,     # 搜索帖子 ⭐
    ActionType.SEARCH_USER,      # 搜索用户
    ActionType.TREND,            # 查看趋势 ⭐
    ActionType.REFRESH,          # 刷新
    ActionType.DO_NOTHING,       # 什么都不做
    ActionType.FOLLOW,           # 关注
    ActionType.MUTE,             # 屏蔽 ⭐
]
```

**特点**：
- **深度讨论**：独立的评论系统（CREATE_COMMENT）
- **观点分化**：支持点赞和踩（LIKE/DISLIKE）
- **主动探索**：搜索、查看趋势、刷新功能
- **社区管理**：屏蔽功能（MUTE）

---

## 3. 预设基础数据差异

### 3.1 Profile 文件格式

#### Twitter: CSV 格式
```csv
user_id,name,username,user_char,description
0,张三,zhang_san_123,"详细人设...",简短简介
```

**关键字段**：
- `user_char`: 完整人设（bio + persona），注入到 LLM 系统提示
- `description`: 简短简介，其他用户可见

#### Reddit: JSON 格式
```json
[
  {
    "user_id": 0,
    "username": "zhang_san_123",
    "name": "张三",
    "bio": "简短简介",
    "persona": "详细人设...",
    "karma": 1500,
    "age": 25,
    "gender": "male",
    "mbti": "INTJ",
    "country": "中国",
    "profession": "学生"
  }
]
```

### 3.2 社交数据字段

| 平台 | 专属字段 | 含义 |
|------|---------|------|
| **Twitter** | `friend_count` | 关注数 (50-500) |
| | `follower_count` | 粉丝数 (100-1000) |
| | `statuses_count` | 发帖数 (100-2000) |
| **Reddit** | `karma` | 社区声望值 (500-5000) |

### 3.3 初始事件数据（共享）

**两个平台使用完全相同的初始帖子**：

```python
# simulation_config_generator.py:696-701
"initial_posts": [
    {
        "content": "武汉大学发布声明：......",
        "poster_type": "University",
        "poster_agent_id": 5  # 自动分配
    },
    {
        "content": "作为武大学生，我觉得......",
        "poster_type": "Student",
        "poster_agent_id": 12
    }
]
```

**执行时机**：Round 0，模拟开始前
**执行方式**：两个平台同时执行，由同一批 Agent 在各自平台发布

---

## 4. 平台算法配置差异

```python
# simulation_config_generator.py:130-142
@dataclass
class PlatformConfig:
    platform: str  # "twitter" 或 "reddit"

    # 推荐算法权重
    recency_weight: float = 0.4      # 时间新鲜度权重
    popularity_weight: float = 0.3   # 热度权重
    relevance_weight: float = 0.3    # 相关性权重

    # 病毒传播阈值
    viral_threshold: int = 10        # 达到多少互动触发扩散

    # 回声室效应强度
    echo_chamber_strength: float = 0.5  # 相似观点聚集程度 (0-1)
```

**LLM 会根据平台特点生成不同配置**：
- **Twitter**: 可能更高的 `recency_weight`（强调实时性）
- **Reddit**: 可能更高的 `relevance_weight`（强调内容质量）

---

## 5. 数据库结构差异

### Twitter 数据库
```sql
-- twitter_simulation.db
CREATE TABLE post (
    post_id INTEGER,
    user_id INTEGER,
    content TEXT,
    original_post_id INTEGER,  -- 转发/引用原帖
    quote_content TEXT,        -- 引用评论
    created_at INTEGER
);
```

### Reddit 数据库
```sql
-- reddit_simulation.db
CREATE TABLE post (
    post_id INTEGER,
    user_id INTEGER,
    content TEXT,
    created_at TEXT  -- 时间戳格式不同！
);

CREATE TABLE comment (
    comment_id INTEGER,
    post_id INTEGER,
    user_id INTEGER,
    content TEXT,
    created_at TEXT
);
```

**关键差异**：
- Twitter: `created_at` 是整数时间戳
- Reddit: `created_at` 是字符串格式
- Reddit: 独立的 `comment` 表

---

## 6. 实际运行差异示例

### 场景：同一个 Agent 在两个平台的行为

假设 **Agent_5（学生，激进派）** 在第 10 轮被激活：

#### Twitter 平台
```json
{
  "round": 10,
  "agent_id": 5,
  "action_type": "QUOTE_POST",
  "action_args": {
    "quoted_id": 123,
    "quote_content": "学校处理方式太软弱了！",
    "original_content": "武汉大学发布声明...",
    "original_author_name": "武汉大学"
  }
}
```
→ 引用官方声明并评论（Twitter 的评论方式）

#### Reddit 平台（同一时刻）
```json
{
  "round": 10,
  "agent_id": 5,
  "action_type": "CREATE_COMMENT",
  "action_args": {
    "post_id": 123,
    "content": "学校处理方式太软弱了！作为在校学生......（详细讨论500字）",
    "post_content": "武汉大学发布声明...",
    "post_author_name": "武汉大学"
  }
}
```
→ 直接评论帖子（Reddit 的独立评论系统）

**同一个 Agent，不同平台，不同行为模式！**

---

## 7. 总结对比表

| 维度 | Twitter | Reddit |
|------|---------|--------|
| **核心定位** | 快速传播、意见表达 | 深度讨论、社区互动 |
| **可用动作数** | 6 种 | 13 种 |
| **核心动作** | 转发、引用 | 评论、搜索 |
| **内容长度** | 短消息（推测限制） | 长篇讨论（无限制） |
| **评论方式** | 引用转发 | 独立评论系统 |
| **观点表达** | 仅点赞 | 点赞+踩 |
| **Profile 格式** | CSV | JSON |
| **社交指标** | 粉丝数、关注数 | Karma 值 |
| **时间戳格式** | 整数 | 字符串 |
| **初始数据** | ✅ 共享 | ✅ 共享 |
| **人设提示词** | ✅ 通用 | ✅ 通用 |
| **决策提示词** | ❓ OASIS 内部 | ❓ OASIS 内部 |

---

## 8. 为什么要双平台并行？

1. **信息传播速度差异**
   - Twitter: 快速扩散，短时间形成舆论
   - Reddit: 缓慢沉淀，长时间深度讨论

2. **观点表达深度差异**
   - Twitter: 情绪化、极端化观点易扩散
   - Reddit: 理性讨论、多元观点并存

3. **预测鲁棒性**
   - 如果两个平台都预测出相同趋势 → 高置信度
   - 如果平台结果分化 → 需要分析原因

4. **真实世界映射**
   - 现实中人们同时使用多平台
   - 同一事件在不同平台的讨论氛围不同
