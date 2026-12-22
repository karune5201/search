## 搜索联想

搜索框仅使用浏览器本地保存的搜索记录生成联想，不请求任何联想接口，也不从站点目录生成建议。最多保存最近 5 条不同关键词，建议框采用紧凑布局。联想请求做输入防抖和旧请求过滤；远程接口失败时仍显示本地结果。支持方向键选择、Enter 搜索、Esc 关闭和移动端点选。


本次整理围绕三件事：**修错**、**减重**、**轻度美化 UI**（不改变原有使用方式）。

原有的链接、分类、搜索源全部保留，没有删条目。

---

## 一、修掉的问题（bug）

本轮清理移除了已停用的搜索联想脚本、未引用的加载动画样式，以及未接入静态站的 PHP 遗留文件。

| # | 位置 | 问题 | 处理 |
|---|------|------|------|
| 1 | `index.html` | HTML 结构损坏：`<head>` 被写了两次、`</head>` 之后出现孤立的 `</body>`，正文整体落在 `body` 之外，文件末尾也没有 `</html>`。部分浏览器（尤其移动端、X5 内核）会因此错乱渲染 | 重写文档骨架，标签现已完全闭合 |
| 2 | `index.html` | `<style>` 块写在 `</head>` 之后 | 移入 `head`；其中 `.demo` 规则无人使用，已一并删除 |
| 3 | `index.html` | 动漫分类里有一条链接把引号写进了地址：`href="https://bgm.girigirilove.com/ target="_blank">`，导致该链接完全失效 | 补回引号 |
| 4 | `index.html` | 隐藏输入框的 placeholder 里残留 PHP 代码 `<?php echo $word; ?>`，静态站会原样显示出来 | 改为「输入关键字」 |
| 5 | `index.html` | jQuery 被加载两次（`cdnjs.loli.net` 该 CDN 已停服，后面又加载了一次 baomitu），且 `js/xd.js` 排在第一个 jQuery 之前执行 | **彻底去掉 jQuery**，`xd.js` 改用原生 JS |
| 6 | `index.html` | 引入了 Font Awesome（约 30KB）但全站没有任何 `fa-` 类在使用 | 移除该请求 |
| 7 | `index.html` | `source/css/custom.css` 用绝对路径 `/source/...` 引入，且 `media="defer"` 这个写法无效 | 改成相对路径 `source/css/custom.css`，正常引入（部署到 GitHub Pages 的子路径也不会再 404） |
| 8 | `index.html` | 侧边菜单开关依赖 jQuery，一旦 CDN 挂了菜单就点不动 | 原生实现，并支持 Enter／空格开关、Esc 关闭 |
| 11 | `js/duration.js` | `"&nbsp"` 缺分号、`days/dnum/hnum...` 全是隐式全局变量、`new Date("2019-08-31 00:00:00")` 非标准格式 | 重写为规范写法，计算逻辑一并简化 |
| 12 | `1.sh` | 首行是 `#!/bin/sh`，但脚本大量使用 `echo -e`（输出颜色）；Debian/Ubuntu 的 `/bin/sh` 是 dash，会直接打印出 `-e \033[1;32m` 这类乱码 | 改为 `#!/usr/bin/env bash` |
| 13 | `favicon.ico` | 这个「ico」其实是 **1024×1024 的 JPEG**，体积 564KB（正常 favicon 应 < 20KB） | 新增 `favicon.svg`（0.5KB）并优先使用，原 ico 保留作旧浏览器回退 |
| 14 | `css/bizhi.css` | `@font-face` 引用 `cdn.jsdelivr.net/gh/…/ziti/font.woff2`，仓库里明明有同一份字体还走跨域 CDN | 改为同源 `../ziti/font.woff2` |
| 15 | `css/sousuo.css` | 媒体查询重复写了 `max-width:767px` 和 `max-width:768px` 两段；选择器 `.search-list` 是笔误（实际 id 是 `#search-list`），规则从未生效 | 合并为一段并修正 |
| 16 | `index.html` | `#search-list` 在移动端一旦加滚动就会把下拉菜单裁掉 | 只给内部 `.search-type` 加横向滚动 |
| 17 | 全站 | 图标类名是 `iconfont icon-xxx`，但**仓库里根本没有 iconfont 字体文件**，所以所有图标一直是空白；搜索按钮甚至是个没有任何图案的空按钮 | 见下方「美化」 |

## 二、收纳面板（右侧站点导航）改版

原版问题：三列固定 `100px` 的格子 + `font-size:12px`，超过 5 个字的站点名（如「在线字幕翻译」「Open在線編譯」）会直接从胶囊里**顶出来压到隔壁条目**。

改版内容：

