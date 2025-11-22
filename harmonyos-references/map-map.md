---
title: map（地图显示功能）-ArkTS API-Map Kit（地图服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map
generated: '2025-10-18 18:16:04'
---

本模块提供地图主要功能入口。

**起始版本：**4.1.0(11)

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { map }
from '@kit.MapKit';
```

## MapComponentController

支持设备PhonePC/2in1TabletWearable

地图的主要功能入口类，与地图有关的所有方法从此处接入。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { MapComponent, mapCommon, map } from '@kit.MapKit';
2. import { AsyncCallback } from '@kit.BasicServicesKit';

4. @Entry
5. @Component
6. struct HuaweiMapDemo {
7. private TAG = "HuaweiMapDemo";
8. private mapOptions?: mapCommon.MapOptions;
9. private callback?: AsyncCallback<map.MapComponentController>;
10. private mapController?: map.MapComponentController;
11. private mapEventManager?: map.MapEventManager;

13. aboutToAppear(): void {
14. // 地图初始化参数，设置地图中心点坐标及层级
15. this.mapOptions = {
16. position: {
17. target: {
18. latitude: 39.9,
19. longitude: 116.4
20. },
21. zoom: 10
22. }
23. };

25. // 地图初始化的回调
26. this.callback = async (err, mapController) => {
27. if (!err) {
28. // 获取地图的控制器类，用来操作地图
29. this.mapController = mapController;
30. // 返回地图组件的监听事件管理接口
31. this.mapEventManager = this.mapController.getEventManager();
32. let callback = () => {
33. console.info(this.TAG, `on-mapLoad`);
34. }
35. this.mapEventManager.on("mapLoad", callback);

37. // 执行自定义的方法
38. this.customizedMethod();
39. }
40. };
41. }

43. // 自定义的方法
44. private customizedMethod() {
45. // ...
46. }

48. build() {
49. Stack() {
50. // 调用MapComponent组件初始化地图
51. MapComponent({ mapOptions: this.mapOptions, mapCallback: this.callback })
52. .width('100%')
53. .height('100%')
54. }.height('100%')
55. }
56. }
```

说明

MapComponentController中的方法需要放在上述示例的地图初始化的回调中运行或自定义的方法中运行。

### animateCamera

支持设备PhonePC/2in1TabletWearable

animateCamera(update: CameraUpdate, duration?: number): void

