# concise-math-proofs

以教材风格撰写和重构数学证明的 agent skill：正确性优先，符号从简，指代精确，详略得当。

An agent skill for writing and refactoring mathematical proofs in textbook style. [English instructions below](#english).

当前版本 / Current version: **1.1.0** · [更新记录 / Changelog](CHANGELOG.md) · [下载 / Downloads](https://github.com/Derek-Y-JQ/concise-math-proofs/releases)

| 文件夹 / Folder | 规则语言 / Rules in | 适用的证明 / For proofs in |
|---|---|---|
| [`concise-math-proofs`](concise-math-proofs/SKILL.md) | 中文 | 中文、English |
| [`concise-math-proofs-en`](concise-math-proofs-en/SKILL.md) | English | English |

两个版本任选其一即可。Install one of the two.

## 安装

本 skill 只有 Markdown 指令，没有脚本和依赖，遵循开放的 [Agent Skills](https://agentskills.io/specification) 格式。

**Codex、Antigravity、Cursor 等**（需要 Node.js）：

```bash
npx skills add Derek-Y-JQ/concise-math-proofs --skill concise-math-proofs -g
```

`skills` 是第三方安装工具，会让你选择装到哪些 agent。去掉 `-g` 则只装到当前项目。

**手动安装**：把整个 `concise-math-proofs` 文件夹（不只是 `SKILL.md`）复制到对应目录：

| 工具 | 所有项目 | 仅当前项目 |
|---|---|---|
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

其他支持 `SKILL.md` 的工具，请查阅其文档中的 skills 目录。不支持 skill 的工具，可以把 `SKILL.md` 的正文放进它的自定义指令或规则文件。

**Claude 网页版和桌面版**：从 [Releases](https://github.com/Derek-Y-JQ/concise-math-proofs/releases) 下载 ZIP，在 Customize > Skills 中上传。

**Claude Code 插件**：

```
/plugin marketplace add Derek-Y-JQ/concise-math-proofs
/plugin install concise-math-proofs@derek-math-skills
```

## 更新

已安装的版本号写在 `SKILL.md` 开头的 `metadata.version`，与本页的当前版本对照即可。想收到新版通知，在仓库页面点 Watch > Custom > Releases。

- `npx skills` 安装：用 `npx skills check` 检查新版，用 `npx skills update` 更新
- 手动安装或上传 ZIP：下载新版，替换旧版
- Claude Code 插件：运行 `/plugin marketplace update derek-math-skills`；也可以在 `/plugin` 的 Marketplaces 中为它开启自动更新

---

## English

### Install

The skill is plain Markdown instructions with no scripts or dependencies, in the open [Agent Skills](https://agentskills.io/specification) format.

**Codex, Antigravity, Cursor, and others** (needs Node.js):

```bash
npx skills add Derek-Y-JQ/concise-math-proofs --skill concise-math-proofs-en -g
```

`skills` is a third-party installer; it asks which agents to install to. Drop `-g` to install for the current project only.

**By hand:** copy the whole `concise-math-proofs-en` folder, not just `SKILL.md`, into the right directory:

| Tool | All projects | Current project only |
|---|---|---|
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

For other tools that support `SKILL.md`, check their documentation for the skills directory. For tools without skill support, put the body of `SKILL.md` in their custom instructions or rules file.

**Claude on web and desktop:** download the ZIP from [Releases](https://github.com/Derek-Y-JQ/concise-math-proofs/releases) and upload it under Customize > Skills.

**Claude Code plugin:**

```
/plugin marketplace add Derek-Y-JQ/concise-math-proofs
/plugin install concise-math-proofs-en@derek-math-skills
```

### Update

Your installed version is `metadata.version` at the top of `SKILL.md`; compare it with the current version on this page. To be notified of new versions, choose Watch > Custom > Releases on the repository page.

- Installed with `npx skills`: run `npx skills check` to look for a new version and `npx skills update` to install it
- Installed by hand or from a ZIP: download the new version and replace the old one
- Claude Code plugin: run `/plugin marketplace update derek-math-skills`, or turn on auto-update for it under Marketplaces in `/plugin`

## License

[MIT](LICENSE)
