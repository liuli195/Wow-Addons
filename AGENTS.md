# 魔兽世界插件

先读同级主仓 `../my-agent-skills/AGENTS.md` 的“共用规则”；本机缺少主仓时，读[公开版本](https://github.com/liuli195/my-agent-skills/blob/main/AGENTS.md#共用规则)。

## 开发与验收

- 保留已有修改，在同一工作树的 `codex/` 功能分支开发。开始变更时核对分支和固定起点，完成需求、设计与任务拆分，获准后逐项串行实施。采用先写测试再实现的方式，并经过独立审查、验证、规格确认和交付。
- 新增、审查或核对规格时，使用 `my-spec`（规格管理插件）的对应入口，先预览、确认，再应用。
- 构建、验证或修改检查配置时，使用 `build-and-verify`（构建与验证插件）的对应入口。正式差异验证使用干净工作树和固定起点，覆盖全部测试；失败、缺少依赖、跳过分别报告。新增测试接入统一验证。见[仓库测试说明](tests/README.md)。
- 初始化或交付拉取请求时，使用 `pr-flow`（拉取请求流程插件）。按授权完成提交、推送、检查和审查，合并与清理以交付授权为准。分别报告本机检查、远端检查和实际游戏验收。
- 使用子助手时，加载 `subagent-policy`（助手分工插件）。项目协作细节见[协作指南](docs/wow-addon-development-guide.md)。

## 游戏与目录边界

- 本仓仅面向 12.1 正式服，客户端、接口和工具版本以[版本清单](scripts/dev/versions.json)为准。
- 新增游戏接口时，先查 `.tools/wow-ui-source/Interface/AddOns/Blizzard_APIDocumentationGenerated` 和同版本界面源码。接口注解和本机模拟不能代替实际游戏验收。
- 准备环境时读[环境说明](docs/environment-setup.md)；处理游戏接口、部署或发布前，读[协作指南](docs/wow-addon-development-guide.md)对应章节。
- `addons/`、`projects/` 存放游戏插件和独立项目，`assets/` 存放素材。`tests/` 按插件、项目和开发工具组织全仓测试。
- `docs/` 存放项目文档，`myspec/specs/` 存放正式规格，`myspec/changes/` 存放变更需求和任务。
- `scripts/dev/`、`scripts/media/`、`scripts/snippets/` 分别存放开发工具、素材处理工具和个人片段。
- `.tools/` 存放工具与资料缓存，`.local/` 存放运行证据，`archive/` 存放本地历史存档并保持整个目录忽略。

<!-- 技能配置说明：保留原有区块，补充仓库说明时不要合并或删除。 -->
## Agent skills（代理技能）

开发变更使用当前 dev-flow（开发流程）技能，按其入口加载依赖、执行阶段和确认门禁。仓库约定补充项目边界，流程规则以当前技能为准。

### Issue tracker（任务跟踪）

需求和任务使用本地文件；读写前阅读[任务跟踪约定](docs/agents/issue-tracker.md)。

### Triage labels（任务分拣标签）

使用默认五类标签。分拣时读同级主仓的 `../my-agent-skills/docs/agents/triage-labels.md`；本机缺少主仓时，读[公开版本](https://github.com/liuli195/my-agent-skills/blob/main/docs/agents/triage-labels.md)。

### Domain docs（领域文档）

调查、设计和审查前阅读[领域文档约定](docs/agents/domain.md)，按其规则加载相关术语和决策。
