---
title: 运动模糊-视效与模糊-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-motionblur
generated: '2025-10-18 04:50:34'
---

设置组件由缩放大小或位移变化引起的运动过程中的动态模糊效果。需要与动画的AnimateParam的onFinish参数配合使用。

说明

从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## motionBlur

支持设备PhonePC/2in1TabletTVWearable

motionBlur(value: MotionBlurOptions): T

在当前组件由缩放大小或位移变化引起的运动过程中，增加动态模糊效果。

1、不建议在组件内转场、共享元素转场、组件内隐式元素转场和粒子动画场景中使用该属性，否则会产生非预期效果。

2、该属性需要在开始状态将motionBlur的参数radius设置为0，否则冷启动时会有非预期效果。

3、该属性需要与动画的AnimateParam的onFinish参数配合使用,需要在运动模糊动画结束后将motionBlur的参数radius置为0，否则会产生非预期效果。

4、在使用该属性过程中，不要在使用过程中频繁更改同一个组件的模糊半径，否则会产生非预期效果。比如示例中的动画，频繁点击会出现模糊效果偶尔失效的情况。

5、运动模糊锚点坐标需要与动画缩放的锚点保持一致，否则会产生非预期效果。

6、模糊半径建议设置1以内，否则会产生非预期效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [MotionBlurOptions](ts-universal-attributes-motionblur.md#motionbluroptions对象说明) | 是 | 定义运动模糊参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## motionBlur18+

支持设备PhonePC/2in1TabletTVWearable

motionBlur(motionBlur: Optional<MotionBlurOptions>): T

在当前组件由缩放大小或位移变化引起的运动过程中，增加动态模糊效果。与[motionBlur](ts-universal-attributes-motionblur.md#motionblur)相比，motionBlur参数新增了对undefined类型的支持。

1、不建议在组件内转场、共享元素转场、组件内隐式元素转场、粒子动画场景下使用该属性，否则会产生非预期效果。

2、该属性需要在开始状态将motionBlur的参数radius设置为0，否则冷启动时会有非预期效果。

3、该属性需要与动画的AnimateParam的onFinish参数配合使用，需要在运动模糊动画结束后将motionBlur的参数radius置为0，否则会产生非预期效果。

4、在使用该属性过程中，不要在使用过程中频繁更改同一个组件的模糊半径，否则会产生非预期效果。比如示例中的动画，频繁点击会出现模糊效果偶尔失效的情况。

5、运动模糊锚点坐标需要与动画缩放的锚点保持一致，否则会产生非预期效果。

6、模糊半径建议设置1以内，否则会产生非预期效果。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| motionBlur | Optional<[MotionBlurOptions](ts-universal-attributes-motionblur.md#motionbluroptions对象说明)> | 是 | 定义运动模糊参数。  当motionBlur的值为undefined时，维持之前取值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## MotionBlurOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

运动模糊选项。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| radius | number | 否 | 否 | 模糊半径，取值范围[0.0, ∞)，建议设置1.0以内。 |
| anchor | [MotionBlurAnchor](ts-universal-attributes-motionblur.md#motionbluranchor对象说明) | 否 | 否 | 运动模糊锚点坐标。运动模糊锚点坐标设置时需要与动画缩放的锚点保持一致设置。 |

## MotionBlurAnchor对象说明

支持设备PhonePC/2in1TabletTVWearable

运动模糊锚坐标。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | 锚点坐标x值，取值范围[0.0, 1.0]。 |
| y | number | 否 | 否 | 锚点坐标y值，取值范围[0.0, 1.0]。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

属性动画状态下添加运动模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { curves } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct MotionBlurTest {
7. @State widthSize: number = 400;
8. @State heightSize: number = 320;
9. @State flag: boolean = true;
10. @State radius: number = 0;
11. @State x: number = 0;
12. @State y: number = 0;

14. build() {
15. Column() {
16. Column() {
17. // $r("app.media.testImg")需要替换为开发者所需的图像资源文件。
18. Image($r('app.media.testImg'))
19. .width(this.widthSize)
20. .height(this.heightSize)
21. .onClick(() => {
22. this.radius = 5;
23. this.x = 0.5;
24. this.y = 0.5;
25. if (this.flag) {
26. this.widthSize = 100;
27. this.heightSize = 80;
28. } else {
29. this.widthSize = 400;
30. this.heightSize = 320;
31. }
32. this.flag = !this.flag;
33. })
34. .animation({
35. duration: 2000,
36. curve: curves.springCurve(10, 1, 228, 30),
37. onFinish: () => {
38. this.radius = 0;
39. }
40. })
41. .motionBlur({ radius: this.radius, anchor: { x: this.x, y: this.y } })
42. }
43. }.width('100%').margin({ top: 5 })
44. }
45. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163919.31774914332359311994138477069825:50001231000000:2800:E7A7CA7D4C5301D1C7CE565F838DAF6E4F47CCE66239CBEF8D5ABA2D75F47CB4.gif)
