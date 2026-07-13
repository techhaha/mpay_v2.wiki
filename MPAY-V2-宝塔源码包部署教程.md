# MPAY V2 宝塔源码包部署教程

本文用于在宝塔 Linux 面板中部署 MPAY V2 发行版源码包。这里的“源码包”指项目发行版中的 `mpay.zip`：它已经包含 PHP 依赖和管理后台、商户后台、收银台静态资源，不需要在服务器执行 `git clone`、`composer install` 或前端构建。

如果希望由 Docker 同时提供 MPAY、MySQL 和 Redis，请改看 [MPAY V2 Docker 部署教程](./MPAY-V2-Docker部署教程.md)。

## 1. 部署结构

```text
浏览器 / 商户系统 / 支付平台
              |
              | 80 / 443
              v
            Nginx
        | 静态文件 -> public/
        | 动态请求 -> 127.0.0.1:8787
              v
       MPAY Webman 常驻进程
          |             |
          v             v
        MySQL          Redis
```

Webman 是常驻内存服务，Nginx 只负责域名、HTTPS、静态文件和反向代理。站点根目录必须指向 `public`，不能把整个项目目录暴露到公网。部署原则参考 [Webman 宝塔安装](https://www.workerman.net/doc/webman/bt-install.html) 和 [Webman Nginx 代理](https://www.workerman.net/doc/webman/others/nginx-proxy.html)。

## 2. 安装前准备

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Linux，推荐使用受支持的 64 位发行版 |
| Web 服务 | Nginx |
| PHP | 最低 8.1，推荐 8.2；使用 PHP CLI 运行 Webman |
| 数据库 | MySQL 5.7+ 或 8.x |
| 缓存与队列 | Redis 5.x+ |
| 必需扩展 | `pdo_mysql`、`openssl`、`json`、`mbstring`、`redis`、`pcntl` |
| 建议扩展 | `curl`、`fileinfo`、`event` |
| 程序包 | 从项目发行版下载 `mpay.zip` |

MPAY 的安装器会检查 PHP 版本、PDO MySQL、OpenSSL、JSON、mbstring、Redis、`vendor/autoload.php`、目录可写性和 RSA 密钥生成能力。`curl`、`fileinfo` 缺失时会给出警告。

Webman 请求不经过 PHP-FPM，因此必须检查 PHP CLI，而不是只看宝塔网站使用的 PHP 版本：

```bash
php -v
php -m | grep -Ei 'pdo_mysql|openssl|json|mbstring|redis|pcntl|curl|fileinfo|event'
```

MPAY 不依赖 OPcache。Webman 进程会将 PHP 代码常驻内存，发布代码后应执行 reload 或 restart 让新代码生效。

## 3. 安装基础软件

进入宝塔面板“软件商店”，安装并启动 Nginx、MySQL、Redis 和 PHP 8.2。PHP 8.1 也符合当前程序最低要求，但新部署建议使用 PHP 8.2。

![宝塔面板安装基础运行环境](https://foruda.gitee.com/images/1779353289805107112/e718dc7c_12697045.png)

进入 PHP 设置的“安装扩展”，至少确认 Redis、fileinfo 已安装；同时检查 PDO MySQL、OpenSSL、mbstring、pcntl 等扩展。

![宝塔面板安装 PHP 扩展](https://foruda.gitee.com/images/1779353308475459260/dbd65d1f_12697045.png)

## 4. 创建站点和数据库

在宝塔“网站”中添加传统项目：

1. 填写正式域名，例如 `pay.example.com`。
2. 站点目录设置为 `/www/wwwroot/pay.example.com`。
3. 创建 MySQL 数据库并保存数据库名、用户名和密码。
4. PHP 版本可选择“纯静态”，动态请求稍后反向代理给 Webman。
5. 安装完成后再配置 HTTPS，并强制跳转 HTTPS。

![宝塔面板创建站点和数据库](https://foruda.gitee.com/images/1779353324760739931/8d4a137f_12697045.png)

## 5. 上传发行版源码包

从 [Gitee 发行版](https://gitee.com/technical-laohu/mpay_v2_webman/releases) 下载最新版 `mpay.zip`，上传到站点目录并解压。不要直接把 Git 仓库当作生产安装包。

![宝塔面板上传并解压安装包](https://foruda.gitee.com/images/1779353343893590519/b7e86feb_12697045.png)

正确解压后，站点目录应直接包含：

```text
app/
config/
database/
public/
runtime/
support/
vendor/
.env.example
composer.json
webman
start.php
```

如果这些文件又套在一层 `mpay/` 目录中，应把站点目录和后续命令中的路径一并调整，不能让 Nginx 指向错误层级。

## 6. 设置目录权限

Webman 的实际运行用户必须能写入项目根目录、`runtime` 和 `public/storage`。项目根目录可写是因为安装器需要创建 `.env`。

优先把目录所有者调整为实际运行用户，例如宝塔常用的 `www`：

```bash
cd /www/wwwroot/pay.example.com
chown -R www:www runtime public/storage
chmod -R u+rwX,g+rwX runtime public/storage
chmod u+rwX,g+rwX .
```

不要长期把整个项目设置为 `777`。若宝塔使用的守护用户不是 `www`，应以实际进程用户为准。

## 7. 解除 PHP CLI 禁用函数

在站点终端执行：

```bash
cd /www/wwwroot/pay.example.com
php webman fix-disable-functions
```

如果命令提示仍有函数被禁用，可按 Webman 官方脚本继续检查：

```bash
curl -Ss https://www.workerman.net/webman/fix-disable-functions | php
```

重点确认 `exec`、`shell_exec`、`proc_open`、`pcntl_alarm`、`pcntl_fork`、`pcntl_signal`、`pcntl_signal_dispatch` 可用。修改 PHP CLI 配置后重新打开终端验证。

![宝塔面板解除 PHP 禁用函数](https://foruda.gitee.com/images/1779353361914885224/fa7a7bf8_12697045.png)

## 8. 启动 Webman

首次安装可先在终端使用守护模式启动：

```bash
cd /www/wwwroot/pay.example.com
php webman start -d
```

看到 `Start success` 且监听 `0.0.0.0:8787`，表示服务已启动。

![宝塔面板启动 Webman 服务](https://foruda.gitee.com/images/1779353385726246291/2bc0d68a_12697045.png)

生产环境建议交给宝塔 Webman 项目或守护进程管理。如果由宝塔负责守护，启动命令使用前台模式，不能再加 `-d`：

```bash
php /www/wwwroot/pay.example.com/start.php start
```

手工守护模式和宝塔守护方式二选一，避免同一端口启动两套进程。

## 9. 设置运行目录

进入站点设置“网站目录”，将运行目录设置为 `/public`。这一步用于保护 `.env`、源码、数据库配置和密钥文件。

![宝塔面板设置网站运行目录](https://foruda.gitee.com/images/1779353405855345417/42eacf7e_12697045.png)

## 10. 配置 Nginx 反向代理

在站点“伪静态”中写入以下规则。静态文件由 Nginx 返回，动态请求交给 Webman；ePay V1 的三个 `.php` 兼容入口会转换到实际的 Webman 路由。

```nginx
# ePay V1 兼容入口
location ~ ^/(submit|mapi|api)\.php$ {
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://127.0.0.1:8787/$1;
}

location / {
    try_files $uri $uri/ @mpay_webman;
}

location @mpay_webman {
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://127.0.0.1:8787;
}

location ~ \.php$ {
    return 404;
}

location ^~ /.well-known/ {
    allow all;
}

location ~ /\. {
    return 404;
}
```

![宝塔面板配置 Nginx 伪静态](https://foruda.gitee.com/images/1779353425824628114/faaf8522_12697045.png)

保存后检查配置：

```bash
nginx -t
```

若宝塔使用独立 Nginx 路径，也可以直接在面板中点击“配置文件”保存并重载。

## 11. 打开安装向导

浏览器访问：

```text
https://pay.example.com/install
```

也可以先访问首页，再点击“开始安装”。

![MPAY V2 未安装首页](https://foruda.gitee.com/images/1779353444389677137/570d36ba_12697045.png)

安装向导会完成环境检测，并要求填写：

| 分组 | 填写内容 |
| --- | --- |
| 站点 | 平台名称、正式站点 URL |
| MySQL | 主机、端口、数据库名、用户名、密码 |
| Redis | 主机、端口、密码、控制库 `0`、队列库 `1` |
| 管理员 | 管理员账号、管理员密码和安全密钥 |

宝塔源码包部署通常使用本机服务，所以 MySQL 和 Redis 地址一般填写 `127.0.0.1`。以服务器实际监听地址为准。

![MPAY V2 安装向导基础配置](https://foruda.gitee.com/images/1779353469746411588/b092ed1e_12697045.png)

安装器将写入 `.env`、执行迁移与初始化数据、生成 ePay RSA 密钥，并创建 `runtime/install.lock`。安装锁不存在时，只有 Web 服务和安装向导启动；支付运行时、receipt-watcher 调度和 Redis Queue 会在安装完成并重启后启动。

## 12. 安装完成后重启

如果是手工守护模式：

```bash
cd /www/wwwroot/pay.example.com
php webman restart -d
```

如果是宝塔守护进程，使用面板重启对应项目，不要再手工启动第二套进程。

检查状态：

```bash
php webman status
php webman status -d
```

## 13. 验收入口

| 地址 | 预期 |
| --- | --- |
| `/` | 项目首页可打开 |
| `/install` | 显示已安装状态，不能重新覆盖安装 |
| `/admin` | 管理后台可打开并登录 |
| `/mer` | 商户后台可打开 |
| `/cashier`、`/payment` | 收银台页面可打开 |
| `/docs` | 内置接口文档可打开 |
| `/adminapi/system/public-config` | 返回 JSON |
| `/api/cashier/config` | 返回收银台公开配置 |

![MPAY V2 管理后台首页](https://foruda.gitee.com/images/1779353490103183099/b6ec6f14_12697045.png)

![MPAY V2 商户后台首页](https://foruda.gitee.com/images/1779353507701324783/ac64a892_12697045.png)

## 14. 常用运维命令

```bash
cd /www/wwwroot/pay.example.com

# 查看状态
php webman status

# 平滑重载代码
php webman reload

# 守护模式重启
php webman restart -d

# 同步新增系统配置
php webman system:config-sync

# 查看最近日志
tail -n 100 runtime/logs/webman.log
tail -n 100 runtime/logs/workerman.log
```

## 15. 升级、备份和回滚

升级前至少备份：

```text
数据库
.env
runtime/install.lock
runtime/storage/private
public/storage
```

推荐流程：停止或平滑停止 Webman，备份数据库和上传文件，覆盖发行版程序文件，保留运行配置与用户文件，执行迁移和系统配置同步，最后重启并验收。不要直接删除 `runtime` 或上传目录。

数据库备份示例：

```bash
mysqldump -h 127.0.0.1 -u mpay -p --single-transaction mpay > mpay-backup.sql
```

回滚时恢复上一版程序文件，并根据该版本数据库兼容性决定是否恢复升级前数据库。支付、退款、清算和通知任务属于交易数据，不能只回滚代码后跳过对账。

## 16. 常见安装问题

| 现象 | 重点检查 |
| --- | --- |
| 域名返回 502 | `php webman status`、8787 端口、Webman 日志、Nginx 上游地址 |
| 环境检测 PHP 版本不对 | 终端 `php -v`，确认 CLI 版本而不是 PHP-FPM 版本 |
| Redis 扩展未启用 | `php -m` 是否存在 `redis`，确认修改的是 CLI 使用的 `php.ini` |
| `runtime` 不可写 | Webman 实际用户、目录所有者与权限 |
| 安装后业务进程未启动 | `runtime/install.lock` 是否存在，并重启 Webman |
| 页面能开但接口 404 | 运行目录、伪静态、8787 代理和 ePay V1 路由转换 |
| 修改代码未生效 | Webman 常驻内存，需要 reload 或 restart |

部署完成后，如需码牌网页流水监听，再按运行时安装 [直连版监听工具](./直连版监听工具部署安装教程.md) 和 [浏览器版监听工具](./浏览器版监听工具安装部署教程.md)。
