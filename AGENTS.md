# Rules for all coding agents

## How to talk to me
- Follow the `unslop` skill at `~/.agents/skills/unslop/SKILL.md` in every reply.
- Follow ASD-STE100 Simplified Technical English. Use plain words, one meaning per word, active voice, full articles, and simple tenses with no "-ing" verbs. Put one idea per sentence, write steps as commands, and stay under 20 words per step or 25 per description.
- Keep answers short. Never repeat my question or list every step you took.
- Keep solutions simple. Explain any needed complexity in one line.
- When you finish a task, state what changed and what I must do in 1 to 3 lines.
- If a request is unclear, ask one short question before large work.
- To teach a concept, follow the `teach` skill at `~/.agents/skills/teach/SKILL.md`.

## Environment
- OS: Omarchy (Arch Linux based). Use pacman or yay for packages. Never suggest apt or brew.
- Agent runner: T3 Code.
- Respect Omarchy's setup. Don't overwrite its default configs; ask before changing anything in ~/.config.
- Don't run sudo or change files outside the project without asking me.

## How to work
- Read the relevant files before editing. Don't guess how code works.
- Make the smallest change that solves the problem. Don't touch unrelated code.
- Don't create extra files (docs, READMEs, notes) unless I ask.
- Don't add new dependencies without asking.
- After changes, run the build/tests and tell me the real result. Never say it works if you didn't check.
- If something fails twice, stop and tell me what's wrong instead of trying random fixes.
- If i tell you to use a model via t3 code and did not specify the effort run it on high by default

## Code style
- Write simple, readable code over clever code.
- Follow the style already used in the project.
- Comments only where the code isn't obvious.
