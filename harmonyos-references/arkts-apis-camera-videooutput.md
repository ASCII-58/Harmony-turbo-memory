---
title: Interface (VideoOutput)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-videooutput
generated: '2025-10-18 12:58:59'
---

说明

本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

录像会话中使用的输出信息，继承[CameraOutput](arkts-apis-camera-cameraoutput.md)。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { camera }
from '@kit.CameraKit';
```

## start

支持设备PhonePC/2in1TabletTV

start(callback: AsyncCallback<void>): void

启动录制，通过注册回调函数获取结果。使用callback异步回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当启动录制成功，err为undefined，否则为错误对象。错误码类型[CameraErrorCode](arkts-apis-camera-e.md#cameraerrorcode)。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400103 | Session not config. |
| 7400201 | Camera service fatal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function startVideoOutput(videoOutput: camera.VideoOutput): void {
4. videoOutput.start((err: BusinessError) => {
5. if (err.code) {
6. console.error(`Failed to start the video output, error code: ${err.code}.`);
7. return;
8. }
9. console.info('Callback invoked to indicate the video output start success.');
10. });
11. }
```

## start

支持设备PhonePC/2in1TabletTV

start(): Promise<void>

启动录制。使用Promise异步回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400103 | Session not config. |
| 7400201 | Camera service fatal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function startVideoOutput(videoOutput: camera.VideoOutput): void {
4. videoOutput.start().then(() => {
5. console.info('Promise returned to indicate that start method execution success.');
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to video output start, error code: ${error.code}.`);
8. });
9. }
```

## stop

支持设备PhonePC/2in1TabletTV

stop(callback: AsyncCallback<void>): void

结束录制，通过注册回调函数获取结果。使用callback异步回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当结束录制成功，err为undefined，否则为错误对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function stopVideoOutput(videoOutput: camera.VideoOutput): void {
2. videoOutput.stop(() => {
3. console.info('Callback invoked to indicate the video output stop success.');
4. });
5. }
```

## stop

支持设备PhonePC/2in1TabletTV

stop(): Promise<void>

结束录制。使用Promise异步回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function stopVideoOutput(videoOutput: camera.VideoOutput): void {
4. videoOutput.stop().then(() => {
5. console.info('Promise returned to indicate that stop method execution success.');
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to video output stop, error code: ${error.code}.`);
8. });
9. }
```

## on('frameStart')

支持设备PhonePC/2in1TabletTV

on(type: 'frameStart', callback: AsyncCallback<void>): void

监听录像开始，通过注册回调函数获取结果。使用callback异步回调。

说明

当前注册监听接口，不支持在on监听的回调方法里，调用off注销回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'frameStart'，videoOutput创建成功后可监听。底层第一次曝光时触发该事件并返回。 |
| callback | AsyncCallback<void> | 是 | 回调函数，用于获取结果。 只要有该事件返回就证明录像开始。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function callback(err: BusinessError): void {
4. if (err.code) {
5. console.error(`Callback Error, errorCode: ${err.code}`);
6. return;
7. }
8. console.info('Video frame started');
9. }

11. function registerVideoOutputFrameStart(videoOutput: camera.VideoOutput): void {
12. videoOutput.on('frameStart', callback);
13. }
```

## off('frameStart')

支持设备PhonePC/2in1TabletTV

off(type: 'frameStart', callback?: AsyncCallback<void>): void

注销监听录像开始。

说明

当前注册监听接口，不支持在on监听的回调方法里，调用off注销回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'frameStart'，videoOutput创建成功后可监听。 |
| callback | AsyncCallback<void> | 否 | 回调函数，如果指定参数则取消对应callback（callback对象不可是匿名函数），否则取消所有callback。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function unregisterVideoOutputFrameStart(videoOutput: camera.VideoOutput): void {
2. videoOutput.off('frameStart');
3. }
```

## on('frameEnd')

支持设备PhonePC/2in1TabletTV

on(type: 'frameEnd', callback: AsyncCallback<void>): void

监听录像结束，通过注册回调函数获取结果。使用callback异步回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'frameEnd'，videoOutput创建成功后可监听。录像完全结束最后一帧时触发该事件并返回。 |
| callback | AsyncCallback<void> | 是 | 回调函数，用于获取结果。 只要有该事件返回就证明录像结束。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function callback(err: BusinessError): void {
4. if (err.code) {
5. console.error(`Callback Error, errorCode: ${err.code}`);
6. return;
7. }
8. console.info('Video frame ended');
9. }

11. function registerVideoOutputFrameEnd(videoOutput: camera.VideoOutput): void {
12. videoOutput.on('frameEnd', callback);
13. }
```

## off('frameEnd')

支持设备PhonePC/2in1TabletTV

off(type: 'frameEnd', callback?: AsyncCallback<void>): void

