# Agent Skills

[中文](#中文) | [English](#english)

---

## 中文

个人整理的 Agent Skills 合集，适用于 Codex、Antigravity 以及其他支持 `SKILL.md` 规范的 AI 编程助手。

### 包含的 Skills

| Skill 名称 | 说明 | 路径 |
| --- | --- | --- |
| `antigravity-login-troubleshooting` | 诊断 macOS / Windows 上 Google Antigravity 的登录失败、地区资格限制、代理配置、OAuth 超时与模型加载异常问题。 | [`skills/antigravity-login-troubleshooting`](skills/antigravity-login-troubleshooting/SKILL.md) |

### 使用方法

克隆本仓库，并将 `skills/` 下需要的 skill 文件夹复制到对应工具的 skills 目录中：

```bash
git clone https://github.com/Derrick077/agent-skills.git

# Codex
cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.codex/skills/

# Antigravity
cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.gemini/antigravity/skills/
```

---

## English

A collection of reusable Agent Skills compatible with Codex, Antigravity, and other `SKILL.md`-based coding agents.

### Included Skills

| Skill | Description | Path |
| --- | --- | --- |
| `antigravity-login-troubleshooting` | Diagnose Google Antigravity sign-in, location-eligibility, proxy, OAuth, and model-loading errors on macOS or Windows. | [`skills/antigravity-login-troubleshooting`](skills/antigravity-login-troubleshooting/SKILL.md) |

### Usage

Clone this repository and copy any skill folder under `skills/` into your agent's skills directory:

```bash
git clone https://github.com/Derrick077/agent-skills.git

# Codex
cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.codex/skills/

# Antigravity
cp -R agent-skills/skills/antigravity-login-troubleshooting ~/.gemini/antigravity/skills/
```
