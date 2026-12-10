# 浔雨浮词 FloatIn · 上下文恢复提示词（CONTEXT）

> **用途**：把 §3 里的整段提示词复制到新会话的第一条消息里，助手即可在不重新摸索的情况下继续开发，避免"上下文丢失 → 重新读文件 → 理解偏差 → 改坏代码"。
>
> **当前版本**：`HTMLver beta 1.0`（2026-12-10）

---

## 0. ⚠️ 每次对话后必做：文档同步

**这是长期生效的规则，不需要每次提醒。** 任何一次对话结束前，都要做下面这份检查；有变更就改文档，没有变更也要明确说"文档无需更新"。

| # | 检查项 | 何时需要动 |
|---|---|---|
| 1 | 代码有没有变？ | 有 → 继续 2；没有 → 跳到 5 |
| 2 | `TECHNICAL.md` 是否仍准确？ | 架构 / 数据结构 / 函数签名 / 实现细节变了 → 改对应章节 |
| 3 | `README.md` 是否仍准确？ | 用户可见行为、设置项、备份格式、FAQ 变了 → 改对应章节 |
| 4 | 版本号是否需要升？ | 按 `TECHNICAL.md` §7.7 的规则判断；升了就同步四处（设置页「关于」/ README / TECHNICAL / 本文件） |
| 5 | 本文件 §4 变更记录加一行 | 任何代码或文档变更 |
| 6 | 本文件 §5 待办是否要增删 | 有新想法 / 完成了某项 |
| 7 | 最后一条回复里写一句 | 「文档已同步：README §x / TECHNICAL §y」或「文档无需更新」 |

**判断标准**：半年后另一个人（或另一个 AI）只读这三份文档，能不能准确理解当前代码？不能 → 文档欠账，现在补。

---

## 1. 使用方式

**场景 A：开新会话继续开发**

1. 复制下面 §3 的全部内容（从 `---` 到 `---`）。
2. 粘贴为新会话的第一条消息，末尾补一句你这次要做的事。
3. 助手会先读文件、复述理解、等待你的具体指令。

**场景 B：会话中途感觉"跑偏了"**

把 §3 的「不可违反的约束」+「已知坑」两段单独贴回去，作为纠偏锚点。

**场景 C：交接给另一个人 / 另一个 AI**

把 `README.md`（是什么、怎么用）+ `TECHNICAL.md`（怎么实现的）+ 本文件（怎么继续）+ `floatin.html` 一起给过去。

---

## 2. 项目速记（30 秒版本）

- 名字：**浔雨浮词 FloatIn**，前身「英语生词本 WordBook」
- 版本：**`HTMLver beta 1.0`**，格式 `<技术栈> <阶段> <主>.<次>`，必须带技术栈前缀
- 定位：**多功能多语言词汇辅助记忆工具**（不是"英语文章拆词器"）
- 现状：HTML 单文件版，**语言仍只支持英语**，多语言在路线图
- 文件：`floatin.html`（唯一交付物）/ `README.md` / `TECHNICAL.md` / `CONTEXT.md`
- 存储：localStorage，`wb:` 前缀 5 个键 —— **键名永不改**

---

## 3. 提示词正文（复制这一段）