- 改为 **CSS Grid 自适应列**（`repeat(auto-fill, minmax(102px, 1fr))`），面板宽度用变量 `--panel-w` 统一控制（桌面 400px，窄屏 `86vw`），列宽随面板自动算，不再写死。
- 每个条目 `overflow:hidden + text-overflow:ellipsis + nowrap`，**超长自动省略号**；`xd.js` 自动给每个链接写入 `title`，悬停可看完整名称。
- 分类标题 **吸顶**（`position: sticky`），长列表滚动时当前分类始终可见。
- 面板改为毛玻璃 + 投影，滑入滑出由 `right` 位移改为 `transform`，动画更顺；滚动条也做了美化。
- 条目悬停：保留原来的蓝色渐变，追加 1px 上浮与投影；补充 `:focus-visible` 键盘焦点样式。
- `<i class="iconfont">` 的空图标占位统一渲染成 **6px 小圆点**（`background: currentColor`），带品牌色的条目（如 CF、Steam）会自动显示成对应颜色。

## 三、搜索区美化（轻量）

- 搜索框：毛玻璃 + 圆角 10px + 内外阴影，聚焦时边框与高亮光圈过渡；补 `box-sizing:border-box`（原来用 `text-indent` 排版，改成 padding 后必须加，否则输入框会溢出）。
- 放大镜图标改为**纯 CSS 绘制**，不再依赖缺失的字体。
- 「常用／搜索」这个切换标签，原来的下拉箭头是靠 iconfont 字形画的（字体缺失 = 看不到），改成 CSS 三角，悬停时翻转。
- 页脚原来两个 `position:absolute` 的 div 分别定位在 `bottom:50px` / `bottom:25px`，手机上会和内容重叠；合并成一个 `<footer>` 并加文字阴影。
- 移动端：`#search` 宽度、搜索源横向滚动、面板列宽都做了单独适配。
- 顺手补了 `<meta name="theme-color">`、中文 `description`、`lang="zh-CN"`、`aria-label`、`:focus-visible`、`prefers-reduced-motion` 支持。

## 四、还有优化空间（未改动，留给你决定）

1. **字体 4.6MB**：`ziti/font.woff2` 是页面最大的单个体积来源。建议用 `fonttools` 做子集化（只保留站内实际用到的字符），通常能降到 300KB 以内；或者干脆去掉，改用系统中文字体。
2. **`favicon.ico` 564KB**：建议用工具重新导出为 32×32 / 180×180 的 png/ico。
3. **`source/js/diytitle.js`**：切换标签页时改标题的小彩蛋，目前没有被引入。
4. **`source/css/custom.css`**：十几个自定义鼠标指针全部指向第三方 CDN（其中 `npm.elemecdn.com` 那条已失效），建议换成同源小图或直接去掉。
5. **背景图**：`dmoe.cc/random.php` 与移动端 `app.zichen.zone` 都是第三方随机图接口，已加渐变兜底，但仍建议换成本地图或图床，加载更快更稳定。
6. **`rel="nofollow"`**：全站 180+ 个外链都带 `rel="nofollow"`，对一个纯书签导航站没有实际意义，可批量去掉。
7. **看板娘 / 音乐播放器**：`live2d-widget` 用 `@latest` 引入（无法缓存固定版本，上游一变就跟着变），音乐播放器同样依赖第三方域名；两者都已改成失败不影响主流程，但仍是外部依赖。

---

## 五、收纳面板结构改造（修复吸顶叠加）

现象：面板滚动时，分类条会互相叠在一起、透明度累加越来越亮。

原因：原来 23 个分类标题全是同一个 `<ul>` 的直接子节点，`position: sticky` 的约束范围是整条 `ul`，所以每个标题一旦吸顶就会一直停在 `top: 0` 直到整张列表滚完 —— 所有标题堆在同一位置，半透明叠半透明，越叠越亮。

改法：

- 把面板内容从「一个平铺 `ul`」改成「23 个 `<section class="panel-sec">`」，每个分区内含 `<h3 class="title">` + `<ul class="panel-links">`；
- 标题只在自己的 section 内吸顶，滚到下一个分区时被下一个标题正常顶出去；
- 分区之间加 16px 间距，视觉上不再挤压；
- 415 条链接一条未动，仅重新分组（可用 `git diff --stat` 核对数量）。

同时按需求把纯黑分类条换成高斯模糊玻璃：`rgba(255,255,255,.10)` + `blur(18px) saturate(1.4)` + 顶部内高光；面板整体 `0.55` 不透明度 + `blur(22px)`；搜索框、搜索源下拉、联想下拉统一为同一套玻璃质感。

---

## 六、字体子集化（4.6MB → 656KB）

- 原字体 `ziti/font.woff2` 是「方正手迹-竹札硬体」，字形 22214 个、编码字符 22157 个（其中汉字 20901），共 **4.6MB**；
- 裁剪策略：**ASCII + GB2312 一级常用字(3755) + 站内实际用字(923)**，合计 3986 个字符 / 4065 个字形；
  - 保留一级常用字，是为了以后新加的中文站名绝大多数开箱可用，不必反复重建；
  - 站内用字必须并入 —— 站内有 **78 个字超出 GB2312**（繁体：論壇/網盤/遊戲/資源/雜貨…，假名：の/ギ/コ/ニ/フ/マ/リ），不并入会掉字形；
  - GB2312 二级字（生僻字）**明确不要**。
