---
title: '@ohos.enterprise.wifiManager（Wi-Fi管理）-ArkTS API-MDM Kit（企业设备管理服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-wifimanager
generated: '2025-10-18 12:15:56'
---

本模块提供企业设备Wi-Fi管理能力，包括查询Wi-Fi开启状态等。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

本模块接口仅对设备管理应用开放，且调用接口前需激活设备管理应用，具体请参考[MDM Kit开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-guide)。

全局通用限制类策略由restrictions统一提供，若要全局禁用Wi-Fi，请参考[@ohos.enterprise.restrictions（限制类策略）](js-apis-enterprise-restrictions.md)。

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { wifiManager }
from '@kit.MDMKit';
```

## wifiManager.isWifiActiveSync

支持设备PhonePC/2in1Tablet

isWifiActiveSync(admin: Want): boolean

查询当前设备Wi-Fi开启状态。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回Wi-Fi开启状态，true表示Wi-Fi开启，false表示Wi-Fi关闭。 |

**错误码**：

以下的错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. bundleName: 'com.example.myapplication',
6. abilityName: 'EntryAbility',
7. };

9. try {
10. let result: boolean = wifiManager.isWifiActiveSync(wantTemp);
11. console.info(`Succeeded in querying whether the wifi is active or not, result : ${result}`);
12. } catch (err) {
13. console.error(`Failed to query whether the wifi is active or not. Code: ${err.code}, message: ${err.message}`);
14. }
```

## wifiManager.setWifiProfileSync

支持设备PhonePC/2in1Tablet

setWifiProfileSync(admin: Want, profile: WifiProfile): void

为当前设备配置Wi-Fi，使连接到指定网络。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| profile | [WifiProfile](js-apis-enterprise-wifimanager.md#wifiprofile) | 是 | Wi-Fi配置信息。 |

**错误码**：

以下的错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let wantTemp: Want = {
6. //需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility',
9. };
10. let profile: wifiManager.WifiProfile = {
11. //需根据实际情况进行替换
12. 'ssid': 'name',
13. 'preSharedKey': 'passwd',
14. 'securityType': wifiManager.WifiSecurityType.WIFI_SEC_TYPE_PSK
15. };

17. try {
18. wifiManager.setWifiProfileSync(wantTemp, profile);
19. console.info('Succeeded in setting wifi profile.');
20. } catch (err) {
21. console.error(`Failed to set wifi profile. Code: ${err.code}, message: ${err.message}`);
22. }
```

## wifiManager.addAllowedWifiList19+

支持设备PhonePC/2in1Tablet

addAllowedWifiList(admin: Want, list: Array<WifiAccessInfo>): void

添加Wi-Fi允许名单。添加允许名单后当前设备仅允许连接该名单下的Wi-Fi。

以下情况下，调用本接口会报策略冲突：

1. 已经通过[setDiallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口禁用了设备Wi-Fi能力。通过[setDiallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)解除Wi-Fi禁用后，可解除冲突。
2. 已经通过[addDisallowedWifiList](js-apis-enterprise-wifimanager.md#wifimanageradddisallowedwifilist19)接口添加了Wi-Fi禁用名单。通过[removeDisallowedWifiList](js-apis-enterprise-wifimanager.md#wifimanagerremovedisallowedwifilist19)移除Wi-Fi禁用名单后，可解除冲突。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| list | Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | 是 | Wi-Fi允许名单数组。数组总长度不能超过200。例如，若当前允许名单数组中已有100个Wi-Fi，则最多支持通过该接口再添加100个。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200010 | A conflict policy has been configured. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let wifiIds: Array<wifiManager.WifiAccessInfo> = [{
11. //需根据实际情况进行替换
12. ssid: "wifi_name",
13. bssid: "68:77:24:77:A6:D8"
14. }];
15. wifiManager.addAllowedWifiList(wantTemp, wifiIds);
16. console.info(`Succeeded in adding allowed wifi list.`);
17. } catch (err) {
18. console.error(`Failed to add allowed wifi list. Code: ${err.code}, message: ${err.message}`);
19. }
```

## wifiManager.removeAllowedWifiList19+

支持设备PhonePC/2in1Tablet

removeAllowedWifiList(admin: Want, list: Array<WifiAccessInfo>): void

移除Wi-Fi允许名单。若移除允许名单中的部分Wi-Fi，则当前设备仅允许连接剩下未移除的Wi-Fi。若移除允许名单中的所有Wi-Fi，则当前设备可以连接任意Wi-Fi。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| list | Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | 是 | 待移除的Wi-Fi允许名单数组。数组总长度不能超过200。 |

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let wifiIds: Array<wifiManager.WifiAccessInfo> = [{
11. //需根据实际情况进行替换
12. ssid: "wifi_name",
13. bssid: "68:77:24:77:A6:D8"
14. }];
15. wifiManager.removeAllowedWifiList(wantTemp, wifiIds);
16. console.info(`Succeeded in removing allowed wifi list.`);
17. } catch (err) {
18. console.error(`Failed to remove allowed wifi list. Code: ${err.code}, message: ${err.message}`);
19. }
```

## wifiManager.getAllowedWifiList19+

支持设备PhonePC/2in1Tablet

getAllowedWifiList(admin: Want): Array<WifiAccessInfo>

获取Wi-Fi允许名单。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | Wi-Fi允许名单数组。 |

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let result: Array<wifiManager.WifiAccessInfo> = wifiManager.getAllowedWifiList(wantTemp);
11. console.info(`Succeeded in getting allowed wifi list. Result: ${JSON.stringify(result)}`);
12. } catch (err) {
13. console.error(`Failed to get allowed wifi list. Code: ${err.code}, message: ${err.message}`);
14. }
```

