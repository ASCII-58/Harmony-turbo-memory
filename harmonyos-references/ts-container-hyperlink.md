---
title: Hyperlink-文本与输入-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-hyperlink
generated: '2025-10-18 05:55:40'
---

超链接组件，组件宽高范围内点击实现跳转。

说明

- 该组件从API Version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 该组件仅支持与系统浏览器配合使用。

## 需要权限

支持设备PhonePC/2in1TabletTVWearable

跳转的目标应用使用网络时，需要申请权限ohos.permission.INTERNET。具体申请方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含[Image](ts-basic-components-image.md)子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

Hyperlink(address: string | Resource, content?: string | Resource)

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| address | string | [Resource](ts-types.md#resource) | 是 | Hyperlink组件跳转的网页。 |
| content | string | [Resource](ts-types.md#resource) | 否 | Hyperlink组件中超链接显示文本。  **说明：**  组件内有子组件时，不显示超链接文本。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### color

支持设备PhonePC/2in1TabletTVWearable

color(value: Color | number | string | Resource)

设置超链接文本的颜色。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Color](ts-appendix-enums.md#color) | number | string | [Resource](ts-types.md#resource) | 是 | 超链接文本的颜色。  phone默认值：#ff0a59f7 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例展示了超链接图片和文本跳转的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct HyperlinkExample {
4. build() {
5. Column() {
6. Column() {
7. Hyperlink('https://example.com/') {
8. // $r('app.media.bg')需要替换为开发者所需的图像资源文件。
9. Image($r('app.media.bg'))
10. .width(200)
11. .height(100)
12. }
13. }

15. Column() {
16. Hyperlink('https://example.com/', 'Go to the developer website') {
17. }
18. .color(Color.Blue)
19. }
20. }.width('100%').height('100%').justifyContent(FlexAlign.Center)
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163708.63435113310071339943162422889420:50001231000000:2800:48C9522A66ABF8CDC662D20F3F48EFE4716B1638189DA510FB10A120E9E224C1.png)
