---
title: 预下单-支付并签约-平台类商户/服务商-REST API-Payment Kit（鸿蒙支付服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/payment-partner-pas-prepay
generated: '2025-10-18 18:50:32'
---

## 功能介绍

商户服务端调用此接口获取预支付ID（prepayId）。

## 场景描述

开发者首先需要调用该接口获取到prepayId，然后将prepayId组参返回给客户端调用支付接口拉起华为支付收银台。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器 -> 华为支付服务器 |
| 接口URL | https://petalpay-developer.cloud.huawei.com.cn/api/v1/partner/aggr/pay-and-sign/preorder/create/app  说明  元服务预下单接口请使用以下URL：  https://petalpay-developer.cloud.huawei.com.cn/api/v1/partner/aggr/pay-and-sign/preorder/create/fa |
| 数据格式 | 请求消息：Content-Type: application/json; charset=UTF-8  响应消息：Content-Type: application/json; charset=UTF-8 |

## 请求参数

**Request Header**

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json; charset=UTF-8 |
| PayMercAuth | 是 | String | 取值为：[PayMercAuth](payment-model.md#section11744172016145)的JSON字符串 |

**Request Body**

| 参数 | 是否必选 | 类型 | 说明 |
| --- | --- | --- | --- |
| spAppId | 是 | String | 合作伙伴父商户关联的应用ID。 |
| spMercNo | 是 | String | 合作伙伴父商户号。最大长度12。 |
| subAppId | 否 | String | 合作伙伴子商户关联的应用ID。  注意  平台子商户当前不支持绑定AppID，平台类商户请求传递该入参可能导致校验异常。 |
| subMercNo | 是 | String | 合作伙伴子商户号。最大长度12。 |
| mercOrderNo | 是 | String | 商户订单号，由商户自己生成，商户需保证订单信息唯一性。最大长度46。 |
| tradeSummary | 是 | String | 交易的摘要。格式建议：“商户应用名称-商品描述”。最大长度128。 |
| totalAmount | 是 | Long | 订单金额，必须为大于0的整数值，单位：分。 |
| currency | 否 | String | 交易币种单位，最大长度为3。   - CNY （默认） |
| bizType | 是 | String | 业务类型。   - 100001：虚拟商品购买 - 100002：实物商品购买 - 100004：航旅交通服务 - 100005：活动票务订购 - 100006：商业服务消费 - 100007：生活服务消费 - 100008：租金缴纳 - 100009：会员费缴纳 - 100011：其他商家消费 - 100037：公共便民服务   说明  1. 传递商品属性与类型不符合会对风控及支付限额有一定影响。 |
| goodsDetail | 否 | List<[GoodDetail](payment-model.md#section553331410377)> | 订单详细信息列表。 |
| allocationType | 否 | String | 分账类型。   - NO_ALLOCATION：不分账（默认） - DELAY_ORDER_ALLOCATION：延时分账   注意  使用该字段需联系开发者的商户对接人协助申请开通分账能力。分账相关操作参见[分账交易管理](https://developer.huawei.com/consumer/cn/doc/pay-docs/hwzf-dongjiefenzhang-0000001200646822)。 |
| callbackUrl | 是 | String | 回调通知地址，通知URL必须为外网环境可直接访问的URL，要求为https地址。具体要求参考[通知回调接口说明](payment-rest-overview.md#section2091445712409)。最大长度为512。 |
| payload | 否 | String | 商户预留信息，在查询和回调通知时会原样返回。最大长度255。 |
| expireTime | 否 | String | 交易过期时间。此时间必须为准确的UTC时间。  格式要求："yyyy-MM-dd'T'HH:mm:ss.SSSZ" 。  说明  - 下单过期时间，不传默认2个小时，如果传递则最小值无限制，最大180天，超过180天系统会报错。 - 传已过时间可能会导致订单因过期、超时等原因异常关闭。  - 开发者可以参考如下函数获取对应的UTC过期时间：   收起  自动换行  深色代码主题  复制  ```java 1. /** 2. * 获取UTC格式的过期时间 3. * @param expectedExpiredTime 交易过期时间，请换算为分钟 4. * @return UTC时间 5. */ 6. private static String getTradeExpireTime(int expectedExpiredTime) { 7. SimpleDateFormat formater = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSSZ"); 8. formater.setTimeZone(TimeZone.getTimeZone("UTC")); 9. Calendar calendar = Calendar.getInstance(); 10. calendar.set(Calendar.MINUTE, calendar.get(Calendar.MINUTE) + expectedExpiredTime); 11. return formater.format(calendar.getTime()); 12. } ``` |
| contractInfo | 是 | [ContractInfo](payment-model.md#section164133716820) | 签约信息。 |
| payer | 否 | [PayerIn](payment-model.md#section20529174721111) | 支付者信息。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /api/v1/partner/aggr/pay-and-sign/preorder/create/app HTTP/1.1
2. Content-Type: application/json;charset=UTF-8
3. PayMercAuth: {"callerId":"10132120***","traceId":"202305151026422776499","time":1684117602555,"authId":"120291744647139***","headerSign":"u+H1Oe3fXV9mGCES89XA7tSjp8+TELYgG4bKyECwrVGwwExH********************g/lOG7eAFfwjEWJu5JyvY5KunSeE6DiKs=","bodySign":"yWDtXOBqDoItPgHmF57L6U5G7F/Lh********************IFeaszpiRT2aQDaqLGaxvta6J5UxIUmAp+wGdV/juGEvQ="}
4. Accept: application/json
5. {
6. "spAppId": "5765880207853***",
7. "subAppId": "5765880207853***",
8. "spMercNo": "10132120***",
9. "subMercNo": "10193600***",
10. "mercOrderNo": "czl00120240705***",
11. "tradeSummary": "xx商城-手机",
12. "bizType": "100002",
13. "totalAmount": 2,
14. "currency": "CNY",
15. "callbackUrl": "https://www.xxxxxx.com/hw/pay/callback",
16. "payload": "example-payload",
17. "expireTime": "2023-03-28T17:50:12.000+0800",
18. "contractInfo": {
19. "planId": "1***",
20. "mercContractCode": "2024020316555432***",
21. "callbackUrl": "https://www.xxxxxx.com/hw/sign/callback"
22. }
23. }
```

## 响应参数

**Response Header**

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json; charset=UTF-8 |

**Response Body**

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| resultCode | 是 | String | 返回码，“000000”表示成功，其他表示异常，请参见[错误码](payment-error-code-rest.md#section1187515498410)。 |
| resultDesc | 是 | String | 结果描述。 |
| subCode | 否 | String | 业务错误码。 |
| subDesc | 否 | String | 业务错误描述信息。 |
| sign | 是 | String | 签名值。用于开发者对响应报文进行防篡改验证。 |
| prepayId | 是 | String | 预支付ID。有效期10分钟。 |
| mercOrderNo | 是 | String | 商户订单号，由商户自己生成，商户需保证订单信息唯一性。最大长度46。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```cangjie
1. HTTP/1.1 200 OK
2. Content-Type: application/json; charset=UTF-8
3. {
4. "resultCode": "000000",
5. "resultDesc": "Success.",
6. "sign": "MEQCIEIWzdpziRyTi8vhwWHFuDd********************MabeCgTDG77e+2XJItvq/ZkIcCN5/B20pQ==",
7. "prepayId": "12407091401520894056950***",
8. "mercOrderNo": "czl00120240705***"
9. }
```

## 错误码

**resultCode**非400000的错误码请查看[公共错误码说明](payment-error-code-rest.md#section1187515498410)。

| 返回 码 | 错误码 | 错误描述 | 解决方案 |
| --- | --- | --- | --- |
| 400000 | UNKNOW_ERROR | 服务暂不可用，请稍后重试 | 稍后重试。 |
| 400000 | INVALID_ARGUMENTS | 参数不合法 | 检查请求参数。 |
| 400000 | INVALID_MERCNO | 无效商户号 | 检查入参商户号是否正确。 |
| 400000 | REJECTED_BY_RISK_CONTROL | 风控拒绝 | 咨询华为支付团队，[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)。 |
| 400000 | NO_MATCH_MATCHING_PRODUCT | 未匹配到商户产品 | 检查商户产品是否配置正确。 |
| 400000 | CHECK_ORDER_STATUS | 订单状态异常 | 请检查是否使用相同订单重复下单。 |
| 400000 | BANK_CARD_NOT_SUPPORT | 银行卡不支持 | 更换其他银行卡重试。 |
