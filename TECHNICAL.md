# 浔雨浮词 FloatIn · 技术文档（HTMLver）

> 对应 **`HTMLver beta 1.0`**（2026-12-10）· 单文件 `floatin.html`
> 面向维护者：技术选型、架构分层、关键实现、扩展方式、已知坑。
> 使用方法见 [README.md](README.md)；换会话继续开发见 [CONTEXT.md](CONTEXT.md)。

---

## 0. 一分钟速览

| 项 | 值 |
|---|---|
| 产品名 | **浔雨浮词 FloatIn** —— 多功能多语言词汇辅助记忆工具 |
| 本文档对应版本 | **`HTMLver beta 1.0`**（版本体系见 §0.1） |
| 交付形态 | 单个 `floatin.html`（1448 行 / 约 79 KB），HTML + CSS + JS 全内联 |
| 技术栈 | 原生 HTML5 / CSS3 / JavaScript（ES2020+），**无框架、无构建、无 npm、无外部资源** |
| 外部依赖 | 仅 1 个运行时 HTTP 接口：`https://api.dictionaryapi.dev/api/v2/entries/en/{word}` |
| 语言支持 | **仅英语**（多语言为路线图，改造清单见 §7.8） |
| 存储 | `localStorage` 5 个键（`wb:` 前缀），纯客户端 |
| 图标 | 内联 Material Icons 的 SVG path（`I` 常量表 + `icon()`） |
| 字体 | 系统字体栈：Segoe UI / system-ui / Roboto / PingFang SC / Microsoft YaHei |
| 设计语言 | Material Design 3（色彩令牌 + 圆角 + 海拔阴影 + 水波纹 + 底部导航） |
| 兼容目标 | Chrome / Edge / Firefox / Safari 现代版；`file://` 与 http(s) 均可 |

**为什么是单文件**：用户双击就能用，不需要安装、不需要服务器、不需要联网（除了查词），也便于在 U 盘 / 聊天窗口里直接传。代价是所有代码共享一个全局作用域、无法模块化，见 §8。

### 0.1 版本体系与命名约定

项目会并行维护多个技术栈实现，**版本号必须自带技术栈前缀**：

```
<技术栈标识> <阶段> <主>.<次>
   HTMLver      beta    1.0     ← 当前
   Desktopver           1.0     ← 规划中（稳定版省略阶段）
```

| 规则 | 说明 |
|---|---|
| 格式 | `技术栈` + `阶段`（alpha / beta / 稳定则省略）+ `主.次` |
| 引用 | 任何时候提到版本都必须带技术栈前缀，`1.0` 单独出现是无效引用 |
| 命名 | 技术栈标识以 `ver` 结尾（`HTMLver` / `Desktopver` / `Mobilever` / `Serverver`） |
| 显示位置 | 设置页「关于」卡片、`README.md` 顶部与版本历史、本文件顶部、`CONTEXT.md` §2/§3/§4 |
| 变更时机 | 新增功能模块、品牌重塑、版本体系调整、语言能力落地时升主版本；修 bug、微调交互升次版本 |

历史对照：`HTMLver beta 0.2` 是**品牌重塑后的第一个版本**，功能等同前身「英语生词本 WordBook」的 v1.2。前身版本号（v1.0–v1.2）已停用，仅作为历史记录保留在 `README.md` §7.2。

### 0.2 品牌重塑涉及的位置（2026-12-10）

改名不是全局替换，以下几处是**刻意保留**的：

| 位置 | 处理 | 原因 |
|---|---|---|
| `<title>` | 改为「浔雨浮词 · FloatIn」 | 品牌可见处 |
| 顶栏 `.appbar-title` | 改为「浔雨浮词」 | 品牌可见处 |
| 设置页「关于」 | 改为 `浔雨浮词 FloatIn · HTMLver beta 0.2`（当时的版本号，现为 `HTMLver beta 1.0`） | 版本唯一权威显示处 |
| 导出 JSON 的 `app` | `'wordbook'` → `'floatin'`，`version: 2 → 3` | 导入端不校验该字段，旧备份仍可导入 |
| **localStorage 键名 `wb:`** | **不改** | 改了等于让所有用户丢数据。见下方警告 |
| CSS 类名 / 函数名 / `K` 对象键名 | **不改** | 内部实现，改名只有风险没有收益 |
| 文件名 | `wordbook.html` → `floatin.html` | 对外交付物，随品牌走 |

> ⚠️ **`wb:` 前缀是硬约束**。`wb:words` / `wb:history` / `wb:settings` / `wb:draft` / `wb:defcache` 五个键承载着用户的全部数据。任何情况下都不要为了"命名统一"而改前缀 —— 那是一次静默的数据清除。

---

## 1. 文件结构

`floatin.html` 由五个逻辑段顺序组成（物理上是同一个文件）：

```
<!DOCTYPE html>
<head>
  <meta> charset / viewport / color-scheme / theme-color
  <link rel="icon">  data:image/svg+xml 内联 SVG favicon
  <style>  ← 约 310 行 CSS，见 §3
<body>
  <header class="appbar">            固定顶栏（标题 + 主题按钮）
  <nav class="rail">                 宽屏侧边导航（≥840px）
  <main id="main"><div class="wrap">
    <section id="view-reader">       文章页（输入卡 / 历史卡 / 结果卡）
    <section id="view-vocab">        生词本页
    <section id="view-lookup">      查词页（单输入框 + 校验提示）
    <section id="view-settings">    设置页
  </div></main>
  <nav class="bottomnav">            窄屏底部导航（<840px）
  <button id="fab">                  悬浮「解析文章」
  <div id="scrim"> + <div id="dlg">  查词对话框
  <div id="cfScrim"> + <div id="cfDlg"> 确认框
  <div id="snack">                   Snackbar
  <noscript>
  <script>  ← 约 890 行 JS，见 §4
```

DOM 层级与定位：

```
body（overflow:hidden，高度 100%）
├─ header.appbar        position:fixed; top:0; height:64px; z-index:90
├─ nav.rail             fixed left 88px; top:64px; bottom:0; z-index:80; 默认 display:none
├─ main#main            fixed 滚动容器; top:64px; left:0|88px; z-index:auto; overflow-y:auto
│   └─ .wrap            max-width:940px; margin:auto
│       └─ section.view  display:none；.active → display:block
├─ nav.bottomnav        fixed bottom; height:80px + safe-area; z-index:80; ≥840px 隐藏
├─ button#fab           fixed 右下; z-index:70
├─ #scrim               fixed inset:0; z-index:110
├─ #dlg                 fixed 居中; z-index:120
└─ #snack               fixed 底部; z-index:130
```

要点：

