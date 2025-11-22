---
title: Interface (FocusQuery)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-focusquery
generated: '2025-10-18 12:57:47'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface的起始版本为API version 12。接口在API version 12发生兼容变更，保留了内层元素的起始版本信息，会出现外层元素@since版本号大于内层元素的情况，不影响接口使用。

提供了查询是否支持当前对焦模式的方法。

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

## isFocusModeSupported11+

支持设备PhonePC/2in1TabletTV

isFocusModeSupported(afMode: FocusMode): boolean

检测对焦模式是否支持。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| afMode | [FocusMode](arkts-apis-camera-e.md#focusmode) | 是 | 指定的焦距模式。传参为null或者undefined，作为0处理，手动对焦模式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 检测对焦模式是否支持。true表示支持，false表示不支持。接口调用失败会返回相应错误码，错误码类型[CameraErrorCode](arkts-apis-camera-e.md#cameraerrorcode)。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400103 | Session not config, only throw in session usage. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. function isFocusModeSupported(photoSession: camera.PhotoSession): boolean {
4. let status: boolean = false;
5. try {
6. status = photoSession.isFocusModeSupported(camera.FocusMode.FOCUS_MODE_AUTO);
7. } catch (error) {
8. // 失败返回错误码error.code并处理。
9. let err = error as BusinessError;
10. console.error(`The isFocusModeSupported call failed. error code: ${err.code}`);
11. }
12. return status;
13. }
```
