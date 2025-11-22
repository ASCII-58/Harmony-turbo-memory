---
title: Interface (AVScreenCaptureRecorder)-@ohos.multimedia.media (媒体服务)-ArkTS API-Media
  Kit（媒体服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-media-avscreencapturerecorder
generated: '2025-10-18 13:24:04'
---

说明

- 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 12开始支持。

屏幕录制管理类，用于进行屏幕录制。在调用AVScreenCaptureRecorder的方法前，需要先通过[createAVScreenCaptureRecorder()](arkts-apis-media-f.md#mediacreateavscreencapturerecorder12)创建一个AVScreenCaptureRecorder实例。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { media }
from '@kit.MediaKit';
```

## init12+

支持设备PhonePC/2in1TabletTV

init(config: AVScreenCaptureRecordConfig): Promise<void>

进行录屏初始化，设置录屏参数。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| config | [AVScreenCaptureRecordConfig](arkts-apis-media-i.md#avscreencapturerecordconfig12) | 是 | 配置屏幕录制的相关参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. Return by promise. |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs } from '@kit.CoreFileKit';

4. public getFileFd(): number {
5. let filesDir = '/data/storage/el2/base/haps';
6. let file = fs.openSync(filesDir + '/screenCapture.mp4', fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
7. return file.fd;
8. }

10. let avCaptureConfig: media.AVScreenCaptureRecordConfig = {
11. fd: this.getFileFd(), // 文件需要先由调用者创建，通常是MP4文件，赋予写权限，将文件fd传给此参数。
12. frameWidth: 640,
13. frameHeight: 480
14. // 补充其他参数。
15. };

17. avScreenCaptureRecorder.init(avCaptureConfig).then(() => {
18. console.info('Succeeded in initing avScreenCaptureRecorder');
19. }).catch((err: BusinessError) => {
20. console.error(`Failed to init avScreenCaptureRecorder. Code: ${err.code}, message: ${err.message}`);
21. });
```

## startRecording12+

支持设备PhonePC/2in1TabletTV

startRecording(): Promise<void>

开始录屏。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avScreenCaptureRecorder.startRecording().then(() => {
4. console.info('Succeeded in starting avScreenCaptureRecorder');
5. }).catch((err: BusinessError) => {
6. console.error(`Failed to start avScreenCaptureRecorder. Code: ${err.code}, message: ${err.message}`);
7. });
```

## stopRecording12+

支持设备PhonePC/2in1TabletTV

stopRecording(): Promise<void>

结束录屏。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avScreenCaptureRecorder.stopRecording().then(() => {
4. console.info('Succeeded in stopping avScreenCaptureRecorder');
5. }).catch((err: BusinessError) => {
6. console.error(`Failed to stop avScreenCaptureRecorder. Code: ${err.code}, message: ${err.message}`);
7. });
```

## skipPrivacyMode12+

支持设备PhonePC/2in1TabletTV

skipPrivacyMode(windowIDs: Array<number>): Promise<void>

录屏时，应用可对本应用的隐私窗口做安全豁免。使用Promise异步回调。

如录屏时，用户在本应用进行输入密码等操作，应用不会进行黑屏处理。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| windowIDs | Array<number> | 是 | 需要豁免隐私的窗口列表，包括主窗口id和子窗口id，窗口属性获取方法可以参考[窗口API引用](arkts-apis-window-window.md#getwindowproperties9)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let windowIDs = [];
4. avScreenCaptureRecorder.skipPrivacyMode(windowIDs).then(() => {
5. console.info('Succeeded in skipping privacy mode');
6. }).catch((err: BusinessError) => {
7. console.error(`Failed to skip privacy mode. Code: ${err.code}, message: ${err.message}`);
8. });
```

## setMicEnabled12+

支持设备PhonePC/2in1TabletTV

setMicEnabled(enable: boolean): Promise<void>

设置麦克风开关。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 麦克风开关控制，true代表麦克风打开，false代表麦克风关闭。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avScreenCaptureRecorder.setMicEnabled(true).then(() => {
4. console.info('Succeeded in setMicEnabled avScreenCaptureRecorder');
5. }).catch((err: BusinessError) => {
6. console.error(`Failed to setMicEnabled avScreenCaptureRecorder. Code: ${err.code}, message: ${err.message}`);
7. });
```

## release12+

支持设备PhonePC/2in1TabletTV

release(): Promise<void>

释放录屏。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 5400103 | IO error. Return by promise. |
| 5400105 | Service died. Return by promise. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. avScreenCaptureRecorder.release().then(() => {
4. console.info('Succeeded in releasing avScreenCaptureRecorder');
5. }).catch((err: BusinessError) => {
6. console.error(`Failed to release avScreenCaptureRecorder. Code: ${err.code}, message: ${err.message}`);
7. });
```

## on('stateChange')12+

支持设备PhonePC/2in1TabletTV

on(type: 'stateChange', callback: Callback<AVScreenCaptureStateCode>): void

订阅录屏状态切换的事件，当状态发生的时候，会通过订阅的回调通知用户。用户只能订阅一个状态切换的回调方法，重复订阅时，以最后一次订阅的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 状态切换事件回调类型，支持的事件：'stateChange'。 |
| callback | Callback<[AVScreenCaptureStateCode](arkts-apis-media-e.md#avscreencapturestatecode12)> | 是 | 状态切换事件回调方法，[AVScreenCaptureStateCode](arkts-apis-media-e.md#avscreencapturestatecode12)表示切换到的状态。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avScreenCaptureRecorder.on('stateChange', (state: media.AVScreenCaptureStateCode) => {
2. console.info('avScreenCaptureRecorder stateChange to ' + state);
3. });
```

## on('error')12+

支持设备PhonePC/2in1TabletTV

on(type: 'error', callback: ErrorCallback): void

订阅AVScreenCaptureRecorder的错误事件，用户可以根据应用自身逻辑对错误事件进行处理。用户只能订阅一个错误事件的回调方法，重复订阅时，以最后一次订阅的回调接口为准。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 错误事件回调类型，支持的事件：'error'。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 录屏错误事件回调方法。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)和[媒体错误码](errorcode-media.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | permission denied. |
| 5400103 | IO error. Return by ErrorCallback. |
| 5400105 | Service died. Return by ErrorCallback. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avScreenCaptureRecorder.on('error', (err: BusinessError) => {
2. console.error(`avScreenCaptureRecorder Code: ${err.code}, message: ${err.message}`);
3. });
```

## off('stateChange')12+

支持设备PhonePC/2in1TabletTV

off(type: 'stateChange', callback?: Callback<AVScreenCaptureStateCode>): void

取消订阅状态切换回调事件。用户可以指定填入状态切换的回调方法来取消订阅。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 状态切换事件回调类型，支持的事件：'stateChange'。 |
| callback | Callback<[AVScreenCaptureStateCode](arkts-apis-media-e.md#avscreencapturestatecode12)> | 否 | 状态切换事件回调方法，[AVScreenCaptureStateCode](arkts-apis-media-e.md#avscreencapturestatecode12)表示切换到的状态，不填此参数则会取消最后一次订阅事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avScreenCaptureRecorder.off('stateChange');
```

## off('error')12+

支持设备PhonePC/2in1TabletTV

off(type: 'error', callback?: ErrorCallback): void

取消订阅错误回调事件。用户可以指定填入错误回调方法来取消订阅。

**系统能力：** SystemCapability.Multimedia.Media.AVScreenCapture

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 状态切换事件回调类型，支持的事件：'error'。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 否 | 录屏错误事件回调方法，不填此参数则会取消最后一次订阅事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. avScreenCaptureRecorder.off('error');
```
