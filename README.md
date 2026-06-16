# style-matched-writer

> 你想写文章，但不知道该用哪种表达方式：商业分析、知识管理、生活建议、创作者增长，还是故事化叙事？
> This skill matches a writing task to suitable Chinese and English writing-style coordinates, then drafts an original Chinese article.

[![Stars](https://img.shields.io/github/stars/tianyayu6/style-matched-writer?style=for-the-badge&logo=github)](https://github.com/tianyayu6/style-matched-writer/stargazers)
[![Forks](https://img.shields.io/github/forks/tianyayu6/style-matched-writer?style=for-the-badge&logo=github)](https://github.com/tianyayu6/style-matched-writer/forks)
[![Issues](https://img.shields.io/github/issues/tianyayu6/style-matched-writer?style=for-the-badge&logo=github)](https://github.com/tianyayu6/style-matched-writer/issues)
[![License](https://img.shields.io/github/license/tianyayu6/style-matched-writer?style=for-the-badge)](https://github.com/tianyayu6/style-matched-writer/blob/main/LICENSE)

```bash
npx skills add tianyayu6/style-matched-writer
```

**中文** | [English](#english)

---

<a name="中文"></a>
## 中文

很多写作请求真正难的不是“写不出来”。

而是你给了 AI 一个主题，它默认吐出一种平均化、平台腔、没有判断力的文章。

`style-matched-writer` 做的是另一件事：先判断你的主题、目的、受众和平台，再从中英文互联网写作高手的风格坐标里选出最适合的表达策略，最后直接写成一篇中文文章。

它不会机械模仿某个在世作者的口吻。作家名只作为高层风格坐标，比如：

- 刘润式的商业底层逻辑拆解
- 万维钢式的科学和反直觉推理
- L先生式的深度思考和系统方案
- 曹政式的互联网商业现实判断
- James Clear式的习惯和行为改变
- Morgan Housel式的故事化金融心理
- Paul Graham式的创业和技术长文思考

## 你会得到

- 写作任务分析：主题、目的、受众、平台和长度
- 推荐风格：主风格和辅助风格，以及为什么匹配
- 写作框架：文章结构、论证路径和叙事顺序
- 风格应用示例：让你先看到这套风格会怎么落笔
- 完整正文：保留核心观点，但重构语言、结构和叙事
- 改风格机制：不满意时回复“换个风格”或“换一个”

## 安装

1. 安装这个 skill：

```bash
npx skills add tianyayu6/style-matched-writer
```

2. 确认能被发现：

```bash
npx skills add tianyayu6/style-matched-writer --list
```

3. 在 Codex 或支持 agent skills 的工具里提出写作任务。

## 前置要求

- [ ] 已安装 Node.js，并且 `npx --version` 能正常输出版本号
- [ ] 当前工具支持 agent skills
- [ ] 写作任务里至少提供文章主题和大致目的
- [ ] 如果要改写素材，请确认你有权使用原始素材

## 使用示例

你可以直接这样说：

- “帮我写一篇公众号文章，主题是 AI 时代普通人怎么建立自己的知识系统，目标读者是职场人。”
- “把这段素材改成更有商业洞察的长文，语言朴素一点，不要像营销号。”
- “我想写一篇关于习惯养成的文章，既要科学，又要好读，帮我匹配风格并直接出稿。”
- “换个风格，刚才太理性了，改成更有故事感的版本。”

## 输出结构

默认会输出：

1. 推荐风格及理由
2. 写作建议和框架
3. 风格应用示例
4. 正文
5. “不满意可回复换个风格或换一个”

如果你只想看正文，可以在请求里写“只出稿”。

## 风格安全

这个 skill 不做对在世作者的逐字级模仿，也不会复制某位作者的标志性句式、固定口头禅或可识别表达。

它会把作家名转换成更安全的写作变量：结构、推理方式、证据类型、语气、节奏、段落密度和行动建议。

改写时，它会保留核心观点，但重建叙事逻辑、例子、过渡和表达，降低洗稿和抄袭风险。

## Troubleshooting

| 问题 | 可能原因 | 解决方式 |
|---|---|---|
| `npx skills add` 找不到 skill | GitHub 网络或 npm 执行环境异常 | 先运行 `npx --version`，再重试安装命令 |
| 输出没有匹配风格分析 | 用户明确要求“只出稿”或上下文太少 | 补充主题、目的、受众，再要求重新匹配 |
| 写出来太像某个作者 | 请求里要求了过度贴近的模仿 | 改成“借鉴高层结构和表达效果，不模仿原句式” |
| 文章太泛 | 缺少素材、观点或目标读者 | 提供原始素材、平台、受众和想达成的效果 |

## License

MIT

---

<a name="english"></a>
## English

`style-matched-writer` helps an agent choose the right writing strategy before drafting.

Instead of producing generic prose, it analyzes the topic, goal, audience, platform, and source material, then maps the task to high-level style coordinates inspired by Chinese and English internet writers.

It is designed for Chinese output by default.

Install:

```bash
npx skills add tianyayu6/style-matched-writer
```

Example prompts:

- “Write a Chinese newsletter article about building a personal knowledge system in the AI era.”
- “Rewrite this material into a sharper business-analysis essay without sounding like clickbait.”
- “Match a suitable style for a habit-building article and draft it directly.”
- “Try another style. Make it more story-driven.”

Safety note: author names are treated as high-level style coordinates, not imitation targets. The skill avoids exact imitation of living writers and focuses on structure, reasoning mode, evidence, tone, and article rhythm.
