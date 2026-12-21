# 更新日志

## 2026-12-21

### 修复

- 新增 `.claude-plugin/marketplace.json`、`.codex-plugin/plugin.json`、`.github/plugin/marketplace.json`，修复 Codex 客户端添加插件市场时报 `File not found: marketplace.json` 的问题（原 `.agents/plugins/marketplace.json` 仅 DSH/LobsterAI 识别）。
- 修正插件市场清单中的 `source` 为 `./` 相对路径，并补全插件描述、版本与 interface 元信息。

### 安全

- 移除 `his-wiki` skill 中的明文账号密码，改为引导使用者本人登录或使用单点登录。

### 文档与治理

- 新增 `LICENSE`（MIT）、`README.md`、`CONTRIBUTING.md`、`SECURITY.md`、`.gitignore`。
- `SKILL.md` 补充：适用范围与基准项目说明、版本核实规则、红线清单、组件库依赖与升级规则、高频编码规范、文档维护规则。
- 修正 `his-dynamic-widget-USAGE.md` 中与 SKILL 冲突的 Vxe 建议及自相矛盾的 `ref` 注释。
- 各 reference 文档顶部补充快照元信息说明。
- 删除 `his-wiki` frontmatter 中的生成器残留字段 `agent_created`。
