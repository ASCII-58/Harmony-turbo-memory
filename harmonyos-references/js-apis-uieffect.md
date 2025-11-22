---
title: '@ohos.graphics.uiEffect (效果级联)-ArkTS API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-uieffect
generated: '2025-10-18 14:22:36'
---

本模块提供组件效果的一些基础能力，包括模糊、边缘像素扩展、提亮等。效果被分为Filter和VisualEffect大类，同类效果可以级联在一个效果大类的实例下。在实际开发中，模糊可用于背景虚化，提亮可用于亮屏显示等。

- [Filter](js-apis-uieffect.md#filter)：用于添加指定Filter效果到组件上。
- [VisualEffect](js-apis-uieffect.md#visualeffect)：用于添加指定VisualEffect效果到组件上。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { uiEffect }
from "@kit.ArkGraphics2D";
```

## uiEffect.createFilter

支持设备PhonePC/2in1TabletWearable

createFilter(): Filter

创建Filter实例用于给组件添加多种filter效果。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-uieffect.md#filter) | 返回Filter的头节点。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filter : uiEffect.Filter = uiEffect.createFilter()
```

## uiEffect.createEffect

支持设备PhonePC/2in1TabletWearable

createEffect(): VisualEffect

创建VisualEffect实例用于给组件添加多种effect效果。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisualEffect](js-apis-uieffect.md#visualeffect) | 返回VisualEffect的头节点。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let visualEffect : uiEffect.VisualEffect = uiEffect.createEffect()
```

## Filter

支持设备PhonePC/2in1TabletWearable

Filter效果类，用于将相应的效果添加到指定的组件上。在调用Filter的方法前，需要先通过[createFilter](js-apis-uieffect.md#uieffectcreatefilter)创建一个Filter实例。

### blur

支持设备PhonePC/2in1TabletWearable

blur(blurRadius: number): Filter

将模糊效果添加至组件上。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| blurRadius | number | 是 | 模糊半径。  取值需大于等于0，模糊半径越大，模糊效果越强。  模糊半径为0时无模糊效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-uieffect.md#filter) | 返回挂载了模糊效果的Filter。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ts
2. import { uiEffect } from '@kit.ArkGraphics2D';

4. let filter: uiEffect.Filter = uiEffect.createFilter();
5. filter.blur(10);

7. @Entry
8. @Component
9. struct UIEffectFilterExample {
10. build(){
11. Column({ space: 15 }) {
12. Text('UIEffectFilter').fontSize(20).width('75%').fontColor('#DCDCDC')
13. Image($r('app.media.foreground'))
14. .width(100)
15. .height(100)
16. .backgroundImage($r('app.media.background'))
17. .backgroundImagePosition(Alignment.Center)
18. .backgroundImageSize({ width: 90, height: 90 })
19. .backgroundFilter(filter)
20. }
21. .height('100%')
22. .width('100%')
23. }
24. }
```

## VisualEffect

支持设备PhonePC/2in1TabletWearable

VisualEffect效果类，用于将相应的效果添加到指定的组件上。在调用VisualEffect的方法前，需要先通过[createEffect](js-apis-uieffect.md#uieffectcreateeffect)创建一个VisualEffect实例。
