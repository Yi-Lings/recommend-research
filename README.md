# 🎯 小红书推荐研究助手 (Recommend Research)

## 功能

当你想找推荐时——书籍、电影/剧集、综艺、动漫、游戏、旅游目的地、美食/餐厅、课程、APP/工具、兴趣爱好等一切需要被推荐的东西——这个 Skill 会：

1. **小红书搜口碑** — AI 问答爬取小红书真实用户笔记，归纳高频口碑关键词
2. **全网搜索补充** — 根据品类自动选择专业平台（豆瓣、IMDb、游民星空、马蜂窝等）交叉验证
3. **综合推荐输出** — 每条推荐附理由（场景契合度 / 核心卖点 / 受众匹配 / 替代对比，至少两项）
4. **必附来源链接** — 每条推荐末尾列出参考笔记标题 + URL + 点赞数，确保可追溯
5. **（可选）生成文档** — 推荐内容信息量大时，可生成结构化 .docx 文档（含封面、目录、分步详解、参数速查表、采购/装备清单、来源链接等）
6. **引导追问** — 提供深入介绍、更多类似推荐、条件筛选等后续交互

## 环境要求

- Claude Code 环境
- [opencli](https://github.com/yi-flow/opencli)（仅小红书直采需要）
- Node.js >= 18

## 安装说明

### 方式一：AI 智能体直接安装（推荐）

在 Claude Code 或其他 AI 助手中输入：

```
请帮我装 https://github.com/Yi-Lings/recommend-research 这个 skill
```

### 方式二：手动安装

```bash
git clone https://github.com/Yi-Lings/recommend-research.git
cp -r recommend-research /path/to/.claude/skills/recommend-research/
```

## 使用说明

安装后，在对话中表达推荐意图即可自动触发：

| 触发语 | 示例 |
|--------|------|
| 帮我推荐 XXX | "帮我推荐几本推理小说" |
| XXX 值得看吗 | "《漫长的季节》值得看吗" |
| XXX 好看吗 | "博德之门3 好看吗" |
| 有什么好的 XXX | "有什么好的笔记 APP 推荐" |

### 支持场景

| 场景 | 主要搜索源 | 兜底搜索 |
|------|-----------|----------|
| 书籍 | 小红书 + 豆瓣 | WebSearch |
| 电影/剧集 | 小红书 + 豆瓣/IMDb | WebSearch |
| 游戏 | 小红书 + 游民星空 | WebSearch |
| 旅游 | 小红书 + 马蜂窝 | WebSearch |
| 美食/餐厅 | 小红书 + 大众点评 | WebSearch |
| APP/工具 | 小红书 | WebSearch |

### 注意事项

- 小红书直采需要 `opencli` 和有效登录。无法直采时降级为 WebSearch，并注明来源限制
- 搜索源返回 0 条结果时，输出开头会标注 `> 注：` 说明来源局限性
- 所有推荐输出末尾附参考来源链接，便于自查

## 相关工具

[商品比价](https://github.com/Yi-Lings/purchase-research) · [官方资料与 PDF](https://github.com/Yi-Lings/query-report-skill) · [全部 Skills](https://github.com/Yi-Lings/Yi-Lings)

本 Skill 可单独安装。维护者以 purchase-research 的 SKILL.md 为准，同步 research 标记间的来源规则；购物和综合推荐还同步 xhs 标记间的登录规则。仅在维护时复制对应区块，保留各自的触发词和输出模板。

## License

MIT
