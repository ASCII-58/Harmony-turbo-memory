---
title: Rcp_SessionListener-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___session_listener
generated: '2025-10-18 11:49:41'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

关闭或取消会话事件的回调函数。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| void(\* [onClosed](_rcp___session_listener.md#a5ca868b964814af3121f2f6fd4b71706) )(void) | 此函数在[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)关闭时调用此函数。 |
| void(\* [onCanceled](_rcp___session_listener.md#a3e9cf1cb6445a5b06c96ffefb547d129) )(void) | 此函数在[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)取消时调用此函数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### onCanceled

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```php
1. void(* Rcp_SessionListener::onCanceled) (void)
```

**描述**

此函数在[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)取消时调用此函数。

### onClosed

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```php
1. void(* Rcp_SessionListener::onClosed) (void)
```

**描述**

此函数在[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)关闭时调用此函数。
