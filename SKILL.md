---
name: recommend-research
description: >-
  推荐研究助手。用户说"帮我推荐XXX"、"求推荐XXX"、"XXX值得看吗"、"XXX好看吗"、"XXX怎么样"、"有什么好的XXX推荐"时触发。
  流程：小红书搜口碑 → 全网搜测评/解读 → 综合推荐（每条附理由）。
  适用场景：书籍、电影/剧集、综艺、动漫、游戏、旅游目的地、美食/餐厅、课程、APP/工具、兴趣爱好等一切需要被推荐的东西。
  注意：只要用户表达推荐/评价/种草意图就触发，即使没明确说"小红书"。
  如果明确是购物/购买需求（要我买XXX、XXX值得买吗），则转为调用 purchase-research skill。
---

# 推荐研究助手

## 前置

- `opencli auth status` 确认 xiaohongshu `logged_in: true`，未登录则提示登录
- browser 命令（search / ask / note / comments）末尾加 `--window background`（非全局 flag，auth/list 等不支持） 铁律：除非要求前端显示否则必加`--window background`
- 命令失败走 WebSearch 兜底，**不准留空**
- **搜索源返回 0 条结果，必须在输出开头加 `> 注：` 说明来源局限性**

## Step 1: 明确需求

确认推荐场景的**关键参数**，缺的追问：

| 场景 | 必问参数 |
|------|---------|
| 书籍 | 类型/题材、是否要热门/冷门 |
| 电影/剧集 | 类型/题材/风格、平台（Netflix/院线…） |
| 游戏 | 平台（PC/主机/手游）、类型、单机/联机 |
| 旅游 | 目的地/天数、预算、偏好 |
| 美食/餐厅 | 城市/区域、菜系、人均预算 |
| APP/工具 | 使用场景和平台 |
| 兴趣爱好 | 现有程度、投入时间、预算 |

## Step 2: 小红书搜索

```
# 确认登录态
opencli auth status | grep xiaohongshu
# 显示 logged_in: false → 提示登录

# 搜笔记
opencli xiaohongshu search "<关键词> 推荐" -f json --window background

# AI 问答（推荐，效率最高）
opencli xiaohongshu ask "<关键词> 推荐" --window background -f json
# ask 返回 AI 总结 + 引用笔记原文节选，优于逐条读 note
```
优先读点赞 >200 的笔记，记评论区高频关键词。

**登录处理：**
- `logged_in: true` 但 search 仍返回 `AUTH_REQUIRED`（exitCode: 77）→ session 过期，提示重新登录
- `AUTH_REQUIRED` → 「请打开 Edge/Chrome 登录 xiaohongshu.com，然后告诉我已登录」
- 登录后重试 → 成功则继续，**失败则走 WebSearch**
- 用户拒绝登录 → 直接 WebSearch

**WebSearch 兜底：**
```
WebSearch "site:xiaohongshu.com <品类> <关键词> 推荐"
```
`site:xiaohongshu.com` 常被反爬返回空，**空时必须在输出开头加 `> 注：` 说明来源不可用**

## Step 3: 全网搜索补充

```
# 通用
WebSearch "<品类> <关键词> 推荐"

# 书籍:   WebSearch "豆瓣 <题材> 高分书单"
# 电影:   WebSearch "豆瓣 <类型> 高分电影" / "IMDb <类型> top"
# 游戏:   WebSearch "游民星空 <类型> 推荐"
# 旅游:   WebSearch "马蜂窝 <目的地> 攻略"
# 美食:   WebSearch "大众点评 <城市> <菜系>"
# APP:    WebSearch "<场景> 最好用的工具"
# 剧评:   WebSearch "<剧名> 评价 观后感"
# 价格:   WebSearch "<游戏名> 史低"
```

## Step 4: 综合输出

格式：
```markdown
# 🎯 <主题> 推荐

> 搜索源：<来源说明>

## 口碑概况 | 推荐项 | 来源 | 口碑关键词
## 详细推荐 | 推荐项 | 适合人群 | 推荐理由 | 注意事项
## 总结 | 你的情况 | 推荐
```

**每条推荐附理由**（场景契合度 / 核心卖点 / 受众匹配 / 替代对比，至少两项）。来源受限时加 `> 注：`。

### 必附来源链接

输出末尾必须附 **信息来源清单**，格式：

```markdown
### 📚 参考来源
- 📌 [笔记标题](笔记URL) (点赞数)
- 📌 [笔记标题](笔记URL) (点赞数)
```

从 `ask` 返回的 `sources[]` 中提取 title + url + like_count。如使用了 WebSearch 补充，也一并列出。

## Step 5: 引导追问

- "需要深入介绍某个推荐项吗？"
- "想看更多类似的吗？"
- "有其他条件想筛选吗？"

## Step 6（可选）：生成推荐文档

如果用户要求"整理成文档/PDF/DOCX"或推荐内容信息量大，用 Python + python-docx 生成 .docx 文件。

### 通用文档模板结构

```markdown
1. 封面：标题、一句话概括、搜索来源、生成日期
2. 目录
3. 概述：推荐背景、筛选条件、设计思路/统筹原则
4. 各推荐项的详细内容（按方案/分类组织，每项含：）
   - 信息速查表（关键参数——如时间/预算/难度/平台/份量等，随场景调整）
   - 核心要点清单（如食材/工具/资源/装备等）
   - 分步详解（编号步骤）
   - 注意事项/成功秘诀
5. 附录：通用技巧 / 参考参数表 / 采购/准备清单 等实用信息
6. 附：信息来源清单（标题 + URL + 点赞/评分等）
```

输出文件路径给用户。
