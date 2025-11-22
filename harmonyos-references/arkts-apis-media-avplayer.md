---
title: Interface (AVPlayer)-@ohos.multimedia.media (媒体服务)-ArkTS API-Media Kit（媒体服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avplayer
generated: '2025-10-18 13:23:54'
---

说明

- 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 9开始支持。

播放管理类，用于管理和播放媒体资源。在调用AVPlayer的方法前，需要先通过[createAVPlayer()](arkts-apis-media-f.md#mediacreateavplayer9)构建一个AVPlayer实例。

应用需要按照实际业务需求合理使用AVPlayer对象，按需创建并及时释放，避免持有过多AVPlayer实例导致内存消耗过大，否则在一定情况下可能导致系统终止应用。

Audio/Video播放demo可参考：[音频播放开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/using-avplayer-for-playback)、[视频播放开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/video-playback)。

说明

在使用AVPlayer实例的方法时，建议开发者注册相关回调，主动获取当前状态变化。

- [on('stateChange')](arkts-apis-media-avplayer.md#onstatechange9)：监听播放状态机AVPlayerState切换。
- [on('error')](arkts-apis-media-avplayer.md#onerror9)：监听错误事件。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { media }
from '@kit.MediaKit';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| url9+ | string | 否 | 是 | 媒体URL，只允许在**idle**状态下设置。  支持的视频格式(mp4、mpeg-ts、mkv)。  支持的音频格式(m4a、aac、mp3、ogg、wav、flac、amr、ape)。  **支持路径示例**：  1. fd类型播放：fd://xx。    2. http网络播放: http://xx。  3. https网络播放: https://xx。  4. hls网络播放路径：http://xx或者https://xx。  **说明：**  - 设置网络播放路径，需[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)：[ohos.permission.INTERNET](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissioninternet)，相关错误码: [201](errorcode-universal.md)。  - 从API version 11开始不支持webm。  - 将资源句柄（fd）传递给 AVPlayer 实例之后，请不要通过该资源句柄做其他读写操作，包括但不限于将同一个资源句柄传递给多个 AVPlayer / AVMetadataExtractor / AVImageGenerator / AVTranscoder。同一时间通过同一个资源句柄读写文件时存在竞争关系，将导致媒体播放器数据获取异常。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| fdSrc9+ | [AVFileDescriptor](arkts-apis-media-i.md#avfiledescriptor9) | 否 | 是 | 媒体文件描述，只允许在**idle**状态下设置。  使用场景：应用中的媒体资源被连续存储在同一个文件中。  支持的视频格式(mp4、mpeg-ts、mkv)。  支持的音频格式(m4a、aac、mp3、ogg、wav、flac、amr、ape)。  **使用示例**：  假设一个连续存储的媒体文件:  视频1(地址偏移:0，字节长度:100)；  视频2(地址偏移:101，字节长度:50)；  视频3(地址偏移:151，字节长度:150)；  1. 播放视频1：AVFileDescriptor { fd = 资源句柄; offset = 0; length = 100; }。  2. 播放视频2：AVFileDescriptor { fd = 资源句柄; offset = 101; length = 50; }。  3. 播放视频3：AVFileDescriptor { fd = 资源句柄; offset = 151; length = 150; }。  假设是一个独立的媒体文件: 请使用src=fd://xx。  **说明：**  从API version 11开始不支持webm。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| dataSrc10+ | [AVDataSrcDescriptor](arkts-apis-media-i.md#avdatasrcdescriptor10) | 否 | 是 | 流式媒体资源描述，只允许在**idle**状态下设置。  使用场景：应用播放从远端下载到本地的文件，在应用未下载完整音视频资源时，提前播放已获取的资源文件。  支持的视频格式(mp4、mpeg-ts、mkv)。  支持的音频格式(m4a、aac、mp3、ogg、wav、flac、amr、ape)。  **使用示例**：  假设用户正在从远端服务器获取音视频媒体文件，希望下载到本地的同时播放已经下载好的部分:  1.用户需要获取媒体文件的总大小size（单位为字节），获取不到时设置为-1。  2.用户需要实现回调函数func用于填写数据，如果size = -1，则func形式为：func(buffer: ArrayBuffer, length: number)，此时播放器只会按照顺序获取数据；否则func形式为：func(buffer: ArrayBuffer, length: number, pos: number)，播放器会按需跳转并获取数据。  3.用户设置AVDataSrcDescriptor {fileSize = size, callback = func}。  **注意事项**：  如果播放的是mp4/m4a格式用户需要保证moov字段（媒体信息字段）在mdat字段（媒体数据字段）之前，或者moov之前的字段小于10M，否则会导致解析失败无法播放。  **说明：**  从API version 11开始不支持webm。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| surfaceId9+ | string | 否 | 是 | 视频窗口ID，默认无窗口。  支持在**initialized**状态下设置。  支持在**prepared**/**playing**/**paused**/**completed**/**stopped**状态下重新设置，重新设置时确保已经在**initialized**状态下进行设置，否则重新设置失败，重新设置后视频播放在新的窗口渲染。  使用场景：视频播放的窗口渲染，纯音频播放不用设置。  **使用示例**：  [通过XComponent创建surfaceId](ts-basic-components-xcomponent.md#getxcomponentsurfaceid9)。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| loop9+ | boolean | 否 | 否 | 视频循环播放属性，默认'false'，设置为'true'表示循环播放，动态属性。  只允许在**prepared**/**playing**/**paused**/**completed**状态下设置。  直播场景不支持loop设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| videoScaleType9+ | [VideoScaleType](arkts-apis-media-e.md#videoscaletype9) | 否 | 是 | 视频缩放模式，默认VIDEO_SCALE_TYPE_FIT，动态属性。  只允许在**prepared**/**playing**/**paused**/**completed**状态下设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| audioInterruptMode9+ | [audio.InterruptMode](arkts-apis-audio-e.md#interruptmode9) | 否 | 是 | 音频焦点模型，默认SHARE_MODE，动态属性。  只允许在**prepared**/**playing**/**paused**/**completed**状态下设置。  在第一次调用[play()](arkts-apis-media-avplayer.md#play9)之前设置， 以便此后中断模式生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| audioRendererInfo10+ | [audio.AudioRendererInfo](arkts-apis-audio-i.md#audiorendererinfo8) | 否 | 是 | 设置音频渲染信息。若媒体源包含视频，则usage默认值为STREAM_USAGE_MOVIE，否则usage默认值为STREAM_USAGE_MUSIC。rendererFlags默认值为0。若默认usage不满足需求，则须主动配置[audio.AudioRendererInfo](arkts-apis-audio-i.md#audiorendererinfo8)。  只允许在**initialized**状态下设置。  在第一次调用[prepare()](arkts-apis-media-avplayer.md#prepare9)之前设置，以便音频渲染器信息在之后生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| audioEffectMode10+ | [audio.AudioEffectMode](arkts-apis-audio-e.md#audioeffectmode10) | 否 | 是 | 设置音频音效模式，默认值为EFFECT_DEFAULT，动态属性。audioRendererInfo的usage变动时会恢复为默认值，只允许在**prepared**/**playing**/**paused**/**completed**状态下设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| state9+ | [AVPlayerState](arkts-apis-media-t.md#avplayerstate9) | 是 | 否 | 音视频播放的状态，全状态有效，可查询参数。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| currentTime9+ | number | 是 | 否 | 视频的当前播放位置，单位为毫秒（ms），可查询参数。  返回为(-1)表示无效值，**prepared**/**playing**/**paused**/**completed**状态下有效。  直播场景默认返回(-1)。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| duration9+ | number | 是 | 否 | 视频时长，单位为毫秒（ms），可查询参数。  返回为(-1)表示无效值，**prepared**/**playing**/**paused**/**completed**状态下有效。  直播场景默认返回(-1)。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| width9+ | number | 是 | 否 | 视频宽，单位为像素（px），可查询参数。  返回为(0)表示无效值，**prepared**/**playing**/**paused**/**completed**状态下有效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| height9+ | number | 是 | 否 | 视频高，单位为像素（px），可查询参数。  返回为(0)表示无效值，**prepared**/**playing**/**paused**/**completed**状态下有效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## on('stateChange')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'stateChange', callback: OnAVPlayerStateChangeHandle): void

监听播放状态机AVPlayerState切换的事件。

**元服务API：** 从API version 11 开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 状态机切换事件回调类型，支持的事件：'stateChange'，用户操作和系统都会触发此事件。 |
| callback | [OnAVPlayerStateChangeHandle](arkts-apis-media-t.md#onavplayerstatechangehandle12) | 是 | 状态机切换事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('stateChange', async (state: string, reason: media.StateChangeReason) => {
4. switch (state) {
5. case 'idle':
6. console.info('state idle called');
7. break;
8. case 'initialized':
9. console.info('initialized prepared called');
10. break;
11. case 'prepared':
12. console.info('state prepared called');
13. break;
14. case 'playing':
15. console.info('state playing called');
16. break;
17. case 'paused':
18. console.info('state paused called');
19. break;
20. case 'completed':
21. console.info('state completed called');
22. break;
23. case 'stopped':
24. console.info('state stopped called');
25. break;
26. case 'released':
27. console.info('state released called');
28. break;
29. case 'error':
30. console.info('state error called');
31. break;
32. default:
33. console.info('unknown state :' + state);
34. break;
35. }
36. });
37. }
```

## off('stateChange')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'stateChange', callback?: OnAVPlayerStateChangeHandle): void

取消监听播放状态机[AVPlayerState](arkts-apis-media-t.md#avplayerstate9)切换的事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 状态机切换事件回调类型，取消注册的事件：'stateChange' |
| callback | [OnAVPlayerStateChangeHandle](arkts-apis-media-t.md#onavplayerstatechangehandle12) | 否 | 状态机切换事件回调方法。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('stateChange');
4. }
```

## on('error')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'error', callback: ErrorCallback): void

监听[AVPlayer](arkts-apis-media-avplayer.md)的错误事件，该事件仅用于错误提示，不需要用户停止播控动作。如果此时[AVPlayerState](arkts-apis-media-t.md#avplayerstate9)也切至error状态，用户需要通过[reset()](arkts-apis-media-avplayer.md#reset9)或者[release()](arkts-apis-media-avplayer.md#release9)退出播放操作。

**元服务API：** 从API version 11 开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 错误事件回调类型，支持的事件：'error'，用户操作和系统都会触发此事件。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 错误事件回调方法，使用播放器的过程中发生错误，会提供错误码ID和错误信息。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

在API version 9-13，针对网络、服务器等数据流异常，接口上报5400103；从API version 14开始，对应错误细化为错误码5411001-5411011。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | The parameter check failed. |
| 801 | Capability not supported. |
| 5400101 | No memory. |
| 5400102 | Operation not allowed. |
| 5400104 | Time out. |
| 5400105 | Service died. |
| 5400106 | Unsupported format. |
| 5410002 | Seek continuous unsupported. |
| 5411001 | IO can not find host. |
| 5411002 | IO connection timeout. |
| 5411003 | IO network abnormal. |
| 5411004 | IO network unavailable. |
| 5411005 | IO no permission. |
| 5411006 | IO request denied. |
| 5411007 | IO resource not found. |
| 5411008 | IO SSL client cert needed. |
| 5411009 | IO SSL connect fail. |
| 5411010 | IO SSL server cert untrusted. |
| 5411011 | IO unsupported request. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. async function test(){
3. let avPlayer = await media.createAVPlayer();
4. avPlayer.on('error', (error: BusinessError) => {
5. console.info('error happened,and error message is :' + error.message);
6. console.info('error happened,and error code is :' + error.code);
7. });
8. }
```

## off('error')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'error', callback?: ErrorCallback): void

取消监听播放的错误事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 错误事件回调类型，取消注册的事件：'error' |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 否 | 错误事件回调方法，使用播放器的过程中发生错误，会提供错误码ID和错误信息。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function test(){
4. let avPlayer = await media.createAVPlayer();
5. avPlayer.off('error');
6. }
```

## setMediaSource12+

支持设备PhonePC/2in1TabletTVWearable

setMediaSource(src:MediaSource, strategy?: PlaybackStrategy): Promise<void>

流媒体预下载资源设置，下载url对应的流媒体数据，并暂存在内存中。[视频播放开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/video-playback)。通过Promise获取返回值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | [MediaSource](arkts-apis-media-mediasource.md) | 是 | 流媒体预下载媒体来源。 |
| strategy | [PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12) | 否 | 流媒体预下载播放策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3.Parameter verification failed. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let player = await media.createAVPlayer();
3. let headers: Record<string, string> = {"User-Agent" : "User-Agent-Value"};
4. let mediaSource : media.MediaSource = media.createMediaSourceWithUrl("http://xxx",  headers);
5. let playStrategy : media.PlaybackStrategy = {
6. preferredWidth: 1,
7. preferredHeight: 2,
8. preferredBufferDuration: 3,
9. preferredHdr: false,
10. preferredBufferDurationForPlaying: 1,
11. thresholdForAutoQuickPlay: 5
12. };
13. player.setMediaSource(mediaSource, playStrategy);
14. }
```

## setPlaybackStrategy12+

支持设备PhonePC/2in1TabletTVWearable

setPlaybackStrategy(strategy: PlaybackStrategy): Promise<void>

设置播放策略，只能在initialized状态下调用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| strategy | [PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12) | 是 | 播放策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. 2. Parameter verification failed. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';

3. let player = await media.createAVPlayer();
4. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
5. let fileDescriptor = await context.resourceManager.getRawFd('xxx.mp4');
6. player.fdSrc = fileDescriptor
7. let playStrategy : media.PlaybackStrategy = {
8. preferredWidth: 1,
9. preferredHeight: 2,
10. preferredBufferDuration: 3,
11. preferredHdr: false,
12. mutedMediaType: media.MediaType.MEDIA_TYPE_AUD,
13. preferredBufferDurationForPlaying: 1,
14. thresholdForAutoQuickPlay: 5
15. };
16. player.setPlaybackStrategy(playStrategy);
```

## setPlaybackRange18+

支持设备PhonePC/2in1TabletTVWearable

setPlaybackRange(startTimeMs: number, endTimeMs: number, mode?: SeekMode) : Promise<void>

设置播放区间，并通过指定的[SeekMode](arkts-apis-media-e.md#seekmode8)跳转到区间开始位置。设置之后，只播放音视频文件设定区间内的内容。该方法异步方式返回执行结果，通过Promise获取返回值。可在**initialized**/**prepared**/**paused**/**stopped**/**completed**状态下使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| startTimeMs | number | 是 | 区间开始位置，单位ms，取值[0, duration)。可以设置-1值，系统将会从0位置开始播放。 |
| endTimeMs | number | 是 | 区间结束位置，单位ms，取值(startTimeMs, duration]。可以设置-1值，系统将会播放到资源末尾。 |
| mode | [SeekMode](arkts-apis-media-e.md#seekmode8) | 否 | 支持SeekMode.SEEK_PREV_SYNC和SeekMode.SEEK_CLOSEST,  默认值: SeekMode.SEEK_PREV_SYNC。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. avPlayer.setPlaybackRange(0, 6000, media.SeekMode.SEEK_CLOSEST).then(() => {
6. console.info('Succeeded setPlaybackRange');
7. }).catch((err: BusinessError) => {
8. console.error('Failed to setPlaybackRange' + err.message);
9. });
10. }
```

## prepare9+

支持设备PhonePC/2in1TabletTVWearable

prepare(callback: AsyncCallback<void>): void

准备播放音频/视频，需在[stateChange](arkts-apis-media-avplayer.md#onstatechange9)事件成功触发至initialized状态后，才能调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 准备播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |
| 5400106 | Unsupported format. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized状态后才能调用。
6. avPlayer.prepare((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to prepare,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in preparing');
11. }
12. });
13. }
```

