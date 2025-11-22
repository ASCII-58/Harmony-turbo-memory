---
title: '@ohos.security.huks (通用密钥库系统)-ArkTS API-Universal Keystore Kit（密钥管理服务）-安全-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-huks
generated: '2025-10-18 11:20:23'
---

向应用提供密钥库能力，包括密钥管理及密钥的密码学操作等功能。

HUKS所管理的密钥可以由应用导入或者由应用调用HUKS接口生成。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks }
from '@kit.UniversalKeystoreKit';
```

## HuksParam

支持设备PhonePC/2in1TabletTVWearableLite Wearable

调用接口使用的options中的properties数组中的param。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| tag | [HuksTag](js-apis-huks.md#hukstag) | 否 | 否 | 标签。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| value | boolean|number|bigint|Uint8Array | 否 | 否 | 标签对应值。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## HuksOptions

支持设备PhonePC/2in1TabletTVWearableLite Wearable

调用接口使用的options。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| properties | Array<[HuksParam](js-apis-huks.md#huksparam)> | 否 | 是 | 属性，用于存HuksParam的数组。默认为空。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| inData | Uint8Array | 否 | 是 | 输入数据。默认为空。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## HuksSessionHandle9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

huks Handle结构体。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| handle | number | 否 | 否 | 表示无符号整数类型的handle值。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| challenge | Uint8Array | 否 | 是 | 表示[initSession](js-apis-huks.md#huksinitsession9)操作之后获取到的challenge信息。默认为空。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## HuksReturnResult9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

调用接口返回的result。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| outData | Uint8Array | 否 | 是 | 表示输出数据。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| properties | Array<[HuksParam](js-apis-huks.md#huksparam)> | 否 | 是 | 表示属性信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| certChains | Array<string> | 否 | 是 | 表示证书链数据。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## HuksListAliasesReturnResult12+

支持设备PhonePC/2in1TabletTVWearable

调用接口返回的result。

**系统能力**：SystemCapability.Security.Huks.Extension

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| keyAliases | Array<string> | 否 | 否 | 表示密钥别名集。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## huks.generateKeyItem9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

generateKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<void>) : void

生成密钥，使用Callback回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于存放生成key所需TAG。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |
| callback | AsyncCallback<void> | 是 | 回调函数。未捕获error时代表用户指定别名的密钥生成成功，基于密钥不出TEE原则，此接口不会返回密钥材料内容，若捕获error，则为生成阶段出现异常。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以生成ECC256密钥为例 */
3. let keyAlias: string = 'keyAlias';
4. let properties: Array<huks.HuksParam> =[
5. {
6. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
7. value: huks.HuksKeyAlg.HUKS_ALG_ECC
8. },
9. {
10. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
11. value: huks.HuksKeySize.HUKS_ECC_KEY_SIZE_256
12. },
13. {
14. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
15. value:
16. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_SIGN |
17. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
18. },
19. {
20. tag: huks.HuksTag.HUKS_TAG_DIGEST,
21. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
22. },
23. ];
24. let options: huks.HuksOptions = {
25. properties: properties
26. };
27. huks.generateKeyItem(keyAlias, options, (error, data) => {
28. if (error) {
29. console.error(`callback: generateKeyItem failed`);
30. } else {
31. console.info(`callback: generateKeyItem key success`);
32. }
33. });
```

## huks.generateKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

generateKeyItem(keyAlias: string, options: HuksOptions) : Promise<void>

生成密钥，使用Promise方式异步返回结果。基于密钥不出TEE原则，通过promise不会返回密钥材料内容，只用于表示此次调用是否成功。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于存放生成key所需TAG。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. /* 以生成ECC256密钥为例 */
2. import { huks } from '@kit.UniversalKeystoreKit';
3. let keyAlias = 'keyAlias';
4. let properties: Array<huks.HuksParam> =[
5. {
6. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
7. value: huks.HuksKeyAlg.HUKS_ALG_ECC
8. },
9. {
10. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
11. value: huks.HuksKeySize.HUKS_ECC_KEY_SIZE_256
12. },
13. {
14. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
15. value:
16. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_SIGN |
17. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
18. },
19. {
20. tag: huks.HuksTag.HUKS_TAG_DIGEST,
21. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
22. },
23. ];
24. let options: huks.HuksOptions = {
25. properties: properties
26. };
27. huks.generateKeyItem(keyAlias, options)
28. .then((data) => {
29. console.info(`promise: generateKeyItem success`);
30. });
```

## huks.deleteKeyItem9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

deleteKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<void>) : void

删除密钥，使用Callback回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应为生成key时传入的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于删除密钥时指定密钥的属性，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需删除密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |
| callback | AsyncCallback<void> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.deleteKeyItem(keyAlias, emptyOptions, (error, data) => {
8. if (error) {
9. console.error(`callback: deleteKeyItem failed`);
10. } else {
11. console.info(`callback: deleteKeyItem key success`);
12. }
13. });
```

## huks.deleteKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

deleteKeyItem(keyAlias: string, options: HuksOptions) : Promise<void>

删除密钥，使用Promise方式异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应为生成key时传入的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于删除时指定密钥的属性TAG，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需删除密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.deleteKeyItem(keyAlias, emptyOptions)
8. .then ((data) => {
9. console.info(`promise: deleteKeyItem key success`);
10. });
```

## huks.importKeyItem9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

importKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<void>) : void

导入明文密钥，使用Callback方式回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的密钥。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |
| callback | AsyncCallback<void> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以导入AES256密钥为例 */
3. let plainTextSize32 = makeRandomArr(32);
4. function makeRandomArr(size: number) {
5. let arr = new Uint8Array(size);
6. for (let i = 0; i < size; i++) {
7. arr[i] = Math.floor(Math.random() * 10);
8. }
9. return arr;
10. };
11. let keyAlias = 'keyAlias';
12. let properties: Array<huks.HuksParam> = [
13. {
14. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
15. value: huks.HuksKeyAlg.HUKS_ALG_AES
16. },
17. {
18. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
19. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_256
20. },
21. {
22. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
23. value:
24. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
25. },
26. {
27. tag: huks.HuksTag.HUKS_TAG_PADDING,
28. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS7
29. },
30. {
31. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
32. value: huks.HuksCipherMode.HUKS_MODE_ECB
33. }
34. ];
35. let options: huks.HuksOptions = {
36. properties: properties,
37. inData: plainTextSize32
38. };
39. huks.importKeyItem(keyAlias, options, (error, data) => {
40. if (error) {
41. console.error(`callback: importKeyItem failed`);
42. } else {
43. console.info(`callback: importKeyItem success`);
44. }
45. });
```

## huks.importKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

importKeyItem(keyAlias: string, options: HuksOptions) : Promise<void>

导入明文密钥，使用Promise方式异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名（密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇）。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的密钥。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以导入AES256为例 */
3. let plainTextSize32 = makeRandomArr(32);
4. function makeRandomArr(size: number) {
5. let arr = new Uint8Array(size);
6. for (let i = 0; i < size; i++) {
7. arr[i] = Math.floor(Math.random() * 10);
8. }
9. return arr;
10. };
11. /*第一步：生成密钥*/
12. let keyAlias = 'keyAlias';
13. let properties: Array<huks.HuksParam> = [
14. {
15. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
16. value: huks.HuksKeyAlg.HUKS_ALG_AES
17. },
18. {
19. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
20. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_256
21. },
22. {
23. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
24. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
25. },
26. {
27. tag: huks.HuksTag.HUKS_TAG_PADDING,
28. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS7
29. },
30. {
31. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
32. value: huks.HuksCipherMode.HUKS_MODE_ECB
33. }
34. ];
35. let huksOptions: huks.HuksOptions = {
36. properties: properties,
37. inData: plainTextSize32
38. };
39. huks.importKeyItem(keyAlias, huksOptions)
40. .then((data) => {
41. console.info(`promise: importKeyItem success`);
42. });
```

## huks.attestKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

attestKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

获取密钥证书，使用Callback方式回调异步返回结果。

**需要权限**：ohos.permission.ATTEST_KEY，该权限仅系统应用可申请。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待获取证书密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于获取证书时指定所需参数与数据。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | check permission failed. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. function stringToUint8Array(str: string) {
4. let arr: number[] = [];
5. for (let i = 0, j = str.length; i < j; ++i) {
6. arr.push(str.charCodeAt(i));
7. }
8. let tmpUint8Array = new Uint8Array(arr);
9. return tmpUint8Array;
10. }

12. let securityLevel = stringToUint8Array('sec_level');
13. let challenge = stringToUint8Array('challenge_data');
14. let versionInfo = stringToUint8Array('version_info');
15. let keyAliasString = "key attest";

17. async function generateKeyThenAttestKey() {
18. let aliasString = keyAliasString;
19. let aliasUint8 = stringToUint8Array(aliasString);
20. let generateProperties: Array<huks.HuksParam> = [
21. {
22. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
23. value: huks.HuksKeyAlg.HUKS_ALG_RSA
24. },
25. {
26. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
27. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
28. },
29. {
30. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
31. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
32. },
33. {
34. tag: huks.HuksTag.HUKS_TAG_DIGEST,
35. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
36. },
37. {
38. tag: huks.HuksTag.HUKS_TAG_PADDING,
39. value: huks.HuksKeyPadding.HUKS_PADDING_PSS
40. },
41. {
42. tag: huks.HuksTag.HUKS_TAG_KEY_GENERATE_TYPE,
43. value: huks.HuksKeyGenerateType.HUKS_KEY_GENERATE_TYPE_DEFAULT
44. },
45. {
46. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
47. value: huks.HuksCipherMode.HUKS_MODE_ECB
48. }
49. ];
50. let generateOptions: huks.HuksOptions = {
51. properties: generateProperties
52. };
53. let attestProperties: Array<huks.HuksParam> = [
54. {
55. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_SEC_LEVEL_INFO,
56. value: securityLevel
57. },
58. {
59. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_CHALLENGE,
60. value: challenge
61. },
62. {
63. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_VERSION_INFO,
64. value: versionInfo
65. },
66. {
67. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_ALIAS,
68. value: aliasUint8
69. }
70. ];
71. let attestOptions: huks.HuksOptions = {
72. properties: attestProperties
73. };
74. huks.generateKeyItem(aliasString, generateOptions, (error, data) => {
75. if (error) {
76. console.error(`callback: generateKeyItem failed`);
77. } else {
78. console.info(`callback: generateKeyItem success`);
79. huks.attestKeyItem(aliasString, attestOptions, (error, data) => {
80. if (error) {
81. console.error(`callback: attestKeyItem failed`);
82. } else {
83. console.info(`callback: attestKeyItem success`);
84. }
85. });
86. }
87. });
88. }
```

## huks.attestKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

attestKeyItem(keyAlias: string, options: HuksOptions) : Promise<HuksReturnResult>

获取密钥证书，使用Promise方式异步返回结果。

**需要权限**：ohos.permission.ATTEST_KEY，该权限仅系统应用可申请。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待获取证书密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于获取证书时指定所需参数与数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。当调用成功时，HuksReturnResult的certChains成员非空，为获取到的证书链。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | check permission failed. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. function stringToUint8Array(str: string) {
4. let arr: number[] = [];
5. for (let i = 0, j = str.length; i < j; ++i) {
6. arr.push(str.charCodeAt(i));
7. }
8. let tmpUint8Array = new Uint8Array(arr);
9. return tmpUint8Array;
10. }

12. let securityLevel = stringToUint8Array('sec_level');
13. let challenge = stringToUint8Array('challenge_data');
14. let versionInfo = stringToUint8Array('version_info');
15. let keyAliasString = "key attest";

