---
title: '@ohos.telephony.observer (observer)-ArkTS API-Telephony Kit（蜂窝通信服务）-网络-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-observer
generated: '2025-10-18 11:53:33'
---

本模块提供订阅管理功能，可以订阅/取消订阅的事件包括：网络状态变化、信号状态变化、通话状态变化、蜂窝数据链路连接状态、蜂窝数据业务的上下行数据流状态、SIM状态变化。

说明

本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhoneTabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { observer }
from '@kit.TelephonyKit';
```

## NetworkState

支持设备PhoneTabletWearable

type NetworkState = radio.NetworkState

网络注册状态。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [radio.NetworkState](js-apis-radio.md#networkstate) | 网络注册状态。 |

## SignalInformation

支持设备PhoneTabletWearable

type SignalInformation = radio.SignalInformation

网络信号强度信息对象。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [radio.SignalInformation](js-apis-radio.md#signalinformation) | 网络信号强度信息对象。 |

## DataConnectState

支持设备PhoneTabletWearable

type DataConnectState = data.DataConnectState

描述蜂窝数据链路连接状态。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [data.DataConnectState](js-apis-telephony-data.md#dataconnectstate) | 描述蜂窝数据链路连接状态。 |

## RatType

支持设备PhoneTabletWearable

type RatType = radio.RadioTechnology

无线接入技术。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [radio.RadioTechnology](js-apis-radio.md#radiotechnology) | 无线接入技术。 |

## DataFlowType

支持设备PhoneTabletWearable

type DataFlowType = data.DataFlowType

描述蜂窝数据流类型。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [data.DataFlowType](js-apis-telephony-data.md#dataflowtype) | 描述蜂窝数据流类型。 |

## CallState

支持设备PhoneTabletWearable

type CallState = call.CallState

通话状态码。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [call.CallState](js-apis-call.md#callstate) | 通话状态码。 |

## CardType

支持设备PhoneTabletWearable

type CardType = sim.CardType

卡类型。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [sim.CardType](js-apis-sim.md#cardtype7) | 卡类型。 |

## SimState

支持设备PhoneTabletWearable

type SimState = sim.SimState

SIM卡状态。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 类型 | 说明 |
| --- | --- |
| [sim.SimState](js-apis-sim.md#simstate) | SIM卡状态。 |

## observer.on('networkStateChange')

支持设备PhoneTabletWearable

on(type: 'networkStateChange', callback: Callback<NetworkState>): void

订阅网络状态变化事件，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 网络状态变化事件，参数固定为'networkStateChange'。 |
| callback | Callback<[NetworkState](js-apis-radio.md#networkstate)> | 是 | 以callback形式异步返回结果。参考radio的[NetworkState](js-apis-radio.md#networkstate)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. observer.on('networkStateChange', (data: observer.NetworkState) => {
2. console.log("on networkStateChange, data:" + JSON.stringify(data));
3. });
```

## observer.on('networkStateChange')

支持设备PhoneTabletWearable

on(type: 'networkStateChange', options: ObserverOptions, callback: Callback<NetworkState>): void

订阅指定卡槽位的网络状态变化事件，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 网络状态变化事件，参数固定为'networkStateChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<[NetworkState](js-apis-radio.md#networkstate)> | 是 | 以callback形式异步返回结果，参考radio的[NetworkState](js-apis-radio.md#networkstate)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let options: observer.ObserverOptions = {
2. slotId: 0
3. }
4. observer.on('networkStateChange', options, (data: observer.NetworkState) => {
5. console.log("on networkStateChange, data:" + JSON.stringify(data));
6. });
```

## observer.off('networkStateChange')

支持设备PhoneTabletWearable

off(type: 'networkStateChange', callback?: Callback<NetworkState>): void

取消订阅网络状态变化事件，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 网络状态变化事件，参数固定为'networkStateChange'。 |
| callback | Callback<[NetworkState](js-apis-radio.md#networkstate)> | 否 | 以callback形式异步返回结果，参考radio的[NetworkState](js-apis-radio.md#networkstate)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback: (data: observer.NetworkState) => void = (data: observer.NetworkState) => {
2. console.log("on networkStateChange, data:" + JSON.stringify(data));
3. }
4. observer.on('networkStateChange', callback);
5. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
6. observer.off('networkStateChange', callback);
7. observer.off('networkStateChange');
```

