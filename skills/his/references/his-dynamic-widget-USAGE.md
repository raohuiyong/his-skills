# his-dynamic-widget 动态组件库使用文档

> 本文档详细记录 his-dynamic-widget 动态组件库的完整使用方法，支持基于 JSON 配置动态渲染表格和表单。
> 

---

## 目录

- **[一、项目概述与架构](#一项目概述与架构)**
- **[二、快速开始](#二快速开始)**
- **[三、DynamicTable 表格组件](#三dynamictable-表格组件)**
- **[四、DynamicTableVxe 高级表格组件](#四dynamictablevxe-高级表格组件)**
- **[五、DynamicForm 表单组件](#五dynamicform-表单组件)**
- **[六、Field Widget 字段组件（完整清单）](#六field-widget-字段组件完整清单)**
- **[七、Container Widget 容器组件](#七container-widget-容器组件)**
- **[八、Widget API 编程接口](#八widget-api-编程接口)**
- **[九、业务使用模式（his-base-web）](#九业务使用模式his-base-web)**
- **[十、TemplateRender 业务渲染引擎](#十templaterender-业务渲染引擎)**
- **[十一、附录与配置参考](#十一附录与配置参考)**

---

## 一、项目概述与架构

### 1.1 项目定位

`his-dynamic-widget` 是基于 Vue 3 + Element Plus 的**动态组件渲染引擎**，核心价值在于：
- **配置驱动**：通过 JSON 对象描述 UI 界面，无需编写 Vue 组件代码
- **双重渲染引擎**：支持 Element Plus 原生表格和 VXE 高级表格（支持虚拟滚动）
- **Widget 体系**：将 UI 原子化为 Field Widget（字段组件）和 Container Widget（容器组件）
- **双向绑定**：支持 v-model 数据绑定和响应式更新

### 1.2 三层架构

```
his-base-web (业务项目)
    ├── TemplateRender - 业务页面渲染入口
    ├── jsonConfig.jsx - 业务配置：formItems、tableColumns、按钮
    ├── useBtnEventHandle - 业务事件处理
    └── 自定义插槽和业务逻辑
            ↓
his-dynamic-widget (动态组件库)
    ├── DynamicForm - 表单渲染引擎
    ├── DynamicTable - Element Plus 表格
    ├── DynamicTableVxe - VXE 高级表格（虚拟滚动）
    ├── Field Widgets - 40+ 字段组件
    └── Container Widgets - 容器组件
            ↓
element-plus-his (基础组件库)
    ├── Element Plus 官方组件封装
    ├── 医疗行业专用组件
    └── 主题定制
```

### 1.3 核心文件结构

```
his-dynamic-widget/src/
├── dynamic-table.jsx          # Element Plus 表格 (43.49 KB)
├── dynamic-table-vxe.jsx      # VXE 高级表格 (55.6 KB) ⭐核心
├── dynamic-table-v2.jsx       # V2 版本表格 (42.62 KB)
├── dynamic-form.jsx           # 表单渲染引擎 (42.41 KB) ⭐核心
├── table-props.js             # 表格 Props 定义
├── common/
│   └── constants.js           # 注入数据 key
├── hooks/
│   ├── useWidgetBase.js       # Widget 基类 Hook
│   └── useLocale.js           # 国际化 Hook
├── utils/
│   └── validate.js            # 验证工具
└── widgets/
    ├── index.js               # Widget 注册与解析 ⭐核心
    ├── dynamic-widget.jsx     # 动态组件分发器 ⭐核心
    ├── field-widget/          # 字段组件 (40+ 个)
    │   ├── input/             # 文本输入
    │   ├── textarea/           # 多行文本
    │   ├── input-number/       # 数字输入
    │   ├── select/             # 下拉选择
    │   ├── treeselect/         # 树形选择
    │   ├── cascader/           # 级联选择
    │   ├── checkbox/           # 多选框
    │   ├── radio/              # 单选框
    │   ├── switch/             # 开关
    │   ├── date-picker/        # 日期选择
    │   ├── datetime/           # 日期时间
    │   ├── time-picker/        # 时间选择
    │   ├── time-select/        # 时间段
    │   ├── upload/             # 文件上传
    │   ├── image/              # 图片上传
    │   ├── color/              # 颜色选择
    │   ├── slider/             # 滑块
    │   ├── rich-tinymce/       # 富文本
    │   ├── text/               # 纯文本
    │   ├── buttons/            # 按钮组
    │   └── ... (持续增加中)
    └── container-widget/       # 容器组件
        ├── form-item/          # 表单项容器
        ├── auto-layout-row-col/ # 自动行列布局 ⭐核心
        ├── table-item/         # 表格项容器
        ├── tabs-collapse/       # 标签页折叠容器
        └── descriptions/       # 描述列表
```

### 1.4 依赖关系

```json
{
  "dependencies": {
    "vue": "^3.x",
    "element-plus-his": "...",    // 基础 UI 组件库（基于开源 Element Plus 二次封装）
    "vxe-table": "^4.18.x",          // VXE 高级表格
    "vxe-pc-ui": "^4.13.x",          // VXE UI 组件
    "lodash-es": "^4.x",             // 工具库
    "@vueuse/core": "^9.x"           // Vue 组合式工具
  }
}
```

---

## 二、快速开始

### 2.1 安装

```bash
# 在业务项目中安装
npm install his-dynamic-widget element-plus-his
```

### 2.2 引入

```jsx
// 全局引入
import HisDynamicWidget from 'his-dynamic-widget'
import 'his-dynamic-widget/dist/style.css'
app.use(HisDynamicWidget)

// 按需引入
import { DynamicTable, DynamicForm } from 'his-dynamic-widget'
```

### 2.3 最简示例

```jsx
<template>
  <div>
    <!-- 搜索表单 -->
    <DynamicForm
      :form-items="searchFormItems"
      v-model="searchData"
      @notify="handleFormNotify"
    />
    
    <!-- 数据表格 -->
    <DynamicTable
      :columns="tableColumns"
      v-model="tableData"
      :page="pageData"
      @notify="handleTableNotify"
    />
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import DynamicForm from 'his-dynamic-widget/DynamicForm'
import DynamicTable from 'his-dynamic-widget/DynamicTable'

// 搜索表单配置
const searchFormItems = ref([
  { formDataKey: 'name', labelName: '姓名',
    childWidget: { widget: 'input', widgetAttrs: { clearable: true }}},
  { formDataKey: 'status', labelName: '状态',
    childWidget: { widget: 'select', widgetAttrs: { 
      options: [{ label: '启用', value: 1 }, { label: '禁用', value: 0 }],
      clearable: true 
    }}}
])

// 表格列配置
const tableColumns = ref([
  { prop: 'name', label: '姓名', sortable: true },
  { prop: 'status', label: '状态', 
    render: (h, { row }) => row.status === 1 ? '启用' : '禁用' },
  { prop: 'operation', label: '操作', slot: 'operation' }
])

const searchData = reactive({})
const tableData = ref([])
const pageData = reactive({ page_num: 1, page_size: 20, total_num: 0 })

function handleFormNotify({ eventType, formDataKey, event }) {
  if (eventType === 'change') {
    console.log('字段变化:', formDataKey, event)
  }
}

function handleTableNotify({ eventType, args, value }) {
  switch (eventType) {
    case 'selection-change': console.log('选中:', value); break
    case 'sort-change': console.log('排序:', args); break
    case 'cell-click': console.log('单元格:', args); break
  }
}
</script>
```

---

## 三、DynamicTable 表格组件

### 3.1 三个表格实现对比

| 特性 | DynamicTable | DynamicTableVxe | DynamicTableV2 |
|:-----|:-------------|:----------------|:---------------|
| **底层引擎** | Element Plus `el-table` | VXE Table | Element Plus `el-table` |
| **虚拟滚动** | ❌ 不支持 | ✅ 内置 `virtualYConfig` | ❌ 不支持 |
| **单元格编辑** | ✅ childWidget | ✅ childWidget | ✅ childWidget |
| **行高配置** | ✅ rowLineHeight | ✅ 行级 `rowHeight` | ✅ |
| **合并单元格** | ✅ tableSpan | ✅ tableSpan + spanMethod | ✅ tableSpan |
| **右键菜单** | ❌ | ✅ 内置 | ❌ |
| **列拖拽** | ✅ header-dragend | ✅ 列宽拖拽事件 | ✅ |
| **推荐场景** | 一般列表页 | **大数据量（>1000行）** | 通用列表页 |
| **文件大小** | 43.49 KB | 55.6 KB | 42.62 KB |

**选择建议**：
- 数据量 < 1000 行：使用 `DynamicTable`（Element Plus 原生体验）
- 数据量 > 1000 行：使用 `DynamicTableVxe`（虚拟滚动，流畅渲染）
- 特殊场景：使用 `DynamicTableV2`（兼容版本）

### 3.2 Props 完整配置

```typescript
interface DynamicTableProps {
  // ========== 核心配置 ==========
  id?: string                        // 表格唯一标识，用于列配置保存
  rowKey?: string                    // 行数据 Key，默认 'id'
  columns?: ColumnConfig[]            // 表格列配置数组
  modelValue?: any[]                 // 表格数据 v-model
  
  // ========== 分页配置 ==========
  page?: {                           // 分页数据
    page_num: number                 // 当前页码
    page_size: number                // 每页条数
    total_num: number                // 总条数
  }
  pagination?: {                     // 分页组件配置
    align?: 'left' | 'center' | 'right'
    size?: 'large' | 'medium' | 'small' | 'default'
    background?: boolean
    pageSizes?: number[]            // 默认 [10, 20, 30, 40, 50, 100, 200]
    layout?: string                  // 默认 'total, sizes, prev, pager, next, jumper'
  }
  pageAlign?: string                 // 分页对齐方式，默认 'right'
  
  // ========== 样式配置 ==========
  alignWhole?: string               // 单元格内容对齐，默认 'left'
  headerAlign?: string              // 表头对齐方式，默认 ''
  showOverflowTooltip?: boolean     // 文字溢出显示 Tooltip，默认 true
  rowLineHeight?: string            // 表格行高，默认 '24'
  rowHoverBgColor?: string          // 行 hover 背景色
  showTopSlotBorder?: boolean       // 显示顶部插槽边框，默认 false
  showErrorTipText?: boolean        // 显示错误提示文本，默认 false
  isHisStyle?: boolean              // HIS 系统风格，默认 true
  
  // ========== 加载状态 ==========
  loading?: boolean                 // 加载状态
  
  // ========== 选择配置 ==========
  singleSelection?: any             // 单选 v-model（行 ID 或行对象）
  
  // ========== 合并单元格 ==========
  tableSpan?: TableSpanItem[]       // 合并配置数据
  
  // ========== 表格框选 ==========
  isUseTableSelection?: boolean     // 是否使用表格框选，默认 false
  
  // ========== 表格内表单验证 ==========
  isTipError?: boolean              // 单元格内表单是否显示错误提示，默认 true
  
  // ========== 行禁用 ==========
  disabledRow?: Function            // 禁用行函数，参数 (row, rowIndex, column)
  
  // ========== 行/单元格样式 ==========
  rowStyle?: Function                // 行样式函数
  cellStyle?: Function              // 单元格样式函数
  rowClassName?: Function            // 行类名函数
  cellClassName?: Function           // 单元格类名函数
  headerCellClassName?: Function    // 表头单元格类名函数
  
  // ========== 高级配置（透传 VXE） ==========
  'span-method'?: Function           // VXE 合并方法
  
  // ========== API ==========
  widgetApi?: WidgetApi             // 组件 API 对象
}
```

### 3.3 Column 列配置（详细）

```typescript
interface ColumnConfig {
  // ========== 基础属性 ==========
  prop?: string                      // 字段名（兼容 field/dataKey）
  field?: string                    // VXE 字段名
  dataKey?: string                  // 别名字段名
  label?: string                    // 列标题
  width?: number | string           // 列宽，如 150 或 '150px'
  minWidth?: number | string        // 最小列宽
  sortable?: boolean                 // 是否可排序
  
  // ========== 对齐与固定 ==========
  align?: 'left' | 'center' | 'right'  // 单元格对齐
  headerAlign?: string              // 表头对齐
  fixed?: boolean | 'left' | 'right'  // 固定列
  
  // ========== 隐藏与权限 ==========
  hidden?: boolean | Function       // 隐藏列
  permission?: string[]             // 权限标识（单）
  permissions?: string[]            // 权限标识（复数）
  checkedInTool?: boolean            // 工具栏列配置是否勾选
  
  // ========== 验证 ==========
  required?: boolean                 // 必填标记（显示红色星号）
  rules?: ValidationRule[]          // 验证规则
  
  // ========== 列类型 ==========
  type?: 'selection' | 'single-selection' | 'index' | 'radio' | 'checkbox' | 'seq' | 'expand'
  
  // ========== 多级表头 ==========
  children?: ColumnConfig[]         // 子列配置（多级表头）
  
  // ========== 单元格渲染（按优先级） ==========
  // 优先级: childWidget > render > cellRender > slot > 默认文本
  childWidget?: ChildWidgetConfig    // 子组件配置（单元格内嵌入表单组件）
  render?: Function                  // JSX 渲染函数 (h, { row, column, $index, ... })
  cellRender?: Function              // 单元格渲染函数
  slot?: string                     // Vue 插槽名（template 使用 #slot）
  headerSlot?: string                // 表头插槽名
  
  // ========== VXE 特有配置 ==========
  showOverflow?: boolean | 'tooltip' | 'ellipsis' | string
  rowHeight?: number | Function     // 行高（动态）
  isTaskMultiLine?: boolean          // 多任务行标记
  
  // ========== 编辑状态 ==========
  editing?: boolean                  // 是否可编辑（行级控制）
  
  // ========== 其他 ==========
  key?: string                      // 列唯一标识
}
```

### 3.4 基础用法（DynamicTable）

```jsx
<template>
  <DynamicTable
    ref="tableRef"
    :id="'user-table'"
    :columns="tableColumns"
    v-model="tableData"
    :page="pageData"
    :loading="loading"
    :align-whole="'center'"
    :header-align="'center'"
    :show-overflow-tooltip="true"
    row-key="id"
    @notify="handleTableNotify"
    @update:page="handlePageChange"
    @update:single-selection="handleSingleSelect"
  >
    <!-- 操作列插槽 -->
    <template #operation="{ row, $index }">
      <el-button type="primary" link @click="handleEdit(row)">编辑</el-button>
      <el-button type="danger" link @click="handleDelete(row, $index)">删除</el-button>
    </template>
  </DynamicTable>
</template>

<script setup>
import { ref, reactive } from 'vue'
import DynamicTable from 'his-dynamic-widget/DynamicTable'

const tableRef = ref(null)
const tableData = ref([])
const loading = ref(false)
const pageData = reactive({ page_num: 1, page_size: 20, total_num: 0 })
const singleSelection = ref(null)

const tableColumns = ref([
  // 复选框列
  { type: 'selection', width: 55, align: 'center' },
  
  // 序号列
  { type: 'index', label: '序号', width: 70, align: 'center' },
  
  // 基础列
  { 
    prop: 'userName', 
    label: '用户名', 
    width: 150, 
    sortable: true,
    fixed: 'left'
  },
  { prop: 'realName', label: '姓名', width: 120, sortable: true },
  { prop: 'phone', label: '手机号', width: 130 },
  { prop: 'email', label: '邮箱', minWidth: 200 },
  
  // 状态列（使用 render 函数）
  {
    prop: 'status',
    label: '状态',
    width: 100,
    align: 'center',
    headerAlign: 'center',
    render: (h, { row }) => {
      const statusMap = { 1: 'success', 0: 'info' }
      const labelMap = { 1: '启用', 0: '禁用' }
      return <el-tag type={statusMap[row.status]}>{labelMap[row.status]}</el-tag>
    }
  },
  
  // 日期列（格式化显示）
  {
    prop: 'createTime',
    label: '创建时间',
    width: 180,
    sortable: true,
    render: (h, { row }) => <span>{row.createTime?.substring(0, 19)}</span>
  },
  
  // 开关列（行内编辑）
  {
    prop: 'enable',
    label: '启用',
    width: 100,
    align: 'center',
    childWidget: {
      widget: 'switch',
      widgetAttrs: { 
        activeValue: 1, 
        inactiveValue: 0 
      }
    }
  },
  
  // 操作列（固定在右侧）
  { prop: 'operation', label: '操作', width: 150, fixed: 'right', slot: 'operation' }
])

function handleTableNotify({ eventType, args, value }) {
  switch (eventType) {
    case 'selection-change':
      console.log('选中行:', value)
      break
    case 'sort-change':
      console.log('排序字段:', args[0]?.prop, '排序方式:', args[0]?.order)
      break
    case 'cell-click':
      console.log('单元格:', args[0]?.column?.label, args[0]?.row)
      break
    case 'row-click':
      console.log('行点击:', args[0])
      break
    case 'cell-dblclick':
      console.log('单元格双击:', args)
      break
    case 'header-cell-click':
      console.log('表头点击:', args[0]?.column)
      break
  }
}

function handlePageChange(newPage) {
  Object.assign(pageData, newPage)
  loadData()
}

function handleSingleSelect(rowId) {
  console.log('单选行ID:', rowId)
}

async function handleEdit(row) {
  console.log('编辑:', row)
}

async function handleDelete(row, index) {
  console.log('删除:', row, '索引:', index)
}

async function loadData() {
  loading.value = true
  try {
    // const resp = await api.getList({ ...pageData, ...searchData })
    // tableData.value = resp.data.list
    // pageData.total_num = resp.data.total
  } finally {
    loading.value = false
  }
}
</script>
```

### 3.5 单元格内嵌表单组件（childWidget）

```jsx
const tableColumns = ref([
  // 输入框单元格
  {
    prop: 'userName',
    label: '用户名',
    width: 180,
    childWidget: {
      widget: 'input',
      widgetAttrs: {
        placeholder: '请输入',
        clearable: true,
        maxlength: 50
      }
    }
  },
  
  // 下拉框单元格
  {
    prop: 'gender',
    label: '性别',
    width: 150,
    childWidget: {
      widget: 'select',
      widgetAttrs: {
        options: [
          { label: '男', value: 'male' },
          { label: '女', value: 'female' }
        ],
        clearable: true
      }
    }
  },
  
  // 数字输入单元格
  {
    prop: 'sortOrder',
    label: '排序',
    width: 120,
    childWidget: {
      widget: 'input-number',
      widgetAttrs: { min: 0, max: 9999, precision: 0 }
    }
  },
  
  // 日期单元格
  {
    prop: 'birthday',
    label: '生日',
    width: 160,
    childWidget: {
      widget: 'date-picker',
      widgetAttrs: {
        type: 'date',
        format: 'YYYY-MM-DD',
        valueFormat: 'YYYY-MM-DD',
        clearable: true
      }
    }
  },
  
  // 开关单元格（可编辑状态）
  {
    prop: 'isVip',
    label: 'VIP',
    width: 100,
    childWidget: {
      widget: 'switch',
      widgetAttrs: {
        activeText: '是',
        inactiveText: '否'
      }
    }
  },
  
  // 带验证的输入框
  {
    prop: 'email',
    label: '邮箱',
    width: 200,
    required: true,
    rules: [
      { required: true, message: '邮箱不能为空', trigger: 'blur' },
      { type: 'email', message: '邮箱格式错误', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入邮箱', clearable: true }
    }
  }
])
```

### 3.6 合并单元格

```jsx
// 方式一：通过 tableSpan 数据
const pageData = reactive({ page_num: 1, page_size: 20, total_num: 0 })

const tableSpan = ref([
  // 合并第1列，第2-3行
  { rowIndex: 1, columnIndex: 0, rowspan: 2, colspan: 1 },
  // 合并第2行，第2-4列
  { rowIndex: 1, columnIndex: 1, rowspan: 1, colspan: 3 },
])

// 方式二：通过 span-method 函数（VXE）
function spanMethod({ row, column, rowIndex, columnIndex }) {
  // 纵向合并：第0列，第0-1行合并
  if (rowIndex === 0 && columnIndex === 0) {
    return { rowspan: 2, colspan: 1 }
  }
  // 横向合并：第0行，第1-2列合并
  if (rowIndex === 0 && columnIndex === 1) {
    return { rowspan: 1, colspan: 2 }
  }
}

<DynamicTableVxe
  :columns="tableColumns"
  :table-span="tableSpan"
  :span-method="spanMethod"
  v-model="tableData"
/>
```

### 3.7 表格事件（@notify 统一接收）

```typescript
function handleTableNotify({ eventType, args, value, multipleSelection, page }) {
  switch (eventType) {
    // ========== 选择事件 ==========
    case 'selection-change':        // 复选框选择变化
      console.log('选中行:', value)
      break
    case 'checkbox-change':         // 单个复选框变化
      console.log('单个复选:', args, '已选:', value)
      break
    case 'checkbox-all':            // 全选/取消全选
      console.log('全选:', args, '已选:', value)
      break
    case 'current-change':          // 单选行变化（VXE）
      console.log('单选行:', value)
      break
      
    // ========== 单元格事件 ==========
    case 'cell-click':              // 单击单元格
      console.log('单元格:', args[0])
      break
    case 'cell-dblclick':          // 双击单元格
      console.log('双击:', args[0])
      break
    case 'cell-mouseenter':         // 鼠标进入单元格
    case 'cell-mouseleave':         // 鼠标离开单元格
    case 'cell-menu':               // 右键单元格菜单
      console.log('单元格菜单:', args)
      break
      
    // ========== 行事件 ==========
    case 'row-click':               // 单击行
      console.log('行:', args[0])
      break
      
    // ========== 表头事件 ==========
    case 'header-cell-click':       // 点击表头单元格
    case 'header-cell-menu':        // 右键表头菜单（VXE）
    case 'column-resizable-change':  // 列宽拖拽变化（VXE）
      console.log('列宽变化:', value)
      break
      
    // ========== 排序和筛选 ==========
    case 'sort-change':            // 排序变化
      console.log('排序:', args)
      break
    case 'filter-change':          // 筛选变化
      console.log('筛选:', args[0])
      break
      
    // ========== 分页事件 ==========
    case 'size-change':            // 每页条数变化
      console.log('分页:', page)
      break
    case 'current-change':         // 当前页变化（VXE）
      console.log('当前页:', page)
      break
      
    // ========== 展开事件 ==========
    case 'toggle-row-expand':       // 展开/收起行（VXE）
      console.log('展开行:', args)
      break
  }
}
```

---

## 四、DynamicTableVxe 高级表格组件

### 4.1 核心特性

DynamicTableVxe 基于 VXE Table 实现，专为大数据量场景设计：

| 特性 | 说明 |
|:-----|:-----|
| **虚拟滚动** | `virtualYConfig` + `virtualXConfig` 内置支持，支持海量数据流畅渲染 |
| **行高配置** | 支持行级动态行高 `rowHeight` |
| **右键菜单** | 内置单元格/行复制菜单 |
| **列配置保存** | 支持拖拽调整列宽并自动保存 |
| **多级表头** | 支持复杂的分组表头 |
| **固定列** | 支持左右固定列 |
| **合并单元格** | 支持 rowspan + colspan |
| **单元格编辑** | 通过 childWidget 嵌入表单组件 |
| **单选/复选** | 支持行级单选 `radio` 和复选 `checkbox` |

### 4.2 Props 扩展

DynamicTableVxe 继承 `table-props.js` 的所有配置，并新增以下：

```typescript
interface DynamicTableVxeProps {
  // VXE 特有
  fixed?: boolean                   // 列文字溢出时固定，默认 true
  columnWidth?: number | string    // 默认列宽，默认 150
  
  // 分页
  pagination?: {
    align?: 'left' | 'center' | 'right'
    size?: 'large' | 'medium' | 'small' | 'default'
    background?: boolean
    pageSizes?: number[]
    layout?: string
  }
}
```

### 4.3 完整用法示例

```jsx
<template>
  <DynamicTableVxe
    ref="vxeTableRef"
    :id="'large-data-table'"
    :columns="tableColumns"
    v-model="tableData"
    :page="pageData"
    :pagination="{
      align: 'right',
      size: 'default',
      background: true,
      pageSizes: [20, 50, 100, 200],
      layout: 'total, prev, pager, next, sizes, jumper'
    }"
    :loading="loading"
    row-key="id"
    :show-overflow-tooltip="true"
    :is-his-style="true"
    @notify="handleTableNotify"
    @radio-change="handleRadioChange"
  >
    <!-- 顶部插槽 -->
    <template #top-left>
      <span class="table-title">用户列表（{pageData.total_num}条）</span>
    </template>
    <template #top-right>
      <el-button type="primary" @click="handleExport">导出</el-button>
    </template>
    
    <!-- 底部插槽 -->
    <template #bottom-left>
      <span>已选中 {multipleSelection.length} 项</span>
    </template>
    
    <!-- 操作列插槽 -->
    <template #operation="{ row }">
      <el-button type="primary" link @click="handleView(row)">查看</el-button>
      <el-button type="primary" link @click="handleEdit(row)">编辑</el-button>
      <el-button type="danger" link @click="handleDelete(row)">删除</el-button>
    </template>
    
    <!-- 空数据插槽 -->
    <template #empty>
      <el-empty description="暂无数据" />
    </template>
  </DynamicTableVxe>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import DynamicTableVxe from 'his-dynamic-widget/DynamicTableVxe'

const vxeTableRef = ref(null)
const tableData = ref([])
const loading = ref(false)
const multipleSelection = ref([])
const pageData = reactive({ page_num: 1, page_size: 50, total_num: 0 })

const tableColumns = ref([
  // VXE 单选列
  { type: 'radio', width: 60, align: 'center', label: '选择' },
  
  // 序号
  { type: 'seq', label: '序号', width: 70 },
  
  // 基础列
  { prop: 'id', label: 'ID', width: 80, sortable: true },
  { prop: 'userName', label: '用户名', width: 150, sortable: true, fixed: 'left' },
  { prop: 'realName', label: '姓名', width: 120 },
  { prop: 'phone', label: '手机号', width: 130 },
  { prop: 'email', label: '邮箱', minWidth: 200 },
  { prop: 'department', label: '部门', width: 150 },
  { prop: 'position', label: '职位', width: 120 },
  { prop: 'city', label: '城市', width: 100 },
  { prop: 'address', label: '地址', minWidth: 200 },
  
  // 状态列
  {
    prop: 'status',
    label: '状态',
    width: 100,
    align: 'center',
    render: (h, { row }) => (
      <el-tag type={row.status === 1 ? 'success' : 'info'}>
        {row.status === 1 ? '启用' : '禁用'}
      </el-tag>
    )
  },
  
  // 日期列
  { prop: 'createTime', label: '创建时间', width: 180, sortable: true },
  { prop: 'updateTime', label: '更新时间', width: 180 },
  
  // 操作列
  { prop: 'operation', label: '操作', width: 180, fixed: 'right', slot: 'operation' }
])

function handleTableNotify({ eventType, args, value }) {
  switch (eventType) {
    case 'selection-change':
      multipleSelection.value = value
      break
    case 'sort-change':
      console.log('排序:', args)
      break
  }
}

function handleRadioChange(row) {
  console.log('单选行:', row)
}

// 暴露的方法
onMounted(() => {
  const api = vxeTableRef.value.widgetApi
  
  // 获取选中行ID列表
  const selectedIds = api.getSelections()
  
  // 获取选中行对象列表
  const selectedRows = api.getSelectionItems()
  
  // 清空选择
  // api.clearSelectionState()
})
</script>
```

### 4.4 VXE 行高动态配置

```jsx
const tableColumns = ref([
  {
    prop: 'description',
    label: '描述',
    // 固定行高
    rowHeight: 60,
    render: (h, { row }) => <span>{row.description}</span>
  },
  {
    prop: 'detail',
    label: '详情',
    // 动态行高（根据数据内容）
    rowHeight: ({ row, rowIndex, column }) => {
      // 根据内容长度动态计算
      const len = (row.detail || '').length
      if (len > 200) return 80
      if (len > 100) return 60
      return 40
    },
    isTaskMultiLine: true  // 标记为多行任务列
  }
])
```

---

## 五、DynamicForm 表单组件

### 5.1 Props 完整配置

```typescript
interface DynamicFormProps {
  // ========== 核心配置 ==========
  formItems?: FormItemConfig[]      // 表单配置数组（必填）
  modelValue?: Record<string, any>  // 表单数据 v-model
  
  // ========== 布局配置 ==========
  formConfig?: {                    // 表单整体配置
    rowWidgetAttrs?: {              // el-row 属性
      gutter?: number               // 栅格间隔，默认 10
    }
  }
  isAutoConvertToRowCol?: boolean   // 自动转换为行列布局，默认 true
  useDefaultCol?: boolean           // 使用默认栅格，默认 false
  itemWidth?: string | number       // 每个表单项的固定宽度
  
  // ========== 搜索相关 ==========
  changeTriggerSearch?: boolean     // change 事件是否触发搜索，默认 true
  
  // ========== 状态 ==========
  loading?: boolean                 // 加载状态
  
  // ========== API ==========
  widgetApi?: WidgetApi             // 组件 API
}
```

### 5.2 FormItem 配置（最核心的配置）

```typescript
interface FormItemConfig {
  // ========== 必填字段 ==========
  formDataKey: string               // 数据字段 key（唯一标识）
  widget: string                    // 组件类型（对应 field-widget 目录名）
  
  // ========== 标签配置 ==========
  labelName?: string                // 标签文本
  labelWidth?: string               // 标签宽度，如 '80px'
  
  // ========== 布局配置 ==========
  isSingleRow?: boolean             // 单独占一行
  isRowRight?: boolean              // 右对齐
  width?: string | number           // 固定宽度，如 '200px'
  span?: number                     // 栅格占比，24分栏制（如 8 表示 1/3）
  col?: {                           // 响应式栅格
    xs?: number                     // < 676px
    sm?: number                     // 676px - 1008px
    md?: number                     // 1008px - 1340px
    lg?: number                     // 1340px - 1672px
    xl?: number                     // 1672px - 2004px
    xxl?: number                    // > 2004px
  }
  
  // ========== 显示控制 ==========
  hidden?: boolean | Function       // 隐藏（函数可访问 formData）
  permission?: string[]             // 权限控制
  permissions?: string[]           // 权限控制（复数）
  
  // ========== 禁用/只读 ==========
  disabled?: boolean                // 禁用
  readonly?: boolean                // 只读
  
  // ========== 必填与验证 ==========
  required?: boolean                // 必填标记（自动生成验证规则）
  rules?: ValidationRule[]          // 自定义验证规则
  
  // ========== 搜索工具 ==========
  isSearchTool?: boolean            // 是否为搜索工具栏
  
  // ========== 组件配置 ==========
  widgetAttrs?: Record<string, any>  // 传递给组件的属性
  childWidget?: ChildWidgetConfig     // 子组件配置
}

// ChildWidgetConfig 子组件配置
interface ChildWidgetConfig {
  widget: string                   // 组件名（input/select/date-picker/...）
  widgetAttrs?: Record<string, any>  // 组件属性
  dictKey?: string                  // 数据字典 key
  props?: Record<string, any>        // 其他配置
}
```

### 5.3 基础表单

```jsx
<template>
  <DynamicForm
    ref="formRef"
    :form-items="formItems"
    v-model="formData"
    :is-auto-convert-to-row-col="true"
    @notify="handleFormNotify"
  />
</template>

<script setup>
import { ref, reactive } from 'vue'
import DynamicForm from 'his-dynamic-widget/DynamicForm'

const formRef = ref(null)
const formData = reactive({
  userName: '',
  realName: '',
  gender: 'male',
  age: 18,
  email: '',
  phone: '',
  birthday: '',
  department: null,
  remark: ''
})

const formItems = ref([
  // ========== 文本输入 ==========
  {
    formDataKey: 'userName',
    labelName: '用户名',
    labelWidth: '80px',
    required: true,
    span: 8,
    childWidget: {
      widget: 'input',
      widgetAttrs: {
        placeholder: '请输入用户名',
        clearable: true,
        maxlength: 30,
        'show-word-limit': true
      }
    }
  },
  
  // ========== 数字输入 ==========
  {
    formDataKey: 'age',
    labelName: '年龄',
    labelWidth: '80px',
    span: 8,
    childWidget: {
      widget: 'input-number',
      widgetAttrs: {
        min: 0,
        max: 150,
        step: 1,
        precision: 0,
        controls: true
      }
    }
  },
  
  // ========== 下拉选择 ==========
  {
    formDataKey: 'gender',
    labelName: '性别',
    labelWidth: '80px',
    span: 8,
    childWidget: {
      widget: 'radio',
      widgetAttrs: {
        options: [
          { label: '男', value: 'male' },
          { label: '女', value: 'female' }
        ]
      }
    }
  },
  
  // ========== 邮箱 ==========
  {
    formDataKey: 'email',
    labelName: '邮箱',
    labelWidth: '80px',
    span: 8,
    required: true,
    rules: [
      { required: true, message: '邮箱不能为空', trigger: 'blur' },
      { type: 'email', message: '邮箱格式错误', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: {
        placeholder: '请输入邮箱',
        clearable: true
      }
    }
  },
  
  // ========== 手机号 ==========
  {
    formDataKey: 'phone',
    labelName: '手机号',
    labelWidth: '80px',
    span: 8,
    rules: [
      { required: true, message: '手机号不能为空', trigger: 'blur' },
      { pattern: /^1[3-9]\d{9}$/, message: '手机号格式错误', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: {
        placeholder: '请输入手机号',
        clearable: true,
        maxlength: 11
      }
    }
  },
  
  // ========== 日期选择 ==========
  {
    formDataKey: 'birthday',
    labelName: '生日',
    labelWidth: '80px',
    span: 8,
    childWidget: {
      widget: 'date-picker',
      widgetAttrs: {
        type: 'date',
        format: 'YYYY-MM-DD',
        valueFormat: 'YYYY-MM-DD',
        placeholder: '选择日期',
        clearable: true
      }
    }
  },
  
  // ========== 树形选择 ==========
  {
    formDataKey: 'department',
    labelName: '部门',
    labelWidth: '80px',
    span: 8,
    childWidget: {
      widget: 'treeselect',
      widgetAttrs: {
        placeholder: '选择部门',
        data: departmentTree,
        nodeKey: 'id',
        checkStrictly: true,
        clearable: true
      }
    }
  },
  
  // ========== 多行文本（单独占一行） ==========
  {
    formDataKey: 'remark',
    labelName: '备注',
    labelWidth: '80px',
    isSingleRow: true,
    childWidget: {
      widget: 'textarea',
      widgetAttrs: {
        placeholder: '请输入备注',
        rows: 3,
        maxlength: 500,
        'show-word-limit': true,
        autosize: { minRows: 2, maxRows: 5 }
      }
    }
  }
])

function handleFormNotify({ eventType, formDataKey, event, widgetValue }) {
  console.log('表单事件:', eventType, formDataKey, event, widgetValue.value)
}

async function handleSubmit() {
  const result = await formRef.value.validate()
  if (result.valid) {
    console.log('提交数据:', formData)
    // await saveData(formData)
  }
}

function handleReset() {
  formRef.value.resetFields()
}
</script>
```

### 5.4 搜索表单

```jsx
const searchFormItems = ref([
  // 关键词搜索
  {
    formDataKey: 'keyword',
    labelName: '关键词',
    labelWidth: '70px',
    span: 6,
    childWidget: {
      widget: 'input',
      widgetAttrs: {
        placeholder: '输入关键词搜索',
        clearable: true,
        'prefix-icon': 'Search'
      }
    }
  },
  
  // 下拉筛选
  {
    formDataKey: 'category',
    labelName: '分类',
    labelWidth: '70px',
    span: 6,
    childWidget: {
      widget: 'select',
      widgetAttrs: {
        placeholder: '全部',
        options: categoryOptions,
        clearable: true,
        filterable: true
      }
    }
  },
  
  // 树形筛选
  {
    formDataKey: 'deptId',
    labelName: '部门',
    labelWidth: '70px',
    span: 6,
    childWidget: {
      widget: 'treeselect',
      widgetAttrs: {
        placeholder: '全部',
        data: deptTree,
        nodeKey: 'id',
        clearable: true,
        checkStrictly: true
      }
    }
  },
  
  // 日期范围
  {
    formDataKey: 'dateRange',
    labelName: '时间',
    labelWidth: '70px',
    span: 6,
    childWidget: {
      widget: 'date-picker',
      widgetAttrs: {
        type: 'daterange',
        startPlaceholder: '开始日期',
        endPlaceholder: '结束日期',
        format: 'YYYY-MM-DD',
        valueFormat: 'YYYY-MM-DD',
        'unlink-panels': true,
        shortcuts: [
          { text: '今天', value: () => { const d = new Date(); d.setHours(0, 0, 0, 0); return [d, d] }},
          { text: '近7天', value: () => { const d = new Date(); d.setDate(d.getDate() - 7); return [d, new Date()] }},
          { text: '近30天', value: () => { const d = new Date(); d.setDate(d.getDate() - 30); return [d, new Date()] }},
          { text: '本月', value: () => { const d = new Date(); d.setDate(1); return [d, new Date()] }}
        ]
      }
    }
  },
  
  // 日期时间范围
  {
    formDataKey: 'timeRange',
    labelName: '时间范围',
    labelWidth: '80px',
    span: 8,
    childWidget: {
      widget: 'datetime',
      widgetAttrs: {
        type: 'datetimerange',
        startPlaceholder: '开始时间',
        endPlaceholder: '结束时间',
        format: 'YYYY-MM-DD HH:mm:ss',
        valueFormat: 'YYYY-MM-DD HH:mm:ss'
      }
    }
  },
  
  // ========== 搜索工具栏 ==========
  // collapseNum: 折叠时显示的搜索项数量
  // collapseStatus: 初始折叠状态，false=展开，true=折叠
  { 
    isSearchTool: true,
    collapseNum: 2,
    collapseStatus: false
  }
])

// 使用搜索表单
<DynamicForm
  :form-items="searchFormItems"
  v-model="searchData"
  :change-trigger-search="true"
  @notify="handleSearchFormNotify"
/>

// 搜索表单事件处理
function handleSearchFormNotify({ eventType, eventKey, formDataKey }) {
  if (eventKey === 'searchTableData') {
    // 点击搜索按钮
    handleSearch()
  } else if (eventKey === 'resetSearchForm') {
    // 点击重置按钮
    handleReset()
  } else if (eventKey === 'collapseSearchForm') {
    // 点击折叠按钮
    collapseStatus.value = !collapseStatus.value
  } else if (eventType === 'change' && changeTriggerSearch) {
    // 下拉等change事件触发搜索
    handleSearch()
  }
}
```

### 5.5 联动表单

```jsx
const formItems = ref([
  // ========== 第一步：选择类型 ==========
  {
    formDataKey: 'accountType',
    labelName: '账户类型',
    labelWidth: '100px',
    required: true,
    span: 8,
    childWidget: {
      widget: 'radio',
      widgetAttrs: {
        options: [
          { label: '个人账户', value: 'personal' },
          { label: '企业账户', value: 'enterprise' },
          { label: '政府机构', value: 'government' }
        ]
      }
    }
  },
  
  // ========== 个人账户专属字段 ==========
  {
    formDataKey: 'personalName',
    labelName: '真实姓名',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'personal',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入真实姓名', clearable: true }
    }
  },
  {
    formDataKey: 'idCard',
    labelName: '身份证号',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'personal',
    rules: [
      { required: true, message: '身份证号不能为空', trigger: 'blur' },
      { pattern: /^\d{17}[\dXx]$/, message: '身份证号格式错误', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入身份证号', clearable: true }
    }
  },
  {
    formDataKey: 'personalPhone',
    labelName: '手机号',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'personal',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入手机号', clearable: true }
    }
  },
  
  // ========== 企业账户专属字段 ==========
  {
    formDataKey: 'companyName',
    labelName: '企业名称',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'enterprise',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入企业名称', clearable: true }
    }
  },
  {
    formDataKey: 'companyCode',
    labelName: '统一信用代码',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'enterprise',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入统一信用代码', clearable: true }
    }
  },
  {
    formDataKey: 'license',
    labelName: '营业执照',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'enterprise',
    childWidget: {
      widget: 'image',
      widgetAttrs: { 
        action: '/api/upload',
        listType: 'picture-card',
        maxCount: 1,
        accept: 'image/*'
      }
    }
  },
  
  // ========== 政府机构专属字段 ==========
  {
    formDataKey: 'govName',
    labelName: '机构名称',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'government',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入机构名称', clearable: true }
    }
  },
  {
    formDataKey: 'govCode',
    labelName: '机构代码',
    labelWidth: '100px',
    required: true,
    span: 8,
    hidden: (v, formData) => formData.accountType !== 'government',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入机构代码', clearable: true }
    }
  }
])
```

### 5.6 栅格布局配置

```jsx
// 默认栅格（24分栏，每行放2个 span=12 的字段）
const formItems = ref([
  { formDataKey: 'field1', labelName: '字段1', span: 12, childWidget: { widget: 'input' }},
  { formDataKey: 'field2', labelName: '字段2', span: 12, childWidget: { widget: 'input' }},
  // 自动换行
  { formDataKey: 'field3', labelName: '字段3', span: 12, childWidget: { widget: 'input' }},
])

// 响应式栅格（不同屏幕宽度不同占比）
const formItems = ref([
  {
    formDataKey: 'name',
    labelName: '姓名',
    col: {
      xxl: 4,   // > 2004px: 占 4/24
      xl: 5,    // 1672-2004px: 占 5/24
      lg: 6,    // 1340-1672px: 占 6/24
      md: 8,    // 1008-1340px: 占 8/24
      sm: 12,   // 676-1008px: 占 12/24
      xs: 24   // < 676px: 占满一行
    },
    childWidget: { widget: 'input' }
  }
])

// 固定宽度（不参与栅格布局）
const formItems = ref([
  { formDataKey: 'code', labelName: '编码', width: '200px', childWidget: { widget: 'input' }},
])

// 单独占一行
const formItems = ref([
  { formDataKey: 'description', labelName: '描述', isSingleRow: true, childWidget: { widget: 'textarea', widgetAttrs: { rows: 4 } }},
])

// 右对齐（通常用于金额等数字字段）
const formItems = ref([
  { formDataKey: 'amount', labelName: '金额', isRowRight: true, childWidget: { widget: 'input-number' }},
])
```

---

## 六、Field Widget 字段组件（完整清单）

### 6.1 组件清单总览

| 组件名 | 说明 | 默认值类型 | 典型场景 |
|:-------|:-----|:----------|:---------|
| **input** | 文本输入框 | String | 姓名、账号、邮箱 |
| **textarea** | 多行文本 | String | 描述、备注、简介 |
| **input-number** | 数字输入 | Number | 数量、金额、年龄 |
| **select** | 下拉选择 | String/Array | 状态、类型、分类 |
| **treeselect** | 树形选择 | Number/String/Array | 部门、组织架构 |
| **cascader** | 级联选择 | Array | 地区、分类层级 |
| **checkbox** | 多选框 | Array | 爱好、标签、权限 |
| **radio** | 单选框 | String | 性别、支付方式 |
| **switch** | 开关 | Boolean | 启用/禁用 |
| **date-picker** | 日期选择 | String | 生日、日期 |
| **datetime** | 日期时间 | String | 创建时间 |
| **time-picker** | 时间选择 | String | 营业时间 |
| **time-select** | 时间段 | String | 上课时间 |
| **upload** | 文件上传 | Object/Array | 附件、文档 |
| **image** | 图片上传 | Object/Array | 头像、证件 |
| **color** | 颜色选择 | String | 颜色标记 |
| **slider** | 滑块 | Number/Array | 透明度、音量 |
| **rich-tinymce** | 富文本 | String | 文章内容 |
| **text** | 纯文本显示 | String | 只读文本 |
| **buttons** | 按钮组 | - | 搜索表单内嵌按钮 |

### 6.2 Input 输入框

```jsx
// 基础输入
{ formDataKey: 'name', labelName: '姓名', childWidget: { widget: 'input', widgetAttrs: {
  placeholder: '请输入', clearable: true, maxlength: 50, 'show-word-limit': true
}}}

// 密码输入
{ formDataKey: 'password', labelName: '密码', childWidget: { widget: 'input', widgetAttrs: {
  type: 'password', showPassword: true, placeholder: '请输入密码'
}}}

// 搜索输入
{ formDataKey: 'keyword', labelName: '关键词', childWidget: { widget: 'input', widgetAttrs: {
  placeholder: '搜索...', clearable: true, 'prefix-icon': 'Search'
}}}

// 带后缀
{ formDataKey: 'url', labelName: '网址', childWidget: { widget: 'input', widgetAttrs: {
  placeholder: '请输入URL', 'prefix-icon': 'Link', 'suffix-icon': 'Edit'
}}}
```

### 6.3 Textarea 多行文本

```jsx
// 基础多行
{ formDataKey: 'description', labelName: '描述', childWidget: { widget: 'textarea', widgetAttrs: {
  placeholder: '请输入描述', rows: 3, maxlength: 500, 'show-word-limit': true
}}}

// 自动高度
{ formDataKey: 'content', labelName: '内容', childWidget: { widget: 'textarea', widgetAttrs: {
  placeholder: '请输入', autosize: { minRows: 2, maxRows: 10 }
}}}
```

### 6.4 Input-Number 数字输入

```jsx
// 基础数字
{ formDataKey: 'quantity', labelName: '数量', childWidget: { widget: 'input-number', widgetAttrs: {
  min: 0, max: 10000, step: 1, precision: 0, controls: true
}}}

// 金额（2位小数）
{ formDataKey: 'price', labelName: '价格', childWidget: { widget: 'input-number', widgetAttrs: {
  min: 0, precision: 2, controls: true, placeholder: '0.00'
}}}

// 百分比
{ formDataKey: 'ratio', labelName: '比例', childWidget: { widget: 'input-number', widgetAttrs: {
  min: 0, max: 100, step: 5, precision: 1, controls: true, 'controls-position': 'right'
}}}
```

### 6.5 Select 下拉选择

```jsx
// 单选
{ formDataKey: 'status', labelName: '状态', childWidget: { widget: 'select', widgetAttrs: {
  placeholder: '请选择', options: [{ label: '启用', value: 1 }, { label: '禁用', value: 0 }],
  clearable: true
}}}

// 多选
{ formDataKey: 'roles', labelName: '角色', childWidget: { widget: 'select', widgetAttrs: {
  placeholder: '选择角色', options: roleOptions, multiple: true, collapseTags: true,
  maxCollapseTags: 2, clearable: true
}}}

// 远程搜索
{ formDataKey: 'user', labelName: '用户', childWidget: { widget: 'select', widgetAttrs: {
  placeholder: '搜索用户', filterable: true, remote: true, remoteMethod: (query) => {
    if (query) {
      searchUsers({ keyword: query }).then(res => {
        formRef.value.widgetApi.setWidgetOption('user', res.data)
      })
    }
  }
}}}

// 数据字典
{ formDataKey: 'type', labelName: '类型', childWidget: { widget: 'select', widgetAttrs: {
  dictKey: 'common_status', placeholder: '请选择', clearable: true
}}}

// 可搜索
{ formDataKey: 'category', labelName: '分类', childWidget: { widget: 'select', widgetAttrs: {
  placeholder: '搜索', options: categoryOptions, filterable: true, clearable: true
}}}
```

### 6.6 Checkbox 多选框

```jsx
// 基础多选（选项在 widgetAttrs.options 中）
{ formDataKey: 'hobbies', labelName: '爱好', childWidget: { widget: 'checkbox', widgetAttrs: {
  options: [
    { label: '阅读', value: 'reading' },
    { label: '运动', value: 'sports' },
    { label: '音乐', value: 'music' },
    { label: '旅行', value: 'travel' }
  ]
}}}

// 单独使用（单个复选框）
{ formDataKey: 'agreement', labelName: '', childWidget: { widget: 'checkbox', widgetAttrs: {
  isSingleOne: true, label: '我已阅读并同意协议'
}}}

// 必填验证
{ formDataKey: 'tags', labelName: '标签', required: true, childWidget: { widget: 'checkbox', widgetAttrs: {
  options: tagOptions
}}}
```

### 6.7 Radio 单选框

```jsx
// 基础单选
{ formDataKey: 'gender', labelName: '性别', childWidget: { widget: 'radio', widgetAttrs: {
  options: [{ label: '男', value: 'male' }, { label: '女', value: 'female' }]
}}}

// 按钮样式
{ formDataKey: 'paymentMethod', labelName: '支付方式', childWidget: { widget: 'radio', widgetAttrs: {
  options: [
    { label: '微信支付', value: 'wechat' },
    { label: '支付宝', value: 'alipay' },
    { label: '银行卡', value: 'bank' }
  ],
  label: 'button', buttonStyle: true
}}}
```

### 6.8 Switch 开关

```jsx
// 基础开关
{ formDataKey: 'enableStatus', labelName: '启用状态', childWidget: { widget: 'switch', widgetAttrs: {
  activeText: '启用', inactiveText: '禁用', activeValue: 1, inactiveValue: 0
}}}

// 布尔值开关
{ formDataKey: 'isPublic', labelName: '是否公开', childWidget: { widget: 'switch', widgetAttrs: {
  activeText: '公开', inactiveText: '私有'
}}}

// 加载状态
{ formDataKey: 'syncing', labelName: '同步中', childWidget: { widget: 'switch', widgetAttrs: {
  activeText: '同步中', inactiveText: '已停止', loading: false
}}}
```

### 6.9 Date-Picker 日期选择

```jsx
// 日期
{ formDataKey: 'birthday', labelName: '生日', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'date', format: 'YYYY-MM-DD', valueFormat: 'YYYY-MM-DD', placeholder: '选择日期', clearable: true
}}}

// 日期范围
{ formDataKey: 'activePeriod', labelName: '有效期', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'daterange', startPlaceholder: '开始日期', endPlaceholder: '结束日期',
  format: 'YYYY-MM-DD', valueFormat: 'YYYY-MM-DD', 'unlink-panels': true, clearable: true
}}}

// 周
{ formDataKey: 'week', labelName: '周', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'week', format: 'yyyy 第 WW 周', placeholder: '选择周', clearable: true
}}}

// 月
{ formDataKey: 'month', labelName: '月份', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'month', format: 'yyyy-MM', valueFormat: 'yyyy-MM', placeholder: '选择月份', clearable: true
}}}

// 年
{ formDataKey: 'year', labelName: '年份', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'year', format: 'yyyy', valueFormat: 'yyyy', placeholder: '选择年份', clearable: true
}}}

// 多个日期
{ formDataKey: 'dates', labelName: '多个日期', childWidget: { widget: 'date-picker', widgetAttrs: {
  type: 'dates', placeholder: '选择一个或多个日期'
}}}
```

### 6.10 DateTime 日期时间选择

```jsx
// 日期时间
{ formDataKey: 'startTime', labelName: '开始时间', childWidget: { widget: 'datetime', widgetAttrs: {
  type: 'datetime', format: 'YYYY-MM-DD HH:mm:ss', valueFormat: 'YYYY-MM-DD HH:mm:ss',
  placeholder: '选择日期时间', clearable: true, disabledDate: (time) => time.getTime() < Date.now() - 8.64e7
}}}

// 日期时间范围
{ formDataKey: 'timeRange', labelName: '时间段', childWidget: { widget: 'datetime', widgetAttrs: {
  type: 'datetimerange', startPlaceholder: '开始时间', endPlaceholder: '结束时间',
  format: 'YYYY-MM-DD HH:mm', valueFormat: 'YYYY-MM-DD HH:mm', clearable: true
}}}
```

### 6.11 TreeSelect 树形选择

```jsx
// 基础树形选择
{ formDataKey: 'department', labelName: '部门', childWidget: { widget: 'treeselect', widgetAttrs: {
  placeholder: '选择部门', data: deptTree, nodeKey: 'id', clearable: true
}}}

// 多选树形
{ formDataKey: 'permissions', labelName: '权限', childWidget: { widget: 'treeselect', widgetAttrs: {
  placeholder: '选择权限', data: permTree, nodeKey: 'id', multiple: true,
  showCheckbox: true, emitPath: false, clearable: true
}}}

// 不关联父子节点（可单独选父或子）
{ formDataKey: 'category', labelName: '分类', childWidget: { widget: 'treeselect', widgetAttrs: {
  placeholder: '选择分类', data: categoryTree, nodeKey: 'id', checkStrictly: true, clearable: true
}}}

// 显示完整路径
{ formDataKey: 'location', labelName: '位置', childWidget: { widget: 'treeselect', widgetAttrs: {
  placeholder: '选择位置', data: locationTree, nodeKey: 'id', emitPath: true, clearable: true
}}}
```

### 6.12 Cascader 级联选择

```jsx
// 基础级联
{ formDataKey: 'area', labelName: '地区', childWidget: { widget: 'cascader', widgetAttrs: {
  placeholder: '选择地区', options: areaOptions, clearable: true, filterable: true
}}}

// 多选级联
{ formDataKey: 'multiArea', labelName: '多地区', childWidget: { widget: 'cascader', widgetAttrs: {
  placeholder: '选择地区', options: areaOptions, multiple: true, clearable: true
}}}

// 只显示最后一级
{ formDataKey: 'category', labelName: '分类', childWidget: { widget: 'cascader', widgetAttrs: {
  placeholder: '选择分类', options: categoryOptions, props: { emitPath: false }, clearable: true
}}}
```

### 6.13 Time-Picker 时间选择

```jsx
// 基础时间
{ formDataKey: 'startTime', labelName: '开始时间', childWidget: { widget: 'time-picker', widgetAttrs: {
  format: 'HH:mm', valueFormat: 'HH:mm', placeholder: '选择时间', clearable: true
}}}

// 时间范围
{ formDataKey: 'timeRange', labelName: '时间范围', childWidget: { widget: 'time-picker', widgetAttrs: {
  isRange: true, format: 'HH:mm', valueFormat: 'HH:mm',
  startPlaceholder: '开始', endPlaceholder: '结束', clearable: true
}}}
```

### 6.14 Time-Select 时间段

```jsx
// 时间段选择（固定时间点）
{ formDataKey: 'classTime', labelName: '上课时间', childWidget: { widget: 'time-select', widgetAttrs: {
  placeholder: '选择时间', start: '08:00', end: '20:00', step: '00:30',
  format: 'HH:mm', clearable: true
}}}
```

### 6.15 Upload 文件上传

```jsx
// 基础文件上传
{ formDataKey: 'attachment', labelName: '附件', childWidget: { widget: 'upload', widgetAttrs: {
  action: '/api/upload', accept: '.pdf,.doc,.docx,.xls,.xlsx',
  multiple: true, limit: 5, 'auto-upload': true
}}}

// 拖拽上传
{ formDataKey: 'files', labelName: '上传文件', childWidget: { widget: 'upload', widgetAttrs: {
  action: '/api/upload', drag: true, multiple: true, limit: 10
}}}

// 自定义上传
{ formDataKey: 'customFile', labelName: '自定义上传', childWidget: { widget: 'upload', widgetAttrs: {
  action: '/api/upload', showFileList: true, 'auto-upload': false,
  'on-change': (file, fileList) => console.log(file, fileList),
  'on-success': (response, file) => console.log(response, file),
  'on-error': (error, file) => console.log(error, file)
}}}
```

### 6.16 Image 图片上传

```jsx
// 图片上传
{ formDataKey: 'avatar', labelName: '头像', childWidget: { widget: 'image', widgetAttrs: {
  action: '/api/upload/image', listType: 'picture-card', maxCount: 1,
  accept: 'image/*', 'before-upload': (file) => {
    const isJPG = file.type === 'image/jpeg' || file.type === 'image/png'
    const isLt2M = file.size / 1024 / 1024 < 2
    if (!isJPG) ElMessage.error('只能上传 JPG/PNG 图片!')
    if (!isLt2M) ElMessage.error('图片大小不能超过 2MB!')
    return isJPG && isLt2M
  }
}}}

// 多图上传
{ formDataKey: 'photos', labelName: '相册', childWidget: { widget: 'image', widgetAttrs: {
  action: '/api/upload/image', listType: 'picture', maxCount: 9, multiple: true
}}}
```

### 6.17 Color 颜色选择

```jsx
// 颜色选择
{ formDataKey: 'color', labelName: '主题色', childWidget: { widget: 'color', widgetAttrs: {
  showAlpha: true, colorFormat: 'rgb', predefine: [
    '#ff4500', '#ff8c00', '#ffd700', '#90ee90', '#00ced1', '#1e90ff', '#c71585'
  ]
}}}
```

### 6.18 Slider 滑块

```jsx
// 单值滑块
{ formDataKey: 'opacity', labelName: '透明度', childWidget: { widget: 'slider', widgetAttrs: {
  min: 0, max: 100, step: 1, showInput: true
}}}

// 范围滑块
{ formDataKey: 'priceRange', labelName: '价格区间', childWidget: { widget: 'slider', widgetAttrs: {
  min: 0, max: 10000, step: 100, range: true, showInput: true
}}}
```

### 6.19 Rich-Tinymce 富文本

```jsx
// 富文本编辑器
{ formDataKey: 'content', labelName: '内容', isSingleRow: true, childWidget: { widget: 'rich-tinymce', widgetAttrs: {
  initialValue: '', height: 400, 'toolbar-mode': 'fixed',
  plugins: [
    'advlist', 'autolink', 'lists', 'link', 'image', 'charmap',
    'anchor', 'searchreplace', 'visualblocks', 'code',
    'fullscreen', 'insertdatetime', 'media', 'table', 'help', 'wordcount'
  ],
  toolbar: [
    'undo redo | formatselect | bold italic backcolor | alignleft aligncenter alignright alignjustify | bullist numlist outdent indent | removeformat | help'
  ]
}}}
```

### 6.20 Text 纯文本（只读显示）

```jsx
// 纯文本显示
{ formDataKey: 'readonlyInfo', labelName: '只读信息', childWidget: { widget: 'text', widgetAttrs: {
  textStyle: { color: '#666', fontSize: '14px' }
}}}
```

### 6.21 Buttons 按钮组（内置于搜索表单）

```jsx
// 按钮组配置
{ formDataKey: 'actions', isSearchTool: true, childWidget: {
  widget: 'buttons',
  widgetAttrs: {
    buttons: [
      {
        eventKey: 'searchTableData',
        name: '搜索',
        type: 'primary',
        isSearchBtn: true,      // 标记为搜索按钮
        loading: false
      },
      {
        eventKey: 'resetSearchForm',
        name: '重置',
        type: 'default',
        plain: true
      },
      {
        eventKey: 'collapseSearchForm',
        name: '收起',
        underline: false,
        collapseName: '收起',     // 折叠状态显示
        expandName: '展开'        // 展开状态显示
      }
    ]
  }
}}
```

---

## 七、Container Widget 容器组件

### 7.1 Container Widget 总览

| 组件名 | 说明 | 核心功能 |
|:-------|:-----|:---------|
| **form-item** | 表单项容器 | 标签、验证、错误提示、提示信息 |
| **auto-layout-row-col** | 自动行列布局 | 栅格计算、折叠/展开 |
| **table-item** | 表格项容器 | 用于表格内的表单组件包装 |
| **tabs-collapse** | 标签页折叠容器 | Tab 切换、折叠面板 |
| **descriptions** | 描述列表 | 键值对展示 |

### 7.2 Form-Item 表单容器

`form-item` 是最常用的容器组件，每个字段表单域的标准包装器。

```jsx
// FormItem 标准配置
{
  formDataKey: 'fieldName',
  labelName: '字段名称',
  labelWidth: '100px',
  required: true,                  // 必填标记
  rules: [                         // 验证规则
    { required: true, message: '不能为空', trigger: 'blur' },
    { type: 'email', message: '邮箱格式错误', trigger: 'blur' }
  ],
  widgetAttrs: {
    prop: 'fieldName',             // 必填，用于表单验证
    labelName: '字段名称',          // 标签名
    labelWidth: '100px',           // 标签宽度
    isNoShowRequired: false,       // 是否隐藏必填星号
    requiredErrorMsg: '自定义错误信息',  // 必填错误信息
    requiredTrigger: 'blur',        // 必填触发方式
    tipContent: '提示文本',          // 问号提示（中文）
    tipContentEn: 'Tip text',       // 问号提示（英文）
    labelPosition: 'left',          // 标签位置
    labelRightWidget: {             // 标签右侧组件
      widget: 'text',
      widgetAttrs: { text: '(可选)' }
    }
  },
  childWidget: {                   // 实际渲染的组件
    widget: 'input',
    widgetAttrs: { placeholder: '请输入' }
  }
}
```

### 7.3 Auto-Layout-Row-Col 自动行列布局

`auto-layout-row-col` 是表单的布局引擎，负责将 `formItems` 转换为 `el-row` + `el-col` 布局。

```jsx
// 布局原理
// span 值的累加规则：
// - 累加 = 24 → 换行
// - 累加 > 24 → 超出的字段移到下一行
// - isSingleRow: true → 强制单独占一行

// 示例
const formItems = [
  { formDataKey: 'a', span: 8 },   // row-0, 累计 8
  { formDataKey: 'b', span: 8 },   // row-0, 累计 16
  { formDataKey: 'c', span: 8 },   // row-0, 累计 24 → 换行
  { formDataKey: 'd', span: 12 },  // row-1, 累计 12
  { formDataKey: 'e', span: 12 },  // row-1, 累计 24 → 换行
  { formDataKey: 'f', isSingleRow: true },  // 强制占满一行
]

// 渲染结果：
// Row 0: [a(8)] [b(8)] [c(8)]
// Row 1: [d(12)] [e(12)]
// Row 2: [f(24)]
```

**折叠/展开功能**：

```jsx
// 搜索表单中，collapseNum 控制折叠后显示的行数
// collapseStatus: false = 展开，true = 折叠

// collapseNum: 2 意味着折叠后只显示前 2 行的字段
// 点击"展开"按钮后显示所有字段
```

### 7.4 Table-Item 表格项容器

用于在表格单元格内包装表单组件。

```jsx
// 表格中的 formItem 配置（自动包装为 table-item）
const tableColumns = ref([
  {
    prop: 'name',
    label: '名称',
    required: true,
    rules: [
      { required: true, message: '名称不能为空', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入', clearable: true }
    }
    // 内部会自动包装成 table-item 容器
  }
])
```

---

## 八、Widget API 编程接口

### 8.1 获取 API

```jsx
// 通过 ref 获取
const formRef = ref(null)
const tableRef = ref(null)

onMounted(() => {
  const formApi = formRef.value.widgetApi
  const tableApi = tableRef.value.widgetApi
  
  console.log('表单 API:', Object.keys(formApi))
  console.log('表格 API:', Object.keys(tableApi))
})
```

### 8.2 DynamicForm API

```typescript
// 验证 API
interface FormApi {
  // 验证表单（返回 Promise<{ valid: boolean, fields?: any }>）
  validate(): Promise<{ valid: boolean, fields?: any }>
  
  // 重置表单
  resetFields(): void
  
  // 清空验证信息
  clearValidate(field?: string): void
  
  // ========== Widget API ==========
  widgetApi: {
    // 获取单个字段的配置
    getWidget(formDataKey: string): WidgetConfig | null
    
    // 动态设置字段的 options
    setWidgetOption(formDataKey: string, options: any[]): void
    
    // 获取字段的 options（返回 Promise）
    getWidgetOption(formDataKey: string): Promise<any[]>
    
    // 设置字段值
    setValue(formDataKey: string | string[], value: any): void
    
    // 显示字段
    showWidgets(formDataKey: string | string[]): void
    
    // 隐藏字段
    hiddenWidgets(formDataKey: string | string[]): void
    
    // 禁用/启用字段
    disabledWidgets(formDataKey: string | string[], disabled: boolean): void
    
    // 清除验证
    clearValidate(formDataKey?: string): void
    
    // 事件派发
    dispatch(type: string, payload: any): void
    
    // 订阅事件
    subscribeWidgetEvent(eventType: string, fn: Function): void
    
    // 取消订阅
    unsubscribeWidgetEvent(eventType: string, fn: Function): void
  }
}
```

### 8.3 DynamicTable API

```typescript
// 表格 API
interface TableApi {
  // 表格 ref
  vxeTableRef: any
  
  // 表单 ref（用于单元格内编辑验证）
  elFormRef: any
  
  // 验证
  validate(key?: string): Promise<{ valid: boolean }>
  
  // Widget API
  widgetApi: {
    getWidget(key: string): WidgetConfig        // key 格式: '行索引.字段名'
    setWidgetOption(key: string, options: any[]): void
    setValue(key: string, value: any): void      // key 格式: '行索引.字段名'
    showWidgets(key: string): void
    hiddenWidgets(key: string): void
    disabledWidgets(key: string, disabled: boolean): void
    clearValidate(key?: string): void
    dispatch(type: string, payload: any): void
  }
  
  // ========== 便捷方法 ==========
  // 获取已选中行的 ID 列表
  getSelections(): string[] | number[]
  
  // 获取已选中行的完整对象列表
  getSelectionItems(): any[]
  
  // 清空选择状态
  clearSelectionState(): void
  
  // 应用自定义行高（VXE）
  applyColumnRowHeights(): void
}
```

### 8.4 API 使用示例

```jsx
const formRef = ref(null)
const tableRef = ref(null)

// ========== 表单 API 使用 ==========

// 设置字段值
formRef.value.widgetApi.setValue('userName', '张三')
formRef.value.widgetApi.setValue('phone', '13800138000')

// 批量设置值
formRef.value.widgetApi.setValue(['phone', 'email'], ['13800138000', 'test@example.com'])

// 动态设置下拉选项
async function updateRoleOptions() {
  const roles = await fetchRoles()
  formRef.value.widgetApi.setWidgetOption('role', roles)
}

// 显示/隐藏字段（联动）
formRef.value.widgetApi.showWidgets('advancedField')
formRef.value.widgetApi.hiddenWidgets('deprecatedField')

// 禁用/启用字段
formRef.value.widgetApi.disabledWidgets('userName', true)
formRef.value.widgetApi.disabledWidgets(['phone', 'email'], false)

// 清除验证
formRef.value.widgetApi.clearValidate('email')

// 验证表单
async function handleSubmit() {
  const result = await formRef.value.validate()
  if (result.valid) {
    console.log('表单数据:', formData)
  }
}

// ========== 表格 API 使用 ==========

// 获取选中行
const selectedIds = tableRef.value.widgetApi.getSelections()
const selectedRows = tableRef.value.widgetApi.getSelectionItems()

// 设置单元格值
tableRef.value.widgetApi.setValue('0.name', '新名字')  // 第1行的name字段
tableRef.value.widgetApi.setValue('1.status', 1)        // 第2行的status字段

// 批量设置多行
for (let i = 0; i < 5; i++) {
  tableRef.value.widgetApi.setValue(`${i}.checked`, true)
}

// 获取单元格配置
const cellConfig = tableRef.value.widgetApi.getWidget('0.gender')

// 清空选择
tableRef.value.clearSelectionState()

// 验证表格中的表单
async function validateTable() {
  const result = await tableRef.value.validate()
  console.log('表格验证结果:', result)
}
```

### 8.5 事件订阅

```jsx
const formRef = ref(null)

// 订阅字段值变化事件
onMounted(() => {
  const api = formRef.value.widgetApi
  
  api.subscribeWidgetEvent('change', ({ formDataKey, widgetValue }) => {
    console.log(`${formDataKey} 值变化:`, widgetValue.value)
  })
  
  // 也可以使用 @notify 统一监听
})

onBeforeUnmount(() => {
  const api = formRef.value.widgetApi
  // 取消订阅（需要在外部保存函数引用）
})
```

---

## 九、业务使用模式（his-base-web）

### 9.1 典型业务页面结构

```
业务页面目录结构：
├── data/
│   ├── jsonConfig.jsx      # 表单配置、表格列配置、按钮配置
│   └── useBtnEventHandle.js # 按钮事件处理逻辑
├── components/
│   └── MyPage.vue          # 页面主组件
└── index.vue               # 页面入口
```

### 9.2 jsonConfig.jsx 完整示例

```jsx
import { ref } from 'vue'
import i18n from '@/i18n'
import { parseTime } from '@/utils/ruoyi'
import { ElMessage } from 'element-plus-his'
import { checkPermi } from '@/utils/permission'
import { CommonStatusEnum } from '@/utils/constants'

const $t = i18n.global.t
const enableOptions = [
  { label: $t('common.yes'), value: CommonStatusEnum.ENABLE },
  { label: $t('common.no'), value: CommonStatusEnum.DISABLE }
]

// ========== 搜索表单配置 ==========
export const searchFormItems = ref([
  {
    formDataKey: 'dictId',
    labelName: $t('dict.dictId'),
    labelWidth: '80px',
    hidden: true,  // 隐藏字段，通常用于回显数据ID
    childWidget: { widget: 'text', widgetAttrs: {} }
  },
  {
    formDataKey: 'keyword',
    labelName: $t('common.keyword'),
    labelWidth: '80px',
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: $t('common.pleaseInput'), clearable: true, filterable: true }
    }
  },
  {
    formDataKey: 'status',
    labelName: $t('common.status'),
    labelWidth: '80px',
    childWidget: {
      widget: 'select',
      widgetAttrs: { placeholder: $t('common.all'), options: enableOptions, clearable: true }
    }
  },
  {
    formDataKey: 'dateRange',
    labelName: $t('common.dateRange'),
    labelWidth: '80px',
    childWidget: {
      widget: 'date-picker',
      widgetAttrs: {
        type: 'daterange',
        startPlaceholder: $t('common.startDate'),
        endPlaceholder: $t('common.endDate'),
        format: 'YYYY-MM-DD',
        valueFormat: 'YYYY-MM-DD',
        'unlink-panels': true,
        clearable: true
      }
    }
  },
  // 搜索工具栏
  { isSearchTool: true, collapseNum: 2, collapseStatus: false }
])

// ========== 表格按钮配置 ==========
export const tableButtons = ref([
  {
    name: $t('common.add'),
    eventKey: 'openAddDialog',
    permission: ['system:user:add'],
    widgetAttrs: { type: 'primary' }
  },
  {
    name: $t('common.batchAdd'),
    eventKey: 'openBatchAddDialog',
    permission: ['system:user:batchAdd']
  },
  {
    name: $t('common.export'),
    eventKey: 'exportData',
    permission: ['system:user:export']
  }
])

// ========== 表格列配置 ==========
export const tableColumns = ref([
  { type: 'selection', width: 55, align: 'center' },
  { prop: 'sortOrder', label: $t('common.sort'), width: 90, sortable: true },
  { prop: 'code', label: $t('common.code'), sortable: true, width: 180 },
  { prop: 'name', label: $t('common.name'), sortable: true, width: 200 },
  {
    prop: 'status',
    label: $t('common.status'),
    sortable: true,
    headerAlign: 'center',
    align: 'center',
    width: 120,
    // JSX render 函数渲染状态标签
    render: (h, { row }) => {
      const type = row.status === 1 ? 'success' : 'info'
      const text = row.status === 1 ? $t('common.enable') : $t('common.disable')
      return <el-tag type={type}>{text}</el-tag>
    }
  },
  {
    prop: 'createTime',
    label: $t('common.createTime'),
    sortable: true,
    width: 180,
    render: (h, { row }) => <span>{parseTime(row.createTime)}</span>
  },
  {
    prop: 'enable',
    label: $t('common.enableStatus'),
    width: 120,
    align: 'center',
    // 单元格内嵌 switch 组件
    childWidget: {
      widget: 'switch',
      widgetAttrs: {
        activeValue: 1,
        inactiveValue: 0,
        loading: false,
        beforeChange: async () => {
          // 异步操作，返回 true 表示允许切换
          return true
        }
      }
    }
  },
  {
    prop: 'operation',
    label: $t('common.operate'),
    width: 200,
    fixed: 'right',
    slot: 'operation'
  }
])

// ========== 对话框表单配置 ==========
export const dialogFormItems = ref([
  {
    formDataKey: 'code',
    labelName: $t('common.code'),
    labelWidth: '100px',
    required: true,
    span: 12,
    rules: [
      { required: true, message: '编码不能为空', trigger: 'blur' }
    ],
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入编码', clearable: true, maxlength: 50 }
    }
  },
  {
    formDataKey: 'name',
    labelName: $t('common.name'),
    labelWidth: '100px',
    required: true,
    span: 12,
    childWidget: {
      widget: 'input',
      widgetAttrs: { placeholder: '请输入名称', clearable: true, maxlength: 100 }
    }
  },
  {
    formDataKey: 'status',
    labelName: $t('common.status'),
    labelWidth: '100px',
    span: 12,
    childWidget: {
      widget: 'radio',
      widgetAttrs: { options: enableOptions }
    }
  },
  {
    formDataKey: 'category',
    labelName: $t('common.category'),
    labelWidth: '100px',
    span: 12,
    childWidget: {
      widget: 'treeselect',
      widgetAttrs: {
        placeholder: '选择分类',
        data: categoryTree,
        nodeKey: 'id',
        clearable: true,
        checkStrictly: true
      }
    }
  },
  {
    formDataKey: 'remark',
    labelName: $t('common.remark'),
    labelWidth: '100px',
    isSingleRow: true,
    childWidget: {
      widget: 'textarea',
      widgetAttrs: { placeholder: '请输入备注', rows: 3, maxlength: 500 }
    }
  }
])
```

### 9.3 业务页面主组件

```jsx
<template>
  <div class="page-container">
    <!-- 搜索区域 -->
    <DynamicForm
      ref="searchFormRef"
      :form-items="searchFormItems"
      v-model="searchFormData"
      @notify="handleSearchFormNotify"
    />
    
    <!-- 工具栏按钮 -->
    <div class="toolbar">
      <el-button
        v-for="btn in tableButtons"
        :key="btn.eventKey"
        v-has-permission="btn.permission"
        :loading="btn.loading"
        v-bind="btn.widgetAttrs"
        @click="handleBtnClick(btn)"
      >
        {{ btn.name }}
      </el-button>
    </div>
    
    <!-- 数据表格 -->
    <DynamicTable
      ref="tableRef"
      :columns="tableColumns"
      v-model="tableData"
      :page="pageData"
      :loading="loading"
      @notify="handleTableNotify"
      @update:page="handlePageChange"
    >
      <!-- 操作列插槽 -->
      <template #operation="{ row, $index }">
        <el-button
          type="primary"
          link
          v-has-permission="['system:user:edit']"
          @click="handleEdit(row, $index)"
        >
          {{ $t('common.edit') }}
        </el-button>
        <el-button
          type="danger"
          link
          v-has-permission="['system:user:delete']"
          @click="handleDelete(row, $index)"
        >
          {{ $t('common.delete') }}
        </el-button>
      </template>
    </DynamicTable>
    
    <!-- 编辑对话框 -->
    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="800px"
      :close-on-click-modal="false"
    >
      <DynamicForm
        ref="dialogFormRef"
        :form-items="dialogFormItems"
        v-model="dialogFormData"
        @notify="handleDialogFormNotify"
      />
      <template #footer>
        <el-button @click="dialogVisible = false">{{ $t('common.cancel') }}</el-button>
        <el-button type="primary" :loading="submitLoading" @click="handleSubmit">
          {{ $t('common.confirm') }}
        </el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import DynamicForm from 'his-dynamic-widget/DynamicForm'
import DynamicTable from 'his-dynamic-widget/DynamicTable'
import {
  searchFormItems,
  tableButtons,
  tableColumns,
  dialogFormItems
} from './data/jsonConfig'
import { getList, add, update, remove, batchAdd } from '@/api/xxx'

// ========== 状态 ==========
const searchFormRef = ref(null)
const tableRef = ref(null)
const dialogFormRef = ref(null)

const searchFormData = reactive({})
const tableData = ref([])
const pageData = reactive({ page_num: 1, page_size: 20, total_num: 0 })
const loading = ref(false)
const submitLoading = ref(false)

const dialogVisible = ref(false)
const dialogTitle = ref('')
const dialogMode = ref('add')  // 'add' | 'edit'
const dialogFormData = reactive({})

// ========== 搜索表单事件处理 ==========
function handleSearchFormNotify({ eventType, eventKey }) {
  switch (eventKey) {
    case 'searchTableData':
      pageData.page_num = 1
      loadData()
      break
    case 'resetSearchForm':
      Object.keys(searchFormData).forEach(k => delete searchFormData[k])
      pageData.page_num = 1
      loadData()
      break
    case 'collapseSearchForm':
      // 折叠状态由表单内部管理
      break
  }
}

// ========== 表格事件处理 ==========
function handleTableNotify({ eventType, args, value }) {
  switch (eventType) {
    case 'selection-change':
      console.log('选中:', value)
      break
    case 'sort-change':
      // 排序变化，重新加载数据
      if (args?.[0]) {
        searchFormData.sortField = args[0].prop
        searchFormData.sortOrder = args[0].order === 'ascending' ? 'asc' : 'desc'
      }
      loadData()
      break
  }
}

function handlePageChange(newPage) {
  Object.assign(pageData, newPage)
  loadData()
}

// ========== 按钮事件处理 ==========
async function handleBtnClick(btn) {
  switch (btn.eventKey) {
    case 'openAddDialog':
      dialogMode.value = 'add'
      dialogTitle.value = '新增'
      Object.keys(dialogFormData).forEach(k => delete dialogFormData[k])
      dialogVisible.value = true
      break
    case 'openBatchAddDialog':
      // 批量新增...
      break
    case 'exportData':
      await handleExport()
      break
  }
}

// ========== 行操作 ==========
function handleEdit(row, index) {
  dialogMode.value = 'edit'
  dialogTitle.value = '编辑'
  // 深拷贝行数据到对话框表单
  Object.assign(dialogFormData, JSON.parse(JSON.stringify(row)))
  dialogVisible.value = true
}

async function handleDelete(row, index) {
  try {
    await ElMessageBox.confirm('确定要删除该记录吗？', '提示', {
      type: 'warning'
    })
    const resp = await remove({ id: row.id })
    if (resp.code === '0') {
      ElMessage.success('删除成功')
      tableData.value.splice(index, 1)
      pageData.total_num--
    }
  } catch (e) {
    // 用户取消
  }
}

// ========== 提交表单 ==========
async function handleSubmit() {
  const result = await dialogFormRef.value.validate()
  if (!result.valid) return
  
  submitLoading.value = true
  try {
    if (dialogMode.value === 'add') {
      const resp = await add(dialogFormData)
      if (resp.code === '0') {
        ElMessage.success('新增成功')
        dialogVisible.value = false
        loadData()
      }
    } else {
      const resp = await update(dialogFormData)
      if (resp.code === '0') {
        ElMessage.success('更新成功')
        dialogVisible.value = false
        loadData()
      }
    }
  } finally {
    submitLoading.value = false
  }
}

// ========== 数据加载 ==========
async function loadData() {
  loading.value = true
  try {
    const resp = await getList({
      page_num: pageData.page_num,
      page_size: pageData.page_size,
      ...searchFormData
    })
    tableData.value = resp.data.list
    pageData.total_num = resp.data.total
  } finally {
    loading.value = false
  }
}

async function handleExport() {
  // 导出逻辑...
}

// ========== 初始化 ==========
onMounted(() => {
  loadData()
})
</script>

<style scoped lang="scss">
.page-container {
  padding: 20px;
}
.toolbar {
  margin: 16px 0;
}
</style>
```

---

## 十、TemplateRender 业务渲染引擎

### 10.1 定位

`TemplateRender` 是 his-base-web 的业务页面渲染引擎，核心思想是：
- **配置即页面**：页面结构完全由 JSON 配置决定
- **模块化组合**：页面由多个 `module`（模块）组成，每个 module 可以是表单或表格
- **分组布局**：支持 `groupLayout = 0`（平铺）和 `groupLayout = 1`（Tab 切换）

### 10.2 完整架构

```
TemplateRender (index.jsx)
    ├── render-core.jsx (useRenderCore)
    │   ├── formRefs - 所有表单实例
    │   ├── renderGroupItem - 渲染分组
    │   ├── renderDyModule - 渲染单个模块
    │   └── renderCustomSlots - 渲染自定义插槽
    └── customSlots/ (自定义插槽集合)
```

### 10.3 moduleGroupList 配置格式

```javascript
const moduleGroupList = ref([
  {
    title: '基本信息',
    groupSlot: '',  // 自定义插槽名
    moduleList: [
      {
        refKey: 'baseForm',       // 表单引用 key
        title: '基本信息',         // 模块标题
        widget: 'dynamic-form',   // 组件类型：dynamic-form / dynamic-table
        border: true,              // 是否显示边框
        widgetAttrs: {},          // 传给 DynamicForm 的属性
        modelValue: {},           // 表单数据
        modelConfig: formItems,   // 表单配置（formItems）
        customSlots: [],          // 自定义插槽名列表
        widgetAttrs: {
          labelWidth: '120px',
          isAutoConvertToRowCol: true
        }
      },
      {
        refKey: 'dataTable',
        title: '数据列表',
        widget: 'dynamic-table',
        widgetAttrs: {},
        modelValue: [],
        modelConfig: tableColumns
      }
    ]
  }
])

// groupLayout = 1 时，按 Tab 分组
// groupLayout = 0 时，平铺显示
```

### 10.4 TemplateRender 使用

```jsx
<template>
  <TemplateRender
    ref="templateRef"
    :module-group-list="moduleGroupList"
    :group-layout="0"
    :active-tab="activeTab"
    @update:active-tab="activeTab = $event"
    @notify="handleTemplateNotify"
  />
</template>

<script setup>
import { ref, reactive } from 'vue'
import TemplateRender from '@/components/TemplateRender'
import { searchFormItems, tableColumns } from './jsonConfig'

const templateRef = ref(null)
const activeTab = ref(0)

const moduleGroupList = ref([
  {
    title: '搜索与列表',
    moduleList: [
      {
        refKey: 'searchForm',
        title: '搜索条件',
        widget: 'dynamic-form',
        border: false,
        modelValue: searchData,
        modelConfig: searchFormItems
      },
      {
        refKey: 'dataTable',
        title: '数据列表',
        widget: 'dynamic-table',
        border: false,
        modelValue: tableData,
        modelConfig: tableColumns
      }
    ]
  }
])

async function handleSubmit() {
  // 验证所有表单
  const valid = await templateRef.value.validate()
  if (valid) {
    console.log('提交数据')
  }
}
</script>
```

---

## 十一、附录与配置参考

### 11.1 栅格响应式断点

| 断点 | 屏幕宽度 | 24分栏典型值 |
|:-----|:---------|:------------|
| xs | < 676px | 24 (单列) |
| sm | 676px - 1008px | 12 (双列) |
| md | 1008px - 1340px | 8 (三列) |
| lg | 1340px - 1672px | 6 (四列) |
| xl | 1672px - 2004px | 5-4 (四~五列) |
| xxl | > 2004px | 4 (六列) |

### 11.2 常用快捷配置

```jsx
// 单独占一行
{ formDataKey: 'remark', isSingleRow: true, childWidget: { widget: 'textarea' }}

// 右对齐
{ formDataKey: 'amount', isRowRight: true, childWidget: { widget: 'input-number' }}

// 固定宽度（不参与栅格）
{ formDataKey: 'code', width: '200px', childWidget: { widget: 'input' }}

// 栅格占比（1/3宽度）
{ formDataKey: 'name', span: 8, childWidget: { widget: 'input' }}

// 响应式栅格
{ formDataKey: 'field', col: { xs: 24, sm: 12, md: 8 }, childWidget: { widget: 'input' }}

// 隐藏字段（函数形式，可访问 formData）
{ formDataKey: 'secret', hidden: (v, formData) => formData.type === 'simple' }

// 权限控制
{ formDataKey: 'admin', permission: ['admin:write'], childWidget: { widget: 'input' }}
```

### 11.3 验证规则完整示例

```jsx
// 必填
{ required: true }

// 内置规则
rules: [
  { required: true, message: '不能为空', trigger: 'blur' },
  { required: true, message: '不能为空', trigger: 'change' },
  { type: 'email', message: '邮箱格式错误', trigger: 'blur' },
  { type: 'number', min: 0, max: 100, message: '范围 0-100', trigger: 'blur' },
  { type: 'string', min: 3, max: 20, message: '长度 3-20', trigger: 'blur' },
  { type: 'array', message: '请至少选择一个', trigger: 'change' },
  { type: 'url', message: 'URL格式错误', trigger: 'blur' },
  { type: 'date', message: '日期格式错误', trigger: 'blur' }
]

// 正则验证
rules: [
  { pattern: /^1[3-9]\d{9}$/, message: '手机号格式错误', trigger: 'blur' },
  { pattern: /^\d{17}[\dXx]$/, message: '身份证格式错误', trigger: 'blur' },
  { pattern: /^[a-zA-Z][a-zA-Z0-9_]{3,15}$/, message: '账号格式错误', trigger: 'blur' }
]

// 自定义验证
rules: [
  {
    validator: (rule, value, callback) => {
      if (!value) {
        callback(new Error('不能为空'))
      } else if (value.length < 3) {
        callback(new Error('长度不能少于3'))
      } else if (value.length > 20) {
        callback(new Error('长度不能超过20'))
      } else {
        callback()
      }
    },
    trigger: 'blur'
  },
  {
    validator: async (rule, value, callback) => {
      try {
        const resp = await checkUnique({ field: value })
        if (resp.data.exists) {
          callback(new Error('该值已存在'))
        } else {
          callback()
        }
      } catch (e) {
        callback(new Error('验证服务异常'))
      }
    },
    trigger: 'blur'
  }
]

// 异步验证（blur 触发）
rules: [
  {
    asyncValidator: (rule, value, callback) => {
      if (!value) {
        callback(new Error('不能为空'))
        return
      }
      checkUsername(value).then(resp => {
        if (resp.data.exists) {
          callback(new Error('用户名已存在'))
        } else {
          callback()
        }
      })
    },
    trigger: 'blur'
  }
]
```

### 11.4 Element Plus 组件属性透传

所有 `widgetAttrs` 中的属性都会透传给对应的 Element Plus 组件，因此可以参考 Element Plus 官方文档使用所有组件属性。

**参考文档**：
- Element Plus: https://element-plus.org/
- VXE Table: https://vxetable.cn/

### 11.5 最佳实践

#### 11.5.1 字段命名规范

```javascript
// 推荐：使用驼峰命名
{ formDataKey: 'userName', labelName: '用户名' }
{ formDataKey: 'isEnabled', labelName: '是否启用' }
{ formDataKey: 'createTime', labelName: '创建时间' }

// 避免：使用中文 key
{ formDataKey: '用户名', ... }  // ❌
```

#### 11.5.2 性能优化

```javascript
// 使用 ref 包裹配置（响应式）
const formItems = ref([...])        // ✅ 推荐
const formItems = [...]              // ❌ 静态数据无需 ref

// 大数据量使用 DynamicTableVxe
const tableData = ref([])            // ✅

// 搜索防抖
watch(searchFormData, useDebounceFn(() => {
  loadData()
}, 300), { deep: true })
```

#### 11.5.3 代码组织

```javascript
// 拆分配置文件（推荐）
// data/jsonConfig.jsx
export const searchFormItems = ref([...])
export const tableColumns = ref([...])
export const dialogFormItems = ref([...])
export const tableButtons = ref([...])

// 页面主组件
import { searchFormItems, tableColumns, dialogFormItems, tableButtons } from './data/jsonConfig'
```

---

*文档结束*
