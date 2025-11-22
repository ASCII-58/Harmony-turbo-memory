---
title: 消息频控-场景化消息-REST API-Push Kit（推送服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-msg-freq-control
generated: '2025-10-18 18:57:39'
---

Push Kit消息频控包括场景化消息频控、设备消息频控、测试消息频控和消息推送速率管控，当超过了某个频控规则限制会返回对应的[回执状态码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt#section19100519195717)。

说明

消息频控的数量是指应用发起消息推送请求的数量，无论设备是否成功展示消息都会增加计数，如果消息未按预期展示，建议不要频繁发起消息推送请求，请先进行[问题排查](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-faq-2)。

## 场景化消息频控

为了给用户提供更好的体验，营造清朗网络空间，华为推送服务根据不同的[推送场景](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-scenes)，设置了多条频控规则。

若场景化消息超出对应的频控规则限制，推送服务将向您的回执服务器返回**256结果码**，详情请参考[回执状态码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt#section19100519195717)。

具体频控规则见下表：

| 场景 | 频控规则 |
| --- | --- |
| 通知消息 | 1.应用违规处罚时，按照处罚频次限制，参考[通知违规处罚标准](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-punishment-standards)。  2.消息为资讯营销类（[category](push-scenariozed-api-request-param.md#section17371529101117)取值为MARKETING）时，按照应用营销消息频次限制，参考[通知消息推送数量管理规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-apply-right#section1128516504398)（若未[开通消息自分类权益](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-send-alert#section15809122792917)，则推送的通知消息默认为资讯营销类消息）。  3.授权订阅消息不大于每5分钟30次，超过30次会进入频控状态，5分钟内不能对进入频控的同一终端再次发送订阅请求，超过5分钟后重置。 |
| 卡片刷新消息 | 按照应用下单个卡片限制刷新频次。  默认频次：应用每个设备单个卡片已上架为2条/天，未上架为5条/天。 |
| 实况窗消息 | 单个实况窗消息每个设备每5分钟最多更新10次，每小时最多更新60次。  出行打车与赛事比分场景，5分钟最多更新30次，每小时最多更新180次。 |

## 设备消息频控

除了单个场景的次数限制外，推送服务还对单个设备一天内所能接收的所有消息总量进行了限制。

当前推送服务支持单个应用每天最多推送3000条消息到单个设备上。若应用当天已推送超过3000条场景化消息，则会进行消息限流（限流直到次日后恢复），并且推送服务将向您的回执服务器返回**102结果码**，详情请参考[回执状态码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt#section19100519195717)。

## 测试消息频控

为了方便开发者测试消息，您可以设置pushOptions.[testMessage](push-scenariozed-api-request-param.md#section418321011212)为true，发送测试消息。

每个项目每日可推送总共1000条测试消息（非设备级，所有设备共用1000条）且不受[场景化消息频控](push-msg-freq-control.md#section551882820368)。若项目当天已推送超过1000条测试消息，则会进行消息限流（限流直到次日后恢复），并且推送服务将向您的回执服务器返回**256结果码**，详情请参考[回执状态码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-msg-receipt#section19100519195717)。

## 消息推送速率管控

消息推送速率是指应用QPS（每秒推送的设备个数），当应用QPS超过阈值时请求会返回[HTTP响应码](push-scenariozed-api-response.md#section4405122736) 503。应用QPS与应用类型相关，并且随着应用在华为终端上的月活跃用户人数增加而增长，您可以登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)查询到应用QPS阈值，查询路径：“开发与服务 > 推送服务 > 配置 > 选择应用”，选择需要查看的应用，下方即可查到对应的QPS阈值。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163315.17565833457804935978064044872991:50001231000000:2800:0DF330982C22F56256A9B87700A8B2BD36EAEAEB9A5F4A892F2232382EC8795D.png)

说明

- 全网流量较高时，会出现系统级流控，请求也会返回[HTTP响应码](push-scenariozed-api-response.md#section4405122736) 503。
