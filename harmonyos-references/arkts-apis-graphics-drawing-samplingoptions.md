---
title: Class (SamplingOptions)-@ohos.graphics.drawing (绘制模块)-ArkTS API-ArkGraphics
  2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-samplingoptions
generated: '2025-10-18 14:16:39'
---

说明

- 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Class首批接口从API version 12开始支持。
- 本模块使用屏幕物理像素单位px。
- 本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

采样选项对象。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { drawing }
from '@kit.ArkGraphics2D';
```

## constructor12+

支持设备PhonePC/2in1TabletWearable

constructor()

构造一个新的采样选项对象，[FilterMode](arkts-apis-graphics-drawing-e.md#filtermode12)的默认值为FILTER_MODE_NEAREST。

**系统能力：** SystemCapability.Graphics.Drawing

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { common2D, drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. let samplingOptions = new drawing.SamplingOptions();
9. }
10. }
```

## constructor12+

支持设备PhonePC/2in1TabletWearable

constructor(filterMode: FilterMode)

构造一个新的采样选项对象。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filterMode | [FilterMode](arkts-apis-graphics-drawing-e.md#filtermode12) | 是 | 过滤模式。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { common2D, drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. let samplingOptions = new drawing.SamplingOptions(drawing.FilterMode.FILTER_MODE_NEAREST);
8. }
9. }
```
