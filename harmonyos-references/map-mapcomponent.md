---
title: MapComponent（地图组件）-ArkTS组件-Map Kit（地图服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-mapcomponent
generated: '2025-10-18 18:23:11'
---

本模块提供Map组件，您需要提供mapOptions和回调，通过回调获取MapComponentController对象。

**起始版本：**4.1.0(11)

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { MapComponent }
from '@kit.MapKit';
```

## MapComponent

支持设备PhonePC/2in1TabletWearable

MapComponent提供map组件，通过回调获取MapComponentController对象。

**装饰器类型：**@Component

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

**参数**：

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| mapOptions | [mapCommon.MapOptions](map-common.md#section816451553012) | 否 | 否 | 地图初始化参数。 |
| mapCallback | AsyncCallback<[map.MapComponentController](map-map.md#section816451553012)> | 否 | 否 | 回调函数，返回[map.MapComponentController](map-map.md#section816451553012)。 |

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
30. this.mapEventManager = this.mapController.getEventManager();
31. let callback = () => {
32. console.info(this.TAG, `on-mapLoad`);
33. }
34. this.mapEventManager.on("mapLoad", callback);
35. }
36. };
37. }

39. build() {
40. Stack() {
41. // 调用MapComponent组件初始化地图
42. MapComponent({ mapOptions: this.mapOptions, mapCallback: this.callback }).width('100%').height('100%')
43. }.height('100%')
44. }
45. }
```

### build

支持设备PhonePC/2in1TabletWearable

build(): void

struct的默认构造函数，无法直接调用此方法。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本4.1.0(11)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**4.1.0(11)

### customInfoWindow

支持设备PhonePC/2in1TabletWearable

@BuilderParam customInfoWindow: customInfoWindowCallback

自定义信息窗。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| customInfoWindow | [customInfoWindowCallback](map-mapcomponent.md#section1038016522147) | 是 | 自定义信息窗。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { map, mapCommon, MapComponent } from '@kit.MapKit';
2. import { AsyncCallback } from '@kit.BasicServicesKit';
3. import { customInfoWindowCallback } from '@hms.core.map.MapComponent';

5. @Entry
6. @Component
7. struct MarkerDemo {
8. private mapOptions?: mapCommon.MapOptions;
9. private mapController?: map.MapComponentController;
10. private callback?: AsyncCallback<map.MapComponentController>;

12. aboutToAppear(): void {
13. this.mapOptions = {
14. position: {
15. target: {
16. latitude: 32.120750,
17. longitude: 118.788765
18. },
19. zoom: 15
20. }
21. }

23. this.callback = async (err, mapController) => {
24. if (!err) {
25. this.mapController = mapController;
26. let markerOptions: mapCommon.MarkerOptions = {
27. position: {
28. latitude: 32.120750,
29. longitude: 118.788765
30. },
31. clickable: true,
32. // 设置信息窗标题
33. title: "自定义信息窗"
34. };
35. await this.mapController?.addMarker(markerOptions);
36. }
37. }
38. }

40. build() {
41. Stack() {
42. Column() {
43. MapComponent({
44. mapOptions: this.mapOptions,
45. mapCallback: this.callback,
46. // 自定义信息窗
47. customInfoWindow: this.customInfoWindow
48. })
49. .width('100%')
50. .height('100%')
51. }.width('100%')
52. }.height('100%')
53. }

55. // 自定义信息窗BuilderParam
56. @BuilderParam customInfoWindow: customInfoWindowCallback = this.customInfoWindowBuilder;

58. // 自定义信息窗Builder
59. @Builder
60. customInfoWindowBuilder($$: map.MarkerDelegate) {
61. if ($$.marker) {
62. Text($$.marker.getTitle())
63. .width("50%")
64. .height(50)
65. .backgroundColor(Color.Green)
66. .textAlign(TextAlign.Center)
67. .fontColor(Color.Black)
68. .font({ size: 25, weight: 10, style: FontStyle.Italic })
69. .border({
70. width: 3,
71. color: Color.Black,
72. radius: 25,
73. style: BorderStyle.Dashed
74. })
75. }
76. }
77. }
```

## customInfoWindowCallback

支持设备PhonePC/2in1TabletWearable

type customInfoWindowCallback = (markerDelegate: map.MarkerDelegate) => void

自定义信息窗回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Map.Core

**起始版本：**5.0.0(12)

**参数**：

| 参数名 | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| markerDelegate | [map.MarkerDelegate](map-map.md#section1852618491550) | 是 | 用于显示代理的标记。 |
