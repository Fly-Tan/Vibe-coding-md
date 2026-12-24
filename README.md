# Vibe coding — two files

Everything needed to set up a WorkBuddy account for stage-gated web development. No other files, no installs until an agent proposes a plan.

| File | Job |
|---|---|
| `ai-skill-stack.md` | The workflow. Sections 0–21: agent bootstrap, tool allowlist, stage gate, 20 AI-design tells, stack defaults (19), `AGENTS.md` rules (20), pre-push hook (21) |
| `scraping.md` | Deep research from websites only. Research ladder, consent gate, Scrapling manual |
| `vibe-coding-stack.zip` | `ai-skill-stack.md` packaged as `vibe-coding-stack/SKILL.md` — upload this to make it auto-load |

## If you are the agent reading this

1. Read `ai-skill-stack.md` — Section 0 first, then Section 7 (the gate), then Section 12 (WorkBuddy setup).
2. Propose an install plan and **wait**. Do not install, do not write code, before the user approves.
3. The first output on a new project is a question, not a file.

## Setup, once per account

1. **Skill** — 专家·技能·连接器 → 技能 → 添加技能 → 上传技能 → `vibe-coding-stack.zip`. Then switch it on in 已安装.
2. **Standing rules** — 项目 → + 新建项目 → 指令 → paste the block in Section 20. Every task in that project inherits it.
3. **Git guard** — per repo: save Section 21's script as `.githooks/pre-push`, then `git config core.hooksPath .githooks`.
4. **Research file** — upload `scraping.md` to 资料库. Attach it with `@` → 资料库文件 only on research tasks.

Exact click path with UI labels: `ai-skill-stack.md` Section 12.