## observer.on('signalInfoChange')

支持设备PhoneTabletWearable

on(type: 'signalInfoChange', callback: Callback<Array<SignalInformation>>): void

订阅信号状态变化事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 信号状态变化事件，参数固定为'signalInfoChange'。 |
| callback | Callback<Array<[SignalInformation](js-apis-radio.md#signalinformation)>> | 是 | 以callback形式异步返回结果，参考radio的[SignalInformation](js-apis-radio.md#signalinformation)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { radio } from '@kit.TelephonyKit';

3. observer.on('signalInfoChange', (data: Array<radio.SignalInformation>) => {
4. console.log("on signalInfoChange, data:" + JSON.stringify(data));
5. });
```

## observer.on('signalInfoChange')

支持设备PhoneTabletWearable

on(type: 'signalInfoChange', options: ObserverOptions, callback: Callback<Array<SignalInformation>>): void

订阅指定卡槽位的信号状态变化事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 信号状态变化事件，参数固定为'signalInfoChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<Array<[SignalInformation](js-apis-radio.md#signalinformation)>> | 是 | 以callback形式异步返回结果，参考radio的[SignalInformation](js-apis-radio.md#signalinformation)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { radio } from '@kit.TelephonyKit';

3. let options: observer.ObserverOptions = {
4. slotId: 0
5. }
6. observer.on('signalInfoChange', options, (data: Array<radio.SignalInformation>) => {
7. console.log("on signalInfoChange, data:" + JSON.stringify(data));
8. });
```

## observer.off('signalInfoChange')

支持设备PhoneTabletWearable

off(type: 'signalInfoChange', callback?: Callback<Array<SignalInformation>>): void

取消订阅信号状态变化事件，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 信号状态变化事件，参数固定为'signalInfoChange'。 |
| callback | Callback<Array<[SignalInformation](js-apis-radio.md#signalinformation)>> | 否 | 以callback形式异步返回结果，参考radio的[SignalInformation](js-apis-radio.md#signalinformation)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { radio } from '@kit.TelephonyKit';

3. let callback: (data: Array<radio.SignalInformation>) => void = (data: Array<radio.SignalInformation>) => {
4. console.log("on signalInfoChange, data:" + JSON.stringify(data));
5. }
6. observer.on('signalInfoChange', callback);
7. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
8. observer.off('signalInfoChange', callback);
9. observer.off('signalInfoChange');
```

## observer.on('callStateChange')

支持设备PhoneTabletWearable

on(type: 'callStateChange', callback: Callback<CallStateInfo>): void

订阅通话状态变化事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 通话状态变化事件，参数固定为'callStateChange'。 |
| callback | Callback<[CallStateInfo](js-apis-observer.md#callstateinfo11)> | 是 | 以callback形式异步返回结果。  应用可获取到CallStateInfo。  其中，三方应用仅能获取state通话状态。number受系统权限管控，仅面向系统应用开放。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. observer.on('callStateChange', (data: observer.CallStateInfo) => {
2. console.log("on callStateChange, data:" + JSON.stringify(data));
3. });
```

## observer.on('callStateChange')

支持设备PhoneTabletWearable

on(type: 'callStateChange', options: ObserverOptions, callback: Callback<CallStateInfo>): void

订阅通话状态变化事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 通话状态变化事件，参数固定为'callStateChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<[CallStateInfo](js-apis-observer.md#callstateinfo11)> | 是 | 以callback形式异步返回结果。  应用可获取到CallStateInfo。  其中，三方应用仅能获取state通话状态。number受系统权限管控，仅面向系统应用开放。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let options: observer.ObserverOptions = {
2. slotId: 0
3. }
4. observer.on('callStateChange', options, (data: observer.CallStateInfo) => {
5. console.log("on callStateChange, data:" + JSON.stringify(data));
6. });
```

## observer.off('callStateChange')

支持设备PhoneTabletWearable

off(type: 'callStateChange', callback?: Callback<CallStateInfo>): void

取消订阅通话状态变化事件，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 通话状态变化事件，参数固定为'callStateChange'。 |
| callback | Callback<[CallStateInfo](js-apis-observer.md#callstateinfo11)> | 否 | 以callback形式异步返回结果，参考call的[CallState](js-apis-call.md#callstate)。  number：电话号码。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback: (data: observer.CallStateInfo) => void = (data: observer.CallStateInfo) => {
2. console.log("on callStateChange, data:" + JSON.stringify(data));
3. }
4. observer.on('callStateChange', callback);
5. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
6. observer.off('callStateChange', callback);
7. observer.off('callStateChange');
```

## observer.on('cellularDataConnectionStateChange')7+

支持设备PhoneTabletWearable

on(type: 'cellularDataConnectionStateChange', callback: Callback<DataConnectionStateInfo>): void

订阅蜂窝数据链路连接状态，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据链路连接状态事件，参数固定为'cellularDataConnectionStateChange'。 |
| callback | Callback<[DataConnectionStateInfo](js-apis-observer.md#dataconnectionstateinfo11)> | 是 | 以callback形式异步返回结果，参考data的[DataConnectState](js-apis-telephony-data.md#dataconnectstate)，radio的[RadioTechnology](js-apis-radio.md#radiotechnology)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. observer.on('cellularDataConnectionStateChange', (data: observer.DataConnectionStateInfo) => {
2. console.log("on cellularDataConnectionStateChange, data:" + JSON.stringify(data));
3. });
```

## observer.on('cellularDataConnectionStateChange')7+

支持设备PhoneTabletWearable

on(type: 'cellularDataConnectionStateChange', options: ObserverOptions, callback: Callback<DataConnectionStateInfo>): void

订阅指定卡槽位的蜂窝数据链路连接状态，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据链路连接状态事件，参数固定为'cellularDataConnectionStateChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<[DataConnectionStateInfo](js-apis-observer.md#dataconnectionstateinfo11)> | 是 | 以callback形式异步返回结果，参考data的[DataConnectState](js-apis-telephony-data.md#dataconnectstate)，radio的[RadioTechnology](js-apis-radio.md#radiotechnology)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let options: observer.ObserverOptions = {
2. slotId: 0
3. }
4. observer.on('cellularDataConnectionStateChange', options, (data: observer.DataConnectionStateInfo) => {
5. console.log("on cellularDataConnectionStateChange, data:" + JSON.stringify(data));
6. });
```

