---
title: ProcessData-application-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-processdata
generated: '2025-10-18 01:06:16'
---

进程数据的对象定义。使用接口[on](js-apis-app-ability-appmanager.md#appmanageronapplicationstate14)注册生命周期变化监听后，当应用或组件的生命周期变化时，系统通过[ApplicationStateObserver](js-apis-inner-application-applicationstateobserver.md)的[onProcessCreated](js-apis-inner-application-applicationstateobserver.md#applicationstateobserveronprocesscreated)等方法回调给开发者。

说明

本模块首批接口从API version 14开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { appManager }
from '@kit.AbilityKit';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| pid | number | 否 | 否 | 进程ID。 |
| bundleName | string | 否 | 否 | 应用包名。 |
| uid | number | 否 | 否 | 应用的uid。 |
| isContinuousTask | boolean | 否 | 否 | 是否为长时任务，true表示是，false表示不是。 |
| isKeepAlive | boolean | 否 | 否 | 是否为常驻进程，true表示是，false表示不是 |
| state | number | 否 | 否 | 应用的状态，取值及对应的状态为：  0 - 刚创建，  1 - 准备就绪，  2 - 前台，  4 - 后台，  5 - 已终止。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appManager } from '@kit.AbilityKit';

3. let observerCode = appManager.on('applicationState', {
4. onForegroundApplicationChanged(appStateData) {
5. console.info(`onForegroundApplicationChanged, appStateData: ${JSON.stringify(appStateData)}.`);
6. },
7. onAbilityStateChanged(abilityStateData) {
8. console.info(`onAbilityStateChanged, abilityStateData: ${JSON.stringify(abilityStateData)}.`);
9. },
10. onProcessCreated(processData) {
11. console.info(`onProcessCreated, processData: ${JSON.stringify(processData)}.`);
12. },
13. onProcessDied(processData) {
14. console.info(`onProcessDied, processData: ${JSON.stringify(processData)}.`);
15. },
16. onProcessStateChanged(processData) {
17. console.info(`onProcessStateChanged, processData.pid : ${JSON.stringify(processData.pid)}.`);
18. console.info(`onProcessStateChanged, processData.bundleName : ${JSON.stringify(processData.bundleName)}.`);
19. console.info(`onProcessStateChanged, processData.uid : ${JSON.stringify(processData.uid)}.`);
20. console.info(`onProcessStateChanged, processData.isContinuousTask : ${JSON.stringify(processData.isContinuousTask)}.`);
21. console.info(`onProcessStateChanged, processData.isKeepAlive : ${JSON.stringify(processData.isKeepAlive)}.`);
22. },
23. onAppStarted(appStateData) {
24. console.info(`onAppStarted, appStateData: ${JSON.stringify(appStateData)}.`);
25. },
26. onAppStopped(appStateData) {
27. console.info(`onAppStopped, appStateData: ${JSON.stringify(appStateData)}.`);
28. }
29. });
```
