---
name: his
description: HIS 系列项目（his-**-web）前端组件选型与编码规范，统一管理 5 个内部组件库：his-dynamic-widget（配置驱动的动态表单/动态表格引擎）、element-plus-his（基于开源 element-plus 二次封装的 UI 基础库）、his-business-widget（上传/地址/规则配置/导入/低代码等业务组件）、his-survey-widget（问卷量表设计）、his-emr-widget（电子病历领域组件）。当需要编写或修改 HIS 前端代码、选择组件、配置动态表格/表单、排查 HIS 组件库用法时使用；不适用于后端开发、需求分析、非 HIS 项目。
version: 1.1.1
last-updated: 2026-12-23
license: MIT
---

# 编码规范与组件使用指南

> 本文档为每次编写代码前的必读规范，明确了组件选型优先级、使用策略和典型场景速查。
> 一些使用习惯，可参考[MEMORY](./MEMORY.md)

## 使用前提（先读）

- **基准项目**：本文档的版本号、引用统计与"本项目使用情况"均以 `his-base-web` 为基准，是截至 2026-12-21 的快照。
- **其他项目以本地为准**：其他 `his-*-web` 项目实际安装的组件库版本可能不同。引用文档中的组件、props、widget 类型前，先核对本地 `package.json` 与 `node_modules` 的实际导出/类型声明；文档与本地版本不一致时以本地版本为准，并在回复中说明差异。
- **版本后缀**：`-prod.N` 为生产发布通道，`-beta.N` 为预发布通道；新需求优先与项目现有版本通道保持一致，跨通道升级前需确认兼容性。
- **"本项目未使用/暂未引入"≠禁止**：这只描述基准项目快照。其他项目确认目标版本支持后可以使用；引入前先评估体积与依赖影响。
- **依赖前提**：组件库为集团内部 npm 包，本 skill 不包含其源码；使用前需已配置公司内网 npm registry。

## 红线清单（必须遵守）

1. **凭据安全**：禁止在代码、配置、文档、示例、日志或对话中写入真实账号、密码、Token、Cookie、密钥或患者/生产数据；示例一律使用占位符。
2. **依赖来源统一**：禁止从 `element-plus` 或 `@element-plus/*` 引入组件/hooks，禁止在 `package.json` 单独安装 `element-plus`；统一使用 `element-plus-his`。
3. **禁止改库源码**：禁止修改 `node_modules` 或把组件库源码复制到业务仓库；需要改组件库时，在组件库仓库提交 MR。
4. **禁止重复造轮子**：已有组件/配置驱动能力可满足时，不得手写等价实现；确需自研按「三、组件选型决策树」逐级判断。
5. **不擅自引入新依赖**：引入文档未登记的第三方库/表格方案（如 `DynamicTableVxe`）前，先确认必要性并登记到本文档。
6. **配置驱动优先**：列表页/表单页优先使用 `DynamicForm` + `DynamicTable` 的 JSON 配置，不在模板中重复手写表单控件与分页逻辑。
7. **事件统一**：`DynamicTable` / `DynamicForm` 的交互统一在 `@notify` 中按 `eventType` / `clickedBtn.eventKey` 分发。
8. **文档同步**：修改组件用法规则或升级组件库时，同步更新对应 reference、版本表与 `CHANGELOG.md`。

---

## 一、可用组件库