- 滚动容器是 `#main` 而不是 `body`，这样顶栏 / 导航 / FAB 固定，切换视图时 `main.scrollTop = 0` 复位。
- `.view` 用 `display:none` 切换（而非 `visibility`），保证隐藏视图不占布局、不参与动画。
- 两套弹层（查词 `#dlg` / 确认 `#cfDlg`）共用同一套 `.overlay-scrim` 与 `.dlg` 样式，元素各自独立，因此 `z-index` 严格分层：FAB 70 < 导航 80 < 顶栏 90 < 遮罩 110 < 对话框 120 < Snackbar 130。
- **解析入口有两个且等价**：`#btnParse`（输入卡 `.card-foot` 内的 filled 主按钮）随 `#editCard` 的 `hidden` 自然显隐；`#fab`（右下角悬浮）由 `setView()` / `showResult()` / `showEdit()` 里的 `fab.hidden` 单独控制。两者都只调 `parseArticle()`，维护时不要只改其中一条显隐逻辑。
- **四个视图共用一套命名约定**：rail 与 bottomnav 各有一组 `.nav-item[data-view]`，`setView(v)` 用 `id="view-" + v` 找对应 `.view`。新增视图要同时在两处导航加按钮；`fab.hidden = !(v === 'reader' && !parsed)` 让非文章页自动隐藏悬浮按钮，无需为新视图单独写显隐逻辑。

---

## 2. 设计令牌与主题

### 2.1 令牌体系

`:root` 定义浅色，`[data-theme="dark"]` 整体覆盖深色。全套 MD3 语义色：

| 令牌组 | 键 |
|---|---|
| 主色 | `--primary` `--on-primary` `--primary-container` `--on-primary-container` |
| 次色 | `--secondary` `--secondary-container` `--on-secondary-container` |
| 第三色 | `--tertiary` `--tertiary-container` `--on-tertiary-container` |
| 表面 | `--surface` `--surface-container-lowest/-low/-/-high/-highest` `--on-surface` `--on-surface-variant` |
| 轮廓 | `--outline` `--outline-variant` |
| 错误 | `--error` `--on-error` `--error-container` `--on-error-container` |
| 反色 | `--inverse-surface` `--inverse-on-surface` `--inverse-primary` |
| 其他 | `--scrim` `--e1` `--e2` `--e3`（三档海拔阴影） |

语义分工：`primary` 表示"已收藏"，`tertiary` 表示"已掌握"，`error` 只用于危险操作与角标。**改配色时必须两套同时改**，否则深色模式会露出浅色残留。

### 2.2 主题切换实现

```js
const mq = matchMedia('(prefers-color-scheme: dark)');
function applyTheme(){
  const dark = settings.theme === 'dark' || (settings.theme === 'system' && mq.matches);
  document.documentElement.dataset.theme = dark ? 'dark' : 'light';
  $('#themeBtn').innerHTML = icon(dark ? 'light_mode' : 'dark_mode', 22);
  $('meta[name="theme-color"]').setAttribute('content', dark ? '#121318' : '#FAF8FF');
  $$('input[name="theme"]').forEach(r => r.checked = r.value === settings.theme);
}
mq.addEventListener('change', () => { if(settings.theme === 'system') applyTheme(); });
```

- 顶栏按钮是**二态循环**（浅 ↔ 深），不经过 `system`；设置页是**三态单选**。两者共用 `settings.theme`，所以顶栏点一下会把 `system` 覆盖成具体值 —— 这是有意的（用户主动表态了）。
- `body` 上有 `transition: background .25s, color .25s`，令牌切换时颜色平滑过渡。

---

## 3. CSS 架构

按注释分区，顺序为：

| # | 区块 | 关键选择器 |
|---|---|---|
| 1 | MD3 令牌 | `:root` / `[data-theme="dark"]` |
| 2 | 基础 | `*{box-sizing}` `html` `body` `svg` `button` `::selection` `::-webkit-scrollbar*` `:focus-visible` |
| 3 | 顶栏 / 导航 | `.appbar` `.appbar-title` `.rail` `.bottomnav` `.nav-item` `.nav-pill` `.badge` `#main` `.wrap` `.view` |
| 4 | 通用组件 | `.btn`(+`.filled/.tonal/.outlined/.text`) `.icon-btn` `.icon-btn[hidden]` `.fab` `.fab[hidden]` `.rip` `.ripple` `.card` `.card-head` `.seg` `.switch` `.sw-track/.sw-thumb` `.radio-row` `.r-dot` `.row` `.lin-prog` `.group-title` `.hint` |
| 5 | **查词** | `.lk-row` `.lk-input`(+`:focus` / `::placeholder`) |
| 6 | 阅读（文章） | `#ta` `.card-foot` `.toolbar` `#counts` `.seg-row` `.sw-group` `#readerSplit` `.panel` `.para` `.tok` `.wchip` `.notice` |
| 7 | 生词本 | `.searchbar` `.vocab-toolbar` `#vocabStats` `#vocabBar` `.vcard` `.v-*` `.m-badge` `mark` `.empty` |
| 8 | 文章历史 | `.hist-card` `.hist-row` `.h-*` |
| 9 | 设置 | `.set-card` |
| 10 | 对话框 | `.overlay-scrim` `.dlg` `.dlg-head/-body/-links/-foot` `.pos-block/.pos-chip` `.chip-link` `.dlg-msg` `#cfDlg` |
| 11 | Snackbar | `#snack` `#snackMsg` `#snackAct` |
| 12 | 动画 | `@keyframes viewIn/itemIn/fabIn` + 各页 stagger 规则 |

### 3.1 按钮体系

`.btn` 是基类（40px 高、20px 圆角、透明底、primary 文字），修饰类叠加：

```css
.btn.filled   { background:var(--primary);  color:var(--on-primary) }
.btn.tonal    { background:var(--secondary-container); color:var(--on-secondary-container) }
.btn.outlined { border:1px solid var(--outline) }
.btn.text     { padding:0 14px }
```

`.icon-btn`（40px 圆形）、`.fab`（56px 高、16px 圆角、带阴影）、`.seg`（分段控件，`button.sel` 选中态）、`.row`（设置页整行可点项，带 hover 遮罩）、`.switch` / `.radio-row`（原生控件 + 自绘轨道，**真实 input 用 `opacity:0;width:0` 隐藏但保留可访问性**）。

> **`.sw-thumb` 尺寸不变式**：未选中 `16×16`、选中 `24×24`，两个状态的 `width` 与 `height` 必须成对修改。thumb 靠 `top:50% + translateY(-50%)` 垂直居中、`left` 控制水平位置；只改 `width` 会让 `border-radius:50%` 把正圆拉成椭圆（`HTMLver beta 0.4` 已修复，见 §8.2 对照）。

hover 效果统一用伪元素遮罩，不用 `filter` 或改 `background`：

```css
.btn::before{content:"";position:absolute;inset:0;background:currentColor;opacity:0;transition:opacity .15s}
.btn:hover::before{opacity:.08}
```

这样不破坏原有背景色，且深浅色自动适配。