在指定的持续时间内以动画的形式更新相机状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| update | [CameraUpdate](map-map.md#section1555293218278) | 是 | 相机状态将要发生的变化。 |
| duration | number | 否 | 动画的持续时间，单位：ms，默认值为250，取值范围：大于0，小于等于0按照默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // 在1000ms内以动画的形式移动相机
12. this.mapController.animateCamera(cameraUpdate, 1000);
```

### animateCameraStatus

支持设备PhonePC/2in1TabletWearable

animateCameraStatus(update: CameraUpdate, duration?: number): Promise<AnimateResult>

在指定的持续时间内以动画的形式更新相机状态，并返回动画结果。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| update | [CameraUpdate](map-map.md#section1555293218278) | 是 | 相机状态将要发生的变化。 |
| duration | number | 否 | 动画的持续时间，单位：ms，默认值为250，取值范围：大于0，小于等于0按照默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AnimateResult](map-map.md#section18741944605)> | Promise对象，返回[AnimateResult](map-map.md#section18741944605)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // 在1000ms内以动画的形式移动相机
12. let animateResult = await this.mapController.animateCameraStatus(cameraUpdate, 1000);
```

### animateCameraWithMarker

支持设备PhonePC/2in1TabletWearable

animateCameraWithMarker(update: CameraUpdate, marker: Marker, duration: number): Promise<AnimateResult>

在指定的持续时间内以动画的形式更新相机状态，并更新指定的marker。使用Promise异步回调。相机移动过程中不能被打断，否则[AnimateResult](map-map.md#section18741944605)的参数isCanceled返回值为true。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| update | [CameraUpdate](map-map.md#section1555293218278) | 是 | 相机状态将要发生的变化。 |
| marker | [Marker](map-map.md#section166747193469) | 是 | 标记。 |
| duration | number | 是 | 动画的持续时间，单位：ms，默认值为250，取值范围：大于0，小于等于0按照默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AnimateResult](map-map.md#section18741944605)> | Promise对象，返回[AnimateResult](map-map.md#section18741944605)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // marker初始化参数
12. let markerOptions: mapCommon.MarkerOptions = {
13. position: {
14. latitude: 39.9,
15. longitude: 116.4
16. },
17. title: "dhw",
18. // 图标需存放在resources/rawfile目录下
19. icon: 'icon/icon.png',
20. clickable: true
21. };
22. // 新建marker
23. let marker = await this.mapController?.addMarker(markerOptions);
24. // 在1000ms内以动画的形式移动相机, 并更新指定的marker
25. await this.mapController.animateCameraWithMarker(cameraUpdate, marker, 1000);
```

### animateCameraWithMarkers

支持设备PhonePC/2in1TabletWearable

animateCameraWithMarkers(update: CameraUpdate, markers: Array<Marker>, duration: number): Promise<AnimateResult>

在指定的持续时间内以动画的形式更新相机状态，并更新传入的marker，支持传一组标记。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| update | [CameraUpdate](map-map.md#section1555293218278) | 是 | 相机状态将要发生的变化。 |
| markers | Array<[Marker](map-map.md#section166747193469)> | 是 | 一组标记。  说明  一组标记的位置必须相同，否则会返回401错误码。 |
| duration | number | 是 | 动画的持续时间，单位：ms，默认值为250，取值范围：大于0，小于等于0按照默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AnimateResult](map-map.md#section18741944605)> | Promise对象，返回[AnimateResult](map-map.md#section18741944605)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // marker1初始化参数
12. let markerOptions1: mapCommon.MarkerOptions = {
13. position: {
14. latitude: 31.984410259206815,
15. longitude: 118.76625379397866
16. },
17. title: "icon",
18. // 图标需存放在resources/rawfile目录下
19. icon: 'icon/icon.png',
20. clickable: true
21. };
22. let markerOptions2: mapCommon.MarkerOptions = {
23. position: {
24. latitude: 31.984410259206815,
25. longitude: 118.76625379397866
26. },
27. title: "avocado",
28. // 图标需存放在resources/rawfile目录下
29. icon: 'icon/avocado.png',
30. clickable: true,
31. anchorU: 0.5,
32. anchorV: 1
33. };
34. let marker1 = await this.mapController?.addMarker(markerOptions1);
35. // marker2初始化参数
36. let marker2 = await this.mapController?.addMarker(markerOptions2);
37. // 在1000ms内以动画的形式移动相机, 并更新指定的marker
38. await this.mapController.animateCameraWithMarkers(cameraUpdate, [marker1, marker2], 1000);
```

### stopAnimation

支持设备PhonePC/2in1TabletWearable

stopAnimation(): void

停止当前执行的改变地图状态的动画。调用该方法时，相机立即停止移动并保持在该位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.stopAnimation();
```

### clear

支持设备PhonePC/2in1TabletWearable

clear(): void

移除地图上所有的圆、标记、折线等覆盖物。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.clear();
```

### moveCamera

支持设备PhonePC/2in1TabletWearable

moveCamera(update: CameraUpdate): void

更新相机状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| update | [CameraUpdate](map-map.md#section1555293218278) | 是 | 相机状态将要发生的变化。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // 移动相机
12. this.mapController.moveCamera(cameraUpdate);
```

### getCameraPosition

支持设备PhonePC/2in1TabletWearable

getCameraPosition(): mapCommon.CameraPosition

获取相机的当前状态信息。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.CameraPosition](map-common.md#section105031244194712) | 相机的当前状态信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let cameraPosition: mapCommon.CameraPosition = this.mapController.getCameraPosition();
```

### setLatLngBounds

支持设备PhonePC/2in1TabletWearable

setLatLngBounds(bounds: mapCommon.LatLngBounds): void

指定一个[mapCommon.LatLngBounds](map-common.md#section96341159111320)来约束相机目标，使用户移动地图时，相机目标不会移出此边界。当设置新的边界时，新边界将覆盖之前设置的边界。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 约束相机目标的边界。  说明  西南角纬度大于东北角纬度时不生效。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds:mapCommon.LatLngBounds = {
2. northeast: {
3. latitude: 31,
4. longitude: 118
5. },
6. southwest: {
7. latitude: 30,
8. longitude: 117
9. }
10. };
11. this.mapController.setLatLngBounds(bounds);
```

### setPointToCenter

支持设备PhonePC/2in1TabletWearable

setPointToCenter(point: mapCommon.MapPoint): void

将屏幕上的像素位置设置为地图的中心点。使用此方法后，地图将根据设置的屏幕坐标进行缩放和旋转。异常值不处理。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| point | [mapCommon.MapPoint](map-common.md#section123881566186) | 是 | 屏幕坐标点。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let point: mapCommon.MapPoint = {
2. positionX: 1000,
3. positionY: 1000
4. };
5. this.mapController.setPointToCenter(point);
```

### setMaxZoom

支持设备PhonePC/2in1TabletWearable

setMaxZoom(maxZoom: number): void

设置相机最大缩放级别。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| maxZoom | number | 是 | 相机最大缩放级别，取值范围：[2, 20]。  传入的值大于20，最大缩放级别会取20。  传入的值小于2，最大缩放级别会取2。  在取值范围内，传入的值小于当前minZoom，最大缩放级别和最小缩放级别都会被设置为当前传入的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setMaxZoom(10);
```

### setMinZoom

支持设备PhonePC/2in1TabletWearable

setMinZoom(minZoom: number): void

设置相机最小缩放级别。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| minZoom | number | 是 | 相机最小缩放级别，取值范围：[2, 20]。  传入的值大于20，最小缩放级别会取20。  传入的值小于2，最小缩放级别会取2。  在取值范围内，传入的值大于当前maxZoom，最大缩放级别和最小缩放级别都会被设置为当前传入的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setMinZoom(3);
```

### getMaxZoom

支持设备PhonePC/2in1TabletWearable

getMaxZoom(): number

获取相机最大缩放级别。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 相机最大缩放级别。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let maxZoom: number = this.mapController.getMaxZoom();
```

### getMinZoom

支持设备PhonePC/2in1TabletWearable

getMinZoom(): number

获取相机最小缩放级别。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 相机最小缩放级别。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let minZoom: number = this.mapController.getMinZoom();
```

### setTrafficEnabled

支持设备PhonePC/2in1TabletWearable

setTrafficEnabled(enabled: boolean): void

打开或关闭路况图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：打开路况图层 - false：关闭路况图层   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setTrafficEnabled(true);
```

### isTrafficEnabled

支持设备PhonePC/2in1TabletWearable

isTrafficEnabled(): boolean

获取路况图层开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | - true：路况图层为开启状态 - false：路况图层为关闭状态 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isTrafficEnabled: boolean = this.mapController.isTrafficEnabled();
```

### setBuildingEnabled

支持设备PhonePC/2in1TabletWearable

setBuildingEnabled(enabled: boolean): void

打开或者关闭3D建筑图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：打开3D建筑图层 - false：关闭3D建筑图层   默认值为false。  说明  打开3D建筑图层后将地图层级缩放至建筑物可视层，即可展现3D图层效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setBuildingEnabled(true);
```

### isBuildingEnabled

支持设备PhonePC/2in1TabletWearable

isBuildingEnabled(): boolean

获取3D建筑图层开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | - true：3D建筑图层为开启状态 - false：3D建筑图层为关闭状态 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isBuildingEnabled: boolean = this.mapController.isBuildingEnabled();
```

### setMyLocationEnabled

支持设备PhonePC/2in1TabletWearable

setMyLocationEnabled(myLocationEnabled: boolean): void

“我的位置”图层功能开关，默认使用系统的连续定位能力显示用户位置。开关打开后，“我的位置”按钮默认显示在地图的右下角。点击“我的位置”按钮，将会在屏幕中心显示当前定位，以蓝色圆点的形式呈现。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| myLocationEnabled | boolean | 是 | - true：启用“我的位置”图层 - false：禁用“我的位置”图层   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setMyLocationEnabled(true);
```

### setMyLocation

支持设备PhonePC/2in1TabletWearable

setMyLocation(location: geoLocationManager.Location): void

Map Kit默认使用系统的连续定位能力显示用户位置，如果您希望定制显示频率或者精准度，可以调用此接口设置“我的位置”坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| location | [geoLocationManager.Location](js-apis-geolocationmanager.md#location) | 是 | 用户的位置。  说明  location参数需使用WGS84坐标系。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 需要引入@kit.LocationKit模块
2. import { geoLocationManager } from '@kit.LocationKit';

4. let location = await geoLocationManager.getCurrentLocation();
5. this.mapController.setMyLocation(location);
```

### setMyLocationStyle

支持设备PhonePC/2in1TabletWearable

setMyLocationStyle(style: mapCommon.MyLocationStyle): Promise<void>

设置用户的位置样式。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| style | [mapCommon.MyLocationStyle](map-common.md#section3713124215275) | 是 | 用户的位置样式。  说明  如果displayType使用FOLLOW_ROTATE需应用申请传感器权限：ohos.permission.ACCELEROMETER。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let style: mapCommon.MyLocationStyle = {
2. anchorU: 0.5,
3. anchorV: 0.5,
4. radiusFillColor: 0xffff0000,
5. // icon为自定义图标资源，使用时需要替换，图标存放在resources/rawfile
6. icon: 'icon/avocado.png'
7. };
8. await this.mapController.setMyLocationStyle(style);
```

### isMyLocationEnabled

支持设备PhonePC/2in1TabletWearable

isMyLocationEnabled(): boolean

获取“我的位置”图层的开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | “我的位置”图层的开启状态。   - true：启用 - false：禁用 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isMyLocationEnabled: boolean = this.mapController.isMyLocationEnabled();
```

### setZoomGesturesEnabled

支持设备PhonePC/2in1TabletWearable

setZoomGesturesEnabled(enabled: boolean): void

设置是否启用缩放手势。默认情况下，缩放手势处于启用状态。

- 启用状态，用户可以使用以下手势缩放相机：
  1. 单指双击可将缩放级别提高1（放大）层级，用双指单击可将缩放级别降低1（缩小）层级。
  2. 双指张合，实现放大缩小。
  3. 单指双击实现单指缩放，第二次点时按住，然后上划缩小，或下划放大。
- 禁用状态，缩放手势无效。此设置不影响缩放按钮，也不限制通过接口移动相机和相机动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用缩放手势 - false：禁用缩放手势   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setZoomGesturesEnabled(true);
```

### isZoomGesturesEnabled

支持设备PhonePC/2in1TabletWearable

isZoomGesturesEnabled(): boolean

获取缩放手势功能的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 缩放手势功能的启用状态。   - true：启用缩放手势 - false：禁用缩放手势 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isZoomGesturesEnabled: boolean = this.mapController.isZoomGesturesEnabled();
```

### setScrollGesturesEnabled

支持设备PhonePC/2in1TabletWearable

setScrollGesturesEnabled(enabled: boolean): void

设置是否启用滚动手势。默认情况下，滚动手势处于启用状态。

- 启用状态，用户可以通过滑动来平移相机。
- 禁用状态，滑动无效。此设置不限制通过接口移动相机和相机动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用滚动手势 - false：禁用滚动手势   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setScrollGesturesEnabled(true);
```

### isScrollGesturesEnabled

支持设备PhonePC/2in1TabletWearable

isScrollGesturesEnabled(): boolean

获取滚动手势的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 滚动手势的启用状态。   - true：启用滚动手势 - false：禁用滚动手势 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isScrollGesturesEnabled: boolean = this.mapController.isScrollGesturesEnabled();
```

### setRotateGesturesEnabled

支持设备PhonePC/2in1TabletWearable

setRotateGesturesEnabled(enabled: boolean): void

设置是否启用旋转手势，默认情况下，旋转手势处于启用状态。

- 启用状态，用户可以使用两指旋转手势旋转相机。
- 禁用状态，用户将无法通过手势旋转相机。此设置不限制用户点击指南针图标以重置相机方向，也不限制通过接口移动相机和相机动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用旋转手势 - false：禁用旋转手势   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setRotateGesturesEnabled(true);
```

### isRotateGesturesEnabled

支持设备PhonePC/2in1TabletWearable

isRotateGesturesEnabled(): boolean

获取旋转手势的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 旋转手势的启用状态。   - true：启用旋转手势 - false：禁用旋转手势 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isRotateGesturesEnabled: boolean = this.mapController.isRotateGesturesEnabled();
```

### setTiltGesturesEnabled

支持设备PhonePC/2in1TabletWearable

setTiltGesturesEnabled(enabled: boolean): void

设置是否启用倾斜手势，默认情况下，倾斜手势处于启用状态。

- 启用状态，用户可以使用两指垂直向上或者向下滑动来倾斜相机。
- 禁用状态，用户无法通过手势来倾斜相机。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用倾斜手势 - false：禁用倾斜手势   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setTiltGesturesEnabled(true);
```

### isTiltGesturesEnabled

支持设备PhonePC/2in1TabletWearable

isTiltGesturesEnabled(): boolean

获取倾斜手势的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 倾斜手势的启用状态。   - true：启用倾斜手势 - false：禁用倾斜手势 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isTiltGesturesEnabled: boolean = this.mapController.isTiltGesturesEnabled();
```

### setZoomControlsEnabled

支持设备PhonePC/2in1TabletWearable

setZoomControlsEnabled(enabled: boolean): void

设置是否启用缩放控制器，默认情况下，缩放控件处于启用状态。

- 启用状态，地图上会出现一对按钮的缩放控件（用于缩放地图）。点击按钮时，会使相机放大（或缩小）一个缩放级别。
- 禁用状态，不会显示缩放控件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用缩放控制器 - false：禁用缩放控制器   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setZoomControlsEnabled(true);
```

### isZoomControlsEnabled

支持设备PhonePC/2in1TabletWearable

isZoomControlsEnabled(): boolean

获取缩放控制器的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 缩放控制器的启用状态。   - true：启用缩放控制器 - false：禁用缩放控制器 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isZoomControlsEnabled: boolean = this.mapController.isZoomControlsEnabled();
```

### setMyLocationControlsEnabled

支持设备PhonePC/2in1TabletWearable

setMyLocationControlsEnabled(enabled: boolean): void

设置是否启用“我的位置”按钮。只显示按钮，在不开启“我的位置”图层功能的情况下，点击按钮没反应。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用“我的位置”按钮 - false：禁用“我的位置”按钮   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setMyLocationControlsEnabled(true);
```

### isMyLocationControlsEnabled

支持设备PhonePC/2in1TabletWearable

isMyLocationControlsEnabled(): boolean

获取“我的位置”按钮的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | “我的位置”按钮的启用状态。   - true：启用 - false：禁用 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isMyLocationControlsEnabled: boolean = this.mapController.isMyLocationControlsEnabled();
```

### setScaleControlsEnabled

支持设备PhonePC/2in1TabletWearable

setScaleControlsEnabled(enabled: boolean): void

设置是否启用比例尺。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用比例尺 - false：禁用比例尺   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setScaleControlsEnabled(true);
```

### isScaleControlsEnabled

支持设备PhonePC/2in1TabletWearable

isScaleControlsEnabled(): boolean

获取比例尺的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 比例尺的启用状态。   - true：启用 - false：禁用 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isScaleControlsEnabled: boolean = this.mapController.isScaleControlsEnabled();
```

### setCompassControlsEnabled

支持设备PhonePC/2in1TabletWearable

setCompassControlsEnabled(enabled: boolean): void

设置是否启用指南针。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用指南针 - false：禁用指南针   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setCompassControlsEnabled(true);
```

### isCompassControlsEnabled

支持设备PhonePC/2in1TabletWearable

isCompassControlsEnabled(): boolean

获取指南针的启用状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 指南针的启用状态。   - true：启用 - false：禁用 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isCompassControlsEnabled: boolean = this.mapController.isCompassControlsEnabled();
```

### setGestureScaleByMapCenter

支持设备PhonePC/2in1TabletWearable

setGestureScaleByMapCenter(enabled: boolean): void

设置以固定屏幕中心点进行缩放功能是否可用，默认是禁用状态。

- 启用状态，地图将以传入的固定屏幕点进行缩放。通过[setPointToCenter](map-map.md#section159768471777)方法设置屏幕中心点坐标。
- 禁用状态，将以手指点击的位置为中心进行缩放。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用，地图将以传入的固定屏幕点进行缩放。 - false：禁用，地图将以手指点击的位置为中心进行缩放。   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setGestureScaleByMapCenter(true);
```

### isGestureScaleByMapCenter

支持设备PhonePC/2in1TabletWearable

isGestureScaleByMapCenter(): boolean

获取以固定屏幕中心点进行缩放功能的开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 以固定屏幕中心点进行缩放功能的开启状态。   - true：启用 - false：禁用 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isGestureScaleByMapCenter: boolean = this.mapController.isGestureScaleByMapCenter();
```

### setLogoAlignment

支持设备PhonePC/2in1TabletWearable

setLogoAlignment(alignment: mapCommon.LogoAlignment): void

设置地图Logo的对齐方式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| alignment | [mapCommon.LogoAlignment](map-common.md#section892653673414) | 是 | 地图Logo的对齐方式，默认值为[LogoAlignment](map-common.md#section892653673414).BOTTOM_START。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setLogoAlignment(mapCommon.LogoAlignment.BOTTOM_START);
```

### setLogoPadding

支持设备PhonePC/2in1TabletWearable

setLogoPadding(padding: mapCommon.Padding): void

设置地图边界与Logo之间的间距。Logo不随横竖屏而改变，大小固定不随地图缩放变化。

- 当您设置的任意padding值超出范围（例如：负值，或超出边界）时被认为非法，Logo位置不变化。
- 当Logo位置在左下角时left、bottom生效。
- 当Logo位置在右上角时right、top生效，以此类推。

说明

在调整设置地图边界与Logo之间的间距时，请避免隐藏或遮盖Logo。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| padding | [mapCommon.Padding](map-common.md#section144591344648) | 是 | 地图边界与Logo之间的间距。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let padding: mapCommon.Padding = {
2. left: 0,
3. bottom: 50
4. };
5. this.mapController.setLogoPadding(padding);
```

### getScalePerPixel

支持设备PhonePC/2in1TabletWearable

getScalePerPixel(): number

获取当前缩放级别下，地图上1像素点对应的长度，单位：米。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 地图上1像素点对应的长度，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let scalePerPixel: number = this.mapController.getScalePerPixel();
```

### addMarker

支持设备PhonePC/2in1TabletWearable

addMarker(options: mapCommon.MarkerOptions): Promise<Marker>

在地图上添加一个标记。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| options | [mapCommon.MarkerOptions](map-common.md#section559041743210) | 是 | 标记的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Marker](map-map.md#section166747193469)> | Promise对象，返回[Marker](map-map.md#section166747193469)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |
| 1002601005 | Failed to generate the icon of the customized component.  说明  从6.0.0(20)版本开始。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // Marker初始化参数
2. let markerOptions: mapCommon.MarkerOptions = {
3. position: {
4. latitude: 39.9,
5. longitude: 116.4
6. },
7. rotation: 0,
8. visible: true,
9. zIndex: 0,
10. alpha: 1,
11. anchorU: 0.5,
12. anchorV: 1,
13. clickable: true,
14. draggable: true,
15. flat: false,
16. // 图标存放在resources/rawfile
17. icon: 'test.png'
18. };
19. // 在地图上添加一个marker
20. let marker: map.Marker = await this.mapController.addMarker(markerOptions);
```

### addCircle

支持设备PhonePC/2in1TabletWearable

addCircle(options: mapCommon.MapCircleOptions): Promise<MapCircle>

在地图上添加一个圆，指定圆心经纬度和圆的半径，用于表示某个位置的周边范围。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| options | [mapCommon.MapCircleOptions](map-common.md#section5282124803117) | 是 | 圆的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[MapCircle](map-map.md#section46461317478)> | Promise对象，返回[MapCircle](map-map.md#section46461317478)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // Circle初始化参数
2. let mapCircleOptions: mapCommon.MapCircleOptions = {
3. center: {
4. latitude: 39.9,
5. longitude: 116.4
6. },
7. patterns: [{
8. type: 0,
9. length: 100
10. }, {
11. type: 1,
12. length: 100
13. }, {
14. type: 2,
15. length: 100
16. }],
17. radius: 700,
18. fillColor: 0XFF00FFFF,
19. strokeColor: 0xFFFF0000,
20. strokeWidth: 10,
21. zIndex: 15
22. };
23. // 在地图上添加一个Circle
24. let mapCircle: map.MapCircle = await this.mapController.addCircle(mapCircleOptions);
```

### addPolyline

支持设备PhonePC/2in1TabletWearable

addPolyline(options: mapCommon.MapPolylineOptions): Promise<MapPolyline>

在地图上添加一条折线。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| options | [mapCommon.MapPolylineOptions](map-common.md#section113246334153) | 是 | 折线的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[MapPolyline](map-map.md#section5201165010417)> | Promise对象，返回[MapPolyline](map-map.md#section5201165010417)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 初始化参数
2. let polylineOption: mapCommon.MapPolylineOptions = {
3. // 折线坐标点，必传
4. points: [{
5. latitude: 31.984410,
6. longitude: 118.7662537
7. }, {
8. latitude: 31.084410,
9. longitude: 118.0662537
10. }],
11. clickable: true,
12. color: 0xff000000,
13. startCap: mapCommon.CapStyle.BUTT,
14. endCap: mapCommon.CapStyle.BUTT,
15. geodesic: false,
16. jointType: mapCommon.JointType.DEFAULT,
17. visible: true,
18. width: 10,
19. zIndex: 0,
20. gradient: false
21. };
22. // 在地图上添加一条折线
23. let mapPolyline: map.MapPolyline = await this.mapController.addPolyline(polylineOption);
```

### addPolygon

支持设备PhonePC/2in1TabletWearable

addPolygon(options: mapCommon.MapPolygonOptions): Promise<MapPolygon>

在地图上添加一个多边形。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| options | [mapCommon.MapPolygonOptions](map-common.md#section1615694815308) | 是 | 多边形的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[MapPolygon](map-map.md#section18835114674413)> | Promise对象，返回[MapPolygon](map-map.md#section18835114674413)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 初始化参数
2. let polygonOptions: mapCommon.MapPolygonOptions = {
3. // 多边形坐标点，必传
4. points: [{
5. latitude: 31.98441,
6. longitude: 118.066253
7. }, {
8. latitude: 31.98441,
9. longitude: 118.766253
10. }, {
11. latitude: 32.98441,
12. longitude: 118.766253
13. }, {
14. latitude: 32.98441,
15. longitude: 118.066253
16. }],
17. clickable: true,
18. fillColor: 0xff00DE00,
19. geodesic: false,
20. strokeColor: 0xff000000,
21. jointType: mapCommon.JointType.DEFAULT,
22. strokeWidth: 10,
23. visible: true,
24. zIndex: 10
25. };
26. // 在地图上添加一个多边形
27. let mapPolygon: map.MapPolygon = await this.mapController.addPolygon(polygonOptions);
```

### addPointAnnotation

支持设备PhonePC/2in1TabletWearable

addPointAnnotation(params: mapCommon.PointAnnotationParams): Promise<PointAnnotation>

在地图上添加一个点注释。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.PointAnnotationParams](map-common.md#section161194598375) | 是 | 点注释的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PointAnnotation](map-map.md#section1175213362253)> | Promise对象，返回[PointAnnotation](map-map.md#section1175213362253)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let pointAnnotationOptions: mapCommon.PointAnnotationParams = {
2. // 定义点注释图标锚点
3. position: {
4. latitude: 39.918,
5. longitude: 116.397
6. },
7. // 定义点注释名称与地图POI名称相同时，是否支持去重
8. repeatable: true,
9. // 定义点注释的碰撞规则
10. collisionRule: mapCommon.CollisionRule.NAME,
11. // 定义点注释的标题，数组长度最小为1，最大为3
12. titles: [{
13. // 定义标题内容
14. content: "Title1",
15. // 定义标题字体颜色
16. color: 0xFF000000,
17. // 定义标题字体大小
18. fontSize: 15,
19. // 定义标题描边颜色
20. strokeColor: 0xFFFFFFFF,
21. // 定义标题描边宽度
22. strokeWidth: 2,
23. // 定义标题字体样式
24. fontStyle: mapCommon.FontStyle.ITALIC
25. }],
26. // 定义点注释的图标，图标存放在resources/rawfile
27. icon: "icon/avocado.png",
28. // 定义点注释是否展示图标
29. showIcon: true,
30. // 定义点注释的锚点在水平方向上的位置
31. anchorU: 0.5,
32. // 定义点注释的锚点在垂直方向上的位置
33. anchorV: 1,
34. // 定义点注释的显示属性，为true时，在被碰撞后仍能显示
35. forceVisible: false,
36. // 定义碰撞优先级，数值越大，优先级越低
37. priority: 3,
38. // 定义点注释展示的最小层级
39. minZoom: 2,
40. // 定义点注释展示的最大层级
41. maxZoom: 20,
42. // 定义点注释是否可见
43. visible: true,
44. // 定义点注释叠加层级属性
45. zIndex: 10
46. };
47. let pointAnnotation: map.PointAnnotation = await this.mapController.addPointAnnotation(pointAnnotationOptions);
```

### addBubble

支持设备PhonePC/2in1TabletWearable

addBubble(params: mapCommon.BubbleParams): Promise<Bubble>

在地图上添加气泡。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.BubbleParams](map-common.md#section10348735114315) | 是 | 气泡的属性设置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Bubble](map-map.md#section199365514218)> | Promise对象，返回[Bubble](map-map.md#section199365514218)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bubbleOptions: mapCommon.BubbleParams = {
2. // 气泡位置
3. positions: [[{ latitude: 31, longitude: 118 }]],
4. // 气泡图标，需要传4个方向的图标，图标存放在resources/rawfile
5. icons: [
6. 'icon.png',
7. 'icon.png',
8. 'icon.png',
9. 'icon.png'
10. ],
11. // 定义气泡的显示属性，为true时，在被碰撞后仍能显示
12. forceVisible: true,
13. // 定义气泡碰撞优先级，数值越大，优先级越低
14. priority: 3,
15. // 定义气泡展示的最小层级
16. minZoom: 2,
17. // 定义气泡展示的最大层级
18. maxZoom: 20,
19. // 定义气泡是否可见
20. visible: true,
21. // 定义气泡叠加层级属性
22. zIndex: 1
23. };
24. let bubble: map.Bubble = await this.mapController.addBubble(bubbleOptions);
```

### setPadding

支持设备PhonePC/2in1TabletWearable

setPadding(padding?: mapCommon.Padding): void

设置地图和边界的距离来定义地图的可见区域。地图图层元素将适应填充，例如，缩放控件、指南针等将被移动到适应定义的区域，相机将相对于可见区域的中心移动。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| padding | [mapCommon.Padding](map-common.md#section144591344648) | 否 | 地图和边界的距离，默认值为{ left: 0, right: 0, top: 0, bottom: 0 }。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 初始化参数，左边距0，底边距50
2. let padding: mapCommon.Padding = {
3. left: 0,
4. bottom: 50
5. };
6. this.mapController.setPadding(padding);
```

### getProjection

支持设备PhonePC/2in1TabletWearable

getProjection(): Projection

获取Projection对象，用于实现屏幕坐标和经纬度坐标之间的相互转换。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Projection](map-map.md#section1083361004112) | [Projection](map-map.md#section1083361004112)对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let projection: map.Projection = this.mapController.getProjection();
```

### setCustomMapStyle

支持设备PhonePC/2in1TabletWearable

setCustomMapStyle(customMapStyleOptions: mapCommon.CustomMapStyleOptions): Promise<void>

将地图样式修改为自定义样式。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| customMapStyleOptions | [mapCommon.CustomMapStyleOptions](map-common.md#section13899143818719) | 是 | 自定义样式参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1002601002 | The custom map style file does not exist. |
| 1002601004 | The style content format is incorrect. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // styleId需要替换为您自己的样式ID，样式ID可在Petal Maps Studio平台上创建
2. let param: mapCommon.CustomMapStyleOptions = {
3. styleId: "xxxxxxx"
4. };
5. await this.mapController.setCustomMapStyle(param);
```

### getDayNightMode

支持设备PhonePC/2in1TabletWearable

getDayNightMode(): mapCommon.DayNightMode

查询地图的日间夜间模式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.DayNightMode](map-common.md#section634916281725) | 日间夜间模式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mode = this.mapController.getDayNightMode();
```

### setDayNightMode

支持设备PhonePC/2in1TabletWearable

setDayNightMode(mode: mapCommon.DayNightMode): void

设置地图的日间夜间模式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| mode | [mapCommon.DayNightMode](map-common.md#section634916281725) | 是 | 日间夜间模式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setDayNightMode(mapCommon.DayNightMode.AUTO);
```

### getMapType

支持设备PhonePC/2in1TabletWearable

getMapType(): mapCommon.MapType

查询地图类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| **类型** | **说明** |
| --- | --- |
| [mapCommon.MapType](map-common.md#section18522846142615) | 查询地图的类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mapType = this.mapController.getMapType();
```

### setMapType

支持设备PhonePC/2in1TabletWearable

setMapType(mapType: mapCommon.MapType): void

设置地图类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| mapType | [mapCommon.MapType](map-common.md#section18522846142615) | 是 | 地图类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setMapType(mapCommon.MapType.TERRAIN);
```

### setScalePosition

支持设备PhonePC/2in1TabletWearable

setScalePosition(point: mapCommon.MapPoint): void

设置比例尺控件的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| point | [mapCommon.MapPoint](map-common.md#section123881566186) | 是 | 比例尺位置。  说明  比例尺在穿戴设备上默认处于左右居中位置，接口传入的positionX值在穿戴设备上不显示效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let point: mapCommon.MapPoint = {
2. // 以当前地图组件左上角为原点，向右移动1000
3. positionX: 1000,
4. // 以当前地图组件左上角为原点，向下移动1000
5. positionY: 1000
6. };
7. this.mapController.setScalePosition(point);
```

### getScaleLevel

支持设备PhonePC/2in1TabletWearable

getScaleLevel(): number

查询当前层级的比例尺大小。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| **类型** | **说明** |
| --- | --- |
| number | 接口返回比例尺上的文本数字，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let level = this.mapController.getScaleLevel();
```

### setCompassPosition

支持设备PhonePC/2in1TabletWearable

setCompassPosition(point: mapCommon.MapPoint): void

设置指南针位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| point | [mapCommon.MapPoint](map-common.md#section123881566186) | 是 | 设置指南针位置，即指南针左上角相对地图组件左上角的偏移量，单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let point: mapCommon.MapPoint = {
2. positionX: 10,
3. positionY: 10
4. };
5. this.mapController.setCompassPosition(point);
```

### setAllGesturesEnabled

支持设备PhonePC/2in1TabletWearable

setAllGesturesEnabled(enabled: boolean): void

提供禁用所有手势的接口。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：启用手势 - false：禁用手势   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setAllGesturesEnabled(true);
```

### getScaleControlsHeight

支持设备PhonePC/2in1TabletWearable

getScaleControlsHeight(): number

获取比例尺控件的高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 比例尺控件的高度，单位：vp。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let height = this.mapController.getScaleControlsHeight();
```

### getScaleControlsWidth

支持设备PhonePC/2in1TabletWearable

getScaleControlsWidth(): number

获取比例尺控件的宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 比例尺控件的宽度，单位：vp。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width = this.mapController.getScaleControlsWidth();
```

### setAlwaysShowScaleEnabled

支持设备PhonePC/2in1TabletWearable

setAlwaysShowScaleEnabled(enabled: boolean): void

设置是否始终显示比例尺。该功能需优先使用[setScaleControlsEnabled](map-map.md#section1845222318187)方法开启比例尺控件方可使用。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | - true：始终显示 - false：关闭始终显示，比例尺显示2秒后关闭   默认值为false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setAlwaysShowScaleEnabled(true);
```

### isAlwaysShowScaleEnabled

支持设备PhonePC/2in1TabletWearable

isAlwaysShowScaleEnabled(): boolean

返回是否始终显示比例尺。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | - true: 始终显示 - false: 关闭始终显示 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let scaleEnabled: boolean = this.mapController.isAlwaysShowScaleEnabled();
```

### addClusterOverlay

支持设备PhonePC/2in1TabletWearable

addClusterOverlay(params: mapCommon.ClusterOverlayParams): Promise<ClusterOverlay>

新增聚合图层。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.ClusterOverlayParams](map-common.md#section693971514320) | 是 | 聚合图层参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ClusterOverlay](map-map.md#section11570352175715)> | Promise对象，返回[ClusterOverlay](map-map.md#section11570352175715)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clusterItem1: mapCommon.ClusterItem = {
2. position: {
3. latitude: 31.98,
4. longitude: 118.766
5. }
6. };
7. let clusterItem2: mapCommon.ClusterItem = {
8. position: {
9. latitude: 31.68,
10. longitude: 118.366
11. }
12. };
13. let array: Array<mapCommon.ClusterItem> = [
14. clusterItem1,
15. clusterItem2
16. ];
17. let clusterOverlayParams: mapCommon.ClusterOverlayParams = { distance: 40, clusterItems: array };
18. let clusterOverlay: map.ClusterOverlay = await this.mapController.addClusterOverlay(clusterOverlayParams);
```

### addImageOverlay

支持设备PhonePC/2in1TabletWearable

addImageOverlay(params: mapCommon.ImageOverlayParams): Promise<ImageOverlay>

新增图片覆盖物。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.ImageOverlayParams](map-common.md#section12537418218) | 是 | 覆盖物参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ImageOverlay](map-map.md#section361333917368)> | Promise对象，返回[ImageOverlay](map-map.md#section361333917368)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let imageOverlayParams: mapCommon.ImageOverlayParams = {
2. bounds: {
3. southwest: { latitude: 32, longitude: 118 },
4. northeast: { latitude: 32.4, longitude: 118.4 }
5. },
6. // 图标需存放在resources/rawfile目录下
7. image: 'icon/icon.png',
8. transparency: 0.3,
9. zIndex: 101,
10. anchorU: 0.5,
11. anchorV: 0.5,
12. clickable: true,
13. visible: true,
14. bearing: 0
15. };
16. let imageOverlay = await this.mapController?.addImageOverlay(imageOverlayParams);
```

### snapshot

支持设备PhonePC/2in1TabletWearable

snapshot(): Promise<image.PixelMap>

生成地图快照。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[image.PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，返回[image.PixelMap](arkts-apis-image-pixelmap.md)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';

3. let image: image.PixelMap = await this.mapController.snapshot();
```

### addBuildingOverlay

支持设备PhonePC/2in1TabletWearable

addBuildingOverlay(params: mapCommon.BuildingOverlayParams): Promise<BuildingOverlay>

添加3D建筑。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.BuildingOverlayParams](map-common.md#section316117228284) | 是 | 3D建筑相关属性。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[BuildingOverlay](map-map.md#section4502191511343)> | Promise对象，返回[BuildingOverlay](map-map.md#section4502191511343)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = [
2. {
3. latitude: 31.984794,
4. longitude: 118.765865
5. },
6. {
7. latitude: 31.98468,
8. longitude: 118.766076
9. },
10. {
11. latitude: 31.98472,
12. longitude: 118.766116
13. },
14. {
15. latitude: 31.98463,
16. longitude: 118.766292
17. },
18. {
19. latitude: 31.984586,
20. longitude: 118.766251
21. },
22. {
23. latitude: 31.984536,
24. longitude: 118.766344
25. },
26. {
27. latitude: 31.984633,
28. longitude: 118.766446
29. },
30. {
31. latitude: 31.9848,
32. longitude: 118.766285
33. },
34. {
35. latitude: 31.984925,
36. longitude: 118.766312
37. },
38. {
39. latitude: 31.985282,
40. longitude: 118.766661
41. },
42. {
43. latitude: 31.985438,
44. longitude: 118.766419
45. },
46. {
47. latitude: 31.985801,
48. longitude: 118.766755
49. },
50. {
51. latitude: 31.985856,
52. longitude: 118.766504
53. },
54. {
55. latitude: 31.985785,
56. longitude: 118.766434
57. },
58. {
59. latitude: 31.985821,
60. longitude: 118.766278
61. },
62. {
63. latitude: 31.985897,
64. longitude: 118.766311
65. },
66. {
67. latitude: 31.985944,
68. longitude: 118.766095
69. },
70. {
71. latitude: 31.985909,
72. longitude: 118.766069
73. },
74. {
75. latitude: 31.985794,
76. longitude: 118.765989
77. },
78. {
79. latitude: 31.9857,
80. longitude: 118.766029
81. },
82. {
83. latitude: 31.985658,
84. longitude: 118.766164
85. },
86. {
87. latitude: 31.985647,
88. longitude: 118.766271
89. },
90. {
91. latitude: 31.985574,
92. longitude: 118.766297
93. },
94. {
95. latitude: 31.985458,
96. longitude: 118.766285
97. },
98. {
99. latitude: 31.985271,
100. longitude: 118.766002
101. },
102. {
103. latitude: 31.985219,
104. longitude: 118.766002
105. },
106. {
107. latitude: 31.985135,
108. longitude: 118.766029
109. },
110. {
111. latitude: 31.985093,
112. longitude: 118.766083
113. },
114. {
115. latitude: 31.985019,
116. longitude: 118.766109
117. },
118. {
119. latitude: 31.984978,
120. longitude: 118.766083
121. },
122. {
123. latitude: 31.984794,
124. longitude: 118.765865
125. }
126. ];
127. points.reverse();
128. // 3D建筑参数
129. let buildingOverlayOptions: mapCommon.BuildingOverlayParams =
130. {
131. // 3D建筑的范围参数（点为顺时针绘制）
132. points: points,
133. // 3D建筑的高度
134. totalHeight: 51,
135. // 3D建筑的选中楼层高度
136. floorBottomHeight: 33,
137. // 3D建筑的顶部颜色
138. topFaceColor: 0xffa4b8f7,
139. // 3D建筑的侧面颜色
140. sideFaceColor: 0x44a4b8f7,
141. // 3D建筑的选中楼层颜色
142. floorColor: 0xff000000,
143. // 3D建筑的展示层级
144. showLevel: 14,
145. // 3D建筑选中楼层从底部升起的动画时长
146. animationDuration: 5000,
147. // 3D建筑侧面的纹理
148. sideTexture: { image: $r("app.media.side_tex"), height: 3, width: 3 },
149. // 3D建筑选中楼层的纹理
150. floorTexture: { image: $r("app.media.floor_tex"), height: 3, width: 3 }
151. };
152. let cameraUpdate = map.newCameraPosition({
153. target: {
154. latitude: 31.984794,
155. longitude: 118.765865
156. },
157. zoom: 18,
158. tilt: 70
159. });
160. // 将地图镜头移动到3D建筑区域
161. this.mapController?.moveCamera(cameraUpdate);
162. // 新建3D建筑
163. let buildingOverlay: map.BuildingOverlay = await this.mapController?.addBuildingOverlay(buildingOverlayOptions);
```

### addTraceOverlay

支持设备PhonePC/2in1TabletWearable

addTraceOverlay(params: mapCommon.TraceOverlayParams, markers?: Array<Marker>): Promise<TraceOverlay>

绘制动态轨迹，支持传一组标记，标记将和轨迹一起移动。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.TraceOverlayParams](map-common.md#section202444375510) | 是 | 动态轨迹参数。 |
| markers | Array<[Marker](map-map.md#section166747193469)> | 否 | 动态轨迹的图片数组。  说明  一组标记的位置必须相同。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[TraceOverlay](map-map.md#section12153115843010)> | Promise对象，返回[TraceOverlay](map-map.md#section12153115843010)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // marker1的参数
2. let markerOptions1: mapCommon.MarkerOptions = {
3. position: {
4. latitude: 31.99227173519985,
5. longitude: 118.7622219990476
6. },
7. // 图标需存放在resources/base/media目录下
8. icon: $r("app.media.track_setting_sport_map_marker_22"),
9. anchorU: 0.5,
10. anchorV: 1,
11. visible: true
12. };
13. // 新增marker1
14. let markerBoy1 = await this.mapController.addMarker(markerOptions1);
15. let boyImages1: map.PlayImageAnimation = new map.PlayImageAnimation();
16. boyImages1.setDuration(1000);
17. let resourceArray: Array<Resource> = new Array();
18. resourceArray.push($r("app.media.side_0"));
19. resourceArray.push($r("app.media.side_1"));
20. resourceArray.push($r("app.media.side_2"));
21. resourceArray.push($r("app.media.side_3"));
22. resourceArray.push($r("app.media.side_4"));
23. resourceArray.push($r("app.media.side_5"));
24. resourceArray.push($r("app.media.side_6"));
25. resourceArray.push($r("app.media.side_7"));
26. resourceArray.push($r("app.media.side_8"));
27. resourceArray.push($r("app.media.side_9"));
28. resourceArray.push($r("app.media.side_10"));
29. resourceArray.push($r("app.media.side_11"));
30. resourceArray.push($r("app.media.side_12"));
31. resourceArray.push($r("app.media.side_13"));
32. resourceArray.push($r("app.media.side_14"));
33. resourceArray.push($r("app.media.side_15"));
34. resourceArray.push($r("app.media.side_16"));
35. resourceArray.push($r("app.media.side_17"));
36. resourceArray.push($r("app.media.side_18"));
37. resourceArray.push($r("app.media.side_19"));
38. resourceArray.push($r("app.media.side_20"));
39. await boyImages1.addImages(resourceArray);
40. boyImages1.setRepeatCount(-1);

42. // marker1添加动画
43. markerBoy1.setAnimation(boyImages1);
44. markerBoy1.startAnimation();

46. // marker2的参数
47. let markerOptions2: mapCommon.MarkerOptions = {
48. position: {
49. latitude: 31.99227173519985,
50. longitude: 118.7622219990476
51. },
52. // 图标需存放在resources/base/media目录下
53. icon: $r("app.media.track_setting_sport_map_marker_22"),
54. anchorU: 0.5,
55. anchorV: 1,
56. visible: false
57. };
58. // 新增marker2
59. let markerBoy2 = await this.mapController.addMarker(markerOptions2);
60. let boyImages2: map.PlayImageAnimation = new map.PlayImageAnimation();
61. boyImages2.setDuration(1000);
62. let resourceArray2: Array<Resource> = new Array();
63. resourceArray2.push($r("app.media.behavior_front_cycling_boy_000"));
64. resourceArray2.push($r("app.media.behavior_front_cycling_boy_001"));
65. resourceArray2.push($r("app.media.behavior_front_cycling_boy_002"));
66. resourceArray2.push($r("app.media.behavior_front_cycling_boy_003"));
67. resourceArray2.push($r("app.media.behavior_front_cycling_boy_004"));
68. resourceArray2.push($r("app.media.behavior_front_cycling_boy_005"));
69. resourceArray2.push($r("app.media.behavior_front_cycling_boy_006"));
70. resourceArray2.push($r("app.media.behavior_front_cycling_boy_007"));
71. resourceArray2.push($r("app.media.behavior_front_cycling_boy_008"));
72. resourceArray2.push($r("app.media.behavior_front_cycling_boy_009"));
73. resourceArray2.push($r("app.media.behavior_front_cycling_boy_010"));
74. resourceArray2.push($r("app.media.behavior_front_cycling_boy_011"));
75. resourceArray2.push($r("app.media.behavior_front_cycling_boy_012"));
76. resourceArray2.push($r("app.media.behavior_front_cycling_boy_013"));
77. resourceArray2.push($r("app.media.behavior_front_cycling_boy_014"));
78. resourceArray2.push($r("app.media.behavior_front_cycling_boy_015"));
79. resourceArray2.push($r("app.media.behavior_front_cycling_boy_016"));
80. resourceArray2.push($r("app.media.behavior_front_cycling_boy_017"));
81. resourceArray2.push($r("app.media.behavior_front_cycling_boy_018"));
82. await boyImages2.addImages(resourceArray2);
83. boyImages2.setRepeatCount(-1);
84. // marker2添加动画
85. markerBoy2.setAnimation(boyImages2);
86. markerBoy2.startAnimation();

88. let points: Array<mapCommon.LatLng> = new Array();
89. points.push({ latitude: 31.99685233070878, longitude: 118.75846023442728 });
90. points.push({ latitude: 31.99671325810786, longitude: 118.75846738985165 });
91. points.push({ latitude: 31.99659191076709, longitude: 118.7585347621686 });
92. points.push({ latitude: 31.99648202537233, longitude: 118.7586266510386 });
93. points.push({ latitude: 31.99637707201552, longitude: 118.75872004590596 });
94. points.push({ latitude: 31.996278207010903, longitude: 118.75880449946251 });
95. points.push({ latitude: 31.996187481969695, longitude: 118.7588781960278 });
96. points.push({ latitude: 31.996092248919354, longitude: 118.75895330554488 });
97. points.push({ latitude: 31.995962740450565, longitude: 118.75904721407304 });
98. points.push({ latitude: 31.995792921394, longitude: 118.75916904998051 });
99. points.push({ latitude: 31.995601885713416, longitude: 118.7593235241019 });
100. points.push({ latitude: 31.995398221178277, longitude: 118.75949998588176 });
101. points.push({ latitude: 31.995185902197715, longitude: 118.7596871082939 });
102. points.push({ latitude: 31.994983473052656, longitude: 118.75987334062296 });
103. points.push({ latitude: 31.99482433699269, longitude: 118.76002095184032 });
104. points.push({ latitude: 31.994709073721708, longitude: 118.76012902920532 });
105. points.push({ latitude: 31.99460732100702, longitude: 118.76023892576234 });
106. points.push({ latitude: 31.99449284962087, longitude: 118.7603694232856 });
107. points.push({ latitude: 31.99435358179254, longitude: 118.76053622438056 });
108. points.push({ latitude: 31.99420771148339, longitude: 118.76072790126692 });
109. points.push({ latitude: 31.994075194901523, longitude: 118.7609100960977 });
110. points.push({ latitude: 31.993952686158877, longitude: 118.7610741329013 });
111. points.push({ latitude: 31.993840180644217, longitude: 118.7612193418965 });
112. points.push({ latitude: 31.993733787150244, longitude: 118.76135383115654 });
113. points.push({ latitude: 31.993617206525155, longitude: 118.76150529647698 });

115. // 动态轨迹的入参
116. let tranceOptions: mapCommon.TraceOverlayParams = {
117. // 轨迹点
118. points: points,
119. // 轨迹的动画时长
120. animationDuration: 5000,
121. // 相机是否跟随动画移动
122. isMapMoving: true,
123. // 轨迹的颜色
124. color: 0xAAFFAA00,
125. // 轨迹的宽度
126. width: 20,
127. // 轨迹的动画回调（回调轨迹点的index）
128. animationCallback: (pointIndex) => {
129. // 换成骑行
130. if (pointIndex === 10) {
131. markerBoy1.setVisible(false);
132. markerBoy2.setVisible(true);
133. }
134. }
135. };
136. let markers: Array<map.Marker> = new Array();
137. markers.push(markerBoy1, markerBoy2);
138. // 新增轨迹点动画
139. let traceOverlay: map.TraceOverlay = await this.mapController.addTraceOverlay(tranceOptions, markers);
```

### addArc

支持设备PhonePC/2in1TabletWearable

addArc(params: mapCommon.MapArcParams): MapArc

在地图上添加一条弧线。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.MapArcParams](map-common.md#section943619551002) | 是 | 弧线的相关属性。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| MapArc | 返回[MapArc](map-map.md#section017215712213)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 设置弧线参数
2. let mapArcParams: mapCommon.MapArcParams = {
3. // 弧线起点坐标
4. startPoint: {
5. latitude: 39.913138,
6. longitude: 116.415112
7. },
8. // 弧线终点坐标
9. endPoint: {
10. latitude: 28.239473,
11. longitude: 112.954094
12. },
13. // 弧线中心点坐标
14. centerPoint: {
15. latitude: 33.86970399048567,
16. longitude: 112.08633528544145
17. },
18. width: 10,
19. color: 0xffff0000,
20. visible: true,
21. zIndex: 100
22. };
23. // 添加弧线
24. this.mapController.addArc(mapArcParams);
```

### show

支持设备PhonePC/2in1TabletWearable

show(): void

将地图切换到前台，开发者在绘制地图页面的生命周期onPageShow中调用。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 页面每次显示时触发一次，包括路由过程、应用进入前台等场景，仅@Entry装饰的自定义组件生效
2. onPageShow(): void {
3. // 绘制地图页面的生命周期onPageShow，将地图切换到前台
4. if (this.mapController) {
5. this.mapController.show();
6. }
7. }
```

### hide

支持设备PhonePC/2in1TabletWearable

hide(): void

将地图切换到后台，开发者在绘制地图页面的生命周期onPageHide中调用。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 页面每次隐藏时触发一次，包括路由过程、应用进入后台等场景，仅@Entry装饰的自定义组件生效。
2. onPageHide(): void {
3. // 绘制地图页面的生命周期onPageHide，将地图切换到后台
4. if (this.mapController) {
5. this.mapController.hide();
6. }
7. }
```

### getEventManager

支持设备PhonePC/2in1TabletWearable

getEventManager(): MapEventManager

返回地图监听事件管理器。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值****：**

| **类型** | **说明** |
| --- | --- |
| [MapEventManager](map-map.md#section12885183110210) | 地图监听事件管理器。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mapEventManager: map.MapEventManager = this.mapController.getEventManager();
```

### setDisplayOrder

支持设备PhonePC/2in1TabletWearable

setDisplayOrder(types: Array<mapCommon.MapElementType>): void

设置地图元素的显示顺序，按照从低到高排列，即后面的覆盖物会压盖前面的覆盖物。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| types | Array<[mapCommon.MapElementType](map-common.md#section17215821103111)> | 是 | 四类地图元素的显示顺序，默认顺序为[1, 2, 3, 4]。  入参的长度必须是4，且必须是[mapCommon.MapElementType](map-common.md#section17215821103111)的4个取值，如果不满足，则返回错误码401。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mapElementTypeArr: Array<mapCommon.MapElementType> = [
2. mapCommon.MapElementType.OVERLAY,
3. mapCommon.MapElementType.POI,
4. mapCommon.MapElementType.CUSTOM_POI,
5. mapCommon.MapElementType.MARKER];
6. this.mapController.setDisplayOrder(mapElementTypeArr);
```

### setLogoScale

支持设备PhonePC/2in1TabletWearable

setLogoScale(logoScale: number): void

修改Logo缩放比例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| logoScale | number | 是 | Logo缩放比例，取值范围：[0.8, 1]。异常值返回错误码401。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setLogoScale(0.9);
```

### getLogoScale

支持设备PhonePC/2in1TabletWearable

getLogoScale(): number

查询Logo缩放比例。缩放比例取值范围是[0.8,1]，当缩放比例不在[0.8,1]时默认返回值为1。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | Logo缩放比例。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let logoScale: number = this.mapController.getLogoScale();
```

### isSphereEnabled

支持设备PhonePC/2in1TabletWearable

isSphereEnabled(): boolean

获取3D地球开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | - true：3D地球为开启状态 - false：3D地球为关闭状态 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let result: boolean = this.mapController.isSphereEnabled();
```

### setSphereEnabled

支持设备PhonePC/2in1TabletWearable

setSphereEnabled(enabled: boolean): void

设置是否开启3D地球效果开关。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 是否开启3D地球效果开关。取值范围：   - true：开启3D地球效果开关 - false：不开启3D地球效果开关   默认不开启3D地球效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setSphereEnabled(true);
```

### setSphereEnabled

支持设备PhonePC/2in1TabletWearable

setSphereEnabled(enabled: boolean, animateDuration: number): void

以动画形式切换2D或3D地球。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 以动画形式切换2D或3D地球。取值范围：   - true：开启3D地球 - false：2D地球 |
| animateDuration | number | 是 | 动画持续时间，单位：毫秒。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.setSphereEnabled(true, 1000);
```

### addHeatmap

支持设备PhonePC/2in1TabletWearable

addHeatmap(params: mapCommon.HeatmapParams): Promise<Heatmap>

添加热力图。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.HeatmapParams](map-common.md#section273113662417) | 是 | 添加热力图的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Heatmap](map-map.md#section792365317339)> | Promise对象，返回[Heatmap](map-map.md#section792365317339)，热力图覆盖物。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1002601001 | The object to be operated does not exist. |
| 1002600015 | The heatmap ID already exists. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let data: mapCommon.WeightedLatLng[] = [];
2. for (let i = 0; i < 500; i++) {
3. data.push({
4. point: {
5. longitude: 118.000000 + Math.random() * 1 - 0.25,
6. latitude: 31.000000 + Math.random() * 1 - 0.25,
7. },
8. intensity: 1
9. });
10. }
11. let heatMapOptions: mapCommon.HeatmapParams = {
12. id: 'heatmap0001',
13. data: data,
14. radius: 20,
15. intensity: {
16. 2: 1,
17. 5: 5,
18. 8: 10
19. },
20. }
21. await this.mapController?.addHeatmap(heatMapOptions)
```

### addMvtOverlay

支持设备PhonePC/2in1Tablet

addMvtOverlay(params: mapCommon.MvtOverlayParams): MvtOverlay

添加矢量图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.MvtOverlayParams](map-common.md#section17301232184) | 是 | 矢量图层的参数。  说明  使用在线下载方式添加矢量图层时（即使用[mapCommon.MvtOverlayParams](map-common.md#section17301232184)中[mapCommon.MvtSource](map-common.md#section877213310341)参数的tileUrl方式），需要申请访问网络的权限：ohos.permission.INTERNET。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [MvtOverlay](map-map.md#section17260121318322) | 矢量图层管理对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1022100001 | The operation object does not exist. |

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.MvtOverlayParams = {
2. source: {
3. // 设置矢量图层的地址,必须是以http或者https开头的URL且包含占位符{x}、{y}和{z}
4. tileUrl: 'http://xxx/tiles/{z}/{x}/{y}.pbf',
5. minZoom: 2,
6. maxZoom: 15
7. },
8. layers: [{
9. id: 'layer-map',
10. type: mapCommon.MvtLayerType.FILL,
11. // 对应矢量图层数据中图层的name字段
12. sourceLayer: 'XX',
13. paint: {
14. fillColor: {
15. operator: mapCommon.Operator.GET,
16. args: 'fill'
17. },
18. fillOpacity: {
19. operator: mapCommon.Operator.GET,
20. args: 'fill-opacity'
21. }
22. }
23. }]
24. };
25. let mvtOverlay = this.mapController?.addMvtOverlay(params);
```

### setFramePerSecond

支持设备PhonePC/2in1TabletWearable

setFramePerSecond(fps: number): void

设置每秒期望的帧数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fps | number | 是 | 每秒期望的帧数，取值范围：[1, 60]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController?.setFramePerSecond(60);
```

### addFlowFieldOverlay

支持设备PhonePC/2in1Tablet

addFlowFieldOverlay(params: mapCommon.FlowFieldOverlayParams): Promise<FlowFieldOverlay>

添加流场图层，适用于风场和洋流场景。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.FlowFieldOverlayParams](map-common.md#section1920897172416) | 是 | 流场图层的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[FlowFieldOverlay](map-map.md#section138173619559)> | Promise对象，返回流场图层的管理对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1022100001 | The operation object does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.FlowFieldOverlayParams = {
2. // data为GRIB2规范的json数据，需开发者自行传输，可参考流场数据格式参考
3. data: 'xxx'
4. };
5. let fieldOverLay = await this.mapController.addFlowFieldOverlay(params);
```

### addMassPointOverlay

支持设备PhonePC/2in1TabletWearable

addMassPointOverlay(params: mapCommon.MassPointOverlayParams): Promise<MassPointOverlay>

添加海量点图层。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.MassPointOverlayParams](map-common.md#section1423475535919) | 是 | 海量点图层的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[MassPointOverlay](map-map.md#section91656536554)> | Promise对象，返回海量点的管理对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let items: mapCommon.MassPointItem[] = [];
2. for (let i = 0; i < 1000; i++) {
3. // 将海量点存入items
4. items.push({
5. itemId: 'test' + i,
6. position: {
7. longitude: 118.11111 + Math.random() * 1 - 0.5,
8. latitude: 32.11111 + Math.random() * 1 - 0.5,
9. },
10. snippet: 'test' + i,
11. title: 'test' + i
12. })
13. }
14. let params: mapCommon.MassPointOverlayParams = {
15. id: 'test',
16. items: items,
17. // 图标存放在resources/rawfile，icon参数传入rawfile文件夹下的相对路径
18. icon: 'icon/maps_blue_dot.png',
19. }
20. let massPointOverlay = await this.mapController?.addMassPointOverlay(params);
```

### setLanguage

支持设备PhonePC/2in1TabletWearable

setLanguage(language: string): void

设置地图组件语言。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| language | string | 是 | 地图语言。语种取值请参见[地图组件支持语言](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-language#section105361721671)列表。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController?.setLanguage('ja');
```

### getLanguage

支持设备PhonePC/2in1TabletWearable

getLanguage(): string

获取地图组件语言。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 地图语言。语种取值请参见[地图组件支持语言](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-language#section105361721671)列表。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let language = this.mapController?.getLanguage();
```

### addTileOverlay

支持设备PhonePC/2in1TabletWearable

addTileOverlay(params: mapCommon.TileOverlayParams | mapCommon.TileOverlayOptions): TileOverlay

新增瓦片图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| params | [mapCommon.TileOverlayParams](map-common.md#section3168172982513) | [mapCommon.TileOverlayOptions](map-common.md#section849136102717) | 是 | 瓦片图层参数。  说明  从6.0.0(20)版本开始，params属性支持[mapCommon.TileOverlayOptions](map-common.md#section849136102717)类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [TileOverlay](map-map.md#section1469915129506) | 瓦片图层。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1002601001 | The object to be operated does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.TileOverlayOptions = {
2. // 设置地图瓦片图层的地址,必须是以http或者https开头的URL且包含占位符{x}、{y}和{z}
3. // 需要替换为开发者自己的在线地址
4. tileUrl: "https://xxx/xxx?x={x}&y={y}&z={z}",
5. // 透明度
6. transparency: 0.5,
7. // 开启瓦片图层淡入
8. fadeIn: true,
9. // 开启磁盘缓存
10. diskCacheEnabled: true,
11. // 磁盘缓存大小 默认大小 20480KB, 单位KB
12. diskCacheSize: 20480,
13. // 存放磁盘缓存的沙箱路径
14. diskCachePath: this.getUIContext().getHostContext()?.databaseDir
15. };
16. let tileOverlay: map.TileOverlay = this.mapController?.addTileOverlay(params);
```

### on('cameraChange')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraChange', callback: Callback<mapCommon.LatLng>): void

监听地图相机状态变化事件。使用callback异步回调。此回调不会在动画过程中触发，而是在动画结束时触发。

建议使用[MapEventManager.on(type: 'cameraChange')](map-map.md#section1488710318220)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraChange'：监听地图相机状态变化事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，监听地图相机状态变化事件。该回调不会在动画过程中触发，而是在动画结束时触发。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("cameraChange", (position) => {
2. console.info("cameraChange", `on-cameraChange position = ${position.longitude}`);
3. });
```

### off('cameraChange')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraChange', callback: Callback<void>): void

取消监听地图相机状态变化事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'cameraChange')](map-map.md#section1994982613283)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraChange'：监听地图相机状态变化事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("cameraChange", (position) => {
2. console.info("cameraChange", `off-cameraChange`);
3. });
```

### on('cameraIdle')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraIdle', callback: Callback<void>): void

监听相机移动结束事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'cameraIdle')](map-map.md#section1963201310319)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraIdle'：监听相机移动结束事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("cameraIdle", () => {
2. console.info("cameraIdle", `on-cameraIdle`);
3. });
```

### off('cameraIdle')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraIdle', callback: Callback<void>): void

取消监听相机移动结束事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'cameraIdle')](map-map.md#section1763512138315)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraIdle'：监听相机移动结束事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("cameraIdle", () => {
2. console.info("cameraIdle", `off-cameraIdle`);
3. });
```

### on('cameraMoveCancel')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMoveCancel', callback: Callback<void>): void

监听相机移动取消事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'cameraMoveCancel')](map-map.md#section1322914471399)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveCancel'：监听地图相机移动取消事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("cameraMoveCancel", () => {
2. console.info("cameraMoveCancel", `on-cameraMoveCancel`);
3. });
```

### off('cameraMoveCancel')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMoveCancel', callback: Callback<void>): void

取消监听相机移动取消事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'cameraMoveCancel')](map-map.md#section10232124743913)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveCancel'：监听地图相机移动取消事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("cameraMoveCancel", () => {
2. console.info("cameraMoveCancel", `off-cameraMoveCancel`);
3. });
```

### on('cameraMove')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMove', callback: Callback<void>): void

监听相机移动事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'cameraMove')](map-map.md#section142347477396)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMove'：监听相机移动事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("cameraMove", () => {
2. console.info("cameraMove", `on-cameraMove`);
3. });
```

### off('cameraMove')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMove', callback: Callback<void>): void

取消监听相机移动事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'cameraMove')](map-map.md#section1823714753912)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMove'：监听相机移动事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("cameraMove", () => {
2. console.info("cameraMove", `off-cameraMove`);
3. });
```

### on('cameraMoveStart')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMoveStart', callback: Callback<number>): void

监听相机移动开始事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'cameraMoveStart')](map-map.md#section6240147113918)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveStart'：监听相机移动开始事件。 |
| callback | Callback<number> | 是 | 回调函数，返回number。  number表示相机改变的原因：   - 1：地图上的用户手势 - 2：用户交互产生的默认动画 - 3：开发人员启动的动画 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("cameraMoveStart", (reason) => {
2. console.info("cameraMoveStart", `on-cameraMoveStart reason = ${reason}`);
3. });
```

