---
title: native_fence.h-头文件-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-fence-h
generated: '2025-10-18 14:57:40'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义获取和使用NativeFence的相关函数。

**引用文件：** <native_fence/native_fence.h>

**库：** libnative_fence.so

**起始版本：** 20

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeWindow

**相关模块：** [NativeFence](capi-nativefence.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [bool OH_NativeFence_IsValid(int fenceFd)](capi-native-fence-h.md#oh_nativefence_isvalid) | 检查fenceFd是否有效。 |
| [bool OH_NativeFence_Wait(int fenceFd, uint32_t timeout)](capi-native-fence-h.md#oh_nativefence_wait) | 阻塞传入的fenceFd。最大阻塞时间由超时参数决定。传入的fenceFd需要用户自己关闭。 |
| [bool OH_NativeFence_WaitForever(int fenceFd)](capi-native-fence-h.md#oh_nativefence_waitforever) | 永久阻塞传入的fenceFd。传入的fenceFd需要用户自己关闭。 |
| [void OH_NativeFence_Close(int fenceFd)](capi-native-fence-h.md#oh_nativefence_close) | 关闭fenceFd。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_NativeFence_IsValid()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool OH_NativeFence_IsValid(int fenceFd)
```

**描述**

检查fenceFd是否有效。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| int fenceFd | 表示一个文件描述符，用于定时同步。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| bool | 返回true表示fenceFd有效，返回false表示该值是一个负整数。 |

### OH_NativeFence_Wait()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool OH_NativeFence_Wait(int fenceFd, uint32_t timeout)
```

**描述**

阻塞传入的fenceFd。最大阻塞时间由超时参数决定。传入的fenceFd需要用户自己关闭。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| int fenceFd | 表示一个文件描述符，用于定时同步。 |
| uint32_t timeout | 表示等待时间。单位为毫秒，-1表示永久等待，0表示接口立即返回。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| bool | 返回true表示对应的fenceFd有信号触发；  在以下情况会返回false：  1.传入的fenceFd为负整数。  2.在指定的超时时间内无信号触发。  3.调用底层poll接口失败。  4.超时时间设置为0。  5.接口中复制文件描述符执行失败。 |

### OH_NativeFence_WaitForever()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool OH_NativeFence_WaitForever(int fenceFd)
```

**描述**

永久阻塞传入的fenceFd。传入的fenceFd需要用户自己关闭。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| int fenceFd | 表示一个文件描述符，用于定时同步。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| bool | 返回true表示对应的fenceFd有信号触发；  在以下情况会返回false：  1.传入的fenceFd为负整数。  2.在指定的超时时间内无信号触发，永久等待。  3.接口中复制文件描述符执行失败。 |

### OH_NativeFence_Close()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_NativeFence_Close(int fenceFd)
```

**描述**

关闭fenceFd。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| int fenceFd | 表示一个文件描述符，用于定时同步。该值是一个非负整数。 |
