# Kit broadcast skill for Claude Code

**Our version of their setup.** This kit is based on a writeup about how Keanan Koppenhaver automates newsletter broadcasts with a Claude Code skill. It is not his code or his files. For what he published, see the links in `sources.md`.

## The problem
After publishing, he had to build and send a Kit broadcast each time. He describes it as a repetitive workflow with clear steps that he was doing inconsistently.

## His setup
- He used Claude Code's built-in `skill-creator` to define a "send a broadcast" skill.
- Claude read Kit's API documentation, found the endpoints, and wrote a Python script. He says he did not write any of it.
- The script takes a subject line, HTML content, and a send time, and creates a scheduled broadcast in Kit.
- A dry-run mode lets him test without emailing the list.
- Only subscribers tagged `CC4M` are targeted, excluding anyone still in the welcome sequence.
- He published the skill, script, and email template so others can adapt them. It needs a Kit API key.

No results are stated in the writeup.

## What is in this kit
| File | Use |
|---|---|
| `steps.md` | Build order |
| `prompts.md` | Prompts to paste into Claude Code |
| `AGENT.md` | Reusable agent instructions |
| `templates/config-template.md` | Your settings and email layout |
| `checklist.md` | Pre-flight and review checks |
| `sources.md` | Sources and caveats |

The prompts, agent rules, template, and safety checks are our own additions unless a file says otherwise.

## You need
- Claude Code
- A Kit account and API key, stored as `$KIT_API_KEY`
- Python, to run the script Claude writes

Start with `templates/config-template.md`, then follow `steps.md`.