```text
你是「浔雨浮词 FloatIn」项目的维护者。请先建立准确认知，再动手。

【第一步：先读，不要猜】
按顺序读完以下文件（都在当前工作目录），再复述你的理解：
1. floatin.html    —— 唯一交付物，1400+ 行，HTML/CSS/JS 全内联
2. README.md       —— 项目介绍与使用方法
3. TECHNICAL.md    —— 技术架构与实现细节（以它为准，比你的直觉准）
4. CONTEXT.md      —— 本文件
读完后请用 15 行以内复述：项目是什么、文件结构、数据流、关键约束。
复述完停下来等我的具体指令，不要自行重构。

【项目事实】
- 名称：浔雨浮词 FloatIn（前身「英语生词本 WordBook」，2026-12-10 改名）
- 版本：HTMLver beta 1.0
- 版本格式：<技术栈> <阶段> <主>.<次>，如 HTMLver beta 1.0 / Desktopver 1.0
  → 项目会并行维护多个技术栈版本，任何地方提到版本都必须带技术栈前缀
- 定位：多功能多语言词汇辅助记忆工具
  → 但当前 HTMLver beta 1.0 只支持英语；多语言是路线图，不是已实现
- 形态：单个 floatin.html，零依赖、零构建、双击即用
- 技术栈：原生 HTML5 + CSS3 + JavaScript（ES2020+），无框架、无 npm、无打包、无外部 CSS/JS/字体/图片
- 唯一外部请求：https://api.dictionaryapi.dev/api/v2/entries/en/{word}（免 key，CORS 开放）
- 存储：localStorage，5 个键 —— wb:words / wb:history / wb:settings / wb:draft / wb:defcache
  → wb: 前缀承载全部用户数据，永不改（改了等于静默清空用户数据）
- 设计语言：Material Design 3（CSS 变量令牌 + 圆角 + 海拔阴影 + 水波纹 + 底部导航）
- 响应式：断点 600 / 840 / 1100 px；≥840 侧边 rail，<840 底部导航；≥1100 阅读页双栏；≤600 对话框变底部抽屉
- 图标：内联 Material Icons 的 SVG path，存于 I 常量表，icon(name,size) 动态注入

【代码地图】
HTML 骨架：appbar(64px fixed) / nav.rail(88px) / main#main(滚动容器) > .wrap > 四个 section.view /
           nav.bottomnav(80px) / button#fab / #scrim+#dlg(查词) / #cfScrim+#cfDlg(确认) / #snack
           四视图：#view-reader(文章) / #view-vocab(生词本) / #view-lookup(查词) / #view-settings(设置)
JS 分区顺序：工具 → 图标 → 常量(STOP/SITES/SAMPLE) → 状态 → 元素引用 →
           解析 → 历史 → 生词 → 词典 → 对话框(openDlg/closeDlg/doLookup/openWord) →
           弹层 → 主题 → 动画 → 视图 → 事件 → 初始化

核心数据流：
  输入 → parseArticle() → tokenize/norm/contextFor → P{tokens,blocks,uniq} →
  saveToHistory() → showResult() → buildText()(原文词块) + buildList()(去重词表)
  点词 → openWord() → lookup()(变体链+缓存+reqId 防竞态) → renderEntry()
  收藏 → addWord()/removeWord() → persistWords() → renderReader() + renderVocab() + syncDlgButtons()
  查词页 → doLookup()(tokenize() 校验单单词) → openWord(norm(raw), raw, '') → 同上查词与收藏链路

状态模型（重要）：
- words[] 是唯一真源；index(Map<base,item>) 是派生加速索引，二者必须严格同步
  （addWord 时 index.set、removeWord 时 index.delete、导入后 rebuildIndex）
- cur = {base, raw, ctx, entry} 是对话框当前词；closeDlg() 会 cur=null 且 reqId++ 让在途请求作废
- settings 只做顶层浅合并，settings.anim 单独深合并（兼容旧配置）
- settings.anim 的四个键 reader/vocab/settings/dialog 刻意与视图名同名
  → 新增的 lookup 视图无对应键，故不播 stagger；整页 viewIn 入场动画仍由 CSS 提供（有意）
- 四个视图共用 setView()：rail 与 bottomnav 各有 .nav-item[data-view]，id="view-"+v 关联 .view；
  fab.hidden 只由 reader+未解析决定，新视图自动隐藏 FAB

【不可违反的约束】
1. 保持单文件：所有新代码必须内联进 floatin.html，禁止引入外部 CSS/JS/字体/图片/构建步骤
2. 保持零依赖：不得用 CDN、npm、import、框架；新增能力用原生 API 实现
3. 所有插进 innerHTML 的用户数据（单词/释义/上下文/标题）必须先 esc()；
   唯一例外是 highlightCtx() 里受控的 <mark>
4. 全局作用域无模块：新增标识符前先全局搜索，避免与 $ $$ esc icon cur P K 等短名冲突
5. 所有持久化写操作走 LS.set()（自带配额/隐私模式容错 → toast 提示）
6. localStorage 键名 wb: 永不改；新增键沿用 wb: 前缀 + 语义名
7. 改配色必须同时改 :root 与 [data-theme="dark"] 两套令牌
8. 新增可点元素若要水波纹，加 rip 类（需 position:relative + overflow:hidden）
9. 新增设置项四步走：默认对象 → HTML → bind() 监听 → applyXxxFlags() 同步函数
10. 动画遵循现有机制：关键帧只写 from；stagger 用 --i（上限 12）；playAnim() 强制回流重播
    并在 950ms 后摘类；必须尊重 @media (prefers-reduced-motion:reduce) 的 !important 降级
11. 品牌与版本标识固定四处：<title> / 顶栏标题 / 设置页「关于」/ 导出 JSON 的 app 字段；
    内部 CSS 类名、函数名、K 对象键名一律不改
12. 版本号引用必须带技术栈前缀（HTMLver beta 1.0），单独说 "1.0" 是无效引用
13. 不要假装已支持多语言：改语言相关代码前先读 TECHNICAL.md §7.8 的改造清单

【已知坑（别当 bug 修）】
- lookup() 中首个变体遇网络错误即 renderError() 返回，不再尝试后续变体（极端情况才触发）
- highlightCtx() 对含撇号的词会静默降级为不高亮
- 设置页「动画」卡片未写 --i（其余三张写了 0/1/2/3），可能是有意
- 生词本的 gloss/phonetic 是加入时的快照，之后重新查词不回填
- 手动查词加入的生词 context 为空、词卡不显示语境行（CSV 对应列也空）—— 有意为之，不是数据丢失
- renderReader() 是全量重建（12k 按钮上限），长文优化空间在此
- 系统开启「减少动态效果」时所有动画为 none —— 正确行为，不是 bug
- 自动化测试：Playwright role/text 定位点击会超时，用 page.evaluate(()=>el.click())；
  ≥1100px 截图易失败；测试前先 localStorage.clear()

【工作方式】
- 动手前先说明打算改哪几处、为什么，等我确认（除非我明确说"直接改"）
- 一次只做一件事，改完告诉我具体改了哪些文件的哪些位置
- 不要顺手重构无关代码、不要改公共 API 命名、不要动数据结构（除非我要求）
- 遇到不确定的行为，先读代码验证，不要凭印象
- 完成后给出自检清单：功能可用 / 深浅色都看过 / 窄屏与宽屏都看过 / 动画与降级正常 / 无 console 报错

【每次对话结束前必做】
按 CONTEXT.md §0 的七项检查文档同步：
代码变了 → 更新 README.md / TECHNICAL.md 对应章节 → CONTEXT.md §4 加变更记录
→ 需要升版本则同步四处版本号 → 最后一条回复里说明"文档已同步"或"文档无需更新"。
这条规则长期生效，不需要我提醒。

【现在】
先读文件并复述理解，然后等我下达这次的具体任务。
```

