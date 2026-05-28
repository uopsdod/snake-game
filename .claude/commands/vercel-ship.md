---
description: Deploy to Vercel, report deploy timing from the deployment metadata, then commit local changes with a message inferred from git status.
---

Run these three steps in order. Do not skip steps; if a step fails, stop and report the failure.

## Step 1 — Deploy to Vercel (production)

Run `vercel deploy --prod --yes` from the project root via the Bash tool. Capture the **Production URL** and the **Inspect URL** printed near the end of the output.

## Step 2 — Report deploy timing

Read `.vercel/project.json` to get `orgId` (team ID) and `projectId`. Then call `mcp__claude_ai_Vercel__get_deployment` with `idOrUrl` set to the production hostname from Step 1 and `teamId` set to the `orgId`.

From the response, compute and report:
- **Queue time** = `buildingAt − createdAt` (ms → seconds, 2 decimals)
- **Build time** = `ready − buildingAt`
- **Total deploy time** = `ready − createdAt`
- Region (`regions[0]`) and final `readyState`

If `mcp__claude_ai_Vercel__get_deployment_build_logs` returns 401 / unauthorized, that is expected — fall back to the metadata-derived timing above and note that the build-logs endpoint is not accessible via this MCP integration.

## Step 3 — Git commit

Run `git status` and `git diff` (parallel) to see what changed. Infer a concise commit message from the actual changes — focus on *why* the change exists, not a file listing. Then stage the relevant files (avoid `git add -A`) and create a commit using a HEREDOC so the message is well-formed. End the commit message with the standard `Co-Authored-By` trailer.

If there is nothing to commit, say so and skip — do not create an empty commit.

## Final summary

After all three steps, print a short summary: production URL, total deploy time, and the commit SHA (or "no commit needed").
