---
title: Interface (AVSession)-@ohos.multimedia.avsession (媒体会话管理)-ArkTS API-AVSession
  Kit（音视频播控服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession
generated: '2025-10-18 12:53:05'
---

说明

- 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 10开始支持。

调用[avSession.createAVSession](arkts-apis-avsession-f.md#avsessioncreateavsession10)后，返回会话的实例，可以获得会话ID，完成设置元数据，播放状态信息等操作。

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
| sessionId10+ | string | 是 | 否 | AVSession对象唯一的会话标识。 |
| sessionType10+ | [AVSessionType](arkts-apis-avsession-t.md#avsessiontype10) | 是 | 否 | AVSession会话类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let sessionId: string = currentAVSession.sessionId;
2. let sessionType: avSession.AVSessionType = currentAVSession.sessionType;
```

## setAVMetadata10+

支持设备PhonePC/2in1TabletTVWearable

setAVMetadata(data: AVMetadata): Promise<void>

设置会话元数据。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | [AVMetadata](arkts-apis-avsession-i.md#avmetadata10) | 是 | 会话元数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当元数据设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let metadata: avSession.AVMetadata = {
4. assetId: "121278",
5. title: "lose yourself",
6. artist: "Eminem",
7. author: "ST",
8. album: "Slim shady",
9. writer: "ST",
10. composer: "ST",
11. duration: 2222,
12. mediaImage: "https://www.example.com/example.jpg",
13. subtitle: "8 Mile",
14. description: "Rap",
15. // LRC中有两类元素：一种是时间标签+歌词，一种是ID标签。
16. // 例如：[00:25.44]xxx\r\n[00:26.44]xxx\r\n
17. lyric: "lrc格式歌词内容",
18. // singleLyricText字段存储单条歌词文本，不包含时间戳。
19. // 例如："单条歌词内容"。
20. singleLyricText: "单条歌词内容",
21. previousAssetId: "121277",
22. nextAssetId: "121279"
23. };
24. currentAVSession.setAVMetadata(metadata).then(() => {
25. console.info('SetAVMetadata successfully');
26. }).catch((err: BusinessError) => {
27. console.error(`SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
28. });
```

## setAVMetadata10+

支持设备PhonePC/2in1TabletTVWearable

setAVMetadata(data: AVMetadata, callback: AsyncCallback<void>): void

设置会话元数据。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | [AVMetadata](arkts-apis-avsession-i.md#avmetadata10) | 是 | 会话元数据。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当元数据设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let metadata: avSession.AVMetadata = {
4. assetId: "121278",
5. title: "lose yourself",
6. artist: "Eminem",
7. author: "ST",
8. album: "Slim shady",
9. writer: "ST",
10. composer: "ST",
11. duration: 2222,
12. mediaImage: "https://www.example.com/example.jpg",
13. subtitle: "8 Mile",
14. description: "Rap",
15. // LRC中有两类元素：一种是时间标签+歌词，一种是ID标签。
16. // 例如：[00:25.44]xxx\r\n[00:26.44]xxx\r\n
17. lyric: "lrc格式歌词内容",
18. // singleLyricText字段存储单条歌词文本，不包含时间戳。
19. // 例如："单条歌词内容"。
20. singleLyricText: "单条歌词内容",
21. previousAssetId: "121277",
22. nextAssetId: "121279"
23. };
24. currentAVSession.setAVMetadata(metadata, (err: BusinessError) => {
25. if (err) {
26. console.error(`SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
27. } else {
28. console.info('SetAVMetadata successfully');
29. }
30. });
```

## setCallMetadata11+

支持设备PhonePC/2in1TabletTVWearable

setCallMetadata(data: CallMetadata): Promise<void>

设置通话会话元数据。结果通过Promise异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | [CallMetadata](arkts-apis-avsession-i.md#callmetadata11) | 是 | 通话会话元数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当通话元数据设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { resourceManager } from '@kit.LocalizationKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. async function setCallMetadata() {
6. try {
7. let value = await resourceManager.getSysResourceManager().getRawFileContent('IMAGE_URI');
8. let imageSource = await image.createImageSource(value.buffer);
9. let imagePixel = await imageSource.createPixelMap({desiredSize:{width: 150, height: 150}});
10. let calldata: avSession.CallMetadata = {
11. name: "xiaoming",
12. phoneNumber: "111xxxxxxxx",
13. avatar: imagePixel
14. };
15. currentAVSession.setCallMetadata(calldata).then(() => {
16. console.info('setCallMetadata successfully');
17. }).catch((err: BusinessError) => {
18. console.error(`setCallMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
19. });
20. } catch (err) {
21. if (err) {
22. console.error(`setCallMetadata Error: code: ${err.code}, message: ${err.message}`);
23. }
24. }
25. }
```

## setCallMetadata11+

支持设备PhonePC/2in1TabletTVWearable

setCallMetadata(data: CallMetadata, callback: AsyncCallback<void>): void

设置通话会话元数据。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | [CallMetadata](arkts-apis-avsession-i.md#callmetadata11) | 是 | 通话会话元数据。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当通话元数据设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { resourceManager } from '@kit.LocalizationKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. async function setCallMetadata() {
6. try {
7. let value = await resourceManager.getSysResourceManager().getRawFileContent('IMAGE_URI');
8. let imageSource = await image.createImageSource(value.buffer);
9. let imagePixel = await imageSource.createPixelMap({desiredSize:{width: 150, height: 150}});
10. let calldata: avSession.CallMetadata = {
11. name: "xiaoming",
12. phoneNumber: "111xxxxxxxx",
13. avatar: imagePixel
14. };
15. currentAVSession.setCallMetadata(calldata, (err: BusinessError) => {
16. if (err) {
17. console.error(`setCallMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
18. } else {
19. console.info('setCallMetadata successfully');
20. }
21. });
22. } catch (err) {
23. if (err) {
24. console.error(`setCallMetadata Error: code: ${err.code}, message: ${err.message}`);
25. }
26. }
27. }
```

## setAVCallState11+

支持设备PhonePC/2in1TabletTVWearable

setAVCallState(state: AVCallState): Promise<void>

设置通话状态。结果通过Promise异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [AVCallState](arkts-apis-avsession-i.md#avcallstate11) | 是 | 通话状态。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当通话元数据设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let calldata: avSession.AVCallState = {
4. state: avSession.CallState.CALL_STATE_ACTIVE,
5. muted: false
6. };
7. currentAVSession.setAVCallState(calldata).then(() => {
8. console.info('setAVCallState successfully');
9. }).catch((err: BusinessError) => {
10. console.error(`setAVCallState BusinessError: code: ${err.code}, message: ${err.message}`);
11. });
```

