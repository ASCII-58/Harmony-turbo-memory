---
title: gameNearbyTransfer(游戏近场快传)-ArkTS API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-nearbytransfer
generated: '2025-10-18 17:33:13'
---

本模块提供接入Game Service Kit的游戏近场快传能力。

**起始版本：**5.1.0(18)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { gameNearbyTransfer }
from '@kit.GameServiceKit';
```

## CreateParameters

支持设备PhonePC/2in1Tablet

创建参数类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| moduleName | string | 否 | 否 | 模块名。字符长度范围：[1, 1024]。 |
| abilityName | string | 否 | 否 | Ability名称。字符长度范围：[1, 1024]。 |
| needShowSystemUI | boolean | 否 | 是 | 是否展示系统UI。   - true：展示 - false：不展示   默认为false。 |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 否 | 是 | UIAbility上下文，当needShowSystemUI为true时，该参数必传。 |
| mode | [Mode](gameservice-nearbytransfer.md#section133441432193816) | 否 | 是 | 接入模式。默认为API模式。  **起始版本：**6.0.0(20)。 |

## ConnectNotification

支持设备PhonePC/2in1Tablet

连接通知类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| connectState | [ConnectState](gameservice-nearbytransfer.md#section13891254145017) | 否 | 否 | 连接状态。 |
| message | string | 否 | 是 | 连接结果消息。 |
| remoteDeviceName | string | 否 | 是 | 远端设备名。 |

## BindParameters

支持设备PhonePC/2in1Tablet

绑定参数类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| deviceId | string | 否 | 否 | 设备ID。字符长度范围：[1, 128]。 |
| networkId | string | 否 | 否 | 设备网络ID。字符长度范围：[1, 128]。 |

## NearbyGameDevice

支持设备PhonePC/2in1Tablet

近场快传设备类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| deviceName | string | 否 | 否 | 设备名。 |
| deviceId | string | 否 | 否 | 设备ID。 |
| networkId | string | 否 | 否 | 设备网络ID。 |

## DiscoveryResult

支持设备PhonePC/2in1Tablet

发现结果类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| nearbyGameDevices | Array<[NearbyGameDevice](gameservice-nearbytransfer.md#section12406114523413)> | 否 | 否 | 发现的设备列表。 |

## CreateResult

支持设备PhonePC/2in1Tablet

创建结果类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| localDeviceName | string | 否 | 否 | 本端设备名。 |

## TransferNotification

支持设备PhonePC/2in1Tablet

传输通知类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| transferState | [TransferState](gameservice-nearbytransfer.md#section1346841562510) | 否 | 否 | 传输状态。 |
| transferInfo | [TransferInfo](gameservice-nearbytransfer.md#section12485171912281) | 否 | 否 | 传输信息。 |
| fileStoragePath | string | 否 | 是 | 接收端已接收文件的存储目录沙箱路径，详情请参见[应用沙箱目录](../harmonyos-guides/app-sandbox-directory.md)，传输完成后返回。 |

## FileInfo

支持设备PhonePC/2in1Tablet

文件信息类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| path | string | 否 | 否 | 文件路径，使用沙箱路径，详情请参见[应用沙箱目录](../harmonyos-guides/app-sandbox-directory.md)。字符长度范围：[1, 2048]。 |
| hash | string | 否 | 是 | 文件hash值。字符长度范围：[0, 256]。 |

## PackageInfo

支持设备PhonePC/2in1Tablet

包信息类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| name | string | 否 | 是 | 包名。字符长度范围：[0, 2048]。 |
| version | string | 否 | 是 | 版本号，格式自定义。字符长度范围：[0, 256]。 |
| files | Array<[FileInfo](gameservice-nearbytransfer.md#section3844175954711)> | 否 | 是 | 文件列表。最多10000条。 |
| extraData | string | 否 | 是 | 扩展数据。字符长度范围：[0, 2048]。 |

## PackageFile

支持设备PhonePC/2in1Tablet

传输包文件类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| srcPath | string | 否 | 否 | 源文件路径，为发送端应用沙箱路径，详情请参见[应用沙箱目录](../harmonyos-guides/app-sandbox-directory.md)。字符长度范围：[1, 2048]。完整路径。 |
| destPath | string | 否 | 否 | 目标文件路径，为接收端应用沙箱路径，详情请参见[应用沙箱目录](../harmonyos-guides/app-sandbox-directory.md)。字符长度范围：[1, 2048]。相对路径，完整路径为[fileStoragePath](gameservice-nearbytransfer.md#section116223815415)+destPath。 |

## PackageData

支持设备PhonePC/2in1Tablet

传输包数据类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| name | string | 否 | 是 | 包名。字符长度范围：[0, 2048]。 |
| version | string | 否 | 是 | 版本号。字符长度范围：[0, 256]。 |
| files | Array<[PackageFile](gameservice-nearbytransfer.md#section1535311105717)> | 否 | 否 | 传输文件列表。最多10000条。 |

## ReturnResult

支持设备PhonePC/2in1Tablet

返回结果类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| code | number | 否 | 否 | 返回码。具体取值请参考[NearbyTransferErrorCode](gameservice-nearbytransfer.md#section5696144516164)。 |
| message | string | 否 | 是 | 返回消息。 |

## PackageInfoResult

支持设备PhonePC/2in1Tablet

包信息对比结果类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| packageInfoResultCode | [PackageInfoResultCode](gameservice-nearbytransfer.md#section247073673213) | 否 | 否 | 对比结果码值。 |
| message | string | 否 | 是 | 对比结果信息。 |

## TransferInfo

支持设备PhonePC/2in1Tablet

传输信息类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| expectedTime | number | 否 | 否 | 传输剩余时间，单位：s。 |
| transferredPackageSize | number | 否 | 否 | 已传输包大小，单位：Byte。 |
| totalPackageSize | number | 否 | 否 | 整包总大小，单位：Byte。 |
| rate | number | 否 | 否 | 传输速率，单位：Byte/s。 |

## Mode

支持设备PhonePC/2in1Tablet

接入模式枚举对象。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

| **名称** | **值** | **说明** |
| --- | --- | --- |
| API | 1 | API模式，即使用游戏近场快传服务接口接入。 |
| KNOCK | 2 | 碰一碰模式。详情请参考[碰一碰分享](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share)。 |

## ConnectState

支持设备PhonePC/2in1Tablet

连接状态枚举对象。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **值** | **说明** |
| --- | --- | --- |
| CONNECTED | 0 | 连接成功。 |
| DISCONNECTED | 1 | 连接断开。 |

## TransferState

支持设备PhonePC/2in1Tablet

传输状态枚举对象。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | **值** | **说明** |
| --- | --- | --- |
| SEND_START | 0 | 准备发送。 |
| SEND_PROCESS | 1 | 发送进行。 |
| SEND_FINISH | 2 | 发送完成。 |
| SEND_ERROR | 3 | 发送错误。 |
| RECEIVE_START | 4 | 接收开始。 |
| RECEIVE_PROCESS | 5 | 接收进行。 |
| RECEIVE_FINISH | 6 | 接收完成。 |
| RECEIVE_ERROR | 7 | 接收错误。 |

## PackageInfoResultCode

支持设备PhonePC/2in1Tablet

包信息对比结果码值枚举对象。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| ERROR | -1 | 对比错误。 |
| PACKAGE_AVAILABLE_COMPARED | 0 | 对比后可用。 |
| PACKAGE_UNAVAILABLE_COMPARED | 1 | 对比后不可用。 |

## NearbyTransferErrorCode

支持设备PhonePC/2in1Tablet

错误码类。

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)。

| **名称** | 值 | **说明** |
| --- | --- | --- |
| INTERNAL_ERROR | 1018300001 | 内部通用错误。 |
| AUTH_FAILED | 1018300002 | 鉴权失败。 |
| INVALID_REQUEST | 1018300003 | 请求不合法。 |
| NO_SERVICE_AVAILABLE | 1018300004 | 服务不可用。 |
| WLAN_BLUETOOTH_MUST_BE_ON | 1018300005 | WLAN和蓝牙必须同时开启。 |
| PUBLISH_FAILED | 1018300006 | 发布失败。 |
| DISCOVERY_FAILED | 1018300007 | 发现失败。 |
| INVALID_PARAMETER | 1018300008 | 非法参数。  **起始版本：**6.0.0(20) |

## gameNearbyTransfer.on('connectNotify')

支持设备PhonePC/2in1Tablet

on(type: 'connectNotify', callback: Callback<ConnectNotification>): void

订阅连接通知事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'connectNotify'，建链操作完成后触发该事件。 |
| callback | Callback<[ConnectNotification](gameservice-nearbytransfer.md#section12288563197)> | 是 | 回调函数，返回连接通知对象。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.on('connectNotify', connectNotifyCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function connectNotifyCallBack(callback: gameNearbyTransfer.ConnectNotification) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.connectState);
12. }
```

