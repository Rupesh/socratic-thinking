# Socratic Thinking

A Codex skill for practising critical thinking. It asks one question at a time, helps you test assumptions and revise claims, and uses a fresh case to check whether your reasoning transfers.

## Installation

Clone this repository with a GitHub account that has access:

```sh
git clone https://github.com/Rupesh/socratic-thinking.git
```

Create a `socratic-thinking` folder under your Codex user `skills` folder. Copy `SKILL.md` and the entire `references/` folder from the clone into it. Keep them side by side so the skill can find its rubric, examples, and report template.

| Platform | Default installation folder |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\skills\socratic-thinking` |
| macOS or Linux | `~/.codex/skills/socratic-thinking` |

If you set `CODEX_HOME`, use its `skills/socratic-thinking` folder. Open a new Codex chat and start with one of the prompts below.

## Example prompts

| Mode | Prompt |
| --- | --- |
| **Coach** | “Use `$socratic-thinking` in Coach mode. Help me test whether higher scores among learning app users justify buying the app. Ask one question at a time.” |
| **Interview** | “Use `$socratic-thinking` in Interview mode. Run a mock design review for my proposal to extend library hours, then tell me how my reasoning came across.” |
| **Grill** | “Use `$socratic-thinking` in Grill mode. I’m at Advanced level and consent to Firm intensity. Challenge my case for making homework optional.” |
| **Assess** | “Use `$socratic-thinking` in Assess mode. Give me a critical-thinking case, then score my reasoning using the rubric.” |

You can also ask to **show progress**, **review a past skill**, or **save state**. To continue from a saved checkpoint, paste it after **resume from:**.

## Sample report

The [sample Thinking Report](references/sample-report.md) shows how scores, learner quotes, confidence ratings, and next practice steps appear. Assess mode includes a report. In the other modes, ask for scoring if you want it.