## setAVCallState11+

支持设备PhonePC/2in1TabletTVWearable

setAVCallState(state: AVCallState, callback: AsyncCallback<void>): void

设置通话状态。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [AVCallState](arkts-apis-avsession-i.md#avcallstate11) | 是 | 通话状态。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当通话元数据设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avcalldata: avSession.AVCallState = {
4. state: avSession.CallState.CALL_STATE_ACTIVE,
5. muted: false
6. };
7. currentAVSession.setAVCallState(avcalldata, (err: BusinessError) => {
8. if (err) {
9. console.error(`setAVCallState BusinessError: code: ${err.code}, message: ${err.message}`);
10. } else {
11. console.info('setAVCallState successfully');
12. }
13. });
```

## setAVPlaybackState10+

支持设备PhonePC/2in1TabletTVWearable

setAVPlaybackState(state: AVPlaybackState): Promise<void>

设置会话播放状态。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10) | 是 | 会话播放状态，包括状态、倍数、循环模式等信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当播放状态设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let playbackState: avSession.AVPlaybackState = {
4. state:avSession.PlaybackState.PLAYBACK_STATE_PLAY,
5. speed: 1.0,
6. position:{elapsedTime:10, updateTime:(new Date()).getTime()},
7. bufferedTime:1000,
8. loopMode:avSession.LoopMode.LOOP_MODE_SINGLE,
9. isFavorite:true
10. };
11. currentAVSession.setAVPlaybackState(playbackState).then(() => {
12. console.info('SetAVPlaybackState successfully');
13. }).catch((err: BusinessError) => {
14. console.error(`SetAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}`);
15. });
```

## setAVPlaybackState10+

支持设备PhonePC/2in1TabletTVWearable

setAVPlaybackState(state: AVPlaybackState, callback: AsyncCallback<void>): void

设置会话播放状态。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [AVPlaybackState](arkts-apis-avsession-i.md#avplaybackstate10) | 是 | 会话播放状态，包括状态、倍数、循环模式等信息。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当播放状态设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let PlaybackState: avSession.AVPlaybackState = {
4. state:avSession.PlaybackState.PLAYBACK_STATE_PLAY,
5. speed: 1.0,
6. position:{elapsedTime:10, updateTime:(new Date()).getTime()},
7. bufferedTime:1000,
8. loopMode:avSession.LoopMode.LOOP_MODE_SINGLE,
9. isFavorite:true
10. };
11. currentAVSession.setAVPlaybackState(PlaybackState, (err: BusinessError) => {
12. if (err) {
13. console.error(`SetAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}`);
14. } else {
15. console.info('SetAVPlaybackState successfully');
16. }
17. });
```

## setLaunchAbility10+

支持设备PhonePC/2in1TabletTVWearable

setLaunchAbility(ability: WantAgent): Promise<void>

设置一个WantAgent用于拉起会话的Ability。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ability | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 应用的相关属性信息，如bundleName，abilityName，deviceId等。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当Ability设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { wantAgent } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // WantAgentInfo对象。
5. let wantAgentInfo: wantAgent.WantAgentInfo = {
6. wants: [
7. {
8. deviceId: "deviceId",
9. bundleName: "com.example.myapplication",
10. abilityName: "EntryAbility",
11. action: "action1",
12. entities: ["entity1"],
13. type: "MIMETYPE",
14. uri: "key = {true,true,false}",
15. parameters:
16. {
17. mykey0: 2222,
18. mykey1: [1, 2, 3],
19. mykey2: "[1, 2, 3]",
20. mykey3: "ssssssssssssssssssssssssss",
21. mykey4: [false, true, false],
22. mykey5: ["qqqqq", "wwwwww", "aaaaaaaaaaaaaaaaa"],
23. mykey6: true
24. }
25. }
26. ],
27. operationType: wantAgent.OperationType.START_ABILITIES,
28. requestCode: 0,
29. wantAgentFlags:[wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
30. }

32. wantAgent.getWantAgent(wantAgentInfo).then((agent) => {
33. currentAVSession.setLaunchAbility(agent).then(() => {
34. console.info('SetLaunchAbility successfully');
35. }).catch((err: BusinessError) => {
36. console.error(`SetLaunchAbility BusinessError: code: ${err.code}, message: ${err.message}`);
37. });
38. });
```

## setLaunchAbility10+

支持设备PhonePC/2in1TabletTVWearable

setLaunchAbility(ability: WantAgent, callback: AsyncCallback<void>): void