## prepare9+

支持设备PhonePC/2in1TabletTVWearable

prepare(): Promise<void>

准备播放音频/视频，需在[stateChange](arkts-apis-media-avplayer.md#onstatechange9)事件成功触发至initialized状态后，才能调用。通过Promise获取返回值。

如果应用使用到多个短视频频繁切换的场景，为了提升切换性能，可以考虑创建多个AVPlayer对象，提前准备下一个视频，详情参见[在线短视频流畅切换](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-smooth-switching)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 准备播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |
| 5400106 | Unsupported format. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized状态后才能调用。
6. avPlayer.prepare().then(() => {
7. console.info('Succeeded in preparing');
8. }, (err: BusinessError) => {
9. console.error('Failed to prepare,error message is :' + err.message);
10. });
11. }
```

## setMediaMuted12+

支持设备PhonePC/2in1TabletTVWearable

setMediaMuted(mediaType: MediaType, muted: boolean ): Promise<void>

设置音频静音/取消音频静音。

从API 20开始，支持设置关闭视频画面/取消关闭视频画面。

只能在prepared/playing/paused/completed状态下调用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mediaType | [MediaType](arkts-apis-media-e.md#mediatype8) | 是 | 播放策略。 |
| muted | boolean | 是 | API 12-19，仅支持设置音频格式，表示音频是否静音播放。true表示是静音播放，false表示不是静音播放。  API20增加支持设置视频格式，表示视频画面是否关闭，true表示关闭画面，false表示恢复画面。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 准备播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized状态后才能调用。
6. avPlayer.prepare().then(() => {
7. console.info('Succeeded in preparing');
8. avPlayer.setMediaMuted(media.MediaType.MEDIA_TYPE_AUD, true);
9. }, (err: BusinessError) => {
10. console.error('Failed to prepare,error message is :' + err.message);
11. });
12. }
```

