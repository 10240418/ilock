# 服务器部署指南

> 本仓库所有文档和代码中均不得使用 emoji。

两台服务器：`47.83.21.100`（网关）+ `47.239.117.108`（应用），通过 FRP 内网穿透暴露服务。

---

## 架构与请求链路

```
用户浏览器
  ├─ :80  → DNS → 47.83.21.100 frps(:80) → 按 Host 分发到对应 frpc 后端
  ├─ :443 → DNS → 47.83.21.100 nginx(SSL终止) → 127.0.0.1:80(frps) → frpc 后端
  └─ :29000-34000 → DNS → 47.83.21.100 frps → OrangePi 设备(TCP/UDP 端口映射)
```

> 所有子域名 DNS A 记录均指向 `47.83.21.100`，由 frps 按 Host header 分发。
> OrangePi 设备通过 frpc 连接 `47.83.21.100:7000`，公网配置（`public_net_configs.external_ip`）为 `47.83.21.100`。

## 当前已部署服务清单

| 域名                               | 后端位置          | 本地端口 | 服务                | HTTPS | 运行方式   |
| ---------------------------------- | ----------------- | -------- | ------------------- | ----- | ---------- |
| `easy.payment.skylinedances.com`   | 47.239.117.108    | :20034   | Go 支付服务         | ✅    | Supervisor |
| `pos.web.skylinedances.com`        | 47.239.117.108    | :20035   | nginx 静态前端      | ✅    | nginx      |
| `pos.ismart.skylinedances.com`     | 47.83.21.100 frpc | → 门店   | Go 中转 relay       | ✅    | Supervisor |
| `headcounter.skylinedances.com`    | 47.83.21.100 frpc | :13000   | 前端+API 双反代     | ❌    | Supervisor |
| `iboard.skylinedances.com`         | 47.239.117.108    | :9002    | iBoard 管理后台前端 | ✅    | Docker     |
| `iboard.service.skylinedances.com` | 47.239.117.108    | :10031   | iBoard 后端 API     | ✅    | Docker     |
| `icctv.skylinedances.com`          | 47.239.117.108    | :32002   | icctv 管理前端      | ✅    | Docker     |
| `icctv.service.skylinedances.com`  | 47.239.117.108    | :32001   | icctv 后端 API(Go)  | ✅    | Docker     |
| `pdf.maker.skylinedances.com`      | 47.239.117.108    | :12101   | PDF 生成服务(Node)  | ✅    | Docker     |

> `easy.payment` + `pos.web` 共用一张 SAN 证书。
> `icctv` + `icctv.service` 共用一张 SAN 证书。
> `pdf.maker` 独立证书。

## 两台服务器职责

### 47.83.21.100（网关服务器）

**运行服务：** frps(:7000/:80/:8443)、nginx(:443 SSL 终止)、certbot、ismart_pos_http_relay/v2、ismart_pos_frpc、headcounter

**Supervisor 进程：** `frps`, `ismart_pos_http_relay`, `ismart_pos_http_relay_v2`, `ismart_pos_frpc`, `headcounter`

**frps 特殊配置：** `allowPorts = [{ start = 29000, end = 34000 }]`（OrangePi TCP/UDP 端口映射）

**nginx 站点：** `https_proxy.conf`, `pos_ismart_ssl.conf`, `iboard_ssl.conf`, `iboard_service_ssl.conf`, `icctv_ssl.conf`, `pdf_maker_ssl.conf`, `headcounter.skylinedances.com`

**SSL 证书：** `easy.payment`(含 pos.web), `pos.ismart`, `iboard`, `iboard.service`, `icctv`(含 icctv.service), `pdf.maker`

### 47.239.117.108（应用服务器）

**运行服务：** frpc、nginx、Docker(MySQL/Redis)、easy_payment_http_service(Go)、icctv(Docker)

**端口规划：**

| 端口  | 服务                   | 绑定      |
| ----- | ---------------------- | --------- |
| 20034 | Go 支付 API            | 0.0.0.0   |
| 20035 | nginx(pos_web 前端)    | 0.0.0.0   |
| 9002  | nginx(iboard 前端)     | 0.0.0.0   |
| 10031 | iboard_http_service    | 0.0.0.0   |
| 32001 | icctv_app(Go API)      | 0.0.0.0   |
| 32002 | icctv_web_admin(nginx) | 127.0.0.1 |
| 3311  | MySQL(pos_web)         | 127.0.0.1 |
| 3309  | MySQL(iboard)          | 127.0.0.1 |
| 3312  | MySQL(icctv)           | 127.0.0.1 |
| 6381  | Redis(iboard)          | 127.0.0.1 |

**UFW：** 仅 22 + 20034 + 20035 + 10031 + 32001

**Docker 容器：** `pos_web_payments_mysql`, `iboard_mysql`, `iboard_redis`, `iboard_http_service`, `icctv_mysql`, `icctv_app`, `icctv_web_admin`, `pdf-maker-production-final`

**Docker Compose：**

- `/home/admin/icctv/icctv-http-service/docker-compose.yml`（icctv_mysql + icctv_app + icctv_web_admin）
- `/home/admin/pdf-maker/docker-compose.yml`（pdf-maker-production-final）

---

## 新项目部署模板

### 1. 应用服务器部署业务服务

**Go 二进制（Supervisor）：**

