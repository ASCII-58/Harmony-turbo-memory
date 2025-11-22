---
title: HiDebug_MallocDispatch-结构体-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hidebug-hidebug-mallocdispatch
generated: '2025-10-18 12:37:27'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

应用程序进程可替换/恢复的HiDebug_MallocDispatch表结构类型定义。

**起始版本：** 20

**相关模块：** [HiDebug](capi-hidebug.md)

**所在头文件：** [hidebug_type.h](capi-hidebug-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void\* (\*malloc)(size_t)](capi-hidebug-hidebug-mallocdispatch.md#malloc) | 开发者自定义malloc函数指针。 |
| [void\* (\*calloc)(size_t, size_t)](capi-hidebug-hidebug-mallocdispatch.md#calloc) | 开发者自定义calloc函数指针。 |
| [void\* (\*realloc)(void\*, size_t)](capi-hidebug-hidebug-mallocdispatch.md#realloc) | 开发者自定义realloc函数指针。 |
| [void (\*free)(void\*)](capi-hidebug-hidebug-mallocdispatch.md#free) | 开发者自定义free函数指针。 |
| [void\* (\*mmap)(void\*, size_t, int, int, int, off_t)](capi-hidebug-hidebug-mallocdispatch.md#mmap) | 开发者自定义mmap函数指针。 |
| [int (\*munmap)(void\*, size_t)](capi-hidebug-hidebug-mallocdispatch.md#munmap) | 开发者自定义munmap函数指针。 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### malloc()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* (*malloc)(size_t)
```

**描述**

开发者自定义malloc函数指针。

### calloc()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* (*calloc)(size_t, size_t)
```

**描述**

开发者自定义calloc函数指针。

### realloc()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* (*realloc)(void*, size_t)
```

**描述**

开发者自定义realloc函数指针。

### free()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. void (*free)(void*)
```

**描述**

开发者自定义free函数指针。

### mmap()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* (*mmap)(void*, size_t, int, int, int, off_t)
```

**描述**

开发者自定义mmap函数指针。

### munmap()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int (*munmap)(void*, size_t)
```

**描述**

开发者自定义munmap函数指针。
