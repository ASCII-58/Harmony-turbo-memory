---
title: Interface (ControlCenterQuery)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera
  Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-controlcenterquery
generated: '2025-10-18 12:57:17'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 20开始支持。

控制中心类，用于查询是否支持相机控制器。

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

## isControlCenterSupported20+

支持设备PhonePC/2in1TabletTV

isControlCenterSupported(): boolean

查询是否支持相机控制器。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回是否支持相机控制器。true表示支持，false表示不支持。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function isControlCenterSupported(videoSession: camera.VideoSession): boolean {
2. let isSupported: boolean = videoSession.isControlCenterSupported();
3. return isSupported;
4. }
```

## getSupportedEffectTypes20+

支持设备PhonePC/2in1TabletTV

getSupportedEffectTypes(): Array<ControlCenterEffectType>

查询相机控制器支持的效果类型。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[ControlCenterEffectType](arkts-apis-camera-e.md#controlcentereffecttype20)> | 支持的效果类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function getSupportedEffectTypes(videoSession: camera.VideoSession): Array<camera.ControlCenterEffectType> {
2. let effectTypes: Array<camera.ControlCenterEffectType> = [];
3. effectTypes = videoSession.getSupportedEffectTypes();
4. return effectTypes;
5. }
```
