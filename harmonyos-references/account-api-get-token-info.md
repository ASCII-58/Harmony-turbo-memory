---
title: 解析凭证-开放接口调用凭证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-token-info
generated: '2025-10-18 16:43:30'
---

注意

为了更安全的网络访问，推荐使用TLS1.2版本，关于TLS协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

若应用服务端访问华为账号服务使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务，请务必升级到TLS1.2版本。

## 功能介绍

- 对已经获得的Access Token进行鉴权。
- 通过华为服务器解析Access Token，获取Client ID、UnionID、OpenID、scope等信息。

## 场景描述

应用已经获取到Access Token，要对其进行解析并获取Access Token中包含的Client ID、UnionID、OpenID、scope等信息。

## 使用约束

需确保调用端网络正常。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://oauth-api.cloud.huawei.com/rest.php?nsp_fmt=JSON&nsp_svc=huawei.oauth2.user.getTokenInfo |
| **数据格式** | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: text/plain;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-token-info.md#section1571132717539)。 |

### Request Body

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| access_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)/[刷新用户级凭证](account-api-obtain-refresh-token.md)/[获取应用级凭证](account-api-obtain-app-token.md)获取到的access_token值。 |
| open_id | 否 | String | 需要解析用户级凭证并期望拿到OpenID时，请填写该参数，填写固定值字符串“OPENID”。 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /rest.php?nsp_fmt=JSON&nsp_svc=huawei.oauth2.user.getTokenInfo HTTP/1.1
2. Host: oauth-api.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. open_id=OPENID&access_token=

   <access_token>
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：text/plain;charset=UTF-8。 |

### Response Body

调用成功时，响应消息体返回如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| client_id | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client ID**参数。 |
| expire_in | 是 | int | Access Token的过期时间，单位为秒。 |
| union_id | 否 | String | 用户的UnionID，由用户账号和应用开发者账号签名而成。当Access Token为用户级时才返回。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| open_id | 否 | String | 用户的OpenID，由用户账号和应用ID加密生成的，当Access Token为用户级，且入参open_id为OPENID时才返回。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| scope | 否 | String | 用户授权scope列表，当Access Token为用户级且用户授权的scope不为空时才返回。 |
| project_id | 是 | String | 项目ID，项目的唯一标识。 |
| type | 是 | int | 凭证类型。   - 0：通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Access Token。 - 1：通过[获取应用级凭证](account-api-obtain-app-token.md)获取的Access Token。 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | String | 错误描述信息，错误码在HTTP响应头中的NSP_STATUS字段返回，详见本章节[错误码](account-api-get-token-info.md#section1737691991515)。 |

## 响应示例

### 请求成功时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: text/plain;charset=UTF-8

4. {
5. "union_id": "MDF9pBd6xxxxA8iaG4ZNPTw*****3fyXzG9WgUcmY8XibBvQ",
6. "scope": "openid profile",
7. "open_id": "MDFAMTAxMDA1MTg1QGFlMzM0OWIyOGY0*****MDRiaNTI5ODAxYTA3MDh*****A4ZTZmNTA2ZTE4ZT*****lmNGVmN2E1ZjY1OTg4NWRiaN2QxMzQy*****TU0YWQ3",
8. "expire_in": 1123,
9. "client_id": "12*****61",
10. "project_id": "123*****789",
11. "type": 0
12. }
```

### 请求失败时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: text/plain;charset=UTF-8

4. {
5. "error": "invalid session"
6. }
```

## 示例代码

Java示例代码如下，运行前需要进行[示例代码环境配置](account-api-common.md#section444143185314)：

收起

自动换行

深色代码主题

复制

```java
1. import com.alibaba.fastjson2.JSONObject;
2. import lombok.extern.slf4j.Slf4j;
3. import org.apache.http.NameValuePair;
4. import org.apache.http.client.entity.UrlEncodedFormEntity;
5. import org.apache.http.client.methods.HttpPost;
6. import org.apache.http.message.BasicNameValuePair;
7. import org.huawei.uniaccount.util.CallUtils;
8. import java.io.IOException;
9. import java.util.ArrayList;
10. import java.util.List;

12. /**
13. * 解析凭证
14. */
15. @Slf4j
16. public class GetTokenInfoAPIDemo {
17. public static void main(String[] args) throws IOException {
18. // 解析凭证接口URL
19. String url
20. = "https://oauth-api.cloud.huawei.com/rest.php?nsp_fmt=JSON&nsp_svc=huawei.oauth2.user.getTokenInfo";
21. // 替换为您实际获取到的用户级凭证Access Token或应用级凭证Access Token
22. String accessToken = "

    <Access Token>

    ";
23. JSONObject result = getClientTokenInfo(accessToken, url);
24. // 解析获取client_id
25. Integer type = result.getInteger("type");
26. log.info("type: {}", type);
27. // 解析获取scope
28. String scope = result.getString("scope");
29. log.info("scope: {}", scope);
30. // 解析获取client_id
31. Long clientId = result.getLong("client_id");
32. log.info("client_id: {}", clientId);
33. // 解析获取expire_in
34. Integer expireIn = result.getInteger("expire_in");
35. log.info("expire_in: {}", expireIn);
36. // 解析获取project_id
37. String projectId = result.getString("project_id");
38. log.info("project_id: {}", projectId);
39. // 解析获取open_id
40. String openId = result.getString("open_id");
41. log.info("open_id: {}", openId);
42. // 解析获取client_id
43. String unionId = result.getString("union_id");
44. log.info("union_id: {}", unionId);
45. }

47. private static JSONObject getClientTokenInfo(String accessToken, String url) throws IOException {
48. HttpPost httpPost = new HttpPost(url);
49. List<NameValuePair> request = new ArrayList<>();
50. request.add(new BasicNameValuePair("access_token", accessToken));
51. request.add(new BasicNameValuePair("openid", "OPENID"));
52. httpPost.setEntity(new UrlEncodedFormEntity(request));
53. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
54. return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
55. }
56. }
```

## 错误码

| HTTP响应码 | 描述 |
| --- | --- |
| 200 | 仅表示本次接口调用成功，实际业务处理结果需要通过**Response Header**中的**NSP_STATUS**进行判断。 |
| 400 | 参数错误。  请根据文档排查请求参数是否符合规范。 |
| 403 | 无权限访问。  请检查调用环境及配置。 |
| 404 | 找不到服务。  请检查请求URI是否正确。 |
| 405 | 不支持的http请求method。  请检查http请求method是否与接口说明一致。 |
| 500 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 502 | 请求连接异常，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 触发系统流控，请稍后重试。 |
| 504 | 请求连接超时，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

说明

Response Header中的NSP_STATUS字段，在处理成功时不会返回。

| NSP_STATUS | 描述 | 解决方法 |
| --- | --- | --- |
| 6 | access_token过期。 | 请重新获取新的access_token。 |
| 102 | 无效的access_token。 | access_token参数无效，可能原因：请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body参数进行URLEncode处理，可参考[示例代码](account-api-get-token-info.md#section1571132717539)组装参数。 |
| 500 | 接口内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 501 | 服务分发异常。 | - 检查请求URL中nsp_svc是否正确 - 若确认请求URL与文档一致，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 31204 | access_token失效。 | 请重新获取新的access_token。 |

## Postman调试

您可以使用[Postman在线调试](https://www.postman.com/trl2dtse/hms-core/request/5i6a200/parsing-an-access-token)此接口。
