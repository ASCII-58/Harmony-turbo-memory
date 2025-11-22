---
title: 获取应用级凭证-开放接口调用凭证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-obtain-app-token
generated: '2025-10-18 16:44:34'
---

注意

为了更安全的网络访问，推荐使用TLS1.2版本，关于TLS协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

若应用服务端访问华为账号服务使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务，请务必升级到TLS1.2版本。

## 功能介绍

应用服务端调用此接口获取应用级凭证Access Token。

## 场景描述

获取应用级凭证，访问被应用级权限管控的资源，例如[通过OpenID获取UnionID](account-api-get-unionid.md)。

## 使用约束

- 需确保调用端网络正常。
- 应用级Access Token的流控阈值为 1000个/5分钟，5分钟内申请Access Token超过1000个，超过该限制次数后失败。详细流控机制请参见[华为OAuth应用级Access Token流控机制](https://developer.huawei.com/consumer/cn/doc/token-flow-control)。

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
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-obtain-app-token.md#section14184218174113)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| grant_type | 是 | String | 授权模式，固定传值“client_credentials”。 |
| client_id | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client ID**参数。 |
| client_secret | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的密钥（Client Secret）。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client Secret**参数。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v3/token HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. grant_type=client_credentials&client_id=

   <client_id>

   &client_secret=

   <client_secret>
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
| expires_in | 是 | Long | Access Token的过期时间，以秒为单位。有效期为3600秒。 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | int | 业务响应主错误码，详见[错误码](account-api-obtain-app-token.md#section1394417423453)。 |
| sub_error | int | 业务响应子错误码，详见[错误码](account-api-obtain-app-token.md#section1394417423453)。 |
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
6. "expires_in": 3600,
7. "token_type": "Bearer"
8. }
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
7. "error": 1101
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
13. * 获取应用级凭证
14. */
15. @Slf4j
16. public class AppTokenAPIDemo {
17. public static void main(String[] args) throws IOException {
18. // 获取应用级凭证接口URL
19. String url = "https://oauth-login.cloud.huawei.com/oauth2/v3/token";
20. // 授权模式，固定传"client_credentials"
21. String grantType = "client_credentials";
22. // 替换为您的Client ID
23. String clientId = "

    <Client ID>

    ";
24. // 替换为您Client ID对应的Client Secret
25. String clientSecret = "

    <Client Secret>

    ";
26. JSONObject result = getAppToken(url, clientSecret, clientId, grantType);
27. // 解析获取access_token
28. String accessToken = result.getString("access_token");
29. log.info("access_token: {}", accessToken);
30. // 解析获取token_type
31. String tokenType = result.getString("token_type");
32. log.info("token_type: {}", tokenType);
33. // 解析获取expires_in
34. Long expiresIn = result.getLong("expires_in");
35. log.info("expires_in: {}", expiresIn);
36. }

38. private static JSONObject getAppToken(String url, String clientSecret,
39. String clientId, String grantType) throws IOException {
40. HttpPost httpPost = new HttpPost(url);
41. List<NameValuePair> request = new ArrayList<>();
42. request.add(new BasicNameValuePair("client_secret", clientSecret));
43. request.add(new BasicNameValuePair("client_id", clientId));
44. request.add(new BasicNameValuePair("grant_type", grantType));
45. httpPost.setEntity(new UrlEncodedFormEntity(request));
46. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
47. return CallUtils.toJsonObject(CallUtils.remoteCallOAuth(httpPost));
48. }
49. }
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
| 20171 | client_secret为空。 | 请按照接口参数的要求，传入正确的client_secret参数。 |
| 20172 | client_secret格式不正确。 | 检查client_secret格式是否满足正则：^[0-9a-zA-Z=/\\+]+$。 |
| 20182 | grant_type值不正确。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 1102 | 20001 | client_id为空。 | 请按照接口参数的要求，传入正确的client_id参数。 |
| 20181 | grant_type为空。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 1203 | 12303 | client_id在系统不存在。 | 请前往开发者联盟/AGC确认client_id是否存在。 |
| 500 | 系统内部错误。 | 系统内部处理错误，建议业务打印错误码信息，并请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

## Postman调试

您可以使用[Postman在线调试](https://www.postman.com/trl2dtse/hms-core/request/ii5tafi/obtaining-an-access-token)此接口。
