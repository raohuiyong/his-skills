# 项目长期记忆

## formId / tableId 规范

### 何时需要定义

使用 `table-tool-bar` 并搭配动态表格/表单组件时需要定义：

- 表格：`dynamic-table` / `dynamic-table-v2` / `dynamic-table-vxe`
- 查询表单：`dynamic-form`

未使用 `table-tool-bar` 时一般不需要定义。

### 定义方式

在 `<script setup>` 靠前位置定义字面量常量，通过绑定传入组件；**不要在模板里写死** `table-id` / `form-id` / `id`：

```html
<div :id="formId">
    <dynamic-form ... />
</div>
...
<table-tool-bar v-model:columns="tableColumns" :table-id="tableId" :form-id="formId" />
<dynamic-table :id="tableId" ... />
```

```js
const tableId = 'ur_rule_configuration_rule_conditions_table'
const formId = 'ur_rule_configuration_rule_conditions_form'
```

### 命名格式

`<项目前缀>_<模块路径>_<table|form>`。项目前缀取项目名缩写（如 `his-ur-web` → `ur_`）；模块路径取 `views` 下目录名，去掉 `views` / `components`，可用下划线或驼峰连写（同一项目保持一致）。示例：

- `ur_ruleConfigurationRuleConditions_list_table` / `ur_ruleConfigurationRuleConditions_list_form`
- `ur_rule_configuration_rule_conditions_table` / `ur_rule_configuration_rule_conditions_form`
