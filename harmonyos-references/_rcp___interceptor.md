---
title: Rcp_Interceptor-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___interceptor
generated: '2025-10-18 11:47:29'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

异步拦截器。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t(\* [intercept](_rcp___interceptor.md#a479e39838d2b1c2792ee0152d2735cf6) )([Rcp_Request](_rcp___request.md) \*request, const [Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b) \*next, const [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) \*responseCallback) | 指向异步拦截器函数的指针。用户若需要使用拦截器，需实现该函数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### intercept

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. uint32_t(* Rcp_Interceptor::intercept) (Rcp_Request *request, const Rcp_RequestHandler *next, const Rcp_ResponseCallbackObject *responseCallback)
```

**描述**

指向异步拦截器函数的指针。用户若需要使用拦截器，需实现该函数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 指向[Rcp_Request](_rcp___request.md)的指针。 |
| next | 指向下一个异步处理器的指针[Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b)。 |
| responseCallback | 指向[Rcp_ResponseCallbackObject](_rcp___response_callback_object.md)的指针。 |

**返回：**

uint32_t 返回表示拦截器的返回值。