### off('cameraMoveStart')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMoveStart', callback: Callback<void>): void

取消监听相机移动开始事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'cameraMoveStart')](map-map.md#section12243647133915)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveStart'：监听相机移动开始事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("cameraMoveStart", () => {
2. console.info("cameraMoveStart", `off-cameraMoveStart`);
3. });
```

### on('mapClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapClick', callback: Callback<mapCommon.LatLng>): void

监听地图点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'mapClick')](map-map.md#section824544714394)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapClick'：监听地图点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("mapClick", (position) => {
2. console.info("mapClick", `on-mapClick position = ${position.longitude}`);
3. });
```

### off('mapClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapClick', callback: Callback<void>): void

取消监听地图点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'mapClick')](map-map.md#section02487472392)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapClick'：监听地图点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("mapClick", () => {
2. console.info("mapClick", `off-mapClick`);
3. });
```

### on('mapLoad')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapLoad', callback: Callback<void>): void

监听地图加载事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'mapLoad')](map-map.md#section19251144723913)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLoad'：监听地图加载事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("mapLoad", () => {
2. console.info("mapLoad", `on-mapLoad`);
3. });
```

### off('mapLoad')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapLoad', callback: Callback<void>): void

取消监听地图加载事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'mapLoad')](map-map.md#section132541747133918)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLoad'：监听地图加载事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("mapLoad", () => {
2. console.info("mapLoad", `off-mapLoad`);
3. });
```

### on('mapLongClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapLongClick', callback: Callback<mapCommon.LatLng>): void

监听地图长按事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'mapLongClick')](map-map.md#section0257247133915)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLongClick'：监听地图长按事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("mapLongClick", () => {
2. console.info("mapLongClick", `on-mapLongClick`);
3. });
```

### off('mapLongClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapLongClick', callback: Callback<void>): void

取消监听地图长按事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'mapLongClick')](map-map.md#section2261114753919)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLongClick'：监听地图长按事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("mapLongClick", () => {
2. console.info("mapLongClick", `off-mapLongClick`);
3. });
```

### on('myLocationButtonClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'myLocationButtonClick', callback: Callback<void>): void

监听“我的位置”按钮点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'myLocationButtonClick')](map-map.md#section9264124723916)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationButtonClick'：监听“我的位置”按钮点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("myLocationButtonClick", () => {
2. console.info("myLocationButtonClick", `on-myLocationButtonClick`);
3. });
```

### off('myLocationButtonClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'myLocationButtonClick', callback: Callback<void>): void

取消监听“我的位置”按钮点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'myLocationButtonClick')](map-map.md#section19268134715398)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationButtonClick'：监听“我的位置”按钮点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("myLocationButtonClick", () => {
2. console.info("myLocationButtonClick", `off-myLocationButtonClick`);
3. });
```

### on('myLocationClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'myLocationClick', callback: Callback<mapCommon.LatLng>): void

监听“我的位置”点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'myLocationClick')](map-map.md#section827144713394)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationClick'：监听“我的位置”点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("myLocationClick", (position) => {
2. console.info("myLocationClick", `on-myLocationClick position = ${position.longitude}`);
3. });
```

### off('myLocationClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'myLocationClick', callback: Callback<void>): void

取消监听“我的位置”点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'myLocationClick')](map-map.md#section10275247193911)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationClick'：监听“我的位置”点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("myLocationClick", () => {
2. console.info("myLocationClick", `off-myLocationClick`);
3. });
```

### on('poiClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'poiClick', callback: Callback<mapCommon.Poi>): void

监听POI点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'poiClick')](map-map.md#section0279247143911)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'poiClick'：监听POI点击事件。 |
| callback | Callback<[mapCommon.Poi](map-common.md#section1155919456273)> | 是 | 回调函数，返回[mapCommon.Poi](map-common.md#section1155919456273)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("poiClick", (poi) => {
2. console.info("poiClick", `on-poiClick poi = ${poi.id}`);
3. });
```

### off('poiClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'poiClick', callback: Callback<void>): void

取消监听POI点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'poiClick')](map-map.md#section11283174743917)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'poiClick'：监听POI点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("poiClick", () => {
2. console.info("poiClick", `off-poiClick`);
3. });
```

### on('markerClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerClick', callback: Callback<Marker>): void

监听标记点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'markerClick')](map-map.md#section19286104716392)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClick'：监听标记点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("markerClick", (marker) => {
2. console.info("markerClick", `on-markerClick position = ${marker.getId()}`);
3. });
```

### off('markerClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerClick', callback: Callback<void>): void

取消监听标记点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'markerClick')](map-map.md#section929019470390)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClick'：监听标记点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("markerClick", () => {
2. console.info("markerClick", `off-markerClick`);
3. });
```

### on('markerDragStart')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDragStart', callback: Callback<Marker>): void

监听标记开始拖拽事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'markerDragStart')](map-map.md#section19294747123912)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragStart'：监听标记开始拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("markerDragStart", (marker) => {
2. console.info("markerDragStart", `on-markerDragStart position = ${marker.getId()}`);
3. });
```

### off('markerDragStart')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDragStart', callback: Callback<void>): void

取消监听标记开始拖拽事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'markerDragStart')](map-map.md#section16298847183914)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragStart'：监听标记开始拖拽事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("markerDragStart", () => {
2. console.info("markerDragStart", `off-markerDragStart`);
3. });
```

### on('markerDrag')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDrag', callback: Callback<Marker>): void

监听标记拖拽事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'markerDrag')](map-map.md#section103026476395)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDrag'：监听标记拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("markerDrag", (marker) => {
2. console.info("markerDrag", `on-markerDrag position = ${marker.getId()}`);
3. });
```

### off('markerDrag')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDrag', callback: Callback<void>): void

取消监听标记拖拽事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'markerDrag')](map-map.md#section13306124793916)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDrag'：监听标记拖拽事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("markerDrag", () => {
2. console.info("markerDrag", `off-markerDrag`);
3. });
```

### on('markerDragEnd')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDragEnd', callback: Callback<Marker>): void

监听标记拖拽结束事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'markerDragEnd')](map-map.md#section13310124719393)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragEnd'：监听标记拖拽结束事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("markerDragEnd", (marker) => {
2. console.info("markerDragEnd", `on-markerDragEnd position = ${marker.getId()}`);
3. });
```

### off('markerDragEnd')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDragEnd', callback: Callback<void>): void

取消监听标记拖动结束事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'markerDragEnd')](map-map.md#section2031414753918)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragEnd'：监听标记拖动结束事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("markerDragEnd", () => {
2. console.info("markerDragEnd", `off-markerDragEnd`);
3. });
```

### on('circleClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'circleClick', callback: Callback<MapCircle>): void

监听圆点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'circleClick')](map-map.md#section83181474399)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'circleClick'：监听圆点击事件。 |
| callback | Callback<[MapCircle](map-map.md#section46461317478)> | 是 | 回调函数，返回[MapCircle](map-map.md#section46461317478)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("circleClick", (position) => {
2. console.info("circleClick", `on-circleClick position = ${position.getCenter().longitude}`);
3. });
```

### off('circleClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'circleClick', callback: Callback<void>): void

取消监听圆点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'circleClick')](map-map.md#section1232294710392)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'circleClick'：监听圆点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("circleClick", () => {
2. console.info("circleClick", `off-circleClick`);
3. });
```

### on('polylineClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'polylineClick', callback: Callback<MapPolyline>): void

监听折线点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'polylineClick')](map-map.md#section732614710394)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polylineClick'：监听折线点击事件。 |
| callback | Callback<[MapPolyline](map-map.md#section5201165010417)> | 是 | 回调函数，返回[MapPolyline](map-map.md#section5201165010417)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("polylineClick", (polyline) => {
2. console.info("polylineClick", `on-polylineClick position = ${polyline.getId()}`);
3. });
```

### off('polylineClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'polylineClick', callback: Callback<void>): void

取消监听折线点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'polylineClick')](map-map.md#section1233024711397)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polylineClick'：监听折线点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("polylineClick", () => {
2. console.info("polylineClick", "off-polylineClick");
3. });
```

### on('polygonClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'polygonClick', callback: Callback<MapPolygon>): void

监听多边形点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'polygonClick')](map-map.md#section933411473395)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polygonClick'：监听多边形点击事件。 |
| callback | Callback<[MapPolygon](map-map.md#section18835114674413)> | 是 | 回调函数，返回[MapPolygon](map-map.md#section18835114674413)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("polygonClick", (polygon) => {
2. console.info("polygonClick", `on-polygonClick position = ${polygon.getId()}`);
3. });
```

### off('polygonClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'polygonClick', callback: Callback<void>): void

取消监听多边形点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'polygonClick')](map-map.md#section133964753915)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polygonClick'：监听多边形点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("polygonClick", () => {
2. console.info("polygonClick", "off-polygonClick");
3. });
```

### on('infoWindowClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'infoWindowClick', callback: Callback<Marker>): void

监听信息窗点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'infoWindowClick')](map-map.md#section12343194753919)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClick'：监听信息窗点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("infoWindowClick", (infoWindow) => {
2. console.info("infoWindowClick", `on-infoWindowClick infoWindow = ${infoWindow.getId()}`);
3. });
```

### off('infoWindowClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'infoWindowClick', callback: Callback<void>): void

取消监听信息窗点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'infoWindowClick')](map-map.md#section18348114710396)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClick'：监听信息窗点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("infoWindowClick", () => {
2. console.info("infoWindowClick", `off-infoWindowClick`);
3. });
```

### on('infoWindowClose')

支持设备PhonePC/2in1TabletWearable

on(type: 'infoWindowClose', callback: Callback<Marker>): void

监听信息窗关闭事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'infoWindowClose')](map-map.md#section10352194713912)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClose'：监听信息窗关闭事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("infoWindowClose", (infoWindowClose) => {
2. console.info("infoWindowClose", `on-infoWindowClose infoWindowClose = ${infoWindowClose.getId()}`);
3. });
```

### off('infoWindowClose')

支持设备PhonePC/2in1TabletWearable

off(type: 'infoWindowClose', callback: Callback<void>): void

取消监听信息窗关闭事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'infoWindowClose')](map-map.md#section535624713394)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClose'：监听信息窗关闭事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("infoWindowClose", () => {
2. console.info("infoWindowClose", `off-infoWindowClose`);
3. });
```

### on('pointAnnotationClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'pointAnnotationClick', callback: Callback<PointAnnotation>): void

监听点注释点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'pointAnnotationClick')](map-map.md#section636111479397)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'pointAnnotationClick'：监听点注释点击事件。 |
| callback | Callback<[PointAnnotation](map-map.md#section1175213362253)> | 是 | 回调函数，返回[PointAnnotation](map-map.md#section1175213362253)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("pointAnnotationClick", (pointAnnotation) => {
2. console.info("pointAnnotationClick", `on-PointAnnotationClick pointAnnotation = ${pointAnnotation.getId()}`);
3. });
```

### off('pointAnnotationClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'pointAnnotationClick', callback: Callback<void>): void

取消监听点注释点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'pointAnnotationClick')](map-map.md#section5365154710393)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'pointAnnotationClick'：监听点注释点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("pointAnnotationClick", () => {
2. console.info("pointAnnotationClick", `off-PointAnnotationClick`);
3. });
```

### on('bubbleClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'bubbleClick', callback: Callback<Bubble>): void

监听气泡点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'bubbleClick')](map-map.md#section10369124763915)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'bubbleClick'：监听气泡点击事件。 |
| callback | Callback<[Bubble](map-map.md#section199365514218)> | 是 | 回调函数，返回[Bubble](map-map.md#section199365514218)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("bubbleClick", (bubble) => {
2. console.info("bubbleClick", `on-BubbleClick bubble = ${bubble.getId()}`);
3. });
```

### off('bubbleClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'bubbleClick', callback: Callback<void>): void

取消监听气泡点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'bubbleClick')](map-map.md#section13374114733920)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'bubbleClick'：监听气泡点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("bubbleClick", () => {
2. console.info("bubbleClick", `off-BubbleClick`);
3. });
```

### on('imageOverlayClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'imageOverlayClick', callback: Callback<ImageOverlay>): void

监听覆盖物点击事件。使用callback异步回调。

建议使用[MapEventManager.on(type: 'imageOverlayClick')](map-map.md#section2379144743910)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'imageOverlayClick'：监听覆盖物点击事件。 |
| callback | Callback<[ImageOverlay](map-map.md#section361333917368)> | 是 | 回调函数，返回[ImageOverlay](map-map.md#section361333917368)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 监听覆盖物点击事件的回调
2. let imageOverlayCallback: Callback<map.ImageOverlay> = (imageOverlay:map.ImageOverlay) => {
3. console.info("imageOverlay:" + imageOverlay?.getId());
4. };
5. this.mapController.on("imageOverlayClick", imageOverlayCallback)
```

### off('imageOverlayClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'imageOverlayClick', callback?: Callback<ImageOverlay>): void

取消监听覆盖物点击事件。使用callback异步回调。

建议使用[MapEventManager.off(type: 'imageOverlayClick')](map-map.md#section123841147173920)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'imageOverlayClick'：监听覆盖物点击事件。 |
| callback | Callback<[ImageOverlay](map-map.md#section361333917368)> | 否 | 回调函数，返回[ImageOverlay](map-map.md#section361333917368)，当不填时清除所有监听回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let imageOverlayCallback: Callback<map.ImageOverlay> = (imageOverlay:map.ImageOverlay) => {
2. console.info("imageOverlay:" + imageOverlay?.getId());
3. };
4. this.mapController.off("imageOverlayClick", imageOverlayCallback);
```

### on('error')

支持设备PhonePC/2in1TabletWearable

on(type: 'error', callback: ErrorCallback): void

监听发生的异常。

建议使用[MapEventManager.on(type: 'error')](map-map.md#section19389184720396)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'error'：监听发生的异常。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 回调函数，监听异常事件的回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.on("error", (error) => {
2. console.error("error", `on-error: Code: ${error.code}, message: ${error.message}`);
3. });
```

### off('error')

支持设备PhonePC/2in1TabletWearable

off(type: 'error', callback: Callback<void>): void

取消监听发生的异常。使用callback异步回调。

建议使用[MapEventManager.off(type: 'error')](map-map.md#section1439524793910)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'error'：监听发生的异常。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController.off("error", () => {
2. console.error("error", `off-error`);
3. });
```

### setIndoorMapEnabled

支持设备PhonePC/2in1TabletWearable

setIndoorMapEnabled(enabled: boolean): void

打开或关闭室内图。仅17级及以上地图层级可见室内图，仅18级及以上地图层级可见楼层调节控件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 是否启用室内图，默认关闭，异常值按照默认值处理。取值范围：   - true：启用室内图 - false：关闭室内图 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 打开室内图
2. this.mapController.setIndoorMapEnabled(true);
```

### isIndoorMapEnabled

支持设备PhonePC/2in1TabletWearable

isIndoorMapEnabled(): boolean

获取室内图开启状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | - true：室内图为开启状态 - false：室内图为关闭状态 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isIndoorMapEnabled = this.mapController.isIndoorMapEnabled();
```

### switchIndoorMapFloor

支持设备PhonePC/2in1TabletWearable

switchIndoorMapFloor(buildingId: string, floorName: string): void

切换到指定的室内建筑楼层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| buildingId | string | 是 | 建筑物的ID。从[on('indoorMapEnter')](map-map.md#section76731728143918)方法的回调函数中获得。 |
| floorName | string | 是 | 建筑物楼层名称（如：3F）。异常值不处理。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController?.switchIndoorMapFloor('822588304363886720', '3F');
```

### setFloorControlsPosition

支持设备PhonePC/2in1TabletWearable

setFloorControlsPosition(point: mapCommon.MapPoint): void

设置楼层调节控件的位置。需要先调用[setIndoorMapEnabled](map-map.md#section12159164214612)方法来开启室内图功能，仅17级及以上地图层级可见室内图，仅18级及以上地图层级可见楼层调节控件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API20及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| point | [mapCommon.MapPoint](map-common.md#section123881566186) | 是 | 设置楼层调节控件的位置，单位：px。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.mapController?.setFloorControlsPosition({
2. positionX: 500,
3. positionY: 500
4. });
```

## BaseOverlay

支持设备PhonePC/2in1TabletWearable

覆盖物基础类。[Marker](map-map.md#section166747193469)、[MapPolyline](map-map.md#section5201165010417)、[MapPolygon](map-map.md#section18835114674413)、[MapCircle](map-map.md#section46461317478)、[MapArc](map-map.md#section017215712213)、[ImageOverlay](map-map.md#section361333917368)、[BasePriorityOverlay](map-map.md#section168491335163710)等覆盖物继承该基础类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

| 返回类型 | 方法 |
| --- | --- |
| string | [getId](map-map.md#section7073612370)()  获取覆盖物的ID属性。 |
| number | [getZIndex](map-map.md#section15225105915396)()  获取覆盖物的z指数。 |
| Object | [getTag](map-map.md#section19301111714013)()  覆盖物的tag属性。 |
| boolean | [isVisible](map-map.md#section186444914423)()  覆盖物的可见性。 |
| void | [remove](map-map.md#section39155506439)()  从地图移除覆盖物。 |
| void | [setZIndex](map-map.md#section394129124411)(zIndex: number)  设置覆盖物的z指数。 |
| void | [setTag](map-map.md#section15199510114518)(tag: Object)  设置覆盖物的tag属性。 |
| void | [setVisible](map-map.md#section132033103450)(visible: boolean)  设置覆盖物的可见性。 |

### getId

支持设备PhonePC/2in1TabletWearable

getId(): string

获取覆盖物的ID。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 覆盖物的ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. let markerOptions: mapCommon.MarkerOptions = {
3. position: {
4. latitude: 39.9,
5. longitude: 116.4
6. }
7. };
8. let marker: map.Marker = await this.mapController.addMarker(markerOptions);
9. let id: string = marker.getId();
```

### getZIndex

支持设备PhonePC/2in1TabletWearable

getZIndex(): number

获取覆盖物的z指数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的z指数。z指数指覆盖物的叠加顺序，具有较大z指数的覆盖物会绘制在具有较小z指数的覆盖物上，具有相同z指数的叠加顺序为元素添加的先后顺序。覆盖物初始化时如果未设置zIndex参数，默认值为0。异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. let zIndex: number = marker.getZIndex();
```

### getTag

支持设备PhonePC/2in1TabletWearable

getTag(): Object

获取覆盖物的tag属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 覆盖物的tag属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. let tag: Object = marker.getTag();
```

### isVisible

支持设备PhonePC/2in1TabletWearable

isVisible(): boolean

获取覆盖物的可见性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 覆盖物的可见性。   - true：可见 - false：不可见 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. let isVisible: boolean = marker.isVisible();
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): void

从地图移除覆盖物。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. marker.remove();
```

### setZIndex

支持设备PhonePC/2in1TabletWearable

setZIndex(zIndex: number): void

设置覆盖物的z指数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| zIndex | number | 是 | 覆盖物的z指数。z指数指覆盖物的叠加顺序，具有较大z指数的覆盖物会绘制在具有较小z指数的覆盖物上，具有相同z指数的叠加顺序为元素添加的先后顺序。覆盖物初始化时如果未设置zIndex参数，默认值为0。异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. marker.setZIndex(3);
```

### setTag

支持设备PhonePC/2in1TabletWearable

setTag(tag: Object): void

设置覆盖物的tag属性。tag属性可以是任意对象，如果设置为空，则清除tag。当您不再需要使用tag时，您可以调用setTag(null)或setTag(undefined)清除tag，以防止应用程序发生内存泄漏。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| tag | Object | 是 | 覆盖物的tag属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. let tag = "tag-1";
3. marker.setTag(tag);
```

### setVisible

支持设备PhonePC/2in1TabletWearable

setVisible(visible: boolean): void

设置覆盖物的可见性，默认可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 覆盖物的可见性。   - true：可见 - false：不可见   默认值为true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以marker为例
2. marker.setVisible(true);
```

## Marker

支持设备PhonePC/2in1TabletWearable

标记，继承[BaseOverlay](map-map.md#section42531144181215)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addMarker](map-map.md#section0810361284)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let markerOptions: mapCommon.MarkerOptions = {
2. position: {
3. latitude: 39.9,
4. longitude: 116.4
5. }
6. };
7. let marker: map.Marker = await this.mapController.addMarker(markerOptions);
```

### getTitle

支持设备PhonePC/2in1TabletWearable

getTitle(): string

返回信息窗的标题。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 信息窗的标题。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let title: string = marker.getTitle();
```

### getSnippet

支持设备PhonePC/2in1TabletWearable

getSnippet(): string

返回信息窗的子标题。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 信息窗的子标题。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let snippet: string = marker.getSnippet();
```

### getAlpha

支持设备PhonePC/2in1TabletWearable

getAlpha(): number

获取标记的透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 标记的透明度，取值范围：[0, 1]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let alpha: number = marker.getAlpha();
```

### getPosition

支持设备PhonePC/2in1TabletWearable

getPosition(): mapCommon.LatLng

获取标记的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 标记的位置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = marker.getPosition();
```

### getRotation

支持设备PhonePC/2in1TabletWearable

getRotation(): number

获取标记的旋转角度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 标记的旋转角度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let rotation: number = marker.getRotation();
```

### isClickable

支持设备PhonePC/2in1TabletWearable

isClickable(): boolean

获取标记是否可以点击。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 标记是否可以点击。   - true：可以 - false：不可以 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isClickable: boolean = marker.isClickable();
```

### isDraggable

支持设备PhonePC/2in1TabletWearable

isDraggable(): boolean

获取标记是否可以通过长按来拖拽。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 标记是否可以通过长按来拖拽。   - true：可以 - false：不可以 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isDraggable: boolean = marker.isDraggable();
```

### isFlat

支持设备PhonePC/2in1TabletWearable

isFlat(): boolean

获取标记是否平贴地图。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 标记是否平贴地图。   - true：平贴地图 - false：面对相机 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isFlat: boolean = marker.isFlat();
```

### setAlpha

支持设备PhonePC/2in1TabletWearable

setAlpha(alpha: number): void

设置标记的透明度属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| alpha | number | 是 | 标记的透明度，取值范围：[0, 1]，默认值为1，异常值不处理。   - 0：完全透明 - 1：完全不透明 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setAlpha(0.5);
```

### setClickable

支持设备PhonePC/2in1TabletWearable

setClickable(clickable: boolean): void

设置标记是否可以点击。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| clickable | boolean | 是 | 设置标记是否可以点击，默认值为false。   - true：可以 - false：不可以 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setClickable(true);
```

### setDraggable

支持设备PhonePC/2in1TabletWearable

setDraggable(draggable: boolean): void

设置标记是否可以长按拖拽。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| draggable | boolean | 是 | 是否可以长按拖拽，默认值为false。   - true：可以 - false：不可以 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setDraggable(true);
```

### setFlat

支持设备PhonePC/2in1TabletWearable

setFlat(flat: boolean): void

设置标记是否平贴地图。如果标记平贴地图，则在相机旋转和倾斜时，标记仍将停留在地图上，它将保持与照相机缩放时相同的大小。 如果标记面对相机，它将始终面向相机绘制，并随相机旋转和倾斜。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| flat | boolean | 是 | 是否平贴地图，默认值为false。   - true：平贴地图 - false：面对相机 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setFlat(true);
```

### setIcon

支持设备PhonePC/2in1TabletWearable

setIcon(icon: string | image.PixelMap | Resource): Promise<void>

设置标记的图标。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| icon | string | [image.PixelMap](arkts-apis-image-pixelmap.md) | [Resource](ts-types.md#resource) | 是 | 标记的图标。   - 图片格式支持jpg、jpeg、png、gif、webp、svg。 - string类型入参支持两种格式：   - 资源相对路径格式：图标存放在resources/rawfile，icon参数传入rawfile文件夹下的相对路径。   - toDataURL格式（如data:image/png;base64,<图片的Base64字节编码值>）   说明  从5.0.0(12)版本开始，icon属性支持[Resource](ts-types.md#resource)和[image.PixelMap](arkts-apis-image-pixelmap.md)类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 图标需存放在resources/rawfile目录下
2. await marker.setIcon('icon/test.png');
```

### setMarkerAnchor

支持设备PhonePC/2in1TabletWearable

setMarkerAnchor(anchorU: number, anchorV: number): void

设置标记的锚点位置。锚点是标记图标接触地图平面的点，图标的左顶点为（0, 0）点，右顶点为（1, 0）点，左底点为（0, 1）点，右底点为（1, 1）点。例如，在标记X（0.5, 0.3）处的锚点坐标如下：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163242.64273384382920681556279902704354:50001231000000:2800:EC78C967301A4615BADD46159638E25D87DF7D1E20056209893CF02DEDF8CF32.png "点击放大")

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| anchorU | number | 是 | 锚点的水平坐标，以图像宽度的比例，取值范围：[0, 1]，异常值不处理。 |
| anchorV | number | 是 | 锚点的垂直坐标，以图像高度的比例，取值范围：[0, 1]，异常值不处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setMarkerAnchor(1.0, 1.0);
```

### setPosition

支持设备PhonePC/2in1TabletWearable

setPosition(latLng: mapCommon.LatLng): void

设置标记的位置坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| latLng | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 标记的位置坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. marker.setPosition(position);
```

### setRotation

支持设备PhonePC/2in1TabletWearable

setRotation(rotation: number): void

设置标记的旋转角度，即标记围绕标记锚点顺时针旋转的角度，旋转轴垂直于标记。默认旋转角度为0，默认位置为北对齐。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| rotation | number | 是 | 标记的旋转角度。  以正北方向为0度、顺时针方向为正的角度，默认值为0，取值范围：[0, 360)。超出取值范围的值会换算成取值范围内的值，比如361会被换算成1，-1换算为359。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setRotation(30);
```

### setTitle

支持设备PhonePC/2in1TabletWearable

setTitle(title: string): void

设置信息窗口的标题。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| title | string | 是 | 信息窗口的标题，超长字串超出部分用省略号“…”表示。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setTitle("title");
```

### setSnippet

支持设备PhonePC/2in1TabletWearable

setSnippet(snippet: string): void

