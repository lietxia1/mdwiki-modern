# MDwiki Modern

[Dynalon/mdwiki](https://github.com/Dynalon/mdwiki) 的现代化单文件重构：一个 `index.html`（约 330 行）+ 你的 Markdown 文件，零构建，部署到任意静态服务器或 GitHub Pages 即可。在线示例：https://lietxia1.github.io/mdwiki-modern/

## 功能

- **Markdown**：GitHub 风格（表格、任务列表、删除线），[marked](https://github.com/markedjs/marked) 18.4.2 解析
- **安全渲染**：原生 Sanitizer API `setHTML()` 净化（Chrome/Edge/Firefox），Safari 回退 [DOMPurify](https://github.com/cure53/DOMPurify)（懒加载）；防 XSS，无字符串拼接 innerHTML
- **路由**：`#!page.md` 哈希路由，子目录相对链接/图片自动解析，锚点 `#!page.md#标题`，页面切换 View Transitions 动画
- **导航**：`navigation.md` 生成顶部菜单（一级标题=站点名，嵌套列表=下拉菜单）
- **页内目录**：右侧 h2/h3 目录，滚动高亮当前节；标题悬停出现 ¶ 锚点直达链接
- **主题**：深色/浅色跟随系统，右上角手动切换并记住；原版 Bootswatch 名映射深/浅色
- **提示框**：段落以 `Note:` / `Warning:` / `Hint:` 开头自动成框
- **代码高亮**：[highlight.js](https://github.com/highlightjs/highlight.js)，只在有代码块的页面懒加载，深/浅色主题
- **数学公式**：`[gimmick:math]()` 启用，`$...$` 行内、`$$...$$` 独立，[Temml](https://github.com/ronkok/Temml) 转原生 MathML（懒加载，无字体文件）
- **图表**：`[gimmick:chart](bar|line)` + Markdown 表格，原生 SVG 柱状/折线图
- **嵌入**：`[gimmick:youtube](视频ID)`、`[gimmick:iframe](网址)`
- **图片排版**（与原版一致）：图在段首左浮动绕排、文字在前右浮动、一段多图成网格、单图大图；边框+图注（alt 文字）；点击全屏灯箱
- **config.json**：`title`、`theme`、`lineBreaks`（gfm/original）、`useSideMenu`、`anchorCharacter`、`additionalFooterText`

详细用法见站点示例页 `example.md`，每节都是写法+效果对照。

## 与原版的区别

| | 原版 0.7.0 | 本版 |
|---|---|---|
| 构建 | Grunt 0.4 + Bower + Uglify | 无构建 |
| 框架 | jQuery 1.8.3 + Bootstrap 3.0 | 原生 JS/CSS（嵌套、light-dark()） |
| Markdown | 内置旧版 marked | marked 18.4.2（ESM CDN，常驻唯一依赖） |
| 代码量 | ~5500 行 JS + extlib | 单文件约 330 行 |
| 高亮/公式/图表 | Prism/MathJax/Chart.js 打包 | highlight.js/Temml 懒加载，图表原生 SVG |

不兼容：Bootswatch 全套主题（仅深/浅色）、leaflet/yuml/gist/carousel gimmick（图片灯箱为原生 `<dialog>`，替代 colorbox）。

## 使用

把 `index.html` 和你的 `.md` 文件放进任意静态服务器或 GitHub Pages。
本地预览：`python3 -m http.server` 后打开 http://localhost:8000
（不能用 `file://` 直接打开，fetch 本地 md 会被浏览器拦截——原版同样如此。）
