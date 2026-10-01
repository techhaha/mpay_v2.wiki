# Docker 安装

本文用于部署发行版附件 `mpay-docker.zip`。交付包使用已有镜像和安装脚本，启动 MPAY、MySQL、Redis 三个服务；用户无需构建后端或前端。

已有运行数据时先读 [升级备份与回滚](22-升级备份与回滚)。本页只讲首次安装和安装后的基础验收。

## 安装视频

**[播放视频：MPAY V2 Docker 安装教程（哔哩哔哩）](https://www.bilibili.com/video/BV1TXhe69ENi/?share_source=copy_web)**

本视频对应主程序部署，不是监听工具安装。配套图文从下方第 1 节开始；当前包名、端口及持久化位置以正文和发行包 README 为准。

## 1. 准备服务器与文件

准备 Linux 服务器、可执行 Docker 的账号、Docker Compose，以及下载后的完整交付包。

```bash
docker --version
docker compose version
docker info
```

前两条能显示版本还不够，`docker info` 也应能连接 Docker 服务。权限不足时使用具有 Docker 权限的账号；安装脚本会尝试当前用户和可用的 sudo 权限。

MPAY 镜像由包内文件导入。MySQL/Redis 等基础镜像若本机尚未具备，Docker 仍需要从配置的镜像仓库获取。安装 Docker 本身不由这个 MPAY 脚本完成。

从 [GitHub 发行版](https://github.com/techhaha/mpay_v2/releases) 的实际附件列表下载 `mpay-docker.zip`。部分旧介绍写作 `mpay_docker.zip`，以附件实际名称为准。不要把源码安装包 `mpay.zip` 当作 Docker 包。

本教程按当前 `2.1.1` Docker 客户包和部署模板核对；发布标签、附件更新时间与源码最新提交可能不同，插件是否已包含仍需核对 [能力清单](02-功能与插件能力清单)。

## 2. 解压到独立目录

示例目录：

```text
/www/wwwroot/mpay-docker
```

解压后进入真正包含 `install.sh` 的目录，执行：

```bash
cd /www/wwwroot/mpay-docker
ls -la
```

应看到：

```text
image.tar.gz
image.tar.gz.sha256
docker-compose.yml
.env.example
install.sh
README.md
```

`.env.example` 是隐藏文件，普通文件列表可能不显示，因此使用 `ls -la` 或开启面板“显示隐藏文件”。

全部文件应来自同一交付包。不要只更新镜像却继续使用不匹配的 Compose、配置模板和安装脚本。

## 3. 创建 Docker 配置

首次安装时复制模板：

```bash
cp .env.example .env
```

然后用宝塔文件编辑器、其他文本编辑器或 `vi .env` 修改。已经存在 `.env` 时保留原配置，不要重复复制覆盖。

| 配置项 | 作用 | 首次安装怎么填 |
| --- | --- | --- |
| `MPAY_IMAGE` | 主程序镜像名 | 保留包内默认值，常见为 `mpay-backend:latest` |
| `MPAY_HTTP_PORT` | 宿主机访问端口 | 默认 `8787`；被占用时选空闲端口，如 `8877` |
| `TZ` | 时区 | 本教程使用 `Asia/Shanghai` |
| `MYSQL_ROOT_PASSWORD` | MySQL 管理密码 | 修改为独立随机密码 |
| `MYSQL_DATABASE` | 应用数据库名 | 默认 `mpay` |
| `MYSQL_USER` | 应用数据库用户 | 默认 `mpay` |
| `MYSQL_PASSWORD` | 应用数据库密码 | 修改为另一组随机密码，安装向导也要填写它 |
| `REDIS_PASSWORD` | Redis 密码 | 与后续安装器和监听工具一致；空值表示没有设置密码 |
| `REDIS_DATABASE` | 控制和缓存库 | 本教程使用 `0` |
| `QUEUE_DATABASE` | 队列库 | 本教程使用 `1` |
| `REDIS_BIND` | Redis 宿主机绑定地址 | 同机部署保留 `127.0.0.1` |
| `REDIS_HOST_PORT` | Redis 宿主机端口 | 默认 `6380` |

两个 MySQL 默认示例密码必须修改。脚本检测到仍使用 `change-me-root-password` 或 `change-me-mpay-password` 会停止，不能通过跳过检查继续安装。

生成密码可使用自己的密码管理器；不要照抄教程、演示站或他人的数据库密码。

## 4. 理解端口和网络

默认连接关系：

```text
浏览器 / Nginx
    → 宿主机 8787
    → mpay-backend:8787
          → mysql:3306
          → redis:6379

同机的 Host 网络监听工具
    → 宿主机 127.0.0.1:6380
    → redis:6379
```

| 从哪里连接 | 数据库地址 | Redis 地址 |
| --- | --- | --- |
| MPAY 网页安装器（在后端容器内发起连接） | `mysql:3306` | `redis:6379` |
| 同机 Host 网络 watcher | 不连接业务数据库 | `127.0.0.1:6380` |
| 宿主机已有宝塔站点 | 取决于各自部署 | 不要直接套用容器服务名 |

MPAY 安装器里的 `127.0.0.1` 指向 MPAY 容器自身，不是 MySQL 或 Redis 容器。因此即使页面打开在你的电脑上，安装器也必须填服务名。

默认 MySQL 不映射宿主机端口；Redis 只映射宿主机回环地址。不要为了让远程 watcher 连接，直接把 Redis 开到公网。双服务器的连接方式见 [监听工具安装](05-监听工具安装)。

## 5. 运行安装脚本

在交付包目录执行：

```bash
chmod +x install.sh
bash install.sh
```

此脚本使用 Bash，不要改用 `sh install.sh`。

脚本依次检查依赖和文件、读取配置、校验镜像 SHA-256、导入镜像、准备持久化目录，再启动三个服务。它不会代替网页安装器完成业务数据库初始化。

如果没有预先创建 `.env`，脚本会从模板创建文件，然后因默认密码未修改而提示停止。修改真实配置后重新运行即可，不需要删除整个目录重来。

执行后检查：

```bash
docker compose ps
docker compose logs --tail 100 mpay-backend
```

预期 MySQL、Redis 和 MPAY 容器持续运行。首次创建数据库需要一定时间，若服务未就绪，先查看对应服务日志，不要反复新建数据卷。

安装脚本输出的 `/install` 地址使用 `MPAY_HTTP_PORT`。你若改成了 `8877`，访问和反向代理端口也要一起改。

## 6. 配置域名和 HTTPS

可以先从服务器本机检查：

```bash
curl -I http://127.0.0.1:8787/install
```

需要公网访问时，推荐使用域名及 HTTPS，通过 Nginx 反向代理到宿主机的 MPAY 端口。不要为了测试而开放 MySQL 或 Redis。

### 方案 A：整站反向代理

适合只想快速完成域名接入的用户。在宝塔添加反向代理站点或在已有独立站点中配置：

```nginx
location / {
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_pass http://127.0.0.1:8787;
}
```

由 Webman 提供页面与静态资源。站点不要再保留 PHP-FPM 执行配置或针对三个 ePay 协议入口的通用 PHP 拦截。修改后检查 Nginx 配置并重载。

### 方案 B：静态文件由宿主机 Nginx 返回

当前容器启动时会把前端资源同步到：

```text
/www/wwwroot/mpay-docker/data/mpay/public
```

将站点运行根目录设为该目录，再使用 [宝塔安装教程](03-宝塔发行包安装) 第 7 节的静态文件优先代理规则；端口改为你的 `MPAY_HTTP_PORT`。

公开上传目录实际是 `data/mpay/public-storage`，`public/storage` 由容器入口建立相对链接。不要改成 Nginx 无法读取的容器内绝对路径。

这两种方案选择一种即可。同一域名不要叠加多套互相冲突的 `location /`。

## 7. 打开网页安装器

访问正式域名：

```text
https://pay.example.com/install
```

也可临时通过 `http://服务器IP:8787/install` 检查连通，但正式站点 URL 应填写真实对外域名。不要将宝塔面板地址、容器服务名或 `localhost` 作为站点 URL。

按网页顺序完成协议说明、环境检测和基础配置：

| 字段 | 填写内容 |
| --- | --- |
| 平台名称 | 自定名称 |
| 站点 URL | 正式 HTTPS 访问地址 |
| 数据库主机 | `mysql` |
| 数据库端口 | `3306` |
| 数据库名 | Docker `.env` 中的 `MYSQL_DATABASE` |
| 数据库用户名 | Docker `.env` 中的 `MYSQL_USER` |
| 数据库密码 | Docker `.env` 中的 `MYSQL_PASSWORD`，不是 root 密码 |
| Redis 主机 | `redis` |
| Redis 端口 | `6379`，不是宿主映射的 6380 |
| Redis 密码 | 与 Docker `.env` 中的 `REDIS_PASSWORD` 一致 |
| Redis DB / Queue DB | 与 Docker 配置一致，本教程为 `0` / `1` |
| 管理员 | 自定用户名及至少 8 位密码，两次密码一致 |

数据库和 Redis 两项测试均通过后再执行安装。安装器会创建业务表、初始化配置和管理员、生成平台密钥并写入安装锁。

当前程序提示 PHP 至少 8.1，但已核验的依赖实际需要 PHP 8.2；客户镜像采用 PHP 8.2 基线，普通用户无需进入容器换 PHP。

## 8. 安装后重启后端

网页提示安装完成后，在交付目录执行：

```bash
cd /www/wwwroot/mpay-docker
docker compose restart mpay-backend
docker compose ps
docker compose logs --tail 100 mpay-backend
```

重启让 MPAY 重新加载应用配置、平台密钥和安装锁，启用业务进程。不要在容器中另行执行 `php webman start -d` 启动第二个主进程；容器本身负责管理前台服务。

如需检查 Webman 进程：

```bash
docker compose exec mpay-backend php webman status
```

安装后应能看到支付维护、队列及监听调度等业务进程。外部 Go/浏览器 watcher 仍需按所选插件另外部署。

首次安装还会初始化默认组和测试商户。开放公网业务前，按[管理后台使用指南](07-管理后台使用指南)核查演示账号、登录密码、资料及通道测试商户设置；预置示例结算账户不代表你的真实收款账户。

## 9. 两份配置与持久化位置

| 位置 | 作用 | 谁负责维护 |
| --- | --- | --- |
| 交付目录 `.env` | Docker 服务名、端口、初始化密码等 | 你在安装前编辑 |
| `data/mpay/config/.env` | MPAY 程序数据库、Redis、JWT 等配置 | 网页安装器写入，运维按需维护 |
| `data/mpay/config/epay-platform-private.pem` | ePay 平台私钥 | 安装流程生成，需妥善备份 |
| `data/mpay/config/epay-platform-public.pem` | ePay 平台公钥 | 商户接入按规范使用 |
| `data/mpay/runtime` | 安装锁、运行日志、缓存、私有存储 | 应用运行产生 |
| `data/mpay/public-storage` | 公开上传文件 | 应用运行产生 |
| `mpay_mysql_data` | MySQL 数据卷 | 数据库容器 |
| `mpay_redis_data` | Redis 数据卷 | Redis 容器 |

安装器不修改交付目录的 Docker `.env`。数据库已经初始化后，仅修改 `MYSQL_PASSWORD` 不会自动改掉旧数据库用户密码。

应用运行配置变化通常需要重启后端。Docker 端口、环境变量等容器创建参数变化，则应按具体变更执行 Compose 重新创建，不能认为 `restart` 会应用所有配置变化。

## 10. 安装验收与常见问题

先完成以下检查，再配置真实收款：

- 管理后台 `/admin` 可用新管理员账号登录。
- 商户后台 `/mer` 和公开配置接口可访问。
- `/install` 识别为已安装。
- 数据库和 Redis 不持续报连接失败。
- 重启后配置、安装锁和上传文件仍存在。
- ePay V1 的 `.php` 入口能到达应用，缺参请求返回应用层错误，而非 Nginx 404。

| 现象 | 排查顺序 |
| --- | --- |
| 脚本提示修改默认密码 | 编辑交付目录的 `.env`，再运行脚本 |
| SHA-256 校验失败 | 重新核对整套附件，不跳过校验混用文件 |
| 8787 无法绑定 | 检查占用，修改 `MPAY_HTTP_PORT` 并同步访问/代理地址 |
| 安装器数据库连不上 | 主机用 `mysql`，用户与密码按 `.env`；确认数据库已就绪 |
| 安装器 Redis 连不上 | 主机用 `redis`，容器端口 6379，密码及 DB 一致 |
| 登录后接口异常 | 核对应用配置、安装后是否重启，以及后端日志 |
| Docker 镜像下载失败 | 区分本地导入与基础镜像拉取，检查服务器镜像仓库连通性 |
| 改了数据库密码仍报认证失败 | 已有数据卷不会重新初始化，按数据库实际账号状态处理 |

不要用 `docker compose down -v` 作为重装尝试，它会删除命名数据卷。已有数据的修复、升级与恢复应走 [升级备份与回滚](22-升级备份与回滚)。

安装完成后，按需进入 [监听工具安装](05-监听工具安装)，然后继续 [完成第一笔收款](06-完成第一笔收款)。
