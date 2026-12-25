# dsh-web

[English](./README.md) | 简体中文

**把 DeepSeek Harness —— DeepSeek 开源的 AI 编程代理 —— 作为自托管 Web 应用装进单个容器。**

一个镜像、一条命令，就能获得完整的工作区：带 Web UI、安全的模型路由，以及即使平台文件系统随时会被回收也能保住的持久化存储。

## 为什么需要这个项目

DeepSeek Harness 是很强大的代理式编程工具，但要舒舒服服地跑起它的 Web 界面，就得自己处理持久化工作区、模型凭据，以及重启后仍能正常打开的 UI。本项目把这些统统打包进一个自包含容器：

- **开箱即用** — 只需一个 `API_KEY`，就能使用 DeepSeek 官方路由。
- **模型随意换** — 把 `BASE_URL` 和 `MODEL` 指向任意 OpenAI 兼容网关，它就会自动成为默认模型。
- **随处持久化** — 不依赖 FUSE 的双向 S3 同步，让工作区在 Railway 这类文件系统随时回收的平台上也能保留。已验证兼容金山云 KS3。
- **自动恢复** — entrypoint 会在插件触发的重启之间维持 harness 存活，安装插件不会再连带把整个容器拖垮。
- **默认安全** — 凭据只保存在环境变量里，缓存目录不会进入 bucket，敏感文件以仅属主可读的权限创建。

## 架构

```
┌─────────────────────────────────────────────────────────────┐
│                     dsh-web 容器                            │
│                                                             │
│  entrypoint.sh  ──  PID 1，自动重启循环                     │
│    ├─ sync-provider.sh   模型路由 → settings.yaml           │
│    ├─ sync-workspace.sh  启动时拉取 + 退出前刷盘            │
│    ├─ s3-sync.mjs        实时双向同步守护进程               │
│    └─ dsh web            DeepSeek Harness Web UI            │
│                                                             │
│  /root  ⇄  ./home（bind mount）  ⇄  S3 bucket（可选）       │
└─────────────────────────────────────────────────────────────┘
```

## 快速开始

```bash
cp .env.example .env
# 编辑 .env，填入 API_KEY
mkdir -p home
docker compose up -d --build
docker compose logs -f dsh-web
```

发布镜像：`shaowenchen/dsh-web:latest`。

## 用法

### 访问

1. 从启动日志里复制带 token 的 URL：
   ```
   dsh web: http://127.0.0.1:3080/?token=xxxx
   ```
2. 将其中的地址替换为你的主机或域名加端口，例如 `https://chat.example.com:8443/?token=xxxx`。
3. 通过域名访问时，把 `.env` 里的 `TRUSTED_HOST` 设为浏览器 Host 头对应的值（可带端口）。

### 重启 dsh

`dsh-restart` 会通知正在运行的 `dsh` 进程优雅退出，entrypoint 随即原地将其拉起，无需重启容器。使用 `dsh-restart --clean` 可以先清空 `$DSH_HOME/profiles`，让 dsh 根据镜像重建插件运行时。

## 配置

### 核心参数

| 变量 | 必需 | 默认值 | 说明 |
|---|---|---|---|
| `API_KEY` | 是 | — | 模型 API 密钥 |
| `BASE_URL` | 否 | 空 | 自定义 OpenAI 兼容网关（设置时 `MODEL` 为必填） |
| `MODEL` | 条件必需 | 空 | 自定义模型 id，逗号分隔；第一个 id 作为默认模型 |
| `PORT` | 否 | `3080` | 映射到宿主机的端口 |
| `TRUSTED_HOST` | 域名访问时 | 空 | 受信任的 Host，可包含端口 |
| `WORKSPACE_DIR` | 否 | `default` | 首次启动时在 `/root` 下预先创建的默认工作区目录 |
| `LOG_LEVEL` | 否 | 空 | 设为 `debug` 时输出每个文件的同步细节 |

### 模型路由

- 未设置 `BASE_URL` → 使用 DeepSeek 官方路由（此时 `API_KEY` 是 DeepSeek 的密钥）。
- 同时设置 `BASE_URL` 和 `MODEL` → 将自定义路由写入 `/root/.dsh/settings.yaml`。`MODEL` 支持逗号分隔的列表（例如 `deepseek-chat,deepseek-reasoner`）；所有 id 都会注册到自定义 provider 下，第一个作为默认模型。

### S3 持久化（可选）

| 变量 | 必需 | 默认值 | 说明 |
|---|---|---|---|
| `S3_BUCKET` | 是* | 空 | bucket 名称；设置后启用同步 |
| `S3_PATH` | 否 | 空 | bucket 内的子路径前缀 |
| `S3_ENDPOINT` | 是* | 空 | 例如 `https://s3.example.com` |
| `S3_ACCESS_KEY` | 是* | 空 | Access key |
| `S3_SECRET_KEY` | 是* | 空 | Secret key |
| `S3_REGION` | 否 | 空 | 例如 `cn-beijing` |
| `S3_PATH_STYLE` | 否 | `0` | `0` 为 virtual-host 风格（AWS/金山云）；`1` 为 path-style（MinIO/自建服务） |