### 3.2 水波纹

全局 `pointerdown` 委托，只对 `.rip` 生效：

```js
const d = Math.max(r.width, r.height) * 2.2;
s.style.cssText = `width:${d}px;height:${d}px;left:${e.clientX - r.left - d/2}px;top:...`;
// .ripple 有 animation:rip .55s ease-out forwards，600ms 后 remove()
```

`.rip` 必须同时具备 `position:relative; overflow:hidden`（已写在 `.rip` 规则里），否则涟漪会溢出。**新增可点元素若想要水波纹，加 `rip` 类即可。**

### 3.3 响应式断点

| 断点 | 变化 |
|---|---|
| **≤600px** | `.dlg` 变底部抽屉：`left:0;right:0;bottom:0;top:auto;transform:translateY(40px);width:100%;border-radius:28px 28px 0 0;max-height:90dvh`；打开时 `translateY(0)` |
| **≥840px** | `.rail{display:flex}` `.bottomnav{display:none}` `#main{left:88px;padding:24px 32px 40px}` `.fab{right:40px;bottom:32px}` `#snack{bottom:28px}` |
| **≥1100px** | `#readerSplit{grid-template-columns:minmax(0,1fr) 350px}`；`.mode-text #listOut` 与 `.mode-list #textOut` 强制 `display:block`；`#segView{display:none}` |

`#readerSplit` 默认是单列 grid，靠 `mode-text` / `mode-list` 两个类在窄屏下隐藏其中一栏：

```css
#readerSplit.mode-text #listOut{display:none}
#readerSplit.mode-list #textOut{display:none}
```

宽屏下媒体查询覆盖上面两条，实现"自动双栏"。

### 3.4 动画系统（前身 v1.2 引入）

**三个关键帧，都只写 `from`**（终态 = 元素自然状态，避免动画结束后属性残留）：

```css
@keyframes viewIn{from{opacity:0;transform:translateY(14px)}}
@keyframes itemIn{from{opacity:0;transform:translateY(10px) scale(.985)}}
@keyframes fabIn {from{opacity:0;transform:scale(.85) translateY(8px)}}
```

**stagger（依次入场）** 靠子项上的内联 CSS 变量 `--i`：

```css
#view-vocab.anim-on .vcard{animation:itemIn .34s cubic-bezier(.2,0,.2,1) backwards;
                            animation-delay:calc(var(--i,0)*35ms)}
```

`--i` 由 JS 写入，上限 12（`Math.min(i, 12)`），避免长列表末项延迟几秒。

**四组触发点**（`anim-on` 类加在容器上，命中所有子项）：

| 容器 | 子项 | 延迟步长 | 何时加 |
|---|---|---|---|
| `#view-vocab` | `.vcard` | 35ms | `setView('vocab')` |
| `#view-settings` | `.card` | 45ms | `setView('settings')` |
| `#resultCard` | `.panel` 38ms / `.wchip` 30ms | — | `showResult()` / 切原文·单词模式 / 切筛选开关 |
| `#histCard` | `.hist-row` | 35ms | `showEdit()` |

**`playAnim()` 是核心技巧**：

```js
function playAnim(el){
  if(!el) return;
  el.classList.remove('anim-on');
  void el.offsetWidth;              // 强制回流，让类移除生效，否则连续两次调用不会重播
  el.classList.add('anim-on');
  clearTimeout(el._animT);
  el._animT = setTimeout(() => el.classList.remove('anim-on'), 950);
}
```

- **为什么要摘除类**：数据变更（搜索、收藏、删除）会重渲染列表，若 `anim-on` 常驻，新 DOM 节点一插进来就会重新播入场动画 → 满屏闪烁。950ms 后摘除，之后重渲染不再触发。
- **为什么要强制回流**：`classList.remove` 后立刻 `add`，浏览器可能合并处理，动画不会重播。
- **`backwards` 填充模式**：`animation-fill-mode: backwards` 让元素在 `animation-delay` 期间就保持 `from` 状态（不可见），否则 stagger 期间会先显示后消失。

**页面切换入场**：

```css
.view.active{animation:viewIn .32s cubic-bezier(.2,0,.2,1) backwards}
.view.anim-off.active{animation:none}
```

**弹层开关**通过根元素属性控制：

```css
html[data-dlg-anim="off"] .dlg,
html[data-dlg-anim="off"] .overlay-scrim,
html[data-dlg-anim="off"] #snack{transition:none}
html[data-dlg-anim="off"] .fab{animation:none}
```

**降级**（写在最前面，`!important` 压过一切）：

```css
@media (prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important;animation:none!important}}
```

### 3.5 查词页样式（`HTMLver beta 1.0` 新增）

查词页只新增两条规则，其余复用 `.card` / `.card-head` / `.btn.filled` / `.hint`：

```css
.lk-row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.lk-input{flex:1;min-width:150px;height:40px;border:1px solid var(--outline-variant);
          border-radius:20px;padding:0 18px;background:var(--surface-container-lowest);
          color:var(--on-surface);font:inherit;font-size:15px;outline:0;
          transition:border-color .15s,box-shadow .15s}
.lk-input:focus{border-color:var(--primary);box-shadow:0 0 0 1px var(--primary)}
.lk-input::placeholder{color:var(--on-surface-variant)}
```

- `flex-wrap:wrap` + `min-width:150px` 让 375px 窄屏下输入框与按钮自动换行，不溢出卡片。
- 颜色全部走令牌（`--surface-container-lowest` / `--on-surface` / `--primary`），深浅色自动适配，**不需要**额外写 `[data-theme="dark"]` 覆盖。
- 校验提示 `#lookupHint` 用内联 `color:var(--error)` + `hidden` 属性显隐；`.hint` 没有 `display` 声明，UA 的 `[hidden]{display:none}` 能正常生效 —— 这与 `.icon-btn` 的情况不同（见 §8.2）。

---

## 4. JavaScript 架构

### 4.1 分区顺序

```
'use strict'
├─ 工具        $  $$  esc  escRe  uid  debounce  fmtDate  LS  K
├─ 图标        I  icon()
├─ 常量        STOP  SITES  SAMPLE
├─ 状态        words settings draft defCache articles index parsed view cur reqId P vocabState
├─ 元素        main fab ta editCard resultCard textOut listOut split scrim dlg dlg* cf* snack*
├─ 解析        tokenize norm splitBlocks contextFor parseArticle tokClass buildText buildList
│              renderReader showResult showEdit
├─ 历史        makeTitle saveToHistory renderHistory clearHistory
├─ 生词        addWord removeWord toggleMastered updateBadge highlightCtx vocabCard renderVocab
├─ 词典        processEntry pruneCache defsHTML lookup renderEntry renderError
├─ 对话框      openDlg closeDlg doLookup openWord syncDlgButtons
├─ 弹层        confirmDlg closeCf toast
├─ 主题        mq applyTheme
├─ 动画        applyAnimFlags playAnim
├─ 视图        setView
├─ 事件        bind()  mark()  downloadBlob()  speak()  updateTaStats()  importData()  exportCsv()
└─ 初始化      init()
```

