---
title: '@ohos.enterprise.systemManager （系统管理）-ArkTS API-MDM Kit（企业设备管理服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-systemmanager
generated: '2025-10-18 12:15:46'
---

本模块提供系统管理能力。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

本模块接口仅对设备管理应用开放，且调用接口前需激活设备管理应用，具体请参考[MDM Kit开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-guide)。

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager }
from '@kit.MDMKit';
```

## systemManager.setNTPServer

支持设备PhonePC/2in1Tablet

setNTPServer(admin: Want, server: string): void

设置NTP时间服务器。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| server | string | 是 | NTP服务器地址（以","分隔，如"ntpserver1.com,ntpserver2.com"。最大长度96字节，包括结束符）。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. // 需根据实际情况进行替换
10. let server: string = "ntpserver.com";
11. try {
12. systemManager.setNTPServer(wantTemp, server);
13. console.info('Succeeded in setting NTPserver.');
14. } catch (err) {
15. console.error(`Failed to set ntp server. Code is ${err.code}, message is ${err.message}`);
16. }
```

## systemManager.getNTPServer

支持设备PhonePC/2in1Tablet

getNTPServer(admin: Want): string

获取NTP时间服务器信息。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | string对象，返回NTP时间服务器信息。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@ohos.base';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. try {
11. systemManager.getNTPServer(wantTemp);
12. console.info('Succeeded in getting NTP server.');
13. } catch (err) {
14. console.error(`Failed to get ntp server. Code is ${err.code}, message is ${err.message}`);
15. }
```

## systemManager.setOtaUpdatePolicy

支持设备PhonePC/2in1Tablet

setOtaUpdatePolicy(admin: Want, policy: OtaUpdatePolicy): void

设置升级策略。内网升级场景下，需要先调用[systemManager.notifyUpdatePackages](js-apis-enterprise-systemmanager.md#systemmanagernotifyupdatepackages)接口通知系统更新包，再调用该接口设置升级策略。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| policy | [OtaUpdatePolicy](js-apis-enterprise-systemmanager.md#otaupdatepolicy) | 是 | 升级策略。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. // 默认升级策略
10. let otaUpdatePolicy1: systemManager.OtaUpdatePolicy = {
11. "policyType": systemManager.PolicyType.DEFAULT,
12. "version": "version_1.0.0.0",
13. };
14. try {
15. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy1);
16. console.info('Succeeded in setting ota update policy.');
17. } catch (err) {
18. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
19. }
20. // 禁止升级
21. let otaUpdatePolicy2: systemManager.OtaUpdatePolicy = {
22. "policyType": systemManager.PolicyType.PROHIBIT,
23. "version": "version_1.0.0.1",
24. };
25. try {
26. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy2);
27. console.info('Succeeded in setting ota update policy.');
28. } catch (err) {
29. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
30. }
31. // 强制升级
32. let otaUpdatePolicy3: systemManager.OtaUpdatePolicy = {
33. "policyType": systemManager.PolicyType.UPDATE_TO_SPECIFIC_VERSION,
34. "version": "version_1.0.0.2",
35. "latestUpdateTime": 1716343200, // 时间戳
36. };
37. try {
38. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy3);
39. console.info('Succeeded in setting ota update policy.');
40. } catch (err) {
41. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
42. }
43. // 指定时间窗口升级
44. let otaUpdatePolicy4: systemManager.OtaUpdatePolicy = {
45. "policyType": systemManager.PolicyType.WINDOWS,
46. "version": "version_1.0.0.3",
47. "installStartTime": 1716281049, // // 时间戳
48. "installEndTime": 1716343200, // // 时间戳
49. };
50. try {
51. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy4);
52. console.info('Succeeded in setting ota update policy.');
53. } catch (err) {
54. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
55. }
56. // 延迟升级
57. let otaUpdatePolicy5: systemManager.OtaUpdatePolicy = {
58. "policyType": systemManager.PolicyType.POSTPONE,
59. "version": "version_1.0.0.4",
60. "delayUpdateTime": 5, // 单位（小时）
61. };
62. try {
63. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy5);
64. console.info('Succeeded in setting ota update policy.');
65. } catch (err) {
66. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
67. }
68. // 禁用公网升级
69. let otaUpdatePolicy6: systemManager.OtaUpdatePolicy = {
70. "policyType": systemManager.PolicyType.DEFAULT,
71. "version": "version_1.0.0.5",
72. "disableSystemOtaUpdate": true,
73. };
74. try {
75. systemManager.setOtaUpdatePolicy(wantTemp, otaUpdatePolicy6);
76. console.info('Succeeded in setting ota update policy.');
77. } catch (err) {
78. console.error(`Failed to set ota update policy. Code is ${err.code}, message is ${err.message}`);
79. }
```

