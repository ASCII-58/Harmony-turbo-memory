---
title: BusinessRiskIntelligentDetection（业务风险检测）-ArkTS API-Device Security Kit（设备安全服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-brid-api
generated: '2025-10-18 11:10:19'
---

- 识别当前设备的涉诈行为风险。

**起始版本:** 5.0.0(12)

- 提供自动化点击、设备墙等作弊行为检测能力。

**起始版本:** 6.0.0(20)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { businessRiskIntelligentDetection }
from '@kit.DeviceSecurityKit';
```

## FraudDetectionRequest

支持设备PhoneTablet

涉诈剧本检测的请求参数。

**系统能力：**SystemCapability.Security.BusinessRiskIntelligentDetection

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| nonce | Uint8Array | 否 | 否 | 开发者应用传入的一个随机生成的nonce值，用于防重放攻击，在检测结果中会包含该值。nonce值必须为24至80字节之间。 |
| algorithm | [SigningAlgorithm](devicesecurity-brid-api.md#section10182122284411) | 否 | 否 | 数字签名算法。 |
| version | number | 否 | 是 | 检测结果消息格式的版本，默认值为1，可选1和2，取值为2时检测结果的Tag标签中带有时间属性和风险等级，其中时间属性表示该标签对应线索的最后一次发生时间，风险等级表示该标签对应的风险级别，取值为1时，检测结果Tag标签中不带时间属性和风险等级。  **起始版本：**5.1.0(18) |

## SimulatedClickDetectionRequest

支持设备PhoneTablet

模拟点击检测的请求参数。

**系统能力****：**SystemCapability.Security.BusinessRiskIntelligentDetection

**起始版本：**6.0.0(20)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| version | number | 否 | 是 | 检测结果消息格式的版本，默认值为1，当前只支持1。 |

## SigningAlgorithm

支持设备PhoneTablet

数字签名算法。

**系统能力：**SystemCapability.Security.BusinessRiskIntelligentDetection

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ES256 | 0 | SHA256withECDSA。 |

## detectFraudRisk

支持设备PhoneTablet

detectFraudRisk(params: [FraudDetectionRequest](devicesecurity-brid-api.md#section165215281222)): Promise<string>

获取本设备的涉诈行为风险。使用Promise异步回调。

**系统能力：**SystemCapability.Security.BusinessRiskIntelligentDetection

**起始版本：**5.0.0(12)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [FraudDetectionRequest](devicesecurity-brid-api.md#section165215281222) | 是 | 请求参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回涉诈风险检测结果，一个JSON Web Signature格式的字符串，使用Base64URL编码，如果发生异常或错误，则返回错误码。  JWS的Header字段如下：  收起  自动换行  深色代码主题  复制  ```json 1. { 2. "alg": "ES256", 3. "x5c": ["",""] 4. } ```   - "alg"：数字签名算法，ES256表示为SHA256withECDSA。 - "x5c"：华为签名服务器对JWS签名的证书链，x5c[0]为给JWS签名的证书，x5c[1]为华为设备CA。   JWS的Payload字段如下：  1.当请求参数FraudDetectionRequest中的version为1，Payload样例：  收起  自动换行  深色代码主题  复制  ```json 1. { 2. "timestampMs": 9xxxxxxxxx, 3. "nonce": "Rxxxxxxxxx", 4. "appId": "xxxxxxxxx", 5. "version": 1, 6. "riskScore": 90, 7. "tags": [ 8. "phishing", 9. "malware", 10. "interdiction", 11. "control" 12. ] 13. } ```  2. 当请求参数FraudDetectionRequest中的version为2，Payload样例：  收起  自动换行  深色代码主题  复制  ```cangjie 1. { 2. "timestampMs": 9xxxxxxxxx, 3. "nonce": "Rxxxxxxxxx", 4. "appId": "xxxxxxxxx", 5. "version": 2, 6. "riskScore": 90, 7. "tags": [ 8. {"tag": "phishing", "level": "high", "lastTime": 9876543216548}, 9. {"tag": "malware", "level": "low", "lastTime": 965432198756}, 10. {"tag": "interdiction", "level": "medium", "lastTime": 965432198756}, 11. {"tag": "control", "level": "medium", "lastTime": 965432198123} 12. ] 13. } ```  说明  - nonce：调用detectFraudRisk接口时传入的nonce值Base64编码。 - timestampMs：华为签名服务器生成的时间戳。 - appId：签名信息中的appId。 - riskScore：当前设备上涉诈风险评分，分数范围0~100，分数越高标识风险越大。 - tags：涉诈风险线索。如果tags列表为空，表示未发现涉诈风险。 - version：检测结果消息格式的版本。 |

tags值含义如下

| tags值 | 含义 |
| --- | --- |
| phishing | 过去一段时间设备上发生了涉诈信息引导行为。命中一个或多个下面的风险因子：  近期接听过涉诈电话  近期接收到诈骗短信  近期访问涉诈网址 |
| malware | 过去一段时间设备上安装/运行的应用可能成为诈骗分子使用的工具。命中一个或多个下面的风险因子：  近期安装过/正在运行小众聊天类APP  近期安装过/正在运行投资理财类APP  近期安装过/正在运行视频会议类APP |
| interdiction | 当前设备上存在阻碍用户接听电话的行为。命中一个或多个下面的风险因子：  当前已开启呼叫转移  当前已开启飞行模式  当前处于在电话语音中 |
| control | 当前设备上是否存在被操控的风险。命中一个或多个下面的风险因子：  当前启用了共享屏幕 |

level值含义如下

| level值 | 含义 |
| --- | --- |
| low | 当前风险标签对应的风险等级为低 |
| medium | 当前风险标签对应的风险等级为中 |
| high | 当前风险标签对应的风险等级为高 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-brid.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid parameters. |
| 1012500001 | Internal error. |
| 1012500002 | The network is unreachable. |
| 1012500003 | Access cloud server fail. |
| 1012500004 | Verify cloud capability fail. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { businessRiskIntelligentDetection } from '@kit.DeviceSecurityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. const TAG = "[BusinessRiskIntelligentDetectionModel]";

7. let rand = cryptoFramework.createRandom();
8. let len = 48;
9. let randData = rand.generateRandomSync(len);
10. let params = {
11. nonce: randData.data,
12. algorithm: businessRiskIntelligentDetection.SigningAlgorithm.ES256
13. } as businessRiskIntelligentDetection.FraudDetectionRequest;
14. try {
15. hilog.info(0x0000, TAG, 'Detect fraud risk begin.');
16. businessRiskIntelligentDetection.detectFraudRisk(params).then((result: string) => {
17. hilog.info(0x0000, TAG, 'Detect fraud risk success: %{public}s', result);
18. }).catch((error: Error) => {
19. let e: BusinessError = error as BusinessError;
20. hilog.error(0x0000, TAG, 'Detect fraud risk failed: %{public}d %{public}s', e.code, e.message);
21. });
22. } catch (error) {
23. let e: BusinessError = error as BusinessError;
24. hilog.error(0x0000, TAG, 'Detect fraud risk failed: %{public}d %{public}s', e.code, e.message);
25. }
```

