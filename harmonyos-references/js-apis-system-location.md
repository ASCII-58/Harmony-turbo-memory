---
title: '@system.geolocation (地理位置)-已停止维护的接口-ArkTS API-Location Kit（位置服务）-应用服务 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-location
generated: '2025-10-18 18:08:58'
---

本模块仅提供GNSS定位、网络定位等基本功能。

说明

- 本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 从API Version 9开始，该接口不再维护，推荐使用新接口[geoLocationManager](js-apis-geolocationmanager.md)。

## 导入模块

支持设备WearableLite Wearable

收起

自动换行

深色代码主题

复制

```javascript
1. import geolocation from '@system.geolocation';
```

## 权限列表

支持设备WearableLite Wearable

ohos.permission.LOCATION

## geolocation.getLocation(deprecated)

支持设备WearableLite Wearable

getLocation(options?: GetLocationOption): void

获取设备的地理位置。

说明

从API version 9开始废弃，建议使用[geoLocationManager.getCurrentLocation](js-apis-geolocationmanager.md#geolocationmanagergetcurrentlocation)替代。

**需要权限**：ohos.permission.LOCATION

**系统能力：** SystemCapability.Location.Location.Lite

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [GetLocationOption](js-apis-system-location.md#getlocationoptiondeprecated) | 否 | 单次定位请求的配置参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. getLocation() {
3. geolocation.getLocation({
4. success: function(data) {
5. console.info('success get location data. latitude:' + data.latitude);
6. },
7. fail: function(data, code) {
8. console.info('fail to get location. code:' + code + ', data:' + data);
9. }
10. });
11. }
12. }
```

## geolocation.getLocationType(deprecated)

支持设备WearableLite Wearable

getLocationType(options?: GetLocationTypeOption): void

获取当前设备支持的定位类型。

说明

从API version 9开始废弃。位置服务子系统仅支持gnss和network两种定位类型，后续不再提供接口查询支持的定位类型。

**系统能力：** SystemCapability.Location.Location.Lite

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [GetLocationTypeOption](js-apis-system-location.md#getlocationtypeoptiondeprecated) | 否 | 回调函数，用于接收查询结果，或者接收查询失败的结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. getLocationType() {
3. geolocation.getLocationType({
4. success: function(data) {
5. console.info('success get location type:' + data.types[0]);
6. },
7. fail: function(data, code) {
8. console.info('fail to get location. code:' + code + ', data:' + data);
9. },
10. });
11. },
12. }
```

## geolocation.subscribe(deprecated)

支持设备WearableLite Wearable

subscribe(options: SubscribeLocationOption): void

订阅设备的地理位置信息。多次调用的话，只有最后一次的调用生效。

说明

从API version 9开始废弃，建议使用[geoLocationManager.on('locationChange')](js-apis-geolocationmanager.md#geolocationmanageronlocationchange)替代。

**需要权限**：ohos.permission.LOCATION

**系统能力：** SystemCapability.Location.Location.Lite

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SubscribeLocationOption](js-apis-system-location.md#subscribelocationoptiondeprecated) | 是 | 持续定位的配置参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. subscribe() {
3. geolocation.subscribe({
4. success: function(data) {
5. console.info('get location. latitude:' + data.latitude);
6. },
7. fail: function(data, code) {
8. console.info('fail to get location. code:' + code + ', data:' + data);
9. },
10. });
11. },
12. }
```

## geolocation.unsubscribe(deprecated)

支持设备WearableLite Wearable

unsubscribe(): void

取消订阅设备的地理位置信息。

说明

从API version 9开始废弃，建议使用[geoLocationManager.off('locationChange')](js-apis-geolocationmanager.md#geolocationmanagerofflocationchange)替代。

**需要权限**：ohos.permission.LOCATION

**系统能力：** SystemCapability.Location.Location.Lite

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. unsubscribe() {
3. geolocation.unsubscribe();
4. }
5. }
```

## geolocation.getSupportedCoordTypes(deprecated)

支持设备WearableLite Wearable

getSupportedCoordTypes(): Array<string>

获取设备支持的坐标系类型。

说明

从API version 9开始废弃。位置服务子系统仅支持WGS-84坐标系，后续不再提供接口查询支持的坐标系类型。

**系统能力：** SystemCapability.Location.Location.Lite

**返回值：**