## play9+

支持设备PhonePC/2in1TabletTVWearable

play(callback: AsyncCallback<void>): void

开始播放音视频资源，只能在prepared/paused/completed状态调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 开始播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/paused/completed状态后才能调用。
6. avPlayer.play((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to play,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in playing');
11. }
12. });
13. }
```

## play9+

支持设备PhonePC/2in1TabletTVWearable

play(): Promise<void>

开始播放音视频资源，只能在prepared/paused/completed状态调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 开始播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/paused/completed状态后才能调用。
6. avPlayer.play().then(() => {
7. console.info('Succeeded in playing');
8. }, (err: BusinessError) => {
9. console.error('Failed to play,error message is :' + err.message);
10. });
11. }
```

## pause9+

支持设备PhonePC/2in1TabletTVWearable

pause(callback: AsyncCallback<void>): void

暂停播放音视频资源，只能在playing状态调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 暂停播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至playing状态后才能调用。
6. avPlayer.pause((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to pause,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in pausing');
11. }
12. });
13. }
```

## pause9+

支持设备PhonePC/2in1TabletTVWearable

pause(): Promise<void>

暂停播放音视频资源，只能在playing状态调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 暂停播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至playing状态后才能调用。
6. avPlayer.pause().then(() => {
7. console.info('Succeeded in pausing');
8. }, (err: BusinessError) => {
9. console.error('Failed to pause,error message is :' + err.message);
10. });
11. }
```

## stop9+

支持设备PhonePC/2in1TabletTVWearable

stop(callback: AsyncCallback<void>): void

停止播放音视频资源，只能在prepared/playing/paused/completed状态调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 停止播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
6. avPlayer.stop((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to stop,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in stopping');
11. }
12. });
13. }
```

## stop9+

支持设备PhonePC/2in1TabletTVWearable

stop(): Promise<void>

停止播放音视频资源，只能在prepared/playing/paused/completed状态调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 停止播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
6. avPlayer.stop().then(() => {
7. console.info('Succeeded in stopping');
8. }, (err: BusinessError) => {
9. console.error('Failed to stop,error message is :' + err.message);
10. });
11. }
```

## reset9+

支持设备PhonePC/2in1TabletTVWearable

reset(callback: AsyncCallback<void>): void

重置播放，只能在initialized/prepared/playing/paused/completed/stopped/error状态调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 重置播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized/prepared/playing/paused/completed/stopped/error状态后才能调用。
6. avPlayer.reset((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to reset,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in resetting');
11. }
12. });
13. }
```

## reset9+

支持设备PhonePC/2in1TabletTVWearable

reset(): Promise<void>

重置播放，只能在initialized/prepared/playing/paused/completed/stopped/error状态调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 重置播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized/prepared/playing/paused/completed/stopped/error状态后才能调用。
6. avPlayer.reset().then(() => {
7. console.info('Succeeded in resetting');
8. }, (err: BusinessError) => {
9. console.error('Failed to reset,error message is :' + err.message);
10. });
11. }
```

## release9+

支持设备PhonePC/2in1TabletTVWearable

release(callback: AsyncCallback<void>): void

销毁播放资源，除released状态外，均可以调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 销毁播放的回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发除released以外的状态才能调用。
6. avPlayer.release((err: BusinessError) => {
7. if (err) {
8. console.error('Failed to release,error message is :' + err.message);
9. } else {
10. console.info('Succeeded in releasing');
11. }
12. });
13. }
```

## release9+

支持设备PhonePC/2in1TabletTVWearable

release(): Promise<void>

销毁播放资源，除released状态，都可以调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 销毁播放的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发除released以外的状态才能调用。
6. avPlayer.release().then(() => {
7. console.info('Succeeded in releasing');
8. }, (err: BusinessError) => {
9. console.error('Failed to release,error message is :' + err.message);
10. });
11. }
```

## getTrackDescription9+

支持设备PhonePC/2in1TabletTVWearable

getTrackDescription(callback: AsyncCallback<Array<MediaDescription>>): void

获取音视频轨道信息，可以在prepared/playing/paused状态调用。获取所有音视轨道信息，应在数据加载回调后调用。使用callback方式异步获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[MediaDescription](arkts-apis-media-i.md#mediadescription8)>> | 是 | 回调函数，当获取音视频轨道信息成功，err为undefined，data为获取到的MediaDescription数组；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by callback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused状态后才能调用。
6. avPlayer.getTrackDescription((error: BusinessError, arrList: Array<media.MediaDescription>) => {
7. if ((arrList) != null) {
8. console.info('Succeeded in doing getTrackDescription');
9. } else {
10. console.error(`Failed to do getTrackDescription, error:${error}`);
11. }
12. });
13. }
```

## getTrackDescription9+

支持设备PhonePC/2in1TabletTVWearable

getTrackDescription(): Promise<Array<MediaDescription>>

获取音视频轨道信息，可以在prepared/playing/paused状态调用。通过Promise获取返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[MediaDescription](arkts-apis-media-i.md#mediadescription8)>> | Promise对象，返回音视频轨道信息MediaDescription数组。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused状态后才能调用。
6. avPlayer.getTrackDescription().then((arrList: Array<media.MediaDescription>) => {
7. console.info('Succeeded in getting TrackDescription');
8. }).catch((error: BusinessError) => {
9. console.error(`Failed to get TrackDescription, error:${error}`);
10. });
11. }
```

## getSelectedTracks12+

支持设备PhonePC/2in1TabletTVWearable

getSelectedTracks(): Promise<Array<number>>

获取已选择的音视频轨道索引，可以在prepared/playing/paused状态调用。通过Promise获取返回值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<number>> | Promise对象，返回已选择音视频轨道索引数组。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused状态后才能调用。
6. avPlayer.getSelectedTracks().then((arrList: Array<number>) => {
7. console.info('Succeeded in getting SelectedTracks');
8. }).catch((error: BusinessError) => {
9. console.error(`Failed to get SelectedTracks, error:${error}`);
10. });
11. }
```

## getPlaybackInfo12+

支持设备PhonePC/2in1TabletTVWearable

getPlaybackInfo(): Promise<PlaybackInfo>

获取播放过程信息，可以在prepared/playing/paused状态调用。通过Promise获取返回值。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PlaybackInfo](arkts-apis-media-i.md#playbackinfo12)> | Promise对象，返回播放器信息PlaybackInfo。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avPlayer: media.AVPlayer | undefined = undefined;
4. let playbackInfo: media.PlaybackInfo | undefined = undefined;
5. media.createAVPlayer(async (err: BusinessError, player: media.AVPlayer) => {
6. if (player != null) {
7. avPlayer = player;
8. console.info(`Succeeded in creating AVPlayer`);
9. if (avPlayer) {
10. try {
11. playbackInfo = await avPlayer.getPlaybackInfo();
12. console.info(`AVPlayer getPlaybackInfo = ${JSON.stringify(playbackInfo)}`); // 打印整个PlaybackInfo的值。
13. } catch (error) {
14. console.error(`error = ${error}`);
15. }
16. }
17. } else {
18. console.error(`Failed to create AVPlayer, error message:${err.message}`);
19. }
20. });
```

## getPlaybackPosition18+

