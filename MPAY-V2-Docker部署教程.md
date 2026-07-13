# MPAY V2 Docker 部署教程

本文用于部署 MPAY V2 Docker 发行包 `mpay-docker.zip`。交付包内置 MPAY 后端镜像和一键安装脚本，并通过 Docker Compose 启动：

```text
mpay-backend   MPAY Webman 后端，默认映射宿主机 8787
mpay-mysql     MySQL 8.0，仅在 Compose 内部网络使用
mpay-redis     Redis 7，额外映射到宿主机 127.0.0.1:6380
```

该方式不要求宿主机安装 PHP、Composer、MySQL 或 Redis，但服务器需要 Linux、Docker Engine 和 Docker Compose。Docker 的安装方式应以 [Docker Engine 官方文档](https://docs.docker.com/engine/install/) 为准。

如果服务器已由宝塔维护 PHP、MySQL 和 Redis，并希望直接部署源码包，请改看 [MPAY V2 宝塔源码包部署教程](./MPAY-V2-宝塔源码包部署教程.md)。

## 1. 安装前检查

```bash
uname -a
docker --version
docker compose version
docker info
```

如果 `docker info` 提示权限不足，使用 root 用户执行，或按服务器规范配置 Docker 用户组。安装脚本会尝试 `docker` 和 `sudo docker`，也兼容独立的 `docker-compose` 命令。

服务器还需要能够获取公共基础镜像：

```text
mysql:8.0
redis:7-alpine
```

MPAY 后端镜像位于交付包的 `image.tar.gz`，不会从公开镜像仓库下载。

## 2. 上传并检查交付包

从项目发行版获取 `mpay-docker.zip`，上传并解压到：

```text
/www/wwwroot/mpay-docker
```

目录至少应包含：

```text
image.tar.gz
image.tar.gz.sha256
docker-compose.yml
.env.example
install.sh
README.md
```

进入目录：

```bash
cd /www/wwwroot/mpay-docker
ls -lah
```

不要只上传 `image.tar.gz`。安装脚本、校验文件、Compose 文件和环境模板必须来自同一版本交付包。

## 3. 创建 Docker 配置

复制环境模板：

```bash
cp .env.example .env
chmod 600 .env
```

编辑 `.env`，必须修改两个默认数据库密码：

```env
MPAY_IMAGE=mpay-backend:latest
MPAY_HTTP_PORT=8787
TZ=Asia/Shanghai

MYSQL_ROOT_PASSWORD=请替换为强密码
MYSQL_DATABASE=mpay
MYSQL_USER=mpay
MYSQL_PASSWORD=请替换为另一个强密码

REDIS_PASSWORD=
REDIS_DATABASE=0
QUEUE_DATABASE=1

REDIS_BIND=127.0.0.1
REDIS_HOST_PORT=6380
```

| 配置 | 说明 |
| --- | --- |
| `MPAY_HTTP_PORT` | 宿主机访问 MPAY 的端口；默认 `8787` |
| `MYSQL_ROOT_PASSWORD` | MySQL root 密码，必须修改 |
| `MYSQL_DATABASE` | MPAY 数据库名，默认 `mpay` |
| `MYSQL_USER` | MPAY 数据库用户，默认 `mpay` |
| `MYSQL_PASSWORD` | MPAY 数据库用户密码，必须修改 |
| `REDIS_PASSWORD` | Redis 密码；设置后 watcher 必须使用相同密码 |
| `REDIS_DATABASE` | 控制数据和缓存库，保持 `0` |
| `QUEUE_DATABASE` | Redis Queue 库，保持 `1` |
| `REDIS_BIND` | Redis 宿主机绑定地址，保持 `127.0.0.1` |
| `REDIS_HOST_PORT` | watcher 从宿主机连接 Redis 的端口，默认 `6380` |

安装脚本会拒绝示例中的默认 MySQL 密码。已经完成首次初始化后，不要随意修改数据库名、用户和密码；MySQL 官方镜像只在数据卷为空时按这些变量创建数据库和用户。

## 4. 执行一键安装

```bash
cd /www/wwwroot/mpay-docker
chmod +x install.sh
./install.sh
```

脚本会依次：

1. 检查 Linux、Docker 和 Compose。
2. 校验 `image.tar.gz.sha256`。
3. 导入 `mpay-backend:latest`。
4. 创建 `data/mpay` 持久化目录。
5. 启动 MPAY、MySQL 和 Redis。
6. 输出网页安装向导地址。

查看状态：

```bash
docker compose ps
docker compose logs --tail 100 mpay-backend
```

三个容器应为 `running`，MySQL 和 Redis 最终应为 `healthy`。

## 5. 端口和网络关系

| 访问方 | 地址 | 用途 |
| --- | --- | --- |
| 浏览器或 Nginx | `127.0.0.1:8787` 或服务器 IP `:8787` | 访问 MPAY 后端 |
| MPAY 容器 | `mysql:3306` | 访问 Compose 内的 MySQL |
| MPAY 容器 | `redis:6379` | 访问 Compose 内的 Redis |
| 同机 watcher | `127.0.0.1:6380` | 通过宿主机回环地址访问 MPAY Redis |

MySQL 没有映射宿主机端口，因此不会与服务器已有的 3306 冲突。Redis 默认只绑定宿主机 `127.0.0.1:6380`，不要把它改成公网监听。

## 6. 打开网页安装向导

浏览器访问：

```text
http://服务器IP:8787/install
```

如果修改了 `MPAY_HTTP_PORT`，按修改后的端口访问。

网页安装页中的数据库配置必须使用 Compose 服务名：

```text
数据库地址：mysql
数据库端口：3306
数据库名：与 MYSQL_DATABASE 相同
数据库用户：与 MYSQL_USER 相同
数据库密码：与 MYSQL_PASSWORD 相同
```

Redis 配置：

```text
Redis 地址：redis
Redis 端口：6379
Redis 密码：与 REDIS_PASSWORD 相同
Redis 控制库：0
Redis 队列库：1
```

这里不能填写 `127.0.0.1`。MPAY 运行在容器内部，容器中的 `127.0.0.1` 只指 MPAY 容器本身。

## 7. 安装完成后重启后端

网页安装器会生成 MPAY 程序配置和安装锁。完成后必须重启后端容器：

```bash
cd /www/wwwroot/mpay-docker
docker compose restart mpay-backend
```

再次检查：

```bash
docker compose ps
docker compose logs --tail 100 mpay-backend
docker compose exec mpay-backend php webman status
```

确认以下文件存在：

```bash
test -f data/mpay/config/.env && echo 'MPAY 配置已生成'
test -f data/mpay/runtime/install.lock && echo '安装锁已生成'
```

## 8. 两份 .env 的区别

| 路径 | 维护方 | 作用 |
| --- | --- | --- |
| `/www/wwwroot/mpay-docker/.env` | 部署人员 | Docker 端口、MySQL 初始化、Redis 映射等 Compose 配置 |
| `/www/wwwroot/mpay-docker/data/mpay/config/.env` | MPAY 安装器 | MPAY 实际数据库、Redis、JWT 等运行配置 |

容器内的 `/app/.env` 指向 `/data/config/.env`。网页安装器不会修改交付目录根部的 Docker `.env`，两份文件不能互相覆盖。

## 9. 配置 Nginx

建议让 Nginx 直接读取持久化的 `public` 目录，并把动态请求代理到 MPAY。站点根目录设置为：

```text
/www/wwwroot/mpay-docker/data/mpay/public
```

核心配置：

```nginx
root /www/wwwroot/mpay-docker/data/mpay/public;

location ~ ^/(submit|mapi|api)\.php$ {
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://127.0.0.1:8787/$1;
}

location ^~ /storage/ {
    try_files $uri =404;
    access_log off;
    expires 30d;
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

如果修改了 `MPAY_HTTP_PORT`，上述两个 `proxy_pass` 端口也要同步修改。检查并重载 Nginx：

```bash
nginx -t
systemctl reload nginx
```

## 10. 持久化数据

```text
data/mpay/config/.env       MPAY 程序配置
data/mpay/public            Nginx 静态目录
data/mpay/runtime           日志、缓存、安装锁和私有文件
data/mpay/public-storage    公开上传文件
mpay_mysql_data             MySQL Docker volume
mpay_redis_data             Redis Docker volume
```

查看数据卷：

```bash
docker volume inspect mpay_mysql_data
docker volume inspect mpay_redis_data
```

严禁执行：

```bash
docker compose down -v
```

`-v` 会删除 MySQL 和 Redis 数据卷。

## 11. 连接监听工具

当直连版和浏览器版 watcher 与 MPAY Docker 安装在同一台服务器时，两个 watcher 的 `var/.env` 使用：

```env
REDIS_HOST=127.0.0.1
REDIS_PORT=6380
REDIS_PASSWORD=与mpay-docker/.env中的REDIS_PASSWORD一致
REDIS_DATABASE=0
QUEUE_DATABASE=1
RECEIPT_WATCHER_QUEUE=receipt_flow_notify
```

注意两种地址处于不同网络：

```text
MPAY 网页安装器：redis:6379
宿主机 Host 网络 watcher：127.0.0.1:6380
```

具体安装见 [直连版监听工具部署安装教程](./直连版监听工具部署安装教程.md) 和 [浏览器版监听工具安装部署教程](./浏览器版监听工具安装部署教程.md)。

## 12. 常用命令

```bash
cd /www/wwwroot/mpay-docker

# 状态和日志
docker compose ps
docker compose logs --tail 100 mpay-backend
docker compose logs -f mpay-backend

# 重启
docker compose restart mpay-backend
docker compose restart

# Webman 状态
docker compose exec mpay-backend php webman status

# 停止但保留数据
docker compose down

# 再次启动
docker compose up -d
```

## 13. 备份

至少备份 MySQL 和 `data/mpay`：

```bash
cd /www/wwwroot/mpay-docker

docker compose exec mysql sh -c \
  'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"' \
  > mpay-mysql-backup.sql

tar -czf mpay-data-backup.tar.gz data/mpay
```

备份完成后将文件转存到另一台服务器或对象存储，并定期做恢复演练。

## 14. 升级和回滚

升级前备份数据库和 `data/mpay`。将同一版本交付包中的新版镜像和校验文件覆盖到原目录：

```text
image.tar.gz
image.tar.gz.sha256
```

然后执行：

```bash
cd /www/wwwroot/mpay-docker
./install.sh
docker compose restart mpay-backend
```

安装脚本会重新导入同标签镜像并运行 `docker compose up -d`，数据卷和 `data/mpay` 不会被删除。若新版本存在业务问题，回滚上一版镜像与程序前，应根据数据库变更决定是否恢复升级前备份。

## 15. 验收清单

- `docker compose ps` 中三个服务正常运行。
- `/install` 已完成，`data/mpay/runtime/install.lock` 存在。
- `/admin`、`/mer`、`/cashier`、`/docs` 可以访问。
- Nginx 站点根目录指向 `data/mpay/public`。
- `.php` 源文件不能直接下载。
- Redis 只绑定宿主机回环地址。
- 上传文件在重启容器后仍存在。
- MySQL、MPAY 文件和两份 `.env` 已纳入备份。

## 16. 常见问题

| 现象 | 处理 |
| --- | --- |
| 安装脚本拒绝默认密码 | 修改根目录 `.env` 的 `MYSQL_ROOT_PASSWORD` 和 `MYSQL_PASSWORD` |
| 安装页数据库连接失败 | 地址填 `mysql`，端口 `3306`，账号密码与根目录 `.env` 一致 |
| 安装页 Redis 连接失败 | 地址填 `redis`，端口 `6379`，密码与根目录 `.env` 一致 |
| 外网无法访问 8787 | 检查 `MPAY_HTTP_PORT`、防火墙、安全组和容器状态；正式环境建议走域名 Nginx |
| Nginx 返回 502 | 检查 `docker compose ps`、后端日志和 `proxy_pass` 端口 |
| watcher 无法连接 Redis | watcher 应使用宿主机 `127.0.0.1:6380`，并保持密码和库编号一致 |
| 修改 Docker `.env` 后无变化 | 执行 `docker compose up -d` 让 Compose 配置重新应用 |
| 容器重建后数据丢失 | 检查是否误删 `data/mpay` 或执行过 `docker compose down -v` |
