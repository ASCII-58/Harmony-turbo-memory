---
title: 通过OpenID或UnionID获取GroupUnionID-扩展能力-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-groupunionid
generated: '2025-10-18 16:52:07'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

应用服务端调用华为账号服务的接口，通过用户的OpenID或UnionID获取GroupUnionID信息。

## 场景描述

不同开发者的应用可通过GroupUnionID关联用户数据，实现数据互通。如果需要实现数据互通的不同开发者应用已具备用户OpenID或UnionID，可以通过该接口批量将用户OpenID或UnionID转换为GroupUnionID。

## 使用约束

- 需确保调用端网络正常。
- 仅对企业开发者开放。
- 开发者账号必须加入关联主体账号组。具体可通过[创建账号组](https://developer.huawei.com/consumer/cn/doc/start/cag-0000001265390541)创建关联主体账号组，然后在关联主体账号组中[添加账号组成员](https://developer.huawei.com/consumer/cn/doc/start/aai-0000001265430513)。
- 仅能获取当前应用的用户OpenID、UnionID对应的GroupUnionID。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://account-api.cloud.huawei.com/oauth2/v6/groupUnionId/batchGet |
| **数据格式** | 请求消息：Content-Type: application/json;charset=UTF-8  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-groupunionid.md#section2649820204212)。 |
| Authorization | 是 | String | 接口的访问凭证，通过[获取应用级凭证](account-api-obtain-app-token.md)获取的Access Token。  传参格式：Bearer ${Access Token}  样例：Bearer DgEEn\*\*\*\*\*\*Y+Aj== |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| openIdList | 否 | List<String> | 用户的OpenID列表，每次请求最大支持传100个OpenID。  请求参数unionIdList为空时，此参数必填。  请求参数unionIdList不为空时，此参数不允许填写。 |
| unionIdList | 否 | List<String> | 用户的UnionID列表，每次请求最大支持传100个UnionID。  当请求参数openIdList为空时，此参数必填。  当请求参数openIdList不为空时，此参数不允许填写。 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v6/groupUnionId/batchGet HTTP/1.1
2. Host: account-api.cloud.huawei.com
3. Content-Type: application/json
4. Authorization：Bearer *****

6. {
7. "openIdList": ["

   <open_id1>

   ","

   <open_id2>

   "]
8. }
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

调用成功时，响应消息体返回如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| openIdToGroupUnionIdList | 否 | List<[OpenIdToGroupUnionIdInfo](account-api-get-groupunionid.md#section2428192910350)> | 用户的OpenID转GroupUnionID的列表。当传入openIdList参数时返回。 |
| unionIdToGroupUnionIdList | 否 | List<[UnionIdToGroupUnionIdInfo](account-api-get-groupunionid.md#section1045552103514)> | 用户的UnionID转GroupUnionID的列表，当传入unionIdList参数时返回。 |

说明

响应参数openIdToGroupUnionIdList和unionIdToGroupUnionIdList列表为去重后的结果，因此响应参数的openIdToGroupUnionIdList数量可能与请求参数的openIdList数量不一致；请求参数unionIdList与响应参数unionIdToGroupUnionIdList同理。

调用失败时，响应消息体返回如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| resultCode | 是 | int | 错误码，详见[错误码](account-api-get-groupunionid.md#section1017492821211)。 |
| resultDecs | 是 | String | 错误描述信息。 |

### OpenIdToGroupUnionIdInfo

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| openId | 是 | String | 用户的OpenID，具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| groupUnionId | 是 | String | GroupUnionID是用户在关联主体账号组内的统一身份标识，使用场景详见[不同开发者的应用之间如何实现用户数据互通](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-19)。 |

### UnionIdToGroupUnionIdInfo

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| unionId | 是 | String | 用户的UnionID，具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| groupUnionId | 是 | String | GroupUnionID是用户在关联主体账号组内的统一身份标识，使用场景详见[不同开发者的应用之间如何实现用户数据互通](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-19)。 |

## 响应示例

### 请求成功时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: application/json;charset=UTF-8

4. {
5. "openIdToGroupUnionIdList": [
6. { "openId": "

   <open_id1>

   ", "groupUnionId": "

   <group_union_id1>

   " },
7. { "openId": "

   <open_id2>

   ", "groupUnionId": "

   <group_union_id2>

   " }
8. ]
9. }
```

### 请求失败时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: application/json;charset=UTF-8

4. {
5. "resultCode": 60010003,
6. "resultDesc": "Authorization error."
7. }
```

## 示例代码

收起

自动换行

深色代码主题

复制

```java
1. import com.alibaba.fastjson2.JSONObject;
2. import lombok.extern.slf4j.Slf4j;
3. import org.apache.http.client.methods.HttpPost;
4. import org.huawei.uniaccount.util.CallUtils;
5. import java.io.IOException;
6. import java.util.Collections;
7. import java.util.HashMap;
8. import java.util.List;
9. import java.util.Map;

11. /**
12. * 通过OpenID或UnionID获取GroupUnionID
13. */
14. @Slf4j
15. public class GroupUnionIdBatchGetDemo {
16. public static void main(String[] args) throws IOException {
17. // 通过OpenID或UnionID获取GroupUnionID接口URL
18. String url = "https://account-api.cloud.huawei.com/oauth2/v6/groupUnionId/batchGet";
19. // 替换为您实际的获取到应用级凭证
20. String accessToken = "

    <Access Token>

    ";
21. // openIdList 和 unionIdList两者只允许传一个
22. List<String> openIdList = Collections.singletonList("

    <OpenID>

    ");
23. List<String> unionIdList = Collections.emptyList();
24. Map<String, Object> result = batchGetGroupUnionId(url, accessToken, openIdList, unionIdList);
25. log.info("/oauth2/v6/groupUnionId/batchGet: {}", result);
26. }

28. private static Map<String, Object> batchGetGroupUnionId(
29. String url, String accessToken, List<String> openIdList, List<String> unionIdList) throws IOException {
30. if ((openIdList == null || openIdList.size() == 0) && (unionIdList == null || unionIdList.size() == 0)) {
31. throw new IllegalArgumentException("openIdList and unionIdList cannot be empty at the same time");
32. }
33. if ((openIdList != null && openIdList.size() > 0) && (unionIdList != null && unionIdList.size() > 0)) {
34. throw new IllegalArgumentException("openIdList and unionIdList cannot be non-empty at the same time");
35. }
36. HttpPost httpPost = new HttpPost(url);
37. Map<String, Object> reqBody = new HashMap<>();
38. reqBody.put("openIdList", openIdList);
39. reqBody.put("unionIdList", unionIdList);
40. httpPost.setEntity(CallUtils.wrapJsonEntity(reqBody));
41. httpPost.setHeader("Authorization", "Bearer " + accessToken);

43. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
44. return CallUtils.toJsonObject(CallUtils.remoteCallAccountApi(httpPost));
45. }
46. }
```

## 错误码

| HTTP响应码 | 描述 |
| --- | --- |
| 200 | 仅表示本次接口调用成功，实际业务处理结果需要通过**Response Body**中的**resultCode（错误码）**进行判断。 |
| 403 | 无权限访问。  请检查调用环境、配置及http请求方式。 |
| 404 | 找不到服务。  请检查请求URI是否正确。 |
| 405 | 不支持的http请求method。  请检查http请求method是否与接口说明一致。 |
| 500 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 502 | 请求连接异常，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 触发系统流控，请稍后重试。 |
| 504 | 请求连接超时，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

| 错误码 | 描述 | 解决方法 |
| --- | --- | --- |
| 60010002 | 参数错误。 | 请按照响应描述中的提示，检查并修改[请求参数](account-api-get-groupunionid.md#section294573564019)。 |
| 60010003 | 鉴权头Authorization校验不通过。 | 检查并修改[请求参数](account-api-get-groupunionid.md#section294573564019)中Authorization参数。 |
| 60170001 | 开发者账号未加入关联主体账号组。 | 可通过[创建账号组](https://developer.huawei.com/consumer/cn/doc/start/cag-0000001265390541)创建关联主体账号组，然后在关联主体账号组中[添加账号组成员](https://developer.huawei.com/consumer/cn/doc/start/aai-0000001265430513)。 |
| 60010001 | 系统内部错误。 | 可重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
