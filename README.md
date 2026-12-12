# Circle Illustrations

> 把中文文章里的判断、流程、状态和隐喻，变成一张张纯白底、蜡笔手绘、怪诞但清爽的正文配图。
>
> 16:9 横版 | 圈圈 IP | 纯白手绘 | 马卡龙配色 | Codex Skill

---

## 这个仓库是什么?

Circle Illustrations 是一个 Codex Skill，用来指导 AI Agent 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张有记忆点的 16:9 手绘解释图。

默认视觉 IP 是「圈圈」：一个 Q 版粉发螺旋呆毛小女孩，约 2 头身、超大头、小手是圆团状，认真做一件荒诞但成立的事。圈圈不是吉祥物，不是贴纸，也不是站在角落里的装饰物，而是正在认真参与系统运转的荒诞工作者。

一句话：**让 AI 不只是"配一张图"，而是把文章里的一个关键认知动作画出来。**

---

## 适合谁用

特别适合：

- 写中文文章，需要正文配图和文章插图的人
- 做知识型内容、方法论内容、AI 工作流内容的人
- 想把抽象判断画成具体隐喻的人
- 想要一种比 PPT 信息图更轻、更怪、更有个人识别度的配图风格的人
- 用 Codex 做内容生产，希望稳定复用一套视觉语言的人
- 已经有自己的 Q 版 IP，想把它接进内容流水线的人

不适合：

- 想要商业插画、品牌 KV 或精致扁平插画的人
- 想要传统 PPT 信息图、复杂架构图或流程图的人
- 想要表情包、贴纸、盲盒手办风格的人
- 想把大量正文、长段解释或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- 16:9 横版正文配图
- 一篇文章的 4-8 张 shot list
- 每张图的主题、核心意思、结构类型、圈圈动作和中文标注建议
- 最终 PNG 图片，保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不输出：

- PPTX / PDF / Keynote
- SVG / HTML / Canvas 可编辑图
- 商业海报或封面 KV
- 大段文字型信息图

---

## 视觉风格

这套 skill 默认使用「圈圈怪诞正文配图」风格：

- 纯白背景，不要纸纹、米色、阴影、渐变
- 蜡笔／彩铅颗粒质感，暖粉棕 `#B56576` 手绘线，轻微抖动，不用纯黑描边
- 马卡龙配色，颜色全部来自圈圈 IP 色板
- 大量留白，主体只占画面约 40%-60%
- 少量中文手写批注，最多 5-8 处
- 一张图只表达一个核心动作、结构、状态或隐喻
- 圈圈必须参与核心动作，不能只是装饰
- **可爱放在角色身上，怪诞放在场景和物件上**

### 配色语义

| 颜色 | 色值 | 用途 |
|---|---|---|
| 暖粉棕 | `#B56576` | 主线稿 |
| 樱花粉 | `#F5AEC2` | 圈圈头发、情绪强调 |
| 浅冰蓝 | `#B3DFEB` | 圈圈裙子、道具填充 |
| 砖红 | `#C04630` | 圈圈瞳与鞋；**重点、问题、结果** |
| 抹茶绿 | `#B4D094` | **主路径、箭头、流向** |
| 婴儿蓝 | `#98C1E9` | **补充说明、系统状态** |
| 薰衣草紫 | `#D1CCEB` | 道具填充、次要区块 |

---

## 示例效果

示例图只用于校准线条密度、留白、颜色克制和圈圈气质，**不要复刻构图**。使用时应该从当前文章重新发明隐喻。

四张都以 `assets/ip-references/12-standee-transparent.png` 为底稿做图生图生成，角色的形象沿用底稿。

![单据过机器出一张表](examples/images/01-receipt-machine.png)
![卡在断掉的传送带中间](examples/images/02-broken-belt.png)
![一块一块铺路](examples/images/03-lay-bricks.png)
![事情太多快撑不住](examples/images/04-too-many.png)

---

## 安装

克隆仓库：

```bash
git clone https://github.com/unicircle522-arch/Circle-IP.git
cd Circle-IP
```

复制 skill 到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./circle-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Codex 里使用：

```text
Use $circle-illustrations 为这篇中文文章设计并生成 5 张圈圈手绘正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $circle-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、圈圈在做什么、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $circle-illustrations 把下面这篇文章生成 4 张圈圈手绘正文配图。
要求：16:9 横版、纯白背景、蜡笔手绘、圈圈 IP 马卡龙配色、少量中文手写批注。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $circle-illustrations 为"信任不是喊出来的，而是一块证据一块证据铺过去"生成一张正文配图。
画面要怪诞但清爽，圈圈必须承担核心动作。
```

