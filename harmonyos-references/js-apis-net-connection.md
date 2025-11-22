---
title: '@ohos.net.connection (网络连接管理)-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-net-connection
generated: '2025-10-18 11:32:00'
---

网络连接管理提供管理网络一些基础能力，包括获取默认激活的数据网络、获取所有激活数据网络列表、开启关闭飞行模式、获取网络能力信息等功能。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

无特殊说明，接口默认不支持并发。

## 导入模块

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection }
from '@kit.NetworkKit';
```

## connection.createNetConnection

支持设备PhonePC/2in1TabletTVWearable

createNetConnection(netSpecifier?: NetSpecifier, timeout?: number): NetConnection

创建一个NetConnection对象，[netSpecifier](js-apis-net-connection.md#netspecifier)指定关注的网络的各项特征；timeout是超时时间(单位是毫秒)；netSpecifier是timeout的必要条件，两者都没有则表示关注默认网络。

**注意：** createNetConnection注册回调函数的数量不能超过2000（个），否则无法继续注册网络监听。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netSpecifier | [NetSpecifier](js-apis-net-connection.md#netspecifier) | 否 | 指定待关注网络的特征，缺省表示关注默认网络。 |
| timeout | number | 否 | 获取netSpecifier指定网络时的超时时间，传入值需为uint32_t范围内的整数，仅netSpecifier存在时生效，默认值为0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NetConnection](js-apis-net-connection.md#netconnection) | 所关注的网络的句柄。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. // 关注默认网络, 不需要传参。
4. let netConnection = connection.createNetConnection();

6. // 关注蜂窝网络，需要传入相关网络特征，timeout参数未传入说明未使用超时时间，此时timeout为0。
7. let netConnectionCellular = connection.createNetConnection({
8. netCapabilities: {
9. bearerTypes: [connection.NetBearType.BEARER_CELLULAR]
10. }
11. });
```

## connection.getDefaultNet

支持设备PhonePC/2in1TabletTVWearable

getDefaultNet(callback: AsyncCallback<NetHandle>): void