**所有代码在全局作用域**（无 IIFE、无模块）。新增标识符前先搜一遍，避免与 `$` `esc` `icon` `cur` `P` `K` 这类短名冲突。

### 4.2 工具函数

```js
const $  = (s, r=document) => r.querySelector(s);
const $$ = (s, r=document) => [...r.querySelectorAll(s)];
const esc = s => String(s??'').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const escRe = s => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2,8);
const debounce = (fn, ms) => { let t; return (...a) => { clearTimeout(t); t = setTimeout(() => fn(...a), ms); }; };
```

**`esc()` 是安全底线**：所有插进 `innerHTML` 的用户数据（单词、释义、上下文、历史标题）都必须先 `esc`。`highlightCtx()` 是唯一允许输出 `<mark>` 标签的地方，它先 `esc` 再做受控替换。

`LS` 封装了容错：

```js
const LS = {
  get(k, d){ try{ const v = localStorage.getItem(k); return v == null ? d : JSON.parse(v); }catch(e){ return d; } },
  set(k, v){ try{ localStorage.setItem(k, JSON.stringify(v)); return true; }
            catch(e){ toast('保存失败：浏览器存储不可用或已满'); return false; } }
};
```

隐私模式 / 配额满时 `set` 会抛异常 → 被 catch → Snackbar 提示，不会中断流程。

### 4.3 状态

```js
let words    = LS.get(K.words, []);          // 生词数组
let settings = Object.assign({theme:'system', hideStop:false, onlyNew:false}, LS.get(K.settings, {}));
settings.anim = Object.assign({reader:true, vocab:true, settings:true, dialog:true}, settings.anim || {});
let draft    = LS.get(K.draft, '');           // 文章草稿
let defCache = LS.get(K.cache, {});          // 释义缓存
let articles = LS.get(K.history, []);        // 文章历史
let index    = new Map();                    // base → words item，派生索引
let parsed   = false;                        // 当前是否处于"已解析"状态
let view     = 'reader';                     // 当前视图
let cur      = null;                        // 对话框当前单词 {base, raw, ctx, entry}
let reqId    = 0;                            // 查词请求序号（防竞态）
let P        = {tokens:[], blocks:[], uniq:new Map(), total:0};   // 解析结果
let vocabState = {query:'', sort:'recent', status:'all'};           // 生词本页 UI 状态（不持久化）
```

**设计原则：`words` 是唯一真源，`index` 是它的加速索引。** 两者必须严格同步：

| 操作 | words | index |
|---|---|---|
| `addWord` | `unshift(item)` | `index.set(base, item)` |
| `removeWord` | `splice(i,1)` | `index.delete(base)` |
| 导入合并 | `push` 新增 | 末尾统一 `rebuildIndex()` |
| 清空 | `words = []` | `index.clear()` |
| 撤销删除 | `splice(i,0,item)` | `index.set(base, item)` |

任何一处漏掉 `index` 更新，表现为「原文高亮不消失」或「重复加入同一个词」。

**`settings` 只做顶层浅合并 + `anim` 二次深合并**：

```js
settings = Object.assign({theme, hideStop, onlyNew}, LS.get(K.settings, {}));
settings.anim = Object.assign({reader:true,...}, settings.anim || {});
```

这样前身 v1.2 引入的 `anim` 字段在老配置（v1.1 备份）里缺失时能拿到默认值，不会出现 `settings.anim.reader` 为 `undefined`。

### 4.4 数据结构

**生词项**

```js
{
  id: 'lxyz...abc',     // uid()
  base: 'reluctant',    // 规范化词形，唯一键
  word: 'reluctant',    // 原文中的显示形式
  phonetic: '/rɪˈlʌktənt/',
  gloss: 'unwilling and hesitant to do something',
  context: 'He was a quiet, patient man, reluctant to waste...',
  addedAt: 1732512000000,
  mastered: false
}
```

`gloss` 取首条释义、截断 160 字符（`addWord` 时 `firstDef.d.slice(0,160)`）。

**文章历史项**

```js
{ id, title, text, addedAt, wordCount }   // text 存 trim 后的全文，去重按它比较
```

**解析结果 `P`**

```js
P = {
  tokens: [{raw, start, end, base, ctx}],   // 全文词序列（含位置，用于渲染偏移）
  blocks: [{s, e, text}],                  // 段落（按 \n{2,} 切）
  uniq:   Map<base, {raw, count, ctx}>,    // 去重词表（保持插入顺序）
  total:  tokens.length
}
```

`P.tokens` 与 `P.blocks` 共享同一套**全文绝对偏移**，`buildText()` 据此把 token 分配到对应段落里（`t.start - b.s` 转段落内偏移）。

**localStorage 键**

| 键 | 类型 | 内容 | 上限 |
|---|---|---|---|
| `wb:words` | `Array` | 生词 | 无（受浏览器配额限制，通常 5 MB） |
| `wb:history` | `Array` | 文章历史 | 30 篇 |
| `wb:settings` | `Object` | `{theme, hideStop, onlyNew, anim{reader,vocab,settings,dialog}}` | — |
| `wb:draft` | `string` | 文章草稿 | 无（单篇） |
| `wb:defcache` | `Object` | `{base:{t, entry\|null}}` | 400 条 → 裁到 350 |

### 4.5 解析流水线

```
parseArticle(silent)
  ├─ tokenize(text)          正则 → [{raw,start,end}]
  ├─ 若无 token → toast 返回
  ├─ splitBlocks(text)       按 \n{2,} → [{s,e,text}]
  ├─ 遍历 toks：
  │    t.base = norm(t.raw)
  │    t.ctx  = contextFor(text, t.start, t.end)
  │    累加 uniq（首个出现者保留 raw 与 ctx）
  ├─ P = {...}; parsed = true
  ├─ saveToHistory(text, toks.length)
  └─ showResult() → renderReader() → buildText() + buildList()
```

**`norm()`** —— 一切归一化的入口：

```js
function norm(raw){
  let s = String(raw).toLowerCase().replace(/\u2019/g, "'");
  if(s.endsWith("'s")) s = s.slice(0, -2);   // 剥所有格
  return s.replace(/^['\-]+|['\-]+$/g, ''); // 剥首尾连字符/撇号
}
```

注意：`don't` → `don't`（`'` 在中间，保留）。但 `STOP` 集里同时放了 `don`、`don't`、`o'clock` 等形式，所以这些缩写都能被识别为停用词。

**`contextFor(text, s, e)`** —— 取单词所在句子：

