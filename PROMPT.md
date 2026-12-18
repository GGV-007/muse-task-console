# Build prompt / 建造提示词

Copy everything in the block below into your Muse main chat. Replace the
bracketed parts with your own preferences, or delete them to accept defaults.

把下面框里的内容整段复制到你的 Muse 主聊天。方括号部分换成你自己的偏好，
删掉则用默认。

```text
用 Muse 帮我搭建一个 Muse 任务总控台 Space，9:16 手机竖版、深色监控风，格局从上到下：

1. 标题行：「云电脑运行看板」+ 当前运行模型名，挤在同一行，不加行。
2. 额度三仪表：周额度、总额度（有进度条和重置时间）、视频额度。
   视频额度如果取不到官方实时余量，就如实写规则口径，不要编数字。
3. 六张指标卡：CPU、内存、负载、硬盘、线路、后台任务数，高度压紧。
4. 利用率曲线：后台每分钟采样 CPU/内存/负载写进看板，曲线是真时序；
   页面每分钟原地静默更新，只换数字和曲线新点，不整页闪、不跳滚动位置。
   按钮写「一分钟更新一次」。
5. 后台任务动态扇形图（按每日运行次数占比）+ 占盘大户条形图，
   并排或紧凑堆叠，不各占一整行浪费空间。
6. 后台任务明细列表。
7. 进行中项目：两行卡，第一行项目名 +「挂后台任务」标签，
   第二行一句话状态 + 小号「关闭」按钮；等我拍板的项目带徽标。
8. 已完结项目：同样两行卡，紧凑排。
9. 聊天总览：主聊天 + 全部旁聊，置顶排最前带徽标，
   每个旁聊一句话说清在聊什么。

关闭按钮两步走：页面里点关闭只记「已申请关闭」（二次确认、可撤销），
真正关停项目和它的定时任务由你执行，执行完回写页面。不要在页面里直接删东西。

数据每天早上全量刷新一次（项目、任务、聊天清单），指标每分钟采样。
[可选：页眉页脚套我自己的品牌模板图，头像居中站在标题顶条上，动画轮换。]
[可选：录视频前先临时脱敏——敏感词只改页面显示、原名留映射，录完恢复。]

建好后把链接发我，我逐块看密度和格局，再继续迭代压缩。
```

## Iteration notes / 迭代经验

- Compress in rounds: curve height, card height, then merge chart rows.
  Keep the layout order fixed while shrinking — "same layout, less air".
- 分轮压缩：先曲线高度、再卡片高度、再合并图表行；格局顺序不变，只去空气。
- A per-minute sampler is itself a top background consumer. If another job
  already runs every minute, consider lowering that one at the same time —
  one in, one out.
- 每分钟采样本身就是后台大户；已有每分钟任务时，考虑同时把那个降频，一进一出。
- For quotas without an official counter, display the published rule.
  Never fabricate a remaining balance.
- 没有官方计数器的额度就显示规则口径，绝不编余量。