异步获取默认激活的数据网络，使用callback方式作为异步方法。可以使用[getNetCapabilities](js-apis-net-connection.md#connectiongetnetcapabilities)去获取网络类型、拥有能力等信息。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[NetHandle](js-apis-net-connection.md#nethandle)> | 是 | 回调函数。当成功获取默认激活的数据网络时，error为undefined，data为默认激活的数据网络；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet((error: BusinessError, data: connection.NetHandle) => {
5. if (error) {
6. console.error(`Failed to get default net. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data " + JSON.stringify(data));
10. });
```

## connection.getDefaultNet

支持设备PhonePC/2in1TabletTVWearable

getDefaultNet(): Promise<NetHandle>

异步获取默认激活的数据网络，使用Promise方式作为异步方法。可以使用[getNetCapabilities](js-apis-net-connection.md#connectiongetnetcapabilities)去获取网络的类型、拥有的能力等信息。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[NetHandle](js-apis-net-connection.md#nethandle)> | 以Promise形式返回默认激活的数据网络。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((data: connection.NetHandle) => {
4. console.info("Succeeded to get data: " + JSON.stringify(data));
5. });
```

## connection.getDefaultNetSync9+

支持设备PhonePC/2in1TabletTVWearable

getDefaultNetSync(): NetHandle

使用同步方法获取默认激活的数据网络。可以使用[getNetCapabilities](js-apis-net-connection.md#connectiongetnetcapabilities)去获取网络的类型、拥有的能力等信息。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NetHandle](js-apis-net-connection.md#nethandle) | 以同步方式返回默认激活的数据网络。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let netHandle = connection.getDefaultNetSync();
```

## connection.setAppHttpProxy11+

支持设备PhonePC/2in1TabletTVWearable

setAppHttpProxy(httpProxy: HttpProxy): void

设置应用级Http代理配置信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| httpProxy | [HttpProxy](js-apis-net-connection.md#httpproxy10) | 是 | 网络应用级Http代理配置信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100001 | Invalid http proxy. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let exclusionStr = "192.168,baidu.com";
5. let exclusionArray = exclusionStr.split(',');
6. connection.setAppHttpProxy({
7. host: "192.168.xx.xxx",
8. port: 8080,
9. exclusionList: exclusionArray
10. } as connection.HttpProxy);
```

## connection.getDefaultHttpProxy10+

支持设备PhonePC/2in1TabletTVWearable

getDefaultHttpProxy(callback: AsyncCallback<HttpProxy>): void

获取网络默认的代理配置信息。如果设置了全局代理，则会返回全局代理配置信息。如果进程使用[setAppNet](js-apis-net-connection.md#connectionsetappnet9)绑定到指定[NetHandle](js-apis-net-connection.md#nethandle)对应的网络，则返回[NetHandle](js-apis-net-connection.md#nethandle)对应网络的代理配置信息。在其它情况下，将返回默认网络的代理配置信息。使用callback方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[HttpProxy](js-apis-net-connection.md#httpproxy10)> | 是 | 回调函数。当成功获取网络默认的代理配置信息时，error为undefined，data为网络默认的代理配置信息；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultHttpProxy((error: BusinessError, data: connection.HttpProxy) => {
5. if (error) {
6. console.error(`Failed to get default http proxy. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.log("Succeeded to get data" + JSON.stringify(data));
10. });
```

## connection.getDefaultHttpProxy10+

支持设备PhonePC/2in1TabletTVWearable

getDefaultHttpProxy(): Promise<HttpProxy>

获取网络默认的代理配置信息。如果设置了全局代理，则会返回全局代理配置信息。如果进程使用[setAppNet](js-apis-net-connection.md#connectionsetappnet9)绑定到指定[NetHandle](js-apis-net-connection.md#nethandle)对应的网络，则返回[NetHandle](js-apis-net-connection.md#nethandle)对应网络的代理配置信息。在其它情况下，将返回默认网络的代理配置信息。使用Promise方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HttpProxy](js-apis-net-connection.md#httpproxy10)> | 以Promise形式返回网络默认的代理配置信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultHttpProxy().then((data: connection.HttpProxy) => {
5. console.info(JSON.stringify(data));
6. }).catch((error: BusinessError) => {
7. console.info(JSON.stringify(error));
8. });
```

## connection.getAppNet9+

支持设备PhonePC/2in1TabletTVWearable

getAppNet(callback: AsyncCallback<NetHandle>): void

异步获取App绑定的网络信息，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[NetHandle](js-apis-net-connection.md#nethandle)> | 是 | 回调函数。当成功获取App绑定的网络信息时，error为undefined，data为获取到App绑定的网络信息；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getAppNet((error: BusinessError, data: connection.NetHandle) => {
5. if (error) {
6. console.error(`Failed to get App net. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. })
```

## connection.getAppNet9+

支持设备PhonePC/2in1TabletTVWearable

getAppNet(): Promise<NetHandle>

异步获取App绑定的网络信息，使用Promise方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[NetHandle](js-apis-net-connection.md#nethandle)> | 以Promise形式返回App绑定的网络信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getAppNet().then((data: connection.NetHandle) => {
5. console.info(JSON.stringify(data));
6. }).catch((error: BusinessError) => {
7. console.info(JSON.stringify(error));
8. });
```

## connection.getAppNetSync10+

支持设备PhonePC/2in1TabletTVWearable

getAppNetSync(): NetHandle

使用同步方法获取App绑定的网络信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NetHandle](js-apis-net-connection.md#nethandle) | 返回App绑定的数据网络。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let netHandle = connection.getAppNetSync();
```

## connection.setAppNet9+

支持设备PhonePC/2in1TabletTVWearable

setAppNet(netHandle: NetHandle, callback: AsyncCallback<void>): void

将App异步绑定到特定的网络，绑定后App只能通过netHandle对应的网络访问网络，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当成功绑定App到指定网络时，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet((error: BusinessError, netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.setAppNet(netHandle, (error: BusinessError, data: void) => {
10. if (error) {
11. console.error(`Failed to get default net. Code:${error.code}, message:${error.message}`);
12. return;
13. }
14. console.info("Succeeded to get data: " + JSON.stringify(data));
15. });
16. });
```

## connection.setAppNet9+

支持设备PhonePC/2in1TabletTVWearable

setAppNet(netHandle: NetHandle): Promise<void>

将App异步绑定到特定的网络，绑定后App只能通过netHandle对应的网络访问网络。使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }

10. connection.setAppNet(netHandle).then(() => {
11. console.log("success");
12. }).catch((error: BusinessError) => {
13. console.error(JSON.stringify(error));
14. })
15. });
```

## connection.getAllNets

支持设备PhonePC/2in1TabletTVWearable

getAllNets(callback: AsyncCallback<Array<NetHandle>>): void

获取所有处于连接状态的网络列表，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[NetHandle](js-apis-net-connection.md#nethandle)>> | 是 | 回调函数。当成功获取所有处于连接状态的网络列表时，error为undefined，data为处于激活状态的数据网络列表；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getAllNets((error: BusinessError, data: connection.NetHandle[]) => {
5. if (error) {
6. console.error(`Failed to get all nets. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });
```

## connection.getAllNets

支持设备PhonePC/2in1TabletTVWearable

getAllNets(): Promise<Array<NetHandle>>

获取所有处于连接状态的网络列表，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[NetHandle](js-apis-net-connection.md#nethandle)>> | 以Promise形式返回处于激活状态的数据网络列表。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getAllNets().then((data: connection.NetHandle[]) => {
4. console.info("Succeeded to get data: " + JSON.stringify(data));
5. });
```

## connection.getAllNetsSync10+

支持设备PhonePC/2in1TabletTVWearable

getAllNetsSync(): Array<NetHandle>

使用同步方法获取所有处于连接状态的网络列表。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[NetHandle](js-apis-net-connection.md#nethandle)> | 返回所有处于连接状态的数据网络列表。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let netHandle = connection.getAllNetsSync();
```

## connection.getConnectionProperties

支持设备PhonePC/2in1TabletTVWearable

getConnectionProperties(netHandle: NetHandle, callback: AsyncCallback<ConnectionProperties>): void

获取netHandle对应的网络的连接信息，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |
| callback | AsyncCallback<[ConnectionProperties](js-apis-net-connection.md#connectionproperties)> | 是 | 回调函数。当成功获取netHandle对应的网络的连接信息时，error为undefined，data为获取的网络连接信息；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.getConnectionProperties(netHandle, (error: BusinessError, data: connection.ConnectionProperties) => {
10. if (error) {
11. console.error(`Failed to get connection properties. Code:${error.code}, message:${error.message}`);
12. return;
13. }
14. console.info("Succeeded to get data: " + JSON.stringify(data));
15. })
16. });
```

## connection.getConnectionProperties

支持设备PhonePC/2in1TabletTVWearable

getConnectionProperties(netHandle: NetHandle): Promise<ConnectionProperties>

获取netHandle对应的网络的连接信息，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ConnectionProperties](js-apis-net-connection.md#connectionproperties)> | 以Promise形式返回网络的连接信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
4. if (netHandle.netId == 0) {
5. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
6. return;
7. }

9. connection.getConnectionProperties(netHandle).then((data: connection.ConnectionProperties) => {
10. console.info("Succeeded to get data: " + JSON.stringify(data));
11. })
12. });
```

## connection.getConnectionPropertiesSync10+

支持设备PhonePC/2in1TabletTVWearable

getConnectionPropertiesSync(netHandle: NetHandle): ConnectionProperties

获取netHandle对应的网络的连接信息，使用同步方法返回。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ConnectionProperties](js-apis-net-connection.md#connectionproperties) | 返回网络的连接信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netHandle: connection.NetHandle;
5. let connectionproperties: connection.ConnectionProperties;

7. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
8. if (netHandle.netId == 0) {
9. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
10. return;
11. }
12. netHandle = connection.getDefaultNetSync();
13. connectionproperties = connection.getConnectionPropertiesSync(netHandle);
14. console.info("Succeeded to get connectionproperties: " + JSON.stringify(connectionproperties));
15. });
```

## connection.getNetCapabilities

支持设备PhonePC/2in1TabletTVWearable

getNetCapabilities(netHandle: NetHandle, callback: AsyncCallback<NetCapabilities>): void

获取netHandle对应网络的能力信息，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |
| callback | AsyncCallback<[NetCapabilities](js-apis-net-connection.md#netcapabilities)> | 是 | 回调函数。当成功获取netHandle对应网络的能力信息时，error为undefined，data为获取到的网络能力信息；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.getNetCapabilities(netHandle, (error: BusinessError, data: connection.NetCapabilities) => {
10. if (error) {
11. console.error(`Failed to get net capabilities. Code:${error.code}, message:${error.message}`);
12. return;
13. }
14. console.info("Succeeded to get data: " + JSON.stringify(data));
15. })
16. }).catch((error: BusinessError) => {
17. console.error(JSON.stringify(error));
18. });
```

## connection.getNetCapabilities

支持设备PhonePC/2in1TabletTVWearable

getNetCapabilities(netHandle: NetHandle): Promise<NetCapabilities>