## observer.off('cellularDataConnectionStateChange')7+

支持设备PhoneTabletWearable

off(type: 'cellularDataConnectionStateChange', callback?: Callback<DataConnectionStateInfo>): void

移除订阅蜂窝数据链路连接状态，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据链路连接状态事件，参数固定为'cellularDataConnectionStateChange'。 |
| callback | Callback<[DataConnectionStateInfo](js-apis-observer.md#dataconnectionstateinfo11)> | 否 | 以callback形式异步返回结果，参考data的[DataConnectState](js-apis-telephony-data.md#dataconnectstate)，radio的[RadioTechnology](js-apis-radio.md#radiotechnology)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback: (data: observer.DataConnectionStateInfo) => void = (data: observer.DataConnectionStateInfo) => {
2. console.log("on cellularDataConnectionStateChange, data:" + JSON.stringify(data));
3. }
4. observer.on('cellularDataConnectionStateChange', callback);
5. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
6. observer.off('cellularDataConnectionStateChange', callback);
7. observer.off('cellularDataConnectionStateChange');
```

## observer.on('cellularDataFlowChange')7+

支持设备PhoneTabletWearable

on(type: 'cellularDataFlowChange', callback: Callback<DataFlowType>): void

订阅蜂窝数据业务的上下行数据流状态，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据业务的上下行数据流状态事件，参数固定为'cellularDataFlowChange'。 |
| callback | Callback<[DataFlowType](js-apis-telephony-data.md#dataflowtype)> | 是 | 以callback形式异步返回结果，参考data的[DataFlowType](js-apis-telephony-data.md#dataflowtype)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { data } from '@kit.TelephonyKit';

3. observer.on('cellularDataFlowChange', (data: data.DataFlowType) => {
4. console.log("on cellularDataFlowChange, data:" + JSON.stringify(data));
5. });
```

