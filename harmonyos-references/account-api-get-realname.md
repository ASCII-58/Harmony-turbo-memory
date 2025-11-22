---
title: 获取实名信息-实名认证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-get-realname
generated: '2025-10-18 16:49:25'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

说明

该接口目前暂停开放。

## 功能介绍

应用服务端向华为账号服务器调用该接口获取华为账号实名信息（姓名，身份证号）。

## 场景描述

应用已经通过授权码（Authorization Code）获取到Access Token，并且已申请账号开放信息对应权限后，应用需要获取账号姓名，身份证号等信息。

## 使用约束

该接口目前暂停开放。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://openrealname.cloud.huawei.com/rest.php?nsp_svc=OpenRealName.User.getDetailInfo |
| **数据格式** | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-get-realname.md#section1888515151299)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| access_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Access Token。 |
| queryRangeFlag | 是 | String | 实名信息查询范围标志：  固定传值："0001"。 |
| serviceAccountClientID | 是 | String | 服务账号应用ID：  到华为开发者联盟[API Console](https://developer.huawei.com/consumer/cn/console/overview)上，在“凭证”菜单中，选择创建服务账号密钥时会生成密钥文件，打开密钥文件中有sub_account 信息，该参数为密钥文件中的sub_account 的值。 |
| serviceAccountKeyID | 是 | String | 服务账号密钥ID：  打开创建服务账号密钥时生成的密钥文件，文件中有key_id信息，该参数为密钥文件中的key_id的值。 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /rest.php?nsp_svc=OpenRealName.User.getDetailInfo HTTP/1.1
2. Host: openrealname.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. access_token=

   <access_token>

   &queryRangeFlag=0001&serviceAccountClientID=

   <serviceAccountClientID>

   &serviceAccountKeyID=

   <serviceAccountKeyID>
```

## 响应参数

### Response Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/json;charset=UTF-8。 |

### Response Body

调用成功时，响应消息体返回如下：

| **参数** | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| encryptedInfo | 否 | String | 加密后的姓名和证件号码  请使用Base64.decodeBase64方法解码后，使用请求传入的serviceAccountKeyID对应的私钥解密，解密算法为RSA/ECB/OAEPWithSHA-256AndMGF1Padding，解密后可获得明文姓名和证件号码，Json格式，如{realName:xxx, ctfCode:xxx\*\*xxx}。 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | String | 错误描述信息，错误码在HTTP响应头中的NSP_STATUS字段返回，详见本章节[错误码](account-api-get-realname.md#section15782984912)。 |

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
5. "encryptedInfo": "Uqk1s2m2Go-wN0bZIvgDawGUXjQb5i73pyhwQp******************ytyISICH0zSKP87zrw"
6. }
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
5. "error": "session timeout"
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
13. * 获取实名信息
14. */
15. @Slf4j
16. public class GetDetailInfoDemo {
17. public static void main(String[] args) throws IOException {
18. // 获取实名信息的接口URL
19. String url = "https://openrealname.cloud.huawei.com/rest.php?nsp_svc=OpenRealName.User.getDetailInfo";
20. // 替换为您获取到的Access Token
21. String accessToken = "

    <Access Token>

    ";
22. JSONObject result = getDetailInfo(url, accessToken);
23. // 解析获取encryptedInfo
24. String encryptedInfo = result.getString("encryptedInfo");
25. log.info("encryptedInfo: {}", encryptedInfo);
26. }

28. private static JSONObject getDetailInfo(String url, String accessToken) throws IOException {
29. HttpPost httpPost = new HttpPost(url);
30. List<NameValuePair> request = new ArrayList<>();
31. request.add(new BasicNameValuePair("access_token", accessToken));
32. // 请根据实际情况调整serviceAccountClientID的值
33. request.add(new BasicNameValuePair("serviceAccountClientID", "

    <serviceAccountClientID>

    "));
34. // 请根据实际情况调整serviceAccountKeyID的值
35. request.add(new BasicNameValuePair("serviceAccountKeyID", "

    <serviceAccountKeyID>

    "));
36. // 请根据实际情况调整queryRangeFlag参数的值
37. request.add(new BasicNameValuePair("queryRangeFlag", "0001"));
38. httpPost.setEntity(new UrlEncodedFormEntity(request));
39. // 使用默认异常处理逻辑，自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
40. return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
41. }
42. }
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
| 6 | access_token过期。 | 可能原因：   - access_token已过期，请重新获取。 - 请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body参数进行URLEncode处理，可参考[示例代码](account-api-get-realname.md#section1888515151299)组装参数。 |
| 105 | 请求url中nsp_svc参数错误。 | 请检查请求地址参数是否正确。 |
| 403 | 访问无权限。 | 请根据[使用约束](account-api-get-realname.md#section74906714178)章节进行检查。 |
| 500 | 接口内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 接口流控。 | 业务调用频率过高，请稍后重试。 |
| 70001201 | 请求参数错误。 | 请根据错误描述信息确定错误参数并修正后重试。 |
| 70001401 | 服务内部错误。 | 建议稍后重试，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70009019 | 实名信息不存在 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
