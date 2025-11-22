---
title: Interface (AutoDeviceSwitchQuery)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera
  Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-autodeviceswitchquery
generated: '2025-10-18 12:56:11'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 13开始支持。

自动切换镜头查询类，用于查询设备是否支持自动切换镜头。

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

## isAutoDeviceSwitchSupported13+

支持设备PhonePC/2in1TabletTV

isAutoDeviceSwitchSupported(): boolean

查询设备是否支持自动切换镜头能力。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否支持自动切换镜头，true为支持，false为不支持。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function isAutoDeviceSwitchSupported(session: camera.PhotoSession): boolean {
2. let isSupported = false;
3. isSupported = session.isAutoDeviceSwitchSupported();
4. return isSupported;
5. }
```
