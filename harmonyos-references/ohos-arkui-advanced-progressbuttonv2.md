---
title: ProgressButtonV2-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-progressbuttonv2
generated: '2025-10-18 07:03:58'
---

文本下载按钮，可显示具体的下载进度。

该组件基于[状态管理V2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state-management-overview#状态管理v2)实现，相较于[状态管理V1](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state-management-overview#状态管理v1)，状态管理V2增强了对数据对象的深度观察与管理能力，不再局限于组件层级。借助状态管理V2，开发者可以通过该组件更灵活地控制文本下载按钮的数据和状态，实现更高效的用户界面刷新。

说明

- 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { ColorMetrics, LengthMetrics, ProgressButtonV2,  ProgressButtonV2Color }
from '@kit.ArkUI';
```

## ProgressButtonV2

支持设备PhonePC/2in1TabletTVWearable

ProgressButtonV2({progress: number, content: ResourceStr, progressButtonWidth?: LengthMetrics, onClicked: ClickCallback,

isEnabled: boolean, colorOptions?: ProgressButtonColorOptions, progressButtonRadius?: LengthMetrics})

文本下载按钮，可显示具体下载进度。

**装饰器类型：**@ComponentV2

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| progress | number | 是 | @Require  @Param | 下载按钮的当前进度值。  取值范围：[0,100]。设置小于0的数值时置为0，设置大于100的数值置为100。  默认值：0 |
| content | [ResourceStr](ts-types.md#resourcestr) | 是 | @Require  @Param | 下载按钮的文本。 |
| progressButtonWidth | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param  @Once | 下载按钮的宽度。  默认值：44vp |
| onClicked | [ClickCallback](ohos-arkui-advanced-progressbuttonv2.md#clickcallback) | 是 | @Param | 下载按钮的点击回调。 |
| isEnabled | boolean | 是 | @Param | 下载按钮是否可以点击。  isEnabled为true时，表示可以点击。  isEnabled为false时，表示不可点击。 |
| colorOptions | [ProgressButtonV2Color](ohos-arkui-advanced-progressbuttonv2.md#progressbuttonv2color) | 否 | @Param | 下载按钮颜色选项。 |
| progressButtonRadius18+ | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 下载按钮的圆角（不支持百分比设置）。  取值范围：[0, height/2]  默认值：height/2  设置非法数值时，按照默认值处理。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## ClickCallback

支持设备PhonePC/2in1TabletTVWearable

type ClickCallback = () => void

下载按钮的点击回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

## ProgressButtonV2Color

支持设备PhonePC/2in1TabletTVWearable

下载按钮颜色选项。

**装饰器类型：**@ObservedV2

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| progressColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 进度条颜色。  默认值：#330A59F7  装饰器类型：@Trace |
| borderColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮描边颜色。  默认值：#330A59F7  装饰器类型：@Trace |
| textColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮文本颜色。  默认值：系统默认值，#CE000000  装饰器类型：@Trace |
| backgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮背景颜色。  默认值：$r('sys.color.ohos_id_color_foreground_contrary')  装饰器类型：@Trace |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: ProgressButtonV2ColorOptions);

下载按钮颜色选项构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ProgressButtonV2ColorOptions](ohos-arkui-advanced-progressbuttonv2.md#progressbuttonv2coloroptions) | 是 | 色彩信息。 |

## ProgressButtonV2ColorOptions

支持设备PhonePC/2in1TabletTVWearable

下载按钮色彩信息选项。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| progressColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 进度条颜色。  默认值：#330A59F7 |
| borderColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮描边颜色。  默认值：#330A59F7 |
| textColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮文本颜色。  默认值：系统默认值(#CE000000) |
| backgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 按钮背景颜色。  默认值：$r('sys.color.ohos_id_color_foreground_contrary') |

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例实现了一个简单的带加载进度的文本下载按钮。

收起

自动换行

深色代码主题

复制

```typescript
1. import { LengthMetrics, ProgressButtonV2 } from '@kit.ArkUI';

3. @Entry
4. @ComponentV2
5. struct Index {
6. @Local progressIndex: number = 0;
7. @Local textState: string = '下载';
8. @Local buttonWidth: LengthMetrics = LengthMetrics.vp(200);
9. @Local isRunning: boolean = false;
10. @Local enableState: boolean = true;

12. build() {
13. Column() {
14. Scroll() {
15. Column({ space: 20 }) {
16. ProgressButtonV2({
17. progress: this.progressIndex,
18. progressButtonWidth: this.buttonWidth,
19. content: this.textState,
20. isEnabled: this.enableState,
21. onClicked: () => {
22. if (this.textState && !this.isRunning && this.progressIndex < 100) {
23. this.textState = '继续';
24. }
25. this.isRunning = !this.isRunning;
26. let timer = setInterval(() => {
27. if (this.isRunning) {
28. if (this.progressIndex === 100) {
29. clearInterval(timer);
30. } else {
31. this.progressIndex++;
32. if (this.progressIndex === 100) {
33. this.textState = '已完成';
34. this.enableState = false;
35. }
36. }
37. } else {
38. clearInterval(timer);
39. }
40. }, 20);
41. }
42. })
43. }.alignItems(HorizontalAlign.Center).width('100%').margin({ top: 20 });
44. }
45. }
46. }
47. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163731.07946411779632276782954426559775:50001231000000:2800:B8BB22BC7D055D6D7EA4BAA5D362BEE9796AF390DD5F38E557D7BE67B1C768A4.png)