17. async function generateKey(alias: string) {
18. let properties: Array<huks.HuksParam> = [
19. {
20. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
21. value: huks.HuksKeyAlg.HUKS_ALG_RSA
22. },
23. {
24. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
25. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
26. },
27. {
28. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
29. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
30. },
31. {
32. tag: huks.HuksTag.HUKS_TAG_DIGEST,
33. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
34. },
35. {
36. tag: huks.HuksTag.HUKS_TAG_PADDING,
37. value: huks.HuksKeyPadding.HUKS_PADDING_PSS
38. },
39. {
40. tag: huks.HuksTag.HUKS_TAG_KEY_GENERATE_TYPE,
41. value: huks.HuksKeyGenerateType.HUKS_KEY_GENERATE_TYPE_DEFAULT
42. },
43. {
44. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
45. value: huks.HuksCipherMode.HUKS_MODE_ECB
46. }
47. ];
48. let options: huks.HuksOptions = {
49. properties: properties
50. };
51. await huks.generateKeyItem(alias, options)
52. .then((data) => {
53. console.info(`promise: generateKeyItem success`);
54. });
55. }
56. async function attestKey() {
57. let aliasString = keyAliasString;
58. let aliasUint8 = stringToUint8Array(aliasString);
59. let properties: Array<huks.HuksParam> = [
60. {
61. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_SEC_LEVEL_INFO,
62. value: securityLevel
63. },
64. {
65. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_CHALLENGE,
66. value: challenge
67. },
68. {
69. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_VERSION_INFO,
70. value: versionInfo
71. },
72. {
73. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_ALIAS,
74. value: aliasUint8
75. }
76. ];
77. let options: huks.HuksOptions = {
78. properties: properties
79. };
80. await generateKey(aliasString);
81. await huks.attestKeyItem(aliasString, options)
82. .then((data) => {
83. console.info(`promise: attestKeyItem success`);
84. });
85. }
```

## huks.anonAttestKeyItem11+

支持设备PhonePC/2in1TabletTVWearable

anonAttestKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

获取匿名化密钥证书，使用Callback方式回调异步返回结果。

该操作需要联网进行，且耗时较长。返回12000012错误码时，可能是由于网络异常导致。此时如果没有联网，需要提示用户网络没有连接，如果已经联网，可能是由于网络抖动导致失败，建议重试。

密钥证明证书格式说明请参考[设备证书服务-密钥证明证书格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/device-attestation-servers#section8815174119330)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待获取证书密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于获取证书时指定所需参数与数据。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. function stringToUint8Array(str: string): Uint8Array {
4. let arr: number[] = [];
5. for (let i = 0, j = str.length; i < j; ++i) {
6. arr.push(str.charCodeAt(i));
7. }
8. let tmpUint8Array = new Uint8Array(arr);
9. return tmpUint8Array;
10. }

12. let securityLevel = stringToUint8Array('sec_level');
13. let challenge = stringToUint8Array('challenge_data');
14. let versionInfo = stringToUint8Array('version_info');
15. let keyAliasString = "key anon attest";

17. async function generateKeyThenAttestKey(): Promise<void> {
18. let aliasString = keyAliasString;
19. let aliasUint8 = stringToUint8Array(aliasString);
20. let generateProperties: Array<huks.HuksParam> = [
21. {
22. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
23. value: huks.HuksKeyAlg.HUKS_ALG_RSA
24. },
25. {
26. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
27. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
28. },
29. {
30. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
31. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
32. },
33. {
34. tag: huks.HuksTag.HUKS_TAG_DIGEST,
35. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
36. },
37. {
38. tag: huks.HuksTag.HUKS_TAG_PADDING,
39. value: huks.HuksKeyPadding.HUKS_PADDING_PSS
40. },
41. {
42. tag: huks.HuksTag.HUKS_TAG_KEY_GENERATE_TYPE,
43. value: huks.HuksKeyGenerateType.HUKS_KEY_GENERATE_TYPE_DEFAULT
44. },
45. {
46. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
47. value: huks.HuksCipherMode.HUKS_MODE_ECB
48. }
49. ];
50. let generateOptions: huks.HuksOptions = {
51. properties: generateProperties
52. };
53. let anonAttestProperties: Array<huks.HuksParam> = [
54. {
55. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_SEC_LEVEL_INFO,
56. value: securityLevel
57. },
58. {
59. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_CHALLENGE,
60. value: challenge
61. },
62. {
63. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_VERSION_INFO,
64. value: versionInfo
65. },
66. {
67. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_ALIAS,
68. value: aliasUint8
69. }
70. ];
71. let anonAttestOptions: huks.HuksOptions = {
72. properties: anonAttestProperties
73. };
74. huks.generateKeyItem(aliasString, generateOptions, (error, data) => {
75. if (error) {
76. console.error(`callback: generateKeyItem failed`);
77. } else {
78. console.info(`callback: generateKeyItem success`);
79. huks.anonAttestKeyItem(aliasString, anonAttestOptions, (error, data) => {
80. if (error) {
81. console.error(`callback: anonAttestKeyItem failed`);
82. } else {
83. console.info(`callback: anonAttestKeyItem success`);
84. }
85. });
86. }
87. });
88. }
```

## huks.anonAttestKeyItem11+

支持设备PhonePC/2in1TabletTVWearable

anonAttestKeyItem(keyAlias: string, options: HuksOptions) : Promise<HuksReturnResult>

获取匿名化密钥证书，使用Promise方式异步返回结果。

该操作需要联网进行，且耗时较长。返回12000012错误码时，可能是由于网络异常导致。此时如果没有联网，需要提示用户网络没有连接，如果已经联网，可能是由于网络抖动导致失败，建议重试。

密钥证明证书格式说明请参考[设备证书服务-密钥证明证书格式说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/device-attestation-servers#section8815174119330)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待获取证书密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于获取证书时指定所需参数与数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。当调用成功时，HuksReturnResult的certChains成员非空，为获取到的证书链。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. function stringToUint8Array(str: string): Uint8Array {
4. let arr: number[] = [];
5. for (let i = 0, j = str.length; i < j; ++i) {
6. arr.push(str.charCodeAt(i));
7. }
8. let tmpUint8Array = new Uint8Array(arr);
9. return tmpUint8Array;
10. }

12. let securityLevel = stringToUint8Array('sec_level');
13. let challenge = stringToUint8Array('challenge_data');
14. let versionInfo = stringToUint8Array('version_info');
15. let keyAliasString = "key anon attest";

17. async function generateKey(alias: string): Promise<void> {
18. let properties: Array<huks.HuksParam> = [
19. {
20. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
21. value: huks.HuksKeyAlg.HUKS_ALG_RSA
22. },
23. {
24. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
25. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
26. },
27. {
28. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
29. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
30. },
31. {
32. tag: huks.HuksTag.HUKS_TAG_DIGEST,
33. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
34. },
35. {
36. tag: huks.HuksTag.HUKS_TAG_PADDING,
37. value: huks.HuksKeyPadding.HUKS_PADDING_PSS
38. },
39. {
40. tag: huks.HuksTag.HUKS_TAG_KEY_GENERATE_TYPE,
41. value: huks.HuksKeyGenerateType.HUKS_KEY_GENERATE_TYPE_DEFAULT
42. },
43. {
44. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
45. value: huks.HuksCipherMode.HUKS_MODE_ECB
46. }
47. ];
48. let options: huks.HuksOptions = {
49. properties: properties
50. };

52. await huks.generateKeyItem(alias, options);
53. }
54. async function anonAttestKey(): Promise<void> {
55. let aliasString = keyAliasString;
56. let aliasUint8 = stringToUint8Array(aliasString);
57. let properties: Array<huks.HuksParam> = [
58. {
59. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_SEC_LEVEL_INFO,
60. value: securityLevel
61. },
62. {
63. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_CHALLENGE,
64. value: challenge
65. },
66. {
67. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_VERSION_INFO,
68. value: versionInfo
69. },
70. {
71. tag: huks.HuksTag.HUKS_TAG_ATTESTATION_ID_ALIAS,
72. value: aliasUint8
73. }
74. ];
75. let options: huks.HuksOptions = {
76. properties: properties
77. };

79. await generateKey(aliasString);
80. await huks.anonAttestKeyItem(aliasString, options);
81. }
```

## huks.importWrappedKeyItem9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

importWrappedKeyItem(keyAlias: string, wrappingKeyAlias: string, options: HuksOptions, callback: AsyncCallback<void>) : void

导入加密密钥，使用Callback方式回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待导入密钥的别名。 |
| wrappingKeyAlias | string | 是 | 密钥别名，对应密钥用于解密加密的密钥数据。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的加密的密钥数据。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |
| callback | AsyncCallback<void> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. let alias1 = "importAlias";
4. let alias2 = "wrappingKeyAlias";

6. async function TestGenFunc(alias: string, options: huks.HuksOptions) {
7. await genKey(alias, options)
8. .then((data) => {
9. console.info(`callback: generateKeyItem success`);
10. });
11. }

13. function genKey(alias: string, options: huks.HuksOptions) {
14. return new Promise<void>((resolve, reject) => {
15. huks.generateKeyItem(alias, options, (error, data) => {
16. if (error) {
17. reject(error);
18. } else {
19. resolve(data);
20. }
21. });
22. });
23. }

25. async function TestExportFunc(alias: string, options: huks.HuksOptions) {
26. await exportKey(alias, options)
27. .then((data) => {
28. console.info(`callback: exportKeyItem success, data = ${JSON.stringify(data)}`);
29. });
30. }

32. function exportKey(alias: string, options: huks.HuksOptions) {
33. return new Promise<huks.HuksReturnResult>((resolve, reject) => {
34. huks.exportKeyItem(alias, options, (error, data) => {
35. if (error) {
36. reject(error);
37. } else {
38. resolve(data);
39. }
40. });
41. });
42. }

44. async function TestImportWrappedFunc(alias: string, wrappingAlias: string, options: huks.HuksOptions) {
45. await importWrappedKey(alias, wrappingAlias, options)
46. .then((data) => {
47. console.info(`callback: importWrappedKeyItem success`);
48. });
49. }

51. function importWrappedKey(alias: string, wrappingAlias: string, options: huks.HuksOptions) {
52. return new Promise<void>((resolve, reject) => {
53. huks.importWrappedKeyItem(alias, wrappingAlias, options, (error, data) => {
54. if (error) {
55. reject(error);
56. } else {
57. resolve(data);
58. }
59. });
60. });
61. }

63. async function TestImportWrappedKeyFunc(
64. alias: string,
65. wrappingAlias: string,
66. genOptions: huks.HuksOptions,
67. importOptions: huks.HuksOptions
68. ) {
69. await TestGenFunc(wrappingAlias, genOptions);
70. await TestExportFunc(wrappingAlias, genOptions);

72. /* 以下操作不需要调用HUKS接口，此处不给出具体实现。
73. * 假设待导入的密钥为keyA
74. * 1.生成ECC公私钥keyB，公钥为keyB_pub, 私钥为keyB_pri
75. * 2.使用keyB_pri和wrappingAlias密钥中获取的公钥进行密钥协商，协商出共享密钥share_key
76. * 3.随机生成密钥kek，用于加密keyA，采用AES-GCM加密，加密过程中需要记录：nonce1、aad1、加密后的密文keyA_enc、加密后的tag1。
77. * 4.使用share_key加密kek，采用AES-GCM加密，加密过程中需要记录：nonce2、aad2、加密后的密文kek_enc、加密后的tag2。
78. * 5.拼接importOptions.inData字段，满足以下格式:
79. * keyB_pub的长度（4字节） + keyB_pub的数据 + aad2的长度（4字节） + aad2的数据 +
80. * nonce2的长度（4字节）   + nonce2的数据   + tag2的长度（4字节） + tag2的数据 +
81. * kek_enc的长度（4字节）  + kek_enc的数据  + aad1的长度（4字节） + aad1的数据 +
82. * nonce1的长度（4字节）   + nonce1的数据   + tag1的长度（4字节） + tag1的数据 +
83. * keyA长度占用的内存长度（4字节）  + keyA的长度     + keyA_enc的长度（4字节） + keyA_enc的数据
84. */
85. /* 该处为示例代码，实际运行过程中，应使用实际导入密钥数据。数据构造方式由上注释可见说明 */
86. let inputKey = new Uint8Array([0x02, 0x00, 0x00, 0x00]);
87. importOptions.inData = inputKey;
88. await TestImportWrappedFunc(alias, wrappingAlias, importOptions);
89. }
90. function makeGenerateOptions() {
91. let properties: Array<huks.HuksParam> = [
92. {
93. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
94. value: huks.HuksKeyAlg.HUKS_ALG_ECC
95. },
96. {
97. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
98. value: huks.HuksKeySize.HUKS_ECC_KEY_SIZE_256
99. },
100. {
101. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
102. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_UNWRAP
103. },
104. {
105. tag: huks.HuksTag.HUKS_TAG_DIGEST,
106. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
107. },
108. {
109. tag: huks.HuksTag.HUKS_TAG_IMPORT_KEY_TYPE,
110. value: huks.HuksImportKeyType.HUKS_KEY_TYPE_KEY_PAIR,
111. }
112. ];
113. let options: huks.HuksOptions = {
114. properties: properties
115. };
116. return options;
117. };
118. function makeImportOptions() {
119. let properties: Array<huks.HuksParam> = [
120. {
121. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
122. value: huks.HuksKeyAlg.HUKS_ALG_AES
123. },
124. {
125. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
126. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_256
127. },
128. {
129. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
130. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
131. },
132. {
133. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
134. value: huks.HuksCipherMode.HUKS_MODE_CBC
135. },
136. {
137. tag: huks.HuksTag.HUKS_TAG_PADDING,
138. value: huks.HuksKeyPadding.HUKS_PADDING_NONE
139. },
140. {
141. tag: huks.HuksTag.HUKS_TAG_UNWRAP_ALGORITHM_SUITE,
142. value: huks.HuksUnwrapSuite.HUKS_UNWRAP_SUITE_ECDH_AES_256_GCM_NOPADDING
143. }
144. ];
145. let options: huks.HuksOptions = {
146. properties: properties
147. };
148. return options;
149. };
150. function huksImportWrappedKey() {
151. let genOptions = makeGenerateOptions();
152. let importOptions = makeImportOptions();
153. TestImportWrappedKeyFunc(
154. alias1,
155. alias2,
156. genOptions,
157. importOptions
158. );
159. }
```

