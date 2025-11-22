---
title: Interface (AVSessionController)-@ohos.multimedia.avsession (媒体会话管理)-ArkTS API-AVSession
  Kit（音视频播控服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsessioncontroller
generated: '2025-10-18 12:53:07'
---

说明

- 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 10开始支持。

AVSessionController控制器可查看会话ID，并可完成对会话发送命令及事件，获取会话元数据，播放状态信息等操作。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { avSession }
from '@kit.AVSessionKit';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| sessionId10+ | string | 是 | 否 | AVSessionController对象唯一的会话标识。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let AVSessionController: avSession.AVSessionController;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. AVSessionController = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateController BusinessError: code: ${err.code}, message: ${err.message}`);
14. });
```

## getAVPlaybackState10+

支持设备PhonePC/2in1TabletTVWearable

getAVPlaybackState(callback: AsyncCallback<AVPlaybackState>): void

获取当前的远端播放状态。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)> | 是 | 回调函数，返回远端播放状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVPlaybackState((err: BusinessError, state: avSession.AVPlaybackState) => {
4. if (err) {
5. console.error(`getAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('getAVPlaybackState : SUCCESS');
8. }
9. });
```

## getAVPlaybackState10+

支持设备PhonePC/2in1TabletTVWearable

getAVPlaybackState(): Promise<AVPlaybackState>

获取当前的远端播放状态。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)> | Promise对象。返回远端播放状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVPlaybackState().then((state: avSession.AVPlaybackState) => {
4. console.info('getAVPlaybackState : SUCCESS');
5. }).catch((err: BusinessError) => {
6. console.error(`getAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getAVMetadata10+

支持设备PhonePC/2in1TabletTVWearable

getAVMetadata(): Promise<AVMetadata>

获取会话元数据。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVMetadata](arkts-apis-avsession-i.md#avmetadata10)> | Promise对象，返回会话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVMetadata().then((metadata: avSession.AVMetadata) => {
4. console.info(`GetAVMetadata : SUCCESS : assetId : ${metadata.assetId}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getAVMetadata10+

支持设备PhonePC/2in1TabletTVWearable

getAVMetadata(callback: AsyncCallback<AVMetadata>): void

获取会话元数据。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[AVMetadata](arkts-apis-avsession-i.md#avmetadata10)> | 是 | 回调函数，返回会话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVMetadata((err: BusinessError, metadata: avSession.AVMetadata) => {
4. if (err) {
5. console.error(`GetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetAVMetadata : SUCCESS : assetId : ${metadata.assetId}`);
8. }
9. });
```

## getAVQueueTitle10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueTitle(): Promise<string>

获取当前会话播放列表的名称。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。返回播放列表名称。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVQueueTitle().then((title: string) => {
4. console.info(`GetAVQueueTitle : SUCCESS : title : ${title}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetAVQueueTitle BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getAVQueueTitle10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueTitle(callback: AsyncCallback<string>): void

获取当前播放列表的名称。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<string> | 是 | 回调函数，返回播放列表名称。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVQueueTitle((err: BusinessError, title: string) => {
4. if (err) {
5. console.error(`GetAVQueueTitle BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetAVQueueTitle : SUCCESS : title : ${title}`);
8. }
9. });
```

## getAVQueueItems10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueItems(): Promise<Array<AVQueueItem>>

获取当前会话播放列表相关信息。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>> | Promise对象。返回播放列表队列。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVQueueItems().then((items: avSession.AVQueueItem[]) => {
4. console.info(`GetAVQueueItems : SUCCESS : length : ${items.length}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetAVQueueItems BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getAVQueueItems10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueItems(callback: AsyncCallback<Array<AVQueueItem>>): void

获取当前播放列表相关信息。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>> | 是 | 回调函数，返回播放列表队列。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVQueueItems((err: BusinessError, items: avSession.AVQueueItem[]) => {
4. if (err) {
5. console.error(`GetAVQueueItems BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetAVQueueItems : SUCCESS : length : ${items.length}`);
8. }
9. });
```

## skipToQueueItem10+

支持设备PhonePC/2in1TabletTVWearable

skipToQueueItem(itemId: number): Promise<void>

设置指定播放列表单项的ID，发送给session端处理，session端可以选择对这个单项歌曲进行播放。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| itemId | number | 是 | 播放列表单项的ID值，用以表示选中的播放列表单项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当播放列表单项ID设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let queueItemId = 0;
4. avsessionController.skipToQueueItem(queueItemId).then(() => {
5. console.info('SkipToQueueItem successfully');
6. }).catch((err: BusinessError) => {
7. console.error(`SkipToQueueItem BusinessError: code: ${err.code}, message: ${err.message}`);
8. });
```

## skipToQueueItem10+

支持设备PhonePC/2in1TabletTVWearable

skipToQueueItem(itemId: number, callback: AsyncCallback<void>): void

设置指定播放列表单项的ID，发送给session端处理，session端可以选择对这个单项歌曲进行播放。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| itemId | number | 是 | 播放列表单项的ID值，用以表示选中的播放列表单项。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当播放状态设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let queueItemId = 0;
4. avsessionController.skipToQueueItem(queueItemId, (err: BusinessError) => {
5. if (err) {
6. console.error(`SkipToQueueItem BusinessError: code: ${err.code}, message: ${err.message}`);
7. } else {
8. console.info('SkipToQueueItem successfully');
9. }
10. });
```

## getOutputDevice10+

支持设备PhonePC/2in1TabletTVWearable

getOutputDevice(): Promise<OutputDeviceInfo>

获取播放设备信息。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)> | Promise对象，返回播放设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 600101 | Session service exception. |
| 600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getOutputDevice().then((deviceInfo: avSession.OutputDeviceInfo) => {
4. console.info('GetOutputDevice : SUCCESS');
5. }).catch((err: BusinessError) => {
6. console.error(`GetOutputDevice BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getOutputDevice10+

支持设备PhonePC/2in1TabletTVWearable

getOutputDevice(callback: AsyncCallback<OutputDeviceInfo>): void

获取播放设备信息。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)> | 是 | 回调函数，返回播放设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 600101 | Session service exception. |
| 600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getOutputDevice((err: BusinessError, deviceInfo: avSession.OutputDeviceInfo) => {
4. if (err) {
5. console.error(`GetOutputDevice BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('GetOutputDevice : SUCCESS');
8. }
9. });
```

## sendAVKeyEvent10+

支持设备PhonePC/2in1TabletTVWearable

sendAVKeyEvent(event: KeyEvent): Promise<void>

发送按键事件到控制器对应的会话。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [KeyEvent](js-apis-keyevent.md) | 是 | 按键事件。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 600101 | Session service exception. |
| 600102 | The session does not exist. |
| 600103 | The session controller does not exist. |
| 600105 | Invalid session command. |
| 600106 | The session is not activated. |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当事件发送成功，无返回结果，否则返回错误对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Key, KeyEvent }
from '@kit.InputKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. let keyItem: Key = {code:0x49, pressedTime:2, deviceId:0}
;
5. let event:KeyEvent = {id:1, deviceId:0, actionTime:1, screenId:1, windowId:1, action:2, key:keyItem, unicodeChar:0, keys:[keyItem], ctrlKey:false, altKey:false, shiftKey:false, logoKey:false, fnKey:false, capsLock:false, numLock:false, scrollLock:false}
;
8. avsessionController.sendAVKeyEvent(event).then(() => {
9. console.info('SendAVKeyEvent Successfully');
10. }
).catch((err: BusinessError) => {
11. console.error(`SendAVKeyEvent BusinessError: code: ${err.code}
, message: ${err.message}
`);
12. }
);
```

## sendAVKeyEvent10+

支持设备PhonePC/2in1TabletTVWearable

sendAVKeyEvent(event: KeyEvent, callback: AsyncCallback<void>): void

发送按键事件到会话。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [KeyEvent](js-apis-keyevent.md) | 是 | 按键事件。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当事件发送成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 600101 | Session service exception. |
| 600102 | The session does not exist. |
| 600103 | The session controller does not exist. |
| 600105 | Invalid session command. |
| 600106 | The session is not activated. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Key, KeyEvent }
from '@kit.InputKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. let keyItem: Key = {code:0x49, pressedTime:2, deviceId:0}
;
5. let event:KeyEvent = {id:1, deviceId:0, actionTime:1, screenId:1, windowId:1, action:2, key:keyItem, unicodeChar:0, keys:[keyItem], ctrlKey:false, altKey:false, shiftKey:false, logoKey:false, fnKey:false, capsLock:false, numLock:false, scrollLock:false}
;
6. avsessionController.sendAVKeyEvent(event, (err: BusinessError) => {
7. if (err) {

8. console.error(`SendAVKeyEvent BusinessError: code: ${err.code}
, message: ${err.message}
`);
9. }
else {
10. console.info('SendAVKeyEvent Successfully');
11. }
12. }
);
```

## getLaunchAbility10+

支持设备PhonePC/2in1TabletTVWearable

getLaunchAbility(): Promise<WantAgent>

获取应用在会话中保存的WantAgent对象。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[WantAgent](js-apis-app-ability-wantagent.md)> | Promise对象，返回在[setLaunchAbility](arkts-apis-avsession-avsession.md#setlaunchability10)保存的对象，包括应用的相关属性信息，如bundleName，abilityName，deviceId等。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getLaunchAbility().then((agent: object) => {
4. console.info(`GetLaunchAbility : SUCCESS : wantAgent : ${agent}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetLaunchAbility BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getLaunchAbility10+

支持设备PhonePC/2in1TabletTVWearable

getLaunchAbility(callback: AsyncCallback<WantAgent>): void

获取应用在会话中保存的WantAgent对象。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[WantAgent](js-apis-app-ability-wantagent.md)> | 是 | 回调函数。返回在[setLaunchAbility](arkts-apis-avsession-avsession.md#setlaunchability10)保存的对象，包括应用的相关属性信息，如bundleName，abilityName，deviceId等。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getLaunchAbility((err: BusinessError, agent: object) => {
4. if (err) {
5. console.error(`GetLaunchAbility BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetLaunchAbility : SUCCESS : wantAgent : ${agent}`);
8. }
9. });
```

## getRealPlaybackPositionSync10+

支持设备PhonePC/2in1TabletTVWearable

getRealPlaybackPositionSync(): number

获取当前播放位置。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 时间节点，毫秒数。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let time: number = avsessionController.getRealPlaybackPositionSync();
```

## isActive10+

支持设备PhonePC/2in1TabletTVWearable

isActive(): Promise<boolean>

获取会话是否被激活。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象，返回会话是否为激活状态，true表示被激活，false表示禁用。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.isActive().then((isActive: boolean) => {
4. console.info(`IsActive : SUCCESS : isactive : ${isActive}`);
5. }).catch((err: BusinessError) => {
6. console.error(`IsActive BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## isActive10+

支持设备PhonePC/2in1TabletTVWearable

isActive(callback: AsyncCallback<boolean>): void

判断会话是否被激活。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回会话是否为激活状态，true表示被激活，false表示禁用。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.isActive((err: BusinessError, isActive: boolean) => {
4. if (err) {
5. console.error(`IsActive BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`IsActive : SUCCESS : isactive : ${isActive}`);
8. }
9. });
```

## destroy10+

支持设备PhonePC/2in1TabletTVWearable

destroy(): Promise<void>

销毁当前控制器，销毁后当前控制器不可再用。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当控制器销毁成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.destroy().then(() => {
4. console.info('Destroy : SUCCESS ');
5. }).catch((err: BusinessError) => {
6. console.error(`Destroy BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## destroy10+

支持设备PhonePC/2in1TabletTVWearable

destroy(callback: AsyncCallback<void>): void

销毁当前控制器，销毁后当前控制器不可再用。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当控制器销毁成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.destroy((err: BusinessError) => {
4. if (err) {
5. console.error(`Destroy BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('Destroy : SUCCESS ');
8. }
9. });
```

## getValidCommands10+

支持设备PhonePC/2in1TabletTVWearable

getValidCommands(): Promise<Array<AVControlCommandType>>

获取会话支持的有效命令。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[AVControlCommandType](arkts-apis-avsession-t.md#avcontrolcommandtype10)>> | Promise对象。返回有效命令的集合。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getValidCommands().then((validCommands: avSession.AVControlCommandType[]) => {
4. console.info(`GetValidCommands : SUCCESS : size : ${validCommands.length}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetValidCommands BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getValidCommands10+

支持设备PhonePC/2in1TabletTVWearable

getValidCommands(callback: AsyncCallback<Array<AVControlCommandType>>): void

获取会话支持的有效命令。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[AVControlCommandType](arkts-apis-avsession-t.md#avcontrolcommandtype10)>> | 是 | 回调函数，返回有效命令的集合。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getValidCommands((err: BusinessError, validCommands: avSession.AVControlCommandType[]) => {
4. if (err) {
5. console.error(`GetValidCommands BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetValidCommands : SUCCESS : size : ${validCommands.length}`);
8. }
9. });
```

## sendControlCommand10+

支持设备PhonePC/2in1TabletTVWearable

sendControlCommand(command: AVControlCommand): Promise<void>

通过控制器发送命令到其对应的会话。结果通过Promise异步回调方式返回。

说明

媒体控制方在使用sendControlCommand命令前，需要确保控制对应的媒体会话注册了对应的监听，注册媒体会话相关监听的方法请参见接口[on'play'](arkts-apis-avsession-avsession.md#onplay10)、[on'pause'](arkts-apis-avsession-avsession.md#onpause10)等。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | [AVControlCommand](arkts-apis-avsession-i.md#avcontrolcommand10) | 是 | 会话的相关命令和命令相关参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当命令发送成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600106 | The session is not activated. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avCommand: avSession.AVControlCommand = {command:'play'};
4. avsessionController.sendControlCommand(avCommand).then(() => {
5. console.info('SendControlCommand successfully');
6. }).catch((err: BusinessError) => {
7. console.error(`SendControlCommand BusinessError: code: ${err.code}, message: ${err.message}`);
8. });
```

## sendControlCommand10+

支持设备PhonePC/2in1TabletTVWearable

sendControlCommand(command: AVControlCommand, callback: AsyncCallback<void>): void

通过会话控制器发送命令到其对应的会话。结果通过callback异步回调方式返回。

说明

媒体控制方在使用sendControlCommand命令前，需要确保控制对应的媒体会话注册了对应的监听，注册媒体会话相关监听的方法请参见接口[on'play'](arkts-apis-avsession-avsession.md#onplay10)、[on'pause'](arkts-apis-avsession-avsession.md#onpause10)等。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | [AVControlCommand](arkts-apis-avsession-i.md#avcontrolcommand10) | 是 | 会话的相关命令和命令相关参数。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当命令发送成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600106 | The session is not activated. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avCommand: avSession.AVControlCommand = {command:'play'};
4. avsessionController.sendControlCommand(avCommand, (err: BusinessError) => {
5. if (err) {
6. console.error(`SendControlCommand BusinessError: code: ${err.code}, message: ${err.message}`);
7. } else {
8. console.info('SendControlCommand successfully');
9. }
10. });
```

## sendCommonCommand10+

支持设备PhonePC/2in1TabletTVWearable

sendCommonCommand(command: string, args: {[key: string]: Object}): Promise<void>

通过会话控制器发送自定义控制命令到其对应的会话。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | string | 是 | 需要设置的自定义控制命令的名称。 |
| args | {[key: string]: Object} | 是 | 需要传递的控制命令键值对。 |

说明

参数args支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当命令发送成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600106 | The session is not activated. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. let commandName = "my_command";
16. if (controller !== undefined) {
17. (controller as avSession.AVSessionController).sendCommonCommand(commandName, {command : "This is my command"}).then(() => {
18. console.info('SendCommonCommand successfully');
19. }).catch((err: BusinessError) => {
20. console.error(`SendCommonCommand BusinessError: code: ${err.code}, message: ${err.message}`);
21. })
22. }
```

## sendCommonCommand10+

支持设备PhonePC/2in1TabletTVWearable

sendCommonCommand(command: string, args: {[key: string]: Object}, callback: AsyncCallback<void>): void

通过会话控制器发送自定义命令到其对应的会话。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | string | 是 | 需要设置的自定义控制命令的名称。 |
| args | {[key: string]: Object} | 是 | 需要传递的控制命令键值对。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当命令发送成功，err为undefined，否则返回错误对象。 |

说明

参数args支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600106 | The session is not activated. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. let commandName = "my_command";
16. if (controller !== undefined) {
17. (controller as avSession.AVSessionController).sendCommonCommand(commandName, {command : "This is my command"}, (err: BusinessError) => {
18. if (err) {
19. console.error(`SendCommonCommand BusinessError: code: ${err.code}, message: ${err.message}`);
20. }
21. })
22. }
```

## sendCustomData20+

支持设备PhonePC/2in1TabletTV

sendCustomData(data: Record<string, Object>): Promise<void>

发送私有数据到远端设备。使用Promise异步回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | Record<string, Object> | 是 | 应用程序填充的自定义数据。服务端仅解析key为'customData'，且Object为string类型的对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception.You are advised to:1.Scheduled retry.2.Destroy the current session or session controller and re-create it. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession) => {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });

16. if (controller !== undefined) {
17. (controller as avSession.AVSessionController).sendCustomData({customData : "This is my data"})
18. }
```

## getExtras10+

支持设备PhonePC/2in1TabletTVWearable

getExtras(): Promise<{[key: string]: Object}>

获取媒体提供方设置的自定义媒体数据包。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<{[key: string]: Object}> | Promise对象，返回媒体提供方设置的自定义媒体数据包，数据包的内容与setExtras设置的内容完全一致。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. if (controller !== undefined) {
16. (controller as avSession.AVSessionController).getExtras().then((extras) => {
17. console.info(`getExtras : SUCCESS : ${extras}`);
18. }).catch((err: BusinessError) => {
19. console.error(`getExtras BusinessError: code: ${err.code}, message: ${err.message}`);
20. });
21. }
```

## getExtras10+

支持设备PhonePC/2in1TabletTVWearable

getExtras(callback: AsyncCallback<{[key: string]: Object}>): void

获取媒体提供方设置的自定义媒体数据包,结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<{[key: string]: Object}> | 是 | 回调函数，返回媒体提供方设置的自定义媒体数据包，数据包的内容与setExtras设置的内容完全一致。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |
| 6600107 | Too many commands or events. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. if (controller !== undefined) {
16. (controller as avSession.AVSessionController).getExtras((err, extras) => {
17. if (err) {
18. console.error(`getExtras BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. console.info(`getExtras : SUCCESS : ${extras}`);
21. }
22. });
23. }
```

## getExtrasWithEvent18+

支持设备PhonePC/2in1TabletTVWearable

getExtrasWithEvent(extraEvent: string): Promise<ExtraInfo>

根据远端分布式事件类型，获取远端分布式媒体提供方设置的自定义媒体数据包。结果通过Promise异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| extraEvent | string | 是 | 远端分布式事件类型。  当前支持的事件类型包括：  'AUDIO_GET_VOLUME'：获取远端设备音量，  'AUDIO_GET_AVAILABLE_DEVICES'：获取远端所有可连接设备，  'AUDIO_GET_PREFERRED_OUTPUT_DEVICE_FOR_RENDERER_INFO'：获取远端实际发声设备。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ExtraInfo](arkts-apis-avsession-t.md#extrainfo18)> | Promise对象，返回远端分布式媒体提供方设置的自定义媒体数据包。  参数ExtraInfo支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |
| 6600105 | Invalid session command. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let controller: avSession.AVSessionController | ESObject;
4. const COMMON_COMMAND_STRING_1 = 'AUDIO_GET_VOLUME';
5. const COMMON_COMMAND_STRING_2 = 'AUDIO_GET_AVAILABLE_DEVICES';
6. const COMMON_COMMAND_STRING_3 = 'AUDIO_GET_PREFERRED_OUTPUT_DEVICE_FOR_RENDERER_INFO';
7. if (controller !== undefined) {
8. controller.getExtrasWithEvent(COMMON_COMMAND_STRING_1).then(() => {
9. console.info(`${[COMMON_COMMAND_STRING_1]}`);
10. }).catch((err: BusinessError) => {
11. console.error(`getExtrasWithEvent failed with err: ${err.code}, ${err.message}`);
12. })

14. controller.getExtrasWithEvent(COMMON_COMMAND_STRING_2).then(() => {
15. console.info(`${[COMMON_COMMAND_STRING_2]}`);
16. }).catch((err: BusinessError) => {
17. console.error(`getExtrasWithEvent failed with err: ${err.code}, ${err.message}`);
18. })

20. controller.getExtrasWithEvent(COMMON_COMMAND_STRING_3).then(() => {
21. console.info(`${[COMMON_COMMAND_STRING_3]}`);
22. }).catch((err: BusinessError) => {
23. console.error(`getExtrasWithEvent failed with err: ${err.code}, ${err.message}`);
24. })
25. }
```

## on('metadataChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'metadataChange', filter: Array<keyof AVMetadata> | 'all', callback: (data: AVMetadata) => void)

设置元数据变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'metadataChange'：当元数据需要更新时，触发该事件。  需要更新表示对应属性值被重新设置过，不论新值与旧值是否相同。 |
| filter | Array<keyof [AVMetadata](arkts-apis-avsession-i.md#avmetadata10)> | 'all' | 是 | 'all'表示关注元数据所有字段更新。  Array<keyof [AVMetadata](arkts-apis-avsession-i.md#avmetadata10)> 表示关注Array中的字段更新。 |
| callback | (data: [AVMetadata](arkts-apis-avsession-i.md#avmetadata10)) => void | 是 | 回调函数，参数data是需要更新的元数据。只包含需要更新的元数据属性，不代表当前全量的元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('metadataChange', 'all', (metadata: avSession.AVMetadata) => {
2. console.info(`on metadataChange assetId : ${metadata.assetId}`);
3. });

5. avsessionController.on('metadataChange', ['assetId', 'title', 'description'], (metadata: avSession.AVMetadata) => {
6. console.info(`on metadataChange assetId : ${metadata.assetId}`);
7. });
```

## off('metadataChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'metadataChange', callback?: (data: AVMetadata) => void)

取消元数据变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'metadataChange'。 |
| callback | (data: [AVMetadata](arkts-apis-avsession-i.md#avmetadata10)) => void | 否 | 回调函数，参数data是需要更新的元数据。只包含需要更新的元数据属性，并不代表当前全量的元数据。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('metadataChange');
```

## on('playbackStateChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'playbackStateChange', filter: Array<keyof AVPlaybackState> | 'all', callback: (state: AVPlaybackState) => void)

设置播放状态变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'playbackStateChange'，当播放状态需要更新时，触发该事件。  需要更新表示对应属性值被重新设置过，不论新值与旧值是否相同。 |
| filter | Array<keyof [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)> | 'all' | 是 | 'all'表示关注播放状态所有字段更新。  Array<keyof [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)> 表示关注Array中的字段更新。 |
| callback | (state: [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)) => void | 是 | 回调函数，参数state是需要更新的播放状态。只包含需要更新的播放状态属性，并不代表当前全量的播放状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('playbackStateChange', 'all', (playbackState: avSession.AVPlaybackState) => {
2. console.info(`on playbackStateChange state : ${playbackState.state}`);
3. });

5. avsessionController.on('playbackStateChange', ['state', 'speed', 'loopMode'], (playbackState: avSession.AVPlaybackState) => {
6. console.info(`on playbackStateChange state : ${playbackState.state}`);
7. });
```

## off('playbackStateChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playbackStateChange', callback?: (state: AVPlaybackState) => void)

取消播放状态变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'playbackStateChange'。 |
| callback | (state: [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10)) => void | 否 | 回调函数，参数state是需要更新的播放状态。只包含需要更新的播放状态属性，并不代表当前全量的播放状态。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('playbackStateChange');
```

## on('callMetadataChange')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'callMetadataChange', filter: Array<keyof CallMetadata> | 'all', callback: Callback<CallMetadata>): void

设置通话元数据变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'callMetadataChange'：当通话元数据变化时，触发该事件。 |
| filter | Array<keyof [CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> | 'all' | 是 | 'all' 表示关注通话元数据所有字段变化；Array<keyof [CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> 表示关注Array中的字段变化。 |
| callback | Callback<[CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> | 是 | 回调函数，参数callmetadata是变化后的通话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('callMetadataChange', 'all', (callmetadata: avSession.CallMetadata) => {
2. console.info(`on callMetadataChange state : ${callmetadata.name}`);
3. });

5. avsessionController.on('callMetadataChange', ['name'], (callmetadata: avSession.CallMetadata) => {
6. console.info(`on callMetadataChange state : ${callmetadata.name}`);
7. });
```

## off('callMetadataChange')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'callMetadataChange', callback?: Callback<CallMetadata>): void

取消设置通话元数据变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'callMetadataChange'。 |
| callback | Callback<[CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> | 否 | 回调函数，参数calldata是变化后的通话原数据。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('callMetadataChange');
```

## on('callStateChange')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'callStateChange', filter: Array<keyof AVCallState> | 'all', callback: Callback<AVCallState>): void

设置通话状态变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'callStateChange'：当通话状态变化时，触发该事件。 |
| filter | Array<keyof [AVCallState](arkts-apis-avsession-i.md#avcallstate11)> | 'all' | 是 | 'all' 表示关注通话状态所有字段变化；Array<keyof [AVCallState](arkts-apis-avsession-i.md#avcallstate11)> 表示关注Array中的字段变化。 |
| callback | Callback<[AVCallState](arkts-apis-avsession-i.md#avcallstate11)> | 是 | 回调函数，参数callstate是变化后的通话状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('callStateChange', 'all', (callstate: avSession.AVCallState) => {
2. console.info(`on callStateChange state : ${callstate.state}`);
3. });

5. avsessionController.on('callStateChange', ['state'], (callstate: avSession.AVCallState) => {
6. console.info(`on callStateChange state : ${callstate.state}`);
7. });
```

## off('callStateChange')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'callStateChange', callback?: Callback<AVCallState>): void

取消设置通话状态变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'callStateChange'。 |
| callback | Callback<[AVCallState](arkts-apis-avsession-i.md#avcallstate11)> | 否 | 回调函数，参数callstate是变化后的通话状态。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('callMetadataChange');
```

## on('sessionDestroy')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'sessionDestroy', callback: () => void)

会话销毁的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'sessionDestroy'：当检测到会话销毁时，触发该事件）。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('sessionDestroy', () => {
2. console.info('on sessionDestroy : SUCCESS ');
3. });
```

## off('sessionDestroy')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'sessionDestroy', callback?: () => void)

取消监听会话的销毁事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'sessionDestroy'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('sessionDestroy');
```

## on('activeStateChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'activeStateChange', callback: (isActive: boolean) => void)

会话的激活状态的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'activeStateChange'：当检测到会话的激活状态发生改变时，触发该事件。 |
| callback | (isActive: boolean) => void | 是 | 回调函数。参数isActive表示会话是否被激活。true表示被激活，false表示禁用。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('activeStateChange', (isActive: boolean) => {
2. console.info(`on activeStateChange : SUCCESS : isActive ${isActive}`);
3. });
```

## off('activeStateChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'activeStateChange', callback?: (isActive: boolean) => void)

取消监听会话激活状态变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'activeStateChange'。 |
| callback | (isActive: boolean) => void | 否 | 回调函数。参数isActive表示会话是否被激活。true表示被激活，false表示禁用。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('activeStateChange');
```

## on('validCommandChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'validCommandChange', callback: (commands: Array<AVControlCommandType>) => void)

会话支持的有效命令变化监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'validCommandChange'：当检测到会话的合法命令发生改变时，触发该事件。 |
| callback | (commands: Array<[AVControlCommandType](arkts-apis-avsession-t.md#avcontrolcommandtype10)>) => void | 是 | 回调函数。参数commands是有效命令的集合。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('validCommandChange', (validCommands: avSession.AVControlCommandType[]) => {
2. console.info(`validCommandChange : SUCCESS : size : ${validCommands.length}`);
3. console.info(`validCommandChange : SUCCESS : validCommands : ${validCommands.values()}`);
4. });
```

## off('validCommandChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'validCommandChange', callback?: (commands: Array<AVControlCommandType>) => void)

取消监听会话有效命令变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'validCommandChange'。 |
| callback | (commands: Array<[AVControlCommandType](arkts-apis-avsession-t.md#avcontrolcommandtype10)>) => void | 否 | 回调函数。参数commands是有效命令的集合。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('validCommandChange');
```

## on('outputDeviceChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'outputDeviceChange', callback: (state: ConnectionState, device: OutputDeviceInfo) => void): void

设置播放设备变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件为'outputDeviceChange'：当播放设备变化时，触发该事件）。 |
| callback | (state: [ConnectionState](arkts-apis-avsession-e.md#connectionstate10), device: [OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)) => void | 是 | 回调函数，参数device是设备相关信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('outputDeviceChange', (state: avSession.ConnectionState, device: avSession.OutputDeviceInfo) => {
2. console.info(`on outputDeviceChange state: ${state}, device : ${device}`);
3. });
```

## off('outputDeviceChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'outputDeviceChange', callback?: (state: ConnectionState, device: OutputDeviceInfo) => void): void

取消监听分布式设备变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'outputDeviceChange'。 |
| callback | (state: [ConnectionState](arkts-apis-avsession-e.md#connectionstate10), device: [OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)) => void | 否 | 回调函数，参数device是设备相关信息。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('outputDeviceChange');
```

## on('sessionEvent')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'sessionEvent', callback: (sessionEvent: string, args: {[key: string]: Object}) => void): void

媒体控制器设置会话自定义事件变化的监听器。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'sessionEvent'：当会话事件变化时，触发该事件。 |
| callback | (sessionEvent: string, args: {[key: string]: Object}) => void | 是 | 回调函数，sessionEvent为变化的会话事件名，args为事件的参数。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. if (controller !== undefined) {
16. (controller as avSession.AVSessionController).on('sessionEvent', (sessionEvent, args) => {
17. console.info(`OnSessionEvent, sessionEvent is ${sessionEvent}, args: ${JSON.stringify(args)}`);
18. });
19. }
```

## off('sessionEvent')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'sessionEvent', callback?: (sessionEvent: string, args: {[key: string]: Object}) => void): void

取消会话事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'sessionEvent'。 |
| callback | (sessionEvent: string, args: {[key: string]: Object}) => void | 否 | 回调函数，参数sessionEvent是变化的事件名，args为事件的参数。  该参数为可选参数，若不填写该参数，则认为取消所有对sessionEvent事件的监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('sessionEvent');
```

## on('queueItemsChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'queueItemsChange', callback: (items: Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>) => void): void

媒体控制器设置会话自定义播放列表变化的监听器。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'queueItemsChange'：当session修改播放列表时，触发该事件。 |
| callback | (items: Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>) => void | 是 | 回调函数，items为变化的播放列表。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('queueItemsChange', (items: avSession.AVQueueItem[]) => {
2. console.info(`OnQueueItemsChange, items length is ${items.length}`);
3. });
```

## off('queueItemsChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'queueItemsChange', callback?: (items: Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>) => void): void

取消播放列表变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'queueItemsChange'。 |
| callback | (items: Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)>) => void | 否 | 回调函数，参数items是变化的播放列表。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('queueItemsChange');
```

## on('queueTitleChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'queueTitleChange', callback: (title: string) => void): void

媒体控制器设置会话自定义播放列表的名称变化的监听器。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'queueTitleChange'：当session修改播放列表名称时，触发该事件。 |
| callback | (title: string) => void | 是 | 回调函数，title为变化的播放列表名称。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.on('queueTitleChange', (title: string) => {
2. console.info(`queueTitleChange, title is ${title}`);
3. });
```

## off('queueTitleChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'queueTitleChange', callback?: (title: string) => void): void

取消播放列表名称变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'queueTitleChange'。 |
| callback | (title: string) => void | 否 | 回调函数，参数items是变化的播放列表名称。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('queueTitleChange');
```

## on('extrasChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'extrasChange', callback: (extras: {[key: string]: Object}) => void): void

媒体控制器设置自定义媒体数据包事件变化的监听器。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'extrasChange'：当媒体提供方设置自定义媒体数据包时，触发该事件。 |
| callback | (extras: {[key: string]: Object}) => void | 是 | 回调函数，extras为媒体提供方新设置的自定义媒体数据包，该自定义媒体数据包与dispatchSessionEvent方法设置的数据包完全一致。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. if (controller !== undefined) {
16. (controller as avSession.AVSessionController).on('extrasChange', (extras) => {
17. console.info(`Caught extrasChange event,the new extra is: ${JSON.stringify(extras)}`);
18. });
19. }
```

## off('extrasChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'extrasChange', callback?: (extras: {[key: string]: Object}) => void): void

取消自定义媒体数据包变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'extrasChange'。 |
| callback | (extras: {[key: string]: Object}) => void | 否 | 注册监听事件时的回调函数。  该参数为可选参数，若不填写该参数，则认为取消会话所有与此事件相关的监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('extrasChange');
```

## on('customDataChange')20+

支持设备PhonePC/2in1TabletTV

on(type: 'customDataChange', callback: Callback<Record<string, Object>>): void

注册从远程设备发送的自定义数据的监听器。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'customDataChange'，当媒体提供方发送自定义数据时，触发该事件。 |
| callback | Callback<Record<string, Object>> | 是 | 回调函数，用于接收自定义数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception.You are advised to:1.Scheduled retry.2.Destroy the current session or session controller and re-create it. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. let tag: string = "createNewSession";
5. let sessionId: string = "";
6. let controller:avSession.AVSessionController | undefined = undefined;
7. avSession.createAVSession(context, tag, "audio").then(async (data:avSession.AVSession)=> {
8. currentAVSession = data;
9. sessionId = currentAVSession.sessionId;
10. controller = await currentAVSession.getController();
11. console.info(`CreateAVSession : SUCCESS :sessionId = ${sessionId}`);
12. }).catch((err: BusinessError) => {
13. console.error(`CreateAVSession BusinessError:code: ${err.code}, message: ${err.message}`)
14. });
15. if (controller !== undefined) {
16. (controller as avSession.AVSessionController).on('customDataChange', (callback) => {
17. console.info(`Caught customDataChange event,the new callback is: ${JSON.stringify(callback)}`);
18. });
19. }
```

## off('customDataChange')20+

支持设备PhonePC/2in1TabletTV

off(type: 'customDataChange', callback?: Callback<Record<string, Object>>): void

取消自定义数据监听。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持的事件是'customDataChange'。 |
| callback | Callback<Record<string, Object>> | 否 | 注册监听事件时的回调函数。该参数为可选参数，若不填写该参数，则认为取消会话所有与此事件相关的监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception.You are advised to:1.Scheduled retry.2.Destroy the current session or session controller and re-create it. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avsessionController.off('customDataChange');
```

## getAVPlaybackStateSync10+

支持设备PhonePC/2in1TabletTVWearable

getAVPlaybackStateSync(): AVPlaybackState;

使用同步方法获取当前会话的播放状态。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10) | 当前会话的播放状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let playbackState: avSession.AVPlaybackState = avsessionController.getAVPlaybackStateSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getAVPlaybackStateSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getAVMetadataSync10+

支持设备PhonePC/2in1TabletTVWearable

getAVMetadataSync(): AVMetadata

使用同步方法获取会话元数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AVMetadata](arkts-apis-avsession-i.md#avmetadata10) | 会话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let metaData: avSession.AVMetadata = avsessionController.getAVMetadataSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getAVMetadataSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getAVCallState11+

支持设备PhonePC/2in1TabletTVWearable

getAVCallState(): Promise<AVCallState>

获取通话状态数据。结果通过Promise异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVCallState](arkts-apis-avsession-i.md#avcallstate11)> | Promise对象，返回通话状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVCallState().then((callstate: avSession.AVCallState) => {
4. console.info(`getAVCallState : SUCCESS : state : ${callstate.state}`);
5. }).catch((err: BusinessError) => {
6. console.error(`getAVCallState BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getAVCallState11+

支持设备PhonePC/2in1TabletTVWearable

getAVCallState(callback: AsyncCallback<AVCallState>): void

获取通话状态数据。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[AVCallState](arkts-apis-avsession-i.md#avcallstate11)> | 是 | 回调函数，返回通话状态。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getAVCallState((err: BusinessError, callstate: avSession.AVCallState) => {
4. if (err) {
5. console.error(`getAVCallState BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`getAVCallState : SUCCESS : state : ${callstate.state}`);
8. }
9. });
```

## getCallMetadata11+

支持设备PhonePC/2in1TabletTVWearable

getCallMetadata(): Promise<CallMetadata>

获取通话会话的元数据。结果通过Promise异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> | Promise对象，返回会话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getCallMetadata().then((calldata: avSession.CallMetadata) => {
4. console.info(`getCallMetadata : SUCCESS : name : ${calldata.name}`);
5. }).catch((err: BusinessError) => {
6. console.error(`getCallMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## getCallMetadata11+

支持设备PhonePC/2in1TabletTVWearable

getCallMetadata(callback: AsyncCallback<CallMetadata>): void

获取通话会话的元数据。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[CallMetadata](arkts-apis-avsession-i.md#callmetadata11)> | 是 | 回调函数，返回会话元数据。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avsessionController.getCallMetadata((err: BusinessError, calldata: avSession.CallMetadata) => {
4. if (err) {
5. console.error(`getCallMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`getCallMetadata : SUCCESS : name : ${calldata.name}`);
8. }
9. });
```

## getAVQueueTitleSync10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueTitleSync(): string

使用同步方法获取当前会话播放列表的名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 当前会话播放列表名称。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let currentQueueTitle: string = avsessionController.getAVQueueTitleSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getAVQueueTitleSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getAVQueueItemsSync10+

支持设备PhonePC/2in1TabletTVWearable

getAVQueueItemsSync(): Array<AVQueueItem>

使用同步方法获取当前会话播放列表相关信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)> | 当前会话播放列表队列。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let currentQueueItems: Array<avSession.AVQueueItem> = avsessionController.getAVQueueItemsSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getAVQueueItemsSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getOutputDeviceSync10+

支持设备PhonePC/2in1TabletTVWearable

getOutputDeviceSync(): OutputDeviceInfo

使用同步方法获取当前输出设备信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10) | 当前输出设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let currentOutputDevice: avSession.OutputDeviceInfo = avsessionController.getOutputDeviceSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getOutputDeviceSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## isActiveSync10+

支持设备PhonePC/2in1TabletTVWearable

isActiveSync(): boolean

使用同步方法判断会话是否被激活。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 会话是否为激活状态，true表示被激活，false表示禁用。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let isActive: boolean = avsessionController.isActiveSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`isActiveSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getValidCommandsSync10+

支持设备PhonePC/2in1TabletTVWearable

getValidCommandsSync(): Array<AVControlCommandType>

使用同步方法获取会话支持的有效命令。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[AVControlCommandType](arkts-apis-avsession-t.md#avcontrolcommandtype10)> | 会话支持的有效命令的集合。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |
| 6600103 | The session controller does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let validCommands: Array<avSession.AVControlCommandType> = avsessionController.getValidCommandsSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getValidCommandsSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```
