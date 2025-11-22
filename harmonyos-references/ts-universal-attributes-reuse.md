---
title: 复用选项-其他-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-reuse
generated: '2025-10-18 05:08:35'
---

reuse属性用于给@ReusableV2装饰的自定义组件指定复用选项。

本文档仅为API参考说明。实际功能使用与限制见[@ReusableV2装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-reusablev2)。

说明

从API Version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## reuse

支持设备PhonePC/2in1TabletTVWearable

reuse(options: ReuseOptions): T

复用选项，用于设置V2自定义组件的复用选项。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ReuseOptions](ts-universal-attributes-reuse.md#reuseoptions) | 是 | 复用选项，用于配置复用相关信息，由开发者指定。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## ReuseOptions

支持设备PhonePC/2in1TabletTVWearable

复用选项信息。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| reuseId | [ReuseIdCallback](ts-universal-attributes-reuse.md#reuseidcallback) | 否 | 是 | 复用标识id，相同复用标识id的V2自定义组件会被互相复用。默认的复用标识id为自定义组件名。 |

## ReuseIdCallback

支持设备PhonePC/2in1TabletTVWearable

type ReuseIdCallback = () => string

获取复用标识id的回调方法。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 复用标识id，由开发者指定。  未指定或使用空字符串''作为复用标识id时，将默认使用自定义组件名。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @ComponentV2
3. struct Index {
4. build() {
5. Column() {
6. ReusableV2Component()
7. .reuse({reuseId: () => 'reuseComponent'}) // 使用'reuseComponent'作为reuseId
8. ReusableV2Component()
9. .reuse({reuseId: () => ''}) // 使用空字符串将默认使用组件名'ReusableV2Component'作为reuseId
10. ReusableV2Component() // 未指定reuseId将默认使用组件名'ReusableV2Component'作为reuseId
11. }
12. }
13. }
14. @ReusableV2
15. @ComponentV2
16. struct ReusableV2Component {
17. build() {
18. }
19. }
```
