# his-survey-widget 量表组件库文档

> 本文档记录 `his-survey-widget`（量表 / 评估问卷组件库）的接入与用法，内容基于 his-base-web 项目的真实引用整理。
> 版本：`0.0.1-beta.16`。该库提供评估量表的设计器与展示、API 数据与设计数据之间的转换工具。

---

## 一、定位与依赖

`his-survey-widget` 面向**量表 / 评估问卷**场景，核心是 `SurveyDesign`（量表设计器）。项目中的「评分评估模型」模块用它设计评估项。

**peer 依赖**（由业务项目提供）：`vue`、`element-plus-his`、`his-dynamic-widget`、`@vueuse/core`、`vuedraggable`、`sortablejs`。

---

## 二、全局注册与初始化（main.js）

```js
import HisSurveyWidget from 'his-survey-widget'
import 'his-survey-widget/dist/index.css'

app.use(HisSurveyWidget, {
    $i18n: i18n,        // 国际化实例
    $getDict: queryDict, // 数据字典查询
    $request: request    // axios 实例
})
```

> 三个注入项务必提供，否则设计器内的字典、请求与国际化会失效。

---

## 三、导出清单

主入口 `his-survey-widget` 导出：

| 导出 | 类型 | 用途 |
|:-----|:-----|:-----|
| `SurveyDesign` | 组件 | 量表 / 评估项设计器（最常用）|
| `SurveyDisplay` | 组件 | 量表展示 / 填写 |
| `processApiDataToDesignData` | 函数 | 后端 API 数据 → 设计器数据 |
| `processDesignDataToApiData` | 函数 | 设计器数据 → 后端 API 数据 |
| `default` | 插件 | Vue 插件（app.use 用）|

子路径导出：`his-survey-widget/validate`（校验）、`his-survey-widget/hooks`（hooks），以及样式 `his-survey-widget/dist/index.css`、语言包 `dist/locale/{en,zh-cn}.js`。

---

## 四、项目中实际使用

在 `views/scoreEvaluateModel/evaluateModelList/EvaluateModel.vue`（评分评估模型）中使用：

- `SurveyDesign` 渲染评估项设计 Tab，`v-model:design-list` 绑定设计数据，`design-title` 传标题，`is-detail` 控制只读。
- `processApiDataToDesignData` 把详情接口的 `itemList` 转成设计器数据回填。
- 通过 ref 调用 `getSaveData()` 拿到待保存数据，补充业务字段后提交。

---

## 五、用法示例

### 5.1 设计器基本用法

```vue
<script setup>
import { SurveyDesign, processApiDataToDesignData } from 'his-survey-widget'

const surveyDesignRef = ref(null)
const surveyDesignData = ref([])

// 详情回填：接口数据 -> 设计器数据
async function loadDetail(id) {
    const resp = await getAssessmentModelDetail(id)
    surveyDesignData.value = await processApiDataToDesignData(resp.data?.itemList || [])
}

// 保存：设计器数据 -> 接口数据
async function save() {
    const list = surveyDesignRef.value.getSaveData()
    list.forEach((x) => (x.assessmentId = currentId.value))
    await batchSaveAssessmentModelItems(list)
}
</script>

<template>
    <SurveyDesign
        ref="surveyDesignRef"
        v-model:design-list="surveyDesignData"
        :design-title="formData.assessmentName"
        :is-detail="operateType === 'detail'"
    />
</template>
```

### 5.2 关键 API

- `v-model:design-list`：设计器数据（数组），双向绑定。
- `design-title`：设计器标题。
- `is-detail`：只读模式（详情页传 `true`）。
- `ref.getSaveData()`：获取当前设计数据用于提交（返回数组）。
- `processApiDataToDesignData(apiList)`：后端数据转设计数据（异步）。
- `processDesignDataToApiData(designList)`：设计数据转后端数据。

---

## 六、注意事项

1. 使用前先 `app.use(HisSurveyWidget, { $i18n, $getDict, $request })` 并引入 `dist/index.css`。
2. 设计数据与 API 数据格式不同，必须用 `processApiDataToDesignData` / `processDesignDataToApiData` 转换，不要直接混用。
3. 保存时通过组件 ref 的 `getSaveData()` 取数据，再补充业务字段（如 `assessmentId`）后提交。
4. 该库依赖 `element-plus-his` 与 `his-dynamic-widget`，注意版本兼容。

---

*文档结束*
