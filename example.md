# 功能示例

这一页把所有功能都演示一遍：每节先给写法（代码块），紧接着是实际效果。把这页的源码对照着看，就是完整的使用说明。

## 提示框 Alerts

段落以 `Note:`、`Warning:`、`Hint:` 开头（冒号也可以换成感叹号），自动变成提示框：

```
Note: 这是普通提示。
Warning: 这是警告。
Hint: 这是小技巧。
```

Note: 这是普通提示，蓝色边框。

Warning: 这是警告，黄色边框。

Hint: 这是小技巧，绿色边框。

## 文本格式

标准 GitHub 风格 Markdown：**粗体**、*斜体*、~~删除线~~、`行内代码`、[链接](https://github.com/Dynalon/mdwiki)。

> 引用块：大于号开头的段落。

任务列表：

- [x] 已完成
- [ ] 未完成

## 表格

```
| 名称 | 数量 | 备注 |
|---|---:|---|
| 苹果 | 3 | 红的 |
```

| 名称 | 数量 | 备注 |
|---|---:|---|
| 苹果 | 3 | 红的 |
| 香蕉 | 5 | 黄的 |

## 代码块

三个反引号加语言名，自动语法高亮（highlight.js，只在有代码块的页面加载）：

    ```js
    console.log("hello");
    ```

```js
console.log("hello");
const sum = (a, b) => a + b;
```

## 页面链接与锚点

- 链接到其他 `.md` 文件会自动转成站内路由：[回首页](index.md)
- 链接到本页标题：[跳到图表一节](#图表-chart)
- 子目录里的文件用相对路径即可，如 `docs/guide.md`，图片和链接都按当前页面所在目录解析

## 图片与灯箱

图片正常写，点击任意图片会全屏放大（灯箱），再点关闭：

```
![说明文字](图片地址)
```

![示例图片](https://picsum.photos/seed/mdwiki/800/400)

## 图片排版

和原版一样，图片在段落里的位置决定排版，不需要额外语法：

**图在段落开头 → 左浮动，文字绕排：**

![左图](https://picsum.photos/seed/left/400/300) 这段文字会绕在图片右侧。图片占段落宽度约 45%，带边框和图注（图注取图片的 alt 文字）。继续写足够多的文字就能看到绕排效果：MDwiki 的排版规则来自原版 basic_skeleton，图先出现就左浮，文字先出现就右浮。

**文字在前、图在后 → 右浮动：**

这段文字先出现。![右图](https://picsum.photos/seed/right/400/300) 图片跟在文字后面，于是浮到右侧，这后面的文字绕在图片左侧排版。同样带边框和图注（alt 文字）。继续写足够多的文字就能看到绕排：原版规则是看段落里第一个内容是图还是文字，图先出现左浮、文字先出现右浮，不需要任何额外语法，写 Markdown 的时候把图片放在想要的位置即可。

**一段里多张图、没有文字 → 图片组网格：**

![图一](https://picsum.photos/seed/g1/400/300)
![图二](https://picsum.photos/seed/g2/400/300)
![图三](https://picsum.photos/seed/g3/400/300)

**单独一张图 → 居中大图**（见上面「图片与灯箱」一节）。所有图片点击都能全屏放大。

## 标题锚点

鼠标悬停在任意二级/三级标题上，标题后会出现 ¶ 锚点链接，点击得到该节的直达网址，分享给别人打开就定位到这一节。

## 数学公式 Math

页面里放一个 `[gimmick:math]()` 启用公式（只在用到的页面加载公式库），然后行内公式用单个 `$` 包裹，独立公式用 `$$` 包裹，语法是 LaTeX：

```
行内：$E=mc^2$
独立：$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$
```

[gimmick:math]()

行内公式：质能方程 $E=mc^2$，圆面积 $A=\pi r^2$。

独立公式：

$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$

## 图表 Chart

`[gimmick:chart](bar)` 或 `[gimmick:chart](line)`，紧跟一张 Markdown 表格：第一列是横轴标签，其余每列是一组数据。表格会被图表替换，鼠标悬停在柱子/圆点上看数值。

```
[gimmick:chart](bar)

| 月 | 甲 | 乙 |
|---|---|---|
| 1月 | 3 | 5 |
| 2月 | 7 | 2 |
```

[gimmick:chart](bar)

| 月 | 甲 | 乙 |
|---|---|---|
| 1月 | 3 | 5 |
| 2月 | 7 | 2 |
| 3月 | 4 | 6 |

折线图同理，把参数换成 `line`：

[gimmick:chart](line)

| 月 | 甲 | 乙 |
|---|---|---|
| 1月 | 3 | 5 |
| 2月 | 7 | 2 |
| 3月 | 4 | 6 |

## YouTube 嵌入

`[gimmick:youtube](视频ID)`，ID 是网址里 `watch?v=` 后面的那串：

```
[gimmick:youtube](aqz-KE-bpKQ)
```

[gimmick:youtube](aqz-KE-bpKQ)

## iframe 嵌入

任意网页都能嵌：`[gimmick:iframe](网址)`。

```
[gimmick:iframe](https://example.com)
```

[gimmick:iframe](https://example.com)

## 主题

- 右上角 🌓 按钮切换深色/浅色，选择会记住；不手动选时跟随系统
- 在 `config.json` 里设默认主题和站点标题，全部选项见下节
- 原版 Bootswatch 主题名也认：`cyborg`、`slate`、`superhero`、`dark` 映射为深色，其余为浅色
- 页面里也可以用 `[gimmick:themechooser](dark)` 指定本页主题

## config.json 全部选项

站点根目录放一个 `config.json`（可选，没有就用默认值）：

| 选项 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `title` | 字符串 | navigation.md 的一级标题 | 站点标题，显示在左上角和浏览器标签 |
| `theme` | 字符串 | 跟随系统 | `dark`/`light`，或原版 Bootswatch 名（cyborg/slate/superhero 映射深色） |
| `lineBreaks` | 字符串 | `gfm` | `gfm` 单换行即换行；`original` 单换行不换行、空行才分段 |
| `useSideMenu` | 布尔 | `true` | `false` 关闭右侧页内目录 |
| `anchorCharacter` | 字符串 | `¶` | 标题悬停锚点的字符 |
| `additionalFooterText` | 字符串 | 无 | 页脚追加文字 |

示例：`{"title": "我的 Wiki", "theme": "dark", "lineBreaks": "original"}`

## 导航菜单 navigation.md

```
# 站点名

- [首页](index.md)
- [示例](example.md)
- 更多
  - [外部链接](https://example.com)
```

一级标题是站点名（左上角），列表是菜单，嵌套列表变成下拉菜单。

## 和原版的差异

- 砍掉的 gimmick：yuml（服务已过时）、leaflet 地图、图片轮播、GitHub Gist、ForkMeOnGitHub、Twitter/Facebook 按钮、Google Maps
- 代码高亮用 highlight.js（原版 Prism）；公式用 Temml 转原生 MathML，不再是 MathJax；图表是原生 SVG，不再是 Chart.js
- 其余写法与原版兼容，旧的 `.md` 文件可以直接搬过来
