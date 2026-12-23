# Language Editing for PDE and Fluid Mechanics Papers

A standalone Codex skill for editing papers on partial differential equations and fluid mechanics. It helps polish technical prose, shorten abstracts, and organize introductions while preserving the model, hypotheses, results, and notation. Use it with a pasted passage or LaTeX source. All editing instructions live in `SKILL.md` and require no additional scripts or services.

If you find this skill useful, please consider giving the repository a star on GitHub.

## Install in Codex

**From GitHub.** Copy the URL of this repository's [`pde-fluid-paper-editing`](./pde-fluid-paper-editing/) folder. In Codex, select `$skill-installer` and ask it to install the skill from that folder URL.

**From a download.** Download the ZIP from the [latest release](https://github.com/1965325128-wyc/pde-fluid-paper-editing/releases/latest). Extract the archive and copy the inner `pde-fluid-paper-editing` folder to `~/.agents/skills/` for your own Codex sessions, or to `.agents/skills/` at your manuscript repository root for project use. The installed folder should contain `SKILL.md` directly. Start a new session if needed, and restart Codex if the skill still does not appear. [Codex skill setup and discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Use

Select `$pde-fluid-paper-editing`, then paste a passage or point to your manuscript. Tell Codex the level of editing you want and share any relevant journal requirements or style sample.

```text
$pde-fluid-paper-editing Shorten this abstract and preserve the assumptions for the global existence result.
$pde-fluid-paper-editing Revise the introduction so the boundary conditions and main stability result are easy to locate.
$pde-fluid-paper-editing Polish this energy estimate in proof.tex. Keep the equations and labels as written.
```
