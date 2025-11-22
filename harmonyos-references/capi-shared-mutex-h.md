---
title: shared_mutex.h-头文件-C API-Function Flow Runtime Kit（任务并发调度服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-shared-mutex-h
generated: '2025-10-18 12:07:39'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明rwlock的C接口。

**引用文件：** <ffrt/shared_mutex.h>

**库：** libffrt.z.so

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 18

**相关模块：** [FFRT](capi-ffrt.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [FFRT_C_API int ffrt_rwlock_init(ffrt_rwlock_t\* rwlock, const ffrt_rwlockattr_t\* attr)](capi-shared-mutex-h.md#ffrt_rwlock_init) | 初始化rwlock。 |
| [FFRT_C_API int ffrt_rwlock_wrlock(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_wrlock) | 获取写锁。 |
| [FFRT_C_API int ffrt_rwlock_trywrlock(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_trywrlock) | 尝试获取写锁。 |
| [FFRT_C_API int ffrt_rwlock_rdlock(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_rdlock) | 获取读锁。 |
| [FFRT_C_API int ffrt_rwlock_tryrdlock(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_tryrdlock) | 尝试获取读锁。 |
| [FFRT_C_API int ffrt_rwlock_unlock(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_unlock) | 释放rwlock。 |
| [FFRT_C_API int ffrt_rwlock_destroy(ffrt_rwlock_t\* rwlock)](capi-shared-mutex-h.md#ffrt_rwlock_destroy) | 销毁rwlock。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### ffrt_rwlock_init()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_init(ffrt_rwlock_t* rwlock, const ffrt_rwlockattr_t* attr)
```

**描述**

初始化rwlock。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |
| [const ffrt_rwlockattr_t](capi-ffrt-ffrt-rwlockattr-t.md)\* attr | rwlock属性指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | rwlock不为空，且attr为空则初始化成功，返回ffrt_success，  反之初始化rwlock失败，返回ffrt_error_inval。 |

### ffrt_rwlock_wrlock()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_wrlock(ffrt_rwlock_t* rwlock)
```

**描述**

获取写锁。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 获取写锁成功返回ffrt_success，  获取写锁失败返回ffrt_error_inval或者阻塞当前任务。 |

### ffrt_rwlock_trywrlock()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_trywrlock(ffrt_rwlock_t* rwlock)
```

**描述**

尝试获取写锁。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 获取写锁成功返回ffrt_success，  获取写锁失败返回ffrt_error_inval或ffrt_error_busy。 |

### ffrt_rwlock_rdlock()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_rdlock(ffrt_rwlock_t* rwlock)
```

**描述**

获取读锁。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 获取读锁成功返回ffrt_success，  获取读锁失败返回ffrt_error_inval或者阻塞当前任务。 |

### ffrt_rwlock_tryrdlock()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_tryrdlock(ffrt_rwlock_t* rwlock)
```

**描述**

尝试获取读锁。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 获取读锁成功返回ffrt_success，  获取读锁失败返回ffrt_error_inval或ffrt_error_busy。 |

### ffrt_rwlock_unlock()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_unlock(ffrt_rwlock_t* rwlock)
```

**描述**

释放rwlock。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 释放rwlock成功返回ffrt_success，  释放rwlock失败返回ffrt_error_inval。 |

### ffrt_rwlock_destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_rwlock_destroy(ffrt_rwlock_t* rwlock)
```

**描述**

销毁rwlock。

**起始版本：** 18

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)\* rwlock | rwlock指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 销毁rwlock成功返回ffrt_success，  销毁rwlock失败返回ffrt_error_inval。 |
