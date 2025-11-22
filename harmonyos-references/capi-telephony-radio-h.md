---
title: telephony_radio.h-头文件-C API-Telephony Kit（蜂窝通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-telephony-radio-h
generated: '2025-10-18 11:54:39'
---

## 概述

支持设备PhoneTabletWearable

为网络搜索模块定义C接口。

**库：** libtelephony_radio.so

**系统能力：** SystemCapability.Telephony.CoreService

**起始版本：** 13

**相关模块：** [Telephony](capi-telephony.md)

## 汇总

支持设备PhoneTabletWearable

### 函数

支持设备PhoneTabletWearable

| 名称 | 描述 |
| --- | --- |
| [Telephony_RadioResult OH_Telephony_GetNetworkState(Telephony_NetworkState \*state)](capi-telephony-radio-h.md#oh_telephony_getnetworkstate) | 获取网络状态。 |
| [Telephony_RadioResult OH_Telephony_GetNetworkStateForSlot(int32_t slotId, Telephony_NetworkState \*state)](capi-telephony-radio-h.md#oh_telephony_getnetworkstateforslot) | 获取给定卡槽ID的网络状态。 |

## 函数说明

支持设备PhoneTabletWearable

### OH_Telephony_GetNetworkState()

支持设备PhoneTabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. Telephony_RadioResult OH_Telephony_GetNetworkState(Telephony_NetworkState *state)
```

**描述**

获取网络状态。

**系统能力：** SystemCapability.Telephony.CoreService

**需要权限：** ohos.permission.GET_NETWORK_INFO

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Telephony_NetworkState](capi-telephony-telephony-networkstate.md) \*state | 用户接收网络状态信息的结构体。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Telephony_RadioResult](capi-telephony-radio-type-h.md#telephony_radioresult) | 结果定义在 [Telephony_RadioResult](capi-telephony-radio-type-h.md#telephony_radioresult)。  [TEL_RADIO_SUCCESS](capi-telephony-radio-type-h.md#telephony_radioresult) 成功。  [TEL_RADIO_PERMISSION_DENIED](capi-telephony-radio-type-h.md#telephony_radioresult) 权限错误。  [TEL_RADIO_ERR_MARSHALLING_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 编组错误。  [TEL_RADIO_ERR_SERVICE_CONNECTION_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 连接电话服务错误。  [TEL_RADIO_ERR_OPERATION_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 操作电话服务错误。  [TEL_RADIO_ERR_INVALID_PARAM](capi-telephony-radio-type-h.md#telephony_radioresult) 参数错误。 |

### OH_Telephony_GetNetworkStateForSlot()

支持设备PhoneTabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. Telephony_RadioResult OH_Telephony_GetNetworkStateForSlot(int32_t slotId, Telephony_NetworkState *state)
```

**描述**

获取给定卡槽ID的网络状态。

**系统能力：** SystemCapability.Telephony.CoreService

**需要权限：** ohos.permission.GET_NETWORK_INFO

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| int32_t slotId | 卡槽ID。 |
| [Telephony_NetworkState](capi-telephony-telephony-networkstate.md) \*state | 用户接收网络状态信息的结构体。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Telephony_RadioResult](capi-telephony-radio-type-h.md#telephony_radioresult) | 结果定义在 [Telephony_RadioResult](capi-telephony-radio-type-h.md#telephony_radioresult)。  [TEL_RADIO_SUCCESS](capi-telephony-radio-type-h.md#telephony_radioresult) 成功。  [TEL_RADIO_PERMISSION_DENIED](capi-telephony-radio-type-h.md#telephony_radioresult) 权限错误。  [TEL_RADIO_ERR_MARSHALLING_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 编组错误。  [TEL_RADIO_ERR_SERVICE_CONNECTION_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 连接电话服务错误。  [TEL_RADIO_ERR_OPERATION_FAILED](capi-telephony-radio-type-h.md#telephony_radioresult) 操作电话服务错误。  [TEL_RADIO_ERR_INVALID_PARAM](capi-telephony-radio-type-h.md#telephony_radioresult) 参数错误。 |
