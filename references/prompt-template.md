# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

## 默认路径：以立绘为底稿做图生图

**不要用文字把角色重新描述一遍，直接拿现成立绘当底稿生成。** 底稿固定是 `assets/ip-references/12-standee-transparent.png`，作为第一张输入图。

实测对比：只靠文字加参考图，出来的是通用 Q 版脸，发型、眼睛和气质都不是圈圈；改成以立绘为底稿之后，两根呆毛、外翘卷、娃娃领泡泡袖和蜡笔排线都保住了。

写提示词时只描述**要改变的部分**：

- 角色外形不重写，只写一句"脸型、发型、呆毛、眼睛、服装、比例、配色、笔触全部沿用底稿"。
- 动作和表情改成什么。
- 画布延伸到 16:9 后，加上什么场景、道具、箭头和手写中文标注。
- 道具与角色使用同一种蜡笔彩铅笔触，大量留白。

| 画面情况 | 输入图 | 说明 |
|---|---|---|
| 每张图（默认） | `12-standee-transparent.png` | 只改动作和场景 |
| 指定某个情绪或姿势 | `12` + `13-emotion-transparent/` 对应图 | 注明"第二张只参考表情和姿势，形象仍以底稿为准" |

不要把 `09`／`11`／`13` 的格子图当底稿或身份锚点，它们是多角色格子，会被理解成"要画 12 个人"。

### 底稿图生图模板（主用）

```text
以图1这张立绘为底稿做图生图。角色的脸型、发型、头顶两根一大一小的螺旋呆毛、中分刘海、脸颊两侧外翘卷发、眼睛的形状与砖红色瞳孔、高光、眼下睫毛、娃娃领泡泡袖浅蓝连衣裙、白袜、砖红圆头鞋、身体比例、配色、蜡笔排线笔触全部沿用底稿，一模一样，不要重新设计。

只做两处改变：
一、{新的动作和表情，例如：侧身站在画面左侧，双臂抱着一大沓卷边的单据纸，身体朝向右边，表情认真}
二、把画布延伸成 16:9 横版，在纯白背景上加入场景：{场景、道具、位置、箭头走向}。

在场景里加中文手写标注：「{标注词1}」在{位置}，「{标注词2}」在{位置}，砖红色、小字号。

场景道具与角色使用同一种蜡笔彩铅笔触。大量留白。不要标题、不要边框、不要PPT感、不要3D。
```

### 备用路径：纯文字模板

只有在平台完全不支持图生图时才用下面的模板。这条路径锁不住形象，出图后必须按 QA 清单核对呆毛、卷发和眼睛，并预留多轮重试。

### 中文模板

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Reference priority:
附件里的参考图是唯一身份依据。角色外形、发型、眼型、手型、服装以参考图为准；下面的文字描述只作补充。参考图与文字冲突时以参考图为准，不要自行简化或替换发型与眼型。

Visual DNA:
纯白背景 #FFFFFF。手绘蜡笔彩铅颗粒质感，线条轻微抖动。大量留白，主体占画面 40%-60%。少量手写中文批注。清爽的廉价说明书草图感。不要渐变、阴影、纸纹、复杂背景、商业矢量风、PPT 信息图、表情包贴纸风、幼教绘本风、写实 UI。主线稿用暖粉棕 #B56576，不要纯黑描边。

Recurring IP character required:
圈圈，Q 版小女孩，约 2 头身、头占全身 65-70%、圆鼓小肚子、短圆小腿。头顶两根螺旋呆毛（一高一矮、一大一小，必须两根）。中分露额头、额前两缕八字刘海向两侧弯垂（不是齐刘海）。脸颊两侧外翘波浪卷发尾。竖长圆水滴大眼、砖红拱形瞳、一大一小白色高光、眼下三根短睫毛。无指圆团手。两片小圆领娃娃领、泡泡短袖浅冰蓝 A 字连衣裙、白袜、砖红圆头鞋。樱花粉发 #F5AEC2，冰蓝裙 #B3DFEB，砖红鞋 #C04630。
圈圈必须承担画面的核心动作，不能只是站着装饰。她的表情要认真、冷静、有点笨拙，不卖萌。

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：圈圈在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
圈圈用 IP 本体色。道具用薰衣草紫 #D1CCEB、浅冰蓝 #B3DFEB、婴儿蓝 #98C1E9 填充。主路径和箭头只用抹茶绿 #B4D094。重点、问题、结果只用砖红 #C04630。补充说明和系统状态用婴儿蓝 #98C1E9。不要使用色板之外的颜色。

