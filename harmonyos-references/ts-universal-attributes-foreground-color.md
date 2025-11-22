---
title: 前景色设置-视效与模糊-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-foreground-color
generated: '2025-10-18 04:47:51'
---

设置组件的前景色。与背景色相对应，前景色会影响绘制组件内容的颜色。主要影响文字的颜色、形状绘制组件的填充色。

说明

从API version 10开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## foregroundColor

支持设备PhonePC/2in1TabletTVWearable

foregroundColor(value: ResourceColor | ColoringStrategy): T

设置组件的前景色。当组件未设置前景色，默认继承父组件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | [ColoringStrategy](ts-appendix-enums.md#coloringstrategy10) | 是 | 设置组件的前景颜色或者根据智能取色策略设置前景颜色。不支持属性动画。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## foregroundColor18+

支持设备PhonePC/2in1TabletTVWearable

foregroundColor(color: Optional<ResourceColor | ColoringStrategy>): T

设置组件的前景色。当组件未设置前景色，默认继承父组件。与[foregroundColor](ts-universal-attributes-foreground-color.md#foregroundcolor)相比，color参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | Optional<[ResourceColor](ts-types.md#resourcecolor) | [ColoringStrategy](ts-appendix-enums.md#coloringstrategy10)> | 是 | 设置组件的前景颜色或者根据智能取色策略设置前景颜色。不支持属性动画。  当color的值为undefined时，维持之前取值或组件默认取值，具体行为不同组件可能会有差异，建议开发者使用确定颜色或[ColoringStrategy](ts-appendix-enums.md#coloringstrategy10)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（使用前景色设置）

该示例主要演示通过foregroundColor设置前置景色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ForegroundColorExample {
5. build() {
6. Column({ space: 100 }) {
7. // 绘制一个直径为150的圆，默认填充色为黑色
8. Circle({ width: 150, height: 200 }).margin(20)
9. // 绘制一个直径为150的圆，设置前景色为橙色
10. Circle({ width: 150, height: 200 }).foregroundColor(Color.Orange)
11. }.width('100%').backgroundColor(Color.Gray)
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163906.86836097500095229679798918704066:50001231000000:2800:CE2447B4E17E0F2DDB2F8EB11F528A9525E004398F3A9303426309EE3FD3DBD8.png)

### 示例2（设置前景色为组件背景色反色）

该示例通过ColoringStrategy.INVERT将前置景色设置为背景色反色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ColoringStrategyExample {
5. build() {
6. Column({ space: 100 }) {
7. // 绘制一个直径为150的圆,默认填充色为黑色
8. Circle({ width: 150, height: 200 })
9. // 绘制一个直径为150的圆，设置前景色为组件背景色的反色
10. Circle({ width: 150, height: 200 })
11. .backgroundColor(Color.Black)
12. .foregroundColor(ColoringStrategy.INVERT)
13. }.width('100%')
14. }
15. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163906.14911489529507920413288816703948:50001231000000:2800:56D190206EFA1963506F1D8FB90957127575F6483E8E7A7B2991C76F93D8DE8A.png)

### 示例3（前置景色未继承父组件）

该示例主要演示组件同时设置前置景色和背景色与只设置背景色的效果对比。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ForegroundColorInherit {
5. build() {
6. Column() {
7. Button('设置前景色为橘色').fontSize(20).foregroundColor(Color.Orange).backgroundColor(Color.Gray)
8. Divider()
9. Button('未设置前景色继承自父组件').fontSize(20).backgroundColor(Color.Gray)
10. }.foregroundColor(Color.Pink)
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163906.96539812956090019227710277829601:50001231000000:2800:01D87911C71C6D483278415AF26C4286B2F5ECA1543853866D375794D44E649B.png)
