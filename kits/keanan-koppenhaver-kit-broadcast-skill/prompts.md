# Prompts

These prompts are our wording, not his. Replace text in [brackets].

## 1. Define the skill
```
Use skill-creator to help me build a "send a broadcast" skill for Kit.
When I publish a post, the skill should draft the email and create a scheduled broadcast in Kit.
Ask me what you need to know before writing any files.
My settings are in [path to filled-in config]. Follow the rules in [path to AGENT.md].
```

## 2. Write the script
```
Read Kit's current API documentation and find the endpoints needed to create a scheduled broadcast.
Write a Python script for this skill that:
- takes a subject line, HTML content, and a send time
- reads the API key from the KIT_API_KEY environment variable and never prints it
- targets only subscribers with the tag in my config
- excludes subscribers still in my welcome sequence
- runs in dry-run mode by default and creates a real broadcast only with an explicit live flag
- stops with an error if the tag or exclusion cannot be applied
Tell me which endpoints you used and anything you could not confirm in the documentation.
Do not make any live request yet.
```

## 3. Dry run
```
Draft a broadcast for [post URL or file path] to send at [date, time, time zone].
Run the script in dry-run mode only.
Show me the subject, the HTML, the send time, the included audience, the excluded audience,
and the request that would be sent, with the API key hidden.
```

## 4. Schedule
```
I reviewed the dry run. I approve a live run with exactly that subject, HTML, send time, and audience.
Create the scheduled broadcast once. Report Kit's response.
If the result is unclear, check Kit for an existing broadcast before trying again.
```

## 5. Revise the draft
```
Revise the email using this feedback: [feedback].
Match the voice of this sample I wrote: [paste sample].
Do not add claims that are not in the post. Run a new dry run.
```
