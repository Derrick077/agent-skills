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

### License

[MIT License](LICENSE)
