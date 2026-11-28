# Systemic Cause Analysis

A Codex skill for working through a problem that keeps coming back. Bring one concrete example. The five questions help you identify what happened, test what might be causing it, and decide how you’ll know whether a change helped.

## How it works

In this fictional service desk, the team promises a first response within one working day. The manager suspects a new intake form is behind a rise in late replies.

<details>
<summary>Watch the five questions in action (31 seconds)</summary>

![Animated walkthrough following a late ticket from diagnosis to a proposed pilot. The five steps are also explained below.](docs/service-desk.gif)

[Open the animation on its own](docs/service-desk.gif?raw=1)

</details>

| Question | How the service desk would answer it |
| --- | --- |
| **1. What is the diagnosis?** Describe the gap and who feels it. | People asking for help waited over a working day for a first reply on 24 of 100 requests in June, up from 6 of 100 in May. |
| **2. What is the driving force?** Explain how the delay could arise and what evidence would distinguish the causes. | A ticket arriving just after the 4 pm assignment round could sit overnight. The new form could also create rework. Compare arrival, assignment, and first-response times for both late and on-time tickets, and check which needed clarification. |
| **3. How did we get here?** Reconstruct what changed and, where known, why it made sense at the time. | On June 1 the desk introduced the form and moved from two assignment rounds a day to one. Either change could explain the timing of the increase. |
| **4. What are the options?** Tie each remedy to the condition it would change. | If tickets spend too long unassigned, pilot a morning round. If one form field repeatedly triggers clarification, revise that field. A reminder can clear today’s queue while leaving tomorrow’s wait intact. |
| **5. What needs to be done?** Specify the action, how to verify it, and how to judge the outcome. | To pilot a morning round, keep the form fixed. Verify that the round runs and reaches tickets left overnight. Then count late first replies per 100 comparable requests. A proposed recovery target is 6 or fewer late replies in the next 100. |

If a comparison is missing, Codex can identify what to measure next. Here, a shorter assignment wait would show that the morning round changed the handoff. The first-response rate would tell the team whether customers benefited.

## Install in Codex

Paste this prompt into a Codex chat.

```text
$skill-installer Install the skill from https://github.com/leonardwongly/systemic-cause-analysis
using the repository root (.) as the skill path and systemic-cause-analysis as its name.
```

<details>
<summary>Install from a macOS or Linux terminal</summary>

With Codex and Python 3 installed, run the bundled installer.

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo leonardwongly/systemic-cause-analysis \
  --path . \
  --name systemic-cause-analysis
```

The default destination is `~/.codex/skills/systemic-cause-analysis`. If you use a custom `CODEX_HOME`, the installer uses its `skills` directory.

</details>

## Use it

After installation, start a new Codex chat and type `$systemic-cause-analysis` followed by your question. Include what you expected, what you observed, and any change or previous fix that might matter. Partial evidence is enough to start.

```text
$systemic-cause-analysis Our support backlog returns every Monday. Clearing it on
Friday helps for a few days. What evidence would distinguish weekend demand from
a Monday handoff delay, and how would we check whether the fix lasts?
```

You can also ask for one part of the analysis. For instance, “Focus on the options. What would we do differently depending on where the wait occurs?”

The full workflow is in [SKILL.md](SKILL.md). This project uses the [MIT License](LICENSE).
