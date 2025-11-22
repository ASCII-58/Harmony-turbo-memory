---
title: ConnectOptions-ability-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-ability-connectoptions
generated: '2025-10-18 00:51:29'
---

在连接指定的后台服务时作为入参，用于接收连接过程中的状态变化，如作为[connectServiceExtensionAbility](js-apis-inner-application-uiabilitycontext.md#connectserviceextensionability)的入参，连接指定的ServiceExtensionAbility。

说明

本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { common }
from '@kit.AbilityKit';
```

## ConnectOptions

支持设备PhonePC/2in1TabletTVWearable

### onConnect

支持设备PhonePC/2in1TabletTVWearable

onConnect(elementName: ElementName, remote: rpc.IRemoteObject): void

建立连接时的回调函数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elementName | [ElementName](js-apis-bundlemanager-elementname.md) | 是 | Ability的elementName。 |
| remote | [rpc.IRemoteObject](js-apis-rpc.md#iremoteobject) | 是 | IRemoteObject实例。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility, common, Want, AbilityConstant } from '@kit.AbilityKit';
2. import { bundleManager } from '@kit.AbilityKit';
3. import { rpc } from '@kit.IPCKit';

5. let connectWant: Want = {
6. bundleName: 'com.example.myapp',
7. abilityName: 'MyAbility'
8. };

10. let connectOptions: common.ConnectOptions = {
11. onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject) {
12. console.info(`onConnect elementName: ${elementName}`);
13. },
14. onDisconnect(elementName: bundleManager.ElementName) {
15. console.info(`onDisconnect elementName: ${elementName}`);
16. },
17. onFailed(code: number) {
18. console.error(`onFailed code: ${code}`);
19. }
20. };

22. class EntryAbility extends UIAbility {
23. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
24. let connection: number = this.context.connectServiceExtensionAbility(connectWant, connectOptions);
25. }
26. }
```

### onDisconnect

支持设备PhonePC/2in1TabletTVWearable

onDisconnect(elementName: ElementName): void

断开连接时的回调函数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elementName | [ElementName](js-apis-bundlemanager-elementname.md) | 是 | Ability的elementName。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility, common, Want, AbilityConstant } from '@kit.AbilityKit';
2. import { bundleManager } from '@kit.AbilityKit';
3. import { rpc } from '@kit.IPCKit';

5. let connectWant: Want = {
6. bundleName: 'com.example.myapp',
7. abilityName: 'MyAbility'
8. };

10. let connectOptions: common.ConnectOptions = {
11. onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject) {
12. console.info(`onConnect elementName: ${elementName}`);
13. },
14. onDisconnect(elementName: bundleManager.ElementName) {
15. console.info(`onDisconnect elementName: ${elementName}`);
16. },
17. onFailed(code: number) {
18. console.error(`onFailed code: ${code}`);
19. }
20. };

22. class EntryAbility extends UIAbility {
23. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
24. let connection: number = this.context.connectServiceExtensionAbility(connectWant, connectOptions);
25. }
26. }
```

### onFailed

支持设备PhonePC/2in1TabletTVWearable

onFailed(code: number): void

连接失败时的回调函数。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| code | number | 是 | 连接指定Ability返回的结果code。  值为0表示连接成功，值为-1表示参数错误，值为-2表示未找到对应Ability。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility, common, Want, AbilityConstant } from '@kit.AbilityKit';
2. import { bundleManager } from '@kit.AbilityKit';
3. import { rpc } from '@kit.IPCKit';

5. let connectWant: Want = {
6. bundleName: 'com.example.myapp',
7. abilityName: 'MyAbility'
8. };

10. let connectOptions: common.ConnectOptions = {
11. onConnect(elementName: bundleManager.ElementName, remote: rpc.IRemoteObject) {
12. console.info(`onConnect elementName: ${elementName}`);
13. },
14. onDisconnect(elementName: bundleManager.ElementName) {
15. console.info(`onDisconnect elementName: ${elementName}`);
16. },
17. onFailed(code: number) {
18. console.error(`onFailed code: ${code}`);
19. }
20. };

22. class EntryAbility extends UIAbility {
23. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
24. let connection: number = this.context.connectServiceExtensionAbility(connectWant, connectOptions);
25. }
26. }
```
