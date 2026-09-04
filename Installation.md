# 安装与部署

## 环境要求

- **PHP 8.0+**（建议 8.1+；v2.1.1 起已消除 PHP 8.2 动态属性弃用警告）
- 任意 Web 服务器：Apache / Nginx / PHP 内置服务器
- **无需数据库**
- 可选：`mbstring`（未启用也有兼容层）、`ZipArchive`（仅后台“在线更新”需要）、`curl`（发邮件与在线更新优先使用，缺失时回退 `file_get_contents`）

## 安装步骤

1. 把源码解压上传到网站目录（或 `git clone`）。
2. 保证 `data/` 及 `data/posts/` 可写（755/775）。
3. 浏览器访问首页，自动跳转安装页，按提示完成。
4. **删除 `install.php`**；`gen-test.php` 仅限命令行使用（已加 CLI 保护，正常网页访问会被拒绝）。

### 默认登录

- 后台：`http://你的域名/admin/`
- 账号：`admin` / 密码：`admin`
- 安装后请立即到「修改密码」改掉默认密码

## Nginx 配置要点

```nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/qingmo;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
    }
    # 关键：数据目录禁止外访
    location ^~ /data/ { deny all; }
    # 运行时上传的图片可访问
    location ^~ /assets/uploads/ { }
}
```

Apache 场景 `data/.htaccess` 已内置 `Require all denied`（2.4+ 兼容写法）。

## 升级与备份

- **备份**：整个站点拷走即可；想保留数据只要 `data/`。
- **在线更新**：后台 →「系统更新」→「检查更新」→「立即更新」。会从 GitHub 拉取最新代码并覆盖站点文件，**自动跳过 `data/`、`assets/uploads/` 与 `.git`**。
  - 在线更新依赖外网；内网/镜像场景可在该页填写“自定义更新包直链”（zip）。
  - 若你改动过核心文件，请先自行备份。
- **手动升级**：用新版覆盖旧文件，保留 `data/` 即可；升级完清一下浏览器缓存。

## 常见问题

- 「点系统更新却回到仪表盘」：说明站点文件是**早于 v2.3.0** 的路由表，请用新版覆盖 `admin/index.php`（白名单需含 `update`）或直接做一次在线更新。
- 在线更新报“更新包下载失败”：多为网络问题或 zip 直链地址错误，稍后重试或换镜像源。
- 发送邮件一直失败：见 [FAQ](FAQ.md) 的 SMTP 章节。
