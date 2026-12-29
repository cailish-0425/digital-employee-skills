# 数字员工技能包

这是一套给 AI 编程助手和对话助手用的 Agent Skill，用来判断一件业务该不该设「数字员工」、岗位怎么分工。仓库里有两个 Skill，可以单独用，也可以在同一段对话里接着用。全部是中文方法论文档，没有需要编译或安装的代码。

**还在找方向，用「机会发现」；已经有一笔具体业务，想把责任分清楚，用「岗位设计」。** 两个 Skill 可以单独用，也可以在同一段对话里接着用。

| 你现在想弄清楚什么 | 推荐使用 | 默认会拿到什么 |
| --- | --- | --- |
| 这个行业或这家企业能做哪些数字员工？客户漏了什么？先做哪个？ | [数字员工机会发现](digital-employee-discovery/SKILL.md) | 一份经营判断稿：行业与竞争、机会全景、优先级、哪些问题交给工具或管理解决、未来能往哪里延伸 |
| 这件事谁跟到底？几个岗位怎么分？遇到例外找谁？怎么验证有用？ | [数字员工岗位设计](digital-employee-design/SKILL.md) | 一页分工讨论稿：岗位职责、交接与验收、备选分法、首个验证场景。需要时可进一步写客户方案 |

## 适合谁

