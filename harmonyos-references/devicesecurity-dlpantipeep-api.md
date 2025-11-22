---
title: DlpAntiPeep（防窥保护）-ArkTS API-Device Security Kit（设备安全服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-dlpantipeep-api
generated: '2025-10-18 11:10:46'
---

本模块提供窥视状态相关接口，应用根据窥视状态保护用户隐私，如非机主状态（即有非机主以外的人在注视屏幕）下不进行个性化推荐、隐藏浏览记录、支付记录、收藏记录等敏感信息。

**起始版本：**6.0.0(20)

## 导入模块

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep }
from '@kit.DeviceSecurityKit';
```

## DlpAntiPeepStatus

支持设备Phone

表示窥视状态的枚举。

**系统能力**：SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PASS | 0 | 表示当前设备屏幕无人在窥视。 |
| HIDE | 1 | 表示有除机主以外的人在窥视设备屏幕。 |

## isDlpAntiPeepSwitchOn

支持设备Phone

isDlpAntiPeepSwitchOn(): Promise<boolean>

检查当前应用是否开启防窥保护。使用Promise异步回调。

**需要权限：**ohos.permission.DLP_GET_HIDE_STATUS

**系统能力****：**SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象，返回当前应用是否开启了防窥保护，true代表开启、false代表未开启。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-dlpantipeep.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. Function on can not work correctly due to limited device capabilities. |
| 1020600001 | Internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep } from '@kit.DeviceSecurityKit';

3. try {
4. let result = await dlpAntiPeep.isDlpAntiPeepSwitchOn();
5. console.info(`isDlpAntiPeepSwitchOnsuccess.`);
6. } catch (err) {
7. console.error(`isDlpAntiPeepSwitchOnfailed.`);
8. }
```

## on("dlpAntiPeep")

支持设备Phone

on(type: 'dlpAntiPeep', callback: Callback<DlpAntiPeepStatus>): void

订阅防窥保护通知。使用callback方式异步返回结果。

注意

请在满足[开发前置条件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-dlpantipeep#section128161223011)后再调用此接口，避免无法触发防窥回调。

**需要权限：**ohos.permission.DLP_GET_HIDE_STATUS

**系统能力****：**SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'dlpAntiPeep' | 是 | 表示需要订阅的事件'dlpAntiPeep'，即输入固定字符串'dlpAntiPeep'。 |
| callback | Callback<[DlpAntiPeepStatus](devicesecurity-dlpantipeep-api.md#section11705111513)> | 是 | 回调函数，返回调用结果。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-dlpantipeep.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 1020600001 | Internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep } from '@kit.DeviceSecurityKit';

3. try {
4. dlpAntiPeep.on('dlpAntiPeep', (dlpAntiPeepStatus: dlpAntiPeep.DlpAntiPeepStatus) => {
5. console.info(`dlpAntiPeep.on success.`);
6. });
7. } catch (error) {
8. console.error(`dlpAntiPeep.on failed.`);
9. }
```

## off("dlpAntiPeep")

支持设备Phone

off(type: 'dlpAntiPeep', callback?: Callback<DlpAntiPeepStatus>): void

解订阅防窥保护通知。使用callback方式异步返回结果。

**需要权限：**ohos.permission.DLP_GET_HIDE_STATUS

**系统能力****：**SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'dlpAntiPeep' | 是 | 表示需要订阅的事件'dlpAntiPeep'，输入字符串'dlpAntiPeep'即可。 |
| callback | Callback<[DlpAntiPeepStatus](devicesecurity-dlpantipeep-api.md#section11705111513)> | 否 | 用于接收防窥保护通知的回调函数。如果传入了callback，则取消callback的订阅，否则取消所有callback的订阅。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-dlpantipeep.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 1020600001 | Internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep } from '@kit.DeviceSecurityKit';

3. try {
4. dlpAntiPeep.off('dlpAntiPeep', (dlpAntiPeepStatus: dlpAntiPeep.DlpAntiPeepStatus) => {
5. console.info(`dlpAntiPeep.off success.`);
6. });
7. } catch (error) {
8. console.error(`dlpAntiPeep.off failed.`);
9. }
```

## getDlpAntiPeepInfo

支持设备Phone

getDlpAntiPeepInfo(): DlpAntiPeepStatus

获取当前应用的窥视状态。

**需要权限：**ohos.permission.DLP_GET_HIDE_STATUS

**系统能力****：**SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DlpAntiPeepStatus](devicesecurity-dlpantipeep-api.md#section11705111513) | 表示窥视状态。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-dlpantipeep.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. Function getDlpHideInfo can not work correctly due to limited device capabilities. |
| 1020600001 | Internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep } from '@kit.DeviceSecurityKit';

3. try {
4. let dlpAntiPeepStatus = dlpAntiPeep.getDlpAntiPeepInfo();
5. console.info(`getDlpHideInfo success.`);
6. } catch (err) {
7. console.error(`getDlpHideInfo failed.`);
8. }
```

## passDlpAntiPeepInfo

支持设备Phone

passDlpAntiPeepInfo(): void

设置当前应用窥视状态为非窥视，后续[on("dlpAntiPeep")](devicesecurity-dlpantipeep-api.md#section1794633020274)接口回调函数返回的窥视状态、[getDlpAntiPeepInfo](devicesecurity-dlpantipeep-api.md#section11694411559)接口直接获取的窥视状态均为无人窥视屏幕。

若应用在生命周期内不再需要接受窥视状态，可直接调用[off("dlpAntiPeep")](devicesecurity-dlpantipeep-api.md#section142181149107)接口解注册，若仍想接受放通后的非窥视状态，则可以调用该接口。

注意

请在满足[开发前置条件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-dlpantipeep#section128161223011)并调用[on("dlpAntiPeep")](devicesecurity-dlpantipeep-api.md#section1794633020274)接口注册后再调用该接口，可用于在应用注册的生命周期内将回调状态变更为非防窥状态，直到应用退出或设备锁屏。

**需要权限：**ohos.permission.DLP_GET_HIDE_STATUS

**系统能力****：**SystemCapability.Security.DlpAntiPeep

**起始版本：**6.0.0(20)

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-dlpantipeep.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. Function passDlpHideInfo can not work correctly due to limited device capabilities. |
| 1020600001 | Internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { dlpAntiPeep } from '@kit.DeviceSecurityKit';

3. try {
4. dlpAntiPeep.passDlpAntiPeepInfo();
5. console.info(`passDlpAntiPeepInfo success.`);
6. } catch (err) {
7. console.error(`passDlpAntiPeepInfo failed.`);
8. }
```
