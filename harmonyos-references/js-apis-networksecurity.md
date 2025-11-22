---
title: '@ohos.net.networkSecurity (网络安全校验)-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-networksecurity
generated: '2025-10-18 11:33:32'
---

本模块提供网络安全校验能力。应用可以通过证书校验API完成证书校验功能。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity }
from '@kit.NetworkKit';
```

## 完整实例

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // Define certificate blobs
5. const cert: networkSecurity.CertBlob = {
6. type: networkSecurity.CertType.CERT_TYPE_PEM,
7. data: '-----BEGIN CERTIFICATE-----\n... (certificate data) ...\n-----END CERTIFICATE-----',
8. };

10. const caCert: networkSecurity.CertBlob = {
11. type: networkSecurity.CertType.CERT_TYPE_PEM,
12. data: '-----BEGIN CERTIFICATE-----\n... (CA certificate data) ...\n-----END CERTIFICATE-----',
13. };

15. // Perform asynchronous certificate verification
16. networkSecurity.certVerification(cert, caCert)
17. .then((result) => {
18. console.info('Certificate verification result:', result);
19. })
20. .catch((error: BusinessError) => {
21. console.error('Certificate verification failed:', error);
22. });
```

注意

请务必将示例中的证书数据替换为实际的证书内容。

## CertType

支持设备PhonePC/2in1TabletTVWearableLite Wearable

证书编码类型。

**系统能力**: SystemCapability.Communication.NetStack

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CERT_TYPE_PEM | 0 | PEM格式证书。 |
| CERT_TYPE_DER | 1 | DER格式证书。 |

## CertBlob

支持设备PhonePC/2in1TabletTVWearableLite Wearable

证书数据。

**系统能力**: SystemCapability.Communication.NetStack

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | CertType | 否 | 否 | 证书编码类型。 |
| data | string | ArrayBuffer | 否 | 否 | 证书内容。 |

## networkSecurity.certVerification

支持设备PhonePC/2in1TabletTVWearableLite Wearable

certVerification(cert: CertBlob, caCert?: CertBlob): Promise<number>

从证书管理获取系统预置的CA证书和用户安装的CA证书，对应用传入的证书进行校验。

**系统能力**: SystemCapability.Communication.NetStack

**参数**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | CertBlob | 是 | 被校验的证书。 |
| caCert | CertBlob | 否 | 传入自定义的CA证书。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以promise形式返回一个数字，表示证书验证的结果。如果证书验证成功，则返回0； 否则验证失败。 |

**错误码：**

