---
title: 获取OpenID Connect配置公开信息-扩展能力-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-rest-openid-configuration
generated: '2025-10-18 16:53:45'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

获取OpenID Connect配置公开信息。

## 场景描述

应用通过该API获取OAuth2服务的一些公开配置信息，如授权、获取Token、取消授权、JWT公钥信息等接入地址信息。

## 使用约束

需确保调用端网络正常。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST/GET |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://oauth-login.cloud.huawei.com/.well-known/openid-configuration |
| **数据格式** | 响应消息：Content-Type: application/json |

## 请求参数

无

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /.well-known/openid-configuration HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
```

请通过GET方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. GET /.well-known/openid-configuration HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json。 |

### Response Body

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| issuer | 是 | String | 发行方。 |
| authorization_endpoint | 是 | String | 授权接入地址。 |
| token_endpoint | 是 | String | 获取Token接入地址。 |
| revocation_endpoint | 是 | String | 取消授权接入地址。 |
| jwks_uri | 是 | String | 获取JWT公钥信息接入地址。 |
| response_modes_supported | 是 | String[] | 获取身份验证的响应模式。  固定“form_post”，表示使用HTTP GET/POST表单提交方式返回授权码。 |
| response_types_supported | 是 | String[] | 支持的授权类型。固定“code”，表示支持授权码模式。 |
| subject_types_supported | 是 | String[] | 支持的主题类型。  固定“pairwise”，表示OP（OpenID Provider）会为每个RP（Relying Party）提供不同的sub值，从而在不同的RP（Relying Party）之间保护用户的唯一性。 |
| id_token_signing_alg_values_supported | 是 | String[] | ID Token签名支持的算法。   - RS256 - PS256 |
| scopes_supported | 是 | String[] | 支持的授权范围，当前支持的scope如下：   - openid - email - profile |
| token_endpoint_auth_methods_supported | 是 | String[] | 获取token接入地址支持的客户端身份验证方法列表。  固定“client_secret_post”，表示使用HTTP POST方法将Client ID和Client Secret作为表单参数传递给授权服务器。 |
| claims_supported | 是 | String[] | 支持的声明类型。   - aud：Client ID - email：用户邮箱 - email_verified：是否已邮箱验证 - exp：ID Token的过期时间 - family_name：用户姓氏 - given_name：用户名字（不包括姓氏） - iat：ID Token的签发时间 - iss：ID Token的签发者 - locale：用户的首选语言和地区 - name：用户完整姓名 - picture：用户头像URL - sub：用户的唯一标识（UnionID） - display_name：用户昵称 |
| code_challenge_methods_supported | 是 | String[] | PKCE模式授权时，支持对code_verifier进行编码的方法。固定“S256”，表示使用SHA-256算法对码值进行加密。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: application/json

4. {
5. "issuer": "https://accounts.huawei.com",
6. "authorization_endpoint": "https://oauth-login.cloud.huawei.com/oauth2/v3/authorize",
7. "token_endpoint": "https://oauth-login.cloud.huawei.com/oauth2/v3/token",
8. "revocation_endpoint": "https://oauth-login.cloud.huawei.com/oauth2/v3/revoke",
9. "jwks_uri": "https://oauth-login.cloud.huawei.com/oauth2/v3/certs",
10. "response_modes_supported": [
11. "form_post"
12. ],
13. "response_types_supported": [
14. "code"
15. ],
16. "subject_types_supported": [
17. "pairwise"
18. ],
19. "id_token_signing_alg_values_supported": [
20. "RS256",
21. "PS256"
22. ],
23. "scopes_supported": [
24. "openid",
25. "email",
26. "profile"
27. ],
28. "token_endpoint_auth_methods_supported": [
29. "client_secret_post"
30. ],
31. "claims_supported": [
32. "aud",
33. "email",
34. "email_verified",
35. "exp",
36. "family_name",
37. "given_name",
38. "iat",
39. "iss",
40. "locale",
41. "name",
42. "picture",
43. "sub",
44. "display_name"
45. ],
46. "code_challenge_methods_supported": [
47. "S256"
48. ]
49. }
```

## 示例代码