## systemManager.getOtaUpdatePolicy

支持设备PhonePC/2in1Tablet

getOtaUpdatePolicy(admin: Want): OtaUpdatePolicy

查询升级策略。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [OtaUpdatePolicy](js-apis-enterprise-systemmanager.md#otaupdatepolicy) | OtaUpdatePolicy对象，返回升级策略。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. try {
10. let policy: systemManager.OtaUpdatePolicy= systemManager.getOtaUpdatePolicy(wantTemp);
11. console.info(`Succeeded in getting update policy: ${JSON.stringify(policy)}`);
12. } catch (err) {
13. console.error(`Failed to get update policy. Code is ${err.code}, message is ${err.message}`);
14. }
```

## systemManager.notifyUpdatePackages

支持设备PhonePC/2in1Tablet

notifyUpdatePackages(admin: Want, packageInfo: UpdatePackageInfo): Promise<void>

通知系统更新包信息。内网升级场景下，需要先调用该接口通知系统更新包，再调用[systemManager.setOtaUpdatePolicy](js-apis-enterprise-systemmanager.md#systemmanagersetotaupdatepolicy)设置升级策略。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| packageInfo | [UpdatePackageInfo](js-apis-enterprise-systemmanager.md#updatepackageinfo) | 是 | 系统更新包信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。当通知系统更新包失败时会抛出错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9201004 | The update packages do not exist or analyzing failed. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Want } from '@kit.AbilityKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. let notify: systemManager.NotifyDescription = {
11. // 需根据实际情况进行替换
12. "installTips": "installTips",
13. "installTipsDetail": "installTips detail"
14. };
15. let description: systemManager.PackageDescription = {
16. // 需根据实际情况进行替换
17. "notify": notify
18. };
19. let updatePackages: Array<systemManager.Package> = [{
20. // 需根据实际情况进行替换
21. "type": systemManager.PackageType.FIRMWARE,
22. "path": "path",
23. "fd": 60
24. }];
25. let updatePackageInfo: systemManager.UpdatePackageInfo = {
26. // 需根据实际情况进行替换
27. "version" : "1.0",
28. "packages" : updatePackages,
29. "description" : description
30. };
31. systemManager.notifyUpdatePackages(wantTemp, updatePackageInfo).then(() => {
32. console.info('Succeeded in notifying update packages.');
33. }).catch ((error: BusinessError) => {
34. console.error(`Failed to notify update packages. Code is ${error.code},message is ${error.message}`);
35. });
```

## systemManager.getUpdateResult

支持设备PhonePC/2in1Tablet

getUpdateResult(admin: Want, version: string): Promise<UpdateResult>

获取系统更新结果。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| version | string | 是 | 更新包版本号。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[UpdateResult](js-apis-enterprise-systemmanager.md#updateresult)> | Promise对象，返回系统更新结果。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Want } from '@kit.AbilityKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. systemManager.getUpdateResult(wantTemp, "1.0").then((result:systemManager.UpdateResult) => {
11. console.info(`Succeeded in getting update result: ${JSON.stringify(result)}`);
12. }).catch((error: BusinessError) => {
13. console.error(`Get update result failed. Code is ${error.code},message is ${error.message}`);
14. });
```

## systemManager.getUpdateAuthData19+

支持设备PhonePC/2in1Tablet

getUpdateAuthData(admin: Want): Promise<string>

获取系统更新的鉴权数据，用于校验系统更新信息。使用Promise异步回调。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回系统更新的鉴权数据。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { Want } from '@kit.AbilityKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. systemManager.getUpdateAuthData(wantTemp).then((result: string) => {
11. console.info(`Succeeded in getting update auth data: ${JSON.stringify(result)}`);
12. }).catch((error: BusinessError) => {
13. console.error(`Get update auth data failed. Code is ${error.code},message is ${error.message}`);
14. });
```