设置一个WantAgent用于拉起会话的Ability。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ability | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 应用的相关属性信息，如bundleName，abilityName，deviceId等。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当Ability设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { wantAgent } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // WantAgentInfo对象。
5. let wantAgentInfo: wantAgent.WantAgentInfo = {
6. wants: [
7. {
8. deviceId: "deviceId",
9. bundleName: "com.example.myapplication",
10. abilityName: "EntryAbility",
11. action: "action1",
12. entities: ["entity1"],
13. type: "MIMETYPE",
14. uri: "key = {true,true,false}",
15. parameters:
16. {
17. mykey0: 2222,
18. mykey1: [1, 2, 3],
19. mykey2: "[1, 2, 3]",
20. mykey3: "ssssssssssssssssssssssssss",
21. mykey4: [false, true, false],
22. mykey5: ["qqqqq", "wwwwww", "aaaaaaaaaaaaaaaaa"],
23. mykey6: true
24. }
25. }
26. ],
27. operationType: wantAgent.OperationType.START_ABILITIES,
28. requestCode: 0,
29. wantAgentFlags:[wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
30. }

32. wantAgent.getWantAgent(wantAgentInfo).then((agent) => {
33. currentAVSession.setLaunchAbility(agent, (err: BusinessError) => {
34. if (err) {
35. console.error(`SetLaunchAbility BusinessError: code: ${err.code}, message: ${err.message}`);
36. } else {
37. console.info('SetLaunchAbility successfully');
38. }
39. });
40. });
```

## dispatchSessionEvent10+

支持设备PhonePC/2in1TabletTVWearable

dispatchSessionEvent(event: string, args: {[key: string]: Object}): Promise<void>

媒体提供方设置一个会话内自定义事件，包括事件名和键值对形式的事件内容，结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | string | 是 | 需要设置的会话事件的名称。 |
| args | {[key: string]: Object} | 是 | 需要传递的会话事件内容。 |

说明

参数args支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当事件设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. let eventName = "dynamic_lyric";
22. if (currentAVSession !== undefined) {
23. (currentAVSession as avSession.AVSession).dispatchSessionEvent(eventName, {lyric : "This is lyric"}).then(() => {
24. console.info('dispatchSessionEvent successfully');
25. }).catch((err: BusinessError) => {
26. console.error(`dispatchSessionEvent BusinessError: code: ${err.code}, message: ${err.message}`);
27. })
28. }
29. }
30. });
31. })
32. }
33. .width('100%')
34. .height('100%')
35. }
36. }
```

## dispatchSessionEvent10+

支持设备PhonePC/2in1TabletTVWearable

dispatchSessionEvent(event: string, args: {[key: string]: Object}, callback: AsyncCallback<void>): void

媒体提供方设置一个会话内自定义事件，包括事件名和键值对形式的事件内容，结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | string | 是 | 需要设置的会话事件的名称。 |
| args | {[key: string]: Object} | 是 | 需要传递的会话事件内容。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当会话事件设置成功，err为undefined，否则返回错误对象。 |

说明

参数args支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. let eventName: string = "dynamic_lyric";
22. if (currentAVSession !== undefined) {
23. (currentAVSession as avSession.AVSession).dispatchSessionEvent(eventName, {lyric : "This is lyric"}, (err: BusinessError) => {
24. if (err) {
25. console.error(`dispatchSessionEvent BusinessError: code: ${err.code}, message: ${err.message}`);
26. }
27. })
28. }
29. }
30. });
31. })
32. }
33. .width('100%')
34. .height('100%')
35. }
36. }
```

## setAVQueueItems10+

支持设备PhonePC/2in1TabletTVWearable

setAVQueueItems(items: Array<AVQueueItem>): Promise<void>

设置媒体播放列表。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| items | Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)> | 是 | 播放列表单项的队列，用以表示播放列表。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当播放列表设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { resourceManager } from '@kit.LocalizationKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. async function setAVQueueItems() {
6. try {
7. let value = await resourceManager.getSysResourceManager().getRawFileContent('IMAGE_URI');
8. let imageSource = await image.createImageSource(value.buffer);
9. let imagePixel = await imageSource.createPixelMap({desiredSize:{width: 150, height: 150}});
10. let queueItemDescription_1: avSession.AVMediaDescription = {
11. assetId: '001',
12. title: 'music_name',
13. subtitle: 'music_sub_name',
14. description: 'music_description',
15. mediaImage : imagePixel,
16. extras: {extras:'any'}
17. };
18. let queueItem_1: avSession.AVQueueItem = {
19. itemId: 1,
20. description: queueItemDescription_1
21. };
22. let queueItemDescription_2: avSession.AVMediaDescription = {
23. assetId: '002',
24. title: 'music_name',
25. subtitle: 'music_sub_name',
26. description: 'music_description',
27. mediaImage: imagePixel,
28. extras: {extras:'any'}
29. };
30. let queueItem_2: avSession.AVQueueItem = {
31. itemId: 2,
32. description: queueItemDescription_2
33. };
34. let queueItemsArray: avSession.AVQueueItem[] = [queueItem_1, queueItem_2];
35. currentAVSession.setAVQueueItems(queueItemsArray).then(() => {
36. console.info('SetAVQueueItems successfully');
37. }).catch((err: BusinessError) => {
38. console.error(`SetAVQueueItems BusinessError: code: ${err.code}, message: ${err.message}`);
39. });
40. } catch (err) {
41. if (err) {
42. console.error(`ImageSource or PixelMap create Error: code: ${err.code}, message: ${err.message}`);
43. }
44. }
45. }
```

## setAVQueueItems10+

支持设备PhonePC/2in1TabletTVWearable

setAVQueueItems(items: Array<AVQueueItem>, callback: AsyncCallback<void>): void

设置媒体播放列表。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| items | Array<[AVQueueItem](arkts-apis-avsession-i.md#avqueueitem10)> | 是 | 播放列表单项的队列，用以表示播放列表。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当播放状态设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { resourceManager } from '@kit.LocalizationKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. async function setAVQueueItems() {
6. try {
7. let value = await resourceManager.getSysResourceManager().getRawFileContent('IMAGE_URI');
8. let imageSource = await image.createImageSource(value.buffer);
9. let imagePixel = await imageSource.createPixelMap({desiredSize:{width: 150, height: 150}});
10. let queueItemDescription_1: avSession.AVMediaDescription = {
11. assetId: '001',
12. title: 'music_name',
13. subtitle: 'music_sub_name',
14. description: 'music_description',
15. mediaImage : imagePixel,
16. extras: {extras:'any'}
17. };
18. let queueItem_1: avSession.AVQueueItem = {
19. itemId: 1,
20. description: queueItemDescription_1
21. };
22. let queueItemDescription_2: avSession.AVMediaDescription = {
23. assetId: '002',
24. title: 'music_name',
25. subtitle: 'music_sub_name',
26. description: 'music_description',
27. mediaImage: imagePixel,
28. extras: {extras:'any'}
29. };
30. let queueItem_2: avSession.AVQueueItem = {
31. itemId: 2,
32. description: queueItemDescription_2
33. };
34. let queueItemsArray: avSession.AVQueueItem[] = [queueItem_1, queueItem_2];
35. currentAVSession.setAVQueueItems(queueItemsArray, (err: BusinessError) => {
36. if (err) {
37. console.error(`SetAVQueueItems BusinessError: code: ${err.code}, message: ${err.message}`);
38. } else {
39. console.info('SetAVQueueItems successfully');
40. }
41. });
42. } catch (err) {
43. if (err) {
44. console.error(`ImageSource or PixelMap create Error: code: ${err.code}, message: ${err.message}`);
45. }
46. }
47. }
```

## setAVQueueTitle10+

支持设备PhonePC/2in1TabletTVWearable

setAVQueueTitle(title: string): Promise<void>

设置媒体播放列表名称。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| title | string | 是 | 播放列表的名称。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当播放列表设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let queueTitle = 'QUEUE_TITLE';
4. currentAVSession.setAVQueueTitle(queueTitle).then(() => {
5. console.info('SetAVQueueTitle successfully');
6. }).catch((err: BusinessError) => {
7. console.error(`SetAVQueueTitle BusinessError: code: ${err.code}, message: ${err.message}`);
8. });
```

