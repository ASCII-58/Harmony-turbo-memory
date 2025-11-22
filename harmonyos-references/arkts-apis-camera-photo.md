---
title: Interface (Photo)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-photo
generated: '2025-10-18 12:58:08'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 11开始支持。

全质量图对象。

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

## 属性

支持设备PhonePC/2in1TabletTV

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| main11+ | [image.Image](arkts-apis-image-image.md) | 否 | 否 | 全质量图Image。 |

## release11+

支持设备PhonePC/2in1TabletTV

release(): Promise<void>

释放输出资源。使用Promise异步回调。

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
1. async function releasePhoto(photo: camera.Photo): Promise<void> {
2. await photo.release();
3. }
```
