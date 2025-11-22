---
title: petalMaps（拉起地图应用）-ArkTS API-Map Kit（地图服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-petal-maps
generated: '2025-10-18 18:17:43'
---

本模块提供拉起地图应用功能。

**起始版本：**5.0.3(15)

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { petalMaps }
from '@kit.MapKit';
```

## openMapHomePage

支持设备PhonePC/2in1TabletWearable

openMapHomePage(context: common.Context): Promise<void>

根据提供的参数打开地图应用首页。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600014 | Failed to start the map app. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. await petalMaps.openMapHomePage(this.getUIContext().getHostContext());
```

## openMapPoiDetail

支持设备PhonePC/2in1TabletWearable

openMapPoiDetail(context: common.Context, poiDetailParams: PoiDetailParams): Promise<void>

根据提供的参数打开地图应用的POI详情页面。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |
| poiDetailParams | [PoiDetailParams](map-petal-maps.md#section1555293218278) | 是 | POI详情的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600014 | Failed to start the map app. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.PoiDetailParams = {
2. destinationPosition: {
3. latitude: 30.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
7. await petalMaps.openMapPoiDetail(this.getUIContext().getHostContext(), params);
```

## openMapTextSearch

支持设备PhonePC/2in1TabletWearable

openMapTextSearch(context: common.Context, textSearchParams: TextSearchParams): Promise<void>

根据提供的参数打开地图应用的文本搜索页面。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |
| textSearchParams | [TextSearchParams](map-petal-maps.md#section810823717266) | 是 | 文本搜索的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600014 | Failed to start the map app. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.TextSearchParams = {
2. destinationName: '云谷'
3. };
4. await petalMaps.openMapTextSearch(this.getUIContext().getHostContext(), params);
```

## openMapRoutePlan

支持设备PhonePC/2in1TabletWearable

openMapRoutePlan(context: common.Context, routePlanParams: RoutePlanParams): Promise<void>

根据提供的参数打开地图应用的路线规划页面。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |
| routePlanParams | [RoutePlanParams](map-petal-maps.md#section491624219261) | 是 | 路线规划的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600014 | Failed to start the map app. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.RoutePlanParams = {
2. destinationPosition: {
3. latitude: 31.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
7. await petalMaps.openMapRoutePlan(this.getUIContext().getHostContext(), params);
```

## openMapNavi

支持设备PhonePC/2in1TabletWearable

openMapNavi(context: common.Context, naviParams: NaviParams): Promise<void>

根据提供的参数打开地图应用的导航页面。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |
| naviParams | [NaviParams](map-petal-maps.md#section7249174522611) | 是 | 导航的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600014 | Failed to start the map app. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.NaviParams = {
2. destinationPosition: {
3. latitude: 31.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
7. await petalMaps.openMapNavi(this.getUIContext().getHostContext(), params);
```

## PoiDetailParams

支持设备PhonePC/2in1TabletWearable

POI详情的参数。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| destinationPosition | [mapCommon.LatLng](map-common.md#section20691173773810) | 否 | 否 | 终点的坐标。  取值范围：经度[-180, 180)，纬度[-85.2, 85.2]。对异常值进行处理，返回错误码401。 |
| destinationName | string | 否 | 是 | 终点的名称，超长名称超出部分用省略号“...”表示。 |
| destinationPoiId | string | 否 | 是 | 终点的POI ID。  POI ID和经纬度都作为入参时，POI ID具有更高优先级。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.PoiDetailParams = {
2. destinationPosition: {
3. latitude: 30.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
```

## TextSearchParams

支持设备PhonePC/2in1TabletWearable

文本搜索的参数。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| destinationName | string | 否 | 是 | 终点的名称，超长名称超出部分用省略号“...”表示。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.TextSearchParams = {
2. destinationName: '云谷'
3. };
```

## RoutePlanParams

支持设备PhonePC/2in1TabletWearable

路线规划的参数。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| originPosition | [mapCommon.LatLng](map-common.md#section20691173773810) | 否 | 是 | 起点的坐标。默认值为用户当前坐标。  取值范围：经度[-180, 180)，纬度[-85.2, 85.2]。对异常值进行处理，返回错误码401。 |
| originName | string | 否 | 是 | 起点的名称，超长名称超出部分用省略号“...”表示。 |
| originPoiId | string | 否 | 是 | 起点的POI ID。  POI ID和经纬度都入参时，POI ID具有更高优先级。 |
| destinationPosition | [mapCommon.LatLng](map-common.md#section20691173773810) | 否 | 否 | 终点的坐标。  取值范围：经度[-180, 180)，纬度[-85.2, 85.2]。对异常值进行处理，返回错误码401。 |
| destinationName | string | 否 | 是 | 终点的名称，超长名称超出部分用省略号“...”表示。 |
| destinationPoiId | string | 否 | 是 | 终点的POI ID。  POI ID和经纬度都入参时，POI ID具有更高优先级。 |
| vehicleType | [VehicleType](map-petal-maps.md#section73559613164) | 否 | 是 | 出行方式。  默认值为[VehicleType](map-petal-maps.md#section73559613164).DRIVING，异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.RoutePlanParams = {
2. destinationPosition: {
3. latitude: 31.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
```

## NaviParams

支持设备PhonePC/2in1TabletWearable

导航的参数。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| destinationPosition | [mapCommon.LatLng](map-common.md#section20691173773810) | 否 | 否 | 终点的坐标。  取值范围：经度[-180, 180)，纬度[-85.2, 85.2]。对异常值进行处理，返回错误码401。 |
| destinationName | string | 否 | 是 | 终点名称，超长名称超出部分用省略号“...”表示。 |
| destinationPoiId | string | 否 | 是 | 终点的POI ID。  POI ID和经纬度都入参时，POI ID具有更高优先级。 |
| vehicleType | [VehicleType](map-petal-maps.md#section73559613164) | 否 | 是 | 出行方式。  默认值为[VehicleType](map-petal-maps.md#section73559613164).DRIVING，异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: petalMaps.NaviParams = {
2. destinationPosition: {
3. latitude: 31.983015468224288,
4. longitude: 118.78058590757131
5. }
6. };
```

## VehicleType

支持设备PhonePC/2in1TabletWearable

出行方式。地图应用侧目前出行方式暂时仅支持驾车、步行、骑行。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**对于API 19及之前的版本，该接口在phone、tablet中可正常使用，在其他设备中返回801错误。在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.0.3(15)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DRIVING | 0 | 驾车。 |
| WALKING | 1 | 步行。 |
| CYCLING | 2 | 骑行。 |