设置信息窗口的子标题。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| snippet | string | 是 | 信息窗口的子标题，超长字串超出部分用省略号“…”表示。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setSnippet("su");
```

### setInfoWindowAnchor

支持设备PhonePC/2in1TabletWearable

setInfoWindowAnchor(anchorU: number, anchorV: number): void

设置信息窗的锚点位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| anchorU | number | 是 | 锚点在水平方向上的位置，取值范围：[0, 1]，异常值不处理。 |
| anchorV | number | 是 | 锚点在垂直方向上的位置，取值范围：[0, 1]，异常值不处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setInfoWindowAnchor(0.5, 0.5);
```

### setInfoWindowVisible

支持设备PhonePC/2in1TabletWearable

setInfoWindowVisible(visible: boolean): void

设置信息窗是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 设置信息窗是否可见。   - true：可见 - false：不可见 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setInfoWindowVisible(true);
```

### isInfoWindowVisible

支持设备PhonePC/2in1TabletWearable

isInfoWindowVisible(): boolean

返回信息窗是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| **类型** | **说明** |
| --- | --- |
| boolean | 信息窗口是否可见。   - true：可见 - false：不可见 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let visible: boolean = marker.isInfoWindowVisible();
```

### setAnimation

支持设备PhonePC/2in1TabletWearable

setAnimation(animation: Animation): void

