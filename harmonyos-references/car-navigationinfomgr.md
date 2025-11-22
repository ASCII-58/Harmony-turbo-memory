---
title: navigationInfoMgr（导航信息管理）-ArkTS API-Car Kit（车服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/car-navigationinfomgr
generated: '2025-10-18 12:16:55'
---

Car Kit提供地图导航聚合能力集，对外提供包括发起/结束导航操作、导航信息、TBT信息、仪表/ARHUD信息界面基类等导航聚合能力集接口。以SystemAbility形式部署在手机上。

**起始版本：**4.1.0(11)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr }
from '@kit.CarKit';
```

## NavigationStatus

支持设备PhoneTablet

该类为导航信息状态对象，定义了导航的状态信息，包括地图状态、导航类型、导航目的地、导航途经点、路线、地图和主题等。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| status | [MapStatus](car-navigationinfomgr.md#section66501518181418) | 否 | 否 | 地图状态。 |
| naviType | [NaviType](car-navigationinfomgr.md#section12883193118184) | 否 | 否 | 导航类型。 |
| destLocation | [Location](car-navigationinfomgr.md#section546213416209) | 否 | 否 | 当status是MapStatus.NAVIGATION时，该字段表示目的地地址。  当status是MapStatus.POI时，该字段表示POI信息。  当status是MapStatus.CRUISE时，该字段表示CRUISE信息。  当status是MapStatus.IDLE时，该字段无实际意义。  当status是MapStatus.ROUTE时，该字段表示目的地地址。  当status是MapStatus.UNAVAILABLE时，该字段无实际意义。 |
| passPoint | [Location](car-navigationinfomgr.md#section546213416209)[] | 否 | 否 | 途经点数组。 |
| routeIndex | number | 否 | 否 | 路线编号，大于等于0的整数。 |
| routePreference | [RoutePreference](car-navigationinfomgr.md#section1697318441154)[] | 否 | 否 | 路线偏好。 |
| theme | [ThemeType](car-navigationinfomgr.md#section129109467221) | 否 | 否 | 地图主题色。 |
| customData | String | 否 | 否 | 自定义数据。 |

## MapStatus

支持设备PhoneTablet

地图状态枚举值，列举出地图具体的状态。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | **值** | **说明** |
| --- | --- | --- |
| IDLE | 0 | 地图处于空闲态，地图应用未启动时，默认为该值。 |
| NAVIGATION | 1 | 地图处于导航中。 |
| CRUISE | 2 | 地图处于巡航中。 |
| POI | 3 | 地图处于地图选点状态。 |
| ROUTE | 4 | 地图处于路线选择状态。 |
| UNAVAILABLE | 5 | 地图服务不可用，地图应用内部错误无法提供服务时，设置该值。 |

## NaviType

支持设备PhoneTablet

导航类型枚举值。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | **值** | **说明** |
| --- | --- | --- |
| DRIVING | 0 | 驾车类型。 |
| MOTORCYCLE | 1 | 摩托车类型。 |
| CYCLING | 2 | 骑行类型。 |
| WALKING | 3 | 步行类型。 |

## Location

支持设备PhoneTablet

地理位置坐标编码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| name | string | 否 | 否 | 地址名称。 |
| coordType | [LocationCoordType](car-navigationinfomgr.md#section18414131420206) | 否 | 否 | 地理位置坐标系编码。 |
| longitude | number | 否 | 否 | 目的地经度，结合coordType使用，取值范围：[-180, 180)。 |
| latitude | number | 否 | 否 | 目的地纬度，结合coordType使用，取值范围：[-90, 90]。 |
| altitude | number | 否 | 否 | 目的地海拔高度，单位：m，默认值：0。 |

## LocationCoordType

支持设备PhoneTablet

地理位置坐标系编码枚举值。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| GCJ02 | 0 | 国内坐标编码。 |
| WGS84 | 1 | 国际坐标编码。 |

## RoutePreference

支持设备PhoneTablet

路线偏好枚举值。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| INTELLIGENT_RECOMMENDATION | 0 | 智能推荐。 |
| HIGHWAY_FIRST | 1 | 高速优先。 |
| AVOID_HIGHWAY | 2 | 不走高速。 |
| AVOID_CONGESTION | 3 | 躲避拥堵。 |
| LESS_CHARGE | 4 | 少收费。 |
| MAIN_ROAD_FIRST | 5 | 大路优先。 |
| TIME_FIRST | 6 | 时间优先。 |

## ThemeType

支持设备PhoneTablet

地图主题颜色枚举值。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| LIGHT | 0 | 地图是浅色主题。 |
| DARK | 1 | 地图是深色主题。 |

## NavigationMetadata

支持设备PhoneTablet

该类为导航信息数据对象，定义了导航的数据信息，包括导航转向模式、引导距离、当前道路名、下一次进入道路名等。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| naviTurnMode | number | 否 | 否 | 导航转向模式，十六进制，取值范围0~3E7，参考[naviTurnMode](car-appendix-naviturnmode.md)，按照16进制的格式传递。 |
| segmentLeftDis | number | 否 | 否 | 下一次动作剩余距离，即引导距离，单位：m。 |
| currentRoadName | string | 否 | 否 | 当前道路名。 |
| nextRoadName | string | 否 | 否 | 下一次进入的道路名。 |
| intersectionView | string | 否 | 否 | 路口放大图。  图片的Base64字节编码值 。 |
| viewWidth | number | 否 | 否 | 路口放大图片宽度，单位：像素。 |
| viewHeight | number | 否 | 否 | 路口放大图片高度，单位：像素。 |
| trafficLane | string | 否 | 否 | 车道线，从最左边到最右边按序排列。通讯以四位为一个单元进行解析，每个单元对应一个车道线，根据需求可以传多个车道线，图标编码为枚举值，具体参考[trafficLane](car-appendix-trafficlane.md)。 |
| cameraSpeedLimitValid | boolean | 否 | 否 | 电子眼限速有效位。true表示有效，false表示无效。 |
| cameraSpeedLimit | number | 否 | 否 | 电子眼限速值，单位：m/s。 |
| naviSpeedLimitValid | boolean | 否 | 否 | 导航限速有效位。true表示有效，false表示无效。 |
| naviSpeedLimit | number | 否 | 否 | 导航限速值，单位：m/s。 |
| currentSpeed | number | 否 | 否 | 当前车速，单位：m/s。 |
| naviBearing | number | 否 | 否 | 导航方向角度，即相对正北方的角度。 |
| totalLeftDis | number | 否 | 否 | 全程剩余距离，单位：m。 |
| remainingTime | number | 否 | 否 | 剩余时间，单位：min。 |
| customData | Record<string, Object> | 否 | 是 | 按自定义模式传递导航元数据。  **起始版本：**5.0.0(12) |

## SystemNavigationListener

支持设备PhoneTablet

系统导航监听回调。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

### onQueryNavigationInfo

支持设备PhoneTablet

onQueryNavigationInfo(query: QueryType, args: Record<string, Object>): Promise<ResultData>

应用收到系统的查询请求，然后通过Promise回调给系统。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| query | [QueryType](car-navigationinfomgr.md#section5929173314151) | 是 | 查询命令。 |
| args | Record<string, Object> | 是 | query参数的附加参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ResultData](car-navigationinfomgr.md#section268420482562)> | Promise对象，返回查询导航信息的结果。 |

**示例：**

回调方法，具体代码示例见[registerSystemNavigationListener](car-navigationinfomgr.md#section66695411419)示例。

### onReceiveNavigationCmd

支持设备PhoneTablet

onReceiveNavigationCmd(command: CommandType, args: Record<string, Object>): Promise<ResultData>

应用收到系统发送的指令，然后通过Promise回调给系统。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| command | [CommandType](car-navigationinfomgr.md#section1255014591510) | 是 | 系统服务需要应用执行的命令。 |
| args | Record<string, Object> | 是 | command参数为"startNavigation"或"stopNavigation"时使用，比如导航类型有：驾车导航、摩托车导航、骑行导航、步行导航等。  "destLocation"：导航目的地，其参数类型为Location。与command参数等于"startNavigation"配合使用。  "mapLayerDisplayId"：将地图图层启动到屏幕的displayId。与command参数等于"startMapLayer"或"stopMapLayer"配合使用。  "newTheme"：通知应用改变新主题，如黑白切换，与command参数为"changeTheme"时配合使用。  "address": 通知应用搜索对应的地址，与command参数为"searchPOI"时配合使用。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ResultData](car-navigationinfomgr.md#section268420482562)> | Promise对象，返回发送指令的结果。 |

**示例：**

回调方法，具体代码示例见[registerSystemNavigationListener](car-navigationinfomgr.md#section66695411419)示例。

## QueryType

支持设备PhoneTablet

查询导航信息枚举类型。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NAVIGATION_STATUS | navigationStatus | 查看导航状态，callback返回数据为[NavigationStatus](car-navigationinfomgr.md#section153711644737)。 |
| NAVIGATION_METADATA | navigationMetadata | 查看导航TBT信息，callback返回数据为[NavigationMetadata](car-navigationinfomgr.md#section12118327148)。 |

## CommandType

支持设备PhoneTablet

发送指令枚举类型。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| START_NAVIGATION | startNavigation | 发起导航接口。 |
| STOP_NAVIGATION | stopNavigation | 停止导航接口。 |
| GO_HOME | goHome | 导航回家。 |
| GO_TO_COMPANY | goToCompany | 导航去公司。 |
| START_MAP_LAYER | startMapLayer | 启动地图图层到其他屏幕。 |
| STOP_MAP_LAYER | stopMapLayer | 销毁其他屏幕上的地图图层。 |
| ZOOM_IN_MAP | zoomInMap | 放大地图。 |
| ZOOM_OUT_MAP | zoomOutMap | 缩小地图。 |
| CHANGE_THEME | changeTheme | 更改主题。 |
| START_UPDATE_NAVIGATION_STATUS | startUpdateNavigationStatus | 开始更新导航状态。  **起始版本：**5.0.0(12) |
| STOP_UPDATE_NAVIGATION_STATUS | stopUpdateNavigationStatus | 停止更新导航状态。  **起始版本：**5.0.0(12) |
| SEARCH_POI | searchPOI | POI搜索。  **起始版本：**5.1.0(18) |

## ResultData

支持设备PhoneTablet

查询导航信息或发送指令的结果。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| code | number | 否 | 否 | 错误码 ，0 表示执行成功，非 0 表示执行失败（非0以三方地图应用传递的值为准）。 |
| message | string | 否 | 否 | 错误信息，需结合 code 确定具体的错误信息：  当 code 为 0 时表示执行成功的信息，如 execute success  当 code 为非 0 时表示执行失败的信息，如 execute fail  具体以三方地图应用传递的值为准。 |
| data | { [key: string]: object } | 否 | 否 | 附加信息，应用可以根据实际需要以键值对的形式返回给系统。 |

## getNavigationController

支持设备PhoneTablet

getNavigationController(): NavigationController

用于获取导航信息服务的控制器。

该接口在Phone上可正常调用，在其他设备类型上返回801错误码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**需要权限：**ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NavigationController](car-navigationinfomgr.md#section5525718748) | 导航信息服务的控制器。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr } from '@kit.CarKit';

3. let naviInfoController: navigationInfoMgr.NavigationController = navigationInfoMgr.getNavigationController();
```