1. 从 `s` 向前扫到 `.!?\n` 为止，从 `e` 向后扫到 `.!?\n`（含该标点）。
2. 压缩空白、trim。
3. 若超过 220 字符：以词为中心取 `[rel-90, rel+len+110]` 窗口，并向两侧扩展到空白边界，加 `…` 省略号。

**`buildText()`** —— 原文渲染：

```js
P.blocks.forEach(b => {
  const p = <p class="para">;
  // 用一个游标 ti 顺序消费 P.tokens（tokens 已按 start 排序）
  while(ti < toks.length && t.start < b.e){
    补 b.text.slice(pos, rs) 文本节点;
    建 <button class="tok rip {classes}">text=t.raw</button>;
    dataset.base/raw/ctx = ...;   // 事件委托靠它
  }
});
```

- `t.start >= b.e` 是段落边界判断，靠 tokens 的有序性保证正确性。
- `P.tokens.length > CAP(12000)` 时截断并追加 `.notice` 提示。
- **性能**：用 `DocumentFragment` 一次性挂载，12k 个按钮不会卡死（实际单篇 1k 词很流畅）。

**`buildList()`** —— 去重词表，先按开关过滤（`hideStop` / `onlyNew`），再渲染 `wchip`，`--i` 上限 12。全被过滤掉时显示「当前筛选条件下没有单词」。

**`tokClass(t)`** —— 状态类拼装，注意顺序与叠加：

```js
let c = '';
if(it) c += it.mastered ? 'done' : 'saved';   // 二选一
if(stop) c += ' stop';                         // 可叠加
if(settings.onlyNew && it) c += ' faded';
if(settings.hideStop && stop) c += ' faded';
```

即：已收藏的常见词同时是 `saved stop`，视觉上 saved 优先（CSS 里 `.tok.saved` 在 `.tok.stop` 之后定义，同为单类选择器时后者优先级相同 → 由书写顺序决定，`.stop` 只改 color，不影响 saved 的背景）。

### 4.6 词典查询

**变体链**：

```js
const variants = [...new Set([base, base.replace(/-/g,''), base.replace(/'/g,''), base.split('-')[0]].filter(v => v))];
```

`well-known` → `wellknown` → `well-known` → `well`。逐个请求，404 则 `continue` 下一个。

**缓存**：

```js
const cached = defCache[base];            // 注意：缓存键是 base，不是变体
if(cached){ renderEntry(cached.entry, id); return; }
...
defCache[base] = {t: Date.now(), entry};   // 成功时写缓存（键仍是原始 base）
```

这样 `well-known` 查一次后，下次点 `wellknown` 会命中不同键 → 各自查。这是**有意的**：变体是回退手段，不应污染彼此的缓存语义。

404 也缓存（`entry: null`），避免对同一个错词反复发请求。

**缓存裁剪**：超 400 条时按 `t` 升序删到 350 条（`pruneCache` 在每次写缓存后调用）。

**竞态防护**：`reqId` 是自增序号。

```js
const id = ++reqId;
// 每个 await 之后：if(id !== reqId) return;
```

快速点 A → B 时，A 的响应到达后发现 `reqId` 已变，直接丢弃，不会覆盖 B 的显示。

**`processEntry(data)`** —— API 返回结构降噪：

```js
{
  phonetic: '/rɪˈlʌktənt/',   // 首个非空 en.phonetic 或 phonetics[].text
  audio: 'https://...',        // 首个非空 phonetics[].audio
  meanings: [{pos, defs:[{d, ex}, ...]}]   // ≤4 词性 × ≤3 释义
}
```

音标在 `renderEntry` 里做了一次**幂等包裹**：

```js
dlgPhon.textContent = ph ? (ph.startsWith('/') ? ph : '/' + ph + '/') : '';
```

因为 API 有时返回带斜杠的（`/rɪˈlʌktənt/`）有时不带（`rɪˈlʌktənt`），早期版本无条件加斜杠导致 `//...//`（v1.1 已修）。

**朗读降级链**：`entry.audio` → `new Audio(url).play()` → 失败 → `speechSynthesis`（`lang='en-US'`, `rate=0.92`，先 `cancel()` 防止排队）。

### 4.7 对话框状态机

```js
openWord(base, raw, ctx)
  ├─ cur = {base, raw, ctx, entry:null}
  ├─ 填词头、清空音标、显示 indeterminate 进度条
  ├─ $$('#dlgLinks a').forEach(a => a.href = a.dataset.tpl.replace('{w}', encodeURIComponent(base)))
  ├─ syncDlgButtons()
  ├─ openDlg()  → .dlg.open + scrim.show
  └─ lookup(base)
```

`closeDlg()` 会**同时** `cur = null; reqId++` —— 后者是必要的：让在途请求的回调全部作废，避免对话框已关闭还被写入内容。

`syncDlgButtons()` 根据 `index.has(cur.base)` 切换主按钮：

| 状态 | 主按钮 | 星标 |
|---|---|---|
| 未收藏 | `.btn.filled`「加入生词本」 | 隐藏 |
| 已收藏未掌握 | `.btn.tonal`「移出生词本」 | `star_border` |
| 已收藏已掌握 | `.btn.tonal`「移出生词本」 | `star`（`.on`） |

`addWord` / `removeWord` / `toggleMastered` 结尾都会调 `syncDlgButtons()`，所以点完按钮 UI 立即自洽。

### 4.8 Snackbar（含撤销）

```js
function toast(msg, actLabel, actFn, ms){
  snackMsg.textContent = msg;
  if(actLabel){ snackAct.hidden = false; snackAct.textContent = actLabel; snackFn = actFn; }
  else { snackAct.hidden = true; snackFn = null; }
  snack.classList.add('show');
  clearTimeout(snackT);
  snackT = setTimeout(() => snack.classList.remove('show'), ms || (actLabel ? 6000 : 3200));
}
```

- 带操作按钮时存活 **6 秒**（给用户时间点），不带时 3.2 秒。
- 撤销的实现：删除前记下 `i`（原索引）和 `item`，撤销时 `splice(min(i, length), 0, item)` 插回并重建 `index`。

```js
function removeWord(base){
  const i = words.findIndex(w => w.base === base);
  ...
  const [item] = words.splice(i, 1);
  index.delete(base);
  ...
  toast('已移出「' + item.word + '」', '撤销', () => {
    words.splice(Math.min(i, words.length), 0, item);
    index.set(base, item);
    ...
  });
}
```

**必须在 `splice` 之后立即取 `item`**，因为 `words` 已变。历史删除（`histList` 点击）用同样手法。

### 4.9 视图切换

```js
function setView(v){
  view = v;
  $$('.view').forEach(s => s.classList.toggle('active', s.id === 'view-' + v));
  $$('.nav-item').forEach(b => b.classList.toggle('active', b.dataset.view === v));
  if(settings.anim[v]){                       // 注意：动画开关键与视图名同名
    if(v === 'reader') playAnim(parsed ? resultCard : $('#histCard'));
    else playAnim(document.getElementById('view-' + v));
  }
  fab.hidden = !(v === 'reader' && !parsed);
  main.scrollTop = 0;
}
```