获取netHandle对应网络的能力信息，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[NetCapabilities](js-apis-net-connection.md#netcapabilities)> | 以Promise形式返回网络的能力信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.getNetCapabilities(netHandle).then((data: connection.NetCapabilities) => {
10. console.info("Succeeded to get data: " + JSON.stringify(data));
11. })
12. }).catch((error: BusinessError) => {
13. console.error(JSON.stringify(error));
14. });
```

## connection.getNetCapabilitiesSync10+

支持设备PhonePC/2in1TabletTVWearable

getNetCapabilitiesSync(netHandle: NetHandle): NetCapabilities

获取netHandle对应网络的能力信息，使用同步方式返回。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [NetCapabilities](js-apis-net-connection.md#netcapabilities) | 返回网络的能力信息。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netHandle: connection.NetHandle;
5. let getNetCapabilitiesSync: connection.NetCapabilities;

7. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
8. if (netHandle.netId == 0) {
9. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
10. return;
11. }

13. getNetCapabilitiesSync = connection.getNetCapabilitiesSync(netHandle);
14. console.info("Succeeded to get net capabilities sync: " + JSON.stringify(getNetCapabilitiesSync));
15. });
```

## connection.isDefaultNetMetered9+

支持设备PhonePC/2in1TabletTVWearable

isDefaultNetMetered(callback: AsyncCallback<boolean>): void

检查当前网络上的数据流量使用是否被计费（例如：WiFi网络不会被计费，蜂窝网络会被计费）。使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<boolean> | 是 | 回调函数。当前网络上的数据流量是否被计费。true表示会被计费，false表示不会被计费。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.isDefaultNetMetered((error: BusinessError, data: boolean) => {
5. console.error(JSON.stringify(error));
6. console.log('data: ' + data);
7. });
```

## connection.isDefaultNetMetered9+

支持设备PhonePC/2in1TabletTVWearable

isDefaultNetMetered(): Promise<boolean>

检查当前网络上的数据流量使用是否被计费（例如：WiFi网络不会被计费，蜂窝网络会被计费）。使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。当前网络上的数据流量是否被计费。true表示会被计费，false表示不会被计费。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.isDefaultNetMetered().then((data: boolean) => {
4. console.log('data: ' + data);
5. });
```

## connection.isDefaultNetMeteredSync10+

支持设备PhonePC/2in1TabletTVWearable

isDefaultNetMeteredSync(): boolean

检查当前网络上的数据流量使用是否被计费（例如：WiFi网络不会被计费，蜂窝网络会被计费）。使用同步方式返回。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示当前网络上的数据流量是否被计费。true表示会被计费，false表示不会被计费。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let isMetered = connection.isDefaultNetMeteredSync();
```

## connection.hasDefaultNet

支持设备PhonePC/2in1TabletTVWearable

hasDefaultNet(callback: AsyncCallback<boolean>): void

检查默认数据网络是否被激活，使用callback方式作为异步方法。如果有默认数据网络，可以使用[getDefaultNet](js-apis-net-connection.md#connectiongetdefaultnet)去获取。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回true表示默认数据网络被激活，返回false表示没有被激活。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.hasDefaultNet((error: BusinessError, data: boolean) => {
5. console.error(JSON.stringify(error));
6. console.log('data: ' + data);
7. });
```

## connection.hasDefaultNet

支持设备PhonePC/2in1TabletTVWearable

hasDefaultNet(): Promise<boolean>

检查默认数据网络是否被激活，使用Promise方式作为异步方法。如果有默认数据网络，可以使用[getDefaultNet](js-apis-net-connection.md#connectiongetdefaultnet)去获取。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示默认数据网络被激活，返回false表示没有被激活。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.hasDefaultNet().then((data: boolean) => {
4. console.log('data: ' + data);
5. });
```

## connection.hasDefaultNetSync10+

支持设备PhonePC/2in1TabletTVWearable

hasDefaultNetSync(): boolean

检查默认数据网络是否被激活，使用同步方式返回接口。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示默认数据网络是否被激活。true表示默认数据网络被激活，false表示默认数据网络没有被激活。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let isDefaultNet = connection.hasDefaultNetSync();
```

## connection.reportNetConnected

支持设备PhonePC/2in1TabletTVWearable

reportNetConnected(netHandle: NetHandle, callback: AsyncCallback<void>): void

向网络管理上报网络处于可用状态，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO 和 ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄，参考[NetHandle](js-apis-net-connection.md#nethandle)。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当向网络管理报告网络处于可用状态成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. connection.reportNetConnected(netHandle, (error: BusinessError) => {
6. console.error(JSON.stringify(error));
7. });
8. });
```

## connection.reportNetConnected

支持设备PhonePC/2in1TabletTVWearable

reportNetConnected(netHandle: NetHandle): Promise<void>

向网络管理报告网络处于可用状态，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO 和 ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄，参考[NetHandle](js-apis-net-connection.md#nethandle)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
4. connection.reportNetConnected(netHandle).then(() => {
5. console.log(`report success`);
6. });
7. });
```

## connection.reportNetDisconnected

支持设备PhonePC/2in1TabletTVWearable

reportNetDisconnected(netHandle: NetHandle, callback: AsyncCallback<void>): void

向网络管理上报网络处于不可用状态，使用callback方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO 和 ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄，参考[NetHandle](js-apis-net-connection.md#nethandle)。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当向网络管理报告网络处于不可用状态成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet((error: BusinessError, netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.reportNetDisconnected(netHandle, (error: BusinessError, data: void) => {
10. if (error) {
11. console.error(`Failed to get default net. Code:${error.code}, message:${error.message}`);
12. return;
13. }
14. console.info("report success");
15. });
16. });
```

## connection.reportNetDisconnected

支持设备PhonePC/2in1TabletTVWearable

reportNetDisconnected(netHandle: NetHandle): Promise<void>

向网络管理上报网络处于不可用状态，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.GET_NETWORK_INFO 和 ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄，参考[NetHandle](js-apis-net-connection.md#nethandle)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回值的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
4. connection.reportNetDisconnected(netHandle).then( () => {
5. console.log(`report success`);
6. });
7. });
```

## connection.getAddressesByName

支持设备PhonePC/2in1TabletTVWearable

getAddressesByName(host: string, callback: AsyncCallback<Array<NetAddress>>): void

