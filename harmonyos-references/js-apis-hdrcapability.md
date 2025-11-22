---
title: '@ohos.graphics.hdrCapability (HDR能力)-ArkTS API-ArkGraphics 2D（方舟2D图形服务）-图形
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-hdrcapability
generated: '2025-10-18 14:21:30'
---

本模块提供HDR（高动态显示范围）能力涉及到的相关枚举类型。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { hdrCapability }
from '@kit.ArkGraphics2D';
```

## HDRFormat

支持设备PhonePC/2in1TabletTV

HDR格式枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Graphic.Graphic2D.ColorManager.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 不支持HDR类型。 |
| VIDEO_HLG | 1 | 支持视频的HLG格式。 |
| VIDEO_HDR10 | 2 | 支持视频的HDR10格式。 |
| VIDEO_HDR_VIVID | 3 | 支持视频的HDR_VIVID格式。 |
| IMAGE_HDR_VIVID_DUAL | 4 | 支持图片的HDR_VIVID格式，以dual JPEG格式存储。 |
| IMAGE_HDR_VIVID_SINGLE | 5 | 支持图片的HDR_VIVID格式，以single HEIF格式存储。 |
| IMAGE_HDR_ISO_DUAL | 6 | 支持图片的HDR_ISO格式，以dual JPEG格式存储。 |
| IMAGE_HDR_ISO_SINGLE | 7 | 支持图片的HDR_ISO格式，以single HEIF格式存储。 |
