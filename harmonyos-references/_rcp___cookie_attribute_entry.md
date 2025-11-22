---
title: Rcp_CookieAttributeEntry-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___cookie_attribute_entry
generated: '2025-10-18 11:45:53'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

响应Cookie属性条目。

**起始版本：** 5.0.0(12)

**相关模块：**[RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \* [key](_rcp___cookie_attribute_entry.md#a4c173743e8b8fdc21094c8e44bc9e916) | 键。 |
| const char \* [value](_rcp___cookie_attribute_entry.md#a66825b3668ef744508b196afbe27ad72) | 值。 |
| struct [Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) \* [next](_rcp___cookie_attribute_entry.md#a1adcb4e7945ef806942a20d2b6188eba) | 链式存储。指向下一个[Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### key

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_CookieAttributeEntry::key
```

**描述**

键。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_CookieAttributeEntry* Rcp_CookieAttributeEntry::next
```

**描述**

链式存储。指向下一个[Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md)的指针。

### value

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_CookieAttributeEntry::value
```

**描述**

值。
