---
title: Functions-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-f
generated: '2025-10-18 12:56:06'
---

说明

本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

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

## camera.getCameraManager

支持设备PhonePC/2in1TabletTV

getCameraManager(context: Context): CameraManager

获取相机管理器实例，同步返回结果。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-application-context.md) | 是 | 应用上下文。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraManager](arkts-apis-camera-cameramanager.md) | 相机管理器。 |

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
1. import { common } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. function getCameraManager(context: common.BaseContext): camera.CameraManager | undefined {
5. let cameraManager: camera.CameraManager | undefined = undefined;
6. try {
7. cameraManager = camera.getCameraManager(context);
8. } catch (error) {
9. let err = error as BusinessError;
10. console.error(`The getCameraManager call failed. error code: ${err.code}`);
11. }
12. return cameraManager;
13. }
```
