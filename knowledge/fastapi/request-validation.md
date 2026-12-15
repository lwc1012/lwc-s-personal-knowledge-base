# FastAPI 如何拒绝空白任务并区分路由错误

## 问题与适用环境

只有 `goal: str` 时，空串和纯空格仍会通过。要求清除首尾空白后长度为 1 到 2000。以下示例来自本地 [CodePilot](../../projects/coding-agent-50/STATUS.md) 的 `app/main.py`，可独立重现校验阶段。Python 3.12.3、FastAPI 0.168.1、Pydantic 2.14.4、Uvicorn 0.57.0 经运行环境核对，依赖条目见应用的 `requirements.txt`。

## 做法

把通用输入规则放在请求模型中。字段类型注解给出类型信息，Pydantic 在解析请求时执行约束。仅设置 `min_length=1` 会接受一个空格。先去首尾空白，再检查长度。用户配额等外部条件另由业务服务处理。

以下代码为可回查的校验示例。成功只表示回显输入，未写入任务仓库。不要把 200 写成修复成功，也不要把尚未实现的功能写成测试结果。

```python
from typing import Annotated

from fastapi import FastAPI
from pydantic import BaseModel, StringConstraints


app = FastAPI()


class RunCreateRequest(BaseModel):
    goal: Annotated[
        str,
        StringConstraints(
            strip_whitespace=True,
            min_length=1,
            max_length=2000
        )
    ]


@app.get("/")
async def root():
    return {"message": "这是我的第一个AI Agent后端服务"}


@app.get("/health")
async def health_check():
    return {"status": "ok"}


@app.get("/agent")
async def agent_info():
    return {
        "name": "CodePilot",
        "version": "0.1.0",
        "status": "running",
        "description": "AI Coding Agent"
    }


@app.post("/runs")
async def create_run(request: RunCreateRequest):
    return {
        "message": "任务接收成功",
        "goal": request.goal
    }
```

## 怎样验证

在应用根目录运行 `python -m uvicorn app.main:app --reload`，在 `/docs` 试验。以下结果用 FastAPI TestClient 复核，输入列表示请求体里的 `goal`，最后一行例外。

| 输入 | HTTP | 观察 |
| --- | --- | --- |
| `"ok"` | 200 | 回显 ok |
| `""` | 422 | string_too_short |
| `"   "` | 422 | string_too_short |
| `"  ok  "` | 200 | 回显 ok，没有首尾空格 |
| `123` | 422 | string_type |
| 整个请求体为 `{}` | 422 | missing |

连续 2000 个字母通过，2001 个返回 422 和 `string_too_long`。排查时依次核对路径、方法、请求体。实测 GET /abc 返回 404，POST /agent 返回 405 且响应头 Allow 为 GET，POST /runs 字段校验失败返回 422。错误详情可查看 `detail` 中的 `loc` 与 `type`。

## 已知限制

当前 Starlette 1.10.0 与 HTTPX 0.29.0 组合在导入 TestClient 时产生弃用提示，复查仍可完成。替代依赖的兼容性未验证。接入任务创建后，成功请求应按新契约重新验收 202、独立 ID 和 queued，避免把上表的 200 当成长期断言。
