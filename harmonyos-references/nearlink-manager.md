---
title: manager（星闪开关能力）-ArkTS API参考-NearLink Kit（星闪服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/nearlink-manager
generated: '2025-10-18 11:30:52'
---

本模块提供了管理星闪基础能力，包括获取设备信息、订阅状态变化事件等。

**起始版本：**5.0.1(13)

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager }
from '@kit.NearLinkKit';
```

## PairingState

支持设备PhonePC/2in1TabletTVWearable

type PairingState = [constant.PairingState](nearlink-constant.md#section1976472485918)

表示和远端设备的配对状态，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 类型 | 说明 |
| --- | --- |
| [constant.PairingState](nearlink-constant.md#section1976472485918) | 和远端设备的配对状态。 |

## ConnectionState

支持设备PhonePC/2in1TabletTVWearable

type ConnectionState = [constant.ConnectionState](nearlink-constant.md#section14942121015417)

表示和远端设备的连接状态，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 类型 | 说明 |
| --- | --- |
| [constant.ConnectionState](nearlink-constant.md#section14942121015417) | 和远端设备的连接状态。 |

## AcbState

支持设备PhonePC/2in1TabletTVWearable

type AcbState = [constant.AcbState](nearlink-constant.md#section144650555553)

表示和远端设备的逻辑链路连接状态，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.1.0(18)

| 类型 | 说明 |
| --- | --- |
| [constant.AcbState](nearlink-constant.md#section144650555553) | 和远端设备的逻辑链路连接状态。 |

## getState

支持设备PhonePC/2in1TabletTVWearable

getState(): NearlinkState

查询星闪开关状态。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NearlinkState](nearlink-manager.md#section454667203316) | 表示星闪开关状态。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let state: manager.NearlinkState = manager.getState();
6. console.info('state:' + JSON.stringify(state));
7. } catch (err) {
8. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
9. }
```

## getLocalName

支持设备PhonePC/2in1TabletTVWearable

getLocalName(): string

查询本机星闪名称。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 表示星闪设备本地名称。最大长度为30。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 801 | Capability not supported |
| 1009700003 | Nearlink is off |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let name: string = manager.getLocalName();
6. console.info('state:' + JSON.stringify(name));
7. } catch (err) {
8. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
9. }
```

## on( 'stateChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'stateChange', callback: Callback<NearlinkState>): void

订阅星闪开关状态变化事件。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"stateChange"字符串，表示星闪开关状态变化事件。 |
| callback | Callback<[NearlinkState](nearlink-manager.md#section454667203316)> | 是 | 表示开关状态变化回调函数的入参。回调函数由用户创建通过该接口注册。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Callback } from '@kit.BasicServicesKit';

5. let callback: Callback<manager.NearlinkState> = (data: manager.NearlinkState) => {
6. if (data === manager.NearlinkState.STATE_TURNING_ON) {
7. console.info('nearlink STATE_TURNING_ON');
8. } else if (data === manager.NearlinkState.STATE_ON) {
9. console.info('nearlink STATE_ON');
10. } else if (data === manager.NearlinkState.STATE_TURNING_OFF) {
11. console.info('nearlink STATE_TURNING_OFF');
12. } else if (data === manager.NearlinkState.STATE_OFF) {
13. console.info('nearlink STATE_OFF');
14. }
15. };
16. try {
17. manager.on('stateChange', callback);
18. } catch (err) {
19. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
20. }
```

## off( 'stateChange')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'stateChange', callback?: Callback<NearlinkState>): void

取消订阅星闪开关状态变化事件。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"stateChange"字符串，表示星闪开关状态变化事件。 |
| callback | Callback<[NearlinkState](nearlink-manager.md#section454667203316)> | 否 | 可选参数，需要取消注册的回调函数，需与订阅时传入的回调函数是同一个。若无此参数，则取消注册所有的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. manager.off('stateChange');
6. } catch (err) {
7. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
8. }
```

## on( 'pairingStateChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'pairingStateChange', callback: Callback<PairingStateParam>): void

订阅配对请求事件。回调函数携带远端设备的随机地址。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"pairingStateChange"字符串，表示配对请求事件。 |
| callback | Callback<[PairingStateParam](nearlink-manager.md#section185441313151716)> | 是 | 表示配对状态变化回调函数的入参。回调函数由用户创建通过该接口注册。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let onPairingStateEvent:(data: manager.PairingStateParam) => void = (data: manager.PairingStateParam) => {
5. console.info('onPairStateChange addr: '+ data.address + 'state:' + data.state);
6. }
7. try {
8. manager.on('pairingStateChange', onPairingStateEvent);
9. } catch (err) {
10. console.info('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
11. }
```

