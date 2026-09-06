# 钩子与 API 参考

## 钩子系统

动作钩子（do_action）：到点执行你的回调（可 echo）。
过滤器钩子（apply_filters）：把值交给你加工后再 `return`。

- `add_action($钩子, $回调, $优先级 = 10)`
- `add_filter($钩子, $回调, $优先级 = 10, $参数个数)`

### 前台

| 钩子 | 类型 | 说明 | 回调参数 |
|------|------|------|---------|
| `qm_head` | 动作 | 前台 `<head>`（v2.2 起附带上下文） | `$ctx`：`title/page/id/url` |
| `qm_sidebar` | 动作 | 侧栏所有小部件之后 | — |
| `qm_sidebar_top` | 动作 | **侧栏顶部、分类之前**（v2.3.4） | — |
| `qm_sidebar_links` | 动作 | 侧栏“链接”列表内 | — |
| `qm_footer` | 动作 | 页脚区 | — |
| `qm_post_content` | 过滤器 | 单篇文章正文输出前 | `$content, $post` |
| `qm_post_footer` | 过滤器 | 文章页脚（标题/链接/作者/协议） | `$html, $post` |
| `qm_emotion_list` | 过滤器 | 评论表情列表（默认组 → 追加/覆盖） | `$list`（EmotionArray） |

### 列表 / 后台（v2.1+）

| 钩子 | 类型 | 说明 | 回调参数 |
|------|------|------|---------|
| `qm_posts_list` | 过滤器 | `load_posts()` 结果（可置顶排序/增删） | `$posts, $filter` |
| `qm_post_row_actions` | 过滤器 | 后台文章行操作区 | `$html, $post, $token` |
| `qm_admin_posts_head` | 动作 | 后台文章管理页顶部（GET 切换请求等） | — |
| `qm_admin_footer` | 动作 | 后台页面底部 | — |

### 评论（v2.2+）

| 钩子 | 类型 | 说明 | 回调参数 |
|------|------|------|---------|
| `qm_comment_data` | 过滤器 | 评论写入前；返回 `false` 即拒绝 | `$comment, $post` |
| `qm_comment_meta` | 动作 | 每条评论渲染处（归属地徽标等） | `$comment` |

拦截评论时可通过 `$GLOBALS['qm_comment_error'] = '原因';` 让前台显示具体原因。

## 常用系统函数

### 数据

| 函数 | 说明 |
|------|------|
| `get_setting($key, $default = '')` | 读站点配置 |
| `save_config($array)` | 保存配置（合并，不丢其它键） |
| `load_data($file, $default)` | 读 PHP return 数组文件（同请求内缓存） |
| `save_data($file, $array)` | 写数据文件（自动生成并刷新缓存） |
| `DATA_DIR` | `data/` 绝对路径（受 .htaccess/nginx 保护） |

### 内容

- `e($str)`：HTML 转义（输出用户内容必用）
- `make_summary($html, $len)`：去标签截摘要
- `md_to_html($md)`：Markdown → HTML（内置轻量渲染）
- 表情包（v2.3.1）：`qm_get_emotions()` / `qm_emotion_picker_html()` / `qm_emotions_render_html()`（`includes/emotions.php`）
- 头像（v2.4）：`qm_avatar_url($email, $size)` —— Cravatar/Gravatar 头像地址（邮箱 md5）
- 友链（v2.4）：`get_links_ordered()` —— 按名称或随机返回友链（受设置 `links_order` 影响）
- `format_date($ts)` / `slugify($str)`
- `render_post_footer($post)`：文章页脚 HTML

### 数据读取

- `load_posts($filter)`（支持 `status`、`category_id`；内部走 `qm_posts_list` 过滤器）
- `load_post($id)`、`save_post($id,$data)`、`delete_post($id)`
- `load_comments($post_id = null)`、`add_comment($data)`、`recount_comment_count($post_id)`
- `build_comment_tree($post_id)`：已审核评论 → `['top'=>.., 'by_id'=>..]`
- `load_categories()` / `save_categories()`、`load_links()` / `save_links()` 等
- `site_base_url()`：站点根地址（自动推断或取配置）

### 邮件

- `qm_send_mail($to, $subject, $text, $html = null)`：SMTP 优先，回退 PHP mail()
- 评论通知封装：`qm_notify_new_comment()`（站长）、`qm_notify_mentions()`（@提及）、`qm_notify_reply()`（回复楼中楼）
- `qm_text_to_html($text)`：纯文本 → 简单 HTML（发邮件正文用）

### 其它

- `get_active_theme()`、`list_themes()`、`theme_css_url()`
- `get_plugin_info($slug)`、`list_plugins()`、`is_plugin_active($slug)`
- `csrf_token()` / `verify_csrf()` / `csrf_field()`、`is_logged_in()`、`require_login()`、`qm_session_start()`
- `QM_VERSION`：当前系统版本（v2.3.0）

## 数据字段

### 文章（`data/posts/<id>.php`）

`id / title / slug / content(HTML) / md_source / format(md|html) / summary / category_id / status(0草稿 1发布) / tags[] / view_count / comment_count / sticky / author_id / author_name / created_at / updated_at`

### 评论（`data/comments.php`）

`id / post_id / parent_id / author_name / author_email / author_url / content / status(0待审 1已审) / created_at / ip / geo_country / geo_cc / geo_region / geo_city / geo_isp`

### 主题 `theme.php` 返回

`name / description / version / author / dark_support(0|1)`

### 插件

- `plugin.json`：`name / description / version / author`
- 设置页：插件自带 `admin.php`（启用后插件市场出现「设置」）
- 部分插件的设置/缓存数据文件：`data/plugin_*.php`

## 主题系统内部

- `theme_css_url()`：启用主题非 default 且带 `style.css` → 用它的 css，否则回退 `assets/style.css`
- 深色：`dark_support => 1` + `html[data-theme="dark"]` CSS 变量；前端导航自动出现 🌓 按钮，无需自己写 JS