## systemManager.addDisallowedNearLinkProtocols20+

支持设备PhonePC/2in1Tablet

addDisallowedNearLinkProtocols(admin: Want, protocols: Array<NearLinkProtocol>, accountId: number): void

为指定用户添加禁用的星闪协议名单。NearLink Kit（星闪服务）提供一种低功耗、高速率的短距离通信服务，支持星闪设备之间的连接、数据交互。具体请参考[NearLink Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/nearlink-introduction)。本接口对键盘、手写笔等系统服务和系统应用不生效。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| protocols | Array<[NearLinkProtocol](js-apis-enterprise-systemmanager.md#nearlinkprotocol20)> | 是 | 星闪协议列表。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。  accountId可以通过[getOsAccountLocalId](js-apis-osaccount.md#getosaccountlocalid9)等接口来获取。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200012 | Parameter verification failed. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. // 需根据实际情况进行替换
11. let protocols: systemManager.NearLinkProtocol[] = [systemManager.NearLinkProtocol.SSAP,
12. systemManager.NearLinkProtocol.DATA_TRANSFER];

14. // 需根据实际情况进行替换
15. let accountId: number = 100;

17. try {
18. systemManager.addDisallowedNearLinkProtocols(wantTemp, protocols, accountId);
19. console.info('Succeeded in adding the disabled Starlink protocol list for the specified user.');
20. } catch (err) {
21. console.error(`Failed to add the disabled Starlink protocol list for the specified user. Code is ${err.code}, message is ${err.message}`);
22. }
```

## systemManager.removeDisallowedNearLinkProtocols20+

支持设备PhonePC/2in1Tablet

removeDisallowedNearLinkProtocols(admin: Want, protocols: Array<NearLinkProtocol>, accountId: number): void

为指定用户移除禁用的星闪协议名单。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| protocols | Array<[NearLinkProtocol](js-apis-enterprise-systemmanager.md#nearlinkprotocol20)> | 是 | 星闪协议列表。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。  accountId可以通过[getOsAccountLocalId](js-apis-osaccount.md#getosaccountlocalid9)等接口来获取。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200012 | Parameter verification failed. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. // 需根据实际情况进行替换
11. let protocols: systemManager.NearLinkProtocol[] = [systemManager.NearLinkProtocol.SSAP,
12. systemManager.NearLinkProtocol.DATA_TRANSFER];

14. // 需根据实际情况进行替换
15. let accountId: number = 100;
16. try {
17. systemManager.removeDisallowedNearLinkProtocols(wantTemp, protocols, accountId);
18. console.info('Succeeded in removing the disabled Starlink protocol list for the specified user.');
19. } catch (err) {
20. console.error(`Failed to remove the disabled Starlink protocol list for the specified user. Code is ${err.code}, message is ${err.message}`);
21. }
```

## systemManager.getDisallowedNearLinkProtocols20+

支持设备PhonePC/2in1Tablet

getDisallowedNearLinkProtocols(admin: Want, accountId: number): Array<NearLinkProtocol>

获取指定用户下禁用的星闪协议名单。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。  accountId可以通过[getOsAccountLocalId](js-apis-osaccount.md#getosaccountlocalid9)等接口来获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[NearLinkProtocol](js-apis-enterprise-systemmanager.md#nearlinkprotocol20)> | 指定用户下禁用的星闪协议名单。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. // 需根据实际情况进行替换
11. let accountId: number = 100;

13. try {
14. let result: systemManager.NearLinkProtocol[] = systemManager.getDisallowedNearLinkProtocols(wantTemp, accountId);
15. console.info(`Succeeded in querying the disabled Starlink protocol list for the specified user: ${result}`);
16. } catch (err) {
17. console.error(`Failed to query the disabled Starlink protocol list for the specified user. Code is ${err.code}, message is ${err.message}`);
18. }
```

## systemManager.setInstallLocalEnterpriseAppEnabled20+

支持设备PhonePC/2in1Tablet

setInstallLocalEnterpriseAppEnabled(admin: Want, isEnable: boolean): void

设置是否支持本地安装企业应用。设置为支持安装后，具备本地安装能力的PC/2in1设备可本地双击应用安装包，安装签名证书分发类型为enterprise_normal的企业应用。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| isEnable | boolean | 是 | 是否支持本地安装企业应用。true表示支持，false表示不支持。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. // 需根据实际情况进行替换
10. let isEnable: boolean = true;
11. try {
12. systemManager.setInstallLocalEnterpriseAppEnabled(wantTemp, isEnable);
13. console.info('Succeeded in setting InstallLocalEnterpriseAppEnabled.');
14. } catch (err) {
15. console.error(`Failed to set installLocalEnterpriseAppEnabled. Code is ${err.code}, message is ${err.message}`);
16. }
```

## systemManager.getInstallLocalEnterpriseAppEnabled20+

支持设备PhonePC/2in1Tablet

getInstallLocalEnterpriseAppEnabled(admin: Want): boolean

查询是否支持本地安装企业应用。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否支持本地安装企业应用，true为支持，false为不支持。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. try {
10. let isEnable: boolean = systemManager.getInstallLocalEnterpriseAppEnabled(wantTemp);
11. console.info('Succeeded in getting installLocalEnterpriseAppEnabled.');
12. } catch (err) {
13. console.error(`Failed to get installLocalEnterpriseAppEnabled. Code is ${err.code}, message is ${err.message}`);
14. }
```

## systemManager.setAutoUnlockAfterReboot20+

支持设备PhonePC/2in1Tablet

setAutoUnlockAfterReboot(admin: Want, isAllowed: boolean): void

设置设备重启自动解锁，仅针对无锁屏密码设备生效。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| isAllowed | boolean | 是 | true表示设备重启后自动解锁，false表示设备重启后不自动解锁。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Want } from '@kit.AbilityKit';
2. import { systemManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let isAllowed: boolean = true;
10. try {
11. systemManager.setAutoUnlockAfterReboot(wantTemp, isAllowed);
12. console.info('Succeeded in setting setAutoUnlockAfterReboot.');
13. } catch (err) {
14. console.error(`Failed to set auto unlock after reboot. Code is ${err.code}, message is ${err.message}`);
15. }
```

## systemManager.getAutoUnlockAfterReboot20+

支持设备PhonePC/2in1Tablet

getAutoUnlockAfterReboot(admin: Want): boolean

获取设备是否重启自动解锁。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_SYSTEM

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true表示设备重启后自动解锁，返回false表示设备重启后不自动解锁。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Want } from '@kit.AbilityKit';
2. import { systemManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. try {
10. systemManager.getAutoUnlockAfterReboot(wantTemp);
11. console.info('Succeeded in getting auto unlock after reboot.');
12. } catch (err) {
13. console.error(`Failed to get auto unlock after reboot. Code is ${err.code}, message is ${err.message}`);
14. }
```

## SystemUpdateInfo

支持设备PhonePC/2in1Tablet

待更新的系统版本信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| versionName | string | 否 | 否 | 待更新的系统版本名称。 |
| firstReceivedTime | number | 否 | 否 | 第一次收到系统更新包的时间。 |
| packageType | string | 否 | 否 | 待更新的系统更新包类型。 |

## OtaUpdatePolicy

支持设备PhonePC/2in1Tablet

升级策略。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| policyType | [PolicyType](js-apis-enterprise-systemmanager.md#policytype) | 否 | 否 | 表示升级策略类型。 |
| version | string | 否 | 否 | 表示待升级软件版本号。 |
| latestUpdateTime | number | 否 | 是 | 表示最晚升级时间（时间戳）。 |
| delayUpdateTime | number | 否 | 是 | 表示延迟升级时间（单位：小时）。 |
| installStartTime | number | 否 | 是 | 表示指定安装窗口起始时间（时间戳）。 |
| installEndTime | number | 否 | 是 | 表示指定安装窗口结束时间（时间戳）。 |
| disableSystemOtaUpdate20+ | boolean | 否 | 是 | 表示是否禁用在公网环境下升级。true表示禁用公网升级，false表示不禁用公网升级。如果作为[systemManager.setOtaUpdatePolicy](js-apis-enterprise-systemmanager.md#systemmanagersetotaupdatepolicy)的入参，该字段可缺省，缺省时保持当前配置不变。当前配置可通过[systemManager.getOtaUpdatePolicy](js-apis-enterprise-systemmanager.md#systemmanagergetotaupdatepolicy)接口获取。禁用公网升级后，可以采用内网升级。推荐使用[restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)禁用公网升级。 |

## PolicyType

支持设备PhonePC/2in1Tablet

升级策略类型枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DEFAULT | 0 | 默认升级策略。周期提示用户，用户确认后升级。 |
| PROHIBIT | 1 | 禁止升级策略。 |
| UPDATE_TO_SPECIFIC_VERSION | 2 | 强制升级策略。需指定最晚升级时间（latestUpdateTime）参数。 |
| WINDOWS | 3 | 指定时间窗口升级策略。需指定时间窗口参数（installStartTime、installEndTime）。 |
| POSTPONE | 4 | 延迟升级策略。延迟指定时间（delayUpdateTime）后进入DEFAULT模式，周期提示用户升级。 |

## UpdatePackageInfo

支持设备PhonePC/2in1Tablet

系统更新包信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| version | string | 否 | 否 | 系统更新包版本号。 |
| packages | Array<[Package](js-apis-enterprise-systemmanager.md#package)> | 否 | 否 | 系统更新包详情。 |
| description | [PackageDescription](js-apis-enterprise-systemmanager.md#packagedescription) | 否 | 是 | 系统更新包描述信息。 |
| authInfo19+ | string | 否 | 是 | 系统更新包的鉴权信息。 |

## Package

支持设备PhonePC/2in1Tablet

系统更新包详情。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [PackageType](js-apis-enterprise-systemmanager.md#packagetype) | 否 | 否 | 系统更新包类型。 |
| path | string | 否 | 否 | 系统更新包文件路径。若传入fd参数，该参数传入更新包文件名。 |
| fd | number | 否 | 是 | 系统更新包文件句柄。当前不支持只传入path参数，需要传入fd。 |

## PackageDescription

支持设备PhonePC/2in1Tablet

系统更新包描述信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| notify | [NotifyDescription](js-apis-enterprise-systemmanager.md#notifydescription) | 否 | 是 | 企业自定义更新通知说明。 |

## NotifyDescription

支持设备PhonePC/2in1Tablet

企业自定义更新通知说明。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| installTips | string | 否 | 是 | 企业自定义更新提示。 |
| installTipsDetail | string | 否 | 是 | 企业自定义更新提示详情。 |

## UpdateResult

支持设备PhonePC/2in1Tablet

系统更新结果信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| version | string | 否 | 否 | 系统当前版本号。 |
| status | [UpdateStatus](js-apis-enterprise-systemmanager.md#updatestatus) | 否 | 否 | 系统更新状态。 |
| errorInfo | [ErrorInfo](js-apis-enterprise-systemmanager.md#errorinfo) | 否 | 否 | 系统更新错误信息。 |

## ErrorInfo

支持设备PhonePC/2in1Tablet

系统更新错误信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| code | number | 否 | 否 | 错误码。 |
| message | string | 否 | 否 | 错误描述信息。 |

## PackageType

支持设备PhonePC/2in1Tablet

系统更新包类型。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FIRMWARE | 1 | 固件。 |

## UpdateStatus

支持设备PhonePC/2in1Tablet

系统更新状态。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NO_UPDATE_PACKAGE | -4 | 指定版本系统更新包不存在。 |
| UPDATE_WAITING | -3 | 系统更新包等待安装中。 |
| UPDATING | -2 | 正在更新。 |
| UPDATE_FAILURE | -1 | 更新失败。 |
| UPDATE_SUCCESS | 0 | 更新成功。 |

## NearLinkProtocol20+

支持设备PhonePC/2in1Tablet

星闪协议枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SSAP | 0 | SSAP（SparkLink Service Access Protocol）协议。具体请参考[SSAP协议](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/nearlink-terminology#section79222173354)。 |
| DATA_TRANSFER | 1 | 数据传输协议。具体请参考[Data Transfer协议](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/nearlink-terminology#section6203121773712)。 |
