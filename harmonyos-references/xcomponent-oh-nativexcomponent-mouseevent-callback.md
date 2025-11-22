---
title: OH_NativeXComponent_MouseEvent_Callback-结构体-C API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xcomponent-oh-nativexcomponent-mouseevent-callback
generated: '2025-10-18 09:47:41'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

注册鼠标事件的回调。

**起始版本：** 9

**相关模块：** [OH_NativeXComponent Native XComponent](capi-oh-nativexcomponent-native-xcomponent.md)

**所在头文件：** [native_interface_xcomponent.h](capi-native-interface-xcomponent-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void (\*DispatchMouseEvent)(OH_NativeXComponent\* component, void\* window)](xcomponent-oh-nativexcomponent-mouseevent-callback.md#dispatchmouseevent) | 当鼠标事件被触发时调用。 |
| [void (\*DispatchHoverEvent)(OH_NativeXComponent\* component, bool isHover)](xcomponent-oh-nativexcomponent-mouseevent-callback.md#dispatchhoverevent) | 当悬停事件被触发时调用。 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### DispatchMouseEvent()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. void (*DispatchMouseEvent)(OH_NativeXComponent* component, void* window)
```

**描述：**

当鼠标事件被触发时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void\* window | 表示NativeWindow句柄。 |

### DispatchHoverEvent()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. void (*DispatchHoverEvent)(OH_NativeXComponent* component, bool isHover)
```

**描述：**

当悬停事件被触发时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| bool isHover | 表示鼠标或手写笔是否悬浮在组件上，进入时为true，离开时为false。 |