支持设备PhonePC/2in1TabletTVWearable

getPlaybackPosition(): number

获取当前播放位置，可以在prepared/playing/paused/completed状态调用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回当前播放位置的时间，单位：毫秒（ms）。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized状态后才能调用。
6. avPlayer.prepare().then(() => {
7. console.info('Succeeded in preparing');
8. let playbackPosition: number = avPlayer.getPlaybackPosition();
9. console.info(`AVPlayer getPlaybackPosition== ${playbackPosition}`);
10. }, (err: BusinessError) => {
11. console.error('Failed to prepare,error message is :' + err.message);
12. });
13. }
```

## selectTrack12+

支持设备PhonePC/2in1TabletTVWearable

selectTrack(index: number, mode?: SwitchMode): Promise<void>

使用AVPlayer播放多音视频轨资源时，选择指定轨道播放，通过Promise获取返回值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 多音视频资源的轨道索引，可通过[getTrackDescription](arkts-apis-media-avplayer.md#gettrackdescription9-1)接口获取当前资源的所有轨道信息[MediaDescription](arkts-apis-media-i.md#mediadescription8)。 |
| mode | [SwitchMode](arkts-apis-media-e.md#switchmode12) | 否 | 切换视频轨道模式，默认为SMOOTH模式，**仅在DASH协议网络流视频轨切换时生效**，其他场景当前暂不支持。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 选择轨道完成的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avPlayer: media.AVPlayer = await media.createAVPlayer();
4. let audioTrackIndex: Object = 0;
5. avPlayer.getTrackDescription((error: BusinessError, arrList: Array<media.MediaDescription>) => {
6. if (arrList != null) {
7. for (let i = 0; i < arrList.length; i++) {
8. if (i != 0) {
9. // 获取音频轨道列表。
10. audioTrackIndex = arrList[i][media.MediaDescriptionKey.MD_KEY_TRACK_INDEX];
11. }
12. }
13. } else {
14. console.error(`Failed to get TrackDescription, error:${error}`);
15. }
16. });

18. // 选择其中一个音频轨道。
19. avPlayer.selectTrack(parseInt(audioTrackIndex.toString()));
```

## deselectTrack12+

支持设备PhonePC/2in1TabletTVWearable

deselectTrack(index: number): Promise<void>

使用AVPlayer播放多音轨视频时取消指定音视频轨道播放，通过Promise获取返回值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 多音视频资源的轨道索引，来自[getTrackDescription](arkts-apis-media-avplayer.md#gettrackdescription9-1)接口所获取的轨道信息[MediaDescription](arkts-apis-media-i.md#mediadescription8)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 取消选择曲目完成的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let avPlayer: media.AVPlayer = await media.createAVPlayer();
4. let audioTrackIndex: Object = 0;
5. avPlayer.getTrackDescription((error: BusinessError, arrList: Array<media.MediaDescription>) => {
6. if (arrList != null) {
7. for (let i = 0; i < arrList.length; i++) {
8. if (i != 0) {
9. // 获取音频轨道列表。
10. audioTrackIndex = arrList[i][media.MediaDescriptionKey.MD_KEY_TRACK_INDEX];
11. }
12. }
13. } else {
14. console.error(`Failed to get TrackDescription, error:${error}`);
15. }
16. });

18. // 选择其中一个音频轨道。
19. avPlayer.selectTrack(parseInt(audioTrackIndex.toString()));
20. // 取消选择上次选中的音频轨道，并恢复到默认音频轨道。
21. avPlayer.deselectTrack(parseInt(audioTrackIndex.toString()));
```

## setDecryptionConfig11+

支持设备PhonePC/2in1TabletTVWearable

setDecryptionConfig(mediaKeySession: drm.MediaKeySession, secureVideoPath: boolean): void

设置解密配置。当收到[mediaKeySystemInfoUpdate事件](arkts-apis-media-avplayer.md#onmediakeysysteminfoupdate11)时，需根据事件上报的信息创建相关配置并设置解密配置，否则无法播放。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mediaKeySession | [drm.MediaKeySession](arkts-apis-drm-mediakeysession.md) | 是 | 解密会话 |
| secureVideoPath | boolean | 是 | 安全视频通路，true表示选择安全视频通路，false表示选择非安全视频通路 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3.Parameter verification failed. |

**示例：**

关于drm模块的示例具体可见[@ohos.multimedia.drm](arkts-apis-drm.md)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { drm } from '@kit.DrmKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 创建MediaKeySystem系统。
6. let keySystem:drm.MediaKeySystem = drm.createMediaKeySystem('com.wiseplay.drm');
7. // 创建MediaKeySession解密会话。
8. let keySession:drm.MediaKeySession = keySystem.createMediaKeySession(drm.ContentProtectionLevel.CONTENT_PROTECTION_LEVEL_SW_CRYPTO);
9. // 生成许可证请求、设置许可证响应等。
10. // 安全视频通路标志。
11. let secureVideoPath:boolean = false;
12. // 设置解密配置。
13. avPlayer.setDecryptionConfig(keySession, secureVideoPath);
14. }
```

## getMediaKeySystemInfos11+

支持设备PhonePC/2in1TabletTVWearable

getMediaKeySystemInfos(): Array<drm.MediaKeySystemInfo>

获取当前播放的媒体资源的MediaKeySystemInfo。需要在[mediaKeySystemInfoUpdate事件](arkts-apis-media-avplayer.md#onmediakeysysteminfoupdate11)触发成功后才能调用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[drm.MediaKeySystemInfo](arkts-apis-drm-i.md#mediakeysysteminfo)> | MediaKeySystemInfo数组，MediaKeySystemInfo具有uuid和pssh两个属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { drm } from '@kit.DrmKit';

3. async function  test(){
4. let avPlayer = await media.createAVPlayer();
5. // 此处仅为示意，实际开发中需要在mediaKeySystemInfoUpdate事件触发成功后才能调用。
6. const infos = avPlayer.getMediaKeySystemInfos();
7. console.info('GetMediaKeySystemInfos count: ' + infos.length);
8. for (let i = 0; i < infos.length; i++) {
9. console.info('GetMediaKeySystemInfos uuid: ' + infos[i]["uuid"]);
10. console.info('GetMediaKeySystemInfos pssh: ' + infos[i]["pssh"]);
11. }
12. }
```

## seek9+

支持设备PhonePC/2in1TabletTVWearable

seek(timeMs: number, mode?:SeekMode): void

跳转到指定播放位置，只能在prepared/playing/paused/completed状态调用，可以通过[seekDone事件](arkts-apis-media-avplayer.md#onseekdone9)确认是否生效。

注：直播场景不支持seek。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| timeMs | number | 是 | 指定的跳转时间节点，单位毫秒（ms），取值范围为[0, [duration](arkts-apis-media-avplayer.md#属性)]。SEEK_CONTINUOU模式可以额外取值-1，用于表示SEEK_CONTINUOUS模式结束。 |
| mode | [SeekMode](arkts-apis-media-e.md#seekmode8) | 否 | 基于视频I帧的跳转模式，默认为SEEK_PREV_SYNC模式，**仅在视频资源播放时设置**。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. let seekTime: number = 1000;
4. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
5. avPlayer.seek(seekTime, media.SeekMode.SEEK_PREV_SYNC);
6. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. // SEEK_CONTINUOUS 可以结合Slider的onChange回调方法进行对应处理，当slideMode为Moving时，触发拖动过程的SeekContinuous。
3. let avPlayer = await media.createAVPlayer();
4. let slideMovingTime: number = 2000;
5. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
6. avPlayer.seek(slideMovingTime, media.SeekMode.SEEK_CONTINUOUS);

8. // 当slideMode为End时，调用seek(-1, media.SeekMode.SEEK_CONTINUOUS)结束seek。
9. avPlayer.seek(-1, media.SeekMode.SEEK_CONTINUOUS);
10. }
```

## isSeekContinuousSupported18+

支持设备PhonePC/2in1TabletTVWearable

isSeekContinuousSupported() : boolean

查询媒体源是否支持以SEEK_CONTINUOUS模式[SeekMode](arkts-apis-media-e.md#seekmode8)进行[seek](arkts-apis-media-avplayer.md#seek9)，在prepared/playing/paused/completed状态调用返回实际值，其余状态调用返回false。对于不支持SEEK_CONTINUOUS模式进行seek的设备，返回false。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 媒体源是否支持以SEEK_CONTINUOUS模式进行seek。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
4. let isSupported = avPlayer.isSeekContinuousSupported();
5. }
```

## on('seekDone')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'seekDone', callback: Callback<number>): void

监听seek生效的事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | seek生效的事件回调类型，支持的事件：'seekDone'，除SEEK_CONTINUOUS外的[SeekMode](arkts-apis-media-e.md#seekmode8)每次调用seek后都会回调此事件。 |
| callback | Callback<number> | 是 | 回调函数。seek生效的事件回调方法，只会上报用户请求的time位置。  **视频播放：**[SeekMode](arkts-apis-media-e.md#seekmode8)会造成实际跳转位置与用户设置产生偏差，精准位置需要通过currentTime获取，事件回调的time仅代表完成用户某一次请求。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('seekDone', (seekDoneTime:number) => {
4. console.info('seekDone called,and seek time is:' + seekDoneTime);
5. });
6. }
```

## off('seekDone')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'seekDone', callback?: Callback<number>): void

取消监听seek生效的事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | seek生效的事件回调类型，取消注册的事件：'seekDone'。 |
| callback | Callback<number> | 否 | 回调函数。seek生效的事件回调方法，只会上报用户请求的time位置。  **视频播放：**[SeekMode](arkts-apis-media-e.md#seekmode8)会造成实际跳转位置与用户设置产生偏差，精准位置需要通过currentTime获取，事件回调的time仅代表完成用户某一次请求。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('seekDone');
4. }
```

## setSpeed9+

支持设备PhonePC/2in1TabletTVWearable

setSpeed(speed: PlaybackSpeed): void

设置倍速模式，只能在prepared/playing/paused/completed状态调用，可以通过[speedDone事件](arkts-apis-media-avplayer.md#onspeeddone9)确认是否生效。

注：直播场景不支持setSpeed。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| speed | [PlaybackSpeed](arkts-apis-media-e.md#playbackspeed8) | 是 | 指定播放倍速模式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
4. avPlayer.setSpeed(media.PlaybackSpeed.SPEED_FORWARD_2_00_X);
5. }
```

## on('speedDone')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'speedDone', callback: Callback<number>): void

监听setSpeed生效的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setSpeed生效的事件回调类型，支持的事件：'speedDone'，每次调用setSpeed后都会回调此事件。 |
| callback | Callback<number> | 是 | 回调函数。当setSpeed成功，上报生效的倍速模式，具体见[PlaybackSpeed](arkts-apis-media-e.md#playbackspeed8)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('speedDone', (speed:number) => {
4. console.info('speedDone called,and speed value is:' + speed);
5. });
6. }
```

## off('speedDone')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'speedDone', callback?: Callback<number>): void

取消监听setSpeed生效的事件。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setSpeed生效的事件回调类型，取消注册的事件：'speedDone'。 |
| callback | Callback<number> | 否 | 回调函数。当setSpeed成功，上报生效的倍速模式，具体见[PlaybackSpeed](arkts-apis-media-e.md#playbackspeed8)。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('speedDone');
4. }
```

