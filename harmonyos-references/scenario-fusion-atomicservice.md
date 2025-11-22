---
title: atomicService（融合场景化API）-ArkTS API-Scenario Fusion Kit（融合场景服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/scenario-fusion-atomicservice
generated: '2025-10-18 18:58:44'
---

本模块为开发者提供获取系统信息、系统设置等能力。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.AtomicserviceComponent.atomicservice

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { atomicService }
from '@kit.ScenarioFusionKit';
```

## SystemSettingInfo

支持设备PhonePC/2in1TabletTVWearable

该类提供获取系统设置属性的对象。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.AtomicserviceComponent.atomicservice

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| bluetoothEnabled | boolean | 否 | 是 | 蓝牙系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| locationEnabled | boolean | 否 | 是 | 地理位置的系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| wifiEnabled | boolean | 否 | 是 | Wi-Fi 的系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| deviceOrientation | string | 否 | 是 | 设备当前显示的方向。“portrait”表示竖屏，“landscape”表示横屏。 |

## SystemInfo

支持设备PhonePC/2in1TabletTVWearable

该类提供获取系统信息属性的对象。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.AtomicserviceComponent.atomicservice

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| brand | string | 否 | 是 | 设备品牌名称。 |
| deviceModel | string | 否 | 是 | 设备类型。 |
| screenWidth | number | 否 | 是 | 屏幕的宽度，单位px。 |
| screenHeight | number | 否 | 是 | 屏幕的高度，单位px。 |
| statusBarHeight | number | 否 | 是 | 状态栏的高度，单位px。 |
| screenSafeArea | [window.AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 是 | 竖屏正方向下的安全区域。 |
| language | string | 否 | 是 | 系统语言。 |
| osFullName | string | 否 | 是 | 系统版本。 |
| fontSizeSetting | number | 否 | 是 | 显示设备逻辑像素的密度，代表物理像素与逻辑像素的缩放系数，计算方式为：  该参数为浮点数，受[densityDPI](js-apis-display.md#display)范围限制，取值范围在[0.5，4.0]。一般取值1.0、3.0等，实际取值取决于不同设备提供的[densityDPI](js-apis-display.md#display)。 |
| sdkApiVersion | number | 否 | 是 | 系统软件API版本。 |
| bluetoothEnabled | boolean | 否 | 是 | 蓝牙系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| locationEnabled | boolean | 否 | 是 | 地理位置的系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| wifiEnabled | boolean | 否 | 是 | Wi-Fi 的系统开关。“true”表示开关已打开，“false”表示开关已关闭。 |
| deviceOrientation | string | 否 | 是 | 设备当前显示的方向。“portrait”表示竖屏，“landscape”表示横屏。 |
| theme | [ColorMode](js-apis-app-ability-configurationconstant.md#colormode) | 否 | 是 | 深浅色模式，可选值为：  - ColorMode.LIGHT：浅色模式；  - ColorMode.DARK：深色模式。 |
| windowWidth | number | 否 | 是 | 可使用窗口宽度，单位px，该参数应为整数。 |
| windowHeight | number | 否 | 是 | 可使用窗口高度，单位px，该参数应为整数。 |

## SystemInfoType

支持设备PhonePC/2in1TabletTVWearable

type SystemInfoType = 'brand' | 'deviceModel' | 'screenWidth' | 'screenHeight' | 'statusBarHeight'

| 'screenSafeArea' | 'language' | 'osFullName' | 'fontSizeSetting' | 'sdkApiVersion' | 'bluetoothEnabled'

| 'locationEnabled' | 'wifiEnabled' | 'deviceOrientation' | 'theme' | 'windowWidth' | 'windowHeight'

系统信息属性取值类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.AtomicserviceComponent.atomicservice

**设备行为差异：**对于5.0.0(12)版本，该接口在Phone、Tablet、2in1中可正常调用，在其他设备类型中返回801错误码。对于5.1.0(18)及之后版本，该接口在Phone、Tablet、2in1、Wearable、TV中可正常调用，在其他设备类型中返回801错误码。

**起始版本：**5.0.0(12)

| 类型 | 说明 |
| --- | --- |
| 'brand' | 设备品牌名称。 |
| 'deviceModel' | 设备类型。 |
| 'screenWidth' | 屏幕的宽度。 |
| 'screenHeight' | 屏幕的高度。 |
| 'statusBarHeight' | 状态栏的高度。 |
| 'screenSafeArea' | 竖屏正方向下的安全区域。 |
| 'language' | 系统语言。 |
| 'osFullName' | 系统版本。 |
| 'fontSizeSetting' | 显示设备逻辑像素的密度，代表物理像素与逻辑像素的缩放系数，计算方式为：  该参数为浮点数，受[densityDPI](js-apis-display.md#display)范围限制，取值范围在[0.5，4.0]。一般取值1.0、3.0等，实际取值取决于不同设备提供的[densityDPI](js-apis-display.md#display)。 |
| 'sdkApiVersion' | 系统软件API版本。 |
| 'bluetoothEnabled' | 蓝牙系统开关。 |
| 'locationEnabled' | 地理位置的系统开关。 |
| 'wifiEnabled' | Wi-Fi 的系统开关。 |
| 'deviceOrientation' | 设备当前显示的方向。 |
| 'theme' | 系统主题（深色、浅色模式）。 |
| 'windowWidth' | 可使用窗口宽度。 |
| 'windowHeight' | 可使用窗口高度。 |

## SystemSettingType

支持设备PhonePC/2in1TabletTVWearable

type SystemSettingType = 'bluetoothEnabled' | 'locationEnabled' | 'wifiEnabled' | 'deviceOrientation'

系统设置属性取值类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.AtomicserviceComponent.atomicservice

**设备行为差异：**对于5.0.0(12)版本，该接口在Phone、Tablet、2in1中可正常调用，在其他设备类型中返回801错误码。对于5.1.0(18)及之后版本，该接口在Phone、Tablet、2in1、Wearable、TV中可正常调用，在其他设备类型中返回801错误码。

**起始版本：**5.0.0(12)

| 类型 | 说明 |
| --- | --- |
| 'bluetoothEnabled' | 蓝牙系统开关。 |
| 'locationEnabled' | 地理位置的系统开关。 |
| 'wifiEnabled' | Wi-Fi 的系统开关。 |
| 'deviceOrientation' | 设备当前显示的方向。 |

## getSystemInfoSync

支持设备PhonePC/2in1TabletTVWearable

getSystemInfoSync(properties?: Array<SystemInfoType>): SystemInfo

调用该方法获取设备、网络状态、屏幕、语言、主题等系统信息。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.AtomicserviceComponent.atomicservice

**设备行为差异：**对于5.0.0(12)版本，该接口在Phone、Tablet、2in1中可正常调用，在其他设备类型中返回801错误码。对于5.1.0(18)及之后版本，该接口在Phone、Tablet、2in1、Wearable、TV中可正常调用，在其他设备类型中返回801错误码。

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| properties | Array<[SystemInfoType](scenario-fusion-atomicservice.md#section994220537517)> | 否 | 获取设备、网络状态、屏幕、语言、主题等系统信息的请求对象。  说明  - 使用5.0.1(13)及以上版本时不需要配置Wi-Fi权限、蓝牙权限。 - 获取Wi-Fi信息需要配置权限[ohos.permission.GET_WIFI_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionget_wifi_info)。 - 获取蓝牙开启状态需要配置权限[ohos.permission.ACCESS_BLUETOOTH](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionaccess_bluetooth)。 - 获取用户程序访问控制权限可参考[程序访问控制管理](js-apis-abilityaccessctrl.md#requestpermissionsfromuser9)。 - 定位信息不支持在TV设备上获取。 |

注意

在多线程中调用getSystemInfoSync接口时，请勿获取theme、windowWidth、windowHeight、statusBarHeight和screenSafeArea的信息，可能会导致程序崩溃。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SystemInfo](scenario-fusion-atomicservice.md#section6926144111527) | 返回[SystemInfo](scenario-fusion-atomicservice.md#section6926144111527)对象。  说明  getSystemInfoSync接口不支持获取windowWidth、windowHeight、statusBarHeight和screenSafeArea属性，如需获取可使用[getSystemInfo](scenario-fusion-atomicservice.md#section17779133174510)接口。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { atomicService } from '@kit.ScenarioFusionKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. let stateArray: Array<atomicService.SystemInfoType> =
5. ['brand', 'deviceModel', 'screenWidth', 'screenHeight', 'language', 'osFullName', 'fontSizeSetting',
6. 'sdkApiVersion', 'bluetoothEnabled', 'wifiEnabled', 'locationEnabled', 'deviceOrientation', 'theme'];
7. try {
8. let data = atomicService.getSystemInfoSync(stateArray);
9. hilog.info(0x0000, 'testTag', 'succeeded in getting system info');
10. let brand: string | undefined = data.brand;
11. let deviceModel: string | undefined = data.deviceModel;
12. let screenWidth: number | undefined = data.screenWidth;
13. let screenHeight: number | undefined = data.screenHeight;
14. let language: string | undefined = data.language;
15. let osFullName: string | undefined = data.osFullName;
16. let fontSizeSetting: number | undefined = data.fontSizeSetting;
17. let sdkApiVersion: number | undefined = data.sdkApiVersion;
18. let bluetoothEnabled: boolean | undefined = data.bluetoothEnabled;
19. let wifiEnabled: boolean | undefined = data.wifiEnabled;
20. let locationEnabled: boolean | undefined = data.locationEnabled;
21. let deviceOrientation: string | undefined = data.deviceOrientation;
22. let theme: ColorMode | undefined = data.theme;
23. } catch (error) {
24. hilog.error(0x0000, 'testTag', 'failReason: %{public}d %{public}s', error.code, error.message);
25. }
```

