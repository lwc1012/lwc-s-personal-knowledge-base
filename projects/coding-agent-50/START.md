# CodePilot · 换 AI 或电脑后继续学习

把下面这段话和[当前状态](STATUS.md)交给新 AI。项目资料位于 `project-coding-agent-50` 分支。没有联网能力的 AI 可以直接读取下载的文件。

## 复制给下一位 AI

> 请接手我的 CodePilot 项目。仓库为 https://github.com/lwc1012/lwc-s-personal-knowledge-base/tree/project-coding-agent-50 。先读根目录 AGENTS.md、README.md，再读 projects/coding-agent-50/STATUS.md 和本目录的 Coding-Agent-50.md 中相关的 Dxx 小节。检查分支、实际提交和验收证据。如果资料不完整，只问影响下一步的那一项。告诉我已核实的进度、阻塞和今天的第一步，直接从未完成或待复验处继续。不要按日历推断我已完成了哪些天。
>
> 我的目标是第一段 AI Agent 应用开发实习。请按项目驱动教学，每天共 360 分钟。先给资料和阅读问题，再安排后端与 Agent 的四个实操步骤、联调自测、原计划两道 Hot 100，最后做严格验收。先让我自己写、自己排查，再给最少必要的提示。提交验收时先查证据，然后出模拟工单，追问一个条件变化，等我回答后再给解决方案、技术取舍、逐项评分、最小整改、复验步骤和 90 秒面试表述。严格执行手册的 85 分与核心行为门槛。区分脚本回放、真实模型与实际测试，禁止将模拟演练写成线上经历。
>
> 收工时按 AGENTS.md 只更新 STATUS.md 中有变化的进度，保留我的笔记，记录证据、待复验项、两题结果和下一步。实际使用并验证过的通用方法才提炼成知识笔记。无法写入时给出可保存的补丁。不要上传个人复盘原文、令牌或含隐私的日志。

## 换电脑

1. 在旧电脑打卡页点“导出进度”，把 `Coding-Agent-progress.json` 通过私人渠道带走。备份可能含复盘笔记，不放进这个公开仓库。在应用目录运行 `git status --short --branch`，单独保存未推送的修改。
2. 在新电脑下载[该分支的 ZIP](https://github.com/lwc1012/lwc-s-personal-knowledge-base/archive/refs/heads/project-coding-agent-50.zip) 并解压，或在空目录执行以下命令。

```sh
git clone --branch project-coding-agent-50 --single-branch https://github.com/lwc1012/lwc-s-personal-knowledge-base.git
cd lwc-s-personal-knowledge-base
git status --short --branch
```

3. 用浏览器打开 `projects/coding-agent-50/Coding-Agent-50.html`，点击“导入进度”，核对已完成项、笔记和两题结果。导入会覆盖当前浏览器内的记录，有旧记录请先导出。没有 JSON 时仍可依据 [STATUS.md](STATUS.md) 继续，但无法从 Git 恢复未同步的勾选和私密笔记。
4. 按状态页选择天数。“回到今天”只按北京时间定位课表。若更换工具时进度落后，先完成待复验项，再接下一课。

## 恢复应用源码

登录具有[私有应用仓库](https://github.com/lwc1012/CodePilot)读取权限的 GitHub 账号。在知识库目录之外另开终端执行以下命令，避免嵌套仓库。

```sh
git clone --branch main https://github.com/lwc1012/CodePilot.git
cd CodePilot
git log -1 --oneline
git status --short --branch
```

核对 [STATUS.md](STATUS.md) 的代码提交，按手册重建虚拟环境，在该环境下执行 `python -m pip install -r requirements.txt`。如果新 AI 无法访问私有仓库，可在本地打开克隆目录，或仅提供本次任务需要的脱敏文件。不要把令牌发给 AI。

## 每次收工

打卡页可复制验收汇报。若新 AI 没有仓库权限，把根目录的 [AGENTS.md](../../AGENTS.md)、[README.md](../../README.md)、[状态页](STATUS.md) 和[手册](Coding-Agent-50.md) 一并交给它。长文件受限时仅附手册的“严格验收标准”和目标 Dxx 章节即可。

状态页只保存公开可分享的摘要。建议用一条记录说明当天编号、代码提交或附件、运行模式、通过与失败的用例、验收结论、两题进度及下一条命令。证据只能在本地核对时标明来源，不在下一次接手时假定已经复验。只有提交并推送过的改动才会出现在另一台电脑。

## 提醒设置

原计划为北京时间 2026-12-15 至 2027-02-02，每天 09:00，共 50 次。Git 和打卡页不会创建、迁移或取消原平台的定时任务。保留原提醒时不要重复创建。若迁移到支持提醒的工具，先确认原提醒是否还在运行，再按剩余日期设置。

> 每天按北京时间从 2026-12-15 起计算计划编号，读取本分支手册对应 Dxx 的资料、分步任务、两题和模拟工单。验收放在最后，不提前展示参考解，不自动评分。如果状态页有待复验项，先指出它。计划日期结束后停止。
