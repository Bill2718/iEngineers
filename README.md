<h1 align="center">iEngineers</h1>

<p align="center"><strong>企业 IT 交付工作台</strong></p>

<p align="center">
  <a href="#项目介绍">项目介绍</a> ·
  <a href="#功能概览">功能概览</a> ·
  <a href="#架构设计">架构设计</a> ·
  <a href="docs/examples/README.md">交付示例</a> ·
  <a href="#文档导航">文档导航</a>
</p>

## 项目介绍

iEngineers 以 **DeepSeek Harness（DSH）插件**为工作入口。业务人员先选系统，在对话里把要改的事说清楚。设计、开发、测试人员沿用同一个需求号，查看已确认的材料和各自的待办。代码合入后，系统把核验过的变化更新到知识库，供下一次提需求时参考。

**当前进度**　首阶段开发范围已定为基础用户管理、系统档案和资产引用登记。企业登录、DSH 插件和外部系统联调安排在后续试点。 [M01 开发定稿](docs/modules/m01-system-registry-design.md)

## 功能概览

| 功能模块 | 可以做什么 | 留下什么 |
|---|---|---|
| [工作台](docs/modules/workbench.md) | 先选系统，再按角色打开相应任务和会话 | 系统、需求和交付阶段的对应关系 |
| [系统知识](docs/modules/system-knowledge.md) | 用源码和测试库结构整理操作、规则、接口与来源，合入后更新 | 知识说明、生效版本和来源 |
| [需求完善](docs/modules/requirements.md) | 一次确认一道问题，回看或更改答案，预览后提交 | 需求说明、验收条件和正式需求号 |
| [方案设计](docs/modules/solution-design.md) | 说明要改哪里、影响谁、怎样验证，提交评审 | 经确认的方案和验收项对应关系 |
| [开发与评审](docs/modules/development-review.md) | 按方案开发，记录代码评审与待测版本 | 开发交接单、合并请求和检查结果 |
| [测试、合入与知识更新](docs/modules/testing-release.md) | 验收、处理缺陷、核对合入情况，查看知识更新进度 | 测试验收单、合入记录和生效知识版本 |

[Skills 接入](docs/modules/skills.md)贯穿交付过程。在 Codex 开发 iEngineers 时复用成熟的访谈、拆任务和评审方法。在 DSH 插件中按阶段使用经验证的能力，业务确认和正式记录由项目人员与服务处理。

## 架构设计

![iEngineers 总体架构。用户从 DSH 工作台进入，iEngineers 服务管理交付状态和版本，连接 GitLab、WeKnora 与 PostgreSQL。](docs/assets/architecture.svg)

DSH 提供用户界面和会话。iEngineers 服务校验权限并管理阶段交接，PostgreSQL 保存有效版本和交付记录。试点用 GitLab 核对代码、评审与流水线，用 WeKnora 检索授权的已生效知识。GitHub 承载 iEngineers 自身的项目仓库。 [完整架构说明](docs/architecture/README.md)

## 从一个需求开始

以「列表优先显示最近更新的文档」为例。业务人员确认默认排序规则，设计明确页面和接口的改动，测试用两份创建时间与更新时间顺序相反的资料验证。合入后再次询问默认排序，核对新答案和来源。 [跟完一次交付](docs/examples/README.md)

后续集成试点先跑通**首次建库 → 有据可查 → 真实合入 → 知识更新**。随后验证业务人员使用问题卡确认需求，再走完设计、开发和测试。试点到测试验收、代码合入和知识更新为止，生产发布沿用项目既有流程。 [试点验收](docs/architecture/README.md#试点如何验收)

## 文档导航

| 想看什么 | 从哪里开始 |
|---|---|
| 系统由哪些组件组成，数据怎么流转 | [架构说明](docs/architecture/README.md) |
| 每个阶段怎么做，由谁确认 | [功能模块](docs/modules/README.md) |
| 开源 Skills 怎么选、怎么接入 | [Skills 复用与接入标准](docs/modules/skills.md) |
| 交接材料怎么写 | [系统知识](docs/templates/system-knowledge.md) · [需求说明](docs/templates/requirement-spec.md) · [方案设计](docs/templates/solution-design.md) · [交付记录](docs/templates/delivery-record.md) |
| 想看一条需求的完整记录 | [交付示例](docs/examples/README.md) · [术语表](GLOSSARY.md) |

## 参考项目

- 试点知识检索使用 WeKnora。仓库首页与分篇文档参考其组织方式。 [WeKnora 中文首页](https://github.com/Tencent/WeKnora/blob/main/README_CN.md)
- DeepSeek Harness 为插件提供界面、会话和工具运行环境。 [DeepSeek Harness 仓库](https://github.com/deepseek-ai/deepseek-harness)
