---
title: '@ohos.enterprise.networkManager（网络管理）-ArkTS API-MDM Kit（企业设备管理服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-enterprise-networkmanager
generated: '2025-10-18 12:15:22'
---

本模块提供设备网络管理能力，包括查询设备IP地址、MAC地址信息等。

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
1. import { networkManager }
from '@kit.MDMKit';
```

## networkManager.getAllNetworkInterfacesSync

支持设备PhonePC/2in1Tablet

getAllNetworkInterfacesSync(admin: Want): Array<string>

获取所有激活的有线网络接口。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 返回所有激活的有线网络接口名称数组。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. let result: Array<string> = networkManager.getAllNetworkInterfacesSync(wantTemp);
12. console.info(`Succeeded in getting all network interfaces, result : ${JSON.stringify(result)}`);
13. } catch (err) {
14. console.error(`Failed to get all network interfaces. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.getIpAddressSync

支持设备PhonePC/2in1Tablet

getIpAddressSync(admin: Want, networkInterface: string): string

根据网络接口获取设备IP地址。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| networkInterface | string | 是 | 指定网络接口。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回设备指定网络接口的IP地址。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. // 参数需根据实际情况进行替换
12. let result: string = networkManager.getIpAddressSync(wantTemp, 'eth0');
13. console.info(`Succeeded in getting ip address, result : ${result}`);
14. } catch (err) {
15. console.error(`Failed to get ip address. Code: ${err.code}, message: ${err.message}`);
16. }
```

## networkManager.getMacSync

支持设备PhonePC/2in1Tablet

getMacSync(admin: Want, networkInterface: string): string

根据网络接口获取设备MAC地址。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| networkInterface | string | 是 | 指定网络接口。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回设备指定网络接口的MAC地址。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. // 参数需根据实际情况进行替换
12. let result: string = networkManager.getMacSync(wantTemp, 'eth0');
13. console.info(`Succeeded in getting mac, result : ${result}`);
14. } catch (err) {
15. console.error(`Failed to get mac. Code: ${err.code}, message: ${err.message}`);
16. }
```

## networkManager.isNetworkInterfaceDisabledSync

支持设备PhonePC/2in1Tablet

isNetworkInterfaceDisabledSync(admin: Want, networkInterface: string): boolean

查询指定网络接口是否被禁用。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| networkInterface | string | 是 | 指定网络接口。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回指定网络接口是否被禁用，true表示该网络接口被禁用，false表示该网络接口未被禁用。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. try {
11. // 参数需根据实际情况进行替换
12. let result: boolean = networkManager.isNetworkInterfaceDisabledSync(wantTemp, 'eth0');
13. console.info(`Succeeded in querying network interface is disabled or not, result : ${result}`);
14. } catch (err) {
15. console.error(`Failed to query network interface is disabled or not. Code: ${err.code}, message: ${err.message}`);
16. }
```

## networkManager.setNetworkInterfaceDisabledSync

支持设备PhonePC/2in1Tablet

setNetworkInterfaceDisabledSync(admin: Want, networkInterface: string, isDisabled: boolean): void

禁止设备使用指定网络接口。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| networkInterface | string | 是 | 指定网络接口。 |
| isDisabled | boolean | 是 | true表示禁用该网络接口，false表示开启该网络接口。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. try {
12. // 参数需根据实际情况进行替换
13. networkManager.setNetworkInterfaceDisabledSync(wantTemp, 'eth0', true);
14. console.info(`Succeeded in setting network interface disabled`);
15. } catch (err) {
16. console.error(`Failed to set network interface disabled. Code: ${err.code}, message: ${err.message}`);
17. }
```

## networkManager.setGlobalProxySync

支持设备PhonePC/2in1Tablet

setGlobalProxySync(admin: Want, httpProxy: connection.HttpProxy): void