## NavigationController

支持设备PhoneTablet

导航信息服务的控制器，用于获取导航信息服务。

**系统能力：**SystemCapability.CarService.NavigationInfo

**起始版本：**4.1.0(11)

### updateNavigationStatus

支持设备PhoneTablet

updateNavigationStatus(navigationStatus: NavigationStatus): void

设置导航状态，包含地图状态、导航类型、导航目的地、导航途径点、路线、地图和主题等。

该接口在Phone上可正常调用，在其他设备类型上返回801错误码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**需要权限：**ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| navigationStatus | [NavigationStatus](car-navigationinfomgr.md#section153711644737) | 是 | 导航状态，包含地图状态、导航类型、导航目的地、导航途径点、路线、地图和主题等。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 1003810001 | Invalid parameter value. |
| 1003810002 | The total size of all parameters exceeds the limit. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr } from '@kit.CarKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. // 设置目的地
5. let location: navigationInfoMgr.Location = {
6. name: 'location',
7. coordType: navigationInfoMgr.LocationCoordType.GCJ02,
8. longitude: 0.000000000000001,
9. latitude: 1.000000000000001,
10. altitude: 2.000000000000001,
11. };
12. // 设置途经点（可选）
13. let passPoint0: navigationInfoMgr.Location = {
14. name: 'passPoint0',
15. coordType: navigationInfoMgr.LocationCoordType.GCJ02,
16. longitude: 29.53851890563965,
17. latitude: 16.50643920898438,
18. altitude: 3.00015949516846,
19. };
20. let passPoint1: navigationInfoMgr.Location = {
21. name: 'passPoint1',
22. coordType: navigationInfoMgr.LocationCoordType.WGS84,
23. longitude: 4.4445874651238,
24. latitude: 5.55565329843751,
25. altitude: 6.66641578943265,
26. };
27. // 设置导航状态属性
28. let navigationStatus: navigationInfoMgr.NavigationStatus = {
29. status: navigationInfoMgr.MapStatus.NAVIGATION,
30. naviType: navigationInfoMgr.NaviType.DRIVING,
31. destLocation: location,
32. passPoint: [passPoint0, passPoint1],
33. routeIndex: 101,
34. customData: "customData",
35. routePreference: [
36. navigationInfoMgr.RoutePreference.TIME_FIRST,
37. navigationInfoMgr.RoutePreference.MAIN_ROAD_FIRST
38. ],
39. theme: navigationInfoMgr.ThemeType.LIGHT
40. };