- 导航按钮和 `.view` 靠 `data-view` / `id="view-xxx"` 的命名约定关联。
- `settings.anim` 的四个键（`reader/vocab/settings/dialog`）**刻意与视图名同名**，所以 `settings.anim[v]` 可以直接索引。
- `fab` 只在「文章页 + 未解析」时显示；`showResult()` 里也会 `fab.hidden = true`。
- **新增视图无需改 `setView()`**：`HTMLver beta 1.0` 增加 `lookup` 时只补了两处导航按钮与 `#view-lookup`，命名约定和 FAB 显隐条件自动生效。`settings.anim` 只有 `reader/vocab/settings/dialog` 四键，`settings.anim.lookup` 为 `undefined` → 查词页**不播 stagger**；但 `.view.active` 的整页 `viewIn` 入场动画是 CSS 层的，不受开关影响，照常播放。这是有意的：查词页只有一张卡片，不需要逐项入场，也没有为此新增设置项。

### 4.10 初始化顺序

```js
init()
  ├─ 注入静态图标：$$('[data-icon]').forEach(el => el.innerHTML = icon(el.dataset.icon, size))
  ├─ 生成在线词典链接（SITES → <a class="chip-link">）
  ├─ rebuildIndex()          ← 必须在任何 render 之前
  ├─ applyTheme(); applyAnimFlags()
  ├─ 回填阅读偏好开关
  ├─ ta.value = draft; updateTaStats()
  ├─ bind()                  ← 事件绑定一次，全部委托
  ├─ renderVocab(); renderHistory(); updateBadge()
  ├─ if(draft.trim()) parseArticle(true)  else showEdit()
  └─ setView('reader')
```

`parseArticle(true)` 的 `silent` 参数抑制「未识别到单词」提示 —— 首屏草稿为空白时不该弹错误。

---

## 5. 事件绑定全表

`bind()` 内按功能分组，**全部用事件委托**，重渲染后不需要重新绑定：

| 元素 | 事件 | 行为 |
|---|---|---|
| `.nav-item` | click | `setView(data-view)` |
| `#themeBtn` | click | 浅 ↔ 深切换（覆盖 `settings.theme`） |
| `input[name=theme]` | change | 三态单选 |
| `#fab` | click | `parseArticle()` |
| `#btnParse` | click | `parseArticle()` —— 输入卡片内的「解析文章」确认主按钮，与 `#fab` 双入口共用同一函数 |
| `#btnLookup` | click | `doLookup()` —— 查词页：校验单个英文单词后调 `openWord()` |
| `#lookupInput` | keydown `Enter` | 同上（回车即查，不提交表单） |
| `#btnEdit` | click | `parsed=false; showEdit(); ta.focus()` |
| `#btnClear` | click | 清空文本与草稿 |
| `#btnSample` | click | 填入 SAMPLE → 解析 |
| `#btnTxt` / `#fileTxt` | click / change | 触发 / 读取文件 → 解析 |
| `#ta` | input | **防抖 300ms** 存草稿 + 更新字数 |
| `#histList` | click | 委托：删（可撤销）/ 载入并解析 |
| `#segText` / `#segList` | click | 切换 `split.className` + `playAnim` |
| `#swHideStop` / `#swOnlyNew` | change | 写 `settings` → 重渲染 |
| `#setHideStop` / `#setOnlyNew` | change | 同上，并同步文章页开关 |
| `#setAnim*`（4 个） | change | 写 `settings.anim[k]` → `applyAnimFlags()` |
| `#textOut` / `#listOut` | click | 委托到 `[data-base]` → `openWord()` |
| `#vocabSearch` | input | **防抖 160ms** → `renderVocab()` |
| `#vocabList` | click | 委托：星标 / 删除 / 打开查词 |
| `#btnExport` / `#btnImport` / `#btnCsv` | click | 备份导入导出 |
| `#btnClearCache` / `#btnClearHistorySet` / `#btnClearAll` | click | 清除（后两者走确认框） |
| `#dlgSave` | click | 已收藏 → 移出；未收藏 → `addWord` |
| `#dlgStar` | click | `toggleMastered` |
| `#dlgAudio` | click | 音频 → TTS |
| `#dlgClose` / `#scrim` | click | `closeDlg()` |
| `#cfOk` / `#cfCancel` / `#cfScrim` | click | 确认框 |
| `document` | keydown `Escape` | 关闭对话框 + 确认框 |
| `document` | pointerdown | 水波纹（`.rip`） |

---

## 6. 渲染与更新策略

**没有虚拟 DOM，也没有响应式绑定** —— 采用「改数据 → 调用对应 render 函数」的手动同步：

| 数据变更 | 调用链 |
|---|---|
| 加入 / 移出 / 切掌握 | `persistWords()` → `updateBadge()` → `if(parsed) renderReader()` → `renderVocab()` → `syncDlgButtons()` |
| 导入 | `rebuildIndex()` → `persistWords()` → `renderVocab()` → `if(parsed) renderReader()` |
| 阅读偏好 | `persistSettings()` → `renderReader()`（重建两个列表） |
| 排序 / 筛选 / 搜索 | `renderVocab()`（列表、统计、进度条、空态一起重算） |
| 主题 | `applyTheme()`（只改 `data-theme`，CSS 自动生效） |
| 动画开关 | `applyAnimFlags()`（只改 class / dataset） |

`renderVocab()` 内部用 `innerHTML` 一次性替换整个列表（不是增量），因为列表规模小（几百条）且简单可靠。

**`renderReader()` 会重建整篇原文的 12k 个按钮** —— 这是当前最重的操作。它被调用于：解析完成、加入/移出单词、切掌握、改筛选开关。单词操作时会有一次全量重建，1000 词文章约 10–20ms，可接受；若将来要支持超长文，需要优化为「只改受影响按钮的 class」。

---

## 7. 扩展指南

### 7.1 加图标

```js
// 1. 在 I 表加 path（Material Icons 的 d 属性）
const I = { ..., my_icon: 'M3 3h18v18H3z' };

// 2a. 静态位置用 data-icon，init() 会自动注入
<span data-icon="my_icon" data-size="20"></span>

// 2b. 动态位置用 icon()
element.innerHTML = icon('my_icon', 18);
```

`data-icon` 的注入只在 `init()` 时执行一次，**动态生成的 DOM 必须显式调 `icon()`**（`vocabCard()`、`renderHistory()` 里都是这么做的）。

### 7.2 加在线词典

```js
const SITES = [
  ['剑桥', 'https://dictionary.cambridge.org/dictionary/english/', ''],
  ['有道', 'https://www.youdao.com/result?word=', '&lang=en'],
  ['必应', 'https://www.bing.com/dict/search?q=', ''],
  ['韦氏', 'https://www.merriam-webster.com/dictionary/', ''],
];
```