## setPlaybackRate20+

支持设备PhonePC/2in1TabletTVWearable

setPlaybackRate(rate: number): void

设置倍速模式。只能在prepared/playing/paused/completed状态调用，取值范围是[0.125, 4.0]，可以通过[playbackRateDone](arkts-apis-media-avplayer.md#onplaybackratedone20)事件确认是否生效。

注意

直播场景不支持setPlaybackRate。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rate | number | 是 | 指定播放倍速速率，取值范围为[0.125, 4.0]。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400108 | The parameter check failed, parameter value out of range. |
| 5400102 | Operation not allowed，if invalid state or live stream. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
4. avPlayer.setPlaybackRate(2.0);
5. }
```

## on('playbackRateDone')20+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'playbackRateDone', callback: OnPlaybackRateDone): void

监听[setPlaybackRate](arkts-apis-media-avplayer.md#setplaybackrate20)生效的事件。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setPlaybackRate生效的事件回调类型，支持的事件：'playbackRateDone'，每次调用setPlaybackRate后都会回调此事件。 |
| callback | [OnPlaybackRateDone](arkts-apis-media-avplayer.md#onplaybackratedone20) | 是 | setPlaybackRate生效的事件回调方法，上报设置后的播放速率。  从API version 20开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('playbackRateDone', (rate:number) => {
4. console.info('playbackRateDone called,and rate value is:' + rate);
5. });
6. }
```

## off('playbackRateDone')20+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'playbackRateDone', callback?: OnPlaybackRateDone): void

取消监听[setPlaybackRate](arkts-apis-media-avplayer.md#setplaybackrate20)生效的事件。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setPlaybackRate生效的事件回调类型，取消注册的事件：'playbackRateDone'。 |
| callback | [OnPlaybackRateDone](arkts-apis-media-avplayer.md#onplaybackratedone20) | 否 | setPlaybackRate生效的事件回调方法，上报设置后的播放速率。如填写该参数，则仅取消注册此回调方法，否则取消注册playbackRateDone事件的所有回调方法。  从API version 20开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('playbackRateDone');
4. }
```

## setBitrate9+

支持设备PhonePC/2in1TabletTVWearable

setBitrate(bitrate: number): void

设置比特率，以播放所指定比特率的流媒体资源，当前仅对**HLS/DASH协议网络流**有效。默认情况下，AVPlayer会根据网络连接速度选择合适的比特率。只能在prepared/playing/paused/completed状态调用，可以通过[bitrateDone](arkts-apis-media-avplayer.md#onbitratedone9)事件确认是否生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bitrate | number | 是 | 指定比特率，须通过[availableBitrates](arkts-apis-media-avplayer.md#onavailablebitrates9)事件获得当前HLS/DASH协议网络流可用的比特率列表，如果用户指定的比特率不在此列表中，则播放器将从可用比特率列表中选择最接近的比特率。如果通过availableBitrates事件获得的比特率列表长度为0，则不支持指定比特率，也不会产生bitrateDone回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. let bitrate: number = 96000;
4. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
5. avPlayer.setBitrate(bitrate);
6. }
```

## on('bitrateDone')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'bitrateDone', callback: Callback<number>): void

监听setBitrate生效的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setBitrate生效的事件回调类型，支持的事件：'bitrateDone'，每次调用setBitrate后都会回调此事件。 |
| callback | Callback<number> | 是 | setBitrate生效的事件回调方法，上报生效的比特率。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('bitrateDone', (bitrate:number) => {
4. console.info('bitrateDone called,and bitrate value is:' + bitrate);
5. });
6. }
```

## off('bitrateDone')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'bitrateDone', callback?: Callback<number>): void

取消监听setBitrate生效的事件。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setBitrate生效的事件回调类型，取消注册的事件：'bitrateDone'。 |
| callback | Callback<number> | 否 | setBitrate生效的事件回调方法，上报生效的比特率。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('bitrateDone');
4. }
```

## on('availableBitrates')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'availableBitrates', callback: Callback<Array<number>>): void

监听HLS/DASH协议网络流可用的比特率列表，只会在切换prepared状态后上报。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | HLS/DASH协议网络流可用比特率上报事件回调类型，支持的事件：'availableBitrates'，只会在prepared之后上报一次。 |
| callback | Callback<Array<number>> | 是 | HLS/DASH协议网络流可用比特率上报事件回调方法，使用数组存放支持的比特率。如果数组长度为0，则不支持指定比特率。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function  test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('availableBitrates', (bitrates: Array<number>) => {
4. console.info('availableBitrates called,and availableBitrates length is:' + bitrates.length);
5. });
6. }
```

## off('availableBitrates')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'availableBitrates', callback?: Callback<Array<number>>): void

取消监听HLS/DASH协议网络流可用的比特率列表，调用[prepare](arkts-apis-media-avplayer.md#prepare9)后，上报此事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | HLS/DASH协议网络流可用比特率上报事件回调类型，取消注册的事件：'availableBitrates'。 |
| callback | Callback<Array<number>> | 否 | HLS/DASH协议网络流可用比特率上报事件回调方法，使用数组存放支持的比特率。如果数组长度为0，则不支持指定比特率。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('availableBitrates');
4. }
```

## on('mediaKeySystemInfoUpdate')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'mediaKeySystemInfoUpdate', callback: Callback<Array<drm.MediaKeySystemInfo>>): void

