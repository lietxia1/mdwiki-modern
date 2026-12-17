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

三个反引号加语言名。代码只做等宽排版，不做语法高亮（为了零依赖）：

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

## GitHub Gist

`[gimmick:gist](gist的ID)`：

```
[gimmick:gist](5641564)
```

[gimmick:gist](5641564)

## 图片轮播 Carousel

`[gimmick:carousel]()` 后面同一段落里放多张图片，横向滑动切换：

```
[gimmick:carousel]()
![图1](...)
![图2](...)
```

[gimmick:carousel]()
![图1](https://picsum.photos/seed/a/800/400)
![图2](https://picsum.photos/seed/b/800/400)
![图3](https://picsum.photos/seed/c/800/400)

## 主题

- 右上角 🌓 按钮切换深色/浅色，选择会记住；不手动选时跟随系统
- 在 `config.json` 里设默认主题和站点标题：`{"title": "我的 Wiki", "theme": "dark"}`
- 原版 Bootswatch 主题名也认：`cyborg`、`slate`、`superhero`、`dark` 映射为深色，其余为浅色
- 页面里也可以用 `[gimmick:themechooser](dark)` 指定本页主题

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

- 砍掉的 gimmick：yuml（服务已过时）、leaflet 地图、ForkMeOnGitHub、Twitter/Facebook 按钮、Google Maps
- 代码不高亮；公式用 Temml 转原生 MathML，不再是 MathJax；图表是原生 SVG，不再是 Chart.js
- 其余写法与原版兼容，旧的 `.md` 文件可以直接搬过来