## wifiManager.addDisallowedWifiList19+

支持设备PhonePC/2in1Tablet

addDisallowedWifiList(admin: Want, list: Array<WifiAccessInfo>): void

添加Wi-Fi禁用名单。添加禁用名单后当前设备不允许连接该名单下的Wi-Fi。

以下情况下，调用本接口会报策略冲突：

1. 已经通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口禁用了设备Wi-Fi能力。通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)解除Wi-Fi禁用后，可解除冲突。
2. 已经通过[addAllowedWifiList](js-apis-enterprise-wifimanager.md#wifimanageraddallowedwifilist19)接口添加了Wi-Fi允许名单。通过[removeAllowedWifiList](js-apis-enterprise-wifimanager.md#wifimanagerremoveallowedwifilist19)移除Wi-Fi允许名单后，可解除冲突。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| list | Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | 是 | Wi-Fi禁用名单数组。数组总长度不能超过200。例如，若当前禁用名单数组中已有100个Wi-Fi，则最多支持通过该接口再添加100个。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200010 | A conflict policy has been configured. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let wifiIds: Array<wifiManager.WifiAccessInfo> = [{
11. //需根据实际情况进行替换
12. ssid: "wifi_name",
13. bssid: "68:77:24:77:A6:D8"
14. }];
15. wifiManager.addDisallowedWifiList(wantTemp, wifiIds);
16. console.info(`Succeeded in adding disallowed wifi list.`);
17. } catch (err) {
18. console.error(`Failed to add disallowed wifi list. Code: ${err.code}, message: ${err.message}`);
19. }
```

## wifiManager.removeDisallowedWifiList19+

支持设备PhonePC/2in1Tablet

removeDisallowedWifiList(admin: Want, list: Array<WifiAccessInfo>): void

移除Wi-Fi禁用名单。若移除禁用名单中的部分Wi-Fi，则当前设备不允许连接禁用名单内剩余的Wi-Fi。若移除禁用名单中的所有Wi-Fi，则当前设备可以连接任意的Wi-Fi。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| list | Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | 是 | 待移除的Wi-Fi禁用名单数组。数组总长度不能超过200。 |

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let wifiIds: Array<wifiManager.WifiAccessInfo> = [{
11. //需根据实际情况进行替换
12. ssid: "wifi_name",
13. bssid: "68:77:24:77:A6:D8"
14. }];
15. wifiManager.removeDisallowedWifiList(wantTemp, wifiIds);
16. console.info(`Succeeded in removing disallowed wifi list.`);
17. } catch (err) {
18. console.error(`Failed to remove disallowed wifi list. Code: ${err.code}, message: ${err.message}`);
19. }
```

## wifiManager.getDisallowedWifiList19+

支持设备PhonePC/2in1Tablet

getDisallowedWifiList(admin: Want): Array<WifiAccessInfo>

