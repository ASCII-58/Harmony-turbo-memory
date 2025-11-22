---
title: Rcp_Urls-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___urls
generated: '2025-10-18 11:50:47'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

URLs，用于确定主机是否正在使用代理。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \* [url](_rcp___urls.md#affd57b9b241b419c449bd85b6e881be2) | 匹配的URL。 |
| struct [Rcp_Urls](_rcp___urls.md) \* [next](_rcp___urls.md#ab15dafafb47202da262f9bbb2f1c23bd) | 链式存储。指向下一个[Rcp_Urls](_rcp___urls.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_Urls* Rcp_Urls::next
```

**描述**

链式存储。指向下一个[Rcp_Urls](_rcp___urls.md)的指针。

### url

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_Urls::url
```

**描述**

匹配的URL。