使用对应网络解析主机名以获取所有IP地址，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |
| callback | AsyncCallback<Array<[NetAddress](js-apis-net-connection.md#netaddress)>> | 是 | 回调函数。当使用默认网络解析主机名成功获取所有IP地址，error为undefined，data为获取到的所有IP地址；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getAddressesByName("xxxx", (error: BusinessError, data: connection.NetAddress[]) => {
5. if (error) {
6. console.error(`Failed to get addresses. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });
```

## connection.getAddressesByName

支持设备PhonePC/2in1TabletTVWearable

getAddressesByName(host: string): Promise<Array<NetAddress>>

使用对应网络解析主机名以获取所有IP地址，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[NetAddress](js-apis-net-connection.md#netaddress)>> | 以Promise形式返回所有IP地址。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getAddressesByName("xxxx").then((data: connection.NetAddress[]) => {
4. console.info("Succeeded to get data: " + JSON.stringify(data));
5. });
```

## connection.addCustomDnsRule11+

支持设备PhonePC/2in1TabletTVWearable

addCustomDnsRule(host: string, ip: Array<string>, callback: AsyncCallback<void>): void

为当前应用程序添加自定义host和对应的IP地址的映射，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要自定义解析的主机名。 |
| ip | Array<string> | 是 | 主机名所映射的IP地址列表。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当为当前应用程序添加自定义host和对应的ip地址的映射成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.addCustomDnsRule("xxxx", ["xx.xx.xx.xx","xx.xx.xx.xx"], (error: BusinessError, data: void) => {
5. if (error) {
6. console.error(`Failed to get add custom dns rule. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. })
```

## connection.addCustomDnsRule11+

支持设备PhonePC/2in1TabletTVWearable

addCustomDnsRule(host: string, ip: Array<string>): Promise<void>

为当前应用程序添加自定义host和对应的IP地址的映射，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要自定义解析的主机名。 |
| ip | Array<string> | 是 | 主机名所映射的IP地址列表。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.addCustomDnsRule("xxxx", ["xx.xx.xx.xx","xx.xx.xx.xx"]).then(() => {
5. console.info("success");
6. }).catch((error: BusinessError) => {
7. console.error(JSON.stringify(error));
8. })
```

## connection.removeCustomDnsRule11+

支持设备PhonePC/2in1TabletTVWearable

removeCustomDnsRule(host: string, callback: AsyncCallback<void>): void

删除当前应用程序中对应host的自定义DNS规则，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要删除自定义DNS规则的主机名。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当删除当前应用程序中对应host的自定义DNS规则成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.removeCustomDnsRule("xxxx", (error: BusinessError, data: void) => {
5. if (error) {
6. console.error(`Failed to remove custom dns rule. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. })
```

## connection.removeCustomDnsRule11+

支持设备PhonePC/2in1TabletTVWearable

removeCustomDnsRule(host: string): Promise<void>

删除当前应用程序中对应host的自定义DNS规则，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要删除自定义DNS规则的主机名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.removeCustomDnsRule("xxxx").then(() => {
5. console.log("success");
6. }).catch((error: BusinessError) => {
7. console.error(JSON.stringify(error));
8. })
```

## connection.clearCustomDnsRules11+

支持设备PhonePC/2in1TabletTVWearable

clearCustomDnsRules(callback: AsyncCallback<void>): void

删除当前应用程序的所有的自定义DNS规则，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当删除当前应用程序的所有的自定义DNS规则成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.clearCustomDnsRules((error: BusinessError, data: void) => {
5. if (error) {
6. console.error(`Failed to clear custom dns rules. Code:${error.code}, message:${error.message}`);
7. return;
8. }
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. })
```

## connection.clearCustomDnsRules11+

支持设备PhonePC/2in1TabletTVWearable

clearCustomDnsRules(): Promise<void>

删除当前应用程序的所有的自定义DNS规则，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.clearCustomDnsRules().then(() => {
5. console.log("success");
6. }).catch((error: BusinessError) => {
7. console.error(JSON.stringify(error));
8. })
```

## connection.setPacFileUrl20+

支持设备PhonePC/2in1TabletTVWearable

setPacFileUrl(pacFileUrl: string): void

设置当前PAC脚本（Proxy Auto-Configuration Script，代理自动配置脚本）的URL地址，比如：http://127.0.0.1:21998/PacProxyScript.pac。通过解析脚本地址可以获取代理信息。

**需要权限**：ohos.permission.SET_PAC_URL

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pacFileUrl | string | 是 | 当前PAC脚本的URL地址。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100002 | Failed to connect to the service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let pacFileUrl = "http://example.com/proxy.pac";
4. connection.setPacFileUrl(pacFileUrl);
```

## connection.getPacFileUrl20+

支持设备PhonePC/2in1TabletTVWearable

getPacFileUrl(): string

获取当前PAC脚本的URL地址。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 当前PAC脚本的URL地址，如果没有PAC脚本则返回空字符串。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let pacFileUrl = connection.getPacFileUrl();
4. console.info(pacFileUrl);
```

## connection.findProxyForUrl20+

支持设备PhonePC/2in1TabletTVWearable

findProxyForUrl(url: string): string

根据给定的URL查找PAC代理信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| url | string | 是 | 要查找代理信息的URL。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回代理信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let proxyInfo = connection.findProxyForUrl("http://example.com");
4. console.info(proxyInfo);
```

## connection.setPacUrl15+

支持设备PhonePC/2in1TabletTVWearable

setPacUrl(pacUrl: string): void

设置系统级代理自动配置（Proxy Auto Config，PAC）脚本地址。

**需要权限**：ohos.permission.SET_PAC_URL

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pacUrl | string | 是 | 需要设置的PAC脚本的地址，该接口不会对脚本地址进行校验。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let pacUrl = "xxx";
4. connection.setPacUrl(pacUrl);
```

## connection.getPacUrl15+

支持设备PhonePC/2in1TabletTVWearable

getPacUrl(): string

获取系统级代理自动配置（PAC）脚本地址。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回PAC脚本地址。PAC脚本不存在时，抛出2100003错误码。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. let pacUrl = connection.getPacUrl();
```

## connection.setNetExtAttribute20+

支持设备PhonePC/2in1TabletTVWearable

setNetExtAttribute(netHandle: NetHandle, netExtAttribute: string): Promise<void>

为netHandle对应的网络设置扩展属性，标识网络的安全级别。使用Promise异步回调。

说明

该接口所需的权限目前仅支持PC设备。

**需要权限**：ohos.permission.SET_NET_EXT_ATTRIBUTE

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |
| netExtAttribute | string | 是 | 需要设置的网络扩展属性。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. let netExtAttribute: string = "xxx";
10. connection.setNetExtAttribute(netHandle, netExtAttribute).then(() => {
11. console.info("setNetExtAttribute success");
12. }).catch((error: BusinessError) => {
13. console.error("setNetExtAttribute failed, err: " + error.code);
14. })
15. });
```

## connection.setNetExtAttributeSync20+

支持设备PhonePC/2in1TabletTVWearable

setNetExtAttributeSync(netHandle: NetHandle, netExtAttribute: string): void

使用同步方法为netHandle对应的网络设置扩展属性，标识网络的安全级别。

说明

该接口所需的权限目前仅支持PC设备。

**需要权限**：ohos.permission.SET_NET_EXT_ATTRIBUTE

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |
| netExtAttribute | string | 是 | 需要设置的网络扩展属性。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netExtAttribute: string = "xxx";
5. let netHandle = connection.getDefaultNetSync();
6. if (netHandle.netId != 0) {
7. connection.setNetExtAttributeSync(netHandle, netExtAttribute);
8. }
```

## connection.getNetExtAttribute20+

支持设备PhonePC/2in1TabletTVWearable

getNetExtAttribute(netHandle: NetHandle): Promise<string>

获取netHandle对应网络的扩展属性，以确定网络的安全级别。使用Promise异步回调。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。以Promise形式返回的网络扩展属性。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. connection.getNetExtAttribute(netHandle).then((netExtAttribute: string) => {
10. console.info("getNetExtAttribute: " + netExtAttribute);
11. }).catch((error: BusinessError) => {
12. console.error("getNetExtAttribute failed, err: " + error.code);
13. })
14. });
```

## connection.getNetExtAttributeSync20+

支持设备PhonePC/2in1TabletTVWearable

getNetExtAttributeSync(netHandle: NetHandle): string

使用同步方法获取netHandle对应网络的扩展属性，以确定网络的安全级别。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 是 | 数据网络的句柄。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 以同步方式返回的网络扩展属性。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netHandle = connection.getDefaultNetSync();
5. if (netHandle.netId != 0) {
6. let netExtAttribute: string = connection.getNetExtAttributeSync(netHandle);
7. console.info("getNetExtAttribute: " + netExtAttribute);
8. }
```

