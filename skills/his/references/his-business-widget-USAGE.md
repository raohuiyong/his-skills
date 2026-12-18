# his-business-widget 业务组件库文档

> 本文档记录 `his-business-widget`（业务组件库）的接入方式与组件用法，内容基于 his-base-web 项目的真实引用整理。
> 版本：`0.0.252-prod.0`。该库集中维护可复用的**业务组件、工具函数、低代码/打印/报表能力**，与 `his-dynamic-widget`（动态表单表格）、`element-plus-his`（基础 UI）互补。

---

## 一、定位与依赖

`his-business-widget` 面向具体医疗业务场景，提供上传、地址选择、规则配置、导入、低代码、打印、报表等**开箱即用的业务组件**。

**peer 依赖**（由业务项目提供，无需重复安装）：`vue`、`element-plus-his`、`his-dynamic-widget`、`pinia`、`vue-i18n`、`@vueuse/core`、`@element-plus/icons-vue`，以及 vxe 表格、打印相关依赖。

> 因为这些 peer 依赖与业务项目共享，接入时需保证版本兼容（当前依赖 `element-plus-his@^0.0.158`、`his-dynamic-widget@^0.0.230`）。

---

## 二、全局注册与初始化（main.js）

该库以 Vue 插件方式注册。安装时会：
1. 合并内置的中英文词条到 `businessWidget.common` 命名空间；
2. 注入运行环境到 `window.$business`，供内部组件取用。

```js
import HisBusinessWidget from 'his-business-widget'
import { uploadOssFile } from 'his-business-widget/utils/upload.js'

app.use(HisBusinessWidget, {
    checkPermi,            // 权限校验函数
    request,               // axios 实例（组件内部发请求用）
    $i18n: i18n,           // 业务侧 i18n 实例（必须，否则词条合并不生效）
    methods: {
        useSettingsStore   // 注入外部 store 等执行环境方法
    }
    // extra: {}           // 其他扩展参数
})
```

> `checkPermi`、`request`、`$i18n` 三项务必注入，否则组件内的权限判断、请求和国际化会退化为默认空实现（安装函数里缺省是 `() => null`）。

---

## 三、组件与导出清单

该库**所有组件都通过子路径按需要 import**，不是从主入口导出（主入口只导出默认插件）。常用子路径模块：

| 子路径 | 导出 | 用途 |
|:-------|:-----|:-----|
| `his-business-widget/upload-file.js` | `HisUploadFile`、`HisUploadImage` | 文件 / 图片上传 |
| `his-business-widget/select-address.js` | `HisSelectAddress`、`HisSelectArea`、`HisAreaPicker` | 省市区街道地址选择 / 区域选择 |
| `his-business-widget/rule-config.js` | `HisRuleConfig` | 规则条件配置器 |
| `his-business-widget/work-calendar-page.js` | `HisWorkCalendarPage` | 工作日历维护页 |
| `his-business-widget/low-code.js` | `FcDesigner`、`HisLowCodePage`、`HisCustomFormCreate`、`formCreate` | 低代码表单设计器 / 渲染 |
| `his-business-widget/utils/upload.js` | `uploadOssFile` | 通用 OSS 上传函数 |
| `his-business-widget/utils.js` | `debounce`、`decimalsZeroPadding`、`math` | 工具函数 |
| `his-business-widget/constants.js` | `EnumTab`、`ViolationLevelEnum`、`paymentMethod` 等 | 常量 / 枚举 |

此外 dist 中还提供 `HisDialogImport`（导入弹窗，全局注册）、`HisInputNumber`、`HisReportDesigner`/`HisReportRenderer`（报表设计渲染）、医疗医嘱打印、退药、收费中心等模块，按需查阅 dist 目录。

> ⚠️ `his-empty`、`his-input-number` 等带 `his-` 前缀的全局组件来自 **his-dynamic-widget**，不要与本节组件混淆。

---

## 四、项目中实际使用情况

| 组件 / API | 使用规模 | 典型场景 |
|:-----------|:---------|:---------|
| `HisDialogImport`（全局）| 21 文件 | 列表页 Excel 导入弹窗 |
| `HisUploadFile` | 8 文件 | 附件、证照、渠道图片上传 |
| `HisUploadImage` | 3 文件 | Banner 图片上传 |
| `HisSelectAddress` / `HisSelectArea` | 各 3 文件 | 机构地址、管辖区域维护 |
| `HisRuleConfig` | 2 文件 | 体温单 / 体温测量规则条件配置 |
| `uploadOssFile` | 2 文件 | 自定义上传组件底层调用 |
| `HisLowCodePage` / `FcDesigner` / `formCreate` | 表单创建模块 | 低代码表单设计与数据渲染 |

