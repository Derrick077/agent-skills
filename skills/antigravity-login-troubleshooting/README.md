# Antigravity Login Troubleshooting

一套面向 Codex、Antigravity 等 AI Agent（也提供通用对话提示词）的 Google Antigravity 登录、地区资格、代理与模型加载故障排查 skill。

它不是“重装试试”的脚本，而是把报错先分流：到底是 OAuth 联网、账号资格、代理未继承，还是模型服务连接失败。适用于 macOS、Windows，以及通过 Remote SSH 使用 Antigravity 的场景。

> 非 Google 官方项目，与 Google 无隶属关系。

## 它能解决什么

| 现象或报错 | Skill 的排查方向 |
| --- | --- |
| `Post "https://oauth2.googleapis.com/token": context deadline exceeded` | 检查 OAuth token 交换是否能通过实际代理访问 Google。 |
| `EOF`、DNS/TLS 错误、连接超时 | 区分节点、DNS、证书、系统代理与应用进程路由。 |
| `Sorry, this account is ineligible...` / `not currently available in your location` | 区分网络已通与服务端资格限制；核对 Google Terms 国家版本。 |
| `failed to get load code assist response` / `daily-cloudcode-pa.googleapis.com` | 验证模型服务连接，识别后台进程绕过代理的情况。 |
| `dial tcp [IPv6]:443: i/o timeout` | 识别 Antigravity 直接走 IPv6、未使用本地代理的情况。 |
| Remote SSH 登录失败 | 提醒远端 language server 也需要独立访问 Google。 |

## 为什么需要它

浏览器能打开 Google，不代表 Antigravity 的后台进程也能访问 Google。

Antigravity 登录和模型加载至少涉及两个不同阶段：

```text
浏览器 Google 登录
        ↓
Antigravity 交换 OAuth token
        ↓
Antigravity 请求 Code Assist / 模型服务
```

每一段都可能由不同进程发起，继承不同的代理、DNS 或 IPv4/IPv6 路径。这个 skill 会根据**精确报错**选择最小验证动作，不把账号问题误当网络问题，也不把 `401` 误判为连接失败。

## 在其他 AI 产品中使用

可以。核心内容是通用 Markdown 排障流程，并不依赖 Codex 的命令执行能力。