## NetConnection

支持设备PhonePC/2in1TabletTVWearable

网络连接的句柄。

说明

（1）设备从无网络状态转变为有网络状态时，将触发netAvailable事件、netCapabilitiesChange事件和netConnectionPropertiesChange事件；

（2）接收到netAvailable事件后，若设备从有网络状态转变为无网络状态，将触发netLost事件；

（3）若未接收到netAvailable事件，则将直接接收到netUnavailable事件；

（4）设备从WiFi网络切换至蜂窝网络时，将先触发netLost事件（WiFi丢失），随后触发netAvailable事件（蜂窝可用）。

### register

支持设备PhonePC/2in1TabletTVWearable

register(callback: AsyncCallback<void>): void

订阅指定网络状态变化的通知。如需监听特定事件，确保调用on监听事件后再调用register进行注册。

**注意：** 使用完register接口后需要及时调用unregister取消注册。

**需要权限**：ohos.permission.GET_NETWORK_INFO

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当订阅指定网络状态变化的通知成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2101008 | The callback already exists. |
| 2101022 | The number of requests exceeded the maximum allowed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netCon: connection.NetConnection = connection.createNetConnection();
5. netCon.register((error: BusinessError) => {
6. console.error(JSON.stringify(error));
7. });
```

### unregister

支持设备PhonePC/2in1TabletTVWearable

unregister(callback: AsyncCallback<void>): void

取消订阅默认网络状态变化的通知。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 回调函数。当取消订阅指定网络状态变化的通知成功，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2101007 | The callback does not exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let netCon: connection.NetConnection = connection.createNetConnection();
5. netCon.unregister((error: BusinessError) => {
6. console.error(JSON.stringify(error));
7. });
```

### on('netAvailable')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netAvailable', callback: Callback<NetHandle>): void