格式 `[名称, URL前缀, URL后缀]`，单词会 `encodeURIComponent` 后插入中间。`init()` 遍历生成 `.chip-link`，点击时用 `dataset.tpl.replace('{w}', ...)` 更新 href。

### 7.3 加设置项（含开关）

四步，参考 `applyAnimFlags()`：

1. 在 `settings` 默认对象里加字段（`Object.assign({...默认}, LS.get(...))`）。
2. 在 `#view-settings` 里加 HTML（`<label class="switch">` 或 `<label class="radio-row">`）。
3. 在 `bind()` 里加 `change` 监听 → 写 `settings` → `persistSettings()`。
4. 写一个 `applyXxxFlags()` 负责「把 settings 同步到 DOM」，并在 `init()` 里调一次。

### 7.4 改停用词

`STOP` 是一个大字符串按逗号 split 成的 Set，约 180 词（NLTK 风格 + 常见缩略）。注意：

- 值必须是 `norm()` 之后的形态（全小写、`'` 用 ASCII 单引号）。
- 缩写要同时加 `don` 和 `don't` 两种形式（`norm()` 不会切开内部撇号）。
- 字符串里用 `\'` 转义单引号（因为外层是单引号字符串）。

### 7.5 调动画

| 需求 | 改哪里 |
|---|---|
| 改入场位移/透明度 | `@keyframes viewIn` / `itemIn` / `fabIn` |
| 改 stagger 间隔 | 各规则里的 `animation-delay:calc(var(--i,0)*NNms)` |
| 改动画时长/缓动 | 各 `animation` 简写里的 `.34s cubic-bezier(.2,0,.2,1)` |
| 加新的动画触发点 | 在对应入口函数里调 `playAnim(容器)`，并在 CSS 里写 `容器.anim-on 子项{animation:...}` |
| 改 `anim-on` 自动摘除时长 | `playAnim` 里的 `950`（要 ≥ 最长动画 + 最长延迟） |
| 加新的动画分类开关 | `settings.anim` 默认对象 + 设置页 HTML + `bind()` 四元组数组 + `applyAnimFlags()` |

### 7.6 加新的存储键

```js
const K = { words:'wb:words', settings:'wb:settings', draft:'wb:draft', cache:'wb:defcache', history:'wb:history', myKey:'wb:mykey' };
let myData = LS.get(K.myKey, []);
const persistMy = () => LS.set(K.myKey, myData);
```

命名约定：`wb:` 前缀 + 语义名。

### 7.7 版本号

版本号格式固定为 `<技术栈> <阶段> <主>.<次>`，当前为 `HTMLver beta 1.0`。

**需要同步改的四处**（少一处就会不一致）：

1. 设置页「关于」卡片末行：`浔雨浮词 FloatIn · HTMLver beta 1.0 · ...`
2. `README.md` 顶部与 §7 版本历史表
3. `TECHNICAL.md` 顶部
4. `CONTEXT.md` §2「项目速记」、§3「项目事实」、§4 变更记录

**升级规则**：

| 变更类型 | 动作 |
|---|---|
| 修 bug、微调交互 | 次版本 +1（`beta 0.2` → `beta 0.3`） |
| 新增功能模块、语言能力落地 | 主版本 +1、次版本归零（`beta 0.3` → `beta 1.0`） |
| 品牌重塑 / 版本体系调整 / 数据格式变更 | 主版本 +1、次版本归零，并在变更记录写明兼容性影响 |
| 从 beta 转正 | 去掉阶段标识：`HTMLver beta 1.3` → `HTMLver 1.3` |

### 7.8 加新语言支持（未实现，改造清单）

> 多语言是项目既定方向，但 `HTMLver beta 1.0` **只有英语**。以下是把"仅英语"改成"多语言"需要动的地方 —— 不是改一个正则就完事。

**① 分词器（`tokenize`）**

```js
// 现状：只认拉丁字母扩展区
const re = /[A-Za-z\u00C0-\u024F][A-Za-z\u00C0-\u024F'’\-]*/g;
```

需要按语言切换：日语要处理汉字/假名混排（无空格分词）、中文需要分词词典、泰语无空格、阿拉伯语RTL。**结论**：分词必须抽成 `tokenizers[lang](text) → tokens[]`，而不是一个正则打天下。

**② 归一化（`norm`）**

现在只做小写化、`’→'`、剥 `'s`。德语需要处理 `ß`、日语需要处理送り仮名与词形变化（活用）、法语需要处理省音（`l'`）。

**③ 停用词（`STOP`）**

现在是一个约 180 词的英语 Set。必须改为 `STOP[lang] = new Set([...])`，且日语/中文的停用词概念与英语完全不同。

**④ 词典源（`lookup`）**

```js
// 现状：端点写死英语
fetch('https://api.dictionaryapi.dev/api/v2/entries/en/' + word)
```

需要：`API[lang] = { url(word), parse(data) }` —— 不同语言的 API 返回结构不同，`processEntry` 也要按语言分派。目前只找到免费的英语源，**其他语言需另找词典 API**（这是多语言最大的外部依赖风险）。

**⑤ 在线词典跳转（`SITES`）**

现在 4 个站点全是英语词典。需按语言配置，并保留"通用词典（如 Wiktionary）"作为兜底。

**⑥ 语境截取（`contextFor`）**

句子边界现在靠 `.!?\n`。日语用 `。！？`、中文用 `。！？`、西里尔字母语言另有标点。需要 `SENT_END[lang]`。

**⑦ 排序（`renderVocab`）**

`list.sort((a,b) => a.base.localeCompare(b.base))` 目前没传 locale。多语言下应 `localeCompare(b.base, lang)`，否则日语假名排序会错乱。

**⑧ 界面**

需要语言选择器；生词本要记录每条词的 `lang` 字段（否则多语言混在一个本里无法查词）；`context` 也要带语言。

**⑨ 数据迁移**

`words[]` 需要新增 `lang` 字段，默认值 `'en'`；旧数据读入时补 `'en'`。`wb:defcache` 的键需要从 `base` 改成 `lang|base`。

**建议实施顺序**：先加 `lang` 字段与语言选择器（数据结构先落地）→ 抽出 `tokenizers` / `STOP[lang]` → 接第二种语言的词典源 → 最后做 `contextFor` 与排序的 locale 化。

---

## 8. 已知限制与坑

### 8.1 架构层面

