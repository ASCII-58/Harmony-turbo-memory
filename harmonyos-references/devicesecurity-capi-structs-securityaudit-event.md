---
title: SecurityAudit_Event-结构体-C API-Device Security Kit（设备安全服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-capi-structs-securityaudit-event
generated: '2025-10-18 11:12:58'
---

## 概述

支持设备PC/2in1

定义审计事件信息。

**起始版本：** 6.0.0(20)

**相关模块：** [SecurityAudit](devicesecurity-capi-securityaudit.md)

**所在头文件：** [security_audit.h](devicesecurity-capi-security-audit-8h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| int64_t [eventId](devicesecurity-capi-structs-securityaudit-event.md#zh-cn_topic_0000002382857565_a2601bc18ab6afae9e11dc9dc0074f87a) | 审计事件ID。 |
| const char \* [metadata](devicesecurity-capi-structs-securityaudit-event.md#zh-cn_topic_0000002382857565_a1b4c390813d35ca2f1cd385517c6fc20) | 集成了事件版本号、事件接收时间、设备ID和用户ID的json字符串。 |
| const char \* [content](devicesecurity-capi-structs-securityaudit-event.md#zh-cn_topic_0000002382857565_ab436f59837fd0ecf41248425172d39da) | 事件内容。 |

## 结构体成员变量说明

支持设备PC/2in1

### content

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. const char* SecurityAudit_Event::content
```

**描述**

事件内容。

### eventId

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t SecurityAudit_Event::eventId
```

**描述**

审计事件ID。

### metadata

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. const char* SecurityAudit_Event::metadata
```

**描述**

集成了事件版本号、事件接收时间、设备ID和用户ID的json字符串。
