---
title: ContinuationResult-continuation-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-continuation-continuationresult
generated: '2025-10-18 01:15:33'
---

流转管理入口返回的设备信息。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## ContinuationResult

支持设备PhonePC/2in1TabletTV

ContinuationManager的[on](js-apis-continuation-continuationmanager.md#continuationmanagerondeviceselected9)接口返回此对象表示流转管理入口返回的设备信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：以下各项对应的系统能力均为SystemCapability.Ability.DistributedAbilityManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| id | string | 否 | 否 | 表示设备标识。 |
| type | string | 否 | 否 | 表示设备类型。 |
| name | string | 否 | 否 | 表示设备名称。 |
