---
name: his
description: 自定义组件库，基于element-plus进行二次封装，提供动态表单和动态表格能力（使用"his-**-web"开头的项目都会使用到）.
license: MIT
---

# 编码规范与组件使用指南

> 本文档为每次编写代码前的必读规范，明确了组件选型优先级、使用策略和典型场景速查。

---

## 一、可用组件库

| 组件库 | 说明 | 详细文档 |
|:------|:-----|:---------|
| **his-dynamic-widget** | 配置驱动的动态组件渲染引擎，提供表格、表单的 JSON 配置渲染 | [his-dynamic-widget-USAGE.md](./his-dynamic-widget-USAGE.md) |
| **his-element-plus** | 基于 Element Plus 的二次封装组件库，提供医疗行业专用基础组件 | [his-element-plus-USAGE.md](./his-element-plus-USAGE.md) |

---

## 二、组件选型决策树

编写代码前，**必须**按以下顺序逐级判断：

```
需要实现某个 UI 功能？
│
├─ 1️⃣  his-dynamic-widget 能否实现？
│       ✅ 能 → 优先使用（表格/表单/搜索/Widget 配置）
│       ❌ 不能 → 继续向下
│
├─ 2️⃣  his-element-plus 能否实现？
│       ✅ 能 → 使用 his-element-plus 基础组件
│       ❌ 不能 → 继续向下
│
├─ 3️⃣  能否基于 his-element-plus 二次封装？
│       ✅ 能 → 在 his-element-plus 组件基础上封装自定义组件
│       ❌ 不能 → 继续向下
│
└─ 4️⃣  完全自定义组件（最后手段，需评估必要性）
```

**原则：能用配置驱动的，绝不手写模板；能用现有组件的，绝不造轮子。**

---

## 三、典型场景 → 推荐方案速查

| 业务场景 | 推荐方案 | 说明 |
|:---------|:---------|:-----|
| 列表页（查询 + 分页） | `DynamicTable` + `DynamicForm` | JSON 配置驱动，无需写模板 |
| 大数据量列表（>1000行） | `DynamicTableVxe` | 内置虚拟滚动，流畅渲染 |
| 搜索表单 | `DynamicForm` + `isSearchTool` | 支持折叠/展开、自动搜索 |
| 新增 / 编辑表单 | `DynamicForm` | 配置 `formItems`，支持联动、验证 |
| 行内可编辑表格 | `DynamicTable` / `DynamicTableVxe` + `childWidget` | 单元格内嵌 Widget |
| 弹窗 / 对话框 | `ElDialog`（his-element-plus）| 搭配 `DynamicForm` 使用 |
| 消息提示 | `ElMessage` / `ElMessageBox` | 统一 API 风格 |
| 下拉 / 树形 / 日期 | `DynamicForm` 中通过 `childWidget` 配置 | widget 字段指定组件类型 |
| 只读详情展示 | `DynamicForm` 的 `text` widget | 或使用 `descriptions` 容器 |

---

## 四、his-dynamic-widget 核心用法速查

### 4.1 表格选型

| 场景 | 组件 |
|:-----|:-----|
| 一般列表（< 1000 行） | `DynamicTable` |
| 大数据量（> 1000 行） | `DynamicTableVxe`（虚拟滚动）|
| 需要右键菜单 | `DynamicTableVxe` |

### 4.2 常用 Widget 类型

| widget 值 | 组件类型 | 典型用途 |
|:----------|:---------|:---------|
| `input` | 文本输入框 | 姓名、账号、关键词搜索 |
| `textarea` | 多行文本 | 备注、描述 |
| `input-number` | 数字输入 | 数量、金额、年龄 |
| `select` | 下拉选择 | 状态、类型、分类 |
| `treeselect` | 树形选择 | 部门、组织架构 |
| `cascader` | 级联选择 | 省市区、分类层级 |
| `checkbox` | 多选框 | 爱好、权限标签 |
| `radio` | 单选框 | 性别、支付方式 |
| `switch` | 开关 | 启用/禁用 |
| `date-picker` | 日期选择 | 日期、日期范围 |
| `datetime` | 日期时间 | 创建/更新时间 |
| `time-picker` | 时间选择 | 营业时间 |
| `upload` | 文件上传 | 附件、文档 |
| `image` | 图片上传 | 头像、证件照 |
| `rich-tinymce` | 富文本 | 文章内容 |
| `text` | 只读文本 | 详情展示 |

