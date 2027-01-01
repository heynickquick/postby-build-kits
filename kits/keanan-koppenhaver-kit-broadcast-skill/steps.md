# Implementation steps

Steps marked (theirs) follow the writeup. Steps marked (ours) are our additions.

1. (ours) Copy `templates/config-template.md` and fill it in.
2. (ours) Set your key in your shell as `KIT_API_KEY`. Keep it out of prompts, skill files, and version control.
3. (theirs) In Claude Code, use the built-in `skill-creator` to define a "send a broadcast" skill. Paste prompt 1 from `prompts.md`.
4. (ours) Give the skill the rules in `AGENT.md` and your filled-in config.
5. (theirs) Have Claude read Kit's API documentation, find the endpoints, and write a Python script (prompt 2).
6. (theirs) Confirm the script takes a subject line, HTML content, and a send time, and creates a scheduled broadcast.
7. (theirs) Confirm there is a dry-run mode that does not email the list.
8. (theirs, adapted) Build in targeting. He includes only subscribers tagged `CC4M` and excludes anyone still in the welcome sequence. Use your own tag and sequence.
9. (ours) Make dry run the default, and require your explicit approval for a live run.
10. (ours) Run a dry run on a real post (prompt 3). Check subject, HTML, send time, and audience.
11. (ours) Before the first real send, run a live test against a test-only audience, then check it in Kit.
12. (ours) Schedule your first real broadcast (prompt 4) and verify it in Kit before the send time.
