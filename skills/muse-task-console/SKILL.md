# 用 Muse 搭建 Muse 任务总控台 — Muse Task Console

Build and maintain a 9:16 mobile-first task console (Space) for a user who
runs many projects with Muse: cloud-computer metrics, quotas, background
jobs, active/completed projects with a two-step close button, and a chat
overview — one screen, updated every minute without flashing.

建造并维护一个 9:16 手机竖版任务总控台：云电脑指标、额度、后台任务、
进行中/已完结项目（两步关闭按钮）、聊天总览，一屏看完，每分钟静默更新不闪。

## When to use this skill

- The user asks for a dashboard/console/overview of all their projects,
  background jobs, quotas, or cloud-computer status.
- The user wants to see which projects are still running and close the ones
  they no longer want, to keep the cloud computer clean.
- The user asks to update, compress, desensitize, or share an existing
  task console.

Do NOT use this skill for a single project's status page, a generic analytics
dashboard with no project/job data, or public sharing of the live console
(it is a fullstack app with a database and has no public link — offer a
static snapshot or image/PDF export instead).

## Build procedure

1. **Inventory first.** Collect the real data before designing: tracked
   projects (active/completed, one-line status each), scheduled jobs
   (schedule + runs/day), chats (main + side, pinned first, one-line topic),
   disk usage and largest folders, quota figures. Never invent numbers;
   for a quota with no official counter, display the published rule.
2. **Create the Space** as a fullstack web artifact, 9:16, dark monitoring
   style, layout top to bottom:
   title line (with current model name, same line) → quota gauges ×3 →
   metric cards ×6 (CPU/memory/load/disk/network/job count) →
   utilization curve → background-job fan chart + disk-hog bars →
   job detail list → active projects → completed projects → chat overview.
3. **Project cards are two lines**: line 1 name + "has background job" tag
   (+ "needs decision" badge), line 2 one-line status + small Close button.
4. **Close is two-step**: the page records a close request (confirm + undo);
   the agent actually stops the tracked item and its jobs, then syncs back.
   The page alone never deletes or stops anything.
5. **Minute sampler**: schedule a per-minute job that measures
   CPU/memory/load and writes a snapshot through the app's declared action;
   quota refreshes about every 10 minutes. The page patches numbers, bars,
   and the newest curve point in place — no loading state, no full
   re-render, no scroll jump, header/avatar never reload.
6. **Daily full sync** each morning for projects/jobs/chats, plus a manual
   refresh button labeled with the update cadence.
7. **Iterate density with the user**: same layout, less air. Compress curve
   height, card height, and merge chart rows in rounds; show each round.

## Cost honesty

A per-minute sampler is itself a top background consumer and will dominate
the fan chart. Say so when proposing it. If another job already runs every
minute, suggest lowering that one at the same time — one in, one out.
Only change schedules with the user's explicit approval.

## Desensitization (recording / sharing)

- For video recording, rename sensitive display text only, keep an
  original-name mapping, restore original names afterwards. Data never changes.
- Before any public release (repository, snapshot page, screenshot), scan
  every file — examples hide real content most often — for accounts,
  credentials, real project/chat/job names, local paths, and account-bound
  figures. Publish only the template/method with fictional sample data.
  Report the scan result and get the owner's go-ahead before uploading.
- The live console cannot be shared by link. Static snapshot page or
  image/PDF export are the sharing routes.

## References

- `references/design.md` — layout, data model, refresh and close-flow design.
- Repository root: `PROMPT.md` (copy-paste build prompt), `sample-data.json`
  (fictional dataset), `demo/index.html` (static demo), `PRIVACY.md`
  (desensitization checklist).
