# 开源 Skills 与交付标准

Skill 给 AI 一套做某类工作的步骤，例如先查项目资料，再问用户真正需要决定的问题。iEngineers 的设计把通用方法用在两个地方。开发团队在 Codex 中使用它们建设本项目，DSH 插件用经过适配的方法帮助用户办理需求。

## 在项目开发中怎么用

| 工作 | 可复用的方法 | 输出 |
|---|---|---|
| 澄清需求 | Matt Pocock Skills 的 `grill-with-docs` 结合术语梳理，`to-spec` 将已确认决策整理成规格。 | 需求、术语、验收条件。 |
| 设计和拆任务 | BMad 的分层设计与交接方法，结合 `codebase-design` 和 `to-tickets`。 | 按影响深度写方案，拆出可独立验证的任务。 |
| 实现与验证 | 按任务用 `implement`、`tdd`、`code-review` 和 `diagnosing-bugs`。完成前参考 Superpowers 的验证方法。 | 审阅代码差异，保存测试结果和对应验收项。 |

## 在 DSH 插件中怎么用

| 阶段 | 传给 Skill 的材料 | 供用户查看的输出 |
|---|---|---|
| 系统知识、需求完善 | 有权限查阅的依据、术语、已确认答案、待澄清项与模板。 | 候选知识说明、下一张问题卡、需求草稿。 |
| 方案设计 | 正式需求、验收项、对应的知识和代码版本。 | 简明的方案稿、需要评审的影响和取舍。 |
| 开发、测试 | 已确认方案、验收项、待测提交和实际执行结果。 | 拆分建议、评审发现、测试摘要、待复核项。 |

首个插件适配场景是需求提报。插件只展示下一道最需要确认的问题。用户回答后，服务保存答案和依据，随后生成下一张卡。提报人确认当前草稿后生成正式需求号。登记、权限核验、正式状态更新和 GitLab 结果核验由服务处理。

## 新增一个 Skill 前登记什么

- **来源。** 写明上游仓库、固定版本、许可证、本地校验值和适配版本。包入口遵循 Agent Skills 的 `SKILL.md` 规范。
- **何时可用。** 登记服务的阶段、角色、工具权限、输入字段、输出结构和配套模板版本。正式记录保存实际使用的版本。
- **如何验收。** 用固定样例检查普通输出、证据不足而待确认、跨项目访问被拒绝三种情况。升级先跑同一批样例，再启用新版本。

业务人员先看到需要确认的事项、用户能观察到的变化和验收办法。研发可按权限展开接口、提交和测试证据。可复用的模板见[功能模块索引](README.md)。

[Matt Pocock Skills](https://github.com/mattpocock/skills) · [BMad 方法](https://docs.bmad-method.org/plan/plan-the-work/) · [Superpowers 验证方法](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) · [Agent Skills 规范](https://agentskills.io/specification)