| 类型 | 非空 | 说明 |
| --- | --- | --- |
| Array<string> | 是 | 表示坐标系类型，如[wgs84, gcj02]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. getSupportedCoordTypes() {
3. var types = geolocation.getSupportedCoordTypes();
4. },
5. }
```

## GetLocationOption(deprecated)

支持设备WearableLite Wearable

单次定位请求的配置参数。

说明

从API version 9开始废弃，建议使用[geoLocationManager.CurrentLocationRequest](js-apis-geolocationmanager.md#currentlocationrequest)替代。

**需要权限**：ohos.permission.LOCATION

**系统能力**：SystemCapability.Location.Location.Lite

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| timeout | number | 否 | 超时时间，单位为ms，默认值为30000。  设置超时，是为了防止出现权限被系统拒绝、定位信号弱或者定位设置不当，导致请求阻塞的情况。超时后会使用fail回调函数。  取值范围为32位正整数。如果设置值小于等于0，系统按默认值处理。 |
| coordType | string | 否 | 坐标系的类型，可通过getSupportedCoordTypes获取可选值，缺省值为wgs84。 |
| success | (data: [GeolocationResponse](js-apis-system-location.md#geolocationresponsedeprecated)) => void | 否 | 接口调用成功的回调函数。 |
| fail | (data: string, code: number) => void | 否 | 接口调用失败的回调函数。data为错误信息，code为错误码。 |
| complete | () => void | 否 | 接口调用结束的回调函数。 |

fail返回错误代码：

| 错误码 | 说明 |
| --- | --- |
| 601 | 获取定位权限失败，失败原因：用户拒绝。 |
| 602 | 权限未声明。 |
| 800 | 超时，失败原因：网络状况不佳或GNSS不可用。 |
| 801 | 系统位置开关未打开。 |
| 802 | 该次调用结果未返回前接口又被重新调用，该次调用失败返回错误码。 |

## GeolocationResponse(deprecated)

支持设备WearableLite Wearable

位置信息，包含经度、纬度、定位精度等信息。

说明

从API version 9开始废弃，建议使用[geoLocationManager.Location](js-apis-geolocationmanager.md#location)替代。

**系统能力**：SystemCapability.Location.Location.Lite

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| longitude | number | 否 | 否 | 设备位置信息：经度。 |
| latitude | number | 否 | 否 | 设备位置信息：纬度。 |
| altitude | number | 否 | 否 | 设备位置信息：海拔。 |
| accuracy | number | 否 | 否 | 设备位置信息：精确度。 |
| time | number | 否 | 否 | 设备位置信息：时间。 |

## GetLocationTypeOption(deprecated)

支持设备WearableLite Wearable

查询定位类型接口的入参，用于存放回调函数，在查询成功或者失败时接收查询结果。

说明

从API version 9开始废弃。

**系统能力**：SystemCapability.Location.Location.Lite

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| success | (data: [GetLocationTypeResponse](js-apis-system-location.md#getlocationtyperesponsedeprecated)) => void | 否 | 接口调用成功的回调函数。 |
| fail | (data: string, code: number) => void | 否 | 接口调用失败的回调函数。 |
| complete | () => void | 否 | 接口调用结束的回调函数。 |

## GetLocationTypeResponse(deprecated)

支持设备WearableLite Wearable

当前设备支持的定位类型列表

说明

从API version 9开始废弃。

**系统能力**：SystemCapability.Location.Location.Lite

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| types | Array<string> | 否 | 否 | 可选的定位类型['gps', 'network']。 |

## SubscribeLocationOption(deprecated)

支持设备WearableLite Wearable

持续定位请求的配置参数。

说明

从API version 9开始废弃，建议使用[geoLocationManager.CurrentLocationRequest](js-apis-geolocationmanager.md#currentlocationrequest)替代。

**需要权限**：ohos.permission.LOCATION

**系统能力**：SystemCapability.Location.Location.Lite

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| coordType | string | 否 | 坐标系的类型，可通过getSupportedCoordTypes获取可选值，默认值为wgs84。 |
| success | (data: [GeolocationResponse](js-apis-system-location.md#geolocationresponsedeprecated)) => void | 是 | 位置信息发生变化的回调函数。 |
| fail | (data: string, code: number) => void | 否 | 接口调用失败的回调函数。 |

fail返回错误代码：

| 错误码 | 说明 |
| --- | --- |
| 601 | 获取定位权限失败，失败原因：用户拒绝。 |
| 602 | 权限未声明。 |
| 801 | 系统位置开关未打开。 |
