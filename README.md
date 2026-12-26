# skill-doctor

[![CI](https://github.com/lainXXX/skill-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/lainXXX/skill-doctor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个用于 Agent 的 skill，评估单个 skill 的触发边界、结构、安全风险、质量、结果证据和写作工艺，并给出带行号证据的体检报告与修复优先级。

An Agent skill for evidence-based reviews of skill design, trigger boundaries, safety, and maintainability.

默认只读评估，保留被评估的原始文件。仅在用户明确要求时保存报告。

## 安装

**迁移当前版本**时，直接把 `skill-doctor` 目录复制到目标宿主的技能目录，保留入口 `SKILL.md`、完整的 `references/` 和许可证。无需原作者的环境或已安装的其他技能。

宿主需支持本地技能。脚本语法检查使用本机可用的对应解析器，缺失时注明未验证。以下示例使用 `.agents/skills`，Claude Code 用户可将目录换成 `.claude/skills`。

macOS / Linux：

```bash
git clone https://github.com/lainXXX/skill-doctor.git ~/.agents/skills/skill-doctor
```

Windows PowerShell：

```powershell
git clone https://github.com/lainXXX/skill-doctor.git "$env:USERPROFILE\.agents\skills\skill-doctor"
```

保持安装目录名为 `skill-doctor`，并保留整个 `references/` 目录。如果目标目录已存在，请先检查其内容，避免覆盖自己的修改。

## 使用

在 Agent 会话中指定单个 skill 目录或 `SKILL.md` 路径，例如：

```text
用 skill-doctor 体检 ~/.agents/skills/my-skill，只评估，不修改文件。
```

Windows 示例：

```text
用 skill-doctor 体检 C:/path/to/my-skill/SKILL.md，重点检查触发边界和维护性。
```

其他常见请求：

```text
这个 skill 为什么触发不灵？请按 skill-doctor 的协议检查。
请审查这个 skill 的设计，列出带行号证据的问题和 P0/P1/P2 修复建议。
将刚才的体检报告保存到我指定的文件。
```

创建或修改 skill、解释 skill 基础概念，以及多个 skill 的对比选型，不属于本 skill 的职责。

## 评估内容

| 阶段 | 内容 |
|------|------|
| Gate | frontmatter、名称、危险模式、引用完整性及 G5 独立性、跨主机迁移和跨用户复用 |
| Reference integrity | 检查 skill-doctor 自身参考协议是否齐全 |
| Trigger | 正例、难负例和歧义查询的模拟触发实验 |
| Structure / Anti-pattern | 步骤、失败分支、AP1–AP15 反模式 |
| Script Audit | S1–S4 检查运行脚本、执行反馈、语法依赖及输入边界，无运行脚本时跳过 |
| Brevity | 入口简洁性 |
| Quality | 有效性、判断力、Agent 适配性和可操作性，共 12 条标准 |
| Result Assurance | 声明与证据是否匹配，以及尚未验证的范围 |
| Craft | C1–C5 写作工艺，独立于健康与优秀度评级 |

具体规则以 [SKILL.md](SKILL.md) 及其引用的协议为准。

## 报告结果

默认只显示评级、有证据的问题和影响结论的验证限制。每个问题按优先级列出位置、影响和修复建议。同一原因只列一次，待核事项单列。没有发现问题时，只给简短结论和必要限制。

“只查脚本反馈”只做 S2 及其必要前提，不给整体评分。要求独立资格时核对整个 Gate。局部报告不展示健康和星级，即使发现阻断问题也只给出相应的失败依据与优先级。全量体检始终包含 G5。需要逐项依据时可说“用 skill-doctor 体检 my-skill，输出完整报告”。完整报告展开全部已检查项目及证据。两种报告的检查范围和评级规则相同，开启深度验证仍默认精简。

**独立资产是准入条件。** 将完整技能包交给另一台主机上的新用户，移除原作者的私有环境和历史上下文后，仍须能用正常输入完成核心任务。G5 任一项确认失败即 P0、🔴 BLOCKED，不具备独立 Skill 资格，不授星。证据不足时资格待核。仅静态检查通过不代表完成真实迁移测试。

- **健康等级 🟢 / 🟡 / 🔴**：设计与使用风险；Gate 失败标记为 BLOCKED。
- **优秀度 ⭐ / ⭐⭐ / ⭐⭐⭐**：按 SKILL.md 的评级决策表判定。红色不授星，黄色或仅静态审查最多两星。三星要求 12 项质量标准全部 PASS、健康绿色、真实触发达标且核心产物通过验收，纯 Markdown 还需满足 E3-MD。Must 有不足时最多两星。
- **结果可信度 ⚪ / 🟡 / 🟢**：区分未验证或验收失败、静态或部分验证、实际产物验收通过。
- **P0 / P1 / P2**：修复优先级，每项应带证据、置信度和修复方向。

## 证据与深度模式

普通体检以 E0 声明复核和 E1 静态审查为限。可用可信解析器只检查语法，核对依赖、Schema 与步骤连接，不执行目标脚本或安装依赖。

- “深度体检这个技能”先做普通检查，再做 T1 真实触发和 T2 产物审查。也可明确只做 T1、T2 或只审已有记录。
- T1 核实宿主实际选择和加载的记录。宿主不提供路由观测时，保留模拟结论并说明限制。
- T2 由独立子代理执行已获授权的用例，按九字段核验 E3 真实产物。含运行脚本或 Gate 有待核项时，实跑前须明确确认。纯文档按实际操作和权限判断。Gate 失败停止实跑。

深度体检需要支持独立子代理及对应观测能力的宿主。缺少条件时可审查已有真实记录。详见[触发协议](references/trigger-protocol.md)、[结果保证](references/result-assurance.md)和[证据包](references/stars.md)。

## 项目结构

```text
SKILL.md                         skill 入口、执行顺序和报告契约
references/anti-patterns.md       AP1–AP15 反模式
references/craft.md               C1–C5 写作工艺
references/quality-rubric.md      12 条优秀标准
references/result-assurance.md   脚本白盒审查、结果证据与行为验证
references/stars.md              产物证据包及纯 Markdown 评审要求
references/test-templates.md     三层查询集生成协议
references/trigger-protocol.md   模拟和真实触发实验协议
.github/                        文档完整性 CI、Issue 和 PR 模板
```

## 回归检查

按 [合成回归用例](tests/regression.md) 将输入和预期分开，逐项复核 Gate、健康和星级。该文件仅供维护者测试，正常体检无需加载。

## 参与贡献

欢迎通过 Issues 或 Pull Request 提交脱敏的问题反馈、真实评估案例、协议改进和文档修正。

CI 仅检查 skill frontmatter、参考文件和文档链接，不调用模型、不运行被评估 skill，也不自动给项目评级。

## 许可证

本项目的 skill、参考协议与文档采用 [MIT 许可证](LICENSE)。第三方 skill、用户提交的输入材料和评估产物中的第三方内容保留各自的权利与许可。

本项目由社区独立维护，不代表任何宿主产品的官方立场。