- 在项目前期做调研、竞品对照或机会排序，想先看清「能做哪些、先做哪个」的人
- 已经有访谈、流程或一笔具体业务，需要把责任、交接和验收说清楚的人
- 使用 Codex、Claude Code，或其他支持 [Agent Skills](https://agentskills.io) 的助手，希望把上述方法装进日常对话的人

这两个 Skill 面向经营判断和岗位设计。普通行业介绍、会议摘要、单项文案或纯技术选型，不必启动它们。

## 目录结构

```text
digital-employee-skills/
├── README.md
├── LICENSE
├── .gitignore
├── digital-employee-discovery/          # 机会发现
│   ├── SKILL.md
│   ├── agents/openai.yaml               # Codex 界面名称、简介和默认提示
│   └── references/
│       ├── scan.md                      # 行业与业务扫描表
│       └── decision.md                  # 设岗与优先级判断
└── digital-employee-design/             # 岗位设计
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── cases.md                     # 跨行业分工案例
        └── worksheets.md                # 工作模板
```

每个 Skill 都是一个独立目录，安装时要整目录复制，并保留 `SKILL.md`、`agents/` 和 `references/`。`SKILL.md` 里的 `name` 与目录名一致，调用时使用这个名称。

## 安装

先取得本仓库，再把两个 Skill 目录复制到所用工具会读取的位置。若目标位置已有同名目录，先核对版本再决定是否替换。

```bash
git clone https://github.com/cailish-0425/digital-employee-skills.git
cd digital-employee-skills
```

下面路径里的 `~` 表示当前用户的主目录。复制完成后，新开一轮对话；若列表里还没有这两个 Skill，按该工具的说明重新加载或重启。

### Codex

当前官方文档给出的位置是：

| 范围 | 路径 |
| --- | --- |
| 本机所有项目 | `~/.agents/skills/` |
| 仅当前仓库 | 仓库内的 `.agents/skills/` |

用户级安装示例：

```bash
mkdir -p ~/.agents/skills
cp -R digital-employee-discovery digital-employee-design ~/.agents/skills/
```

只在某一个仓库里使用时，把这两个目录放到该仓库的 `.agents/skills/` 下。

部分官方页面仍写用户级目录为 `~/.codex/skills/`。若你使用的 Codex 版本从这里加载 Skill，也可以安装到：

```bash
mkdir -p ~/.codex/skills
cp -R digital-employee-discovery digital-employee-design ~/.codex/skills/
```

在 Codex CLI 或 IDE 扩展里，可以用 `/skills` 查看，或在提示里写 `$digital-employee-discovery`、`$digital-employee-design`。说明见 [Build skills](https://learn.chatgpt.com/docs/build-skills)。

### Claude Code

官方文档给出的位置是：

| 范围 | 路径 |
| --- | --- |
| 本机所有项目 | `~/.claude/skills/` |
| 仅当前仓库 | 仓库内的 `.claude/skills/` |

用户级安装示例：

```bash
mkdir -p ~/.claude/skills
cp -R digital-employee-discovery digital-employee-design ~/.claude/skills/
```

只在某一个仓库里使用时，把这两个目录放到该仓库的 `.claude/skills/` 下并提交，便于一起使用这个仓库的人加载。调用时可输入 `/digital-employee-discovery` 或 `/digital-employee-design`。说明见 [Extend Claude with skills](https://code.claude.com/docs/en/skills)。

### GitHub Copilot

官方文档给出的位置是：

| 范围 | 路径 |
| --- | --- |
| 本机所有项目 | `~/.copilot/skills/` 或 `~/.agents/skills/` |
| 仅当前仓库 | `.github/skills/`、`.claude/skills/` 或 `.agents/skills/` |

说明见 [Adding agent skills for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)。

### Gemini CLI

官方文档给出的位置是：

| 范围 | 路径 |
| --- | --- |
| 本机所有项目 | `~/.gemini/skills/` 或 `~/.agents/skills/` |
| 仅当前项目 | `.gemini/skills/` 或 `.agents/skills/` |

说明见 [Managing Agent Skills](https://geminicli.com/docs/cli/using-agent-skills/)。

如果同时使用多种工具，可以把两个 Skill 目录放到 `~/.agents/skills/`。上面列出的 Codex、GitHub Copilot 和 Gemini CLI 官方文档都写明会读取这一用户级目录。Claude Code 请仍按上一节放到 `~/.claude/skills/` 或项目内的 `.claude/skills/`。

## 快速开始

1. 按上一节把两个 Skill 安装到所用工具的目录。
2. 新开一轮对话，确认工具已经列出 `digital-employee-discovery` 和 `digital-employee-design`。
3. 还在找方向时，从下面「先找机会」的提示开始；已经选定一笔业务、要分清责任时，从「选一个方向，把分工说清楚」开始。
4. 需要查漏、判断该不该设岗、对照分工案例或套用访谈模板时，打开「按需查阅」里的对应材料。

Codex 提示里常用 `$digital-employee-discovery` 这种写法。Claude Code 里把开头换成 `/digital-employee-discovery` 或 `/digital-employee-design` 即可，后面的问题可以保持原句。

## 第一次用，直接复制下面的话

把方括号换成你的项目内容。有访谈、流程或业务记录就一起提供。只有行业名称时，也可以先从第一步开始。

### 1. 先找机会

```text
请用 $digital-employee-discovery 分析[行业、地区或企业]。
先从整个行业、竞争对手和业务流程找机会，再对照客户提出的[需求或访谈记录]。
把客户明确讲过的问题和你新发现的假设分开，说明依据。
哪些值得设数字员工，哪些用现有工具就够，哪些要靠业务和管理调整？
按经营价值排优先级，说明未来还能复用哪些能力。先不写方案。
```

如果只想打开思路，把最后一句换成「先列出可能性和成立条件，暂不排序」。

### 2. 选一个方向，把分工说清楚

```text
请用 $digital-employee-design，沿用上面的判断，只深化[选定方向]。
目标是[期望改善的结果]，本次不做[排除项]，仍需核实[关键假设]。
结合[一笔正常业务]和[一笔退回、变更或失败的业务]，说明：
谁从什么时候开始跟，交给谁什么才算完成，哪些决定必须留给人？
比较合并和拆分岗位的做法，给我一页分工讨论稿和验证方法。
```

新开对话时，把上一步的判断稿一起带过去。暂时没有真实案例，可以先让「岗位设计」列访谈问题。分工确认后，如需对外沟通，可以继续说：「请按已确认的分工，用一笔客户熟悉的业务写成方案，分清这次能验证的范围和今后可以扩展的部分。」

## 示例：工厂希望有个 AI 帮忙催交付

**机会发现**先查延误发生在哪里。如果只是客户不知道进度，现有系统的自动通知可能就够了。如果瓶颈是设备满负荷，负责人得先决定如何分配产能。如果供应商邮件、缺料记录和生产排期经常互相矛盾，导致团队错过调整窗口，才值得考虑“履约异常协调员”。

**岗位设计**接着拿一笔缺料订单推演：协调员核对冲突，列出受影响的订单和可选处理方式，交给有权限的人确认。谁能向客户承诺新日期？负责人退回后谁继续追？验证时既看按期交付率，也看有没有增加违规加急。这样就能判断查缺料、核排期、追确认这三件事能否由一个岗位负责。

## 按需查阅

| 遇到的问题 | 打开这份材料 |
| --- | --- |
| 担心漏看某条业务，或只研究了同类竞品 | [行业与业务扫描表](digital-employee-discovery/references/scan.md) |
| 分不清该设岗、配工具还是改管理 | [设岗与优先级判断](digital-employee-discovery/references/decision.md) |
| 对一个岗位还是多个岗位有分歧 | [跨行业分工案例](digital-employee-design/references/cases.md) |
| 要访谈、写讨论稿、回放业务或准备客户沟通 | [工作模板](digital-employee-design/references/worksheets.md) |

## 许可证

本仓库采用 [CC BY 4.0](LICENSE) 许可，署名请使用 GitHub 用户名 cailish-0425。