## getSystemInfo

支持设备PhonePC/2in1TabletTVWearable

getSystemInfo(properties?: Array<SystemInfoType>): Promise<SystemInfo>

调用该方法获取设备、网络状态、屏幕、语言、主题等系统信息，使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.AtomicserviceComponent.atomicservice

**设备行为差异：**对于5.0.0(12)版本，该接口在Phone、Tablet、2in1中可正常调用，在其他设备类型中返回801错误码。对于5.1.0(18)及之后版本，该接口在Phone、Tablet、2in1、Wearable、TV中可正常调用，在其他设备类型中返回801错误码。

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| properties | Array<[SystemInfoType](scenario-fusion-atomicservice.md#section994220537517)> | 否 | 获取设备、网络状态、屏幕、语言、主题等系统信息的请求对象。  说明  - 使用5.0.1(13)及以上版本时不需要配置Wi-Fi权限、蓝牙权限。 - 获取Wi-Fi信息需要配置权限[ohos.permission.GET_WIFI_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionget_wifi_info)。 - 获取蓝牙开启状态需要配置权限[ohos.permission.ACCESS_BLUETOOTH](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionaccess_bluetooth)。 - 获取用户程序访问控制权限可参考[程序访问控制管理](js-apis-abilityaccessctrl.md#requestpermissionsfromuser9)。 - 定位信息不支持在TV设备上获取。 |

注意

在多线程中调用getSystemInfo接口时，请勿获取theme、windowWidth、windowHeight、statusBarHeight和screenSafeArea的信息，可能会导致程序崩溃。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[SystemInfo](scenario-fusion-atomicservice.md#section6926144111527)> | Promise对象，返回[SystemInfo](scenario-fusion-atomicservice.md#section6926144111527)对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { atomicService } from '@kit.ScenarioFusionKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { window } from '@kit.ArkUI';

6. let stateArray: Array<atomicService.SystemInfoType> =
7. ['brand', 'deviceModel', 'screenWidth', 'screenHeight', 'statusBarHeight', 'screenSafeArea', 'language', 'osFullName',
8. 'fontSizeSetting', 'sdkApiVersion', 'bluetoothEnabled', 'wifiEnabled', 'locationEnabled', 'deviceOrientation',
9. 'theme', 'windowWidth', 'windowHeight'];
10. try {
11. atomicService.getSystemInfo(stateArray).then((data: atomicService.SystemInfo) => {
12. hilog.info(0x0000, 'testTag', 'succeeded in getting system info asynchronously');
13. let brand: string | undefined = data.brand;
14. let deviceModel: string | undefined = data.deviceModel;
15. let screenWidth: number | undefined = data.screenWidth;
16. let screenHeight: number | undefined = data.screenHeight;
17. let statusBarHeight: number | undefined = data.statusBarHeight;
18. let screenSafeArea: window.AvoidArea | undefined = data.screenSafeArea;
19. let language: string | undefined = data.language;
20. let osFullName: string | undefined = data.osFullName;
21. let fontSizeSetting: number | undefined = data.fontSizeSetting;
22. let sdkApiVersion: number | undefined = data.sdkApiVersion;
23. let bluetoothEnabled: boolean | undefined = data.bluetoothEnabled;
24. let wifiEnabled: boolean | undefined = data.wifiEnabled;
25. let locationEnabled: boolean | undefined = data.locationEnabled;
26. let deviceOrientation: string | undefined = data.deviceOrientation;
27. let theme: ColorMode | undefined = data.theme;
28. let windowWidth: number | undefined = data.windowWidth;
29. let windowHeight: number | undefined = data.windowHeight;
30. }).catch((error: BusinessError) => {
31. hilog.error(0x0000, 'testTag', 'Promise error: %{public}d %{public}s', error.code, error.message);
32. })
33. } catch (error) {
34. hilog.error(0x0000, 'testTag', 'failReason: %{public}d %{public}s', error.code, error.message);
35. }
```

## getSystemSetting

支持设备PhonePC/2in1TabletTVWearable

getSystemSetting(properties?: Array<SystemSettingType>): SystemSettingInfo

调用该方法获取系统设置属性，包括蓝牙、位置、Wi-Fi状态和设备方向信息。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.AtomicserviceComponent.atomicservice

**设备行为差异：**对于5.0.0(12)版本，该接口在Phone、Tablet、2in1中可正常调用，在其他设备类型中返回801错误码。对于5.1.0(18)及之后版本，该接口在Phone、Tablet、2in1、Wearable、TV中可正常调用，在其他设备类型中返回801错误码。

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| properties | Array<[SystemSettingType](scenario-fusion-atomicservice.md#section11423195912475)> | 否 | 获取蓝牙、定位、Wi-Fi开关，以及设备方向等系统信息的请求对象。  说明  - 使用5.0.1(13)及以上版本时不需要配置Wi-Fi权限、蓝牙权限。 - 获取Wi-Fi信息需要配置权限[ohos.permission.GET_WIFI_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionget_wifi_info)。 - 获取蓝牙开启状态需要配置权限[ohos.permission.ACCESS_BLUETOOTH](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionaccess_bluetooth)。 - 获取用户程序访问控制权限可参考[程序访问控制管理](js-apis-abilityaccessctrl.md#requestpermissionsfromuser9)。 - 定位信息不支持在TV设备上获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SystemSettingInfo](scenario-fusion-atomicservice.md#section53111326141919) | 返回[SystemSettingInfo](scenario-fusion-atomicservice.md#section53111326141919)对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { atomicService } from '@kit.ScenarioFusionKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. let stateArray: Array<atomicService.SystemSettingType> =
5. ['bluetoothEnabled', 'locationEnabled', 'deviceOrientation', 'wifiEnabled'];
6. try {
7. let data = atomicService.getSystemSetting(stateArray);
8. hilog.info(0x0000, 'testTag', 'succeeded in getting system setting info');
9. let bluetoothEnabled: boolean | undefined = data.bluetoothEnabled;
10. let locationEnabled: boolean | undefined = data.locationEnabled;
11. let deviceOrientation: string | undefined = data.deviceOrientation;
12. let wifiEnabled: boolean | undefined = data.wifiEnabled;
13. } catch (error) {
14. hilog.error(0x0001, 'testTag', 'failReason: %{public}d %{public}s', error.code, error.message);
15. }
```
