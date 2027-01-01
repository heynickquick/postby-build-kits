# Steps

Steps marked (ours) are our additions, not from the post.

## Shared setup
1. Fill in `templates/config-template.md` (ours).
2. Create one folder per workflow: `editor/`, `ideas/`, `thumbnails/`. He describes three separate systems.
3. For each workflow, describe what you want to Claude Code (Prompt 1).
4. Have Claude Code research the best tools (Prompt 2).
5. Pick a plan. Check expected API costs and data access before approving (cost check is ours).
6. Let Claude Code build it.

## Workflow 1: video editor
7. Record a talking head.
8. Build the chain: cut silences and verbal mistakes, audio enhancement, color grading, intro animation, export (Prompt 3).
9. Test on a short clip first, keeping the original file untouched (ours).
10. Watch the full export and note bad cuts (ours).

## Workflow 2: idea finder
11. List channels in niches adjacent to yours.
12. Build the scraper and score each video against its own channel's average (Prompt 4). A views-divided-by-average ratio is our suggested formula. He does not give one.
13. Write the best ones to a Google Sheet: thumbnail, title, three alternative titles.
14. Spot check a few scores by hand (ours).

## Workflow 3: thumbnail generator
15. Collect photos of yourself at many face angles (ours, needed for the matching step).
16. Build the flow: detect the reference face angle, pick your closest photo, generate three variations (Prompt 5).
17. Review all three and choose or reject (ours).
