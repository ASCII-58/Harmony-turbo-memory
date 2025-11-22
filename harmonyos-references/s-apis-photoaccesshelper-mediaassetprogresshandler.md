---
title: Interface (MediaAssetProgressHandler)-@ohos.file.photoAccessHelper (相册管理模块)-ArkTS
  API-Media Library Kit（媒体文件管理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/s-apis-photoaccesshelper-mediaassetprogresshandler
generated: '2025-10-18 13:33:15'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 15开始支持。

媒体资产进度处理器，应用在onProgress方法中获取媒体资产进度。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { photoAccessHelper }
from '@kit.MediaLibraryKit';
```

## onProgress15+

支持设备PhonePC/2in1TabletTV

onProgress(progress: number): void

当所请求的视频资源返回进度时系统会回调此方法。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| progress | number | 是 | 返回的进度百分比，范围为0~100。 |
