---
title: 转换ID-REST API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-convertid
generated: '2025-10-18 17:39:12'
---

## 功能介绍

调用该接口，传入Access Token、appId、gamePlayerId到华为服务器上获取HarmonyOS系统下玩家的playerId、openId、unionId明细信息。

## 场景描述

通过Access Token、appId、gamePlayerId信息到华为服务器上查询HarmonyOS系统下玩家的playerId、openId、unionId明细信息。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器->华为游戏服务器 |
| 接口URL | https://jos-open-api.cloud.huawei.com/gameservice/api/gbClientApi  说明  请使用TLS 1.2协议或以上版本。 |
| 数据格式 | 请求：Content-Type: application/x-www-form-urlencoded（表单方式）  响应：Content-Type: application/json |

## 请求参数

| 参数 | 是否必选 | 类型 | 描述 |
| --- | --- | --- | --- |
| method | 是 | String | 固定传入“external.hms.gs.player.transfer.convertId”。 |
| accessToken | 是 | String | 游戏调用华为账号的[获取用户级凭证](account-api-obtain-user-token.md)接口获取到的Access Token。 |
| appId | 是 | String | HarmonyOS NEXT游戏的APP ID，获取方法请参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。 |
| gamePlayerId | 是 | String | HarmonyOS NEXT游戏的玩家标识，通过调用[unionLogin](gameservice-gameplayer.md#section157848375136)接口返回。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```java
1. POST /gameservice/api/gbClientApi HTTP/1.1
2. Content-Type: application/x-www-form-urlencoded
3. User-Agent: PostmanRuntime/7.24.0
4. Accept: */*
5. Host: jos-open-api.cloud.huawei.com
6. Accept-Encoding: gzip, deflate, br
7. Connection: keep-alive
8. Content-Length: 717
9. // 所有请求参数值均需要urlencode编码后再进行拼接
10. method=external.hms.gs.player.transfer.convertId&accessToken=******&appId=xxxxxxx&gamePlayerId=xxxxxxx
```

## 响应参数

| 参数 | 是否必选 | 类型 | 描述 |
| --- | --- | --- | --- |
| rtnCode | 是 | int | 服务端结果说明。   - 0：获取成功 - -1：获取失败 - 2：accessToken无效 - 3001：参数错误 - 3101：应用ID与鉴权应用不一致 |
| playerId | 是 | String | HarmonyOS系统下，华为游戏服务器给华为账号封装处理后的对外开放的游戏玩家标识。 |
| openId | 是 | String | HarmonyOS系统下，由华为账号和应用唯一标识组合加密起来的玩家标识。 |
| unionId | 否 | String | HarmonyOS系统下，由华为账号和开发者账号组合加密起来的玩家标识。 |
| errMsg | 否 | String | 异常场景下返回错误码的描述。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```java
1. HTTP/1.1 200 OK
2. Date: Tue, 19 May 2023 06:28:02 GMT
3. Content-Type: application/json; charset=utf-8
4. Transfer-Encoding: chunked
5. Connection: keep-alive
6. Content-Encoding: gzip
7. Server: elb
8. {
9. "playerId": "13423***9864303",
10. "openId": "43JIOdok743***980sd9453",
11. "unionId": "MDFiaNicx***JHIicHAlnRD",
12. "rtnCode": 0
13. }
```

## 调用示例

Java

C#

PHP

Python

收起

自动换行

深色代码主题

复制

```java
1. package okhttp.com.post;
2. import com.alibaba.fastjson.JSONObject;
3. import okhttp3.*;
4. import java.io.IOException;

6. public class ConvertIdTest {
7. private static Integer RETURN_CODE_SUCCEED = 0;

9. /**
10. * 接口本地调测时使用
11. */
12. public static void main(String[] args) {
13. String method = "external.hms.gs.player.transfer.convertId"; // 固定传入
14. String accessToken = "xxxxx"; // 请使用游戏客户端调用账号获取到的Access Token
15. String appId = "xxxx"; // HarmonyOS NEXT系统下游戏ID
16. String gamePlayerId = "xxxxx"; // 通过Access Token到华为服务器上获取到的玩家的gamePlayerId。
17. convertIdService(method, accessToken,appId, gamePlayerId);
18. }

20. private static void convertIdService(String method, String accessToken, String appId, String gamePlayerId) {
21. OkHttpClient client = new OkHttpClient().newBuilder().build();
22. RequestBody mFormBody = new FormBody.Builder().add("method", method)
23. .add("accessToken", accessToken)
24. .add("appId", appId)
25. .add("gamePlayerId", gamePlayerId)
26. .build();
27. Request request = new Request.Builder().url("https://jos-open-api.cloud.huawei.com/gameservice/api/gbClientApi")
28. .post(mFormBody)
29. .build();
30. try {
31. Response response = client.newCall(request).execute();
32. if (response.isSuccessful()) {
33. JSONObject object = JSONObject.parseObject(response.body().string());
34. if (RETURN_CODE_SUCCEED.equals(object.get("rtnCode"))) {
35. System.out.println("playerId: " + object.get("playerId"));
36. System.out.println("openId: " + object.get("openId"));
37. System.out.println("unionId: " + object.get("unionId"));
38. } else {
39. System.out.println("rtnCode: " + object.get("rtnCode"));
40. System.out.println("rtnMsg: " + object.get("errMsg"));
41. }
42. }
43. } catch (IOException e) {
44. e.printStackTrace();
45. }
46. }
47. }
```

收起

自动换行

深色代码主题

复制

```csharp
1. using System;
2. using System.IO;
3. using System.Net;
4. using System.Text;
5. using System.Web;
6. namespace cXdemo
7. {
8. class Program
9. {
10. static void Main(string[] args)
11. {
12. // 固定传入“external.hms.gs.player.transfer.convertId”
13. string method = "external.hms.gs.player.transfer.convertId";
14. // 取自当前玩家的Player对象中获取到的Access Token。
15. string accessToken = "xxxxx";
16. // HarmonyOS NEXT系统下游戏ID
17. string appId = "xxxx";
18. // 通过Access Token到华为服务器上获取到的玩家的gamePlayerId。
19. string gamePlayerId = "xxxxx";
20. // 请求接口
21. requestgameInfo(method, accessToken, appId, gamePlayerId);
22. }
23. static void requestgameInfo(string method, string accessToken, string appId, string gamePlayerId)
24. {
25. var requestUrl = "https://jos-open-api.cloud.huawei.com/gameservice/api/gbClientApi";
26. HttpWebRequest request = WebRequest.Create(requestUrl) as HttpWebRequest;
27. request.Method = "post";
28. request.ContentType = "application/x-www-form-urlencoded";
29. StringBuilder data = new StringBuilder();
30. data.Append("method=" + HttpUtility.UrlEncode(method));
31. data.Append("&accessToken=" + HttpUtility.UrlEncode(accessToken));
32. data.Append("&appId=" + HttpUtility.UrlEncode(appId));
33. data.Append("&gamePlayerId=" + HttpUtility.UrlEncode(gamePlayerId));
34. byte[] byteData = Encoding.UTF8.GetBytes(data.ToString());
35. request.ContentLength = byteData.Length;
36. Stream postStream = request.GetRequestStream();
37. postStream.Write(byteData, 0, byteData.Length);
38. postStream.Close();
39. WebResponse response = request.GetResponse();
40. StreamReader reader = new StreamReader(response.GetResponseStream(), Encoding.UTF8);
41. string strJson = reader.ReadToEnd();
42. Console.WriteLine(strJson);
43. reader.Close();
44. response.Close();
45. }
46. }
47. }
```

收起

自动换行

深色代码主题

复制

```php
1. class convert_id
2. {
3. /**
4. * 根据AccessToken获取玩家信息
5. *
6. * @param string $method 固定传入“external.hms.gs.player.transfer.convertId”
7. * @param string $accessToken 请使用客户端Player对象中的AccessToken
8. * @param string $appId HarmonyOS NEXT系统下游戏ID
9. * @param string $gamePlayerId 通过Access Token到华为服务器上获取到的玩家的gamePlayerId
10. */
11. public function call_https(string $method, string $accessToken, string $appId, string $gamePlayerId): void
12. {
13. $data = array("method" => $method, "accessToken" => $accessToken, "appId" => $appId, "gamePlayerId" => $gamePlayerId);
14. $curl = curl_init();
15. curl_setopt_array($curl, array(
16. CURLOPT_URL => 'https://jos-open-api.cloud.huawei.com/gameservice/api/gbClientApi',
17. CURLOPT_RETURNTRANSFER => true,
18. CURLOPT_ENCODING => '',
19. CURLOPT_MAXREDIRS => 10,
20. CURLOPT_TIMEOUT => 0,
21. CURLOPT_FOLLOWLOCATION => true,
22. CURLOPT_CUSTOMREQUEST => 'POST',
23. CURLOPT_SSL_VERIFYHOST => false,
24. CURLOPT_SSL_VERIFYPEER => false,
25. CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
26. CURLOPT_POSTFIELDS => http_build_query($data),
27. CURLOPT_HTTPHEADER => array(
28. 'Content-Type: application/x-www-form-urlencoded'
29. ),
30. ));
31. $response = curl_exec($curl);
32. if (curl_error($curl)) {
33. throw new Exception(curl_error($curl));
34. }
35. curl_close($curl);
36. $result = json_decode($response, true);
37. var_dump($result);
38. }
39. }
40. $convert_id = new convert_id();
41. $method = "external.hms.gs.player.transfer.convertId"; // 固定传入
42. $accessToken = "xxxxx"; // 请使用客户端Player对象中的AccessToken
43. $appId = "xxxxx"; // 游戏appId
44. $gamePlayerId = "xxxxx"; // 通过Access Token到华为服务器上获取到的玩家的gamePlayerId
45. $convert_id->call_https($method, $accessToken, $appId, $gamePlayerId);
```

收起

自动换行

深色代码主题

复制

```python
1. from typing import Any
2. import requests
3. import urllib.parse
4. class ConvertIdSolution:
5. def convert_id(self, method, accessToken, appId, gamePlayerId):
6. url = "https://jos-open-api.cloud.huawei.com/gameservice/api/gbClientApi"
7. params: dict[str, Any] = {
8. 'method': method,
9. 'accessToken': accessToken,
10. 'appId': appId,
11. 'gamePlayerId': gamePlayerId
12. }
13. encodedParams = urllib.parse.urlencode(params)
14. headers = {
15. 'Content-Type': 'application/x-www-form-urlencoded'
16. }
17. response = requests.post(url, headers=headers, data=encodedParams)
18. print(response.text)
19. if __name__ == "__main__":
20. # 固定传入“external.hms.gs.player.transfer.convertId”
21. input_method = 'external.hms.gs.player.transfer.convertId'
22. # 请使用客户端Player对象中的AccessToken
23. input_accessToken = 'xxx'
24. # HarmonyOS NEXT系统下游戏ID
25. input_appId = 'xxx'
26. # 通过Access Token到华为服务器上获取到的玩家的gamePlayerId
27. input_gamePlayerId = 'xxx'
28. function = ConvertIdSolution()
29. function.convert_id(input_method, input_accessToken, input_appId, input_gamePlayerId)
```
