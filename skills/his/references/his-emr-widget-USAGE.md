# his-emr-widget 电子病历组件库文档

> 本文档记录 `his-emr-widget`（电子病历组件库）的接入与用法。
> 版本：`0.1.324-prod.0`。内容基于 his-main-web / his-workstation-web / his-admin-web 等兄弟项目的真实引用整理。
> ⚠️ 当前 his-base-web 项目**尚未引入**该库，本文档供需要接入 EMR 能力时参考。

---

## 一、定位与依赖

`his-emr-widget` 提供电子病历相关的**设计器、表单渲染、护理文书、体温单/产程图、打印/PDF/OFD** 等能力，是 EMR 业务的核心组件库。

**peer 依赖**：`vue`、`element-plus-his`、`@vueuse/core`、`pinia`、`socket.io-client`。

> 该库体积较大（打包后 EMR chunk 约 2.7MB），建议按需懒加载，避免进入首屏入口包（见第五节）。

---

## 二、全局注册与初始化

### 2.1 常规注册（如 his-admin-web）

```js
import HisEmrWidget from 'his-emr-widget'

app.use(HisEmrWidget, {
    checkPermi,
    request,
    lang: i18n.global.locale.value,
    t: i18n.global.t,
    tinymceUrl: '/static/tinymce/5.10.7/tinymce.min.js',
    pdfjsWorkSrc: '/static/pdfjs/pdf.worker.js',
    pdfjsSrc: '/static/pdfjs/pdf.js'
})
```

常用初始化参数：`checkPermi`（权限）、`request`（请求）、`lang` / `t` / `i18n`（国际化）、`tinymceUrl`（富文本）、`pdfjsSrc` / `pdfjsWorkSrc`（PDF）、上传/CA/PDF 相关函数与组件（见 2.2）。

### 2.2 运行时配置 setConfig

除插件安装外，还通过 `setConfig` 在运行期注入配置（如院区名、系统配置）：

```js
import { setConfig } from 'his-emr-widget'

setConfig({ campusName })
setConfig({ systemConfigs: res.data })
```

### 2.3 懒加载注册（推荐，如 his-workstation-web）

用 Vite alias 把 `his-emr-widget` 精确指向一个 shim 文件，只有用到 EMR 的路由/弹窗才加载该 chunk：

```js
// plugins/emr-lazy.js
import 'his-emr-widget/dist/index.css'
import * as EMR from 'his-emr-widget/dist/index.js'

const app = getEmrApp()          // 入口处先登记 app 实例
if (app) {
    app.use(EMR.default, getEmrOptions())
    EMR.setConfig(getEmrConfig()) // 回放提前到达的配置
}
export * from 'his-emr-widget/dist/index.js'
```

> 关键点：配置可能早于模块加载到达，先用 `emrConfig` 缓存，install 完成后统一 `setConfig` 回放。

---

## 三、导出清单

### 3.1 组件

| 组件 | 用途 |
|:-----|:-----|
| `EmrDesign` | 病历模板设计器 |
| `EmrForm` / `EmrFormInp` / `EmrFormRecord` | 病历表单渲染 / 输入 / 记录 |
| `EmrNursing` | 护理文书 |
| `EmrTempDiff` / `EmrTempPreview` | 体温单对比 / 预览 |
| `EmrTemperatureChart` | 体温单图表 |
| `EmrTemperaturePrintWrapper` | 体温单打印包装 |
| `LaborChart` | 产程图 |
| `ProtocolDesign` | 方案设计 |
| `MedicalRecordsQualityControl` | 病案质控 |
| `NursingRecordPreview` | 护理记录预览 |
| `RichContent` / `SymbolList` | 富文本 / 特殊符号 |
| `EmrFileUploadPop` | 病历文件上传弹窗 |
| `BatchPrintSelectDialog` / `PrintSetting` / `PrintSettingDialog` | 批量打印 / 打印设置 |
| `PhraseDialog` | 常用语 |

### 3.2 工具函数与 hooks

- 数据处理：`compressToGzipBase64`、`decompressGzipBase64`、`getDisplayContent`、`getDomImgFile`、`handleDomImgPreview`、`imagePreviewManager`、`replaceImgWithTextPlaceholder`
- HTML 获取：`getAlleryHistoryText`、`getExaminationsHtml`、`getLaboratoryTestsHtml`、`getPrescriptionHtml`、`getTreatmentHtml`
- 打印 / PDF：`printNursingRecord`、`printPdfSilent`、`printTemperatureCharts`、`getPdfBySocket`、`getHtmlPdfBySocket`、`getPdfPrintOptions`、`getElectronPrintOptions`
- hooks：`useBatchPrintTaskV2`、`useDoubleClickEvent`、`useEditorStore`
- 常量 / 配置：`WIDGET_TYPE`、`setConfig`

---

## 四、常用用法示例

```vue
<script setup>
import { EmrForm, EmrFormInp, EmrFormRecord, EmrTemperatureChart, BatchPrintSelectDialog } from 'his-emr-widget'
</script>

<template>
  <!-- 病历模板设计 -->
  <EmrDesign :id="$route.query.id" :draft-id="$route.query.draftId" :template-type="$route.query.templateType" @saved="handleSaved" @back="goBack" />

  <!-- 病历表单渲染（多出现在门诊/住院病历页面）-->
  <EmrForm :patient-id="patientId" :visit-id="visitId" />
  <EmrFormInp :patient-id="patientId" />
  <EmrFormRecord :patient-id="patientId" />
  <EmrTemperatureChart :patient-id="patientId" />
  <BatchPrintSelectDialog v-model="printVisible" />
</template>
```

> 具体 props 以实际版本类型声明为准；上述为兄弟项目常见调用形态。

---

## 五、注意事项

1. 该库未在 his-base-web 依赖中，使用前需 `yarn add his-emr-widget` 并在 `vite.config.js` 配置（如采用懒加载需设置 alias 与 dedupe）。
2. 体积较大，推荐懒加载方案（见 2.3），避免首屏引入 2.7MB 的 chunk。
3. 需注入 PDF.js / TinyMCE 静态资源路径，否则富文本与 PDF 预览不可用。
4. `setConfig` 可在任意时刻调用更新配置；懒加载场景下注意配置回放。
5. 与 `his-business-widget` 协作：上传、CA 认证、医嘱 PDF、打印组件等通过初始化参数注入（见 2.2），避免直接耦合。

---

*文档结束*
