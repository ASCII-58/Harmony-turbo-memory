---
title: privacyManager（隐私管理服务）-ArkTS API-AppGallery Kit（应用市场服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-privacymanager
generated: '2025-10-18 17:06:10'
---

提供查询隐私链接地址、查询隐私签署状态、停止隐私协议、拉起标准化隐私弹框功能。

说明

调用接口需捕获异常。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { privacyManager }
from '@kit.AppGalleryKit';
```

## AppPrivacyMgmtType

支持设备PhonePC/2in1TabletTV

隐私管理类型的枚举。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNSUPPORTED | 0 | 不支持。 |
| FULL_MODE | 1 | 完整模式。 |

## AppPrivacyResultType

支持设备PhonePC/2in1TabletTV

隐私签署结果类型的枚举。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DISAGREED | 0 | 不同意隐私协议。 |
| FULL_MODE_AGREED | 1 | 同意完整模式。 |
| REQUIRE_RESIGNING_VERSION_UPDATE | 2 | 协议发生变更，需要重新签署协议 |

## AppPrivacyLinkType

支持设备PhonePC/2in1TabletTV

隐私链接类型的枚举。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PRIVACY_STATEMENT_LINK | 1 | 隐私声明链接。 |
| USER_AGREEMENT_LINK | 2 | 用户协议链接。 |

## AppPrivacyType

支持设备PhonePC/2in1TabletTV

隐私类型的枚举。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PRIVACY_AGREEMENT | 1 | 隐私协议。 |
| USER_AGREEMENT | 2 | 用户协议。 |

## AppPrivacyMgmtInfo

支持设备PhonePC/2in1TabletTV

隐私管理信息。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AppPrivacyMgmtType](store-privacymanager.md#section45163241117) | 是 | 否 | 隐私管理类型。 |
| privacyInfo | [AppPrivacyLink](store-privacymanager.md#section1387252994814)[] | 是 | 否 | 隐私链接信息。 |

## AppPrivacyLink

支持设备PhonePC/2in1TabletTV

隐私链接。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AppPrivacyLinkType](store-privacymanager.md#section620013574390) | 是 | 否 | 隐私链接类型。 |
| versionCode | number | 是 | 否 | 协议版本号。 |
| url | string | 是 | 否 | url地址。 |
| id | string | 是 | 否 | 隐私协议id。 |
| name | string | 是 | 是 | 用户协议的名称，当[AppPrivacyLinkType](store-privacymanager.md#section620013574390)为USER_AGREEMENT_LINK时非可选。  说明  **起始版本：**5.0.2(14)。 |

## AppPrivacyResult

支持设备PhonePC/2in1TabletTV

隐私签署结果。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AppPrivacyType](store-privacymanager.md#section1678973094110) | 是 | 否 | 隐私类型。 |
| versionCode | number | 是 | 否 | 协议版本号。 |
| result | [AppPrivacyResultType](store-privacymanager.md#section194882568246) | 是 | 否 | 隐私签署结果。 |
| id | string | 是 | 否 | 隐私协议id。 |
| signingTimestamp | number | 是 | 是 | 隐私签署时间(单位:ms)  说明  **起始版本：**5.0.2(14)  **元服务API**：从版本5.0.2(14)开始，该接口支持在元服务中使用。 |

## ConsentResult

支持设备PhonePC/2in1TabletTV

拉起标准化隐私弹框结果。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.2(14)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| results | [AppPrivacyResult](store-privacymanager.md#section12860134614530)[] | 是 | 否 | 隐私签署结果。 |

## privacyManager.getAppPrivacyMgmtInfo

支持设备PhonePC/2in1TabletTV

getAppPrivacyMgmtInfo(): AppPrivacyMgmtInfo

查询隐私链接信息。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AppPrivacyMgmtInfo](store-privacymanager.md#section1535385414136) | 隐私链接信息。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1006700001 | System internal error. |
| 1006700003 | The application does not use privacy manager service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { privacyManager }
from '@kit.AppGalleryKit';
2. import { hilog }
from '@kit.PerformanceAnalysisKit';
4. try {
5. let appPrivacyManageInfo: privacyManager.AppPrivacyMgmtInfo = privacyManager.getAppPrivacyMgmtInfo();
6. hilog.info(0, 'TAG', "Succeeded in getting AppPrivacyManageInfo type: " + appPrivacyManageInfo["type"]);
7. let privacyLinkInfoArray : privacyManager.AppPrivacyLink[] = appPrivacyManageInfo.privacyInfo;
8. hilog.info(0, 'TAG', "GetAppPrivacyManageInfo size = " + privacyLinkInfoArray.length);
9. for(let i = 0; i < privacyLinkInfoArray.length; i++) {

10. hilog.info(0, 'TAG', "Succeeded in getting AppPrivacyManageInfo type = " + privacyLinkInfoArray[i]["type"] + ", version = " + privacyLinkInfoArray[i]["versionCode"] + ", url = " + privacyLinkInfoArray[i]["url"]);
11. }
12. }
catch (error) {

13. hilog.error(0, 'TAG', "GetAppPrivacyManageInfoPublic exception code: " + error.code + ", exception message: " + error.message);
14. }
```

