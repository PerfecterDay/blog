# 面向原生AI的软件开发生命周期（SDLC）指南
{docsify-updated}

> https://claude.com/resources/articles/the-ai-native-sdlc-playbook

## Plan
intent.md 

## Design
spec.md

## Build
工程师们以"计划模式"启动 Claude Code 会话，向 Claude 提供来自第 2 阶段（设计）的已批准 `spec.md` 文件，并让 Claude 向他们提问，通过迭代调整计划，直到工程师对方案感到满意为止。

How to execute it:
1. 工程师与 Claude 以"计划模式"开始本次会议。
2. 工程师向 Claude 提供了 `intent.md` 和 `spec.md` 文件，并要求他制定一份实现计划，其中需列出将要修改的文件、工作顺序以及用于验证的测试用例。
3. 通过提问来审视该计划：询问该变更可能导致哪些功能失效、哪个步骤风险最大，以及 Claude 放弃了哪些其他方案。
4. 反复迭代，直到一位从未参与过此次讨论的工程师仅凭该计划就能实现该变更。
5. 将获批的计划提交为 `plan.md` 。该计划将纳入审计轨迹，而在 PR 审查流程（第 5 阶段：部署）中，会将最终的差异与该计划进行比对。
6. 接受该计划并让 Claude 进行实现。有了扎实的计划，实现过程通常只需一次即可完成。
7. 当实现偏离计划时，在同一提交中更新 `plan.md` 。可考虑使用钩子来强制确保两者之间的同步。

What it looks like (plan.md):
```
# Plan: claims status self-service (from intent.md 2026-06-02)

## Files that change
portal/src/claims/StatusPanel.tsx (new), claims-api/routes/status.py,
claims-api/tests/test_status.py

## Order of work
1. Add the status endpoint behind existing auth.
2. Panel against the endpoint.
3. Wire into the portal nav.

## Risks
The claims-core API rate-limits at 50 rps; the panel must cache.

## Proof
test_status.py covers the four claim states; screenshot matches the
approved mock.
```

(Governance considerations)治理方面的考虑:  
设计评审在任何代码生成之前进行，此时调整方向还只需修改文档即可。规划模式本身就确保了这一点，因为在工程师接受该计划之前，Claude无法编辑文件。计划及其修订版本都会被记录在案，并注明接受者。常规变更由工程师批准，而组织认定为高风险的任何变更则需提交给技术负责人或架构师。

### Claude.md 
CLAUDE.md 为 Claude 提供了新加入者所需了解的背景信息，内容涵盖使用规范、命令、架构以及团队最常遇到的错误。这些过去仅存在于人们脑海中和维基页面上的知识，如今已成为该智能代理在每次会话开始时都会读取的文件，由整个团队共同维护，并在出现错误时及时更新。

1. 在代码库中运行 `/init` 。Claude 会根据检索到的内容生成一个初始的 `CLAUDE.md` 文件。
2. 将生成的文件精简为新加入成员在第一天所需的内容。保留构建、测试和代码检查命令，重要的规范，以及 Claude 经常出错的地方。
3. 将 CLAUDE.md 提交到代码库根目录的 Git 中，这样整个团队就可以共享一个版本，并且像审查代码一样审查更改。
4. 这里有一条行之有效的规则：当 Claude 犯两次同样的错误时，更正内容就会被写入 CLAUDE.md。
5. 确保文件长度控制在一页以内，因为 Claude 会在每次会话开始时读取全部内容，过时的信息只会无谓地占用上下文空间而毫无益处。

What it looks like (CLAUDE.md)
```
# Payments service

## Commands
- Build: make build
- Test: make test (unit), make itest (integration, needs docker)
- Lint: make lint (runs in CI; fix before pushing)

## Conventions
- Java 21, Spring Boot 3. No new Lombok.
- Money is always BigDecimal, never double.
- Every endpoint needs an integration test in src/itest.

## Architecture
- api/ holds REST controllers, core/ holds domain logic,
  adapters/ talks to external systems.
- Kafka events are defined in schemas/; never edit generated classes.

## Things Claude gets wrong
- Do not bump dependency versions; the platform team owns them.
- The legacy v1/ package is frozen; changes go in v2/.
```

## Test
始终为 Claude 提供一种验证自身工作结果的方式，无论是测试、构建还是截图差异对比。在工程师发现问题之前，会话应自行检查工作结果并修正错误。

不应将反馈循环与验证子代理（第3阶段：构建）混为一谈。反馈循环会根据工作需求，在整个任务中循环执行任意次数。而验证子代理则是一种将最终检查封装起来的方式：当会话认为工作完成后，它会运行一个全新的上下文窗口。这样，验证结果就不会受到生成该代码时所依据的假设的影响。

