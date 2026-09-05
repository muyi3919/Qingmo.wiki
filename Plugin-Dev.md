# 插件开发

> 插件是轻墨的扩展位：不用改核心文件，就能往前台加功能、改文章输出、发通知邮件、拦截评论、加后台设置页。

## 目录结构

```text
plugins/我的插件/
├── plugin.json   # 名片（必需）
├── plugin.php    # 入口：加载时注册钩子（必需）
└── admin.php     # 可选：后台「设置」页（启用后插件市场出现「设置」入口）
```

`plugin.json`：

```json
{ "name": "插件名", "description": "说明", "version": "1.0.0", "author": "你" }
```

`plugin.php` 骨架（第一行是安全护栏）：

```php
<?php
if (!defined('QM_BOOT')) { exit('Access denied'); }

add_action('qm_footer', function () {
    echo '<p class="qm-greet">感谢阅读，欢迎常来。</p>';
});
```

启用：后台 → 插件市场 → 启用。停用 = 不再 include，副作用归零。

## 钩子地图（v2.3）

| 钩子 | 类型 | 位置 | 参数 |
|------|------|------|------|
| `qm_head` | 动作 | 前台 `<head>` | 上下文数组 `title/page/id/url` |
| `qm_sidebar` | 动作 | 侧栏小部件之后 | — |
| `qm_sidebar_links` | 动作 | 侧栏“链接”列表内 | — |
| `qm_footer` | 动作 | 页脚区 | — |
| `qm_post_content` | 过滤器 | 文章正文输出前 | `$content, $post` |
| `qm_post_footer` | 过滤器 | 文章页脚输出前 | `$html, $post` |
| `qm_posts_list` | 过滤器 | `load_posts()` 结果 | `$posts, $filter` |
| `qm_post_row_actions` | 过滤器 | 后台文章列表行操作 | `$html, $post, $token` |
| `qm_admin_posts_head` | 动作 | 后台文章管理页顶部 | — |
| `qm_comment_data` | 过滤器 | 评论写入前（可拦截） | `$comment, $post` |
| `qm_comment_meta` | 动作 | 每条评论渲染处 | `$comment` |
| `qm_admin_footer` | 动作 | 后台页底部 | — |

要点：

- 动作（do_action）：到点 echo/做事；过滤器（apply_filters）：把值加工后 `return`。
- `qm_comment_data` 返回 `false` 即拒绝评论，可通过 `$GLOBALS['qm_comment_error']` 给出原因（前台会显示）。
- 过滤器回调参数个数要与注册时第 4 参一致：`add_filter('qm_post_content', 'fn', 10, 2)`。

## 自带后台设置页（v2.1+）

启用且带 `admin.php` 的插件，会在插件市场出现「设置」入口（页面已登录鉴权）。`admin.php` 自己画表单、自己保存：

```php
<?php
if (!defined('QM_BOOT')) { exit('Access denied'); }
$ok = '';
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!verify_csrf($_POST['csrf_token'] ?? '')) {
        echo '<div class="msg error">安全验证失败</div>';
    } else {
        $data = load_data(DATA_DIR . '/plugin_hello.php', []);
        $data['text'] = trim($_POST['text'] ?? '');
        save_data(DATA_DIR . '/plugin_hello.php', $data);
        $ok = '已保存。';
    }
}
$text = load_data(DATA_DIR . '/plugin_hello.php', [])['text'] ?? '';
if ($ok) echo '<div class="msg success">' . e($ok) . '</div>';
?>
<form method="post" class="admin-form" style="max-width:520px;">
    <?php csrf_field(); ?>
    <label>文字</label>
    <textarea name="text" style="height:80px;"><?php echo e($text); ?></textarea>
    <p><input type="submit" value="保存"></p>
</form>
```

## 数据与常用能力

- 读配置 `get_setting('键', 默认)`；写配置用 `save_config()`（会保留其它键）。
- 读/写自己的数据：`load_data($文件路径, [])` / `save_data($文件路径, $数组)`，放 `DATA_DIR` 下（目录受 .htaccess/nginx 保护）。
- 其它常用：`e()` 转义、`load_posts/load_post/load_categories/load_comments/load_links`、`site_base_url()`、`md_to_html()`、`render_post_footer($post)`、`qm_send_mail($to,$subject,$text,$html=null)`（走后台 SMTP/mail 配置）。
- 发任意逻辑通知前先看数据里是否有邮箱字段（评论现在必填邮箱，记得只在“必要通知”里用，页面不要暴露）。

## 内置插件 = 活教材

- `footer-beian`：动作钩子 + 设置页（后台填备案文字）
- `sidebar-notice`：动作钩子 + 设置页（后台填公告）
- `post-copyright`：过滤器示例
- `qingmo-sticky`：`qm_posts_list` / `qm_post_row_actions` / `qm_admin_posts_head` 示例
- `comment-geo`：`qm_comment_data` / `qm_comment_meta` + 缓存 + 设置页
- `qingmo-seo`：`qm_head`（带上下文）+ 生成 sitemap.xml
- `qingmo-antispam`：`qm_comment_data` 拦截示例

## 扩展评论表情包（v2.3.1）

表情列表通过过滤器暴露（参考 Argon 的 `argon_emotion_list`）：

```php
add_filter('qm_emotion_list', 'my_emotions');
function my_emotions($list) {
    $list[] = [
        'groupname' => '小恐龙',
        'description' => '示例图片表情组',
        'list' => [
            ['type' => 'text', 'text' => '(≧ω≦)', 'title' => '开心'],
            ['type' => 'sticker', 'code' => 'dino-joy',
             'src' => site_base_url() . '/assets/stickers/dino/1.png', 'title' => '小恐龙开心'],
        ],
    ];
    return $list;
}
```

- `text`：`text` 为插入的字符串（颜文字 / emoji）；
- `sticker`：`src` 为图片地址、`code` 为不带冒号的代码——访客输入 `:dino-joy:` 就会在评论里渲染成图片（未知代码原样保留）；
- 表情实现与默认组见 `includes/emotions.php`。

## 踩坑清单

1. 过滤器忘记 `return` → 内容消失；
2. 具名函数/全局量记得加插件前缀，避免撞名；
3. 输出任何用户数据一律 `e()`；
4. 涉及写 `data/` 的文件用 `save_data`（会自动生成 `<?php return ...;` 结构并刷新缓存），别手写格式；
5. 分发时把 `admin.php` 一起打进 zip。

完整钩子签名与系统函数列表见 [钩子与 API 参考](Hooks-API.md)。
