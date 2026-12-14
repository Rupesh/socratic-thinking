# Socratic Thinking

A portable agent skill for practising critical thinking in Claude Code, GitHub Copilot, Cursor, and Codex. It asks one question at a time, helps you test assumptions and revise claims, and uses a fresh case to check whether your reasoning transfers.

## Installation

### Modular skill

The installable folder is [`skills/socratic-thinking/`](skills/socratic-thinking/). It contains `SKILL.md` and the references it uses in a session.

From your target project's root, clone this repository with a GitHub account that has access. Then copy the full skill folder to one destination. These shell commands are for Git Bash on Windows, macOS, or Linux.

```sh
git clone https://github.com/Rupesh/socratic-thinking.git socratic-thinking-source

destination=.claude/skills     # Claude Code
# destination=.github/skills  # GitHub Copilot
# destination=.cursor/skills  # Cursor
# destination=.agents/skills  # Codex

if [ -e "$destination/socratic-thinking" ]; then
  printf '%s\n' "Skill already exists at $destination/socratic-thinking. Review it before updating."
else
  mkdir -p "$destination"
  cp -R socratic-thinking-source/skills/socratic-thinking "$destination/"
fi
```

Open the target project in your agent and try a prompt from the table below. See the installation guidance for [Claude Code](https://code.claude.com/docs/en/skills), [GitHub Copilot](https://docs.github.com/en/copilot/reference/customization-cheat-sheet), [Cursor](https://prod.cursor.com/changelog/2-4), and [Codex](https://learn.chatgpt.com/docs/build-skills).

### Single-file edition

Copy [`dist/socratic-thinking-single-file.md`](dist/socratic-thinking-single-file.md) into the instructions area of a client that accepts a system prompt or custom instructions. If the client supports instruction files, you can supply the Markdown file there instead. It contains the rubric and other runtime references inline. If a single-file loader requires the name `SKILL.md`, put a copy under `socratic-thinking/SKILL.md` in that loader’s skill directory. Check the instructions size limit in your client.

## Example prompts

| Mode | Prompt |
| --- | --- |
| **Coach** | “Use the Socratic Thinking skill. Coach me on whether higher scores among learning app users justify buying the app. Ask one question at a time.” |
| **Interview** | “Use Socratic Thinking to run a mock design review for my proposal to extend library hours. Then tell me how my reasoning came across.” |
| **Grill** | “Grill me on why homework should be optional. I’m at Advanced level and consent to Firm intensity.” |
| **Assess** | “Assess my critical thinking with a short case. Ask one question at a time, then score my reasoning using the rubric.” |

You can ask for **show progress**, **review a past skill**, or **save state**. To continue from a saved checkpoint, paste it after **resume from:**.

## Coach excerpt

| Turn | Coach | Learner |
| --- | --- | --- |
| Initial position | App users scored higher. What would you conclude? | The app worked. |
| H1 rephrase | What does the score difference tell you about whether the app helped? | I’m still stuck. |
| H2 focus | Focus on who chose to use the app. What might that choice tell you? | The students who chose it might be more motivated. I’d compare groups assigned by lottery. |
| Fresh case, H0 | Staff who volunteered for training finished tasks faster than staff who didn’t. How would you evaluate the training? | The volunteers might already be quicker. I’d assign training at random and compare each group’s improvement. |

The learner used a hint in the app case and applied the reasoning independently in the training case. The Coach can now ask for reflection. See the [sample Thinking Report](examples/sample-report.md) for the evidence and confidence ratings in a completed Assess session.

## Compatibility smoke test

| Client | Model | Skill discovery | Reference loading | Tutoring and scoring |
| --- | --- | --- | --- | --- |
| Claude Code 2.1.346 | No model call | Not verified | Not run | Blocked at login |
| GitHub Copilot CLI 1.0.125 | No model call | Passed on the former layout | Not run | Blocked at login |
| ChatGPT Coach session | Build not recorded | N/A | N/A | Partial. Independent transfer and scoring were observed in a different case. |
| Independent instruction replay | Build not recorded | N/A | N/A | All five behavior paths passed on the proposed edition. |
| Gemini / Gems | Not run | N/A for single-file use | N/A for single-file use | Not run |
| Cursor | Not run | Not run | Not run | Not run |

Live-client observations were recorded on 14 December 2026, before the packaging changes. The independent replay checked the proposed instructions separately. See the [five-prompt test sheet](tests/compatibility-test-sheet.md) for revisions, fixtures, pass criteria, and model-level results. Repository checks validate packaging and generated output.

## Build and license

After editing the modular skill, run `node scripts/build-single-file.mjs` to regenerate the single-file edition and bundled license notice. Run `node scripts/build-single-file.mjs --check` to detect drift. See the [changelog](CHANGELOG.md).

Released under the [MIT License](LICENSE). The installable skill includes a [copy of the license notice](skills/socratic-thinking/references/license.md).
