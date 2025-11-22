---
title: Interface (MacroQuery)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-macroquery
generated: '2025-10-18 12:57:51'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 19开始支持。

提供查询设备是否支持相机微距拍摄的方法。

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

## isMacroSupported19+

支持设备PhonePC/2in1TabletTV

isMacroSupported(): boolean

检测当前状态下是否支持微距能力，需要在CaptureSession调用[commitConfig](arkts-apis-camera-session.md#commitconfig11)之后进行调用。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回是否支持微距能力。true表示支持，false表示不支持。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function isMacroSupported(photoSession: camera.PhotoSession): boolean {
2. let isSupported: boolean = photoSession.isMacroSupported();
3. return isSupported;
4. }
```