## privacyManager.getAppPrivacyResult

支持设备PhonePC/2in1TabletTV

getAppPrivacyResult(): AppPrivacyResult[]

查询隐私签署状态。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AppPrivacyResult](store-privacymanager.md#section12860134614530)[] | 隐私签署结果。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1006700001 | System internal error. |
| 1006700003 | The application does not use privacy manager service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { privacyManager }
from '@kit.AppGalleryKit';
2. import { hilog }
from '@kit.PerformanceAnalysisKit';
4. try {
5. let appPrivacyResults: privacyManager.AppPrivacyResult[] = privacyManager.getAppPrivacyResult();
6. hilog.info(0, 'TAG', "Succeeded in getting AppPrivacyResult size = " + appPrivacyResults.length);
7. for(let i = 0; i < appPrivacyResults.length; i++) {

8. hilog.info(0, 'TAG', "Succeeded in getting AppPrivacyResult type = " + appPrivacyResults[i]["type"] + ", version = " + appPrivacyResults[i]["versionCode"] + ", result = "+appPrivacyResults[i]["result"]);
9. }
10. }
catch (error) {

11. hilog.error(0, 'TAG', "GetAppPrivacyResultPublic exception code: " + error.code + ", exception message: " + error.message);
12. }
```

## privacyManager.disableService

支持设备PhonePC/2in1TabletTV

disableService(): void

停止隐私协议。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.0(12)

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1006700001 | System internal error. |
| 1006700002 | The specified service extension connect failed. |
| 1006700003 | The application does not use privacy manager service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { privacyManager } from '@kit.AppGalleryKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. try {
5. privacyManager.disableService();
6. hilog.info(0, 'TAG', "Succeeded in disabling service.");
7. } catch (error) {
8. hilog.error(0, 'TAG', "DisableService exception code: " + error.code + ", exception message: " + error.message);
9. }
```

## privacyManager.requestAppPrivacyConsent

支持设备PhonePC/2in1TabletTV

requestAppPrivacyConsent(context:common.UIAbilityContext):Promise<ConsentResult>

拉起标准化隐私弹框，通过Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.PrivacyManager

**起始版本：**5.0.2(14)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 调用方应用的上下文。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ConsentResult](store-privacymanager.md#section5439151165618)> | Promise对象，返回弹框结果。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1006700001 | System internal error. |
| 1006700003 | The application does not use privacy manager service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { privacyManager }
from '@kit.AppGalleryKit';
2. import { hilog }
from '@kit.PerformanceAnalysisKit';
3. import type { common }
from '@kit.AbilityKit';
4. import { BusinessError }
from '@kit.BasicServicesKit';
6. @Entry
7. @Component
8. struct Index {
9. @State message: string = 'requestAppPrivacyConsent test'

11. build() {

12. Row() {

13. Column() {

14. Text(this.message)
15. .fontSize(50)
16. .fontWeight(FontWeight.Bold)
17. .onClick(() => {
18. try {
19. const uiContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
20. privacyManager.requestAppPrivacyConsent(uiContext).then((consentResult : privacyManager.ConsentResult) => {
21. let appPrivacyResults: privacyManager.AppPrivacyResult[] = consentResult["results"];
22. for(let i = 0; i < appPrivacyResults.length; i++) {

23. hilog.info(0, 'TAG', "GetAppPrivacyResult type = " + appPrivacyResults[i]["type"] + ", version = " + appPrivacyResults[i]["versionCode"] + ", result = " + appPrivacyResults[i]["result"] + ", signingTimeStamp = " + appPrivacyResults[i]["signingTimeStamp"]);
24. }
25. }
).catch((error: BusinessError<Object>) => {
26. hilog.error(0, 'TAG', `requestAppPrivacyConsent failed, Code: ${error.code}
, message: ${error.message}
`);
27. }
);
28. }
catch (error) {

29. hilog.error(0, 'TAG', "requestAppPrivacyConsent exception code: " + error.code + ", exception message: " + error.message);
30. }
31. }
)
32. }
33. .width('100%')
34. }
35. .height('100%')
36. }
37. }
```