监听mediaKeySystemInfoUpdate事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 版权保护信息更新上报事件回调类型，支持的事件：'mediaKeySystemInfoUpdate'，当播放内容的版权保护信息更新时上报事件。 |
| callback | Callback<Array<drm.[MediaKeySystemInfo](arkts-apis-drm-i.md#mediakeysysteminfo)>> | 是 | 版权保护信息更新上报事件回调方法，上报MediaKeySystemInfo数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { drm } from '@kit.DrmKit';

3. async function test(){
4. let avPlayer = await media.createAVPlayer();
5. avPlayer.on('mediaKeySystemInfoUpdate', (mediaKeySystemInfo: Array<drm.MediaKeySystemInfo>) => {
6. for (let i = 0; i < mediaKeySystemInfo.length; i++) {
7. console.info('mediaKeySystemInfoUpdate happened uuid: ' + mediaKeySystemInfo[i]["uuid"]);
8. console.info('mediaKeySystemInfoUpdate happened pssh: ' + mediaKeySystemInfo[i]["pssh"]);
9. }
10. });
11. }
```

## off('mediaKeySystemInfoUpdate')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'mediaKeySystemInfoUpdate', callback?: Callback<Array<drm.MediaKeySystemInfo>>): void;

取消监听mediaKeySystemInfoUpdate事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 版权保护信息更新上报事件回调类型，取消注册的事件：'mediaKeySystemInfoUpdate'。 |
| callback | Callback<Array<drm.[MediaKeySystemInfo](arkts-apis-drm-i.md#mediakeysysteminfo)>> | 否 | 版权保护信息更新上报事件回调方法，上报版权保护信息数组。如填写该参数，则仅取消注册此回调方法，否则取消注册mediaKeySystemInfoUpdate事件的所有回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('mediaKeySystemInfoUpdate');
4. }
```

## setVolume9+

支持设备PhonePC/2in1TabletTVWearable

setVolume(volume: number): void

设置媒体播放音量，只能在prepared/playing/paused/completed状态调用，可以通过[volumeChange事件](arkts-apis-media-avplayer.md#onvolumechange9)确认是否生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| volume | number | 是 | 指定的相对音量大小，取值范围为[0.00-1.00]，1表示最大音量，即100%。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. let volume: number = 1.0;
4. avPlayer.setVolume(volume);
5. }
```

## on('volumeChange')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'volumeChange', callback: Callback<number>): void

监听setVolume生效的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setVolume生效的事件回调类型，支持的事件：'volumeChange'，每次调用setVolume后都会回调此事件。 |
| callback | Callback<number> | 是 | setVolume生效的事件回调方法，上报生效的媒体音量。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('volumeChange', (vol: number) => {
4. console.info('volumeChange called,and new volume is :' + vol);
5. });
6. }
```

## off('volumeChange')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'volumeChange', callback?: Callback<number>): void

取消监听setVolume生效的事件。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | setVolume生效的事件回调类型，取消注册的事件：'volumeChange'。 |
| callback | Callback<number> | 否 | setVolume生效的事件回调方法，上报生效的媒体音量。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('volumeChange');
4. }
```

## on('endOfStream')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'endOfStream', callback: Callback<void>): void

监听资源播放至结尾的事件；如果用户设置[loop](arkts-apis-media-avplayer.md#属性)=true，播放会跳转至开头重播；如果用户没有设置loop，会通过[stateChange](arkts-apis-media-avplayer.md#onstatechange9)上报completed状态。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 资源播放至结尾的事件回调类型，支持的事件：'endOfStream'，当播放至结尾时会上报此事件。 |
| callback | Callback<void> | 是 | 资源播放至结尾的事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('endOfStream', () => {
4. console.info('endOfStream called');
5. });
6. }
```

## off('endOfStream')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'endOfStream', callback?: Callback<void>): void

取消监听资源播放至结尾的事件。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 资源播放至结尾的事件回调类型，取消注册的事件：'endOfStream'。 |
| callback | Callback<void> | 否 | 资源播放至结尾的事件回调方法。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('endOfStream');
4. }
```

## on('timeUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'timeUpdate', callback: Callback<number>): void

监听资源播放当前时间，单位为毫秒（ms），用于刷新进度条当前位置，默认间隔100ms时间上报，因用户操作（seek）产生的时间变化会立刻上报。

注意

- 直播场景不支持timeUpdate上报。
- 操作（seek）时必须等待seekdone结束才能根据timeUpdate来更新进度条。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 时间更新的回调类型，支持的事件：'timeUpdate'。 |
| callback | Callback<number> | 是 | 回调函数。返回当前时间。 |

**示例1：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('timeUpdate', (time:number) => {
4. console.info('timeUpdate called,and new time is :' + time);
5. });
6. }
```

**示例2：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test() {
2. let avPlayer = await media.createAVPlayer();

4. let isSeeking = false;    // 标记是否正在seek。
5. let seekTargetTime = 0;   // 记录目标时间（单位：毫秒）。

7. // 1.监听seekDone：确认跳转完成。
8. avPlayer.on('seekDone', (seekDoneTime: number) => {
9. console.info('seekDone called, and seek time is: ' + seekDoneTime);
10. isSeeking = false;
11. seekTargetTime = seekDoneTime; // 可选：记录最终定位时间。
12. });

14. // 2.监听timeUpdate：只在seekDone后才更新进度。
15. avPlayer.on('timeUpdate', (time: number) => {
16. // 关键逻辑：只有seekDone之后才允许更新进度条。
17. if (isSeeking) {
18. console.info('seek in progress, ignore timeUpdate');
19. return; // 忽略seek期间的timeUpdate。
20. }

22. // 真正的播放进度更新（seekDone后才生效）。
23. console.info('timeUpdate: ' + time + ' ms');
24. // 此处进行进度条更新。
25. });

27. // 3.模拟seek操作。
28. let seekTime: number = 1000;
29. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至prepared/playing/paused/completed状态后才能调用。
30. avPlayer.seek(seekTime, media.SeekMode.SEEK_PREV_SYNC); // 单位：毫秒。
31. isSeeking = true; // 标记正在seek。
32. }
```

## off('timeUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'timeUpdate', callback?: Callback<number>): void

取消监听资源播放当前时间。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 时间更新的回调类型，取消注册的事件：'timeUpdate'。 |
| callback | Callback<number> | 否 | 回调函数。返回当前时间。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('timeUpdate');
4. }
```

## on('durationUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'durationUpdate', callback: Callback<number>): void

监听资源播放资源的时长，单位为毫秒（ms），用于刷新进度条长度，默认只在prepared上报一次，同时允许一些特殊码流刷新多次时长。

注：直播场景不支持durationUpdate上报。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 时长更新的回调类型，支持的事件：'durationUpdate'。 |
| callback | Callback<number> | 是 | 回调函数。返回资源时长。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('durationUpdate', (duration: number) => {
4. console.info('durationUpdate called,new duration is :' + duration);
5. });
6. }
```

## off('durationUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'durationUpdate', callback?: Callback<number>): void

取消监听资源播放资源的时长。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 时长更新的回调类型，取消注册的事件：'durationUpdate'。 |
| callback | Callback<number> | 否 | 回调函数。返回资源时长。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('durationUpdate');
4. }
```

## on('bufferingUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'bufferingUpdate', callback: OnBufferingUpdateHandler): void

订阅音视频缓存更新事件，仅网络播放支持该订阅事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 播放缓存事件回调类型，支持的事件：'bufferingUpdate'。 |
| callback | [OnBufferingUpdateHandler](arkts-apis-media-t.md#onbufferingupdatehandler12) | 是 | 播放缓存事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('bufferingUpdate', (infoType: media.BufferingInfoType, value: number) => {
4. console.info('bufferingUpdate called,and infoType value is:' + infoType + ', value is :' + value);
5. });
6. }
```

## off('bufferingUpdate')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'bufferingUpdate', callback?: OnBufferingUpdateHandler): void

取消监听音视频缓存更新事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 播放缓存事件回调类型，取消注册的事件：'bufferingUpdate'。 |
| callback | [OnBufferingUpdateHandler](arkts-apis-media-t.md#onbufferingupdatehandler12) | 否 | 播放缓存事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('bufferingUpdate');
4. }
```

## on('startRenderFrame')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'startRenderFrame', callback: Callback<void>): void