## off( 'pairingStateChange')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'pairingStateChange', callback?: Callback<PairingStateParam>): void

取消订阅配对请求事件。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写'pairingStateChange'字符串，表示配对请求事件。 |
| callback | Callback<[PairingStateParam](nearlink-manager.md#section185441313151716)> | 否 | 可选参数，需要取消注册的回调函数，需与订阅时传入的回调函数是同一个。若无此参数，则取消注册所有的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. manager.off('pairingStateChange');
6. } catch (err) {
7. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
8. }
```

## on( 'connectionStateChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'connectionStateChange', callback: Callback<ConnectionStateParam>): void

订阅连接状态变化事件。回调函数携带远端设备的随机地址。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"connectionStateChange"字符串，表示连接状态变化事件。 |
| callback | Callback<[ConnectionStateParam](nearlink-manager.md#section477651052718)> | 是 | 表示连接状态变化回调函数的入参。回调函数由用户创建通过该接口注册。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Callback } from '@kit.BasicServicesKit';

5. let callback: Callback<manager.ConnectionStateParam> = (data: manager.ConnectionStateParam) => {
6. console.info('data:' + JSON.stringify(data));
7. };
8. try {
9. manager.on('connectionStateChange', callback);
10. } catch (err) {
11. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
12. }
```

## off( 'connectionStateChange')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'connectionStateChange', callback?: Callback<ConnectionStateParam>): void

取消订阅连接状态变化事件。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"connectionStateChange"字符串，表示连接状态变化事件。 |
| callback | Callback<[ConnectionStateParam](nearlink-manager.md#section477651052718)> | 否 | 可选参数，需要取消注册的回调函数，需与订阅时传入的回调函数是同一个。若无此参数，则取消注册所有的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Invalid parameter |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. manager.off('connectionStateChange');
6. } catch (err) {
7. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
8. }
```

## on('acbStateChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'acbStateChange', callback: Callback<[AcbStateParam](nearlink-manager.md#section58892382115)>): void

订阅逻辑链路连接状态变化事件。回调函数携带远端设备的随机地址。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"acbStateChange"字符串，表示逻辑链路连接状态变化事件。 |
| callback | Callback<[AcbStateParam](nearlink-manager.md#section58892382115)> | 是 | 表示逻辑链路连接状态变化回调函数的入参。回调函数由用户创建，通过该接口注册。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Callback } from '@kit.BasicServicesKit';

5. let callback: Callback<manager.AcbStateParam> = (data: manager.AcbStateParam) => {
6. console.info('data:' + JSON.stringify(data));
7. };
8. try {
9. manager.on('acbStateChange', callback);
10. } catch (err) {
11. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
12. }
```

## off( 'acbStateChange')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'acbStateChange', callback?: Callback<[AcbStateParam](nearlink-manager.md#section58892382115)>): void

取消订阅逻辑链路连接状态变化事件。

