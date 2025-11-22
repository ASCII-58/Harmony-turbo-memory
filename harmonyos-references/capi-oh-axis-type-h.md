---
title: oh_axis_type.h-头文件-C API-Input Kit（多模输入服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-axis-type-h
generated: '2025-10-18 12:11:59'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

输入设备的轴事件结构和枚举。

**引用文件：** <multimodalinput/oh_axis_type.h>

**库：** libohinput.so

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 12

**相关模块：** [input](capi-input.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [InputEvent_AxisType](capi-oh-axis-type-h.md#inputevent_axistype) | InputEvent_AxisType | 输入设备的轴类型。 |
| [InputEvent_AxisEventType](capi-oh-axis-type-h.md#inputevent_axiseventtype) | InputEvent_AxisEventType | 输入设备的轴事件类型。 |
| [InputEvent_AxisAction](capi-oh-axis-type-h.md#inputevent_axisaction) | InputEvent_AxisAction | 轴事件动作。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### InputEvent_AxisType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum InputEvent_AxisType
```

**描述**

输入设备的轴类型。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| AXIS_TYPE_UNKNOWN | 未知轴类型，通常作为初始值。 |
| AXIS_TYPE_SCROLL_VERTICAL | 垂直滚动轴，当您滚动鼠标滚轮或在触控板上进行单指或双指滑动时，垂直滚动轴的状态改变。 |
| AXIS_TYPE_SCROLL_HORIZONTAL | 水平滚动轴，当您滚动鼠标滚轮或在触控板上进行双指滑动时，水平滚动轴的状态发生变化。 |
| AXIS_TYPE_PINCH | 捏合轴，用于描述触控板上的双指捏合手势。 |
| AXIS_TYPE_ROTATE | 旋转轴，用于描述触控板上的双指旋转手势。 |

### InputEvent_AxisEventType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum InputEvent_AxisEventType
```

**描述**

输入设备的轴事件类型。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| AXIS_EVENT_TYPE_PINCH = 1 | 双指捏合事件，包含AXIS_TYPE_PINCH和AXIS_TYPE_ROTATE两种轴类型。  **起始版本：** 12。 |
| AXIS_EVENT_TYPE_SCROLL = 2 | 滚轴事件，包含AXIS_TYPE_SCROLL_VERTICAL和AXIS_TYPE_SCROLL_HORIZONTAL两种轴类型，其中鼠标滚轮事件仅包含AXIS_TYPE_SCROLL_VERTICAL一种轴类型。  **起始版本：** 12。 |

### InputEvent_AxisAction

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum InputEvent_AxisAction
```

**描述**

轴事件动作。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| AXIS_ACTION_CANCEL = 0 | 取消轴输入事件。 |
| AXIS_ACTION_BEGIN | 开始轴输入事件。 |
| AXIS_ACTION_UPDATE | 轴输入事件中。 |
| AXIS_ACTION_END | 结束轴输入事件。 |
