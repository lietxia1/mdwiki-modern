# MDwiki Modern

[Dynalon/mdwiki](https://github.com/Dynalon/mdwiki) 的现代化单文件重构。

## 与原版的区别

| | 原版 0.7.0 | 本版 |
|---|---|---|
| 构建 | Grunt 0.4 + Bower + Uglify | 无构建，`index.html` 直接部署 |
| 框架 | jQuery 1.8.3 + Bootstrap 3.0 | 原生 JS/CSS（CSS 变量主题） |
| Markdown | 内置旧版 marked | marked 18.4.2（ESM CDN） |
| 代码量 | ~5500 行 JS + extlib | 单文件 ~180 行 |
| 高亮/公式/图表 | Prism 1.4 等打包 | Temml 按需懒加载，图表原生 SVG |

## 兼容性

保留原版约定：`navigation.md` 菜单、`#!page.md` 路由、`config.json`（`title`/`theme`）、
相对链接/图片路径、Note:/Warning:/Hint: 提示框、gimmick 链接
（themechooser / youtube / iframe / gist / carousel / math / chart）。

不兼容：Bootswatch 主题名（仅映射深/浅色）、colorbox/leaflet gimmick（图片改原生 `<dialog>` 灯箱）。

## 使用

把 `index.html` 和你的 `.md` 文件放进任意静态服务器或 GitHub Pages 即可。
本地预览：`python3 -m http.server` 后打开 http://localhost:8000
（注意：不能用 `file://` 直接打开，fetch 本地 md 会被浏览器拦截——原版同样如此。）