- **Codex、ChatGPT Work、支持 Agent Skills 的客户端**：可读取 `SKILL.md` 并按名称或请求自动选择该 workflow。OpenAI 的 Skills 使用 `SKILL.md` 及其 references 作为可复用指令包。 [官方说明](https://developers.openai.com/api/docs/guides/tools-skills)
- **豆包、DeepSeek、通义、Claude、普通 ChatGPT 对话等**：它们未必支持 `$skill` 自动发现，但可以把 [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) 的内容作为首条消息粘贴，再附上实际报错。模型即可按同一决策树协助排查。

普通对话模型没有本机终端或文件权限时，应让用户在自己的终端执行命令、粘贴经过脱敏的输出；不要声称已经修改了用户电脑配置。

## 安装

目录结构如下：

```text
antigravity-login-troubleshooting/
├── SKILL.md
├── PORTABLE_PROMPT.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── platform-playbook.md
```

克隆主仓库后，按你使用的 Agent 复制 `skills/antigravity-login-troubleshooting` 目录即可：

```bash
git clone https://github.com/Derrick077/agent-skills.git
```

### Codex

```bash
cp -R agent-skills/skills/antigravity-login-troubleshooting \
  ~/.codex/skills/antigravity-login-troubleshooting
```

重启 Codex 或开启新对话后，skill 即可被发现。

### Antigravity

- 全局可用：复制到 `~/.gemini/config/skills/antigravity-login-troubleshooting/`
- 单项目可用：复制到项目根目录 `.agents/skills/antigravity-login-troubleshooting/`

```bash
mkdir -p ~/.gemini/config/skills
cp -R agent-skills/skills/antigravity-login-troubleshooting \
  ~/.gemini/config/skills/antigravity-login-troubleshooting
```

### 其他 AI 对话产品

如果使用的工具不支持 `SKILL.md` 自动加载，无需安装目录，直接打开 [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) 复制提示词即可。

## 使用方式

直接调用：

```text
使用 $antigravity-login-troubleshooting 帮我排查 Antigravity 登录错误。
```

建议同时提供：操作系统、是否使用 Clash/Mihomo/Surge 等代理、错误截图或完整错误文本，以及是否为 Remote SSH。

示例：

```text
使用 $antigravity-login-troubleshooting。
我在 macOS 上使用 Clash，登录后模型列表为空，报错：
failed to get load code assist response: Post "https://daily-cloudcode-pa.googleapis.com/...":
dial tcp [IPv6 address]:443: i/o timeout
```

非 Codex 用户请直接复制 [PORTABLE_PROMPT.md](PORTABLE_PROMPT.md) 的提示词，并在末尾补充自己的错误文本。

## 它如何排查

1. **分类**：根据最终错误确认是 OAuth、地区资格、模型服务还是远端 SSH 故障。
2. **验证连接**：用假 OAuth 参数请求 Google endpoint；快速返回 `400`、`401` 或 `403` 表示网络已通。
3. **确认路径**：显式指定本地代理测试，判断是代理/节点问题，还是 Antigravity 进程没有走代理。
4. **最小修复**：优先重启应用或设置进程级代理；只有用户明确同意后才处理持久化配置。
5. **复验**：观察下一条精确错误。错误从 timeout 变为 eligibility，通常代表网络阶段已解决、进入账号校验阶段。

## 关于 Clash、端口与 TUN

- 不假设任何默认端口。`7890`、`7897` 只是部分客户端常见值；每台设备必须先发现实际 HTTP/HTTPS 或 Mixed Proxy 端口。
- Clash/Mihomo 的 Controller/API 端口不是流量代理端口。用错时通常会看到 `CONNECT ... 404`。
- 若 Antigravity 进程明确使用 HTTP/HTTPS proxy，通常不需要 TUN 或全局模式；规则模式也可以，但 Google 相关域名必须按用户自己的合法网络配置正确路由。
- TUN、系统代理、浏览器代理和应用后台子进程的代理继承并不等价；skill 会先验证再建议改动。

## 安全与隐私

本 skill：

- 不会要求提供密码、OAuth code、refresh token、Cookie、API key、订阅链接或未打码的账号截图；
- 使用虚构参数做连通性测试，不会用真实凭据测试 token endpoint；
- 不指导伪造身份、居住地、付款资料或绕过服务地区限制；
- 不会在未获用户明确同意前写入 LaunchAgent、注册表、系统代理、DNS 或防火墙配置；
- 会提示用户在分享日志前隐藏邮箱、token、Cookie 和设备标识符。

## 支持平台

- macOS：系统代理查询、端口识别、语言服务日志、可选的用户级启动配置。
- Windows：`curl.exe`、WinHTTP 代理检查及后台进程路由排查。
- Linux / Remote SSH：远端服务的独立 DNS 与 HTTPS 连通性检查。

## 贡献

欢迎提交不同操作系统、代理客户端、企业网络或 Remote SSH 环境的**已脱敏**错误样本与可复现步骤。

提交 issue 时请至少包含：

1. 操作系统与 Antigravity 版本；
2. 完整错误文本（移除 token、Cookie、邮箱和 IP）；
3. 是否使用代理，以及代理类型；
4. 是否在本机、容器或 Remote SSH 中运行；
5. 已执行的连通性测试及其 HTTP 状态码。

## ⚠️ 免责声明

- **按原样提供**：本 skill 及附带提示词仅用于个人学习与合法的故障排查，按“现状（AS IS）”提供，不对其准确性、完整性或特定环境下的适用性作任何明示或暗示的担保。
- **操作风险自担**：AI Agent 在排查过程中可能会建议执行终端命令或修改本地配置（如环境变量、代理设置、`LaunchAgent`、注册表等）。请在执行或授权任何修改前**自行审查命令内容并做好重要配置或数据备份**；因使用或误用本 skill 导致的系统异常、网络故障、数据丢失或账号问题，作者不承担任何责任。
- **合规与防篡改**：严禁将本 skill 用于任何未授权访问、网络攻击、绕过服务商安全或地区限制等违法违规用途。请仅从官方仓库（`https://github.com/Derrick077/agent-skills`）获取文件；使用前建议先阅读 `SKILL.md` 与 `references/platform-playbook.md`，避免使用来源不明的第三方修改版。
- **非官方声明**：本项目为独立开源项目，与 Google（Antigravity）或 OpenAI（Codex）均无官方隶属或合作关系。

## License

[MIT License](../../LICENSE)
