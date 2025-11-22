---
title: cloudCommon (公共模块)-ArkTS API-Cloud Foundation Kit（云开发服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon
generated: '2025-10-18 17:19:42'
---

本模块提供初始化云开发服务的能力。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhoneTabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { cloudCommon }
from '@kit.CloudFoundationKit';
```

## cloudCommon.init

支持设备PhoneTabletTVWearable

init(options?: CloudOptions): void

初始化云开发服务。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CloudOptions](cloudfoundation-cloudcommon.md#section6286921112312) | 否 | 设置初始化参数。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS错误码](cloudfoundation-arkts-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |

**示例**：

说明

云函数业务免鉴权，开发云函数无需获取用户凭据。开发云存储或云数据库业务则需要获取用户凭据。获取用户凭据有两种方式，以下代码仅以通过AGC认证服务SDK获取为例，更多信息可参考[AuthProvider](cloudfoundation-cloudcommon.md#section136610231214)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { cloudCommon } from '@kit.CloudFoundationKit';
2. import { request } from '@kit.BasicServicesKit';
3. import auth from '@hw-agconnect/auth';

5. let provider = auth.getAuthProvider(); // 在用户登录成功的情况下调用此方法获取authProvider
6. cloudCommon.init({
7. region: cloudCommon.CloudRegion.CHINA,
8. authProvider: provider,
9. functionOptions: {timeout: 10 * 1000},
10. storageOptions: {mode: request.agent.Mode.BACKGROUND, network: request.agent.Network.ANY},
11. databaseOptions: {schema: "schema.json", traceId: "traceId"}
12. })
```

## CloudOptions

支持设备PhoneTabletTVWearable

