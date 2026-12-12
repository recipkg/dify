# Dify 重建配方

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1438027917.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872258386&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

![Dify 上游项目介绍图，来自固定版本的官方 README](https://raw.githubusercontent.com/langgenius/dify/50abea97062110044f15d0e03ccecadd9ccc87ca/images/GitHub_README_if.png)

这份 Recipkg 配方以 Dify `1.18.0` 为目标，记录自托管 AI 应用平台的产品边界、架构与本次已核实的版本合同。归档和递归依赖检查已通过；它仍处于**提取中**，尚未启动 Dify、运行上游测试或验证独立重建。

| 来源版本 | 上游提交 | 当前范围 | 许可 |
| --- | --- | --- | --- |
| 1.18.0 | [固定提交](https://github.com/langgenius/dify/tree/50abea97062110044f15d0e03ccecadd9ccc87ca) | 自托管 Community Edition | Dify Open Source License；含额外条件 |

> 上游许可证对多租户部署和前端标识有额外条款。使用前请读完固定版本的 [`LICENSE`](https://github.com/langgenius/dify/blob/50abea97062110044f15d0e03ccecadd9ccc87ca/LICENSE)。本仓库不附带上游代码或图片文件。

## 架构概览

```mermaid
flowchart LR
    U[工作区成员 / 应用终端用户] --> W[Web 控制台]
    W --> A[Flask API 与 WebSocket API]
    A --> G[工作流与 Agent 执行]
    A --> Q[Redis 队列]
    Q --> C[Celery Worker 与 Scheduler]
    G --> P[模型、工具与插件]
    C --> P
    A --> DB[(PostgreSQL 或 MySQL)]
    A --> S[文件与向量存储]
    A --> PD[Plugin Daemon]
    G --> SB[Agent Backend / Sandbox]
    A -. 可选 .-> K[KnowledgeFS 与独立数据库]
    CLI[difyctl 与 difyctl Skill] --> A
```

该图用于说明配方范围，不能代替版本部署合同。Dify 1.18.0 要求 API、Worker、Agent Backend 和 Agent Runtime 共同升级；KnowledgeFS 是单独启用的可选服务。完整证据和边界见[来源记录](SOURCES.md)与[覆盖状态](COVERAGE.md)。

## 产品范围

| 表面 | 配方要记录的行为 |
| --- | --- |
| Studio | 工作区、应用配置、Workflow/Chatflow/Agent 编辑、调试、发布、版本和运行记录。 |
| 执行 | 图节点、状态、分支、流式事件、错误、取消，以及嵌套 Workflow Tool 的子图。 |
| Knowledge 与 RAG | 文档导入、处理和检索；Classic Knowledge 与可选 Agent Knowledge Base 分开处理。 |
| 工具与 Agent | 模型、插件、Tools、Skills、Agent 路由和沙箱边界。 |
| API 与 CLI | 按应用模式提供的 API；通过服务端操作目录发现命令的 `difyctl`。 |
| 自托管部署 | API、WebSocket、Worker、Scheduler、数据库、Redis、沙箱、Plugin Daemon 及可选 KnowledgeFS。 |

## 配方文件

- [RECIPE.md](RECIPE.md)：固定来源、递归依赖和许可范围。
- [BUILD_PROMPT.md](BUILD_PROMPT.md)：重建目标、版本行为和架构边界。
- [ACCEPTANCE.md](ACCEPTANCE.md)：需要执行的行为、权限、升级、界面与 CLI 验收。
- [COVERAGE.md](COVERAGE.md)：已读来源与尚未实测的范围。
- [SOURCES.md](SOURCES.md)：固定提交、文件证据、许可证和依赖检查。

## 使用

```sh
recipkg pack . -o dify-0.1.0.recipe.tar.gz
recipkg check dify-0.1.0.recipe.tar.gz
recipkg build dify-0.1.0.recipe.tar.gz
```

打包会递归收集 `software-quality` 和设计方向配方。检查与构建只验证归档和提示词材料；它们不代表 Dify 已启动或重建通过。
