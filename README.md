# Agent Skills

[中文](#中文) | [English](#english)

---

## 中文

个人开源整理的 Agent Skills 合集，遵循 `SKILL.md` 规范，适用于 **Codex**、**Antigravity** 及其他支持 Agent Skills 的 AI 编程助手；同时为不支持 Skill 自动加载的普通 AI 对话产品（如 ChatGPT、Claude、DeepSeek、豆包、通义等）提供可直接粘贴的通用提示词。

### 包含的 Skills

| Skill 名称 | 说明 | 详细文档 |
| --- | --- | --- |
| `antigravity-login-troubleshooting` | 诊断 macOS / Windows / Remote SSH 上 Google Antigravity 的登录失败、地区资格限制、代理配置、OAuth 超时与模型加载异常问题。 | [中文详情与排障说明](skills/antigravity-login-troubleshooting/README.md) · [SKILL.md](skills/antigravity-login-troubleshooting/SKILL.md) · [通用对话提示词](skills/antigravity-login-troubleshooting/PORTABLE_PROMPT.md) |

### 快速安装

```bash
git clone https://github.com/Derrick077/agent-skills.git
```

- **Codex**：复制到 `~/.codex/skills/`
  ```bash
  mkdir -p ~/.codex/skills
  cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.codex/skills/
  ```
- **Antigravity**：复制到全局 `~/.gemini/config/skills/` 或项目目录 `.agents/skills/`
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.gemini/config/skills/
  ```
- **普通 AI 对话工具**：直接打开对应 skill 下的 `PORTABLE_PROMPT.md`，完整复制内容发给 AI 即可。

### ⚠️ 免责声明

- **按原样提供**：本仓库中的所有 Skills、脚本与提示词仅用于个人学习、开发辅助与合法的故障排查，按“现状（AS IS）”提供，不对准确性、可用性或特定用途作出任何明示或暗示的担保。
- **操作风险自担**：AI Agent 可能会根据 Skill 建议执行终端命令或调整本地配置（如环境变量、代理设置、启动项等）。请在执行或授权任何修改前**自行审查具体指令内容并做好重要数据备份**；因使用或误用本仓库内容导致的系统故障、网络异常、数据丢失或账号问题，作者均不承担任何责任。
- **合规与防篡改**：严禁将本仓库内容用于任何未授权访问、网络攻击、绕过服务商安全或地区限制等违法违规用途。请仅从官方仓库（`https://github.com/Derrick077/agent-skills`）获取文件；使用前建议通读 `SKILL.md` 及相关脚本，避免运行来历不明的第三方修改版本。
- **非官方声明**：本仓库与 OpenAI、Google（Antigravity）或任何提及的软件厂商均无隶属或官方合作关系。

### 许可证

[MIT License](LICENSE)

---

## English

A collection of reusable Agent Skills following the `SKILL.md` specification for **Codex**, **Antigravity**, and other compatible AI coding agents — plus portable prompts for general chat assistants that do not load skill folders natively.

### Included Skills

| Skill | Description | Docs |
| --- | --- | --- |
| `antigravity-login-troubleshooting` | Diagnose Google Antigravity sign-in, location-eligibility, proxy, OAuth, and model-loading errors on macOS, Windows, or Remote SSH. | [Detailed Guide (ZH)](skills/antigravity-login-troubleshooting/README.md) · [SKILL.md](skills/antigravity-login-troubleshooting/SKILL.md) · [Portable Prompt (ZH)](skills/antigravity-login-troubleshooting/PORTABLE_PROMPT.md) |

### Quick Install

```bash
git clone https://github.com/Derrick077/agent-skills.git
```

- **Codex**: Copy to `~/.codex/skills/`
  ```bash
  mkdir -p ~/.codex/skills
  cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.codex/skills/
  ```
- **Antigravity**: Copy to `~/.gemini/config/skills/` (global) or `.agents/skills/` (workspace)
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.gemini/config/skills/
  ```
- **General AI Chat**: Copy the contents of `PORTABLE_PROMPT.md` inside a skill folder directly into your conversation.

### ⚠️ Disclaimer

- **Provided "As Is"**: All skills, scripts, and prompts in this repository are provided for personal learning, development assistance, and authorized troubleshooting on an "AS IS" basis without warranties of any kind, express or implied.
- **User Responsibility**: AI agents following a skill may propose shell commands or local configuration changes (such as environment variables, proxy settings, or launch items). You are solely responsible for **reviewing commands before approval and backing up important data**. The author assumes no liability for system issues, network disruptions, data loss, or account issues resulting from the use or misuse of this repository.
- **Acceptable Use & Integrity**: This repository must not be used for unauthorized access, cyberattacks, circumventing service-provider security/regional restrictions, or any unlawful activity. Obtain files only from the official repository (`https://github.com/Derrick077/agent-skills`), and review `SKILL.md` and related scripts before use to avoid tampered third-party forks.
- **No Affiliation**: This project is independent and is not affiliated with or endorsed by OpenAI, Google (Antigravity), or any third-party vendor mentioned.

### License

[MIT License](LICENSE)
