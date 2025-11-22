---
title: HiDebug_NativeMemInfo-结构体-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hidebug-hidebug-nativememinfo
generated: '2025-10-18 12:36:52'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

应用程序进程本机内存信息结构类型定义。

**起始版本：** 12

**相关模块：** [HiDebug](capi-hidebug.md)

**所在头文件：** [hidebug_type.h](capi-hidebug-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t pss | 进程比例集大小内存，以KB为单位。 |
| uint32_t vss | 虚拟内存大小，以KB为单位。 |
| uint32_t rss | 常驻集大小，以KB为单位。 |
| uint32_t sharedDirty | 共享脏内存的大小，以KB为单位。 |
| uint32_t privateDirty | 专用脏内存的大小，以KB为单位。 |
| uint32_t sharedClean | 共享干净内存的大小，以KB为单位。 |
| uint32_t privateClean | 专用干净内存的大小，以KB为单位。 |
