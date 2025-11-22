---
title: ContinuationExtraParams-continuation-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-continuation-continuationextraparams
generated: '2025-10-18 01:15:00'
---

流转管理入口中设备选择模块所需的过滤参数，可以作为[startContinuationDeviceManager](js-apis-continuation-continuationmanager.md#continuationmanagerstartcontinuationdevicemanager9-1)的入参。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## ContinuationExtraParams

支持设备PhonePC/2in1TabletTV

表示流转管理入口中设备选择模块所需的过滤参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：以下各项对应的系统能力均为SystemCapability.Ability.DistributedAbilityManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| deviceType | Array<string> | 否 | 是 | 表示设备类型。 |
| targetBundle | string | 否 | 是 | 表示目标Bundle名称。 |
| description | string | 否 | 是 | 表示设备过滤的描述。 |
| filter | any | 否 | 是 | 表示设备过滤的参数。 |
| continuationMode | [continuationManager.ContinuationMode](js-apis-continuation-continuationmanager.md#continuationmode) | 否 | 是 | 表示协同的模式。 |
| authInfo | Record<string, Object> | 否 | 是 | 表示认证的信息。 |