订阅网络可用事件。此接口需在调用register接口之前调用。若无需接收网络状态变化的回调通知，应使用unregister取消订阅默认的网络状态变化通知。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netAvailable'。  netAvailable：数据网络可用事件。 |
| callback | Callback<[NetHandle](js-apis-net-connection.md#nethandle)> | 是 | 回调函数，返回数据网络句柄。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络可用事件。
8. netCon.on('netAvailable', (data: connection.NetHandle) => {
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });

12. // 注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络可用事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

### on('netBlockStatusChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netBlockStatusChange', callback: Callback<NetBlockStatusInfo>): void

订阅网络阻塞状态事件。此接口需要在调用register接口之前调用。若无需接收网络状态变化的回调通知，应使用unregister取消订阅默认的网络状态变化通知。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netBlockStatusChange'。  netBlockStatusChange：网络阻塞状态事件。 |
| callback | Callback<[NetBlockStatusInfo](js-apis-net-connection.md#netblockstatusinfo11)> | 是 | 回调函数，获取网络阻塞状态信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络阻塞状态事件。
8. netCon.on('netBlockStatusChange', (data: connection.NetBlockStatusInfo) => {
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });

12. // 注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络阻塞状态事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

### on('netCapabilitiesChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netCapabilitiesChange', callback: Callback<NetCapabilityInfo>): void

订阅网络能力变化事件。此接口要在register接口调用前调用，不需要网络状态变化回调通知时，使用unregister取消订阅默认网络状态变化的通知。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netCapabilitiesChange'。  netCapabilitiesChange：网络能力变化事件。 |
| callback | Callback<[NetCapabilityInfo](js-apis-net-connection.md#netcapabilityinfo10)> | 是 | 回调函数，返回数据网络句柄(netHandle)和网络的能力信息(netCap)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络能力变化事件。
8. netCon.on('netCapabilitiesChange', (data: connection.NetCapabilityInfo) => {
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });

12. //  注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络能力变化事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

### on('netConnectionPropertiesChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netConnectionPropertiesChange', callback: Callback<NetConnectionPropertyInfo>): void

订阅网络连接信息变化事件。此接口要在register接口调用前调用，不需要网络状态变化回调通知时，使用unregister取消订阅默认网络状态变化的通知。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netConnectionPropertiesChange'。  netConnectionPropertiesChange：网络连接信息变化事件。 |
| callback | Callback<[NetConnectionPropertyInfo](js-apis-net-connection.md#netconnectionpropertyinfo11)> | 是 | 回调函数，获取网络连接属性信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络连接信息变化事件。
8. netCon.on('netConnectionPropertiesChange', (data: connection.NetConnectionPropertyInfo) => {
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });

12. // 注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络连接信息变化事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

### on('netLost')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netLost', callback: Callback<NetHandle>): void

订阅网络丢失事件。此接口要在register接口调用前调用，不需要网络状态变化回调通知时，使用unregister取消订阅默认网络状态变化的通知。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netLost'。  netLost：网络严重中断或正常断开事件。 |
| callback | Callback<[NetHandle](js-apis-net-connection.md#nethandle)> | 是 | 回调函数，数据网络句柄(netHandle)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络丢失事件。
8. netCon.on('netLost', (data: connection.NetHandle) => {
9. console.info("Succeeded to get data: " + JSON.stringify(data));
10. });

12. // 注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络丢失事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

### on('netUnavailable')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'netUnavailable', callback: Callback<void>): void

订阅网络不可用事件。此接口要在register接口调用前调用，不需要网络状态变化回调通知时，使用unregister取消订阅默认网络状态变化的通知。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 订阅事件，固定为'netUnavailable'。  netUnavailable：网络不可用事件。 |
| callback | Callback<void> | 是 | 回调函数，无返回结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 创建NetConnection对象。
5. let netCon: connection.NetConnection = connection.createNetConnection();

7. // 先使用on接口订阅网络不可用事件。
8. netCon.on('netUnavailable', () => {
9. console.info("Succeeded to get unavailable net event");
10. });

12. // 注册网络状态变化事件。此接口要在调用on后调用。
13. netCon.register((error: BusinessError) => {
14. console.error(JSON.stringify(error));
15. });

17. // 使用unregister接口取消订阅网络不可用事件。
18. netCon.unregister((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
```

## NetHandle

支持设备PhonePC/2in1TabletTVWearable

数据网络的句柄。

在调用NetHandle的方法之前，需要先获取NetHandle对象。

**系统能力**：SystemCapability.Communication.NetManager.Core

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| netId | number | 否 | 否 | 网络ID，取值为0代表没有默认网络，其余取值必须大于等于100。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

### bindSocket9+

支持设备PhonePC/2in1TabletTVWearable

bindSocket(socketParam: TCPSocket | UDPSocket, callback: AsyncCallback<void>): void

将TCPSocket或UDPSocket绑定到当前NetHandle对应的网络，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| socketParam | [TCPSocket](js-apis-socket.md#tcpsocket) | [UDPSocket](js-apis-socket.md#udpsocket) | 是 | 待绑定的TCPSocket或UDPSocket对象。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当TCPSocket或UDPSocket成功绑定到当前网络，error为undefined，否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection, socket } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. interface Data {
5. message: ArrayBuffer,
6. remoteInfo: socket.SocketRemoteInfo
7. }

9. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
10. if (netHandle.netId == 0) {
11. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
12. }
13. let tcp : socket.TCPSocket = socket.constructTCPSocketInstance();
14. let udp : socket.UDPSocket = socket.constructUDPSocketInstance();
15. let socketType = "TCPSocket";
16. if (socketType == "TCPSocket") {
17. tcp.bind({address:"192.168.xxx.xxx",
18. port:8080,
19. family:1} as socket.NetAddress, (error: Error) => {
20. if (error) {
21. console.error('bind fail');
22. return;
23. }
24. netHandle.bindSocket(tcp, (error: BusinessError, data: void) => {
25. if (error) {
26. console.error(`Failed to bind socket. Code:${error.code}, message:${error.message}`);
27. return;
28. } else {
29. console.info(JSON.stringify(data));
30. }
31. });
32. });
33. } else {
34. let callback: (value: Data) => void = (value: Data) => {
35. console.log("on message, message:" + value.message + ", remoteInfo:" + value.remoteInfo);
36. };
37. udp.bind({address:"192.168.xxx.xxx",
38. port:8080,
39. family:1} as socket.NetAddress, (error: BusinessError) => {
40. if (error) {
41. console.error(`Failed to bind. Code:${error.code}, message:${error.message}`);
42. return;
43. }
44. udp.on('message', (data: Data) => {
45. console.info("Succeeded to get data: " + JSON.stringify(data));
46. });
47. netHandle.bindSocket(udp, (error: BusinessError, data: void) => {
48. if (error) {
49. console.error(`Failed to bind socket. Code:${error.code}, message:${error.message}`);
50. return;
51. } else {
52. console.info(JSON.stringify(data));
53. }
54. });
55. });
56. }
57. })
```

### bindSocket9+

支持设备PhonePC/2in1TabletTVWearable

bindSocket(socketParam: TCPSocket | UDPSocket): Promise<void>

将TCPSocket或UDPSocket绑定到当前NetHandle对应的网络，使用Promise方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| socketParam | [TCPSocket](js-apis-socket.md#tcpsocket) | [UDPSocket](js-apis-socket.md#udpsocket) | 是 | 待绑定的TCPSocket或UDPSocket对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection, socket } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. interface Data {
5. message: ArrayBuffer,
6. remoteInfo: socket.SocketRemoteInfo
7. }

9. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
10. if (netHandle.netId == 0) {
11. // 当前没有已连接的网络时，netHandle的netId为0，属于异常场景。可根据实际情况添加处理机制。
12. return;
13. }
14. let tcp : socket.TCPSocket = socket.constructTCPSocketInstance();
15. let udp : socket.UDPSocket = socket.constructUDPSocketInstance();
16. let socketType = "TCPSocket";
17. if (socketType == "TCPSocket") {
18. tcp.bind({address:"192.168.xxx.xxx",
19. port:8080,
20. family:1} as socket.NetAddress, (error: Error) => {
21. if (error) {
22. console.error('bind fail');
23. return;
24. }
25. netHandle.bindSocket(tcp).then(() => {
26. console.info("bind socket success");
27. }).catch((error: BusinessError) => {
28. console.error(`Failed to bind socket. Code:${error.code}, message:${error.message}`);
29. });
30. });
31. } else {
32. let callback: (value: Data) => void = (value: Data) => {
33. console.log("on message, message:" + value.message + ", remoteInfo:" + value.remoteInfo);
34. }
35. udp.bind({address:"192.168.xxx.xxx",
36. port:8080,
37. family:1} as socket.NetAddress, (error: BusinessError) => {
38. if (error) {
39. console.error(`Failed to bind. Code:${error.code}, message:${error.message}`);
40. return;
41. }
42. udp.on('message', (data: Data) => {
43. console.info("Succeeded to get data: " + JSON.stringify(data));
44. });
45. netHandle.bindSocket(udp).then(() => {
46. console.info("bind socket success");
47. }).catch((error: BusinessError) => {
48. console.error(`Failed to bind socket. Code:${error.code}, message:${error.message}`);
49. });
50. });
51. }
52. });
```

### getAddressesByName

支持设备PhonePC/2in1TabletTVWearable

getAddressesByName(host: string, callback: AsyncCallback<Array<NetAddress>>): void

使用当前NetHandle对应的网络解析主机名获取到的所有IP地址，使用callback方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |
| callback | AsyncCallback<Array<[NetAddress](js-apis-net-connection.md#netaddress)>> | 是 | 回调函数。当使用对应网络解析主机名成功获取所有IP地址，error为undefined，data为获取到的所有IP地址；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandler的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. let host = "xxxx";
10. netHandle.getAddressesByName(host, (error: BusinessError, data: connection.NetAddress[]) => {
11. if (error) {
12. console.error(`Failed to get addresses. Code:${error.code}, message:${error.message}`);
13. return;
14. }
15. console.info("Succeeded to get data: " + JSON.stringify(data));
16. });
17. });
```

### getAddressesByName

支持设备PhonePC/2in1TabletTVWearable

getAddressesByName(host: string): Promise<Array<NetAddress>>

使用当前NetHandle对应的网络解析主机名获取到的所有IP地址，使用Promise方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[NetAddress](js-apis-net-connection.md#netaddress)>> | 以Promise形式返回所有IP地址。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
4. if (netHandle.netId == 0) {
5. // 当前没有已连接的网络时，netHandler的netId为0，属于异常场景。可根据实际情况添加处理机制。
6. return;
7. }
8. let host = "xxxx";
9. netHandle.getAddressesByName(host).then((data: connection.NetAddress[]) => {
10. console.info("Succeeded to get data: " + JSON.stringify(data));
11. });
12. });
```

### getAddressByName

支持设备PhonePC/2in1TabletTVWearable

getAddressByName(host: string, callback: AsyncCallback<NetAddress>): void

使用当前NetHandle对应的网络解析主机名获取到的第一个IP地址，使用callback方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |
| callback | AsyncCallback<[NetAddress](js-apis-net-connection.md#netaddress)> | 是 | 回调函数。当使用对应网络解析主机名获取第一个IP地址成功，error为undefined，data为获取的第一个IP地址；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
5. if (netHandle.netId == 0) {
6. // 当前没有已连接的网络时，netHandler的netId为0，属于异常场景。可根据实际情况添加处理机制。
7. return;
8. }
9. let host = "xxxx";
10. netHandle.getAddressByName(host, (error: BusinessError, data: connection.NetAddress) => {
11. if (error) {
12. console.error(`Failed to get address. Code:${error.code}, message:${error.message}`);
13. return;
14. }
15. console.info("Succeeded to get data: " + JSON.stringify(data));
16. });
17. });
```

### getAddressByName

支持设备PhonePC/2in1TabletTVWearable

getAddressByName(host: string): Promise<NetAddress>

使用当前NetHandle对应的网络解析主机名获取到的第一个IP地址，使用Promise方式作为异步方法。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| host | string | 是 | 需要解析的主机名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[NetAddress](js-apis-net-connection.md#netaddress)> | 以Promise形式返回第一个IP地址。 |

**错误码：**

以下错误码的详细介绍请参见[网络连接管理错误码](errorcode-net-connection.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. |
| 2100001 | Invalid parameter value. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';

3. connection.getDefaultNet().then((netHandle: connection.NetHandle) => {
4. if (netHandle.netId == 0) {
5. // 当前没有已连接的网络时，netHandler的netId为0，属于异常场景。可根据实际情况添加处理机制。
6. return;
7. }
8. let host = "xxxx";
9. netHandle.getAddressByName(host).then((data: connection.NetAddress) => {
10. console.info("Succeeded to get data: " + JSON.stringify(data));
11. });
12. });
```

## NetCap

支持设备PhonePC/2in1TabletTVWearable

网络具体能力。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NET_CAPABILITY_MMS | 0 | 表示网络可以访问运营商的MMSC（Multimedia Message Service，多媒体短信服务）发送和接收彩信。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_NOT_METERED | 11 | 表示网络流量未被计费。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_INTERNET | 12 | 表示该网络应具有访问Internet的能力，此能力由网络提供者设置，但该网络访问Internet的连通性并未被网络管理成功验证。网络连通性可以通过NET_CAPABILITY_VALIDATED和NET_CAPABILITY_CHECKING_CONNECTIVITY判断。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_NOT_VPN | 15 | 表示网络不使用VPN（Virtual Private Network，虚拟专用网络）。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_VALIDATED | 16 | 表示网络管理通过该网络与华为云地址成功建立连接，此能力由网络管理模块设置。  **注意：** 网络管理可能会与华为云地址建立连接失败，导致网络能力不具备此标记位，但不完全代表该网络无法访问互联网。另外，对于新完成连接的网络，由于网络正在进行连通性验证，此值可能无法反映真实的验证结果。对此，应用可以通过NET_CAPABILITY_CHECKING_CONNECTIVITY12+检查网络是否正在检测连通性。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_PORTAL12+ | 17 | 表示系统发现该网络存在强制网络门户，需要用户登陆认证，该能力由网络管理模块设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NET_CAPABILITY_CHECKING_CONNECTIVITY12+ | 31 | 表示网络管理正在检验当前网络的连通性，此值会在网络连接时设置。当此值存在时，NET_CAPABILITY_VALIDATED的值不准确，连通性检测结束后不再设置，此时可以通过判断NetCap是否包含NET_CAPABILITY_VALIDATED判断连通性。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## NetBearType

支持设备PhonePC/2in1TabletTVWearable

网络类型。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BEARER_CELLULAR | 0 | 蜂窝网络。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BEARER_WIFI | 1 | Wi-Fi网络。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BEARER_BLUETOOTH12+ | 2 | 蓝牙网络。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| BEARER_ETHERNET | 3 | 以太网网络。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BEARER_VPN12+ | 4 | VPN网络。 |

## HttpProxy10+

支持设备PhonePC/2in1TabletTVWearable

网络代理配置信息

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| host | string | 否 | 否 | 代理服务器主机名。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| port | number | 否 | 否 | 主机端口。取值范围[0,65535]。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| exclusionList | Array<string> | 否 | 否 | 不使用代理的主机名列表，主机名支持域名、IP地址以及通配符形式，详细匹配规则如下：  1、域名匹配规则：  （1）完全匹配：代理服务器主机名只要与列表中的任意一个主机名完全相同，就可以匹配。  （2）包含匹配：代理服务器主机名只要包含列表中的任意一个主机名，就可以匹配。  例如，如果在主机名列表中设置了 “ample.com”，则 “ample.com”、“www.ample.com”、“ample.com:80”都会被匹配，而 “www.example.com”、“ample.com.org”则不会被匹配。  2、IP地址匹配规则：代理服务器主机名只要与列表中的任意一个IP地址完全相同，就可以匹配。  3、域名跟IP地址可以同时添加到列表中进行匹配。  4、单个“\*”是唯一有效的通配符，当列表中只有通配符时，将与所有代理服务器主机名匹配，表示禁用代理。通配符只能单独添加，不可以与其他域名、IP地址一起添加到列表中，否则通配符将不生效。  5、匹配规则不区分主机名大小写。  6、匹配主机名时，不考虑http和https等协议前缀。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| username12+ | string | 否 | 是 | 使用代理的用户名。 |
| password12+ | string | 否 | 是 | 使用代理的用户密码。 |

## NetSpecifier

支持设备PhonePC/2in1TabletTVWearable

提供承载数据网络能力的实例。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| netCapabilities | [NetCapabilities](js-apis-net-connection.md#netcapabilities) | 否 | 否 | 存储数据网络的传输能力和承载类型。 |
| bearerPrivateIdentifier | string | 否 | 是 | 网络标识符，蜂窝网络的标识符是"slot0"（对应SIM卡1）、"slot1"（对应SIM卡2）。从API12开始可以通过传递注册的WLAN热点信息表示应用希望激活的指定的WLAN网络。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { connection } from '@kit.NetworkKit';
2. import { wifiManager } from '@kit.ConnectivityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let config: wifiManager.WifiDeviceConfig = {
6. ssid: "TEST",
7. preSharedKey: "**********",
8. securityType: wifiManager.WifiSecurityType.WIFI_SEC_TYPE_PSK
9. };
10. // 通过wifiManager.addCandidateConfig获取注册WLAN的networkId。
11. wifiManager.addCandidateConfig(config,(error,networkId) => {
12. let netConnectionWlan = connection.createNetConnection({
13. netCapabilities: {
14. bearerTypes: [connection.NetBearType.BEARER_WIFI]
15. },
16. bearerPrivateIdentifier: `${networkId}`
17. });
18. netConnectionWlan.register((error: BusinessError) => {
19. console.error(JSON.stringify(error));
20. });
21. });
```

## NetCapabilityInfo10+

支持设备PhonePC/2in1TabletTVWearable

提供承载数据网络能力的实例。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 否 | 否 | 数据网络句柄。 |
| netCap | [NetCapabilities](js-apis-net-connection.md#netcapabilities) | 否 | 否 | 存储数据网络的传输能力和承载类型。 |

## NetCapabilities

支持设备PhonePC/2in1TabletTVWearable

网络的能力集。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| linkUpBandwidthKbps | number | 否 | 是 | 上行（设备到网络）带宽，单位(kb/s)。0表示无法评估当前网络带宽。 |
| linkDownBandwidthKbps | number | 否 | 是 | 下行（网络到设备）带宽，单位(kb/s)。0表示无法评估当前网络带宽。 |
| networkCap | Array<[NetCap](js-apis-net-connection.md#netcap)> | 否 | 是 | 网络具体能力。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| bearerTypes | Array<[NetBearType](js-apis-net-connection.md#netbeartype)> | 否 | 否 | 网络类型。数组里面只包含了一种网络类型。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## NetConnectionPropertyInfo11+

支持设备PhonePC/2in1TabletTVWearable

网络连接信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 否 | 否 | 数据网络句柄(netHandle)。 |
| connectionProperties | [ConnectionProperties](js-apis-net-connection.md#connectionproperties) | 否 | 否 | 网络连接属性。 |

## NetBlockStatusInfo11+

支持设备PhonePC/2in1TabletTVWearable

获取网络状态信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| netHandle | [NetHandle](js-apis-net-connection.md#nethandle) | 否 | 否 | 数据网络句柄(netHandle)。 |
| blocked | boolean | 否 | 否 | 标识当前网络是否是堵塞状态。true：标识当前网络是堵塞状态；false：标识当前网络不是堵塞状态。 |

## ConnectionProperties

支持设备PhonePC/2in1TabletTVWearable

网络连接信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| interfaceName | string | 否 | 否 | 网卡名称。 |
| domains | string | 否 | 否 | 域名。 |
| linkAddresses | Array<[LinkAddress](js-apis-net-connection.md#linkaddress)> | 否 | 否 | 链路信息。 |
| routes | Array<[RouteInfo](js-apis-net-connection.md#routeinfo)> | 否 | 否 | 路由信息。 |
| dnses | Array<[NetAddress](js-apis-net-connection.md#netaddress)> | 否 | 否 | 网络地址，参考[NetAddress](js-apis-net-connection.md#netaddress)。 |
| mtu | number | 否 | 否 | 最大传输单元。 |

## RouteInfo

支持设备PhonePC/2in1TabletTVWearable

网络路由信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| interface | string | 否 | 否 | 网卡名称。 |
| destination | [LinkAddress](js-apis-net-connection.md#linkaddress) | 否 | 否 | 目的地址。 |
| gateway | [NetAddress](js-apis-net-connection.md#netaddress) | 否 | 否 | 网关地址。 |
| hasGateway | boolean | 否 | 否 | 是否有网关。true：有网关；false：无网关。 |
| isDefaultRoute | boolean | 否 | 否 | 是否为默认路由。true：默认路由；false：非默认路由。 |
| isExcludedRoute20+ | boolean | 否 | 是 | 是否为排除路由。true表示排除路由，false表示非排除路由，默认值为false。 |

## LinkAddress

支持设备PhonePC/2in1TabletTVWearable

网络链路信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | [NetAddress](js-apis-net-connection.md#netaddress) | 否 | 否 | 链路地址。 |
| prefixLength | number | 否 | 否 | 链路地址前缀的长度。 |

## NetAddress

支持设备PhonePC/2in1TabletTVWearable

网络地址。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| address | string | 否 | 否 | 地址。 |
| family | number | 否 | 是 | IPv4 = 1，IPv6 = 2，默认IPv4。 |
| port | number | 否 | 是 | 端口，取值范围[0, 65535]，默认值为0。 |

## HttpRequest

支持设备PhonePC/2in1TabletTVWearableLite Wearable

type HttpRequest = http.HttpRequest

定义一个HTTP请求，可以通过[http.createHttp](js-apis-http.md#httpcreatehttp)创建。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetStack

| 类型 | 说明 |
| --- | --- |
| http.HttpRequest | 定义HTTP请求任务。在调用HttpRequest提供的API之前。 |

## TCPSocket

支持设备PhonePC/2in1TabletTVWearableLite Wearable

type TCPSocket = socket.TCPSocket

定义一个TCPSocket对象，可以通过[socket.constructTCPSocketInstance](js-apis-socket.md#socketconstructtcpsocketinstance7)创建。

**系统能力**：SystemCapability.Communication.NetStack

| 类型 | 说明 |
| --- | --- |
| socket.TCPSocket | 定义一个TCPSocket连接。 |

## UDPSocket

支持设备PhonePC/2in1TabletTVWearableLite Wearable

type UDPSocket = socket.UDPSocket

定义一个UDPSocket对象，可以通过[socket.constructUDPSocketInstance](js-apis-socket.md#socketconstructudpsocketinstance)创建。

**系统能力**：SystemCapability.Communication.NetStack

| 类型 | 说明 |
| --- | --- |
| socket.UDPSocket | 定义UDPSocket连接。 |
