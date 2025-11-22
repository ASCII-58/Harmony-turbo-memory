---
title: 前景属性设置-视效与模糊-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-effect
generated: '2025-10-18 04:48:23'
---

设置组件的前景属性。

说明

从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## foregroundEffect

支持设备PhonePC/2in1TabletTVWearable

foregroundEffect(options: ForegroundEffectOptions): T

设置组件的前景属性。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ForegroundEffectOptions](ts-universal-attributes-foreground-effect.md#foregroundeffectoptions12) | 是 | 设置组件前景属性包括：模糊半径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## ForegroundEffectOptions12+

支持设备PhonePC/2in1TabletTVWearable

前景效果参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| radius | number | 否 | 否 | 模糊半径，取值范围：[0, +∞)，默认为0。  仅在组件范围内生效，与其他接口连用时超出组件范围的效果无法生效。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例主要演示通过foregroundEffect接口设置前景属性。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. build() {
6. Row() {
7. // $r("app.media.icon")需要替换为开发者所需的图像资源文件。
8. Image($r('app.media.icon'))
9. .width(100)
10. .height(100)
11. .foregroundEffect({ radius: 20 })
12. }
13. .width('100%')
14. .height('100%')
15. .justifyContent(FlexAlign.Center)
16. }
17. }
```

效果图如下：

radius表示模糊半径，数值越大，效果越模糊。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163910.11299888235661179930794107411335:50001231000000:2800:3F2D7D70F8734E72B5F45C0BB6BC53206F6D272E2D1A1E51E4CD7F4368857C92.jpg)
