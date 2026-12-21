# his-skills

HIS 系列项目（`his-*-web`）的前端开发技能合集（Agent Skills）。把公司内部组件库的选型规则、初始化方式和编码规范沉淀成 AI 可读取的 skill，供集团内部开源使用。

## 包含的 Skill

| Skill | 说明 | 适用场景 |
|:------|:-----|:---------|
| [his](./skills/his/SKILL.md) | HIS 前端组件选型与编码规范，统一管理 5 个内部组件库：`his-dynamic-widget`、`element-plus-his`、`his-business-widget`、`his-survey-widget`、`his-emr-widget` | 编写 HIS 前端代码、选择组件、配置动态表单/动态表格 |
| [his-wiki](./skills/his-wiki/SKILL.md) | 集团 Wiki 访问与登录指引（不含任何凭据） | 打开或阅读内部 PRD / Wiki 文档 |

## 目录结构

```text
his-skills/
├── .agents/plugins/marketplace.json   # DSH / LobsterAI 插件市场注册配置
├── .claude-plugin/marketplace.json    # Codex / Claude Code 插件市场配置
├── .github/plugin/marketplace.json    # GitHub Copilot 插件市场配置
├── .codex-plugin/plugin.json          # Codex 插件清单（skills 指向 ./skills/）
├── skills/
│   ├── his/
│   │   ├── SKILL.md                   # 规则入口：选型决策树、红线清单、速查
│   │   └── references/                # 各组件库详细使用文档
│   └── his-wiki/
│       └── SKILL.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## 安装与使用

1. 在支持 Agent Skills 的客户端中通过插件市场订阅本仓库：
   - **Codex / Claude Code**：添加插件市场 `https://github.com/raohuiyong/his-skills.git`（识别 `.claude-plugin/marketplace.json`，插件清单见 `.codex-plugin/plugin.json`）；
   - **GitHub Copilot**：识别 `.github/plugin/marketplace.json`；
   - **DSH / LobsterAI**：识别 `.agents/plugins/marketplace.json`；
   - 也可以直接将 `skills/` 下的目录复制到客户端的 skill 目录。
2. 使用 `his` skill 编写代码时，本地项目需具备以下前置条件：
   - 已配置公司内网 npm registry，并可安装 `element-plus-his`、`his-dynamic-widget`、`his-business-widget`、`his-survey-widget` 等内部包（本仓库**不包含**这些组件库的源码）；
   - 项目中已按 `skills/his/SKILL.md` 完成 `main.js` 的插件注册与依赖注入。
3. 具体规则见 [skills/his/SKILL.md](./skills/his/SKILL.md)，各组件库详细文档见 `skills/his/references/`。

> 本文档中的组件库版本号与使用情况是基准项目 `his-base-web` 的某一时间点快照；其他项目请以本地 `package.json` 实际安装版本为准。

## 贡献

欢迎补充或修正规则，提交前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。安全相关问题请按 [SECURITY.md](./SECURITY.md) 处理。

## 许可证

[MIT](./LICENSE)
