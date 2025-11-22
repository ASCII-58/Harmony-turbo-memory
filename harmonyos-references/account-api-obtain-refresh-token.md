---
title: 刷新用户级凭证-开放接口调用凭证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-obtain-refresh-token
generated: '2025-10-18 16:42:57'
---

注意

为了更安全的网络访问，推荐使用TLS1.2版本，关于TLS协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

若应用服务端访问华为账号服务使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务，请务必升级到TLS1.2版本。

## 功能介绍

应用服务端使用Refresh Token来获取新的Access Token。

## 场景描述

当Access Token即将过期或已经过期时，使用Refresh Token获取新的Access Token。

## 使用约束

- 需确保调用端网络正常。
- Refresh Token有效期为180天。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器->华为账号服务器 |
| 接口URL | https://oauth-login.cloud.huawei.com/oauth2/v3/token |
| 数据格式 | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-obtain-refresh-token.md#section14184218174113)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| grant_type | 是 | String | 授权模式，固定传“refresh_token”。 |
| client_id | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client ID**参数。  说明  该参数与获取refresh_token参数时的Client ID必须一致，否则会报错（sub_error=20154），如出现此报错，请参考[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)排查处理。 |
| client_secret | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的密钥（Client Secret）。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client Secret**参数。 |
| refresh_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Refresh Token，用于刷新Access Token。 |
| scope | 否 | String | 该参数用于指定获取Access Token中的scope范围，需要是Refresh Token中包含的scope的子集，多个scope以空格分隔，当前最大支持同时传入150个scope。   - 如果没有传scope参数，则生成的Access Token包含的scope和Refresh Token中的scope相同。 - 如果传了scope参数，则Access Token所包含的scope是Refresh Token中的scope和入参scope取交集。 - 如果需要让生成的Access Token中不包含任何scope，需要让scope参数的值为“NO_SCOPE”。 |
| supportAlg | 否 | String | 生成ID Token的算法，当前支持的算法如下：   - PS256（推荐使用） - RS256   如果未指定该参数或指定的算法不在支持的范围内，则默认使用RS256。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v3/token HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. grant_type=refresh_token&client_id=

   <client_id>

   &client_secret=

   <client_secret>

   &refresh_token=

   <refresh_token>
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

