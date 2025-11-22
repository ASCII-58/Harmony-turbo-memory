---
title: OH_NativeXComponent_Callback-结构体-C API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ent-native-xcomponent-oh-nativexcomponent-callback
generated: '2025-10-18 09:47:08'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

注册Surface生命周期和触摸事件回调。

**起始版本：** 8

**相关模块：** [OH_NativeXComponent Native XComponent](capi-oh-nativexcomponent-native-xcomponent.md)

**所在头文件：** [native_interface_xcomponent.h](capi-native-interface-xcomponent-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void (\*OnSurfaceCreated)(OH_NativeXComponent\* component, void\* window)](ent-native-xcomponent-oh-nativexcomponent-callback.md#onsurfacecreated) | 创建Surface时调用。 |
| [void (\*OnSurfaceChanged)(OH_NativeXComponent\* component, void\* window)](ent-native-xcomponent-oh-nativexcomponent-callback.md#onsurfacechanged) | 当Surface改变时调用。 |
| [void (\*OnSurfaceDestroyed)(OH_NativeXComponent\* component, void\* window)](ent-native-xcomponent-oh-nativexcomponent-callback.md#onsurfacedestroyed) | 当Surface被销毁时调用。 |
| [void (\*DispatchTouchEvent)(OH_NativeXComponent\* component, void\* window)](ent-native-xcomponent-oh-nativexcomponent-callback.md#dispatchtouchevent) | 当触摸事件被触发时调用。 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### OnSurfaceCreated()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. void (*OnSurfaceCreated)(OH_NativeXComponent* component, void* window)
```

**描述：**

创建Surface时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void\* window | 表示NativeWindow句柄。 |

### OnSurfaceChanged()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. void (*OnSurfaceChanged)(OH_NativeXComponent* component, void* window)
```

**描述：**

当Surface改变时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void\* window | 表示NativeWindow句柄。 |

### OnSurfaceDestroyed()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. void (*OnSurfaceDestroyed)(OH_NativeXComponent* component, void* window)
```

**描述：**

当Surface被销毁时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void\* window | 表示NativeWindow句柄。 |

### DispatchTouchEvent()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. void (*DispatchTouchEvent)(OH_NativeXComponent* component, void* window)
```

**描述：**

当触摸事件被触发时调用。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)\* component | 表示指向[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)实例的指针。 |
| void\* window | 表示NativeWindow句柄。 |