\* 设置 `S3_BUCKET` 时必需。

**同步机制。** 启动时先把 bucket 拉进容器工作区 `/root` —— 但只拉取本地缺失的文件，因此卷里持久化的副本仍是权威版本（曾经启动拉取覆盖了在线会话日志，导致日志在重启间损坏）。随后守护进程监听 `/root`，有变更就执行一次双向同步 —— 本地改动上传、远端新增下载、本地删除同步回远端 —— 并在优雅退出时做最后一次刷盘。全程不需要 FUSE，因此可用于 Railway 之类的平台。

**同步范围。** bucket 镜像用户数据和需要持久化的配置：工作区（`WORKSPACE_DIR`，例如 `default/`）、用户在 `/root` 下创建的文件，以及聊天历史（`.dsh/sessions`，会上传备份，但只在本地缺失时拉取 —— 绝不覆盖正在写入的内容）。一切由镜像重新生成的 dsh 运行时内容都**不参与**同步：插件运行时（`.dsh/profiles`）、缓存（`.npm`、`.cache`、`.local`、`.config`），以及由环境变量/镜像派生的配置（`settings.yaml`、`cordis.patch.yml`）。bucket 里已经存在的被排除对象会在删除阶段被清理。

## 目录布局

| 宿主机 | 容器内 | 用途 |
|---|---|---|
| `./home` | `/root`（root 用户的 HOME） | 工作区 + dsh 配置（`/root/.dsh`）；单个挂载点即可持久化全部内容，配置 S3 后还会同步到 bucket |

## 升级 dsh

`dsh` 的版本由 `Dockerfile` 里的单个 `ARG DSH_VERSION` 固定。升级步骤：

1. 更新 `Dockerfile` 中的 `ARG DSH_VERSION`（例如 `0.1.2-rc.1`）。
2. 推送到 `master`。CI 会在任何内容推送前执行**浏览器全局变量扫描** —— 安装 `@deepseek-ai/dsh@<版本>`，扫描其浏览器 bundle 是否引用了旧浏览器缺少的 ES2024 `Iterator` 全局对象（`0.1.5-alpha.2` 中 “Can't find variable: Iterator” 崩溃就是这一类问题）。
3. 扫描通过才会构建并推送镜像；失败则不推送任何内容，升级被拦截。

**插件运行时以镜像为准。** 每次启动，dsh 的插件运行时（`$DSH_HOME/profiles`）都会按镜像重建 —— 未启用 S3 时 entrypoint 会清空它，启用 S3 时则在同步守护进程完成启动拉取后清空；dsh 会根据镜像中的 npm 包重新生成插件 bundle、`cordis.patch.yml` 和动态 `#include` 文件。在运行中的容器里安装或修改的任何东西都是临时的，重启即消失。该 profile 目录不会同步到 S3，因此升级后残留的旧插件状态（曾导致 `"service subprocess has been registered"` 和缺少包之类的问题）不会被拉回来。需要持久化的配置来自环境变量（由 `BASE_URL`/`MODEL` 生成 `settings.yaml`）或镜像（`cordis.patch.yml`），而不是持久化的插件状态。

## 模型能力

通过 `BASE_URL` + `MODEL` 生成的自定义 provider 模型具有以下能力：

- **思考强度** —— UI 中可选择全部七档 pi-ai 级别（`off` / `minimal` / `low` / `medium` / `high` / `xhigh` / `max`），默认 `off`（关闭思考）。
- **图片输入** —— `defaultInput: [text, image]` 会为网关下的所有模型声明图片支持。这只是声明，不是验证：如果网关实际拒绝图片，请求会在对话中途报错。待确认真实的视觉模型集合后，可按模型声明 `input` 字段来缩小范围。

## 开发与测试

仓库没有独立的单元测试套件，验证通过 Docker 构建和 `.github/workflows/ci.yml` 中的 CI 流程完成：

- 需要本地构建时，运行 `docker compose build` 或 `docker compose up -d --build`。
- 每次推送到 `master`，CI 会先构建镜像（不推送），再安装固定版本的 `@deepseek-ai/dsh@<DSH_VERSION>`，扫描其浏览器 bundle 是否引用了旧浏览器缺少的 ES2024 `Iterator` 全局对象。扫描失败就不会推送镜像。
- 验证通过后，CI 推送 `shaowenchen/dsh-web:latest` 和 `shaowenchen/dsh-web:master`。

该 workflow 也支持通过 `workflow_dispatch` 手动触发。

## 许可证

MIT，详见 [LICENSE](./LICENSE)。
