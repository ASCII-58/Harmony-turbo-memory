---
title: '@ohos.geoLocationManager (位置服务)-ArkTS API-Location Kit（位置服务）-应用服务 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-geolocationmanager
generated: '2025-10-18 18:06:15'
---

位置服务提供GNSS定位、网络定位（蜂窝基站、WLAN、蓝牙定位技术）、地理编码、逆地理编码、国家码和地理围栏等基本功能。

使用位置服务时请打开设备“位置”开关。如果“位置”开关关闭并且代码未设置捕获异常，可能导致应用异常。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块能力仅支持WGS-84坐标系。

## 申请权限

支持设备PhonePC/2in1TabletWearable

请参考[申请位置权限开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-permission-guidelines)。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
```

## ReverseGeoCodeRequest

支持设备PhonePC/2in1TabletWearable

逆地理编码请求参数。

**系统能力**：SystemCapability.Location.Location.Geocoder

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| locale | string | 否 | 是 | 指定位置描述信息的语言，“zh”代表中文，“en”代表英文。默认值从设置中的“语言和地区”获取。 |
| country12+ | string | 否 | 是 | 限制查询结果在指定的国家内，采用ISO 3166-1 alpha-2 。“CN”代表中国。默认值从设置中的“语言和地区”获取。 |
| latitude | number | 否 | 否 | 表示纬度信息，正值表示北纬，负值表示南纬。取值范围为-90到90。仅支持WGS84坐标系。 |
| longitude | number | 否 | 否 | 表示经度信息，正值表示东经，负值表示西经。取值范围为-180到180。仅支持WGS84坐标系。 |
| maxItems | number | 否 | 是 | 指定返回位置信息的最大个数。取值范围为大于等于0，推荐该值小于10。默认值是1。 |

## GeoCodeRequest

支持设备PhonePC/2in1TabletWearable

地理编码请求参数。

**系统能力**：SystemCapability.Location.Location.Geocoder

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| locale | string | 否 | 是 | 表示位置描述信息的语言，“zh”代表中文，“en”代表英文。默认值从设置中的“语言和地区”获取。 |
| country12+ | string | 否 | 是 | 限制查询结果在指定的国家内，采用ISO 3166-1 alpha-2 。“CN”代表中国。默认值从设置中的“语言和地区”获取。 |
| description | string | 否 | 否 | 表示位置信息描述，如“上海市浦东新区xx路xx号”，字符串长度不超过100。 |
| maxItems | number | 否 | 是 | 表示返回位置信息的最大个数。取值范围为大于等于0，推荐该值小于10。默认值是1。 |
| minLatitude | number | 否 | 是 | 表示最小纬度信息，与下面三个参数一起，表示一个经纬度范围。取值范围为-90到90。仅支持WGS84坐标系。如果该参数有值时，下面三个参数必填。 |
| minLongitude | number | 否 | 是 | 表示最小经度信息。取值范围为-180到180。仅支持WGS84坐标系。 |
| maxLatitude | number | 否 | 是 | 表示最大纬度信息。取值范围为-90到90。仅支持WGS84坐标系。 |
| maxLongitude | number | 否 | 是 | 表示最大经度信息。取值范围为-180到180。仅支持WGS84坐标系。 |

## GeoAddress

支持设备PhonePC/2in1TabletWearable

地理编码地址信息。

**系统能力**：SystemCapability.Location.Location.Geocoder

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| latitude | number | 否 | 是 | 表示纬度信息，正值表示北纬，负值表示南纬。取值范围为-90到90。仅支持WGS84坐标系。 |
| longitude | number | 否 | 是 | 表示经度信息，正值表示东经，负值表是西经。取值范围为-180到180。仅支持WGS84坐标系。 |
| locale | string | 否 | 是 | 表示位置描述信息的语言，“zh”代表中文，“en”代表英文。 |
| placeName | string | 否 | 是 | 表示详细地址信息。 |
| countryCode | string | 否 | 是 | 表示国家码信息。 |
| countryName | string | 否 | 是 | 表示国家信息。 |
| administrativeArea | string | 否 | 是 | 表示国家以下的一级行政区，一般是省/州。 |
| subAdministrativeArea | string | 否 | 是 | 表示国家以下的二级行政区，一般是市。 |
| locality | string | 否 | 是 | 表示城市信息，一般是市。 |
| subLocality | string | 否 | 是 | 表示子城市信息，一般是区/县。 |
| roadName | string | 否 | 是 | 表示路名信息。 |
| subRoadName | string | 否 | 是 | 表示子路名信息。 |
| premises | string | 否 | 是 | 表示门牌号信息。 |
| postalCode | string | 否 | 是 | 表示邮政编码信息。 |
| phoneNumber | string | 否 | 是 | 表示联系方式信息。 |
| addressUrl | string | 否 | 是 | 表示位置信息附件的网址信息。 |
| descriptions | Array<string> | 否 | 是 | 表示附加的描述信息。目前包含城市编码cityCode（Array下标为0）和区划编码adminCode（Array下标为1），例如["025","320114001"]。 |
| descriptionsSize | number | 否 | 是 | 表示附加的描述信息数量。取值范围为大于等于0，推荐该值小于10。 |

## LocationRequest

支持设备PhonePC/2in1TabletWearable

位置信息请求参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| priority | [LocationRequestPriority](js-apis-geolocationmanager.md#locationrequestpriority) | 否 | 是 | 表示优先级信息。当scenario取值为UNSET时，priority参数生效，否则priority参数不生效；当scenario和priority均取值为UNSET时，无法发起定位请求。取值范围见[LocationRequestPriority](js-apis-geolocationmanager.md#locationrequestpriority)的定义。默认值为FIRST_FIX。 |
| scenario | [LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario) | 否 | 是 | 表示场景信息。当scenario取值为UNSET时，priority参数生效，否则priority参数不生效；当scenario和priority均取值为UNSET时，无法发起定位请求。取值范围见[LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario)的定义。默认值为UNSET。 |
| timeInterval | number | 否 | 是 | 表示上报位置信息的时间间隔，单位为秒。  取值范围为大于等于0的值。  默认值为对应定位模式下允许的最小时间间隔：  默认值在GNSS定位时为1秒，网络定位时为20秒。  当设置值小于最小间隔时，以最小时间间隔生效。  设置为0时不对时间间隔进行校验，直接上报位置信息。 |
| distanceInterval | number | 否 | 是 | 表示上报位置信息的距离间隔。单位是米，默认值为0，取值范围为大于等于0。等于0时对位置上报距离间隔无限制。 |
| maxAccuracy | number | 否 | 是 | 应用向系统请求位置信息时要求的精度值，单位为米。该参数仅在精确位置功能场景（即同时授权了ohos.permission.APPROXIMATELY_LOCATION和ohos.permission.LOCATION 权限）下有效，模糊位置功能生效场景（即仅授权了ohos.permission.APPROXIMATELY_LOCATION 权限）下该字段无意义。  该参数生效的情况下，系统会对比GNSS或网络定位服务上报的位置信息与应用的位置信息申请。当位置信息[Location](js-apis-geolocationmanager.md#location)中的精度值（accuracy）小于等于应用要求的精度值（maxAccuracy）时，位置信息会返回给应用；否则系统将丢弃本次收到的位置信息。  默认值为0，表示不限制位置信息的精度，取值范围为大于等于0。  当scenario为NAVIGATION/TRAJECTORY_TRACKING/CAR_HAILING或者priority为ACCURACY时建议设置maxAccuracy为大于10的值。  当scenario为DAILY_LIFE_SERVICE/NO_POWER或者priority为LOW_POWER/FIRST_FIX时建议设置maxAccuracy为大于100的值。 |

## CurrentLocationRequest

支持设备PhonePC/2in1TabletWearable

当前位置信息请求参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| priority | [LocationRequestPriority](js-apis-geolocationmanager.md#locationrequestpriority) | 否 | 是 | 表示优先级信息。当scenario取值为UNSET时，priority参数生效，否则priority参数不生效；当scenario和priority均取值为UNSET时，无法发起定位请求。取值范围见[LocationRequestPriority](js-apis-geolocationmanager.md#locationrequestpriority)的定义。默认值为FIRST_FIX。 |
| scenario | [LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario) | 否 | 是 | 表示场景信息。当scenario取值为UNSET时，priority参数生效，否则priority参数不生效；当scenario和priority均取值为UNSET时，无法发起定位请求。取值范围见[LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario)的定义。默认值为UNSET。 |
| maxAccuracy | number | 否 | 是 | 应用向系统请求位置信息时要求的精度值，单位为米。该参数仅在精确位置功能场景（即同时授权了ohos.permission.APPROXIMATELY_LOCATION和ohos.permission.LOCATION 权限）下有效，模糊位置功能生效场景（即仅授权了ohos.permission.APPROXIMATELY_LOCATION 权限）下该字段无意义。  该参数生效的情况下，系统会对比GNSS或网络定位服务上报的位置信息与应用的位置信息申请。当位置信息[Location](js-apis-geolocationmanager.md#location)中的精度值（accuracy）小于等于应用要求的精度值（maxAccuracy）时，位置信息会返回给应用；否则系统将丢弃本次收到的位置信息。  默认值为0，表示不限制位置信息的精度，取值范围为大于等于0。  当scenario为NAVIGATION/TRAJECTORY_TRACKING/CAR_HAILING或者priority为ACCURACY时建议设置maxAccuracy为大于10的值。  当scenario为DAILY_LIFE_SERVICE/NO_POWER或者priority为LOW_POWER/FIRST_FIX时建议设置maxAccuracy为大于100的值。 |
| timeoutMs | number | 否 | 是 | 表示超时时间，单位是毫秒，最小为1000毫秒。取值范围为大于等于1000。 |

## ContinuousLocationRequest12+

支持设备PhonePC/2in1TabletWearable

持续定位的请求参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| interval | number | 否 | 否 | 表示上报位置信息的时间间隔，单位是秒。默认值为1，取值范围为大于等于0。等于0时对位置上报时间间隔无限制。 |
| locationScenario | [UserActivityScenario](js-apis-geolocationmanager.md#useractivityscenario12) | [PowerConsumptionScenario](js-apis-geolocationmanager.md#powerconsumptionscenario12) | 否 | 否 | 表示定位的场景信息。取值范围见[UserActivityScenario](js-apis-geolocationmanager.md#useractivityscenario12)和[PowerConsumptionScenario](js-apis-geolocationmanager.md#powerconsumptionscenario12)的定义。 |
| needPoi19+ | boolean | 否 | 是 | 表示是否需要获取当前位置附近的POI信息。false代表不需要获取当前位置附近的POI信息，true代表需要获取当前位置附近的POI信息。不设置时，默认值为false。  该参数仅在精确位置功能场景（即同时授权了ohos.permission.APPROXIMATELY_LOCATION和ohos.permission.LOCATION 权限）下有效，模糊位置功能生效场景（即仅授权了ohos.permission.APPROXIMATELY_LOCATION 权限）下不返回POI信息。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

## SingleLocationRequest12+

支持设备PhonePC/2in1TabletWearable

单次定位的请求参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| locatingPriority | [LocatingPriority](js-apis-geolocationmanager.md#locatingpriority12) | 否 | 否 | 表示优先级信息。取值范围见[LocatingPriority](js-apis-geolocationmanager.md#locatingpriority12)的定义。 |
| locatingTimeoutMs | number | 否 | 否 | 表示超时时间，单位是毫秒，最小为1000毫秒。取值范围为大于等于1000。 |
| needPoi19+ | boolean | 否 | 是 | 表示是否需要获取当前位置附近的POI信息。false代表不需要获取当前位置附近的POI信息，true代表需要获取当前位置附近的POI信息。不设置时，默认值为false。  该参数仅在精确位置功能场景（即同时授权了ohos.permission.APPROXIMATELY_LOCATION和ohos.permission.LOCATION 权限）下有效，模糊位置功能生效场景（即仅授权了ohos.permission.APPROXIMATELY_LOCATION 权限）下不返回POI信息。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

## SatelliteStatusInfo

支持设备PhoneTabletWearable

卫星状态信息。

**系统能力**：SystemCapability.Location.Location.Gnss

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| satellitesNumber | number | 否 | 否 | 表示卫星个数。取值范围为大于等于0。 |
| satelliteIds | Array<number> | 否 | 否 | 表示每个卫星的ID，数组类型。取值范围为大于等于0。 |
| carrierToNoiseDensitys | Array<number> | 否 | 否 | 表示载波噪声功率谱密度比，即cn0。取值范围为大于0。 |
| altitudes | Array<number> | 否 | 否 | 表示卫星高度角信息。单位是“度”，取值范围为-90到90。 |
| azimuths | Array<number> | 否 | 否 | 表示方位角。单位是“度”，取值范围为0到360。 |
| carrierFrequencies | Array<number> | 否 | 否 | 表示载波频率。单位是Hz，取值范围为大于等于0。 |
| satelliteConstellation12+ | Array<[SatelliteConstellationCategory](js-apis-geolocationmanager.md#satelliteconstellationcategory12)> | 否 | 是 | 表示卫星星座类型。 |
| satelliteAdditionalInfo12+ | Array<number> | 否 | 是 | 表示卫星的附加信息。  每个比特位代表不同含义，具体定义参见[SatelliteAdditionalInfo](js-apis-geolocationmanager.md#satelliteadditionalinfo12)。 |

## CachedGnssLocationsRequest

支持设备PhoneTabletWearable

请求订阅GNSS缓存位置上报功能接口的配置参数。

**系统能力**：SystemCapability.Location.Location.Gnss

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| reportingPeriodSec | number | 否 | 否 | 表示GNSS缓存位置上报的周期，单位是毫秒。取值范围为大于0。 |
| wakeUpCacheQueueFull | boolean | 否 | 否 | true表示GNSS芯片底层缓存队列满之后会主动唤醒AP芯片，并把缓存位置上报给应用。  false表示GNSS芯片底层缓存队列满之后不会主动唤醒AP芯片，会把缓存位置直接丢弃。 |

## Geofence

支持设备PhoneTablet

GNSS围栏的配置参数。目前只支持圆形围栏。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| latitude | number | 否 | 否 | 表示纬度。取值范围为-90到90。 |
| longitude | number | 否 | 否 | 表示经度。取值范围为-180到180。 |
| coordinateSystemType12+ | [CoordinateSystemType](js-apis-geolocationmanager.md#coordinatesystemtype12) | 否 | 是 | 表示地理围栏圆心坐标的坐标系。  APP应先使用[getGeofenceSupportedCoordTypes](js-apis-geolocationmanager.md#geolocationmanagergetgeofencesupportedcoordtypes12)查询支持的坐标系，然后传入正确的圆心坐标。 |
| radius | number | 否 | 否 | 表示圆形围栏的半径。单位是米，取值范围为大于0。 |
| expiration | number | 否 | 否 | 围栏存活的时间，单位是毫秒。取值范围为大于0。 |

## GeofenceRequest

支持设备PhoneTablet

请求添加GNSS围栏消息中携带的参数，包括定位场景和围栏信息。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scenario | [LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario) | 否 | 否 | 表示定位场景。 |
| geofence | [Geofence](js-apis-geolocationmanager.md#geofence) | 否 | 否 | 表示围栏信息。 |

## LocationCommand

支持设备PhonePC/2in1TabletWearable

扩展命令参数。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scenario | [LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario) | 否 | 否 | 表示定位场景。 |
| command | string | 否 | 否 | 扩展命令字符串，字符串长度不超过100。 |

## Location

支持设备PhonePC/2in1TabletWearable

位置信息。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| latitude | number | 否 | 否 | 表示纬度信息，正值表示北纬，负值表示南纬。取值范围为-90到90。仅支持WGS84坐标系。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| longitude | number | 否 | 否 | 表示经度信息，正值表示东经，负值表是西经。取值范围为-180到180。仅支持WGS84坐标系。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| altitude | number | 否 | 否 | 表示高度信息，单位米。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| accuracy | number | 否 | 否 | 表示精度信息，单位米。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| speed | number | 否 | 否 | 表示速度信息，单位米每秒。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| timeStamp | number | 否 | 否 | 表示位置时间戳，UTC格式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| direction | number | 否 | 否 | 表示航向信息。单位是“度”，取值范围为0到360。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| timeSinceBoot | number | 否 | 否 | 表示获取位置成功的时间戳，值表示从本次开机到获取位置成功所经过的时间，单位为纳秒。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| additions | Array<string> | 否 | 是 | 附加信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| additionSize | number | 否 | 是 | 附加信息数量。取值范围为大于等于0。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| additionsMap12+ | Map<string, string> | 否 | 是 | 附加信息。具体内容和顺序与additions一致。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| altitudeAccuracy12+ | number | 否 | 是 | 表示高度信息的精度，单位米。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| speedAccuracy12+ | number | 否 | 是 | 表示速度信息的精度，单位米每秒。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| directionAccuracy12+ | number | 否 | 是 | 表示航向信息的精度。单位是“度”，取值范围为0到360。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| uncertaintyOfTimeSinceBoot12+ | number | 否 | 是 | 表示位置时间戳的不确定度。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| sourceType12+ | [LocationSourceType](js-apis-geolocationmanager.md#locationsourcetype12) | 否 | 是 | 表示定位结果的来源。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| poi19+ | [PoiInfo](js-apis-geolocationmanager.md#poiinfo19) | 否 | 是 | 表示当前位置附近的POI信息。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

## GeofenceTransition12+

支持设备PhoneTablet

地理围栏事件信息；包含地理围栏ID和具体的地理围栏事件。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| geofenceId | number | 否 | 否 | 表示地理围栏ID。 |
| transitionEvent | [GeofenceTransitionEvent](js-apis-geolocationmanager.md#geofencetransitionevent12) | 否 | 否 | 表示当前发生的地理围栏事件。 |

## GnssGeofenceRequest12+

支持设备PhoneTablet

GNSS地理围栏请求参数。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| geofence | [Geofence](js-apis-geolocationmanager.md#geofence) | 否 | 否 | 表示地理围栏信息，包含圆形围栏圆心坐标、半径等信息。 |
| monitorTransitionEvents | Array<[GeofenceTransitionEvent](js-apis-geolocationmanager.md#geofencetransitionevent12)> | 否 | 否 | 表示APP监听的地理围栏事件列表。数组长度不超过3。 |
| notifications | Array<[NotificationRequest](js-apis-notification.md#notificationrequest)> | 否 | 是 | 表示地理围栏事件发生后弹出的通知对象列表。  monitorTransitionEvents与notifications中的顺序要一一对应，例如monitorTransitionEvents[0]为[GeofenceTransitionEvent](js-apis-geolocationmanager.md#geofencetransitionevent12).GEOFENCE_TRANSITION_EVENT_ENTER，那notifications[0]中就需要填入用户进入围栏时需要弹出的通知对象。默认值为空数组。 |
| geofenceTransitionCallback | AsyncCallback<[GeofenceTransition](js-apis-geolocationmanager.md#geofencetransition12)> | 否 | 否 | 表示用于接收地理围栏事件的回调函数。 |

## CountryCode

支持设备PhonePC/2in1TabletWearable

国家码信息，包含国家码字符串和国家码的来源信息。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| country | string | 否 | 否 | 表示国家码字符串。 |
| type | [CountryCodeType](js-apis-geolocationmanager.md#countrycodetype) | 否 | 否 | 表示国家码信息来源。 |

## LocationRequestPriority

支持设备PhonePC/2in1TabletWearable

位置请求中位置信息优先级类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNSET | 0x200 | 表示未设置优先级，表示[LocationRequestPriority](js-apis-geolocationmanager.md#locationrequestpriority)无效。 |
| ACCURACY | 0x201 | 表示精度优先。  定位精度优先策略主要以GNSS定位技术为主。我们会在GNSS提供稳定位置结果之前使用网络定位技术提供服务。在持续定位过程中，如果超过30秒无法获取GNSS定位结果则使用网络定位技术。对设备的硬件资源消耗较大，功耗较大。 |
| LOW_POWER | 0x202 | 表示低功耗优先。  低功耗定位优先策略仅使用网络定位技术，在室内和户外场景均可提供定位服务，因为其依赖周边基站、可见WLAN、蓝牙设备的分布情况，定位结果的精度波动范围较大，推荐在对定位结果精度要求不高的场景下使用该策略，可以有效节省设备功耗。 |
| FIRST_FIX | 0x203 | 表示快速获取位置优先，如果应用希望快速拿到一个位置，可以将优先级设置为该字段。  快速定位优先策略会同时使用GNSS定位和网络定位技术，以便在室内和户外场景下均可以快速获取到位置结果；当各种定位技术都有提供位置结果时，系统会选择其中精度较好的结果返回给应用。因为对各种定位技术同时使用，对设备的硬件资源消耗较大，功耗也较大。 |

## LocationRequestScenario

支持设备PhonePC/2in1TabletWearable

位置请求中定位场景类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

说明

当使用NAVIGATION/TRAJECTORY_TRACKING/CAR_HAILING场景进行单次定位或持续定位时，我们会在GNSS提供稳定位置结果之前使用网络定位技术提供服务；在持续定位时，如果超过30秒无法获取GNSS定位结果则会使用网络定位技术获取位置。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNSET | 0x300 | 表示未设置场景信息。  表示[LocationRequestScenario](js-apis-geolocationmanager.md#locationrequestscenario)字段无效。 |
| NAVIGATION | 0x301 | 表示导航场景。  适用于在户外获取设备实时位置的场景，如车载、步行导航。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| TRAJECTORY_TRACKING | 0x302 | 表示运动轨迹记录场景。  适用于记录用户位置轨迹的场景，如运动类应用记录轨迹功能。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| CAR_HAILING | 0x303 | 表示打车场景。  适用于用户出行打车时定位当前位置的场景，如网约车类应用。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| DAILY_LIFE_SERVICE | 0x304 | 表示日常服务使用场景。  适用于不需要定位用户精确位置的使用场景，如新闻资讯、网购、点餐类应用。  该场景仅使用网络定位技术提供定位服务，功耗较低。 |
| NO_POWER | 0x305 | 表示无功耗功场景，这种场景下不会主动触发定位，会在其他应用定位时，才给当前应用返回位置。 |

## CountryCodeType

支持设备PhonePC/2in1TabletWearable

国家码来源类型。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| COUNTRY_CODE_FROM_LOCALE | 1 | 从全球化模块的语言配置信息中获取到的国家码。 |
| COUNTRY_CODE_FROM_SIM | 2 | 从SIM卡中获取到的国家码。 |
| COUNTRY_CODE_FROM_LOCATION | 3 | 基于用户的位置信息，通过逆地理编码查询到的国家码。 |
| COUNTRY_CODE_FROM_NETWORK | 4 | 从蜂窝网络注册信息中获取到的国家码。 |

## CoordinateSystemType12+

支持设备PhoneTablet

坐标系类型。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 值 | 说明 |
| --- | --- | --- |
| WGS84 | 1 | World Geodetic System 1984，是为GPS全球定位系统使用而建立的坐标系统。 |
| GCJ02 | 2 | GCJ-02是由中国国家测绘局制订的地理信息系统的坐标系统。 |

## GeofenceTransitionEvent12+

支持设备PhoneTablet

地理围栏事件。

**系统能力**：SystemCapability.Location.Location.Geofence

| 名称 | 值 | 说明 |
| --- | --- | --- |
| GEOFENCE_TRANSITION_EVENT_ENTER | 1 | 该事件表示设备从地理围栏外进入地理围栏内。 |
| GEOFENCE_TRANSITION_EVENT_EXIT | 2 | 该事件表示设备从地理围栏内退出到地理围栏外。 |
| GEOFENCE_TRANSITION_EVENT_DWELL | 4 | 该事件表示设备在地理围栏范围内，且持续徘徊超过10秒。 |

## SatelliteConstellationCategory12+

支持设备PhoneTabletWearable

卫星星座类型。

**系统能力**：SystemCapability.Location.Location.Gnss

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CONSTELLATION_CATEGORY_UNKNOWN | 0 | 默认值。 |
| CONSTELLATION_CATEGORY_GPS | 1 | GPS（Global Positioning System），即全球定位系统，是美国研制发射的一种以人造地球卫星为基础的高精度无线电导航的定位系统。 |
| CONSTELLATION_CATEGORY_SBAS | 2 | SBAS（Satellite-Based Augmentation System），即星基增强系统，通过地球静止轨道（GEO）卫星搭载卫星导航增强信号转发器，可以向用户播发星历误差、卫星钟差、电离层延迟等多种修正信息，实现对于原有卫星导航系统定位精度的改进。 |
| CONSTELLATION_CATEGORY_GLONASS | 3 | GLONASS（GLOBAL NAVIGATION SATELLITE SYSTEM），是苏联/俄罗斯研制卫星导航系统。 |
| CONSTELLATION_CATEGORY_QZSS | 4 | QZSS（Quasi-Zenith Satellite System），即准天顶卫星系统，是以三颗人造卫星透过时间转移完成全球定位系统区域性功能的卫星扩增系统，是日本研发的卫星系统。 |
| CONSTELLATION_CATEGORY_BEIDOU | 5 | 北斗卫星导航系统（Beidou Navigation Satellite System）是中国自行研制的全球卫星导航系统。 |
| CONSTELLATION_CATEGORY_GALILEO | 6 | GALILEO（Galileo satellite navigation system），即伽利略卫星导航系统，是由欧盟研制和建立的全球卫星导航定位系统。 |
| CONSTELLATION_CATEGORY_IRNSS | 7 | IRNSS（Indian Regional Navigation Satellite System），即印度区域导航卫星系统，是一个由印度空间研究组织（ISRO）发展的自由区域型卫星导航系统。 |

## SatelliteAdditionalInfo12+

支持设备PhoneTabletWearable

卫星附加信息类型。

**系统能力**：SystemCapability.Location.Location.Gnss

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SATELLITES_ADDITIONAL_INFO_NULL | 0 | 默认值。 |
| SATELLITES_ADDITIONAL_INFO_EPHEMERIS_DATA_EXIST | 1 | 表示本卫星具有星历数据。 |
| SATELLITES_ADDITIONAL_INFO_ALMANAC_DATA_EXIST | 2 | 表示本卫星具有年历数据。 |
| SATELLITES_ADDITIONAL_INFO_USED_IN_FIX | 4 | 表示在最新的位置解算中使用了本卫星。 |
| SATELLITES_ADDITIONAL_INFO_CARRIER_FREQUENCY_EXIST | 8 | 表示本卫星具有载波频率。 |

## PowerConsumptionScenario12+

支持设备PhonePC/2in1TabletWearable

位置请求中的功耗场景类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HIGH_POWER_CONSUMPTION | 0x601 | 高功耗。  以GNSS定位技术为主。我们会在GNSS提供稳定位置结果之前使用网络定位技术提供服务；在持续定位时，如果超过30秒无法获取GNSS定位结果则会使用网络定位技术获取位置。对设备的硬件资源消耗较大，功耗较大。 |
| LOW_POWER_CONSUMPTION | 0x602 | 低功耗。  适用于对用户位置精度要求不高的使用场景，如新闻资讯、网购、点餐类应用。  该场景仅使用网络定位技术提供定位服务，功耗较低。 |
| NO_POWER_CONSUMPTION | 0x603 | 无功耗。  这种场景下不会主动触发定位，会在其他应用定位时，才给当前应用返回位置。 |

## UserActivityScenario12+

支持设备PhonePC/2in1TabletWearable

位置请求中的用户活动场景类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

说明

当使用NAVIGATION/SPORT/TRANSPORT场景进行单次定位或持续定位时，我们会在GNSS提供稳定位置结果之前使用网络定位技术提供服务；在持续定位时，如果超过30秒无法获取GNSS定位结果则会使用网络定位技术获取位置。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NAVIGATION | 0x401 | 表示导航场景。  适用于在户外获取设备实时位置的场景，如车载、步行导航。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| SPORT | 0x402 | 表示运动场景。  适用于记录用户位置轨迹的场景，如运动类应用记录轨迹功能。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| TRANSPORT | 0x403 | 表示出行场景。  适用于用户出行场景，如打车、乘坐公共交通等场景。  主要使用GNSS定位技术提供定位服务，功耗较高。 |
| DAILY_LIFE_SERVICE | 0x404 | 表示日常服务使用场景。  适用于不需要定位用户精确位置的使用场景，如新闻资讯、网购、点餐类应用。  该场景仅使用网络定位技术提供定位服务，功耗较低。 |

## LocatingPriority12+

支持设备PhonePC/2in1TabletWearable

单次位置请求中的优先级类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PRIORITY_ACCURACY | 0x501 | 表示精度优先。  定位精度优先策略会同时使用GNSS定位和网络定位技术，并把一段时间内精度较好的结果返回给应用；这个时间段长度为[SingleLocationRequest](js-apis-geolocationmanager.md#singlelocationrequest12).locatingTimeoutMs与“30秒”中的较小者。  对设备的硬件资源消耗较大，功耗较大。 |
| PRIORITY_LOCATING_SPEED | 0x502 | 表示快速获取位置优先，如果应用希望快速拿到一个位置，可以将优先级设置为该类型。  快速定位优先策略会同时使用GNSS定位和网络定位技术，以便在室内和户外场景下均可以快速获取到位置结果，我们会把最先拿到的定位结果返回给应用。对设备的硬件资源消耗较大，功耗也较大。 |

## LocationError12+

支持设备PhonePC/2in1TabletWearable

持续定位过程中的错误信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| LOCATING_FAILED_DEFAULT | -1 | 默认值。 |
| LOCATING_FAILED_LOCATION_PERMISSION_DENIED | -2 | 表示ohos.permission.APPROXIMATELY_LOCATION权限或ohos.permission.LOCATION权限校验失败导致持续定位失败。 |
| LOCATING_FAILED_BACKGROUND_PERMISSION_DENIED | -3 | 表示应用在后台时位置权限校验失败导致持续定位失败。APP在后台定位时的位置权限申请方式参见[申请位置权限开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/location-permission-guidelines)。 |
| LOCATING_FAILED_LOCATION_SWITCH_OFF | -4 | 表示位置信息开关关闭导致持续定位失败。 |
| LOCATING_FAILED_INTERNET_ACCESS_FAILURE | -5 | 表示无法访问网络，导致网络定位失败。 |

## LocationSourceType12+

支持设备PhonePC/2in1TabletWearable

定位结果的来源。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| GNSS | 1 | 表示定位结果来自于GNSS定位技术。 |
| NETWORK | 2 | 表示定位结果来自于网络定位技术。 |
| INDOOR | 3 | 表示定位结果来自于室内高精度定位技术。 |
| RTK | 4 | 表示定位结果来自于室外高精度定位技术。 |

## BluetoothScanResult16+

支持设备PhonePC/2in1TabletWearable

蓝牙扫描结果。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| deviceId | string | 是 | 否 | 表示扫描到的设备地址。例如："XX:XX:XX:XX:XX:XX"。 |
| rssi | number | 是 | 否 | 表示扫描到的设备的rssi值。 |
| data | ArrayBuffer | 是 | 是 | 表示扫描到的设备发送的广播包。 |
| deviceName | string | 是 | 否 | 表示扫描到的设备名称。 |
| connectable | boolean | 是 | 否 | 表示扫描到的设备是否可连接。true表示可连接，false表示不可连接。 |

## Poi19+

支持设备PhonePC/2in1TabletWearable

POI(Point of Interest, 兴趣点)信息。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| id | string | 否 | 否 | 表示POI的ID。 |
| confidence | number | 否 | 否 | 表示POI信息的置信度。置信度越高，用户离该POI信息点越近。取值范围为0到1。 |
| name | string | 否 | 否 | 表示POI的名称。 |
| latitude | number | 否 | 否 | 表示POI所在的纬度。取值范围为-90到90。 |
| longitude | number | 否 | 否 | 表示POI所在的经度。取值范围为-180到180。 |
| administrativeArea | string | 否 | 否 | 表示POI所在的国家以下的一级行政区，一般是省/州。 |
| subAdministrativeArea | string | 否 | 否 | 表示POI所在的国家以下的二级行政区，一般是市。 |
| locality | string | 否 | 否 | 表示POI所在的城市信息，一般是市。 |
| subLocality | string | 否 | 否 | 表示POI所在的子城市信息，一般是区/县。 |
| address | string | 否 | 否 | 表示POI的详细地址。 |

## PoiInfo19+

支持设备PhonePC/2in1TabletWearable

POI信息结构体。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| poiArray | Array<[Poi](js-apis-geolocationmanager.md#poi19)> | 否 | 否 | 表示POI信息列表。 |
| timestamp | number | 否 | 否 | 表示获取到POI信息时的时间戳，UTC时间，单位毫秒。 |

## SportsType18+

支持设备PhonePC/2in1TabletWearable

运动类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| RUNNING | 1 | 表示跑步。 |
| WALKING | 2 | 表示步行。 |
| CYCLING | 3 | 表示骑行。 |

## geoLocationManager.on('locationChange')

支持设备PhonePC/2in1TabletWearable

on(type: 'locationChange', request: LocationRequest | ContinuousLocationRequest, callback: Callback<Location>): void

开启位置变化订阅，并发起定位请求。使用callback异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationChange”，表示位置变化。 |
| request | [LocationRequest](js-apis-geolocationmanager.md#locationrequest) | [ContinuousLocationRequest](js-apis-geolocationmanager.md#continuouslocationrequest12) | 是 | 设置位置请求参数。  ContinuousLocationRequest为API12新增参数。 |
| callback | Callback<[Location](js-apis-geolocationmanager.md#location)> | 是 | 回调函数，返回位置信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('locationChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
3. // 方式一：使用LocationRequest作为入参
4. let requestInfo:geoLocationManager.LocationRequest = {'priority': geoLocationManager.LocationRequestPriority.FIRST_FIX, 'scenario': geoLocationManager.LocationRequestScenario.UNSET, 'timeInterval': 1, 'distanceInterval': 0, 'maxAccuracy': 0}
;
5. let locationChange = (location:geoLocationManager.Location):void => {
6. console.info('locationChange: data: ' + JSON.stringify(location));
7. }
;
8. try {
9. geoLocationManager.on('locationChange', requestInfo, locationChange);
10. }
catch (err) {

11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
14. // 方式二：使用ContinuousLocationRequest作为入参
15. let request:geoLocationManager.ContinuousLocationRequest = {'interval': 1, 'locationScenario': geoLocationManager.UserActivityScenario.NAVIGATION}
;
16. let locationCallback = (location:geoLocationManager.Location):void => {
17. console.info('locationCallback: data: ' + JSON.stringify(location));
18. }
;
19. try {
20. geoLocationManager.on('locationChange', request, locationCallback);
21. }
catch (err) {

22. console.error("errCode:" + err.code + ", message:"  + err.message);
23. }
```

