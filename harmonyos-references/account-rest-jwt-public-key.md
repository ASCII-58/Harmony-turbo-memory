---
title: 获取验证ID Token的JWT公钥信息-扩展能力-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-rest-jwt-public-key
generated: '2025-10-18 16:52:40'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

获取ID Token解析与验证所需的JWT公钥信息。该接口会返回当天及前一天的JWT公钥信息，应用服务端可根据ID Token中的kid与此接口返回的kid进行比对，拿到对应的公钥信息。

## 场景描述

应用在获取到ID Token后，需要对其进行解析与验证，解析后可获取用户数据，并验证签名。

说明

- JWT公钥信息每天0点进行刷新。
- PS256与RS256算法的JWT公钥信息一致。具体如何通过JWT公钥解析验证ID Token，详见[服务端解析与验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-12#section1684141911591) 。

## 使用约束

需确保调用端网络正常。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST/GET |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://oauth-login.cloud.huawei.com/oauth2/v3/certs |
| **数据格式** | 响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

无

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v3/certs HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
```

请通过GET方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. GET /oauth2/v3/certs HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| keys | 是 | JSONArray | JWT公钥信息数组 |

keys数组每个元素中包含字段信息如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| kty | 是 | String | JWK type，固定"RSA"。 |
| e | 是 | String | RSA算法e值。 |
| use | 是 | String | 标识密钥的预期用途：  sig：签名。 |
| kid | 是 | String | JWK唯一标识。 |
| alg | 是 | String | 算法类型，当前该字段值固定为"RS256"。 |
| n | 是 | String | RSA算法n值。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: application/json;charset=UTF-8

4. {
5. "keys": [
6. {
7. "kty": "RSA",
8. "e": "AQAB",
9. "use": "sig",
10. "kid": "046fad4b211a9cbfbdc75debb4044901e029ba857c9d84f26f2839ba8aad22e8",
11. "alg": "RS256",
12. "n": "h_6JivtuClNwkUxMg******ZJKo239SANnkAfIgU6ECY5fxEZdIMBf7RJigO******uMuK064QfT0Dw"
13. },
14. {
15. "kty": "RSA",
16. "e": "AQAB",
17. "use": "sig",
18. "kid": "65f642e667650cc0db5bad81c6781c1f20b00c0ec977e89aaca964e9beafd5d2",
19. "alg": "RS256",
20. "n": "m8-SeDRLSd-Y02u******BbxzizQfSkEDLRjvksb74S2Bw2qQ82Er58******yoc0j2yujCRZTpiF9-w"
21. }
22. ]
23. }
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
9. * 获取验证ID Token的JWT公钥信息
10. */
11. @Slf4j
12. public class GetIdTokenCerts {
13. public static void main(String[] args) throws IOException {
14. // 获取验证ID Token的JWT公钥信息
15. String url = "https://oauth-login.cloud.huawei.com/oauth2/v3/certs";
16. JSONObject result = CallUtils.toJsonObject(CallUtils.remoteCallOAuth(new HttpGet(url)));
17. // 解析获取响应参数keys列表
18. JSONArray keys = result.getJSONArray("keys");
19. for (Object keyInfo : keys) {
20. // 获取keys中每个元素对象中的字段信息
21. JSONObject jsonObj = (JSONObject) keyInfo;
22. //解析获取kty
23. String kty = jsonObj.getString("kty");
24. log.info("kty: {}", kty);
25. //解析获取e
26. String e = jsonObj.getString("e");
27. log.info("e: {}", e);
28. //解析获取use
29. String use = jsonObj.getString("use");
30. log.info("use: {}", use);
31. //解析获取kid
32. String kid = jsonObj.getString("kid");
33. log.info("kid: {}", kid);
34. //解析获取alg
35. String alg = jsonObj.getString("alg");
36. log.info("alg: {}", alg);
37. //解析获取n
38. String n = jsonObj.getString("n");
39. log.info("n: {}", n);
40. }
41. }
42. }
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
