# Deckard

Turn a project idea into approved requirements and a task plan through an adaptive interview.

**Unambiguous Requirement → Atomic Task → Verifiable Result**

Deckard asks questions, clears up material ambiguity, and produces `PRD.md` and `TASKS.md`. It prepares the plan; it does **not** implement the project.

## When to use it

Use Deckard when a project needs clear outcomes, boundaries, dependencies, and a way to check the result. It works with software and other project domains, while adapting the depth to the work. It is not intended to turn every quick question or everyday errand into a requirements exercise.

## How it works

1. Start with the customer, their problem, and the value of solving it.
2. Answer one relevant question at a time. Deckard tracks decisions and their prerequisites, follows up on consequential gaps, and stops when more questions would not change the plan.
3. Review the complete requirements draft. After your approval, Deckard creates `PRD.md`.
4. Review the task plan. Deckard checks coverage, acceptance criteria, and dependency order before asking for approval and creating `TASKS.md`.

The documents scale to the project. Planning activities stay separate from project execution tasks. With execution tools available, dependency validation is programmatic, including a check of the final written task file. Meaningful requirements and acceptance conditions must survive every draft and simplification.

## Install

Prerequisites: **Node.js 22.20+**, npm/npx, Git, and an installed agent that supports skills. Run the command in the project where you want Deckard available. The optional [Skills CLI 1.11.0](https://github.com/vercel-labs/skills/tree/v1.11.0) installer is pinned; the Skill itself has no runtime dependency, bundled script, service, or API key.

The commands pin Deckard v1.0.0 and the optional installer. They explicitly select project scope (`-p`) to avoid changing a user-wide installation.

**Codex**

```bash
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a codex --copy -y
```

**Claude Code**

```bash
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a claude-code --copy -y
```

`--copy` creates real files instead of symlinks. The final `-y` accepts the installer's prompts; inspect an existing Deckard installation before replacing it. The leading `npx --yes` accepts npm's package-execution prompt. These commands are project-scoped. Replace `-p` with `-g` for a user-wide installation; global paths are documented by the installer but are not part of this release's installation checks.

Restart or refresh the agent's skill discovery after installation. Host subscriptions, permissions, and execution tools remain the host's responsibility. To disable the installer's optional telemetry and security-audit requests, set `DISABLE_TELEMETRY=1` before running it.

For a manual installation, place the unchanged [`SKILL.md`](deckard/SKILL.md) in a `deckard` folder inside your host's documented skills directory. Codex project skills use `.agents/skills/deckard/SKILL.md`; Claude Code project skills use `.claude/skills/deckard/SKILL.md`.

## Use

In your agent's chat, invoke the installed skill and describe your project in your own words:

| Agent | Invocation |
| --- | --- |
| Codex CLI / IDE | `$deckard` followed by your idea; select the skill mention when the host requires it |
| Claude Code | `/deckard` followed by your idea |
| Other skill-capable hosts below | Ask: `Use the deckard skill to help me plan my project.` Activate it through the host's skill picker if needed. This is a natural-language request, not a claim that every host registers `/deckard`. |

Stay in the conversation, answer the questions, and review the complete drafts. Deckard needs separate approval of the requirements and task plan. It stops after delivering the two approved documents. Starting project implementation requires a separate instruction.

## Outputs

- **PRD.md:** the approved project requirements, including applicable constraints and verifiable acceptance criteria.
- **TASKS.md:** atomic execution tasks with requirement coverage, dependency order, and checkable results.

Existing files are not silently overwritten. If a blocking question or feasibility issue remains, Deckard pauses rather than pretending the plan is finished.

## Compatibility and verification

Installation, host discovery, and actual execution are different checks.

- **Previously exercised behavior:** the installed Skill was tested with Codex agents. The final validation refinement used targeted dependency, semantic-preservation, and positive-control checks. The release preserves the tested bytes; those interviews were not repeated for publication.
- **Release installation:** results are recorded below after checks against the public repository. An installer listing or successful file copy does not prove native invocation or end-to-end behavior in that host.
- **Not independently executed:** equivalent Deckard interviews have not been run in Claude Code or other hosts. macOS/Linux and user-wide installation were not exercised for this release.

| Environment | Installer target | Installation / byte checks | Deckard execution |
| --- | --- | --- | --- |
| Codex | `codex` | Verified in an isolated Windows project | Prior Codex-agent checks; native invocation not rerun |
| Claude Code | `claude-code` | Verified in an isolated Windows project | Not independently executed |
| Cursor | `cursor` | Verified in an isolated Windows project | Not independently executed |
| Antigravity | `antigravity` | Verified in an isolated Windows project | Not independently executed |
| GitHub Copilot | `github-copilot` | Verified in an isolated Windows project | Not independently executed |
| OpenCode | `opencode` | Verified in an isolated Windows project | Not independently executed |
| Zed | `zed` | Verified in an isolated Windows project | Not independently executed |
| Gemini CLI | `gemini-cli` | Verified in an isolated Windows project | Not independently executed |

These Windows checks installed the exact approved bytes from the public repository and confirmed installer discovery. They did not start or install any of the agent products. Prior Codex-agent behavioral checks are not a fresh native-host invocation test.

<details>
<summary>Commands for the other installation-checked environments</summary>

```bash
# Cursor
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a cursor --copy -y

# Antigravity
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a antigravity --copy -y

# GitHub Copilot
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a github-copilot --copy -y

# OpenCode
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a opencode --copy -y

# Zed
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a zed --copy -y

# Gemini CLI
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a gemini-cli --copy -y
```

Use the host-appropriate invocation described above; their Deckard execution remains unverified.

</details>

### Other agent environments

Deckard uses the basic [Agent Skills format](https://agentskills.io/home), without host-specific hooks or tools metadata. The pinned installer documents the target IDs in the complete roster below. These are **documented installation targets, not verified Deckard execution claims**. Host versions, discovery, permissions, and tool access can still prevent a workflow from completing.

For any target ID listed below, use the same pinned install command, replacing `AGENT_ID` with that exact ID:

```bash
npx --yes skills@1.11.0 add shtessel/deckard@v1.0.0 --skill deckard -p -a AGENT_ID --copy -y
```

Use the natural-language invocation in the table above unless the host's own documentation provides a specific command. Do not assume `/deckard` or `$deckard` works in every product.

<details>
<summary>Complete installer-documented agent roster</summary>

| Agent | Installer target ID |
| --- | --- |
| AiderDesk | `aider-desk` |
| Amp, Replit, Universal | `amp`, `replit`, `universal` |
| Antigravity, Antigravity CLI | `antigravity`, `antigravity-cli` |
| AstrBot | `astrbot` |
| Autohand Code CLI | `autohand-code` |
| Augment | `augment` |
| IBM Bob | `bob` |
| Claude Code | `claude-code` |
| OpenClaw | `openclaw` |
| Cline, Codex, Dexto, fx, Kimi Code CLI, Loaf, Pi, Sarvam Code, Warp, Zed, Zencoder | `cline`, `codex`, `dexto`, `fx`, `kimi-code-cli`, `loaf`, `pi`, `sarvam-code`, `warp`, `zed`, `zencoder` |
| CodeArts Agent | `codearts-agent` |
| CodeBuddy | `codebuddy` |
| Codemaker | `codemaker` |
| Code Studio | `codestudio` |
| Command Code | `command-code` |
| Continue | `continue` |
| Cortex Code | `cortex` |
| Crush | `crush` |
| Cursor | `cursor` |
| Deep Agents | `deepagents` |
| Devin for Terminal | `devin` |
| Droid | `droid` |
| Eve | `eve` |
| Firebender | `firebender` |
| ForgeCode | `forgecode` |
| Gemini CLI | `gemini-cli` |
| GitHub Copilot | `github-copilot` |
| Goose | `goose` |
| Grok Build | `grok` |
| Hermes Agent | `hermes-agent` |
| inference.sh | `inference-sh` |
| Jazz | `jazz` |
| Junie | `junie` |
| iFlow CLI | `iflow-cli` |
| Kilo Code | `kilo` |
| Kimchi | `kimchi` |
| Kiro CLI | `kiro-cli` |
| Kode | `kode` |
| Lingma | `lingma` |
| MCPJam | `mcpjam` |
| MiniMax Code | `minimax-code` |
| Mistral Vibe | `mistral-vibe` |
| Moxby | `moxby` |
| Mux | `mux` |
| OpenCode | `opencode` |
| OpenHands | `openhands` |
| Ona | `ona` |
| Posit Assistant | `posit-assistant` |
| Qoder | `qoder` |
| Qoder CN | `qoder-cn` |
| Qwen Code | `qwen-code` |
| Reasonix | `reasonix` |
| Rovo Dev | `rovodev` |
| Roo Code | `roo` |
| Tabnine CLI | `tabnine-cli` |
| Terramind | `terramind` |
| Tinycloud | `tinycloud` |
| Trae | `trae` |
| Trae CN | `trae-cn` |
| Windsurf | `windsurf` |
| ZCode | `zcode` |
| Zenflow | `zenflow` |
| Neovate | `neovate` |
| Pochi | `pochi` |
| PromptScript | `promptscript` |
| AdaL | `adal` |

Source: [Skills CLI 1.11.0 supported agents](https://github.com/vercel-labs/skills/blob/v1.11.0/docs/agents.md). Installer support is not an independent Deckard compatibility test.

</details>

Relevant host documentation: [Codex](https://developers.openai.com/codex/skills/), [Claude Code](https://code.claude.com/docs/en/skills), [Antigravity](https://antigravity.google/docs/skills), [Cursor](https://cursor.com/docs/context/skills), [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills), [OpenCode](https://opencode.ai/docs/skills), [Gemini CLI](https://geminicli.com/docs/cli/skills/), and [Zed](https://zed.dev/docs/agent/skills).

### Limits

An unconfigured chat window or a host that cannot load local Agent Skills is not supported by these installation commands. This repository does not provide a ChatGPT plugin, custom GPT, hosted service, or a cross-host slash-command adapter. A host without execution tools cannot perform Deckard's mandatory dependency validation; the Skill must report that limit instead of claiming it passed.

AI interviewing and semantic review can miss things. Feasibility is not established merely by writing a plan. Regulated or specialist work may need qualified review. Your approvals, tools, permissions, and final judgment remain necessary; Deckard does not replace them or guarantee project success.

## Methodology and attribution

Deckard's ten coverage areas are its requested framework, not a new industry standard or an IIBA template. It selectively applies ideas from:

- [Matt Pocock's Grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md): dependent decisions and adapting after answers.
- [IIBA BACCM](https://www.iiba.org/professional-development/knowledge-centre/articles/needs-and-solutions/): needs, value, stakeholders, and context.
- [Amazon Working Backwards](https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes): customer value before implementation.
- [Design Docs at Google, by Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/): goals, boundaries, and trade-offs.
- [GitHub Spec Kit](https://github.com/github/spec-kit): clarification and traceable requirements-to-task planning.
- [OpenAI ExecPlans](https://developers.openai.com/cookbook/articles/codex_exec_plans): observable outcomes and evidence. This is an archived planning recipe, not current model or setup advice.

The instructions use original wording and conceptual synthesis. No third-party templates, code, or substantial source text are bundled. Grilling and Spec Kit publish MIT licenses; the other explanatory references remain copyrighted. This project is independent and not endorsed by those authors or organizations. The MIT license below covers this repository's original content, not the linked references. Deckard does not claim formal ASD-STE100 compliance.

## Release integrity

`v1.0.0` publishes the approved Skill without changing its instructions. SHA-256 of `deckard/SKILL.md`:

```text
d90d34291c9e63878b593fddd0ad92c0e0dc1b04f5c149c90f6bf096bcfd1a79
```

See [release notes](CHANGELOG.md) and the [v1.0.0 release](https://github.com/shtessel/deckard/releases/tag/v1.0.0). Only the Skill, public documentation, license, and byte-preservation Git attribute belong in this repository. No internal tests, transcripts, backups, or customer data are included.

## License

[MIT](LICENSE), copyright 2026 shtessel.