获取Wi-Fi禁用名单。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[WifiAccessInfo](js-apis-enterprise-wifimanager.md#wifiaccessinfo19)> | Wi-Fi禁用名单数组。 |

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
1. import { wifiManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.edmtest',
7. abilityName: 'com.example.edmtest.EnterpriseAdminAbility'
8. };
9. try {
10. let result: Array<wifiManager.WifiAccessInfo> = wifiManager.getDisallowedWifiList(wantTemp);
11. console.info(`Succeeded in getting disallowed wifi list. Result: ${JSON.stringify(result)}`);
12. } catch (err) {
13. console.error(`Failed to get disallowed wifi list. Code: ${err.code}, message: ${err.message}`);
14. }
```

## WifiAccessInfo19+

支持设备PhonePC/2in1Tablet

Wi-Fi的SSID和BSSID信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ssid | string | 否 | 否 | Wi-Fi热点名称，编码格式为UTF-8，最大长度为32字节（中文字符占3位，英文字符占1位）。 |
| bssid | string | 否 | 是 | Wi-Fi热点的mac地址，例如：00:11:22:33:44:55。  调用[addAllowedWifiList](js-apis-enterprise-wifimanager.md#wifimanageraddallowedwifilist19)和[removeAllowedWifiList](js-apis-enterprise-wifimanager.md#wifimanagerremoveallowedwifilist19)时为必填。  调用[addDisallowedWifiList](js-apis-enterprise-wifimanager.md#wifimanageradddisallowedwifilist19)和[removeDisallowedWifiList](js-apis-enterprise-wifimanager.md#wifimanagerremovedisallowedwifilist19)时为选填（默认值为空字符串）。 |

## WifiProfile

支持设备PhonePC/2in1Tablet

Wi-Fi配置信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ssid | string | 否 | 否 | 热点的SSID，编码格式为UTF-8。 |
| bssid | string | 否 | 是 | 热点的BSSID。 |
| preSharedKey | string | 否 | 否 | 热点的密钥。 |
| isHiddenSsid | boolean | 否 | 是 | 是否是隐藏网络。true表示是隐藏网络，false表示不是隐藏网络。 |
| securityType | [WifiSecurityType](js-apis-enterprise-wifimanager.md#wifisecuritytype) | 否 | 否 | 加密类型。 |
| creatorUid | number | 否 | 是 | 创建用户的ID。 |
| disableReason | number | 否 | 是 | 禁用原因。 |
| netId | number | 否 | 是 | 分配的网络ID。 |
| randomMacType | number | 否 | 是 | 随机MAC类型。 |
| randomMacAddr | string | 否 | 是 | 随机MAC地址。 |
| ipType | [IpType](js-apis-enterprise-wifimanager.md#iptype) | 否 | 是 | IP地址类型。 |
| staticIp | [IpProfile](js-apis-enterprise-wifimanager.md#ipprofile) | 否 | 是 | 静态IP配置信息。 |
| eapProfile | [WifiEapProfile](js-apis-enterprise-wifimanager.md#wifieapprofile) | 否 | 是 | 可扩展身份验证协议配置。 |

## WifiSecurityType

支持设备PhonePC/2in1Tablet

表示加密类型的枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| WIFI_SEC_TYPE_INVALID | 0 | 无效加密类型。 |
| WIFI_SEC_TYPE_OPEN | 1 | 开放加密类型。 |
| WIFI_SEC_TYPE_WEP | 2 | Wired Equivalent Privacy (WEP)加密类型。 |
| WIFI_SEC_TYPE_PSK | 3 | Pre-shared key (PSK)加密类型。 |
| WIFI_SEC_TYPE_SAE | 4 | Simultaneous Authentication of Equals (SAE)加密类型。 |
| WIFI_SEC_TYPE_EAP | 5 | EAP加密类型。 |
| WIFI_SEC_TYPE_EAP_SUITE_B | 6 | Suite-B 192位加密类型。 |
| WIFI_SEC_TYPE_OWE | 7 | 机会性无线加密类型。 |
| WIFI_SEC_TYPE_WAPI_CERT | 8 | WAPI-Cert加密类型。 |
| WIFI_SEC_TYPE_WAPI_PSK | 9 | WAPI-PSK加密类型。 |

## IpType

支持设备PhonePC/2in1Tablet

表示IP类型的枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| STATIC | 0 | 静态IP。 |
| DHCP | 1 | 通过DHCP获取。 |
| UNKNOWN | 2 | 未指定。 |

## IpProfile

支持设备PhonePC/2in1Tablet

IP配置信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ipAddress | number | 否 | 否 | IP地址。 |
| gateway | number | 否 | 否 | 网关。 |
| prefixLength | number | 否 | 否 | 掩码。 |
| dnsServers | number[] | 否 | 否 | DNS服务器。 |
| domains | Array<string> | 否 | 否 | 域信息。 |

## WifiEapProfile

支持设备PhonePC/2in1Tablet

可扩展身份验证协议配置信息。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| eapMethod | [EapMethod](js-apis-enterprise-wifimanager.md#eapmethod) | 否 | 否 | AP认证方式。 |
| phase2Method | [Phase2Method](js-apis-enterprise-wifimanager.md#phase2method) | 否 | 否 | 第二阶段认证方式。 |
| identity | string | 否 | 否 | 身份信息。 |
| anonymousIdentity | string | 否 | 否 | 匿名身份。 |
| password | string | 否 | 否 | 密码。 |
| caCertAliases | string | 否 | 否 | CA 证书别名。 |
| caPath | string | 否 | 否 | CA 证书路径。 |
| clientCertAliases | string | 否 | 否 | 客户端证书别名。 |
| certEntry | Uint8Array | 否 | 否 | CA 证书内容。 |
| certPassword | string | 否 | 否 | CA证书密码。 |
| altSubjectMatch | string | 否 | 否 | 替代主题匹配。 |
| domainSuffixMatch | string | 否 | 否 | 域后缀匹配。 |
| realm | string | 否 | 否 | 通行证凭证的领域。 |
| plmn | string | 否 | 否 | 公共陆地移动网的直通凭证提供商。 |
| eapSubId | number | 否 | 否 | SIM卡的子ID。 |

## EapMethod

支持设备PhonePC/2in1Tablet

表示EAP认证方式的枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EAP_NONE | 0 | 不指定。 |
| EAP_PEAP | 1 | PEAP类型。 |
| EAP_TLS | 2 | TLS类型。 |
| EAP_TTLS | 3 | TTLS类型。 |
| EAP_PWD | 4 | PWD类型。 |
| EAP_SIM | 5 | SIM类型。 |
| EAP_AKA | 6 | AKA类型。 |
| EAP_AKA_PRIME | 7 | AKA Prime类型。 |
| EAP_UNAUTH_TLS | 8 | UNAUTH TLS类型。 |

## Phase2Method

支持设备PhonePC/2in1Tablet

表示第二阶段认证方式的枚举。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PHASE2_NONE | 0 | 不指定。 |
| PHASE2_PAP | 1 | PAP类型。 |
| PHASE2_MSCHAP | 2 | MSCHAP类型。 |
| PHASE2_MSCHAPV2 | 3 | MSCHAPV2类型。 |
| PHASE2_GTC | 4 | GTC类型。 |
| PHASE2_SIM | 5 | SIM类型。 |
| PHASE2_AKA | 6 | AKA类型。 |
| PHASE2_AKA_PRIME | 7 | AKA Prime类型。 |

## wifiManager.turnOnWifi20+

支持设备PhonePC/2in1Tablet

turnOnWifi(admin: Want, isForce: boolean): void

打开Wi-Fi开关。

以下情况下，通过本接口打开Wi-Fi开关，会打开失败并提示"系统功能被禁用"：

​ 已经通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口禁用了Wi-Fi。需通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口启用Wi-Fi，解决"系统功能被禁用"报错。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| isForce | boolean | 是 | 是否强制打开Wi-Fi功能。  true表示强制开启Wi-Fi，强制开启后不支持用户在设备上手动关闭Wi-Fi开关，必须采用[turnOffWifi](js-apis-enterprise-wifimanager.md#wifimanagerturnoffwifi20)接口关闭。false表示非强制开启Wi-Fi，此时用户可以在设备上手动操作关闭Wi-Fi开关。 |

**错误码**：

以下的错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 203 | This function is prohibited by enterprise management policies. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Want } from '@kit.AbilityKit';
2. import { wifiManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. wifiManager.turnOnWifi(wantTemp, true);
12. console.info(`Succeeded in turning on wifi.`);
13. } catch (err) {
14. console.error(`Failed to turn on wifi. Code: ${err.code}, message: ${err.message}`);
15. }
```

## wifiManager.turnOffWifi20+

支持设备PhonePC/2in1Tablet

turnOffWifi(admin: Want): void

关闭Wi-Fi开关。

以下情况下，通过本接口关闭Wi-Fi开关，会提示"系统功能被禁用"：

​ 已经通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口禁用了Wi-Fi。需通过[setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)接口启用Wi-Fi，解决"系统功能被禁用"报错。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_WIFI

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**错误码**：

以下的错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 203 | This function is prohibited by enterprise management policies. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Want } from '@kit.AbilityKit';
2. import { wifiManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. wifiManager.turnOffWifi(wantTemp);
12. console.info(`Succeeded in turning off wifi.`);
13. } catch (err) {
14. console.error(`Failed to turn off wifi. Code: ${err.code}, message: ${err.message}`);
15. }
```
