# 主题开发

> 轻墨主题是一层“皮肤”：放进 `themes/` 的一个文件夹，声明自己是谁并提供 `style.css`，前台就换了一副面孔。页面结构仍由核心模板（`includes/header.php`、`index.php`、`includes/footer.php`）提供。

## 目录结构

```text
themes/主题名/
├── theme.php   # 名片（返回数组）
├── style.css   # 决定前台样式的样式表
├── script.js   # 可选：主题自带 JS（v2.9.0+，在 </body> 前以 defer 加载）
└── header.js   # 可选：需要尽早执行的脚本（v2.9.0+，加载在 <head>）
```

> 也支持放在 `assets/` 下：`assets/script.js`、`assets/header.js`；页脚脚本还可用 `theme.js` 作为文件名。`default` 主题不加载主题 JS。

`theme.php` 示例：

```php
<?php
return [
    'name' => '我的主题',
    'description' => '一句话介绍',
    'version' => '1.0.0',
    'author' => '你',
    // 支持深色模式则加：'dark_support' => 1,
];
```

## 主题自带 JS（v2.9.0+）

- 也可以在 `theme.php` 里**声明任意文件名**：`'js' => 'petals.js'`（页脚）或 `'js_head' => ['a.js','b.js']`（头部），字符串或数组都支持
- 把脚本放进主题目录即可，**不需要改核心模板**：
  - `script.js`（或 `theme.js`、`assets/script.js`）→ 每个页面 `</body>` 前加载，带 `defer`，不阻塞渲染
  - `header.js`（或 `assets/header.js`）→ 加载在 `<head>` 里，适合埋点/需要在渲染前执行的逻辑
- 输出地址自动带版本号（`?v=QM_VERSION`），发版后自动破缓存
- 主题 JS 只在前台页面输出；后台不加载
- 页面里核心已经提供的 JS（评论表情面板、图片灯箱、免刷新轮询）与主题 JS 各自独立，互不影响

`script.js` 示例：

```js
(function () {
    'use strict';
    // 例：给 html 打个标记，方便 CSS 针对“有 JS”的情况做样式
    document.documentElement.setAttribute('data-theme-js', 'mytheme');
})();
```

## CSS 路由规则

- 后台启用某主题后，若它**不是 `default`** 且自带 `style.css` → 前台引用 `themes/<主题名>/style.css`；
- 否则回退 `assets/style.css`（默认复古主题即这种）。

> 建议：从内置主题复制一份开始改（`paper` 最简单、`modern` 示范变量化+深色、`sakura` 示范全套组件粉彩化）。

## 需要覆盖的舞台（选择器清单）

前台结构大致如下（`<body class="theme-<主题名>">`）：

- **外壳与头**：`.container`、`.header`、`.site-title`、`.desc`、`.nav`（含 `.nav-sep` 竖线分隔）、`.search-box / .search-input / .search-btn`
- **两栏**：`.main`、`.sidebar`、`.sidebar .box h3`、`.clear`
- **文章列表**：`.post-item`、`.post-item h2 a`、`.post-meta`、`.post-summary`、`.tag-list a`
- **文章页**：`.post-content`、`.content`（含 `pre/code/blockquote/img`）、`.post-footer`
- **评论**：`.comment-list`、`.comment-item`（`#comment-N` 锚点）、`.comment-meta`、`.comment-content`、`.comment-children`（楼中楼）、`.reply-btn`、`.at-mention`、`.emoji-bar .em`、`.comment-form`、`.qm-comment-geo`（归属地徽标）
- **友链**：`.links-page`、`.friend-links`、`.friend-link`
- **杂项**：`.pagination`、`.msg.success/.error`、`.footer`

移动端记得在媒体查询里把 `.main/.sidebar` 改为 `float:none; width:100%`（参考内置主题的 `@media`）。

## 深色模式（modern 主题的玩法）

1. `theme.php` 加 `'dark_support' => 1`：系统会自动按用户偏好/记忆给 `<html>` 设置 `data-theme`，并在导航渲染 🌓 切换按钮——**不用写 JS**；
2. `style.css` 用 CSS 变量，再给深色补一套值：

```css
:root { --bg:#faf8f5; --text:#2d2d2d; --card:#fff; --accent:#e8a0bf; color-scheme:light; }
html[data-theme="dark"] {
    --bg:#17121a; --text:#e7dce4; --card:#241c26; --accent:#e8a0bf; color-scheme:dark;
}
body { background:var(--bg); color:var(--text); }
```

**别写硬编码十六进制色**（尤其背景/输入框/边框），否则深色下会“亮瞎眼”。

## 局限与边界

- 主题不能替换核心模板的标签结构；要动整体布局只能改模板（影响所有主题）或交给“会做页面的插件”。
- 想往 `<head>` 注入额外内容（字体、统计），用插件钩 `qm_head`（见 [插件开发](Plugin-Dev.md)），主题不要自己 echo。
- 主题文件夹可放其它静态资源（图片/字体），通过相对路径引用即可。

## 分发

把含 `theme.php` + `style.css` 的文件夹打成 zip；对方解压到站点根目录 `themes/` 后，后台「主题市场」即可看到并启用。检查清单：首页/归档/文章页/友链页/评论楼中楼/搜索框/移动端收拢/深色输入框，各看一遍。
