---
title: VpnExtensionContext-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-vpnextensioncontext
generated: '2025-10-18 11:33:46'
---

VpnExtensionContext是VpnExtensionAbility的上下文环境，继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)。

VpnExtensionContext可直接作为VpnExtension的上下文环境，提供允许访问特定于VpnExtensionAbility的资源的能力。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { VpnExtensionAbility }
from '@kit.NetworkKit';
```

## 使用说明

支持设备PhonePC/2in1TabletTVWearable

通过VpnExtensionAbility子类实例来获取。

收起

自动换行

深色代码主题

复制

```typescript
1. import { VpnExtensionAbility, vpnExtension } from '@kit.NetworkKit';
2. import { Want } from '@kit.AbilityKit';

4. export default class MyVpnExtAbility extends VpnExtensionAbility {
5. private vpnServerIp: string = 'xxx.xxx.x.x';
6. private tunIp: string = 'x.x.x.x';
7. private blockedAppName: string = 'xxxx';

9. onCreate(want: Want) {
10. let VpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(this.context);
11. console.info("vpn createVpnConnection: " + JSON.stringify(VpnConnection));
12. }
13. }
```

## VpnExtensionAbility

支持设备PhonePC/2in1TabletTVWearable

三方VPN拓展能力。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| context | [VpnExtensionContext](js-apis-inner-application-vpnextensioncontext.md) | 否 | 否 | 指定 context。 |

### onCreate

支持设备PhonePC/2in1TabletTVWearable

onCreate(want: Want): void

拓展VPN启动初始化的时候进行回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 指示要启动的信息。 |

### onDestroy

支持设备PhonePC/2in1TabletTVWearable

onDestroy(): void

拓展VPN销毁之前进行回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。