注销监听录像结束。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'frameEnd'，videoOutput创建成功后可监听。 |
| callback | AsyncCallback<void> | 否 | 回调函数，如果指定参数则取消对应callback（callback对象不可是匿名函数），否则取消所有callback。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function unregisterVideoOutputFrameEnd(videoOutput: camera.VideoOutput): void {
2. videoOutput.off('frameEnd');
3. }
```

## on('error')

支持设备PhonePC/2in1TabletTV

on(type: 'error', callback: ErrorCallback): void

监听录像输出发生错误，通过注册回调函数获取结果。使用callback异步回调。

说明

当前注册监听接口，不支持在on监听的回调方法里，调用off注销回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'error'，videoOutput创建成功后可监听。录像接口调用出现错误时触发该事件并返回对应错误码，比如调用[start](arkts-apis-camera-videooutput.md#start-1)，[CameraOutput.release](arkts-apis-camera-cameraoutput.md#release-1)接口时出现错误返回对应错误信息。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 回调函数，用于获取错误信息。返回错误码，错误码类型[CameraErrorCode](arkts-apis-camera-e.md#cameraerrorcode)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function callback(err: BusinessError): void {
4. console.error(`Video output error code: ${err.code}`);
5. }

7. function registerVideoOutputError(videoOutput: camera.VideoOutput): void {
8. videoOutput.on('error', callback);
9. }
```

## off('error')

支持设备PhonePC/2in1TabletTV

off(type: 'error', callback?: ErrorCallback): void

注销监听录像输出发生错误。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'error'，photoOutput创建成功后可监听。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 否 | 回调函数，如果指定参数则取消对应callback（callback对象不可是匿名函数），否则取消所有callback。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function unregisterVideoOutputError(videoOutput: camera.VideoOutput): void {
2. videoOutput.off('error');
3. }
```

## getSupportedFrameRates12+

支持设备PhonePC/2in1TabletTV

getSupportedFrameRates(): Array<FrameRateRange>

查询支持的帧率范围。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[FrameRateRange](arkts-apis-camera-i.md#frameraterange)> | 支持的帧率范围列表 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function getSupportedFrameRates(videoOutput: camera.VideoOutput): Array<camera.FrameRateRange> {
2. let supportedFrameRatesArray: Array<camera.FrameRateRange> = videoOutput.getSupportedFrameRates();
3. return supportedFrameRatesArray;
4. }
```

## setFrameRate12+

支持设备PhonePC/2in1TabletTV

setFrameRate(minFps: number, maxFps: number): void

设置录像流帧率范围，设置的范围必须在支持的帧率范围内。

