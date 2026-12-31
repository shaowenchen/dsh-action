# dsh-action

[English](./README.md) | 简体中文

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Run%20DeepSeek%20Harness-blue?logo=github)](https://github.com/marketplace/actions/run-deepseek-harness)

从 GitHub Actions 启动一个临时的 **DeepSeek Harness**（`dsh`）Web 会话，拿到一条临时链接，然后用密码登录。

这里只有一个 Action，通过 `tunnel` 输入选择链接的发布方式：

| `tunnel` | 需要 |
|---|---|
| `cloudflare`（默认） | 无需任何东西；或提供隧道 token 以获得固定主机名 |
| `ngrok` | 一个 [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |

两种方式其余部分完全一致：相同的密码网关、相同的 `dsh` 安装方式、相同的输入、相同的会话生命周期。

你会得到一次这样的运行输出：

```
https://relay.example.com     password: <your-password>
```

打开链接、输入密码，就能进入 Harness —— 在浏览器里，随时随地。

## 安装

这里没有需要安装的包：这是一个 composite GitHub Action，运行时在 runner 上安装 `dsh` 和隧道客户端。在 workflow 中有两种用法：

- **在本仓库中：** 添加下文的密钥（Secrets），然后从 **Actions → DeepSeek Harness → Run workflow** 运行内置的 `dsh.yml` workflow（见[快速开始](#快速开始)）。
- **在其他仓库中：** 在 step 中引用 `shaowenchen/dsh-action@main`（见[在其他仓库中使用](#在其他仓库中使用)）。

### 本地更新

本仓库是 GitHub Action，不是 DSH profile 插件 —— 没有 `dsh plugin` 安装步骤，也不支持本地 `link:`/`file:` 安装。只修改本地 checkout 不会影响任何 workflow。改完先提交并 push 到 `github.com/shaowenchen/dsh-action`，然后在 workflow 中引用推送后的 ref（`uses: shaowenchen/dsh-action@main`，或固定到某个 commit/tag）；运行时不会读取任何本地路径。

## Secrets

在 **Settings → Secrets and variables → Actions → Secrets** 下创建这些 Secret。

| Secret | 是否必填 | 说明 |
|---|---|---|
| `API_KEY` | 是 | 你的模型 API key |
| `PASSWORD` | 是 | 登录时使用的密码 |
| `NGROK_TOKEN` | 使用 ngrok 时必填 | 一个 [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |
| `CLOUDFLARE_TOKEN` | 否 | 用于固定主机名的 [Cloudflare tunnel token](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/)；留空 = 随机 `trycloudflare.com` 链接 |
| `BASE_URL` | 否 | 模型 API 端点；留空 = DeepSeek 官方端点 |
| `MODEL` | 否 | 模型 id（可多个，用逗号分隔）；第一个为默认模型 |

`PASSWORD` 和 `MODEL` 在 Run-workflow 表单上也有对应字段，因此无需修改 Secret 就能临时尝试一次性密码或模型；`session_hours` 设置会话时长，`tunnel` 选择链接发布方式，`version` 选择 `dsh` 版本。`API_KEY`、`BASE_URL`、`NGROK_TOKEN` 和 `CLOUDFLARE_TOKEN` 从头到尾都是 Secret —— workflow 输入是明文，任何能看到这次运行的人都能看到。

值得单独说明的例外是 `PASSWORD` 字段：它既是 Secret 又是表单字段，所以填在那里的值会出现在运行记录里。这与本 Action 的行为一致 —— 它本来就会把密码打印到运行 Summary 中；但如果你希望密码永远不以明文出现，就把该字段留空，只设置 Secret。

## 快速开始

添加 `API_KEY` 和 `PASSWORD` 即可 —— 默认隧道是 Cloudflare，它的 quick tunnel 不需要账号，也不需要额外的 Secret。（如果要用 ngrok，则添加 `NGROK_TOKEN` 并在表单中选择它。）然后：**Actions → DeepSeek Harness → Run workflow**。打开运行 **Summary** 中的链接，输入密码，就可以开始工作了 —— 会话会打开在一个已就绪的工作区，不需要先做任何配置。

点击 **Cancel workflow**，或会话时长耗尽时，会话就会结束 —— 默认 4 小时，也可以在表单上选择 1 小时、2 小时或*不限*。同一个选择同时决定会话自身的截止时间和 job 的 `timeout-minutes`，因此二者不会冲突。运行结束后不会保留任何内容；runner 会随 job 一起销毁。

## 模型路由

有两个值决定由哪个模型来回答。它们都会写入 `$DSH_HOME/settings.yaml`，也就是 `dsh` 启动时读取的文件 —— `dsh` 没有用于指定模型的命令行参数，所以这个文件是唯一能保存该选择的地方：

| | 来源 | 说明 |
|---|---|---|
| **Base URL** | `BASE_URL` Secret | 留空 = DeepSeek 官方端点 |
| **Model** | `MODEL` Secret，单次运行可由 `model` 字段覆盖 | 多个模型用逗号分隔；第一个为默认 |
| **API key** | 只来自 `API_KEY` Secret | 永不做成输入 —— workflow 输入在运行记录中是明文 |

保持 `BASE_URL` 不设置，就使用 DeepSeek 官方端点，此时 `API_KEY` 是你的 DeepSeek key，`MODEL` 从该端点自己的模型中选择。将它设置为任意 OpenAI 兼容网关的地址，`MODEL` 就指定该网关提供的模型 id。

`MODEL` 和 `model` 字段与 `BASE_URL` 相互独立。二者默认都是 `deepseek-v4-flash`，即本 Action 的默认模型。在官方端点上，它被固定为模型选择。在自定义网关上，除非你显式提供不同的 `MODEL` 或 `model` 值，否则它会作为唯一的默认模型条目注册。

### 描述自定义网关的模型

一个模型条目可以携带可选元数据，各字段用 `|` 分隔：

```
model: 'deepseek-v4-flash|DeepSeek V4 Flash (via Gateway)|128000|4096'
```

格式为 `id|name|contextWindow|maxTokens`，后三项可选 —— 上面的条目会按该路由的默认值注册。声明容量很重要，因为网关不是 `dsh` 已知的模型目录：不声明的话，所有模型都会继承同样的默认值（262144 上下文、32768 输出），这可能远超你的网关实际接受的范围。

字段名沿用 `dsh` 自己的命名（是 `maxTokens`，不是 `maxOutput`）。如果用其他拼法写 section 或字段 —— 比如 `llm-custom` 配 `protocol`/`baseUrl` —— 它会被当作空配置读取，随后会话在第一轮就以 `NO_ADAPTER` 失败，而不是在启动时报错。遇到这种情况，请检查拼写。

```yaml
# 单次运行换一个模型，无需修改 Secret：
gh workflow run dsh.yml -f model=some-other-model
```

## 在其他仓库中使用

在仓库根目录引用这个 Action；`tunnel` 默认为 Cloudflare：

```yaml
name: dsh
on:
  workflow_dispatch:

jobs:
  dsh:
    runs-on: ubuntu-latest
    # 会话时长：360 是 runner 的上限。下文说明如何在
    # 不被这个上限杀掉 job 的前提下提前结束会话。
    timeout-minutes: 360
    steps:
      # 不需要 actions/checkout：会话有自己的临时工作区，
      # 因此不必先拉取本仓库。
      - uses: shaowenchen/dsh-action@main
        with:
          api_key: ${{ secrets.API_KEY }}
          password: ${{ secrets.PASSWORD }}
          base_url: ${{ secrets.BASE_URL }}   # 官方 DeepSeek 可省略
          model: ${{ secrets.MODEL }}         # 随 base_url 一起省略
```

这里没有设置 `session_hours`，所以会话自身没有截止时间，会一直运行到 job 的 `timeout-minutes` 将其结束。如果希望会话先*自己*结束 —— 这样 Action 才能正常关闭，而不是在上限处被直接杀掉 —— 给 `session_hours` 传一个略小于 job 超时的值，并给 `timeout-minutes` 留出几分钟用于初始化和收尾：

```yaml
    timeout-minutes: 260
    steps:
      - uses: shaowenchen/dsh-action@main
        with:
          session_hours: 4
          # …其余输入同上
```

这是一个*快速*隧道（quick tunnel）：不需要 Cloudflare 账号，也不需要额外 Secret。添加 `cloudflare_token: ${{ secrets.CLOUDFLARE_TOKEN }}` 可以改用命名隧道 —— 但要注意，它的链接要从 Cloudflare 控制台获取，而不是从运行记录里。

如果要用 ngrok，设置 `tunnel` 并添加其凭据：

```yaml
      - uses: shaowenchen/dsh-action@main
        with:
          tunnel: ngrok
          api_key: ${{ secrets.API_KEY }}
          password: ${{ secrets.PASSWORD }}
          ngrok_token: ${{ secrets.NGROK_TOKEN }}
```

如果希望会话能访问当前仓库，先 checkout，再把路径指过去：

```yaml
      - uses: actions/checkout@v4
      - uses: shaowenchen/dsh-action@main
        with:
          workspace_dir: ${{ github.workspace }}
          # …其余输入同上
```

会话从自己全新的空 `workspace/` 目录启动，所以一开始是干净状态 —— 本仓库的任何内容都不会干扰它。该目录也是 `dsh` 运行所在的目录，因此会话默认的工作目录同样是这个空目录，而不是 checkout。像上例那样把 `workspace_dir` 指向其他路径，就可以在其他位置工作。

## 选择隧道

`tunnel` 输入选择入口方式；无论选择哪种，会话本身都一样。

| | Cloudflare Tunnel | ngrok |
|---|---|---|
| 凭据 | 无，或 `CLOUDFLARE_TOKEN` | `NGROK_TOKEN`（必填） |
| 主机名 | 随机 `*.trycloudflare.com`，或你自己的 | 随机 `*.ngrok-free.app` |
| 跨运行固定 | 是（使用命名隧道时） | 否（免费版） |
| 运行记录中打印链接 | quick tunnel 会；**命名隧道不会** | 会 |
| 链接发现方式 | cloudflared 的 metrics API，其次读日志 | ngrok 自己的 API |

**Cloudflare，无账号。** 留空 `cloudflare_token` 会启动一个*快速隧道*（quick tunnel）：Cloudflare 会分配随机的 `*.trycloudflare.com` 主机名，无需登录、无需证书、无需账号。这是所有选项里配置最少的。

**Cloudflare，命名隧道。** 将 `CLOUDFLARE_TOKEN` 设为 Zero Trust 控制台中的隧道 token，主机名就是你配置的那个，因此每次运行的链接都相同。因为该隧道是*远程管理*的，这里有一点和其他选项不同：

- **链接不会被打印，也无法被打印。** Cloudflare 会把流量路由到 connector，却不会告诉它公网主机名，所以 metrics API 和 agent 日志里都没有这个信息，本地也无从发现。请使用你为这条隧道配置的主机名 —— Action 会给出这一提醒的警告，而不是假装知道一个它无法知道的链接。**会话本身不受影响**：它会正常通过隧道启动；只是不打印链接。
- **它的 ingress 在控制台侧。** 对远程管理的隧道来说，控制台配置是权威的，会覆盖命令行里的任何相关设置，因此要在控制台把隧道的公网主机名指向 `http://localhost:3080` —— 服务类型选 **HTTP**，不是 HTTPS。Cloudflare 在边缘终止 TLS，而网关在 runner 上说普通 HTTP，所以选 HTTPS 会得到一条能连上、但页面永远加载不出来的隧道。本 Action 传任何参数都替你做不了这件事。

  `3080` 是**密码网关**，不是 `dsh` 本身。把隧道指向 `dsh` 自己的端口（`13080`）会绕过密码校验，而且 `dsh` 的 `/api` Host 限制本来也会拒绝隧道请求 —— 正是这个网关让隧道真正可用（见[为什么需要密码网关](#为什么需要密码网关)）。

如果你希望像其他选项一样在运行记录里打印 Cloudflare 链接，请使用**快速隧道** —— 这是唯一一条 Action 能读回主机名的路径。

### 每个仓库同时只运行一个会话

网关端口固定为 `3080`，所以同一个 job 里的两个会话会冲突；本仓库的 workflow 把 `concurrency` 组绑定到仓库，第二次运行会排队。*其他*仓库的 workflow 不受影响 —— 它们有自己的 runner。本 Action 也假定 runner 是全新的。

## 为什么需要密码网关

`dsh` 没有密码的概念，它内置的链接也不是能安全贴进聊天窗口的东西。`dsh web` 的三个事实（已对照 `0.1.2-rc.1` 验证）决定了本 Action 的形态：

1. 它用随机**启动令牌**（launch token）认证，该令牌打印在自己的日志里，而 URL *就是*令牌 —— 任何看到链接的人都已经登录。
2. 它签发的 cookie 绑定在请求的 **authority** 上：cookie 名为 `dsh-auth-<hash(authority)>`，签名 payload 也携带同一个值。浏览器通过隧道访问时出示的是隧道的主机名，因此 `dsh` 在服务端算出的 cookie 永远和浏览器持有的那个对不上。
3. `/api` 位于 Host 防护之后（DNS 重绑定防御），只接受 loopback、部署自身所在局域网的地址，或显式声明的 `--trusted-host`。隧道会让每个请求都带着公网 Host。

因此，直接连到 `dsh` 的普通 TCP 隧道行不通，而公开令牌链接又会泄露凭据。

本 Action 改为在前面放一个小型反向代理（`scripts/gateway.mjs`），由它掌握连接的两端：

```
浏览器 ──https(隧道)──▶ 网关 ──http(loopback)──▶ dsh
          网关的 cookie        dsh 的 cookie，
          （密码登录）         只保存在网关中
```

网关会从浏览器流量中剥离所有 `dsh-auth-*` cookie，把 `dsh` 自己的 cookie 留在自己这里，并在 `dsh` 每次重启时根据从日志中读到的启动令牌重新签发它。浏览器只持有网关自己签名的会话 cookie —— 因此 job 日志里的链接可以安全地分享给同样知道密码的人，而幕后 `dsh` 重启也不会把你登出。

WebSocket 流量（`/api/remote.mux`，即 RPC mux）也会被代理，这正是界面真正实时可用、而不只是能渲染出来的原因。

`dsh` 只监听 runner 的 loopback，隧道是唯一的入口。它有意拒绝 `--host 0.0.0.0`；这里也不需要，因为网关在同一台机器上通过 loopback 访问它。

## dsh 原生运行，不使用容器

`dsh` 通过 `npm` 直接安装在 runner 上并直接运行，所以版本按次选择，也不涉及镜像。也不需要挂载任何东西：会话在 runner 上拥有一个临时工作区，而不是本仓库的视图。

有两点后果值得了解：

- **版本下拉框。** `0.3.0-rc.4` 是固定的默认版本，而 `latest` 会在安装时解析 npm 的 `latest` 标签，因此不会过时。CI 会针对**这两个**选项运行网关端到端测试，因为网关依赖 `dsh` 的内部实现（启动令牌、绑定 authority 的 cookie、`/api` Host 防护），新版本可能改变其中任何一项。
- **不会持久化任何内容。** 运行结束，会话即消失。

## 输入参数

`ngrok_token` 和 `cloudflare_token` 不能互换 —— 选中的隧道只读取自己的凭据，另一个会被忽略。

| 输入 | 默认值 | 说明 |
|---|---|---|
| `api_key` | — | 模型 API key（**必填**） |
| `version` | `0.3.0-rc.4` | 要安装的 dsh 版本；`latest` 或固定版本 |
| `password` | — | 保护链接的密码（**必填**）。设为你的 `PASSWORD` Secret |
| `tunnel` | `cloudflare` | 使用的隧道：`cloudflare` 或 `ngrok` |
| `ngrok_token` | — | ngrok authtoken（使用 `tunnel: ngrok` 时**必填**） |
| `cloudflare_token` | — | Cloudflare tunnel token；留空 = 快速隧道（配合 `tunnel: cloudflare` 使用） |
| `base_url` | — | 模型 API 端点；留空 = DeepSeek 官方端点 |
| `model` | `deepseek-v4-flash` | 模型 id（可多个，逗号分隔）；第一个为默认。id 格式可以是 `id\|name\|contextWindow\|maxTokens` |
| `session_hours` | 不限 | 会话最多运行多少小时；`0` 或留空表示不自行限制（job 的 `timeout-minutes` 仍然生效） |
| `workspace_dir` | 空的 `workspace/` | 工作目录；也是 `dsh` 运行所在的目录。相对名称会解析到会话 home 下 |
| `extra_args` | — | 传给 `dsh` 命令的额外参数 |
| `log_level` | — | `debug` 会打印更多细节 |

## 仓库结构

| 路径 | 说明 |
|---|---|
| `action.yml` | Action 定义；`tunnel` 输入选择 Cloudflare 或 ngrok |
| `scripts/action.sh` | 编排：安装 dsh、启动 dsh、网关、隧道、会话生命周期 |
| `scripts/gateway.mjs` | 密码网关与反向代理（零依赖） |
| `scripts/settings.mjs` | 把模型配置（两种路由）写入 `$DSH_HOME/settings.yaml` |
| `scripts/session-summary.sh` | 把链接和密码发布到 job summary |
| `tests/gateway.e2e.mjs` | 针对真实 `dsh` 驱动网关的测试（CI，覆盖两个 dsh 版本） |
| `tests/url-discovery.mjs` | 针对 stub agent 验证每种隧道的公网 URL 发现 |
| `tests/session-cookie.mjs` | 网关 cookie 的有期限与无期限分支 |
| `.github/workflows/dsh.yml` | 本仓库的 `workflow_dispatch` 入口 |
| `.github/workflows/ci.yml` | Lint + 网关端到端测试套件，覆盖所有提供的 dsh 版本 |

## 开发与测试

本仓库没有构建步骤，也没有 `package.json`；Action 直接运行 `scripts/action.sh`。CI（`.github/workflows/ci.yml`）会运行 lint，并针对两个提供的版本（`0.3.0-rc.4` 和 `latest`）运行网关端到端测试套件。

使用 Node.js 24 运行本地检查：

```bash
# shell 和 JavaScript 语法
for script in scripts/*.sh; do bash -n "$script"; done
shellcheck --severity=warning scripts/*.sh
node --check scripts/gateway.mjs
node --check scripts/settings.mjs
node --check tests/gateway.e2e.mjs
node --check tests/url-discovery.mjs
node --check tests/session-cookie.mjs

# 无需 dsh，无需网络
node tests/url-discovery.mjs
node tests/session-cookie.mjs
```

网关端到端测试（`tests/gateway.e2e.mjs`）需要真实的 `dsh` 和正在运行的网关；启动两者的命令见该文件开头的说明。

## 注意事项与限制

- **会话是“猜到就公开”的。** 隧道主机名随机，但任何人只要同时拿到链接*和*密码就能访问。ngrok 免费版在 Harness 加载前还会显示一个中间警告页。
- **Cloudflare 快速隧道适合试验，不适合长期使用。** 它明确面向测试与开发，不提供 SLA，并发在途请求上限为 200（超过会返回 `429`），主机名按连接生成 —— 重启就会换一条链接。还有两点协议限制（均针对真实快速隧道实测，而非照文档抄录）：完全不支持 Server-Sent Events；在 **HTTP/2** 上协商的 WebSocket upgrade 会被前置的 trycloudflare Worker 返回 `500`（这是 Worker 的限制 —— 它无法代理 `101`）。HTTP/1.1 上的 upgrade 正常，浏览器的 WebSocket 握手使用的就是 HTTP/1.1，而本会话的实时流量走的是 WebSocket mux 而不是 SSE —— 所以会话应该不受影响。建议把它视为“预期正常但尚未证实”：如果快速隧道要用于重要场景，这是唯一值得在真实浏览器里确认的一点。
- **命名隧道的 ingress 和链接都在控制台里。** Action 无法替你设置服务 URL，connector 也永远不会知道自己的主机名，所以命名隧道不会打印链接 —— 见[选择隧道](#选择隧道)。
- **密码必填，且绝不会自动生成。** 请自行传入 —— 用 `PASSWORD` Secret，或在一次运行的表单里临时覆盖。值为空时运行会直接报错，而不是凭空造一个，因为日志滚走之后，一个没人选过的密码就意味着谁都登不进去。
- **密码会打印在日志里，而且不做遮蔽（masking）** —— 这是刻意的。它就是要交付的东西，遮蔽它反而会让必须展示它的 job summary 看不到它。请像对待链接一样对待运行日志。API key *会*被遮蔽。
- **时长，以及“不限”意味着什么。** 表单提供 1、2、4 小时（默认 4 小时）或*不限*，后者会同时设置会话自身的截止时间和 job 的 `timeout-minutes`。*不限*申请的是 runner 的上限（360 分钟，GitHub 托管 job 的文档上限），因为没有任何东西能活过 runner —— 所以它的意思是“不自行限制”，而不是“永远”。如果你在自己的 workflow 里驱动它，本 Action 也接受 `session_hours` 输入（`0` = 不限），此时 `timeout-minutes` 由你自己设置。
- **每个仓库同时只能有一个会话** —— 会话会占用同一个网关端口，所以 workflow 把 `concurrency` 组绑定到仓库，第二次运行会排队。
- **会话从空目录开始。** 它拥有自己全新的 `workspace/` 目录，而不是本仓库的副本，因此无法读取或修改启动它的 Action。`dsh` 本身也从该目录运行 —— 会话的默认工作目录、沙箱的可写根目录，以及 dsh 启动时加载的 `.env` 都相对于它解析 —— 所以通过它们都够不到 checkout。把 `workspace_dir` 指向绝对路径，就可以处理 runner 上已有的代码。
- **运行结束后不保留任何内容。** runner 随 job 销毁，会话的工作区也随之消失。

## 许可证

MIT
