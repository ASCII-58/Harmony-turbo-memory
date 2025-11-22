---
title: Blank-空白与分隔-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-blank
generated: '2025-10-18 06:09:52'
---

空白填充组件，在容器主轴方向上，空白填充组件具有自动填充容器空余部分的能力。仅当父组件为[Row](ts-container-row.md)/[Column](ts-container-column.md)/[Flex](ts-container-flex.md)时生效。

说明

该组件从API Version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 接口

支持设备PhonePC/2in1TabletTVWearable

Blank(min?: number | string)

创建空白填充组件。

从API version 10开始：

- Blank在父容器[Row](ts-container-row.md)、[Column](ts-container-column.md)、[Flex](ts-container-flex.md)主轴方向上未设置大小时会自动拉伸、压缩，设置了大小或容器自适应子节点大小时不会自动拉伸、压缩。
- Blank设置主轴方向大小（size）与min时约束关系为max(min, size)。
- Blank在父容器交叉轴上设置大小时不会撑满父容器交叉轴，交叉轴不设置大小时alignSelf默认值为ItemAlign.Stretch，会撑满容器交叉轴。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| min | number | string | 否 | 空白填充组件在容器主轴上的最小大小。  默认值：0，number类型单位为vp, string类型可以显式指定[像素单位](ts-pixel-units.md)，如'10px'。不指定像素单位时，默认单位vp，如'10'，等同于10vp。  非法值：按默认值处理。  **说明：**  不支持设置百分比。负值使用默认值。当最小值大于容器可用空间时，使用最小值作为自身大小并超出容器。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### color

支持设备PhonePC/2in1TabletTVWearable

color(value: ResourceColor)

设置空白填充的填充颜色，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | 空白填充的填充颜色。  默认值：Color.Transparent  非法值：按默认值处理。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（占满空余空间）

Blank组件在横竖屏占满空余空间效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BlankExample {
5. build() {
6. Column() {
7. Row() {
8. Text('Bluetooth').fontSize(18)
9. Blank()
10. Toggle({ type: ToggleType.Switch }).margin({ top: 14, bottom: 14, left: 6, right: 6 })
11. }.width('100%').backgroundColor(0xFFFFFF).borderRadius(15).padding({ left: 12 })
12. }.backgroundColor(0xEFEFEF).padding(20)
13. }
14. }
```

竖屏状态

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163434.99977501218308232319602347923233:50001231000000:2800:F7921EB48CA260D21D744E03D77CA23C076C061DCECA7108855588DE87179108.gif)

横屏状态

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163434.24517301592022951262198629579034:50001231000000:2800:6863814684ACD13896D7D912FAF903190B3D723F689D11CE58374F2AC772FB46.gif)

### 示例2（填充固定宽度）

Blank组件的父组件未设置宽度时，min参数的使用效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BlankExample {
5. build() {
6. Column({ space: 20 }) {
7. // Blank父组件不设置宽度时，Blank失效，可以通过设置min最小宽度填充固定宽度
8. Row() {
9. Text('Bluetooth').fontSize(18)
10. Blank().color(Color.Yellow)
11. Toggle({ type: ToggleType.Switch }).margin({ top: 14, bottom: 14, left: 6, right: 6 })
12. }.backgroundColor(0xFFFFFF).borderRadius(15).padding({ left: 12 })

14. Row() {
15. Text('Bluetooth').fontSize(18)
16. // 设置最小宽度为160
17. Blank('160').color(Color.Yellow)
18. Toggle({ type: ToggleType.Switch }).margin({ top: 14, bottom: 14, left: 6, right: 6 })
19. }.backgroundColor(0xFFFFFF).borderRadius(15).padding({ left: 12 })

21. }.backgroundColor(0xEFEFEF).padding(20).width('100%')
22. }
23. }
```

Blank父组件未设置宽度时，子组件间无空白填充，使用min参数设置填充尺寸

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163434.55859018796916956992719732611755:50001231000000:2800:D24E0A0B570D2B81C1909CFDB5D9F8B0BC04BC38F4FA9A27F2E36CA3EA7878F4.png)
