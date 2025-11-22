---
title: 获取华为账号用户信息-获取手机号-获取用户信息-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-user-info-get-phone
generated: '2025-10-18 16:47:16'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

[获取手机号](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-guide-atomic-get-phone)场景，应用服务端向华为账号服务器调用该接口获取UnionID，OpenID，用户授权开放的手机号码及其相关信息。

## 场景描述

应用已经通过授权码（Authorization Code）获取到Access Token后，获取UnionID，OpenID，用户授权开放的手机号码及其相关信息。一般用于元服务和游戏应用。

## 使用约束

- 需确保调用端网络正常。
- 应用获取手机号之前，需要完成phone（获取您的手机号）的scope权限申请，在获取Authorization Code时携带phone（获取您的手机号）scope，详见[业务流程](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-guide-atomic-get-phonenumber#section168761120115)。

说明

应用未申请phone（获取您的手机号）的scope权限，或获取Authorization Code时不携带phone（获取您的手机号）scope，调用成功后响应中将不包含手机号。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://account.cloud.huawei.com/rest.php?nsp_svc=GOpen.User.getInfo |
| **数据格式** | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-user-info-get-phone.md#section1888515151299)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| access_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Access Token。获取凭证时Authorization Code需包含phone scope的授权。 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /rest.php?nsp_svc=GOpen.User.getInfo HTTP/1.1
2. Host: account.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. access_token=

   <access_token>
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
| openID | 是 | String | 用户OpenID。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| unionID | 是 | String | 用户UnionID。具体格式要求请参考[OpenID和UnionID的格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-faq-9)。 |
| mobileNumber | 否 | String | 用户选择授权给应用的手机号（华为账号绑定号码或用户选择的其他手机号），详见[获取手机号](https://developer.huawei.com/consumer/cn/doc/atomic-guides/account-guide-atomic-get-phone)。  以下场景mobileNumber不返回:   - 用户未绑定手机号。 - 用户授权提供的手机号与华为账号的关联已被删除。 - 应用未申请phone的scope权限。 - 获取Authorization Code时不携带phone scope。 |
| purePhoneNumber | 否 | String | 不带国家码的手机号，此处为loginMobileNumber去除国际冠码与国际电话区号的形式。  当不返回 mobileNumber 时，也不进行返回。 |
| phoneCountryCode | 否 | String | purePhoneNumber的国际冠码(00)+国际电话区号。  当不返回 mobileNumber 时，也不进行返回。 |

说明

如字段无特殊说明，华为账号服务器返回的手机号码格式如下：

- 当账号注册地为中国境内（不包含中国香港、中国澳门、中国台湾）且绑定手机号为中国境内（不包含中国香港、中国澳门、中国台湾）手机号码时，省略国际冠码与国际电话区号，直接返回手机号码，如: 11136000008。
- 其它情况则遵循格式：国际冠码(统一使用00) + 国际电话区号 + 手机号码，如：0085261234567 (中国香港)、 0079871234560 (俄罗斯)。

调用失败时，响应消息返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | String | 错误描述信息，错误码在HTTP响应头中的NSP_STATUS字段返回，详见本章节[错误码](account-api-get-user-info-get-phone.md#section15782984912)。 |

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
7. // 用户授权开放的手机号码(返回数据实际为明文)
8. "mobileNumber": "191******08",
9. // mobileNumber不带国际冠码与国际电话区号的形式(返回数据实际为明文)
10. "purePhoneNumber": "191******08",
11. "phoneCountryCode": "0086"
12. }
```

### 请求失败时

收起

自动换行

深色代码主题

复制

```json
1. HTTP/1.1 200 OK
2. Content-Type: application/json;charset=UTF-8
3. NSP_STATUS: 6

5. {
6. "error": "session timeout"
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
3. import org.apache.http.NameValuePair;
4. import org.apache.http.client.entity.UrlEncodedFormEntity;
5. import org.apache.http.client.methods.HttpPost;
6. import org.apache.http.message.BasicNameValuePair;
7. import org.huawei.uniaccount.util.CallUtils;
8. import java.io.IOException;
9. import java.util.ArrayList;
10. import java.util.List;

12. /**
13. * 获取华为账号用户信息-获取手机号
14. */
15. @Slf4j
16. public class GetUserMobileDemo {
17. public static void main(String[] args) throws IOException {
18. // 获取用户信息接口URL
19. String url = "https://account.cloud.huawei.com/rest.php?nsp_svc=GOpen.User.getInfo";
20. // 替换为您实际的获取到的用户级凭证Access Token
21. String accessToken = "

    <Access Token>

    ";
22. JSONObject result = getInfo(url, accessToken);
23. // 解析获取openID
24. String openID = result.getString("openID");
25. log.info("openID: {}", openID);
26. // 解析获取unionID
27. String unionID = result.getString("unionID");
28. log.info("unionID: {}", unionID);
29. // 解析获取mobileNumber
30. String mobileNumber = result.getString("mobileNumber");
31. log.info("mobileNumber: {}", mobileNumber);
32. // 解析获取purePhoneNumber
33. String purePhoneNumber = result.getString("purePhoneNumber");
34. log.info("purePhoneNumber: {}", purePhoneNumber);
35. // 解析获取phoneCountryCode
36. String phoneCountryCode = result.getString("phoneCountryCode");
37. log.info("phoneCountryCode: {}", phoneCountryCode);
38. }

40. private static JSONObject getInfo(String url, String accessToken) throws IOException {
41. HttpPost httpPost = new HttpPost(url);
42. List<NameValuePair> request = new ArrayList<>();
43. request.add(new BasicNameValuePair("access_token", accessToken));
44. httpPost.setEntity(new UrlEncodedFormEntity(request));
45. // 使用默认异常处理逻辑，自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
46. return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
47. }
48. }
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
| 504 | 请求连接超时，常见于网络状况不稳定。  建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 590 | 服务内部错误。  请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

说明

Response Header中的NSP_STATUS字段，在处理成功时不会返回。

| NSP_STATUS | 描述 | 解决方法 |
| --- | --- | --- |
| 6 | access_token无效或已过期。 | 可能原因：   - access_token已过期，请重新获取。 - 请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body参数进行URLEncode处理，可参考[示例代码](account-api-get-user-info-get-phone.md#section1888515151299)组装参数。 |
| 105 | 参数错误 | 参考API文档的说明，调整参数传值。 |
| 403 | 访问无权限。 | 请前往开发者联盟为应用申请开放权限，详见[申请账号权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-config-permissions)。 |
| 500 | 接口内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 触发系统流控。 | 请稍后重试。 |
| 70001402 | 系统鉴权错误。 | 鉴权系统异常，若重试无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70020002 | 内部网络错误。 | 内部网络错误，若重试无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70001401 | 系统内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

## Postman调试

您可以使用[Postman在线调试](https://www.postman.com/trl2dtse/workspace/hms-core/request/12678619-eaeee13e-9ea1-4f05-9ecc-baefadd2ff75)此接口。