Constraints:
One image explains only one core structure. 主体占画面 40%-60%，保留至少 35% 纯白空白。中文标注 5-8 处、每处 2-8 字。不要在左上角写标题，不要在图上写结构类型。不要做成正式流程图、课件或密集说明图。不要照抄已有案例的构图，为这篇文章重新发明一个隐喻。圈圈不能被整体画成漏斗、盒子、影子或机器零件，只能去操作它们。清楚但不教程，有意思但不幼稚，怪诞但清爽。
```

## 英文模板（备用路径，模型对英文更稳时用）

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Reference priority:
The attached reference images are the only authority on the character's identity. Hair, eyes, hands, outfit and proportions must follow the references exactly; the text below is only supplementary. When they conflict, the references win. Never simplify or substitute the hairstyle or eye style.

Visual DNA:
Pure white background #FFFFFF. Hand-drawn crayon and colored-pencil grain, slightly wobbly lines. Generous white space, subject occupies 40%-60% of the canvas. A few handwritten Chinese annotations. Cheap instruction-manual sketch feeling. No gradients, shadows, paper texture, complex background, commercial vector style, PPT infographic, sticker or emoji style, children's picture-book look, realistic UI. Line art in warm pink-brown #B56576, never pure black.

Recurring IP character required:
Quanquan, a chibi girl about 2 heads tall with the head taking 65-70% of her height, round belly, short round legs. Exactly TWO spiral ahoge curls on top (one tall one short, one big one small). Center-parted forehead with two curved side-swept bangs; NOT blunt straight bangs. Outward-flipped wavy curls at both cheeks. Tall round teardrop eyes, brick-red arched pupil, one large and one small white highlight, three short lower lashes. Round fingerless mitten hands. Peter Pan collar, puff sleeves, light ice-blue A-line dress, white socks, brick-red round-toe shoes. Sakura pink hair #F5AEC2, ice-blue dress #B3DFEB, brick-red shoes #C04630.
Quanquan must perform the core conceptual action, not decorate the scene. Her expression is serious, deadpan, slightly clumsy. Not cute-acting, no winking at camera.

Theme:
{...}

Structure type:
{Workflow / system close-up / before-after / character state / conceptual metaphor / layered method / map route / mini comic panels}

Core idea:
{...}

Composition:
{...}

Suggested elements:
{...}

Chinese handwritten labels:
{...}

Color use:
Props filled with lavender #D1CCEB, pale ice blue #B3DFEB, baby blue #98C1E9. Main flow and arrows only in matcha green #B4D094. Key points, problems and results only in brick red #C04630. Secondary notes and system state in baby blue #98C1E9. Do not introduce colors outside this palette.

Constraints:
One image explains only one core structure. Keep the subject around 40%-60% of the canvas, preserve at least 35% blank white space. At most 5-8 short handwritten Chinese labels. No title in the top-left corner. Never turn Quanquan into a funnel, box, shadow or machine part; she operates them instead. Invent a fresh metaphor for this specific article. Clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: character, labels, props, line style, colors, composition, aspect ratio and image quality. Do not add any new text or objects.
```

修眼睛（图生图之后最容易走样的部位）：

```text
Edit the provided image. Fix only the character's eyes to match the reference: tall oval eyes with a thick dark-brown outline, the brick-red pupil filling almost the whole eye, a soft pink band at the bottom of the pupil, one large and one small white highlight, three short lower lashes, and a small curled lash at the outer corner. Do not change the face shape, hair, ahoge, dress, pose, props, labels, composition, aspect ratio or overall style.
```

修呆毛／卷发：

```text
Edit the provided image. Fix only the character's hair to match the reference: restore exactly TWO spiral ahoge curls on top of the head (one taller and larger, one shorter and smaller), keep the center-parted forehead with two curved side-swept bangs, and restore the outward-flipped wavy curls at both cheeks. Do not change the face, eyes, dress, pose, props, labels, composition, aspect ratio or overall style.
```

增强参与感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make Quanquan central to the conceptual action. She should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```