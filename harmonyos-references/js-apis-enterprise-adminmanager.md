---
title: '@ohos.enterprise.adminManager (admin权限管理)-ArkTS API-MDM Kit（企业设备管理服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-adminmanager
generated: '2025-10-18 12:14:21'
---

本模块为企业MDM应用提供admin权限管理能力，包括激活/解除激活admin权限、事件订阅、委托授权等。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅对设备管理应用开放，具体请参考[MDM Kit开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit-guide)。

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager }
from '@kit.MDMKit';
```

## adminManager.disableAdmin

支持设备PhonePC/2in1Tablet

disableAdmin(admin: Want, userId?: number): Promise<void>

解除激活指定用户的设备管理应用。使用Promise异步回调。

**需要权限：** ohos.permission.MANAGE_ENTERPRISE_DEVICE_ADMIN（仅系统应用支持申请） 或 ohos.permission.START_PROVISIONING_MESSAGE

- 从API version 20 开始，支持申请ohos.permission.START_PROVISIONING_MESSAGE权限。仅当解除激活BYOD设备管理应用时，可以申请该权限。

- API 19及之前的版本，需要申请ohos.permission.MANAGE_ENTERPRISE_DEVICE_ADMIN（仅系统应用支持申请）。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。解除激活BYOD设备管理应用时，仅支持传入当前应用的企业设备管理扩展组件。 |
| userId | number | 否 | 用户ID，取值范围：大于等于0。  - 调用接口时，若传入userId，表示指定用户。  - 调用接口时，若未传入userId，表示当前用户。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。当解除激活设备管理应用失败时，会抛出错误对象。 |

**错误码**:

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200005 | Failed to deactivate the administrator application of the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. adminManager.disableAdmin(wantTemp, 100).catch((err: BusinessError) => {
12. console.error(`Failed to disable admin. Code: ${err.code}, message: ${err.message}`);
13. });
```

## adminManager.isByodAdmin20+

支持设备PhonePC/2in1Tablet

isByodAdmin(admin: Want): boolean

根据企业设备管理扩展组件查询当前应用是否被激活为BYOD设备管理应用。

**需要权限：** ohos.permission.START_PROVISIONING_MESSAGE

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。仅支持传入当前应用的企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true表示被激活为BYOD设备管理应用，返回false表示没有被激活为BYOD设备管理应用。 |

**错误码**:

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 9200012 | Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { Want } from '@kit.AbilityKit';
2. import { adminManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. // 请根据实际情况替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. let result: boolean = adminManager.isByodAdmin(wantTemp);
12. console.info(`Succeeded in querying admin is byod admin or not : ${result}`);
13. } catch (error) {
14. console.error(`Failed to query admin is byod admin or not. Code is ${error.code}, message is ${error.message}`);
15. }
```

## adminManager.subscribeManagedEventSync

支持设备PhonePC/2in1Tablet

subscribeManagedEventSync(admin: Want, managedEvents: Array<ManagedEvent>): void

订阅系统管理事件。

**需要权限：** ohos.permission.ENTERPRISE_SUBSCRIBE_MANAGED_EVENT

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| managedEvents | Array<[ManagedEvent](js-apis-enterprise-adminmanager.md#managedevent)> | 是 | 订阅事件数组。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200008 | The specified system event is invalid. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let events: Array<adminManager.ManagedEvent> = [adminManager.ManagedEvent.MANAGED_EVENT_BUNDLE_ADDED, adminManager.ManagedEvent.MANAGED_EVENT_BUNDLE_REMOVED];

11. try {
12. adminManager.subscribeManagedEventSync(wantTemp, events);
13. console.info('Succeeded in subscribing managed event.');
14. } catch (err) {
15. console.error(`Failed to subscribe managed event. Code: ${err.code}, message: ${err.message}`);
16. }
```

## adminManager.unsubscribeManagedEventSync

支持设备PhonePC/2in1Tablet

unsubscribeManagedEventSync(admin: Want, managedEvents: Array<ManagedEvent>): void

取消订阅系统管理事件。

