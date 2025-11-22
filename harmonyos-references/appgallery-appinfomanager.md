---
title: appInfoManager（应用元数据管理服务）-ArkTS API-AppGallery Kit（应用市场服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/appgallery-appinfomanager
generated: '2025-10-18 17:06:42'
---

提供查询动态图标信息、选择动态图标、禁用动态图标功能。

说明

调用接口需捕获异常。

**起始版本：**5.0.3(15)

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { appInfoManager }
from '@kit.AppGalleryKit';
```

## DynamicIconInfo

支持设备PhonePC/2in1TabletTVWearable

动态图标信息。

**系统能力：**SystemCapability.AppGalleryService.AppInfoManager

**起始版本：**5.0.3(15)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| iconUrl | string | 是 | 否 | 动态图标链接。 |
| iconId | string | 是 | 否 | 动态图标ID。 |
| enabled | boolean | 是 | 否 | 该动态图标是否正在使用中。true表示当前正在使用中，false表示当前未使用。 |

## appInfoManager.queryDynamicIcons

支持设备PhonePC/2in1TabletTVWearable

queryDynamicIcons(): Promise<DynamicIconInfo[]>

查询动态图标信息。通过Promise异步回调。

**系统能力：**SystemCapability.AppGalleryService.AppInfoManager

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[DynamicIconInfo](appgallery-appinfomanager.md#section1535385414136)[]> | Promise对象，返回动态图标信息。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1006800001 | The specified service extension connect failed. |
| 1006800009 | System internal error. |
| 1006800010 | No dynamic icon data. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appInfoManager }
from '@kit.AppGalleryKit';
2. import { hilog }
from '@kit.PerformanceAnalysisKit';
3. import { BusinessError }
from '@kit.BasicServicesKit';
5. try {
6. appInfoManager.queryDynamicIcons()
7. .then((queryResult: appInfoManager.DynamicIconInfo[]) => {
8. hilog.info(0, 'TAG', "Succeeded in getting DynamicIconInfo size = " + queryResult.length);
9. for(let i = 0; i < queryResult.length; i++) {

10. hilog.info(0, 'TAG', "Succeeded in getting DynamicIconInfo iconUrl = " + queryResult[i]["iconUrl"] + ", iconId = " + queryResult[i]["iconId"] + ", enabled = "+queryResult[i]["enabled"]);
11. }
12. }
).catch((error: BusinessError) => {
13. hilog.error(0, 'TAG', "queryDynamicIcons failed, code: " + error.code + ", exception message: " + error.message);
14. }
);
15. }
catch (error) {

16. hilog.error(0, 'TAG', "queryDynamicIcons exception code: " + error.code + ", exception message: " + error.message);
17. }
```

## appInfoManager.selectDynamicIcon

支持设备PhonePC/2in1TabletTVWearable

selectDynamicIcon(iconId: string): Promise<void>

选择动态图标。通过Promise异步回调。

**系统能力：**SystemCapability.AppGalleryService.AppInfoManager

**起始版本：**5.0.3(15)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| iconId | string | 是 | 动态图标ID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1006800009 | System internal error. |
| 1006800011 | Select dynamic icon failed. |
| 1006800013 | Failed to switch to the custom icon because a custom theme icon is currently in use. |

说明

从版本6.0.0(20)开始，该接口支持返回1006800013错误码。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appInfoManager } from '@kit.AppGalleryKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. try {
6. let iconId: string = 'iconId';
7. appInfoManager.selectDynamicIcon(iconId).then(() => {
8. hilog.info(0, 'TAG', "Succeeded in selecting dynamic icon");
9. }).catch((error: BusinessError) => {
10. hilog.error(0, 'TAG', "selectDynamicIcon failed, code: " + error.code + ", exception message: " + error.message);
11. });
12. } catch (error) {
13. hilog.error(0, 'TAG', "selectDynamicIcon exception code: " + error.code + ", exception message: " + error.message);
14. }
```

## appInfoManager.disableDynamicIcon

支持设备PhonePC/2in1TabletTVWearable

disableDynamicIcon(): Promise<void>

禁用动态图标，恢复默认图标。通过Promise异步回调。

**系统能力：**SystemCapability.AppGalleryService.AppInfoManager

**起始版本：**5.0.3(15)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1006800009 | System internal error. |
| 1006800012 | Disable dynamic icon failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appInfoManager } from '@kit.AppGalleryKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. try {
6. appInfoManager.disableDynamicIcon().then(() => {
7. hilog.info(0, 'TAG', "Succeeded in disabling dynamic icon");
8. }).catch((error: BusinessError) => {
9. hilog.error(0, 'TAG', "disableDynamicIcon failed, code: " + error.code + ", exception message: " + error.message);
10. });
11. } catch (error) {
12. hilog.error(0, 'TAG', "disableDynamicIcon exception code: " + error.code + ", exception message: " + error.message);
13. }
```
