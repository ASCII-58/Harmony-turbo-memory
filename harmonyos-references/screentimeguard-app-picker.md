---
title: AppPicker（应用选择页）-ArkTS API-Screen Time Guard Kit（屏幕时间守护服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-app-picker
generated: '2025-10-18 18:59:21'
---

AppPicker是应用选择页，提供选择应用功能，给返回勾选应用token数组。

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
1. import { appPicker }
from '@kit.ScreenTimeGuardKit';
```

## startAppPicker

支持设备PhoneTablet

startAppPicker(context: common.Context, appSelection: guardService.AppInfo): Promise<string[]>

安全拉起应用列表picker页，并在列表中展示已被勾选的应用，使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**需要权限：**ohos.permission.MANAGE_SCREEN_TIME_GUARD

**系统能力：**SystemCapability.ScreenTimeGuard.GuardService

**设备行为差异：**该接口在Phone、Tablet设备中可正常调用，在其他设备中返回801错误码。

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | UIAbility的上下文环境。 |
| appSelection | [guardService.AppInfo](screentimeguard-guardservice.md#section76401996131) | 是 | 已被选择的应用，在picker页呈现勾选状态。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string[]> | Promise对象。返回string[]，用户勾选的应用的token数组。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](screentimeguard-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3.Parameter verification failed. |
| 801 | Capability not supported. function startAppPicker can not work correctly due to limited device capabilities. |
| 1019000001 | Internal error. |
| 1019000002 | The user has not authorized the application to access this interface. |
| 1019000003 | The user canceled the operation. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appPicker} from '@kit.ScreenTimeGuardKit';

3. @Component
4. struct TestPage {
5. build() {
6. Column() {
7. Button("TestStartAppPicker")
8. .onClick(async () => {
9. try {
10. const tokens = await appPicker.startAppPicker(this.getUIContext().getHostContext(), { appTokens: [] });
11. console.info('startAppPicker invoke success' + tokens);
12. } catch (e) {
13. console.error('startAppPicker invoke failure. code: ' + e.code + ' message: ' + e.message);
14. }
15. })
16. }
17. }
18. }
```
