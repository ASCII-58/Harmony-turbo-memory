---
title: TimeGuardExtensionAbility（屏幕时间守护扩展Ability）-ArkTS API-Screen Time Guard Kit（屏幕时间守护服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-timeguardextensionability
generated: '2025-10-18 18:59:22'
---

TimeGuardExtensionAbility是屏幕时间守护扩展Ability，提供extension回调，支持开发者在策略管控生效和策略停止时执行特定逻辑，以及支持开发者用户授予应用权限和取消应用授权时执行特定逻辑。TimeGuardExtensionAbility继承自[ExtensionAbility](js-apis-app-ability-extensionability.md)。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { TimeGuardExtensionAbility }
from '@kit.ScreenTimeGuardKit';
```

## 属性

支持设备PhoneTablet

**模型约束：**属性仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| context | [TimeGuardExtensionContext](screentimeguard-timeguardextensioncontext.md) | 否 | 否 | [TimeGuardExtensionContext](screentimeguard-timeguardextensioncontext.md)上下文环境，继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)。 |

## onStart

支持设备PhoneTablet

onStart(strategyName: string): Promise<void>

应用所启动的策略管控生效时，执行该回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| strategyName | string | 是 | 时间管控策略名称。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';

3. let index = 0;
4. export default class EntryAbility extends TimeGuardExtensionAbility {
5. async onStart(strategyName: string): Promise<void> {
6. console.info('test --- onStart', strategyName, index++);
7. }
8. }
```

## onStop

支持设备PhoneTablet

onStop(strategyName: string): Promise<void>

应用所启动的策略管控效果结束时，执行该回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| strategyName | string | 是 | 时间管控策略名称。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';

3. let index = 0;
4. export default class EntryAbility extends TimeGuardExtensionAbility {
5. async onStop(strategyName: string): Promise<void> {
6. console.info('test --- onStop', strategyName, index++);
7. }
8. }
```

## onUserAuthSwitchOn

支持设备PhoneTablet

onUserAuthSwitchOn(): Promise<void>

当用户在设置-健康使用设备-授权管理中授予应用授权时，应用接收该回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';

3. let index = 0;
4. export default class EntryAbility extends TimeGuardExtensionAbility {
5. async onUserAuthSwitchOn(): Promise<void> {
6. console.info('test --- onUserAuthSwitchOn', this.context, index++);
7. }
8. }
```

## onUserAuthSwitchOff

支持设备PhoneTablet

onUserAuthSwitchOff(): Promise<void>

当用户在设置-健康使用设备-授权管理中撤销应用授权时，应用接收该回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';

3. let index = 0;
4. export default class EntryAbility extends TimeGuardExtensionAbility {
5. async onUserAuthSwitchOff(): Promise<void> {
6. console.info('test --- onUserAuthSwitchOff', this.context, index++);
7. }
8. }
```
