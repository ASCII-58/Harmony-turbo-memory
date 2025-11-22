---
title: '@ohos.telephony.call (拨打电话)-ArkTS API-Telephony Kit（蜂窝通信服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-call
generated: '2025-10-18 11:53:05'
---

该模块提供呼叫管理功能，包括拨打电话、跳转到拨号界面、获取通话状态、格式化电话号码等。

如需订阅通话状态请使用[observer.on('callStateChange')](js-apis-observer.md#observeroncallstatechange)。

说明

本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { call }
from '@kit.TelephonyKit';
```

## call.dial(deprecated)

支持设备PhonePC/2in1TabletWearable

dial(phoneNumber: string, callback: AsyncCallback<boolean>): void

拨打电话。使用callback异步回调。

说明

从API version 6 开始支持，从API version 9 开始废弃。替代接口能力仅对系统应用开放。

**需要权限**：ohos.permission.PLACE_CALL（该权限仅系统应用可申请）

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数，返回true为成功，false为失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.dial("138xxxxxxxx", (err: BusinessError, data: boolean) => {
4. console.log(`callback: err->${JSON.stringify(err)}, data->${JSON.stringify(data)}`);
5. });
```

## call.dial(deprecated)

支持设备PhonePC/2in1TabletWearable

dial(phoneNumber: string, options: DialOptions, callback: AsyncCallback<boolean>): void

拨打电话，可设置通话参数。使用callback异步回调。

说明

从API version 6 开始支持，从API version 9 开始废弃。替代接口能力仅对系统应用开放。

**需要权限**：ohos.permission.PLACE_CALL（该权限仅系统应用可申请）

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [DialOptions](js-apis-call.md#dialoptions) | 是 | 通话参数，选择为语音通话还是视频通话。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数，返回true为成功，false为失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let dialOptions: call.DialOptions = {
4. extras: false
5. }
6. call.dial("138xxxxxxxx", dialOptions, (err: BusinessError, data: boolean) => {
7. console.log(`callback: err->${JSON.stringify(err)}, data->${JSON.stringify(data)}`);
8. });
```

## call.dial(deprecated)

支持设备PhonePC/2in1TabletWearable

dial(phoneNumber: string, options?: DialOptions): Promise<boolean>

拨打电话，可设置通话参数。使用Promise异步回调。

说明

从API version 6 开始支持，从API version 9 开始废弃。替代接口能力仅对系统应用开放。

**需要权限**：ohos.permission.PLACE_CALL（该权限仅系统应用可申请）

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [DialOptions](js-apis-call.md#dialoptions) | 否 | 通话参数，选择为语音通话还是视频通话。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | 以Promise形式返回拨打电话的结果，返回true为成功，false为失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let dialOptions: call.DialOptions = {
4. extras: false
5. }
6. call.dial("138xxxxxxxx", dialOptions).then((data: boolean) => {
7. console.log(`dial success, promise: data->${JSON.stringify(data)}`);
8. }).catch((err: BusinessError) => {
9. console.error(`dial fail, promise: err->${JSON.stringify(err)}`);
10. });
```

## call.makeCall7+

支持设备PhonePC/2in1TabletWearable

makeCall(phoneNumber: string, callback: AsyncCallback<void>): void

跳转到拨号界面，并显示待拨出的号码。使用callback异步回调。只支持在UIAbility中调用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Applications.Contacts

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| callback | AsyncCallback<void> | 是 | 以callback形式异步返回跳转拨号界面的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. // 从API15开始支持tel格式电话号码，如："tel:13xxxx"
3. call.makeCall("138xxxxxxxx", (err: BusinessError) => {
4. if (err) {
5. console.error(`makeCall fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`makeCall success`);
8. }
9. });
```

## call.makeCall7+

支持设备PhonePC/2in1TabletWearable

makeCall(phoneNumber: string): Promise<void>

跳转到拨号界面，并显示待拨出的号码。使用Promise异步回调。只支持在UIAbility中调用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Applications.Contacts

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 以Promise形式异步返回拨号的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. // 从API15开始支持tel格式电话号码，如："tel:13xxxx"
3. call.makeCall("138xxxxxxxx").then(() => {
4. console.log(`makeCall success`);
5. }).catch((err: BusinessError) => {
6. console.error(`makeCall fail, promise: err->${JSON.stringify(err)}`);
7. });
```

## call.makeCall12+

支持设备PhonePC/2in1TabletWearable

makeCall(context: Context, phoneNumber: string): Promise<void>

跳转到拨号界面，并显示待拨出的号码。使用Promise异步回调。后台调用需要申请ohos.permission.START_ABILITIES_FROM_BACKGROUND权限。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Applications.Contacts

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | Context | 是 | 应用上下文Context。 |
| phoneNumber | string | 是 | 电话号码。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 以Promise形式异步返回拨号的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |

**示例：**

说明

在本文档的示例中，通过this.context来获取UIAbilityContext，其中this代表继承自UIAbility的UIAbility实例。如需要在页面中使用UIAbilityContext提供的能力，请参见[获取UIAbility的上下文信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability-usage#获取uiability的上下文信息)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. // 获取context
3. let context = this.getUIContext().getHostContext() as Context;
4. // 从API15开始支持tel格式电话号码，如："tel:13xxxx"
5. call.makeCall(context, "138xxxxxxxx").then(() => {
6. console.log(`makeCall success`);
7. }).catch((err: BusinessError) => {
8. console.error(`makeCall fail, promise: err->${JSON.stringify(err)}`);
9. });
```

## call.hasCall

支持设备PhonePC/2in1TabletWearable

hasCall(callback: AsyncCallback<boolean>): void

判断是否存在通话。使用callback异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回true表示当前存在通话，false表示当前不存在通话。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.hasCall((err: BusinessError, data: boolean) => {
4. if (err) {
5. console.error(`hasCall fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`hasCall success, data->${JSON.stringify(data)}`);
8. }
9. });
```

## call.hasCall

支持设备PhonePC/2in1TabletWearable

hasCall(): Promise<boolean>

判断是否存在通话。使用Promise异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | 以Promise形式异步返回判断是否存在通话。返回true表示当前存在通话，false表示当前不存在通话。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.hasCall().then(() => {
4. console.log(`hasCall success`);
5. }).catch((err: BusinessError) => {
6. console.error(`hasCall fail, promise: err->${JSON.stringify(err)}`);
7. });
```

## call.hasCallSync10+

支持设备PhonePC/2in1TabletWearable

hasCallSync(): boolean

判断是否存在通话。

**系统能力**：SystemCapability.Telephony.CallManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回判断是否存在通话。返回true表示当前存在通话，false表示当前不存在通话。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let hasCall: boolean = call.hasCallSync();
2. console.log(`hasCallSync success, has call is ` + hasCall);
```

## call.getCallState

支持设备PhonePC/2in1TabletWearable

getCallState(callback: AsyncCallback<CallState>): void

获取当前通话状态。使用callback异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[CallState](js-apis-call.md#callstate)> | 是 | 回调函数，异步返回获取到的通话状态。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.getCallState((err: BusinessError, data: call.CallState) => {
4. if (err) {
5. console.error(`getCallState fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`getCallState success, data->${JSON.stringify(data)}`);
8. }
9. });
```

## call.getCallState

支持设备PhonePC/2in1TabletWearable

getCallState(): Promise<CallState>

获取当前通话状态。使用Promise异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[CallState](js-apis-call.md#callstate)> | 以Promise形式异步返回获取到的通话状态。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.getCallState().then((data: call.CallState) => {
4. console.log(`getCallState success, promise: data->${JSON.stringify(data)}`);
5. }).catch((err: BusinessError) => {
6. console.error(`getCallState fail, promise: err->${JSON.stringify(err)}`);
7. });
```

## call.getCallStateSync10+

支持设备PhonePC/2in1TabletWearable

getCallStateSync(): CallState

获取当前通话状态。

**系统能力**：SystemCapability.Telephony.CallManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CallState](js-apis-call.md#callstate) | 返回获取到的通话状态。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callState: call.CallState = call.getCallStateSync();
2. console.log(`the call state is:` + callState);
```

## call.hasVoiceCapability7+

支持设备PhonePC/2in1TabletWearable

hasVoiceCapability(): boolean

检查当前设备是否具备语音通话能力。

**系统能力**：SystemCapability.Telephony.CallManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true表示设备具备语音通话能力，返回false表示设备不具备语音通话能力。 |

收起

自动换行

深色代码主题

复制

```typescript
1. let result: boolean = call.hasVoiceCapability();
2. console.log(`hasVoiceCapability: ${JSON.stringify(result)}`);
```

## call.isEmergencyPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

isEmergencyPhoneNumber(phoneNumber: string, callback: AsyncCallback<boolean>): void

判断是否是紧急电话号码。使用callback异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回true表示是紧急电话号码，返回false表示不是紧急电话号码。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.isEmergencyPhoneNumber("138xxxxxxxx", (err: BusinessError, data: boolean) => {
4. if (err) {
5. console.error(`isEmergencyPhoneNumber fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`isEmergencyPhoneNumber success, data->${JSON.stringify(data)}`);
8. }
9. });
```

## call.isEmergencyPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

isEmergencyPhoneNumber(phoneNumber: string, options: EmergencyNumberOptions, callback: AsyncCallback<boolean>): void

根据电话号码参数，判断是否是紧急电话号码。使用callback异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [EmergencyNumberOptions](js-apis-call.md#emergencynumberoptions7) | 是 | 电话号码参数。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回true表示是紧急电话号码，返回false表示不是紧急电话号码。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let options: call.EmergencyNumberOptions = {slotId: 1}
4. call.isEmergencyPhoneNumber("112", options, (err: BusinessError, data: boolean) => {
5. if (err) {
6. console.error(`isEmergencyPhoneNumber fail, err->${JSON.stringify(err)}`);
7. } else {
8. console.log(`isEmergencyPhoneNumber success, data->${JSON.stringify(data)}`);
9. }
10. });
```

## call.isEmergencyPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

isEmergencyPhoneNumber(phoneNumber: string, options?: EmergencyNumberOptions): Promise<boolean>

根据电话号码参数，判断是否是紧急电话号码。使用Promise异步回调。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [EmergencyNumberOptions](js-apis-call.md#emergencynumberoptions7) | 否 | 电话号码参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | 以Promise形式异步返回判断是否是紧急电话号码的结果。返回true表示是紧急电话号码，返回false表示不是紧急电话号码。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let options: call.EmergencyNumberOptions = {slotId: 1}
4. call.isEmergencyPhoneNumber("138xxxxxxxx", options).then((data: boolean) => {
5. console.log(`isEmergencyPhoneNumber success, promise: data->${JSON.stringify(data)}`);
6. }).catch((err: BusinessError) => {
7. console.error(`isEmergencyPhoneNumber fail, promise: err->${JSON.stringify(err)}`);
8. });
```

## call.formatPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

formatPhoneNumber(phoneNumber: string, callback: AsyncCallback<string>): void

格式化电话号码。使用callback异步回调。

电话号码格式化后为标准数字字串，例如：“138 xxxx xxxx”、“0755 xxxx xxxx”。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| callback | AsyncCallback<string> | 是 | 回调函数，返回格式化电话号码的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.formatPhoneNumber("138xxxxxxxx", (err: BusinessError, data: string) => {
4. if (err) {
5. console.error(`formatPhoneNumber fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`formatPhoneNumber success, data->${JSON.stringify(data)}`);
8. }
9. });
```

## call.formatPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

formatPhoneNumber(phoneNumber: string, options: NumberFormatOptions, callback: AsyncCallback<string>): void

格式化电话号码，可设置格式化参数。使用callback异步回调。

电话号码格式化后为标准数字字串，例如：“138 xxxx xxxx”、“0755 xxxx xxxx”。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [NumberFormatOptions](js-apis-call.md#numberformatoptions7) | 是 | 格式化参数，如国家码。 |
| callback | AsyncCallback<string> | 是 | 回调函数，返回格式化电话号码的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let options: call.NumberFormatOptions = {
4. countryCode: "CN"
5. }
6. call.formatPhoneNumber("138xxxxxxxx", options, (err: BusinessError, data: string) => {
7. if (err) {
8. console.error(`formatPhoneNumber fail, err->${JSON.stringify(err)}`);
9. } else {
10. console.log(`formatPhoneNumber success, data->${JSON.stringify(data)}`);
11. }
12. });
```

## call.formatPhoneNumber7+

支持设备PhonePC/2in1TabletWearable

formatPhoneNumber(phoneNumber: string, options?: NumberFormatOptions): Promise<string>

格式化电话号码，可设置格式化参数。使用Promise异步回调。

电话号码格式化后为标准数字字串，例如：“138 xxxx xxxx”、“0755 xxxx xxxx”。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| options | [NumberFormatOptions](js-apis-call.md#numberformatoptions7) | 否 | 格式化参数，如国家码。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | 以Promise形式异步返回格式化电话号码的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let options: call.NumberFormatOptions = {
4. countryCode: "CN"
5. }
6. call.formatPhoneNumber("138xxxxxxxx", options).then((data: string) => {
7. console.log(`formatPhoneNumber success, promise: data->${JSON.stringify(data)}`);
8. }).catch((err: BusinessError) => {
9. console.error(`formatPhoneNumber fail, promise: err->${JSON.stringify(err)}`);
10. });
```

## call.formatPhoneNumberToE1647+

支持设备PhonePC/2in1TabletWearable

formatPhoneNumberToE164(phoneNumber: string, countryCode: string, callback: AsyncCallback<string>): void

将电话号码格式化为E.164表示形式，使用callback异步回调。

待格式化的电话号码需要与传入的国家码相匹配，如中国电话号码需要传入国家码CN，否则格式化后的电话号码为null。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| countryCode | string | 是 | 国家码，支持所有国家码，如：中国（CN）。 |
| callback | AsyncCallback<string> | 是 | 回调函数，返回将电话号码格式化为E.164表示形式的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.formatPhoneNumberToE164("138xxxxxxxx", "CN", (err: BusinessError, data: string) => {
4. if (err) {
5. console.error(`formatPhoneNumberToE164 fail, err->${JSON.stringify(err)}`);
6. } else {
7. console.log(`formatPhoneNumberToE164 success, data->${JSON.stringify(data)}`);
8. }
9. });
```

## call.formatPhoneNumberToE1647+

支持设备PhonePC/2in1TabletWearable

formatPhoneNumberToE164(phoneNumber: string, countryCode: string): Promise<string>

将电话号码格式化为E.164表示形式，使用Promise异步回调。

待格式化的电话号码需要与传入的国家码相匹配，如中国电话号码需要传入国家码CN，否则格式化后的电话号码为null。

支持所有国家码。

**系统能力**：SystemCapability.Telephony.CallManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| phoneNumber | string | 是 | 电话号码。 |
| countryCode | string | 是 | 国家码，支持所有国家码，如：中国（CN）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | 以Promise形式异步返回将电话号码格式化为E.164表示形式的结果。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.telephony(电话子系统)错误码](errorcode-telephony.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameters types; |
| 8300001 | Invalid parameter value. |
| 8300002 | Operation failed. Cannot connect to service. |
| 8300003 | System internal error. |
| 8300999 | Unknown error code. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. call.formatPhoneNumberToE164("138xxxxxxxx", "CN").then((data: string) => {
4. console.log(`formatPhoneNumberToE164 success, promise: data->${JSON.stringify(data)}`);
5. }).catch((err: BusinessError) => {
6. console.error(`formatPhoneNumberToE164 fail, promise: err->${JSON.stringify(err)}`);
7. });
```

## DialOptions

支持设备PhonePC/2in1TabletWearable

拨打电话的可选参数。

**系统能力**：SystemCapability.Telephony.CallManager

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| extras | boolean | 否 | 根据extras的值判断是否为视频通话，默认为语音通话。  - true：视频通话。  - false：语音通话。 |

## CallState

支持设备PhonePC/2in1TabletWearable

通话状态码。

**系统能力**：SystemCapability.Telephony.CallManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CALL_STATE_UNKNOWN | -1 | 无效状态，当获取呼叫状态失败时返回。 |
| CALL_STATE_IDLE | 0 | 表示没有正在进行的呼叫。 |
| CALL_STATE_RINGING | 1 | 表示来电正在振铃或等待。 |
| CALL_STATE_OFFHOOK | 2 | 表示至少有一个呼叫处于拨号、通话中或呼叫保持状态，并且没有新的来电振铃或等待。 |
| CALL_STATE_ANSWERED11+ | 3 | 表示来电已经接听。 |

## EmergencyNumberOptions7+

支持设备PhonePC/2in1TabletWearable

判断是否是紧急电话号码的可选参数。

**系统能力**：SystemCapability.Telephony.CallManager

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| slotId | number | 否 | 卡槽ID：  - 卡槽1：0。  - 卡槽2：1。 |

## NumberFormatOptions7+

支持设备PhonePC/2in1TabletWearable

格式化号码的可选参数。

**系统能力**：SystemCapability.Telephony.CallManager

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| countryCode | string | 否 | 国家码，支持所有国家的国家码，如：CN（中国）。默认为：CN。 |