- 结果：**4.5MB → 655.7KB（14.1%）**，省 3.9MB；保留 hinting（去 hinting 只省 76 字节）。
- 校验：站内 923 个字符 **0 丢失**（唯一缺的 13 个是分类标题的 emoji，原字体本来就没有，由系统 emoji 字体渲染）。
- 给字体加了 `<link rel="preload">`。
- 新增 `tools/subset-font.py`：改完文案/新增站点后可重建，字符集策略已内置（会自动枚举 GB2312 一级常用字），
  实测重跑输出与当前文件字节一致。用法见文件内注释（需 `pip install fonttools brotli`）。

> 完整字体已不在仓库里（git 历史中仍保留）。本地备份：`/root/ziti-font-FULL-4.6M.woff2`。
> 若新增的字超出上述字符集，该字符会**自动回退系统字体**（不报错、不显示方框），重跑脚本即可解决。

---

## 七、功能增强（面板搜索 / 真实图标 / 最近访问 / PWA）

| 功能 | 实现 | 说明 |
|---|---|---|
| 面板站点搜索 | `js/panel.js` + 吸顶 `.panel-tools` | 输入即过滤，支持**匹配分类名**（输「網盤」保留整段）；无结果显示空态提示；数量动态统计 |
| 真实站点图标 | DuckDuckGo 图标服务，失败回退 Google s2 | 415 个图标**不在首屏请求**，面板第一次打开才挂载（`MutationObserver` 监听）+ `loading="lazy"`；加载成功才隐藏圆点兜底，全失败则删掉 `<img>` 保留圆点 |
| 最近访问 | localStorage（`superSearch.recent`，上限 12 条） | 点面板里的链接自动记录，去重、置顶；作为面板第一个分区显示，无记录时整段隐藏 |
| 遮罩关闭 | `.panel-mask` | 点击面板外部关闭，带淡入淡出 |
| 键盘操作 | `js/xd.js` | `Ctrl/Cmd+K` 或 `/` 聚焦搜索（面板开着时聚焦过滤框）、`Esc` 关闭面板/清空过滤、桌面端进页面自动聚焦搜索框（移动端不聚焦，避免弹键盘） |
| PWA | `manifest.webmanifest` + `icon-192/512.png` + `apple-touch-icon` | 加到桌面后以独立窗口打开 |

**图标生成**：新增 `tools/make-icons.py`，纯标准库（无 Pillow）程序化绘制并输出 PNG/ICO。
顺带解决了老问题——原来的 `favicon.ico` 其实是一张 1024×1024 的 JPEG，**564KB → 2.1KB**（32/48 双尺寸 PNG 内嵌 ICO）。

**其他**：
- 壁纸加了一层自上而下的暗色渐变遮罩，亮色壁纸下白字可读性明显改善；
- 去掉 2 个重复站点（`PikPak` 在「网盘」「磁力」各一份；`rutracker` 在「漫画」「磁力」各一份，保留磁力分区），链接数 415 → 413；
- 修复了一个隐蔽问题：`bizhi.css` 里的 `ul, li { display: block }` 会盖掉浏览器对 `[hidden]` 的默认 `display:none`，导致过滤失效，已显式补 `[hidden] { display: none !important }`。

---

## 八、主界面：时间 / 日期 / 问候（其余功能已回滚）

主界面原本只有「一个搜索框 + 一个页脚」。曾尝试一次性加入宫格、搜索历史、壁纸控制、GitHub 入口等 6 项，实际试用后**只保留时间问候**，其余全部回滚（代码已删除，不在仓库中）：

| 功能 | 状态 |
|---|---|
| 时间 / 日期 / 问候语 | ✅ **保留**：`js/clock.js`，大号时间 + 年月日星期 + 按时段变化的问候，每 10 秒刷新 |
| 常用站点宫格 | ❌ 回滚 |
| 搜索历史下拉 | ❌ 回滚（`#ul` 恢复为原样，不再出现流内撑高问题） |
| 壁纸换图 / 原图按钮 | ❌ 回滚 |
| 页脚 GitHub 链接 | ❌ 回滚 |
| 「新标签页打开」可见开关 | ❌ 回滚（复选框恢复原来的隐藏状态） |

回滚后主界面结构与上一版一致，仅搜索框上方多出时间与问候。

---

## 九、最近访问上主页

「最近访问」原先只在收纳面板里作为第一个分区。现抽成独立模块 `js/recent.js`，**主页与面板共用同一份数据**（localStorage，上限 12 条，重复点击自动置顶）：

- 主页最近访问已于第十一节移除（原为一排纯文字链接，一行 5 个换行铺排）
- **面板**：仍是第一个分区，逻辑不变
- 点击面板里的站点后，主页胶囊**立刻出现/更新**，无需刷新（模块内统一渲染，并派发 `recent:update` 让面板过滤结果同步重算）

**实现要点**：胶囊和之前的搜索框一样用 `position:absolute` 挂在搜索区下方，**不占布局高度**，所以搜索框位置不受影响（与时间块的处理方式一致）。

`js/panel.js` 里原有的最近访问代码已删除，避免两处重复写入与渲染冲突。

---

## 十、站点数据化：改数据文件，不再改 HTML

原来 413 个站点是 23 段手写 HTML，每条占 126 个字符（含 `rel="nofollow"`、`target`、`<i class="iconfont">` 等大量重复），`index.html` 有 **68KB**，扩到几百上千条会非常难维护。

