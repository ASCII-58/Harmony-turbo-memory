---
title: 路径动画 (motionPath)-动画-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-motion-path-animation
generated: '2025-10-18 06:31:44'
---

设置组件进行位移动画时的运动路径。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## motionPath

支持设备PhonePC/2in1TabletTVWearable

motionPath(value: MotionPathOptions): T

设置组件的路径动画。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [MotionPathOptions](ts-motion-path-animation.md#motionpathoptions) | 是 | 设置组件的运动路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## MotionPathOptions

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| path | string | 否 | 否 | 位移动画的运动路径，使用svg路径字符串。path中支持使用start和end进行起点和终点的替代，如：'Mstart.x start.y L50 50 Lend.x end.y Z'，更多说明请参考[绘制路径](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-js-components-svg-path)。  设置为空字符串时相当于不设置路径动画。 |
| from | number | 否 | 是 | 运动路径的起点。  默认值：0.0  取值范围：[0, 1]  设置小于0或大于1的值时，按默认值0处理。 |
| to | number | 否 | 是 | 运动路径的终点。  默认值：1.0  取值范围：[0, 1]  设置小于0或大于1的值时，按默认值1处理，且满足to值 >= 异常值处理后的from值。 |
| rotatable | boolean | 否 | 是 | 是否跟随路径进行旋转。true代表跟随路径进行旋转，false代表不跟随路径进行旋转。  默认值：false |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例主要演示如何设置组件进行位移动画时的运动路径。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MotionPathExample {
5. @State toggle: boolean = true;

7. build() {
8. Column() {
9. Button('click me').margin(50)
10. .motionPath({
11. path: 'Mstart.x start.y L300 200 L300 500 Lend.x end.y',
12. from: 0.0,
13. to: 1.0,
14. rotatable: true
15. }) // 执行动画：从起点移动到(300,200)，再到(300,500)，再到终点
16. .onClick(() => {
17. this.getUIContext()?.animateTo({ duration: 4000, curve: Curve.Linear }, () => {
18. this.toggle = !this.toggle; // 通过this.toggle变化组件的位置
19. });
20. })
21. }.width('100%').height('100%').alignItems(this.toggle ? HorizontalAlign.Start : HorizontalAlign.Center)
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163640.27539540294879434375864387181417:50001231000000:2800:72F6C03D948E4FD9F9F87331934983113F216A7FB9F4BDF2424E825F2ED5E295.gif)
