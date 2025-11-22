---
title: SecurityAudit_Filter-结构体-C API-Device Security Kit（设备安全服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-capi-structs-securityaudit-filter
generated: '2025-10-18 11:13:06'
---

## 概述

支持设备PC/2in1

提供过滤条件。

**起始版本：** 6.0.0(20)

**相关模块：** [SecurityAudit](devicesecurity-capi-securityaudit.md)

**所在头文件：** [security_audit.h](devicesecurity-capi-security-audit-8h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| bool [isInclude](devicesecurity-capi-structs-securityaudit-filter.md#zh-cn_topic_0000002349177176_a165e68661c3730398273e1481d7f37f9) | TRUE: 符合条件的事件被返回给客户端。 FALSE: 符合条件的事件不被返回给客户端。 |
| [SecurityAudit_FilterType](devicesecurity-capi-securityaudit.md#zh-cn_topic_0000002349017400_gaafa97d3ddf5b088ba32af03ca827ff5f) [type](devicesecurity-capi-structs-securityaudit-filter.md#zh-cn_topic_0000002349177176_ae66aa2161522f515b0ec6e1a5e4732e0) | 过滤器类型。 |
| const char \*\* [value](devicesecurity-capi-structs-securityaudit-filter.md#zh-cn_topic_0000002349177176_ad881f23acdd73fe7a76280224ecf86fd) | 事件的过滤器的值。 |
| uint64_t [valueCount](devicesecurity-capi-structs-securityaudit-filter.md#zh-cn_topic_0000002349177176_ad1c517c207ac47500554a4da337c7ecf) | 过滤器值的数量。 |

## 结构体成员变量说明

支持设备PC/2in1

### isInclude

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. bool SecurityAudit_Filter::isInclude
```

**描述**

TRUE: 符合条件的事件被返回给客户端。 FALSE: 符合条件的事件不被返回给客户端。

### type

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```rust
1. SecurityAudit_FilterType SecurityAudit_Filter::type
```

**描述**

过滤器类型。

### value

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. const char** SecurityAudit_Filter::value
```

**描述**

事件的过滤器的值。

### valueCount

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t SecurityAudit_Filter::valueCount
```

**描述**

过滤器值的数量。