**需要权限：**ohos.permission.ACCESS_NEARLINK

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 固定填写"acbStateChange"字符串，表示逻辑链路连接状态变化事件。 |
| callback | Callback<[AcbStateParam](nearlink-manager.md#section58892382115)> | 否 | 可选参数，需要取消注册的回调函数，需与订阅时传入的回调函数是同一个。若无此参数，则取消注册所有的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](nearlink-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported |
| 1009700099 | Operation failed |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { manager } from '@kit.NearLinkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. manager.off('acbStateChange');
6. } catch (err) {
7. console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
8. }
```

## PairingStateParam

支持设备PhonePC/2in1TabletTVWearable

订阅的配对状态变化结果。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | string | 否 | 否 | 设备地址，表示和该设备的配对状态发生变化。地址格式参考："11:22:33:AA:BB:FF"。 |
| preState | [PairingState](nearlink-constant.md#section1976472485918) | 否 | 否 | 本次上报之前的配对状态。 |
| state | [PairingState](nearlink-constant.md#section1976472485918) | 否 | 否 | 当前配对状态。 |
| reason | [PairingReason](nearlink-manager.md#section985712528369) | 否 | 否 | 原因值。 |

## PairingRequestParam

支持设备PhonePC/2in1TabletTVWearable

表示订阅的配对请求事件上报结果。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | string | 否 | 否 | 设备地址，表示收到该设备的配对请求上报。地址格式参考："11:22:33:AA:BB:FF"。 |
| passkey | string | 否 | 否 | 表示配对交互的配对码，显示给用户确认。长度固定为6，字符串内容为数字。 |
| pairingType | [PairingType](nearlink-manager.md#section1080014428381) | 否 | 否 | 表示配对类型。 |

## ConnectionStateParam

支持设备PhonePC/2in1TabletTVWearable

订阅的连接状态变化事件上报结果。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | string | 否 | 否 | 设备地址，表示和该设备的连接状态发生变化。地址格式参考："11:22:33:AA:BB:FF"。 |
| preState | [ConnectionState](nearlink-constant.md#section14942121015417) | 否 | 否 | 本次上报之前的连接状态。 |
| state | [ConnectionState](nearlink-constant.md#section14942121015417) | 否 | 否 | 当前连接状态。 |
| connectionReason | [ConnectionReason](nearlink-manager.md#section189609817294) | 否 | 否 | 原因值。 |

## NearlinkState

支持设备PhonePC/2in1TabletTVWearable

星闪的开关状态，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| STATE_TURNING_ON | 0 | 表示星闪正在打开。 |
| STATE_ON | 1 | 表示星闪已打开。 |
| STATE_TURNING_OFF | 2 | 表示星闪正在关闭。 |
| STATE_OFF | 3 | 表示星闪已关闭。 |

## PairingReason

支持设备PhonePC/2in1TabletTVWearable

表示星闪配对状态变化结果的原因值，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PAIRING_REASON_SUCCESS | 0 | 表示配对成功。 |
| PAIRING_REASON_FAILURE | 1 | 表示配对失败。 |
| PAIRING_REASON_PROFILE_UNSUPPORTED | 2 | 表示对端设备不支持服务导致配对失败。  **起始版本：**5.1.0(18) |
| PAIRING_REASON_EXCEED_ACB_MAX | 3 | 表示连接设备数已达上限导致配对失败。  **起始版本：**5.1.0(18) |
| PAIRING_REASON_REMOTE_CANCELED | 4 | 表示对端设备取消配对导致配对失败。  **起始版本：**5.1.0(18) |
| PAIRING_REASON_LOCAL_CANCELED | 5 | 表示本端设备取消配对导致配对失败。  **起始版本**：5.1.0(18) |

## PairingType

支持设备PhonePC/2in1TabletTVWearable

星闪配对类型，为枚举值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NO_PASSKEY_CONFIRMATION | 0 | 表示不需要passkey的配对方式，用户无需检查配对码。 |
| PAIRING_TYPE_PASSCODE | 1 | 表示通行码鉴权方式，用户需在一端设备输入另一端设备显示的配对码。  **起始版本：**5.1.0(18) |
| PAIRING_TYPE_NUMBER_COMPARE | 2 | 表示数字比较鉴权方式，用户需在两端设备确认配对码一致。  **起始版本：**5.1.0(18) |

## ConnectionReason

支持设备PhonePC/2in1TabletTVWearable

星闪连接状态变化结果的原因值。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.0.1(13)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CONNECTION_SUCCESS | 0 | 表示连接成功。 |
| CONNECTION_FAILURE | 1 | 表示连接失败。 |

## AcbStateParam

支持设备PhonePC/2in1TabletTVWearable

订阅的逻辑链路连接状态变化事件上报结果。

**系统能力：**SystemCapability.Communication.NearLink.Core

**起始版本：**5.1.0(18)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | string | 否 | 否 | 设备地址，表示和该设备的逻辑链路连接状态发生变化。地址格式参考："11:22:33:AA:BB:FF"。 |
| state | [AcbState](nearlink-constant.md#section144650555553) | 否 | 否 | 当前逻辑链路连接状态。 |
