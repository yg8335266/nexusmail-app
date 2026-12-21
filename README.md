# NexusMail（Web / Docker 精简版）

> 本仓库 Fork 自 [Aho1ic/nexusmail-app](https://github.com/Aho1ic/nexusmail-app)（基线 commit `ef2c372`），已精简为**纯自托管 Web / Docker 服务端**，移除了与网页端部署无关的原生 Apple 端代码与文档。

<p>
  <a href="https://github.com/yg8335266/nexusmail-app/pkgs/container/nexusmail-app"><img src="https://img.shields.io/badge/Docker-amd64%20%7C%20arm64-2496ED?logo=docker&logoColor=white" alt="Docker amd64 | arm64"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/License-FSL--1.1--ALv2-6A5CF5" alt="FSL-1.1-ALv2"></a>
</p>

**简体中文** · [English](README.en.md)

## 相比上游的改动

### 功能改进
- **编辑已添加的邮箱**：新增 `PATCH /api/v1/accounts/:id`，在「设置 → 账户」内可直接修改显示名称，以及为授权码/密码类邮箱更换凭据（留空保持不变；更换后自动重启该账户同步）。
- **PWA 与 iOS 16+ 适配**：
  - 新增 `web/public/manifest.webmanifest`，后端为 `.webmanifest` 返回 `application/manifest+json; charset=utf-8`。
  - 新增纯白底无透明通道的 `web/public/apple-touch-icon.png`（192×192），消除 iOS 添加到主屏幕时的图标黑边。
  - 适配 `viewport-fit=cover`、`100dvh` 动态视口、安全区内边距、弹窗滚动与移动端 `16px` 输入框（防止 iOS 聚焦放大）。
  - 移动端（`< 1024px`）切换临时邮箱网关改用轻量淡入淡出过渡，避免 iOS 16.1 下 3D `preserve-3d` 翻转撑大视口；桌面端保留原有 3D 翻转。

### 精简内容
已移除以下与 Web / Docker 自托管无关的目录及任务：
- `apple/`、`audit/`、`mobilebridge/`、`scripts/`（原生 iOS/macOS 代码、审计摘录与 `gomobile` 桥接脚本）
- `api/`（上游多端 OpenAPI 文档）
- `docs/specs/`（设计草稿）
- `.github/workflows/ci.yml` 中的 `swift` 构建任务

## 功能概览

单个 Go 进程即可运行的自托管邮件服务（内置 React 前端与 SQLite FTS5 数据库）：

- **统一收件箱**：管理 QQ、网易 163 / 126、Gmail、Outlook / Hotmail、iCloud、Yahoo、AOL 等邮箱，支持配色、标签、发件人折叠、搜索、草稿与 SMTP 发信队列。
- **凭据加密**：邮箱授权码、OAuth Token 与 Client Secret 使用主密钥 `NEXUSMAIL_MASTER_KEY` 加密保存。
- **隐私保护**：默认拦截远程图片与追踪像素，可按需放行。
- **临时邮箱网关（可选）**：内置临时邮箱与域名池，支持通过 Cloudflare Email Worker（HMAC 签名）或 LMTP 接收来信。
- **一键翻译（可选）**：通过 `NEXUSMAIL_TRANSLATE_URL` 对接符合 `POST {"text","target_lang"} → {"text"}` 契约的 HTTP 翻译服务。

## 快速部署（Docker）

### 使用预构建镜像（推荐）

镜像由本仓库 [GitHub Actions](.github/workflows/release-image.yml) 自动构建（`linux/amd64`、`linux/arm64`）：

```sh
git clone https://github.com/yg8335266/nexusmail-app.git && cd nexusmail-app
cp .env.example .env
```

编辑 `.env`（建议设置 `chmod 600 .env`）：
- `NEXUSMAIL_IMAGE=ghcr.io/yg8335266/nexusmail-app:latest`
- `NEXUSMAIL_API_KEY`：至少 32 位随机字符（可用 `openssl rand -hex 24` 生成），用于登录网页端
- `NEXUSMAIL_MASTER_KEY`：用 `openssl rand -base64 32` 生成（**修改会导致已保存的邮箱凭据无法解密**）
- `NEXUSMAIL_PUBLIC_URL`：公网 HTTPS 地址（如 `https://mail.example.com`）
- `NEXUSMAIL_TRUSTED_PROXIES`：前置反向代理地址（如 Caddy/Nginx 在本机时设为 `127.0.0.1,::1`）

启动服务：

```sh
docker compose pull && docker compose up -d --no-build
```

默认仅监听 `127.0.0.1:13737`，生产环境请前置 HTTPS 反向代理（如 Caddy、Nginx）。

### 从源码构建

```sh
docker compose up -d --build
```

## 常用配置

- **邮箱授权 / OAuth**：QQ、163、126、iCloud、Yahoo、AOL 使用客户端授权码或 App 专用密码；Gmail、Outlook 需配置自己的 OAuth 客户端（可在网页端「设置 → OAuth」直接填写生效）。详见 [docs/provider-authorization.md](docs/provider-authorization.md)。
- **临时邮箱入站（Cloudflare Email Worker）**：在 `.env` 配置至少 32 位的 `NEXUSMAIL_INBOUND_SECRET`，在 Cloudflare 部署 [deploy/cloudflare/email-worker.js](deploy/cloudflare/email-worker.js)（配置 `NEXUSMAIL_URL` 与 `NEXUSMAIL_INBOUND_SECRET`）并开启域名的 Email Routing Catch-all 指向该 Worker。详见 [deploy/cloudflare/README.md](deploy/cloudflare/README.md)。
- **数据备份**：所有持久化数据位于 `/data` Docker 卷（含 `mail.db` 与 `blobs/`），请连同 `.env` 一并备份。

## 目录结构

| 目录 / 文件 | 说明 |
| --- | --- |
| `cmd/server/` | 服务端入口 |
| `internal/` | 邮件引擎、IMAP/SMTP/OAuth、存储、网关与 HTTP API |
| `migrations/` | SQLite 数据库迁移脚本 |
| `web/` | React + Vite 前端与 PWA 资源 |
| `deploy/cloudflare/` | 可选 Cloudflare Email Worker 脚本 |
| `docs/` | 邮箱授权说明与运维手册 |
| `Dockerfile` / `docker-compose.yml` | 容器构建与编排 |

## 本地开发与测试

```sh
go test -tags sqlite_fts5 ./...     # Go 后端测试（Go 1.26，需 CGO）
cd web && npm ci && npm test        # 前端测试（Node 22–24）
cd web && npm run build             # 前端构建
```

## 许可证与来源

- 上游项目：[Aho1ic/nexusmail-app](https://github.com/Aho1ic/nexusmail-app)
- 许可证：[FSL-1.1-ALv2](LICENSE.md)（Functional Source License）。本仓库保留上游版权与许可证声明，允许阅读、修改与自托管使用，禁止用于与 NexusMail 竞争的产品或服务；各版本发布满两年后转为 Apache-2.0。“NexusMail”名称与图标不在授权范围内。