```bash
# 本地交叉编译
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o my_service

# 上传
scp my_service admin@47.239.117.108:/home/admin/my_project/

# .env + run.sh（关键：exec 替换 shell 进程）
#!/bin/bash
cd /home/admin/my_project
set -a; source .env; set +a
exec ./my_service

# Supervisor 配置 /etc/supervisor/conf.d/my_project.conf
sudo supervisorctl reread && sudo supervisorctl update
```

**Docker 数据库（仅绑定 127.0.0.1）：**

```yaml
ports:
  - '127.0.0.1:3312:3306' # 严禁 0.0.0.0
```

**前端（nginx）：**

```bash
# 构建上传（避免嵌套：scp -r dist/* target/dist/）
mkdir -p /home/admin/my_frontend/dist
scp -r dist/* admin@47.239.117.108:/home/admin/my_frontend/dist/

# nginx 监听本地端口，API 反代到本地后端，SPA: try_files $uri $uri/ /index.html
sudo nginx -t && sudo systemctl reload nginx
```

### 2. FRP 穿透

在应用服务器 `frpc.toml` 添加 proxy：

```toml
[[proxies]]
name = "my-project"
type = "http"
localIP = "127.0.0.1"
localPort = 20036
customDomains = ["my-project.skylinedances.com"]
```

```bash
sudo supervisorctl restart frpc
```

### 3. DNS + HTTPS（网关服务器操作）

```bash
# DNS：阿里云 A 记录 my-project.skylinedances.com → 47.83.21.100

# 申请证书（临时停 frps 释放 80 端口）
sudo certbot certonly --standalone -d my-project.skylinedances.com \
  --pre-hook "sudo supervisorctl stop frps ismart_pos_frpc headcounter" \
  --post-hook "sudo supervisorctl start frps ismart_pos_frpc headcounter"

# nginx 添加 HTTPS server block
server {
    listen 443 ssl;
    server_name my-project.skylinedances.com;
    ssl_certificate /etc/letsencrypt/live/my-project.skylinedances.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/my-project.skylinedances.com/privkey.pem;
    include snippets/proxy_params;
    location / { proxy_pass http://127.0.0.1:80; }
}
```

## 关键文件速查

### 网关 47.83.21.100

| 路径                        | 用途                                                       |
| --------------------------- | ---------------------------------------------------------- |
| `/home/admin/frp/frps.toml` | frps 配置                                                  |
| `/etc/supervisor/conf.d/`   | frps, pos_relay, pos_relay_v2, frpc_pos_relay, headcounter |
| `/etc/nginx/sites-enabled/` | 所有 SSL 反代 + headcounter                                |
| `/home/admin/ismart_pos/`   | POS 中转服务 + frpc                                        |
| `/home/admin/headcounter/`  | headcounter 服务 + frpc                                    |

### 应用 47.239.117.108

| 路径                                     | 用途                                                     |
| ---------------------------------------- | -------------------------------------------------------- |
| `/home/admin/frp/frpc.toml`              | frpc 客户端配置                                          |
| `/etc/supervisor/conf.d/`                | frpc, easy_payment_http_service                          |
| `/etc/nginx/sites-enabled/`              | pos_web, iboard_web_admin                                |
| `/home/admin/easy_payment_http_service/` | 支付服务（Go + .env + run.sh）                           |
| `/home/admin/iboard-web-admin/dist/`     | iBoard 前端构建产物                                      |
| `/home/admin/icctv/icctv-http-service/`  | icctv 服务（docker-compose + .env + nginx-default.conf） |
| `/home/admin/pdf-maker/`                 | PDF 生成服务（docker-compose + volumes）                 |

## 常用运维命令

```bash
# Supervisor
sudo supervisorctl status                  # 查看所有服务
sudo supervisorctl restart <name>         # 重启服务
sudo supervisorctl reread && update        # 加载新配置

# Docker
sudo docker compose -f /path/docker-compose.yml ps
sudo docker logs -f <container_name>

# Nginx
sudo nginx -t && sudo systemctl reload nginx

# SSL
sudo certbot certificates                  # 查看所有证书
sudo certbot renew --dry-run               # 测试续期

# 日志排查
tail -f /home/admin/<project>/tmp/supervisor-stderr.log   # 应用
tail -f /home/admin/frp/supervisor.log                      # frpc/frps
sudo tail -f /var/log/nginx/error.log                       # nginx
```

## 部署 Checklist

- [ ] Supervisor 管理业务服务（autostart + autorestart）
- [ ] 数据库端口仅绑定 `127.0.0.1`
- [ ] UFW 仅开放必要端口（22 + 业务端口）
- [ ] `run.sh` 使用 `set -a; source .env; set +a; exec ./binary`
- [ ] nginx 已配置并 reload
- [ ] `frpc.toml` 添加 proxy 并重启 frpc
- [ ] DNS A 记录指向 `47.83.21.100`
- [ ] SSL 证书已申请 + nginx HTTPS block 已配置
- [ ] HTTP 和 HTTPS 都能正常访问
- [ ] 前端 `ls dist/assets/` 确认无嵌套目录问题
- 部署之前先看看我原来的文件长啥样，再开始改，由于配置好了ssh公钥，所以的话，能直接ssh查看原文件后，再修改服务器上的配置文件，确保不会将文件改出问题。