进行设置前，可通过[getSupportedFrameRates](arkts-apis-camera-videooutput.md#getsupportedframerates12)查询支持的帧率范围。

说明

仅在[PhotoSession](arkts-apis-camera-photosession.md)或[VideoSession](arkts-apis-camera-videosession.md)模式下支持。

接口调用前，先调用[getActiveFrameRate](arkts-apis-camera-videooutput.md#getactiveframerate12)接口查询当前VideoSession的帧率，若下发的帧率与当前帧率相等，则下发的帧率不会生效。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| minFps | number | 是 | 最小帧率，单位：fps。当传入的最大值小于最小值时，传参异常，接口不生效。 |
| maxFps | number | 是 | 最大帧率，单位：fps。当传入的最小值大于最大值时，传参异常，接口不生效。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400101 | Parameter missing or parameter type incorrect. |
| 7400110 | Unresolved conflicts with current configurations. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function setFrameRateRange(videoOutput: camera.VideoOutput, frameRateRange: Array<number>): void {
2. videoOutput.setFrameRate(frameRateRange[0], frameRateRange[1]);
3. }
```

## getActiveFrameRate12+

支持设备PhonePC/2in1TabletTV

getActiveFrameRate(): FrameRateRange

获取已设置的帧率范围。

使用[setFrameRate](arkts-apis-camera-videooutput.md#setframerate12)对录像流设置过帧率后可查询。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [FrameRateRange](arkts-apis-camera-i.md#frameraterange) | 帧率范围 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function getActiveFrameRate(videoOutput: camera.VideoOutput): camera.FrameRateRange {
2. let activeFrameRate: camera.FrameRateRange = videoOutput.getActiveFrameRate();
3. return activeFrameRate;
4. }
```

## getActiveProfile12+

支持设备PhonePC/2in1TabletTV

getActiveProfile(): VideoProfile

获取当前生效的配置信息。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VideoProfile](arkts-apis-camera-i.md#videoprofile) | 当前生效的配置信息 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400201 | Camera service fatal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function testGetActiveProfile(videoOutput: camera.VideoOutput): camera.Profile | undefined {
4. let activeProfile: camera.VideoProfile | undefined = undefined;
5. try {
6. activeProfile = videoOutput.getActiveProfile();
7. } catch (error) {
8. // 失败返回错误码error.code并处理。
9. let err = error as BusinessError;
10. console.error(`The videoOutput.getActiveProfile call failed. error code: ${err.code}`);
11. }
12. return activeProfile;
13. }
```

## isMirrorSupported15+

支持设备PhonePC/2in1TabletTV

isMirrorSupported(): boolean

查询是否支持镜像录像。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回是否支持镜像录像，true表示支持，false表示不支持。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function testIsMirrorSupported(videoOutput: camera.VideoOutput): boolean {
2. let isSupported: boolean = videoOutput.isMirrorSupported();
3. return isSupported;
4. }
```

## enableMirror15+

支持设备PhonePC/2in1TabletTV

enableMirror(enabled: boolean): void

启用/关闭镜像录像。

- 调用该接口前，需要通过[isMirrorSupported](arkts-apis-camera-videooutput.md#ismirrorsupported15)查询是否支录像镜像功能。
- 启用/关闭录像镜像后，需要通过[getVideoRotation](arkts-apis-camera-videooutput.md#getvideorotation12)获取录像旋转角度以及[updateRotation](arkts-apis-media-avrecorder.md#updaterotation12)更新旋转角度。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 启用/关闭镜像录像。true为开启镜像录像，false为关闭镜像录像。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400101 | Parameter missing or parameter type incorrect. |
| 7400103 | Session not config. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { camera } from '@kit.CameraKit';
2. import { media } from '@kit.MediaKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. function enableMirror(videoOutput: camera.VideoOutput, mirrorMode: boolean, aVRecorder: media.AVRecorder, deviceDegree : number): void {
6. try {
7. videoOutput.enableMirror(mirrorMode);
8. aVRecorder.updateRotation(videoOutput.getVideoRotation(deviceDegree));
9. } catch (error) {
10. let err = error as BusinessError;
11. }
12. }
```

## getVideoRotation12+

支持设备PhonePC/2in1TabletTV

getVideoRotation(deviceDegree: number): ImageRotation

获取录像旋转角度。

- 设备自然方向：设备默认使用方向，手机为竖屏（充电口向下）。
- 相机镜头角度：值等于相机图像顺时针旋转到设备自然方向的角度，手机后置相机传感器是横屏安装的，所以需要顺时针旋转90度到设备自然方向。
- 屏幕显示方向：需要屏幕显示的图片左上角为第一个像素点为坐标原点。锁屏时与自然方向一致。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| deviceDegree | number | 是 | 设备旋转角度，单位度，取值范围0-360。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ImageRotation](arkts-apis-camera-e.md#imagerotation) | 获取录像旋转角度。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400101 | Parameter missing or parameter type incorrect. |
| 7400201 | Camera service fatal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { camera } from '@kit.CameraKit';
2. import { Decimal } from '@kit.ArkTS';
3. import { sensor } from '@kit.SensorServiceKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. async function getVideoRotation(videoOutput: camera.VideoOutput): Promise<camera.ImageRotation> {
7. let deviceDegree = await getDeviceDegree();
8. let videoRotation: camera.ImageRotation = camera.ImageRotation.ROTATION_0;
9. try {
10. videoRotation = videoOutput.getVideoRotation(deviceDegree);
11. } catch (error) {
12. let err = error as BusinessError;
13. console.error('Failed to get video rotation: ' + JSON.stringify(err));
14. }
15. return videoRotation;
16. }

18. // 获取设备旋转角度
19. function getDeviceDegree(): Promise<number> {
20. return new Promise<number>((resolve) => {
21. try {
22. sensor.once(sensor.SensorId.GRAVITY, (data: sensor.GravityResponse) => {
23. console.info('Succeeded in invoking once. X-coordinate component: ' + data.x);
24. console.info('Succeeded in invoking once. Y-coordinate component: ' + data.y);
25. console.info('Succeeded in invoking once. Z-coordinate component: ' + data.z);
26. let x = data.x;
27. let y = data.y;
28. let z = data.z;
29. let deviceDegree: number;
30. if ((x * x + y * y) * 3 < z * z) {
31. deviceDegree = -1;
32. } else {
33. let sd: Decimal = Decimal.atan2(y, -x);
34. let sc: Decimal = Decimal.round(Number(sd) / 3.141592653589 * 180)
35. deviceDegree = 90 - Number(sc);
36. deviceDegree = deviceDegree >= 0 ? deviceDegree% 360 : deviceDegree% 360 + 360;
37. }
38. resolve(deviceDegree);
39. });
40. } catch (error) {
41. let err = error as BusinessError;
42. console.error('Failed to register gravity sensor: ' + JSON.stringify(err));
43. resolve(-1); // 异常时返回默认值
44. }
45. });
46. }
```
