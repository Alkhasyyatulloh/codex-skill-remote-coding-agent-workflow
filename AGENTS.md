# Remote Coding Agent Workflow Skill for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

A remote coding agent workflow skill for ChatGPT/Codex that runs coding agents safely from anywhere.

Use it when: You want coding agents working while you are away from your desk, without losing control of the repo.

It produces: A workflow: task specs, branch rules, test gates, diff review from phone, and merge authority.

## Agent instructions

When a request matches this skill, follow the Remote Coding Agent Workflow Skill for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Repo and CI setup
- Tasks suitable for agents
- Who may merge

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Spec before delegation

Small, verifiable tasks with acceptance tests written first.

### 2. Branch isolation

One branch per task; agents never push to main.

### 3. Tests as the gate

CI must pass before human review; failing tests return to the agent.

### 4. Reviewable diffs

Size limits, summary format, screenshots for UI changes.

### 5. Merge authority

Human merges; agent merges only pre-approved trivial categories, if ever.

## Output format

A workflow: task specs, branch rules, test gates, diff review from phone, and merge authority.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A workflow: task specs, branch rules, test gates, diff review from phone, and merge authority.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Agents must not handle production secrets or deploy without approval.
- Respect rate limits and repository rules; no spam PRs.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Overpower (Overpower) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
