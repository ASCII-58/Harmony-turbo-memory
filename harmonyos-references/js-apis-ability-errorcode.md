---
title: '@ohos.ability.errorCode (ErrorCode)-已停止维护的接口-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-ability-errorcode
generated: '2025-10-18 01:19:55'
---

ErrorCode定义启动Ability时返回的错误码，包括无效的参数、权限拒绝等。

说明

本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { ErrorCode }
from '@kit.AbilityKit';
```

## ErrorCode

支持设备PhonePC/2in1TabletTVWearable

定义启动Ability时返回的错误码。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NO_ERROR | 0 | 没有异常。 |
| INVALID_PARAMETER | -1 | 无效的参数。 |
| ABILITY_NOT_FOUND | -2 | 找不到Ability。 |
| PERMISSION_DENY | -3 | 权限拒绝。 |
