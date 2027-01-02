# Headscale（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方与免责声明**：本应用（App ID: `lfy-headscale`，发布者：`LFY`）由第三方开发者基于开源项目 **Headscale（BSD-3-Clause）** 打包适配 TerraMaster TOS 7，**非官方出品，且与 Tailscale 或 Tailscale Inc. 无任何关联**（Unofficial third-party package based on the open-source Headscale project, BSD-3-Clause License; **not affiliated with Tailscale Inc.**）。
>
> - 上游开源仓库：<https://github.com/juanfont/headscale>（BSD-3-Clause License）
> - 上游官方文档：<https://headscale.net/stable/>
> - 官方容器镜像：`headscale/headscale:0.29.9-debug`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发与镜像变体说明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `headscale/headscale:0.29.9-debug`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `0.29.9`；选用官方 `-debug` 变体（仅在无 Shell 的 distroless 基础上额外包含约 750 KB 的 BusyBox）是为了在首次启动时原子生成用户可自由编辑的 `/etc/headscale/config.yaml`，从而避免使用 `HEADSCALE_*` 环境变量（Viper 中环境变量会永久覆盖并屏蔽用户对 `config.yaml` 的修改）。

## 简介

Headscale 是 Tailscale 控制服务端的开源自托管实现，兼容官方 Tailscale 各平台客户端（Linux、Windows、macOS、iOS、Android），让您在自己的 TerraMaster NAS 上独立掌控 WireGuard 私有组网控制平面：

- 支持私有 WireGuard Mesh VPN 组网、子网路由与出口节点（Exit Node）管理
- 内置 MagicDNS、ACL 访问控制策略、预认证密钥（Pre-Auth Keys）与 API 密钥管理
- 采用纯 Go SQLite WAL 持久化存储与本地 Unix 套接字 gRPC CLI 管理，轻量稳定
- 所有节点状态、Noise 密钥与配置文件均保存在本地 NAS 中

> 商标与非关联说明：本应用及上游 Headscale 项目均**与 Tailscale Inc. 无任何关联或背书关系**；文中提及 Tailscale 仅用于说明客户端协议兼容性。使用过程中如遇问题，请向本打包仓库或 Headscale 社区反馈，切勿向 Tailscale Inc. 官方支持渠道提交工单。

## 非 root 架构设计与选型说明

本包严格遵循 TerraMaster TOS 7 非 root 安全规范，采用 **`headscale/headscale:0.29.9-debug` + `user: "1000:1000"`** 运行，并逐项排除了所有非 root 写路径问题：

1. **将 `unix_socket` 迁至可写数据目录**：上游默认 `unix_socket` 位于 `/var/run/headscale/headscale.sock`，但 distroless 镜像中 `/var/run` 属主为 `root:root 0755`，UID `1000` 创建目录会触发 `EACCES`。本包将其配置为 `/var/lib/headscale/headscale.sock`（权限 `0770`），位于 TOS 7 按 §9.6.1 自动 `chown` 为 `1000` 的 `./data` 挂载目录内，`headscale health` 与 `docker exec` CLI 均自动读取此路径。
2. **自动生成随机 Noise 密钥**：`noise.private_key_path` 指向 `/var/lib/headscale/noise_private.key`，首次启动时由 `crypto/rand` 自动生成并设为 `0600`（零硬编码密钥）。
3. **非特权端口与洁净配置**：容器监听非特权端口 `0.0.0.0:8080`（宿主机映射 `18080:8080`），不启用远程明文 gRPC，ACME 缓存目录预设为 `/var/lib/headscale/cache`。
4. **关闭健康检查期间的外网版本探测（`disable_check_updates: true`）**：避免每 30 秒运行 `/ko-app/headscale health` 时请求 GitHub API（防止触达 60 次/小时限流或离线环境阻塞）。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Headscale（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-headscale-x86_64.tar.gz` / `lfy-headscale-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `headscale/headscale:0.29.9-debug`、创建 `./data` 与 `./config` 目录并将属主设置为 `1000:1000`，随后启动容器并自动完成首次默认 `config.yaml` 原子引导。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-headscale/data`（含 `db.sqlite` 与 `noise_private.key`）和配置目录 `/Volume<N>/DockerAppData/lfy-headscale/config`（含 `config.yaml`）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-headscale-x86_64.tar.gz` 与 `lfy-headscale-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次配置与使用说明

### 1. 无内置管理 Web 界面说明

- Headscale 是一款 **CLI / API 驱动的控制平面服务，不包含内置管理员 Web UI**。
- 安装启动后访问 `http://<您的NAS局域网IP>:18080/` 仅返回极简空白页（属上游正常设计）；以下内置 HTTP 路径可供验证与客户端辅助：
  - `GET /health`：返回 `{"status":"pass"}`（HTTP 200）
  - `GET /windows`、`GET /apple`：展示对应平台客户端配置指引
  - `GET /swagger`：查看 Headscale REST API 文档
