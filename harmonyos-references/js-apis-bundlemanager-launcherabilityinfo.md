---
title: LauncherAbilityInfo-bundleManager-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager-launcherabilityinfo
generated: '2025-10-18 01:11:43'
---

桌面应用的Ability信息，可以通过[getLauncherAbilityInfoSync](js-apis-launcherbundlemanager.md#launcherbundlemanagergetlauncherabilityinfosync)获取。

说明

本模块首批接口从API version 18 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { launcherBundleManager }
from '@kit.AbilityKit';
```

## LauncherAbilityInfo

支持设备PhonePC/2in1TabletWearable

**系统能力：** SystemCapability.BundleManager.BundleFramework.Launcher

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| applicationInfo | [ApplicationInfo](js-apis-bundlemanager-applicationinfo.md) | 是 | 否 | launcher ability的应用程序配置信息。 |
| elementName | [ElementName](js-apis-bundlemanager-elementname.md) | 是 | 否 | launcher ability的ElementName信息。 |
| labelId | number | 是 | 否 | launcher ability的名称的资源ID值。 |
| iconId | number | 是 | 否 | launcher ability的图标的资源ID值。 |
| userId | number | 是 | 否 | launcher ability的用户ID。 |
| installTime | number | 是 | 否 | launcher ability的安装时间戳，单位毫秒。 |