订阅视频播放开始首帧渲染的更新事件，仅视频播放支持该订阅事件，该事件仅代表播放服务将第一帧画面送显示模块，实际效果依赖显示服务渲染性能。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 视频播放开始首帧渲染事件回调类型，支持的事件：'startRenderFrame'。 |
| callback | Callback<void> | 是 | 视频播放开始首帧渲染事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('startRenderFrame', () => {
4. console.info('startRenderFrame called');
5. });
6. }
```

## off('startRenderFrame')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'startRenderFrame', callback?: Callback<void>): void

取消监听视频播放开始首帧渲染的更新事件。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 视频播放开始首帧渲染事件回调类型，取消注册的事件：'startRenderFrame'。 |
| callback | Callback<void> | 否 | 视频播放开始首帧渲染事件回调方法。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('startRenderFrame');
4. }
```

## on('videoSizeChange')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'videoSizeChange', callback: OnVideoSizeChangeHandler): void

监听视频播放宽高变化事件，仅视频播放支持该订阅事件，默认只在prepared状态上报一次，但HLS协议码流会在切换分辨率时上报。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 视频播放宽高变化事件回调类型，支持的事件：'videoSizeChange'。 |
| callback | [OnVideoSizeChangeHandler](arkts-apis-media-t.md#onvideosizechangehandler12) | 是 | 视频播放宽高变化事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('videoSizeChange', (width: number, height: number) => {
4. console.info('videoSizeChange called,and width is:' + width + ', height is :' + height);
5. });
6. }
```

## off('videoSizeChange')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'videoSizeChange', callback?: OnVideoSizeChangeHandler): void

取消监听视频播放宽高变化事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 视频播放宽高变化事件回调类型，取消注册的事件：'videoSizeChange'。 |
| callback | [OnVideoSizeChangeHandler](arkts-apis-media-t.md#onvideosizechangehandler12) | 否 | 视频播放宽高变化事件回调方法。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('videoSizeChange');
4. }
```

## on('audioInterrupt')9+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'audioInterrupt', callback: Callback<audio.InterruptEvent>): void

监听音频焦点变化事件，多个音视频资源同时播放时，会根据音频焦点模型[audio.InterruptMode](arkts-apis-audio-e.md#interruptmode9)触发此事件。应用需根据不同焦点变化事件作相应处理。具体可参考[处理音频焦点事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/audio-playback-concurrency)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 音频焦点变化事件回调类型，支持的事件：'audioInterrupt'。 |
| callback | Callback<[audio.InterruptEvent](arkts-apis-audio-i.md#interruptevent9)> | 是 | 音频焦点变化事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { audio } from '@kit.AudioKit';

3. async function test(){
4. let avPlayer = await media.createAVPlayer();
5. avPlayer.on('audioInterrupt', (info: audio.InterruptEvent) => {
6. console.info('audioInterrupt called,and InterruptEvent info is:' + info);
7. });
8. }
```

## off('audioInterrupt')9+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'audioInterrupt', callback?: Callback<audio.InterruptEvent>): void

取消监听音频焦点变化事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 音频焦点变化事件回调类型，取消注册的事件：'audioInterrupt'。 |
| callback | Callback<[audio.InterruptEvent](arkts-apis-audio-i.md#interruptevent9)> | 否 | 音频焦点变化事件回调方法。  从API version 12开始支持此参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('audioInterrupt');
4. }
```

## on('audioOutputDeviceChangeWithInfo')11+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'audioOutputDeviceChangeWithInfo', callback: Callback<audio.AudioStreamDeviceChangeInfo>): void

订阅监听音频流输出设备变化及原因，使用callback方式返回结果。

在订阅此监听时，建议参考[响应音频流输出设备变更](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/audio-output-device-change)自行实现设备连接或者断开时的播放器行为。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'audioOutputDeviceChangeWithInfo'。 |
| callback | Callback<[audio.AudioStreamDeviceChangeInfo](arkts-apis-audio-i.md#audiostreamdevicechangeinfo11)> | 是 | 回调函数，返回当前音频流的输出设备描述信息及变化原因。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3.Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { audio } from '@kit.AudioKit';

3. async function test(){
4. let avPlayer = await media.createAVPlayer();
5. avPlayer.on('audioOutputDeviceChangeWithInfo', (data: audio.AudioStreamDeviceChangeInfo) => {
6. console.info(`${JSON.stringify(data)}`);
7. });
8. }
```

## off('audioOutputDeviceChangeWithInfo')11+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'audioOutputDeviceChangeWithInfo', callback?: Callback<audio.AudioStreamDeviceChangeInfo>): void

取消订阅监听音频流输出设备变化及原因，使用callback方式返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'audioOutputDeviceChangeWithInfo'。 |
| callback | Callback<[audio.AudioStreamDeviceChangeInfo](arkts-apis-audio-i.md#audiostreamdevicechangeinfo11)> | 否 | 回调函数，返回当前音频流的输出设备描述信息及变化原因。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3.Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('audioOutputDeviceChangeWithInfo');
4. }
```

## addSubtitleFromFd12+

支持设备PhonePC/2in1TabletTVWearable

addSubtitleFromFd(fd: number, offset?: number, length?: number): Promise<void>

依据fd为视频添加外挂字幕，当前仅支持与视频资源同时设置（在avplayer设置fdSrc视频资源后设置外挂字幕）。使用Promise方式返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 资源句柄，通过[resourceManager.getRawFd](js-apis-resource-manager.md#getrawfd9)获取。 |
| offset | number | 否 | 资源偏移量，需要基于预置资源的信息输入，非法值会造成字幕频资源解析错误，默认值:0。 |
| length | number | 否 | 资源长度，默认值为文件中从偏移量开始的剩余字节，需要基于预置资源的信息输入，非法值会造成字幕频资源解析错误，默认值:0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 添加外挂字幕addSubtitleFromFd方法的Promise返回值。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit'

3. let avPlayer = await media.createAVPlayer();
4. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
5. let fileDescriptor = await context.resourceManager.getRawFd('xxx.srt');

7. avPlayer.addSubtitleFromFd(fileDescriptor.fd, fileDescriptor.offset, fileDescriptor.length);
```

## addSubtitleFromUrl12+

支持设备PhonePC/2in1TabletTVWearable

addSubtitleFromUrl(url: string): Promise<void>

依据url为视频添加外挂字幕，当前仅支持与视频资源同时设置（在avplayer设置fdSrc视频资源后设置外挂字幕）。使用Promise方式返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| url | string | 是 | 外挂字幕文件地址。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 添加外挂字幕addSubtitleFromUrl方法的Promise返回值。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let fdUrl:string = 'http://xxx.xxx.xxx/xx/index.srt';
3. let avPlayer: media.AVPlayer = await media.createAVPlayer();
4. avPlayer.addSubtitleFromUrl(fdUrl);
5. }
```

## on('subtitleUpdate')12+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'subtitleUpdate', callback: Callback<SubtitleInfo>): void

订阅获取外挂字幕的事件，当有外挂字幕时，会通过订阅的回调方法通知用户。用户只能订阅一个外挂字幕事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'subtitleUpdate'。 |
| callback | Callback<[SubtitleInfo](arkts-apis-media-i.md#subtitleinfo12)> | 是 | 外挂字幕事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('subtitleUpdate', async (info: media.SubtitleInfo) => {
4. if (info) {
5. let text = (!info.text) ? '' : info.text
6. let startTime = (!info.startTime) ? 0 : info.startTime
7. let duration = (!info.duration) ? 0 : info.duration
8. console.info('subtitleUpdate info: text=' + text + ' startTime=' + startTime +' duration=' + duration);
9. } else {
10. console.info('subtitleUpdate info is null');
11. }
12. });
13. }
```

## off('subtitleUpdate')12+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'subtitleUpdate', callback?: Callback<SubtitleInfo>): void

取消订阅获取外挂字幕的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'subtitleUpdate'。 |
| callback | function | 否 | 取消外挂字幕事件的回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('subtitleUpdate');
4. }
```

## on('trackChange')12+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'trackChange', callback: OnTrackChangeHandler): void

订阅获取轨道变更的事件，当播放的轨道变更时，会通过订阅的回调方法通知用户。用户只能订阅一个轨道变更事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'trackChange'。 |
| callback | [OnTrackChangeHandler](arkts-apis-media-t.md#ontrackchangehandler12) | 是 | 轨道变更事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('trackChange', (index: number, isSelect: boolean) => {
4. console.info('trackChange info: index=' + index + ' isSelect=' + isSelect);
5. });
6. }
```

## off('trackChange')12+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'trackChange', callback?: OnTrackChangeHandler): void

取消订阅获取轨道变更的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'trackChange'。 |
| callback | [OnTrackChangeHandler](arkts-apis-media-t.md#ontrackchangehandler12) | 否 | 取消轨道变更事件的回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('trackChange');
4. }
```

