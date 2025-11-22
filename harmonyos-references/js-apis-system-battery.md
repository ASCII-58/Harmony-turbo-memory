---
title: '@system.battery (电量信息)-已停止维护的接口-ArkTS API-Basic Services Kit（基础服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-battery
generated: '2025-10-18 12:00:12'
---

该模块提供充电状态及剩余电量的查询功能。

说明

- 从API Version 6开始不再维护，建议使用[@ohos.batteryInfo](js-apis-battery-info.md)替代。
- 本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备WearableLite Wearable

收起

自动换行

深色代码主题

复制

```javascript
1. import {Battery, BatteryResponse }
from '@kit.BasicServicesKit';
```

## Battery.getStatus(deprecated)

支持设备WearableLite Wearable

getStatus(options?: GetStatusOptions): void;

获取设备当前的充电状态及剩余电量。

**系统能力：** SystemCapability.PowerManager.BatteryManager.Lite

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [GetStatusOptions](js-apis-system-battery.md#getstatusoptionsdeprecated) | 否 | 包含接口调用结果的对象。可选，默认为空。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. Battery.getStatus({
2. success: (data: BatteryResponse) => {
3. console.log('success get battery level:' + data.level);
4. },
5. fail: (data: string, code: number) => {
6. console.error('fail to get battery level code:' + code + ', data: ' + data);
7. }
8. });
```

## GetStatusOptions(deprecated)

支持设备WearableLite Wearable

包含接口调用结果的对象。

**系统能力：** SystemCapability.PowerManager.BatteryManager.Lite

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| success | (data: [BatteryResponse](js-apis-system-battery.md#batteryresponsedeprecated)) => void | 否 | 接口调用成功的回调函数，data为[BatteryResponse](js-apis-system-battery.md#batteryresponsedeprecated)类型的返回值。 |
| fail | (data: string, code: number) => void | 否 | 接口调用失败的回调函数。data为错误信息，code为错误码。 |
| complete | () => void | 否 | 接口调用结束的回调函数。 |

## BatteryResponse(deprecated)

支持设备WearableLite Wearable

包含充电状态及剩余电量的对象。

**系统能力：** SystemCapability.PowerManager.BatteryManager.Lite

| 参数名 | 类型 | 可读 | 可写 | 说明 |
| --- | --- | --- | --- | --- |
| charging | boolean | 是 | 否 | 当前电池是否在充电中。true表示在充电，false表示没有充电，默认为false。 |
| level | number | 是 | 否 | 当前电池的电量，取值范围：0.00 - 1.00 。 |
