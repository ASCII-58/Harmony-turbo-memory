---
title: 获取华为账号用户信息-获取头像昵称-获取用户信息-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-user-info-get-nickname-and-avatar
generated: '2025-10-18 16:46:44'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

## 功能介绍

[获取头像昵称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-get-avatar-nickname)场景，应用服务端向华为账号服务器调用该接口获取头像昵称及其相关信息和UnionID/OpenID。

## 场景描述

应用已经通过授权码（Authorization Code）获取到Access Token后，获取头像昵称及其相关信息和UnionID/OpenID。

## 使用约束

- 需确保调用端网络正常。
- 应用获取华为账号头像昵称之前需要在获取Authorization Code时携带profile（展示名称和头像）scope，详见[业务流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-get-avatar-nickname#section11804191416341)。

说明

获取Authorization Code时不携带profile（展示名称和头像）scope，调用成功后响应中将不包含展示名称和头像。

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
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-user-info-get-nickname-and-avatar.md#section1888515151299)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| access_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Access Token。获取凭证时Authorization Code需包含profile scope的授权。 |
| getNickName | 否 | int | 控制昵称、匿名化账号的返回顺序。   - 0：返回匿名化账号，没有匿名化账号时返回昵称（默认）； - 1：返回昵称，没有昵称时返回匿名化账号。 |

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
| displayName | 是 | String | 用户昵称，该字段返回场景详见[获取头像昵称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-get-avatar-nickname)。   - getNickName为0或不传时，返回匿名化账号，没有匿名化账号时返回昵称。 - getNickName为1时，返回昵称，没有昵称时返回匿名化账号。 |
| displayNameFlag | 是 | int | 返回的昵称类型 。   - 0：昵称。 - 1：匿名账号。 |
| headPictureURL | 否 | String | 用户头像，该字段返回场景详见[获取头像昵称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-get-avatar-nickname)。用户未设置头像时不返回。 |

调用失败时，响应消息返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | String | 错误描述信息，错误码在HTTP响应头中的NSP_STATUS字段返回，详见本章节[错误码](account-api-get-user-info-get-nickname-and-avatar.md#section15782984912)。 |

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
5. "displayName": "182******74",
6. "displayNameFlag": 1,
7. "openID": "MDFAMTAxMDA1MTg1QGFlMzM0OWIyOGY0*****MDRiaNTI5ODAxYTA3MDh*****A4ZTZmNTA2ZTE4ZT*****lmNGVmN2E1ZjY1OTg4NWRiaN2QxMzQy*****TU0YWQ3",
8. "unionID": "MDF9pBd6xxxxA8iaG4ZNPTw*****3fyXzG9WgUcmY8XibBvQ",
9. "headPictureURL": "https://upfile-*****.jpg"
10. }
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
11. import java.util.Objects;

13. /**
14. * 获取华为账号用户信息-获取头像昵称
15. */
16. @Slf4j
17. public class GetUserAvatarAndNickNameDemo {
18. public static void main(String[] args) throws IOException {
19. // 获取用户信息接口URL
20. String url = "https://account.cloud.huawei.com/rest.php?nsp_svc=GOpen.User.getInfo";
21. // 替换为您实际的获取到的用户级凭证Access Token
22. String accessToken = "

    <Access Token>

    ";
23. JSONObject result = getUserAvatarAndNickName(url, accessToken, 1);
24. // 解析获取openID
25. String openID = result.getString("openID");
26. log.info("openID: {}", openID);
27. // 解析获取unionID
28. String unionID = result.getString("unionID");
29. log.info("unionID: {}", unionID);
30. // 解析获取displayName
31. String displayName = result.getString("displayName");
32. log.info("displayName: {}", displayName);
33. // 解析获取displayNameFlag
34. String displayNameFlag = result.getString("displayNameFlag");
35. log.info("displayNameFlag: {}", displayNameFlag);
36. // 解析获取headPictureURL
37. String headPictureURL = result.getString("headPictureURL");
38. log.info("headPictureURL: {}", headPictureURL);
39. }

41. private static JSONObject getUserAvatarAndNickName(String url, String access_token, Integer getNickName) throws IOException {
42. HttpPost httpPost = new HttpPost(url);
43. List<NameValuePair> request = new ArrayList<>();
44. request.add(new BasicNameValuePair("access_token", access_token));
45. request.add(new BasicNameValuePair("getNickName", Objects.isNull(getNickName) ? null : String.valueOf(getNickName)));
46. httpPost.setEntity(new UrlEncodedFormEntity(request));
47. // 使用默认异常处理逻辑，自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
48. return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
49. }
50. }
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
| 6 | access_token无效或已过期。 | 可能原因：   - access_token已过期，请重新获取。 - 请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body参数进行URLEncode处理，可参考[示例代码](account-api-get-user-info-get-nickname-and-avatar.md#section1888515151299)组装参数。 |
| 105 | 参数错误 | 参考API文档的说明，调整参数传值。 |
| 403 | 访问无权限。 | 请前往开发者联盟为应用申请开放权限，详见[申请账号权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-config-permissions)。 |
| 500 | 接口内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 触发系统流控。 | 请稍后重试。 |
| 70001201 | 参数不合法 | 参考API文档的说明，调整参数传值。 |
| 70001402 | 系统鉴权错误。 | 鉴权系统异常，若重试无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70020002 | 内部网络错误。 | 内部网络错误，若重试无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70001401 | 系统内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |

## Postman调试

您可以使用[Postman在线调试](https://www.postman.com/trl2dtse/hms-core/request/1j35qbx/obtaining-user-information)此接口。
