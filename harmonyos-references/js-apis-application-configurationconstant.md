---
title: '@ohos.application.ConfigurationConstant (ConfigurationConstant)-已停止维护的接口-ArkTS
  API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-application-configurationconstant
generated: '2025-10-18 01:22:06'
---

ConfigurationConstant模块提供配置信息枚举值定义的能力。

说明

本模块首批接口从API version 8开始支持，从API version 9废弃，替换模块为[@ohos.app.ability.ConfigurationConstant (ConfigurationConstant)](js-apis-app-ability-configurationconstant.md)。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import ConfigurationConstant from '@ohos.application.ConfigurationConstant';
```

## ColorMode

支持设备PhonePC/2in1TabletTVWearable

表示颜色模式的枚举。

**系统能力**：SystemCapability.Ability.AbilityBase

| 名称 | 值 | 说明 |
| --- | --- | --- |
| COLOR_MODE_NOT_SET | -1 | 未设置颜色模式。 |
| COLOR_MODE_DARK | 0 | 深色模式。 |
| COLOR_MODE_LIGHT | 1 | 浅色模式。 |