## setAVQueueTitle10+

支持设备PhonePC/2in1TabletTVWearable

setAVQueueTitle(title: string, callback: AsyncCallback<void>): void

设置媒体播放列表名称。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| title | string | 是 | 播放列表名称字段。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当播放状态设置成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let queueTitle = 'QUEUE_TITLE';
4. currentAVSession.setAVQueueTitle(queueTitle, (err: BusinessError) => {
5. if (err) {
6. console.error(`SetAVQueueTitle BusinessError: code: ${err.code}, message: ${err.message}`);
7. } else {
8. console.info('SetAVQueueTitle successfully');
9. }
10. });
```

## setExtras10+

支持设备PhonePC/2in1TabletTVWearable

setExtras(extras: {[key: string]: Object}): Promise<void>

媒体提供方设置键值对形式的自定义媒体数据包，结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| extras | {[key: string]: Object} | 是 | 需要传递的自定义媒体数据包键值对。 |

说明

参数extras支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当自定义媒体数据包设置成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(() => {
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. if (currentAVSession !== undefined) {
22. (currentAVSession as avSession.AVSession).setExtras({extras : "This is custom media packet"}).then(() => {
23. console.info('setExtras successfully');
24. }).catch((err: BusinessError) => {
25. console.error(`setExtras BusinessError: code: ${err.code}, message: ${err.message}`);
26. })
27. }
28. }
29. });
30. })
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
```

## setExtras10+

支持设备PhonePC/2in1TabletTVWearable

setExtras(extras: {[key: string]: Object}, callback: AsyncCallback<void>): void

媒体提供方设置键值对形式的自定义媒体数据包，结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| extras | {[key: string]: Object} | 是 | 需要传递的自定义媒体数据包键值对。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当自定义媒体数据包设置成功，err为undefined，否则返回错误对象。 |

说明

参数extras支持的数据类型有：字符串、数字、布尔、对象、数组和文件描述符等，详细介绍请参见[@ohos.app.ability.Want(Want)](js-apis-app-ability-want.md)。

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. if (currentAVSession !== undefined) {
22. (currentAVSession as avSession.AVSession).setExtras({extras : "This is custom media packet"}, (err: BusinessError) => {
23. if (err) {
24. console.error(`setExtras BusinessError: code: ${err.code}, message: ${err.message}`);
25. }
26. })
27. }
28. }
29. });
30. })
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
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

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. }
22. });
23. if (currentAVSession !== undefined) {
24. (currentAVSession as avSession.AVSession).sendCustomData({customData : "This is custom data"}).then(() => {
25. console.info('sendCustomData successfully');
26. }).catch((err: BusinessError) => {
27. console.error(`sendCustomData BusinessError: code: ${err.code}, message: ${err.message}`);
28. })
29. }
30. })
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
```

## getController10+

支持设备PhonePC/2in1TabletTVWearable

getController(): Promise<AVSessionController>

获取本会话对应的控制器。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVSessionController](arkts-apis-avsession-avsessioncontroller.md)> | Promise对象。返回会话控制器。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';

4. @Entry
5. @Component
6. struct Index {
7. @State message: string = 'hello world';
8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(async ()=>{
12. try {
13. let context: Context = this.getUIContext().getHostContext() as Context;
14. let currentAVSession: avSession.AVSession = await avSession.createAVSession(context, 'SESSION_NAME', 'audio');
15. let avSessionController: avSession.AVSessionController;
16. currentAVSession.getController().then((avController: avSession.AVSessionController) => {
17. avSessionController = avController;
18. console.info(`GetController : SUCCESS : sessionid : ${avSessionController.sessionId}`);
19. }).catch((err: BusinessError) => {
20. console.error(`GetController BusinessError: code: ${err.code}, message: ${err.message}`);
21. });
22. } catch (err) {
23. if (err) {
24. console.error(`AVSession create Error: ${JSON.stringify(err)}`);
25. }
26. }
27. })
28. }
29. .width('100%')
30. .height('100%')
31. }
32. }
```

## getController10+

支持设备PhonePC/2in1TabletTVWearable

getController(callback: AsyncCallback<AVSessionController>): void

