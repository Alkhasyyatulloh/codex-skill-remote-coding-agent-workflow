# Remote Coding Agent Workflow Skill for ChatGPT/Codex

A remote coding agent workflow skill for ChatGPT/Codex that runs coding agents safely from anywhere.

This remote coding agent workflow is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You want coding agents working while you are away from your desk, without losing control of the repo.

**Platform:** for ChatGPT/Codex  
**Tier:** Overpower (Overpower)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A workflow: task specs, branch rules, test gates, diff review from phone, and merge authority.

## Install

To install this remote coding agent workflow: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (repo and ci setup; tasks suitable for agents; who may merge), then ask it to run the remote coding agent workflow workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Solo dev, evening agent runs.

Output (shortened):

> Task spec template, branch rules.

See `examples.md` for three worked examples.

## Guardrails

- Agents must not handle production secrets or deploy without approval.
- Respect rate limits and repository rules; no spam PRs.

## FAQ

**Is this remote coding agent workflow official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Demo Prompt Script Builder for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-demo-prompt-script-builder)
- [Design Vocabulary Audit AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-design-vocabulary-audit)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
