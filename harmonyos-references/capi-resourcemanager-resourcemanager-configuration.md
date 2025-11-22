---
title: ResourceManager_Configuration-结构体-C API-Localization Kit（本地化开发服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-resourcemanager-resourcemanager-configuration
generated: '2025-10-18 10:57:13'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

设备状态的枚举。

**起始版本：** 12

**相关模块：** [resourcemanager](capi-resourcemanager.md)

**所在头文件：** [resmgr_common.h](capi-resmgr-common-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| ResourceManager_Direction direction | 表示屏幕方向。 |
| char\* locale | 表示语言文字国家地区，如zh-Hans-CN。 |
| ResourceManager_DeviceType deviceType | 表示设备类型。 |
| ScreenDensity screenDensity | 表示屏幕密度。 |
| ResourceManager_ColorMode colorMode | 表示颜色模式。 |
| uint32_t mcc | 表示移动国家码。 |
| uint32_t mnc | 表示移动网络码。 |
| uint32_t reserved[20] | 保留属性。 |
