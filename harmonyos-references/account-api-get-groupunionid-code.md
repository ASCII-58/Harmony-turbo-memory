---
title: 通过Authorization Code获取GroupUnionID-扩展能力-REST API-Account Kit（华为账号服务）-应用服务 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-groupunionid-code
generated: '2025-10-18 16:51:35'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

应用服务端通过获取到的Authorization Code调用此接口，获取GroupUnionID、用户级Access Token、Refresh Token、ID Token等信息。

## 场景描述

针对用户登录需要获取GroupUnionID场景时，可以在[华为账号一键登录（获取手机号和UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login)、[华为账号登录（获取UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-unionid-login)、[静默登录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-silent-login)等场景获取到Authorization Code后，调用该接口获取GroupUnionID、Access Token、Refresh Token、ID Token等信息。

## 使用约束

- 需确保调用端网络正常。
- 仅对企业开发者开放。
- 开发者账号必须加入关联主体账号组。具体可通过[创建账号组](https://developer.huawei.com/consumer/cn/doc/start/cag-0000001265390541)创建关联主体账号组，然后在关联主体账号组中[添加账号组成员](https://developer.huawei.com/consumer/cn/doc/start/aai-0000001265430513)。
- Authorization Code只有5分钟有效期，并且用完一次就会失效，需要用户重新授权，生成Authorization Code。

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
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-groupunionid-code.md#section14184218174113)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| grant_type | 是 | String | 授权模式，固定传“authorization_code”。 |
| client_id | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client ID**参数。  说明  该参数与获取code参数时的Client ID必须一致，否则会报错（sub_error=20154），如出现此报错，请参考[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)排查处理。 |
| client_secret | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的密钥（Client Secret）。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client Secret**参数。 |
| code | 是 | String | Authorization Code可通过[华为账号一键登录（获取手机号和UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login)、[华为账号登录（获取UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-unionid-login)、[静默登录](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-silent-login)等场景获取。 |
| supportAlg | 否 | String | 生成ID Token的算法，当前支持的算法如下：   - PS256（推荐使用） - RS256   如果未指定该参数或指定的算法不在支持的范围内，则默认使用RS256。 |
| need_group_union_id | 否 | Boolean | 是否需要获取GroupUnionID，传值如下：   - true - false   GroupUnionID使用场景详见[不同开发者的应用之间如何实现用户数据互通](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-19)。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v3/token HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. grant_type=authorization_code&code=

   <code>

   &client_id=

   <client_id>

   &client_secret=

   <client_secret>

   &need_group_union_id=

   <need_group_union_id>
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
| scope | 是 | String | Access Token中的scope，以空格分隔，最大不会超过150个。 |
| expires_in | 是 | Long | Access Token的过期时间，以秒为单位。有效期为3600秒。 |
| refresh_token | 是 | String | Refresh Token，用于刷新Access Token。Refresh Token有效期为180天，长度详见[Access Token和Refresh Token长度限制要求](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-11)。 |
| id_token | 是 | String | ID Token（JWT格式），详细信息请参见[验证ID Token有效性](account-api-verify-id-token.md)中ID Token描述。 |
| group_union_id | 否 | String | GroupUnionID是用户在关联主体账号组内的统一身份标识，使用场景详见[不同开发者的应用之间如何实现用户数据互通](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-19)。当请求参数need_group_union_id不传或者为false时，该字段不返回。 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | int | 业务响应主错误码，详见[错误码](account-api-get-groupunionid-code.md#section1394417423453)。 |
| sub_error | int | 业务响应子错误码，详见[错误码](account-api-get-groupunionid-code.md#section1394417423453)。 |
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
6. "refresh_token": "

   <Refresh Token>

   ",
7. "expires_in": 3600,
8. "id_token": "

   <ID Token>

   ",
9. "scope": "openid profile",
10. "token_type": "Bearer",
11. "group_union_id": "

    <GroupUnionID>

    "
12. }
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
13. * 通过Authorization Code获取GroupUnionID
14. */
15. @Slf4j
16. public class GetGroupUnionIDByCodeDemo {
17. public static void main(String[] args) throws IOException {
18. // 获取用户级凭证接口URL
19. String url = "https://oauth-login.cloud.huawei.com/oauth2/v3/token";
20. // 授权模式，这里使用授权码模式（authorization_code）获取Access Token
21. String grantType = "authorization_code";
22. // 替换为您的Client ID
23. String clientId = "

    <Client ID>

    ";
24. // 替换为您Client ID对应的Client Secret
25. String clientSecret = "

    <Client Secret>

    ";
26. // 替换为您获取到的授权码（Authorization Code）
27. String code = "

    <Authorization Code>

    ";
28. JSONObject result = getTokenByCode(url, code, clientSecret, clientId, grantType);
29. // 解析获取group_union_id
30. String groupUnionId = result.getString("group_union_id");
31. log.info("group_union_id: {}", groupUnionId);
32. // 解析获取scope
33. String scope = result.getString("scope");
34. log.info("scope: {}", scope);
35. // 解析获取access_token
36. String accessToken = result.getString("access_token");
37. log.info("access_token: {}", accessToken);
38. // 解析获取refresh_token
39. String refreshToken = result.getString("refresh_token");
40. log.info("refresh_token: {}", refreshToken);
41. // 解析获取token_type
42. String tokenType = result.getString("token_type");
43. log.info("token_type: {}", tokenType);
44. // 解析获取expires_in
45. Long expiresIn = result.getLong("expires_in");
46. log.info("expires_in: {}", expiresIn);
47. // 解析获取id_token
48. String idToken = result.getString("id_token");
49. log.info("id_token: {}", idToken);
50. }

52. private static JSONObject getTokenByCode(String url, String code, String clientSecret,
53. String clientId, String grantType) throws IOException {
54. HttpPost httpPost = new HttpPost(url);
55. List<NameValuePair> request = new ArrayList<>();
56. request.add(new BasicNameValuePair("code", code));
57. request.add(new BasicNameValuePair("client_secret", clientSecret));
58. request.add(new BasicNameValuePair("client_id", clientId));
59. request.add(new BasicNameValuePair("grant_type", grantType));
60. request.add(new BasicNameValuePair("supportAlg", "PS256"));
61. request.add(new BasicNameValuePair("need_group_union_id", "true"));
62. httpPost.setEntity(new UrlEncodedFormEntity(request));
63. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
64. return CallUtils.toJsonObject(CallUtils.remoteCallOAuth(httpPost));
65. }
66. }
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
| 20085 | client_secret为空。 | 请按照接口参数的要求，传入正确的client_secret参数。 |
| 20152 | code格式不正确。 | 检查code格式是否满足正则：^[0-9a-zA-Z=/\\+]+$。  该错误码出现可能场景：   - code参数被篡改，导致格式不符。  - 请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body体进行URLEncode处理，可参考[示例代码](account-api-get-groupunionid-code.md#section14184218174113)组装参数。 |
| 20154 | code中的client_id和入参不一致。 | 检查入参client_id是否与[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)中的值一致。 |
| 20155 | code过期，code只有5分钟有效期。 | 需要重新获取code。 |
| 20156 | code已经被使用过。 | code只能用一次，请重新获取code再重试。 |
| 20158 | code授权被取消。 | 用户取消授权，导致code失效，请重新获取code再重试。 |
| 20171 | client_secret为空。 | 请按照接口参数的要求，传入正确的client_secret参数。 |
| 20172 | client_secret格式不正确。 | 检查client_secret格式是否满足正则：^[0-9a-zA-Z=/\\+]+$。 |
| 20182 | grant_type值不正确。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 1102 | 20001 | client_id为空。 | 请按照接口参数的要求，传入正确的client_id参数。 |
| 20151 | code为空。 | 请按照接口参数的要求，传入正确的code参数。 |
| 20181 | grant_type为空。 | grant_type可选值如下：   - “authorization_code”：该场景用于[获取用户级凭证](account-api-obtain-user-token.md)。 - “refresh_token”： 该场景用于[刷新用户级凭证](account-api-obtain-refresh-token.md)。 - “client_credentials”：该场景用于[获取应用级凭证](account-api-obtain-app-token.md)。 |
| 1103 | 20153 | 无效的code。 | code被篡改或伪造的code导致，请排查code参数是否与获取到的code一致。 |
| 1203 | 12303 | client_id在系统不存在。 | 请前往开发者联盟/AGC确认client_id是否存在。 |
| 12304 | 无效的client_secret。 | 入参client_id和client_secret不匹配导致，请检查参数。 |
| 500 | 系统内部错误。 | 系统内部处理错误，建议业务打印错误码信息，并请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 100300 | 系统处理异常。 | 请重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 100502 | 开发者账号的关联主体账号组未查询到。 | 请参考[添加账号组成员](https://developer.huawei.com/consumer/cn/doc/start/aai-0000001265430513)，将应用的开发者账号加入关联主体账号组后重试。 |