42. try {
43. // 获取 NavigationController
44. let naviInfoController: navigationInfoMgr.NavigationController = navigationInfoMgr.getNavigationController();
45. naviInfoController.updateNavigationStatus(navigationStatus);
46. } catch (e) {
47. // 捕获接口调用异常时的错误码并做相应处理
48. hilog.error(0x0000, 'testTag', `update navigation status error, error code: ${e?.code}`);
49. }
```

### updateNavigationMetadata

支持设备PhoneTablet

updateNavigationMetadata(navigationMetadata: NavigationMetadata): void

设置导航数据，包含导航转向模式、引导距离、当前道路名、下一次进入道路名等。

该接口在Phone上可正常调用，在其他设备类型上返回801错误码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**需要权限：**ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| navigationMetadata | [NavigationMetadata](car-navigationinfomgr.md#section12118327148) | 是 | 导航数据，包含导航转向模式、引导距离、当前道路名、下一次进入道路名等。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 1003810001 | Invalid parameter value. |
| 1003810002 | The total size of all parameters exceeds the limit. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr } from '@kit.CarKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. // 设置数据属性
5. let data: navigationInfoMgr.NavigationMetadata = {
6. naviTurnMode: 0x0001,
7. segmentLeftDis: 100,
8. currentRoadName: 'currentRoad',
9. nextRoadName: 'nextRoad',
10. intersectionView: 'intersectionView',
11. viewWidth: 960,
12. viewHeight: 450,
13. trafficLane: '0001',
14. cameraSpeedLimitValid: false,
15. cameraSpeedLimit: 120,
16. naviSpeedLimitValid: true,
17. naviSpeedLimit: 80,
18. currentSpeed: 75,
19. naviBearing: 90.00000000000000,
20. totalLeftDis: 1546,
21. remainingTime: 5,
22. customData: { 'sample': 'sampleData' }
23. };

25. try {
26. // 获取 NavigationController
27. let navInfoController: navigationInfoMgr.NavigationController = navigationInfoMgr.getNavigationController();
28. navInfoController.updateNavigationMetadata(data);
29. } catch (e) {
30. // 捕获接口调用异常时的错误码并做相应处理
31. hilog.error(0x0000, 'testTag', `update navigation metadata error, error code: ${e?.code}`);
32. }
```

