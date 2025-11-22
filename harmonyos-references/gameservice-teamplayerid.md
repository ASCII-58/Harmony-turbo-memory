---
title: 批量转换teamPlayerId-REST API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-teamplayerid
generated: '2025-10-18 17:39:44'
---

## 功能介绍

华为开发者联盟上的游戏从一个账号转移到另一个账号进行维护，该游戏资产归属于转入方。

转出方/转入方可以调用此接口，向华为服务器批量提交转让前游戏关联的玩家标识teamPlayerId等信息，批量获取游戏转让后对应的teamPlayerId等信息。

## 接口约束

- 调用此接口前，请确保转出方/转入方已完成[游戏转移](https://developer.huawei.com/consumer/cn/doc/app/game-center-transferring-0000001194325290)，否则均将无权转换teamPlayerId。
- 单次接口请求最多可以获取1000条teamPlayerId数据。
- 请勿频繁调用此接口，调用的时间间隔请控制在3秒以上。

## 接口原型

|  |  |
| --- | --- |
| 承载协议 | HTTPS POST |
| 接口方向 | 开发者服务器 -> 华为服务器 |
| 接口URL | 中国站点：https://connect-api.cloud.huawei.com/api/jas/open/players/player-accounts/team-player/convert  注意  调用[获取Token](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-obtain_token-0000001158365043)接口时使用的域名需与本接口域名保持一致，例如本接口使用“connect-api.cloud.huawei.com”，则调用[获取Token](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-obtain_token-0000001158365043)接口需使用“https://connect-api.cloud.huawei.com/api/jas/open/players/player-accounts/team-player/convert”。 |
| 数据格式 | 请求：Content-Type: application/json  响应：Content-Type: application/json |

## 请求参数

### Header

| 参数名称 | 必选(M)/可选(O) | 类型 | 参数说明 |
| --- | --- | --- | --- |
| client_id | M | String | 用于鉴权的客户端ID，获取方法参考[创建API客户端](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agcapi-getstarted-0000001111845114#section103mcpsimp)。 |
| Authorization | M | String | 认证信息，格式为“Authorization: Bearer ${access_token}”。access_token为[获取Token](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-References/agcapi-obtain_token-0000001158365043)中获取的access_token。 |
| appId | M | String | 游戏APP ID，获取方法参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。 |

### Body

请求Body中使用JSON格式携带更相关信息，参数如下表所示。

| 参数名称 | 必选(M)/可选(O) | 类型 | 参数说明 |
| --- | --- | --- | --- |
| srcCpId | M | Long | 游戏转出方的开发者Developer ID，获取方法参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。 |
| dstCpId | M | Long | 游戏转入方的开发者Developer ID，获取方法参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。 |
| teamPlayerIds | M | List<String> | 转让前，游戏的玩家标识teamPlayerId列表，列表数量至少1条，至多不超过1000条。  说明  建议开发者做好去重工作，确保teamPlayerId列表不要有重复的信息。 |

## 请求示例

收起

自动换行

深色代码主题

复制

```cangjie
1. POST  HTTP/1.1
2. Host: connect-api.cloud.huawei.com
3. Content-Type: application/json
4. client_id: 41******7168
5. appId: "*****"
6. Authorization: Bearer ******
7. {
8. "srcCpId": 4130****71055,
9. "dstCpId": 4008****74585,
10. "teamPlayerIds":[
11. "**********",
12. "**********",
13. "**********"
14. ]
15. }
```

## 响应参数

| 参数名称 | 必选(M)/可选(O) | 类型 | 参数说明 |
| --- | --- | --- | --- |
| ret | M | [JosRet](gameservice-teamplayerid.md#zh-cn_topic_0000002273612857_zh-cn_topic_0000002195007290_li266952144619) | 包含返回码及描述信息的JSON字符串，格式为{"code":*retcode*, "msg": "*description*"}，retcode为返回码，description为返回码描述信息。 |
| data | M | List<[ConvertTeamPlayerIdItem](gameservice-teamplayerid.md#zh-cn_topic_0000002273612857_zh-cn_topic_0000002195007290_li14201142814463)> | 单次接口请求任务的查询结果。 |

- JosRet

  | 参数名称 | 必选(M)/可选(O) | 类型 | 参数说明 |
  | --- | --- | --- | --- |
  | code | M | int | 单次接口请求任务的结果返回码：  - 0：请求成功。 - -1：请求失败。 - 3002：鉴权错误。 |
  | msg | O | String | 失败时的描述信息。 |
- ConvertTeamPlayerIdItem

  | 参数名称 | 必选(M)/可选(O) | 类型 | 参数说明 |
  | --- | --- | --- | --- |
  | srcCpId | M | Long | 游戏转出方的开发者Developer ID。 |
  | srcTeamPlayerId | M | String | 转让前，游戏的玩家标识teamPlayerId。 |
  | dstCpId | M | Long | 游戏转入方的开发者Developer ID。 |
  | dstTeamPlayerId | M | String | 转让后，游戏的玩家标识teamPlayerId。 |
  | errCode | M | int | 查询单个teamplayerId的结果返回码：  - 0：成功。 - -1：失败。 |

## 响应示例

收起

自动换行

深色代码主题

复制

```cangjie
1. {
2. "ret": {
3. "code": 0,
4. "msg": "string"
5. },
6. "data": [
7. {
8. "srcCpId": 4330****71055,
9. "srcTeamPlayerId": "******",
10. "dstCpId": 4130****71055,
11. "dstTeamPlayerId": "*****",
12. "errCode": 0
13. }
14. ]
15. }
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
1. /**
2. * 批量转换teamPlayerId
3. *
4. * @param domain 请根据您的服务器部署地就近选择对应站点的URL，与获取token时使用的domain保持一致
5. * @param client_id 用于鉴权的客户端ID
6. * @param token post认证请求的token
7. * @param teamPlayerIds 需要查询的teamPlayerId列表
8. * @param appId 游戏appId
9. */
10. private static void batchGetOpenIds(String domain, String client_id, String token, List<String> teamPlayerIds, String appId) {
11. try {
12. // 接口URL，domain请根据您的服务器部署地就近选择对应站点的URL且与获取token时使用的domain保持一致
13. HttpPost post = new HttpPost(domain + "/api/jas/open/players/player-accounts/team-player/convert");
14. // 构造消息头
15. post.setHeader("Authorization", "Bearer " + token);
16. post.setHeader("client_id", client_id);
17. post.setHeader("appId", appId);
18. // 构造消息实体
19. JSONObject keyString = new JSONObject();
20. keyString.put("srcCpId", srcCpId);
21. keyString.put("dstCpId", dstCpId);
22. keyString.put("teamPlayerId", teamPlayerIds); // 原主体的teamPlayerId
23. StringEntity entity = new StringEntity(keyString.toString(), Charset.forName("UTF-8"));
24. entity.setContentEncoding("UTF-8");
25. // 发送Json格式的数据请求
26. entity.setContentType("application/json");
27. post.setEntity(entity);
28. CloseableHttpClient httpClient = HttpClients.createDefault();
29. HttpResponse response = httpClient.execute(post);
30. int statusCode = response.getStatusLine().getStatusCode();
31. if (statusCode == HttpStatus.SC_OK) {
32. BufferedReader br =
33. new BufferedReader(new InputStreamReader(response.getEntity().getContent(), Consts.UTF_8));
34. String result = br.readLine();
35. System.out.println(result);
36. JSONObject object = JSON.parseObject(result);
37. }
38. post.releaseConnection();
39. httpClient.close();
40. } catch (Exception e) {
41. System.out.println(e.getMessage());
42. }
43. }
```

收起

自动换行

深色代码主题

复制

```csharp
1. /**
2. * 批量转换teamPlayerId
3. *
4. * @param domain 请根据您的服务器部署地就近选择对应站点的URL，与获取token时使用的domain保持一致
5. * @param clientId 用于鉴权的客户端ID
6. * @param token post认证请求的token
7. * @param teamPlayerIds 转让前游戏的玩家标识teamPlayerId列表
8. * @param appId 游戏appId
9. * @Param srcCpId 游戏转出方的开发者Developer ID
10. * @Param dstCpId 游戏转入方的开发者Developer ID
11. */
12. static void convertTeamPlayerId(string domain, string clientId, string token, List<string> teamPlayerIds, string appId, long srcCpId, long dstCpId)
13. {
14. try
15. {
16. // 接口URL，domain请根据您的服务器部署地就近选择对应站点的URL且与获取token时使用的domain保持一致
17. var requestUrl = domain + "/api/jas/open/players/player-accounts/team-player/convert";
18. HttpWebRequest request = WebRequest.Create(requestUrl) as HttpWebRequest;
19. request.Method = "post";
20. request.ContentType = "application/json";
21. request.Headers.Add("client_id", clientId);
22. request.Headers.Add("Authorization", "Bearer " + token);
23. request.Headers.Add("appId", appId);
24. Dictionary<string, object> dic = new Dictionary<string, object>
25. {
26. {"srcCpId", srcCpId},
27. {"dstCpId", dstCpId},
28. {"teamPlayerIds", teamPlayerIds}
29. };
30. string sendData = JsonConvert.SerializeObject(dic, Formatting.Indented);
31. Console.WriteLine(sendData);
32. byte[] byteData = Encoding.GetEncoding("utf-8").GetBytes(sendData);
33. request.ContentLength = byteData.Length;
34. Stream postStream = request.GetRequestStream();
35. postStream.Write(byteData, 0, byteData.Length);
36. postStream.Close();
37. WebResponse response = request.GetResponse();
38. StreamReader reader = new StreamReader(response.GetResponseStream(), Encoding.UTF8);
39. string strJson = reader.ReadToEnd();
40. Console.WriteLine(strJson);
41. reader.Close();
42. response.Close();
43. }
44. catch (Exception e)
45. {
46. Console.WriteLine(e.ToString());
47. }
48. }
```

收起

自动换行

深色代码主题

复制

```php
1. /**
2. * 批量转换teamPlayerId
3. *
4. * @param string $domain 请根据您的服务器部署地就近选择对应站点的URL，与获取token时使用的domain保持一致
5. * @param string $client_id 用于鉴权的客户端ID
6. * @param string $token post认证请求的token
7. * @param array $teamPlayerIds 转让前游戏的玩家标识teamPlayerId列表
8. * @param string $appId 游戏appid
9. * @Param long $srcCpId 游戏转出方的开发者Developer ID
10. * @Param long $dstCpId 游戏转入方的开发者Developer ID
11. * @throws Exception
12. */
13. public function batch_convert_teamPlayerIds(string $domain, string $client_id, string $token, array $teamPlayerIds, string $appId, long $srcCpId, long $dstCpId)
14. {
15. $curl = curl_init();
16. $data = array("teamPlayerIds" => $teamPlayerIds, "srcCpId" => $srcCpId, "dstCpId" => $dstCpId);
17. curl_setopt_array($curl, array(
18. CURLOPT_URL => $domain . '/api/jas/open/players/player-accounts/team-player/convert',
19. CURLOPT_RETURNTRANSFER => true,
20. CURLOPT_ENCODING => '',
21. CURLOPT_MAXREDIRS => 10,
22. CURLOPT_TIMEOUT => 0,
23. CURLOPT_FOLLOWLOCATION => true,
24. CURLOPT_SSL_VERIFYHOST => false,
25. CURLOPT_SSL_VERIFYPEER => false,
26. CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
27. CURLOPT_CUSTOMREQUEST => 'POST',
28. CURLOPT_POSTFIELDS => json_encode($data),
29. CURLOPT_HTTPHEADER => array(
30. 'client_id: ' . $client_id,
31. 'Authorization: Bearer ' . $token,
32. 'Content-Type: application/json',
33. 'appId: ' . $appId
34. ),
35. ));
36. $response = curl_exec($curl);
37. if (curl_error($curl)) {
38. throw new Exception(curl_error($curl));
39. }
40. curl_close($curl);
41. $result = json_decode($response, true);
42. var_dump($result);
43. }
```

收起

自动换行

深色代码主题

复制

```python
1. from getToken import *
2. class BatchConvertTeamPlayerIdsSolution:
3. @staticmethod
4. def batch_convert_team_player_ids(domain, client_id, access_token, team_player_id, app_id, src_cp_id, dst_cp_id):
5. url = domain + '/api/jas/open/players/player-accounts/team-player/convert'
6. data = {"teamPlayerIds": team_player_id, "srcCpId": src_cp_id， "dstCpId": dst_cp_id}
7. payload = json.dumps(data)
8. headers = {
9. 'client_id': client_id,
10. 'Authorization': 'Bearer ' + access_token,
11. 'Content-Type': 'application/json',
12. 'appId': app_id
13. }
14. response = requests.request("POST", url, headers=headers, data=payload)
15. print(response.text)
16. if __name__ == "__main__":
17. # 请根据您的服务器部署地就近选择对应站点的URL，这里以中国站点域名为例
18. input_domain = 'https://connect-api.cloud.huawei.com'
19. # 客户端ID
20. input_client_id = 'xxxxxxx'
21. # 客户端密钥
22. input_client_secret = 'xxxxxxxx'
23. # 获取token
24. token_function = GetToken()
25. input_access_token = token_function.get_token(input_domain, input_client_id, input_client_secret)
26. # 游戏appId
27. input_app_id = 'xxxxx'
28. # 需要转换的teamplayerIds列表，单次最大不要超过1000个，这里以2个为例
29. input_player_Ids = ['xxxxxxx', 'xxxxxx']
30. # 游戏转出方的开发者Developer ID
31. input_src_cp_id = 111111
32. # 游戏转入方的开发者Developer ID
33. input_dst_cp_id = 222222
34. batch_function = BatchGetOpenIdsSolution()
35. batch_function.batch_convert_team_player_ids(input_domain, input_client_id, input_access_token, input_player_Ids, input_app_id, input_src_cp_id, input_dst_cp_id)
```