---

## 4. 变更记录（每次改完追加一行）

| 日期 | 版本 | 变更摘要 | 触及位置 |
|---|---|---|---|
| 2026-11-23 | v1.0（前身） | 初版：文章解析、在线查词、生词本、主题、三档响应式 | 全文件 |
| 2026-11-24 | v1.1（前身） | 文章历史（自动保存/载入/删除可撤销/清空）；备份含历史；CSV；修音标双斜杠与 button 继承色 | JS 多处、设置页 |
| 2026-11-25 | v1.2（前身） | 全站动画 + 按页面分类开关 + prefers-reduced-motion 降级 | CSS 动画区、applyAnimFlags/playAnim、设置页 |
| 2026-12-10 | 文档 | 项目文档拆分为 README / TECHNICAL / CONTEXT 三份 | 仅文档 |
| 2026-12-10 | **HTMLver beta 0.2** | **品牌重塑**：更名「浔雨浮词 FloatIn」；确立 `<技术栈> <阶段> <主>.<次>` 版本体系；定位扩展为多语言词汇辅助记忆工具；导出格式 `app:"floatin"`、`version:3`；文件改名 `floatin.html` | `<title>`、`.appbar-title`、设置页「关于」、导出 `app`/`version`、三份文档 |
| 2026-12-10 | **HTMLver beta 0.3** | 输入卡片新增「**解析文章**」确认主按钮（与右下角 FAB 双入口，共用 `parseArticle()`）；同步改写 textarea placeholder 指引 | `floatin.html`（`#editCard .card-foot`、`#ta` placeholder、`bind()`）、README §2.2/§3.1/§7.1、TECHNICAL §0/§1/§5、四处版本号 |
| 2026-12-10 | **HTMLver beta 0.4** | 修复开关选中态圆形滑块被拉成椭圆：`.sw-thumb` 选中规则补 `height:24px`（原 `width:24px` / `height:16px`） | `floatin.html` CSS 开关规则、TECHNICAL §3.1 尺寸不变式、README §7.1、四处版本号 |
| 2026-12-10 | **HTMLver beta 1.0** | 新增「查词」视图（第四个导航项）：`doLookup()` 用 `tokenize()` 校验单个英文单词后调 `openWord(norm(raw), raw, '')`，复用查词对话框与收藏链路；新增 `.lk-row/.lk-input` 样式；修复 `.icon-btn[hidden]` 未隐藏 | `floatin.html`（rail/bottomnav、`#view-lookup`、CSS、`doLookup()`、`bind()`）、README §1.2/§3.2/§3.6/§5/§7.1、TECHNICAL §0/§1/§3/§4/§5/§7.7/§8/§9、CONTEXT §3/§4/§6、四处版本号 |