## gameNearbyTransfer.off('connectNotify')

支持设备PhonePC/2in1Tablet

off(type: 'connectNotify', callback?: Callback<ConnectNotification>): void

取消订阅连接通知事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'connectNotify'，建链操作完成后触发该事件。 |
| callback | Callback<[ConnectNotification](gameservice-nearbytransfer.md#section12288563197)> | 否 | 回调函数，返回连接通知对象。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消'connectNotify'事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.off('connectNotify', connectNotifyCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function connectNotifyCallBack(callback: gameNearbyTransfer.ConnectNotification) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.connectState);
12. }
```

## gameNearbyTransfer.on('discovery')

支持设备PhonePC/2in1Tablet

on(type: 'discovery', callback: Callback<DiscoveryResult>): void

订阅发现结果事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'discovery'，发现设备操作完成后触发该事件。 |
| callback | Callback<[DiscoveryResult](gameservice-nearbytransfer.md#section1411541513618)> | 是 | 回调函数，返回发现结果对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300008 | Invalid parameter. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.on('discovery', discoveryCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function discoveryCallBack(callback: gameNearbyTransfer.DiscoveryResult) {
11. // 获取到发现的设备 展示设备列表
12. callback.nearbyGameDevices.forEach((device: gameNearbyTransfer.NearbyGameDevice, index: number) => {
13. });
14. }
```