## geoLocationManager.off('locationChange')

支持设备PhonePC/2in1TabletWearable

off(type: 'locationChange', callback?: Callback<Location>): void

关闭位置变化订阅，并删除对应的定位请求。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationChange”，表示位置变化。 |
| callback | Callback<[Location](js-apis-geolocationmanager.md#location)> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('locationChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
3. let requestInfo:geoLocationManager.LocationRequest = {'priority': geoLocationManager.LocationRequestPriority.FIRST_FIX, 'scenario': geoLocationManager.LocationRequestScenario.UNSET, 'timeInterval': 1, 'distanceInterval': 0, 'maxAccuracy': 0}
;
4. let locationChange = (location:geoLocationManager.Location):void => {
5. console.info('locationChange: data: ' + JSON.stringify(location));
6. }
;
7. try {
8. geoLocationManager.on('locationChange', requestInfo, locationChange);
9. geoLocationManager.off('locationChange', locationChange);
10. }
catch (err) {

11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.on('locationError')12+

支持设备PhonePC/2in1TabletWearable

on(type: 'locationError', callback: Callback<LocationError>): void

订阅持续定位过程中的错误码。使用callback异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationError”，表示持续定位过程中的错误码变化。 |
| callback | Callback<[LocationError](js-apis-geolocationmanager.md#locationerror12)> | 是 | 回调函数，返回持续定位过程中的错误码。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('locationError')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
3. let requestInfo:geoLocationManager.LocationRequest = {'priority': geoLocationManager.LocationRequestPriority.FIRST_FIX, 'scenario': geoLocationManager.LocationRequestScenario.UNSET, 'timeInterval': 1, 'distanceInterval': 0, 'maxAccuracy': 0}
;
4. let locationChange = (location:geoLocationManager.Location):void => {
5. console.info('locationChange: data: ' + JSON.stringify(location));
6. }
;
7. try {
8. geoLocationManager.on('locationChange', requestInfo, locationChange);
9. }
catch (err) {

10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
13. let locationErrorChange = (errcode: geoLocationManager.LocationError):void => {
14. console.info('locationErrorChange: data: ' + JSON.stringify(errcode));
15. }
;
16. try {
17. geoLocationManager.on('locationError', locationErrorChange);
18. }
catch (err) {

19. console.error("errCode:" + err.code + ", message:"  + err.message);
20. }
```

## geoLocationManager.off('locationError')12+

支持设备PhonePC/2in1TabletWearable

off(type: 'locationError', callback?: Callback<LocationError>): void

取消订阅持续定位过程中的错误码。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationError”，表示持续定位过程中的错误码变化。 |
| callback | Callback<[LocationError](js-apis-geolocationmanager.md#locationerror12)> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('locationError')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let locationErrorChange = (errcode: geoLocationManager.LocationError):void => {
4. console.info('locationErrorChange: data: ' + JSON.stringify(errcode));
5. };
6. try {
7. geoLocationManager.on('locationError', locationErrorChange);
8. geoLocationManager.off('locationError', locationErrorChange);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.on('locationEnabledChange')

支持设备PhonePC/2in1TabletWearable

on(type: 'locationEnabledChange', callback: Callback<boolean>): void

订阅位置服务状态变化。使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationEnabledChange”，表示位置服务状态。 |
| callback | Callback<boolean> | 是 | 回调函数。返回true表示位置信息开关已经开启；返回false表示位置信息开关已经关闭。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('locationEnabledChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let locationEnabledChange = (state:boolean):void => {
4. console.info('locationEnabledChange: ' + JSON.stringify(state));
5. }
6. try {
7. geoLocationManager.on('locationEnabledChange', locationEnabledChange);
8. } catch (err) {
9. console.error("errCode:" + err.code + ", message:"  + err.message);
10. }
```

## geoLocationManager.off('locationEnabledChange')

支持设备PhonePC/2in1TabletWearable

off(type: 'locationEnabledChange', callback?: Callback<boolean>): void

取消订阅位置服务状态变化。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“locationEnabledChange”，表示位置服务状态。 |
| callback | Callback<boolean> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('locationEnabledChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let locationEnabledChange = (state:boolean):void => {
4. console.info('locationEnabledChange: state: ' + JSON.stringify(state));
5. }
6. try {
7. geoLocationManager.on('locationEnabledChange', locationEnabledChange);
8. geoLocationManager.off('locationEnabledChange', locationEnabledChange);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.on('cachedGnssLocationsChange')

支持设备PhoneTabletWearable

on(type: 'cachedGnssLocationsChange', request: CachedGnssLocationsRequest, callback: Callback<Array<Location>>): void

订阅缓存GNSS定位结果上报事件。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。使用callback异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“cachedGnssLocationsChange”，表示GNSS缓存定位结果上报。 |
| request | [CachedGnssLocationsRequest](js-apis-geolocationmanager.md#cachedgnsslocationsrequest) | 是 | GNSS缓存功能配置参数。 |
| callback | Callback<Array<[Location](js-apis-geolocationmanager.md#location)>> | 是 | 回调函数，返回GNSS缓存位置。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('cachedGnssLocationsChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let cachedLocationsCb = (locations:Array<geoLocationManager.Location>):void => {
4. console.info('cachedGnssLocationsChange: locations: ' + JSON.stringify(locations));
5. }
6. let requestInfo:geoLocationManager.CachedGnssLocationsRequest = {'reportingPeriodSec': 10, 'wakeUpCacheQueueFull': true};
7. try {
8. geoLocationManager.on('cachedGnssLocationsChange', requestInfo, cachedLocationsCb);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.off('cachedGnssLocationsChange')

支持设备PhoneTabletWearable

off(type: 'cachedGnssLocationsChange', callback?: Callback<Array<Location>>): void

取消订阅缓存GNSS定位结果上报事件。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“cachedGnssLocationsChange”，表示GNSS缓存定位结果上报。 |
| callback | Callback<Array<[Location](js-apis-geolocationmanager.md#location)>> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('cachedGnssLocationsChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let cachedLocationsCb = (locations:Array<geoLocationManager.Location>):void => {
4. console.info('cachedGnssLocationsChange: locations: ' + JSON.stringify(locations));
5. }
6. let requestInfo:geoLocationManager.CachedGnssLocationsRequest = {'reportingPeriodSec': 10, 'wakeUpCacheQueueFull': true};
7. try {
8. geoLocationManager.on('cachedGnssLocationsChange', requestInfo, cachedLocationsCb);
9. geoLocationManager.off('cachedGnssLocationsChange');
10. } catch (err) {
11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.on('satelliteStatusChange')

支持设备PhoneTabletWearable

on(type: 'satelliteStatusChange', callback: Callback<SatelliteStatusInfo>): void

订阅GNSS卫星状态信息上报事件。使用callback异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“satelliteStatusChange”，表示订阅GNSS卫星状态信息上报。 |
| callback | Callback<[SatelliteStatusInfo](js-apis-geolocationmanager.md#satellitestatusinfo)> | 是 | 回调函数，返回GNSS卫星状态信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('satelliteStatusChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let gnssStatusCb = (satelliteStatusInfo:geoLocationManager.SatelliteStatusInfo):void => {
4. console.info('satelliteStatusChange: ' + JSON.stringify(satelliteStatusInfo));
5. // 表示卫星个数
6. let totalNumber: number = satelliteStatusInfo.satellitesNumber;
7. let satelliteIds: Array<number> = satelliteStatusInfo.satelliteIds;
8. let carrierToNoiseDensitys: Array<number> = satelliteStatusInfo.carrierToNoiseDensitys;
9. let altitudes: Array<number> = satelliteStatusInfo.altitudes;
10. let azimuths: Array<number> = satelliteStatusInfo.azimuths;
11. let carrierFrequencies: Array<number> = satelliteStatusInfo.carrierFrequencies;
12. let satelliteConstellations: Array<geoLocationManager.SatelliteConstellationCategory> | undefined = satelliteStatusInfo.satelliteConstellation;
13. let satelliteAdditionalInfos: Array<number> | undefined = satelliteStatusInfo.satelliteAdditionalInfo;
14. for (let i = 0;i < totalNumber;i++) {
15. // 卫星的ID
16. let satelliteId: Number = satelliteIds[i];
17. // 表示卫星的ID为 ${satelliteId} 的卫星的载波噪声功率谱密度比
18. let carrierToNoiseDensity: Number = carrierToNoiseDensitys[i];
19. // 表示卫星的ID为 ${satelliteId} 的卫星的高度角信息
20. let altitude: Number = altitudes[i];
21. // 表示卫星的ID为 ${satelliteId} 的卫星的方位角
22. let azimuth: Number = azimuths[i];
23. // 表示卫星的ID为 ${satelliteId} 的卫星的载波频率
24. let carrierFrequencie: Number = carrierFrequencies[i];
25. if (satelliteConstellations != undefined) {
26. // 表示卫星的ID为 ${satelliteId} 的卫星的星座类型
27. let satelliteConstellation: geoLocationManager.SatelliteConstellationCategory = satelliteConstellations[i];
28. }
29. if (satelliteAdditionalInfos != undefined) {
30. // 表示卫星的ID为 ${satelliteId} 的卫星的附加信息；表示是否在最新的位置解算中使用了本卫星，是否具有星历数据，是否具有年历数据，是否具有载波频率信息等。
31. let satelliteAdditionalInfo: Number = satelliteAdditionalInfos[i];
32. }
33. }
34. }

36. try {
37. geoLocationManager.on('satelliteStatusChange', gnssStatusCb);
38. } catch (err) {
39. console.error("errCode:" + err.code + ", message:"  + err.message);
40. }
```

## geoLocationManager.off('satelliteStatusChange')

支持设备PhoneTabletWearable

off(type: 'satelliteStatusChange', callback?: Callback<SatelliteStatusInfo>): void

取消订阅GNSS卫星状态信息上报事件。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“satelliteStatusChange”，表示订阅GNSS卫星状态信息上报。 |
| callback | Callback<[SatelliteStatusInfo](js-apis-geolocationmanager.md#satellitestatusinfo)> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('satelliteStatusChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let gnssStatusCb = (satelliteStatusInfo:geoLocationManager.SatelliteStatusInfo):void => {
4. console.info('satelliteStatusChange: ' + JSON.stringify(satelliteStatusInfo));
5. }
6. try {
7. geoLocationManager.on('satelliteStatusChange', gnssStatusCb);
8. geoLocationManager.off('satelliteStatusChange', gnssStatusCb);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.on('nmeaMessage')

支持设备PhoneTabletWearable

on(type: 'nmeaMessage', callback: Callback<string>): void

订阅GNSS NMEA信息上报事件。使用callback异步回调。

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“nmeaMessage”，表示订阅GNSS NMEA信息上报。 |
| callback | Callback<string> | 是 | 回调函数，返回GNSS NMEA信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('nmeaMessage')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let nmeaCb = (str:string):void => {
4. console.info('nmeaMessage: ' + JSON.stringify(str));
5. }

7. try {
8. geoLocationManager.on('nmeaMessage', nmeaCb );
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.off('nmeaMessage')

支持设备PhoneTabletWearable

off(type: 'nmeaMessage', callback?: Callback<string>): void

取消订阅GNSS NMEA信息上报事件。

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“nmeaMessage”，表示订阅GNSS NMEA信息上报。 |
| callback | Callback<string> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('nmeaMessage')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let nmeaCb = (str:string):void => {
4. console.info('nmeaMessage: ' + JSON.stringify(str));
5. }

7. try {
8. geoLocationManager.on('nmeaMessage', nmeaCb);
9. geoLocationManager.off('nmeaMessage', nmeaCb);
10. } catch (err) {
11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.on('gnssFenceStatusChange')

支持设备PhoneTablet

on(type: 'gnssFenceStatusChange', request: GeofenceRequest, want: WantAgent): void

添加一个围栏，并订阅地理围栏事件。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Geofence

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“gnssFenceStatusChange”，表示订阅围栏事件上报。 |
| request | [GeofenceRequest](js-apis-geolocationmanager.md#geofencerequest) | 是 | 围栏的配置参数。 |
| want | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 用于接收地理围栏事件上报（进出围栏）。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('gnssFenceStatusChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301600 | Failed to operate the geofence. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { wantAgent } from '@kit.AbilityKit';

5. let wantAgentInfo:wantAgent.WantAgentInfo = {
6. wants: [
7. {
8. bundleName: "com.example.myapplication",
9. abilityName: "EntryAbility",
10. action: "action1"
11. }
12. ],
13. actionType: wantAgent.OperationType.START_ABILITY,
14. requestCode: 0,
15. wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
16. };

18. wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj) => {
19. let requestInfo:geoLocationManager.GeofenceRequest = {'scenario': 0x301, "geofence": {"latitude": 31.12, "longitude": 121.11, "radius": 100, "expiration": 10000}};
20. try {
21. geoLocationManager.on('gnssFenceStatusChange', requestInfo, wantAgentObj);
22. } catch (err) {
23. console.error("errCode:" + err.code + ", message:"  + err.message);
24. }
25. });
```

## geoLocationManager.off('gnssFenceStatusChange')

支持设备PhoneTablet

off(type: 'gnssFenceStatusChange', request: GeofenceRequest, want: WantAgent): void

删除一个围栏，并取消订阅该围栏事件。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Geofence

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“gnssFenceStatusChange”，表示订阅围栏事件上报。 |
| request | [GeofenceRequest](js-apis-geolocationmanager.md#geofencerequest) | 是 | 围栏的配置参数。 |
| want | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 用于接收地理围栏事件上报（进出围栏）。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('gnssFenceStatusChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301600 | Failed to operate the geofence. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { wantAgent } from '@kit.AbilityKit';

5. let wantAgentInfo:wantAgent.WantAgentInfo = {
6. wants: [
7. {
8. bundleName: "com.example.myapplication",
9. abilityName: "EntryAbility",
10. action: "action1",
11. }
12. ],
13. actionType: wantAgent.OperationType.START_ABILITY,
14. requestCode: 0,
15. wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
16. };

18. wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj) => {
19. let requestInfo:geoLocationManager.GeofenceRequest = {'scenario': 0x301, "geofence": {"latitude": 31.12, "longitude": 121.11, "radius": 100, "expiration": 10000}};;
20. try {
21. geoLocationManager.on('gnssFenceStatusChange', requestInfo, wantAgentObj);
22. geoLocationManager.off('gnssFenceStatusChange', requestInfo, wantAgentObj);
23. } catch (err) {
24. console.error("errCode:" + err.code + ", message:"  + err.message);
25. }
26. });
```

## geoLocationManager.on('countryCodeChange')

支持设备PhonePC/2in1TabletWearable

on(type: 'countryCodeChange', callback: Callback<CountryCode>): void

订阅国家码信息变化事件。使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“countryCodeChange”，表示订阅国家码信息变化事件。 |
| callback | Callback<[CountryCode](js-apis-geolocationmanager.md#countrycode)> | 是 | 回调函数，返回国家码信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('countryCodeChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301500 | Failed to query the area information. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let callback = (code:geoLocationManager.CountryCode):void => {
4. console.info('countryCodeChange: ' + JSON.stringify(code));
5. }

7. try {
8. geoLocationManager.on('countryCodeChange', callback);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.off('countryCodeChange')

支持设备PhonePC/2in1TabletWearable

off(type: 'countryCodeChange', callback?: Callback<CountryCode>): void

取消订阅国家码变化事件。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“countryCodeChange”，表示取消订阅国家码信息变化事件。 |
| callback | Callback<[CountryCode](js-apis-geolocationmanager.md#countrycode)> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('countryCodeChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301500 | Failed to query the area information. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let callback = (code:geoLocationManager.CountryCode):void => {
4. console.info('countryCodeChange: ' + JSON.stringify(code));
5. }

7. try {
8. geoLocationManager.on('countryCodeChange', callback);
9. geoLocationManager.off('countryCodeChange', callback);
10. } catch (err) {
11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.getCurrentLocation

支持设备PhonePC/2in1TabletWearable

getCurrentLocation(request: CurrentLocationRequest | SingleLocationRequest, callback: AsyncCallback<Location>): void

获取当前位置，使用callback异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [CurrentLocationRequest](js-apis-geolocationmanager.md#currentlocationrequest) | [SingleLocationRequest](js-apis-geolocationmanager.md#singlelocationrequest12) | 是 | 设置位置请求参数。  SingleLocationRequest为API12新增参数。 |
| callback | AsyncCallback<[Location](js-apis-geolocationmanager.md#location)> | 是 | 回调函数，返回当前位置信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCurrentLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
3. // 方式一：使用CurrentLocationRequest作为入参
4. let requestInfo:geoLocationManager.CurrentLocationRequest = {'priority': geoLocationManager.LocationRequestPriority.FIRST_FIX, 'scenario': geoLocationManager.LocationRequestScenario.UNSET,'maxAccuracy': 0}
;
5. let locationChange = (err:BusinessError, location:geoLocationManager.Location):void => {
6. if (err) {

7. console.error('locationChange: err=' + JSON.stringify(err));
8. }
9. if (location) {

10. console.info('locationChange: location=' + JSON.stringify(location));
11. }
12. }
;
14. try {
15. geoLocationManager.getCurrentLocation(requestInfo, locationChange);
16. }
catch (err) {

17. console.error("errCode:" + err.code + ", message:"  + err.message);
18. }
20. // 方式二：使用SingleLocationRequest作为入参
21. let request:geoLocationManager.SingleLocationRequest = {'locatingTimeoutMs': 10000, 'locatingPriority': geoLocationManager.LocatingPriority.PRIORITY_ACCURACY}
;
22. let locationCallback = (err:BusinessError, location:geoLocationManager.Location):void => {
23. if (err) {

24. console.error('locationChange: err=' + JSON.stringify(err));
25. }
26. if (location) {

27. console.info('locationChange: location=' + JSON.stringify(location));
28. }
29. }
;
31. try {
32. geoLocationManager.getCurrentLocation(request, locationCallback);
33. }
catch (err) {

34. console.error("errCode:" + err.code + ", message:"  + err.message);
35. }
```

## geoLocationManager.getCurrentLocation

支持设备PhonePC/2in1TabletWearable

getCurrentLocation(callback: AsyncCallback<Location>): void

获取当前位置，使用callback异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[Location](js-apis-geolocationmanager.md#location)> | 是 | 回调函数，返回当前位置信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCurrentLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. let locationChange = (err:BusinessError, location:geoLocationManager.Location) => {
4. if (err) {
5. console.error('locationChange: err=' + JSON.stringify(err));
6. }
7. if (location) {
8. console.info('locationChange: location=' + JSON.stringify(location));
9. }
10. };

12. try {
13. geoLocationManager.getCurrentLocation(locationChange);
14. } catch (err) {
15. console.error("errCode:" + err.code + ", message:"  + err.message);
16. }
```

## geoLocationManager.getCurrentLocation

支持设备PhonePC/2in1TabletWearable

getCurrentLocation(request?: CurrentLocationRequest | SingleLocationRequest): Promise<Location>

获取当前位置，使用Promise异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [CurrentLocationRequest](js-apis-geolocationmanager.md#currentlocationrequest) | [SingleLocationRequest](js-apis-geolocationmanager.md#singlelocationrequest12) | 否 | 设置位置请求参数。  SingleLocationRequest为API12新增参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[Location](js-apis-geolocationmanager.md#location)> | Promise对象，返回当前位置信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCurrentLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager }
from '@kit.LocationKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // 方式一：使用CurrentLocationRequest作为入参
5. let requestInfo:geoLocationManager.CurrentLocationRequest = {'priority': geoLocationManager.LocationRequestPriority.FIRST_FIX, 'scenario': geoLocationManager.LocationRequestScenario.UNSET,'maxAccuracy': 0}
;
6. try {
7. geoLocationManager.getCurrentLocation(requestInfo).then((result) => {
8. console.info('current location: ' + JSON.stringify(result));
9. }
)
10. .catch((error:BusinessError) => {
11. console.error('promise, getCurrentLocation: error=' + JSON.stringify(error));
12. }
);
13. }
catch (err) {

14. console.error("errCode:" + err.code + ", message:"  + err.message);
15. }
17. // 方式二：使用SingleLocationRequest作为入参
18. let request:geoLocationManager.SingleLocationRequest = {'locatingTimeoutMs': 10000, 'locatingPriority': geoLocationManager.LocatingPriority.PRIORITY_ACCURACY}
;
19. try {
20. geoLocationManager.getCurrentLocation(request).then((result) => {
21. console.info('current location: ' + JSON.stringify(result));
22. }
)
23. .catch((error:BusinessError) => {
24. console.error('promise, getCurrentLocation: error=' + JSON.stringify(error));
25. }
);
26. }
catch (err) {

27. console.error("errCode:" + err.code + ", message:"  + err.message);
28. }
```

## geoLocationManager.getLastLocation

支持设备PhonePC/2in1TabletWearable

getLastLocation(): Location

获取上一次位置。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [Location](js-apis-geolocationmanager.md#location) | 位置信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getLastLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let location = geoLocationManager.getLastLocation();
4. } catch (err) {
5. console.error("errCode:" + err.code + ", message:"  + err.message);
6. }
```

## geoLocationManager.isLocationEnabled

支持设备PhonePC/2in1TabletWearable

isLocationEnabled(): boolean

判断位置服务是否已经开启。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | true：位置信息开关已开启。  false：位置信息开关已关闭。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call ${geoLocationManager.isLocationEnabled} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let locationEnabled = geoLocationManager.isLocationEnabled();
4. } catch (err) {
5. console.error("errCode:" + err.code + ", message:"  + err.message);
6. }
```

## geoLocationManager.getAddressesFromLocation

支持设备PhonePC/2in1TabletWearable

getAddressesFromLocation(request: ReverseGeoCodeRequest, callback: AsyncCallback<Array<GeoAddress>>): void

调用逆地理编码服务，将坐标转换为地理描述，使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Geocoder

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [ReverseGeoCodeRequest](js-apis-geolocationmanager.md#reversegeocoderequest) | 是 | 设置逆地理编码请求的相关参数。 |
| callback | AsyncCallback<Array<[GeoAddress](js-apis-geolocationmanager.md#geoaddress)>> | 是 | 回调函数，返回逆地理编码结果。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getAddressesFromLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301300 | Reverse geocoding query failed. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. let reverseGeocodeRequest:geoLocationManager.ReverseGeoCodeRequest = {"latitude": 31.12, "longitude": 121.11, "maxItems": 1};
3. try {
4. geoLocationManager.getAddressesFromLocation(reverseGeocodeRequest, (err, data) => {
5. if (err) {
6. console.error('getAddressesFromLocation: err=' + JSON.stringify(err));
7. }
8. if (data) {
9. console.info('getAddressesFromLocation: data=' + JSON.stringify(data));
10. }
11. });
12. } catch (err) {
13. console.error("errCode:" + err.code + ", message:"  + err.message);
14. }
```

## geoLocationManager.getAddressesFromLocation

支持设备PhonePC/2in1TabletWearable

getAddressesFromLocation(request: ReverseGeoCodeRequest): Promise<Array<GeoAddress>>

调用逆地理编码服务，将坐标转换为地理描述，使用Promise异步回调。

**系统能力**：SystemCapability.Location.Location.Geocoder

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [ReverseGeoCodeRequest](js-apis-geolocationmanager.md#reversegeocoderequest) | 是 | 设置逆地理编码请求的相关参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[GeoAddress](js-apis-geolocationmanager.md#geoaddress)>> | Promise对象，返回地理描述信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getAddressesFromLocation} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301300 | Reverse geocoding query failed. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. let reverseGeocodeRequest:geoLocationManager.ReverseGeoCodeRequest = {"latitude": 31.12, "longitude": 121.11, "maxItems": 1};
4. try {
5. geoLocationManager.getAddressesFromLocation(reverseGeocodeRequest).then((data) => {
6. console.info('getAddressesFromLocation: ' + JSON.stringify(data));
7. })
8. .catch((error:BusinessError) => {
9. console.error('promise, getAddressesFromLocation: error=' + JSON.stringify(error));
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.getAddressesFromLocationName

支持设备PhonePC/2in1TabletWearable

getAddressesFromLocationName(request: GeoCodeRequest, callback: AsyncCallback<Array<GeoAddress>>): void

调用地理编码服务，将地理描述转换为具体坐标，使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Geocoder

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [GeoCodeRequest](js-apis-geolocationmanager.md#geocoderequest) | 是 | 设置地理编码请求的相关参数。 |
| callback | AsyncCallback<Array<[GeoAddress](js-apis-geolocationmanager.md#geoaddress)>> | 是 | 回调函数，返回地理编码结果。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getAddressesFromLocationName} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301400 | Geocoding query failed. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. let geocodeRequest:geoLocationManager.GeoCodeRequest = {"description": "上海市浦东新区xx路xx号", "maxItems": 1};
3. try {
4. geoLocationManager.getAddressesFromLocationName(geocodeRequest, (err, data) => {
5. if (err) {
6. console.error('getAddressesFromLocationName: err=' + JSON.stringify(err));
7. }
8. if (data) {
9. console.info('getAddressesFromLocationName: data=' + JSON.stringify(data));
10. }
11. });
12. } catch (err) {
13. console.error("errCode:" + err.code + ", message:"  + err.message);
14. }
```

## geoLocationManager.getAddressesFromLocationName

支持设备PhonePC/2in1TabletWearable

getAddressesFromLocationName(request: GeoCodeRequest): Promise<Array<GeoAddress>>

调用地理编码服务，将地理描述转换为具体坐标，使用Promise异步回调。

**系统能力**：SystemCapability.Location.Location.Geocoder

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| request | [GeoCodeRequest](js-apis-geolocationmanager.md#geocoderequest) | 是 | 设置地理编码请求的相关参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[GeoAddress](js-apis-geolocationmanager.md#geoaddress)>> | Promise对象，返回地理编码查询结果。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getAddressesFromLocationName} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301400 | Geocoding query failed. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. let geocodeRequest:geoLocationManager.GeoCodeRequest = {"description": "上海市浦东新区xx路xx号", "maxItems": 1};
4. try {
5. geoLocationManager.getAddressesFromLocationName(geocodeRequest).then((result) => {
6. console.info('getAddressesFromLocationName: ' + JSON.stringify(result));
7. })
8. .catch((error:BusinessError) => {
9. console.error('promise, getAddressesFromLocationName: error=' + JSON.stringify(error));
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.isGeocoderAvailable

支持设备PhonePC/2in1TabletWearable

isGeocoderAvailable(): boolean

判断地理编码与逆地理编码服务状态。

**系统能力**：SystemCapability.Location.Location.Geocoder

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | true:地理编码与逆地理编码服务可用。  false：地理编码与逆地理编码服务不可用。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call ${geoLocationManager.isGeocoderAvailable} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let isAvailable = geoLocationManager.isGeocoderAvailable();
4. } catch (err) {
5. console.error("errCode:" + err.code + ", message:"  + err.message);
6. }
```

## geoLocationManager.getCachedGnssLocationsSize

支持设备PhoneTabletWearable

getCachedGnssLocationsSize(callback: AsyncCallback<number>): void

获取GNSS芯片缓存位置的个数。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。使用callback异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数，返回GNSS芯片缓存位置个数。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCachedGnssLocationsSize} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. geoLocationManager.getCachedGnssLocationsSize((err, size) => {
4. if (err) {
5. console.error('getCachedGnssLocationsSize: err=' + JSON.stringify(err));
6. }
7. if (size) {
8. console.info('getCachedGnssLocationsSize: size=' + JSON.stringify(size));
9. }
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.getCachedGnssLocationsSize

支持设备PhoneTabletWearable

getCachedGnssLocationsSize(): Promise<number>

获取GNSS芯片缓存位置的个数。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。使用Promise异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回GNSS缓存位置的个数。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCachedGnssLocationsSize} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. try {
4. geoLocationManager.getCachedGnssLocationsSize().then((result) => {
5. console.info('promise, getCachedGnssLocationsSize: ' + JSON.stringify(result));
6. })
7. .catch((error:BusinessError) => {
8. console.error('promise, getCachedGnssLocationsSize: error=' + JSON.stringify(error));
9. });
10. } catch (err) {
11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.flushCachedGnssLocations

支持设备PhoneTabletWearable

flushCachedGnssLocations(callback: AsyncCallback<void>): void

读取并清空GNSS芯片所有缓存位置。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。使用callback异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当操作成功，err为undefined，否则为错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.flushCachedGnssLocations} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. geoLocationManager.flushCachedGnssLocations((err) => {
4. if (err) {
5. console.error('flushCachedGnssLocations: err=' + JSON.stringify(err));
6. }
7. });
8. } catch (err) {
9. console.error("errCode:" + err.code + ", message:"  + err.message);
10. }
```

## geoLocationManager.flushCachedGnssLocations

支持设备PhoneTabletWearable

flushCachedGnssLocations(): Promise<void>

读取并清空GNSS芯片所有缓存位置。该接口功能由GNSS定位芯片提供（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。使用Promise异步回调。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Gnss

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.flushCachedGnssLocations} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301200 | Failed to obtain the geographical location. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. try {
4. geoLocationManager.flushCachedGnssLocations().then(() => {
5. console.info('promise, flushCachedGnssLocations success');
6. })
7. .catch((error:BusinessError) => {
8. console.error('promise, flushCachedGnssLocations: error=' + JSON.stringify(error));
9. });
10. } catch (err) {
11. console.error("errCode:" + err.code + ", message:"  + err.message);
12. }
```

## geoLocationManager.sendCommand

支持设备PhonePC/2in1TabletWearable

sendCommand(command: LocationCommand, callback: AsyncCallback<void>): void

给位置服务子系统的各个部件发送扩展命令。使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | [LocationCommand](js-apis-geolocationmanager.md#locationcommand) | 是 | 指定目标场景，和将要发送的命令（字符串）。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当命令发送成功，err为undefined，否则为错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.sendCommand} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. let requestInfo:geoLocationManager.LocationCommand = {'scenario': 0x301, 'command': "command_1"};
3. try {
4. geoLocationManager.sendCommand(requestInfo, (err) => {
5. if (err) {
6. console.error('sendCommand: err=' + JSON.stringify(err));
7. }
8. });
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.sendCommand

支持设备PhonePC/2in1TabletWearable

sendCommand(command: LocationCommand): Promise<void>

给位置服务子系统的各个部件发送扩展命令。使用Promise异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | [LocationCommand](js-apis-geolocationmanager.md#locationcommand) | 是 | 指定目标场景，和将要发送的命令（字符串）。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.sendCommand} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. let requestInfo:geoLocationManager.LocationCommand = {'scenario': 0x301, 'command': "command_1"};
4. try {
5. geoLocationManager.sendCommand(requestInfo).then(() => {
6. console.info('promise, sendCommand success');
7. })
8. .catch((error:BusinessError) => {
9. console.error('promise, sendCommand: error=' + JSON.stringify(error));
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.getCountryCode

支持设备PhonePC/2in1TabletWearable

getCountryCode(callback: AsyncCallback<CountryCode>): void

查询当前的国家码。使用callback异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[CountryCode](js-apis-geolocationmanager.md#countrycode)> | 是 | 回调函数，返回国家码信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCountryCode} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301500 | Failed to query the area information. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. geoLocationManager.getCountryCode((err, result) => {
4. if (err) {
5. console.error('getCountryCode: err=' + JSON.stringify(err));
6. }
7. if (result) {
8. console.info('getCountryCode: result=' + JSON.stringify(result));
9. }
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.getCountryCode

支持设备PhonePC/2in1TabletWearable

getCountryCode(): Promise<CountryCode>

查询当前的国家码。使用Promise异步回调。

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[CountryCode](js-apis-geolocationmanager.md#countrycode)> | Promise对象，返回国家码信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCountryCode} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301500 | Failed to query the area information. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. try {
4. geoLocationManager.getCountryCode()
5. .then((result) => {
6. console.info('promise, getCountryCode: result=' + JSON.stringify(result));
7. })
8. .catch((error:BusinessError) => {
9. console.error('promise, getCountryCode: error=' + JSON.stringify(error));
10. });
11. } catch (err) {
12. console.error("errCode:" + err.code + ", message:"  + err.message);
13. }
```

## geoLocationManager.addGnssGeofence12+

支持设备PhoneTablet

addGnssGeofence(fenceRequest: GnssGeofenceRequest): Promise<number>

添加一个GNSS地理围栏，并订阅地理围栏事件。使用Promise异步回调。

APP可以在入参[GnssGeofenceRequest](js-apis-geolocationmanager.md#gnssgeofencerequest12)中传入回调函数用于接收地理围栏事件；也可以传入通知对象[NotificationRequest](js-apis-notification.md#notificationrequest)，在系统识别到地理围栏事件发生时会弹出APP创建的通知。

GNSS地理围栏功能依赖GNSS定位芯片（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Geofence

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fenceRequest | [GnssGeofenceRequest](js-apis-geolocationmanager.md#gnssgeofencerequest12) | 是 | 添加GNSS地理围栏请求参数。  包含圆形围栏信息、需要监听的地理围栏事件、地理围栏事件触发后弹出的通知对象和监听地理围栏事件的回调函数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回地理围栏ID。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.addGnssGeofence} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301601 | The number of geofences exceeds the maximum. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { notificationManager } from '@kit.NotificationKit';
4. // 创建围栏
5. let geofence: geoLocationManager.Geofence = {
6. "latitude": 34.12, "longitude": 124.11, "radius": 10000.0, "expiration": 10000.0
7. }
8. // 指定APP需要监听的地理围栏事件类型，这里表示需要监听进入围栏和退出围栏事件
9. let transitionStatusList: Array<geoLocationManager.GeofenceTransitionEvent> = [
10. geoLocationManager.GeofenceTransitionEvent.GEOFENCE_TRANSITION_EVENT_ENTER,
11. geoLocationManager.GeofenceTransitionEvent.GEOFENCE_TRANSITION_EVENT_EXIT,
12. ];
13. // 创建GEOFENCE_TRANSITION_EVENT_ENTER事件对应的通知对象
14. let notificationRequest1: notificationManager.NotificationRequest = {
15. id: 1,
16. content: {
17. notificationContentType: notificationManager.ContentType.NOTIFICATION_CONTENT_BASIC_TEXT,
18. normal: {
19. title: "围栏通知",
20. text: "围栏进入",
21. additionalText: ""
22. }
23. }
24. };
25. // 创建GEOFENCE_TRANSITION_EVENT_EXIT事件对应的通知对象
26. let notificationRequest2: notificationManager.NotificationRequest = {
27. id: 2,
28. content: {
29. notificationContentType: notificationManager.ContentType.NOTIFICATION_CONTENT_BASIC_TEXT,
30. normal: {
31. title: '围栏通知',
32. text: '围栏退出',
33. additionalText: ""
34. }
35. }
36. };
37. // 把创建的通知对象存入Array中，存入顺序与transitionStatusList一致
38. let notificationRequestList: Array<notificationManager.NotificationRequest> =
39. [notificationRequest1, notificationRequest2];
40. // 构造GNSS地理围栏请求对象gnssGeofenceRequest
41. let gnssGeofenceRequest: geoLocationManager.GnssGeofenceRequest = {
42. // 围栏属性，包含圆心和半径等信息
43. geofence: geofence,
44. // 指定APP需要监听的地理围栏事件类型
45. monitorTransitionEvents: transitionStatusList,
46. // 地理围栏事件对应的通知对象，该参数为可选
47. notifications: notificationRequestList,
48. // 用于监听围栏事件的callback
49. geofenceTransitionCallback: (err : BusinessError, transition : geoLocationManager.GeofenceTransition) => {
50. if (err) {
51. console.error('geofenceTransitionCallback: err=' + JSON.stringify(err));
52. }
53. if (transition) {
54. console.info("GeofenceTransition: %{public}s", JSON.stringify(transition));
55. }
56. }
57. }
58. try {
59. // 添加围栏
60. geoLocationManager.addGnssGeofence(gnssGeofenceRequest).then((id) => {
61. // 围栏添加成功后返回围栏ID
62. console.info("addGnssGeofence success, fence id: " + id);
63. let fenceId = id;
64. }).catch((err: BusinessError) => {
65. console.error("addGnssGeofence failed, promise errCode:" + (err as BusinessError).code +
66. ",errMessage:" + (err as BusinessError).message);
67. });
68. } catch(error) {
69. console.error("addGnssGeofence failed, err:" + JSON.stringify(error));
70. }
```

## geoLocationManager.removeGnssGeofence12+

支持设备PhoneTablet

removeGnssGeofence(geofenceId: number): Promise<void>

删除一个GNSS地理围栏，并取消订阅该地理围栏事件。使用Promise异步回调。

GNSS地理围栏功能依赖GNSS定位芯片（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Geofence

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| geofenceId | number | 是 | GNSS地理围栏的ID。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.removeGnssGeofence} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301602 | Failed to delete a geofence due to an incorrect ID. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. // fenceId是在geoLocationManager.addGnssGeofence执行成功后获取的
4. let fenceId = 1;
5. try {
6. geoLocationManager.removeGnssGeofence(fenceId).then(() => {
7. console.info("removeGnssGeofence success fenceId:" + fenceId);
8. }).catch((error : BusinessError) => {
9. console.error("removeGnssGeofence: error=" + JSON.stringify(error));
10. });
11. } catch(error) {
12. console.error("removeGnssGeofence: error=" + JSON.stringify(error));
13. }
```

## geoLocationManager.getGeofenceSupportedCoordTypes12+

支持设备PhoneTablet

getGeofenceSupportedCoordTypes(): Array<CoordinateSystemType>

获取地理围栏功能支持的坐标系列表。

**系统能力**：SystemCapability.Location.Location.Geofence

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Array<[CoordinateSystemType](js-apis-geolocationmanager.md#coordinatesystemtype12)> | 地理围栏功能支持的坐标系列表。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getGeofenceSupportedCoordTypes} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let supportedCoordTypes: Array<geoLocationManager.CoordinateSystemType> = geoLocationManager.getGeofenceSupportedCoordTypes();
4. console.info("getGeofenceSupportedCoordTypes return:" + JSON.stringify(supportedCoordTypes));
5. } catch(error) {
6. console.error("getGeofenceSupportedCoordTypes: error=" + JSON.stringify(error));
7. }
```

## geoLocationManager.getCurrentWifiBssidForLocating14+

支持设备PhonePC/2in1TabletWearable

getCurrentWifiBssidForLocating(): string

获取连接的Wi-Fi AP（Access Point）的Bssid（Basic Service Set Identifier）信息

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | Wi-Fi Bssid |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getCurrentWifiBssidForLocating()} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |
| 3301900 | Failed to obtain the BSSID of the Wi-Fi hotspot. The Wi-Fi network is not connected. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let bssid: string = geoLocationManager.getCurrentWifiBssidForLocating();
4. console.info("get wifi bssid:" + bssid);
5. } catch(error) {
6. console.error("getCurrentWifiBssidForLocating: errCode" + error.code + ", errMessage" + error.message);
7. }
```

## geoLocationManager.on('bluetoothScanResultChange')16+

支持设备PhonePC/2in1TabletWearable

on(type: 'bluetoothScanResultChange', callback: Callback<BluetoothScanResult>): void

订阅蓝牙扫描信息上报事件，使用callback异步回调。

本API需要开发者向[locationkit@huawei.com](mailto:locationkit@huawei.com)发送邮件申请，请在邮件中写明使用该API的业务场景和获取蓝牙deviceId（MAC）的真实用途，申请审批通过后会方可使用。

本API会启动蓝牙扫描，为了避免产生较多功耗，需要开发者在适当的时机调用 [geoLocationManager.off('bluetoothScanResultChange')](js-apis-geolocationmanager.md#geolocationmanageroffbluetoothscanresultchange16)接口停止蓝牙扫描。

当前仅支持扫描BLE设备。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION 和 ohos.permission.LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“bluetoothScanResultChange”，表示订阅蓝牙扫描信息上报事件。 |
| callback | Callback<[BluetoothScanResult](js-apis-geolocationmanager.md#bluetoothscanresult16)> | 是 | 回调函数，返回蓝牙扫描信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.on('bluetoothScanResultChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

4. let callback = (result: geoLocationManager.BluetoothScanResult):void => {
5. console.info('bluetoothScanResultChange: ' + JSON.stringify(result));
6. };
7. try {
8. geoLocationManager.on('bluetoothScanResultChange', callback);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.off('bluetoothScanResultChange')16+

支持设备PhonePC/2in1TabletWearable

off(type: 'bluetoothScanResultChange', callback?: Callback<BluetoothScanResult>): void

取消订阅蓝牙扫描信息上报事件并停止蓝牙扫描。

**需要权限**：ohos.permission.APPROXIMATELY_LOCATION 和 ohos.permission.LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 设置事件类型。type为“bluetoothScanResultChange”，表示停止订阅蓝牙扫描信息上报事件。 |
| callback | Callback<[BluetoothScanResult](js-apis-geolocationmanager.md#bluetoothscanresult16)> | 否 | 需要取消订阅的回调函数。该回调函数需要与on接口传入的回调函数保持一致。若无此参数，则取消当前类型的所有订阅。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.off('bluetoothScanResultChange')} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';

3. let callback = (result: geoLocationManager.BluetoothScanResult):void => {
4. console.info('bluetoothScanResultChange: ' + JSON.stringify(result));
5. };
6. try {
7. geoLocationManager.on('bluetoothScanResultChange', callback);
8. geoLocationManager.off('bluetoothScanResultChange', callback);
9. } catch (err) {
10. console.error("errCode:" + err.code + ", message:"  + err.message);
11. }
```

## geoLocationManager.isPoiServiceSupported20+

支持设备PhonePC/2in1TabletWearable

isPoiServiceSupported(): boolean

查询系统（即软件）是否支持POI服务。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | true:POI服务可用。  false:POI服务不可用。 |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. let poiServiceState = geoLocationManager.isPoiServiceSupported();
3. console.info("poiServiceState:" + poiServiceState);
```

## geoLocationManager.getPoiInfo20+

支持设备PhonePC/2in1TabletWearable

getPoiInfo(): Promise<PoiInfo>

获取当前位置附近的POI信息。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.LOCATION 和 ohos.permission.APPROXIMATELY_LOCATION

**系统能力**：SystemCapability.Location.Location.Core

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[PoiInfo](js-apis-geolocationmanager.md#poiinfo19)> | 当前位置附近的POI信息。 |

**错误码**：

以下错误码的详细介绍请参见[位置服务子系统错误码](errorcode-geolocationmanager.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call ${geoLocationManager.getPoiInfo} due to limited device capabilities. |
| 3301000 | The location service is unavailable. |
| 3301100 | The location switch is off. |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. if (geoLocationManager.isPoiServiceSupported()) {
4. geoLocationManager.getPoiInfo().then((poiInfo) => {
5. if (poiInfo !== undefined) {
6. console.info("get PoiInfo:" + JSON.stringify(poiInfo));
7. }
8. })
9. }
10. } catch(error) {
11. console.error("getPoiInfo errCode:" + error.code + ", errMessage:" + error.message);
12. }
```

## geoLocationManager.getDistanceBetweenLocations20+

支持设备PhonePC/2in1TabletWearable

getDistanceBetweenLocations(location1: Location, location2: Location): number

获取两个位置之间的直线距离。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Location.Location.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| location1 | [Location](js-apis-geolocationmanager.md#location) | 是 | 位置1。 |
| location2 | [Location](js-apis-geolocationmanager.md#location) | 是 | 位置2。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 两个位置之间的直线距离，单位为米。 |

**示例**

收起

自动换行

深色代码主题

复制

```typescript
1. import { geoLocationManager } from '@kit.LocationKit';
2. try {
3. let location1: geoLocationManager.Location = {"latitude": 30.12, "longitude": 120.11, "altitude": 0, "accuracy": 0,
4. "speed": 0, "timeStamp": 0, "direction": 0, "timeSinceBoot": 0, "additionSize": 0}
5. let location2: geoLocationManager.Location = {"latitude": 30.12, "longitude": 120.11, "altitude": 0, "accuracy": 0,
6. "speed": 0, "timeStamp": 0, "direction": 0, "timeSinceBoot": 0, "additionSize": 0}
7. let distance = geoLocationManager.getDistanceBetweenLocations(location1, location2);
8. console.info("distance:" + distance);
9. } catch(error) {
10. console.error("getDistanceBetweenLocations: errCode" + error.code + ", errMessage" + error.message);
11. }
```
