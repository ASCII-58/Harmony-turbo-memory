---
title: 实名信息校验-实名认证-REST API-Account Kit（华为账号服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/account-api-verify-realname
generated: '2025-10-18 16:49:58'
---

注意

为了更安全的网络访问，请务必升级到TLS1.2版本。若使用协议是TLS1.0、TLS1.1或规定外的加密套件，可能无法正常访问华为账号服务。

关于TLS1.2协议及加密套件的信息，可以点击这里进行详细了解：[TLS协议及加密套件](account-api-common.md#section1329115361128)。

说明

该接口目前暂停开放。

## 功能介绍

应用服务端向华为账号服务器调用该接口用于校验实名信息和华为账号实名信息是否一致。

## 场景描述

应用已经通过授权码（Authorization Code）获取到Access Token，并且已申请账号开放信息对应权限后，将用户填写的实名信息与华为账号实名信息进行校验，并获取用户实名信息校验结果。

## 使用约束

该接口目前暂停开放。

## 接口原型

|  |  |
| --- | --- |
| **承载协议** | HTTPS POST |
| **接口方向** | 开发者服务器->华为账号服务器 |
| **接口URL** | https://openrealname.cloud.huawei.com/rest.php?nsp_svc=OpenRealName.User.verifyRealName |
| **数据格式** | 请求消息：Content-Type: application/x-www-form-urlencoded  响应消息：Content-Type: application/json;charset=UTF-8 |

## 请求参数

### Request Header

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| Content-Type | 是 | String | 取值为：application/x-www-form-urlencoded。  说明  Request Body传参，请务必遵循此请求头格式，否则可能导致请求失败，具体传参方式可参考[示例代码](account-api-verify-realname.md#section1888515151299)。 |

### Request Body

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| access_token | 是 | String | 通过[获取用户级凭证](account-api-obtain-user-token.md)获取的Access Token。  说明  本场景下Access Token只能使用一次，再次使用会报“access forbidden”错误。 |
| sceneID | 是 | int | 调用场景   - 0：使用华为账号实名信息验证姓名、证件类型、证件号场景 - 1：使用华为账号实名信息验证姓名、证件类型、证件号、人脸场景 - 2：使用华为账号实名信息验证人脸场景 |
| idType | 是 | int | ID类型枚举对象   - 1：UserID类型 - 2：OpenID类型 - 3：UnionID类型 |
| idValue | 是 | String | ID实际值，值类型通过idType属性定义，如传用户的UnionID、OpenID值。 |
| ctfType | 否 | Int | 证件类型   - 1：身份证（sceneID调用场景为0或1时需传） |
| realName | 否 | String | 待校验实名信息中的姓名，需使用SHA-512算法进行HASH后传入（sceneID调用场景为0或1时需传） |
| ctfCode | 否 | String | 待校验实名信息中的身份证号（若尾号为x，需统一转成大写X后校验），需使用SHA-512算法进行HASH后传入（sceneID调用场景为0或1时需传） |
| supportAlg | 是 | String | 指定返回的verifyToken的签名算法类型。   - RS256 - PS256 - ES256 |

## 请求示例

请通过POST方式调用，示例如下：

收起

自动换行

深色代码主题

复制

```cangjie
1. POST /rest.php?nsp_svc=OpenRealName.User.verifyRealName HTTP/1.1
2. Host: openrealname.cloud.huawei.com
3. Content-Type: application/x-www-form-urlencoded

5. access_token=

   <access_token>

   &sceneID=1&ctfType=1&realName=

   <realName>

   &ctfCode=

   <ctfCode>

   &idType=2&idValue=

   <idValue>

   &supportAlg=RS256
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
| state | 是 | int | 实名状态   - 0：未认证 - 1：已认证 - 2： 认证中 |
| realNameLevel | 否 | String | 实名认证等级   - 20：验证填写的姓名证件号实名 - 30：验证证件照片实名 - 35：验证过银行卡实名 - 40：验证人脸实名 |
| verifyResult | 否 | String | 实名一致性校验结果   - 0：校验一致 - 1：姓名不匹配 - 2：姓名与证件号码不匹配 |
| verifyToken | 否 | String | 验证通过后返回的Token，JWT格式的数据 |

调用失败时，响应消息体返回如下：

| 参数 | 参数类型 | 描述 |
| --- | --- | --- |
| error | String | 错误描述信息，错误码在HTTP响应头中的NSP_STATUS字段返回，详见本章节[错误码](account-api-verify-realname.md#section15782984912)。 |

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
5. "state": 1,
6. "verifyResult": 0,
7. "realNameLevel": 20,
8. "verifyToken": "eyJraWQ****Aad-dw"
9. }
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
8. import javax.xml.bind.annotation.adapters.HexBinaryAdapter;
9. import java.io.IOException;
10. import java.nio.charset.StandardCharsets;
11. import java.security.MessageDigest;
12. import java.security.NoSuchAlgorithmException;
13. import java.util.ArrayList;
14. import java.util.List;
15. import java.util.Locale;

17. /**
18. * 实名信息校验
19. */
20. @Slf4j
21. public class VerifyRealNameDemo {
22. public static void main(String[] args) throws IOException {
23. // 实名信息校验的接口URL
24. String url = "https://openrealname.cloud.huawei.com/rest.php?nsp_svc=OpenRealName.User.verifyRealName";
25. // 替换为您获取的Access Token
26. String accessToken = "

    <Access Token>

    ";
27. // 替换为您需要校验的实名信息中的姓名
28. String realName = "

    <realName>

    ";
29. // 替换为您需要校验的实名信息中的身份证号
30. String ctfCode = "

    <ctfCode>

    ";
31. JSONObject result = verifyRealName(url, accessToken, realName, ctfCode);
32. // 解析获取state
33. Integer state = result.getInteger("state");
34. log.info("state: {}", state);
35. // 解析获取realNameLevel
36. String realNameLevel = result.getString("realNameLevel");
37. log.info("realNameLevel: {}", realNameLevel);
38. // 解析获取verifyResult
39. String verifyResult = result.getString("verifyResult");
40. log.info("verifyResult: {}", verifyResult);
41. // 解析获取verifyToken
42. String verifyToken = result.getString("verifyToken");
43. log.info("verifyToken: {}", verifyToken);
44. }

46. private static JSONObject verifyRealName (String url, String accessToken, String realName, String ctfCode) throws IOException {
47. HttpPost httpPost = new HttpPost(url);
48. List<NameValuePair> request = new ArrayList<>();
49. request.add(new BasicNameValuePair("access_token", accessToken));
50. // 请根据实际情况调整sceneID的值
51. request.add(new BasicNameValuePair("sceneID", "

    <sceneID>

    "));
52. // 请根据实际情况调整idType的值
53. request.add(new BasicNameValuePair("idType", "

    <idType>

    "));
54. // 请根据实际情况调整idValue的值
55. request.add(new BasicNameValuePair("idValue", "

    <idValue>

    "));
56. // 请根据实际情况调整ctfType的值
57. request.add(new BasicNameValuePair("ctfType", "

    <ctfType>

    "));
58. // 请根据实际情况调整realName的值
59. request.add(new BasicNameValuePair("realName", encryptBySHA512(<realName>)));
60. // 请根据实际情况调整ctfCode的值
61. request.add(new BasicNameValuePair("ctfCode", encryptBySHA512(ctfCode.toLowerCase(Locale.US))));
62. // 请根据实际情况调整supportAlg的值
63. request.add(new BasicNameValuePair("supportAlg", "PS256"));
64. httpPost.setEntity(new UrlEncodedFormEntity(request));
65. // 使用默认异常处理逻辑，自定义异常处理请使用api CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>)。
66. return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
67. }
68. private static String encryptBySHA512(String str) {
69. try {
70. MessageDigest md = MessageDigest.getInstance("SHA-512");
71. return new HexBinaryAdapter().marshal(md.digest(str.getBytes(StandardCharsets.UTF_8)))
72. .toLowerCase(Locale.US);
73. } catch (NoSuchAlgorithmException e) {
74. log.error("no such alg", e);
75. }
76. return null;
77. }
78. }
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
| 6 | access_token过期。 | 可能原因：   - access_token已过期，请重新获取。 - 请求头的Content-Type为application/x-www-form-urlencoded，但实际代码调用时，未对请求body参数进行URLEncode处理，可参考[示例代码](account-api-verify-realname.md#section1888515151299)组装参数。 |
| 105 | 请求url中nsp_svc参数错误。 | 请检查请求地址参数是否正确。 |
| 403 | 访问无权限。 | 请根据[使用约束](account-api-verify-realname.md#section74906714178)章节进行检查。 |
| 500 | 接口内部错误。 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 503 | 接口流控。 | 业务调用频率过高，请稍后重试。 |
| 70001201 | 请求参数错误。 | 请根据错误描述信息确定错误参数并修正后重试。 |
| 70001401 | 服务内部错误。 | 请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
| 70009019 | 实名信息不存在 | 根据返回的错误描述进行处理，若仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。 |