## on('trackInfoUpdate')12+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'trackInfoUpdate', callback: Callback<Array<MediaDescription>>): void

订阅获取轨道信息更新的事件，当播放的轨道有更新时，会通过订阅的回调方法通知用户。用户只能订阅一个轨道变更事件的回调方法，当用户重复订阅时，以最后一次订阅的回调接口为准。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'trackInfoUpdate'。 |
| callback | Callback<Array<[MediaDescription](arkts-apis-media-i.md#mediadescription8)>> | 是 | 轨道信息更新事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('trackInfoUpdate', (info: Array<media.MediaDescription>) => {
4. if (info) {
5. for (let i = 0; i < info.length; i++) {
6. let propertyIndex: Object = info[i][media.MediaDescriptionKey.MD_KEY_TRACK_INDEX];
7. let propertyType: Object = info[i][media.MediaDescriptionKey.MD_KEY_TRACK_TYPE];
8. console.info('track info: index=' + propertyIndex + ' tracktype=' + propertyType);
9. }
10. } else {
11. console.info('track info is null');
12. }
13. });
14. }
```

## off('trackInfoUpdate')12+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'trackInfoUpdate', callback?: Callback<Array<MediaDescription>>): void

取消订阅获取轨道变更的事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'trackInfoUpdate'。 |
| callback | Callback<Array<[MediaDescription](arkts-apis-media-i.md#mediadescription8)>> | 否 | 取消轨道信息更新事件的回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('trackInfoUpdate');
4. }
```

## on('amplitudeUpdate')13+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'amplitudeUpdate', callback: Callback<Array<number>>): void

订阅音频最大电平值，音频资源播放时定时上报。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'amplitudeUpdate'。 |
| callback | Callback<Array<number>> | 是 | 音频最大电平值更新事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('amplitudeUpdate', (value: Array<number>) => {
4. console.info(`amplitudeUpdate called,and amplitudeUpdate = ${value}`);
5. });
6. }
```

## off('amplitudeUpdate')13+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'amplitudeUpdate', callback?: Callback<Array<number>>): void

取消订阅获取音频最大电平值事件。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'amplitudeUpdate'。 |
| callback | Callback<Array<number>> | 否 | 取消音频最大电平值更新事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('amplitudeUpdate');
4. }
```

## on('seiMessageReceived')18+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'seiMessageReceived', payloadTypes: Array<number>, callback: OnSeiMessageHandle): void

订阅获取SEI信息事件，仅适用于HTTP-FLV直播，视频流中包含SEI信息时上报。需在prepare之前订阅，当用户重复订阅时，以最后一次订阅的回调接口为准。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'seiMessageReceived'。 |
| payloadTypes | Array<number> | 是 | SEI信息的订阅负载类型数组。当前仅支持负载类型为5，即payloadType = 5。 |
| callback | [OnSeiMessageHandle](arkts-apis-media-t.md#onseimessagehandle18) | 是 | 用于监听SEI信息事件的回调函数，接收订阅的负载类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { util } from '@kit.ArkTS';

3. async function test(){
4. let avPlayer = await media.createAVPlayer();

6. avPlayer.on('seiMessageReceived', [5], (messages: Array<media.SeiMessage>, playbackPosition?: number) =>
7. {
8. console.info('seiMessageReceived playbackPosition ' + playbackPosition);

10. for (let key = 0; key < messages.length; key++) {
11. console.info('seiMessageReceived messages payloadType ' + messages[key].payloadType + ' payload size ' + messages[key].payload.byteLength);

13. let textDecoder = util.TextDecoder.create("utf-8",{ignoreBOM: true});
14. let ab = messages[key]?.payload?.slice(16, messages[key].payload.byteLength);
15. let result: Uint8Array = new Uint8Array(ab);
16. let retStr: string = textDecoder.decodeToString(result);
17. console.info('seiMessageReceived messages payload ' + retStr);
18. }
19. });
20. }
```

## off('seiMessageReceived')18+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'seiMessageReceived', payloadTypes?: Array<number>, callback?: OnSeiMessageHandle): void

取消订阅获取SEI信息事件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'seiMessageReceived'。 |
| payloadTypes | Array<number> | 否 | SEI信息的订阅负载类型。 |
| callback | [OnSeiMessageHandle](arkts-apis-media-t.md#onseimessagehandle18) | 否 | 用于监听SEI信息事件的回调函数，接收订阅的负载类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('seiMessageReceived');
4. }
```

## setSuperResolution18+

支持设备PhonePC/2in1TabletTVWearable

setSuperResolution(enabled: boolean) : Promise<void>

动态开启/关闭超分算法，可以在 'initialized' | 'prepared' | 'playing' | 'paused' | 'completed' | 'stopped' 状态调用。使用Promise方式返回结果。

在调用[prepare()](arkts-apis-media-avplayer.md#prepare9)前先通过[PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12)使能超分。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 表示是否开启超分。true表示开启超分，false表示关闭超分。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 开启/关闭超分setSuperResolution方法的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400102 | Operation not allowed. Return by promise. |
| 5410003 | Super-resolution not supported. Return by promise. |
| 5410004 | Missing enable super-resolution feature in [PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12). Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized/prepared/playing/paused/completed/stopped状态后才能调用。
4. avPlayer.setSuperResolution(true);
5. }
```

## setVideoWindowSize18+

支持设备PhonePC/2in1TabletTVWearable

setVideoWindowSize(width: number, height: number) : Promise<void>

动态设置超分算法的输出分辨率，可以在 'initialized' | 'prepared' | 'playing' | 'paused' | 'completed' | 'stopped' 状态调用。使用Promise方式返回结果。输入参数须在 320x320 ~ 1920x1080 范围内，单位为像素。

在调用[prepare()](arkts-apis-media-avplayer.md#prepare9)前先通过[PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12)使能超分。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | 超分算法的目标输出视频宽度，取值范围为[320-1920]，单位为像素。 |
| height | number | 是 | 超分算法的目标输出视频高度，取值范围为[320-1080]，单位为像素。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 配置超分目标输出分辨率setVideoWindowSize方法的Promise返回值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Return by promise. |
| 5400102 | Operation not allowed. Return by promise. |
| 5410003 | Super-resolution not supported. Return by promise. |
| 5410004 | Missing enable super-resolution feature in [PlaybackStrategy](arkts-apis-media-i.md#playbackstrategy12). Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. // 此处仅为示意，实际开发中需要在stateChange事件成功触发至initialized/prepared/playing/paused/completed/stopped状态后才能调用。
4. avPlayer.setVideoWindowSize(1920, 1080);
5. }
```

## on('superResolutionChanged')18+

支持设备PhonePC/2in1TabletTVWearable

on(type:'superResolutionChanged', callback: OnSuperResolutionChanged): void

订阅监听超分算法开启/关闭事件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'superResolutionChanged'，当超分算法开启/关闭状态变化时，触发该事件。 |
| callback | [OnSuperResolutionChanged](arkts-apis-media-t.md#onsuperresolutionchanged-18) | 是 | 超分开关事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.on('superResolutionChanged', (enabled: boolean) => {
4. console.info('superResolutionChanged called, and enabled is:' + enabled);
5. });
6. }
```

## off('superResolutionChanged')18+

支持设备PhonePC/2in1TabletTVWearable

off(type:'superResolutionChanged', callback?: OnSuperResolutionChanged): void

取消监听超分算法开启/关闭事件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Media.AVPlayer

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为：'superResolutionChanged'，当超分算法开启/关闭状态变化时，触发该事件。 |
| callback | [OnSuperResolutionChanged](arkts-apis-media-t.md#onsuperresolutionchanged-18) | 否 | 超分开关事件回调方法。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. async function test(){
2. let avPlayer = await media.createAVPlayer();
3. avPlayer.off('superResolutionChanged');
4. }
```
