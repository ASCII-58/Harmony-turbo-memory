---
title: ArkUI_AnimateCompleteCallback-结构体-C API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/i-arkui-nativemodule-arkui-animatecompletecallback
generated: '2025-10-18 09:24:15'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

动画播放完成回调类型。

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**所在头文件：** [native_animate.h](capi-native-animate-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [ArkUI_FinishCallbackType](capi-native-type-h.md#arkui_finishcallbacktype) type | 在动画中定义onFinish回调的类型。 |
| void\* userData | 自定义类型。 |

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void (\*callback)(void\* userData)](i-arkui-nativemodule-arkui-animatecompletecallback.md#callback) | 动画播放完成回调。 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### callback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. void (*callback)(void* userData)
```

**描述：**

动画播放完成回调。
