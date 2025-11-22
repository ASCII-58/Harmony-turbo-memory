---
title: 视效设置-视效与模糊-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-filter-effect
generated: '2025-10-18 04:49:29'
---

本模块提供接口设置组件视觉效果，包括滤镜效果（如：模糊，像素扩展等）和非滤镜效果（如：点光源等）。

说明

从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## visualEffect

支持设备PhonePC/2in1TabletTVWearable

visualEffect(effect: VisualEffect): T

设置非滤镜视觉效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| effect | [VisualEffect](ts-universal-attributes-filter-effect.md#visualeffect) | 是 | 非滤镜视觉效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundFilter

支持设备PhonePC/2in1TabletTVWearable

backgroundFilter(filter: Filter): T

设置背景滤镜视觉效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filter | [Filter](ts-universal-attributes-filter-effect.md#filter) | 是 | 背景滤镜视觉效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## foregroundFilter

支持设备PhonePC/2in1TabletTVWearable

foregroundFilter(filter: Filter): T

设置前景滤镜（内容）视觉效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filter | [Filter](ts-universal-attributes-filter-effect.md#filter) | 是 | 前景滤镜（内容）视觉效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## compositingFilter

支持设备PhonePC/2in1TabletTVWearable

compositingFilter(filter: Filter): T

设置合成滤镜视觉效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filter | [Filter](ts-universal-attributes-filter-effect.md#filter) | 是 | 合成滤镜视觉效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## Filter

支持设备PhonePC/2in1TabletTVWearable

type Filter = Filter

导入Filter类型对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-uieffect.md#filter) | 用于将相应的效果添加到指定的组件上。 |

## VisualEffect

支持设备PhonePC/2in1TabletTVWearable

type VisualEffect = VisualEffect

导入VisualEffect类型对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](js-apis-uieffect.md#visualeffect) | 用于将相应的效果添加到指定的组件上。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例主要演示前景滤镜、背景滤镜和合成滤镜的模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { uiEffect } from '@kit.ArkGraphics2D';

4. @Entry
5. @Component
6. struct FilterEffectExample {
7. @State filterTest1: uiEffect.Filter = uiEffect.createFilter().blur(10);
8. @State filterTest2: uiEffect.Filter = uiEffect.createFilter().blur(10);
9. @State filterTest3: uiEffect.Filter = uiEffect.createFilter().blur(10);

11. build() {
12. Column({ space: 15 }) {

14. Text('foregroundFilter').fontSize(20).width('75%').fontColor('#DCDCDC')
15. Text('前景滤镜')
16. .width(100)
17. .height(100)
18. .backgroundColor('#ADD8E6')
19. .backgroundImage($r("app.media.app_icon"))
20. .backgroundImageSize({ width: 80, height: 80 })
21. .foregroundFilter(this.filterTest1) // 通过 foregroundFilter 设置模糊效果

23. Text('backgroundFilter').fontSize(20).width('75%').fontColor('#DCDCDC')
24. Text('背景滤镜')
25. .width(100)
26. .height(100)
27. .backgroundColor('#ADD8E6')
28. .backgroundImage($r("app.media.app_icon"))
29. .backgroundImageSize({ width: 80, height: 80 })
30. .backgroundFilter(this.filterTest2) // 通过 backgroundFilter 设置模糊效果

32. Text('compositingFilter').fontSize(20).width('75%').fontColor('#DCDCDC')
33. Text('合成滤镜')
34. .width(100)
35. .height(100)
36. .backgroundColor('#ADD8E6')
37. .backgroundImage($r("app.media.app_icon"))
38. .backgroundImageSize({ width: 80, height: 80 })
39. .compositingFilter(this.filterTest3) // 通过 compositingFilter 设置模糊效果
40. }
41. .height('100%')
42. .width('100%')
43. }
44. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163915.11974828729561547267561981036965:50001231000000:2800:BA2B19B1F77EA245F3E796ECF0204A80A0725D1315360F5CE40960727079A59A.jpg)
