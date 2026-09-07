# 更新日志

## v2.6.0（当前）

- 免刷新实时评论/文章：文章页每 ~12 秒轮询新评论并直接上屏（评论数同步、已展开的楼保留），首页/归档每 ~45 秒轮询新文章自动上屏；页面在后台标签时自动暂停
- 评论树与文章列表渲染抽成公共函数（`qm_render_comment_items` / `qm_render_post_item_html` 等），新增轻量 JSON 接口 `index.php?page=ajax`
- "回复"按钮改为事件委托，AJAX 刷新出的新评论可直接回复

## v2.5.3

- 修复评论"收到邮件却没入库"：写入失败（多为 `data/` 目录/文件无写权限）不再假装成功，明确提示"评论保存失败：data 目录无写入权限"，且不再发送误导性通知邮件（`save_data` 现在返回是否成功，`add_comment` 透传结果）

## v2.5.2

- 评论 md 图片内联限宽：Markdown 图片在评论内直接输出 `max-width:240px` 内联样式，不再依赖 CSS 是否生效（旧缓存/换主题也不会撑爆）
- 样式表链接带版本号：`style.css?v=版本号`，发版后浏览器自动加载新样式

## v2.5.1

- 修复图文混排撑破评论区：颜文字/表情码等无空格长文本与图片混排时自动折行（`overflow-wrap: anywhere`），四个主题同步

## v2.5.0

- 内置 **B站小黄脸表情 194 枚**：图片随系统发布在 `assets/emotions/bilibili/`，映射见 `includes/emotion-bilibili.php`；表情面板新增「B站」分组，120 个拼音码（`:doge:` `:huaji:`…）+ 74 个补充码（`:bili-extra-N:`）
- 表情面板改版：顶部**分类名 Tab**（颜文字 / Emoji / B站…），点击切换只显示当前组，不再横向铺开
- 评论支持 **Markdown**（加粗/链接/行内代码/图片），评论内图片自动限宽 240px 缩略显示
- **图片点击放大灯箱**：正文与评论区图片点击全屏查看，‹ › 翻页、Esc / 点空白 / ✕ 关闭
- 登录页重做：全新内嵌样式卡片页面
- 评论框 **B站风随机占位提示**：每次聚焦换一句俏皮话，并附「（支持md格式哦）」

## v2.4.0

- 邮件发送明确化：SMTP/PHP mail 失败给出具体原因（连接失败/登录失败/被服务器拒绝/mail 不可用），测试邮件成功/失败均有明确提示与排查建议
- 友链增强：支持分类与图标，友链页按分类分组；站点设置可「按名称 / 每次刷新随机」排序
- 评论区头像：每条评论显示 Cravatar/Gravatar 头像（`qm_avatar_url`，邮箱 md5，不暴露邮箱）
- 评论无限叠楼 + 默认折叠：取消 3 层限制可任意深；子回复默认收起，点「展开回复(N 条)」逐层展开/收起

## v2.3.4

- 按日归档页 `page=date`（`index.php?page=date&date=YYYY-MM-DD`）
- 侧栏顶部钩子 `qm_sidebar_top`（分类之前）
- 侧栏公告 v1.2：默认置顶显示，支持标题与位置（顶部/底部）

## v2.3.3

- 修复在线更新 GitHub 404：`owner/repo` 改为分两段 URL 编码（此前 `/` 变 `%2F` 导致 404）
- 在线更新逻辑重构为 `qm_ota_run_update()`；404 提示区分“不存在/私有/格式错误”

## v2.3.2

- 在线更新临时目录改到系统 `sys_get_temp_dir()`（不再依赖 `data/` 建子目录）
- GitHub 网络错误/限流/404 给出具体提示并引导自定义 zip 直链；根目录无写权限时明确提示

## v2.3.1