Java示例代码如下，运行前需要进行[示例代码环境配置](account-api-common.md#section444143185314)：

收起

自动换行

深色代码主题

复制

```java
1. import com.alibaba.fastjson2.JSONArray;
2. import com.alibaba.fastjson2.JSONObject;
3. import lombok.extern.slf4j.Slf4j;
4. import org.apache.http.client.methods.HttpGet;
5. import org.huawei.uniaccount.util.CallUtils;
6. import java.io.IOException;

8. /**
9. * 获取OpenID Connect配置公开信息
10. */
11. @Slf4j
12. public class GetOpenIdConnect {
13. public static void main(String[] args) throws IOException {
14. // 获取OpenID Connect配置公开信息接口URL
15. String url = "https://oauth-login.cloud.huawei.com/.well-known/openid-configuration";
16. HttpGet httpGet = new HttpGet(url);
17. JSONObject result = CallUtils.toJsonObject(CallUtils.remoteCallOAuth(httpGet));
18. // 解析获取issuer
19. String issuer = result.getString("issuer");
20. log.info("issuer: {}", issuer);
21. // 解析获取authorization_endpoint
22. String authorizationEndpoint = result.getString("authorization_endpoint");
23. log.info("authorization_endpoint: {}", authorizationEndpoint);
24. // 解析获取token_endpoint
25. String tokenEndpoint = result.getString("token_endpoint");
26. log.info("token_endpoint: {}", tokenEndpoint);
27. // 解析获取revocation_endpoint
28. String revocationEndpoint = result.getString("revocation_endpoint");
29. log.info("revocation_endpoint: {}", revocationEndpoint);
30. // 解析获取jwks_uri
31. String jwksUri = result.getString("jwks_uri");
32. log.info("jwks_uri: {}", jwksUri);
33. // 解析获取response_modes_supported
34. JSONArray responseModesSupported = result.getJSONArray("response_modes_supported");
35. log.info("response_modes_supported: {}", responseModesSupported);
36. // 解析获取response_types_supported
37. JSONArray responseTypesSupported = result.getJSONArray("response_types_supported");
38. log.info("response_types_supported: {}", responseTypesSupported);
39. // 解析获取subject_types_supported
40. JSONArray subjectTypesSupported = result.getJSONArray("subject_types_supported");
41. log.info("subject_types_supported: {}", subjectTypesSupported);
42. // 解析获取id_token_signing_alg_values_supported
43. JSONArray idTokenSigningAlgValuesSupported = result.getJSONArray("id_token_signing_alg_values_supported");
44. log.info("id_token_signing_alg_values_supported: {}", idTokenSigningAlgValuesSupported);
45. // 解析获取scopes_supported
46. JSONArray scopesSupported = result.getJSONArray("scopes_supported");
47. log.info("scopes_supported: {}", scopesSupported);
48. // 解析获取token_endpoint_auth_methods_supported
49. JSONArray tokenEndpointAuthMethodsSupported = result.getJSONArray("token_endpoint_auth_methods_supported");
50. log.info("token_endpoint_auth_methods_supported: {}", tokenEndpointAuthMethodsSupported);
51. // 解析获取claims_supported
52. JSONArray claimsSupported = result.getJSONArray("claims_supported");
53. log.info("claims_supported: {}", claimsSupported);
54. // 解析获取code_challenge_methods_supported
55. JSONArray codeChallengeMethodsSupported = result.getJSONArray("code_challenge_methods_supported");
56. log.info("code_challenge_methods_supported: {}", codeChallengeMethodsSupported);
57. }
58. }
```

## 错误码

| HTTP响应码 | 描述 | 解决方法 |
| --- | --- | --- |
| 200 | 成功。 | - |
| 403 | 无权限访问。 | 请检查调用环境及配置。 |
| 404 | 找不到服务。 | 请检查请求URI是否正确。 |
| 405 | 不支持的http请求method。 | 请检查http请求method是否与接口说明一致。 |
| 500 | 服务内部错误。 | 请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 502 | 请求连接异常，常见于网络状况不稳定。 | 建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 系统流控。 | 触发系统流控，请稍后重试。 |
| 504 | 请求连接超时，常见于网络状况不稳定。 | 建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。 | 请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