---

## 五、组件用法示例

### 5.1 HisUploadFile / HisUploadImage — 上传

```vue
<script setup>
import { HisUploadFile, HisUploadImage } from 'his-business-widget/upload-file.js'
</script>

<template>
  <!-- 文件/图片上传：v-model 绑定 URL 字符串 -->
  <HisUploadFile
    v-model="formData.channelImageUrl"
    :limit="1"
    :file-size="500"
    size-unit="KB"
    :file-type="['png', 'jpg', 'jpeg']"
    :upload-obj="uploadObj"
    :is-public="true"
  />

  <!-- 图片上传：可指定展示宽高 -->
  <HisUploadImage
    v-model="form.imageUrl"
    :file-size="10"
    size-unit="MB"
    :width="532"
    :height="84"
    :upload-obj="uploadObj"
    :validate-event="false"
  />
</template>
```

常用属性：`v-model`（文件 URL）、`limit`（数量）、`file-size` + `size-unit`（大小限制）、`file-type`（允许类型）、`upload-obj`（上传业务参数）、`is-public`（是否公有）、`validate-event`（是否触发表单校验）。

### 5.2 HisSelectAddress / HisSelectArea — 地址与区域

```vue
<script setup>
import { HisSelectAddress, HisSelectArea } from 'his-business-widget/select-address.js'
</script>

<template>
  <!-- 省市区街道四级联动，多字段 v-model -->
  <HisSelectAddress
    v-model:province-code="form.provinceCode"
    v-model:province-name="form.provinceName"
    v-model:city-code="form.cityCode"
    v-model:city-name="form.cityName"
    v-model:district-code="form.districtCode"
    v-model:district-name="form.districtName"
    v-model:street-code="form.streetCode"
    v-model:street-name="form.streetName"
    :area-level="4"
  />

  <!-- 区域多选 -->
  <HisSelectArea
    v-model="form.gridList"
    v-model:label="areaLabel"
    multiple
    collapse-tags
    clearable
    filterable
    :parent-code="form.districtStreetCode"
  />
</template>
```

### 5.3 HisRuleConfig — 规则条件配置

```vue
<script setup>
import { HisRuleConfig } from 'his-business-widget/rule-config.js'
const ruleConfigRef = ref(null)
</script>

<template>
  <HisRuleConfig
    ref="ruleConfigRef"
    v-model="form.conditions"
    :scene-code="sceneCode"
    :show-group="true"
  />
</template>
```

`v-model` 绑定规则条件数据，`scene-code` 指定规则场景，`show-group` 控制是否分组展示。

### 5.4 uploadOssFile — 通用上传函数

```js
import { uploadOssFile } from 'his-business-widget/utils/upload.js'

uploadOssFile({
    file: rawFile.file,
    serverName: 'pharmacy',
    moduleName: 'warehouse',
    isPublic: false
}).then((res) => {
    // res.objectName / res.fullUrl
})
```

> 该函数同时在 main.js 中作为 `$uploadFilePublic` 注入给 his-dynamic-widget，供其上传类 widget 使用。

### 5.5 HisLowCodePage / FcDesigner — 低代码表单

```js
import { FcDesigner, HisLowCodePage, formCreate } from 'his-business-widget/low-code.js'
```

用于表单设计（`FcDesigner`）与低代码页面渲染（`HisLowCodePage`），集中在 `views/formCreate` 模块。

---

## 六、注意事项

1. 组件从**子路径**引入（如 `his-business-widget/upload-file.js`），不要从主入口 import 组件。
2. 使用前必须在 main.js 完成插件注册并注入 `checkPermi`/`request`/`$i18n`/`methods`。
3. 该库与 `his-dynamic-widget`、`element-plus-his` 共享 peer 依赖，注意版本兼容，避免重复打包。
4. `HisUploadFile` 等的 `v-model` 绑定的是文件 URL 字符串；`HisSelectAddress` 用多个 `v-model:xxx` 分别绑定编码与名称。
5. `his-` 前缀的全局空状态 / 数字输入组件来自 his-dynamic-widget，注意区分来源。

---

*文档结束*
