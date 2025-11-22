---
title: 一键登录获取华为账号绑定号码和UnionID/OpenID-获取用户信息-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-user-info-quicklogin-by-code
generated: '2025-10-18 16:46:11'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

通过一键登录场景的Authorization Code获取UnionID，OpenID，华为账号绑定的手机号码及其相关信息。

## 场景描述

[华为账号一键登录（获取手机号和UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login)场景，应用服务端向华为账号服务器调用该接口获取UnionID，OpenID，华为账号绑定的手机号码及其相关信息。该服务仅对中国境内（不包含中国香港、中国澳门、中国台湾）用户提供。

## 使用约束

- 需确保调用端网络正常。
- 华为账号一键登录服务仅对中国境内（不包含中国香港、中国澳门、中国台湾）用户提供；且应用服务端获取华为账号绑定号码时，该服务器必须部署在中国境内（不包含中国香港、中国澳门、中国台湾）。
- 应用使用华为账号一键登录功能之前，需要完成华为账号一键登录权限申请，详见[申请账号权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-config-permissions)。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://account-api.cloud.huawei.com/oauth2/v6/quickLogin/getPhoneNumber |
| **数据格式** | 请求消息：Content-Type: application/json;charset=UTF-8  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-user-info-quicklogin-by-code.md#section1888515151299)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| code | 是 | String | 通过[华为账号一键登录（获取手机号和UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login)场景获取的Authorization Code，详情可参考一键登录[客户端开发](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login#section834212543125)。 |
| clientId | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的唯一标识。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client ID**参数。  说明  该参数与获取code参数时的Client ID必须一致，否则会报错（响应消息中resultCode=60180003），如出现此报错，请参考[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)排查处理。 |
| clientSecret | 是 | String | 在创建应用后，由华为开发者联盟为应用分配的密钥（Client Secret）。参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client Secret**参数。 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /oauth2/v6/quickLogin/getPhoneNumber HTTP/1.1
2. Host: account-api.cloud.huawei.com
3. Content-Type: application/json;charset=UTF-8

