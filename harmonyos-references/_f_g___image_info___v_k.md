---
title: FG_ImageInfo_VK-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___image_info___v_k
generated: '2025-10-18 16:13:15'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧输入输出图像信息。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_Image_VK](_graphics_accelerate.md#gabd6ee9704e997ffc2792ad3c89847019)\* [image](_f_g___image_info___v_k.md#af7d7acd5e8c8ea5968966fd5dae79c53) | 超帧输入输出图像结构体[FG_Image_VK](_graphics_accelerate.md#gabd6ee9704e997ffc2792ad3c89847019)对象的指针，该图像实例需要通过[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)进行创建，通过[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)进行销毁。 |
| [FG_ImageSync_VK](_f_g___image_sync___v_k.md) [initialSync](_f_g___image_info___v_k.md#ac14678edc22ab154772896a680f65038) | [HMS_FG_Dispatch_VK](_graphics_accelerate.md#ga21f86a194e72e99dd54fd39080385a37)执行前，该图像的同步状态。 |
| [FG_ImageSync_VK](_f_g___image_sync___v_k.md) [finalSync](_f_g___image_info___v_k.md#ab14f8dc283ce6e769d0d598bc3c812a8) | [HMS_FG_Dispatch_VK](_graphics_accelerate.md#ga21f86a194e72e99dd54fd39080385a37)执行后，该图像的同步状态。 |

## 结构体成员变量说明

支持设备PhoneTablet

### finalSync

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_ImageSync_VK FG_ImageInfo_VK::finalSync
```

**描述**

[HMS_FG_Dispatch_VK](_graphics_accelerate.md#ga21f86a194e72e99dd54fd39080385a37)执行后，该图像的同步状态。

### image

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Image_VK* FG_ImageInfo_VK::image
```

**描述**

超帧输入输出图像结构体[FG_Image_VK](_graphics_accelerate.md#gabd6ee9704e997ffc2792ad3c89847019)对象的指针，该图像实例需要通过[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)进行创建，通过[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)进行销毁。

### initialSync

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_ImageSync_VK FG_ImageInfo_VK::initialSync
```

**描述**

[HMS_FG_Dispatch_VK](_graphics_accelerate.md#ga21f86a194e72e99dd54fd39080385a37)执行前，该图像的同步状态。
