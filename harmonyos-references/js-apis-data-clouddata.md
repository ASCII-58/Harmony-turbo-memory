---
title: '@ohos.data.cloudData (端云服务)-ArkTS API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-data-clouddata
generated: '2025-10-18 02:10:15'
---

端云服务提供端云协同、端云共享和端云策略。

端云协同提供结构化数据（RDB Store）端云同步的能力。即：云作为数据的中心节点，通过与云的数据同步，实现数据云备份、同账号设备间的数据一致性。

端云配置提供端云同步策略配置的能力。

说明

- 本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { cloudData }
from '@kit.ArkData';
```

## StrategyType

支持设备PhonePC/2in1TabletTV

云同步策略类型枚举。

**系统能力：** SystemCapability.DistributedDataManager.CloudSync.Client

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NETWORK | 0 | 通过网络同步策略。 |

## NetWorkStrategy

支持设备PhonePC/2in1TabletTV

网络策略参数枚举。

**系统能力：** SystemCapability.DistributedDataManager.CloudSync.Client

| 名称 | 值 | 说明 |
| --- | --- | --- |
| WIFI | 1 | WIFI网络策略。 |
| CELLULAR | 2 | 蜂窝网络策略。 |

## cloudData.setCloudStrategy

支持设备PhonePC/2in1TabletTV

setCloudStrategy(strategy: StrategyType, param?: Array<commonType.ValueType>): Promise<void>

设置应用自身的云同步策略，若未设置，则执行全局策略setGlobalCloudStrategy12+，全局策略若未设置，默认使用WIFI和蜂窝策略。使用Promise异步回调。

**系统能力：** SystemCapability.DistributedDataManager.CloudSync.Client

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| strategy | [StrategyType](js-apis-data-clouddata.md#strategytype) | 是 | 配置的策略类型。 |
| param | Array<[commonType.ValueType](js-apis-data-commontype.md#valuetype)> | 否 | 策略参数。不填写取消所有配置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| **错误码ID** | **错误信息** |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801 | Capability not supported. |

**样例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. // 仅WIFI同步
4. cloudData.setCloudStrategy(cloudData.StrategyType.NETWORK, [cloudData.NetWorkStrategy.WIFI]).then(() => {
5. console.info('Succeeded in setting the cloud strategy');
6. }).catch((err: BusinessError) => {
7. console.error(`Failed to set cloud strategy. Code: ${err.code}, message: ${err.message}`);
8. });
```
