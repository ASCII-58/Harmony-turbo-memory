---
title: Rcp_SyncInterceptor-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___sync_interceptor
generated: '2025-10-18 11:49:46'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

同步拦截器。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_Response](_rcp___response.md) \*(\* [intercept](_rcp___sync_interceptor.md#a4422febd3ef69e443ab4514d4c579aa8) )([Rcp_Request](_rcp___request.md) \*request, const [Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea) \*next, uint32_t \*errCode) | 指向同步拦截器函数的指针。用户若需要使用拦截器，需实现该函数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### intercept

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. Rcp_Response*(* Rcp_SyncInterceptor::intercept) (Rcp_Request *request, const Rcp_SyncRequestHandler *next, uint32_t *errCode)
```

**描述**

指向同步拦截器函数的指针。用户若需要使用拦截器，需实现该函数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 指向[Rcp_Request](_rcp___request.md)的指针。 |
| next | 指向下一个同步处理器的指针[Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea)。 |
| errCode | 表示拦截器的返回值。 |

**返回：**

Rcp_Response\* 返回的响应。
