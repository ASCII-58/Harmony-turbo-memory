---
title: Rcp_RequestCookieEntry-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___request_cookie_entry
generated: '2025-10-18 11:48:39'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

描述请求的所有Cookie键值对。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [key](_rcp___request_cookie_entry.md#a3412ddb3fe8dd53fdfd78cdc64606dde) | 请求Cookie键值对的键。 |
| char \* [value](_rcp___request_cookie_entry.md#a9107385a3fbbfc9f224e41b62b6840a2) | 请求Cookie键值对的值。 |
| struct [Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md) \* [next](_rcp___request_cookie_entry.md#a0ad803719fa8dabb2e92099b956188c6) | 链式存储。指向下一个[Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### key

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_RequestCookieEntry::key
```

**描述**

请求Cookie键值对的键。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_RequestCookieEntry* Rcp_RequestCookieEntry::next
```

**描述**

链式存储。指向下一个[Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md)的指针。

### value

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_RequestCookieEntry::value
```

**描述**

请求Cookie键值对的值。
