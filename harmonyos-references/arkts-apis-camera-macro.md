---
title: Interface (Macro)-@ohos.multimedia.camera (相机管理)-ArkTS API-Camera Kit（相机服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-camera-macro
generated: '2025-10-18 12:57:50'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 19开始支持。

Macro 继承自 [MacroQuery](arkts-apis-camera-macroquery.md)。

提供使能微距能力的接口。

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

## enableMacro19+

支持设备PhonePC/2in1TabletTV

enableMacro(enabled: boolean): void

使能当前的微距能力。

说明

使用该接口前，需要先通过[isMacroSupported](arkts-apis-camera-macroquery.md#ismacrosupported19)接口查询当前设备是否支持微距能力。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Camera.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 是否开启微距能力。true表示开启微距能力，false表示关闭微距能力。 |

**错误码：**

以下错误码的详细介绍请参见[Camera错误码](errorcode-camera.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 7400102 | Operation not allowed. |
| 7400103 | Session not config. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. function enableMacro(photoSession: camera.PhotoSession): void {
2. let isSupported: boolean = photoSession.isMacroSupported();
3. if (isSupported) {
4. photoSession.enableMacro(true);
5. }
6. }
```
