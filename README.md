# Socratic Thinking

A portable agent skill for practising critical thinking in Claude Code, GitHub Copilot, and OpenAI Codex. It asks one question at a time, helps you test assumptions and revise claims, and uses a fresh case to check whether your reasoning transfers.

## Installation

Clone this repository with a GitHub account that has access:

```sh
git clone https://github.com/Rupesh/socratic-thinking.git
```

In the project where you want to use the skill, create the destination folder below for your agent. Copy `SKILL.md` and the entire `references/` folder into it so they stay side by side.

| Agent | Destination relative to your project root | Documentation |
| --- | --- | --- |
| Claude Code | `.claude/skills/socratic-thinking/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| GitHub Copilot | `.github/skills/socratic-thinking/` | [GitHub Copilot agent skills](https://docs.github.com/en/copilot/reference/customization-cheat-sheet) |
| OpenAI Codex | `.agents/skills/socratic-thinking/` | [OpenAI skill discovery](https://learn.chatgpt.com/docs/build-skills) |

Open the project in your agent and ask it to use the `socratic-thinking` skill. The prompts below work as plain-language requests.

## Example prompts

| Mode | Prompt |
| --- | --- |
| **Coach** | “Use the `socratic-thinking` skill in Coach mode. Help me test whether higher scores among learning app users justify buying the app. Ask one question at a time.” |
| **Interview** | “Use the `socratic-thinking` skill in Interview mode. Run a mock design review for my proposal to extend library hours, then tell me how my reasoning came across.” |
| **Grill** | “Use the `socratic-thinking` skill in Grill mode. I’m at Advanced level and consent to Firm intensity. Challenge my case for making homework optional.” |
| **Assess** | “Use the `socratic-thinking` skill in Assess mode. Give me a critical-thinking case, then score my reasoning using the rubric.” |

You can also ask to **show progress**, **review a past skill**, or **save state**. To continue from a saved checkpoint, paste it after **resume from:**.

## Sample report

The [sample Thinking Report](references/sample-report.md) shows how scores, learner quotes, confidence ratings, and next practice steps appear. Assess mode includes a report. In the other modes, ask for scoring if you want it.
