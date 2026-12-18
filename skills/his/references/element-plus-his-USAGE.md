# element-plus-his 基础组件库文档

> 本文档记录 `element-plus-his` 的架构和使用方法。该库基于开源 [Element Plus](https://element-plus.org/) 二次封装，是 his-dynamic-widget 的底层 UI 依赖。
>
> - **npm 包名 / import 路径**：`element-plus-his`（当前版本 `0.0.161-beta.0`，注意是 `element` 在前、`his` 在后）。所有 import 统一写 `from 'element-plus-his'`。
> - 全局引入：`import ElementPlus from 'element-plus-his'` + `import 'element-plus-his/dist/index.css'`，并在 `main.js` 中 `app.use(ElementPlus, { locale, size })`；模板中的 `<el-xxx>` 组件无需单独 import。

---

## 一、项目架构

### 1.1 Monorepo 结构

```
element-plus-his/
├── packages/
│   ├── components/          # 组件源码
│   ├── theme-chalk/          # SCSS 样式源码
│   ├── hooks/               # 组合式函数
│   ├── utils/               # 工具函数
│   ├── directives/          # 指令
│   └── index.ts             # 统一导出
├── .dumi/                    # 文档配置
├── docs/                     # 组件文档
└── package.json
```

### 1.2 组件分类

```
packages/components/
├── components/               # Element Plus 组件二次封装
│   ├── table/
│   ├── form/
│   ├── tree/
│   ├── cascader/
│   └── ...
├── index.ts                 # 全量导出
└── package.json
```

---

## 二、组件导出

```typescript
// 按需引入
import {
  ElForm,
  ElFormItem,
  ElTable,
  ElTableColumn,
  ElInput,
  ElSelect,
  ElOption,
  ElButton,
  ElDatePicker,
  ElDialog,
  ElPagination,
  ElCard,
  ElMessage,
  ElMessageBox,
  ElTooltip,
  ElIcon,
  ElRadio,
  ElRadioGroup,
  ElCheckbox,
  ElCheckboxGroup,
  ElSwitch,
  ElInputNumber,
  ElTree,
  ElTreeSelect,
  ElUpload,
  ElColorPicker,
  ElSlider,
  ElDropdown,
  ElTabs,
  ElTabPane,
  ElTag,
  ElBadge,
  ElAvatar,
  ElEmpty,
  ElLoading,
  ElScrollbar
} from 'element-plus-his'
```

> 注意：`<el-button>`、`<el-dialog>` 等组件已由 `app.use(ElementPlus)` 全局注册，模板中无需 import；只有 `ElMessage`/`ElMessageBox` 等函数式 API、JSX 内使用的组件和 hooks 才需要显式引入。

### 2.1 Hooks 与上下文

`element-plus-his` 基于开源 Element Plus 二次封装并内置其依赖，**项目无需单独安装 `element-plus`**。
所有 hooks、上下文 key 与 `dayjs` 统一从 `element-plus-his` 引入，**不要从 `element-plus` 引入**（否则会产生两份实例，导致注入上下文失效）。

```js
import {
  useFormItem, useFormItemInputId,        // 表单项上下文
  formContextKey, formItemContextKey,     // inject key
  useFormDisabled, useFormSize,           // 表单状态透传
  useDelayedToggle,                       // 延迟显隐
  dayjs                                   // 重新导出的日期工具
} from 'element-plus-his'
```

**下表为项目中实际使用的 hooks：**

| Hook / Key | 说明 | 用法 |
|:-----------|:-----|:-----|
| `useFormItem()` | 返回 `{ formItem }`，拿到所在 `ElFormItem` 实例 | 自定义控件值变化时调用 `formItem?.validate('change')` 触发校验 |
| `formItemContextKey` | `ElFormItem` 的 provide/inject key | JSX slot 中 `inject(formItemContextKey, null)` 拿到 formItem |
| `useDelayedToggle()` | 带 `showAfter`/`hideAfter` 延迟的开关控制 | 返回 `{ onOpen, onClose }`，用于 tooltip/popover 防抖 |

```js
// ① 自定义表单控件触发校验
import { useFormItem } from 'element-plus-his'
const { formItem } = useFormItem()
watch(model, () => {
  if (props.validateEvent) formItem?.validate?.('change').catch(() => {})
})

// ② JSX slot 注入 formItem
import { inject } from 'vue'
import { formItemContextKey } from 'element-plus-his'
const formItem = inject(formItemContextKey, null)
formItem?.validate?.('change')

// ③ 延迟显隐（避免悬浮抖动）
import { useDelayedToggle } from 'element-plus-his'
const { onOpen, onClose } = useDelayedToggle({
  showAfter: 200, hideAfter: 200,
  open: () => { /* 加载浮层数据 */ },
  close: () => { /* 清理 */ }
})
```

**更多可用 hooks**（库主入口已透出，按需使用）：`useAttrs`、`useId`、`useLocale`/`translate`、`useNamespace`、`useZIndex`、`useSize`/`useGlobalSize`、`usePopper`、`useTeleport`、`useFocus`、`useModal`、`useDraggable`、`useTimeout`、`useThrottleRender`、`useEmptyValues`、`useEscapeKeydown`、`useFloating`、`useComposition` 等。

---

## 三、Table 表格

### 3.1 基础用法

```jsx
<template>
  <el-table :data="tableData" border stripe>
    <el-table-column prop="name" label="姓名" width="120" />
    <el-table-column prop="status" label="状态" align="center">
      <template #default="{ row }">
        <el-tag :type="row.status === 1 ? 'success' : 'info'">
          {{ row.status === 1 ? '启用' : '禁用' }}
        </el-tag>
      </template>
    </el-table-column>
    <el-table-column label="操作" width="150">
      <template #default="{ row }">
        <el-button type="primary" link @click="handleEdit(row)">编辑</el-button>
      </template>
    </el-table-column>
  </el-table>
</template>
```

### 3.2 Element Plus Table Props

```typescript
// 核心属性
data: any[]                      // 表格数据
border: boolean                   // 边框
stripe: boolean                   // 斑马纹
height: string | number          // 固定高度
max-height: string | number       // 最大高度
show-header: boolean              // 显示表头
row-key: string | Function        // 行数据的 key
tree-props: { children: string }  // 树形数据配置

// 事件
@selection-change                 // 选择变化
@sort-change                      // 排序变化
@cell-click                       // 单元格点击
@row-click                        // 行点击
@header-click                     // 表头点击
```

---

## 四、Form 表单

### 4.1 基础用法

```jsx
<template>
  <el-form ref="formRef" :model="formData" :rules="rules" label-width="100px">
    <el-form-item label="用户名" prop="username">
      <el-input v-model="formData.username" placeholder="请输入" clearable />
    </el-form-item>
    <el-form-item label="密码" prop="password">
      <el-input v-model="formData.password" type="password" show-password />
    </el-form-item>
  </el-form>
</template>
```

### 4.2 Element Plus Form Props

```typescript
// 核心属性
model: object                     // 表单数据
rules: object                    // 验证规则
label-position: string           // 标签位置 ('left' | 'right' | 'top')
label-width: string | number      // 标签宽度
label-suffix: string             // 标签后缀
disabled: boolean               // 禁用所有表单
validate-on-rule-change: boolean  // 规则变化时验证

// 方法
validate(): Promise              // 验证表单
validateField(props): Promise    // 验证字段
resetFields()                   // 重置表单
clearValidate(props?)           // 清除验证
scrollToField(prop)             // 滚动到字段
```

---

## 五、Dialog 对话框

```jsx
<template>
  <el-dialog
    v-model="visible"
    title="标题"
    width="600px"
    :close-on-click-modal="false"
    :destroy-on-close="true"
  >
    <span>对话框内容</span>
    <template #footer>
      <el-button @click="visible = false">取消</el-button>
      <el-button type="primary" @click="handleConfirm">确定</el-button>
    </template>
  </el-dialog>
</template>
```

---

## 六、Message 消息提示

```javascript
import { ElMessage } from 'element-plus-his'

// 成功提示
ElMessage.success('操作成功')

// 错误提示
ElMessage.error('操作失败')

// 警告提示
ElMessage.warning('警告信息')

// 信息提示
ElMessage.info('提示信息')

// 可配置
ElMessage({
  message: '这是一条提示',
  type: 'success',         // 'success' | 'warning' | 'info' | 'error'
  duration: 3000,          // 显示时间 ms
  showClose: true,         // 显示关闭按钮
  center: false,           // 居中显示
  offset: 20               // 偏移量
})

// 关闭所有
ElMessage.closeAll()
```

---

## 七、MessageBox 消息确认框

```javascript
import { ElMessageBox } from 'element-plus-his'

// 确认框
await ElMessageBox.confirm('确定要删除吗？', '提示', {
  confirmButtonText: '确定',
  cancelButtonText: '取消',
  type: 'warning'
})

// 警告框
await ElMessageBox.alert('警告信息', '警告', { type: 'warning' })

// 输入框
const { value } = await ElMessageBox.prompt('请输入名称', '输入', {
  confirmButtonText: '确定',
  cancelButtonText: '取消',
  inputPattern: /.+/,
  inputErrorMessage: '不能为空'
})
```

---

## 八、常用组件使用速查

### 8.1 Input 输入框

```jsx
<el-input
  v-model="value"
  type="text"              // text/password/textarea
  placeholder="请输入"
  clearable
  :disabled="false"
  :readonly="false"
  maxlength="50"
  show-word-limit
  prefix-icon="Search"
  suffix-icon="Edit"
  show-password
/>
```

### 8.2 Select 选择器

```jsx
<el-select v-model="value" placeholder="请选择" clearable filterable multiple collapse-tags>
  <el-option
    v-for="item in options"
    :key="item.value"
    :label="item.label"
    :value="item.value"
    :disabled="item.disabled"
  />
</el-select>
```

### 8.3 DatePicker 日期选择

```jsx
<el-date-picker
  v-model="value"
  type="date"              // date/daterange/month/year/week/datetime/datetimerange
  format="YYYY-MM-DD"
  value-format="YYYY-MM-DD"
  placeholder="选择日期"
  clearable
  disabled-date={(time) => time.getTime() < Date.now()}
  :shortcuts="[{ text: '今天', value: new Date() }]"
/>
```

### 8.4 Tree 树形控件

```jsx
<el-tree
  :data="treeData"
  :props="{ label: 'name', children: 'children' }"
  node-key="id"
  check-strictly           // 勾选时不关联父子
  default-expand-all        // 默认展开全部
  :expand-on-click-node="false"
  @node-click="handleNodeClick"
  @check="handleCheck"
/>
```

### 8.5 Upload 上传

```jsx
<el-upload
  action="/api/upload"
  :file-list="fileList"
  :auto-upload="true"
  :limit="5"
  accept=".pdf,.doc,.docx"
  :on-success="handleSuccess"
  :on-error="handleError"
  :on-remove="handleRemove"
  drag
>
  <el-icon><upload-filled /></el-icon>
  <span>将文件拖到此处，或<em>点击上传</em></span>
</el-upload>
```

---

*文档结束*