以下错误码的详细介绍请参见[网络安全校验错误码](errorcode-net-networksecurity.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2305001 | Unspecified error. |
| 2305002 | Unable to get issuer certificate. |
| 2305003 | Unable to get certificate revocation list (CRL). |
| 2305004 | Unable to decrypt certificate signature. |
| 2305005 | Unable to decrypt CRL signature. |
| 2305006 | Unable to decode issuer public key. |
| 2305007 | Certificate signature failure. |
| 2305008 | CRL signature failure. |
| 2305009 | Certificate is not yet valid. |
| 2305010 | Certificate has expired. |
| 2305011 | CRL is not yet valid. |
| 2305012 | CRL has expired. |
| 2305018 | Self-signed certificate. |
| 2305023 | Certificate has been revoked. |
| 2305024 | Invalid certificate authority (CA). |
| 2305027 | Certificate is untrusted. |
| 2305069 | Invalid certificate verification context. |

说明

这些错误代码对应于证书验证过程中的各种失败。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // Define certificate blobs
5. const cert:networkSecurity.CertBlob = {
6. type: networkSecurity.CertType.CERT_TYPE_PEM,
7. data: '-----BEGIN CERTIFICATE-----\n... (certificate data) ...\n-----END CERTIFICATE-----',
8. };

10. const caCert:networkSecurity.CertBlob = {
11. type: networkSecurity.CertType.CERT_TYPE_PEM,
12. data: '-----BEGIN CERTIFICATE-----\n... (CA certificate data) ...\n-----END CERTIFICATE-----',
13. };

15. // Perform asynchronous certificate verification
16. networkSecurity.certVerification(cert, caCert)
17. .then((result) => {
18. console.info('Certificate verification result:', result);
19. })
20. .catch((error: BusinessError) => {
21. console.error('Certificate verification failed:', error);
22. });
```

注意

请务必将示例中的证书数据替换为实际的证书内容。

## networkSecurity.certVerificationSync

支持设备PhonePC/2in1TabletTVWearableLite Wearable

certVerificationSync(cert: CertBlob, caCert?: CertBlob): number

从证书管理获取系统预置的CA证书和用户安装的CA证书，对应用传入的证书进行校验。

**系统能力**：SystemCapability.Communication.NetStack

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | CertBlob | 是 | 被校验的证书。 |
| caCert | CertBlob | 否 | 传入自定义的CA证书。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 表示证书验证的结果。如果证书验证成功，则返回0； 否则验证失败。 |

**错误码：**

以下错误码的详细介绍请参见[网络安全校验错误码](errorcode-net-networksecurity.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2305001 | Unspecified error. |
| 2305002 | Unable to get issuer certificate. |
| 2305003 | Unable to get certificate revocation list (CRL). |
| 2305004 | Unable to decrypt certificate signature. |
| 2305005 | Unable to decrypt CRL signature. |
| 2305006 | Unable to decode issuer public key. |
| 2305007 | Certificate signature failure. |
| 2305008 | CRL signature failure. |
| 2305009 | Certificate is not yet valid. |
| 2305010 | Certificate has expired. |
| 2305011 | CRL is not yet valid. |
| 2305012 | CRL has expired. |
| 2305018 | Self-signed certificate. |
| 2305023 | Certificate has been revoked. |
| 2305024 | Invalid certificate authority (CA). |
| 2305027 | Certificate is untrusted. |
| 2305069 | Invalid certificate verification context. |

说明

这些错误代码对应于证书验证过程中的各种失败。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // Create certificate blobs
5. const cert: networkSecurity.CertBlob = {
6. type: networkSecurity.CertType.CERT_TYPE_PEM,
7. data: '-----BEGIN CERTIFICATE-----\n...'
8. };

10. const caCert: networkSecurity.CertBlob = {
11. type: networkSecurity.CertType.CERT_TYPE_PEM,
12. data: '-----BEGIN CERTIFICATE-----\n...'
13. };

15. // Asynchronous verification
16. networkSecurity.certVerification(cert, caCert)
17. .then((result) => {
18. console.info('Verification Result:', result);
19. })
20. .catch((error: BusinessError) => {
21. console.error('Verification Error:', error);
22. });

24. // Synchronous verification
25. let resultSync: number = networkSecurity.certVerificationSync(cert, caCert);
26. console.info('Synchronous Verification Result:', resultSync);
```

注意

请务必将示例中的证书数据替换为实际的证书内容。

## networkSecurity.isCleartextPermitted18+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

isCleartextPermitted(): boolean

从应用预置network_config.json文件中获取整体明文HTTP是否允许信息，默认允许明文HTTP访问。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetStack

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 整体明文HTTP是否允许。返回true表示允许访问明文HTTP，false表示不允许。默认返回true。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let result: boolean = networkSecurity.isCleartextPermitted();
6. console.info(`isCleartextPermitted Result: ${JSON.stringify(result)}`);
7. } catch (error) {
8. console.error(`isCleartextPermitted Error: ${JSON.stringify(error)}`);
9. }
```

## networkSecurity.isCleartextPermittedByHostName18+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

isCleartextPermittedByHostName(hostName: string): boolean

从应用预置network_config.json文件中获取按域名明文HTTP是否允许信息，默认允许明文HTTP访问。

**需要权限**：ohos.permission.INTERNET

**系统能力**：SystemCapability.Communication.NetStack

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| hostName | string | 是 | 需要查询的主机名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 按域名明文HTTP是否允许。返回true表示允许明文HTTP访问该主机，false表示不允许。默认返回true。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { networkSecurity } from '@kit.NetworkKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let result: boolean = networkSecurity.isCleartextPermittedByHostName("xxx");
6. console.info(`isCleartextPermitted Result: ${JSON.stringify(result)}`);
7. } catch (error) {
8. console.error(`isCleartextPermitted Error: ${JSON.stringify(error)}`);
9. }
```