- 非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口；日常用户与节点管理均通过容器 CLI（`docker exec lfy-headscale headscale ...`）完成。

### 2. 首次自动生成配置与生产 HTTPS 反向代理设置

- **零硬编码密钥首次引导**：首次启动检测到 `/etc/headscale/config.yaml` 不存在或为空时，入口脚本将原子写入一份可直接启动的默认配置文件 `/Volume<N>/DockerAppData/lfy-headscale/config/config.yaml`（通过 `.config.yaml.tmp` + `mv`），随后 Headscale 自动生成 `/var/lib/headscale/noise_private.key`（`0600`）与 SQLite 数据库 `db.sqlite`。后续重启不会覆盖您的自定义修改。
- **修改为您的真实 HTTPS 域名**：在投入生产组网前，请编辑 `/Volume<N>/DockerAppData/lfy-headscale/config/config.yaml`：
  1. 将占位的 `server_url: http://127.0.0.1:18080` 修改为您的真实 HTTPS 公网/内网域名（例如 `server_url: https://hs.yourdomain.com`）。
  2. 将占位的 `dns.base_domain: example.com` 修改为您的私有 MagicDNS 根域名（注意不要与 `server_url` 的主机名冲突）。
  3. 保存后在 TOS 容器管理器中重启 `lfy-headscale`。
- **配置 HTTPS 反向代理（Nginx / Caddy / Traefik）**：
  - 将 `https://hs.yourdomain.com` 反代至 `http://<您的NAS局域网IP>:18080`。
  - 务必透传 HTTP/1.1 `Upgrade` 与 `Connection` 头（Tailscale 客户端通过 `/ts2021` 协议升级建立长连接 Noise 通道）及 `Host`、`X-Real-IP`、`X-Forwarded-For` 头，并在 Nginx 中关闭响应缓冲（`proxy_buffering off;`）。详见上游反代文档：<https://headscale.net/stable/ref/integration/reverse-proxy/>。

### 3. 离线 / 内网环境 DERP Map 说明

- 默认配置启用内置 DERP 中继（`derp.server.enabled: true`）且不拉取公共 DERP 地图，离线也能首次启动；正式使用时请将内置 DERP 的 `ipv4` 改为 NAS 公网 IP 并映射 UDP 3478，或在 `config.yaml` 中将 `derp.urls` 改为 `https://controlplane.tailscale.com/derpmap/default` 并启用 `auto_update_enabled` 以使用公共 DERP 中继。
- 若部署于无公网访问的离线/隔离 NAS 环境，请将自定义本地 DERP Map YAML 文件放入 `/Volume<N>/DockerAppData/lfy-headscale/config/`，在 `config.yaml` 中将其路径填入 `derp.paths` 并将 `derp.urls` 设为 `[]`（或按需启用内置 `derp.server`）。

### 4. 常用 CLI 管理命令

```bash
# 1. 创建用户
docker exec lfy-headscale headscale users create myuser

# 2. 查看用户列表（获取 USER_ID）
docker exec lfy-headscale headscale users list

# 3. 生成可复用的预认证密钥（Pre-Auth Key）
docker exec lfy-headscale headscale preauthkeys create --user <USER_ID> --reusable --expiration 24h

# 4. 查看已接入节点
docker exec lfy-headscale headscale nodes list

# 5. 在客户端设备接入 Headscale 控制平面
tailscale up --login-server=https://hs.yourdomain.com
```