### 改法

站点全部移到 **`js/sites.js`**，一行一个：

```js
window.SITE_DATA = [
    { cat: 'Ai', emoji: '✨', sites: [
        ['OpenAi', 'https://chat.openai.com/'],
        ['Gemini', 'https://gemini.google.com/'],
    ] },
];
```

页面由 `js/panel.js` 读数据渲染。`index.html` 从 **68KB → 9KB**，站点数据从 50KB 压到 **22KB**。

| 操作 | 以前 | 现在 |
|---|---|---|
| 加站点 | 复制 126 字符整行 HTML | 加一行 `['名称', '链接'],` |
| 加分类 | 手写 `<section><h3><ul>` | 复制一段 `{ cat, emoji, sites }` |
| 调顺序 | 剪切多行 HTML | 整行剪切 |
| 改分类图标 | 改 CSS 兜底规则 | 改数据里的 `emoji` |

### 为什么用 `.js` 而不是 `.json`

写成 `window.SITE_DATA = [...]` 赋值 → 不需要 `fetch`、不受 CORS 限制、**双击 `index.html` 也能跑**、数据同步可用没有加载闪烁。另外 `tools/subset-font.py` 本来就扫描 `js/*.js`，所以站点名搬到 js 后，**重建字体仍会自动收集生僻字**，脚本无需改动。

### 页面内编辑（手机可用）

面板顶部新增「编辑」按钮：

- 每个站点右上角出现 × 可删除；分类标题右侧 × 可删整段
- 编辑区可填「分类 + 名称 + 链接」添加，支持「＋ 新建分类」（输入名称和 emoji）
- 改动先存 `localStorage`，页面顶部提示「⚠ 本地修改（仅保存在这台设备）」
- 「放弃本地修改」恢复数据文件内容

> 导出功能后按需求移除（见第十二节）：页面上的增删只在本设备生效，要永久生效请直接改 `js/sites.js`。

### 顺带

- 分类 emoji 改用数据字段，每个分类图标不再重复（原来 動漫/影视/論壇/音樂/VPN 共用一个图标类，显示同一个 emoji，现在各自不同）
- 分类标题右侧显示该分类站点数
- 字体已按新字符集重建：4066 码位 / 655.6KB，经逐字校验**无正文丢字**（缺失的 30 个字符全是 emoji，由系统字体渲染），且脚本可重现（重跑结果字节一致）

---

## 十一、主页移除最近访问 + 分类可折叠

### 主页移除最近访问

主页搜索框下方的最近访问已去掉（`#home-recent-wrap` 区块、`.home-recent` / `.home-chip*` 样式全部删除）。`js/recent.js` 精简为只渲染面板里的「最近访问」分区，不再引用任何主页元素。

### 分类折叠 + 本地记忆

- 点分类标题即可折叠/展开，箭头 ▾ 折叠后转为 ▸
- 折叠状态存在 `localStorage`（`superSearch.collapsed`，按分类名记录），**刷新后保持**，不用重新收一遍
- 「最近访问」分区同样可折叠
- 折叠时分类间距从 20px 收到 12px，收起来更紧凑
- 标题悬停轻微提亮，提示可点击

**一个必要的细节**：折叠状态下搜索站点时，命中的条目会被折叠挡住。所以过滤时会自动给面板加上 `.filtering` 类，把折叠的分类临时强制展开（`display: grid`），清空搜索词后恢复原来的折叠状态。

---

## 十二、移除导出功能

按需求去掉「导出 sites.js」按钮与对应的弹层、样式（`.export-modal` / `.export-box` / `.export-head` / `.export-copy`）以及 `panel.js` 里的 `toSource()`、复制逻辑。

现在页面上的「编辑」只做本设备的增删（`localStorage` 草稿），要永久生效仍然直接改 `js/sites.js`。「放弃本地修改」保留，提示文案调整为「⚠ 本地修改（仅保存在这台设备）」。

---

## 十三、首页趣味交互与过渡动画

| 功能 | 交互 |
|---|---|
| 随便逛逛 | 搜索框右侧骰子按钮，从站点数据（含本机编辑草稿）随机开一个新标签；连续点击不会重复上一个 |
| 打字机提示 | 普通搜索源轮播提示语，聚焦/输入即暂停；Steam CDK 专用搜索源不覆盖自己的提示 |
| Konami 彩蛋 | 输入 ↑ ↑ ↓ ↓ ← → ← →（搜索框等输入控件聚焦时不监听），触发一次轻量星屑爆发 |
| 鼠标视差 | 桌面精细指针移动时壁纸最多偏移 6px；使用 rAF 限帧，触屏和减少动态效果设置下关闭 |
| 翻牌时钟 | 时分变化逐位翻牌；系统开启「减少动态效果」时直接更新数字 |

另有首屏错峰淡入、搜索框聚焦上浮、搜索源下拉缩放淡入、站点悬停轻移、分类折叠高度过渡和面板弹性滑入。动效集中在 `css/anim.css`，支持 `prefers-reduced-motion`。

---

