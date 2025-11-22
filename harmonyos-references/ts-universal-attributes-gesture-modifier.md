---
title: 动态手势设置-动态属性与自定义-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-gesture-modifier
generated: '2025-10-18 05:04:46'
---

动态设置组件绑定的手势，支持在属性设置时使用if/else语法。

说明

从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## gestureModifier

支持设备PhonePC/2in1TabletTVWearable

gestureModifier(modifier: GestureModifier): T

动态设置组件绑定的手势。

说明

gestureModifier不支持自定义组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modifier | [GestureModifier](ts-universal-attributes-gesture-modifier.md#gesturemodifier-1) | 是 | 动态设置当前组件的手势绑定，支持if/else语法。  modifier: 手势修改器，开发者需自定义class实现GestureModifier接口。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## GestureModifier

支持设备PhonePC/2in1TabletTVWearable

开发者需要自定义class实现GestureModifier接口。

### applyGesture

支持设备PhonePC/2in1TabletTVWearable

applyGesture(event: UIGestureEvent): void

手势更新函数。

开发者可根据需要自定义实现该方法，对组件设置需要绑定的手势，支持使用if/else语法进行动态设置。若在当次手势操作过程中触发了组件上的手势动态切换，该切换效果在当次手势结束（所有手指抬起）后的下一次手势操作中生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [UIGestureEvent](ts-uigestureevent.md#uigestureevent) | 是 | UIGestureEvent对象，用于设置组件需要绑定的手势。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（动态绑定手势）

该示例通过gestureModifier动态设置组件绑定的手势。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. class MyButtonModifier implements GestureModifier {
3. supportDoubleTap: boolean = true;

5. applyGesture(event: UIGestureEvent): void {
6. if (this.supportDoubleTap) {
7. event.addGesture(
8. new TapGestureHandler({ count: 2, fingers: 1 })
9. .tag("aaa")
10. .onAction((event: GestureEvent) => {
11. console.info('Gesture Info is', JSON.stringify(event));
12. console.info('button tap');
13. })
14. )
15. } else {
16. event.addGesture(
17. new PanGestureHandler()
18. .onActionStart(() => {
19. console.info('Pan start');
20. })
21. )
22. }
23. }
24. }

26. @Entry
27. @Component
28. struct Index {
29. @State modifier: MyButtonModifier = new MyButtonModifier();

31. build() {
32. Row() {
33. Column() {
34. Column()
35. .gestureModifier(this.modifier)
36. .width(500)
37. .height(500)
38. .backgroundColor(Color.Gray)
39. Button('changeGesture')
40. .onClick(() => {
41. this.modifier.supportDoubleTap = !this.modifier.supportDoubleTap;
42. })
43. .margin({ top: 10 })
44. }
45. .width('100%')
46. }
47. .height('100%')
48. }
49. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163818.46983926433422248593145642767382:50001231000000:2800:AB4B91A743367863A5EEDDC492E3F9B16EEFC17580E29C87A172916ACE6A85EE.png)

### 示例2（动态绑定手势组）

该示例通过gestureModifier动态设置组件绑定的手势组。

收起

自动换行

深色代码主题

复制

```typescript
1. class MyButtonModifier implements GestureModifier {
2. isExclusive: boolean = true;

4. applyGesture(event: UIGestureEvent): void {
5. if (this.isExclusive) {
6. // 绑定互斥手势组
7. event.addGesture(new GestureGroupHandler({
8. mode: GestureMode.Exclusive,
9. gestures: [new TapGestureHandler({ count: 2, fingers: 1 }).onAction((event) => {
10. console.info('event info is', JSON.stringify(event));
11. console.info('ExclusiveGroupGesture TapGesture is called');
12. }), new LongPressGestureHandler({ repeat: true, fingers: 1 }).onAction((event) => {
13. console.info('event info is', JSON.stringify(event));
14. console.info('ExclusiveGroupGesture LongPressGesture is called');
15. }), new PanGestureHandler({ fingers: 1 }).onActionStart((event) => {
16. console.info('event info is', JSON.stringify(event));
17. console.info('ExclusiveGroupGesture PanGesture onActionStart is called');
18. }).onActionEnd((event) => {
19. console.info('event info is', JSON.stringify(event));
20. console.info('ExclusiveGroupGesture PanGesture onActionEnd is called');
21. })]
22. }))
23. } else {
24. // 绑定并行手势组
25. event.addGesture(new GestureGroupHandler({
26. mode: GestureMode.Parallel,
27. gestures: [new TapGestureHandler({ count: 2, fingers: 1 }).onAction((event) => {
28. console.info('event info is', JSON.stringify(event));
29. console.info('ParallelGroupGesture TapGesture is called');
30. }), new LongPressGestureHandler({ repeat: true, fingers: 1 }).onAction((event) => {
31. console.info('event info is', JSON.stringify(event));
32. console.info('ParallelGroupGesture LongPressGesture is called');
33. }), new PanGestureHandler({ fingers: 1 }).onActionStart((event) => {
34. console.info('event info is', JSON.stringify(event));
35. console.info('ParallelGroupGesture PanGesture onActionStart is called');
36. }).onActionEnd((event) => {
37. console.info('event info is', JSON.stringify(event));
38. console.info('ParallelGroupGesture PanGesture onActionEnd is called');
39. })]
40. }))
41. }
42. }
43. }

45. @Entry
46. @Component
47. struct Index {
48. @State modifier: MyButtonModifier = new MyButtonModifier();

50. build() {
51. Row() {
52. Column() {
53. Column()
54. .gestureModifier(this.modifier)
55. .width(500)
56. .height(500)
57. .backgroundColor(Color.Gray)

59. Button('changeGestureGroupType')
60. .onClick(() => {
61. this.modifier.isExclusive = !this.modifier.isExclusive;
62. })
63. .margin({ top: 10 })
64. }
65. .width('100%')
66. }
67. .height('100%')
68. }
69. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163818.08384283083970047496688781549915:50001231000000:2800:297265EDF1D3C1D1439B3443A45EC49096BD5012167D56ACE0CAE0002B431900.png)