How to execute it:  
1. 如果今天检查代码需要执行一系列命令并具备一定的环境知识，请将其封装为一个单一的目标，例如 `make test` 或 `npm test` ，该目标在失败时会返回非零退出状态。
2. 在 `CLAUDE.md` 的"命令"部分，列出每条命令并附上正常输出的示例。
3. 明确指定一个可量化的目标，以便 Claude 无需询问你即可验证工作结果，例如："`test_status.py` 中的所有测试均通过"、"截图与附带的模拟图一致"，或者"端点在包含新字段时返回 200 状态码"。
4. 对于 bug 修复，请先编写失败的测试。让 Claude 将该 bug 作为测试进行复现，运行后确认其因预期原因而失败。提交该测试。只有在此之后，才让 Claude 在不修改测试代码的情况下使其通过，并利用最后一步中的 test-file 钩子来强制执行这一限制。修复前已存在的测试（且代理无法重写），便是该 bug 已修复的证明。
5. 对于界面设计工作，请通过视觉检查来闭环。给Claude一个浏览器或截图工具，提供原型设计，然后让它进行迭代。实现功能、截图、对比并调整。通常需要两到三轮迭代，且结果应随着每轮迭代而逐步改进。
6. 将验证纳入"完成"标准。相关说明详见 CLAUDE.md 文件。在报告任务完成前运行测试，并展示输出结果。
7. 最后，需要保护这个迭代循环本身，因为负责修复代码的智能体绝不能削弱对该代码的检查。通过在修复任务期间设置阻止修改测试文件的钩子，即可实现这一点。另一种方法是在代码审查中检查差异，并拒绝任何涉及测试文件的更改。

What it looks like (CLAUDE.md verification block):  
```
## Verifying your work

- Build: make build (must finish with "Build succeeded")
- Test: make test (all green; never skip or delete a failing test)
- Lint: make lint (zero warnings)

Run all three before reporting any task complete, and paste the output.
If a test fails, fix the code, not the test.
```

### Continuous evals in CI

How to execute it：
1. 平台工程师从近期工作中收集 20 到 50 个真实任务及其预期/可接受的结果。
2. 将每个任务编写为一个 eval，即包含提示词以及定义"可接受"标准的检查项（测试通过、代码检查无误、行为未改变、遵循政策）。
3. 该测试套件在持续集成（CI）环境中按计划非交互式运行，并在 CLAUDE.md、技能或钩子发生任何变更时自动触发，因为这些配置指导着智能代理的行为，理应像代码一样接受回归测试。
4. 根据测试结果对配置变更进行审核。若某项技能变更导致通过率下降，则在合并前需经过审查。
5. 每次生产环境故障都会由负责该故障的团队编写一个 eval，并作为回归测试保留在测试套件中。

What it looks like (.github/workflows/agent-evals.yml)：
```
name: Agent evals
on:
  pull_request:
    paths: ['CLAUDE.md', '.claude/**']
  schedule:
    - cron: '0 2 * * *'
jobs:
  evals:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @anthropic-ai/claude-code
      - name: Run eval suite
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          for eval in evals/*.json; do
            claude -p "$(jq -r '.prompt' $eval)" \
              --allowedTools "Read,Edit,Bash(make test)" \
              --output-format json > result.json
            ./evals/check.sh "$eval" result.json
          done
```

## Deploy

### AI in the PR review loop
Claude 既能进行代码审查，也能接收审查意见。它会根据组织的政策审查收到的 PR，并回复针对其自身 PR 的审查意见。这使得工程师在审查 PR 时能够专注于行为层面，归根结底就是判断意图和风险。