## 十四、关闭搜索框的建议下拉

现象：点开搜索框会弹出浏览器/输入法的建议栏。

排查结论：页面里没有远程联想接口，`#ul.ko` 只在有本地搜索历史时才会有内容，所以建议来自 Chrome 对输入框「历史输入」的自动补全——它按 `name` 字段记忆。

处理：

- 给 `#search-text`、`#kos` 补 `autocomplete="off" autocorrect="off" autocapitalize="off" aria-autocomplete="none" role="searchbox" spellcheck="false"`；
- `js/fun.js` 在运行时移除 `name`（Chrome 的自动补全正是按它归档历史）。**搜索功能不受影响**：`sousuo.js` 提交时用的是「搜索源地址 + 输入值」，不读 `name`；禁用 JS 时 HTML 里的 `name="q"` 仍在，原生表单兜底照常工作。

若建议仍出现且是输入法（如 Gboard）自带的候选条，那属于设备级输入法设置，网页无法控制。

---

## 十五、死链检测

新增 `tools/check-links.py`（纯标准库，无需 pip）：读取 `js/sites.js`，并发请求每个站点，判断是否还能打开。

```bash
python3 tools/check-links.py                     # 全量检测
python3 tools/check-links.py --limit 20          # 抽查 20 个
python3 tools/check-links.py --workers 8 --timeout 15
python3 tools/check-links.py --report link-report.md
```

**关键设计：区分「死链」和「网络问题」**，避免误报导致误删站点：

| 结论 | 判定 | 说明 |
|---|---|---|
| 正常 | 2xx | |
| 受限 | 401 / 403 / 429 | 站点还在，只是拒绝这台机器的请求（反爬/区域限制） |
| 死链 | 404 / 410 / 5xx、DNS 解析失败 | 基本可确认打不开 |
| 可疑 | 超时 / 连接被拒 / 连接重置 | 多半是网络环境问题，**不算死链** |

先发 `HEAD`，对 405/501 或疑似被拦的站点再用 `GET` 复核一次，减少「不支持 HEAD 被误判」。

退出码：`0` 无死链；`1` 有死链（加 `--strict` 时「可疑」也算）；`2` 脚本自身出错。

**自动检测**：`.github/workflows/check-links.yml` 每周一 03:00 自动跑一次，也可在 Actions 页面手动触发；报告写入 Job Summary 并作为 `link-report` 构件上传。GitHub 的机器网络不受本地限制，结果比在本机跑更准。

本机实测样本（12 个站点）：正常 5、受限 1（steamdb 返回 403）、可疑 6（OpenAI/Gemini/Grok 等在当前网络下超时），未出现误判为死链的情况。

---

## 十六、公开的站点状态页

新增 `status.html`：游客直接打开就能看死链检测结果，无需登录、无需后端。

- 顶部四个统计（死链 / 可疑 / 受限 / 正常）+ 最近检测时间
- 支持按钮筛选，分类展示；筛选状态写进 `#dead` 之类的 hash，可以直接分享某一类
- 每条显示站点名、域名、状态原因，点击直接试访问
- 底部说明「死链 ≠ 可疑」，避免看到超时就以为站点没了
- 首页页脚加了「站点状态」入口

**数据怎么来的**：`tools/check-links.py --json js/link-status.js` 生成数据文件，页面直接读 `window.LINK_STATUS`（和 `js/sites.js` 同一套路，不用 fetch，`file://` 也能看）。GitHub Actions 每周自动跑一次，并把结果 `commit` 回仓库，所以页面内容会自己更新。

顺带修掉一个 bug：DNS 解析失败的条目 `kind` 是 `dns`，而页面只认 `dead/unknown/blocked`，会导致 13 条被静默过滤。现在生成数据时把 `dns` 归并成 `dead`，页面端也加了「未知类型兜底为可疑」，不会再漏。

首次全量检测结果（413 个站点）：正常 203、受限 27、死链 19（含 13 个域名解析失败）、可疑 164。可疑偏多是因为本机网络访问受限，Actions 的结果会更准。

字体子集化脚本的扫描范围加入了 `status.html`，新页面的字不会掉到系统字体。

---

## 十七、页脚 IP 不再复制、小肥鱼把手只在横屏出现

两件小改动，各自只落在一个模块里，想回滚单独删即可。

### 1. 页脚 IP 彻底不可复制

原来点一下 IP 会 `navigator.clipboard.writeText()` 复制、顺手刷新归属地。现在整条链路拆干净：

| 位置 | 处理 |
|---|---|
| `js/ipinfo.js` | 删掉 `copyText()` / `copyIp()` 以及 click、keydown 监听；IP 只用 `textContent` 渲染 |
| `index.html` | `#ip-v4` 去掉 `role="button" tabindex="0" title="点击复制 IP"` |
| `css/ipinfo.css` | 去掉 `cursor: copy`、hover/active 高亮、`:focus-visible` 描边；`.site-footer-ip` 不再 `pointer-events: auto`（页脚本体是 `pointer-events: none`，于是这一行彻底收不到点击），另加 `user-select: none` 关掉手机长按选中 |