| 问题 | 说明 | 缓解 |
|---|---|---|
| **全局作用域** | 无模块系统，890 行 JS 共享一个作用域 | 新增标识符前先全局搜索；避免 `a` `b` `t` `s` 这类短名 |
| **`innerHTML` 渲染** | 所有列表渲染都用字符串拼接 | **用户数据必须 `esc()`**；只有 `highlightCtx` 允许受控 HTML |
| **全量重渲染** | `renderReader()` 会重建所有词按钮 | 单词操作时每次全量重建；长文可优化为局部改 class |
| **无路由** | 刷新回到文章页（草稿恢复后重新解析） | 状态全在 localStorage，可接受 |
| **单文件体积** | 约 79 KB，继续加功能会膨胀 | 保持"零依赖"定位，不做代码分割 |
| **仅支持英语** | `tokenize` 正则、`STOP`、`lookup` 的 `/en/` 端点、`SITES` 全部写死英语 | 多语言是既定方向，改造清单见 §7.8 |
| **品牌标识分散** | 名称/版本散落在 `<title>`、顶栏、设置页「关于」、导出 `app` 字段 | 改名时逐处核对 §0.2 表格；**`wb:` 键名永不改** |

### 8.2 具体行为

| 现象 | 原因 | 处理 |
|---|---|---|
| 查词网络错误后不再尝试其他变体 | `lookup()` 里 `catch` 到非 404 错误即 `renderError()` 并 `return` | 只影响"首个变体超时但后续变体可用"的极端情况 |
| 上下文高亮在含撇号的词上失效 | `highlightCtx()` 先 `esc` 再构造正则，`esc(base)` 会把 `'` 变成 `&#39;`，与转义后的文本不匹配 | 静默降级为不高亮，不影响功能 |
| 设置页「动画」组卡片无 stagger 延迟 | 该 `<div class="card set-card">` 未写 `style="--i:N"`，其余三张写了 0/1/2/3 | 视觉上让四张连续卡片均匀排布，可能是有意 |
| 生词本的释义不随重新查词更新 | `addWord` 时快照存入 `gloss`/`phonetic`，之后不回填 | 需要更新则「移出 → 重新加入」 |
| 同一词不同变体各占一条 | `base` 是规范化后的键，`well-known` 与 `wellknown` 是不同 base | 变体链只用于查词，不用于归一化（避免误合并） |
| `STOP` 集合较大（约 180 词） | 内联常量 | 若需维护，考虑改成数组并注释分组 |
| 开关选中后滑块呈椭圆（**已修复于 `HTMLver beta 0.4`**） | `.sw-thumb` 选中规则只写了 `width:24px`，`height` 仍继承 `16px`，`border-radius:50%` 因此渲染成椭圆 | 补 `height:24px`；尺寸不变式见 §3.1，以后勿再只改一个维度 |
| `.icon-btn[hidden]` 元素仍可见（**已修复于 `HTMLver beta 1.0`**） | `.icon-btn{display:inline-flex}` 是作者样式，优先级压过 UA 的 `[hidden]{display:none}`；波及 `#dlgStar` 与 `#btnSearchClear` | 补 `.icon-btn[hidden]{display:none}`，与既有 `.fab[hidden]` 补丁同理 |
| 手动查词加入的生词没有上下文 | `doLookup()` 以 `ctx:''` 调用 `openWord()`，`vocabCard()` 只在 `w.context` 非空时渲染语境行 | 有意为之：手动查词没有原文句子，卡片自动省略该行，CSV 对应列也为空 |

### 8.3 兼容性

- 需要 `fetch`、`Map`、`replaceChildren`、`closest`、`matchMedia` —— 现代浏览器均支持（IE 不支持，不考虑）。
- `file://` 协议下 `localStorage` 可用（Chrome / Edge / Firefox 默认允许；Safari 需在「偏好设置 → 隐私」中允许本地存储）。
- `fetch` 跨域：dictionaryapi.dev 返回 `Access-Control-Allow-Origin: *`，`file://` 下 origin 为 `null` 也被接受。
- `speechSynthesis` 在部分 Linux / 无 TTS 引擎的环境不可用 → `try/catch` 静默失败。

### 8.4 自动化测试注意（IAB 内置浏览器）

- Playwright 的 `role` / `text` 定位后点击会超时 → 改用 `page.evaluate(() => el.click())`。
- 视口 ≥1100px 时截图易失败 → 用 900×1200 之类。
- 本机若开启系统级「减少动态效果」，所有动画断言都会得到 `none` —— 这是正确的无障碍行为，不是 bug。
- 测试前先 `localStorage.clear()`，否则上一轮数据会干扰断言。

---

## 9. 关键函数速查

| 类别 | 函数 | 一句话 |
|---|---|---|
| 解析 | `tokenize(text)` | 正则切词 → `[{raw,start,end}]` |
| | `norm(raw)` | 小写、`’→'`、剥 `'s`、剥首尾符号 |
| | `splitBlocks(text)` | 按 `\n{2,}` 切段落 |
| | `contextFor(text,s,e)` | 截取所在句子（>220 字符收窄） |
| | `parseArticle(silent)` | 解析主流程 → 建 `P` → 存历史 → 渲染 |
| | `tokClass(t)` | 拼词块状态类 |
| | `buildText()` | 渲染原文（fragment + 按段落分配 token） |
| | `buildList()` | 渲染去重词表（含过滤） |
| | `renderReader()` | 统计 + 同步开关 + 两个 build |
| 历史 | `saveToHistory(text,n)` | 全文去重、置顶、截 30 |
| | `renderHistory()` | 列表 HTML + 图标注入 |
| 生词 | `addWord(base,raw,ctx,extra)` | 建项 + `index.set` + 级联刷新 |
| | `removeWord(base)` | 删除 + `index.delete` + 可撤销 toast |
| | `toggleMastered(base)` | 翻转 mastered |
| | `renderVocab()` | 搜索/排序/筛选 + 进度条 + 空态 |
| 词典 | `processEntry(data)` | API 响应 → `{phonetic,audio,meanings}` |
| | `lookup(base)` | 变体链 + 缓存 + 竞态防护 |
| | `renderEntry(entry,id)` | 音标幂等包裹 + 释义 HTML |
| | `pruneCache()` | 400 → 350 |
| 对话框 | `doLookup()` | 查词页入口：`tokenize()` 校验单单词 → `openWord(norm(raw), raw, '')` |
| | `openWord(base,raw,ctx)` | 建上下文 → 开窗 → 查词 |
| | `syncDlgButtons()` | 按收藏态切主按钮与星标 |
| 弹层 | `confirmDlg(t,m,ok,cb)` | 确认框 |
| | `toast(msg,actLabel,actFn,ms)` | Snackbar（可撤销） |
| 外观 | `applyTheme()` | 计算 dark → 写 `data-theme` + theme-color |
| 动画 | `applyAnimFlags()` | 四开关 → class / dataset |
| | `playAnim(el)` | 强制回流重播 + 950ms 摘类 |
| 视图 | `setView(v)` | 高亮 + FAB + 入场动画 + 滚顶 |
| 数据 | `importData(json)` | 合并导入（兼容 v1 / 数组） |
| | `exportCsv()` | BOM + 引号转义 |
| | `downloadBlob(blob,name)` | 临时 `<a download>` |