## detectSimulatedClickRisk

支持设备PhoneTablet

detectSimulatedClickRisk(params: [SimulatedClickDetectionRequest](devicesecurity-brid-api.md#section157731058201714)): Promise<string>

获取自动化点击、设备墙等作弊行为检测结果。使用Promise异步回调。

**系统能力：**SystemCapability.Security.BusinessRiskIntelligentDetection

**起始版本：**6.0.0(20)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [SimulatedClickDetectionRequest](devicesecurity-brid-api.md#section157731058201714) | 是 | 请求参数 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回模拟点击检测结果。  JSON字段如下：  收起  自动换行  深色代码主题  复制  ```json 1. { 2. "timestampMs": 9860437986543, 3. "version": 1, 4. "riskDecision": "fake", 5. "tags": ["AbnormalTap"] 6. } ```  说明  - timestampMs：发起请求时生成的时间戳。 - riskDecision：风险检测结果。 - version：检测结果消息格式的版本。默认值为1，当前只支持1。 - tags：模拟点击关键特征。如果tags列表为空，表示未发现关键特征。如果tags列表不为空，表示发现关键特征。 |

| tags值 | 含义 |
| --- | --- |
| AbnormalDeviceIntegrity | 设备完整性遭到破坏。 |
| AbnormalDeviceBehavior | 设备行为异常，例如，设备连接状态、传感器状态等行为异常。 |
| AbnormalTap | 存在异常点击行为，例如，点击事件注入，自动化点击等。 |

| riskDecision值 | 含义 |
| --- | --- |
| fake | 当前设备存在作弊风险行为。存在自动化操控行为或设备墙作弊行为，详情见tags。 |
| likelyReal | 当前操作设备的是真人用户的可能性较高。 |
| unknown | 未知。未检测到明显特征，无法识别。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](devicesecurity-arktsapi-errcode-brid.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 1012500001 | Internal error. |
| 1012500002 | The network is unreachable. |
| 1012500003 | Access cloud server fail. |
| 1012500004 | Verify cloud capability fail. |
| 1012500005 | The interface access frequency exceeds the limit. |
| 1012500006 | Internal timeout. |
| 1012500007 | Invalid parameters. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { businessRiskIntelligentDetection } from '@kit.DeviceSecurityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. const TAG = "BusinessRiskIntelligentDetectionJsTest";

7. let params = {
8. version: 1
9. } as businessRiskIntelligentDetection.SimulatedClickDetectionRequest;
10. try {
11. hilog.info(0x0000, TAG, 'Detect simulated click risk begin.');
12. businessRiskIntelligentDetection.detectSimulatedClickRisk(params).then((result: string) => {
13. hilog.info(0x0000, TAG, 'Detect simulated click risk success: %{public}s', result);
14. }).catch((error: Error) => {
15. let e: BusinessError = error as BusinessError;
16. hilog.error(0x0000, TAG, 'Detect simulated click risk failed: %{public}d %{public}s', e.code, e.message);
17. });
18. } catch (error) {
19. let e: BusinessError = error as BusinessError;
20. hilog.error(0x0000, TAG, 'Detect simulated click risk failed: %{public}d %{public}s', e.code, e.message);
21. }
```
