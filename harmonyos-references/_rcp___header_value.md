---
title: Rcp_HeaderValue-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___header_value
generated: '2025-10-18 11:47:06'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求或响应的标头映射的值类型。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [value](_rcp___header_value.md#a2808b89bd4ee544a9167315c782d5dc0) | 标头键值对的值。 |
| struct [Rcp_HeaderValue](_rcp___header_value.md) \* [next](_rcp___header_value.md#a6f80339bd4632840890dbed4516a2c7c) | 链式存储。指向下一个[Rcp_HeaderValue](_rcp___header_value.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_HeaderValue* Rcp_HeaderValue::next
```

**描述**

链式存储。指向下一个[Rcp_HeaderValue](_rcp___header_value.md)。

### value

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_HeaderValue::value
```

**描述**

值。