获取本会话相应的控制器。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[AVSessionController](arkts-apis-avsession-avsessioncontroller.md)> | 是 | 回调函数。返回会话控制器。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { avSession } from '@kit.AVSessionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. @Entry
5. @Component
6. struct Index {
7. @State message: string = 'hello world';

9. build() {
10. Column() {
11. Text(this.message)
12. .onClick(async () => {
13. try {
14. let context: Context = this.getUIContext().getHostContext() as Context;
15. let currentAVSession: avSession.AVSession = await avSession.createAVSession(context, 'SESSION_NAME', 'audio');
16. let avsessionController: avSession.AVSessionController;
17. currentAVSession.getController((err: BusinessError, avcontroller: avSession.AVSessionController) => {
18. if (err) {
19. console.error(`GetController BusinessError: code: ${err.code}, message: ${err.message}`);
20. } else {
21. avsessionController = avcontroller;
22. console.info(`GetController : SUCCESS : sessionid : ${avsessionController.sessionId}`);
23. }
24. });
25. } catch (err) {
26. if (err) {
27. console.error(`AVSession create Error: code: ${err.code}, message: ${err.message}`);
28. }
29. }
30. })
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
```

## getAVCastController10+

支持设备PhonePC/2in1TabletTV

getAVCastController(): Promise<AVCastController>

设备建立连接后，获取投播控制器。结果通过Promise异步回调方式返回。如果 avsession 未处于投播状态，则控制器将返回 null。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVCastController](arkts-apis-avsession-avcastcontroller.md)> | Promise对象。返回投播控制器实例。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600102 | The session does not exist. |
| 6600109 | The remote connection is not established. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let aVCastController: avSession.AVCastController;
4. currentAVSession.getAVCastController().then((avcontroller: avSession.AVCastController) => {
5. aVCastController = avcontroller;
6. console.info('getAVCastController : SUCCESS');
7. }).catch((err: BusinessError) => {
8. console.error(`getAVCastController BusinessError: code: ${err.code}, message: ${err.message}`);
9. });
```

## getAVCastController10+

支持设备PhonePC/2in1TabletTV

getAVCastController(callback: AsyncCallback<AVCastController>): void

设备建立连接后，获取投播控制器。结果通过callback异步回调方式返回。如果 avsession 未处于投播状态，则控制器将返回 null。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[AVCastController](arkts-apis-avsession-avcastcontroller.md)> | 是 | 回调函数，返回投播控制器实例。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600102 | The session does not exist. |
| 6600109 | The remote connection is not established. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let aVCastController: avSession.AVCastController;
4. currentAVSession.getAVCastController((err: BusinessError, avcontroller: avSession.AVCastController) => {
5. if (err) {
6. console.error(`getAVCastController BusinessError: code: ${err.code}, message: ${err.message}`);
7. } else {
8. aVCastController = avcontroller;
9. console.info('getAVCastController : SUCCESS');
10. }
11. });
```

## getOutputDevice10+

支持设备PhonePC/2in1TabletTVWearable

getOutputDevice(): Promise<OutputDeviceInfo>

通过会话获取播放设备信息。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)> | Promise对象。返回播放设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.getOutputDevice().then((outputDeviceInfo: avSession.OutputDeviceInfo) => {
4. console.info(`GetOutputDevice : SUCCESS : devices length : ${outputDeviceInfo.devices.length}`);
5. }).catch((err: BusinessError) => {
6. console.error(`GetOutputDevice BusinessError: code: ${err.code}, message: ${err.message}`);
7. })
```

## getOutputDevice10+

支持设备PhonePC/2in1TabletTVWearable

getOutputDevice(callback: AsyncCallback<OutputDeviceInfo>): void

通过会话获取播放设备相关信息。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)> | 是 | 回调函数，返回播放设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.getOutputDevice((err: BusinessError, outputDeviceInfo: avSession.OutputDeviceInfo) => {
4. if (err) {
5. console.error(`GetOutputDevice BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info(`GetOutputDevice : SUCCESS : devices length : ${outputDeviceInfo.devices.length}`);
8. }
9. });
```

## activate10+

支持设备PhonePC/2in1TabletTVWearable

activate(): Promise<void>

激活会话，激活后可正常使用会话。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当会话激活成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.activate().then(() => {
4. console.info('Activate : SUCCESS ');
5. }).catch((err: BusinessError) => {
6. console.error(`Activate BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## activate10+

支持设备PhonePC/2in1TabletTVWearable

activate(callback: AsyncCallback<void>): void

激活会话，激活后可正常使用会话。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当会话激活成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.activate((err: BusinessError) => {
4. if (err) {
5. console.error(`Activate BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('Activate : SUCCESS ');
8. }
9. });
```

## deactivate10+

支持设备PhonePC/2in1TabletTVWearable

deactivate(): Promise<void>

禁用当前会话的功能，可通过[activate](arkts-apis-avsession-avsession.md#activate10)恢复。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当禁用会话成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.deactivate().then(() => {
4. console.info('Deactivate : SUCCESS ');
5. }).catch((err: BusinessError) => {
6. console.error(`Deactivate BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## deactivate10+

支持设备PhonePC/2in1TabletTVWearable

deactivate(callback: AsyncCallback<void>): void

禁用当前会话。结果通过callback异步回调方式返回。

禁用当前会话的功能，可通过[activate](arkts-apis-avsession-avsession.md#activate10)恢复。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当禁用会话成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.deactivate((err: BusinessError) => {
4. if (err) {
5. console.error(`Deactivate BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('Deactivate : SUCCESS ');
8. }
9. });
```

## destroy10+

支持设备PhonePC/2in1TabletTVWearable

destroy(): Promise<void>

销毁当前会话，使当前会话完全失效。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当会话销毁成功，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.destroy().then(() => {
4. console.info('Destroy : SUCCESS ');
5. }).catch((err: BusinessError) => {
6. console.error(`Destroy BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
```

## destroy10+

支持设备PhonePC/2in1TabletTVWearable

destroy(callback: AsyncCallback<void>): void

销毁当前会话，使当前会话完全失效。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当会话销毁成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.destroy((err: BusinessError) => {
4. if (err) {
5. console.error(`Destroy BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('Destroy : SUCCESS ');
8. }
9. });
```

## on('play')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'play', callback: () => void): void

设置播放命令监听事件。注册该监听，说明应用支持播放指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为'play'，当播放命令被发送到会话时，触发该事件回调。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('play', () => {
2. console.info('on play entry');
3. });
```

## on('pause')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'pause', callback: () => void): void

设置暂停命令监听事件。注册该监听，说明应用支持暂停指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为'pause'，当暂停命令被发送到会话时，触发该事件回调。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('pause', () => {
2. console.info('on pause entry');
3. });
```

## on('stop')10+

支持设备PhonePC/2in1TabletTVWearable

on(type:'stop', callback: () => void): void

设置停止命令监听事件。注册该监听，说明应用支持停止指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'stop'，当停止命令被发送到会话时，触发该事件回调。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('stop', () => {
2. console.info('on stop entry');
3. });
```

## on('playNext')10+

支持设备PhonePC/2in1TabletTVWearable

on(type:'playNext', callback: () => void): void

设置播放下一首命令监听事件。注册该监听，说明应用支持下一首指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'playNext'，当播放下一首命令被发送到会话时，触发该事件回调。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('playNext', () => {
2. console.info('on playNext entry');
3. });
```

## on('playPrevious')10+

支持设备PhonePC/2in1TabletTVWearable

on(type:'playPrevious', callback: () => void): void

设置播放上一首命令监听事件。注册该监听，说明应用支持上一首指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'playPrevious'，当播放上一首命令被发送到会话时，触发该事件回调。 |
| callback | () => void | 是 | 回调函数。当监听事件注册成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('playPrevious', () => {
2. console.info('on playPrevious entry');
3. });
```

## on('fastForward')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'fastForward', callback: (time?: number) => void): void

设置快进命令监听事件。注册该监听，说明应用支持快进指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是 'fastForward'，当快进命令被发送到会话时，触发该事件回调。 |
| callback | (time?: number) => void | 是 | 回调函数。参数time是时间节点，单位为秒。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('fastForward', (time?: number) => {
2. console.info('on fastForward entry');
3. });
```

## on('rewind')10+

支持设备PhonePC/2in1TabletTVWearable

on(type:'rewind', callback: (time?: number) => void): void

设置快退命令监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'rewind'，当快退命令被发送到会话时，触发该事件回调。 |
| callback | (time?: number) => void | 是 | 回调函数。参数time是时间节点，单位为秒。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('rewind', (time?: number) => {
2. console.info('on rewind entry');
3. });
```

## on('playWithAssetId')20+

支持设备PhonePC/2in1TabletTVWearable

on(type:'playWithAssetId', callback: Callback<string>): void

设置指定资源id进行播放的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'playWithAssetId'，当指定资源id进行播放时，触发该事件回调。 |
| callback | Callback<string> | 是 | 回调函数。参数assetId是媒体id。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let playWithAssetIdCallback = (assetId: string) => {
2. console.info(`on playWithAssetId entry,  assetId = ${assetId}`);
3. }
4. currentAVSession.on('playWithAssetId', playWithAssetIdCallback);
```

## off('playWithAssetId')20+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playWithAssetId', callback?: Callback<string>): void

取消指定资源id进行播放的事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'playWithAssetId'。 |
| callback | Callback<string> | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。参数assetId是媒体id。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('playWithAssetId');
```

## on('seek')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'seek', callback: (time: number) => void): void

设置跳转节点监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'seek'：当跳转节点命令被发送到会话时，触发该事件。 |
| callback | (time: number) => void | 是 | 回调函数。参数time是时间节点，单位为毫秒。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('seek', (time: number) => {
2. console.info(`on seek entry time : ${time}`);
3. });
```

## on('setSpeed')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'setSpeed', callback: (speed: number) => void): void

设置播放速率的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'setSpeed'：当设置播放速率的命令被发送到会话时，触发该事件。 |
| callback | (speed: number) => void | 是 | 回调函数。参数speed是播放倍速。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('setSpeed', (speed: number) => {
2. console.info(`on setSpeed speed : ${speed}`);
3. });
```

## on('setLoopMode')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'setLoopMode', callback: (mode: LoopMode) => void): void

设置循环模式的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'setLoopMode'：当设置循环模式的命令被发送到会话时，触发该事件。 |
| callback | (mode: [LoopMode](arkts-apis-avsession-e.md#loopmode10)) => void | 是 | 回调函数。参数mode是循环模式。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('setLoopMode', (mode: avSession.LoopMode) => {
2. console.info(`on setLoopMode mode : ${mode}`);
3. });
```

## on('setTargetLoopMode')18+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'setTargetLoopMode', callback: Callback<LoopMode>): void

设置目标循环模式的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'setTargetLoopMode'。  - 'setTargetLoopMode'：当设置目标循环模式的命令被发送到会话时，触发该事件。 |
| callback | Callback<[LoopMode](arkts-apis-avsession-e.md#loopmode10)> | 是 | 回调函数。参数表示目标循环模式。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('setTargetLoopMode', (mode: avSession.LoopMode) => {
2. console.info(`on setTargetLoopMode mode : ${mode}`);
3. });
```

## on('toggleFavorite')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'toggleFavorite', callback: (assetId: string) => void): void

设置是否收藏的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'toggleFavorite'：当是否收藏的命令被发送到会话时，触发该事件。 |
| callback | (assetId: string) => void | 是 | 回调函数。参数assetId是媒体ID。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('toggleFavorite', (assetId: string) => {
2. console.info(`on toggleFavorite mode : ${assetId}`);
3. });
```

## on('skipToQueueItem')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'skipToQueueItem', callback: (itemId: number) => void): void

设置播放列表其中某项被选中的监听事件，session端可以选择对这个单项歌曲进行播放。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'skipToQueueItem'：当播放列表选中单项的命令被发送到会话时，触发该事件。 |
| callback | (itemId: number) => void | 是 | 回调函数。参数itemId是选中的播放列表项的ID。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('skipToQueueItem', (itemId: number) => {
2. console.info(`on skipToQueueItem id : ${itemId}`);
3. });
```

## on('handleKeyEvent')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'handleKeyEvent', callback: (event: KeyEvent) => void): void

设置蓝牙/有线等外设接入的按键输入事件的监听，监听多媒体按键事件中播放、暂停、上下一首、快进、快退的指令。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'handleKeyEvent'：当按键事件被发送到会话时，触发该事件。 |
| callback | (event: [KeyEvent](js-apis-keyevent.md)) => void | 是 | 回调函数。参数event是按键事件。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { KeyEvent } from '@kit.InputKit';

3. currentAVSession.on('handleKeyEvent', (event: KeyEvent) => {
4. console.info(`on handleKeyEvent event : ${event}`);
5. });
```

## on('outputDeviceChange')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'outputDeviceChange', callback: (state: ConnectionState, device: OutputDeviceInfo) => void): void

设置播放设备变化的监听事件。应用接入[系统投播组件](ohos-multimedia-avcastpicker.md)，当用户通过组件切换设备时，会收到设备切换的回调。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'outputDeviceChange'：当播放设备变化时，触发该事件。 |
| callback | (state: [ConnectionState](arkts-apis-avsession-e.md#connectionstate10), device: [OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)) => void | 是 | 回调函数，参数device是设备相关信息。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('outputDeviceChange', (state: avSession.ConnectionState, device: avSession.OutputDeviceInfo) => {
2. console.info(`on outputDeviceChange device : ${device}`);
3. });
```

## on('commonCommand')10+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'commonCommand', callback: (command: string, args: {[key: string]: Object}) => void): void

设置自定义控制命令变化的监听器。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'commonCommand'：当自定义控制命令变化时，触发该事件。 |
| callback | (command: string, args: {[key: string]: Object}) => void | 是 | 回调函数，command为变化的自定义控制命令名，args为自定义控制命令的参数，参数内容与[sendCommonCommand](arkts-apis-avsession-avsessioncontroller.md#sendcommoncommand10)方法设置的参数内容完全一致。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession | undefined = undefined;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;

16. avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
17. if (err) {
18. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
19. } else {
20. currentAVSession = data;
21. if (currentAVSession !== undefined) {
22. (currentAVSession as avSession.AVSession).on('commonCommand', (commonCommand, args) => {
23. console.info(`OnCommonCommand, the command is ${commonCommand}, args: ${JSON.stringify(args)}`);
24. });
25. }
26. }
27. });
28. })
29. }
30. .width('100%')
31. .height('100%')
32. }
33. }
```

## off('play')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'play', callback?: () => void): void

取消会话播放事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'play'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('play');
```

## off('pause')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'pause', callback?: () => void): void

取消会话暂停事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'pause'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('pause');
```

## off('stop')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'stop', callback?: () => void): void

取消会话停止事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'stop'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('stop');
```

## off('playNext')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playNext', callback?: () => void): void

取消会话播放下一首事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是 'playNext'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('playNext');
```

## off('playPrevious')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playPrevious', callback?: () => void): void

取消会话播放上一首事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'playPrevious'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('playPrevious');
```

## off('fastForward')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'fastForward', callback?: () => void): void

取消会话快进事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'fastForward'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('fastForward');
```

## off('rewind')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'rewind', callback?: () => void): void

取消会话快退事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'rewind'。 |
| callback | () => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('rewind');
```

## off('seek')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'seek', callback?: (time: number) => void): void

取消跳转节点事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'seek'。 |
| callback | (time: number) => void | 否 | 回调函数，参数time是时间节点，单位为毫秒。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('seek');
```

## off('setSpeed')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'setSpeed', callback?: (speed: number) => void): void

取消播放速率变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'setSpeed'。 |
| callback | (speed: number) => void | 否 | 回调函数，参数speed是播放倍速。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('setSpeed');
```

## off('setLoopMode')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'setLoopMode', callback?: (mode: LoopMode) => void): void

取消循环模式变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'setLoopMode'。 |
| callback | (mode: [LoopMode](arkts-apis-avsession-e.md#loopmode10)) => void | 否 | 回调函数，参数mode是循环模式。  - 当监听事件取消成功，err为undefined，否则返回错误对象。  - 该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('setLoopMode');
```

## off('setTargetLoopMode')18+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'setTargetLoopMode', callback?: Callback<LoopMode>): void

取消目标循环模式变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'setTargetLoopMode'。 |
| callback | Callback<[LoopMode](arkts-apis-avsession-e.md#loopmode10)> | 否 | 回调函数，参数表示目标循环模式。  - 当监听事件取消成功，err为undefined，否则返回错误对象。  - 该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('setTargetLoopMode');
```

## off('toggleFavorite')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'toggleFavorite', callback?: (assetId: string) => void): void

取消是否收藏的事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'toggleFavorite'。 |
| callback | (assetId: string) => void | 否 | 回调函数，参数assetId是媒体ID。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('toggleFavorite');
```

## off('skipToQueueItem')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'skipToQueueItem', callback?: (itemId: number) => void): void

取消播放列表单项选中的事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'skipToQueueItem'。 |
| callback | (itemId: number) => void | 否 | 回调函数，参数itemId是播放列表单项ID。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('skipToQueueItem');
```

## off('handleKeyEvent')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'handleKeyEvent', callback?: (event: KeyEvent) => void): void

取消按键事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'handleKeyEvent'。 |
| callback | (event: [KeyEvent](js-apis-keyevent.md)) => void | 否 | 回调函数，参数event是按键事件。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('handleKeyEvent');
```

## off('outputDeviceChange')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'outputDeviceChange', callback?: (state: ConnectionState, device: OutputDeviceInfo) => void): void

取消播放设备变化的事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持关闭事件'outputDeviceChange'。 |
| callback | (state: [ConnectionState](arkts-apis-avsession-e.md#connectionstate10), device: [OutputDeviceInfo](arkts-apis-avsession-i.md#outputdeviceinfo10)) => void | 否 | 回调函数，参数device是设备相关信息。  当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('outputDeviceChange');
```

## off('commonCommand')10+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'commonCommand', callback?: (command: string, args: {[key: string]: Object}) => void): void

取消自定义控制命令的变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消对应的监听事件，支持事件'commonCommand'。 |
| callback | (command: string, args: {[key: string]: Object}) => void | 否 | 回调函数，参数command是变化的自定义控制命令名，args为自定义控制命令的参数。  该参数为可选参数，若不填写该参数，则认为取消所有对command事件的监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('commonCommand');
```

## on('answer')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'answer', callback: Callback<void>): void

设置通话接听的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'answer'：当通话接听时，触发该事件。 |
| callback | Callback<void> | 是 | 回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('answer', () => {
2. console.info('on call answer');
3. });
```

## off('answer')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'answer', callback?: Callback<void>): void

取消通话接听事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'answer'。 |
| callback | Callback<void> | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('answer');
```

## on('hangUp')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'hangUp', callback: Callback<void>): void

设置通话挂断的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'hangUp'：当通话挂断时，触发该事件。 |
| callback | Callback<void> | 是 | 回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('hangUp', () => {
2. console.info('on call hangUp');
3. });
```

## off('hangUp')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'hangUp', callback?: Callback<void>): void

取消通话挂断事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'hangUp'。 |
| callback | Callback<void> | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('hangUp');
```

## on('toggleCallMute')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'toggleCallMute', callback: Callback<void>): void

设置通话静音的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'toggleCallMute'：当通话静音或解除静音时，触发该事件。 |
| callback | Callback<void> | 是 | 回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('toggleCallMute', () => {
2. console.info('on call toggleCallMute');
3. });
```

## off('toggleCallMute')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'toggleCallMute', callback?: Callback<void>): void

取消通话静音事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'toggleCallMute'。 |
| callback | Callback<void> | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('toggleCallMute');
```

## on('castDisplayChange')12+

支持设备PhoneTabletTV

on(type: 'castDisplayChange', callback: Callback<CastDisplayInfo>): void

设置扩展屏投播显示设备变化的监听事件。

每个指令支持注册多个回调，如果需要只执行最新监听，需要先注销旧的监听，否则新旧监听都会触发回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.ExtendedDisplayCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持事件'castDisplayChange'：当扩展屏投播显示设备变化时触发事件。 |
| callback | Callback<[CastDisplayInfo](arkts-apis-avsession-i.md#castdisplayinfo12)> | 是 | 回调函数。参数是扩展屏投播显示设备信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let castDisplay: avSession.CastDisplayInfo;
2. currentAVSession.on('castDisplayChange', (display: avSession.CastDisplayInfo) => {
3. if (display.state === avSession.CastDisplayState.STATE_ON) {
4. castDisplay = display;
5. console.info(`Succeeded in castDisplayChange display : ${display.id} ON`);
6. } else if (display.state === avSession.CastDisplayState.STATE_OFF){
7. console.info(`Succeeded in castDisplayChange display : ${display.id} OFF`);
8. }
9. });
```

## off('castDisplayChange')12+

支持设备PhoneTabletTV

off(type: 'castDisplayChange', callback?: Callback<CastDisplayInfo>): void

取消扩展屏投播显示设备变化事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.ExtendedDisplayCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'castDisplayChange'。 |
| callback | Callback<[CastDisplayInfo](arkts-apis-avsession-i.md#castdisplayinfo12)> | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('castDisplayChange');
```

## stopCasting10+

支持设备PhonePC/2in1TabletTV

stopCasting(callback: AsyncCallback<void>): void

结束投播。结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当命令发送成功，err为undefined，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600109 | The remote connection is not established. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.stopCasting((err: BusinessError) => {
4. if (err) {
5. console.error(`stopCasting BusinessError: code: ${err.code}, message: ${err.message}`);
6. } else {
7. console.info('stopCasting successfully');
8. }
9. });
```

## stopCasting10+

支持设备PhonePC/2in1TabletTV

stopCasting(): Promise<void>

结束投播。结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.AVCast

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。当成功结束投播，无返回结果，否则返回错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600109 | The remote connection is not established. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. currentAVSession.stopCasting().then(() => {
4. console.info('stopCasting successfully');
5. }).catch((err: BusinessError) => {
6. console.error(`stopCasting BusinessError: code: ${err.code}, message: ${err.message}`);
7. });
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
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let currentOutputDevice: avSession.OutputDeviceInfo = currentAVSession.getOutputDeviceSync();
5. } catch (err) {
6. let error = err as BusinessError;
7. console.error(`getOutputDeviceSync error, error code: ${error.code}, error message: ${error.message}`);
8. }
```

## getAllCastDisplays12+

支持设备PhoneTabletTV

getAllCastDisplays(): Promise<Array<CastDisplayInfo>>

获取当前系统中所有支持扩展屏投播的显示设备。通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.ExtendedDisplayCast

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[CastDisplayInfo](arkts-apis-avsession-i.md#castdisplayinfo12)>> | Promise对象，返回当前系统中所有支持扩展屏投播的显示设备。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let castDisplay: avSession.CastDisplayInfo;
4. currentAVSession.getAllCastDisplays().then((data: Array< avSession.CastDisplayInfo >) => {
5. if (data.length >= 1) {
6. castDisplay = data[0];
7. }
8. }).catch((err: BusinessError) => {
9. console.error(`Failed to getAllCastDisplay. Code: ${err.code}, message: ${err.message}`);
10. });
```

## on('playFromAssetId')(deprecated)

支持设备PhonePC/2in1TabletTVWearable

on(type:'playFromAssetId', callback: (assetId: number) => void): void

设置媒体id播放监听事件。

说明

从 API version 11 开始支持，从 API version 20 开始废弃。建议使用[on('playWithAssetId')](arkts-apis-avsession-avsession.md#onplaywithassetid20)设置媒体id播放监听事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件是'playFromAssetId'，当媒体id播放时，触发该事件回调。 |
| callback | (assetId: number) => void | 是 | 回调函数。参数assetId是媒体id。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('playFromAssetId', (assetId: number) => {
2. console.info('on playFromAssetId entry');
3. });
```

## off('playFromAssetId')(deprecated)

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playFromAssetId', callback?: (assetId: number) => void): void

取消媒体id播放事件监听。指定callback，可取消对应监听；未指定callback，取消所有事件监听。

说明

从 API version 11 开始支持，从 API version 20 开始废弃。建议使用[off('playWithAssetId')](arkts-apis-avsession-avsession.md#offplaywithassetid20)取消媒体id播放事件监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 关闭对应的监听事件，支持的事件是'playFromAssetId'。 |
| callback | (assetId: number) => void | 否 | 回调函数。当监听事件取消成功，err为undefined，否则返回错误对象。  该参数为可选参数，若不填写该参数，则认为取消所有相关会话的事件监听。参数assetId是媒体id。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |
| 6600101 | Session service exception. |
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('playFromAssetId');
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
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.on('customDataChange', (callback) => {
2. console.info(`Caught customDataChange event,the new callback is: ${JSON.stringify(callback)}`);
3. });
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
| 6600102 | The session does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. currentAVSession.off('customDataChange');
```
