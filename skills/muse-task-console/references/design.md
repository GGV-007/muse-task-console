# Design / 设计说明

## Purpose

One screen that answers, at a glance: Is my cloud computer healthy? What is
eating my quota and disk? Which projects are still running, which are done,
and which ones should I close? What chats do I have open?

## Layout (9:16, top to bottom)

1. Header: brand strip (optional) + title line with the current model name.
2. Quota gauges ×3 (weekly / total / video-rule note).
3. Metric cards ×6 (CPU, memory, load, disk, network, background jobs).
4. Utilization curve (minute-sampled time series, height ≈ 1/3 of a chart).
5. Background-job fan chart + disk-hog bars (compact, side by side or stacked).
6. Background job detail list.
7. Active projects — two-line cards.
8. Completed projects — two-line cards.
9. Chat overview — pinned first.
10. Footer strip (optional).

Density rule: same layout, less air. Every block earns its height; empty
rows and oversized charts get compressed first.

## Data model

```jsonc
{
  "quota":   { "weeklyUsedPct": 0, "weeklyResetAt": "ISO-8601",
               "totalUsedPct": 0, "totalRemaining": "text",
               "videoRule": "text, rule only — no invented balance" },
  "metrics": { "cpuPct": 0, "memPct": 0, "load": 0, "diskUsedGB": 0,
               "diskTotalGB": 0, "network": "text", "jobCount": 0 },
  "series":  [ { "t": "ISO-8601", "cpuPct": 0, "memPct": 0 } ],
  "jobs":    [ { "name": "text", "schedule": "text", "runsPerDay": 0 } ],
  "diskHogs":[ { "name": "text", "sizeGB": 0, "note": "text" } ],
  "projects":[ { "name": "text", "status": "one line", "hasJob": true,
                 "needsDecision": false, "state": "active|done",
                 "closeRequested": false } ],
  "chats":   [ { "name": "text", "topic": "one line", "pinned": false } ]
}
```

See `../../../sample-data.json` for a filled fictional example.

## Refresh design

- **Minute sampler**: a scheduled job measures CPU/memory/load once a minute
  and writes a snapshot through the app's declared action. Quota refreshes
  less often (e.g. every 10 minutes).
- **Silent in-place update**: the page polls once a minute and patches only
  numbers, progress bars, and the newest curve point. No loading state, no
  full re-render, no scroll jump, header/footer/avatar never reload.
- **Daily full sync**: projects, jobs, and chat list re-sync every morning;
  a manual refresh button covers the rest.
- **Cost honesty**: the sampler is a per-minute background job and will top
  the fan chart. Surface that in the UI instead of hiding it.

## Close flow (two-step)

1. Page: Close → confirm → card shows "close requested", undo available.
   The page never deletes or stops anything by itself.
2. Agent: on next interaction (or immediately, if wired), stops the tracked
   item and its scheduled jobs, then syncs the result back to the page.

This keeps the owner in control: the page expresses intent, the agent
executes and reports.

## Sharing

A fullstack console has a database and no public link. To show it elsewhere:
build a static snapshot page, or export an image/PDF. Desensitize display
names first if recording video (display-layer rename with an original-name
mapping, restored afterwards).
