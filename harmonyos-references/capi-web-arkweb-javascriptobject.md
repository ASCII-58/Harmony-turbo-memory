---
title: ArkWeb_JavaScriptObject-结构体-C API-ArkWeb（方舟Web）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-web-arkweb-javascriptobject
generated: '2025-10-18 10:34:07'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

注入的JavaScript结构体。

**起始版本：** 12

**相关模块：** [Web](capi-web.md)

**所在头文件：** [arkweb_type.h](capi-arkweb-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const uint8_t\* buffer | 注入的JavaScript代码。 |
| size_t size | JavaScript代码长度。 |
| [ArkWeb_OnJavaScriptCallback](capi-arkweb-type-h.md#arkweb_onjavascriptcallback) callback | JavaScript执行完成的回调。 |
| void\* userData | 需要在回调中携带的自定义数据。 |