## gameNearbyTransfer.off('discovery')

支持设备PhonePC/2in1Tablet

off(type: 'discovery', callback?: Callback<DiscoveryResult>): void

取消订阅发现结果事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'discovery'，发现设备操作完成后触发该事件。 |
| callback | Callback<[DiscoveryResult](gameservice-nearbytransfer.md#section1411541513618)> | 否 | 回调函数，返回发现结果对象。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消'discovery'事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300008 | Invalid parameter. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.off('discovery', discoveryCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }
9. function discoveryCallBack(callback: gameNearbyTransfer.DiscoveryResult) {
10. // 获取到发现的设备 展示设备列表
11. callback.nearbyGameDevices.forEach((device: gameNearbyTransfer.NearbyGameDevice, index: number) => {
12. });
13. }
```

## gameNearbyTransfer.on('receivePackageInfo')

支持设备PhonePC/2in1Tablet

on(type: 'receivePackageInfo', callback: Callback<PackageInfo>): void

订阅收到包信息事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'receivePackageInfo'，收到接收方发送的自身文件信息后触发该事件。 |
| callback | Callback<[PackageInfo](gameservice-nearbytransfer.md#section10841101134814)> | 是 | 回调函数，返回包信息对象。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.on('receivePackageInfo', receivePackageInfoCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }
9. function receivePackageInfoCallBack(callback: gameNearbyTransfer.PackageInfo) {
10. hilog.info(0x0000, '[nearby]', '%{public}s', callback.version);
11. }
```

## gameNearbyTransfer.off('receivePackageInfo')

支持设备PhonePC/2in1Tablet

off(type: 'receivePackageInfo', callback?: Callback<PackageInfo>): void

取消订阅收到包信息事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'receivePackageInfo'，收到接收方发送的自身文件信息后触发该事件。 |
| callback | Callback<[PackageInfo](gameservice-nearbytransfer.md#section10841101134814)> | 否 | 回调函数，返回包信息对象。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消'receivePackageInfo'事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.off('receivePackageInfo', receivePackageInfoCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function receivePackageInfoCallBack(callback: gameNearbyTransfer.PackageInfo) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.version);
12. }
```

## gameNearbyTransfer.on('transferNotify')

支持设备PhonePC/2in1Tablet

on(type: 'transferNotify', callback: Callback<TransferNotification>): void

订阅传输通知事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'transferNotify'，文件传输过程中触发该事件。 |
| callback | Callback<[TransferNotification](gameservice-nearbytransfer.md#section116223815415)> | 是 | 回调函数，返回传输通知对象。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.on('transferNotify', transferNotifyCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function transferNotifyCallBack(callback: gameNearbyTransfer.TransferNotification) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.transferState);
12. }
```

## gameNearbyTransfer.off('transferNotify')

支持设备PhonePC/2in1Tablet

off(type: 'transferNotify', callback?: Callback<TransferNotification>): void

取消订阅传输通知事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'transferNotify'，文件传输过程中触发该事件。 |
| callback | Callback<[TransferNotification](gameservice-nearbytransfer.md#section116223815415)> | 否 | 回调函数，返回传输通知对象。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消'transferNotify'事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.off('transferNotify', transferNotifyCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function transferNotifyCallBack(callback: gameNearbyTransfer.TransferNotification) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.transferState);
12. }
```

## gameNearbyTransfer.on('error')

支持设备PhonePC/2in1Tablet

on(type: 'error', callback: Callback<ReturnResult>): void

订阅错误事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'error'，内部错误时触发该事件。 |
| callback | Callback<[ReturnResult](gameservice-nearbytransfer.md#section2401441273)> | 是 | 回调函数，返回结果信息对象。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.on('error', errorCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function errorCallBack(callback: gameNearbyTransfer.ReturnResult) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.code);
12. }
```

## gameNearbyTransfer.off('error')

支持设备PhonePC/2in1Tablet

off(type: 'error', callback?: Callback<ReturnResult>): void

取消订阅错误事件。使用callback回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，支持的事件为'error'。 |
| callback | Callback<[ReturnResult](gameservice-nearbytransfer.md#section2401441273)> | 否 | 回调函数，返回结果信息对象。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消'error'事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";

4. try {
5. gameNearbyTransfer.off('error', errorCallBack);
6. } catch (err) {
7. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
8. }

10. function errorCallBack(callback: gameNearbyTransfer.ReturnResult) {
11. hilog.info(0x0000, '[nearby]', '%{public}s', callback.code);
12. }
```

## gameNearbyTransfer.create

支持设备PhonePC/2in1Tablet

create(createParameters: CreateParameters): Promise<CreateResult>

创建游戏近场快传服务。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数：**

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| createParameters | [CreateParameters](gameservice-nearbytransfer.md#section1033653365917) | 是 | 创建参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[CreateResult](gameservice-nearbytransfer.md#section55661711201613)> | Promise对象。返回创建结果的Promise对象。 |

**错误码：**

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |
| 1018300001 | System internal error. |
| 1018300002 | Authentication failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { hilog } from "@kit.PerformanceAnalysisKit";
3. import { gameNearbyTransfer } from "@kit.GameServiceKit";
4. import { BusinessError } from "@kit.BasicServicesKit";

6. let uiAbilityContext = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let initParam: gameNearbyTransfer.CreateParameters = {
8. abilityName: uiAbilityContext.abilityInfo.name,
9. context: uiAbilityContext,
10. moduleName: uiAbilityContext.abilityInfo.moduleName,
11. needShowSystemUI: false
12. };

14. try {
15. gameNearbyTransfer.create(initParam).then((createResult) => {
16. hilog.info(0x0000, '[nearby]', '%{public}s', 'create success' + createResult.localDeviceName);
17. }).catch((err: BusinessError) => {
18. hilog.error(0x0000, '[nearby]', '%{public}s', 'create error' + (err as Error).message);
19. })
20. } catch (err) {
21. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
22. }
```

## gameNearbyTransfer.publishNearbyGame

支持设备PhonePC/2in1Tablet

publishNearbyGame(): Promise<void>

发布近场快传服务。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |
| 1018300005 | The wireless network and Bluetooth should be enabled at the same time. |
| 1018300006 | Publishing failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. try {
6. gameNearbyTransfer.publishNearbyGame().then(() => {
7. hilog.info(0x0000, '[nearby]', '%{public}s', 'publishNearbyGame success');
8. }).catch((err: BusinessError) => {
9. hilog.error(0x0000, '[nearby]', '%{public}s', 'publishNearbyGame error' + (err as Error).message);
10. })
11. } catch (err) {
12. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
13. }
```

## gameNearbyTransfer.discoveryNearbyGame

支持设备PhonePC/2in1Tablet

discoveryNearbyGame(): Promise<void>

发送端执行发现附近设备。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |
| 1018300005 | The wireless network and Bluetooth should be enabled at the same time. |
| 1018300007 | Discovery failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. try {
6. gameNearbyTransfer.discoveryNearbyGame().then(() => {
7. hilog.info(0x0000, '[nearby]', '%{public}s', 'discoveryNearbyGame success');
8. }).catch((err: BusinessError) => {
9. hilog.error(0x0000, '[nearby]', '%{public}s', 'discoveryNearbyGame error' + (err as Error).message);
10. })
11. } catch (err) {
12. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
13. }
```

## gameNearbyTransfer.bindNearbyGame

支持设备PhonePC/2in1Tablet

bindNearbyGame(bindParameters: BindParameters): Promise<void>

发送端绑定指定近场快传服务。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**6.0.0(20)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| bindParameters | [BindParameters](gameservice-nearbytransfer.md#section1259101510331) | 是 | 绑定参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |
| 1018300005 | The wireless network and Bluetooth should be enabled at the same time. |
| 1018300008 | Invalid parameter. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. let bindInfo: gameNearbyTransfer.BindParameters = {
6. deviceId: 'deviceId',
7. networkId: 'networkId'
8. };
9. try {
10. gameNearbyTransfer.bindNearbyGame(bindInfo).then(() => {
11. hilog.info(0x0000, '[nearby]', '%{public}s', 'bindNearbyGame success');
12. }).catch((err: BusinessError) => {
13. hilog.error(0x0000, '[nearby]', '%{public}s', 'bindNearbyGame error' + (err as Error).message);
14. })
15. } catch (err) {
16. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
17. }
```

## gameNearbyTransfer.autoBindNearbyGame

支持设备PhonePC/2in1Tablet

autoBindNearbyGame(): Promise<void>

自动绑定近场快传服务。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |
| 1018300007 | Discovery failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. try {
6. gameNearbyTransfer.autoBindNearbyGame().then(() => {
7. hilog.info(0x0000, '[nearby]', '%{public}s', 'autoBindNearbyGame success');
8. }).catch((err: BusinessError) => {
9. hilog.error(0x0000, '[nearby]', '%{public}s', 'autoBindNearbyGame error' + (err as Error).message);
10. })
11. } catch (err) {
12. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
13. }
```

## gameNearbyTransfer.acceptCollaboration

支持设备PhonePC/2in1Tablet

acceptCollaboration(acceptParameters: Record<string, object>): Promise<void>

接受协同。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| acceptParameters | Record<string, object> | 是 | 设置接受参数。Record数量范围：[1, 1024]。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gameNearbyTransfer } from "@kit.GameServiceKit";
2. import { AbilityConstant, UIAbility } from "@kit.AbilityKit";
3. import { hilog } from "@kit.PerformanceAnalysisKit";

5. export default class EntryAbility extends UIAbility {
6. // 协同回调
7. onCollaborate(wantParam: Record<string, Object>): AbilityConstant.CollaborateResult {
8. try {
9. gameNearbyTransfer.acceptCollaboration(wantParam);
10. } catch (err) {
11. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
12. }
13. hilog.info(0x0000, '[nearby]', '%{public}s', 'onCollaborate: accept collaborate');
14. return AbilityConstant.CollaborateResult.ACCEPT;
15. }
16. }
```

## gameNearbyTransfer.sendPackageInfo

支持设备PhonePC/2in1Tablet

sendPackageInfo(packageInfo: PackageInfo): Promise<void>

接收端发送自身文件信息。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| packageInfo | [PackageInfo](gameservice-nearbytransfer.md#section10841101134814) | 是 | 包信息。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. let packageInfo: gameNearbyTransfer.PackageInfo = {
6. name: 'com.huawei.xxxx',
7. files: [],
8. version: '1.1.0',
9. extraData: 'extraData'
10. };
11. let fileInfo: gameNearbyTransfer.FileInfo = {
12. path: "/xxx/xxxx/files/data.zip",
13. hash: 'fileHash' // 可选
14. };
15. packageInfo.files?.push(fileInfo);
16. try {
17. gameNearbyTransfer.sendPackageInfo(packageInfo).then(() => {
18. hilog.info(0x0000, '[nearby]', '%{public}s', 'sendPackageInfo success');
19. }).catch((err: BusinessError) => {
20. hilog.error(0x0000, '[nearby]', '%{public}s', 'sendPackageInfo error' + (err as Error).message);
21. })
22. } catch (err) {
23. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
24. }
```

## gameNearbyTransfer.replyPackageInfoResult

支持设备PhonePC/2in1Tablet

replyPackageInfoResult(packageInfoResult: PackageInfoResult): Promise<void>

发送端向近场快传服务上报包信息对比结果。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| packageInfoResult | [PackageInfoResult](gameservice-nearbytransfer.md#section18372104173416) | 是 | 包信息对比结果。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. let packageInfoResult: gameNearbyTransfer.PackageInfoResult = {
6. packageInfoResultCode: gameNearbyTransfer.PackageInfoResultCode.PACKAGE_AVAILABLE_COMPARED
7. };

9. try {
10. gameNearbyTransfer.replyPackageInfoResult(packageInfoResult).then(() => {
11. hilog.info(0x0000, '[nearby]', '%{public}s', 'replyPackage success');
12. }).catch((err: BusinessError) => {
13. hilog.error(0x0000, '[nearby]', '%{public}s', 'replyPackage error' + (err as Error).message);
14. })
15. } catch (err) {
16. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
17. }
```

## gameNearbyTransfer.transferPackageData

支持设备PhonePC/2in1Tablet

transferPackageData(packageData: PackageData): Promise<void>

开始传输包数据。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| packageData | [PackageData](gameservice-nearbytransfer.md#section138783245711) | 是 | 待传输的包数据信息。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 3. Parameter verification failed. |
| 1018300001 | System internal error. |
| 1018300003 | Invalid request. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. let packageData: gameNearbyTransfer.PackageData = {
6. name: 'com.huawei.gamenearbydemo',
7. version: '1.0.1',
8. files: []
9. };
10. packageData.files.push({ srcPath: "/xxx/xxxx/a.db", destPath: "xxxx/b.db" });
11. try {
12. gameNearbyTransfer.transferPackageData(packageData).then(() => {
13. hilog.info(0x0000, '[nearby]', '%{public}s', 'transferPackageData success');
14. }).catch((err: BusinessError) => {
15. hilog.error(0x0000, '[nearby]', '%{public}s', 'transferPackageData error' + (err as Error).message);
16. })
17. } catch (err) {
18. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
19. }
```

## gameNearbyTransfer.destroy

支持设备PhonePC/2in1Tablet

destroy(): Promise<void>

不再使用时，销毁游戏近场快传服务。使用Promise异步回调。

**需要权限：**ohos.permission.DISTRIBUTED_DATASYNC

**系统能力：**SystemCapability.GameService.GameNearby

**起始版本：**5.1.0(18)

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from "@kit.PerformanceAnalysisKit";
2. import { gameNearbyTransfer } from "@kit.GameServiceKit";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. // 销毁服务
6. try {
7. gameNearbyTransfer.destroy().then(() => {
8. hilog.info(0x0000, '[nearby]', '%{public}s', 'destroy success');
9. }).catch((err: BusinessError) => {
10. hilog.error(0x0000, '[nearby]', '%{public}s', 'destroy error' + (err as Error).message);
11. })
12. } catch (err) {
13. hilog.error(0x0000, '[nearby]', '%{public}s', 'error' + (err as Error).message);
14. }
```
