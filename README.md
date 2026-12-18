# 用 Muse 搭建 Muse 任务总控台 / Build a Muse Task Console with Muse

**用 Muse 搭建一个 Muse 任务总控台**：让 Muse 把它自己的运行数据做成一个
9:16 手机竖版看板，一屏看到——

- **额度数据**：周额度、总额度使用量与重置时间，视频额度规则口径
- **云电脑数据**：CPU、内存、负载、硬盘、线路、后台任务数，每分钟采样
- **利用率曲线**：每分钟采样连成的真时序
- **后台任务数据**：按每日运行次数占比的扇形图 + 任务明细，谁在吃资源一眼看清
- **占盘数据**：占盘大户条形图，清理候选一目了然
- **任务数据**：全部进行中/已完结任务两行卡，不想做的点「关闭」停掉后台
- **聊天数据**：主聊天 + 全部旁聊总览，置顶在前，每个旁聊一句话主题
- **当前运行模型**：写在标题行里

**Build a Muse task console with Muse**: Muse turns its own runtime data
into a 9:16 mobile dashboard showing quota usage, cloud-computer metrics
(CPU/memory/load/disk/network), a minute-sampled utilization curve,
background-job share and details, disk hogs, all active/completed tasks
with a two-step close button, a chat overview, and the current model name —
one screen, updated every minute without flashing.

> This repository is a **desensitized template package**: the method, a
> ready-to-paste build prompt, a fictional sample dataset, and a static demo.
> It contains no real projects, accounts, or personal data. Your own console
> is built inside your own Muse from your own data.
>
> 本仓库是**脱敏空包**：只有方法、可直接粘贴的建造提示词、虚构示例数据和
> 静态演示页，不含任何真实项目、账号或个人数据。你自己的总控台在你自己的
> Muse 里用你自己的数据建造。

## What the console shows / 总控台里有什么

- **Quota gauges** — weekly quota, total quota, and a video-generation quota
  note (shown as the published rule when no live counter exists; never invent
  a remaining number).
- **Cloud computer metrics** — CPU, memory, load, disk, network, background
  job count, sampled every minute; the page updates in place without
  flashing or losing scroll position.
- **Utilization curve** — a true time series built from the minute samples.
- **Background jobs** — a fan/donut chart by runs-per-day share, so the one
  job eating your budget is obvious at a glance, plus a detail list.
- **Disk hogs** — the largest folders as bars, so cleanup candidates stand out.
- **Projects** — active and completed, two-line cards: name + "has background
  job" tag on line one, one-line status + a small Close button on line two.
- **Chat overview** — main chat + side chats, pinned first, one line each on
  what that chat is about.

## The close button is two-step / 关闭按钮是两步的

1. Tapping Close in the page only records a *close request* (with a second
   confirmation, and it can be undone).
2. The agent then actually stops the tracked item and its scheduled jobs,
   and writes the result back to the page.

Nothing is deleted from the page alone, and nothing stops without the owner
saying so.

## Build your own / 建造你自己的

1. Open `PROMPT.md`, copy the prompt, and paste it into your Muse main chat.
2. Muse builds the console as a Space (fullstack web artifact) from your
   tracked projects, scheduled jobs, and chats.
3. Ask for the minute-level sampler if you want live metrics; note that a
   per-minute job is itself a top background consumer — consider lowering
   other frequent jobs at the same time.

## Install as a Muse skill / 装成 Muse 技能

The skill package lives in `skills/muse-task-console/` (`SKILL.md` +
`references/design.md`). To install it in your own Muse, ask Muse to save
that folder as a custom skill, or copy it into your custom-skills directory.
After that, "build me a task console" / 「帮我建个任务总控台」 triggers
the full procedure: inventory, build, minute sampler, density iteration,
and the desensitization rules for recording or sharing.

技能包在 `skills/muse-task-console/`（`SKILL.md` + `references/design.md`）。
让你的 Muse 把这个文件夹存成自定义技能，或拷进你的 custom-skills 目录，
之后说「帮我建个任务总控台」就会走完整流程：盘点、建造、每分钟采样、
密度迭代，以及录制/分享前的脱敏规矩。

## Try the static demo / 看静态演示

Open `demo/index.html` in any browser. All names and numbers in the demo are
fictional sample data (see `sample-data.json`).

## Files / 文件

| File | What it is |
|---|---|
| `skills/muse-task-console/` | Installable Muse skill package |
| `PROMPT.md` | Copy-paste prompt that builds the console in Muse |
| `docs/DESIGN.md` | Layout, data model, refresh and close-button design |
| `sample-data.json` | Fictional dataset matching the demo |
| `demo/index.html` | Self-contained static demo (no build step) |
| `PRIVACY.md` | Desensitization checklist used before publishing |
| `CHANGELOG.md` | Version history |

## Privacy / 隐私

The live console is an interactive app with its own database; it has no
public link and should not be shared as-is. To show it to someone else,
publish a static snapshot page or export an image/PDF — and desensitize
first (see `PRIVACY.md`).

## License

MIT — see `LICENSE`.
