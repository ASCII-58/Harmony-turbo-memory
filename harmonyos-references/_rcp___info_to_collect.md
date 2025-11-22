---
title: Rcp_InfoToCollect-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___info_to_collect
generated: '2025-10-18 11:47:29'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

指定要收集的请求处理事件。可以通过响应对象检查收集的事件。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| bool [textual](_rcp___info_to_collect.md#aff60c2d577af35be42684cddc8287b23) | 是否收集未分类的文本事件。默认值为false。 |
| bool [incomingHeader](_rcp___info_to_collect.md#a540ee4c661375b5d261c399c2a95da03) | 是否收集传入HTTP标头事件。默认值为false。 |
| bool [outgoingHeader](_rcp___info_to_collect.md#a3b8cc7c5c55ca74be187ea24f8788f69) | 是否收集传出HTTP标头事件。默认值为false。 |
| bool [incomingData](_rcp___info_to_collect.md#ae80433cb5192667786963b6a8a189155) | 是否收集有关传入HTTP数据的事件。默认值为false。 |
| bool [outgoingData](_rcp___info_to_collect.md#a7324cc52ff8e8d7c3c0c6ec94631c986) | 是否收集有关传出HTTP数据的事件。默认值为false。 |
| bool [incomingSslData](_rcp___info_to_collect.md#a55f47927846a107a20ea48c32f5b1ce5) | 是否收集传入的SSL/TLS事件。默认值为false。 |
| bool [outgoingSslData](_rcp___info_to_collect.md#a1c467842caa404c49e282ec6b76a45f1) | 是否收集传出的SSL/TLS事件。默认值为false。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### incomingData

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::incomingData
```

**描述**

是否收集有关传入HTTP数据的事件。默认值为false。

### incomingHeader

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::incomingHeader
```

**描述**

是否收集传入HTTP标头事件。默认值为false。

### incomingSslData

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::incomingSslData
```

**描述**

是否收集传入的SSL/TLS事件。默认值为false。

### outgoingData

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::outgoingData
```

**描述**

是否收集有关传出HTTP数据的事件。默认值为false。

### outgoingHeader

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::outgoingHeader
```

**描述**

是否收集传出HTTP标头事件。默认值为false。

### outgoingSslData

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::outgoingSslData
```

**描述**

是否收集传出的SSL/TLS事件。默认值为false。

### textual

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_InfoToCollect::textual
```

**描述**

是否收集未分类的文本事件。默认值为false。
