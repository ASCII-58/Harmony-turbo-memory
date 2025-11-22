---
title: oh_location.h-头文件-C API-Location Kit（位置服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/oh__location_8h
generated: '2025-10-18 18:11:40'
---

## 概述

支持设备PhonePC/2in1TabletWearable

定义查询位置开关状态、启动定位、停止定位的接口。

@kit LocationKit

**库：** liblocation_ndk.so

**系统能力：** SystemCapability.Location.Location.Core

**起始版本：** 13

**相关模块：**[Location](_location.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 函数

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [Location_ResultCode](_location.md#location_resultcode) [OH_Location_IsLocatingEnabled](_location.md#oh_location_islocatingenabled) (bool \*enabled) | 查询位置开关是否开启。 |
| [Location_ResultCode](_location.md#location_resultcode) [OH_Location_StartLocating](_location.md#oh_location_startlocating) (const [Location_RequestConfig](_location.md#location_requestconfig) \*requestConfig) | 启动定位并订阅位置变化。 |
| [Location_ResultCode](_location.md#location_resultcode) [OH_Location_StopLocating](_location.md#oh_location_stoplocating) (const [Location_RequestConfig](_location.md#location_requestconfig) \*requestConfig) | 停止定位并取消订阅位置变化。 |
