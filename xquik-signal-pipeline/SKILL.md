---
name: xquik-signal-pipeline
description: Build a repeatable X research pipeline with Xquik. Use when the user wants to analyze X posts, accounts, trends, mentions, or market signals through the Xquik REST API or MCP server, then turn those signals into a brief, report, or action plan.
---

# Xquik Signal Pipeline

Use this skill when an X research task needs live data, repeatable stages, and a clean handoff into strategy or content work. Xquik provides a public REST API, OpenAPI spec, webhooks, and MCP server for X data workflows.

Public references:

- OpenAPI: `https://xquik.com/openapi.json`
- MCP manifest: `https://xquik.com/.well-known/mcp.json`
- Docs: `https://docs.xquik.com`

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

## Step 1 - Define the research question

Ask for:

1. The account, keyword, URL, list, or trend to inspect.
2. The decision this research should support.
3. The output format: brief, opportunity list, competitor readout, content plan, or watchlist.
4. Any compliance or brand constraints.

If the user has an API key, use the Xquik API behind the existing agent or connector boundary. If not, produce the pipeline and mark the data pull as pending.

## Step 2 - Choose the smallest data pull

Map the question to the narrowest useful Xquik surface:

- Posts or search results for a keyword, campaign, topic, or URL.
- Account profile and recent activity for source credibility.
- Engagement and reply context for audience signal.
- Webhooks or monitors for follow-up tracking.

Do not request broad account access when a query, post URL, or account handle is enough.

## Step 3 - Build the pipeline

Write the work as stages:

```
STAGE 1 - Source
  Input: research question and target
  Does: pull the minimum Xquik data needed
  Output: normalized rows with URL, author, text, timestamp, and metrics

STAGE 2 - Score
  Input: normalized rows
  Does: rank by relevance, recency, engagement, and source fit
  Output: top signals with reason codes

STAGE 3 - Synthesize
  Input: top signals and original question
  Does: group themes, contradictions, and audience language
  Output: concise research brief

STAGE 4 - Act
  Input: research brief
  Does: convert findings into next actions
  Output: content ideas, outreach targets, watchlist, or decision memo
```

Keep the original question attached to every stage so the pipeline does not drift into generic social listening.

## Step 4 - Validate before acting

Before presenting recommendations:

- Separate observed data from inference.
- Keep raw post text short and source-linked.
- Flag missing data, rate limits, or stale pulls.
- Avoid claims that require private data or unsupported endpoint behavior.

## Output

Return:

1. Pipeline stages and the exact Xquik source used or planned.
2. A table of ranked signals with links and reason codes.
3. A concise synthesis.
4. Next actions and a follow-up monitoring plan.