### 去掉图里的标题或错误文字

```text
Use $circle-illustrations 帮我编辑这张图，去掉左上角的"流程图"标题，其他内容保持不变。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 工作流程

这个 skill 的流程是：

1. 读取文章、Markdown、Notion 内容、截图或用户给的主题
2. 提炼核心观点、认知转折、流程结构和适合视觉化的段落
3. 先输出 shot list：每张图只选一个认知锚点
4. 为每张图选择结构类型：Workflow、系统局部、前后对比、角色状态、概念隐喻、方法分层、地图路线或小漫画分镜
5. 重新发明一个低科技、怪诞但成立的物理隐喻
6. 让圈圈承担核心动作
7. 每张图单独生成：以 `assets/ip-references/12-standee-transparent.png` 为底稿做图生图，形象沿用底稿，只改动作、表情，并延伸出场景；指定情绪时再加一张对应的透明底情绪图
8. 按 QA checklist 检查：白底、留白、圈圈动作、两根呆毛、外翘卷、眼睛与底稿一致、中文标注、非 PPT 感、非旧案例复刻
9. 保存最终 PNG，并报告用途和路径

---

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── images/
│   │   ├── 01-receipt-machine.png
│   │   ├── 02-broken-belt.png
│   │   ├── 03-lay-bricks.png
│   │   ├── 04-too-many.png
│   │   └── ...
│   └── prompts.md
└── circle-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── ip-references/          # 角色参考图资产：立绘底稿＋核对基准
    │   │   ├── README.md
    │   │   ├── 01-main.png
    │   │   ├── 02-hair.png
    │   │   ├── 03-eyes.png
    │   │   ├── 04-hands.png
    │   │   ├── 05-mouth-brow.png
    │   │   ├── 06-outfit-proportion.png
    │   │   ├── 07-four-views.png
    │   │   ├── 08-palette.png
    │   │   ├── 09-emotion-12.png
    │   │   ├── 10-messycraft-palette.jpg
    │   │   ├── 11-eye-expressions-12.png
    │   │   ├── 12-standee-transparent.png
    │   │   └── 13-emotion-transparent/
    │   └── examples/
    └── references/
        ├── style-dna.md
        ├── circle-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Codex 的是子目录：

```text
circle-illustrations/
```

根目录的 README、LICENSE、NOTICE 和 examples 是 GitHub 分享文档。

---

## 注意事项

- **以立绘为底稿做图生图，不是用文字重画角色。** 底稿固定是 `assets/ip-references/12-standee-transparent.png`。实测只用文字加参考图，出来的是通用 Q 版脸，和圈圈不是同一个角色。
- 提示词里不重写角色外形，只写新的动作、表情、场景和标注。
- 生成后第一件事是数呆毛，第二件事是对眼睛。眼睛是图生图之后最容易走样的部位，崩了只重绘眼睛区域，别整张重抽。
- 图片里的中文文字越短越稳定。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- 圈圈必须承担核心动作；如果去掉圈圈画面仍然完全成立，说明她太装饰了。
- 圈圈不能被整体画成漏斗、盒子或机器零件，只能去操作它们。
- 示例图只用于校准风格密度，不要复刻构图。
- AI 图像模型可能出现错字、幻觉标签、风格漂移或多余标题，生成后需要检查。

---

## 相关项目

- [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) — 本项目的前身，小黑怪诞正文配图 Skill，由 Ian 创作
- [Ian Handdrawn PPT](https://github.com/helloianneo/ian-handdrawn-ppt) — 中文手绘技术 PPT-style 页面图生成 Skill
- [Awesome Claude Code Skills](https://github.com/helloianneo/awesome-claude-code-skills) — Claude Code Skills / Agents / Plugins 精选合集

---

## 关于作者

**圈圈** — 审计出身的全职内容创作者，用 AI 做知识科普和视觉表达。

- GitHub：[unicircle522-arch](https://github.com/unicircle522-arch)

角色设定、配色与资产归档见《圈圈 IP · 角色设定圣经》。

---

## License

MIT License. See [LICENSE](LICENSE).

本项目的结构与工作流改编自 Ian 的 [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)，详见 [NOTICE.md](NOTICE.md)。