### 4.3 表单字段最小配置模板

```js
// 最简表单项配置
{
  formDataKey: 'fieldName',       // 绑定字段 key（必填）
  labelName: '字段标签',           // 标签文本
  labelWidth: '80px',             // 标签宽度（推荐统一设置）
  span: 8,                        // 栅格占比（24分栏，8 = 1/3 行）
  required: true,                 // 必填（自动生成默认验证规则）
  childWidget: {
    widget: 'input',              // 组件类型（见上方清单）
    widgetAttrs: {
      placeholder: '请输入',
      clearable: true
    }
  }
}
```

### 4.4 表格列最小配置模板

```js
// 最简列配置
{ prop: 'fieldName', label: '列标题', width: 120 }

// 带渲染函数
{
  prop: 'status', label: '状态', width: 100, align: 'center',
  render: (h, { row }) => <el-tag type={row.status === 1 ? 'success' : 'info'}>
    {row.status === 1 ? '启用' : '禁用'}
  </el-tag>
}

// 行内编辑（childWidget）
{
  prop: 'enable', label: '启用', width: 100, align: 'center',
  childWidget: { widget: 'switch', widgetAttrs: { activeValue: 1, inactiveValue: 0 } }
}

// 插槽列
{ prop: 'operation', label: '操作', width: 150, fixed: 'right', slot: 'operation' }
```

---

## 五、his-element-plus 核心用法速查

> 当 his-dynamic-widget 无法满足需求时，直接使用以下基础组件。

```js
import {
  ElForm, ElFormItem, ElInput, ElSelect, ElOption,
  ElButton, ElDatePicker, ElDialog, ElTable, ElTableColumn,
  ElPagination, ElMessage, ElMessageBox,
  ElTag, ElSwitch, ElTree, ElUpload, ElTabs, ElTabPane
} from 'his-element-plus'
```

### 常用场景示例

```vue
<!-- 消息提示 -->
ElMessage.success('操作成功')
ElMessage.error('操作失败')

<!-- 确认框 -->
await ElMessageBox.confirm('确定要删除吗？', '提示', {
  confirmButtonText: '确定', cancelButtonText: '取消', type: 'warning'
})

<!-- 弹窗 -->
<el-dialog v-model="visible" title="标题" width="600px" :close-on-click-modal="false" :destroy-on-close="true">
  <!-- 内容 -->
  <template #footer>
    <el-button @click="visible = false">取消</el-button>
    <el-button type="primary" @click="handleConfirm">确定</el-button>
  </template>
</el-dialog>
```

---

## 六、自定义组件规范

> 只有在 his-dynamic-widget 和 his-element-plus 均无法满足需求时，才考虑自定义组件。

### 6.1 优先二次封装

```
✅ 正确：基于 his-element-plus 的组件进行封装扩展
❌ 错误：完全从零手写一个已有类似实现的组件
```

### 6.2 自定义组件命名规范

- 组件文件：`KebabCase`，如 `health-check-item.vue`
- 组件名称：`PascalCase`，如 `HealthCheckItem`
- 放置目录：`src/components/` 或业务模块的 `components/` 子目录

### 6.3 自定义组件必须满足

- 支持 `v-model` 双向绑定（使用 `defineModel` 或 `props/emits`）
- Props 有明确的类型定义和默认值
- 支持 `disabled`、`readonly` 等通用状态
- 对外暴露必要的事件（`change`、`blur` 等）

---

## 七、注意事项

1. **每次编写代码前必须先阅读本文档**，确认组件选型路径
2. 优先使用 JSON 配置驱动（`his-dynamic-widget`），减少模板代码
3. 表格没有分页，且数据量不确定时，默认使用 `DynamicTableVxe` 更保险
4. 搜索表单的搜索/重置按钮通过 `isSearchTool` 配置，无需手写按钮模板
5. 弹窗内的表单推荐搭配 `DynamicForm` + `ElDialog` 使用
6. 需要数据字典时，通过 `childWidget.widgetAttrs.dictKey` 配置，无需手动维护选项列表
7. `DynamicTable`、 `DynamicTableV2`和 `DynamicTableVxe`默认缺省插槽empty已经使用了`<his-empty />`，不需要重复使用
8. `DynamicForm`和`DynamicTable`，与`TableToolBar`一起使用的时候，绑定的id必须唯一，且组件属性columns不允许使用`computed`计算获取，只能使用ref响应式