5. {"code":"

   <code>

   ","clientId": "

   <clientId>

   ","clientSecret": "

   <clientSecret>

   "}
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

调用成功时，响应消息返回如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| openId | 是 | String | 用户OpenID。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| unionId | 是 | String | 用户UnionID。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| phoneNumber | 是 | String | 华为账号绑定号码（含国家码），使用该手机号完成一键登录的功能，详见[华为账号一键登录（获取手机号和UnionID/OpenID）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-phone-unionid-login)。 |
| phoneNumberValid | 是 | int | 通过一键登录功能获取的华为账号绑定号码的实时有效性。  若发起一键登录时[LoginPanelParams](account-api-component-manager.md#section29582063177)的verifyPhoneNumber参数值传递为true，表示华为代为验证手机号有效性，开发者无需关注此返回值；  若verifyPhoneNumber参数值传递为false, 需要根据返回的状态值进行处理。   - 0：在过去90天内，无法证明当前手机号码可以触达用户， 需要进行验证。 - 1：在过去90天内，当前手机号码被证明可以触达用户，可以直接使用。 |
| purePhoneNumber | 是 | String | 不带国家码的手机号，此处为phoneNumber去除国际冠码与国际电话区号的形式。 |
| phoneCountryCode | 是 | String | purePhoneNumber的国际冠码(00)+国际电话区号。 |

调用失败时，响应消息返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| resultCode | int | 错误码，详见本章节[错误码](account-api-get-user-info-quicklogin-by-code.md#section15782984912)。 |
| resultDesc | String | 错误描述信息。 |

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
5. "openID": "MDFAMTAxMDA1MTg1QGFlMzM0OWIyOGY0*****MDRiaNTI5ODAxYTA3MDh*****A4ZTZmNTA2ZTE4ZT*****lmNGVmN2E1ZjY1OTg4NWRiaN2QxMzQy*****TU0YWQ3",
6. "unionID": "MDF9pBd6xxxxA8iaG4ZNPTw*****3fyXzG9WgUcmY8XibBvQ",
7. // 华为账号绑定号码，使用该手机号完成一键登录的功能(返回数据实际为明文)
8. "phoneNumber": "0086191******08",
9. // 通过一键登录功能获取的华为账号绑定号码的实时有效性, 0表示需要进一步验证有效性， 1表示可以直接使用
10. "phoneNumberValid": 1,
11. // loginMobileNumber不带国际冠码与国际电话区号的形式(返回数据实际为明文)
12. "purePhoneNumber": "191******08",
13. "phoneCountryCode": "0086"
14. }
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
5. "resultCode": 60180008,
6. "resultDesc": "user or phone number not exist"
7. }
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
3. import org.apache.http.client.methods.HttpPost;
4. import org.huawei.uniaccount.util.CallUtils;
5. import java.io.IOException;
6. import java.util.HashMap;
7. import java.util.Map;

9. /**
10. * 一键登录获取华为用户账号绑定手机号、OpenID、UnionID
11. */
12. @Slf4j
13. public class GetQuickLoginMobilePhoneByCodeDemo {
14. public static void main(String[] args) throws IOException {
15. // 获取用户信息接口URL
16. String url = "https://account-api.cloud.huawei.com/oauth2/v6/quickLogin/getPhoneNumber";
17. // 替换为一键登录场景的获取到的Authorization Code
18. String authorizationCode = "

    <Authorization Code>

    ";
19. // 替换为一键登录获取Authorization Code时使用的Client ID
20. String clientId = "

    <Client ID>

    ";
21. // 替换为Client ID对应Client Secret
22. String clientSecret = "

    <Client Secret>

    ";
23. JSONObject result = getQuickLoginMobile(url, authorizationCode, clientId, clientSecret);
24. //解析获取openId
25. String openId = result.getString("openId");
26. log.info("openId: {}", openId);
27. //解析获取unionId
28. String unionId = result.getString("unionId");
29. log.info("unionId: {}", unionId);
30. //解析获取phoneNumber
31. String phoneNumber = result.getString("phoneNumber");
32. log.info("phoneNumber: {}", phoneNumber);
33. //解析获取phoneNumberValid
34. Integer phoneNumberValid = result.getInteger("phoneNumberValid");
35. log.info("phoneNumberValid: {}", phoneNumberValid);
36. //解析获取purePhoneNumber
37. String purePhoneNumber = result.getString("purePhoneNumber");
38. log.info("purePhoneNumber: {}", purePhoneNumber);
39. //解析获取phoneCountryCode
40. String phoneCountryCode = result.getString("phoneCountryCode");
41. log.info("phoneCountryCode: {}", phoneCountryCode);
42. }

44. private static JSONObject getQuickLoginMobile(
45. String url, String authorizationCode, String clientId, String clientSecret) throws IOException {
46. HttpPost httpPost = new HttpPost(url);
47. Map<String, Object> reqBody = new HashMap<>();
48. reqBody.put("code", authorizationCode);
49. reqBody.put("clientId", clientId);
50. reqBody.put("clientSecret", clientSecret);
51. httpPost.setEntity(CallUtils.wrapJsonEntity(reqBody));
52. // 如需要自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
53. return CallUtils.toJsonObject(CallUtils.remoteCallAccountApi(httpPost));
54. }

56. }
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
| 503 | 系统流控。  触发系统流控，请稍后重试。 |
| 504 | 请求连接超时，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

| 错误码 | 描述 | 解决方法 |
| --- | --- | --- |
| 60010002 | 参数不合法。 | 请按照错误描述及接口[Request Body](account-api-get-user-info-quicklogin-by-code.md#section118656231362)参数说明检查入参。 |
| 60010012 | code参数不正确。 | code参数传值不正确，可能原因：伪造的无效code或code被篡改。 |
| 60010013 | clientSecret参数不正确。 | clientSecret参数传值不正确，参数取值详见[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)中的**OAuth 2.0客户端ID(凭据)-Client Secret**参数。 |
| 60180003 | code中的client_id和入参不一致。 | code参数获取时的clientId与当前接口参数clientId不一致导致，请检查入参client_id是否与[配置Client ID](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-client-id)中的值一致。 |
| 60180004 | code过期，code只有5分钟有效期。 | 需要重新获取code。 |
| 60180005 | code已经被使用过。 | code只能用一次，请重新获取code再重试。 |
| 60180006 | code授权被取消。 | 用户取消授权，导致code失效，请重新获取code再重试。 |
| 60180007 | code未授权quickLoginMobilePhone的scope。 | code未授权quickLoginMobilePhone的scope，可能原因如下：   - 应用使用华为账号一键登录功能之前，需要完成华为账号一键登录权限申请，详见[申请账号权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-config-permissions)。 - 检查code参数是否为点击华为账户一键登录按钮获取的code。 |
| 60180008 | 用户无手机号。 | 用户华为账号未绑定手机号，该异常场景应用需要展示其他登录方式。 |
| 60180009 | 手机号信息获取受限。 | - 华为账号一键登录服务仅对中国境内（不包含中国香港、中国澳门、中国台湾）用户提供。 - 且应用服务端获取华为账号绑定号码时，该服务器必须部署在中国境内（不包含中国香港、中国澳门、中国台湾）。 |
| 60010001 | 系统内部错误。 | 请稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
