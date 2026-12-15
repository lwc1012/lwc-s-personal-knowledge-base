# Git 暂存后又改了文件，怎样确认下次提交的内容

## 问题和条件

[CodePilot](../../projects/coding-agent-50/STATUS.md) 在首次提交前先暂存了空的 `requirements.txt`，后来才写入依赖。同一文件既显示已添加又显示已修改。此处讨论普通 `git commit`，未使用 `-a` 或指定文件路径。

## 做法

1. 运行 `git status --short`。首列表示暂存区的变化，第二列表示工作区尚未暂存的变化。首次新增又修改时会看到 `AM`。
2. 用 `git diff -- requirements.txt` 检查工作区相对暂存区的差异。用 `git show :requirements.txt` 直接查看暂存版本，首次提交之前也适用。
3. 核对内容后运行 `git add -- requirements.txt`，再用 `git diff --cached --stat` 检查即将提交的变更。提交前确认没有误收虚拟环境或密钥。
4. 提交后用 `git show HEAD:requirements.txt` 复核，检查 `git status --short` 是否还有未处理变更。

## 验证及限制

当时工作区新增 23 行，暂存区仍是空文件。重新暂存后，应用本地初始化提交 `6bd13a3` 中的 `requirements.txt` 实际有 23 行。该提交属于独立应用仓库，知识库无法解析其提交号。行数只用于这次对照，不能证明所有依赖均已使用，也不能证明跨平台可安装。