设置标记的动画，不支持[FontSizeAnimation](map-map.md#section12248638193518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| animation | [Animation](map-map.md#section12142182165518) | 是 | 动画。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. animation.setDuration(3000);
3. let callbackStart = () => {
4. console.info("animationStart", `callback`);
5. };
6. let callbackEnd = () => {
7. console.info("animationEnd", `callback`);
8. };
9. animation.on("animationStart", callbackStart);
10. animation.on("animationEnd", callbackEnd);
11. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
12. animation.setRepeatMode(map.AnimationRepeatMode.RESTART);
13. animation.setRepeatCount(100);

15. marker.setAnimation(animation);
```

### startAnimation

支持设备PhonePC/2in1TabletWearable

startAnimation(): void

启动标记的动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. animation.setDuration(3000);
3. let callbackStart = () => {
4. console.info("animationStart", `callback`);
5. };
6. let callbackEnd = () => {
7. console.info("animationEnd", `callback`);
8. };
9. animation.on("animationStart", callbackStart);
10. animation.on("animationEnd", callbackEnd);
11. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
12. animation.setRepeatMode(map.AnimationRepeatMode.RESTART);
13. animation.setRepeatCount(100);

15. marker.setAnimation(animation);
16. marker.startAnimation();
```

### clearAnimation

支持设备PhonePC/2in1TabletWearable

clearAnimation(): void

清除标记的动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.clearAnimation();
```

### getAltitude

支持设备PhonePC/2in1TabletWearable

getAltitude(): number

获取海拔高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 海拔高度，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let altitude: number = marker.getAltitude();
```

### setAltitude

支持设备PhonePC/2in1TabletWearable

setAltitude(altitude: number): void

设置海拔高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| altitude | number | 是 | 海拔高度，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setAltitude(500);
```

### setAnnotationVisible

支持设备PhonePC/2in1TabletWearable

setAnnotationVisible(visible: boolean): void

设置标记是否显示文本。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.1.1(19)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 标记是否显示文本。   - true：显示 - false：不显示 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. marker.setAnnotationVisible(true);
```

### isAnnotationVisible

支持设备PhonePC/2in1TabletWearable

isAnnotationVisible(): boolean

返回标记文本是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.1.1(19)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 标记文本是否可见。   - true：可见 - false：不可见 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isVisible = marker.isAnnotationVisible();
```

### setIconBuilder

支持设备PhonePC/2in1TabletWearable

setIconBuilder(iconBuilder: CustomBuilder): Promise<void>

设置生成标记图标的自定义组件。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| iconBuilder | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1002601005 | Failed to generate the icon of the custom component. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @Builder
2. renderBuilder() {
3. Stack({ alignContent: Alignment.Center }) {
4. Text('Test Icon Builder')
5. }
6. .height(50)
7. .width(200)
8. }
9. // 设置自定义组件
10. try {
11. await this.marker?.setIconBuilder(() => {
12. this.renderBuilder();
13. })
14. } catch (error) {
15. let err = error as BusinessError;
16. console.error('Marker icon builder test error code' + err.code + 'message:' + err.message);
17. }
```

## MapPolyline

支持设备PhonePC/2in1TabletWearable

折线，继承[BaseOverlay](map-map.md#section42531144181215)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addPolyline](map-map.md#section6818109112812)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 数组存放图片内容
2. let customTextures: Array<ResourceStr | image.PixelMap> = new Array();
3. // 图标存放在resources/rawfile目录下
4. customTextures.push('icon/img.png');
5. customTextures.push('icon/img_1.png');
6. let cusIndexNumber: Array<number> = new Array();
7. // cusIndexNumber数组长度与折线点数量必须相同，数组元素内容与customTextures下标相对应，图片从数组第二个元素开始选择
8. cusIndexNumber.push(0, 0, 1);
9. let polylineOption: mapCommon.MapPolylineOptions = {
10. points: [
11. { latitude: 31.68, longitude: 118.166 },
12. { latitude: 31.48, longitude: 118.366 },
13. { latitude: 31.28, longitude: 118.766 }
14. ],
15. customTextures: customTextures,
16. customTextureIndexes: cusIndexNumber
17. };
18. let mapPolyline = await this.mapController.addPolyline(polylineOption);
```

### getColor

支持设备PhonePC/2in1TabletWearable

getColor(): number

获取折线的颜色值。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | ARGB格式颜色值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let color: number = mapPolyline.getColor();
```

### getColors

支持设备PhonePC/2in1TabletWearable

getColors(): Array<number>

获取折线的分段颜色值数组。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<number> | 折线的分段颜色值数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let colors: Array<number> = mapPolyline.getColors();
```

### getEndCap

支持设备PhonePC/2in1TabletWearable

getEndCap(): mapCommon.CapStyle

获取折线的末尾端点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.CapStyle](map-common.md#section173028494409) | 折线的末尾端点样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let endCap: mapCommon.CapStyle = mapPolyline.getEndCap();
```

### getJointType

支持设备PhonePC/2in1TabletWearable

getJointType(): mapCommon.JointType

获取折线除起始和结束顶点之外的所有顶点的节点类型属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.JointType](map-common.md#section73559613164) | 折线除起始和结束顶点之外的所有顶点的节点类型属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let jointType: mapCommon.JointType = mapPolyline.getJointType();
```

### getPatterns

支持设备PhonePC/2in1TabletWearable

getPatterns(): Array<mapCommon.PatternItem>

获取折线的样式属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 折线的样式属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let patterns: Array<mapCommon.PatternItem> = mapPolyline.getPatterns();
```

### getPoints

支持设备PhonePC/2in1TabletWearable

getPoints(): Array<mapCommon.LatLng>

获取折线的顶点坐标属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[mapCommon.LatLng](map-common.md#section20691173773810)> | 折线的顶点坐标属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = mapPolyline.getPoints();
```

### getStartCap

支持设备PhonePC/2in1TabletWearable

getStartCap(): mapCommon.CapStyle

获取折线的起始端点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.CapStyle](map-common.md#section173028494409) | 折线的起始端点样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let startCap: mapCommon.CapStyle = mapPolyline.getStartCap();
```

### getWidth

支持设备PhonePC/2in1TabletWearable

getWidth(): number

获取折线的宽度属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 折线的宽度属性，单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width: number = mapPolyline.getWidth();
```

### isClickable

支持设备PhonePC/2in1TabletWearable

isClickable(): boolean

获取折线的可点击属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 折线的可点击性。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isClickable: boolean = mapPolyline.isClickable();
```

### isGeodesic

支持设备PhonePC/2in1TabletWearable

isGeodesic(): boolean

获取折线的大地线属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 折线的大地线属性。   - true：大地线 - false：非大地线 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isGeodesic: boolean = mapPolyline.isGeodesic();
```

### isGradient

支持设备PhonePC/2in1TabletWearable

isGradient(): boolean

获取折线的渐变属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 折线的渐变属性。   - true：渐变 - false：不渐变 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isGradient: boolean = mapPolyline.isGradient();
```

### setClickable

支持设备PhonePC/2in1TabletWearable

setClickable(clickable: boolean): void

设置折线是否可以点击。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| clickable | boolean | 是 | 设置折线是否可以点击，默认值为false。   - true：可以 - false：不可以 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setClickable(true);
```

### setColor

支持设备PhonePC/2in1TabletWearable

setColor(color: number): void

设置折线的颜色值。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | ARGB格式颜色值，默认值为黑色（0xff000000）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setColor(0xff000000);
```

### setColors

支持设备PhonePC/2in1TabletWearable

setColors(colors: Array<number>): void

设置折线的多段颜色值数组。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| colors | Array<number> | 是 | 多段颜色，ARGB格式颜色值数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setColors([0xffffff00, 0xff000000]);
```

### setEndCap

支持设备PhonePC/2in1TabletWearable

setEndCap(endCap: mapCommon.CapStyle): void

设置折线的末尾端点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| endCap | [mapCommon.CapStyle](map-common.md#section173028494409) | 是 | 折线的末尾端点样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setEndCap(mapCommon.CapStyle.BUTT);
```

### setGeodesic

支持设备PhonePC/2in1TabletWearable

setGeodesic(geodesic: boolean): void

设置是否将折线的每个线段绘制为大地线。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| geodesic | boolean | 是 | 将折线的每个线段绘制为大地线，默认值为false。   - true：每段绘制为大地线 - false：不是大地线 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setGeodesic(true);
```

### setGradient

支持设备PhonePC/2in1TabletWearable

setGradient(gradient: boolean): void

设置折线的渐变属性是否启用。需设置折线颜色方可生效。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| gradient | boolean | 是 | 设置渐变属性是否启用，默认值为false。   - true：渐变 - false：不渐变 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setGradient(true);
```

### setJointType

支持设备PhonePC/2in1TabletWearable

setJointType(jointType: mapCommon.JointType): void

设置折线除起始和结束顶点之外的所有顶点的节点类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| jointType | [mapCommon.JointType](map-common.md#section73559613164) | 是 | 节点类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setJointType(mapCommon.JointType.DEFAULT);
```

### setPatterns

支持设备PhonePC/2in1TabletWearable

setPatterns(patterns: Array<mapCommon.PatternItem>): void

设置折线的样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| patterns | Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 是 | [PatternItem](map-common.md#section917314511192)对象的集合。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let linePattern: Array<mapCommon.PatternItem> = [
2. { type: mapCommon.PatternItemType.DASH, length: 100 },
3. { type: mapCommon.PatternItemType.DOT, length: 100 },
4. { type: mapCommon.PatternItemType.GAP, length: 100 }
5. ];
6. mapPolyline.setPatterns(linePattern);
```

### setPoints

支持设备PhonePC/2in1TabletWearable

setPoints(points: Array<mapCommon.LatLng>): void

设置折线的顶点坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| points | Array<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 折线顶点的集合。默认情况下，折线不闭合；要形成闭合的折线，起点和终点必须相同。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = [
2. { latitude: 31.18, longitude: 118.766 },
3. { latitude: 31.38, longitude: 118.366 },
4. { latitude: 31.68, longitude: 118.566 },
5. { latitude: 31.98, longitude: 118.266 },
6. { latitude: 31.88, longitude: 118.866 }
7. ];
8. mapPolyline.setPoints(points);
```

### setStartCap

支持设备PhonePC/2in1TabletWearable

setStartCap(startCap: mapCommon.CapStyle): void

设置折线的起始端点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| startCap | [mapCommon.CapStyle](map-common.md#section173028494409) | 是 | 折线的起始端点样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setStartCap(mapCommon.CapStyle.BUTT);
```

### setWidth

支持设备PhonePC/2in1TabletWearable

setWidth(width: number): void

设置折线的宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| width | number | 是 | 折线的宽度，单位：px，取值范围：大于等于0。  默认值：10，异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolyline.setWidth(20);
```

### setCustomTexture

支持设备PhonePC/2in1TabletWearable

setCustomTexture(customTexture: ResourceStr | image.PixelMap): Promise<void>

设置折线纹理。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| customTexture | [ResourceStr](ts-types.md#resourcestr) | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 折线纹理。建议纹理使用没有背景色（透明色）的图片。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 图标存放在resources/rawfile目录下
2. await mapPolyline.setCustomTexture("icon/naviline_arrow.png");
```

### setCustomTexture

支持设备PhonePC/2in1TabletWearable

setCustomTexture(customTexture: ResourceStr | image.PixelMap, isTextureMappingUsed: boolean): Promise<void>

设置折线纹理。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| customTexture | [ResourceStr](ts-types.md#resourcestr) | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 折线纹理。建议纹理使用没有背景色（透明色）的图片。 |
| isTextureMappingUsed | boolean | 是 | 是否使用贴图模式进行纹理绘制，默认为false。如果设置为false，建议纹理没有背景色（使用透明色）。   - true：使用贴图模式 - false：不使用贴图模式 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 图标需存放在resources/rawfile目录下
2. await mapPolyline.setCustomTexture("icon/naviline_arrow.png", true);
```

### setCustomTextureIndexes

支持设备PhonePC/2in1TabletWearable

setCustomTextureIndexes(customTextureIndexes: number[]): Promise<void>

动态设置自定义纹理索引。折线设置纹理后，该接口可以将已有的纹理资源动态应用在各个折线段上。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| customTextureIndexes | number[] | 是 | 每个坐标对应的纹理索引。数组长度需要和points的数量保持一致。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. await mapPolyline.setCustomTextureIndexes([0,1,0]);
```

## MapPolygon

支持设备PhonePC/2in1TabletWearable

多边形，继承[BaseOverlay](map-map.md#section42531144181215)。多边形可以是凸面或凹面，它可以跨越180子午线并且可以具有未填充的孔。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addPolygon](map-map.md#section1825517119280)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let polygonOptions: mapCommon.MapPolygonOptions = {
2. points: [
3. { latitude: 31.9844102, longitude: 118.7662 },
4. { latitude: 31.9844102, longitude: 123.7662 },
5. { latitude: 36.9844102, longitude: 123.7662 },
6. { latitude: 36.9844102, longitude: 118.7662 }
7. ]
8. };
9. let mapPolygon = await this.mapController.addPolygon(polygonOptions);
```

### getFillColor

支持设备PhonePC/2in1TabletWearable

getFillColor(): number

获取ARGB格式的多边形的填充色值。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | ARGB格式的颜色值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let fillColor: number = mapPolygon.getFillColor();
```

### getHoles

支持设备PhonePC/2in1TabletWearable

getHoles(): Array<Array<mapCommon.LatLng>>

获取多边形的空心洞。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<Array<[mapCommon.LatLng](map-common.md#section20691173773810)>> | 多边形的空心洞数组，其中空心洞是[LatLng](map-common.md#section20691173773810)数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let holes: Array<Array<mapCommon.LatLng>> = mapPolygon.getHoles();
```

### getPoints

支持设备PhonePC/2in1TabletWearable

getPoints(): Array<mapCommon.LatLng>

获取多边形的顶点坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[mapCommon.LatLng](map-common.md#section20691173773810)> | 多边形的顶点坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = mapPolygon.getPoints();
```

### getStrokeColor

支持设备PhonePC/2in1TabletWearable

getStrokeColor(): number

获取多边形的边框颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | ARGB格式颜色值，默认值为黑色（0xff000000）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let strokeColor: number = mapPolygon.getStrokeColor();
```

### getJointType

支持设备PhonePC/2in1TabletWearable

getJointType(): mapCommon.JointType

获取多边形的顶点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.JointType](map-common.md#section73559613164) | 多边形的顶点样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let jointType: mapCommon.JointType = mapPolygon.getJointType();
```

### getPatterns

支持设备PhonePC/2in1TabletWearable

getPatterns(): Array<mapCommon.PatternItem>

获取多边形的边框样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 多边形的边框样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let patterns: Array<mapCommon.PatternItem> = mapPolygon.getPatterns();
```

### getStrokeWidth

支持设备PhonePC/2in1TabletWearable

getStrokeWidth(): number

获取多边形的边框宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 多边形的边框宽度，单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let strokeWidth: number = mapPolygon.getStrokeWidth();
```

### isClickable

支持设备PhonePC/2in1TabletWearable

isClickable(): boolean

获取多边形的可点击性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 多边形的可点击性。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clickable: boolean = mapPolygon.isClickable();
```

### isGeodesic

支持设备PhonePC/2in1TabletWearable

isGeodesic(): boolean

获取多边形的每个线段是否为大地线。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 多边形的每个线段是否为大地线。   - true：大地线 - false：非大地线 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let geodesic: boolean = mapPolygon.isGeodesic();
```

### setClickable

支持设备PhonePC/2in1TabletWearable

setClickable(clickable: boolean): void

设置多边形的可点击性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| clickable | boolean | 是 | 多边形的可点击性，默认是false。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setClickable(true);
```

### setFillColor

支持设备PhonePC/2in1TabletWearable

setFillColor(color: number): void

设置多边形的填充色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | ARGB格式颜色值，默认值为0x00000000（透明）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setFillColor(0xff000FFF);
```

### setGeodesic

支持设备PhonePC/2in1TabletWearable

setGeodesic(geodesic: boolean): void

设置是否将多边形的每个线段绘制为大地线。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| geodesic | boolean | 是 | 将多边形的每个线段绘制为大地线，默认值为false。   - true：每段绘制为大地线 - false：不是大地线 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setGeodesic(true);
```

### setHoles

支持设备PhonePC/2in1TabletWearable

setHoles(holes: Array<Array<mapCommon.LatLng>>): void

设置多边形的空心洞。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| holes | Array<Array<[mapCommon.LatLng](map-common.md#section20691173773810)>> | 是 | 空心洞数组，其中空心洞是[LatLng](map-common.md#section20691173773810)数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let holes: Array<Array<mapCommon.LatLng>> = [
2. [
3. {
4. latitude: 31.98,
5. longitude: 115.76
6. },
7. {
8. latitude: 31.98,
9. longitude: 118.76
10. },
11. {
12. latitude: 35.98,
13. longitude: 118.76
14. },
15. {
16. latitude: 35.98,
17. longitude: 118.76
18. }
19. ]
20. ];
21. mapPolygon.setHoles(holes);
```

说明

当空心洞的坐标贴合多边形边缘时，会导致渲染出现异常，渲染多余的空心区域。

### setPoints

支持设备PhonePC/2in1TabletWearable

setPoints(points: Array<mapCommon.LatLng>): void

重新设置多边形的顶点坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| points | Array<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 顶点坐标数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = [
2. {
3. latitude: 31.98,
4. longitude: 115.76
5. },
6. {
7. latitude: 31.98,
8. longitude: 118.76
9. },
10. {
11. latitude: 35.98,
12. longitude: 118.76
13. },
14. {
15. latitude: 35.98,
16. longitude: 118.76
17. }
18. ];
19. mapPolygon.setPoints(points);
```

### setStrokeColor

支持设备PhonePC/2in1TabletWearable

setStrokeColor(color: number): void

设置多边形的边框颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | ARGB格式颜色值，默认值为黑色（0xff000000）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setStrokeColor(0xff00DB93);
```

### setJointType

支持设备PhonePC/2in1TabletWearable

setJointType(jointType: mapCommon.JointType): void

设置多边形的顶点样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| jointType | [mapCommon.JointType](map-common.md#section73559613164) | 是 | 顶点样式，默认值为[JointType](map-common.md#section73559613164).DEFAULT。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setJointType(mapCommon.JointType.ROUND);
```

### setPatterns

支持设备PhonePC/2in1TabletWearable

setPatterns(patterns: Array<mapCommon.PatternItem>): void

设置多边形的边框样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| patterns | Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 是 | [PatternItem](map-common.md#section917314511192)对象的数组。默认的边框样式为实心。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let linePatterns: Array<mapCommon.PatternItem> = [
2. {
3. type: mapCommon.PatternItemType.DASH,
4. length: 100
5. },
6. {
7. type: mapCommon.PatternItemType.DOT,
8. length: 100
9. },
10. {
11. type: mapCommon.PatternItemType.GAP,
12. length: 100
13. }
14. ];
15. mapPolygon.setPatterns(linePatterns);
```

### setStrokeWidth

支持设备PhonePC/2in1TabletWearable

setStrokeWidth(width: number): void

设置多边形的边框宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| width | number | 是 | 边框的宽度，单位：px，默认值为10，取值范围：大于等于0，异常值不处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapPolygon.setStrokeWidth(30);
```

## MapCircle

支持设备PhonePC/2in1TabletWearable

更新和查询圆的接口，继承[BaseOverlay](map-map.md#section42531144181215)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addCircle](map-map.md#section8212148102813)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mapCircleOptions: mapCommon.MapCircleOptions = {
2. center: {
3. latitude: 39.9,
4. longitude: 116.4
5. },
6. radius: 5000,
7. fillColor: 0XFF00FFFF,
8. strokeColor: 0xFFFF0000,
9. strokeWidth: 10,
10. zIndex: 15
11. };
12. let mapCircle = await this.mapController.addCircle(mapCircleOptions);
```

### getCenter

支持设备PhonePC/2in1TabletWearable

getCenter(): mapCommon.LatLng

获取圆心经纬度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| mapCommon.[LatLng](map-common.md#section20691173773810) | 获取圆心经纬度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let center: mapCommon.LatLng = mapCircle.getCenter();
```

### getFillColor

支持设备PhonePC/2in1TabletWearable

getFillColor(): number

获取圆的填充色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 获取圆的填充色。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let fillColor: number = mapCircle.getFillColor();
```

### getRadius

支持设备PhonePC/2in1TabletWearable

getRadius(): number

获取圆的半径。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 圆的半径，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let radius: number = mapCircle.getRadius();
```

### getStrokeColor

支持设备PhonePC/2in1TabletWearable

getStrokeColor(): number

获取圆的边框颜色值。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | ARGB格式颜色值，默认值为黑色（0xff000000）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let strokeColor: number = mapCircle.getStrokeColor();
```

### getPatterns

支持设备PhonePC/2in1TabletWearable

getPatterns(): Array<mapCommon.PatternItem>

获取圆的边框样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 圆的边框样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let patterns: Array<mapCommon.PatternItem> = mapCircle.getPatterns();
```

### getStrokeWidth

支持设备PhonePC/2in1TabletWearable

getStrokeWidth(): number

获取圆的边框宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 圆的边框宽度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let strokeWidth: number = mapCircle.getStrokeWidth();
```

### isClickable

支持设备PhonePC/2in1TabletWearable

isClickable(): boolean

获取圆的可点击性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 圆的可点击性。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clickable: boolean = mapCircle.isClickable();
```

### setCenter

支持设备PhonePC/2in1TabletWearable

setCenter(center: mapCommon.LatLng): void

给圆心设置经纬度坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| center | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 圆心经纬度坐标。  圆的中心点纬度在[-85.051119, 85.051119]范围内才能画出圆。若圆中心点纬度为-85.051119或85.051119时，能画出半径为1米的圆。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let center: mapCommon.LatLng = {latitude: 31.98, longitude: 116.4};
2. mapCircle.setCenter(center);
```

### setClickable

支持设备PhonePC/2in1TabletWearable

setClickable(clickable: boolean): void

设置圆的可点击性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| clickable | boolean | 是 | 圆的可点击性，默认值为false。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clickable = true;
2. mapCircle.setClickable(clickable);
```

### setFillColor

支持设备PhonePC/2in1TabletWearable

setFillColor(color: number): void

设置圆的填充色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | 圆的填充色，颜色值为ARGB格式，默认值为0x00000000（透明）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let fillColor = 0xFF00FFFF;
2. mapCircle.setFillColor(fillColor);
```

### setRadius

支持设备PhonePC/2in1TabletWearable

setRadius(radius: number): void

设置圆的半径。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| radius | number | 是 | 圆的半径，单位：米，取值范围：大于等于0。  默认值：5000，异常值按默认值处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let radius = 300;
2. mapCircle.setRadius(radius);
```

### setStrokeColor

支持设备PhonePC/2in1TabletWearable

setStrokeColor(color: number): void

设置圆的边框颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | ARGB格式颜色值，默认值为黑色（0xff000000）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let strokeColor = 0xFFFF0000;
2. mapCircle.setStrokeColor(strokeColor);
```

### setPatterns

支持设备PhonePC/2in1TabletWearable

setPatterns(patterns: Array<mapCommon.PatternItem>): void

设置圆的边框样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| patterns | Array<[mapCommon.PatternItem](map-common.md#section917314511192)> | 是 | 圆的边框样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let patterns: Array<mapCommon.PatternItem> = [
2. { type: 0, length: 100 },
3. { type: 1, length: 100 },
4. { type: 2, length: 100 }];
5. mapCircle.setPatterns(patterns);
```

### setStrokeWidth

支持设备PhonePC/2in1TabletWearable

setStrokeWidth(width: number): void

设置圆的边框宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| width | number | 是 | 圆的边框宽度，单位：px，取值范围：大于等于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width = 10;
2. mapCircle.setStrokeWidth(width);
```

## BasePriorityOverlay

支持设备PhonePC/2in1TabletWearable

具有优先级控制的覆盖物基础类，继承[BaseOverlay](map-map.md#section42531144181215)。[PointAnnotation](map-map.md#section1175213362253)和[Bubble](map-map.md#section199365514218)继承该基础类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### getMaxZoom

支持设备PhonePC/2in1TabletWearable

getMaxZoom(): number

获取覆盖物的最大展示层级。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的最大展示层级。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以pointAnnotation为例
2. let pointAnnotationOptions: mapCommon.PointAnnotationParams = {
3. position: {
4. latitude: 32.120750,
5. longitude: 118.788765
6. },
7. titles: [{
8. content: "南京夫子庙"
9. }],
10. // 图标需存放在resources/rawfile目录下
11. icon: 'icon.png'
12. };
13. let pointAnnotation: map.PointAnnotation = await this.mapController.addPointAnnotation(pointAnnotationOptions);
14. let maxZoom: number = pointAnnotation.getMaxZoom();
```

### getMinZoom

支持设备PhonePC/2in1TabletWearable

getMinZoom(): number

获取覆盖物的最小展示层级。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的最小展示层级。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以pointAnnotation为例
2. let minZoom: number = pointAnnotation.getMinZoom();
```

### setPriority

支持设备PhonePC/2in1TabletWearable

setPriority(priority: number): void

设置覆盖物碰撞优先级，值越大优先级越低。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| priority | number | 是 | 设置覆盖物的碰撞优先级。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以pointAnnotation为例
2. pointAnnotation.setPriority(100);
```

### setZoom

支持设备PhonePC/2in1TabletWearable

setZoom(minZoom: number, maxZoom: number): void

设置覆盖物的显示层级。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| minZoom | number | 是 | 覆盖物的最小显示层级，取值范围：[2, 20]。  传入的值高于20，最小缩放级别会取20。  传入的值小于2，最小缩放级别会取2。  说明  minZoom大于maxZoom，方法不生效。 |
| maxZoom | number | 是 | 覆盖物的最大显示层级，取值范围：[2, 20]。  传入的值高于20，最大缩放级别会取20。  传入的值小于2，最大缩放级别会取2。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以pointAnnotation为例
2. pointAnnotation.setZoom(3, 10);
```

### setAnimation

支持设备PhonePC/2in1TabletWearable

setAnimation(animation: Animation): void

设置覆盖物的动画。仅支持[AlphaAnimation](map-map.md#section1317313763513)、[ScaleAnimation](map-map.md#section96911617123514)和[AnimationSet](map-map.md#section11158182461216)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| animation | [Animation](map-map.md#section12142182165518) | 是 | 动画。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. animation.setDuration(3000);
3. let callbackStart = () => {
4. console.info("animationStart", `callback`);
5. };
6. let callbackEnd = () => {
7. console.info("animationEnd", `callback`);
8. };
9. animation.on("animationStart", callbackStart);
10. animation.on("animationEnd", callbackEnd);
11. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
12. animation.setRepeatMode(map.AnimationRepeatMode.RESTART);
13. animation.setRepeatCount(100);

15. pointAnnotation.setAnimation(animation);
```

### startAnimation

支持设备PhonePC/2in1TabletWearable

startAnimation(): void

启动覆盖物的动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. animation.setDuration(3000);
3. let callbackStart = () => {
4. console.info("animationStart", `callback`);
5. };
6. let callbackEnd = () => {
7. console.info("animationEnd", `callback`);
8. };
9. animation.on("animationStart", callbackStart);
10. animation.on("animationEnd", callbackEnd);
11. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
12. animation.setRepeatMode(map.AnimationRepeatMode.RESTART);
13. animation.setRepeatCount(100);

15. pointAnnotation.setAnimation(animation);
16. pointAnnotation.startAnimation();
```

### clearAnimation

支持设备PhonePC/2in1TabletWearable

clearAnimation(): void

清除覆盖物的动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. pointAnnotation.clearAnimation();
```

## PointAnnotation

支持设备PhonePC/2in1TabletWearable

点注释，继承[BasePriorityOverlay](map-map.md#section168491335163710)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addPointAnnotation](map-map.md#section1899064804520)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let pointAnnotationOptions: mapCommon.PointAnnotationParams = {
2. position: {
3. latitude: 32.120750,
4. longitude: 118.788765
5. },
6. titles: [{
7. content: "南京夫子庙"
8. }],
9. // 图标需存放在resources/rawfile目录下
10. icon: 'icon.png'
11. };
12. let pointAnnotation: map.PointAnnotation = await this.mapController.addPointAnnotation(pointAnnotationOptions);
```

### getPosition

支持设备PhonePC/2in1TabletWearable

getPosition(): mapCommon.LatLng

获取点注释的锚点坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 点注释的锚点坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = pointAnnotation.getPosition();
```

### getTitleText

支持设备PhonePC/2in1TabletWearable

getTitleText(): mapCommon.Text

获取点注释第一标题的属性。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.Text](map-common.md#section132819018245) | 获取点注释第一标题的属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let titleText: mapCommon.Text = pointAnnotation.getTitleText();
```

### setTitleText

支持设备PhonePC/2in1TabletWearable

setTitleText(text: mapCommon.Text): void

设置第一标题属性（除content）。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| text | [mapCommon.Text](map-common.md#section132819018245) | 是 | 第一标题属性（除content）。  说明  约束条件：fontSize、strokeWidth大于等于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 以pointAnnotation为例
2. pointAnnotation.setTitleText({
3. content: '',
4. color: 0xff00ffff,
5. fontSize: 15,
6. strokeColor: 0xff00ff00,
7. strokeWidth: 2,
8. fontStyle: mapCommon.FontStyle.BOLD_ITALIC
9. });
```

### setTitleAnimation

支持设备PhonePC/2in1TabletWearable

setTitleAnimation(animation: FontSizeAnimation): void

设置点注释的标题动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| animation | [FontSizeAnimation](map-map.md#section12248638193518) | 是 | 点注释的标题动画。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.FontSizeAnimation = new map.FontSizeAnimation(5, 25);
2. animation.setDuration(3000);
3. animation.on("start",() => {
4. console.info('start Font Animation');
5. });
6. animation.on("end",() => {
7. console.info('end Font Animation');
8. });
9. // 设置动画完成的状态
10. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
11. // 设置动画重复方式
12. animation.setRepeatMode(map.AnimationRepeatMode.REVERSE);
13. // 设置动画的插值器
14. animation.setInterpolator(Curve.Linear);
15. // 设置动画重复的次数
16. animation.setRepeatCount(100);
17. pointAnnotation.setTitleAnimation(animation);
18. pointAnnotation.startTitleAnimation();
```

### startTitleAnimation

支持设备PhonePC/2in1TabletWearable

startTitleAnimation(): void

启动点注释的标题动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. pointAnnotation.startTitleAnimation();
```

## Bubble

支持设备PhonePC/2in1TabletWearable

气泡，继承[BasePriorityOverlay](map-map.md#section168491335163710)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addBubble](map-map.md#section1732020231338)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bubbleOptions: mapCommon.BubbleParams = {
2. positions: [[{
3. latitude: 31.98, longitude: 118.766
4. }]],
5. // 图标需存放在resources/rawfile目录下
6. icons: [
7. 'icon.png',
8. 'icon.png',
9. 'icon.png',
10. 'icon.png'
11. ],
12. forceVisible: true,
13. priority: 3,
14. minZoom: 2,
15. maxZoom: 20,
16. visible: true,
17. zIndex: 1
18. };
19. let bubble: map.Bubble = await this.mapController.addBubble(bubbleOptions);
```

### setIcons

支持设备PhonePC/2in1TabletWearable

setIcons(icons: Array<string | image.PixelMap | Resource>): Promise<void>

设置气泡的图标。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| icons | Array<string | [image.PixelMap](arkts-apis-image-pixelmap.md) | [Resource](ts-types.md#resource)> | 是 | 气泡的图标。   - 必须提供4个方向的图标，传入的图标宽高需要相同。 - 图片格式支持jpg、jpeg、png、gif、webp、svg。 - string类型入参支持两种格式：   - 资源相对路径格式：图标存放在resources/rawfile，icon参数传入rawfile文件夹下的相对路径。   - toDataURL格式（如data:image/png;base64,<图片的Base64字节编码值>）。   说明  从5.0.0(12)版本开始，icon属性支持[Resource](ts-types.md#resource)和[image.PixelMap](arkts-apis-image-pixelmap.md)类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';

3. // 图标需存放在resources/rawfile目录下
4. let icons: Array<string | image.PixelMap | Resource> = [
5. 'test1.png',
6. 'test2.png',
7. 'test3.png',
8. 'test4.png'
9. ];
10. await bubble.setIcons(icons);
```

### setPositions

支持设备PhonePC/2in1TabletWearable

setPositions(positions: Array<Array<mapCommon.LatLng>>): void

设置气泡的候选位置坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| positions | Array<Array<[mapCommon.LatLng](map-common.md#section20691173773810)>> | 是 | 气泡的候选位置坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let positions: Array<Array<mapCommon.LatLng>> = [[
2. { latitude: 31.9844, longitude: 118.7112 },
3. { latitude: 31.9844, longitude: 118.7262 },
4. { latitude: 31.9844, longitude: 118.7362 },
5. { latitude: 31.9844, longitude: 118.7462 },
6. { latitude: 31.9844, longitude: 118.7562 },
7. { latitude: 31.9844, longitude: 118.7662 },
8. { latitude: 31.9844, longitude: 118.7762 }
9. ]];
10. bubble.setPositions(positions);
```

## CameraUpdate

支持设备PhonePC/2in1TabletWearable

CameraUpdate定义了相机移动参数。CameraUpdate的创建方法参见[newCameraPosition](map-map.md#section127135141817)等function。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. // 新建CameraUpdate对象
10. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
11. // 移动相机
12. this.mapController.moveCamera(cameraUpdate);
```

## Projection

支持设备PhonePC/2in1TabletWearable

用于在屏幕坐标和经纬度之间进行转换，在调用map.[MapComponentController](map-map.md#section816451553012)类的[getProjection](map-map.md#section8132133414720)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let projection: map.Projection = this.mapController?.getProjection();
```

### fromScreenLocation

支持设备PhonePC/2in1TabletWearable

fromScreenLocation(point: mapCommon.MapPoint): mapCommon.LatLng

将屏幕像素点坐标转换成经纬度。屏幕位置是以相对于地图左上角（而不是整个屏幕的左上角）的屏幕像素（而非显示像素）指定的。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| point | [mapCommon.MapPoint](map-common.md#section123881566186) | 是 | 屏幕上的坐标点，单位：px。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 经纬度坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let point: mapCommon.MapPoint = {
2. positionX: 10,
3. positionY: 10
4. };
5. let latLng: mapCommon.LatLng = projection.fromScreenLocation(point);
```

### toScreenLocation

支持设备PhonePC/2in1TabletWearable

toScreenLocation(position: mapCommon.LatLng): mapCommon.MapPoint

将经纬度转换为对应的屏幕上的点的坐标。屏幕上的点的坐标是以相对于地图左上角（而不是整个屏幕的左上角）的屏幕像素（而非显示像素）指定的。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| position | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 经纬度坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.MapPoint](map-common.md#section123881566186) | 屏幕上的坐标点，单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.MapPoint = projection.toScreenLocation({ latitude: 31.984, longitude: 118.766 }
);
```

### getVisibleRegion

支持设备PhonePC/2in1TabletWearable

getVisibleRegion(): mapCommon.VisibleRegion

获取可视区域的坐标信息。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.VisibleRegion](map-common.md#section88850322916) | 可见区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let visibleRegion: mapCommon.VisibleRegion = projection.getVisibleRegion();
```

### getMapBounds

支持设备PhonePC/2in1TabletWearable

getMapBounds(center: mapCommon.LatLng, zoom: number): mapCommon.LatLngBounds

根据中心点和缩放级别获取地图控件对应的目标区域。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| center | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 中心点经纬度坐标。 |
| zoom | number | 是 | 缩放级别，取值范围：[2, 20]。传入的值大于最大层级，会取最大层级，传入的值小于最小层级，会取最小层级。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 目标区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = {
2. latitude: 31.98, longitude: 118.766
3. };
4. let result: mapCommon.LatLngBounds = projection.getMapBounds(position, 10);
```

## LatLngBoundsUtils

支持设备PhonePC/2in1TabletWearable

LatLngBounds工具类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### contains

支持设备PhonePC/2in1TabletWearable

static contains(bounds: mapCommon.LatLngBounds, position: mapCommon.LatLng): boolean

判断LatLngBounds是否包含某位置坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | LatLngBounds对象。 |
| position | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 用于判断的位置坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | true：包含该位置点。  false：不包含该位置点。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. southwest: {
3. latitude: 31.98, longitude: 118.766
4. },
5. northeast: {
6. latitude: 32.08, longitude: 118.066
7. }
8. };
9. let result: boolean = map.LatLngBoundsUtils.contains(bounds, { latitude: 15, longitude: 15 });
```

### contains

支持设备PhonePC/2in1TabletWearable

static contains(src: mapCommon.LatLngBounds, target: mapCommon.LatLngBounds): boolean

判断LatLngBounds是否包含目标区域。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| src | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | LatLngBounds对象。 |
| target | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 目标区域。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | true：包含该区域。  false：不包含该区域。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let src: mapCommon.LatLngBounds = {
2. southwest: {
3. latitude: 31.98, longitude: 118
4. },
5. northeast: {
6. latitude: 31.08, longitude: 119
7. }
8. };
9. let target: mapCommon.LatLngBounds = {
10. southwest: {
11. latitude: 33, longitude: 120
12. },
13. northeast: {
14. latitude: 34, longitude: 121
15. }
16. };

18. let result: boolean = map.LatLngBoundsUtils.contains(src, target);
```

### getCenter

支持设备PhonePC/2in1TabletWearable

static getCenter(bounds: mapCommon.LatLngBounds): mapCommon.LatLng

获取LatLngBounds的中心经纬度坐标。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | LatLngBounds对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 中心经纬度坐标。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. southwest: {
3. latitude: 31, longitude: 118
4. },
5. northeast: {
6. latitude: 33, longitude: 119
7. }
8. };
9. let center: mapCommon.LatLng = map.LatLngBoundsUtils.getCenter(bounds);
```

### include

支持设备PhonePC/2in1TabletWearable

static include(position: mapCommon.LatLng, bounds?: mapCommon.LatLngBounds): mapCommon.LatLngBounds

获取一个包含指定位置的LatLngBounds对象。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| position | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 位置坐标。 |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 否 | LatLngBounds对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 包含指定位置的LatLngBounds对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let resultBounds: mapCommon.LatLngBounds = map.LatLngBoundsUtils.include({ latitude: 31, longitude: 118 }
);
```

## Animation

支持设备PhonePC/2in1TabletWearable

动画抽象类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation = new map.RotateAnimation(0, 270);
2. // 动画执行时间
3. animation.setDuration(2000);

5. // 动画结束状态
6. animation.setFillMode(map.AnimationFillMode.BACKWARDS);

8. // 动画重复模式
9. animation.setRepeatMode(map.AnimationRepeatMode.REVERSE);

11. // 动画重复次数
12. animation.setRepeatCount(100);

14. // 根据开发需要设置动画监听
15. let callbackStart = () => {
16. console.info("animationStart", `callback`);
17. };
18. let callbackEnd = () => {
19. console.info("animationEnd", `callback`);
20. };
21. animation.on("animationStart", callbackStart);
22. animation.on("animationEnd", callbackEnd);
```

### setDuration

支持设备PhonePC/2in1TabletWearable

setDuration(duration: number): void

设置动画持续时间。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| duration | number | 是 | 动画持续时间，单位：ms，默认值为250，取值范围：大于等于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.setDuration(3000);
```

### setFillMode

支持设备PhonePC/2in1TabletWearable

setFillMode(fillMode: AnimationFillMode): void

设置动画执行完成后的状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fillMode | [AnimationFillMode](map-map.md#section73559613164) | 是 | 动画执行完成后的状态，默认值为[AnimationFillMode](map-map.md#section73559613164).FORWARDS。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.setFillMode(map.AnimationFillMode.BACKWARDS);
```

### setInterpolator

支持设备PhonePC/2in1TabletWearable

setInterpolator(curve: Curves.Curve): void

设置动画插值器。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| curve | [Curves.Curve](js-apis-curve.md#curve) | 是 | 动画插值器，默认值为[Curve](js-apis-curve.md#curve).Linear。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.setInterpolator(Curve.Linear);
```

### setRepeatCount

支持设备PhonePC/2in1TabletWearable

setRepeatCount(repeatCount: number): void

设置动画重复执行的次数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| repeatCount | number | 是 | 动画重复执行的次数，默认值为0。   - 正数：根据值重复执行 - 0：动画不重复执行 - -1：执行次数是无限 - 小于-1：使用默认值0 - 异常值按默认值处理 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.setRepeatCount(100);
```

### setRepeatMode

支持设备PhonePC/2in1TabletWearable

setRepeatMode(repeatMode: AnimationRepeatMode): void

设置重复执行的模式，默认从前往后执行。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| repeatMode | [AnimationRepeatMode](map-map.md#section01793223299) | 是 | 重复执行的模式，默认值为[AnimationRepeatMode](map-map.md#section01793223299).RESTART。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.setRepeatMode(map.AnimationRepeatMode.RESTART);
```

### on('start')

支持设备PhonePC/2in1TabletWearable

on(type: 'start', callback: Callback<void>): void

监听动画开始事件。使用callback异步回调。

建议使用[animation.on(type: 'animationStart')](map-map.md#section1282619121137)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'start'：动画开始事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.on("start", () => {
2. console.info(`start alphaAnimation`);
3. });
```

### off('start')

支持设备PhonePC/2in1TabletWearable

off(type: 'start', callback: Callback<void>): void

取消监听动画开始事件。使用callback异步回调。

建议使用[animation.off(type: 'animationStart')](map-map.md#section983316121834)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'start'：动画开始事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.off("start", () => {
2. console.info(`start alphaAnimation`);
3. });
```

### on('end')

支持设备PhonePC/2in1TabletWearable

on(type: 'end', callback: Callback<void>): void

监听动画结束事件。使用callback异步回调。

建议使用[animation.on(type: 'animationEnd')](map-map.md#section1184051219311)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'end'：动画结束事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.on("end", () => {
2. console.info(`end alphaAnimation`);
3. });
```

### off('end')

支持设备PhonePC/2in1TabletWearable

off(type: 'end', callback: Callback<void>): void

取消监听动画结束事件。使用callback异步回调。

建议使用[animation.off(type: 'animationEnd')](map-map.md#section984616121137)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'end'：动画结束事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. animation.off("end", () => {
2. console.info(`end alphaAnimation`);
3. });
```

### on('animationStart')

支持设备PhonePC/2in1TabletWearable

on(type: 'animationStart', callback: Callback<void>): void

监听动画开始事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'animationStart'：监听动画开始事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。监听动画开始事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("animationStart", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("animationStart", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("animationStart", `callback3`);
9. };
10. animation.on("animationStart", callback1);
11. animation.on("animationStart", callback2);
12. animation.on("animationStart", callback3);
```

### off('animationStart')

支持设备PhonePC/2in1TabletWearable

off(type: 'animationStart', callback?: Callback<void>): void

取消监听动画开始事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'animationStart'：监听动画开始事件。 |
| callback | Callback<void> | 否 | 回调函数。无返回结果的回调函数。取消监听动画开始事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("animationStart", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("animationStart", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("animationStart", `callback3`);
9. };
10. animation.on("animationStart", callback1);
11. animation.on("animationStart", callback2);
12. animation.on("animationStart", callback3);

14. // 只取消callback1对象的事件响应，当animationStart事件发生时，callback2和callback3会正常被调用
15. animation.off('animationStart', callback1);
16. // 取消全部animationStart事件响应
17. animation.off('animationStart');
```

### on('animationEnd')

支持设备PhonePC/2in1TabletWearable

on(type: 'animationEnd', callback: Callback<void>): void

监听动画结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'animationEnd'：动画结束事件。 |
| callback | Callback<void> | 是 | 回调函数。无返回结果的回调函数。监听动画结束事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("animationEnd", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("animationEnd", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("animationEnd", `callback3`);
9. };
10. animation.on("animationEnd", callback1);
11. animation.on("animationEnd", callback2);
12. animation.on("animationEnd", callback3);
```

### off('animationEnd')

支持设备PhonePC/2in1TabletWearable

off(type: 'animationEnd', callback?: Callback<void>): void

取消监听动画结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'animationEnd'：监听动画结束事件。 |
| callback | Callback<void> | 否 | 回调函数。无返回结果的回调函数。取消监听动画结束事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("animationEnd", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("animationEnd", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("animationEnd", `callback3`);
9. };
10. animation.on("animationEnd", callback1);
11. animation.on("animationEnd", callback2);
12. animation.on("animationEnd", callback3);

14. // 只取消callback1对象的事件响应，当animationEnd事件发生时，callback2和callback3会正常被调用
15. animation.off('animationEnd', callback1);
16. // 取消全部animationEnd事件响应
17. animation.off('animationEnd');
```

## AlphaAnimation

支持设备PhonePC/2in1TabletWearable

控制透明度的动画类，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(fromAlpha: number, toAlpha: number)

构造器，构造控制透明度的动画实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromAlpha | number | 是 | 起始透明度。透明度范围为[0, 1]，1为不透明，0为完全透明。 |
| toAlpha | number | 是 | 目标透明度。透明度范围为[0, 1]，1为不透明，0为完全透明。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
```

## RotateAnimation

支持设备PhonePC/2in1TabletWearable

控制旋转的动画类，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(fromDegree: number, toDegree: number)

构造器，构造控制旋转的动画实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromDegree | number | 是 | 起始角度。角度的范围为[0, 360]。 |
| toDegree | number | 是 | 目标角度。角度的范围为[0, 360]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.RotateAnimation = new map.RotateAnimation(15, 150);
```

## ScaleAnimation

支持设备PhonePC/2in1TabletWearable

控制缩放的动画类，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(fromX: number, toX: number, fromY: number, toY: number)

构造器，构造控制缩放的动画实例。

说明

0表示缩小消失。

1表示不缩放。

小于1的值表示缩小。

大于1的值表示放大。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromX | number | 是 | 指动画开始时应用的水平缩放倍数。 |
| toX | number | 是 | 指动画结束时应用的水平缩放倍数。 |
| fromY | number | 是 | 指动画开始时应用的垂直缩放倍数。 |
| toY | number | 是 | 指动画结束时应用的垂直缩放倍数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.ScaleAnimation = new map.ScaleAnimation(1, 3, 1, 3);
```

## TranslateAnimation

支持设备PhonePC/2in1TabletWearable

控制移动的动画类，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(target: mapCommon.LatLng)

构造器，构造控制移动的动画实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| target | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 需要移动的目标位置，位置类型为经纬度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = { latitude: 31, longitude: 118 };
2. let animation: map.TranslateAnimation = new map.TranslateAnimation(target);
```

## FontSizeAnimation

支持设备PhonePC/2in1TabletWearable

控制字体大小的动画类，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(fromSize: number, toSize: number)

构造器，构造控制字体大小的动画实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromSize | number | 是 | 起始的字体大小。取值范围：[0，100]，单位：px。 |
| toSize | number | 是 | 目标的字体大小。取值范围：[0，100]，单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation: map.FontSizeAnimation = new map.FontSizeAnimation(5, 25);
```

## PlayImageAnimation

支持设备PhonePC/2in1TabletWearable

控制多张图片的帧动画，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';

3. let images: Array<ResourceStr | image.PixelMap> = [
4. 'test1.png',
5. 'test2.png',
6. 'test3.png',
7. 'test4.png'
8. ];
9. let playImageAnimation: map.PlayImageAnimation = new map.PlayImageAnimation();
10. await playImageAnimation.addImages(images);
```

### addImages

支持设备PhonePC/2in1TabletWearable

addImages(images: Array<ResourceStr | image.PixelMap>): Promise<void>

添加动画的图片资源。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| images | Array<[ResourceStr](ts-types.md#resourcestr) | [image.PixelMap](arkts-apis-image-pixelmap.md)> | 是 | 动画的图片资源。  说明  - 建议图片大小相同。 - 图片数量不超过200张。 - 持续时间需要大于33毫秒。如果不是，它将被更改为33。 - string类型入参，图片存放在resources/rawfile。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';

3. let images: Array<ResourceStr | image.PixelMap> = [
4. 'test1.png',
5. 'test2.png',
6. 'test3.png',
7. 'test4.png'
8. ];
9. await playImageAnimation.addImages(images);
```

## AnimationSet

支持设备PhonePC/2in1TabletWearable

动画类的集合，继承[Animation](map-map.md#section12142182165518)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### constructor

支持设备PhonePC/2in1TabletWearable

constructor(shareInterpolator: boolean)

构造器，构造动画类的集合实例。

说明

动画类集合继承[Animation](map-map.md#section12142182165518)方法，仅shareInterpolator为true时共享插值器，其他属性不共享，不支持设置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| shareInterpolator | boolean | 是 | 定义是否共享插值器。   - true：共享 - false：不共享 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation1: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. let animation2: map.RotateAnimation = new map.RotateAnimation(15, 150);
3. let animation3: map.ScaleAnimation = new map.ScaleAnimation(1, 3, 1, 3);
4. let animation = new map.AnimationSet(true);
5. animation.setInterpolator(Curve.Linear);
6. animation.addAnimation(animation1);
7. animation.addAnimation(animation2);
8. animation.addAnimation(animation3);
9. animation.clearAnimation();
```

### addAnimation

支持设备PhonePC/2in1TabletWearable

addAnimation(animation: Animation): void

动画类集合增加动画。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| animation | [Animation](map-map.md#section12142182165518) | 是 | 动画类集合增加动画。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation1: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. let animation2: map.RotateAnimation = new map.RotateAnimation(15, 150);
3. let animation3: map.ScaleAnimation = new map.ScaleAnimation(1, 3, 1, 3);
4. let animation = new map.AnimationSet(true);
5. animation.addAnimation(animation1);
6. animation.addAnimation(animation2);
7. animation.addAnimation(animation3);
```

### clearAnimation

支持设备PhonePC/2in1TabletWearable

clearAnimation(): void

清空动画类集合。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let animation1: map.AlphaAnimation = new map.AlphaAnimation(0.2, 1);
2. let animation2: map.RotateAnimation = new map.RotateAnimation(15, 150);
3. let animation3: map.ScaleAnimation = new map.ScaleAnimation(1, 3, 1, 3);
4. let animation = new map.AnimationSet(true);
5. animation.addAnimation(animation1);
6. animation.addAnimation(animation2);
7. animation.addAnimation(animation3);
8. animation.clearAnimation();
```

## ClusterOverlay

支持设备PhonePC/2in1TabletWearable

聚合图层类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clusterItem1: mapCommon.ClusterItem = {
2. position: {
3. latitude: 31.984,
4. longitude: 118.766
5. }
6. };
7. let clusterItem2: mapCommon.ClusterItem = {
8. position: {
9. latitude: 31.974,
10. longitude:118.75
11. }
12. };
13. let array: Array<mapCommon.ClusterItem> = [
14. clusterItem1,
15. clusterItem2
16. ];
17. let clusterOverlayParams: mapCommon.ClusterOverlayParams = { distance: 40, clusterItems: array };
18. let clusterOverlay: map.ClusterOverlay = await this.mapController.addClusterOverlay(clusterOverlayParams);
```

### on('clusterClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'clusterClick', callback: Callback<Array<mapCommon.ClusterItem>>): void

监听cluster的点击事件。使用callback异步回调。

建议使用[ClusterOverlay.on(type: 'click')](map-map.md#section8306133712135)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'clusterClick'：聚合图层的聚合点点击监听事件。 |
| callback | Callback<Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>> | 是 | 回调函数，返回Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. clusterOverlay.on("clusterClick", (clusterItems) => {
2. console.info(`callback: ${clusterItems.length}`);
3. });
```

### off('clusterClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'clusterClick', callback?: Callback<void>): void

取消监听cluster的点击事件。使用callback异步回调。

建议使用[ClusterOverlay.off(type: 'click')](map-map.md#section13314133751318)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'clusterClick'：聚合图层的聚合点点击监听事件。 |
| callback | Callback<void> | 否 | 回调函数。无返回结果的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. clusterOverlay.off("clusterClick", () => {
2. console.info("callback off");
3. });
```

### on('click')

支持设备PhonePC/2in1TabletWearable

on(type: 'click', callback: Callback<Array<mapCommon.ClusterItem>>): void

监听聚合图层的聚合点点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'click'：监听聚合图层的聚合点点击事件。 |
| callback | Callback<Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>> | 是 | 回调函数，返回Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>，监听聚合图层的聚合点点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (clusterItem: Array<mapCommon.ClusterItem>) => {
2. console.info("click", `callback1 clusterItem length: ${clusterItem.length}`);
3. };
4. let callback2 = (clusterItem: Array<mapCommon.ClusterItem>) => {
5. console.info("click", `callback2 clusterItem length: ${clusterItem.length}`);
6. };
7. let callback3 = (clusterItem: Array<mapCommon.ClusterItem>) => {
8. console.info("click", `callback3 clusterItem length: ${clusterItem.length}`);
9. };
10. clusterOverlay.on("click", callback1);
11. clusterOverlay.on("click", callback2);
12. clusterOverlay.on("click", callback3);
```

### off('click')

支持设备PhonePC/2in1TabletWearable

off(type: 'click', callback?: Callback<Array<mapCommon.ClusterItem>>): void

取消监听聚合图层的聚合点点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'click'：监听聚合图层的聚合点点击事件。 |
| callback | Callback<Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>> | 否 | 回调函数，返回Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)>，取消监听聚合图层的聚合点点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (clusterItem: Array<mapCommon.ClusterItem>) => {
2. console.info("click", `callback1 clusterItem`);
3. };
4. let callback2 = (clusterItem: Array<mapCommon.ClusterItem>) => {
5. console.info("click", `callback2 clusterItem`);
6. };
7. let callback3 = (clusterItem: Array<mapCommon.ClusterItem>) => {
8. console.info("click", `callback3 clusterItem`);
9. };
10. clusterOverlay.on("click", callback1);
11. clusterOverlay.on("click", callback2);
12. clusterOverlay.on("click", callback3);

14. // 只取消callback1对象的事件响应，当click事件发生时，callback2和callback3会正常被调用
15. clusterOverlay.off('click', callback1);
16. // 取消全部click事件响应
17. clusterOverlay.off('click');
```

### on('markerClusterClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerClusterClick', callback: Callback<MarkerClusterInfo>): void

监听聚合图层的标记点击事件。使用callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClusterClick'：聚合图层的标记点击监听事件。 |
| callback | Callback<[MarkerClusterInfo](map-map.md#section158783613719)> | 是 | 回调函数，返回Callback<[MarkerClusterInfo](map-map.md#section158783613719)>，监听聚合图层的标记点击事件。  MarkerClusterInfo包括：   - marker：聚合图层的标记。 - clusterItems：聚合节点数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (markerClusterInfo: map.MarkerClusterInfo) => {
2. console.info("markerClusterClick", `callback1 markerClusterInfo`);
3. };
4. let callback2 = (markerClusterInfo: map.MarkerClusterInfo) => {
5. console.info("markerClusterClick", `callback2 markerClusterInfo`);
6. };
7. let callback3 = (markerClusterInfo: map.MarkerClusterInfo) => {
8. console.info("markerClusterClick", `callback3 markerClusterInfo`);
9. };
10. clusterOverlay.on("markerClusterClick", callback1);
11. clusterOverlay.on("markerClusterClick", callback2);
12. clusterOverlay.on("markerClusterClick", callback3);
```

### off('markerClusterClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerClusterClick', callback?: Callback<MarkerClusterInfo>): void

取消监听聚合图层的标记点击事件。使用callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClusterClick'：聚合图层的标记点击监听事件。 |
| callback | Callback<[MarkerClusterInfo](map-map.md#section158783613719)> | 否 | 回调函数，返回Callback<[MarkerClusterInfo](map-map.md#section158783613719)>，取消监听聚合图层的标记点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。   MarkerClusterInfo包括：   - marker：聚合图层的标记。 - clusterItems：聚合节点数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (markerClusterInfo: map.MarkerClusterInfo) => {
2. console.info("markerClusterClick", `callback1 markerClusterInfo`);
3. };
4. let callback2 = (markerClusterInfo: map.MarkerClusterInfo) => {
5. console.info("markerClusterClick", `callback2 markerClusterInfo`);
6. };
7. let callback3 = (markerClusterInfo: map.MarkerClusterInfo) => {
8. console.info("markerClusterClick", `callback3 markerClusterInfo`);
9. };
10. clusterOverlay.on("markerClusterClick", callback1);
11. clusterOverlay.on("markerClusterClick", callback2);
12. clusterOverlay.on("markerClusterClick", callback3);
13. // 只取消callback1对象的事件响应，当markerClusterClick事件发生时，callback2和callback3会正常被调用
14. clusterOverlay.off('markerClusterClick', callback1);
15. // 取消全部markerClusterClick事件响应
16. clusterOverlay.off('markerClusterClick');
```

### addItem

支持设备PhonePC/2in1TabletWearable

addItem(item: mapCommon.ClusterItem): Promise<void>

新增聚合节点。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| item | mapCommon.[ClusterItem](map-common.md#section9436522104316) | 是 | 待聚合节点。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clusterItem: mapCommon.ClusterItem = {
2. position: {
3. latitude: 31.98,
4. longitude: 118.766
5. }
6. };
7. await clusterOverlay.addItem(clusterItem);
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): Promise<void>

移除聚合图层。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. await clusterOverlay.remove();
```

## ImageOverlay

支持设备PhonePC/2in1TabletWearable

图片覆盖物。继承[BaseOverlay](map-map.md#section42531144181215)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let imageOverlayParams: mapCommon.ImageOverlayParams = {
2. bounds: {
3. southwest: { latitude: 32, longitude: 118 },
4. northeast: { latitude: 32.4, longitude: 118.4 }
5. },
6. // 图标需存放在resources/rawfile目录下
7. image: 'icon.png',
8. transparency: 0.3,
9. zIndex: 101,
10. anchorU: 0.5,
11. anchorV: 0.5,
12. clickable: true,
13. visible: true,
14. bearing: 0
15. };
16. let imageOverlay = await this.mapController?.addImageOverlay(imageOverlayParams);
17. imageOverlay.setBearing(180);
18. let bearing: number = imageOverlay.getBearing();
```

### getBearing

支持设备PhonePC/2in1TabletWearable

getBearing(): number

获取覆盖物的旋转角度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回覆盖物的旋转角度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bearing: number = imageOverlay.getBearing();
```

### getBounds

支持设备PhonePC/2in1TabletWearable

getBounds(): mapCommon.LatLngBounds

获取覆盖物的矩形区域。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 获取覆盖物的矩形区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = imageOverlay.getBounds();
```

### getHeight

支持设备PhonePC/2in1TabletWearable

getHeight(): number

获取覆盖物的高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的高度，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let height: number = imageOverlay.getHeight();
```

### getWidth

支持设备PhonePC/2in1TabletWearable

getWidth(): number

获取覆盖物的宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的宽度，单位：米。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width: number = imageOverlay.getWidth();
```

### getPosition

支持设备PhonePC/2in1TabletWearable

getPosition(): mapCommon.LatLng

获取覆盖物的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 覆盖物的位置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = imageOverlay.getPosition();
```

### getTransparency

支持设备PhonePC/2in1TabletWearable

getTransparency(): number

获取覆盖物的透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 覆盖物的透明度。取值范围：[0, 1]。0表示不透明，1表示全透明。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let transparency: number = imageOverlay.getTransparency();
```

### isClickable

支持设备PhonePC/2in1TabletWearable

isClickable(): boolean

获取是否可点击。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否可点击。   - true：可点击 - false：不可点击 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let click: boolean = imageOverlay.isClickable();
```

### setBearing

支持设备PhonePC/2in1TabletWearable

setBearing(bearing: number): void

设置覆盖物的旋转角度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bearing | number | 是 | 覆盖物的旋转角度。  以正北方向为0度、顺时针方向为正的角度，默认值为0，取值范围：[0, 360)。超出取值范围的值会换算成取值范围内的值，比如361会被换算成1，-1换算为359。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. imageOverlay.setBearing(180);
```

### setClickable

支持设备PhonePC/2in1TabletWearable

setClickable(clickable: boolean): void

设置是否开启可点击开关。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| clickable | boolean | 是 | 是否开启可点击开关。   - true：开启 - false：不开启 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. imageOverlay.setClickable(false);
```

### setDimensions

支持设备PhonePC/2in1TabletWearable

setDimensions(width: number, height?: number): void

设置覆盖物的宽度和高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| width | number | 是 | 宽度。width为正整数，单位：米。 |
| height | number | 否 | 高度。height为正整数，单位：米。若不设置高度，则以覆盖物图片默认宽高比例显示高度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. imageOverlay.setDimensions(100000, 100000);
```

### setImage

支持设备PhonePC/2in1TabletWearable

setImage(image: ResourceStr | image.PixelMap): Promise<void>

设置覆盖物的图像。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| image | [ResourceStr](ts-types.md#resourcestr) | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 覆盖物的图像。  图片格式支持jpg、jpeg、png、gif、webp、svg。  说明  [ResourceStr](ts-types.md#resourcestr)为Resource和string两种格式，其中string类型入参支持两种格式：   - 资源相对路径格式：图标存放在resources/rawfile，image参数传入rawfile文件夹下的相对路径。 - toDataURL格式（如data:image/png;base64,<图片的Base64字节编码值>）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 图标需存放在resources/rawfile目录下
2. await imageOverlay.setImage("icon.png");
```

### setBounds

支持设备PhonePC/2in1TabletWearable

setBounds(bounds: mapCommon.LatLngBounds): void

设置覆盖物的矩形区域。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 覆盖物的矩形区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. southwest: { longitude: 118, latitude: 31 },
3. northeast: { longitude: 119, latitude: 32 }
4. };
5. imageOverlay.setBounds(bounds);
```

### setPosition

支持设备PhonePC/2in1TabletWearable

setPosition(position: mapCommon.LatLng): void

设置覆盖物的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| position | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 覆盖物的位置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let position: mapCommon.LatLng = { longitude: 118, latitude: 31 };
2. imageOverlay.setPosition(position);
```

### setTransparency

支持设备PhonePC/2in1TabletWearable

setTransparency(transparency: number): void

设置覆盖物的透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| transparency | number | 是 | 覆盖物的透明度。取值范围：[0, 1]。0表示不透明，1表示全透明。异常值不生效。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. imageOverlay.setTransparency(0.1);
```

## BuildingOverlay

支持设备PhonePC/2in1TabletWearable

3D建筑。缩放地图到能看到建筑物时，才显示3D建筑效果。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let points: Array<mapCommon.LatLng> = [
2. {
3. latitude: 31.984794,
4. longitude: 118.765865
5. },
6. {
7. latitude: 31.98468,
8. longitude: 118.766076
9. },
10. {
11. latitude: 31.98472,
12. longitude: 118.766116
13. },
14. {
15. latitude: 31.98463,
16. longitude: 118.766292
17. },
18. {
19. latitude: 31.984586,
20. longitude: 118.766251
21. },
22. {
23. latitude: 31.984536,
24. longitude: 118.766344
25. },
26. {
27. latitude: 31.984633,
28. longitude: 118.766446
29. },
30. {
31. latitude: 31.9848,
32. longitude: 118.766285
33. },
34. {
35. latitude: 31.984925,
36. longitude: 118.766312
37. },
38. {
39. latitude: 31.985282,
40. longitude: 118.766661
41. },
42. {
43. latitude: 31.985438,
44. longitude: 118.766419
45. },
46. {
47. latitude: 31.985801,
48. longitude: 118.766755
49. },
50. {
51. latitude: 31.985856,
52. longitude: 118.766504
53. },
54. {
55. latitude: 31.985785,
56. longitude: 118.766434
57. },
58. {
59. latitude: 31.985821,
60. longitude: 118.766278
61. },
62. {
63. latitude: 31.985897,
64. longitude: 118.766311
65. },
66. {
67. latitude: 31.985944,
68. longitude: 118.766095
69. },
70. {
71. latitude: 31.985909,
72. longitude: 118.766069
73. },
74. {
75. latitude: 31.985794,
76. longitude: 118.765989
77. },
78. {
79. latitude: 31.9857,
80. longitude: 118.766029
81. },
82. {
83. latitude: 31.985658,
84. longitude: 118.766164
85. },
86. {
87. latitude: 31.985647,
88. longitude: 118.766271
89. },
90. {
91. latitude: 31.985574,
92. longitude: 118.766297
93. },
94. {
95. latitude: 31.985458,
96. longitude: 118.766285
97. },
98. {
99. latitude: 31.985271,
100. longitude: 118.766002
101. },
102. {
103. latitude: 31.985219,
104. longitude: 118.766002
105. },
106. {
107. latitude: 31.985135,
108. longitude: 118.766029
109. },
110. {
111. latitude: 31.985093,
112. longitude: 118.766083
113. },
114. {
115. latitude: 31.985019,
116. longitude: 118.766109
117. },
118. {
119. latitude: 31.984978,
120. longitude: 118.766083
121. },
122. {
123. latitude: 31.984794,
124. longitude: 118.765865
125. }
126. ];
127. points.reverse();
128. // 3D建筑参数
129. let buildingOverlayOptions: mapCommon.BuildingOverlayParams =
130. {
131. // 3D建筑的范围参数（点为顺时针绘制）
132. points: points,
133. // 3D建筑的高度
134. totalHeight: 51,
135. // 3D建筑的选中楼层高度
136. floorBottomHeight: 33,
137. // 3D建筑的顶部颜色
138. topFaceColor: 0xffa4b8f7,
139. // 3D建筑的侧面颜色
140. sideFaceColor: 0x44a4b8f7,
141. // 3D建筑的选中楼层颜色
142. floorColor: 0xff000000,
143. // 3D建筑的展示层级
144. showLevel: 14,
145. // 3D建筑选中楼层从底部升起的动画时长
146. animationDuration: 5000,
147. // 3D建筑侧面的纹理
148. sideTexture: { image: $r("app.media.side_tex"), height: 3, width: 3 },
149. // 3D建筑选中楼层的纹理
150. floorTexture: { image: $r("app.media.floor_tex"), height: 3, width: 3 }
151. }
152. let buildingOverlay: map.BuildingOverlay= await this.mapController?.addBuildingOverlay(buildingOverlayOptions);
```

### getId

支持设备PhonePC/2in1TabletWearable

getId(): string

返回3D建筑的ID。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回3D建筑的ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let id: String = buildingOverlay.getId();
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): void

移除3D建筑。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. buildingOverlay.remove();
```

### setSideVisible

支持设备PhonePC/2in1TabletWearable

setSideVisible(visible: boolean): void

设置是否显示3D建筑的侧面和顶部。如果不需要显示3D建筑请同时将[setSideVisible](map-map.md#section162717125719)和[setFloorVisible](map-map.md#section164221712205712)设置为false。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 是否显示3D建筑的侧面和顶部。   - true：显示 - false：不显示 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. buildingOverlay.setSideVisible(true);
```

### setFloorVisible

支持设备PhonePC/2in1TabletWearable

setFloorVisible(visible: boolean): void

设置是否显示选中的楼层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 是否显示建筑的所选楼层。   - true：显示 - false：不显示 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. buildingOverlay.setFloorVisible(true);
```

### setFloorBottomHeight

支持设备PhonePC/2in1TabletWearable

setFloorBottomHeight(height: number): void

设置所选楼层底部到地面的高度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| height | number | 是 | 所选楼层底部到地面的高度，单位：米，取值范围：大于等于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. buildingOverlay.setFloorBottomHeight(80);
```

## TraceOverlay

支持设备PhonePC/2in1TabletWearable

动态轨迹。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // marker1的参数
2. let markerOptions1: mapCommon.MarkerOptions = {
3. position: {
4. latitude: 31.99227173519985,
5. longitude: 118.7622219990476
6. },
7. // 图标需存放在resources/base/media目录下
8. icon: $r("app.media.track_setting_sport_map_marker_22"),
9. anchorU: 0.5,
10. anchorV: 1,
11. visible: true
12. };
13. // 新增marker1
14. let markerBoy1 = await this.mapController.addMarker(markerOptions1);
15. let boyImages1: map.PlayImageAnimation = new map.PlayImageAnimation();
16. boyImages1.setDuration(1000);
17. let resourceArray: Array<Resource> = new Array();
18. resourceArray.push($r("app.media.side_0"));
19. resourceArray.push($r("app.media.side_1"));
20. resourceArray.push($r("app.media.side_2"));
21. resourceArray.push($r("app.media.side_3"));
22. resourceArray.push($r("app.media.side_4"));
23. resourceArray.push($r("app.media.side_5"));
24. resourceArray.push($r("app.media.side_6"));
25. resourceArray.push($r("app.media.side_7"));
26. resourceArray.push($r("app.media.side_8"));
27. resourceArray.push($r("app.media.side_9"));
28. resourceArray.push($r("app.media.side_10"));
29. resourceArray.push($r("app.media.side_11"));
30. resourceArray.push($r("app.media.side_12"));
31. resourceArray.push($r("app.media.side_13"));
32. resourceArray.push($r("app.media.side_14"));
33. resourceArray.push($r("app.media.side_15"));
34. resourceArray.push($r("app.media.side_16"));
35. resourceArray.push($r("app.media.side_17"));
36. resourceArray.push($r("app.media.side_18"));
37. resourceArray.push($r("app.media.side_19"));
38. resourceArray.push($r("app.media.side_20"));
39. await boyImages1.addImages(resourceArray);
40. boyImages1.setRepeatCount(-1);

42. // marker1添加动画
43. markerBoy1.setAnimation(boyImages1);
44. markerBoy1.startAnimation();

46. // marker2的参数
47. let markerOptions2: mapCommon.MarkerOptions = {
48. position: {
49. latitude: 31.99227173519985,
50. longitude: 118.7622219990476
51. },
52. // 图标需存放在resources/base/media目录下
53. icon: $r("app.media.track_setting_sport_map_marker_22"),
54. anchorU: 0.5,
55. anchorV: 1,
56. visible: false
57. };
58. // 新增marker2
59. let markerBoy2 = await this.mapController.addMarker(markerOptions2);
60. let boyImages2: map.PlayImageAnimation = new map.PlayImageAnimation();
61. boyImages2.setDuration(1000);
62. let resourceArray2: Array<Resource> = new Array();
63. resourceArray2.push($r("app.media.behavior_front_cycling_boy_000"));
64. resourceArray2.push($r("app.media.behavior_front_cycling_boy_001"));
65. resourceArray2.push($r("app.media.behavior_front_cycling_boy_002"));
66. resourceArray2.push($r("app.media.behavior_front_cycling_boy_003"));
67. resourceArray2.push($r("app.media.behavior_front_cycling_boy_004"));
68. resourceArray2.push($r("app.media.behavior_front_cycling_boy_005"));
69. resourceArray2.push($r("app.media.behavior_front_cycling_boy_006"));
70. resourceArray2.push($r("app.media.behavior_front_cycling_boy_007"));
71. resourceArray2.push($r("app.media.behavior_front_cycling_boy_008"));
72. resourceArray2.push($r("app.media.behavior_front_cycling_boy_009"));
73. resourceArray2.push($r("app.media.behavior_front_cycling_boy_010"));
74. resourceArray2.push($r("app.media.behavior_front_cycling_boy_011"));
75. resourceArray2.push($r("app.media.behavior_front_cycling_boy_012"));
76. resourceArray2.push($r("app.media.behavior_front_cycling_boy_013"));
77. resourceArray2.push($r("app.media.behavior_front_cycling_boy_014"));
78. resourceArray2.push($r("app.media.behavior_front_cycling_boy_015"));
79. resourceArray2.push($r("app.media.behavior_front_cycling_boy_016"));
80. resourceArray2.push($r("app.media.behavior_front_cycling_boy_017"));
81. resourceArray2.push($r("app.media.behavior_front_cycling_boy_018"));
82. await boyImages2.addImages(resourceArray2);
83. boyImages2.setRepeatCount(-1);
84. // marker2添加动画
85. markerBoy2.setAnimation(boyImages2);
86. markerBoy2.startAnimation();

88. let points: Array<mapCommon.LatLng> = new Array();
89. points.push({ latitude: 31.99685233070878, longitude: 118.75846023442728 });
90. points.push({ latitude: 31.99671325810786, longitude: 118.75846738985165 });
91. points.push({ latitude: 31.99659191076709, longitude: 118.7585347621686 });
92. points.push({ latitude: 31.99648202537233, longitude: 118.7586266510386 });
93. points.push({ latitude: 31.99637707201552, longitude: 118.75872004590596 });
94. points.push({ latitude: 31.996278207010903, longitude: 118.75880449946251 });
95. points.push({ latitude: 31.996187481969695, longitude: 118.7588781960278 });
96. points.push({ latitude: 31.996092248919354, longitude: 118.75895330554488 });
97. points.push({ latitude: 31.995962740450565, longitude: 118.75904721407304 });
98. points.push({ latitude: 31.995792921394, longitude: 118.75916904998051 });
99. points.push({ latitude: 31.995601885713416, longitude: 118.7593235241019 });
100. points.push({ latitude: 31.995398221178277, longitude: 118.75949998588176 });
101. points.push({ latitude: 31.995185902197715, longitude: 118.7596871082939 });
102. points.push({ latitude: 31.994983473052656, longitude: 118.75987334062296 });
103. points.push({ latitude: 31.99482433699269, longitude: 118.76002095184032 });
104. points.push({ latitude: 31.994709073721708, longitude: 118.76012902920532 });
105. points.push({ latitude: 31.99460732100702, longitude: 118.76023892576234 });
106. points.push({ latitude: 31.99449284962087, longitude: 118.7603694232856 });
107. points.push({ latitude: 31.99435358179254, longitude: 118.76053622438056 });
108. points.push({ latitude: 31.99420771148339, longitude: 118.76072790126692 });
109. points.push({ latitude: 31.994075194901523, longitude: 118.7609100960977 });
110. points.push({ latitude: 31.993952686158877, longitude: 118.7610741329013 });
111. points.push({ latitude: 31.993840180644217, longitude: 118.7612193418965 });
112. points.push({ latitude: 31.993733787150244, longitude: 118.76135383115654 });
113. points.push({ latitude: 31.993617206525155, longitude: 118.76150529647698 });

115. // 动态轨迹的入参
116. let tranceOptions: mapCommon.TraceOverlayParams = {
117. // 轨迹点
118. points: points,
119. // 轨迹的动画时长
120. animationDuration: 5000,
121. // 相机是否跟随动画移动
122. isMapMoving: true,
123. // 轨迹的颜色
124. color: 0xAAFFAA00,
125. // 轨迹的宽度
126. width: 20,
127. // 轨迹的动画回调（回调轨迹点的index）
128. animationCallback: (pointIndex) => {
129. // 换成骑行
130. if (pointIndex === 10) {
131. markerBoy1.setVisible(false);
132. markerBoy2.setVisible(true);
133. }
134. }
135. };
136. let markers: Array<map.Marker> = new Array();
137. markers.push(markerBoy1, markerBoy2);
138. // 新增轨迹点动画
139. let traceOverlay: map.TraceOverlay = await this.mapController.addTraceOverlay(tranceOptions, markers);
```

### getId

支持设备PhonePC/2in1TabletWearable

getId(): string

返回动态轨迹的ID。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回动态轨迹的ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let id: string = traceOverlay.getId();
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): void

删除动态轨迹。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. traceOverlay.remove();
```

### pause

支持设备PhonePC/2in1TabletWearable

pause(): void

暂停动态轨迹回放。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. traceOverlay.pause();
```

### resume

支持设备PhonePC/2in1TabletWearable

resume(): void

恢复动态轨迹回放。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. traceOverlay.resume();
```

## MapArc

支持设备PhonePC/2in1TabletWearable

弧线。继承[BaseOverlay](map-map.md#section42531144181215)。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addArc](map-map.md#section123390488448)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 设置弧线参数
2. let mapArcParams: mapCommon.MapArcParams = {
3. // 弧线起点坐标
4. startPoint: {
5. latitude: 39.913138,
6. longitude: 116.415112
7. },
8. // 弧线终点坐标
9. endPoint: {
10. latitude: 28.239473,
11. longitude: 112.954094
12. },
13. // 弧线中心点坐标
14. centerPoint: {
15. latitude: 33.86970399048567,
16. longitude: 112.08633528544145
17. },
18. width: 10,
19. color: 0xffff0000,
20. visible: true,
21. zIndex: 100
22. };
23. // 添加弧线
24. let mapArc: map.MapArc = this.mapController.addArc(mapArcParams);
```

### getColor

支持设备PhonePC/2in1TabletWearable

getColor(): number

获取弧线的颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | ARGB格式颜色值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let color: number = mapArc.getColor();
```

### getWidth

支持设备PhonePC/2in1TabletWearable

getWidth(): number

获取弧线的宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 弧线的宽度。单位：px。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width: number = mapArc.getWidth();
```

### setColor

支持设备PhonePC/2in1TabletWearable

setColor(color: number): void

设置弧线的颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | number | 是 | ARGB格式颜色值。默认值为黑色（0xff000000） |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapArc.setColor(0xffff00ff);
```

### setWidth

支持设备PhonePC/2in1TabletWearable

setWidth(width: number): void

设置弧线的宽度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| width | number | 是 | 弧线的宽度，单位：px，取值范围：大于等于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapArc.setWidth(20);
```

## SpatialRelationUtil

支持设备PhonePC/2in1TabletWearable

点面关系计算工具类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

### isPointContainedInPolygon

支持设备PhonePC/2in1TabletWearable

static isPointContainedInPolygon(points: Array<mapCommon.LatLng>, point: mapCommon.LatLng): boolean

判断点是否在多边形区域内。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| points | Array<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 多边形区域坐标。 |
| point | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 需要判断的点坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 点是否在多边形区域内。   - true：在区域内 - false：不在区域内 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 调用该功能需要导入mapCommon模块
2. import { mapCommon } from '@kit.MapKit';

4. let points: Array<mapCommon.LatLng> = [
5. { latitude: 31.693478, longitude: 118.434595 },
6. { latitude: 31.693478, longitude: 118.534595 },
7. { latitude: 32.993478, longitude: 118.734595 },
8. { latitude: 32.993478, longitude: 118.934595 }
9. ];
10. let point: mapCommon.LatLng = { latitude: 31.984, longitude: 118.766 };
11. let result: boolean = map.SpatialRelationUtil.isPointContainedInPolygon(points, point);
```

## AnimateResult

支持设备PhonePC/2in1TabletWearable

动画结果类。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| isFinished | boolean | 否 | 是 | 动画是否结束。   - true：已结束 - false：未结束 |
| isCanceled | boolean | 否 | 是 | 动画是否取消。   - true：已取消 - false：未取消 |

## MarkerDelegate

支持设备PhonePC/2in1TabletWearable

标记代理。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| marker | [Marker](map-map.md#section166747193469) | 否 | 是 | 用于显示代理的标记。 |

## MapEventManager

支持设备PhonePC/2in1TabletWearable

地图监听事件管理器。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mapEventManager: map.MapEventManager = this.mapController.getEventManager();
```

### on('cameraChange')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraChange', callback: Callback<mapCommon.LatLng>): void

监听地图相机状态变化。支持传递多个callback异步回调。此回调不会在动画过程中触发，而是在动画结束时触发。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraChange'：监听地图相机状态变化事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，监听地图相机状态变化事件。该回调不会在动画过程中触发，而是在动画结束时触发。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("cameraChange", `callback1 position = ${position.longitude}`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("cameraChange", `callback2 position = ${position.longitude}`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("cameraChange", `callback3 position = ${position.longitude}`);
9. };
10. mapEventManager.on("cameraChange", callback1);
11. mapEventManager.on("cameraChange", callback2);
12. mapEventManager.on("cameraChange", callback3);
```

### off('cameraChange')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraChange', callback?: Callback<mapCommon.LatLng>): void

取消监听地图相机状态变化事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraChange'：监听地图相机状态变化事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 否 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，取消监听地图相机状态变化事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("cameraChange", `callback1 position`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("cameraChange", `callback2 position`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("cameraChange", `callback3 position`);
9. };
10. mapEventManager.on("cameraChange", callback1);
11. mapEventManager.on("cameraChange", callback2);
12. mapEventManager.on("cameraChange", callback3);
13. // 只取消callback1对象的事件响应，当cameraChange事件发生时，callback2和callback3会正常被调用
14. mapEventManager.off('cameraChange', callback1);
15. // 取消所有cameraChange事件响应
16. mapEventManager.off('cameraChange');
```

### on('cameraIdle')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraIdle', callback: Callback<void>): void

监听相机移动结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraIdle'：监听相机移动结束事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听相机移动结束事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraIdle", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraIdle", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraIdle", `callback3`);
9. };
10. mapEventManager.on("cameraIdle", callback1);
11. mapEventManager.on("cameraIdle", callback2);
12. mapEventManager.on("cameraIdle", callback3);
```

### off('cameraIdle')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraIdle', callback?: Callback<void>): void

取消监听相机移动结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraIdle'：监听相机移动结束事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听相机移动结束事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraIdle", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraIdle", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraIdle", `callback3`);
9. };
10. mapEventManager.on("cameraIdle", callback1);
11. mapEventManager.on("cameraIdle", callback2);
12. mapEventManager.on("cameraIdle", callback3);
13. // 只取消callback1对象的事件响应，当cameraIdle事件发生时，callback2和callback3会正常被调用
14. mapEventManager.off('cameraIdle', callback1);
15. // 取消全部cameraIdle事件响应
16. mapEventManager.off('cameraIdle');
```

### on('cameraMoveCancel')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMoveCancel', callback: Callback<void>): void

监听相机移动取消事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveCancel'：监听地图相机移动取消事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听地图相机移动取消事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraMoveCancel", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraMoveCancel", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraMoveCancel", `callback3`);
9. };
10. mapEventManager.on("cameraMoveCancel", callback1);
11. mapEventManager.on("cameraMoveCancel", callback2);
12. mapEventManager.on("cameraMoveCancel", callback3);
```

### off('cameraMoveCancel')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMoveCancel', callback?: Callback<void>): void

取消监听相机移动取消事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveCancel'：监听地图相机移动取消事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听地图相机移动取消事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraMoveCancel", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraMoveCancel", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraMoveCancel", `callback3`);
9. };
10. mapEventManager.on("cameraMoveCancel", callback1);
11. mapEventManager.on("cameraMoveCancel", callback2);
12. mapEventManager.on("cameraMoveCancel", callback3);
13. // 只取消callback1对象的事件响应，当cameraMoveCancel事件发生时，callback2和callback3会正常被调用
14. mapEventManager.off('cameraMoveCancel', callback1);
15. // 取消全部cameraMoveCancel事件响应
16. mapEventManager.off('cameraMoveCancel');
```

### on('cameraMove')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMove', callback: Callback<void>): void

监听相机移动事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMove'：监听相机移动事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听相机移动事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraMove", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraMove", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraMove", `callback3`);
9. };
10. mapEventManager.on("cameraMove", callback1);
11. mapEventManager.on("cameraMove", callback2);
12. mapEventManager.on("cameraMove", callback3);
```

### off('cameraMove')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMove', callback?: Callback<void>): void

取消监听相机移动事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMove'：监听相机移动事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听相机移动事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("cameraMove", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("cameraMove", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("cameraMove", `callback3`);
9. };
10. mapEventManager.on("cameraMove", callback1);
11. mapEventManager.on("cameraMove", callback2);
12. mapEventManager.on("cameraMove", callback3);
13. // 只取消callback1对象的事件响应，当cameraMove事件发生时，callback2和callback3会正常被调用
14. mapEventManager.off('cameraMove', callback1);
15. // 取消全部cameraMove事件响应
16. mapEventManager.off('cameraMove');
```

### on('cameraMoveStart')

支持设备PhonePC/2in1TabletWearable

on(type: 'cameraMoveStart', callback: Callback<number>): void

监听相机移动开始事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveStart'：监听相机移动开始事件。 |
| callback | Callback<number> | 是 | 回调函数，返回number，监听相机移动开始事件。  number表示相机改变的原因：   - 1：地图上的用户手势 - 2：用户交互产生的默认动画 - 3：开发人员启动的动画 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (reason: number) => {
2. console.info("cameraMoveStart", `callback1 reason = ${reason}`);
3. };
4. let callback2 = (reason: number) => {
5. console.info("cameraMoveStart", `callback2 reason = ${reason}`);
6. };
7. let callback3 = (reason: number) => {
8. console.info("cameraMoveStart", `callback3 reason = ${reason}`);
9. };
10. mapEventManager.on("cameraMoveStart", callback1);
11. mapEventManager.on("cameraMoveStart", callback2);
12. mapEventManager.on("cameraMoveStart", callback3);
```

### off('cameraMoveStart')

支持设备PhonePC/2in1TabletWearable

off(type: 'cameraMoveStart', callback?: Callback<number>): void

取消监听相机移动开始事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'cameraMoveStart'：监听相机移动开始事件。 |
| callback | Callback<number> | 否 | 回调函数，取消监听相机移动开始事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。   number表示相机改变的原因：   - 1：地图上的用户手势 - 2：用户交互产生的默认动画 - 3：开发人员启动的动画 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (reason: number) => {
2. console.info("cameraMoveStart", `callback1`);
3. };
4. let callback2 = (reason: number) => {
5. console.info("cameraMoveStart", `callback2`);
6. };
7. let callback3 = (reason: number) => {
8. console.info("cameraMoveStart", `callback3`);
9. };
10. mapEventManager.on("cameraMoveStart", callback1);
11. mapEventManager.on("cameraMoveStart", callback2);
12. mapEventManager.on("cameraMoveStart", callback3);

14. // 只取消callback1对象的事件响应，当cameraMoveStart事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('cameraMoveStart', callback1);
16. // 取消全部cameraMoveStart事件响应
17. mapEventManager.off('cameraMoveStart');
```

### on('mapClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapClick', callback: Callback<mapCommon.LatLng>): void

监听地图点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapClick'：监听地图点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，监听地图点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("mapClick", `callback1 position = ${position.longitude}`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("mapClick", `callback2 position = ${position.longitude}`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("mapClick", `callback3 position = ${position.longitude}`);
9. };
10. mapEventManager.on("mapClick", callback1);
11. mapEventManager.on("mapClick", callback2);
12. mapEventManager.on("mapClick", callback3);
```

### off('mapClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapClick', callback?: Callback<[mapCommon.LatLng](map-common.md#section20691173773810)>): void

取消监听地图点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapClick'：监听地图点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 否 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，取消监听地图点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("mapClick", `callback1 position`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("mapClick", `callback2 position`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("mapClick", `callback3 position`);
9. };
10. mapEventManager.on("mapClick", callback1);
11. mapEventManager.on("mapClick", callback2);
12. mapEventManager.on("mapClick", callback3);

14. // 只取消callback1对象的事件响应，当mapClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('mapClick', callback1);
16. // 取消全部mapClick事件响应
17. mapEventManager.off('mapClick');
```

### on('mapLoad')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapLoad', callback: Callback<void>): void

监听地图加载事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLoad'：监听地图加载事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听地图加载事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("mapLoad", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("mapLoad", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("mapLoad", `callback3`);
9. };
10. mapEventManager.on("mapLoad", callback1);
11. mapEventManager.on("mapLoad", callback2);
12. mapEventManager.on("mapLoad", callback3);
```

### off('mapLoad')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapLoad', callback?: Callback<void>): void

取消监听地图加载事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLoad'：监听地图加载事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听地图加载事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("mapLoad", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("mapLoad", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("mapLoad", `callback3`);
9. };
10. mapEventManager.on("mapLoad", callback1);
11. mapEventManager.on("mapLoad", callback2);
12. mapEventManager.on("mapLoad", callback3);

14. // 只取消callback1对象的事件响应，当mapLoad事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('mapLoad', callback1);
16. // 取消全部mapLoad事件响应
17. mapEventManager.off('mapLoad');
```

### on('mapLongClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'mapLongClick', callback: Callback<mapCommon.LatLng>): void

监听地图长按事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLongClick'：监听地图长按事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，监听地图长按事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("mapLongClick", `callback1 position = ${position.longitude}`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("mapLongClick", `callback2 position = ${position.longitude}`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("mapLongClick", `callback3 position = ${position.longitude}`);
9. };
10. mapEventManager.on("mapLongClick", callback1);
11. mapEventManager.on("mapLongClick", callback2);
12. mapEventManager.on("mapLongClick", callback3);
```

### off('mapLongClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'mapLongClick', callback?: Callback<mapCommon.LatLng>): void

取消监听地图长按事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'mapLongClick'：监听地图长按事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 否 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，取消监听地图长按事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("mapLongClick", `callback1 position`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("mapLongClick", `callback2 position`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("mapLongClick", `callback3 position`);
9. };
10. mapEventManager.on("mapLongClick", callback1);
11. mapEventManager.on("mapLongClick", callback2);
12. mapEventManager.on("mapLongClick", callback3);

14. // 只取消callback1对象的事件响应，当mapLongClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('mapLongClick', callback1);
16. // 取消全部mapLongClick事件响应
17. mapEventManager.off('mapLongClick');
```

### on('myLocationButtonClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'myLocationButtonClick', callback: Callback<void>): void

监听“我的位置”按钮点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationButtonClick'：监听“我的位置”按钮点击事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听“我的位置”按钮点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("myLocationButtonClick", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("myLocationButtonClick", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("myLocationButtonClick", `callback3`);
9. };
10. mapEventManager.on("myLocationButtonClick", callback1);
11. mapEventManager.on("myLocationButtonClick", callback2);
12. mapEventManager.on("myLocationButtonClick", callback3);
```

### off('myLocationButtonClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'myLocationButtonClick', callback?: Callback<void>): void

取消监听“我的位置”按钮点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationButtonClick'：监听“我的位置”按钮点击事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听“我的位置”按钮点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = () => {
2. console.info("myLocationButtonClick", `callback1`);
3. };
4. let callback2 = () => {
5. console.info("myLocationButtonClick", `callback2`);
6. };
7. let callback3 = () => {
8. console.info("myLocationButtonClick", `callback3`);
9. };
10. mapEventManager.on("myLocationButtonClick", callback1);
11. mapEventManager.on("myLocationButtonClick", callback2);
12. mapEventManager.on("myLocationButtonClick", callback3);

14. // 只取消callback1对象的事件响应，当myLocationButtonClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('myLocationButtonClick', callback1);
16. // 取消全部myLocationButtonClick事件响应
17. mapEventManager.off('myLocationButtonClick');
```

### on('myLocationClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'myLocationClick', callback: Callback<mapCommon.LatLng>): void

监听“我的位置”点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationClick'：监听“我的位置”点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 是 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，监听“我的位置”点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("myLocationClick", `callback1 position = ${position.longitude}`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("myLocationClick", `callback2 position = ${position.longitude}`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("myLocationClick", `callback3 position = ${position.longitude}`);
9. };
10. mapEventManager.on("myLocationClick", callback1);
11. mapEventManager.on("myLocationClick", callback2);
12. mapEventManager.on("myLocationClick", callback3);
```

### off('myLocationClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'myLocationClick', callback?: Callback<mapCommon.LatLng>): void

取消监听“我的位置”点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'myLocationClick'：监听“我的位置”点击事件。 |
| callback | Callback<[mapCommon.LatLng](map-common.md#section20691173773810)> | 否 | 回调函数，返回[mapCommon.LatLng](map-common.md#section20691173773810)，取消监听“我的位置”点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (position: mapCommon.LatLng) => {
2. console.info("myLocationClick", `callback1 position`);
3. };
4. let callback2 = (position: mapCommon.LatLng) => {
5. console.info("myLocationClick", `callback2 position`);
6. };
7. let callback3 = (position: mapCommon.LatLng) => {
8. console.info("myLocationClick", `callback3 position`);
9. };
10. mapEventManager.on("myLocationClick", callback1);
11. mapEventManager.on("myLocationClick", callback2);
12. mapEventManager.on("myLocationClick", callback3);

14. // 只取消callback1对象的事件响应，当myLocationClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('myLocationClick', callback1);
16. // 取消全部myLocationClick事件响应
17. mapEventManager.off('myLocationClick');
```

### on('poiClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'poiClick', callback: Callback<mapCommon.Poi>): void

监听POI点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'poiClick'：监听POI点击事件。 |
| callback | Callback<[mapCommon.Poi](map-common.md#section1155919456273)> | 是 | 回调函数，返回[mapCommon.Poi](map-common.md#section1155919456273)，监听POI点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (poi: mapCommon.Poi) => {
2. console.info("poiClick", `callback1 poi = ${poi.id}`);
3. };
4. let callback2 = (poi: mapCommon.Poi) => {
5. console.info("poiClick", `callback2 poi = ${poi.id}`);
6. };
7. let callback3 = (poi: mapCommon.Poi) => {
8. console.info("poiClick", `callback3 poi = ${poi.id}`);
9. };
10. mapEventManager.on("poiClick", callback1);
11. mapEventManager.on("poiClick", callback2);
12. mapEventManager.on("poiClick", callback3);
```

### off('poiClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'poiClick', callback?: Callback<mapCommon.Poi>): void

取消监听POI点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'poiClick'：监听POI点击事件。 |
| callback | Callback<[mapCommon.Poi](map-common.md#section1155919456273)> | 否 | 回调函数，返回[mapCommon.Poi](map-common.md#section1155919456273)，取消监听POI点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (poi: mapCommon.Poi) => {
2. console.info("poiClick", `callback1 poi`);
3. };
4. let callback2 = (poi: mapCommon.Poi) => {
5. console.info("poiClick", `callback2 poi`);
6. };
7. let callback3 = (poi: mapCommon.Poi) => {
8. console.info("poiClick", `callback3 poi`);
9. };
10. mapEventManager.on("poiClick", callback1);
11. mapEventManager.on("poiClick", callback2);
12. mapEventManager.on("poiClick", callback3);

14. // 只取消callback1对象的事件响应，当poiClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('poiClick', callback1);
16. // 取消全部poiClick事件响应
17. mapEventManager.off('poiClick');
```

### on('markerClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerClick', callback: Callback<Marker>): void

监听标记点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClick'：监听标记点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听标记点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerClick", `callback1 marker = ${marker.getId()}`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerClick", `callback2 marker = ${marker.getId()}`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerClick", `callback3 marker = ${marker.getId()}`);
9. };
10. mapEventManager.on("markerClick", callback1);
11. mapEventManager.on("markerClick", callback2);
12. mapEventManager.on("markerClick", callback3);
```

### off('markerClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerClick', callback?: Callback<Marker>): void

取消监听标记点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerClick'：监听标记点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听标记点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerClick", `callback1 marker`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerClick", `callback2 marker`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerClick", `callback3 marker`);
9. };
10. mapEventManager.on("markerClick", callback1);
11. mapEventManager.on("markerClick", callback2);
12. mapEventManager.on("markerClick", callback3);

14. // 只取消callback1对象的事件响应，当markerClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('markerClick', callback1);
16. // 取消全部markerClick事件响应
17. mapEventManager.off('markerClick');
```

### on('markerDragStart')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDragStart', callback: Callback<Marker>): void

监听标记开始拖拽事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragStart'：监听标记开始拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听标记开始拖拽事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDragStart", `callback1 marker = ${marker.getId()}`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDragStart", `callback2 marker = ${marker.getId()}`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDragStart", `callback3 marker = ${marker.getId()}`);
9. };
10. mapEventManager.on("markerDragStart", callback1);
11. mapEventManager.on("markerDragStart", callback2);
12. mapEventManager.on("markerDragStart", callback3);
```

### off('markerDragStart')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDragStart', callback?: Callback<Marker>): void

取消监听标记开始拖拽事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragStart'：监听标记开始拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听标记开始拖拽事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDragStart", `callback1 marker`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDragStart", `callback2 marker`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDragStart", `callback3 marker`);
9. };
10. mapEventManager.on("markerDragStart", callback1);
11. mapEventManager.on("markerDragStart", callback2);
12. mapEventManager.on("markerDragStart", callback3);

14. // 只取消callback1对象的事件响应，当markerDragStart事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('markerDragStart', callback1);
16. // 取消全部markerDragStart事件响应
17. mapEventManager.off('markerDragStart');
```

### on('markerDrag')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDrag', callback: Callback<Marker>): void

监听标记拖拽事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDrag'：监听标记拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听标记拖拽事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDrag", `callback1 marker = ${marker.getId()}`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDrag", `callback2 marker = ${marker.getId()}`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDrag", `callback3 marker = ${marker.getId()}`);
9. };
10. mapEventManager.on("markerDrag", callback1);
11. mapEventManager.on("markerDrag", callback2);
12. mapEventManager.on("markerDrag", callback3);
```

### off('markerDrag')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDrag', callback?: Callback<Marker>): void

取消监听标记拖拽事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDrag'：监听标记拖拽事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听标记拖拽事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDrag", `callback1 marker`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDrag", `callback2 marker`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDrag", `callback3 marker`);
9. };
10. mapEventManager.on("markerDrag", callback1);
11. mapEventManager.on("markerDrag", callback2);
12. mapEventManager.on("markerDrag", callback3);

14. // 只取消callback1对象的事件响应，当markerDrag事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('markerDrag', callback1);
16. // 取消全部markerDrag事件响应
17. mapEventManager.off('markerDrag');
```

### on('markerDragEnd')

支持设备PhonePC/2in1TabletWearable

on(type: 'markerDragEnd', callback: Callback<Marker>): void

监听标记拖拽结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragEnd'：监听标记拖拽结束事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听标记拖拽结束事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDragEnd", `callback1 marker = ${marker.getId()}`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDragEnd", `callback2 marker = ${marker.getId()}`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDragEnd", `callback3 marker = ${marker.getId()}`);
9. };
10. mapEventManager.on("markerDragEnd", callback1);
11. mapEventManager.on("markerDragEnd", callback2);
12. mapEventManager.on("markerDragEnd", callback3);
```

### off('markerDragEnd')

支持设备PhonePC/2in1TabletWearable

off(type: 'markerDragEnd', callback?: Callback<Marker>): void

取消监听标记拖动结束事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'markerDragEnd'：监听标记拖动结束事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听标记拖拽结束事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (marker: map.Marker) => {
2. console.info("markerDragEnd", `callback1 marker`);
3. };
4. let callback2 = (marker: map.Marker) => {
5. console.info("markerDragEnd", `callback2 marker`);
6. };
7. let callback3 = (marker: map.Marker) => {
8. console.info("markerDragEnd", `callback3 marker`);
9. };
10. mapEventManager.on("markerDragEnd", callback1);
11. mapEventManager.on("markerDragEnd", callback2);
12. mapEventManager.on("markerDragEnd", callback3);

14. // 只取消callback1对象的事件响应，当markerDragEnd事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('markerDragEnd', callback1);
16. // 取消全部markerDragEnd事件响应
17. mapEventManager.off('markerDragEnd');
```

### on('circleClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'circleClick', callback: Callback<MapCircle>): void

监听圆点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'circleClick'：监听圆点击事件。 |
| callback | Callback<[MapCircle](map-map.md#section46461317478)> | 是 | 回调函数，返回[MapCircle](map-map.md#section46461317478)，监听圆点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (circle: map.MapCircle) => {
2. console.info("circleClick", `callback1 circle = ${circle.getId()}`);
3. };
4. let callback2 = (circle: map.MapCircle) => {
5. console.info("circleClick", `callback2 circle = ${circle.getId()}`);
6. };
7. let callback3 = (circle: map.MapCircle) => {
8. console.info("circleClick", `callback3 circle = ${circle.getId()}`);
9. };
10. mapEventManager.on("circleClick", callback1);
11. mapEventManager.on("circleClick", callback2);
12. mapEventManager.on("circleClick", callback3);
```

### off('circleClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'circleClick', callback?: Callback<MapCircle>): void

取消监听圆点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'circleClick'：监听圆点击事件。 |
| callback | Callback<[MapCircle](map-map.md#section46461317478)> | 否 | 回调函数，返回[MapCircle](map-map.md#section46461317478)，取消监听圆点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (circle: map.MapCircle) => {
2. console.info("circleClick", `callback1 circle`);
3. };
4. let callback2 = (circle: map.MapCircle) => {
5. console.info("circleClick", `callback2 circle`);
6. };
7. let callback3 = (circle: map.MapCircle) => {
8. console.info("circleClick", `callback3 circle`);
9. };
10. mapEventManager.on("circleClick", callback1);
11. mapEventManager.on("circleClick", callback2);
12. mapEventManager.on("circleClick", callback3);

14. // 只取消callback1对象的事件响应，当circleClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('circleClick', callback1);
16. // 取消全部circleClick事件响应
17. mapEventManager.off('circleClick');
```

### on('polylineClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'polylineClick', callback: Callback<MapPolyline>): void

监听折线点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polylineClick'：监听折线点击事件。 |
| callback | Callback<[MapPolyline](map-map.md#section5201165010417)> | 是 | 回调函数，返回[MapPolyline](map-map.md#section5201165010417)，监听折线点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (polyline: map.MapPolyline) => {
2. console.info("polylineClick", `callback1 polyline = ${polyline.getId()}`);
3. };
4. let callback2 = (polyline: map.MapPolyline) => {
5. console.info("polylineClick", `callback2 polyline = ${polyline.getId()}`);
6. };
7. let callback3 = (polyline: map.MapPolyline) => {
8. console.info("polylineClick", `callback3 polyline = ${polyline.getId()}`);
9. };
10. mapEventManager.on("polylineClick", callback1);
11. mapEventManager.on("polylineClick", callback2);
12. mapEventManager.on("polylineClick", callback3);
```

### off('polylineClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'polylineClick', callback?: Callback<MapPolyline>): void

取消监听折线点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polylineClick'：监听折线点击事件。 |
| callback | Callback<[MapPolyline](map-map.md#section5201165010417)> | 否 | 回调函数，返回[MapPolyline](map-map.md#section5201165010417)，取消监听折线点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (polyline: map.MapPolyline) => {
2. console.info("polylineClick", `callback1 polyline`);
3. };
4. let callback2 = (polyline: map.MapPolyline) => {
5. console.info("polylineClick", `callback2 polyline`);
6. };
7. let callback3 = (polyline: map.MapPolyline) => {
8. console.info("polylineClick", `callback3 polyline`);
9. };
10. mapEventManager.on("polylineClick", callback1);
11. mapEventManager.on("polylineClick", callback2);
12. mapEventManager.on("polylineClick", callback3);

14. // 只取消callback1对象的事件响应，当polylineClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('polylineClick', callback1);
16. // 取消全部polylineClick事件响应
17. mapEventManager.off('polylineClick');
```

### on('polygonClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'polygonClick', callback: Callback<MapPolygon>): void

监听多边形点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polygonClick'：监听多边形点击事件。 |
| callback | Callback<[MapPolygon](map-map.md#section18835114674413)> | 是 | 回调函数，返回[MapPolygon](map-map.md#section18835114674413)，监听多边形点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (polygon: map.MapPolygon) => {
2. console.info("polygonClick", `callback1 polygon = ${polygon.getId()}`);
3. };
4. let callback2 = (polygon: map.MapPolygon) => {
5. console.info("polygonClick", `callback2 polygon = ${polygon.getId()}`);
6. };
7. let callback3 = (polygon: map.MapPolygon) => {
8. console.info("polygonClick", `callback3 polygon = ${polygon.getId()}`);
9. };
10. mapEventManager.on("polygonClick", callback1);
11. mapEventManager.on("polygonClick", callback2);
12. mapEventManager.on("polygonClick", callback3);
```

### off('polygonClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'polygonClick', callback?: Callback<MapPolygon>): void

取消监听多边形点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'polygonClick'：监听多边形点击事件。 |
| callback | Callback<[MapPolygon](map-map.md#section18835114674413)> | 否 | 回调函数，返回[MapPolygon](map-map.md#section18835114674413)，取消监听多边形点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (polygon: map.MapPolygon) => {
2. console.info("polygonClick", `callback1 polygon`);
3. };
4. let callback2 = (polygon: map.MapPolygon) => {
5. console.info("polygonClick", `callback2 polygon`);
6. };
7. let callback3 = (polygon: map.MapPolygon) => {
8. console.info("polygonClick", `callback3 polygon`);
9. };
10. mapEventManager.on("polygonClick", callback1);
11. mapEventManager.on("polygonClick", callback2);
12. mapEventManager.on("polygonClick", callback3);

14. // 只取消callback1对象的事件响应，当polygonClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('polygonClick', callback1);
16. // 取消全部polygonClick事件响应
17. mapEventManager.off('polygonClick');
```

### on('infoWindowClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'infoWindowClick', callback: Callback<Marker>): void

监听信息窗点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClick'：监听信息窗点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听信息窗点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (infoWindow: map.Marker) => {
2. console.info("infoWindowClick", `callback1 infoWindow = ${infoWindow.getId()}`);
3. };
4. let callback2 = (infoWindow: map.Marker) => {
5. console.info("infoWindowClick", `callback2 infoWindow = ${infoWindow.getId()}`);
6. };
7. let callback3 = (infoWindow: map.Marker) => {
8. console.info("infoWindowClick", `callback3 infoWindow = ${infoWindow.getId()}`);
9. };
10. mapEventManager.on("infoWindowClick", callback1);
11. mapEventManager.on("infoWindowClick", callback2);
12. mapEventManager.on("infoWindowClick", callback3);
```

### off('infoWindowClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'infoWindowClick', callback?: Callback<[Marker](map-map.md#section166747193469)>): void

取消监听信息窗点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClick'：监听信息窗点击事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听信息窗点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (infoWindow: map.Marker) => {
2. console.info("infoWindowClick", `callback1 infoWindow`);
3. };
4. let callback2 = (infoWindow: map.Marker) => {
5. console.info("infoWindowClick", `callback2 infoWindow`);
6. };
7. let callback3 = (infoWindow: map.Marker) => {
8. console.info("infoWindowClick", `callback3 infoWindow`);
9. };
10. mapEventManager.on("infoWindowClick", callback1);
11. mapEventManager.on("infoWindowClick", callback2);
12. mapEventManager.on("infoWindowClick", callback3);

14. // 只取消callback1对象的事件响应，当infoWindowClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('infoWindowClick', callback1);
16. // 取消全部infoWindowClick事件响应
17. mapEventManager.off('infoWindowClick');
```

### on('infoWindowClose')

支持设备PhonePC/2in1TabletWearable

on(type: 'infoWindowClose', callback: Callback<Marker>): void

监听信息窗关闭事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClose'：监听信息窗关闭事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 是 | 回调函数，返回[Marker](map-map.md#section166747193469)，监听信息窗关闭事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (infoWindow: map.Marker) => {
2. console.info("infoWindowClose", `callback1 infoWindowClose = ${infoWindow.getId()}`);
3. };
4. let callback2 = (infoWindow: map.Marker) => {
5. console.info("infoWindowClose", `callback2 infoWindowClose = ${infoWindow.getId()}`);
6. };
7. let callback3 = (infoWindow: map.Marker) => {
8. console.info("infoWindowClose", `callback3 infoWindowClose = ${infoWindow.getId()}`);
9. };
10. mapEventManager.on("infoWindowClose", callback1);
11. mapEventManager.on("infoWindowClose", callback2);
12. mapEventManager.on("infoWindowClose", callback3);
```

### off('infoWindowClose')

支持设备PhonePC/2in1TabletWearable

off(type: 'infoWindowClose', callback?: Callback<Marker>): void

取消监听信息窗关闭事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'infoWindowClose'：监听信息窗关闭事件。 |
| callback | Callback<[Marker](map-map.md#section166747193469)> | 否 | 回调函数，返回[Marker](map-map.md#section166747193469)，取消监听信息窗关闭事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (infoWindow: map.Marker) => {
2. console.info("infoWindowClose", `callback1 infoWindowClose`);
3. };
4. let callback2 = (infoWindow: map.Marker) => {
5. console.info("infoWindowClose", `callback2 infoWindowClose`);
6. };
7. let callback3 = (infoWindow: map.Marker) => {
8. console.info("infoWindowClose", `callback3 infoWindowClose`);
9. };
10. mapEventManager.on("infoWindowClose", callback1);
11. mapEventManager.on("infoWindowClose", callback2);
12. mapEventManager.on("infoWindowClose", callback3);

14. // 只取消callback1对象的事件响应，当infoWindowClose事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('infoWindowClose', callback1);
16. // 取消全部infoWindowClose事件响应
17. mapEventManager.off('infoWindowClose');
```

### on('pointAnnotationClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'pointAnnotationClick', callback: Callback<PointAnnotation>): void

监听点注释点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'pointAnnotationClick'：监听点注释点击事件。 |
| callback | Callback<[PointAnnotation](map-map.md#section1175213362253)> | 是 | 回调函数，返回[PointAnnotation](map-map.md#section1175213362253)，监听点注释点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (pointAnnotation: map.PointAnnotation) => {
2. console.info("pointAnnotationClick", `callback1 pointAnnotation = ${pointAnnotation.getId()}`);
3. };
4. let callback2 = (pointAnnotation: map.PointAnnotation) => {
5. console.info("pointAnnotationClick", `callback2 pointAnnotation = ${pointAnnotation.getId()}`);
6. };
7. let callback3 = (pointAnnotation: map.PointAnnotation) => {
8. console.info("pointAnnotationClick", `callback3 pointAnnotation = ${pointAnnotation.getId()}`);
9. };
10. mapEventManager.on("pointAnnotationClick", callback1);
11. mapEventManager.on("pointAnnotationClick", callback2);
12. mapEventManager.on("pointAnnotationClick", callback3);
```

### off('pointAnnotationClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'pointAnnotationClick', callback?: Callback<PointAnnotation>): void

取消监听点注释点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'pointAnnotationClick'：监听点注释点击事件。 |
| callback | Callback<[PointAnnotation](map-map.md#section1175213362253)> | 否 | 回调函数，返回[PointAnnotation](map-map.md#section1175213362253)，取消监听点注释点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (pointAnnotation: map.PointAnnotation) => {
2. console.info("pointAnnotationClick", `callback1 pointAnnotation`);
3. };
4. let callback2 = (pointAnnotation: map.PointAnnotation) => {
5. console.info("pointAnnotationClick", `callback2 pointAnnotation`);
6. };
7. let callback3 = (pointAnnotation: map.PointAnnotation) => {
8. console.info("pointAnnotationClick", `callback3 pointAnnotation`);
9. };
10. mapEventManager.on("pointAnnotationClick", callback1);
11. mapEventManager.on("pointAnnotationClick", callback2);
12. mapEventManager.on("pointAnnotationClick", callback3);

14. // 只取消callback1对象的事件响应，当pointAnnotationClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('pointAnnotationClick', callback1);
16. // 取消全部pointAnnotationClick事件响应
17. mapEventManager.off('pointAnnotationClick');
```

### on('bubbleClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'bubbleClick', callback: Callback<Bubble>): void

监听气泡点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'bubbleClick'：监听气泡点击事件。 |
| callback | Callback<[Bubble](map-map.md#section199365514218)> | 是 | 回调函数，返回[Bubble](map-map.md#section199365514218)，监听气泡点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (bubble: map.Bubble) => {
2. console.info("bubbleClick", `callback1 bubble = ${bubble.getId()}`);
3. };
4. let callback2 = (bubble: map.Bubble) => {
5. console.info("bubbleClick", `callback2 bubble = ${bubble.getId()}`);
6. };
7. let callback3 = (bubble: map.Bubble) => {
8. console.info("bubbleClick", `callback3 bubble = ${bubble.getId()}`);
9. };
10. mapEventManager.on("bubbleClick", callback1);
11. mapEventManager.on("bubbleClick", callback2);
12. mapEventManager.on("bubbleClick", callback3);
```

### off('bubbleClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'bubbleClick', callback?: Callback<Bubble>): void

取消监听气泡点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'bubbleClick'：监听气泡点击事件。 |
| callback | Callback<[Bubble](map-map.md#section199365514218)> | 否 | 回调函数，返回[Bubble](map-map.md#section199365514218)，取消监听气泡点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (bubble: map.Bubble) => {
2. console.info("bubbleClick", `callback1 bubble`);
3. };
4. let callback2 = (bubble: map.Bubble) => {
5. console.info("bubbleClick", `callback2 bubble`);
6. };
7. let callback3 = (bubble: map.Bubble) => {
8. console.info("bubbleClick", `callback3 bubble`);
9. };
10. mapEventManager.on("bubbleClick", callback1);
11. mapEventManager.on("bubbleClick", callback2);
12. mapEventManager.on("bubbleClick", callback3);

14. // 只取消callback1对象的事件响应，当bubbleClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('bubbleClick', callback1);
16. // 取消全部bubbleClick事件响应
17. mapEventManager.off('bubbleClick');
```

### on('imageOverlayClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'imageOverlayClick', callback: Callback<ImageOverlay>): void

监听覆盖物点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'imageOverlayClick'：监听覆盖物点击事件。 |
| callback | Callback<[ImageOverlay](map-map.md#section361333917368)> | 是 | 回调函数，返回[ImageOverlay](map-map.md#section361333917368)，监听覆盖物点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (imageOverlay: map.ImageOverlay) => {
2. console.info("imageOverlayClick", `callback1 imageOverlay = ${imageOverlay.getId()}`);
3. };
4. let callback2 = (imageOverlay: map.ImageOverlay) => {
5. console.info("imageOverlayClick", `callback2 imageOverlay = ${imageOverlay.getId()}`);
6. };
7. let callback3 = (imageOverlay: map.ImageOverlay) => {
8. console.info("imageOverlayClick", `callback3 imageOverlay = ${imageOverlay.getId()}`);
9. };
10. mapEventManager.on("imageOverlayClick", callback1);
11. mapEventManager.on("imageOverlayClick", callback2);
12. mapEventManager.on("imageOverlayClick", callback3);
```

### off('imageOverlayClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'imageOverlayClick', callback?: Callback<ImageOverlay>): void

取消监听覆盖物点击事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'imageOverlayClick'：监听覆盖物点击事件。 |
| callback | Callback<[ImageOverlay](map-map.md#section361333917368)> | 否 | 回调函数，返回[ImageOverlay](map-map.md#section361333917368)，取消监听覆盖物点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback1 = (imageOverlay: map.ImageOverlay) => {
2. console.info("imageOverlayClick", `callback1 imageOverlay`);
3. };
4. let callback2 = (imageOverlay: map.ImageOverlay) => {
5. console.info("imageOverlayClick", `callback2 imageOverlay`);
6. };
7. let callback3 = (imageOverlay: map.ImageOverlay) => {
8. console.info("imageOverlayClick", `callback3 imageOverlay`);
9. };
10. mapEventManager.on("imageOverlayClick", callback1);
11. mapEventManager.on("imageOverlayClick", callback2);
12. mapEventManager.on("imageOverlayClick", callback3);

14. // 只取消callback1对象的事件响应，当imageOverlayClick事件发生时，callback2和callback3会正常被调用
15. mapEventManager.off('imageOverlayClick', callback1);
16. // 取消全部imageOverlayClick事件响应
17. mapEventManager.off('imageOverlayClick');
```

### on('error')

支持设备PhonePC/2in1TabletWearable

on(type: 'error', callback: ErrorCallback): void

监听异常事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'error'：监听异常事件。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 回调函数，返回[ErrorCallback](js-apis-base.md#errorcallback)，监听异常事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let callback1 = (error: BusinessError) => {
4. console.error("error", `callback1 code: ${error.code}, message: ${error.message}`);
5. };
6. let callback2 = (error: BusinessError) => {
7. console.error("error", `callback2 code: ${error.code}, message: ${error.message}`);
8. };
9. let callback3 = (error: BusinessError) => {
10. console.error("error", `callback3 code: ${error.code}, message: ${error.message}`);
11. };
12. mapEventManager.on("error", callback1);
13. mapEventManager.on("error", callback2);
14. mapEventManager.on("error", callback3);
```

### off('error')

支持设备PhonePC/2in1TabletWearable

off(type: 'error', callback?: ErrorCallback): void

取消监听异常事件。支持传递多个callback异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'error'：监听异常事件。 |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 否 | 回调函数，返回[ErrorCallback](js-apis-base.md#errorcallback)，取消监听异常事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let callback1 = (error: BusinessError) => {
4. console.info("error", `callback1`);
5. };
6. let callback2 = (error: BusinessError) => {
7. console.info("error", `callback2`);
8. };
9. let callback3 = (error: BusinessError) => {
10. console.info("error", `callback3`);
11. };
12. mapEventManager.on("error", callback1);
13. mapEventManager.on("error", callback2);
14. mapEventManager.on("error", callback3);

16. // 只取消callback1对象的事件响应，当error事件发生时，callback2和callback3会正常被调用
17. mapEventManager.off('error', callback1);
18. // 取消全部error事件响应
19. mapEventManager.off('error');
```

### on('indoorMapEnter')

支持设备PhonePC/2in1TabletWearable

on(type: 'indoorMapEnter', callback: Callback<IndoorMapInfo>): void

监听室内图进入事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'indoorMapEnter'：监听室内图进入事件。 |
| callback | Callback<[IndoorMapInfo](map-map.md#section18888205951111)> | 是 | 回调函数，返回[IndoorMapInfo](map-map.md#section18888205951111)，监听室内图进入事件。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback = (indoorMapInfo: map.IndoorMapInfo) => {
2. console.info("indoorMapEnter", `callback indoorMapInfo`);
3. };
4. mapEventManager.on("indoorMapEnter", callback);
```

### off('indoorMapEnter')

支持设备PhonePC/2in1TabletWearable

off(type: 'indoorMapEnter', callback?: Callback<IndoorMapInfo>): void

取消监听室内图进入事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'indoorMapEnter'：监听室内图进入事件。 |
| callback | Callback<[IndoorMapInfo](map-map.md#section18888205951111)> | 否 | 回调函数，返回[IndoorMapInfo](map-map.md#section18888205951111)，取消监听室内图进入事件。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback = (indoorMapInfo: map.IndoorMapInfo) => {
2. console.info("indoorMapEnter", `callback`);
3. };
4. mapEventManager.on("indoorMapEnter", callback);

6. // 取消callback对象的事件响应
7. mapEventManager.off('indoorMapEnter', callback);
```

### on('indoorMapExit')

支持设备PhonePC/2in1TabletWearable

on(type: 'indoorMapExit', callback: Callback<void>): void

监听室内图退出事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'indoorMapExit'：监听室内图退出事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果的回调函数，监听室内图退出事件。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback = () => {
2. console.info("indoorMapExit", `callback`);
3. };
4. mapEventManager.on("indoorMapExit", callback);
```

### off('indoorMapExit')

支持设备PhonePC/2in1TabletWearable

off(type: 'indoorMapExit', callback?: Callback<void>): void

取消监听室内图退出事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'indoorMapExit'：监听室内图退出事件。 |
| callback | Callback<void> | 否 | 回调函数，无返回结果的回调函数，取消监听室内图退出事件。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let callback = () => {
2. console.info("indoorMapExit", `callback`);
3. };
4. mapEventManager.on("indoorMapExit", callback);

6. // 取消callback对象的事件响应
7. mapEventManager.off('indoorMapExit', callback);
```

### on('massPointOverlayClick')

支持设备PhonePC/2in1TabletWearable

on(type: 'massPointOverlayClick', callback: MassPointOverlayCallback): void

监听海量点图层点击事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'massPointOverlayClick'：监听海量点图层点击事件。 |
| callback | [MassPointOverlayCallback](map-map.md#section1574174915920) | 是 | 回调函数，无返回结果的回调函数，监听海量点图层点击事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 初始化地图组件的监听事件管理接口
2. let mapEventManager = this.mapController.getEventManager();
3. let massCallback: map.MassPointOverlayCallback = (overlay, item) => {
4. console.info(`overlayId:${overlay.getId()},item :${JSON.stringify(item)}`);
5. }
6. // 启动海量点点击事件监听
7. mapEventManager.on('massPointOverlayClick', massCallback);
```

### off('massPointOverlayClick')

支持设备PhonePC/2in1TabletWearable

off(type: 'massPointOverlayClick', callback?: MassPointOverlayCallback): void

取消监听海量点图层点击事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 'massPointOverlayClick'：监听海量点图层点击退出事件。 |
| callback | [MassPointOverlayCallback](map-map.md#section1574174915920) | 否 | 回调函数，无返回结果的回调函数，取消监听海量点图层点击事件。   - callback为空：取消所有callback回调。 - callback非空：取消指定的callback回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 初始化地图组件的监听事件管理接口
2. let mapEventManager = this.mapController.getEventManager();
3. let massCallback: map.MassPointOverlayCallback = (overlay, item) => {
4. console.info(`overlayId:${overlay.getId()},item :${JSON.stringify(item)}`);
5. }
6. // 启动海量点点击事件监听
7. mapEventManager.on('massPointOverlayClick', massCallback);
8. // 停止海量点点击事件监听,传入指定callback
9. mapEventManager.off('massPointOverlayClick', massCallback);
10. // 停止所有海量点点击事件监听，无需传入callback
11. mapEventManager.off('massPointOverlayClick');
```

## MarkerClusterInfo

支持设备PhonePC/2in1TabletWearable

聚合图层的标记的信息。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| marker | [Marker](map-map.md#section166747193469) | 否 | 否 | 聚合图层的标记。 |
| clusterItems | Array<[mapCommon.ClusterItem](map-common.md#section9436522104316)> | 否 | 否 | 聚合节点数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let clusterItem1: mapCommon.ClusterItem = {
2. position: {
3. latitude: 31.984,
4. longitude: 118.766
5. }
6. };
7. let clusterItem2: mapCommon.ClusterItem = {
8. position: {
9. latitude: 31.974,
10. longitude: 118.75
11. }
12. };
13. let array: Array<mapCommon.ClusterItem> = [
14. clusterItem1,
15. clusterItem2
16. ];
17. let clusterOverlayParams: mapCommon.ClusterOverlayParams = { distance: 40, clusterItems: array };
18. let clusterOverlay: map.ClusterOverlay = await this.mapController.addClusterOverlay(clusterOverlayParams);
19. let callback1 = (markerClusterInfo: map.MarkerClusterInfo) => {
20. console.info("markerClusterClick", `callback1 markerClusterInfo`);
21. };
22. clusterOverlay.on("markerClusterClick", callback1);
```

## TileOverlay

支持设备PhonePC/2in1TabletWearable

瓦片图层，继承[BaseOverlay](map-map.md#section42531144181215)。

说明

建议最多添加10个TileOverlay，且提供的图层瓦片分辨率是256\*256。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.TileOverlayParams = {
2. // 设置地图瓦片图层的地址,必须是以http或者https开头的URL且包含占位符{x}、{y}和{z}
3. tileUrl: "https://xxx/xxx?x={x}&y={y}&z={z}",
4. transparency: 0,
5. fadeIn: false
6. };
7. let tileOverlay: map.TileOverlay = this.mapController?.addTileOverlay(params);
```

### clearTileCache

支持设备PhonePC/2in1TabletWearable

clearTileCache(): void

清除瓦片图层的缓存。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. tileOverlay.clearTileCache();
```

### setFadeIn

支持设备PhonePC/2in1TabletWearable

setFadeIn(fadeIn: boolean): void

是否开启瓦片图层淡入。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fadeIn | boolean | 是 | 是否开启瓦片图层淡入。   - true：开启瓦片图层淡入。 - false：不开启瓦片图层淡入。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. tileOverlay.setFadeIn(false);
```

### setTransparency

支持设备PhonePC/2in1TabletWearable

setTransparency(transparency: number): void

设置瓦片图层的透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| transparency | number | 是 | 瓦片图层的透明度。取值范围：[0, 1]。0表示不透明，1表示全透明。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. tileOverlay.setTransparency(0.5);
```

### getFadeIn

支持设备PhonePC/2in1TabletWearable

getFadeIn(): boolean

返回是否开启瓦片图层淡入。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回是否开启瓦片图层淡入。   - true：已开启瓦片图层淡入。 - false：未开启瓦片图层淡入。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isFadeIn: boolean = tileOverlay.getFadeIn();
```

### getTransparency

支持设备PhonePC/2in1TabletWearable

getTransparency(): number

返回瓦片图层的透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.3(15)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回瓦片图层的透明度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let transparency: number = tileOverlay.getTransparency();
```

### clearDiskCache

支持设备PhonePC/2in1TabletWearable

clearDiskCache(): Promise<void>

清除磁盘缓存，内存缓存也会被清除。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. tileOverlay.clearDiskCache();
```

## IndoorMapInfo

支持设备PhonePC/2in1TabletWearable

室内图信息。在调用map.[MapEventManager](map-map.md#section12885183110210)中[on](map-map.md#section76731728143918)(type: 'indoorMapEnter', callback: Callback<[IndoorMapInfo](map-map.md#section18888205951111)>)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.1.1(19)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**设备行为差异：**在API19及之后版本该接口在phone、tablet、2in1均可正常使用，在其他设备中返回801错误。

**起始版本：**5.1.1(19)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| buildingId | string | 否 | 否 | 表示建筑物的id。 |
| floorNames | string[] | 否 | 否 | 建筑物楼层名称数组。 |
| floorOrders | number[] | 否 | 否 | 建筑楼层顺序数组。 |
| currentFloorName | string | 否 | 否 | 当前展示楼层的名称。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. mapEventManager.on('indoorMapEnter', (indoorMapInfo: map.IndoorMapInfo)=>{
2. console.info('indoorMapinfo: ' , indoorMapInfo);
3. })
```

## Heatmap

支持设备PhonePC/2in1TabletWearable

热力图管理对象。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addHeatmap](map-map.md#section849314585910)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let data: mapCommon.WeightedLatLng[] = [];
2. for (let i = 0; i < 500; i++) {
3. data.push({
4. point: {
5. longitude: 118.000000 + Math.random() * 1 - 0.25,
6. latitude: 31.000000 + Math.random() * 1 - 0.25,
7. },
8. intensity: 1
9. });
10. }
11. let heatMapOptions: mapCommon.HeatmapParams = {
12. id: 'heatmap0001',
13. data: data,
14. radius: 20,
15. intensity: {
16. 2: 1,
17. 5: 5,
18. 8: 10
19. },
20. }
21. await this.mapController.addHeatmap(heatMapOptions)
```

### setData

支持设备PhonePC/2in1TabletWearable

setData(data: mapCommon.WeightedLatLng[]): void

更新热力图数据。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| data | [mapCommon.WeightedLatLng](map-common.md#section14151459134817)[] | 是 | 热力图数据（建议数据量小于10000条）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let data: mapCommon.WeightedLatLng[] = [
2. {
3. point: {
4. longitude: -151.5129,
5. latitude: 63.1016
6. },
7. intensity: 2.3
8. }
9. ];
10. heatMap.setData(data);
```

### getData

支持设备PhonePC/2in1TabletWearable

getData(): mapCommon.WeightedLatLng[]

获取热力图数据。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.WeightedLatLng](map-common.md#section14151459134817)[] | 热力图数据。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let data: mapCommon.WeightedLatLng[] = heatMap.getData();
```

### setColor

支持设备PhonePC/2in1TabletWearable

setColor(color: Record<number, number>): void

更新热力图颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| color | Record<number, number> | 是 | 热力图颜色。   - key：数据密度，取值范围[0，1]。 - value：颜色渐变值，ARGB格式。   如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let record: Record<number, number> = {
2. 0: 0x26C3999,    // 深蓝色
3. 0.15: 0xFF4D4DFF, // 蓝紫色
4. 0.3: 0xFF9999FF,  // 浅蓝紫色
5. 0.45: 0xFFE6E6FF, // 非常浅的蓝紫色
6. 0.6: 0xFFFFCCFF,  // 浅紫色
7. 0.75: 0xFFFF99FF, // 紫色
8. 0.9: 0xFFFF66FF,  // 深紫色
9. 1: 0xFFFF00FF    // 非常深的紫色
10. };
11. heatMap.setColor(record);
```

### getColor

支持设备PhonePC/2in1TabletWearable

getColor(): Record<number, number>

获取热力图颜色。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Record<number, number> | 热力图颜色。   - key：数据密度，取值范围[0，1]。 - value：颜色渐变值，ARGB格式。   如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let record: Record<number, number> = heatMap.getColor();
```

### setIntensity

支持设备PhonePC/2in1TabletWearable

setIntensity(intensity: number | Record<number, number>): void

更新热力图强度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| intensity | number | Record<number, number> | 是 | 热力图强度，如果是number类型，所有层级使用同一个强度。   - key：层级，取值范围[2，20]。 - value：热力图强度，取值范围(0，+∞)。   如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let intensity: Record<number, number> | number = {
2. 2:0.1,
3. 3:0.1,
4. 4:0.1
5. };
6. heatMap.setIntensity(intensity);
```

### getIntensity

支持设备PhonePC/2in1TabletWearable

getIntensity(): number | Record<number, number>

获取热力图强度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | Record<number, number> | 热力图强度，如果是number类型，所有层级使用同一个强度。   - key：层级，取值范围[2，20]。 - value：热力图强度，取值范围(0，+∞)。   如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let intensity: Record<number, number> | number = heatMap.getIntensity();
```

### setOpacity

支持设备PhonePC/2in1TabletWearable

setOpacity(opacity: number | Record<number, number>): void

更新热力图透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| opacity | number | Record<number, number> | 是 | 热力图透明度，如果是number类型，所有层级使用同一个透明度。   - key：层级，取值范围[2，20]。 - value：热力图透明度，取值范围[0，1]，0表示完全不透明，1表示完全透明。   如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let opacity: Record<number, number> | number = {
2. 2:0.1,
3. 3:0.1,
4. 4:0.1
5. }
6. heatMap.setOpacity(opacity);
```

### getOpacity

支持设备PhonePC/2in1TabletWearable

getOpacity(): number | Record<number, number>

获取热力图透明度。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | Record<number, number> | 热力图透明度，如果是number类型，所有层级使用同一个透明度。   - key：热力图颜色渐变层级，取值范围[2，20]。 - value：热力图透明度，取值范围[0，1]，0表示完全不透明，1表示完全透明。   如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let opacity: Record<number, number> | number = heatMap.getOpacity();
```

### setRadius

支持设备PhonePC/2in1TabletWearable

setRadius(radius: number | Record<number, number>): void

更新热力图半径。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| radius | number | Record<number, number> | 是 | 热力图半径，如果是number类型，所有层级使用同一个半径。   - key：层级，取值范围[2，20]。 - value：热力图半径，取值范围：[1，+∞)。   如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. heatMap.setRadius(3000);
```

### getRadius

支持设备PhonePC/2in1TabletWearable

getRadius(): number | Record<number, number>

获取热力图半径。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | Record<number, number> | 热力图半径，如果是number类型，所有层级使用同一个半径。   - key：层级，取值范围[2，20]。 - value：热力图半径，取值范围：[1，+∞)。   如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let radius: number | Record<number, number> = heatMap.getRadius();
```

### setRadiusUnit

支持设备PhonePC/2in1TabletWearable

setRadiusUnit(radiusUnit: mapCommon.RadiusUnit): void

更新热力图半径的单位。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| radiusUnit | [mapCommon.RadiusUnit](map-common.md#section117031317134216) | 是 | 热力图半径单位。如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. heatMap.setRadiusUnit(mapCommon.RadiusUnit.PIXEL_UNIT);
```

### getRadiusUnit

支持设备PhonePC/2in1TabletWearable

getRadiusUnit(): mapCommon.RadiusUnit

获取热力图半径单位。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.RadiusUnit](map-common.md#section117031317134216) | 热力图半径单位。如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let radiusUnit: mapCommon.RadiusUnit = heatMap.getRadiusUnit();
```

### setVisible

支持设备PhonePC/2in1TabletWearable

setVisible(visible: boolean): void

更新热力图是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 热力图是否可见。   - true：可见。 - false：不可见。   如果入参非法，不做处理。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. heatMap.setVisible(false);
```

### isVisible

支持设备PhonePC/2in1TabletWearable

isVisible(): boolean

获取热力图是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 热力图是否可见。   - true：可见。 - false：不可见。   如果用户没有设置过，返回默认值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isVisible: boolean = heatMap.isVisible();
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): void

删除热力图。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. heatMap.remove();
```

## MvtOverlay

支持设备PhonePC/2in1Tablet

矢量图层的管理对象。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addMvtOverlay](map-map.md#section10177450104116)方法时会返回该类型的实例，继承[BaseOverlay](map-map.md#section42531144181215)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.MvtOverlayParams = {
2. source: {
3. // 设置矢量图层的地址,必须是以http或者https开头的URL且包含占位符{x}、{y}和{z}
4. tileUrl: 'http://xxx/tiles/{z}/{x}/{y}.pbf',
5. minZoom: 2,
6. maxZoom: 15
7. },
8. layers: [{
9. id: 'layer-map',
10. type: mapCommon.MvtLayerType.FILL,
11. // 对应矢量图层数据中图层的name字段
12. sourceLayer: 'XX',
13. paint: {
14. fillColor: {
15. operator: mapCommon.Operator.GET,
16. args: 'fill'
17. },
18. fillOpacity: {
19. operator: mapCommon.Operator.GET,
20. args: 'fill-opacity'
21. }
22. }
23. }]
24. };
25. let mvtOverlay = this.mapController?.addMvtOverlay(params);
```

### addLayers

支持设备PhonePC/2in1Tablet

addLayers(layers: mapCommon.MvtLayer[]): void

添加新矢量图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| layers | [mapCommon.MvtLayer](map-common.md#section14599124818)[] | 是 | 矢量图层。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let renderLayers: Array<mapCommon.MvtLayer> = []
2. let staticLayerIds = [-12, -8, -4, 0, 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44];
3. for (let index = 0; index < staticLayerIds.length; index++) {
4. let layer: mapCommon.MvtLayer = {
5. id: index.toString(),
6. type: mapCommon.MvtLayerType.FILL,
7. sourceLayer: staticLayerIds[index].toString(),
8. paint: {
9. fillColor: {
10. operator: mapCommon.Operator.GET,
11. args: 'fill'
12. },
13. fillOpacity: {
14. operator: mapCommon.Operator.GET,
15. args: 'fill-opacity'
16. }
17. }
18. }
19. renderLayers.push(layer)
20. };

22. mvtOverlay.addLayers(renderLayers);
```

### removeLayers

支持设备PhonePC/2in1Tablet

removeLayers(layerIds: string[]): void

移除指定的图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| layerIds | string[] | 是 | 需要删除的图层ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let layerIds = ['111'];
2. mvtOverlay.removeLayers(layerIds);
```

### changeLayers

支持设备PhonePC/2in1Tablet

changeLayers(addedLayers: mapCommon.MvtLayer[], removedLayerIds: string[]): void

新增矢量图层，根据图层ID删除图层。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| addedLayers | [mapCommon.MvtLayer](map-common.md#section14599124818)[] | 是 | 矢量图层。 |
| removedLayerIds | string[] | 是 | 需要删除的图层ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let renderLayers: Array<mapCommon.MvtLayer> = [];
2. let staticLayerIds = [-12, -8, -4, 0, 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44];
3. for (let index = 0; index < staticLayerIds.length; index++) {
4. let layer: mapCommon.MvtLayer = {
5. id: index.toString(),
6. type: mapCommon.MvtLayerType.FILL,
7. sourceLayer: staticLayerIds[index].toString(),
8. paint: {
9. fillColor: {
10. operator: mapCommon.Operator.GET,
11. args: 'fill'
12. },
13. fillOpacity: {
14. operator: mapCommon.Operator.GET,
15. args: 'fill-opacity'
16. }
17. }
18. }
19. renderLayers.push(layer)
20. }
21. let layerIds = ['111'];

23. mvtOverlay.changeLayers(renderLayers, layerIds);
```

## FlowFieldOverlay

支持设备PhonePC/2in1Tablet

流场图层管理对象。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addFlowFieldOverlay](map-map.md#section7516202017439)方法时会返回该类型的实例，继承[BaseOverlay](map-map.md#section42531144181215)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let params: mapCommon.FlowFieldOverlayParams = {
2. // data为GRIB2规范的json数据，需开发者自行传输，可参考流场数据格式参考
3. data: 'xxx'
4. };
5. let fieldOverLay = await mapController.addFlowFieldOverlay(params);
```

### setStyle

支持设备PhonePC/2in1Tablet

setStyle(style: mapCommon.ParticleStyle): void

设置粒子样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| style | [mapCommon.ParticleStyle](map-common.md#section1666151282917) | 是 | 粒子样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let style: mapCommon.ParticleStyle = {
2. count: 200,
3. color: 0xff009575,
4. maxSpeed: 60,
5. speedFactor: 0.3
6. };
7. fieldOverLay.setStyle(style);
```

### getStyle

支持设备PhonePC/2in1Tablet

getStyle(): mapCommon.ParticleStyle

获取粒子样式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core.EnhancedOverlay

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.ParticleStyle](map-common.md#section1666151282917) | 粒子样式。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let style: mapCommon.ParticleStyle = fieldOverLay.getStyle();
```

## MassPointOverlay

支持设备PhonePC/2in1TabletWearable

海量点的管理对象。在调用map.[MapComponentController](map-map.md#section816451553012)类的[addMassPointOverlay](map-map.md#section18441352614)方法时会返回该类型的实例。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let items: mapCommon.MassPointItem[] = [];
2. for (let i = 0; i < 1000; i++) {
3. // 将海量点存入items
4. items.push({
5. itemId: 'test' + i,
6. position: {
7. longitude: 118.11111 + Math.random() * 1 - 0.5,
8. latitude: 32.11111 + Math.random() * 1 - 0.5,
9. },
10. snippet: 'test' + i,
11. title: 'test' + i
12. })
13. }
14. let params: mapCommon.MassPointOverlayParams = {
15. id: 'test',
16. items: items,
17. // 图标存放在resources/rawfile，icon参数传入rawfile文件夹下的相对路径
18. icon: 'icon/maps_blue_dot.png',
19. }
20. let massPointOverlay = await this.mapController?.addMassPointOverlay(params);
```

### getId

支持设备PhonePC/2in1TabletWearable

getId(): string

获取海量点的ID。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 海量点的ID。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let Id = massPointOverlay.getId();
```

### setItems

支持设备PhonePC/2in1TabletWearable

setItems(items: mapCommon.MassPointItem[]): void

更新海量点列表。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| items | [mapCommon.MassPointItem](map-common.md#section17837254174411)[] | 是 | 海量点列表（建议数据量小于100000条）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let items: mapCommon.MassPointItem[] = [
2. {
3. itemId: '1',
4. position: { latitude: 32.11111, longitude: 118.11111 },
5. },
6. {
7. itemId: '2',
8. position: { latitude: 32.22222, longitude: 118.22222 },
9. }
10. ];
11. massPointOverlay.setItems(items);
```

### getItems

支持设备PhonePC/2in1TabletWearable

getItems(): mapCommon.MassPointItem[]

获取海量点列表。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.MassPointItem](map-common.md#section17837254174411)[] | 海量点列表。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let MassPointItem: mapCommon.MassPointItem[] = this.massPointOverlay.getItems();
```

### setAnchorU

支持设备PhonePC/2in1TabletWearable

setAnchorU(anchorU: number): void

更新图标锚点在水平方向上的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| anchorU | number | 是 | 更新图标锚点在水平方向上的位置，取值范围：[0, 1]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. massPointOverlay.setAnchorU(0.6);
```

### getAnchorU

支持设备PhonePC/2in1TabletWearable

getAnchorU(): number

获取图标锚点在水平方向上的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 图标锚点在水平方向上的位置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let AnchorU: number = this.massPointOverlay.getAnchorU();
```

### setAnchorV

支持设备PhonePC/2in1TabletWearable

setAnchorV(anchorV: number): void

更新图标锚点在垂直方向上的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| anchorV | number | 是 | 更新图标锚点在垂直方向上的位置，取值范围：[0, 1]。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. massPointOverlay.setAnchorV(0.6);
```

### getAnchorV

支持设备PhonePC/2in1TabletWearable

getAnchorV(): number

获取图标锚点在垂直方向上的位置。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 图标锚点在垂直方向上的位置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let AnchorV: number = this.massPointOverlay.getAnchorV();
```

### setVisible

支持设备PhonePC/2in1TabletWearable

setVisible(visible: boolean): void

设置海量点是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| visible | boolean | 是 | 海量点是否可见。   - true：可见。 - false：不可见。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. massPointOverlay.setVisible(true);
```

### isVisible

支持设备PhonePC/2in1TabletWearable

isVisible(): boolean

获取海量点是否可见。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 海量点是否可见。   - true：可见。 - false：不可见。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let isVisible: boolean = massPointOverlay.isVisible();
```

### remove

支持设备PhonePC/2in1TabletWearable

remove(): void

删除海量点。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. massPointOverlay.remove();
```

## MassPointOverlayCallback

支持设备PhonePC/2in1TabletWearable

type MassPointOverlayCallback = (massPointOverlay: MassPointOverlay, massPointItem: mapCommon.MassPointItem) => void

无返回结果的回调函数，监听海量点图层点击事件。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本6.0.0(20)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**6.0.0(20)

**参数**：

| **名称** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| massPointOverlay | [MassPointOverlay](map-map.md#section91656536554) | 是 | 海量点管理对象。 |
| massPointItem | [mapCommon.MassPointItem](map-common.md#section17837254174411) | 是 | 海量点列表。 |

## AnimationFillMode

支持设备PhonePC/2in1TabletWearable

动画执行完成后的状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FORWARDS | 0 | 动画执行后保持在最后一帧。 |
| BACKWARDS | 1 | 动画执行后保持在第一帧。 |

## AnimationRepeatMode

支持设备PhonePC/2in1TabletWearable

重复执行的模式。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| RESTART | 0 | 动画结束后从头播放。 |
| REVERSE | 1 | 动画结束后从尾倒放。 |

## newCameraPosition

支持设备PhonePC/2in1TabletWearable

newCameraPosition(cameraPosition: mapCommon.CameraPosition): CameraUpdate

创建CameraUpdate对象，更新地图状态。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| cameraPosition | [mapCommon.CameraPosition](map-common.md#section105031244194712) | 是 | 新的地图状态。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let target: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraPosition: mapCommon.CameraPosition = {
6. target: target,
7. zoom: 10
8. };
9. let cameraUpdate: map.CameraUpdate = map.newCameraPosition(cameraPosition);
```

## newLatLng

支持设备PhonePC/2in1TabletWearable

newLatLng(latLng: mapCommon.LatLng, zoom?: number): CameraUpdate

设置地图的中心点和缩放层级。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| latLng | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 经纬度。 |
| zoom | number | 否 | 缩放层级，取值范围：[2, 20]，超出按边界值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let latLng: mapCommon.LatLng = {
2. latitude: 39.9,
3. longitude: 116.4
4. };
5. let cameraUpdate: map.CameraUpdate = map.newLatLng(latLng);
```

## newLatLngBounds

支持设备PhonePC/2in1TabletWearable

newLatLngBounds(bounds: mapCommon.LatLngBounds, padding?: number): CameraUpdate

设置地图经纬度范围、地图区域和边界之间的距离。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 地图显示经纬度范围。 |
| padding | number | 否 | 地图区域和边界之间的距离，单位：px，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. northeast: {
3. latitude: 33,
4. longitude: 118
5. },
6. southwest: {
7. latitude: 32,
8. longitude: 119
9. }
10. };
11. let cameraUpdate: map.CameraUpdate = map.newLatLngBounds(bounds, 5);
```

## newLatLngBounds

支持设备PhonePC/2in1TabletWearable

newLatLngBounds(bounds: mapCommon.LatLngBounds, width: number, height: number, padding: number): CameraUpdate

设置地图经纬度范围、经纬度矩形范围的高和宽、地图区域和边界之间的距离。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 地图显示经纬度范围。 |
| width | number | 是 | 经纬度矩形范围的屏幕宽，单位：px，取值范围：大于等于0。 |
| height | number | 是 | 经纬度矩形范围的屏幕高，单位：px，取值范围：大于等于0。 |
| padding | number | 是 | 地图区域和边界之间的距离，单位：px，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. northeast: {
3. latitude: 31,
4. longitude: 118
5. },
6. southwest: {
7. latitude: 30.5,
8. longitude: 123
9. }
10. };
11. // 设置地图显示经纬度范围，设置经纬度矩形范围的宽为1000像素，设置经纬度矩形范围的高为1000像素，设置地图区域和边界之间的距离为100像素
12. let cameraUpdate: map.CameraUpdate = map.newLatLngBounds(bounds, 1000, 1000, 100);
```

## newLatLngBounds

支持设备PhonePC/2in1TabletWearable

newLatLngBounds(bounds: mapCommon.LatLngBounds, padding: mapCommon.Padding): CameraUpdate

设置地图经纬度范围和4个方向与边界之间的距离。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.1(13)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.1(13)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bounds | [mapCommon.LatLngBounds](map-common.md#section96341159111320) | 是 | 地图显示经纬度范围。 |
| padding | [mapCommon.Padding](map-common.md#section144591344648) | 是 | 地图区域和边界之间的距离，单位：px，默认值为0。  说明  - 地图组件高度减去padding的top值和bottom值，结果需要大于等于100px。 - 地图组件宽度减去padding的left值和right值，结果需要大于等于100px。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let bounds: mapCommon.LatLngBounds = {
2. northeast: {
3. latitude: 31,
4. longitude: 118
5. },
6. southwest: {
7. latitude: 30.5,
8. longitude: 123
9. }
10. };
11. // 初始化参数，左边距0，底边距50
12. let padding: mapCommon.Padding = {
13. left: 0,
14. bottom: 50
15. };
16. let cameraUpdate: map.CameraUpdate = map.newLatLngBounds(bounds, padding);
```

## scrollBy

支持设备PhonePC/2in1TabletWearable

scrollBy(x: number, y: number): CameraUpdate

按像素移动地图中心点。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| x | number | 是 | 水平移动的像素数。正值代表可视区域向右移动，负值代表可视区域向左移动。单位：px。 |
| y | number | 是 | 竖直移动的像素数。正值代表可视区域向下移动，负值代表可视区域向上移动。单位：px。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let cameraUpdate: map.CameraUpdate = map.scrollBy(100, 200);
```

## zoomBy

支持设备PhonePC/2in1TabletWearable

zoomBy(amount: number, focus?: mapCommon.MapPoint): CameraUpdate

根据给定增量并以给定的屏幕像素点为中心点缩放地图级别。

以屏幕左顶点为（0, 0）点，focus.positionX正值代表可视区域向右移动，负值代表可视区域向左移动。focus.positionY正值代表可视区域向下移动，负值代表可视区域向上移动。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| amount | number | 是 | 地图缩放级别增量。 |
| focus | [mapCommon.MapPoint](map-common.md#section123881566186) | 否 | 地图缩放中心点对应的屏幕坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let focus: mapCommon.MapPoint = {
2. positionX: 100,
3. positionY: 200
4. };
5. let cameraUpdate: map.CameraUpdate = map.zoomBy(10, focus);
```

## zoomIn

支持设备PhonePC/2in1TabletWearable

zoomIn(): CameraUpdate

放大地图缩放级别，在当前地图显示的级别基础上加1。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let cameraUpdate: map.CameraUpdate = map.zoomIn();
```

## zoomOut

支持设备PhonePC/2in1TabletWearable

zoomOut(): CameraUpdate

缩小地图缩放级别，在当前地图显示的级别基础上减1。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let cameraUpdate: map.CameraUpdate = map.zoomOut();
```

## zoomTo

支持设备PhonePC/2in1TabletWearable

zoomTo(zoom: number): CameraUpdate

设置地图缩放级别。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| zoom | number | 是 | 地图缩放级别，取值范围为[2, 20]，超出按边界值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CameraUpdate](map-map.md#section1555293218278) | 描述地图状态将要发生的变化。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let cameraUpdate: map.CameraUpdate = map.zoomTo(10);
```

## calculateDistance

支持设备PhonePC/2in1TabletWearable

calculateDistance(from: mapCommon.LatLng, to: mapCommon.LatLng): number

计算坐标点之间的距离。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| from | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 起点坐标。 |
| to | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 终点坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 两个坐标点之间的距离，单位：米。  入参为空返回0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let fromLatLng: mapCommon.LatLng = {
2. latitude: 38,
3. longitude: 118
4. };
5. let toLatLng: mapCommon.LatLng = {
6. latitude: 39,
7. longitude: 119
8. };

10. let distance = map.calculateDistance(fromLatLng, toLatLng);
```

## convertCoordinate

支持设备PhonePC/2in1TabletWearable

convertCoordinate(fromType: mapCommon.CoordinateType, toType: mapCommon.CoordinateType, location: mapCommon.LatLng): Promise<mapCommon.LatLng>

坐标系转换。当前仅支持WGS84坐标系转GCJ02坐标系。使用Promise异步回调。

建议使用[convertCoordinateSync](map-map.md#section14966449114916)。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromType | [mapCommon.CoordinateType](map-common.md#section78948324526) | 是 | 转换前坐标类型，当前仅支持WGS84。 |
| toType | [mapCommon.CoordinateType](map-common.md#section78948324526) | 是 | 转换后坐标类型，当前仅支持GCJ02。 |
| location | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 待转换坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[mapCommon.LatLng](map-common.md#section20691173773810)> | Promise对象，返回[mapCommon.LatLng](map-common.md#section20691173773810)。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let wgs84Position: mapCommon.LatLng = {
2. latitude: 30,
3. longitude: 118
4. };
5. let gcj02Position: mapCommon.LatLng = await map.convertCoordinate(mapCommon.CoordinateType.WGS84, mapCommon.CoordinateType.GCJ02,wgs84Position);
```

## convertCoordinateSync

支持设备PhonePC/2in1TabletWearable

convertCoordinateSync(fromType: mapCommon.CoordinateType, toType: mapCommon.CoordinateType, location: mapCommon.LatLng): mapCommon.LatLng

坐标系转换。当前仅支持WGS84坐标系转GCJ02坐标系。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| fromType | [mapCommon.CoordinateType](map-common.md#section78948324526) | 是 | 转换前坐标类型，当前仅支持WGS84。 |
| toType | [mapCommon.CoordinateType](map-common.md#section78948324526) | 是 | 转换后坐标类型，当前仅支持GCJ02。 |
| location | [mapCommon.LatLng](map-common.md#section20691173773810) | 是 | 待转换坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [mapCommon.LatLng](map-common.md#section20691173773810) | 经纬度对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let wgs84Position: mapCommon.LatLng = {
2. latitude: 30,
3. longitude: 118
4. };
5. // 转换经纬度坐标
6. let gcj02Position: mapCommon.LatLng =
7. map.convertCoordinateSync(mapCommon.CoordinateType.WGS84, mapCommon.CoordinateType.GCJ02, wgs84Position);
```

## rectifyCoordinate

支持设备PhonePC/2in1TabletWearable

rectifyCoordinate(context: common.Context, locations: Array<mapCommon.CoordinateLatLng>): Promise<Array<mapCommon.CoordinateLatLng>>

根据用户输入的坐标系和坐标以及获取当前的路由地，判断是否需要修正坐标。如果需要修正，则返回修正后的坐标系和坐标。使用Promise异步回调。

说明

- rectifyCoordinate接口仅为解决原始坐标与华为地图展示偏转的问题。
- rectifyCoordinate接口仅支持WGS84坐标系转为GCJ02坐标系。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | Context上下文。 |
| locations | Array<[mapCommon.CoordinateLatLng](map-common.md#section196281647173615)> | 是 | 输入坐标系和坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[mapCommon.CoordinateLatLng](map-common.md#section196281647173615)>> | Promise对象，返回修正后的坐标系和坐标。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](map-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |
| 1002600013 | The current routing location is unknown. Try again later. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let locations: Array<mapCommon.CoordinateLatLng> = [
2. {
3. // 输入香港坐标和WGS84坐标系，若当前地图站点使用GCJ02坐标系，返回GCJ02坐标系和转换后的香港坐标（输入的坐标转换为GCJ02坐标系）
4. coordinateType: mapCommon.CoordinateType.WGS84,
5. location: { latitude: 22.280556, longitude: 114.984000 }
6. }
7. ];
8. // 包含await的外层方法需要添加async关键字
9. let arr: Array<mapCommon.CoordinateLatLng> = await map.rectifyCoordinate(this.getUIContext().getHostContext(), locations);
```