顺带的收益：`.site-footer-ip` 之前为了能点而放行点击，可页脚是 `position: fixed` 撑满宽度压在左下角，正好盖住桌宠把手——这层现在一起还回去了。悬停提示（IP / 归属 / 运营商）保留，纯展示。

### 2. 小肥鱼把手只在横屏出现

竖屏手机屏幕窄，左边那条 10px 把手贴着内容还挡字，所以：

- **竖屏**（`(orientation: landscape)` 不匹配）→ 把手加 `.pet-toggle.is-off`（`display: none`），整条不给
- **横屏** → 把手出现，并在 `localStorage` 写 `dsh-pet-landscape=1`
- **横过一次就记住**：之后再转回竖屏、甚至下次进来仍在竖屏，也照样显示，不用再转一次屏
- 清掉 `dsh-pet-landscape` 就回到「只有横屏才显示」

监听 `resize` + `orientationchange` + MQL 的 `change`（iOS Safari 转屏不一定派发 `resize`）。逻辑在 `js/pet.js` 的 `syncHandle()`，样式在 `css/pet.css` 的 `.pet-toggle.is-off`。

顺带修掉一个陈年小毛病：iOS 上桌宠本来就不加载（不支持透明 VP9），但把手还留在屏幕边上，点了没反应；现在检测到 iOS 时把手一并撤掉。

---

## 十八、死链检测升级：更准，且每天跑一次

原来的判定很粗：HEAD 优先、5xx 一律死链、所有 DNS 失败都算死链、单次结果定生死。误报（把还能用的站点列成死链）和漏报（把停放页当正常）都不少。这一版重写了 `tools/check-links.py` 的判定部分，**目标是不冤枉好人**。

### 判定规则

| 结论 | 判定 |
|---|---|
| 正常 | 2xx，且响应体不是停放/停用页 |
| 受限 | 401 / 403 / 429 / 451、Cloudflare 人机验证页（`Just a moment` / `cf-browser-verification` …） |
| 死链 | 404 / 410、反复的 500·502·504、域名不存在（NXDOMAIN）、证书已过期、域名停放/待售/站点停用页 |
| 可疑 | 超时、连接被拒/被重置、DNS 临时失败、520–527/530（源站/隧道异常）、503/529（维护限流）、证书不匹配/链不完整、解析到内网或保留地址（疑似污染） |

### 六处提准的关键改动

1. **不再用 HEAD**：很多站点 HEAD 单独返回 403，HEAD 会凭空造出误报；改成直接 GET，响应体最多读 64KB。
2. **两轮复核**（`--recheck`，默认开）：第一轮判成「死链/可疑」的，隔几秒独立再测一次。两次一致才认；第二次正常就改判正常；两次不一致（如 404 / 超时）降级为可疑。这一条把「一次网络抽风就判死刑」彻底堵住了。
3. **DNS 分级**：先做 `getaddrinfo` 预检，区分 `NXDOMAIN`（域名真的没了 → 死链）与 `EAI_AGAIN`（解析服务抽风 → 可疑）；解析到 `127./10./172.16-31./100.64-127./198.18-19./fc00::` 这类地址 → 可疑（疑似 DNS 污染或本地代理接管）。
4. **内容嗅探**：200 也可能是「域名出售 / 域名已过期 / 账号停用」页，命中特征词判死链；反过来 403 若页面是 CF 人机验证，算受限而不是死链。特征词只在对应状态码下才用（正常页面里出现 `captcha` 字样毫无意义，一开始就踩了这个坑，把 github.com 误判成反爬）。
5. **单域名串行 + 0.3s 间隔**（`--per-host-delay`）：并发打同一台服务器容易被判成爬虫，凭空造出 403/429。
6. **http 兜底**：`http://` 的站连不上时顺手试一次 `https://`，能开就仍算正常，并在说明里提示「建议换成 https」。

另外几处：

- **5xx 细分**：502/504 → 死链，503/520–527 → 可疑
- **证书问题细分**：过期 → 死链，域名不符/自签名/链不完整 → 可疑
- **跨域名跳转记录**：说明里带 `301→新域名`，方便手动改链接
- **反爬墙看地址**：Google 的 `/sorry/`、CF 的 `/cdn-cgi/challenge` 这类跳转直接判受限。第一版只嗅内容，
  Gemini 被归成了「302 重定向但没给目标」，其实是被判机器人后跳到了 sorry 页
- **环境自校准**：本机 DNS 被透明代理接管时（所有域名解析到 198.18 这类保留网段，本机就是这样），
  自动跳过「DNS 污染」判定并打印提示，否则本地跑会把 394 个站点全判成可疑
- **一条教训**：`captcha` 这种词不能当反爬特征——github.com 首页的脚本里就有 `captcha`，
  第一版直接把 GitHub 判成了「反爬/人机验证」，反爬词表现在只在 4xx/5xx 响应下才用

### 新增开关

```bash
--selftest          # 只跑分类规则自检（21 条用例，不联网），CI 里第一步就跑它
--no-recheck        # 跳过第二轮复核，快但误报多
--recheck-delay 3   # 两轮之间等多久
--per-host-delay    # 同域名请求间隔
--insecure          # 关掉 TLS 校验（调试用）
```