### 5. 数据备份

- 请同时定期备份 `/Volume<N>/DockerAppData/lfy-headscale/data`（尤其是 `db.sqlite` 与 `noise_private.key`，丢失私钥会导致所有客户端需重新注册）以及 `/Volume<N>/DockerAppData/lfy-headscale/config`。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18080` | `8080` | TCP (HTTP) | Headscale 控制平面 HTTP / Noise API、`/health`、`/windows`、`/apple` 与 `/swagger` 入口（生产环境请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18080` | 提供 Headscale 控制平面 HTTP/Noise 服务（桥接网络端口映射 `18080:8080`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-headscale/data` | 挂载至容器内 `/var/lib/headscale`（`./data:/var/lib/headscale`），持久化保存 SQLite 数据库、Noise 私钥与本地管理 Unix 套接字 |
| 文件系统：`/Volume<N>/DockerAppData/lfy-headscale/config` | 挂载至容器内 `/etc/headscale`（`./config:/etc/headscale`），持久化保存用户可编辑的主配置文件 `config.yaml` |
| 用户：`lfy-headscale`（TOS 平台用户）/ `1000:1000`（容器内非 root UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 与 `./config` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有运行时持久化与临时文件均严格写入 `/Volume<N>/DockerAppData/lfy-headscale/config`（容器内 `/etc/headscale`）与 `/Volume<N>/DockerAppData/lfy-headscale/data`（容器内 `/var/lib/headscale`），不向宿主机 `/tmp`、`/var/run`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-headscale/`） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `config/config.yaml` | Headscale 主配置文件（域名、DERP、MagicDNS、数据库与套接字路径） | YAML | 首次启动原子引导创建 | < 1 MB，支持用户自由编辑 | 持久化：重启与重装均保留 |
| `config/.config.yaml.tmp` | 首次启动引导临时暂存文件 | YAML | 仅在首次启动 `config.yaml` 缺失时瞬间创建 | 写入完成后立即原子重命名为 `config.yaml` | 瞬态临时文件 |
| `data/db.sqlite`（及 `db.sqlite-wal`、`db.sqlite-shm`） | Headscale SQLite WAL 主数据库（用户、节点、路由、预认证密钥与 API 密钥） | SQLite3 / 二进制 | 首次启动自动创建 | 随节点与密钥记录缓慢增长，内置 WAL 自动 checkpoint 回收 | 持久化：重启与重装均保留 |
| `data/noise_private.key` | Headscale TS2021 Noise 控制信道服务端私钥（模式 `0600`） | 密钥文本 | 首次启动通过 `crypto/rand` 自动生成 | 固定 < 1 KB（丢失将导致节点需重新接入，请妥善备份） | 持久化：重启与重装均保留 |
| `data/headscale.sock` | 本地 gRPC CLI 与 `headscale health` 通信 Unix 域套接字（模式 `0770`） | Unix Socket | 容器启动时创建 | N/A（启动前自动清理残留，正常停止时自动删除） | 临时运行时套接字 |
| `data/cache/`（可选） | ACME / Let's Encrypt 证书缓存目录（`tls_letsencrypt_cache_dir`） | 证书缓存 | 仅当用户手动配置 `tls_letsencrypt_hostname` 时创建 | < 5 MB | 持久化（按需启用） |
| `data/derp_server_private.key`（可选） | 内置 DERP 中继服务端私钥（模式 `0600`） | 密钥文本 | 仅当用户手动启用 `derp.server.enabled: true` 时创建 | 固定 < 1 KB | 持久化（按需启用） |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动、节点注册与运行日志（默认输出至 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-headscale` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖）
  - 本配置刻意不注入 `HEADSCALE_*` 环境变量，确保您对 `config/config.yaml` 的所有编辑都能直接生效而不会被覆盖。
- **健康检查**：每 `30s` 执行容器内置 `/ko-app/headscale health`（`timeout: 10s`、`retries: 3`、`start_period: 30s`），通过本地 `/var/lib/headscale/headscale.sock` 调用 gRPC `Health` 接口校验数据库连通性（`PingDB`），且已配置 `disable_check_updates: true` 避免外网 GitHub API 探测；外部反向代理或监控系统亦可探测 HTTP `GET /health`（返回 `{"status":"pass"}`）。
- **应用元数据**：通过 `x-app-meta.web` 声明端口入口（`port: 18080`，`protocol: http`）。

## 本地构建

在 `lfy-headscale/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-headscale
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-headscale.lang`、`lfy-headscale.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-headscale-x86_64.tar.gz`
- `dist/lfy-headscale-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-headscale-tos7/issues>
- 上游官方文档：<https://headscale.net/stable/>
- 上游项目仓库：<https://github.com/juanfont/headscale>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Headscale 功能本身相关的问题请反馈至上游仓库或社区，**请勿向 Tailscale Inc. 官方支持渠道反馈**。