| 组件库 | npm 包名 | 当前版本 | 说明 | 详细文档 |
|:------|:---------|:---------|:-----|:---------|
| **his-dynamic-widget** | `his-dynamic-widget` | `0.0.235-beta.0` | 配置驱动的动态组件渲染引擎，提供表格、表单的 JSON 配置渲染 | [USAGE](./references/his-dynamic-widget-USAGE.md) |
| **element-plus-his** | `element-plus-his` | `0.0.161-beta.0` | 基于开源 [Element Plus](https://element-plus.org/) 二次封装的组件库，是上面组件库的底层 UI 依赖 | [USAGE](./references/element-plus-his-USAGE.md) |
| **his-business-widget** | `his-business-widget` | `0.0.252-prod.0` | 业务组件库：上传、地址、规则配置、导入、低代码、打印/报表等 | [USAGE](./references/his-business-widget-USAGE.md) |
| **his-survey-widget** | `his-survey-widget` | `0.0.1-beta.16` | 量表 / 评估问卷组件库：`SurveyDesign` 设计器及数据转换 | [USAGE](./references/his-survey-widget-USAGE.md) |
| **his-emr-widget** | `his-emr-widget` | `0.1.324-prod.0` | 电子病历组件库：病历设计/渲染、护理、体温单、打印/PDF（基准项目暂未引入）| [USAGE](./references/his-emr-widget-USAGE.md) |

> ℹ️ **命名说明**
> - UI 组件库只有一个名字：**`element-plus-his`**（基于开源 `element-plus` 二次封装，注意是 `element` 在前、`his` 在后）。所有 import 必须写 `from 'element-plus-his'`。

---

## 二、全局注册与初始化（main.js 标准写法）

各组件库均以 Vue 插件方式全局注册。其中 `element-plus-his`、`his-dynamic-widget` 为必需基础；`his-business-widget`、`his-survey-widget`、`his-emr-widget` 按项目实际按需注册。注册后 `<el-xxx>`、`<DynamicForm>`、`<DynamicTable>` 等组件模板直接使用无需 import；`ElMessage`/`ElMessageBox` 等函数式 API 与 hooks 仍需从 `element-plus-his` 显式引入。初始化时须注入依赖，否则字典、权限、上传、国际化等功能不可用。

```js
import ElementPlus from 'element-plus-his'
import 'element-plus-his/dist/index.css'
import HisDynamicWidget from 'his-dynamic-widget'
import 'his-dynamic-widget/dist/index.css'

app.use(ElementPlus, {
    locale: i18n.global.messages.value[i18n.global.locale.value],
    size: Cookies.get('size') || 'default'   // large / default / small
})

app.use(HisDynamicWidget, {
    $i18n: i18n,                       // 国际化实例
    $getDict: queryDict,               // 数据字典查询（dictKey 依赖）
    $checkPermi: checkPermi,           // 权限校验（button permission 依赖）
    $queryColumnSetting,               // 列设置持久化
    $saveColumnSetting,
    $queryImportStatus, $queryFailedFile, // 导入状态/失败文件（HisDialogImport 依赖）
    $uploadFilePublic: uploadOssFile,  // 上传方法（来自 his-business-widget/utils/upload.js）
    $staticResourcePrefix: ... + '/static'
})
```

**Vite 配置要点**：`resolve.dedupe` 必须包含 `element-plus-his`，避免组件库与业务项目出现两份 Vue / Element 实例；构建时通常单独分包。

```js
// vite.config.js
dedupe: ['pinia', 'vue', '@vueuse/core', 'element-plus-his']
manualChunks(id) {
    if (id.includes('node_modules/element-plus-his')) return 'element-plus-his'
}
```

### 2.1 组件库依赖关系与升级规则

```
element-plus-his（底层 UI 基础库）
  ├─ his-dynamic-widget（依赖 element-plus-his）
  │    ├─ his-business-widget（peer 依赖 element-plus-his + his-dynamic-widget）
  │    └─ his-survey-widget（peer 依赖 element-plus-his + his-dynamic-widget）
  └─ his-emr-widget（相对独立，需单独注入 PDF/TinyMCE 静态资源）
```

- **成套升级**：`element-plus-his`、`his-dynamic-widget` 与依赖它们的 `his-business-widget` / `his-survey-widget` 应成套评估版本兼容，避免只升其中一个导致 API 不匹配。
- **避免多实例**：`package.json` 中不得出现 `element-plus`；`vite.config.js` 的 `resolve.dedupe` 必须包含 `element-plus-his`，并保持与其他共享依赖（`vue`、`pinia`、`@vueuse/core`）一致。
- **升级验证**：升级组件库后至少回归列表页（`DynamicTable` + 搜索 `DynamicForm`）、弹窗表单、上传、字典下拉与权限按钮。

---

## 三、组件选型决策树

编写代码前，**必须**按以下顺序逐级判断：

```
需要实现某个 UI 功能？
│
├─ 1️⃣  his-dynamic-widget 能否实现？
│       ✅ 能 → 优先使用（表格/表单/搜索/Widget 配置）
│       ❌ 不能 → 继续向下
│
├─ 2️⃣  his-business-widget 能否实现？
│       ✅ 能 → 使用业务组件（上传/地址/规则/导入/低代码等）
│       ❌ 不能 → 继续向下
│
├─ 3️⃣  领域专用库能否实现？
│       ✅ 量表/评估 → his-survey-widget（SurveyDesign）
│       ✅ 电子病历 → his-emr-widget（EmrForm/EmrDesign/体温单等）
│       ❌ 不能 → 继续向下
│
├─ 4️⃣  element-plus-his 能否实现？
│       ✅ 能 → 使用 Elxxx 基础组件
│       ❌ 不能 → 继续向下
│
├─ 5️⃣  能否基于现有组件二次封装？
│       ✅ 能 → 在其基础上封装自定义组件
│       ❌ 不能 → 继续向下
│
└─ 6️⃣  完全自定义组件（最后手段，需评估必要性）
```

**原则：能用配置驱动的，绝不手写模板；能用现有组件的，绝不造轮子。**

---

## 四、典型场景 → 推荐方案速查

| 业务场景 | 推荐方案 | 说明 |
|:---------|:---------|:-----|
| 列表页（查询 + 分页） | `DynamicForm`（搜索）+ `DynamicTable` | JSON 配置驱动，无需写模板；这是项目中最主流的写法 |
| 搜索表单 | `DynamicForm` + `isSearchTool: true` | 搜索/重置按钮由组件自动生成，无需手写按钮 |
| 新增 / 编辑表单 | `DynamicForm` | 配置 `formItems`，支持联动、验证 |
| 行内可编辑表格 | `DynamicTable` + `childWidget` | 单元格内嵌 Widget |
| 表格操作列按钮 | `childWidget.widget: 'buttons'` + `eventKey` | 通过 `@notify` 统一分发事件 |
| 弹窗 / 对话框 | `ElDialog`（element-plus-his）| 搭配 `DynamicForm` 使用 |
| 消息提示 | `ElMessage` / `ElMessageBox` | 统一 API 风格，须从 `element-plus-his` 引入 |
| 下拉 / 树形 / 日期 | `DynamicForm` 中通过 `childWidget` 配置 | widget 字段指定组件类型 |
| 只读详情展示 | `DynamicForm` 的 `text` widget | 或使用 `descriptions` 容器 |
| 数据字典下拉 | `childWidget.dictKey` | 无需手动维护 options 列表 |
| 文件 / 图片上传 | `HisUploadFile` / `HisUploadImage`（business-widget）| 从子路径引入，见 7.x |
| 省市区街道地址 | `HisSelectAddress` / `HisSelectArea` | 多个 `v-model:xxx` 绑定编码与名称 |
| Excel 导入弹窗 | `HisDialogImport` | 全局组件，配合表格页使用 |
| 规则条件配置 | `HisRuleConfig` | 配置 `scene-code`、`v-model` |
| 低代码表单设计/渲染 | `FcDesigner` / `HisLowCodePage` | 从 `low-code.js` 引入 |
| 量表 / 评估项设计 | `SurveyDesign`（survey-widget）| `v-model:design-list`，ref 调 `getSaveData()` |
| 电子病历 / 护理 / 体温单 | `EmrForm` / `EmrNursing` / `EmrTemperatureChart`（emr-widget）| 本项目暂未引入，见 8.x |

> ℹ️ 本项目**未使用** `DynamicTableVxe` / `DynamicTableV2`（全量扫描 0 处引用）。虽然库提供了虚拟滚动表格，但当前业务一律使用 `DynamicTable`；如无明确的性能瓶颈，不要擅自引入 Vxe 方案。

---

## 五、his-dynamic-widget 核心用法速查

### 5.1 常用组件（全局注册，模板直接使用）

| 组件 | 用途 | 项目使用情况 |
|:-----|:-----|:-------------|
| `DynamicTable` | 配置驱动表格 | 核心，几乎所有列表页（100+ 文件）|
| `DynamicForm` | 配置驱动表单 / 搜索表单 | 核心（60+ 文件）|
| `his-empty` | 空状态占位 | 表格默认空插槽已内置，一般无需重复写 |
| `TableToolBar` | 表格工具栏（全屏、列设置等）| 与表格 id 强相关，见注意事项 |

### 5.2 常用 Widget 类型（按项目真实使用频率排序）

| widget 值 | 组件类型 | 典型用途 |
|:----------|:---------|:---------|
| `input` | 文本输入框 | 姓名、账号、关键词搜索（最高频）|
| `select` | 下拉选择 | 状态、类型、分类（最高频）|
| `date-picker` | 日期选择 | 日期、日期范围搜索 |
| `buttons` | 按钮组 | 表格操作列、搜索工具条 |
| `switch` | 开关 | 启用/禁用 |
| `treeselect` | 树形选择 | 部门、组织架构 |
| `input-number` | 数字输入 | 数量、金额、年龄 |
| `text` | 只读文本 | 详情展示 |
| `textarea` | 多行文本 | 备注、描述 |
| `radio` | 单选框 | 性别、支付方式 |
| `checkbox` | 多选框 | 多选标签 |
| `slot` | 自定义插槽 | 需要完全自定义渲染时 |

> 库还支持 `cascader`、`upload`、`image`、`rich-tinymce`、`time-picker` 等类型，但本项目基本未使用，使用前需确认版本支持。

### 5.3 表单字段最小配置模板

```js
// 最简表单项配置
{
  formDataKey: 'fieldName',       // 绑定字段 key（必填）
  labelName: '字段标签',           // 标签文本
  labelWidth: '80px',             // 标签宽度（推荐统一设置）
  childWidget: {
    widget: 'input',              // 组件类型（见上方清单）
    widgetAttrs: {
      placeholder: '请输入',
      clearable: true
    }
  }
}

// 数据字典下拉（无需手动维护 options）
{
  formDataKey: 'gender',
  labelName: '性别',
  childWidget: {
    widget: 'select',
    dictKey: 'patient_basic_gender',   // 由 $getDict 注入后自动加载选项
    widgetAttrs: { clearable: true }
  }
}

// 远程选项：widgetAttrs.options 支持函数（返回 Promise）
{
  formDataKey: 'applicationName',
  labelName: '系统',
  childWidget: {
    widget: 'select',
    widgetAttrs: { options: () => getSystemList(), clearable: true }
  }
}
```

### 5.4 表格列最小配置模板

```js
// 最简列配置
{ prop: 'fieldName', label: '列标题', minWidth: 200, sortable: true }

// 行内编辑（childWidget）
{
  prop: 'enable', label: '启用', width: 100, align: 'center',
  childWidget: { widget: 'switch', widgetAttrs: { activeValue: 1, inactiveValue: 0 } }
}

// 操作列按钮组：eventKey 由 @notify 接收后分发
{
  label: '操作', fixed: 'right', width: '150px',
  childWidget: {
    widget: 'buttons',
    widgetAttrs: {
      align: 'center',
      buttons: [{ name: '编辑', eventKey: 'openAddOrEditDialog', type: 'primary', link: true }]
    }
  }
}

// 搜索表单的搜索/重置按钮（自动渲染）
{ span: 5, isSearchTool: true }
```

### 5.5 统一事件通信 @notify（核心模式）

`DynamicTable` 和 `DynamicForm` 的所有交互都通过 `@notify` 回调统一接收，**不要用组件自带事件逐个监听**。

```js
function handleDynamicTableNotify(params) {
    // 1. 分页事件
    if (['size-change', 'current-change'].includes(params.eventType) && params.page) {
        handlePageChange(params.page)
    }
    // 2. 按钮点击：eventKey 对应业务处理函数名
    if (params.clickedBtn) {
        const eventKey = params.clickedBtn.eventKey || params.clickedBtn.widgetAttrs?.eventKey
        if (handleObj[eventKey]) handleObj[eventKey](params)
    }
}
```

```vue
<DynamicTable
    ref="tableRef"
    :id="tableId"
    v-model="tableData"
    v-model:page="tablePage"
    :columns="tableColumns"
    v-loading="tableLoading"
    @notify="handleDynamicTableNotify"
/>
```

### 5.6 widget-api（跨组件访问 Widget 接口）

需要编程式调用表单/表格内部方法（如校验、重置、获取字段实例）时，用 `v-model:widget-api` 双向绑定：

```vue
<DynamicForm
    ref="dynamicFormRef"
    v-model="formData"
    v-model:widget-api="widgetApi"
    :form-items="formItems"
    :loading="saveLoading"
    @notify="handleDynamicFormNotify"
/>
```

### 5.7 全屏事件监听（useTableToolBarEvent）

`TableToolBar` 的全屏切换通过全局事件广播，根组件统一监听：

```js
import { useTableToolBarEvent } from 'his-dynamic-widget'

useTableToolBarEvent('tableToolBar', (e) => {
    const { formId, tableId, eventName, isTableFullScreen } = e.detail
    if (eventName === 'toggleTableFullScreen') {
        // 切换 document 根节点全屏 class
    }
})
```

### 5.8 配置编写规范

- **字段命名**：`formDataKey`、表格列 `prop` 使用英文驼峰（如 `userName`、`createTime`），不要使用中文或拼音 key。
- **配置组织**：页面配置拆分到 `data/jsonConfig.jsx`（如 `searchFormItems`、`tableColumns`、`dialogFormItems`、`tableButtons`），页面组件只负责数据与事件。
- **响应式类型**：`tableColumns`、`formItems` 等配置用 `ref([...])` 导出，**不要用 `computed`**（会导致表格列异常）；不需要响应式的纯静态常量可直接导出普通数组。
- **唯一标识**：页面内 `DynamicTable` 与 `TableToolBar` 共用的 `id` 必须唯一，不能用固定常量在多个实例间复用。
- **搜索防抖**：按字段实时搜索时对请求做防抖（如 300ms），避免每次输入都触发接口调用。

---

## 六、element-plus-his 核心用法速查

> 当 his-dynamic-widget 无法满足需求时，直接使用以下基础组件。
> 该库基于开源 Element Plus 二次封装，import 来源统一为 `element-plus-his`。

```js
import {
  ElForm, ElFormItem, ElInput, ElSelect, ElOption,
  ElButton, ElDatePicker, ElTimePicker, ElInputNumber,
  ElCheckbox, ElCheckboxGroup, ElRadio, ElRadioGroup,
  ElSwitch, ElTooltip, ElDialog, ElTable, ElTableColumn,
  ElPagination, ElMessage, ElMessageBox, ElNotification, ElLoading,
  ElTag, ElTree, ElUpload, ElTabs, ElTabPane
} from 'element-plus-his'

// 该库还重新导出了 dayjs 与大量 hooks，详见「6.1 Hooks」
import { dayjs, useFormItem, formItemContextKey, useDelayedToggle } from 'element-plus-his'
```

> 组件本身（`<el-button>`、`<el-dialog>` 等）由 `app.use(ElementPlus)` 全局注册，**模板中无需 import**；
> 只有 `ElMessage` / `ElMessageBox` 等函数式 API、JSX 中使用的组件以及 hooks 需要显式 import。

### 6.1 Hooks（从 element-plus-his 引入，勿从 element-plus 引入）

`element-plus-his` 基于开源 Element Plus 二次封装，**内部依赖已打包**，项目无需单独安装 `element-plus`。
所有 hooks / 上下文 key 统一从 `element-plus-his` 引入，不要写成 `from 'element-plus'`（否则会产生两份实例、上下文失效）。

```js
import {
  useFormItem, formItemContextKey,   // 表单项上下文
  useDelayedToggle,                  // 延迟显隐
  dayjs                              // 同时重新导出的日期工具
} from 'element-plus-his'
```

**项目中实际使用的 hooks：**

| Hook / Key | 用途 | 真实使用场景 |
|:-----------|:-----|:-------------|
| `useFormItem()` | 获取当前 `ElFormItem` 上下文（`{ formItem }`）| 自定义表单控件中触发校验，如 `SelectRemote.vue`、`EndTime.vue` |
| `formItemContextKey` | `ElFormItem` 的 inject key | JSX 自定义 slot 中用 `inject()` 获取 formItem 实例 |
| `useDelayedToggle()` | 带延迟的显示/隐藏控制 | 表格单元格悬浮提示，避免频繁触发（`PersonalPermission.vue`）|
| `dayjs` | 日期处理工具（库重新导出）| 排班模板/发布模块的日期计算 |

**① `useFormItem` — 自定义控件触发表单校验**

```vue
<script setup>
import { useFormItem } from 'element-plus-his'
const { formItem } = useFormItem()

// 值变化时按 Element Plus 规范触发 'change' 校验
watch(model, () => {
  if (props.validateEvent) {
    formItem?.validate?.('change').catch((err) => console.error(err))
  }
})
</script>
```

**② `formItemContextKey` — JSX slot 中注入并触发校验**

```jsx
import { inject, defineComponent } from 'vue'
import { ElFormItem, formItemContextKey } from 'element-plus-his'

const slotComp = defineComponent({
  setup() {
    const formItem = inject(formItemContextKey, null)
    // 需要校验时：formItem?.validate('change').catch(() => {})
    return () => <ElFormItem prop={formDataKey} rules={validateRules} />
  }
})
```

**③ `useDelayedToggle` — 延迟显隐（防抖动）**

```js
import { useDelayedToggle } from 'element-plus-his'

const { onOpen: showTooltip, onClose: hideTooltip } = useDelayedToggle({
  showAfter: 200,
  hideAfter: 200,
  open: (data) => { /* 加载并展示浮层内容 */ },
  close: () => { /* 隐藏浮层 */ }
})
// 模板中：onMouseenter={() => showTooltip(scope.row)} onMouseleave={hideTooltip}
```

> **更多可用 hooks**：该库还透传了开源 Element Plus 的通用 hooks（如 `useAttrs`、`useId`、`useNamespace`、`useZIndex`、`useSize`/`useGlobalSize`、`useLocale`、`useModal`、`useProp`、`useTimeout`、`useFocus`、`useDraggable` 等）以及表单相关的 `useFormDisabled`、`useFormSize`、`useFormItemInputId`。按需从 `element-plus-his` 引入即可，保持来源统一。

### 常用场景示例

```js
// 消息提示
ElMessage.success('操作成功')
ElMessage.error('操作失败')

// 确认框
await ElMessageBox.confirm('确定要删除吗？', '提示', {
  confirmButtonText: '确定', cancelButtonText: '取消', type: 'warning'
})
```

```vue
<el-dialog v-model="visible" title="标题" width="600px" :close-on-click-modal="false" :destroy-on-close="true">
  <!-- 内容 -->
  <template #footer>
    <el-button @click="visible = false">取消</el-button>
    <el-button type="primary" @click="handleConfirm">确定</el-button>
  </template>
</el-dialog>
```

---

## 七、his-business-widget 核心用法速查

> 业务组件库，提供上传、地址、规则配置、导入、低代码等开箱即用的业务组件。
> 详细文档见 [his-business-widget-USAGE.md](./references/his-business-widget-USAGE.md)。

### 7.1 引入方式与初始化

组件**从子路径按需引入**（主入口只导出默认插件），且需先完成全局注册：

```js
// main.js
import HisBusinessWidget from 'his-business-widget'
app.use(HisBusinessWidget, {
    checkPermi, request, $i18n: i18n, methods: { useSettingsStore }
})

// 业务文件中按子路径引入组件
import { HisUploadFile, HisUploadImage } from 'his-business-widget/upload-file.js'
import { HisSelectAddress, HisSelectArea } from 'his-business-widget/select-address.js'
import { HisRuleConfig } from 'his-business-widget/rule-config.js'
import { FcDesigner, HisLowCodePage, formCreate } from 'his-business-widget/low-code.js'
import { uploadOssFile } from 'his-business-widget/utils/upload.js'
```

### 7.2 常用组件速查

| 组件 | 子路径 | 关键点 |
|:-----|:-------|:-------|
| `HisUploadFile` / `HisUploadImage` | `upload-file.js` | `v-model` 绑定 URL；配 `limit`/`file-size`/`file-type`/`upload-obj` |
| `HisSelectAddress` | `select-address.js` | 多个 `v-model:province-code`/`...-name`；`area-level` 控制层级 |
| `HisSelectArea` | `select-area.js` | `v-model` + `v-model:label`；支持 `multiple`/`filterable`/`parent-code` |
| `HisRuleConfig` | `rule-config.js` | `v-model` 规则条件 + `scene-code` + `show-group` |
| `HisDialogImport`（全局）| — | 导入弹窗，列表页 Excel 导入用 |
| `HisLowCodePage` / `FcDesigner` | `low-code.js` | 低代码表单设计 / 渲染 |

```vue
<!-- 上传示例 -->
<HisUploadFile
  v-model="form.channelImageUrl"
  :limit="1"
  :file-size="500" size-unit="KB"
  :file-type="['png', 'jpg', 'jpeg']"
  :upload-obj="uploadObj"
  :is-public="true"
/>

<!-- 地址四级联动示例 -->
<HisSelectAddress
  v-model:province-code="form.provinceCode"
  v-model:province-name="form.provinceName"
  v-model:city-code="form.cityCode"
  v-model:city-name="form.cityName"
  v-model:district-code="form.districtCode"
  v-model:district-name="form.districtName"
  :area-level="4"
/>
```

> ⚠️ `his-empty`、`his-input-number` 等 `his-` 前缀全局组件来自 **his-dynamic-widget**，不属本库，注意区分。

---

## 八、领域组件库速查（量表 / 电子病历）

### 8.1 his-survey-widget（量表 / 评估问卷）

> 本项目在「评分评估模型」模块使用。详细文档见 [his-survey-widget-USAGE.md](./references/his-survey-widget-USAGE.md)。

```js
// main.js 注册
import HisSurveyWidget from 'his-survey-widget'
import 'his-survey-widget/dist/index.css'
app.use(HisSurveyWidget, { $i18n: i18n, $getDict: queryDict, $request: request })

// 业务中使用
import { SurveyDesign, processApiDataToDesignData, processDesignDataToApiData } from 'his-survey-widget'
```

- `SurveyDesign`：设计器，`v-model:design-list` 绑定设计数据，`design-title` 标题，`is-detail` 只读；ref 调 `getSaveData()` 取提交数据。
- 接口数据与设计数据须用 `processApiDataToDesignData` / `processDesignDataToApiData` 转换，不可混用。

### 8.2 his-emr-widget（电子病历）

> ⚠️ 本项目**暂未引入**，兄弟项目（his-main-web / his-workstation-web）在用。详细文档见 [his-emr-widget-USAGE.md](./references/his-emr-widget-USAGE.md)。

```js
import { EmrForm, EmrFormInp, EmrFormRecord, EmrNursing, EmrTemperatureChart, setConfig } from 'his-emr-widget'

// 初始化：app.use(HisEmrWidget, { checkPermi, request, lang, t, tinymceUrl, pdfjsSrc, pdfjsWorkSrc })
// 运行期配置：setConfig({ campusName }) / setConfig({ systemConfigs })
```

- 常用组件：`EmrDesign`（模板设计）、`EmrForm`/`EmrFormInp`/`EmrFormRecord`（病历渲染）、`EmrNursing`（护理）、`EmrTemperatureChart`/`LaborChart`（体温单/产程图）、`BatchPrintSelectDialog`（批量打印）。
- 库体积约 2.7MB，推荐用 Vite alias + shim 做懒加载，避免进入首屏包；懒加载时用缓存回放 `setConfig`。

---

## 九、自定义组件规范

> 只有在 his-dynamic-widget、his-business-widget、element-plus-his 及各领域库均无法满足需求时，才考虑自定义组件。

### 9.1 优先二次封装

```
✅ 正确：基于现有组件库（element-plus-his / his-business-widget）的组件进行封装扩展
❌ 错误：完全从零手写一个已有类似实现的组件
```

### 9.2 自定义组件命名规范

- 组件文件：`KebabCase`，如 `health-check-item.vue`
- 组件名称：`PascalCase`，如 `HealthCheckItem`
- 放置目录：`src/components/` 或业务模块的 `components/` 子目录

### 9.3 自定义组件必须满足

- 支持 `v-model` 双向绑定（使用 `defineModel` 或 `props/emits`）
- Props 有明确的类型定义和默认值
- 支持 `disabled`、`readonly` 等通用状态
- 对外暴露必要的事件（`change`、`blur` 等）

---

## 十、注意事项

1. **每次编写代码前必须先阅读本文档**，确认组件选型路径
2. UI 组件库包名是 `element-plus-his`（基于开源 element-plus 二次封装）
3. 优先使用 JSON 配置驱动（`his-dynamic-widget`），减少模板代码
4. 列表页标准组合：`DynamicForm`（`isSearchTool: true`）+ `DynamicTable` + `@notify`
5. 表格交互统一在 `@notify` 中按 `eventType` / `clickedBtn.eventKey` 分发，不要逐事件写监听
6. 需要数据字典时，通过 `childWidget.dictKey` 配置（依赖初始化注入 `$getDict`），无需手动维护选项列表
7. 弹窗内的表单推荐搭配 `DynamicForm` + `ElDialog` 使用
8. `DynamicTable` 的默认空插槽已使用 `<his-empty />`，不需要重复使用
9. `DynamicTable` / `TableToolBar` / `DynamicForm` 一起使用时，绑定的 `id` / `table-id` / `form-id` 必须唯一；且 `columns` 不允许用 `computed` 计算获取，只能用 `ref` 响应式
10. `DynamicTableVxe` / `DynamicTableV2` 基准项目未使用；仅在确有性能瓶颈并完成评估后引入，不要默认使用
11. 组件初始化依赖 `main.js` 注入的 `$getDict` / `$checkPermi` / `$staticResourcePrefix` 等，新建项目时务必完整移植
12. `his-business-widget` 组件从子路径引入，且必须先 `app.use(HisBusinessWidget, { checkPermi, request, $i18n, methods })` 注册；`uploadOssFile` 同时被注入为动态组件的 `$uploadFilePublic`
13. `his-survey-widget` 的接口数据与设计数据须用 `processApiDataToDesignData` / `processDesignDataToApiData` 转换，不要直接混用
14. `his-emr-widget` 基准项目暂未引入；其他项目如接入需注入 PDF/TinyMCE 静态资源，并优先做懒加载（体积约 2.7MB）
15. 编写代码前先核对本地 `package.json` 中组件库版本，与本文档不一致时以本地版本为准
16. 不允许修改 `node_modules` 或复制组件库源码到业务仓库，需要改库时在组件库仓库提交 MR
17. 引入本文档未登记的第三方库或新组件方案前，先确认必要性并登记到本文档
18. 示例与文档中禁止出现真实账号、密码、Token、内网凭据或患者数据

---

## 十一、文档维护

- 本文档与 `references/*-USAGE.md` 面向集团内部开源，维护规则见仓库根目录 `CONTRIBUTING.md`。
- 组件库发布不兼容变更或新增组件能力时，同一迭代内同步更新版本表、对应 reference 与 `CHANGELOG.md`。
- 各 reference 头部的"快照信息"（基准项目、版本、更新日期、统计范围）应随更新同步修改；过期信息以本地实际版本为准。
- 每季度复核一次版本表与"使用情况/引用统计"描述。
- 安全事件按仓库根目录 `SECURITY.md` 处理。