## huks.importWrappedKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

importWrappedKeyItem(keyAlias: string, wrappingKeyAlias: string, options: HuksOptions) : Promise<void>

导入加密密钥，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，存放待导入密钥的别名。 |
| wrappingKeyAlias | string | 是 | 密钥别名，对应密钥用于解密加密的密钥数据。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的加密的密钥数据。其中密钥使用的算法、密钥用途、密钥长度为必选参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000013 | queried credential does not exist. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000017 | The key with same alias is already exist. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 处理流程与callback类似，主要差异点为如下函数： */
3. /* 该处为示例代码，实际运行过程中，应使用实际导入密钥数据。数据构造方式由上注释可见说明 */
4. async function TestImportWrappedFunc(alias: string, wrappingAlias: string, options: huks.HuksOptions) {
5. await huks.importWrappedKeyItem(alias, wrappingAlias, options)
6. .then ((data) => {
7. console.info(`promise: importWrappedKeyItem success`);
8. });
9. }
```

## huks.exportKeyItem9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

exportKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

导出密钥，使用Callback方式回调异步返回的结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导出密钥时指定密钥的属性，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需导出密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。outData：返回从密钥中导出的公钥。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.exportKeyItem(keyAlias, emptyOptions, (error, data) => {
9. if (error) {
10. console.error(`callback: exportKeyItem failed`);
11. } else {
12. console.info(`callback: exportKeyItem success, data = ${JSON.stringify(data)}`);
13. }
14. });
```

## huks.exportKeyItem9+

支持设备PhonePC/2in1TabletTVWearable

exportKeyItem(keyAlias: string, options: HuksOptions) : Promise<HuksReturnResult>

导出密钥，使用Promise方式回调异步返回的结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。当调用成功时，HuksReturnResult的outData成员非空，为从密钥中导出的公钥。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.exportKeyItem(keyAlias, emptyOptions)
9. .then ((data) => {
10. console.info(`promise: exportKeyItem success, data = ${JSON.stringify(data)}`);
11. });
```

## huks.wrapKeyItem20+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

wrapKeyItem(keyAlias: string, params: HuksOptions): Promise<HuksReturnResult>

加密导出密钥（与[unwrapKeyItem](js-apis-huks.md#huksunwrapkeyitem20)对应，待导出的密钥在生成时要添加[HUKS_TAG_IS_ALLOWED_WRAP](js-apis-huks.md#hukstag)，指定密钥允许导出）。使用Promise异步回调。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| params | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于指定导出密钥时的加密类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。当调用成功时，HuksReturnResult的outData成员非空，为导出的密钥密文。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |
| 12000018 | the input parameter is invalid. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. let keyAlias = "testWrapKey";
4. let properties: Array<huks.HuksParam> = [
5. {
6. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
7. value: huks.HuksKeyAlg.HUKS_ALG_AES
8. },
9. {
10. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
11. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_256
12. },
13. {
14. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
15. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
16. },
17. {
18. tag: huks.HuksTag.HUKS_TAG_PADDING,
19. value: huks.HuksKeyPadding.HUKS_PADDING_NONE
20. },
21. {
22. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
23. value: huks.HuksCipherMode.HUKS_MODE_GCM
24. },
25. /* 生成密钥时指定允许加密导出 */
26. {
27. tag: huks.HuksTag.HUKS_TAG_IS_ALLOWED_WRAP,
28. value: true
29. }
30. ];

32. let options: huks.HuksOptions = {
33. properties: properties,
34. };

36. let wrapKeyProperties: Array<huks.HuksParam> = [
37. {
38. tag: huks.HuksTag.HUKS_TAG_KEY_WRAP_TYPE,
39. value: huks.HuksKeyWrapType.HUKS_KEY_WRAP_TYPE_HUK_BASED
40. }
41. ];

43. let wrapKeyOptions: huks.HuksOptions = {
44. properties: wrapKeyProperties,
45. };

47. let wrappedKey: Uint8Array;

49. async function testGenerateKey() {
50. await huks.generateKeyItem(keyAlias, options)
51. .then((data) => {
52. console.info(`promise: generateKeyItem success`);
53. })
54. .catch((error: Error) => {
55. console.error(`promise: generateKeyItem failed`);
56. });
57. }

59. async function testWrapKey(){
60. await testGenerateKey();

62. await huks.wrapKeyItem(keyAlias, wrapKeyOptions)
63. .then((data) => {
64. wrappedKey = data.outData as Uint8Array;
65. console.info(`promise: wrapKeyItem success, data = ${JSON.stringify(data)}`);
66. })
67. .catch((error: Error) => {
68. console.error(`promise: wrapKeyItem failed`);
69. });
70. }
```

## huks.unwrapKeyItem20+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

unwrapKeyItem(keyAlias: string, params: HuksOptions, wrappedKey: Uint8Array): Promise<HuksReturnResult>