- RSS 2.0 规范修正：统一 XML 转义（修复 `&amp;amp;` 双重转义）、CDATA 安全处理 `]]>`
- 新增 Atom 1.0 订阅源：`/atom.php`（feed/entry 全要素 + 全文 `content`）
- `rss.php` / `atom.php` 均加 `no-cache` 头 → 发布后实时可抓
- 评论表情包：可折叠面板（默认收起）；内置「颜文字 / Emoji」两组，插件用 `qm_emotion_list` 过滤器可追加 `text` / `sticker` 表情（sticker 以 `:code:` 渲染）

## v2.3.0

- 反垃圾评论插件 `qingmo-antispam`（间隔 / IP 限频 / 链接上限 / 关键词·邮箱·昵称黑名单 / 最短长度，命中给出原因）
- 回复提醒：点“回复”发楼中楼时给被回复者发邮件（`qm_notify_reply`）
- 评论邮箱必填（前后端双重校验）+ cookie 记忆昵称/邮箱/主页自动预填
- 评论归属地完善：国家码国旗 + 运营商，悬停显示完整 IP（`comment-geo`）
- SEO 插件 `qingmo-seo`：canonical / Open Graph / Twitter Card / 文章 JSON-LD，设置页可生成 `sitemap.xml`
- RSS 增强：全文 `content:encoded` + 作者 / 分类 / 标签 / 更新时间 / atom self
- 页脚自定义：站点设置 `footer_extra`（HTML，输出到每个页面底部）
- 后台改为左侧边栏布局（仿 WordPress），当前页高亮，窄屏自动折叠
- `qm_head` 附带页面上下文；`qm_comment_data` 支持通过 `$GLOBALS['qm_comment_error']` 给出拒绝原因

## v2.2.0

- 评论归属地插件 `comment-geo`（轻墨版 Easy Location：记录 IP + 在线查归属地 + 本地缓存）
- 核心新增评论扩展点：`qm_comment_data`（写入前过滤器）、`qm_comment_meta`（渲染动作）
- 在线更新：后台「系统更新」检查 GitHub 最新提交并一键覆盖站点（自动跳过 data/uploads/.git），支持自定义 zip 直链
- 引入版本常量 `QM_VERSION`

## v2.1.x

### v2.1.1

- 修复 PHP 8.2 下 SMTP 类动态属性弃用警告（显式声明 `lastReply`），加固连接失败路径

### v2.1.0

- 插件后台设置页机制：启用且自带 `admin.php` 的插件在插件市场出现「设置」入口
- 页脚备案 / 侧栏公告文案改为后台填写（`admin.php` 示例）
- 文章置顶插件 `qingmo-sticky`
- 核心新增列表/后台扩展点：`qm_posts_list`、`qm_post_row_actions`、`qm_admin_posts_head`、后台文章列表 `[置顶]` 徽章

## v2.0.0

- 全新界面：现代卡片主题（浅/深色一键切换，跟随系统偏好）
- 三模式文章编辑器：Markdown（实时预览）/ 可视化 / HTML；图片拖拽/粘贴上传
- 请求内数据缓存（更快、更省内存）
- 评论重构：嵌套回复（3 层）、表情快捷输入、`@提及`、站长新评论邮件
- 本地主题市场 / 插件市场（无需联网，一键启用）
- 友链系统（后台增删改 + 前台卡片 + 侧栏）
- 文章页脚：标题 / 链接 / 作者 / 使用协议（后台可配）
- 邮件：内置轻量 SMTP 客户端（SSL/STARTTLS/AUTH LOGIN、PLAIN）
- 安全与体验：登录防会话固定、CSRF、`gen-test.php` CLI 保护、`data/.htaccess` 现代写法、缺失 mbstring 兼容层
- 内置主题：default / paper / modern / sakura；内置示例插件若干

## v1.x

- 纯文件骨架：文章 / 分类 / 标签 / 评论审核 / 搜索 / 归档 / 分页 / RSS / 阅读计数 / 复古 UI / 响应式
