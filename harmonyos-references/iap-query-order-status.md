---
title: 订单状态查询（消耗型/非消耗型/非续期订阅商品）-REST API-IAP Kit（应用内支付服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-query-order-status
generated: '2025-10-18 17:52:44'
---

## 功能介绍

此接口用于查询消耗型/非消耗型/非续期订阅商品的订单最新状态。

## 场景描述

在开发者服务器收到IAP服务端关键事件通知后，调用该接口获取消耗型/非消耗型/非续期订阅商品订单的最新状态。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器 -> IAP服务器 |
| 接口URL | {rootUrl}/order/harmony/v1/application/order/status/query  说明  rootUrl：具体请参见[站点信息](iap-rest-common-statement.md#section11387155610549)。 |
| 数据格式 | 请求消息：Content-Type: application/json;charset=UTF-8  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8 |
| Authorization | 是 | String | 认证信息，使用JWT进行鉴权，具体请参见[Authorization说明](iap-jwt-description.md#section11166125713715)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| purchaseOrderId | 是 | String | 具体一笔订单中对应的购买订单号ID。最大长度256。 |
| purchaseToken | 是 | String | 商品的购买Token，发起购买和查询订单信息均会返回。最大长度256。 |

## 请求示例

更多语言及详细的代码示例，请参考**[IAPKit-Sample-ServerDemo](https://gitee.com/harmonyos_samples/iapkit-sample-serverdemo)**。

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /order/harmony/v1/application/order/status/query
2. Content-Type: application/json;charset=UTF-8
3. Authorization：Bearer ***.***.***
4. Accept: application/json
5. {
6. "purchaseToken": "***.*.***",
7. "purchaseOrderId": "***.***"
8. }
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8 |

### Response Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| responseCode | 是 | String | 返回码。   - 0：成功。 - 其他：失败，具体请参见[错误码](iap-server-error-code.md)。 |
| responseMessage | 否 | String | 响应描述。 |
| jwsPurchaseOrder | 是 | String | 已购订单相关状态信息的JWS格式数据。可参见对[返回结果验签](iap-verifying-signature.md)处理，验签通过后解码获取相关订单状态信息，具体请参见表[PurchaseOrderPayload](iap-server-data-model.md#section1950214943118)说明。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```cangjie
1. HTTP/1.1 200 OK
2. Content-Type: application/json;charset=UTF-8
3. {
4. "responseCode": "0",
5. "responseMessage": "success",
6. "jwsPurchaseOrder": "***"
7. }
```
