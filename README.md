# PDE流体方向的论文语言修改

A standalone Codex skill for editing papers on partial differential equations and fluid mechanics. It helps polish technical prose, shorten abstracts, and organize introductions while preserving the model, hypotheses, results, and notation. Use it with a pasted passage or LaTeX source. All editing instructions live in `SKILL.md` and require no additional scripts or services.

If this skill helped you revise a paper, a ⭐ on GitHub is welcome.

## Install in Codex

**From GitHub.** Copy the URL of this repository's [`pde-fluid-paper-editing`](./pde-fluid-paper-editing/) folder. In Codex, select `$skill-installer` and ask it to install the skill from that folder URL.

**From a download.** Extract the archive and copy the inner `pde-fluid-paper-editing` folder to `~/.agents/skills/` for your own Codex sessions, or to `.agents/skills/` at your manuscript repository root for project use. The installed folder should contain `SKILL.md` directly. Start a new session if needed, and restart Codex if the skill still does not appear. [Codex skill setup and discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Use

Select `$pde-fluid-paper-editing`, then paste a passage or point to your manuscript. Tell Codex the level of editing you want and share any relevant journal requirements or style sample.

```text
$pde-fluid-paper-editing Shorten this abstract and preserve the assumptions for the global existence result.
$pde-fluid-paper-editing Revise the introduction so the boundary conditions and main stability result are easy to locate.
$pde-fluid-paper-editing Polish this energy estimate in proof.tex. Keep the equations and labels as written.
```

## 中文快速开始

把下载包内的 `pde-fluid-paper-editing` 文件夹放入 `~/.agents/skills/`，或者在 Codex 里用 `$skill-installer` 安装 GitHub 仓库中同名文件夹的链接。然后调用 `$pde-fluid-paper-editing`，贴上要改的文字，或指定稿件文件。

如果这个 skill 帮你改好了论文中的一段英文，欢迎给仓库点个 ⭐。

```text
$pde-fluid-paper-editing 帮我压缩这段英文摘要，保留结论成立的关键假设。只返回修改后的摘要。
```