### registerSystemNavigationListener

支持设备PhoneTablet

registerSystemNavigationListener(listener: SystemNavigationListener): void

注册监听系统导航信息和指令，应用启动时需要调用该方法。

该接口在Phone上可正常调用，在其他设备类型上返回801错误码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**需要权限：**ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| listener | [SystemNavigationListener](car-navigationinfomgr.md#section12455103872013) | 是 | 注册监听系统导航信息和指令。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 1003810001 | Invalid parameter value. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr } from '@kit.CarKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. // 实现SystemNavigationListener接口
5. class Listener implements navigationInfoMgr.SystemNavigationListener {
6. // 实现onQueryNavigationInfo方法
7. onQueryNavigationInfo(query: navigationInfoMgr.QueryType, args: Record<string, Object>): Promise<navigationInfoMgr.ResultData> {
8. return new Promise(resolve => {
9. let ret: navigationInfoMgr.ResultData = {
10. code: 1001,
11. message: 'message test1',
12. data: args
13. }
14. resolve(ret);
15. })
16. }

18. // 实现onReceiveNavigationCmd方法
19. onReceiveNavigationCmd(command: navigationInfoMgr.CommandType, args: Record<string, Object>): Promise<navigationInfoMgr.ResultData> {
20. return new Promise(resolve => {
21. let ret: navigationInfoMgr.ResultData = {
22. code: 1002,
23. message: 'message test2',
24. data: args
25. }
26. resolve(ret);
27. })
28. }
29. }

31. try {
32. // 获取 NavigationController
33. let navInfoController: navigationInfoMgr.NavigationController = navigationInfoMgr.getNavigationController();
34. navInfoController.registerSystemNavigationListener(new Listener());
35. } catch (e) {
36. // 捕获接口调用异常时的错误码并做相应处理
37. hilog.error(0x0000, 'testTag', `register system navigation listener error, error code: ${e?.code}`);
38. }
```

### unregisterSystemNavigationListener

支持设备PhoneTablet

unregisterSystemNavigationListener(): void

取消注册监听系统导航信息和指令。

该接口在Phone上可正常调用，在其他设备类型上返回801错误码。

**系统能力：**SystemCapability.CarService.NavigationInfo

**需要权限：**ohos.permission.ACCESS_SERVICE_NAVIGATION_INFO

**起始版本：**4.1.0(11)

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { navigationInfoMgr } from '@kit.CarKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. try {
5. // 获取 NavigationController
6. let navInfoController: navigationInfoMgr.NavigationController = navigationInfoMgr.getNavigationController();
7. navInfoController.unregisterSystemNavigationListener();
8. } catch (e) {
9. // 捕获接口调用异常时的错误码并做相应处理
10. hilog.error(0x0000, 'testTag', `unregister system navigation listener error, error code: ${e?.code}`);
11. }
```
