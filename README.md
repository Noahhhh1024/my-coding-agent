# my-coding-agent

一个基于 Pydantic AI 框架的 Coding Agent。

## 功能

- 读取文件
- 写入文件
- 执行命令
- 多轮对话，记住上下文

## 依赖

> 需要 Python 3.11 及以上

```bash
pip install "pydantic-ai>=2.62,<3"
```

## 运行

申请 API Key，以 DeepSeek 为例：[DeepSeek 开放平台](https://platform.deepseek.com/)

> 请勿将 API Key 上传至公共仓库！

```bash
export API_KEY="sk-xxxx"
python agent.py
```

## 示例

```text
编程 Agent 已启动，输入任务开始，输入 q 退出

你: 写一个 hello.py，打印 Hello World，然后运行它
AI: 已完成：

1. 写入了 `hello.py`，内容为 `print("Hello World")`。
2. 执行 `python hello.py`，输出为 `Hello World`。
```
