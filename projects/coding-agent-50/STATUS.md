# CodePilot · 项目状态

**D01 进行中，未做整日验收。D02 未开始。** 下次学习为北京时间 2026-12-16 09:00，先从 CP-001-B 接续。每次只带一个小步骤，学习者自己写代码，核对结果后再继续。

## 目标与完成条件

按[手册](Coding-Agent-50.md)用 50 天开发 Python 代码修复助手。近期目标是能创建、查询任务，清楚区分任务状态与模型决定。两天分别按[验收标准](Coding-Agent-50.md#严格验收标准)核验证据，达到 85 分且核心行为通过才能记为合格。

## 最近更新

2026-12-16 凌晨收工 · 知识库分支 `project-coding-agent-50` · [换设备与接手说明](START.md) · [打卡页](Coding-Agent-50.html)。下文应用文件均相对[私有应用仓库 CodePilot](https://github.com/lwc1012/CodePilot) 根目录。分支 `main` 已推送并跟踪 `origin/main`，远端提交 [85cd73d](https://github.com/lwc1012/CodePilot/commit/85cd73dabbc0fe42847770d86e21e700ac4b6ae8) 包含 [app/main.py](https://github.com/lwc1012/CodePilot/blob/85cd73dabbc0fe42847770d86e21e700ac4b6ae8/app/main.py)，保留初始化提交 `6bd13a3`。已用 `git ls-remote` 核对远端，工作区干净。

## 已完成与验证

- **已实现**　虚拟环境、Git 初始化、23 条依赖记录，`app/main.py` 内的三个 GET 接口和带请求模型的 `POST /runs`。已练习 Uvicorn 热重载、Swagger 与 curl。
- **已验证**　用本地 FastAPI TestClient 复查，`GET /`、`/health`、`/agent` 均为 200，`GET /abc` 为 404，`POST /agent` 为 405，允许 GET。任务请求 6 个基础用例依次为 200、422、422、200、422、422，2000 字符通过，2001 字符被拒。见[输入与输出](../../knowledge/fastapi/request-validation.md)。
- **尚未达标**　创建接口只回显 `message` 和去空白后的 `goal`，未生成 ID，未保存、执行或修复任务。此次为临时复查，尚无提交的自动化测试。

## 决定及原因

先用固定模型隔离 API、工具和真实推理，避免将回放算成模型效果。保留运费样例的预期失败，与平台测试分开统计。先核对已完成的工作，跳过重复安装。

## 阻塞与待验证

- `app/agent.py`、`tests/test_runs.py`、`tests/test_agent.py`、`examples/shop/shipping.py` 与 `test_shipping.py` 均为空。pytest 两组测试未运行，真实模型与隔离执行未验证。
- D01 两道算法题未收到结果，D01 与 D02 均未评分。下次先确认，不把无记录算成未通过。TestClient 出现依赖弃用警告，当前请求仍可执行，见笔记。

## 下一步 · 12 月 16 日合并安排（360 分钟）

1. **[D01](Coding-Agent-50.md#d01) · 100 分钟**　20 分钟读 [uuid4](https://docs.python.org/zh-cn/3.12/library/uuid.html#uuid.uuid4) 和接口测试。40 分钟在 `create_run()` 内每次生成 UUID，加响应模型、`queued`、202，验证连续同参两次 ID 不同、无效返回 422。40 分钟写运费样例和固定模型。98、99、100 三项应仅 99 失败，`ScriptedModel.next` 只提出读取 `shipping.py`，不实际执行。
2. **[D02](Coding-Agent-50.md#d02) · 120 分钟**　20 分钟学模型与判别联合。50 分钟写 Run、RunStatus、内存仓库、按 ID 查询和 404，限制终态回退。50 分钟用 `kind` 区分 ToolCall、Final、Stop，拒绝缺路径和未知类型。
3. **联调 · 30 分钟**　验证 3 个合法决定、2 个无效响应和 1 次终态回退，错误输入不得改变状态。分开跑 `python -m pytest tests -q` 与 `python -m pytest examples/shop -q`，留存两组输出。
4. **Hot 100 · 80 分钟**　先核对 D01 的 1、49，接着做 D02 的 128、283。前两题已完成则后两题各 40 分钟。四题均待做则每题限时 20 分钟，未独立解决的如实记录。
5. **最后验收 · 30 分钟**　分别核对两天证据。先问 202 被误报为修复完成，再问迟到的 running 事件覆盖终态。先独立回答再给方案与复验要求。若超时则保留实际断点，不虚报完成。

## 相关知识

[FastAPI 请求校验与路由诊断](../../knowledge/fastapi/request-validation.md) · [Git 暂存快照](../../knowledge/git/staged-snapshot.md) · [打卡记录迁移](../../knowledge/html/local-progress-transfer.md) · [协作规则](../../AGENTS.md)