设置网络全局代理。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| httpProxy | [connection.HttpProxy](js-apis-net-connection.md#httpproxy10) | 是 | 网络全局Http代理配置信息。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { connection } from '@kit.NetworkKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. // 需根据实际情况进行替换
12. let exclusionStr: string = "192.168,baidu.com";
13. let exclusionArray: Array<string> = exclusionStr.split(',');
14. let httpProxy: connection.HttpProxy = {
15. host: "192.168.xx.xxx",
16. port: 8080,
17. exclusionList: exclusionArray
18. };

20. try {
21. networkManager.setGlobalProxySync(wantTemp, httpProxy);
22. console.info(`Succeeded in setting network global proxy.`);
23. } catch (err) {
24. console.error(`Failed to set network global proxy. Code: ${err.code}, message: ${err.message}`);
25. }
```

## networkManager.setGlobalProxyForAccount15+

支持设备PhonePC/2in1Tablet

setGlobalProxyForAccount(admin: Want, httpProxy: connection.HttpProxy, accountId: number): void

设置指定用户下的网络代理。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| httpProxy | [connection.HttpProxy](js-apis-net-connection.md#httpproxy10) | 是 | 网络代理配置信息。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。  accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](js-apis-osaccount.md#getosaccountlocalid9-1)等接口来获取。 |

**错误码**：

以下错误码的详细介绍请参见[企业设备管理错误码](errorcode-enterprisedevicemanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9200001 | The application is not an administrator application of the device. |
| 9200002 | The administrator application does not have permission to manage the device. |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { connection } from '@kit.NetworkKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. let httpProxy: connection.HttpProxy = {
12. // 需根据实际情况进行替换
13. host: '192.168.xx.xxx',
14. port: 8080,
15. exclusionList: ['192.168', 'baidu.com']
16. };

18. try {
19. // 参数需根据实际情况进行替换
20. networkManager.setGlobalProxyForAccount(wantTemp, httpProxy, 100);
21. console.info(`Succeeded in setting network global proxy.`);
22. } catch (err) {
23. console.error(`Failed to set network global proxy. Code: ${err.code}, message: ${err.message}`);
24. }
```

## networkManager.getGlobalProxySync

支持设备PhonePC/2in1Tablet

getGlobalProxySync(admin: Want): connection.HttpProxy

获取网络全局代理。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [connection.HttpProxy](js-apis-net-connection.md#httpproxy10) | 返回网络全局Http代理配置信息。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { connection } from '@kit.NetworkKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. try {
12. let result: connection.HttpProxy = networkManager.getGlobalProxySync(wantTemp);
13. console.info(`Succeeded in getting network global proxy, result : ${JSON.stringify(result)}`);
14. } catch (err) {
15. console.error(`Failed to get network global proxy. Code: ${err.code}, message: ${err.message}`);
16. }
```

## networkManager.getGlobalProxyForAccount15+

支持设备PhonePC/2in1Tablet

getGlobalProxyForAccount(admin: Want | null, accountId: number): connection.HttpProxy

获取指定用户下的网络代理。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**设备行为差异：** 该接口在PC/2in1设备中可正常调用，在其他设备中返回801错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | null | 是 | 企业设备管理扩展组件。 |
| accountId | number | 是 | 用户ID，取值范围：大于等于0。  accountId可以通过@ohos.account.osAccount中的[getOsAccountLocalId](js-apis-osaccount.md#getosaccountlocalid9-1)等接口来获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [connection.HttpProxy](js-apis-net-connection.md#httpproxy10) | 网络代理配置信息。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { connection } from '@kit.NetworkKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };

11. try {
12. // 参数需根据实际情况进行替换
13. let result: connection.HttpProxy = networkManager.getGlobalProxyForAccount(wantTemp, 100);
14. console.info(`Succeeded in getting network global proxy, result : ${JSON.stringify(result)}`);
15. } catch (err) {
16. console.error(`Failed to get network global proxy. Code: ${err.code}, message: ${err.message}`);
17. }
```

## networkManager.addFirewallRule

支持设备PhonePC/2in1Tablet

addFirewallRule(admin: Want, firewallRule: FirewallRule): void

为设备添加防火墙过滤规则，仅支持IPv4。

添加了[Action](js-apis-enterprise-networkmanager.md#action)为ALLOW规则后，将会默认添加DENY规则，不在ALLOW规则之内的网络数据包将会被丢弃或拦截。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| firewallRule | [FirewallRule](js-apis-enterprise-networkmanager.md#firewallrule) | 是 | 添加防火墙过滤规则。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let firewallRule: networkManager.FirewallRule = {
10. // 需根据实际情况进行替换
11. "srcAddr": "192.168.1.1-192.168.22.66",
12. "destAddr": "10.1.1.1",
13. "srcPort": "8080",
14. "destPort": "8080",
15. "appUid": "9696",
16. "direction": networkManager.Direction.OUTPUT,
17. "action": networkManager.Action.DENY,
18. "protocol": networkManager.Protocol.UDP
19. };

21. try {
22. networkManager.addFirewallRule(wantTemp, firewallRule);
23. console.info('Succeeded in adding firewall rule.');
24. } catch (err) {
25. console.error(`Failed to add firewall rule. Code: ${err.code}, message: ${err.message}`);
26. }
```

## networkManager.removeFirewallRule

支持设备PhonePC/2in1Tablet

removeFirewallRule(admin: Want, firewallRule?: FirewallRule): void

移除设备防火墙过滤规则，仅支持IPv4。

移除规则后如果不存在[Action](js-apis-enterprise-networkmanager.md#action)为ALLOW规则后，会将[addFirewallRule](js-apis-enterprise-networkmanager.md#networkmanageraddfirewallrule)添加的默认DENY规则清空。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| firewallRule | [FirewallRule](js-apis-enterprise-networkmanager.md#firewallrule) | 否 | 移除防火墙过滤规则。值为空时，清空所有的防火墙规则。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. let firewallRule: networkManager.FirewallRule = {
11. // 需根据实际情况进行替换
12. "srcAddr": "192.168.1.1-192.168.22.66",
13. "destAddr": "10.1.1.1",
14. "srcPort": "8080",
15. "destPort": "8080",
16. "appUid": "9696",
17. "direction": networkManager.Direction.OUTPUT,
18. "action": networkManager.Action.DENY,
19. "protocol": networkManager.Protocol.UDP
20. };

22. // 移除指定的规则
23. try {
24. networkManager.removeFirewallRule(wantTemp, firewallRule);
25. console.info('Succeeded in removing firewall rule.');
26. } catch (err) {
27. console.error(`Failed to remove firewall rule. Code: ${err.code}, message: ${err.message}`);
28. }

30. // 清空所有规则
31. try {
32. networkManager.removeFirewallRule(wantTemp);
33. console.info('Succeeded in removing all firewall rule.');
34. } catch (err) {
35. console.error(`Failed to remove all firewall rule. Code: ${err.code}, message: ${err.message}`);
36. }
```

## networkManager.getFirewallRules

支持设备PhonePC/2in1Tablet

getFirewallRules(admin: Want): Array<FirewallRule>

查询设备防火墙过滤规则，仅支持IPv4。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[FirewallRule](js-apis-enterprise-networkmanager.md#firewallrule)> | 返回当前设备配置的防火墙过滤规则列表，当方法调用错误时会抛出异常。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let firewallRule: Array<networkManager.FirewallRule>;
10. try {
11. firewallRule = networkManager.getFirewallRules(wantTemp);
12. console.info('Succeeded in getting firewall rules');
13. } catch (err) {
14. console.error(`Failed to get firewall rules. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.addDomainFilterRule

支持设备PhonePC/2in1Tablet

addDomainFilterRule(admin: Want, domainFilterRule: DomainFilterRule): void

为设备添加域名过滤规则，仅支持IPv4。

添加了[Action](js-apis-enterprise-networkmanager.md#action)为ALLOW规则后，将会默认添加DENY规则，不在ALLOW规则之内的域名解析数据包将会被丢弃或拦截。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| domainFilterRule | [DomainFilterRule](js-apis-enterprise-networkmanager.md#domainfilterrule) | 是 | 添加域名过滤规则。DomainFilterRule中的[Direction](js-apis-enterprise-networkmanager.md#direction)项仅支持设置为输出链。如果设为输入链，将按照输出链处理。如果设置为转发链，会报401错误码。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let domainFilterRule: networkManager.DomainFilterRule = {
10. // 需根据实际情况进行替换
11. "domainName": "www.example.com",
12. "appUid": "9696",
13. "action": networkManager.Action.DENY
14. };

16. try {
17. networkManager.addDomainFilterRule(wantTemp, domainFilterRule);
18. console.info('Succeeded in adding domain filter rules');
19. } catch (err) {
20. console.error(`Failed to add domain filter rules. Code: ${err.code}, message: ${err.message}`);
21. }
```

## networkManager.removeDomainFilterRule

支持设备PhonePC/2in1Tablet

removeDomainFilterRule(admin: Want, domainFilterRule?: DomainFilterRule): void

移除设备域名过滤规则，仅支持IPv4。

移除规则后如果不存在[Action](js-apis-enterprise-networkmanager.md#action)为ALLOW规则后，会将[addDomainFilterRule](js-apis-enterprise-networkmanager.md#networkmanageradddomainfilterrule)添加的默认DENY规则清空。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| domainFilterRule | [DomainFilterRule](js-apis-enterprise-networkmanager.md#domainfilterrule) | 否 | 移除域名过滤规则。值为空时，清空所有的域名规则。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };

10. let domainFilterRule: networkManager.DomainFilterRule = {
11. // 需根据实际情况进行替换
12. "domainName": "www.example.com",
13. "appUid": "9696",
14. "action": networkManager.Action.DENY
15. };

17. // 移除指定的规则
18. try {
19. networkManager.removeDomainFilterRule(wantTemp, domainFilterRule);
20. console.info('Succeeded in removing domain filter rules');
21. } catch (err) {
22. console.error(`Failed to remove domain filter rules. Code: ${err.code}, message: ${err.message}`);
23. }

25. // 清空所有规则
26. try {
27. networkManager.removeDomainFilterRule(wantTemp);
28. console.info('Succeeded in removing all domain filter rules');
29. } catch (err) {
30. console.error(`Failed to remove all domain filter rules. Code: ${err.code}, message: ${err.message}`);
31. }
```

## networkManager.getDomainFilterRules

支持设备PhonePC/2in1Tablet

getDomainFilterRules(admin: Want): Array<DomainFilterRule>

查询设备域名过滤规则，仅支持IPv4。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[DomainFilterRule](js-apis-enterprise-networkmanager.md#domainfilterrule)> | 返回当前设备配置的域名过滤规则列表，当方法调用错误时会抛出异常。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';

4. let wantTemp: Want = {
5. // 需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility'
8. };
9. let domainFilterRule: Array<networkManager.DomainFilterRule>;
10. try {
11. domainFilterRule = networkManager.getDomainFilterRules(wantTemp);
12. console.info('Succeeded in getting  domain filter rules');
13. } catch (err) {
14. console.error(`Failed to get domain filter rules. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.turnOnMobileData20+

支持设备PhonePC/2in1Tablet

turnOnMobileData(admin: Want, isForce: boolean): void

开启移动数据网络。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| isForce | boolean | 是 | 是否强制打开移动数据网络。true表示强制开启，强制开启后不支持用户在设备上手动关闭，必须采用[turnOffMobileData](js-apis-enterprise-networkmanager.md#networkmanagerturnoffmobiledata20)接口关闭。false表示非强制开启，此时用户可以在设备上手动操作关闭移动数据网络。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { networkManager } from '@kit.MDMKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. try {
11. networkManager.turnOnMobileData(wantTemp, true);
12. console.info(`Turn on mobile data succeeded`);
13. } catch (err) {
14. console.error(`Failed to turn on mobile data. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.turnOffMobileData20+

支持设备PhonePC/2in1Tablet

turnOffMobileData(admin: Want): void

关闭移动数据网络。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_NETWORK

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |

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
1. import { networkManager } from '@kit.MDMKit';
2. import { Want } from '@kit.AbilityKit';
3. import { networkManager } from '@kit.MDMKit';

5. let wantTemp: Want = {
6. // 需根据实际情况进行替换
7. bundleName: 'com.example.myapplication',
8. abilityName: 'EntryAbility'
9. };
10. try {
11. networkManager.turnOffMobileData(wantTemp);
12. console.info(`Turn off mobile data succeeded`);
13. } catch (err) {
14. console.error(`Failed to turn off mobile data. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.addApn20+

支持设备PhonePC/2in1Tablet

addApn(admin: Want, apnInfo: Record<string, string>): void

添加APN（Access Point Name，接入点名称）。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnInfo | Record<string, string> | 是 | 需要添加的APN参数信息。  - apnName：APN配置的名称标识符，必选。  - mcc：3位数字的移动国家代码，必选。  - mnc：2-3位数字的移动网络代码，必选。  - apn：接入点名称，必选。  - type：APN的服务类型，可选。  - user：APN身份验证的用户名，可选。  - password：APN身份验证的密码，可选。  - proxy：普通数据连接的代理服务器地址，可选。  - mmsproxy：彩信服务的专用代理地址，可选。  - authType：APN的认证协议类型，可选。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnInfo: Record<string, string> = {
10. //需根据实际情况进行替换
11. "apnName": "CTNET",
12. "apn": "CTNET",
13. "mnc": "11",
14. "mcc": "460",
15. };
16. try {
17. networkManager.addApn(wantTemp, apnInfo);
18. console.info(`Succeeded in adding apn.`);
19. } catch (err) {
20. console.error(`Failed to add apn. Code: ${err.code}, message: ${err.message}`);
21. }
```

## networkManager.deleteApn20+

支持设备PhonePC/2in1Tablet

deleteApn(admin: Want, apnId: string): void

删除APN。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnId | string | 是 | 需要删除的APN ID。可以通过[networkManager.queryApn](js-apis-enterprise-networkmanager.md#networkmanagerqueryapn20)获取设备信息。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnId: string = "1"; //需根据实际情况进行替换
10. try {
11. networkManager.deleteApn(wantTemp, apnId);
12. console.info(`Succeeded in deleting apn.`);
13. } catch (err) {
14. console.error(`Failed to delete apn. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.updateApn20+

支持设备PhonePC/2in1Tablet

updateApn(admin: Want, apnInfo: Record<string, string>, apnId: string): void

更新APN。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnInfo | Record<string, string> | 是 | 需要更新的APN参数信息。  - apnName：APN配置的名称标识符，可选。  - mcc：3位数字的移动国家代码，可选。  - mnc：2-3位数字的移动网络代码，可选。  - APN：接入点名称，可选。  - type：APN的服务类型，可选。  - user：APN身份验证的用户名，可选。  - password：APN身份验证的密码，可选。  - proxy：普通数据连接的代理服务器地址，可选。  - mmsproxy：彩信服务的专用代理地址，可选。  - authType：APN的认证协议类型，可选。 |
| apnId | string | 是 | 需要更新的APN ID。可以通过[networkManager.queryApn](js-apis-enterprise-networkmanager.md#networkmanagerqueryapn20)获取设备信息。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnInfo: Record<string, string> = {
10. //需根据实际情况进行替换
11. "apnName": "CTNET",
12. "apn": "CTNET",
13. "mnc": "11",
14. "mcc": "460",
15. };
16. let apnId: string = "1"; //需根据实际情况进行替换
17. try {
18. networkManager.updateApn(wantTemp, apnInfo, apnId);
19. console.info(`Succeeded in updating apn.`);
20. } catch (err) {
21. console.error(`Failed to update apn. Code: ${err.code}, message: ${err.message}`);
22. }
```

## networkManager.setPreferredApn20+

支持设备PhonePC/2in1Tablet

setPreferredApn(admin: Want, apnId: string): void

设置优选APN。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnId | string | 是 | 需要设置成优选的APN ID。可以通过[networkManager.queryApn](js-apis-enterprise-networkmanager.md#networkmanagerqueryapn20)获取设备信息。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnId: string = "1"; //需根据实际情况进行替换
10. try {
11. networkManager.setPreferredApn(wantTemp, apnId);
12. console.info(`Succeeded in setting preferred apn.`);
13. } catch (err) {
14. console.error(`Failed to set preferred apn. Code: ${err.code}, message: ${err.message}`);
15. }
```

## networkManager.queryApn20+

支持设备PhonePC/2in1Tablet

queryApn(admin: Want, apnInfo: Record<string, string>): Array<string>

查询符合特定APN信息的APN ID。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnInfo | Record<string, string> | 是 | APN的查询条件。  - apnName：APN配置的名称标识符，可选。  - mcc：3位数字的移动国家代码，可选。  - mnc：2-3位数字的移动网络代码，可选。  - apn：接入点名称，可选。  - type：APN的服务类型，可选。  - user：APN身份验证的用户名，可选。  - proxy：普通数据连接的代理服务器地址，可选。  - mmsproxy：彩信服务的专用代理地址，可选。  - authType：APN的认证协议类型，可选。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 满足要求的APN ID。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnInfo: Record<string, string> = {
10. //需根据实际情况进行替换
11. "apnName": "CTNET",
12. "apn": "CTNET",
13. "mnc": "11",
14. "mcc": "460",
15. };
16. try {
17. let queryResult: Array<string> = networkManager.queryApn(wantTemp, apnInfo);
18. console.info(`Succeeded in querying apn, result : ${JSON.stringify(queryResult)}`);
19. } catch (err) {
20. console.error(`Failed to query apn. Code: ${err.code}, message: ${err.message}`);
21. }
```

## networkManager.queryApn20+

支持设备PhonePC/2in1Tablet

queryApn(admin: Want, apnId: string): Record<string, string>

查询特定APN的APN参数信息。

**需要权限：** ohos.permission.ENTERPRISE_MANAGE_APN

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

**模型约束：** 此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| admin | [Want](js-apis-app-ability-want.md) | 是 | 企业设备管理扩展组件。 |
| apnId | string | 是 | 指定的APN ID。可以通过[networkManager.queryApn](js-apis-enterprise-networkmanager.md#networkmanagerqueryapn20)获取设备信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Record<string, string> | 指定APN ID的APN参数信息。  - apnName：APN配置的名称标识符。  - mcc：3位数字的移动国家代码。  - mnc：2-3位数字的移动网络代码。  - apn：接入点名称。  - type：APN的服务类型。  - user：APN身份验证的用户名。  - proxy：普通数据连接的代理服务器地址。  - mmsproxy：彩信服务的专用代理地址。  - authType：APN的认证协议类型。 |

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
1. import { Want } from '@kit.AbilityKit';
2. import { networkManager } from '@kit.MDMKit';

4. let wantTemp: Want = {
5. //需根据实际情况进行替换
6. bundleName: 'com.example.myapplication',
7. abilityName: 'EntryAbility',
8. };
9. let apnId: string = "1"; //需根据实际情况进行替换
10. try {
11. let queryResult: Record<string, string> = networkManager.queryApn(wantTemp, apnId);
12. console.info(`Succeeded in querying apn, result : ${JSON.stringify(queryResult)}`);
13. } catch (err) {
14. console.error(`Failed to query apn. Code: ${err.code}, message: ${err.message}`);
15. }
```

## FirewallRule

支持设备PhonePC/2in1Tablet

防火墙过滤规则。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| srcAddr | string | 否 | 是 | ip源地址。支持IP段，例如：192.168.0.0/22或者192.168.1.100-192.168.1.200 |
| destAddr | string | 否 | 是 | ip目标地址。支持IP段，例如：192.168.0.0/22或者192.168.1.100-192.168.1.200 |
| srcPort | string | 否 | 是 | 源端口。 |
| destPort | string | 否 | 是 | 目标端口。 |
| appUid | string | 否 | 是 | 应用uid。 |
| direction | [Direction](js-apis-enterprise-networkmanager.md#direction) | 否 | 是 | 规则链。  添加防火墙过滤规则时必填；  移除防火墙时非必填，当值为空时，表示清空所有的[Direction](js-apis-enterprise-networkmanager.md#direction)链，且srcAddr，destAddr，srcPort，destPort，appUid也必须传入空值。 |
| action | [Action](js-apis-enterprise-networkmanager.md#action) | 否 | 是 | 接收或者丢弃数据包。  添加防火墙过滤规则时必填；  移除防火墙时非必填，当值为空时，表示清空所有的匹配[Action](js-apis-enterprise-networkmanager.md#action)规则的链，且srcAddr，destAddr，srcPort，destPort，appUid也必须传入空值。 |
| protocol | [Protocol](js-apis-enterprise-networkmanager.md#protocol) | 否 | 是 | 网络协议。当值为ALL或者ICMP时，设置srcPort与destPort无效。 |

## DomainFilterRule

支持设备PhonePC/2in1Tablet

域名过滤规则。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| domainName | string | 否 | 是 | 域名。添加域名过滤规则时必填。 |
| appUid | string | 否 | 是 | 应用uid。 |
| action | [Action](js-apis-enterprise-networkmanager.md#action) | 否 | 是 | 接收或者丢弃数据包。  添加域名过滤规则时必填；  移除域名过滤规则时非必填，当值为空时，表示清空所有的匹配[Action](js-apis-enterprise-networkmanager.md#action)规则的链，且domainName，appUid也必须传入空值。 |
| direction15+ | [Direction](js-apis-enterprise-networkmanager.md#direction) | 否 | 是 | 规则链。  添加域名过滤规则时必填；  移除域名过滤规则时非必填，当值为空时，表示清空所有的[Direction](js-apis-enterprise-networkmanager.md#direction)链，且domainName，appUid也必须传入空值。 |

## Direction

支持设备PhonePC/2in1Tablet

规则链。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| INPUT | 0 | 输入链。 |
| OUTPUT | 1 | 输出链。 |
| FORWARD15+ | 2 | 转发链。 |

## Action

支持设备PhonePC/2in1Tablet

数据包的行为。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ALLOW | 0 | 接收数据包。 |
| DENY | 1 | 丢弃数据包。 |
| REJECT15+ | 2 | 拒绝数据包。 |

## Protocol

支持设备PhonePC/2in1Tablet

网络协议。

**系统能力：** SystemCapability.Customization.EnterpriseDeviceManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ALL | 0 | 全部网络协议。 |
| TCP | 1 | 网络协议TCP。 |
| UDP | 2 | 网络协议UDP。 |
| ICMP | 3 | 网络协议ICMP。 |