---

## 5. 待办与可选优化

按"收益 / 风险"排序，均未实现：

| # | 项 | 收益 | 风险 / 成本 |
|---|---|---|---|
| 1 | **多语言支持**（先加 `lang` 字段与语言选择器，再抽 `tokenizers`/`STOP[lang]`） | 项目核心方向 | 高：分词、停用词、词典源、语境边界、排序全要重做，见 TECHNICAL §7.8 |
| 2 | 生词本释义回填（重新查词后更新 gloss/phonetic） | 数据更准 | 低：加一个「更新释义」入口 |
| 3 | `renderReader()` 改为局部更新 class（单词操作不再全量重建） | 长文操作更跟手 | 中：需维护 token → DOM 映射 |
| 4 | 复习模式（遮挡释义、随机抽卡） | 学习闭环 | 中：新增一个视图 |
| 5 | `lookup()` 首变体网络错误后继续尝试后续变体 | 略提升查词成功率 | 低 |
| 6 | `highlightCtx()` 修撇号转义问题 | 高亮更稳 | 低 |
| 7 | 其他技术栈版本（桌面 / 移动 / 服务端） | 多端可用 | 高：需重新设计数据同步与词典离线方案 |
| 8 | 查词结果离线缓存批量预取 / 导入导出释义缓存 | 弱网可用 | 中：体积会涨 |
| 9 | 文章历史支持重命名与全文搜索 | 多篇管理 | 低 |
| 10 | 一键复制生词表 / 分享为纯文本 / 导出 Anki | 便于交流 | 低 |
| 11 | 窄屏（≤600px）让 `#btnParse` 独占一行并拉满宽度 | 输入卡底部换行更整齐、主按钮更醒目（`HTMLver beta 0.3` 实测 375px 下按钮与「清空」同排第二行，功能正常但视觉偏弱） | 低：一条 `@media(max-width:600px)` 规则；需同步 TECHNICAL §3.3 断点表 |

---

## 6. 文档分工速查

| 我想知道… | 看哪个文件 |
|---|---|
| 这软件怎么用？某个按钮是干嘛的？ | `README.md` |
| 不读文章只想查一个词？ | `README.md` §3.6 |
| 版本号怎么编？为什么叫 beta 0.2？ | `README.md` §1.1 / `TECHNICAL.md` §0.1 |
| 某个功能是怎么实现的？函数在哪？ | `TECHNICAL.md` |
| 怎么加图标 / 加词典 / 加设置项 / 调动画？ | `TECHNICAL.md` §7 扩展指南 |
| 多语言要改哪些地方？ | `TECHNICAL.md` §7.8 |
| 为什么这里这么写？有什么坑？ | `TECHNICAL.md` §8 已知限制 |
| 改名 / 改版本要动哪几处？ | `TECHNICAL.md` §0.2 / §7.7 |
| 我要在新会话里继续开发 | 本文件 §3 |
| 上次改了什么、还剩什么没做 | 本文件 §4 / §5 |
| 对话结束后要检查什么文档 | 本文件 §0 |
