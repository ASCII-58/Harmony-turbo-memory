---
title: '@ohos.multimodalInput.inputEvent (输入事件)-ArkTS API-Input Kit（多模输入服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inputevent
generated: '2025-10-18 12:10:24'
---

设备上报的基本事件。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { InputEvent }
from '@kit.InputKit';
```

## InputEvent

支持设备PhonePC/2in1TabletTVWearable

输入事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.MultimodalInput.Input.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| id | number | 否 | 否 | 事件id。 |
| deviceId | number | 否 | 否 | 输入设备的唯一标识，同一个物理设备反复插拔或重启，设备id可能会发生变化。 |
| actionTime | number | 否 | 否 | 上报输入事件的时间。 |
| screenId | number | 否 | 否 | 目标屏幕id。 |
| windowId | number | 否 | 否 | 目标窗口id。 |
