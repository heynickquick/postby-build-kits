# Our version of their setup: three YouTube workflows with Claude Code

Based on Nick Saraev's first-person LinkedIn post, as summarized at https://postby.ai/teardowns/nick-saraev-youtube-agentic-workflows/. This is **our version of their setup**. It is not his code, prompts, or tool stack.

## What he described
Three separate systems for work he says he "used to spend hours on every week":
1. **Video editor:** takes a talking head recording, cuts silences and verbal mistakes, does audio enhancement and color grading, adds an intro animation, exports.
2. **Idea finder:** scrapes YouTube channels in adjacent niches, scores each video by how much it outperformed that channel's average, puts the best into a Google Sheet with thumbnail, title, and three alternative titles for his channel.
3. **Thumbnail generator:** works out the face angle in a reference thumbnail, finds the best matching photo of him at that angle, generates three variations.

His build method: describe what you want, have Claude Code research the best tools, pick a plan, let it build.

## Stated results (his claims)
- Video editor: "about $25 in API costs." The other two: "basically free."
- He says the promoted video was edited by the first workflow, and its idea came from the second.
- No time-saved, view, or performance figures are stated.

## What we added
The post does not name tools (beyond Claude Code and Google Sheets), settings, or thresholds. The prompts, config fields, review gates, and test steps in this kit are our suggestions.

## How to use
1. Fill in `templates/config-template.md`.
2. Put `AGENT.md` in your project folder.
3. Follow `steps.md` using `prompts.md`.
4. Check each build with `checklist.md`.