**需要权限：** ohos.permission.ENTERPRISE_SUBSCRIBE_MANAGED_EVENT

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| managedEvents | Array<[ManagedEvent](js-apis-enterprise-adminmanager.md#managedevent)> | 是 | 取消订阅事件数组。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200008 | The specified system event is invalid. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let events: Array<adminManager.ManagedEvent> = [adminManager.ManagedEvent.MANAGED_EVENT_BUNDLE_ADDED, adminManager.ManagedEvent.MANAGED_EVENT_BUNDLE_REMOVED];

11. try {
12. adminManager.unsubscribeManagedEventSync(wantTemp, events);
13. console.info('Succeeded in unsubscribing managed event.');
14. } catch (err) {
15. console.error(`Failed to unsubscribe managed event. Code: ${err.code}, message: ${err.message}`);
16. }
```

## adminManager.setDelegatedPolicies14+

支持设备PhonePC/2in1Tablet

setDelegatedPolicies(admin: Want, bundleName: string, policies: Array<string>): void

委托其他应用来设置设备的管控策略。被委托的其他应用需申请委托策略对应接口所需权限。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_DELEGATED_POLICY

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| bundleName | string | 是 | 被委托应用包名。被委托应用的分发类型需为enterprise_normal和enterprise_mdm，可以通过[getBundleInfoForSelf](js-apis-bundlemanager.md#bundlemanagergetbundleinfoforself)接口查询应用自身的[BundleInfo](js-apis-bundlemanager-bundleinfo.md)，其中BundleInfo.appInfo.appDistributionType为应用的分发类型。 |
| policies | Array<string> | 是 | [委托策略列表](js-apis-enterprise-adminmanager.md#可委托策略列表)。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 9200009 | Failed to grant the permission to the application. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let admin: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. // 需根据实际情况进行替换
10. let policies: Array<string> = ["disabled_hdc"];

12. try {
13. // 参数需根据实际情况进行替换
14. adminManager.setDelegatedPolicies(admin, "com.example.enterprise.xxx", policies);
15. console.info('Succeeded in setting delegated policies.');
16. } catch (err) {
17. console.error(`Failed to set delegated policies. Code: ${err.code}, message: ${err.message}`);
18. }
```

## adminManager.getDelegatedPolicies14+

支持设备PhonePC/2in1Tablet

getDelegatedPolicies(admin: Want, bundleName: string): Array<string>

查询被委托应用可访问的策略列表。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_DELEGATED_POLICY

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| bundleName | string | 是 | 被委托应用包名。被委托应用的分发类型需为enterprise_normal和enterprise_mdm，可以通过[getBundleInfoForSelf](js-apis-bundlemanager.md#bundlemanagergetbundleinfoforself)接口查询应用自身的[BundleInfo](js-apis-bundlemanager-bundleinfo.md)，其中BundleInfo.appInfo.appDistributionType为应用的分发类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 委托策略列表。 |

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
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let admin: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. // 参数需根据实际情况进行替换
12. let policies: Array<string> = adminManager.getDelegatedPolicies(admin, "com.example.enterprise.xxx");
13. console.info(`Succeeded in getting delegated policies.${JSON.stringify(policies)}`);
14. } catch (err) {
15. console.error(`Failed to get delegated policies. Code: ${err.code}, message: ${err.message}`);
16. }
```

## adminManager.getDelegatedBundleNames14+

支持设备PhonePC/2in1Tablet

getDelegatedBundleNames(admin: Want, policy: string): Array<string>

查询可以访问某个委托策略的被委托应用，输出被委托应用列表。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_DELEGATED_POLICY

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| policy | string | 是 | 委托策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 被委托应用列表。 |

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
1. import { adminManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let admin: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. // 参数需根据实际情况进行替换
12. let bundleNames: Array<string> = adminManager.getDelegatedBundleNames(admin, "disabled_hdc");
13. console.info(`Succeeded in getting delegated bundles.${JSON.stringify(bundleNames)}`);
14. } catch (err) {
15. console.error(`Failed to get delegated bundles. Code: ${err.code}, message: ${err.message}`);
16. }
```

## adminManager.startAdminProvision15+

支持设备PhonePC/2in1Tablet

startAdminProvision(admin: Want, type: AdminType, context: common.Context, parameters: Record<string, string>): void

设备管理应用拉起BYOD管理员激活页面进行激活。

**需要权限：** ohos.permission.START_PROVISIONING_MESSAGE

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| type | [AdminType](js-apis-enterprise-adminmanager.md#admintype15) | 是 | 激活的设备管理应用类型，仅支持ADMIN_TYPE_BYOD类型。 |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 管理应用的上下文信息。 |
| parameters | Record<string, string> | 是 | 自定义参数信息，其中Key值必须包含："activateId"。 |

**错误码**：

以下的错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { adminManager } from '@kit.MDMKit';
2. import { common, Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let recordParameters: Record<string, string> = {
10. // 需根据实际情况进行替换
11. "activateId": "activateId testValue",
12. "customizedInfo": "customizedInfo testValue"
13. };
14. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
15. const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
16. try {
17. console.info('context:' + JSON.stringify(context));
18. adminManager.startAdminProvision(wantTemp, adminManager.AdminType.ADMIN_TYPE_BYOD, context, recordParameters);
19. console.info('startAdminProvision::success');
20. } catch (error) {
21. console.error('startAdminProvision::errorCode: ' + error.code + ' errorMessage: ' + error.message);
22. }
```

## ManagedEvent

支持设备PhonePC/2in1Tablet

可订阅的系统管理事件。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| MANAGED_EVENT_BUNDLE_ADDED | 0 | 应用安装事件。 |
| MANAGED_EVENT_BUNDLE_REMOVED | 1 | 应用卸载事件。 |
| MANAGED_EVENT_APP_START | 2 | 应用启动事件。 |
| MANAGED_EVENT_APP_STOP | 3 | 应用停止事件。 |
| MANAGED_EVENT_SYSTEM_UPDATE | 4 | 系统更新事件。 |
| MANAGED_EVENT_ACCOUNT_ADDED18+ | 5 | 账号新增事件。 |
| MANAGED_EVENT_ACCOUNT_SWITCHED18+ | 6 | 账号切换事件。 |
| MANAGED_EVENT_ACCOUNT_REMOVED18+ | 7 | 账号删除事件。 |

## AdminType15+

支持设备PhonePC/2in1Tablet

设备管理应用的类型。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ADMIN_TYPE_BYOD | 0x02 | BYOD设备管理应用。 |

## Policy20+

支持设备PhonePC/2in1Tablet

允许或禁用名单的策略类型。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束**：此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BLOCK_LIST | 0 | 禁用名单。 |
| TRUST_LIST | 1 | 允许名单。 |

## 附录

支持设备PhonePC/2in1Tablet

### 可委托策略列表

| 策略名称 | 对应接口 | 说明 |
| --- | --- | --- |
| disallow_add_local_account | [accountManager.disallowOsAccountAddition](js-apis-enterprise-accountmanager.md#accountmanagerdisallowosaccountaddition)  [accountManager.isOsAccountAdditionDisallowed](js-apis-enterprise-accountmanager.md#accountmanagerisosaccountadditiondisallowed) | 不传accountId参数，禁止设备创建本地用户。  不传accountId参数，查询是否禁止设备创建本地用户。 |
| disallow_add_os_account_by_user | [accountManager.disallowOsAccountAddition](js-apis-enterprise-accountmanager.md#accountmanagerdisallowosaccountaddition)  [accountManager.isOsAccountAdditionDisallowed](js-apis-enterprise-accountmanager.md#accountmanagerisosaccountadditiondisallowed) | 需传入accountId参数，禁止指定用户添加账号。  需传入accountId参数，查询是否禁止指定用户添加账号。 |
| disallow_running_bundles | [applicationManager.addDisallowedRunningBundlesSync](js-apis-enterprise-applicationmanager.md#applicationmanageradddisallowedrunningbundlessync)  [applicationManager.removeDisallowedRunningBundlesSync](js-apis-enterprise-applicationmanager.md#applicationmanagerremovedisallowedrunningbundlessync)  [applicationManager.getDisallowedRunningBundlesSync](js-apis-enterprise-applicationmanager.md#applicationmanagergetdisallowedrunningbundlessync) | 添加应用至应用运行禁止名单，添加至禁止名单的应用不允许在当前/指定用户下运行。  从应用运行禁止名单中移除应用。  获取当前/指定用户下的应用运行禁止名单。 |
| manage_auto_start_apps | [applicationManager.addAutoStartApps](js-apis-enterprise-applicationmanager.md#applicationmanageraddautostartapps)  [applicationManager.removeAutoStartApps](js-apis-enterprise-applicationmanager.md#applicationmanagerremoveautostartapps)  [applicationManager.getAutoStartApps](js-apis-enterprise-applicationmanager.md#applicationmanagergetautostartapps) | 添加开机自启动应用名单。该能力当前仅支持PC/2in1设备。  从开机自启动应用名单中移除应用。该能力当前仅支持PC/2in1设备。  查询开机自启动应用名单。该能力当前仅支持PC/2in1设备。 |
| allowed_bluetooth_devices | [bluetoothManager.addAllowedBluetoothDevices](js-apis-enterprise-bluetoothmanager.md#bluetoothmanageraddallowedbluetoothdevices)  [bluetoothManager.removeAllowedBluetoothDevices](js-apis-enterprise-bluetoothmanager.md#bluetoothmanagerremoveallowedbluetoothdevices)  [bluetoothManager.getAllowedBluetoothDevices](js-apis-enterprise-bluetoothmanager.md#bluetoothmanagergetallowedbluetoothdevices) | 添加蓝牙设备可用名单。  从蓝牙设备可用名单中移除。  查询蓝牙设备可用名单。 |
| set_browser_policies | [browser.setPolicySync](js-apis-enterprise-browser.md#browsersetpolicysync)  [browser.getPoliciesSync](js-apis-enterprise-browser.md#browsergetpoliciessync) | 为指定的浏览器设置浏览器子策略。  获取指定浏览器的策略。 |
| allowed_install_bundles | [bundleManager.addAllowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanageraddallowedinstallbundlessync)  [bundleManager.removeAllowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagerremoveallowedinstallbundlessync)  [bundleManager.getAllowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagergetallowedinstallbundlessync) | 添加应用至应用程序包安装允许名单，添加至允许名单的应用允许在当前/指定用户下安装，否则不允许安装。  从应用程序包安装允许名单中移除应用。  获取当前/指定用户下的应用程序包安装允许名单。 |
| disallowed_install_bundles | [bundleManager.addDisallowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanageradddisallowedinstallbundlessync)  [bundleManager.removeDisallowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagerremoveallowedinstallbundlessync)  [bundleManager.getDisallowedInstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagergetdisallowedinstallbundlessync) | 添加应用至应用程序包安装禁止名单，添加至禁止名单的应用不允许在当前/指定用户下安装。  从应用程序包安装禁止名单中移除应用。  获取当前/指定用户下的应用程序包安装禁止名单。 |
| disallowed_uninstall_bundles | [bundleManager.addDisallowedUninstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanageradddisalloweduninstallbundlessync)  [bundleManager.removeDisallowedUninstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagerremovedisalloweduninstallbundlessync)  [bundleManager.getDisallowedUninstallBundlesSync](js-apis-enterprise-bundlemanager.md#bundlemanagergetdisalloweduninstallbundlessync) | 添加应用至应用程序包卸载禁止名单，添加至禁止名单的应用不允许在当前/指定用户下卸载。  从应用程序包卸载禁止名单中移除应用。  获取当前/指定用户下的应用包程序卸载禁止名单。 |
| get_device_info | [deviceInfo.getDeviceInfo](js-apis-enterprise-deviceinfo.md#deviceinfogetdeviceinfo) | 获取设备信息。 |
| location_policy | [locationManager.setLocationPolicy](js-apis-enterprise-locationmanager.md#locationmanagersetlocationpolicy)  [locationManager.getLocationPolicy](js-apis-enterprise-locationmanager.md#locationmanagergetlocationpolicy) | 设置位置服务管理策略。  查询位置服务策略。 |
| disabled_network_interface | [networkManager.setNetworkInterfaceDisabledSync](js-apis-enterprise-networkmanager.md#networkmanagersetnetworkinterfacedisabledsync)  [networkManager.isNetworkInterfaceDisabledSync](js-apis-enterprise-networkmanager.md#networkmanagerisnetworkinterfacedisabledsync) | 禁止设备使用指定网络。  查询指定网络接口是否被禁用。 |
| global_proxy | [networkManager.setGlobalProxySync](js-apis-enterprise-networkmanager.md#networkmanagersetglobalproxysync)  [networkManager.getGlobalProxySync](js-apis-enterprise-networkmanager.md#networkmanagergetglobalproxysync) | 设置网络全局代理。  获取网络全局代理。 |
| disabled_bluetooth | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入bluetooth，禁用/启用蓝牙能力。  feature传入bluetooth，查询是否禁用蓝牙能力。 |
| disallow_modify_datetime | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入modifyDateTime，禁用/启用设置系统时间能力。  feature传入modifyDateTime，查询是否禁用修改系统时间能力。 |
| disabled_printer | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入printer，禁用/启用打印能力。  feature传入printer，查询是否禁用打印能力。 |
| disabled_hdc | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入hdc，禁用/启用HDC能力。  feature传入hdc，查询是否禁用HDC能力。 |
| disable_microphone | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入microphone，禁用/启用麦克风能力。  feature传入microphone，查询是否禁用麦克风能力。 |
| fingerprint_auth | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy)  [restrictions.setDisallowedPolicyForAccount](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicyforaccount14)  [restrictions.getDisallowedPolicyForAccount](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicyforaccount14) | feature传入fingerprint，禁用/启用指纹认证能力。  feature传入fingerprint，查询是否禁用指纹认证能力。  feature传入fingerprint，禁用/启用指定用户的指纹认证能力。  feature传入fingerprint，查询是否禁用指定用户的指纹认证能力。 |
| disable_usb | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入usb，禁用/启用USB能力。  feature传入usb，查询是否禁用USB能力。 |
| disable_wifi | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入wifi，禁用/启用Wi-Fi能力。  feature传入wifi，查询是否禁用Wi-Fi能力。 |
| disallowed_tethering | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入tethering，禁用/启用网络共享能力。  feature传入tethering，查询是否禁用网络共享能力。 |
| inactive_user_freeze | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入inactiveUserFreeze，禁用/启用非活跃用户运行能力。  feature传入inactiveUserFreeze，查询是否禁用非活跃用户运行能力。 |
| snapshot_skip | [restrictions.addDisallowedListForAccount](js-apis-enterprise-restrictions.md#restrictionsadddisallowedlistforaccount14)  [restrictions.removeDisallowedListForAccount](js-apis-enterprise-restrictions.md#restrictionsremovedisallowedlistforaccount14)  [restrictions.getDisallowedListForAccount](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedlistforaccount14) | feature传入snapshotSkip，禁用屏幕快照能力的应用名单。  feature传入snapshotSkip，从禁用屏幕快照能力的应用名单中移除。  feature传入snapshotSkip，查询禁用屏幕快照能力的应用名单。 |
| password_policy | [securityManager.setPasswordPolicy](js-apis-enterprise-securitymanager.md#securitymanagersetpasswordpolicy)  [securityManager.getPasswordPolicy](js-apis-enterprise-securitymanager.md#securitymanagergetpasswordpolicy) | 设置设备口令策略。  获取设备口令策略。 |
| clipboard_policy | [securityManager.setAppClipboardPolicy](js-apis-enterprise-securitymanager.md#securitymanagersetappclipboardpolicy)  [securityManager.getAppClipboardPolicy](js-apis-enterprise-securitymanager.md#securitymanagergetappclipboardpolicy) | 设置设备剪贴板策略。  获取设备剪贴板策略。 |
| watermark_image_policy | [securityManager.setWatermarkImage](js-apis-enterprise-securitymanager.md#securitymanagersetwatermarkimage14)  [securityManager.cancelWatermarkImage](js-apis-enterprise-securitymanager.md#securitymanagercancelwatermarkimage14) | 设置水印策略，当前仅支持PC/2in1使用。  取消水印策略，当前仅支持PC/2in1使用。 |
| ntp_server | [systemManager.setNTPServer](js-apis-enterprise-systemmanager.md#systemmanagersetntpserver)  [systemManager.getNTPServer](js-apis-enterprise-systemmanager.md#systemmanagergetntpserver) | 设置NTP服务器的策略。  获取NTP服务器信息。 |
| set_update_policy | [systemManager.setOtaUpdatePolicy](js-apis-enterprise-systemmanager.md#systemmanagersetotaupdatepolicy)  [systemManager.getOtaUpdatePolicy](js-apis-enterprise-systemmanager.md#systemmanagergetotaupdatepolicy) | 设置升级策略。  查询升级策略。 |
| notify_upgrade_packages | [systemManager.notifyUpdatePackages](js-apis-enterprise-systemmanager.md#systemmanagernotifyupdatepackages)  [systemManager.getUpdateResult](js-apis-enterprise-systemmanager.md#systemmanagergetupdateresult) | 通知系统更新包信息。  获取系统更新结果。 |
| allowed_usb_devices | [usbManager.addAllowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanageraddallowedusbdevices)  [usbManager.removeAllowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanagerremoveallowedusbdevices)  [usbManager.getAllowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanagergetallowedusbdevices) | 添加USB设备可用名单。  移除USB设备可用名单。  获取USB设备可用名单。 |
| usb_read_only | [usbManager.setUsbStorageDeviceAccessPolicy](js-apis-enterprise-usbmanager.md#usbmanagersetusbstoragedeviceaccesspolicy)  [usbManager.getUsbStorageDeviceAccessPolicy](js-apis-enterprise-usbmanager.md#usbmanagergetusbstoragedeviceaccesspolicy) | 设置USB存储设备访问策略。  获取USB存储设备访问策略。 |
| disallowed_usb_devices | [usbManager.addDisallowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanageradddisallowedusbdevices14)  [usbManager.removeDisallowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanagerremovedisallowedusbdevices14)  [usbManager.getDisallowedUsbDevices](js-apis-enterprise-usbmanager.md#usbmanagergetdisallowedusbdevices14) | 添加禁止使用的USB设备类型。  移除禁止使用的USB设备类型。  获取禁止使用的USB设备类型。 |
| disallowed_sms | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入sms，禁用/启用设备接收、发送短信的能力，当前仅支持手机、平板设备使用。  feature传入sms，查询是否禁用设备接收、发送短信的能力，当前仅支持手机、平板设备使用。 |
| disallowed_mms | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入mms，禁用/启用设备接收、发送彩信的能力，当前仅支持手机、平板设备使用。  feature传入mms，查询是否禁用设备接收、发送彩信的能力，当前仅支持手机、平板设备使用。 |
| disable_backup_and_restore | [restrictions.setDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionssetdisallowedpolicy)  [restrictions.getDisallowedPolicy](js-apis-enterprise-restrictions.md#restrictionsgetdisallowedpolicy) | feature传入backupAndRestore，禁用/启用备份和恢复能力，当前仅支持手机、平板使用。  feature传入backupAndRestore，查询是否禁用备份和恢复能力，当前仅支持手机、平板使用。 |
| installed_bundle_info_list | [bundleManager.getInstalledBundleList](js-apis-enterprise-bundlemanager.md#bundlemanagergetinstalledbundlelist20) | 获取设备指定用户下已安装应用列表。 |
| clear_up_application_data | [applicationManager.clearUpApplicationData](js-apis-enterprise-applicationmanager.md#applicationmanagerclearupapplicationdata20) | 清除应用产生的所有数据。 |
