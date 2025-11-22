---
title: 取消用户级凭证授权-开放接口调用凭证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-obtain-revoke-token
generated: '2025-10-18 16:44:02'
---

注意

为了更安全的网络访问，推荐使用TLS1.2版本，关于TLS协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

若应用服务端访问华为账号服务使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务，请务必升级到TLS1.2版本。

## 功能介绍

应用服务端可以调用此接口，对已获取的用户级凭证Access Token或Refresh Token进行取消授权。其中，Access Token与Refresh Token为成对关系，取消授权其中一个，另一个也同样失效。

## 场景描述

应用不需要继续使用已获取的用户级凭证Access Token或Refresh Token时，通过该接口取消授权。

## 使用约束

需确保调用端网络正常。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器->华为账号服务器 |
| 接口URL | https://oauth-login.cloud.huawei.com/oauth2/v3/revoke |
| 数据格式 | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-obtain-revoke-token.md#section14184218174113)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| token | 是 | String | 用户级凭证Access Token或刷新凭证Refresh Token。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v3/revoke HTTP/1.1
2. Host: oauth-login.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. token=

   <token>
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

调用成功时，响应消息体返回空JSON对象。

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | int | 业务响应主错误码，详见[错误码](account-api-obtain-revoke-token.md#section1394417423453)。 |
| sub_error | int | 业务响应子错误码，详见[错误码](account-api-obtain-revoke-token.md#section1394417423453)。 |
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

4. {}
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
5. "sub_error": 31204,
6. "error_description": "token revoked",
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
13. * 取消用户级凭证授权
14. */
15. @Slf4j
16. public class RevokeTokenAPIDemo {
17. public static void main(String[] args) throws IOException {
18. // 取消凭证接口URL
19. String url = "https://oauth-login.cloud.huawei.com/oauth2/v3/revoke";
20. // 用户级凭证Access Token或刷新凭证Refresh Token
21. String token = "

    <Access Token or Refresh Token>

    ";
22. JSONObject result = revokeToken(url, token);
23. // 响应成功是，result对象没有key
24. log.info("result: {}", result);
25. }

27. private static JSONObject revokeToken(String url, String token) throws IOException {
28. HttpPost httpPost = new HttpPost(url);
29. List<NameValuePair> request = new ArrayList<>();
30. request.add(new BasicNameValuePair("token", token));
31. httpPost.setEntity(new UrlEncodedFormEntity(request));
32. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
33. return CallUtils.toJsonObject(CallUtils.remoteCallOAuth(httpPost));
34. }
35. }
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
| 1101 | 20222 | 无效的token。 | token格式不正确，可能原因：  请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body体进行URLEncode处理，可参考[示例代码](account-api-obtain-revoke-token.md#section14184218174113)组装参数。 |
| 1102 | 20221 | token为空。 | 请按照接口参数的要求，传入正确的token参数。 |
| 1203 | 11205 | token已过期。 | 请重新获取新的token并重试。 |
| 17009 | 无效的token。 | 传入的token参数无效，请重新获取token。 |
| 17010 | token验证失败。 | token不是一个正确有效的数据，请检查token参数。 |
| 31202 | token解析失败。 | token不是一个正确有效的数据，请检查token参数。 |
| 31204 | token已失效。 | token因用户改密或登出操作，导致失效。请重新获取新的token并重试。 |
| 31218 | token格式不正确。 | 请检查token格式是否正确。 |
| 500 | 系统内部错误。 | 系统内部处理错误，建议业务打印错误码信息，并请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