## observer.on('cellularDataFlowChange')7+

支持设备PhoneTabletWearable

on(type: 'cellularDataFlowChange', options: ObserverOptions, callback: Callback<DataFlowType>): void

订阅指定卡槽位的蜂窝数据业务的上下行数据流状态，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据业务的上下行数据流状态事件，参数固定为'cellularDataFlowChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<[DataFlowType](js-apis-telephony-data.md#dataflowtype)> | 是 | 以callback形式异步返回结果，参考data的[DataFlowType](js-apis-telephony-data.md#dataflowtype)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { data } from '@kit.TelephonyKit';

3. let options: observer.ObserverOptions = {
4. slotId: 0
5. }
6. observer.on('cellularDataFlowChange', options, (data: data.DataFlowType) => {
7. console.log("on cellularDataFlowChange, data:" + JSON.stringify(data));
8. });
```

## observer.off('cellularDataFlowChange')7+

支持设备PhoneTabletWearable

off(type: 'cellularDataFlowChange', callback?: Callback<DataFlowType>): void

移除订阅蜂窝数据业务的上下行数据流状态，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 蜂窝数据业务的上下行数据流状态事件，参数固定为'cellularDataFlowChange'。 |
| callback | Callback<[DataFlowType](js-apis-telephony-data.md#dataflowtype)> | 否 | 以callback形式异步返回结果，参考data的[DataFlowType](js-apis-telephony-data.md#dataflowtype)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { data } from '@kit.TelephonyKit';

3. let callback: (data: data.DataFlowType) => void = (data: data.DataFlowType) => {
4. console.log("on cellularDataFlowChange, data:" + JSON.stringify(data));
5. }
6. observer.on('cellularDataFlowChange', callback);
7. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
8. observer.off('cellularDataFlowChange', callback);
9. observer.off('cellularDataFlowChange');
```

## observer.on('simStateChange')7+

支持设备PhoneTabletWearable

on(type: 'simStateChange', callback: Callback<SimStateData>): void

订阅sim状态更改事件，使用callback方式作为异步方法。

说明

此接口不包含sim卡的激活状态，具体请参见[sim.isSimActive](js-apis-sim.md#simissimactive7)接口。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | sim状态更改事件，参数固定为'simStateChange'。 |
| callback | Callback<[SimStateData](js-apis-observer.md#simstatedata7)> | 是 | 以callback形式异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. observer.on('simStateChange', (data: observer.SimStateData) => {
2. console.log("on simStateChange, data:" + JSON.stringify(data));
3. });
```

## observer.on('simStateChange')7+

支持设备PhoneTabletWearable

on(type: 'simStateChange', options: ObserverOptions, callback: Callback<SimStateData>): void

订阅指定卡槽位的sim状态更改事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | sim状态更改事件，参数固定为'simStateChange'。 |
| options | [ObserverOptions](js-apis-observer.md#observeroptions11) | 是 | 电话相关事件订阅参数可选项。 |
| callback | Callback<[SimStateData](js-apis-observer.md#simstatedata7)> | 是 | 以callback形式异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let options: observer.ObserverOptions = {
2. slotId: 0
3. }
4. observer.on('simStateChange', options, (data: observer.SimStateData) => {
5. console.log("on simStateChange, data:" + JSON.stringify(data));
6. });
```

## observer.off('simStateChange')7+

支持设备PhoneTabletWearable

off(type: 'simStateChange', callback?: Callback<SimStateData>): void