加密导入密钥，与[wrapKeyItem](js-apis-huks.md#hukswrapkeyitem20)对应。使用Promise异步回调。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，指定导入密钥的密钥别名 |
| params | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于指定导入密钥时的加密类型。 |
| wrappedKey | Uint8Array | 是 | 加密导出密钥的密文。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |
| 12000015 | Failed to obtain the security information via UserIAM. |
| 12000018 | the input parameter is invalid. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. let wrapKeyProperties: Array<huks.HuksParam> = [];
4. let wrapKeyOptions: huks.HuksOptions = {
5. properties: wrapKeyProperties,
6. };

8. /* keyAlias要和wrapKeyItem一致, wrappedKey在wrapKeyItem后获取 */
9. let keyAlias = "testWrapKey";
10. let wrappedKey: Uint8Array;

12. async function testUnwrapKey(){
13. await huks.unwrapKeyItem(keyAlias, wrapKeyOptions, wrappedKey)
14. .then((data) => {
15. console.info(`promise: unwrapKeyItem success`);
16. })
17. .catch((error: Error) => {
18. console.error(`promise: unwrapKeyItem failed`);
19. });
20. }
```

## huks.getKeyItemProperties9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

getKeyItemProperties(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

获取密钥属性，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。不返回err值时表示接口使用成功，其他时为错误。properties：返回值为生成密钥时所需参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.getKeyItemProperties(keyAlias, emptyOptions, (error, data) => {
9. if (error) {
10. console.error(`callback: getKeyItemProperties failed`);
11. } else {
12. console.info(`callback: getKeyItemProperties success, data = ${JSON.stringify(data)}`);
13. }
14. });
```

## huks.getKeyItemProperties9+

支持设备PhonePC/2in1TabletTVWearable

getKeyItemProperties(keyAlias: string, options: HuksOptions) : Promise<HuksReturnResult>

获取密钥属性，使用Promise回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。当调用成功时，HuksReturnResult的properties成员非空，为生成密钥时所需参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.getKeyItemProperties(keyAlias, emptyOptions)
9. .then ((data) => {
10. console.info(`promise: getKeyItemProperties success, data = ${JSON.stringify(data)}`);
11. });
```

## huks.isKeyItemExist9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

isKeyItemExist(keyAlias: string, options: HuksOptions, callback: AsyncCallback<boolean>) : void

判断密钥是否存在，使用Callback回调异步返回结果。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需查询密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。密钥存在时，data为true；密钥不存在时，err中的错误码为12000011，并附带对应错误描述。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.isKeyItemExist(keyAlias, emptyOptions, (error, data) => {
9. if (error) {
10. console.error(`callback: isKeyItemExist failed`);
11. } else {
12. if (data) {
13. console.info(`keyAlias:${keyAlias} is existed!`)
14. } else {
15. console.error(`find key failed`)
16. }
17. }
18. });
```

## huks.isKeyItemExist9+

支持设备PhonePC/2in1TabletTVWearable

isKeyItemExist(keyAlias: string, options: HuksOptions) : Promise<boolean>

判断密钥是否存在，使用Promise回调异步返回结果。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需查询密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。密钥存在时，可通过then进行密钥存在后的相关处理，若不存在，可通过error处理密钥不存在后的相关业务操作。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. /* 此处options选择emptyOptions来传空 */
4. let keyAlias = 'keyAlias';
5. let emptyOptions: huks.HuksOptions = {
6. properties: []
7. };

9. huks.isKeyItemExist(keyAlias, emptyOptions).then((data) => {
10. console.info(`keyAlias:${keyAlias} is existed!`)
11. });
```

## huks.hasKeyItem11+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

hasKeyItem(keyAlias: string, options: HuksOptions, callback: AsyncCallback<boolean>) : void

判断密钥是否存在，使用Callback回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需查询密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。若密钥存在，data为true，若密钥不存在，data为false。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };

8. huks.hasKeyItem(keyAlias, emptyOptions, (error, data) => {
9. if (error) {
10. console.error(`callback: hasKeyItem failed`);
11. } else {
12. if (data) {
13. console.info(`keyAlias:${keyAlias} is existed!`)
14. } else {
15. console.error(`find key failed`)
16. }
17. }
18. });
```

## huks.hasKeyItem11+

支持设备PhonePC/2in1TabletTVWearable

hasKeyItem(keyAlias: string, options: HuksOptions) : Promise<boolean>

判断密钥是否存在，使用Promise回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG，如使用[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)指定需查询密钥的安全级别，  可传空，当API version ≥ 12时，传空默认为CE，当API version ＜ 12时，传空默认为DE。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。若密钥存在，返回值为true，若密钥不存在，返回值为false。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';

3. /* 此处options选择emptyOptions来传空 */
4. let keyAlias = 'keyAlias';
5. let emptyOptions: huks.HuksOptions = {
6. properties: []
7. };

9. huks.hasKeyItem(keyAlias, emptyOptions).then((data) => {
10. if (data) {
11. console.info(`keyAlias:${keyAlias} is existed!`)
12. } else {
13. console.info(`find key failed!`)
14. }
15. });
```

## huks.initSession9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

initSession(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksSessionHandle>) : void

initSession操作密钥接口，使用Callback回调异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | initSession操作密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | initSession操作的参数集合。 |
| callback | AsyncCallback<[HuksSessionHandle](js-apis-huks.md#hukssessionhandle9)> | 是 | 回调函数。将initSession操作返回的handle添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000010 | the number of sessions has reached limit. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

## huks.initSession9+

支持设备PhonePC/2in1TabletTVWearable

initSession(keyAlias: string, options: HuksOptions) : Promise<HuksSessionHandle>

initSession操作密钥接口，使用Promise方式异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | initSession操作密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | initSession参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksSessionHandle](js-apis-huks.md#hukssessionhandle9)> | Promise对象。将initSession操作返回的handle添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000010 | the number of sessions has reached limit. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

## huks.updateSession9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

updateSession(handle: number, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

updateSession操作密钥接口，使用Callback回调异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | updateSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | updateSession的参数集合。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。将updateSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

## huks.updateSession9+

支持设备PhonePC/2in1TabletTVWearable

updateSession(handle: number, options: HuksOptions, token: Uint8Array, callback: AsyncCallback<HuksReturnResult>) : void

updateSession操作密钥接口，使用Callback回调异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | updateSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | updateSession操作的参数集合。 |
| token | Uint8Array | 是 | 密钥[二次认证密钥访问控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/huks-identity-authentication-overview#二次认证密钥访问控制)的用户鉴权证明(AuthToken)。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。将updateSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

## huks.updateSession9+

支持设备PhonePC/2in1TabletTVWearable

updateSession(handle: number, options: HuksOptions, token?: Uint8Array) : Promise<HuksReturnResult>

updateSession操作密钥接口，使用Promise方式异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | updateSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | updateSession操作的参数集合。 |
| token | Uint8Array | 否 | 密钥[二次认证密钥访问控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/huks-identity-authentication-overview#二次认证密钥访问控制)的用户鉴权证明(AuthToken)，不填表示不进行二次认证密钥访问控制。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象。将updateSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

## huks.finishSession9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

finishSession(handle: number, options: HuksOptions, callback: AsyncCallback<HuksReturnResult>) : void

finishSession操作密钥接口，使用Callback回调异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | finishSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | finishSession的参数集合。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。将finishSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |
| 12000017 | The key with same alias is already exist. |

## huks.finishSession9+

支持设备PhonePC/2in1TabletTVWearable

finishSession(handle: number, options: HuksOptions, token: Uint8Array, callback: AsyncCallback<HuksReturnResult>) : void

finishSession操作密钥接口，使用Callback回调异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | finishSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | finishSession的参数集合。 |
| token | Uint8Array | 是 | 密钥[二次认证密钥访问控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/huks-identity-authentication-overview#二次认证密钥访问控制)的用户鉴权证明(AuthToken)。 |
| callback | AsyncCallback<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | 是 | 回调函数。将finishSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |
| 12000017 | The key with same alias is already exist. |

## huks.finishSession9+

支持设备PhonePC/2in1TabletTVWearable

finishSession(handle: number, options: HuksOptions, token?: Uint8Array) : Promise<HuksReturnResult>

finishSession操作密钥接口，使用Promise方式异步返回结果。huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | finishSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | finishSession操作的参数集合。 |
| token | Uint8Array | 否 | 密钥[二次认证密钥访问控制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/huks-identity-authentication-overview#二次认证密钥访问控制)的用户鉴权证明(AuthToken)，不填表示不进行二次认证密钥访问控制。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksReturnResult](js-apis-huks.md#huksreturnresult9)> | Promise对象，用于获取异步返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000001 | algorithm mode is not supported. |
| 12000002 | algorithm param is missing. |
| 12000003 | algorithm param is invalid. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000007 | this credential is already invalidated permanently. |
| 12000008 | verify auth token failed. |
| 12000009 | auth token is already timeout. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |
| 12000017 | The key with same alias is already exist. |

## huks.abortSession9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

abortSession(handle: number, options: HuksOptions, callback: AsyncCallback<void>) : void

abortSession操作密钥接口，使用Callback回调异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | abortSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | abortSession操作的参数集合。 |
| callback | AsyncCallback<void> | 是 | 回调函数。将abortSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用，当
3. * huks.initSession和huks.updateSession
4. * 以及huks.finishSession操作中的任一阶段发生错误时，
5. * 都需要调用huks.abortSession来终止密钥的使用。
6. *
7. * 以下以RSA2048密钥的callback功能使用为例
8. */

10. let keyAlias = "HuksDemoRSA";
11. let properties: Array<huks.HuksParam> = []
12. let options: huks.HuksOptions = {
13. properties: properties,
14. inData: new Uint8Array(0)
15. };
16. let handle: number = 0;
17. async function huksAbort() {
18. properties[0] = {
19. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
20. value: huks.HuksKeyAlg.HUKS_ALG_RSA
21. };
22. properties[1] = {
23. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
24. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
25. };
26. properties[2] = {
27. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
28. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT
29. };
30. properties[3] = {
31. tag: huks.HuksTag.HUKS_TAG_PADDING,
32. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS1_V1_5
33. };
34. properties[4] = {
35. tag: huks.HuksTag.HUKS_TAG_DIGEST,
36. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
37. };
38. properties[5] = {
39. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
40. value: huks.HuksCipherMode.HUKS_MODE_ECB,
41. }

43. huks.generateKeyItem(keyAlias, options, (error, data) => {
44. if (error) {
45. console.error(`callback: generateKeyItem failed`);
46. } else {
47. console.info(`callback: generateKeyItem success`);
48. huks.initSession(keyAlias, options, (error, data) => { // 以initSession阶段进行abortSession为例。
49. if (error) {
50. console.error(`callback: initSession failed`);
51. } else {
52. console.info(`callback: initSession success, data = ${JSON.stringify(data)}`);
53. handle = data.handle;
54. huks.abortSession(handle, options, (error, data) => {
55. if (error) {
56. console.error(`callback: abortSession failed`);
57. } else {
58. console.info(`callback: abortSession success`);
59. }
60. });
61. }
62. });
63. }
64. });
65. }
```

## huks.abortSession9+

支持设备PhonePC/2in1TabletTVWearable

abortSession(handle: number, options: HuksOptions) : Promise<void>;

abortSession操作密钥接口，使用Promise方式异步返回结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | abortSession操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | abortSession操作的参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。将abortSession操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | api is not supported. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000006 | error occurred in crypto engine. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* huks.initSession, huks.updateSession, huks.finishSession为三段式接口，需要一起使用，当
3. * huks.initSession和huks.updateSession
4. * 以及huks.finishSession操作中的任一阶段发生错误时，
5. * 都需要调用huks.abortSession来终止密钥的使用。
6. *
7. * 以下以RSA2048密钥的promise功能使用为例
8. */

10. function stringToUint8Array(str: string) {
11. let arr: number[] = [];
12. for (let i = 0, j = str.length; i < j; ++i) {
13. arr.push(str.charCodeAt(i));
14. }
15. let tmpUint8Array = new Uint8Array(arr);
16. return tmpUint8Array;
17. }

19. let keyAlias = "HuksDemoRSA";
20. let properties: Array<huks.HuksParam> = []
21. let options: huks.HuksOptions = {
22. properties: properties,
23. inData: new Uint8Array(0)
24. };
25. let handle: number = 0;

27. async function generateKey() {
28. properties[0] = {
29. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
30. value: huks.HuksKeyAlg.HUKS_ALG_RSA
31. };
32. properties[1] = {
33. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
34. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
35. };
36. properties[2] = {
37. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
38. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT
39. };
40. properties[3] = {
41. tag: huks.HuksTag.HUKS_TAG_PADDING,
42. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS1_V1_5
43. };
44. properties[4] = {
45. tag: huks.HuksTag.HUKS_TAG_DIGEST,
46. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
47. };
48. properties[5] = {
49. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
50. value: huks.HuksCipherMode.HUKS_MODE_ECB,
51. }

53. await huks.generateKeyItem(keyAlias, options)
54. .then((data) => {
55. console.info(`promise: generateKeyItem success`);
56. });
57. }

59. async function huksInit() {
60. console.info('enter huksInit');
61. await huks.initSession(keyAlias, options)
62. .then((data) => {
63. console.info(`promise: initSession success, data = ${JSON.stringify(data)}`);
64. handle = data.handle;
65. });
66. }

68. async function huksUpdate() {
69. console.info('enter huksUpdate');
70. options.inData = stringToUint8Array("huksHmacTest");
71. await huks.updateSession(handle, options)
72. .then((data) => {
73. console.info(`promise: updateSession success, data = ${JSON.stringify(data)}`);
74. });
75. }

77. async function huksFinish() {
78. console.info('enter huksFinish');
79. options.inData = new Uint8Array(0);
80. await huks.finishSession(handle, options)
81. .then((data) => {
82. console.info(`promise: finishSession success, data = ${JSON.stringify(data)}`);
83. });
84. }

86. async function huksAbort() {
87. console.info('enter huksAbort');
88. await huks.abortSession(handle, options)
89. .then((data) => {
90. console.info(`promise: abortSession success`);
91. });
92. }

94. async function testAbort() {
95. await generateKey();
96. await huksInit(); // 以initSession阶段进行abortSession为例。
97. await huksAbort();
98. }
```

## huks.listAliases12+

支持设备PhonePC/2in1TabletTVWearable

listAliases(options: HuksOptions): Promise<HuksListAliasesReturnResult>;

查询密钥别名集接口，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | listAliases操作的参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksListAliasesReturnResult](js-apis-huks.md#hukslistaliasesreturnresult12)> | Promise对象。将listAliases操作的结果添加到回调函数中。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 12000004 | operating file failed. |
| 12000005 | IPC communication failed. |
| 12000012 | Device environment or input parameter abnormal. |
| 12000014 | memory is insufficient. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit'

3. async function testListAliases() {
4. let queryProperties: Array<huks.HuksParam> = [
5. {
6. tag: huks.HuksTag.HUKS_TAG_AUTH_STORAGE_LEVEL,
7. value: huks.HuksAuthStorageLevel.HUKS_AUTH_STORAGE_LEVEL_DE
8. }
9. ];
10. let queryOptions: huks.HuksOptions = {
11. properties: queryProperties
12. };

14. let result: huks.HuksListAliasesReturnResult = await huks.listAliases(queryOptions);
15. console.info(`promise: listAliases success`);
16. }
```

## HuksExceptionErrCode9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示错误码的枚举以及对应的错误信息，错误码表示错误类型，错误信息展示错误详情。

关于错误码的具体信息，可在[通用错误码](errorcode-universal.md)和[HUKS错误码](errorcode-huks.md)中查看。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_ERR_CODE_PERMISSION_FAIL | 201 | 权限错误导致失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_NOT_SYSTEM_APP12+ | 202 | 非系统应用不可以调用系统API。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_ILLEGAL_ARGUMENT | 401 | 参数错误导致失败。可能原因：1. 必选参数未指定。2. 参数类型不正确。3. 参数校验失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_NOT_SUPPORTED_API | 801 | 不支持的API。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_FEATURE_NOT_SUPPORTED | 12000001 | 不支持的功能/特性。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_MISSING_CRYPTO_ALG_ARGUMENT | 12000002 | 缺少密钥算法参数。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_INVALID_CRYPTO_ALG_ARGUMENT | 12000003 | 无效密钥算法参数。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_FILE_OPERATION_FAIL | 12000004 | 文件操作失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_COMMUNICATION_FAIL | 12000005 | 通信失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_CRYPTO_FAIL | 12000006 | 算法库操作失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_KEY_AUTH_PERMANENTLY_INVALIDATED | 12000007 | 密钥访问失败-密钥访问失效。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_KEY_AUTH_VERIFY_FAILED | 12000008 | 密钥访问失败-密钥认证失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_KEY_AUTH_TIME_OUT | 12000009 | 密钥访问失败-密钥访问超时。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_SESSION_LIMIT | 12000010 | 密钥操作会话数已达上限。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_ITEM_NOT_EXIST | 12000011 | 目标对象不存在。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_EXTERNAL_ERROR | 12000012 | 外部错误。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_CREDENTIAL_NOT_EXIST | 12000013 | 缺失所需凭据。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_INSUFFICIENT_MEMORY | 12000014 | 内存不足。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_CALL_SERVICE_FAILED | 12000015 | 调用其他系统服务失败。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_DEVICE_PASSWORD_UNSET11+ | 12000016 | 需要锁屏密码但未设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_ERR_CODE_KEY_ALREADY_EXIST20+ | 12000017 | 同名密钥已存在。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ERR_CODE_INVALID_ARGUMENT20+ | 12000018 | 输入参数非法。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |

## HuksKeyPurpose

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥用途。

一个密钥仅能用于单类用途，不能既用于加解密又用于签名验签。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_KEY_PURPOSE_ENCRYPT | 1 | 表示密钥用于对明文进行加密操作。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_KEY_PURPOSE_DECRYPT | 2 | 表示密钥用于对密文进行解密操作。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_KEY_PURPOSE_SIGN | 4 | 表示密钥用于对数据进行签名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_VERIFY | 8 | 表示密钥用于验证签名后的数据。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_DERIVE | 16 | 表示密钥用于派生密钥。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_WRAP | 32 | 表示密钥用于加密导出。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_UNWRAP | 64 | 表示密钥加密导入。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_MAC | 128 | 表示密钥用于生成mac消息验证码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_KEY_PURPOSE_AGREE | 256 | 表示密钥用于进行密钥协商。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |

## HuksKeyDigest

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示摘要算法。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 8-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_DIGEST_NONE | 0 | 表示无摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_MD5 | 1 | 表示MD5摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_SM39+ | 2 | 表示SM3摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_DIGEST_SHA1 | 10 | 表示SHA1摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_SHA224 | 11 | 表示SHA224摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_SHA256 | 12 | 表示SHA256摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_SHA384 | 13 | 表示SHA384摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DIGEST_SHA512 | 14 | 表示SHA512摘要算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |

## HuksKeyPadding

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示补齐算法。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_PADDING_NONE | 0 | 表示不使用补齐算法。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_PADDING_OAEP | 1 | 表示使用OAEP补齐算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_PADDING_PSS | 2 | 表示使用PSS补齐算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_PADDING_PKCS1_V1_5 | 3 | 表示使用PKCS1_V1_5补齐算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_PADDING_PKCS5 | 4 | 表示使用PKCS5补齐算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_PADDING_PKCS7 | 5 | 表示使用PKCS7补齐算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_PADDING_ISO_IEC_9796_212+ | 6 | 表示使用ISO_IEC_9796_2填充算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_PADDING_ISO_IEC_9797_112+ | 7 | 表示使用ISO_IEC_9797_1填充算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |

## HuksCipherMode

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示加密模式。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_MODE_ECB | 1 | 表示使用ECB加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_MODE_CBC | 2 | 表示使用CBC加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_MODE_CTR | 3 | 表示使用CTR加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_MODE_OFB | 4 | 表示使用OFB加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_MODE_CFB12+ | 5 | 表示使用CFB加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_MODE_CCM | 31 | 表示使用CCM加密模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_MODE_GCM | 32 | 表示使用GCM加密模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |

## HuksKeySize

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥长度。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_RSA_KEY_SIZE_512 | 512 | 表示使用RSA算法的密钥长度为512bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_RSA_KEY_SIZE_768 | 768 | 表示使用RSA算法的密钥长度为768bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_RSA_KEY_SIZE_1024 | 1024 | 表示使用RSA算法的密钥长度为1024bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_RSA_KEY_SIZE_2048 | 2048 | 表示使用RSA算法的密钥长度为2048bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_RSA_KEY_SIZE_3072 | 3072 | 表示使用RSA算法的密钥长度为3072bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_RSA_KEY_SIZE_4096 | 4096 | 表示使用RSA算法的密钥长度为4096bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ECC_KEY_SIZE_224 | 224 | 表示使用ECC算法的密钥长度为224bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ECC_KEY_SIZE_256 | 256 | 表示使用ECC算法的密钥长度为256bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ECC_KEY_SIZE_384 | 384 | 表示使用ECC算法的密钥长度为384bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ECC_KEY_SIZE_521 | 521 | 表示使用ECC算法的密钥长度为521bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_AES_KEY_SIZE_128 | 128 | 表示使用AES算法的密钥长度为128bit。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_AES_KEY_SIZE_192 | 192 | 表示使用AES算法的密钥长度为192bit。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_AES_KEY_SIZE_256 | 256 | 表示使用AES算法的密钥长度为256bit。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_AES_KEY_SIZE_512(deprecated) | 512 | 表示使用AES算法的密钥长度为512bit。从API version 11开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_CURVE25519_KEY_SIZE_256 | 256 | 表示使用CURVE25519算法的密钥长度为256bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DH_KEY_SIZE_2048 | 2048 | 表示使用DH算法的密钥长度为2048bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DH_KEY_SIZE_3072 | 3072 | 表示使用DH算法的密钥长度为3072bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_DH_KEY_SIZE_4096 | 4096 | 表示使用DH算法的密钥长度为4096bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_SM2_KEY_SIZE_2569+ | 256 | 表示SM2算法的密钥长度为256bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_SM4_KEY_SIZE_1289+ | 128 | 表示SM4算法的密钥长度为128bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_DES_KEY_SIZE_6412+ | 64 | 表示DES算法的密钥长度为64bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_3DES_KEY_SIZE_12812+ | 128 | 表示3DES算法的密钥长度为128bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_3DES_KEY_SIZE_19212+ | 192 | 表示3DES算法的密钥长度为192bit。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |

## HuksKeyAlg

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥使用的算法。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_ALG_RSA | 1 | 表示使用RSA算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_ECC | 2 | 表示使用ECC算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_DSA | 3 | 表示使用DSA算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_AES | 20 | 表示使用AES算法。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ALG_HMAC | 50 | 表示使用HMAC算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_HKDF | 51 | 表示使用HKDF算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_PBKDF2 | 52 | 表示使用PBKDF2算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_ECDH | 100 | 表示使用ECDH算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_X25519 | 101 | 表示使用X25519算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_ED25519 | 102 | 表示使用ED25519算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_DH | 103 | 表示使用DH算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_ALG_SM29+ | 150 | 表示使用SM2算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_ALG_SM39+ | 151 | 表示使用SM3算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_ALG_SM49+ | 152 | 表示使用SM4算法。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_ALG_DES12+ | 160 | 表示使用DES算法（API 12开始支持轻量级智能穿戴，API 18开始支持手机、平板、PC/2in1设备、TV、智能穿戴）。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ALG_3DES12+ | 161 | 表示使用3DES算法（API 12开始支持轻量级智能穿戴，API 18开始支持手机、平板、PC/2in1设备、TV、智能穿戴）。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_ALG_CMAC12+ | 162 | 表示使用CMAC算法（API 12开始支持轻量级智能穿戴，API 18开始支持手机、平板、PC/2in1设备、TV、智能穿戴）。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |

## HuksKeyGenerateType

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示生成密钥的类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 8-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_KEY_GENERATE_TYPE_DEFAULT | 0 | 默认生成的密钥。 |
| HUKS_KEY_GENERATE_TYPE_DERIVE | 1 | 派生生成的密钥。 |
| HUKS_KEY_GENERATE_TYPE_AGREE | 2 | 协商生成的密钥。 |

## HuksKeyFlag

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥的产生方式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_KEY_FLAG_IMPORT_KEY | 1 | 表示通过导入公钥接口导入的密钥。 |
| HUKS_KEY_FLAG_GENERATE_KEY | 2 | 表示通过生成密钥接口生成的密钥。 |
| HUKS_KEY_FLAG_AGREE_KEY | 3 | 表示通过生成密钥协商接口生成的密钥。 |
| HUKS_KEY_FLAG_DERIVE_KEY | 4 | 表示通过生成密钥派生接口生成的密钥。 |

## HuksKeyStorageType

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥存储方式。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_STORAGE_TEMP(deprecated) | 0 | 表示通过本地直接管理密钥。  > **说明：** 从API version 10开始废弃，由于开发者正常使用密钥管理过程中并不需要使用此TAG，故无替代接口。针对密钥派生场景，可使用HUKS_STORAGE_ONLY_USED_IN_HUKS 与 HUKS_STORAGE_KEY_EXPORT_ALLOWED。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_STORAGE_PERSISTENT(deprecated) | 1 | 表示通过HUKS service管理密钥。  > **说明：** 从API version 10开始废弃，由于开发者正常使用密钥管理过程中并不需要使用此TAG，故无替代接口。针对密钥派生场景，可使用HUKS_STORAGE_ONLY_USED_IN_HUKS 与 HUKS_STORAGE_KEY_EXPORT_ALLOWED。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_STORAGE_ONLY_USED_IN_HUKS10+ | 2 | 表示主密钥派生的密钥存储于huks中，由HUKS进行托管。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension10-11 |
| HUKS_STORAGE_KEY_EXPORT_ALLOWED10+ | 3 | 表示主密钥派生的密钥直接导出给业务方，HUKS不对其进行托管服务。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension10-11 |

## HuksSendType

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示发送Tag的方式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 8-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_SEND_TYPE_ASYNC | 0 | 表示异步发送TAG。 |
| HUKS_SEND_TYPE_SYNC | 1 | 表示同步发送TAG。 |

## HuksUnwrapSuite9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示导入加密密钥的算法套件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_UNWRAP_SUITE_X25519_AES_256_GCM_NOPADDING | 1 | 导入加密密钥时，X25519密钥协商后使用AES-256 GCM加密。 |
| HUKS_UNWRAP_SUITE_ECDH_AES_256_GCM_NOPADDING | 2 | 导入加密密钥时，ECDH密钥协商后使用AES-256 GCM加密。 |

## HuksImportKeyType9+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示导入密钥的密钥类型，默认为导入公钥，导入对称密钥时不需要该字段。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 9-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_KEY_TYPE_PUBLIC_KEY | 0 | 表示导入的密钥类型为公钥。 |
| HUKS_KEY_TYPE_PRIVATE_KEY | 1 | 表示导入的密钥类型为私钥。 |
| HUKS_KEY_TYPE_KEY_PAIR | 2 | 表示导入的密钥类型为公私钥对。 |

## HuksRsaPssSaltLenType10+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示Rsa在签名验签、padding为pss时需指定的salt_len类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 10-11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_RSA_PSS_SALT_LEN_DIGEST | 0 | 表示以摘要长度设置salt_len。 |
| HUKS_RSA_PSS_SALT_LEN_MAX | 1 | 表示以最大长度设置salt_len。 |

## HuksUserAuthType9+

支持设备PhonePC/2in1TabletTVWearable

表示用户认证类型。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_USER_AUTH_TYPE_FINGERPRINT | 1 << 0 | 表示用户认证类型为指纹。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| HUKS_USER_AUTH_TYPE_FACE | 1 << 1 | 表示用户认证类型为人脸。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| HUKS_USER_AUTH_TYPE_PIN | 1 << 2 | 表示用户认证类型为PIN码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| HUKS_USER_AUTH_TYPE_TUI_PIN20+ | 1 << 5 | 表示用户认证类型为TUI PIN码。 |

## HuksUserAuthMode12+

支持设备PhonePC/2in1TabletTVWearable

表示用户认证模式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_USER_AUTH_MODE_LOCAL | 0 | 本地认证模式。 |
| HUKS_USER_AUTH_MODE_COAUTH | 1 | 跨端协同认证模式。 |

## HuksAuthAccessType9+

支持设备PhonePC/2in1TabletTVWearable

表示安全访问控制类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_AUTH_ACCESS_INVALID_CLEAR_PASSWORD | 1 << 0 | 表示安全访问控制类型为清除密码后密钥无效。 |
| HUKS_AUTH_ACCESS_INVALID_NEW_BIO_ENROLL | 1 << 1 | 表示安全访问控制类型为新录入生物特征后密钥无效。 |
| HUKS_AUTH_ACCESS_ALWAYS_VALID11+ | 1 << 2 | 表示安全访问控制类型为该密钥总是有效。 |

## HuksChallengeType9+

支持设备PhonePC/2in1TabletTVWearable

表示密钥使用时生成challenge的类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_CHALLENGE_TYPE_NORMAL | 0 | 表示challenge为普通类型，默认32字节。 |
| HUKS_CHALLENGE_TYPE_CUSTOM | 1 | 表示challenge为用户自定义类型。支持使用多个密钥仅一次认证。 |
| HUKS_CHALLENGE_TYPE_NONE | 2 | 表示免challenge类型。 |

## HuksChallengePosition9+

支持设备PhonePC/2in1TabletTVWearable

表示challenge类型为用户自定义类型时，生成的challenge有效长度仅为8字节连续的数据，且仅支持4种位置。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_CHALLENGE_POS_0 | 0 | 表示0~7字节为当前密钥的有效challenge。 |
| HUKS_CHALLENGE_POS_1 | 1 | 表示8~15字节为当前密钥的有效challenge。 |
| HUKS_CHALLENGE_POS_2 | 2 | 表示16~23字节为当前密钥的有效challenge。 |
| HUKS_CHALLENGE_POS_3 | 3 | 表示24~31字节为当前密钥的有效challenge。 |

## HuksSecureSignType9+

支持设备PhonePC/2in1TabletTVWearable

表示生成或导入密钥时，指定该密钥的签名类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Extension

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_SECURE_SIGN_WITH_AUTHINFO | 1 | 表示签名类型为携带认证信息。生成或导入密钥时指定该字段，则在使用密钥进行签名时，对待签名的数据添加认证信息后进行签名。  **注意**：携带的认证信息包含身份信息，开发者需在其隐私声明中对此身份信息的使用目的、存留策略和销毁方式进行说明。 |

## HuksAuthStorageLevel11+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示生成或导入密钥时，指定该密钥的存储安全等级。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

API version 11系统能力为SystemCapability.Security.Huks.Extension；从API version 12开始为SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_AUTH_STORAGE_LEVEL_DE | 0 | 表示密钥仅在开机后可访问。 |
| HUKS_AUTH_STORAGE_LEVEL_CE | 1 | 表示密钥仅在首次解锁后可访问。 |
| HUKS_AUTH_STORAGE_LEVEL_ECE | 2 | 表示密钥仅在解锁状态时可访问。 |

## HuksKeyWrapType20+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示密钥加密类型（加密导出或导入密钥）的枚举。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_KEY_WRAP_TYPE_HUK_BASED | 2 | 硬件唯一密钥加密类型。 |

## HuksTagType

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示Tag的数据类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_TAG_TYPE_INVALID | 0 << 28 | 表示非法的Tag类型。 |
| HUKS_TAG_TYPE_INT | 1 << 28 | 表示该Tag的数据类型为int类型的number。 |
| HUKS_TAG_TYPE_UINT | 2 << 28 | 表示该Tag的数据类型为uint类型的number。 |
| HUKS_TAG_TYPE_ULONG | 3 << 28 | 表示该Tag的数据类型为bigint。 |
| HUKS_TAG_TYPE_BOOL | 4 << 28 | 表示该Tag的数据类型为boolean。 |
| HUKS_TAG_TYPE_BYTES | 5 << 28 | 表示该Tag的数据类型为Uint8Array。 |

## HuksTag

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示调用参数的Tag。

**系统能力：** SystemCapability.Security.Huks.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_TAG_INVALID(deprecated) | HuksTagType.HUKS_TAG_TYPE_INVALID | 0 | 表示非法的Tag。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_ALGORITHM | HuksTagType.HUKS_TAG_TYPE_UINT | 1 | 表示算法的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_PURPOSE | HuksTagType.HUKS_TAG_TYPE_UINT | 2 | 表示密钥用途的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_KEY_SIZE | HuksTagType.HUKS_TAG_TYPE_UINT | 3 | 表示密钥长度的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_DIGEST | HuksTagType.HUKS_TAG_TYPE_UINT | 4 | 表示摘要算法的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_PADDING | HuksTagType.HUKS_TAG_TYPE_UINT | 5 | 表示填充模式的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_BLOCK_MODE | HuksTagType.HUKS_TAG_TYPE_UINT | 6 | 表示加密模式的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_KEY_TYPE | HuksTagType.HUKS_TAG_TYPE_UINT | 7 | 表示密钥类型的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_ASSOCIATED_DATA | HuksTagType.HUKS_TAG_TYPE_BYTES | 8 | 表示附加身份验证数据的Tag。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_NONCE | HuksTagType.HUKS_TAG_TYPE_BYTES | 9 | 表示密钥加解密的NONCE字段。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IV | HuksTagType.HUKS_TAG_TYPE_BYTES | 10 | 表示密钥初始化的向量。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_INFO | HuksTagType.HUKS_TAG_TYPE_BYTES | 11 | 表示密钥派生时的info。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_SALT | HuksTagType.HUKS_TAG_TYPE_BYTES | 12 | 表示密钥派生时的盐值。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_PWD(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 13 | 表示密钥派生时的password。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_ITERATION | HuksTagType.HUKS_TAG_TYPE_UINT | 14 | 表示密钥派生时的迭代次数。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_KEY_GENERATE_TYPE | HuksTagType.HUKS_TAG_TYPE_UINT | 15 | 表示生成密钥类型的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_DERIVE_MAIN_KEY(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 16 | 表示密钥派生时的主密钥。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_DERIVE_FACTOR(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 17 | 表示密钥派生时的派生因子。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_DERIVE_ALG(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 18 | 表示密钥派生时的算法类型。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_AGREE_ALG | HuksTagType.HUKS_TAG_TYPE_UINT | 19 | 表示密钥协商时的算法类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_AGREE_PUBLIC_KEY_IS_KEY_ALIAS | HuksTagType.HUKS_TAG_TYPE_BOOL | 20 | 表示密钥协商时的公钥别名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_AGREE_PRIVATE_KEY_ALIAS | HuksTagType.HUKS_TAG_TYPE_BYTES | 21 | 表示密钥协商时的私钥别名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_AGREE_PUBLIC_KEY | HuksTagType.HUKS_TAG_TYPE_BYTES | 22 | 表示密钥协商时的公钥。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_KEY_ALIAS | HuksTagType.HUKS_TAG_TYPE_BYTES | 23 | 表示密钥别名。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_DERIVE_KEY_SIZE | HuksTagType.HUKS_TAG_TYPE_UINT | 24 | 表示派生密钥的大小。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_IMPORT_KEY_TYPE9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 25 | 表示导入的密钥类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_TAG_UNWRAP_ALGORITHM_SUITE9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 26 | 表示导入加密密钥的套件。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension9-11 |
| HUKS_TAG_DERIVED_AGREED_KEY_STORAGE_FLAG10+ | HuksTagType.HUKS_TAG_TYPE_UINT |29 | 表示派生密钥/协商密钥的存储类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension10-11 |
| HUKS_TAG_RSA_PSS_SALT_LEN_TYPE10+ | HuksTagType.HUKS_TAG_TYPE_UINT |30 | 表示rsa_pss_salt_length的类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension10-11 |
| HUKS_TAG_ACTIVE_DATETIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 201 | 原为证书业务预留字段，当前证书管理已独立，此字段废弃，不再预留。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ORIGINATION_EXPIRE_DATETIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 202 | 原为证书业务预留字段，当前证书管理已独立，此字段废弃，不再预留。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_USAGE_EXPIRE_DATETIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 203 | 原为证书业务预留字段，当前证书管理已独立，此字段废弃，不再预留。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_CREATION_DATETIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 204 | 原为证书业务预留字段，当前证书管理已独立，此字段废弃，不再预留。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_ALL_USERS | HuksTagType.HUKS_TAG_TYPE_BOOL | 301 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_USER_ID | HuksTagType.HUKS_TAG_TYPE_UINT | 302 | 表示当前密钥属于哪个userID。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_NO_AUTH_REQUIRED | HuksTagType.HUKS_TAG_TYPE_BOOL | 303 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_USER_AUTH_TYPE | HuksTagType.HUKS_TAG_TYPE_UINT | 304 | 表示用户认证类型。从[HuksUserAuthType](js-apis-huks.md#huksuserauthtype9)中选择，需要与安全访问控制类型同时设置。支持同时指定两种用户认证类型，如：安全访问控制类型指定为HUKS_AUTH_ACCESS_INVALID_NEW_BIO_ENROLL时，密钥访问认证类型可以指定以下三种： HUKS_USER_AUTH_TYPE_FACE 、HUKS_USER_AUTH_TYPE_FINGERPRINT、HUKS_USER_AUTH_TYPE_FACE | HUKS_USER_AUTH_TYPE_FINGERPRINT  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_AUTH_TIMEOUT | HuksTagType.HUKS_TAG_TYPE_UINT | 305 | 表示auth token单次有效期。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_AUTH_TOKEN | HuksTagType.HUKS_TAG_TYPE_BYTES | 306 | 用于传入authToken的字段。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_AUTH_ACCESS_TYPE9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 307 | 表示安全访问控制类型。从[HuksAuthAccessType](js-apis-huks.md#huksauthaccesstype9)中选择，需要和用户认证类型同时设置。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_SECURE_SIGN_TYPE9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 308 | 表示生成或导入密钥时，指定该密钥的签名类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_CHALLENGE_TYPE9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 309 | 表示密钥使用时生成的challenge类型。从[HuksChallengeType](js-apis-huks.md#hukschallengetype9)中选择。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_CHALLENGE_POS9+ | HuksTagType.HUKS_TAG_TYPE_UINT | 310 | 表示challenge类型为用户自定义类型时，huks产生的challenge有效长度仅为8字节连续的数据。从[HuksChallengePosition](js-apis-huks.md#hukschallengeposition9)中选择。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_AUTH_PURPOSE10+ | HuksTagType.HUKS_TAG_TYPE_UINT |311 | 表示密钥认证用途的tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_AUTH_STORAGE_LEVEL11+ | HuksTagType.HUKS_TAG_TYPE_UINT |316 | 表示密钥存储安全等级的tag。从[HuksAuthStorageLevel](js-apis-huks.md#huksauthstoragelevel11)中选择。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_USER_AUTH_MODE12+ | HuksTagType.HUKS_TAG_TYPE_UINT | 319 | 表示用户认证模式。从[HuksUserAuthMode](js-apis-huks.md#huksuserauthmode12)中选择。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_CHALLENGE | HuksTagType.HUKS_TAG_TYPE_BYTES | 501 | 表示attestation时的挑战值。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_APPLICATION_ID | HuksTagType.HUKS_TAG_TYPE_BYTES | 502 | 表示attestation时拥有该密钥的application的Id。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_BRAND(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 503 | 表示设备的品牌。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_DEVICE(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 504 | 表示设备的设备ID。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_PRODUCT(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 505 | 表示设备的产品名。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_SERIAL(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 506 | 表示设备的SN号。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_IMEI(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 507 | 表示设备的IMEI号。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_MEID(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 508 | 表示设备的MEID号。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_MANUFACTURER(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 509 | 表示设备的制造商。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_MODEL(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 510 | 表示设备的型号。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_ALIAS | HuksTagType.HUKS_TAG_TYPE_BYTES | 511 | 表示attestation时的密钥别名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_SOCID(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 512 | 表示设备的SOCID。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_UDID(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 513 | 表示设备的UDID。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_SEC_LEVEL_INFO | HuksTagType.HUKS_TAG_TYPE_BYTES | 514 | 表示attestation时的安全凭据。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ATTESTATION_ID_VERSION_INFO | HuksTagType.HUKS_TAG_TYPE_BYTES | 515 | 表示attestation时的版本号。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_OVERRIDE20+ | HuksTagType.HUKS_TAG_TYPE_BOOL | 520 | 表示是否覆写同名密钥。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IS_KEY_ALIAS | HuksTagType.HUKS_TAG_TYPE_BOOL | 1001 | 表示是否使用生成key时传入的别名的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_KEY_STORAGE_FLAG | HuksTagType.HUKS_TAG_TYPE_UINT | 1002 | 表示密钥存储方式的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IS_ALLOWED_WRAP | HuksTagType.HUKS_TAG_TYPE_BOOL | 1003 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_KEY_WRAP_TYPE | HuksTagType.HUKS_TAG_TYPE_UINT | 1004 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_KEY_AUTH_ID | HuksTagType.HUKS_TAG_TYPE_BYTES | 1005 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_ROLE | HuksTagType.HUKS_TAG_TYPE_UINT | 1006 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_KEY_FLAG | HuksTagType.HUKS_TAG_TYPE_UINT | 1007 | 表示密钥标志的Tag。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IS_ASYNCHRONIZED | HuksTagType.HUKS_TAG_TYPE_UINT | 1008 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_SECURE_KEY_ALIAS(deprecated) | HuksTagType.HUKS_TAG_TYPE_BOOL | 1009 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_SECURE_KEY_UUID(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 1010 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY_DOMAIN | HuksTagType.HUKS_TAG_TYPE_UINT | 1011 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IS_DEVICE_PASSWORD_SET11+ | HuksTagType.HUKS_TAG_TYPE_BOOL | 1012 | 表示密钥锁屏密码访问控制字段，可限制密钥只有在用户设置了锁屏密码时可用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_PROCESS_NAME(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 10001 | 表示进程名称的Tag。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_PACKAGE_NAME(deprecated) | HuksTagType.HUKS_TAG_TYPE_BYTES | 10002 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_ACCESS_TIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10003 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_USES_TIME(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10004 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_CRYPTO_CTX(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 10005 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_KEY | HuksTagType.HUKS_TAG_TYPE_BYTES | 10006 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_KEY_VERSION(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10007 | 表示密钥版本的Tag。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_PAYLOAD_LEN(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10008 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Extension |
| HUKS_TAG_AE_TAG | HuksTagType.HUKS_TAG_TYPE_BYTES | 10009 | 用于传入GCM模式中的AEAD数据的字段。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_IS_KEY_HANDLE(deprecated) | HuksTagType.HUKS_TAG_TYPE_ULONG | 10010 | 原为预留字段，从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_OS_VERSION(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10101 | 表示操作系统版本的Tag。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_OS_PATCHLEVEL(deprecated) | HuksTagType.HUKS_TAG_TYPE_UINT | 10102 | 表示操作系统补丁级别的Tag。从API version 9开始废弃。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_SYMMETRIC_KEY_DATA | HuksTagType.HUKS_TAG_TYPE_BYTES | 20001 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core |
| HUKS_TAG_ASYMMETRIC_PUBLIC_KEY_DATA | HuksTagType.HUKS_TAG_TYPE_BYTES | 20002 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |
| HUKS_TAG_ASYMMETRIC_PRIVATE_KEY_DATA | HuksTagType.HUKS_TAG_TYPE_BYTES | 20003 | 预留。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.Security.Huks.Core12+  SystemCapability.Security.Huks.Extension8-11 |

## huks.getSdkVersion(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSdkVersion(options: HuksOptions) : string

获取当前系统sdk版本。

说明

从API version 11开始废弃。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象，用于存放sdk版本。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回sdk版本。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions传空 */
3. let emptyOptions: huks.HuksOptions = {
4. properties: []
5. };
6. let result = huks.getSdkVersion(emptyOptions);
```

## huks.generateKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

generateKey(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

生成密钥，使用Callback回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.generateKeyItem9+](js-apis-huks.md#huksgeneratekeyitem9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于存放生成key所需TAG。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。返回HUKS_SUCCESS时表示接口使用成功，其余结果请参考HuksResult进行错误码查询。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以生成RSA512密钥为例 */

4. let keyAlias = 'keyAlias';
5. let properties: Array<huks.HuksParam> = [
6. {
7. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
8. value: huks.HuksKeyAlg.HUKS_ALG_RSA
9. },
10. {
11. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
12. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_512
13. },
14. {
15. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
16. value:
17. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT |
18. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
19. },
20. {
21. tag: huks.HuksTag.HUKS_TAG_PADDING,
22. value: huks.HuksKeyPadding.HUKS_PADDING_OAEP
23. },
24. {
25. tag: huks.HuksTag.HUKS_TAG_DIGEST,
26. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
27. }
28. ];
29. let options: huks.HuksOptions = {
30. properties: properties
31. };
32. huks.generateKey(keyAlias, options, (err, data) => {
33. });
```

## huks.generateKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

generateKey(keyAlias: string, options: HuksOptions) : Promise<HuksResult>

生成密钥，使用Promise方式异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.generateKeyItem9+](js-apis-huks.md#huksgeneratekeyitem9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于存放生成key所需TAG。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以生成ECC256密钥为例 */

4. let keyAlias = 'keyAlias';
5. let properties: Array<huks.HuksParam> = [
6. {
7. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
8. value: huks.HuksKeyAlg.HUKS_ALG_ECC
9. },
10. {
11. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
12. value: huks.HuksKeySize.HUKS_ECC_KEY_SIZE_256
13. },
14. {
15. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
16. value:
17. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_SIGN |
18. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_VERIFY
19. },
20. {
21. tag: huks.HuksTag.HUKS_TAG_DIGEST,
22. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
23. }
24. ];
25. let options: huks.HuksOptions = {
26. properties: properties
27. };
28. let result = huks.generateKey(keyAlias, options);
```

## huks.deleteKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

deleteKey(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

删除密钥，使用Callback回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.deleteKeyItem9+](js-apis-huks.md#huksdeletekeyitem9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应为生成key时传入的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于删除时指定密钥的属性TAG。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.deleteKey(keyAlias, emptyOptions, (err, data) => {
8. });
```

## huks.deleteKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

deleteKey(keyAlias: string, options: HuksOptions) : Promise<HuksResult>

删除密钥，使用Promise方式异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.deleteKeyItem9+](js-apis-huks.md#huksdeletekeyitem9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应为生成key时传入的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于删除时指定密钥的属性TAG。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. import { BusinessError } from "@kit.BasicServicesKit"
3. /* 此处options选择emptyOptions传空 */
4. let keyAlias = 'keyAlias';
5. let emptyOptions: huks.HuksOptions = {
6. properties: []
7. };
8. let result = huks.deleteKey(keyAlias, emptyOptions).then((data) => {
9. console.info('delete key success');
10. }).catch((err: BusinessError) => {
11. console.error("密钥删除失败，错误码是： " + err.code + " 错误码信息： " + err.message)
12. });
```

## huks.importKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

importKey(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

导入明文密钥，使用Callback方式回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.importKeyItem9+](js-apis-huks.md#huksimportkeyitem9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的密钥。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以导入AES256密钥为例 */

4. let plainTextSize32 = makeRandomArr(32);
5. function makeRandomArr(size: number) {
6. let arr = new Uint8Array(size);
7. for (let i = 0; i < size; i++) {
8. arr[i] = Math.floor(Math.random() * 10);
9. }
10. return arr;
11. };
12. let keyAlias = 'keyAlias';
13. let properties: Array<huks.HuksParam> = [
14. {
15. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
16. value: huks.HuksKeyAlg.HUKS_ALG_AES
17. },
18. {
19. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
20. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_256
21. },
22. {
23. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
24. value:
25. huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
26. },
27. {
28. tag: huks.HuksTag.HUKS_TAG_PADDING,
29. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS7
30. },
31. {
32. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
33. value: huks.HuksCipherMode.HUKS_MODE_ECB
34. }
35. ];
36. let options: huks.HuksOptions = {
37. properties: properties,
38. inData: plainTextSize32
39. };
40. huks.importKey(keyAlias, options, (err, data) => {
41. });
```

## huks.importKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

importKey(keyAlias: string, options: HuksOptions) : Promise<HuksResult>

导入明文密钥，使用Promise方式异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.importKeyItem9+](js-apis-huks.md#huksimportkeyitem9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名。密钥别名的最大长度为128字节，建议不包含个人信息等敏感词汇。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于导入时所需TAG和需要导入的密钥。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 以导入AES128为例 */

4. let plainTextSize32 = makeRandomArr(32);
5. function makeRandomArr(size: number) {
6. let arr = new Uint8Array(size);
7. for (let i = 0; i < size; i++) {
8. arr[i] = Math.floor(Math.random() * 10);
9. }
10. return arr;
11. };
12. /*第一步：生成密钥*/
13. let keyAlias = 'keyAlias';
14. let properties: Array<huks.HuksParam> = [
15. {
16. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
17. value: huks.HuksKeyAlg.HUKS_ALG_AES
18. },
19. {
20. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
21. value: huks.HuksKeySize.HUKS_AES_KEY_SIZE_128
22. },
23. {
24. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
25. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT | huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_DECRYPT
26. },
27. {
28. tag: huks.HuksTag.HUKS_TAG_PADDING,
29. value: huks.HuksKeyPadding.HUKS_PADDING_PKCS7
30. },
31. {
32. tag: huks.HuksTag.HUKS_TAG_BLOCK_MODE,
33. value: huks.HuksCipherMode.HUKS_MODE_ECB
34. }
35. ];
36. let huksOptions: huks.HuksOptions = {
37. properties: properties,
38. inData: plainTextSize32
39. };
40. let result = huks.importKey(keyAlias, huksOptions);
```

## huks.exportKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

exportKey(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

导出密钥，使用Callback方式回调异步返回的结果。

说明

从API version 9开始废弃，建议使用[huks.exportKeyItem9+](js-apis-huks.md#huksexportkeyitem9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。outData：返回从密钥中导出的公钥。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.exportKey(keyAlias, emptyOptions, (err, data) => {
8. });
```

## huks.exportKey(deprecated)

支持设备PhonePC/2in1TabletTVWearable

exportKey(keyAlias: string, options: HuksOptions) : Promise<HuksResult>

导出密钥，使用Promise方式回调异步返回的结果。

说明

从API version 9开始废弃，建议使用[huks.exportKeyItem9+](js-apis-huks.md#huksexportkeyitem9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。outData：返回从密钥中导出的公钥。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. let result = huks.exportKey(keyAlias, emptyOptions);
```

## huks.getKeyProperties(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getKeyProperties(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

获取密钥属性，使用Callback回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.getKeyItemProperties9+](js-apis-huks.md#huksgetkeyitemproperties9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。errorCode：返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.getKeyProperties(keyAlias, emptyOptions, (err, data) => {
8. });
```

## huks.getKeyProperties(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getKeyProperties(keyAlias: string, options: HuksOptions) : Promise<HuksResult>

获取密钥属性，使用Promise回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.getKeyItemProperties9+](js-apis-huks.md#huksgetkeyitemproperties9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 密钥别名，应与所用密钥生成时使用的别名相同。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 空对象（此处传空即可）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksoptions)> | Promise对象。errorCode：返回HUKS_SUCCESS时表示接口使用成功，其他时为错误。properties：返回值为生成密钥时所需参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. let result = huks.getKeyProperties(keyAlias, emptyOptions);
```

## huks.isKeyExist(deprecated)

支持设备PhonePC/2in1TabletTVWearable

isKeyExist(keyAlias: string, options: HuksOptions, callback: AsyncCallback<boolean>) : void

判断密钥是否存在，使用Callback回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.isKeyItemExist9+](js-apis-huks.md#huksiskeyitemexist9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。false代表密钥不存在，true代表密钥存在。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. huks.isKeyExist(keyAlias, emptyOptions, (err, data) => {
8. });
```

## huks.isKeyExist(deprecated)

支持设备PhonePC/2in1TabletTVWearable

isKeyExist(keyAlias: string, options: HuksOptions) : Promise<boolean>

判断密钥是否存在，使用Promise回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.isKeyItemExist9+](js-apis-huks.md#huksiskeyitemexist9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | 所需查找的密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | 用于查询时指定密钥的属性TAG。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。false代表密钥不存在，true代表密钥存在。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* 此处options选择emptyOptions来传空 */
3. let keyAlias = 'keyAlias';
4. let emptyOptions: huks.HuksOptions = {
5. properties: []
6. };
7. let result = huks.isKeyExist(keyAlias, emptyOptions);
```

## huks.init(deprecated)

支持设备PhonePC/2in1TabletTVWearable

init(keyAlias: string, options: HuksOptions, callback: AsyncCallback<HuksHandle>) : void

init操作密钥接口，使用Callback回调异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.initSession9+](js-apis-huks.md#huksinitsession9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | Init操作密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Init操作的参数集合。 |
| callback | AsyncCallback<[HuksHandle](js-apis-huks.md#hukshandledeprecated)> | 是 | 回调函数。将Init操作返回的handle添加到回调函数中。 |

## huks.init(deprecated)

支持设备PhonePC/2in1TabletTVWearable

init(keyAlias: string, options: HuksOptions) : Promise<HuksHandle>

init操作密钥接口，使用Promise方式异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.initSession9+](js-apis-huks.md#huksinitsession9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyAlias | string | 是 | Init操作密钥的别名。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Init参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksHandle](js-apis-huks.md#hukshandledeprecated)> | Promise对象。将Init操作返回的handle添加到回调函数中。 |

## huks.update(deprecated)

支持设备PhonePC/2in1TabletTVWearable

update(handle: number, token?: Uint8Array, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

update操作密钥接口，使用Callback回调异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.updateSession9+](js-apis-huks.md#huksupdatesession9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Update操作的uint64类型的handle值。 |
| token | Uint8Array | 否 | Update操作的token。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Update操作的参数集合。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。将Update操作的结果添加到回调函数中。 |

## huks.update(deprecated)

支持设备PhonePC/2in1TabletTVWearable

update(handle: number, token?: Uint8Array, options: HuksOptions) : Promise<HuksResult>;

update操作密钥接口，使用Promise方式异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.updateSession9+](js-apis-huks.md#huksupdatesession9-2)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Update操作的uint64类型的handle值。 |
| token | Uint8Array | 否 | Update操作的token。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Update操作的参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。将Update操作的结果添加到回调函数中。 |

## huks.finish(deprecated)

支持设备PhonePC/2in1TabletTVWearable

finish(handle: number, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

finish操作密钥接口，使用Callback回调异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.finishSession9+](js-apis-huks.md#huksfinishsession9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Finish操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Finish的参数集合。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。将Finish操作的结果添加到回调函数中。 |

## huks.finish(deprecated)

支持设备PhonePC/2in1TabletTVWearable

finish(handle: number, options: HuksOptions) : Promise<HuksResult>

finish操作密钥接口，使用Promise方式异步返回结果。huks.init, huks.update, huks.finish为三段式接口，需要一起使用。

说明

从API version 9开始废弃，建议使用[huks.finishSession9+](js-apis-huks.md#huksfinishsession9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Finish操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Finish操作的参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象，用于获取异步返回结果。 |

## huks.abort(deprecated)

支持设备PhonePC/2in1TabletTVWearable

abort(handle: number, options: HuksOptions, callback: AsyncCallback<HuksResult>) : void

abort操作密钥接口，使用Callback回调异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.abortSession9+](js-apis-huks.md#huksabortsession9)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Abort操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Abort操作的参数集合。 |
| callback | AsyncCallback<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | 是 | 回调函数。将Abort操作的结果添加到回调函数中。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* huks.init, huks.update, huks.finish为三段式接口，需要一起使用，当huks.init和huks.update
3. * 以及huks.finish操作中的任一阶段发生错误时，都需要调用huks.abort来终止密钥的使用。
4. *
5. * 以下以RSA2048密钥的callback操作使用为例
6. */

8. let keyAlias = "HuksDemoRSA";
9. let properties: Array<huks.HuksParam> = [];
10. let options: huks.HuksOptions = {
11. properties: properties,
12. inData: new Uint8Array(0)
13. };
14. let handle: number = 0;
15. let resultMessage = "";

17. async function generateKey() {
18. properties[0] = {
19. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
20. value: huks.HuksKeyAlg.HUKS_ALG_RSA
21. };
22. properties[1] = {
23. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
24. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
25. };
26. properties[2] = {
27. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
28. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT
29. };
30. properties[3] = {
31. tag: huks.HuksTag.HUKS_TAG_PADDING,
32. value: huks.HuksKeyPadding.HUKS_PADDING_OAEP
33. };
34. properties[4] = {
35. tag: huks.HuksTag.HUKS_TAG_DIGEST,
36. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
37. };
38. huks.generateKey(keyAlias, options);
39. }

41. function stringToUint8Array(str: string) {
42. let arr: number[] = [];
43. for (let i = 0, j = str.length; i < j; ++i) {
44. arr.push(str.charCodeAt(i));
45. }
46. let tmpUint8Array = new Uint8Array(arr);
47. return tmpUint8Array;
48. }

50. async function huksInit() {
51. await huks.init(keyAlias, options).then((data) => {
52. console.info(`test init data: ${JSON.stringify(data)}`);
53. handle = data.handle;
54. });
55. }

57. async function huksUpdate() {
58. options.inData = stringToUint8Array("huksHmacTest");
59. await huks.update(handle, options.inData, options).then((data) => {
60. if (data.errorCode === 0) {
61. resultMessage += "update success!";
62. } else {
63. resultMessage += "update fail!";
64. }
65. });
66. console.info(resultMessage);
67. }

69. function huksFinish() {
70. options.inData = stringToUint8Array("HuksDemoHMAC");
71. huks.finish(handle, options).then((data) => {
72. if (data.errorCode === 0) {
73. resultMessage = "finish success!";
74. console.info(resultMessage);
75. } else {
76. resultMessage = "finish fail errorCode: " + data.errorCode;
77. console.error(resultMessage);
78. }
79. });
80. }

82. async function huksAbort() {
83. new Promise<huks.HuksResult>((resolve, reject) => {
84. huks.abort(handle, options, (err, data) => {
85. console.info(`huksAbort data ${JSON.stringify(data)}`);
86. console.error(`huksAbort err ${JSON.stringify(err)}`);
87. });
88. });
89. }
```

## huks.abort(deprecated)

支持设备PhonePC/2in1TabletTVWearable

abort(handle: number, options: HuksOptions) : Promise<HuksResult>;

abort操作密钥接口，使用Promise方式异步返回结果。

说明

从API version 9开始废弃，建议使用[huks.abortSession9+](js-apis-huks.md#huksabortsession9-1)替代。

**系统能力：** SystemCapability.Security.Huks.Extension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handle | number | 是 | Abort操作的uint64类型的handle值。 |
| options | [HuksOptions](js-apis-huks.md#huksoptions) | 是 | Abort操作的参数集合。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[HuksResult](js-apis-huks.md#huksresultdeprecated)> | Promise对象。将Abort操作的结果添加到回调函数中。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { huks } from '@kit.UniversalKeystoreKit';
2. /* huks.init, huks.update, huks.finish为三段式接口，需要一起使用，当huks.init和huks.update
3. * 以及huks.finish操作中的任一阶段发生错误时，都需要调用huks.abort来终止密钥的使用。
4. *
5. * 以下以RSA2048密钥的promise操作使用为例
6. */
7. let keyAlias = "HuksDemoRSA";
8. let properties: Array<huks.HuksParam> = [];
9. let options: huks.HuksOptions = {
10. properties: properties,
11. inData: new Uint8Array(0)
12. };
13. let handle: number = 0;
14. let resultMessage = "";

16. function stringToUint8Array(str: string) {
17. let arr: number[] = [];
18. for (let i = 0, j = str.length; i < j; ++i) {
19. arr.push(str.charCodeAt(i));
20. }
21. let tmpUint8Array = new Uint8Array(arr);
22. return tmpUint8Array;
23. }

25. async function generateKey() {
26. properties[0] = {
27. tag: huks.HuksTag.HUKS_TAG_ALGORITHM,
28. value: huks.HuksKeyAlg.HUKS_ALG_RSA
29. };
30. properties[1] = {
31. tag: huks.HuksTag.HUKS_TAG_KEY_SIZE,
32. value: huks.HuksKeySize.HUKS_RSA_KEY_SIZE_2048
33. };
34. properties[2] = {
35. tag: huks.HuksTag.HUKS_TAG_PURPOSE,
36. value: huks.HuksKeyPurpose.HUKS_KEY_PURPOSE_ENCRYPT
37. };
38. properties[3] = {
39. tag: huks.HuksTag.HUKS_TAG_PADDING,
40. value: huks.HuksKeyPadding.HUKS_PADDING_OAEP
41. };
42. properties[4] = {
43. tag: huks.HuksTag.HUKS_TAG_DIGEST,
44. value: huks.HuksKeyDigest.HUKS_DIGEST_SHA256
45. };
46. huks.generateKey(keyAlias, options, (err, data) => {
47. });
48. }

50. async function huksInit() {
51. return new Promise<huks.HuksHandle>((resolve, reject) => {
52. huks.init(keyAlias, options, async (err, data) => {
53. if (data.errorCode === 0) {
54. resultMessage = "init success!"
55. handle = data.handle;
56. } else {
57. resultMessage = "init fail errorCode: " + data.errorCode
58. }
59. });
60. });
61. }

63. async function huksUpdate() {
64. options.inData = stringToUint8Array("huksHmacTest");
65. new Promise<huks.HuksResult>((resolve, reject) => {
66. huks.update(handle, options.inData, options, (err, data) => {
67. if (data.errorCode === 0) {
68. resultMessage += "update success!";
69. console.info(resultMessage);
70. } else {
71. resultMessage += "update fail!";
72. console.error(resultMessage);
73. }
74. });
75. });
76. }

78. async function huksFinish() {
79. options.inData = stringToUint8Array("0");
80. new Promise<huks.HuksResult>((resolve, reject) => {
81. huks.finish(handle, options, (err, data) => {
82. if (data.errorCode === 0) {
83. resultMessage = "finish success!";
84. } else {
85. resultMessage = "finish fail errorCode: " + data.errorCode;
86. }
87. });
88. });
89. }

91. function huksAbort() {
92. huks.abort(handle, options).then((data) => {
93. if (data.errorCode === 0) {
94. console.info("abort success!");
95. } else {
96. console.error("abort fail errorCode: " + data.errorCode);
97. }
98. });
99. }
```

## HuksHandle(deprecated)

支持设备PhonePC/2in1TabletTVWearable

huks Handle结构体。

**系统能力：** SystemCapability.Security.Huks.Extension

说明

从API version 9开始废弃，建议使用[HuksSessionHandle9+](js-apis-huks.md#hukssessionhandle9)替代。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| errorCode | number | 否 | 否 | 表示错误码。 |
| handle | number | 否 | 否 | 表示无符号整数类型的handle值。 |
| token | Uint8Array | 否 | 是 | 表示[init](js-apis-huks.md#huksinitdeprecated)操作之后获取到的challenge信息。默认为空。 |

## HuksResult(deprecated)

支持设备PhonePC/2in1TabletTVWearable

调用接口返回的result。

**系统能力：** SystemCapability.Security.Huks.Extension

说明

- 从API version 9开始废弃，建议使用[HuksReturnResult9+](js-apis-huks.md#huksreturnresult9)替代。
- errorCode的具体信息，请参考[错误码文档](errorcode-huks.md)。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| errorCode | number | 否 | 否 | 表示错误码。 |
| outData | Uint8Array | 否 | 是 | 表示输出数据。默认为空。 |
| properties | Array<[HuksParam](js-apis-huks.md#huksparam)> | 否 | 是 | 表示属性信息。默认为空。 |
| certChains | Array<string> | 否 | 是 | 表示证书链数据。默认为空。 |

## HuksErrorCode(deprecated)

支持设备PhonePC/2in1TabletTVWearable

表示错误码的枚举。

**系统能力：** SystemCapability.Security.Huks.Extension

说明

从API version 9开始废弃，建议使用[HuksExceptionErrCode9+](js-apis-huks.md#huksexceptionerrcode9)替代。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HUKS_SUCCESS | 0 | 表示成功。 |
| HUKS_FAILURE | -1 | 表示失败。 |
| HUKS_ERROR_BAD_STATE | -2 | 表示错误的状态。 |
| HUKS_ERROR_INVALID_ARGUMENT | -3 | 表示无效的数据。 |
| HUKS_ERROR_NOT_SUPPORTED | -4 | 表示不支持。 |
| HUKS_ERROR_NO_PERMISSION | -5 | 表示没有许可。 |
| HUKS_ERROR_INSUFFICIENT_DATA | -6 | 表示数据不足。 |
| HUKS_ERROR_BUFFER_TOO_SMALL | -7 | 表示缓冲区太小。 |
| HUKS_ERROR_INSUFFICIENT_MEMORY | -8 | 表示内存不足。 |
| HUKS_ERROR_COMMUNICATION_FAILURE | -9 | 表示通讯失败。 |
| HUKS_ERROR_STORAGE_FAILURE | -10 | 表示存储故障。 |
| HUKS_ERROR_HARDWARE_FAILURE | -11 | 表示硬件故障。 |
| HUKS_ERROR_ALREADY_EXISTS | -12 | 表示已经存在。 |
| HUKS_ERROR_NOT_EXIST | -13 | 表示不存在。 |
| HUKS_ERROR_NULL_POINTER | -14 | 表示空指针。 |
| HUKS_ERROR_FILE_SIZE_FAIL | -15 | 表示文件大小失败。 |
| HUKS_ERROR_READ_FILE_FAIL | -16 | 表示读取文件失败。 |
| HUKS_ERROR_INVALID_PUBLIC_KEY | -17 | 表示无效的公钥。 |
| HUKS_ERROR_INVALID_PRIVATE_KEY | -18 | 表示无效的私钥。 |
| HUKS_ERROR_INVALID_KEY_INFO | -19 | 表示无效的密钥信息。 |
| HUKS_ERROR_HASH_NOT_EQUAL | -20 | 表示哈希不相等。 |
| HUKS_ERROR_MALLOC_FAIL | -21 | 表示MALLOC 失败。 |
| HUKS_ERROR_WRITE_FILE_FAIL | -22 | 表示写文件失败。 |
| HUKS_ERROR_REMOVE_FILE_FAIL | -23 | 表示删除文件失败。 |
| HUKS_ERROR_OPEN_FILE_FAIL | -24 | 表示打开文件失败。 |
| HUKS_ERROR_CLOSE_FILE_FAIL | -25 | 表示关闭文件失败。 |
| HUKS_ERROR_MAKE_DIR_FAIL | -26 | 表示创建目录失败。 |
| HUKS_ERROR_INVALID_KEY_FILE | -27 | 表示无效的密钥文件。 |
| HUKS_ERROR_IPC_MSG_FAIL | -28 | 表示IPC 信息失败。 |
| HUKS_ERROR_REQUEST_OVERFLOWS | -29 | 表示请求溢出。 |
| HUKS_ERROR_PARAM_NOT_EXIST | -30 | 表示参数不存在。 |
| HUKS_ERROR_CRYPTO_ENGINE_ERROR | -31 | 表示CRYPTO ENGINE错误。 |
| HUKS_ERROR_COMMUNICATION_TIMEOUT | -32 | 表示通讯超时。 |
| HUKS_ERROR_IPC_INIT_FAIL | -33 | 表示IPC 初始化失败。 |
| HUKS_ERROR_IPC_DLOPEN_FAIL | -34 | 表示IPC DLOPEN 失败。 |
| HUKS_ERROR_EFUSE_READ_FAIL | -35 | 表示EFUSE 读取失败。 |
| HUKS_ERROR_NEW_ROOT_KEY_MATERIAL_EXIST | -36 | 表示存在新的根密钥材料。 |
| HUKS_ERROR_UPDATE_ROOT_KEY_MATERIAL_FAIL | -37 | 表示更新根密钥材料失败。 |
| HUKS_ERROR_VERIFICATION_FAILED | -38 | 表示验证证书链失败。 |
| HUKS_ERROR_CHECK_GET_ALG_FAIL | -100 | 表示检查获取 ALG 失败。 |
| HUKS_ERROR_CHECK_GET_KEY_SIZE_FAIL | -101 | 表示检查获取密钥大小失败。 |
| HUKS_ERROR_CHECK_GET_PADDING_FAIL | -102 | 表示检查获取填充失败。 |
| HUKS_ERROR_CHECK_GET_PURPOSE_FAIL | -103 | 表示检查获取目的失败。 |
| HUKS_ERROR_CHECK_GET_DIGEST_FAIL | -104 | 表示检查获取摘要失败。 |
| HUKS_ERROR_CHECK_GET_MODE_FAIL | -105 | 表示检查获取模式失败。 |
| HUKS_ERROR_CHECK_GET_NONCE_FAIL | -106 | 表示检查获取随机数失败。 |
| HUKS_ERROR_CHECK_GET_AAD_FAIL | -107 | 表示检查获取 AAD 失败。 |
| HUKS_ERROR_CHECK_GET_IV_FAIL | -108 | 表示检查 GET IV 失败。 |
| HUKS_ERROR_CHECK_GET_AE_TAG_FAIL | -109 | 表示检查获取 AE 标记失败。 |
| HUKS_ERROR_CHECK_GET_SALT_FAIL | -110 | 表示检查获取SALT失败。 |
| HUKS_ERROR_CHECK_GET_ITERATION_FAIL | -111 | 表示检查获取迭代失败。 |
| HUKS_ERROR_INVALID_ALGORITHM | -112 | 表示无效的算法。 |
| HUKS_ERROR_INVALID_KEY_SIZE | -113 | 表示无效的密钥大小。 |
| HUKS_ERROR_INVALID_PADDING | -114 | 表示无效的填充。 |
| HUKS_ERROR_INVALID_PURPOSE | -115 | 表示无效的目的。 |
| HUKS_ERROR_INVALID_MODE | -116 | 表示无效模式。 |
| HUKS_ERROR_INVALID_DIGEST | -117 | 表示无效的摘要。 |
| HUKS_ERROR_INVALID_SIGNATURE_SIZE | -118 | 表示签名大小无效。 |
| HUKS_ERROR_INVALID_IV | -119 | 表示无效的 IV。 |
| HUKS_ERROR_INVALID_AAD | -120 | 表示无效的 AAD。 |
| HUKS_ERROR_INVALID_NONCE | -121 | 表示无效的随机数。 |
| HUKS_ERROR_INVALID_AE_TAG | -122 | 表示无效的 AE 标签。 |
| HUKS_ERROR_INVALID_SALT | -123 | 表示无效SALT。 |
| HUKS_ERROR_INVALID_ITERATION | -124 | 表示无效的迭代。 |
| HUKS_ERROR_INVALID_OPERATION | -125 | 表示无效操作。 |
| HUKS_ERROR_INTERNAL_ERROR | -999 | 表示内部错误。 |
| HUKS_ERROR_UNKNOWN_ERROR | -1000 | 表示未知错误。 |