调用成功时，响应消息体返回如下：

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| token_type | 是 | String | 固定字符串“Bearer”。 |
| access_token | 是 | String | Access Token，访问被权限管控资源的凭证。Access Token长度详见[Access Token和Refresh Token长度限制要求](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-11)。 |
| scope | 否 | String | Access Token中的scope，当Access Token不包含任何scope时，该字段不返回。详见入参scope字段说明。 |
| expires_in | 是 | Long | Access Token的过期时间，以秒为单位。有效期为3600秒。 |
| id_token | 否 | String | 当响应参数的scope中包含openid时，则会返回此参数（JWT格式）。ID Token的描述信息请参见[验证ID Token有效性](account-api-verify-id-token.md)中ID Token描述。 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | int | 业务响应主错误码，详见[错误码](account-api-obtain-refresh-token.md#section1394417423453)。 |
| sub_error | int | 业务响应子错误码，详见[错误码](account-api-obtain-refresh-token.md#section1394417423453)。 |
| error_description | String | 错误描述信息。 |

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
5. "access_token": "

   <Access Token>

   ",
6. "id_token": "

   <ID Token>

   ",
7. "expires_in": 3600,
8. "scope": "openid profile email",
9. "token_type": "Bearer"
10. }
```

### 请求失败时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 400 Bad Request
2. Content-Type: application/json;charset=UTF-8

4. {
5. "sub_error": 12304,
6. "error_description": "invalid client_secret",
7. "error": 1203
8. }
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
13. * 刷新用户级凭证接口调用示例
14. */
15. @Slf4j
16. public class RefreshTokenAPIDemo {
17. public static void main(String[] args) throws IOException {
18. // 获取凭证Access Token接口URL
19. String url = "https://oauth-login.cloud.huawei.com/oauth2/v3/token";
20. // 授权模式，固定传"refresh_token"
21. String grantType = "refresh_token";
22. // 替换为您的Client ID
23. String clientId = "

    <Client ID>

    ";
24. // 替换为您Client ID对应的Client Secret
25. String clientSecret = "

    <Client Secret>

    ";
26. // 替换为您Client ID获取的Refresh Token
27. String refreshToken = "

    <Refresh Token>

    ";
28. JSONObject result = refreshToken(url, refreshToken, clientSecret, clientId, grantType);
29. // 解析获取scope
30. String scope = result.getString("scope");
31. log.info("scope: {}", scope);
32. // 解析获取token_type
33. String tokenType = result.getString("token_type");
34. log.info("token_type: {}", tokenType);
35. // 解析获取access_token
36. String accessToken = result.getString("access_token");
37. log.info("access_token: {}", accessToken);
38. // 解析获取expires_in
39. Long expiresIn = result.getLong("expires_in");
40. log.info("expires_in: {}", expiresIn);
41. // 解析获取id_token
42. String idToken = result.getString("id_token");
43. log.info("id_token: {}", idToken);
44. }

46. private static JSONObject refreshToken(String url, String refresh_token, String clientSecret,
47. String clientId, String grantType) throws IOException {
48. HttpPost httpPost = new HttpPost(url);
49. List<NameValuePair> request = new ArrayList<>();
50. request.add(new BasicNameValuePair("client_secret", clientSecret));
51. request.add(new BasicNameValuePair("refresh_token", refresh_token));
52. request.add(new BasicNameValuePair("client_id", clientId));
53. request.add(new BasicNameValuePair("grant_type", grantType));
54. request.add(new BasicNameValuePair("supportAlg", "PS256"));
55. httpPost.setEntity(new UrlEncodedFormEntity(request));
56. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
57. return CallUtils.toJsonObject(CallUtils.remoteCallOAuth(httpPost));
58. }
59. }
```

## 错误码

| HTTP响应码 | 描述 | 解决方法 |
| --- | --- | --- |
| 200 | 成功。 | - |
| 400 | 参数错误。 | 请根据**业务响应主错误码**以及**业务响应子错误码**进一步排查问题。 |
| 403 | 无权限访问。 | 请检查调用环境及配置。 |
| 404 | 找不到服务。 | 请检查请求URI是否正确。 |
| 405 | 不支持的http请求method。 | 请检查http请求method是否与接口说明一致。 |
| 500 | 服务内部错误。 | 请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 502 | 请求连接异常，常见于网络状况不稳定。 | 建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 系统流控。 | 触发系统流控，请稍后重试。 |
| 504 | 请求连接超时，常见于网络状况不稳定。 | 建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。 | 请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

| 业务响应主错误码 | 业务响应子错误码 | 描述 | 解决方法 |
| --- | --- | --- | --- |
| 1101 | 12304 | client_secret不正确。 | 请前往开发者联盟/AGC确认client_secret是否正确。 |
| 20002 | client_id格式不正确。 | 检查client_id是否满足正则：^[0-9]{1,64}$。 |
| 20003 | client_id格式不正确或系统不存在。 | - 检查client_id是否满足正则：^[0-9]{1,64}$。 - 请前往开发者联盟/AGC确认client_id是否存在。 |
| 20041 | scope格式不正确或数量超过150个。 | - 检查scope参数是否满足正则：^[0-9a-zA-Z:/\\.\u0020]+$。 - 检查scope数量是否超过150个。 |
| 20042 | 无效的scope。 | 入参scope存在伪造值，请参照参数说明，传入正确的参数。 |
| 20154 | refresh_token中的client_id和入参不一致。 | 检查入参client_id是否与[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)中的值一致。 |
| 20171 | client_secret为空。 | 请按照接口参数的要求，传入正确的client_secret参数。 |
| 20172 | client_secret格式不正确。 | 检查client_secret格式是否满足正则：^[0-9a-zA-Z=/\\+]+$。 |
| 20182 | grant_type值不正确。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 20192 | refresh_token格式不正确。 | refresh_token参数格式需要满足正则：^[0-9a-zA-Z=/\\+]+$。 |
| 1102 | 20001 | client_id为空。 | 请按照接口参数的要求，传入正确的client_id参数。 |
| 20181 | grant_type为空。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 20191 | refresh_token为空。 | 请按照接口参数的要求，传入正确的refresh_token参数。 |
| 1203 | 11205 | refresh_token过期。 | 需要重新获取Refresh Token。 |
| 12303 | client_id在系统不存在。 | 请前往开发者联盟/AGC确认client_id是否存在。 |
| 12304 | 无效的client_secret。 | 入参client_id和client_secret不匹配导致，请检查参数。 |
| 31202 | token解析失败。 | token不是一个正确有效的数据，请检查token参数。 |
| 31204 | token已失效。 | 需要重新获取Refresh Token。 |
| 31218 | token非法。 | token格式需要满足正则：^[0-9a-zA-Z=\/\+]+$。 |
| 500 | 系统内部错误。 | 系统内部处理错误，建议业务打印错误码信息，并请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

## Postman调试

您可以使用[Postman在线调试](https://www.postman.com/trl2dtse/hms-core/request/ii5tafi/obtaining-an-access-token)此接口。
