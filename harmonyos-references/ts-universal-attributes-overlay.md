---
title: 浮层-基础属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-overlay
generated: '2025-10-18 04:37:28'
---

设置组件的浮层。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## overlay

支持设备PhonePC/2in1TabletTVWearable

overlay(value: string | CustomBuilder | ComponentContent, options?: OverlayOptions ): T

在当前组件上，增加遮罩文本或者叠加自定义组件以及ComponentContent作为该组件的浮层。浮层的定位同样基于当前组件进行计算。浮层不通过组件树进行渲染，部分接口（例如[getRectangleById](js-apis-arkui-componentutils.md#componentutilsgetrectanglebyiddeprecated)）不支持获取浮层中的组件。

说明

overlay会将浮层组件覆盖在所绑定的组件上方，阻塞用户对浮层下方组件的所有交互操作。若需用户可操作下方组件，应参照[示例2（通过builder设置浮层）](ts-universal-attributes-overlay.md#示例2通过builder设置浮层)中的实现，在浮层builder的最外层组件上配置.hitTestBehavior(HitTestMode.Transparent)。此配置在通过浮层实现水印时尤其重要，因为水印显示不应妨碍用户对下层组件的操作。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | [CustomBuilder](ts-types.md#custombuilder8)10+ | [ComponentContent](ts-universal-attributes-overlay.md#componentcontent12)12+ | 是 | 遮罩文本内容或自定义组件构造函数。  **说明：**  自定义组件作为浮层时，不支持键盘走焦到自定义组件中。通过CustomBuilder设置浮层时，浮层中的内容会在页面刷新时销毁并重新创建，存在一定的性能损耗，页面频繁刷新的场景推荐使用ComponentContent方式设置浮层。 |
| options | [OverlayOptions](ts-universal-attributes-overlay.md#overlayoptions12) | 否 | 浮层的定位。  **说明：**  API version 12之前，options:  {  align?: [Alignment](ts-appendix-enums.md#alignment),  offset?: {x?: number, y?: number}  } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

overlay节点不支持onAppear和onDisappear等和节点挂载/卸载相关的事件。

## OverlayOptions12+

支持设备PhonePC/2in1TabletTVWearable

说明

为规范匿名对象的定义，API 12版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| align7+ | [Alignment](ts-appendix-enums.md#alignment) | 否 | 是 | 设置浮层相对于组件的方位。  默认值：TopStart  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| offset7+ | [OverlayOffset](ts-universal-attributes-overlay.md#overlayoffset12) | 否 | 是 | 设置浮层基于自身左上角的偏移量。浮层默认处于组件左上角。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

说明

align和offset都设置时，效果重叠，浮层相对于组件方位定位后，再基于当前位置的左上角进行偏移。

## OverlayOffset12+

支持设备PhonePC/2in1TabletTVWearable

说明

为规范匿名对象的定义，API 12版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x7+ | number | 否 | 是 | 横向偏移量。  单位：vp  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| y7+ | number | 否 | 是 | 纵向偏移量。  单位：vp  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## ComponentContent12+

支持设备PhonePC/2in1TabletTVWearable

type ComponentContent<T = Object> = ComponentContent<T>

组件内容的实体封装。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [ComponentContent](js-apis-arkui-componentcontent.md)<T> | 组件内容的实体封装。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（通过string设置浮层）

该示例通过传入string设置浮层。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OverlayExample {
5. build() {
6. Column() {
7. Column() {
8. Text('floating layer')
9. .fontSize(12).fontColor(0xCCCCCC).maxLines(1)
10. Column() {
11. Image($r('app.media.img'))
12. .width(240).height(240)
13. .overlay("Winter is a beautiful season, especially when it snows.", {
14. align: Alignment.Bottom,
15. offset: { x: 0, y: -15 }
16. })
17. }.border({ color: Color.Black, width: 2 })
18. }.width('100%')
19. }.padding({ top: 20 })
20. }
21. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163859.53600301946245644084430263455266:50001231000000:2800:3041B05F9AB775E03963EBA0F58DF221FE1B377AE5DD86EDA7A11EE1D0800D14.png)

### 示例2（通过builder设置浮层）

该示例通过传入builder设置浮层。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OverlayExample {
5. @Builder OverlayNode() {
6. Column() {
7. Image($r('app.media.img1'))
8. Text("This is overlayNode").fontSize(20).fontColor(Color.White)
9. }
10. .width(180)
11. .height(180)
12. .alignItems(HorizontalAlign.Center)
13. .hitTestBehavior(HitTestMode.Transparent) // 配置浮层不阻塞交互
14. }

16. build() {
17. Column() {
18. Image($r('app.media.img2'))
19. .overlay(this.OverlayNode(), { align: Alignment.Center })
20. .objectFit(ImageFit.Contain)
21. }.width('100%')
22. .border({ color: Color.Black, width: 2 }).padding(20)
23. }
24. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163859.86363977691999447972892760211345:50001231000000:2800:E716C06B3398DD641C56B3236F55CD0C573E72E51F361F040A9AD167378E7B7A.png)

### 示例3（通过ComponentContent设置浮层）

该示例通过overlay传入了ComponentContent使backgroundColor不断发生变化。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ComponentContent } from '@kit.ArkUI';

4. class Params{
5. backgroundColor: string | Resource = ""
6. constructor(backgroundColor: string | Resource) {
7. this.backgroundColor = backgroundColor;
8. }
9. }

11. @Builder
12. function overlayBuilder(params: Params){
13. Row(){
14. }.width('100%').height('100%').backgroundColor(params.backgroundColor)
15. }

17. @Entry
18. @Component
19. struct Page_4040 {
20. @State overlayColor: string = 'rgba(0, 0, 0, 0.6)';
21. private uiContext: UIContext = this.getUIContext();
22. private overlayNode: ComponentContent<Params> = new ComponentContent(this.uiContext, wrapBuilder(overlayBuilder), new Params(this.overlayColor))

24. aboutToAppear(): void {
25. setInterval(() => {
26. if (this.overlayColor.includes('0.6')) {
27. this.overlayColor = 'rgba(0, 0, 0, 0.1)'
28. this.overlayNode.update(new Params(this.overlayColor));
29. } else {
30. this.overlayColor = 'rgba(0, 0, 0, 0.6)'
31. this.overlayNode.update(new Params(this.overlayColor));
32. }
33. }, 1000)
34. }

36. build() {
37. Row() {
38. Column(){
39. Text(this.overlayColor)
40. .fontSize(40)
41. .fontWeight(FontWeight.Bold)
42. }
43. .width('100%')
44. }
45. .height('100%')
46. .overlay(this.overlayNode)
47. }
48. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163859.61197295115955031858236649681504:50001231000000:2800:8FDB7A051C9BA6B5CCEFA8E77A8CBBA70A014C5D71F09659EF69B6941EDFF586.gif)