## 更新日志

### 0.29.9
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `headscale/headscale:0.29.9-debug`
- 配置非 root 运行用户（`1000:1000`）、本地套接字路径 `/var/lib/headscale/headscale.sock`、首次启动原子生成默认 `config.yaml`（零硬编码密钥）、关闭周期性更新检查（`disable_check_updates: true`）、双目录持久化挂载（`./data:/var/lib/headscale` 与 `./config:/etc/headscale`）、`/ko-app/headscale health` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-headscale.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Headscale**（<https://github.com/juanfont/headscale>，`Copyright (c) 2020, Juan Font`）采用 **BSD 3-Clause License** 开源，完整未删节的上游 BSD-3-Clause 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `headscale/headscale:0.29.9-debug` 镜像，未修改或重新编译任何上游 Headscale 源码或二进制文件。
- **非关联与商标声明**：本应用与上游 Headscale 项目均与 Tailscale 或 Tailscale Inc. 无关联。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-headscale-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called by default; the embedded DERP relay runs locally. Clients connect to this server and to each other as you configure.

## 审核整改说明（清单 TOS-APP-CL-20261231-01）

2027-01-01 收到 x86_64 有条件批准（已上架）审核结果，整改项 C10/C2/C3/S11/T1。逐项说明：

- C10/C2：源码仓库公开，README 完整；上游 BSD-3-Clause 许可证全文见 LICENSE，应用名为 Headscale (Community)，图标自绘，与上游及 Tailscale 无隶属关系。
- C3：隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-headscale-tos7/blob/main/PRIVACY.md），覆盖保存期、用户权利、安全措施、第三方共享与删除渠道；默认不调用第三方 API，内嵌 DERP 中继在本机运行。
- S11：容器以非 root `1000:1000` 运行，无 privileged、无 host 网络，数据/配置目录为相对 bind mount 并归该用户所有。
- T1（CVE）：2027-01-01 以 Trivy 0.69.3 扫描官方镜像 headscale/headscale:0.29.9-debug，共 1 个 HIGH（Debian 13 基础库 libc6 2.41-12+deb13u6 的 CVE-2026-146838，Debian 暂无修复版本）；本包原样引用官方镜像不做修改，将在上游发布修复版本后第一时间升级。非 root（1000:1000）运行，未修复前请按最小暴露原则部署。

### aarch64 审核整改说明（清单 TOS-APP-CL-20270101-01）

2027-01-02 aarch64 版有条件批准上架，整改项 C10/C3/T1 与 x86_64 版相同：C10 源码仓库公开、README 完整；C3 隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-headscale-tos7/blob/main/PRIVACY.md）；T1 见上文 Trivy 0.69.3 扫描结论（官方镜像 headscale/headscale:0.29.9-debug 多架构同版，1 个 HIGH 为 Debian 13 libc6 CVE-2026-146838 且暂无修复，本包原样引用官方镜像，上游修复后第一时间升级，非 root 运行、按最小暴露原则部署）。下个版本提交时将引用本清单号复核。
