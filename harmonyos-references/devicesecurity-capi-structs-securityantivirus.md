---
title: SecurityAntivirus_Antivirus-结构体-C API-Device Security Kit（设备安全服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-capi-structs-securityantivirus
generated: '2025-10-18 11:13:06'
---

## 概述

支持设备PC/2in1

定义防病毒应用信息。

**起始版本：** 6.0.0(20)

**相关模块：** [SecurityAntivirus](devicesecurity-capi-securityantivirus.md)

**所在头文件：** [security_antivirus.h](devicesecurity-capi-security-antivirus-8h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| const char \*[bundleName](devicesecurity-capi-structs-securityantivirus.md#zh-cn_topic_0000002337386737_a165e68661c3730398273e1481d7f37f9) | 防病毒应用包名 |
| const char \*[metadata](devicesecurity-capi-structs-securityantivirus.md#zh-cn_topic_0000002337386737_ae66aa2161522f515b0ec6e1a5e4732e0) | 防病毒应用信息（当前版本号、上次更新时间、病毒防护开关状态、用户ID） |

## 结构体成员变量说明

支持设备PC/2in1

### bundleName

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. const char *SecurityAntivirus_Antivirus::bundleName
```

**描述**

防病毒应用包名，包名字段要求请参见[链接](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)。

### metadata

收起

自动换行

深色代码主题

复制

```cpp
1. const char *SecurityAntivirus_Antivirus::metadata
```

**描述**

防病毒应用信息（包含当前版本号、上次更新时间、病毒防护状态、用户ID的json字符串），其中版本号字段要求请参见[链接](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)，上次更新时间为10位秒级或13位毫秒级时间戳，病毒防护状态仅限on或off，user_id为用户ID。示例格式如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. {
2. "version": "1.0.0.0",
3. "last_update_time": "1751877696",
4. "protection_status": "on/off"，
5. "user_id": "100"
6. }
```