### 每天跑一次

`.github/workflows/check-links.yml`：`cron: '0 20 * * *'` —— 每天北京时间 04:00（UTC 20:00）。

同时加了 `concurrency: check-links`（防止两次运行互相覆盖数据文件、push 打架）、`timeout-minutes: 40`、提交前 `git pull --rebase --autostash`（期间有人推了站点改动也不会 push 失败），以及第一步的「分类规则自检」。

`status.html` / `js/status.js` / README / NOTES 里的「每周」文案一并改成「每天」。

---

## 十九、时间块三种样式全部翻牌，冒号跟着秒闪，线上样式加秒

时间模块现在有三种样式，点一下时间块就换一种（顺序：翻牌 → 单行 → 线上），选择记在
`localStorage` 的 `dsh-clock-look` 里，刷新后保持：

| 样式 | 样子 | 翻牌 | 冒号 | 秒 |
|------|------|------|------|----|
| `flip`（默认） | 上下两行 75px 大时钟 + 英文星期 / 月日 + 问候 | 有 | 无 | 无 |
| `line` | Iconify `clock_3`：一行 100px 粗体 `HH:mm`，上方英文整日期 | 有 | 闪 | 无 |
| `online` | 线上现行样式：问候 / 46px 时间 / 中文日期，纯文字无卡片 | 有 | 闪 | 有 |

### 翻牌的三个修正

1. **`perspective()` 挪进数字自己的 transform**。原来只在 `.greet-time` 上写 `perspective: 620px`，
   而 3D 景深只作用于它的直接子元素；真正翻转的 `.flip-digit` 是孙子节点，拿不到景深，
   `rotateX` 只被压成 2D 缩放，看起来"没动"。现在写成
   `transform: perspective(420px) rotateX(-86deg)`，三种样式都不再依赖祖先的 3D 上下文。
2. **单行样式不再跳字**。之前 `[data-clock-look="line"] .flip-digit` 上有
   `transform/animation/transition: none !important`，等于把翻牌关掉；该规则已删除。
3. **秒也要翻**。`#greet-second` 与时分用同一套 `.flip-digit`，`tick` 从 10 秒改成 1 秒一跳，
   秒位每秒翻一次。

### 冒号闪烁

`@keyframes colonBlink`（2 秒周期，`steps(1)` 硬切，`opacity` 在 1 与 .2 之间跳），
只加在有冒号的样式上（`line` / `online` 的 `.greet-minute::before`，`online` 还有
`.greet-second::before`）。`prefers-reduced-motion: reduce` 下不闪。

### 一个坑

`#greet-second` 一开始带 `hidden` 属性，而 `css/bizhi.css` 里有
`[hidden] { display: none !important; }`（面板遮罩功能需要它），`!important` 把
`online` 样式的 `display: flex` 直接压掉，秒永远不显示。改成不带 `hidden`，
由 `[data-clock-style="lockscreen"] .greet-second { display: none }` 兜底。

### 验证

`node --check`、`git diff --check`、`tools/check-links.py --selftest` 23/23、
`tools/check-responsive.py` 14 个视口、CSS 大括号 127/127 全过。
`file://` 下用 chromium 探针实测三种样式：`is-out` → `is-in` 都出现
`flipDigitIn` 动画与 `matrix3d`，390×844 / 320×568 / 740×360 / 1280×800
均无裁切、无横向溢出（`overflowX = 0`）。

## 二十、面板顶部那根黑杠：三层原因、三层拆掉

### 症状

浅色壁纸上打开站点面板，最上面「搜索站点…」输入框背后是一条黑色长方块，
像是给输入框加了个黑色阴影。

### 三层原因（都是「在深色毛玻璃上再叠一层」）

灰底对照实测：隐藏壁纸、`html,body` 涂 `#8a8a8a`、只留遮罩与面板，
读同一列的灰度值（越高越亮）。

| 位置 | 原始 | 处理 | 处理后 |
|---|---|---|---|
| 过滤栏 `.panel-tools`（黑渐变 `.96`） | 17–20 | 改成 `transparent`，只剩一条 1px 细线 | 44–50 |
| 筛选框 `.panel-filter`（自身 `backdrop-filter: blur(12px)`） | 44 | 去掉自身 blur | 66 |
| 分类标题 `.panel-sec .title`（自身 `blur(18px)`） | 52 | 去掉自身 blur | 72 |
| 面板本体（空背景） | — | — | 47–50 |

结论：

1. `.panel-tools` 原本铺 `linear-gradient(180deg, rgba(14,16,21,.96), .88 70%, transparent)`，
   而它整个坐在 `.list` 的 `rgba(10,12,16,.55)` 上，同一块区域被压两遍。
2. `.list` 已经 `backdrop-filter: blur(22px)`，子元素再写 `backdrop-filter`（筛选框、
   分类标题）时 Chrome 会把底色再压掉约三成——44 对 66、52 对 72，肉眼就是
   「框后面一块黑」。
3. 连换成「同色同透明度」的 `.55` 叠色也一样压（26），所以这栏不能有任何底色。

### 改法

