---
title: '@ohos.net.statistics (流量管理)-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-net-statistics
generated: '2025-10-18 11:32:57'
---

流量管理模块提供获取指定网卡实时上行、下行流量等能力。

说明

本模块首批接口从 API version 10 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics }
from '@kit.NetworkKit';
```

## statistics.getIfaceRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getIfaceRxBytes(nic: string, callback: AsyncCallback<number>): void

获取指定网卡实时下行流量，使用callback方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nic | string | 是 | 指定查询的网卡名。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取网卡实时下行流量时，error 为 undefined，stats 为获取到的网卡实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getIfaceRxBytes("wlan0", (error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getIfaceRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getIfaceRxBytes(nic: string): Promise<number>

获取指定网卡实时下行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nic | string | 是 | 指定查询的网卡名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回网卡实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getIfaceRxBytes("wlan0").then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getIfaceTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getIfaceTxBytes(nic: string, callback: AsyncCallback<number>): void

获取指定网卡实时上行流量，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nic | string | 是 | 指定查询的网卡名。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取网卡实时上行流量时，error 为 undefined，stats 为获取到的网卡实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getIfaceTxBytes("wlan0", (error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getIfaceTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getIfaceTxBytes(nic: string): Promise<number>

获取指定网卡实时上行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nic | string | 是 | 指定查询的网卡名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回网卡实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getIfaceTxBytes("wlan0").then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getCellularRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getCellularRxBytes(callback: AsyncCallback<number>): void

获取蜂窝实时下行流量，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取蜂窝实时下行流量时，error 为 undefined，stats 为获取到的蜂窝实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getCellularRxBytes((error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getCellularRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getCellularRxBytes(): Promise<number>

获取蜂窝实时下行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回蜂窝实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getCellularRxBytes().then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getCellularTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getCellularTxBytes(callback: AsyncCallback<number>): void

获取蜂窝实时上行流量，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取蜂窝实时上行流量时，error 为 undefined，stats 为获取到的蜂窝实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getCellularTxBytes((error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getCellularTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getCellularTxBytes(): Promise<number>

获取蜂窝实时上行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回蜂窝实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |
| 2103012 | Failed to obtain the NIC name. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getCellularTxBytes().then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getAllRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getAllRxBytes(callback: AsyncCallback<number>): void

获取所有网卡实时下行流量，使用 callback 方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取所有网卡实时下行流量，error 为 undefined，stats 为获取到的所有网卡实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. statistics.getAllRxBytes((error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getAllRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getAllRxBytes(): Promise<number>

获取所有网卡实时下行流量，使用 Promise 方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回所有网卡实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getAllRxBytes().then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getAllTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getAllTxBytes(callback: AsyncCallback<number>): void

获取所有网卡实时上行流量，使用 callback 方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取所有网卡实时上行流量，error 为 undefined，stats 为获取到的所有网卡实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getAllTxBytes((error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getAllTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getAllTxBytes(): Promise<number>

获取所有网卡实时上行流量，使用 Promise 方式作为异步方法。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Communication.NetManager.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回所有网卡实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getAllTxBytes().then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getUidRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getUidRxBytes(uid: number, callback: AsyncCallback<number>): void

获取指定应用实时下行流量，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 指定查询的应用 uid。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取应用实时下行流量时，error 为 undefined，stats 为获取到的应用实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getUidRxBytes(20010038, (error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getUidRxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getUidRxBytes(uid: number): Promise<number>

获取指定应用实时下行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 指定查询的应用 uid。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回指定应用实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getUidRxBytes(20010038).then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getUidTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getUidTxBytes(uid: number, callback: AsyncCallback<number>): void

获取指定应用实时上行流量，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 指定查询的应用 uid。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取应用实时上行流量时，error 为 undefined，stats 为获取到的应用实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. statistics.getUidTxBytes(20010038, (error: BusinessError, stats: number) => {
5. console.error(JSON.stringify(error));
6. console.info(JSON.stringify(stats));
7. });
```

## statistics.getUidTxBytes10+

支持设备PhonePC/2in1TabletTVWearable

getUidTxBytes(uid: number): Promise<number>

获取指定应用实时上行流量，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 指定查询的应用 uid。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果。返回指定应用实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2100002 | Failed to connect to the service. |
| 2100003 | System internal error. |
| 2103005 | Failed to read the system map. |
| 2103011 | Failed to create a system map. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { statistics } from '@kit.NetworkKit';

3. statistics.getUidTxBytes(20010038).then((stats: number) => {
4. console.info(JSON.stringify(stats));
5. });
```

## statistics.getSockfdRxBytes11+

支持设备PhonePC/2in1TabletTVWearable

getSockfdRxBytes(sockfd: number, callback: AsyncCallback<number>): void

获取指定socket的下行流量信息，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sockfd | number | 是 | 指定查询的socket的fd(file description)。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取socket的下行流量时，error 为 undefined，stats 为获取到的该socket的实时下行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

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

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
5. statistics.getSockfdRxBytes(sockfd, (error: BusinessError, stats: number) => {
6. console.error(JSON.stringify(error));
7. console.info(JSON.stringify(stats));
8. });
```

## statistics.getSockfdRxBytes11+

支持设备PhonePC/2in1TabletTVWearable

getSockfdRxBytes(sockfd: number): Promise<number>

获取指定socket的下行流量信息，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sockfd | number | 是 | 指定查询的socket的fd(file description)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果，返回该socket的实时下行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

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

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
5. statistics.getSockfdRxBytes(sockfd).then((stats: number) => {
6. console.info(JSON.stringify(stats));
7. }).catch((err: BusinessError) => {
8. console.error(JSON.stringify(err));
9. });
```

## statistics.getSockfdTxBytes11+

支持设备PhonePC/2in1TabletTVWearable

getSockfdTxBytes(sockfd: number, callback: AsyncCallback<number>): void

获取指定socket的上行流量信息，使用 callback 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sockfd | number | 是 | 指定查询的socket的fd(file description)。 |
| callback | AsyncCallback<number> | 是 | 回调函数。当成功获取socket的上行流量时，error 为 undefined，stats 为获取到的该socket的实时上行流量(单位:字节)；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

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

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
5. statistics.getSockfdTxBytes(sockfd, (error: BusinessError, stats: number) => {
6. console.error(JSON.stringify(error));
7. console.info(JSON.stringify(stats));
8. });
```

## statistics.getSockfdTxBytes11+

支持设备PhonePC/2in1TabletTVWearable

getSockfdTxBytes(sockfd: number): Promise<number>

获取指定socket的上行流量信息，使用 Promise 方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sockfd | number | 是 | 指定查询的socket的fd(file description)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果，返回该socket的实时上行流量(单位:字节)。 |

**错误码：**

以下错误码的详细介绍参见[流量管理错误码](errorcode-net-statistics.md)和[通用错误码](errorcode-universal.md)。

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

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { statistics } from '@kit.NetworkKit';

4. let sockfd = 50; // 实际开发中需要先根据自己创建的socket获取到。
5. statistics.getSockfdTxBytes(sockfd).then((stats: number) => {
6. console.info(JSON.stringify(stats));
7. }).catch((err: BusinessError) => {
8. console.error(JSON.stringify(err));
9. });
```

## NetBearType12+

支持设备PhonePC/2in1TabletTVWearable

type NetBearType = connection.NetBearType

网络类型。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型 | 说明 |
| --- | --- |
| [connection.NetBearType](js-apis-net-connection.md#netbeartype) | 枚举网络类型。 |