移除订阅sim状态更改事件，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | sim状态更改事件，参数固定为'simStateChange'。 |
| callback | Callback<[SimStateData](js-apis-observer.md#simstatedata7)> | 否 | 以callback形式异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback: (data: observer.SimStateData) => void = (data: observer.SimStateData) => {
2. console.log("on simStateChange, data:" + JSON.stringify(data));
3. }
4. observer.on('simStateChange', callback);
5. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
6. observer.off('simStateChange', callback);
7. observer.off('simStateChange');
```

## observer.on('iccAccountInfoChange')10+

支持设备PhoneTabletWearable

on(type: 'iccAccountInfoChange', callback: Callback<void>): void

订阅卡帐户变化事件，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 卡帐户变化事件，参数固定为'iccAccountInfoChange'。 |
| callback | Callback<void> | 是 | 以callback形式异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. observer.on('iccAccountInfoChange', () => {
2. console.log("on iccAccountInfoChange success");
3. });
```

## observer.off('iccAccountInfoChange')10+

支持设备PhoneTabletWearable

off(type: 'iccAccountInfoChange', callback?: Callback<void>): void

移除订阅卡帐户变化事件，使用callback方式作为异步方法。

说明

可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。

**系统能力**：SystemCapability.Telephony.StateRegistry

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 卡帐户变化事件，参数固定为'iccAccountInfoChange'。 |
| callback | Callback<void> | 否 | 以callback形式异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 8300001 | Invalid parameter value. |
| 8300002 | Service connection failed. |
| 8300003 | System internal error. |
| 8300999 | Unknown error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback: () => void = () => {
2. console.log("on iccAccountInfoChange success");
3. }
4. observer.on('iccAccountInfoChange', callback);
5. // 可以指定传入on中的callback取消一个订阅，也可以不指定callback清空所有订阅。
6. observer.off('iccAccountInfoChange', callback);
7. observer.off('iccAccountInfoChange');
```

## LockReason8+

支持设备PhoneTabletWearable

SIM卡锁类型。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SIM_NONE | 0 | 无锁。 |
| SIM_PIN | 1 | PIN锁。 |
| SIM_PUK | 2 | PUK锁。 |
| SIM_PN_PIN | 3 | 网络PIN锁。 |
| SIM_PN_PUK | 4 | 网络PUK锁。 |
| SIM_PU_PIN | 5 | 子网PIN锁。 |
| SIM_PU_PUK | 6 | 子网PUK锁。 |
| SIM_PP_PIN | 7 | 服务提供商PIN锁。 |
| SIM_PP_PUK | 8 | 服务提供商PUK锁。 |
| SIM_PC_PIN | 9 | 组织PIN锁。 |
| SIM_PC_PUK | 10 | 组织PUK锁。 |
| SIM_SIM_PIN | 11 | SIM PIN锁。 |
| SIM_SIM_PUK | 12 | SIM PUK锁。 |

## SimStateData7+

支持设备PhoneTabletWearable

SIM卡类型和状态。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [CardType](js-apis-sim.md#cardtype7) | 是 | SIM卡类型。 |
| state | [SimState](js-apis-sim.md#simstate) | 是 | SIM卡状态。 |
| reason8+ | [LockReason](js-apis-observer.md#lockreason8) | 是 | SIM卡锁类型。 |

## CallStateInfo11+

支持设备PhoneTabletWearable

通话状态相关信息。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [CallState](js-apis-call.md#callstate) | 是 | 通话类型。 |
| number | string | 是 | 电话号码。 |

## DataConnectionStateInfo11+

支持设备PhoneTabletWearable

数据连接状态相关信息。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| state | [DataConnectState](js-apis-telephony-data.md#dataconnectstate) | 否 | 否 | 数据连接状态。 |
| network | [RatType](js-apis-radio.md#radiotechnology) | 否 | 否 | 网络类型。 |

## ObserverOptions11+

支持设备PhoneTabletWearable

电话相关事件订阅参数可选项。

**系统能力**：SystemCapability.Telephony.StateRegistry

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| slotId | number | 否 | 否 | 卡槽ID。  - 0：卡槽1。  - 1：卡槽2。 |