- `.panel-tools`：`background: transparent`，去掉 `backdrop-filter`，连分隔线也不画
  （`border: 0`）—— 那条 `1px rgba(255,255,255,.08)` 在浅色壁纸上会亮成一行白线，
  比面板本体高出一截，等于把黑杠换成了白杠。
- `.panel-filter` / `.panel-sec .title`：删掉各自的 `backdrop-filter`，
  底色提到 `rgba(255,255,255,.10)`。
- 面板本体 `.list` 的毛玻璃保留（它糊的是页面背景，不是自己人）。

### 顺带：静态资源加版本号

这次排查绕了一圈才发现是**浏览器缓存着旧 CSS**——改完刷新还是老样子，
很容易误判成「没修好」。新增 `tools/bump-assets.py`：

```
python3 tools/bump-assets.py        # 用当天日期，如 20261125a
python3 tools/bump-assets.py v7     # 自定义
```

它把 `index.html` / `status.html` 里所有本地 `css/*.css`、`js/*.js`、
`source/css/*.css` 引用统一加上 `?v=…`（外链不动）。改完样式跑一次，
手机上就不必手动清缓存。

### 验证

灰底探针 390×844：顶栏 44–50、筛选框 66–69、分类标题 72–73、本体 47–78，
全段一致，无黑带；亮壁纸探针逐行扫过面板顶 260px，无孤立高亮行（只有各分类
胶囊自身的 1px 描边）；`tools/check-links.py --selftest` 23/23、
`tools/check-responsive.py` 14 视口、CSS 大括号配平、预览 200。

---

## 二十一、小肥鱼把手贴边收细、改叫「大肥鱼」

原来收起看板娘后把手只从屏幕左边露 10px（`margin-left:-50px`），大半条缩在屏幕外、
三个字被左沿裁掉笔画。中间试过放大，太占地方；最终定为**贴着屏幕左沿的细条**，
并把文字改成「大肥鱼」、在细条里水平居中。

| 位置 | 改动 |
|---|---|
| `css/pet.css` `.pet-toggle` | `width` 60px→**12px**（加左右各 3px `padding`，实际宽 18px），`font-size` 12px→**11px**（`font-weight:600`、`letter-spacing:0`），`text-align:center` 让竖排字水平居中，圆角 `0 4px 4px 0` |
| `css/pet.css` `.pet-toggle.is-shown` | `margin-left` -50px→**0**，整条贴边；hover/focus 不再滑出（避免文字被裁），改为提亮 + 轻投影 |
| `css/pet.css` `.pet-toggle.is-off` | `margin-left` -36px→**0**，竖屏同样贴边，仅保留 `.82` 透明度；hover 不再位移 |
| `index.html` / `js/pet.js` | 把手文字与 `aria-label` 由「小肥鱼」改为「大肥鱼」 |
| `index.html` / `status.html` | 跑 `tools/bump-assets.py 20261222d`，静态资源版本号升到 `20261222d`，避免浏览器缓存旧 CSS |

验证：1280×800 与 390×780 两种视口截图，橙色细条完整贴在左沿、三字居中且无裁切。

---

## 二十二、大肥鱼把手可收纳：平时只露一条，hover 滑出

上一步把把手做成了整条常显的细条，会一直占着页面左沿。这次改成「收纳」式：

- **收纳态**（`.pet-toggle.is-shown`）：整条宽约 18px，`margin-left:-12px`，只露约 **6px** 橙边
- **滑出**：`hover` / `:focus-visible` 时 `margin-left:0`，完整显示「大肥鱼」；移开自动缩回
- **竖屏**（`.is-off`）：同样是收纳态，`margin-left:-6px`（露约 12px，方便手指点），`.82` 透明度
- 过渡由 `1s` 改为 `.32s ease`，滑出更利落；`outline` 去掉以免聚焦出蓝框
- `index.html` / `status.html` 跑 `tools/bump-assets.py 20261222e`，版本号升到 `20261222e`

验证：1280×800 收纳态仅露一条橙边；强制展开态截图三字居中完整。

---

## 二十三、收纳态把手改成一个箭头

上一步把手收成只露一条橙边后，露出的还是被裁掉一半的「大」字，看不出是什么。
这次让**收纳态只显示一个白色向右的小三角箭头**，hover / 聚焦才换成竖排的「大肥鱼」：

- `.pet-toggle::before` 用 CSS 边框画一个向右的小三角（`border-width:6px 0 6px 8px`、白色），
  绝对定位 `top/left:50%` + `translate(-50%,-50%)` 居中；hover / `:focus-visible` 时隐藏
- `.pet-toggle` 去掉原来的 `margin-left:-12px/-6px` 收进屏幕外的做法，改为 `margin-left:0` 贴边；
  `min-height:44px` 让箭头态和文字态一样高，切换时不会跳动
- `.pt-label` 默认 `display:none`，hover / 聚焦才 `display:inline`
- `index.html` / `status.html` 跑 `tools/bump-assets.py 20261222f`，版本号升到 `20261222f`

验证：收纳态为贴左沿的橙条 + 居中白色右向三角；展开态为竖排「大肥鱼」三字，两态同高。