初始化选项。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| region | [CloudRegion](cloudfoundation-cloudcommon.md#section10763191910114) | 否 | 是 | 存储地，默认为CHINA。 |
| authProvider | [AuthProvider](cloudfoundation-cloudcommon.md#section136610231214) | 否 | 是 | 认证提供方。 |
| functionOptions | [FunctionOptions](cloudfoundation-cloudcommon.md#section11284175361211) | 否 | 是 | 云函数初始化设置。 |
| storageOptions | [StorageOptions](cloudfoundation-cloudcommon.md#section1772621115138) | 否 | 是 | 云存储初始化设置。 |
| databaseOptions | [DatabaseOptions](cloudfoundation-cloudcommon.md#section2817232171313) | 否 | 是 | 云数据库初始化设置。 |

## CloudRegion

支持设备PhoneTabletTVWearable

枚举， 存储地类型。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CHINA | 0 | 数据存储到中国境内（不包含中国香港、中国澳门、中国台湾）。 |
| GERMANY | 1 | 数据存储到德国区。 |
| RUSSIA | 2 | 数据存储到俄罗斯。 |
| SINGAPORE | 3 | 数据存储到新加坡。 |

## AuthProvider

支持设备PhoneTabletTVWearable

认证提供方。开发者可以使用[AGC认证服务SDK](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-introduction-0000002271496181)获取AuthProvider，或者使用华为账号服务Access Token接口自定义AuthProvider。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

### getAccessToken

支持设备PhoneTabletTVWearable

getAccessToken(isForceRefresh: boolean): Promise<string>

获取用户凭据。使用Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

**参数****：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isForceRefresh | boolean | 是 | 是否需要强制刷新返回用户凭据。true表示需要，false表示不需要。 |

**返回值****：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回用户凭据（该用户凭据可使用AGC认证服务SDK或华为账号服务的获取用户级凭证接口生成）。 |

**示例：**

- **（推荐）**方式一：使用AGC认证服务SDK获取AuthProvider（SDK会主动调用getAccessToken方法，无需开发者操作）
  1. 在应用级（一般为entry目录下）“oh-package.json5”文件里面添加认证服务SDK依赖。

     收起

     自动换行

     深色代码主题

     复制

     ```typescript
     1. "dependencies": {
     2. "@hw-agconnect/auth": "^1.0.5"
     3. }
     ```
  2. 使用手机、邮箱或华为账号进行[登录认证](https://developer.huawei.com/consumer/cn/doc/app/agc-help-auth-login-0000002271496189)。
  3. 认证成功后获取AuthProvider。

     收起

     自动换行

     深色代码主题

     复制

     ```typescript
     1. import { cloudCommon } from '@kit.CloudFoundationKit';
     2. import auth from '@hw-agconnect/auth';
     3. import { request } from '@kit.BasicServicesKit';

     5. let authProvider =  auth.getAuthProvider();
     6. cloudCommon.init({
     7. region: cloudCommon.CloudRegion.CHINA,
     8. authProvider: authProvider,
     9. functionOptions:{timeout:10*1000},
     10. storageOptions:{mode:request.agent.Mode.BACKGROUND, network:request.agent.Network.ANY},
     11. databaseOptions:{schema:"schema.json", traceId:"traceId"}
     12. })
     ```
- 方式二：
  1. 使用华为账号服务的[获取用户级凭证](account-api-obtain-user-token.md)接口获取refresh_token，然后基于refresh_token换取access_token自定义AuthProvider。可参考如下示例代码换取：

     收起

     自动换行

     深色代码主题

     复制

     ```typescript
     1. import { cloudCommon } from '@kit.CloudFoundationKit';
     2. import { http } from '@kit.NetworkKit';
     3. import { hilog } from '@kit.PerformanceAnalysisKit';

     5. let accessToken = '';

     7. export class MyAuthProvider implements cloudCommon.AuthProvider {
     8. async getAccessToken(isForceRefresh: boolean): Promise<string> {
     9. let data =
     10. "grant_type=refresh_token&client_id=xxxx&client_secret=xxxx&refresh_token=";
     11. let refreshToken =
     12. encodeURIComponent('xxxx');  // xxxx为使用华为账号服务获取用户级凭证接口获取的refresh_token
     13. // access_token过期则强制刷新
     14. if (isForceRefresh) {
     15. data = data + refreshToken;
     16. try {
     17. let httpRequest = http.createHttp();
     18. let ohosOptions: http.HttpRequestOptions = {
     19. method: http.RequestMethod.POST,
     20. header: {
     21. 'Content-Type': 'application/x-www-form-urlencoded'
     22. },
     23. extraData: data,
     24. };
     25. let url = "https://oauth-login.cloud.huawei.com/oauth2/v3/token";
     26. let resp = await httpRequest.request(url, ohosOptions);
     27. accessToken = JSON.parse(resp.result.toString()).access_token;
     28. } catch (err) {
     29. hilog.error(0x0000, 'testTag', `Failed to get accessToken, code: ${err.code}, message: ${err.message}`);
     30. }
     31. }
     32. return Promise.resolve(accessToken);
     33. }
     34. }
     ```
  2. 使用自定义的AuthProvider完成初始化。

     收起

     自动换行

     深色代码主题

     复制

     ```typescript
     1. import { cloudCommon } from '@kit.CloudFoundationKit';
     2. import { request } from '@kit.BasicServicesKit';
     3. import { MyAuthProvider } from 'xxx'; //xxx为您自定义的AuthProvider文件路径

     5. let authProvider = new MyAuthProvider();
     6. cloudCommon.init({
     7. region: cloudCommon.CloudRegion.CHINA, //请填写实际数据处理位置
     8. authProvider: authProvider,
     9. functionOptions:{timeout:10*1000},
     10. storageOptions:{mode:request.agent.Mode.BACKGROUND, network:request.agent.Network.ANY},
     11. databaseOptions:{schema:"schema.json", traceId:"traceId"}
     12. })
     ```

## FunctionOptions

支持设备PhoneTabletTVWearable

云函数初始化配置参数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| timeout | number | 否 | 是 | 函数请求超时时间，单位毫秒，默认为70\*1000毫秒。  取值范围无限制，会转成unsigned long类型。 |

## StorageOptions

支持设备PhoneTabletTVWearable

云存储初始化配置参数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：**SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| mode | [request.agent.Mode](js-apis-request.md#mode10) | 否 | 是 | 任务的模式。前端任务在应用切换到后台一段时间后失败/暂停；后台任务不受影响。默认为BACKGROUND。   - BACKGROUND：后台任务。 - FOREGROUND：前端任务。 |
| network | [request.agent.Network](js-apis-request.md#network10) | 否 | 是 | 使用的网络类型。网络不满足设置条件时，未执行的任务等待执行，执行中的任务失败/暂停。默认为Network.ANY。   - Network.ANY：不限网络类型。 - Network.WIFI：无线网络。 - Network.CELLULAR：蜂窝数据网络。 |

## DatabaseOptions

支持设备PhoneTabletTVWearable

云数据库初始化配置参数。

**模型约束：**此接口仅可在Stage模型下使用。

**元服务API****：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力****：** SystemCapability.DeviceCloudGateway.CloudFoundation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| schema | string | 否 | 是 | 全量数据表结果及权限定义，使用从云端下载的schema配置文件，默认读取工程固定目录：rawfile。 |
| traceId | string | 否 | 是 | 用户自定义的traceId，用于跟踪请求操作。  自定义traceId的长度必须大于或等于1个字符，小于或等于32个字符，只能包含以下2种类型：   - 字母（a-f） - 数字（0-9）   默认值为空。 |