How to execute it: 
1. 托管 Code Review service 是入门最快捷的方式。管理员只需启用该服务并选择代码库即可。当您需要控制管道，或希望将 API 调用路由至您自己的云服务协议时，可在您自己的 CI 中使用 claude-code-action 运行审查（CI/CD 剧本涵盖了相关的基础架构配置）。
2. 技术负责人需在仓库根目录下编写名为 `REVIEW.md` 的代码审查策略文件，其中应按组织关注的通过标准进行划分：包括 bug 和逻辑错误；安全与漏洞；以及对规范（来自“需求”模式的 spec.md）、实施计划（来自“计划”模式的 plan.md）和设计原则的合规性。REVIEW.md 还需明确界定哪些问题属于“重要”问题（区别于“小问题”），以及哪些内容应被跳过。
3. 技术负责人设定人工干预的阈值。检查结果本身不会批准或阻止拉取请求，分支保护仍需代码所有者的批准。如果平台工程师希望根据检查结果控制合并操作，可以参考检查运行生成的、以机器可读格式呈现的严重性统计数据。
4. 当审阅者或作者在审阅评论中@claude时，Claude会处理该评论并推送修复。拉取请求线程会同时记录请求和更改内容。这一修复循环通过 claude-code-action 实现。在托管服务中，在审查请求中@claude 会触发一次新的审查。对于由 Claude 创建的 PR，可以进一步让 Claude 全程跟进该 PR 直至合并。团队将该循环封装在一个自定义斜杠命令中，该命令会扫描 PR 中未解决的审查评论和失败的检查，处理这些问题并推送修复，直到 PR 状态变为绿色，仅需等待代码所有者的批准。
5. 审查结果会反馈到 CLAUDE.md 中。当审查第二次标记出某个错误时，更正内容会作为该次审查的一部分写入 CLAUDE.md；由于审查会读取 CLAUDE.md，因此从下一个 PR 开始，该错误便会被捕获。此外，当某项更改导致 CLAUDE.md 过时，审查也会发出提示。
6. 技术负责人每月会对配置进行一次调整：通过对审查结果进行评分来提升审查员的水平，并限制 REVIEW.md 文件中“Nit”的数量。生成的路径以及持续集成（CI）已强制执行的内容均不计入其中。

What it looks like (REVIEW.md):
```
# Review instructions

## Passes
Run three passes and tag each finding with its pass:
- Bugs: logic errors, broken edge cases, subtle regressions
- Security: injection risks, authentication gaps, PII in logs
- Compliance: the change matches spec.md, plan.md and our design principles

## What Important means here
Reserve Important for findings that would break behavior, leak data
or breach a policy. Style and naming are nits.

## Cap the nits
Report at most five nits per review; summarize the rest as a count.

## Do not report
Generated files under src/gen/ and anything CI already enforces.
```

## Maintain
到目前为止，我们讨论了如何将 Claude 融入软件开发生命周期（SDLC）的各个阶段，而每个阶段都需要由人工启动初始步骤。然而，本阶段的重点将转向Claude的自主运行，以实现闭环。

例如，一个持续运行的监控代理在收到缺陷单后，可以创建一个 `intent.md` 文件，并依次流转至需求、规划、构建、测试和评审阶段。第 6 阶段：维护阶段以无头模式运行，各阶段之间设有独立的信心门槛——通过确定性检查或对抗性评审代理，决定前一阶段的输出是继续执行还是上报给人类处理。

How to execute it:
1. 服务所有者或平台工程师会选择一个具有稳定滚动基准的指标，例如持续集成（CI）测试失败率、部署后5xx错误率或拉取请求（PR）周期时间。
2. 他们编写检测脚本，通常基于滚动窗口内的均值和标准差，并采用规则（如Western Electric规则或类似规则），以便阈值区间既能捕捉缓慢漂移，也能检测到突增。该脚本受版本控制并经过单元测试，检测过程完全确定性，不涉及任何模型。
3. 响应级别在受版本控制的配置文件中定义（如下文的 bands.yaml）。当达到 1σ 时，脚本仅进行日志记录；达到 2σ 时，脚本会调用 Claude 的只读模式进行诊断；达到 3σ 时，Claude 可能会采取行动，但仅限于向代码审查门提交拉取请求（PR）或触发预先批准的运行手册。
4. 触发层可以是 GitHub 或 GitLab 中的定时工作流、现有监控堆栈发出的 Webhook，或是网络内部的 Cron 任务。Claude 以无状态方式运行，既可以作为 CI 运行器上的非交互式步骤，也可以作为沙箱容器中的 Agent SDK 服务，而 CI/CD 剧本则涵盖了部署和模型访问选项。由于运行过程是无状态且非交互式的，因此循环可以在无需人工启动的情况下自动开始和结束。
5. 代理会将其诊断结果以 Stage 1: Plan 格式写入 intent.md 文件中，内容涵盖异常及其证据、建议的处理结果、受影响的系统以及任何待解决的问题。此后，该发现将像其他任何内容一样流经处理管道。
6. 服务负责人或值班工程师对队列进行分级处理，将涉及产品的发现问题转交产品负责人。处理方式包括：立即修复、安排处理或忽略。忽略操作有助于调整阈值，从而减少噪音。
7. 当修复程序发布后，请为该事件添加一次评估（持续评估机制将自动触发），以确保今后能有效防范此类问题。

What it looks like (for example, a bands.yaml monitoring CI test failure rate)
```
metric: ci_test_failure_rate
baseline: rolling_30d
rules: western_electric
tiers:
  1sigma: { action: log }
  2sigma: { action: diagnose,
            tools: "Read,Grep,Bash(gh run view *)" }
  3sigma: { action: propose,
            routes: [pull_request, runbook:rollback-deploy] }
```
