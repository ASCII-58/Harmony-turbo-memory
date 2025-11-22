---
title: '@ohos.security.cert (证书模块)-ArkTS API-Device Certificate Kit（设备证书服务）-安全-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-cert
generated: '2025-10-18 11:19:38'
---

证书算法库框架提供证书相关接口。其中，依赖加解密算法库框架的基础算法能力的部分，详细接口说明可参考[cryptoFramework API参考](js-apis-cryptoframework.md)。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { cryptoFramework } from '@kit.CryptoArchitectureKit';
```

## CertResult

支持设备PhonePC/2in1TabletTVWearable

表示执行结果的枚举。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| INVALID_PARAMS | 401 | 非法入参。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NOT_SUPPORT | 801 | 操作不支持。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_OUT_OF_MEMORY | 19020001 | 内存错误。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_RUNTIME_ERROR | 19020002 | 运行时外部错误。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_PARAMETER_CHECK_FAILED20+ | 19020003 | 参数检查失败。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| ERR_CRYPTO_OPERATION | 19030001 | 调用三方算法库API出错。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_CERT_SIGNATURE_FAILURE | 19030002 | 证书签名验证错误。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_CERT_NOT_YET_VALID | 19030003 | 证书尚未生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_CERT_HAS_EXPIRED | 19030004 | 证书过期。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_UNABLE_TO_GET_ISSUER_CERT_LOCALLY | 19030005 | 无法获取证书的颁发者。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_KEYUSAGE_NO_CERTSIGN | 19030006 | 证书的密钥用途不含证书签名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_KEYUSAGE_NO_DIGITAL_SIGNATURE | 19030007 | 证书的密钥用途不含数字签名。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ERR_MAYBE_WRONG_PASSWORD18+ | 19030008 | 私钥密码错误。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |

## DataBlob

支持设备PhonePC/2in1TabletTVWearable

buffer数组。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| data | Uint8Array | 否 | 否 | 数据。 |

## DataArray

支持设备PhonePC/2in1TabletTVWearable

buffer数组的列表。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| data | Array<Uint8Array> | 否 | 否 | 数据列表。 |

## EncodingFormat

支持设备PhonePC/2in1TabletTVWearable

表示证书编码格式的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FORMAT_DER | 0 | DER格式。 |
| FORMAT_PEM | 1 | PEM格式。 |
| FORMAT_PKCS711+ | 2 | PKCS7格式。 |

## EncodingBaseFormat18+

支持设备PhonePC/2in1TabletTVWearable

表示生成CSR的编码格式的枚举。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PEM | 0 | PEM格式。 |
| DER | 1 | DER格式。 |

## CsrAttribute18+

支持设备PhonePC/2in1TabletTVWearable

表示生成CSR的编码格式配置参数中的扩展。

openssl中规定了扩展类型，例如challengePassword、keyUsage等。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | string | 否 | 否 | openssl指定的扩展类型。 |
| value | string | 否 | 否 | 扩展值。 |

## CsrGenerationConfig18+

支持设备PhonePC/2in1TabletTVWearable

RSA私钥生成CSR时的配置参数，包含主体、扩展、摘要算法、输出格式等。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| subject | [X500DistinguishedName](js-apis-cert.md#x500distinguishedname12) | 否 | 否 | X509定义的Name类型的对象。 |
| mdName | string | 否 | 否 | 摘要算法名。 |
| attributes | Array<[CsrAttribute](js-apis-cert.md#csrattribute18)> | 否 | 是 | 扩展。 |
| outFormat | [EncodingBaseFormat](js-apis-cert.md#encodingbaseformat18) | 否 | 是 | 输出类型。 |

说明

- subject是X509定义的Name类型的对象。
- mdName是摘要算法名，当前支持SHA1、SHA256、SHA384、SHA512。
- attributes是可选参数，可以指定openssl中规定的扩展类型跟扩展值生成CSR。例如challengePassword、keyUsage等。
- outFormat指定输出CSR的格式，若不指定默认为PEM格式。

## CertItemType10+

支持设备PhonePC/2in1TabletTVWearable

表示获取证书字段的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CERT_ITEM_TYPE_TBS | 0 | 表示获取证书的待签名信息。 |
| CERT_ITEM_TYPE_PUBLIC_KEY | 1 | 表示获取证书的公钥信息。 |
| CERT_ITEM_TYPE_ISSUER_UNIQUE_ID | 2 | 表示获取证书的颁发者唯一编号。 |
| CERT_ITEM_TYPE_SUBJECT_UNIQUE_ID | 3 | 表示获取证书的主体唯一编号。 |
| CERT_ITEM_TYPE_EXTENSIONS | 4 | 表示获取证书的扩展域信息。 |

## ExtensionOidType10+

支持设备PhonePC/2in1TabletTVWearable

表示获取扩展域中对象标识符类型的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EXTENSION_OID_TYPE_ALL | 0 | 表示获取扩展域中所有的对象标识符。 |
| EXTENSION_OID_TYPE_CRITICAL | 1 | 表示获取扩展域中critical为true的对象标识符。 |
| EXTENSION_OID_TYPE_UNCRITICAL | 2 | 表示获取扩展域中critical为false的对象标识符。 |

## ExtensionEntryType10+

支持设备PhonePC/2in1TabletTVWearable

表示获取扩展域中对象类型的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EXTENSION_ENTRY_TYPE_ENTRY | 0 | 表示获取整个对象。 |
| EXTENSION_ENTRY_TYPE_ENTRY_CRITICAL | 1 | 表示获取对象的critical属性。 |
| EXTENSION_ENTRY_TYPE_ENTRY_VALUE | 2 | 表示获取对象的数据。 |

## EncodingType12+

支持设备PhonePC/2in1TabletTVWearable

表示获取编码格式的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ENCODING_UTF8 | 0 | UTF8编码格式。 |

## EncodingBlob

支持设备PhonePC/2in1TabletTVWearable

带编码格式的证书二进制数组。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| data | Uint8Array | 否 | 否 | 传入的证书数据。 |
| encodingFormat | [EncodingFormat](js-apis-cert.md#encodingformat) | 否 | 否 | 指明证书编码格式。 |

## CertChainData

支持设备PhonePC/2in1TabletTVWearable

证书链数据，在证书链校验时，作为入参传入。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| data | Uint8Array | 否 | 否 | 证书数据，按照长度（2字节）-数据的形式传入。如：08ABCDEFGH07ABCDEFG，第一本证书，前2个字节表示证书的长度为8字节，后面附加8字节的证书数据；第2本证书前2个字节表示证书的长度为7字节，后面附加7字节的证书数据。 |
| count | number | 否 | 否 | 传入的数据中，包含的证书数量。 |
| encodingFormat | [EncodingFormat](js-apis-cert.md#encodingformat) | 否 | 否 | 指明证书编码格式。 |

## GeneralNameType12+

支持设备PhonePC/2in1TabletTVWearable

表示证书主体用途的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| GENERAL_NAME_TYPE_OTHER_NAME | 0 | 表示其他名称。 |
| GENERAL_NAME_TYPE_RFC822_NAME | 1 | 表示电子邮件地址。 |
| GENERAL_NAME_TYPE_DNS_NAME | 2 | 表示一个DNS名称。 |
| GENERAL_NAME_TYPE_X400_ADDRESS | 3 | 表示X.400地址。 |
| GENERAL_NAME_TYPE_DIRECTORY_NAME | 4 | 表示一个目录名称。 |
| GENERAL_NAME_TYPE_EDI_PARTY_NAME | 5 | 表示特定的EDI实体。 |
| GENERAL_NAME_TYPE_UNIFORM_RESOURCE_ID | 6 | 表示一个统一资源标识符。 |
| GENERAL_NAME_TYPE_IP_ADDRESS | 7 | 表示一个IP地址。 |
| GENERAL_NAME_TYPE_REGISTERED_ID | 8 | 表示一个已注册的对象标识符。 |

## GeneralName12+

支持设备PhonePC/2in1TabletTVWearable

用于表示证书主体信息对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [GeneralNameType](js-apis-cert.md#generalname12) | 否 | 否 | 指定具体的证书主体类型。 |
| name | Uint8Array | 否 | 是 | 指定具体的证书主体DER格式内容。 |

## X509CertMatchParameters11+

支持设备PhonePC/2in1TabletTVWearable

用于匹配证书的过滤参数。如果参数中任一项都未指定，则匹配所有证书。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x509Cert | [X509Cert](js-apis-cert.md#x509cert) | 否 | 是 | 指定具体的证书对象。 |
| validDate | string | 否 | 是 | 指定证书有效期。 |
| issuer | Uint8Array | 否 | 是 | 指定证书颁发者，为DER编码格式。 |
| keyUsage | Array<boolean> | 否 | 是 | 指定是否需要匹配密钥用途。true为需要，false为不需要。 |
| serialNumber | bigint | 否 | 是 | 指定证书的序列号。 |
| subject | Uint8Array | 否 | 是 | 指定证书主题，DER编码格式。 |
| publicKey | [DataBlob](js-apis-cert.md#datablob) | 否 | 是 | 指定证书公钥，DER编码格式。 |
| publicKeyAlgID | string | 否 | 是 | 指定证书公钥的算法。 |
| subjectAlternativeNames12+ | Array<[GeneralName](js-apis-cert.md#generalname12)> | 否 | 是 | 指定证书主体名称。 |
| matchAllSubjectAltNames12+ | boolean | 否 | 是 | 指定是否需要匹配证书主体名称。true为需要，false为不需要。 |
| authorityKeyIdentifier12+ | Uint8Array | 否 | 是 | 指定证书颁发机构密钥。 |
| minPathLenConstraint12+ | number | 否 | 是 | 指定证书CA路径长度。 |
| extendedKeyUsage12+ | Array<string> | 否 | 是 | 指定证书扩展用途。 |
| nameConstraints12+ | Uint8Array | 否 | 是 | 指定证书的使用者名称。 |
| certPolicy12+ | Array<string> | 否 | 是 | 指定证书策略。 |
| privateKeyValid12+ | string | 否 | 是 | 指定证书私钥有效期。 |
| subjectKeyIdentifier12+ | Uint8Array | 否 | 是 | 指定证书公钥。 |

## X509CRLMatchParameters11+

支持设备PhonePC/2in1TabletTVWearable

用于匹配证书吊销列表的过滤参数。如果参数中任一项都未指定，则匹配所有证书吊销列表。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| issuer | Array<Uint8Array> | 否 | 是 | 指定颁发者作为过滤条件, 至少要匹配到其中一个issuer。 |
| x509Cert | [X509Cert](js-apis-cert.md#x509cert) | 否 | 是 | 指定具体的证书对象作为过滤条件, 判断该证书是否在CRL列表中。 |
| updateDateTime12+ | string | 否 | 是 | 指定证书更新时间。 |
| maxCRL12+ | bigint | 否 | 是 | 指定CRL个数最大值。 |
| minCRL12+ | bigint | 否 | 是 | 指定CRL个数最小值。 |

## CertChainBuildParameters12+

支持设备PhonePC/2in1TabletTVWearable

用于指定证书链创建参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| certMatchParameters | [X509CertMatchParameters](js-apis-cert.md#x509certmatchparameters11) | 否 | 否 | 指定过滤条件。 |
| maxLength | number | 否 | 是 | 指定最终证书链中CA证书的最大长度。 |
| validationParameters | [CertChainValidationParameters](js-apis-cert.md#certchainvalidationparameters11) | 否 | 否 | 指定验证条件。 |

## CertChainBuildResult12+

支持设备PhonePC/2in1TabletTVWearable

用于指定证书链创建结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| certChain | [X509CertChain](js-apis-cert.md#x509certchain11) | 是 | 否 | 生成的证书链对象。 |
| validationResult | [CertChainValidationResult](js-apis-cert.md#certchainvalidationresult11) | 是 | 否 | 指定最终证书链的最大长度。 |

## X509TrustAnchor11+

支持设备PhonePC/2in1TabletTVWearable

表示X509信任锚，用于校验证书链。使用信任锚中的证书或者公钥作为可信根，对证书链进行校验。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| CACert | [X509Cert](js-apis-cert.md#x509cert) | 否 | 是 | 信任的CA证书。 |
| CAPubKey | Uint8Array | 否 | 是 | 信任的CA证书公钥，DER格式。 |
| CASubject | Uint8Array | 否 | 是 | 信任的CA证书主题，DER格式。 |
| nameConstraints12+ | Uint8Array | 否 | 是 | 名称约束，DER格式。 |

## RevocationCheckOptions12+

支持设备PhonePC/2in1TabletTVWearable

表示证书链在线校验证书吊销状态选项的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| REVOCATION_CHECK_OPTION_PREFER_OCSP | 0 | 优先采用OCSP进行校验，默认采用CRL校验。 |
| REVOCATION_CHECK_OPTION_ACCESS_NETWORK | 1 | 支持通过访问网络获取CRL或OCSP响应进行吊销状态的校验，默认为关闭。必须声明ohos.permission.INTERNET权限。 |
| REVOCATION_CHECK_OPTION_FALLBACK_NO_PREFER | 2 | 当ACCESS_NETWORK选项打开时有效，如果优选的校验方法由于网络原因导致无法校验证书状态，则采用备选的方案进行校验。 |
| REVOCATION_CHECK_OPTION_FALLBACK_LOCAL | 3 | 当ACCESS_NETWORK选项打开时有效，如果在线获取CRL和OCSP响应都由于网络的原因导致无法校验证书状态，则采用本地设置的CRL和OCSP响应进行校验。 |

## ValidationPolicyType12+

支持设备PhonePC/2in1TabletTVWearable

表示证书链在线校验策略的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VALIDATION_POLICY_TYPE_X509 | 0 | 默认值，不需要校验证书中的sslHostname或dNSName。 |
| VALIDATION_POLICY_TYPE_SSL | 1 | 需要校验证书中的sslHostname或dNSName。 |

## KeyUsageType12+

支持设备PhonePC/2in1TabletTVWearable

表示证书中密钥用途的枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| KEYUSAGE_DIGITAL_SIGNATURE | 0 | 证书持有者可以用证书中包含的私钥进行数字签名操作。 |
| KEYUSAGE_NON_REPUDIATION | 1 | 证书持有者不可否认使用证书中包含的私钥进行的数字签名操作。 |
| KEYUSAGE_KEY_ENCIPHERMENT | 2 | 证书持有者可以使用证书中包含的公钥进行密钥加密操作。 |
| KEYUSAGE_DATA_ENCIPHERMENT | 3 | 证书持有者可以使用证书中包含的公钥进行数据加密操作。 |
| KEYUSAGE_KEY_AGREEMENT | 4 | 证书持有者可以使用证书中包含的私钥进行密钥协商操作。 |
| KEYUSAGE_KEY_CERT_SIGN | 5 | 证书持有者可以使用证书中包含的私钥对其他证书进行签名。 |
| KEYUSAGE_CRL_SIGN | 6 | 证书持有者可以使用证书中包含的私钥对证书吊销列表（CRL）进行签名。 |
| KEYUSAGE_ENCIPHER_ONLY | 7 | 证书持有者只能进行加密操作，不能进行解密操作。 |
| KEYUSAGE_DECIPHER_ONLY | 8 | 证书持有者只能进行解密操作，不能进行加密操作。 |

## RevocationCheckParameter12+

支持设备PhonePC/2in1TabletTVWearable

表示证书链校验证书吊销状态的参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ocspRequestExtension | Array<Uint8Array> | 否 | 是 | 表示发送OCSP请求的扩展字段。 |
| ocspResponderURI | string | 否 | 是 | 表示用于OCSP请求的备选服务器URL地址，支持HTTP/HTTPS，具体配置由与服务器协商决定。 |
| ocspResponderCert | [X509Cert](js-apis-cert.md#x509cert) | 否 | 是 | 表示用于OCSP响应的签名校验的签名证书。 |
| ocspResponses | Uint8Array | 否 | 是 | 表示用于OCSP服务器响应的备选数据。 |
| crlDownloadURI | string | 否 | 是 | 表示用于CRL请求的备选下载地址。 |
| options | Array<[RevocationCheckOptions](js-apis-cert.md#revocationcheckoptions12)> | 否 | 是 | 表示证书吊销状态查询的策略组合。 |
| ocspDigest | string | 否 | 是 | 表示OCSP通信时创建证书ID使用的哈希算法。默认为SHA256，支持可配置MD5、SHA1、SHA224、SHA256、SHA384、SHA512算法。 |

## CertChainValidationParameters11+

支持设备PhonePC/2in1TabletTVWearable

表示证书链校验的参数。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| date | string | 否 | 是 | 表示需要校验证书的有效期。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| trustAnchors | Array<[X509TrustAnchor](js-apis-cert.md#x509trustanchor11)> | 否 | 否 | 表示信任锚列表。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| trustSystemCa20+ | boolean | 否 | 是 | 表示需要使用系统预置CA证书校验证书链。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| certCRLs | Array<[CertCRLCollection](js-apis-cert.md#certcrlcollection11)> | 否 | 是 | 表示需要校验证书是否在证书吊销列表中。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| revocationCheckParam12+ | [RevocationCheckParameter](js-apis-cert.md#revocationcheckparameter12) | 否 | 是 | 表示需要在线校验证证书吊销状态的参数对象。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| policy12+ | [ValidationPolicyType](js-apis-cert.md#validationpolicytype12) | 否 | 是 | 表示需要校验证书的策略类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| sslHostname12+ | string | 否 | 是 | 表示需要校验证书中主机名，与policy配合使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| keyUsage12+ | Array<[KeyUsageType](js-apis-cert.md#keyusagetype12)> | 否 | 是 | 表示需要校验证书中的密钥用途。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## CertChainValidationResult11+

支持设备PhonePC/2in1TabletTVWearable

表示证书链校验的返回值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| trustAnchor | [X509TrustAnchor](js-apis-cert.md#x509trustanchor11) | 是 | 否 | 表示信任锚。 |
| entityCert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 否 | 表示实体证书。 |

## EncodingBaseFormat18+

支持设备PhonePC/2in1TabletTVWearable

编码基础格式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PEM | 0 | 表示PEM格式。 |
| DER | 1 | 表示DER格式。 |

## Pkcs12Data18+

支持设备PhonePC/2in1TabletTVWearable

表示返回P12文件的解析后的证书、私钥及其他证书合集。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| privateKey | string | Uint8Array | 否 | 是 | 表示P12文件解析后的私钥。 |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 否 | 是 | 表示P12文件解析后的证书。 |
| otherCerts | Array<[X509Cert](js-apis-cert.md#x509cert)> | 否 | 是 | 表示P12文件解析后的其他证书合集。 |

## Pkcs12ParsingConfig18+

支持设备PhonePC/2in1TabletTVWearable

表示解析P12文件的配置。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| password | string | 否 | 否 | 表示P12文件的密码。 |
| needsPrivateKey | boolean | 否 | 是 | 表示是否获取私钥。默认为true。  true为获取，返回PKCS8编码的私钥数据；false为不获取。 |
| privateKeyFormat | [EncodingBaseFormat](js-apis-cert.md#encodingbaseformat18) | 否 | 是 | 表示获取私钥的格式，当前支持PEM和DER格式。参数缺省时，默认为PEM格式。  **注意**：当needsPrivateKey值为true时，该参数生效。 |
| needsCert | boolean | 否 | 是 | 表示是否获取证书。默认为true。true为获取，false为不获取。 |
| needsOtherCerts | boolean | 否 | 是 | 表示是否获取其他证书合集。默认为false。true为获取，false为不获取。 |

## CmsContentType18+

支持设备PhonePC/2in1TabletTVWearable

表示Cms内容类型的枚举。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SIGNED_DATA | 0 | 签名数据。 |

## CmsContentDataFormat18+

支持设备PhonePC/2in1TabletTVWearable

表示Cms内容数据格式的枚举。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BINARY | 0 | 表示二进制数据格式。 |
| TEXT | 1 | 表示文本数据格式。 |

## CmsFormat18+

支持设备PhonePC/2in1TabletTVWearable

表示Cms签名格式的枚举。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PEM | 0 | 表示PEM格式。 |
| DER | 1 | 表示DER格式。 |

## PrivateKeyInfo18+

支持设备PhonePC/2in1TabletTVWearable

表示私钥信息。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| key | string | Uint8Array | 否 | 否 | 未加密或加密的私钥，支持PEM或DER格式。 |
| password | string | 否 | 是 | 私钥的密码，如果私钥是加密的。 |

## CmsSignerConfig18+

支持设备PhonePC/2in1TabletTVWearable

表示Cms签名者的配置选项。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| mdName | string | 否 | 否 | 消息摘要算法的名称，例如 "SHA384", 当前支持"SHA1"、"SHA256"、"SHA384"、"SHA512"。 |
| addCert | boolean | 否 | 是 | 是否添加证书。默认为true。true为需要，false为不需要。 |
| addAttr | boolean | 否 | 是 | 是否添加签名属性。默认为true。true为需要，false为不需要。 |
| addSmimeCapAttr | boolean | 否 | 是 | 是否将SMIME能力添加到Cms对象。默认为true。true为需要，false为不需要。 |

## CmsGeneratorOptions18+

支持设备PhonePC/2in1TabletTVWearable

表示生成Cms签名结果的配置选项。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| contentDataFormat | [CmsContentDataFormat](js-apis-cert.md#cmscontentdataformat18) | 否 | 是 | 内容数据的格式。默认为CmsContentDataFormat.BINARY。 |
| outFormat | [CmsFormat](js-apis-cert.md#cmsformat18) | 否 | 是 | Cms最终数据的输出格式。默认为DER。 |
| isDetached | boolean | 否 | 是 | Cms最终数据是否不包含原始数据。默认为false。true为包含，false为不包含。 |

## cert.createX509Cert

支持设备PhonePC/2in1TabletTVWearable

createX509Cert(inStream : EncodingBlob, callback : AsyncCallback<X509Cert>) : void

表示创建X509证书对象，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | X509证书序列化数据。 |
| callback | AsyncCallback<[X509Cert](js-apis-cert.md#x509cert)> | 是 | 回调函数，表示X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. // 证书二进制数据，需业务自行赋值。
13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
15. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
16. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
17. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
18. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
19. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
20. 'Qw==\n' +
21. '-----END CERTIFICATE-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(certData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
30. if (error) {
31. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Cert success');
34. }
35. });
```

## cert.createX509Cert

支持设备PhonePC/2in1TabletTVWearable

createX509Cert(inStream : EncodingBlob) : Promise<X509Cert>

表示创建X509证书对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | X509证书序列化数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[X509Cert](js-apis-cert.md#x509cert)> | 表示X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob).then(x509Cert => {
31. console.info('createX509Cert success');
32. }).catch((error: BusinessError) => {
33. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
34. });
```

## X509Cert

支持设备PhonePC/2in1TabletTVWearable

X509证书类。

### verify

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey, callback : AsyncCallback<void>) : void

表示对证书验签，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 用于验签的公钥对象。 |
| callback | AsyncCallback<void> | 是 | 回调函数，使用AsyncCallback的第一个error参数判断是否验签成功，error为null表示成功，不为null表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');

36. // 业务需通过上级X509Cert证书对象（或当前证书对象为自签名的证书）的getPublicKey获取PubKey。
37. try {
38. let pubKey = x509Cert.getPublicKey();

40. // 验证证书签名。
41. x509Cert.verify(pubKey, (err, data) => {
42. if (err) {
43. console.error('verify failed, errCode: ' + err.code + ', errMsg: ' + err.message);
44. } else {
45. console.info('verify success');
46. }
47. });
48. } catch (error) {
49. let e: BusinessError = error as BusinessError;
50. console.error('getPublicKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
51. }
52. }
53. });
```

### verify

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey) : Promise<void>

表示对证书验签，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 用于验签的公钥对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob).then(x509Cert => {
31. console.info('createX509Cert success');

33. try {
34. // 业务需通过上级X509Cert证书对象（或当前证书对象为自签名的证书）的getPublicKey获取PubKey。
35. let pubKey = x509Cert.getPublicKey();
36. x509Cert.verify(pubKey).then(result => {
37. console.info('verify success');
38. }).catch((error: BusinessError) => {
39. console.error('verify failed, errCode: ' + error.code + ', errMsg: ' + error.message);
40. });
41. } catch (err) {
42. console.error('get public key failed');
43. }
44. }).catch((error: BusinessError) => {
45. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
46. });
```

### getEncoded

支持设备PhonePC/2in1TabletTVWearable

getEncoded(callback : AsyncCallback<EncodingBlob>) : void

表示获取X509证书序列化数据，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[EncodingBlob](js-apis-cert.md#encodingblob)> | 是 | 回调函数，表示X509证书序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. // 证书二进制数据，需业务自行赋值。
13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
15. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
16. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
17. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
18. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
19. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
20. 'Qw==\n' +
21. '-----END CERTIFICATE-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(certData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
30. if (error) {
31. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Cert success');
34. x509Cert.getEncoded((error, data) => {
35. if (error) {
36. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
37. } else {
38. console.info('getEncoded success');
39. }
40. });
41. }
42. });
```

### getEncoded

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : Promise<EncodingBlob>

表示获取X509证书序列化数据，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[EncodingBlob](js-apis-cert.md#encodingblob)> | 表示X509证书序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBLzCB1QIUO/QDVJwZLIpeJyPjyTvE43xvE5cwCgYIKoZIzj0EAwIwGjEYMBYG\n' +
16. 'A1UEAwwPRXhhbXBsZSBSb290IENBMB4XDTIzMDkwNDExMjAxOVoXDTI2MDUzMDEx\n' +
17. 'MjAxOVowGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYI\n' +
18. 'KoZIzj0DAQcDQgAEHjG74yMIueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTa\n' +
19. 'tUsU0i/sePnrKglj2H8Abbx9PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEA\n' +
20. '0ce/fvA4tckNZeB865aOApKXKlBjiRlaiuq5mEEqvNACIQDPD9WyC21MXqPBuRUf\n' +
21. 'BetUokslUfjT6+s/X4ByaxycAA==\n' +
22. '-----END CERTIFICATE-----\n';

24. // 证书二进制数据，需业务自行赋值。
25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(certData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };
30. cert.createX509Cert(encodingBlob).then(x509Cert => {
31. console.info('createX509Cert success');
32. x509Cert.getEncoded().then(result => {
33. console.info('getEncoded success');
34. }).catch((error: BusinessError) => {
35. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
36. });
37. }).catch((error: BusinessError) => {
38. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
39. });
```

### getPublicKey

支持设备PhonePC/2in1TabletTVWearable

getPublicKey() : cryptoFramework.PubKey

表示获取X509证书公钥。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | X509证书公钥对象：仅用于X509Cert的verify接口。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let pubKey = x509Cert.getPublicKey();
37. } catch (error) {
38. let e: BusinessError = error as BusinessError;
39. console.error('getPublicKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### checkValidityWithDate

支持设备PhonePC/2in1TabletTVWearable

checkValidityWithDate(date: string) : void

表示检查X509证书有效期。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| date | string | 是 | 日期，为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');

36. let date = '231001000001Z';
37. // Verify the certificate validity period.
38. try {
39. x509Cert.checkValidityWithDate(date);
40. } catch (error) {
41. let e: BusinessError = error as BusinessError;
42. console.error('checkValidityWithDate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
43. }
44. }
45. });
```

### getVersion

支持设备PhonePC/2in1TabletTVWearable

getVersion() : number

表示获取X509证书版本。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示X509证书版本。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. // 证书二进制数据，需业务自行赋值。
13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
15. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
16. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
17. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
18. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
19. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
20. 'Qw==\n' +
21. '-----END CERTIFICATE-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(certData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };
28. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
29. if (error) {
30. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Cert success');
33. let version = x509Cert.getVersion();
34. }
35. });
```

### getSerialNumber(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSerialNumber() : number

表示获取X509证书序列号。

说明

从API version 9开始支持，从API version 10开始废弃，建议使用[getCertSerialNumber](js-apis-cert.md#getcertserialnumber10)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示X509证书序列号。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. // 证书二进制数据，需业务自行赋值。
13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
15. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
16. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
17. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
18. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
19. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
20. 'Qw==\n' +
21. '-----END CERTIFICATE-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(certData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
30. if (error) {
31. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Cert success');
34. let serialNumber = x509Cert.getSerialNumber();
35. }
36. });
```

### getCertSerialNumber10+

支持设备PhonePC/2in1TabletTVWearable

getCertSerialNumber() : bigint

表示获取X509证书序列号。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| bigint | 表示X509证书序列号。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let serialNumber = x509Cert.getCertSerialNumber();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getCertSerialNumber failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getIssuerName

支持设备PhonePC/2in1TabletTVWearable

getIssuerName() : DataBlob

表示获取X509证书颁发者名称。

说明

获取到的X509证书颁发者名称数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书颁发者名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let issuerName = x509Cert.getIssuerName();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getIssuerName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getIssuerName20+

支持设备PhonePC/2in1TabletTVWearable

getIssuerName(encodingType: EncodingType): string

根据编码类型获取X509证书颁发者名称。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书颁发者名称，使用逗号分隔相对可分辨名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIDgTCCAmmgAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMFcxCzAJBgNVBAYT\n' +
16. 'AkNOMQ8wDQYDVQQIDAbpmZXopb8xDzANBgNVBAcMBuilv+WuiTEPMA0GA1UECgwG\n' +
17. '5rWL6K+VMRUwEwYDVQQDDAzkuK3mlofmtYvor5UwHhcNMjUwMzA1MDk1MTIzWhcN\n' +
18. 'MzUwMzAzMDk1MTIzWjBXMQswCQYDVQQGEwJDTjEPMA0GA1UECAwG6ZmV6KW/MQ8w\n' +
19. 'DQYDVQQHDAbopb/lrokxDzANBgNVBAoMBua1i+ivlTEVMBMGA1UEAwwM5Lit5paH\n' +
20. '5rWL6K+VMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAkonJ4UIuxRzX\n' +
21. 'gr8fLU1PjadDWJp/GrxkYGe30TXqQHDh7O14Rc0xxacj3aLMNffzj+rhxUzl3C9p\n' +
22. 'wLzIVO2e3iC3Fx2csRzOSIdbimR8879/3uaW8CPkgqlKQw8FDwrGk0S26sdDV8of\n' +
23. '8AAHlrnUO2yyL53rAunn4ZKo4EyxHrvHmZKuv006onj0SByu8RNHx97v+4KaaY7p\n' +
24. 'HngTC55F0KVALiNGygJHeKP7GGxS7kpYV/CvBuABpA00WMqc7nmo2vCa4yC/mIk2\n' +
25. '5CF7l860rQ50HLjrmlDYJHpc8p88NJ2BEyHQWiN4YkSKDAKNr+SssD3Tf2wHSYxA\n' +
26. 'UwdgsatGlwIDAQABo1MwUTAdBgNVHQ4EFgQUMFEfTXLVm7D6fsC7LYtTMhIgVQUw\n' +
27. 'HwYDVR0jBBgwFoAUMFEfTXLVm7D6fsC7LYtTMhIgVQUwDwYDVR0TAQH/BAUwAwEB\n' +
28. '/zANBgkqhkiG9w0BAQsFAAOCAQEABCr9+iK30OSp67ksK1qhkKCzwKYDH2E5KEF4\n' +
29. '1E1/o4haXIR14V+5DGcX/1OH3Znd863TecQdNnCFMGArWygq8j7O0uStbWMb3Rhu\n' +
30. '+7RJ9GOCbBSeR3v2fC6+T3LI0Sm1G77xIYADmHGt33IW0DRKr44iOalwi6IbcqzD\n' +
31. 's9XlNO8e6ht2apeL656fjv1gCo/PA7e+A0QHn6zapggzEccEwKdFixCsw5ZMZaHm\n' +
32. 'adGz3lBCK+0QKYXYL1CtX/6wcDgQ9PuZSgdQgrudLKRN+843m3LJSUJ7AIyL1kQW\n' +
33. 'kY1ah7eSx4wwaKrLOM06ZkzORMnY5GAy8Aup+UCh6mWU3dPv3w==\n' +
34. '-----END CERTIFICATE-----\n';

36. let encodingBlob: cert.EncodingBlob = {
37. data: stringToUint8Array(certData),
38. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
39. encodingFormat: cert.EncodingFormat.FORMAT_PEM
40. };

42. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
43. if (error) {
44. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
45. } else {
46. console.info('createX509Cert success');
47. try {
48. let issuerName = x509Cert.getIssuerName(cert.EncodingType.ENCODING_UTF8);
49. console.info('issuerName output is ' + issuerName);
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('getIssuerName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
55. });
```

### getSubjectName

支持设备PhonePC/2in1TabletTVWearable

getSubjectName(encodingType?: EncodingType) : DataBlob

表示获取X509证书主体名称。

说明

获取到的X509证书主体名称数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 否 | 编码类型。设置参数表示获取UTF8格式编码；不设置默认获取ASCII格式编码。  API 12后支持设置此参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书主体名称，转化成字符串后使用逗号分隔相对可分辨名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Incorrect parameter types;  2. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let subjectName = x509Cert.getSubjectName();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getSubjectName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. try {
42. let subjectNameutf8 = x509Cert.getSubjectName(cert.EncodingType.ENCODING_UTF8);
43. } catch (err) {
44. let e: BusinessError = err as BusinessError;
45. console.error('getSubjectNameUtf8 failed, errCode: ' + e.code + ', errMsg: ' + e.message);
46. }
47. }
48. });
```

### getNotBeforeTime

支持设备PhonePC/2in1TabletTVWearable

getNotBeforeTime() : string

表示获取X509证书有效期起始时间。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书有效期起始时间，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let notBefore = x509Cert.getNotBeforeTime();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getNotBeforeTime failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getNotAfterTime

支持设备PhonePC/2in1TabletTVWearable

getNotAfterTime() : string

表示获取X509证书有效期截止时间。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书有效期截止时间，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. // 证书二进制数据，需业务自行赋值。
15. let certData = '-----BEGIN CERTIFICATE-----\n' +
16. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
17. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
18. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
19. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
20. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
21. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
22. 'Qw==\n' +
23. '-----END CERTIFICATE-----\n';

25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(certData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };

31. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
32. if (error) {
33. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
34. } else {
35. console.info('createX509Cert success');
36. try {
37. let notAfter = x509Cert.getNotAfterTime();
38. } catch (err) {
39. let e: BusinessError = err as BusinessError;
40. console.error('getNotAfterTime failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. });
```

### getSignature

支持设备PhonePC/2in1TabletTVWearable

getSignature() : DataBlob

表示获取X509证书签名数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书签名数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. // 证书二进制数据，需业务自行赋值。
15. let certData = '-----BEGIN CERTIFICATE-----\n' +
16. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
17. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
18. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
19. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
20. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
21. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
22. 'Qw==\n' +
23. '-----END CERTIFICATE-----\n';

25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(certData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };

31. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
32. if (error) {
33. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
34. } else {
35. console.info('createX509Cert success');
36. try {
37. let signature = x509Cert.getSignature();
38. } catch (err) {
39. let e: BusinessError = err as BusinessError;
40. console.error('getSignature failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. });
```

### getSignatureAlgName

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgName() : string

表示获取X509证书签名算法名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书签名算法名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. // 证书二进制数据，需业务自行赋值。
15. let certData = '-----BEGIN CERTIFICATE-----\n' +
16. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
17. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
18. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
19. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
20. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
21. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
22. 'Qw==\n' +
23. '-----END CERTIFICATE-----\n';

25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(certData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };

31. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
32. if (error) {
33. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
34. } else {
35. console.info('createX509Cert success');
36. try {
37. let sigAlgName = x509Cert.getSignatureAlgName();
38. } catch (err) {
39. let e: BusinessError = err as BusinessError;
40. console.error('getSignatureAlgName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. });
```

### getSignatureAlgOid

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgOid() : string

表示获取X509证书签名算法的对象标志符OID(Object Identifier)。OID是由国际标准组织(ISO)的名称注册机构分配。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书签名算法对象标志符OID。若OID长度超过128字节，则会被截断。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let sigAlgOid = x509Cert.getSignatureAlgOid();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getSignatureAlgOid failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getSignatureAlgParams

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgParams() : DataBlob

表示获取X509证书签名算法参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书签名算法参数。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let sigAlgParams = x509Cert.getSignatureAlgParams();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getSignatureAlgParams failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getKeyUsage

支持设备PhonePC/2in1TabletTVWearable

getKeyUsage() : DataBlob

表示获取X509证书密钥用途。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书密钥用途。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let keyUsage = x509Cert.getKeyUsage();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getKeyUsage failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getExtKeyUsage

支持设备PhonePC/2in1TabletTVWearable

getExtKeyUsage() : DataArray

表示获取X509证书扩展密钥用途。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataArray](js-apis-cert.md#dataarray) | 表示X509证书扩展密钥用途。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let extKeyUsage = x509Cert.getExtKeyUsage();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getExtKeyUsage failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getBasicConstraints

支持设备PhonePC/2in1TabletTVWearable

getBasicConstraints() : number

表示获取X509证书基本约束。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示X509证书基本约束。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. // 证书二进制数据，需业务自行赋值。
13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
15. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
16. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
17. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
18. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
19. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
20. 'Qw==\n' +
21. '-----END CERTIFICATE-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(certData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
30. if (error) {
31. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Cert success');
34. let basicConstraints = x509Cert.getBasicConstraints();
35. }
36. });
```

### getSubjectAltNames

支持设备PhonePC/2in1TabletTVWearable

getSubjectAltNames() : DataArray

表示获取X509证书主体可选名称。

说明

获取到的X509证书主体可选名称数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataArray](js-apis-cert.md#dataarray) | 表示X509证书主体可选名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let subjectAltNames = x509Cert.getSubjectAltNames();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getSubjectAltNames failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getIssuerAltNames

支持设备PhonePC/2in1TabletTVWearable

getIssuerAltNames() : DataArray

表示获取X509证书颁发者可选名称。

说明

获取到的X509证书颁发者可选名称数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataArray](js-apis-cert.md#dataarray) | 表示X509证书颁发者可选名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let issuerAltNames = x509Cert.getIssuerAltNames();
37. } catch (err) {
38. let e: BusinessError = err as BusinessError;
39. console.error('getIssuerAltNames failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getItem10+

支持设备PhonePC/2in1TabletTVWearable

getItem(itemType: CertItemType) : DataBlob

表示获取X509证书对应的字段。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| itemType | [CertItemType](js-apis-cert.md#certitemtype10) | 是 | 表示需要获取的证书字段。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书对应的字段，返回值为DER格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书二进制数据，需业务自行赋值。
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };

30. cert.createX509Cert(encodingBlob, (error, x509Cert) => {
31. if (error) {
32. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. } else {
34. console.info('createX509Cert success');
35. try {
36. let tbs = x509Cert.getItem(cert.CertItemType.CERT_ITEM_TYPE_TBS);
37. let pubKey = x509Cert.getItem(cert.CertItemType.CERT_ITEM_TYPE_PUBLIC_KEY);
38. } catch (err) {
39. let e: BusinessError = err as BusinessError;
40. console.error('getItem failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. });
```

### match11+

支持设备PhonePC/2in1TabletTVWearable

match(param: X509CertMatchParameters): boolean

判断证书是否与输入参数匹配。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CertMatchParameters](js-apis-cert.md#x509certmatchparameters11) | 是 | 表示需要匹配的参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 当参数匹配时，该方法返回true，否则返回false。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. async function createX509Cert(): Promise<cert.X509Cert> {
14. let certData =  '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIDTTCCAjWgAwIBAgIBAzANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
16. 'IENBMB4XDTI0MDMxOTAyMDM1NFoXDTM0MDMxNzAyMDM1NFowETEPMA0GA1UEAwwG\n' +
17. 'ZGV2aWNlMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAuoGk2J0aKWTP\n' +
18. 'J3D7lS3oFdME3MMA1z0Y0ftthrtUKybE2xh8P90ztMV73bewmgAPqiApqhaWEZM/\n' +
19. '6DSLc/MxbOeYjg6njveJIu721gchiuB2PFikDFSWlcLOJNw+CgBx77Ct3KllivHs\n' +
20. 'oi/gjuxrWiF/3VhbBErPNj/fw9se3pVrFRXIFdkcybtom2mUmkcxDfSg587SO14i\n' +
21. 'ZzXGM6nhMzYWXxLho6SJrsnzfs4pD6ifksWmY4089zitqsN+9jQXafY1+/sh1mgu\n' +
22. 'FvAwg9IbigGOBIiF8t5qdNGpqCHXbEHblNCWfT4fVNDV0Vc9pByjZaMYEGMhpz+6\n' +
23. 'lxlc2CqbNQIDAQABo4GuMIGrMAkGA1UdEwQCMAAwHQYDVR0OBBYEFAEVpuP+pPpg\n' +
24. 'kr3dA3aV2XdFZ9rGMB8GA1UdIwQYMBaAFHRb+SgJu8O0UYdRBkszePocqxbYMB0G\n' +
25. 'A1UdJQQWMBQGCCsGAQUFBwMBBggrBgEFBQcDAjALBgNVHQ8EBAMCB4AwMgYIKwYB\n' +
26. 'BQUHAQEEJjAkMCIGCCsGAQUFBzABhhZodHRwczovLzEyNy4wLjAuMTo5OTk5MA0G\n' +
27. 'CSqGSIb3DQEBCwUAA4IBAQBjM1agcDcgVHsD0dS39gxtlyRbZRvDcW3YsdwgpN6S\n' +
28. 'e4wGzdZbhsiZv7y3+PSuozKwp5Yjn+UqnnEz7QuTGJRt/pzHDVY3QceNvlx2HPRe\n' +
29. 'fECS4bpGLcM5B17oZZjE4HenIrGmigXnnwYL5TjhC4ybtddXPYv/M6z2eFCnfQNa\n' +
30. 'zFwz8LJ7ukWvf5koBqcHq2zsuVByOIPXLIrAJPtMmBb/pHCFt8hxOxwqujdrxz16\n' +
31. 'pe5LQUYzvG1YCxw3Ye9OrM1yXJQr/4KYncQC1yQQo+UK7NsDRK30PsMEYxhierLA\n' +
32. 'JKyPn1xSlOJiGa2rRn/uevmEOhfagj5TtprU9Gu1+nZo\n' +
33. '-----END CERTIFICATE-----\n';

35. let encodingBlob: cert.EncodingBlob = {
36. data: stringToUint8Array(certData),
37. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
38. encodingFormat: cert.EncodingFormat.FORMAT_PEM
39. };

41. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
42. try {
43. x509Cert = await cert.createX509Cert(encodingBlob);
44. } catch (err) {
45. let e: BusinessError = err as BusinessError;
46. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
47. }
48. return x509Cert;
49. }

51. async function matchX509Cert() {
52. const x509Cert = await createX509Cert();
53. try {
54. // 需业务自行赋值。
55. const param: cert.X509CertMatchParameters = {
56. x509Cert,
57. validDate: '20241121074700Z',
58. keyUsage: [true, false, false, false, false, false, false, false, false],
59. publicKeyAlgID: '1.2.840.113549.1.1.1'
60. };
61. const result = x509Cert.match(param);
62. console.info('call x509Cert match success');
63. } catch (err) {
64. console.error('call x509Cert match failed');
65. }
66. }
```

### getCRLDistributionPoint12+

支持设备PhonePC/2in1TabletTVWearable

getCRLDistributionPoint(): DataArray

获取X509证书CRL的分发点统一资源标识符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataArray](js-apis-cert.md#dataarray) | 表示X509证书CRL的分发点统一资源标识符。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIIB/jCCAaSgAwIBAgICA+gwCgYIKoZIzj0EAwIwLDELMAkGA1UEBhMCQ04xDTAL\n" +
15. "BgNVBAoMBHRlc3QxDjAMBgNVBAMMBXN1YmNhMB4XDTIzMTAwNzA0MDEwOFoXDTMz\n" +
16. "MTAwNDA0MDEwOFowLDELMAkGA1UEBhMCQ04xDTALBgNVBAoMBHRlc3QxDjAMBgNV\n" +
17. "BAMMBWxvY2FsMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEZDPvdlJI6Yv4fiaR\n" +
18. "nQHcusXVbukk90mQ0rBGOYRikFvgvm5cjTdaUGcQKEtwYIKDQl5n6Pf7ElCJ7GRz\n" +
19. "raWZ+qOBtTCBsjAJBgNVHRMEAjAAMCwGCWCGSAGG+EIBDQQfFh1PcGVuU1NMIEdl\n" +
20. "bmVyYXRlZCBDZXJ0aWZpY2F0ZTAdBgNVHQ4EFgQU63Gbl8gIsUn0VyZ4rya3PCjm\n" +
21. "sfEwHwYDVR0jBBgwFoAU77mynM0rz1SD43DQjleWM7bF+MEwNwYDVR0fBDAwLjAs\n" +
22. "oCqgKIYmaHR0cDovL3Rlc3QudGVzdENSTGRwLmNvbS9DUkxfRFBfMS5jcmwwCgYI\n" +
23. "KoZIzj0EAwIDSAAwRQIhAISKHH9u221mBgdDWfll3loLvEHJ3or9NUO5Zn6SrX6L\n" +
24. "AiAtRlOa6/mTD68faQTdhsAaQP955QfW34B4yFqU2Bq72A==\n" +
25. "-----END CERTIFICATE-----\n";

27. // 证书二进制数据，需业务自行赋值。
28. let encodingBlob: cert.EncodingBlob = {
29. data: stringToUint8Array(certData),
30. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
31. encodingFormat: cert.EncodingFormat.FORMAT_PEM
32. };

34. async function certGetCRLDistributionPoint() {
35. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
36. try {
37. x509Cert = await cert.createX509Cert(encodingBlob);
38. console.info('createX509Cert success');
39. let point = x509Cert.getCRLDistributionPoint();
40. } catch (err) {
41. let e: BusinessError = err as BusinessError;
42. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
43. }
44. }
```

### getIssuerX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

getIssuerX500DistinguishedName(): X500DistinguishedName

获取颁发者的X509可分辨名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [X500DistinguishedName](js-apis-cert.md#x500distinguishedname12) | X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID1TCCAr2gAwIBAgIITXr1++kFUU4wDQYJKoZIhvcNAQELBQAwcDELMAkGA1UE\n" +
15. "BhMCQ04xEjAQBgNVBAgTCWd1YW5nZG9uZzERMA8GA1UEBxMIc2hlbnpoZW4xEjAQ\n" +
16. "BgNVBAoTCXRlc3RTZWNDYTESMBAGA1UECxMJdGVzdFNlY0NhMRIwEAYDVQQDEwl0\n" +
17. "ZXN0U2VjQ2EwHhcNMjMxMjIxMDAwMDAwWhcNMjcxMjIwMjM1OTU5WjBxMQswCQYD\n" +
18. "VQQGEwJDTjEOMAwGA1UECBMFZ2Fuc3UxEDAOBgNVBAcTB2xhbnpob3UxFDASBgNV\n" +
19. "BAoTC3Rlc3RUaGlyZENhMRQwEgYDVQQLEwt0ZXN0VGhpcmRDYTEUMBIGA1UEAxML\n" +
20. "dGVzdFRoaXJkQ2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDJMKSq\n" +
21. "Fn4G4EJATauw+4s+n/JbINBAiuhzURzzdt2T8JJQLDV9RHj4mZt84yv6lqEpl2fm\n" +
22. "gIClfu173pEV51/PSq5IaV481u/Dz/OTy9TwfxmIXAWdNpyodDOg4I9K7LC01ge8\n" +
23. "xxyKFi7k7m2eTGA4dYQM0E0AEXzCpg2JN3IIIPhzHCIVJmYjcbVxiaFkvT4ZFFUk\n" +
24. "4rDSbAQdn6dJ29msrFm8iGhMGC/bzq9Bii38Qg4y4o89QYiboRWCxv3XfuibT+jw\n" +
25. "O3pmfsFuT8/bKOWVm94FmRxiKuj6iE8UVewxtByzDgAsBtJKDjaCv3IkqfbIu+sq\n" +
26. "/eeJkVJRJXAP3ZpLAgMBAAGjcjBwMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0OBBYE\n" +
27. "FIxvPSwEmjOMW10H+gn2gy5HvMmMMAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEE\n" +
28. "BAMCAAcwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTANBgkqhkiG9w0B\n" +
29. "AQsFAAOCAQEAWu0u72g5y1weexPoJQnUgcwVtuC+/tTS9YvyCtKYE91gn97LSWn9\n" +
30. "mXXGmLceU27B8JwhER9JeiQO1SUdDcvlfb5vt6eB+5cbZcgeERUBP8t0znh7DbMg\n" +
31. "4TFjt9gZ970PZ1OlTBNPoZNRBKIox61KVUhiVKTVSbXlVP1yUF1uSlSq+0NYayHw\n" +
32. "MnX1BeLxbAcAsTPYHjoeFJIrGkKlydLyt/8hDQzpLRW5uEUTjjqLh7vef0OaOP80\n" +
33. "MmADt6ojRYvwdMDHF0ASJyupLQ+hiRLVadciK8Z5W34JGN2jwEw5X3nXyAgErIJZ\n" +
34. "pqdTflnFLnSwy5M3QHB+xjYAcS9l1br2LA==\n" +
35. "-----END CERTIFICATE-----\n"

37. // 证书二进制数据，需业务自行赋值。
38. let encodingBlob: cert.EncodingBlob = {
39. data: stringToUint8Array(certData),
40. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
41. encodingFormat: cert.EncodingFormat.FORMAT_PEM
42. };

44. async function certGetIssuerX500DistinguishedName() {
45. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
46. try {
47. x509Cert = await cert.createX509Cert(encodingBlob);
48. console.info('createX509Cert success');
49. let name = x509Cert.getIssuerX500DistinguishedName();
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
```

### getSubjectX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

getSubjectX500DistinguishedName(): X500DistinguishedName

获取证书主题的X509可分辨名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [X500DistinguishedName](js-apis-cert.md#x500distinguishedname12) | X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID1TCCAr2gAwIBAgIITXr1++kFUU4wDQYJKoZIhvcNAQELBQAwcDELMAkGA1UE\n" +
15. "BhMCQ04xEjAQBgNVBAgTCWd1YW5nZG9uZzERMA8GA1UEBxMIc2hlbnpoZW4xEjAQ\n" +
16. "BgNVBAoTCXRlc3RTZWNDYTESMBAGA1UECxMJdGVzdFNlY0NhMRIwEAYDVQQDEwl0\n" +
17. "ZXN0U2VjQ2EwHhcNMjMxMjIxMDAwMDAwWhcNMjcxMjIwMjM1OTU5WjBxMQswCQYD\n" +
18. "VQQGEwJDTjEOMAwGA1UECBMFZ2Fuc3UxEDAOBgNVBAcTB2xhbnpob3UxFDASBgNV\n" +
19. "BAoTC3Rlc3RUaGlyZENhMRQwEgYDVQQLEwt0ZXN0VGhpcmRDYTEUMBIGA1UEAxML\n" +
20. "dGVzdFRoaXJkQ2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDJMKSq\n" +
21. "Fn4G4EJATauw+4s+n/JbINBAiuhzURzzdt2T8JJQLDV9RHj4mZt84yv6lqEpl2fm\n" +
22. "gIClfu173pEV51/PSq5IaV481u/Dz/OTy9TwfxmIXAWdNpyodDOg4I9K7LC01ge8\n" +
23. "xxyKFi7k7m2eTGA4dYQM0E0AEXzCpg2JN3IIIPhzHCIVJmYjcbVxiaFkvT4ZFFUk\n" +
24. "4rDSbAQdn6dJ29msrFm8iGhMGC/bzq9Bii38Qg4y4o89QYiboRWCxv3XfuibT+jw\n" +
25. "O3pmfsFuT8/bKOWVm94FmRxiKuj6iE8UVewxtByzDgAsBtJKDjaCv3IkqfbIu+sq\n" +
26. "/eeJkVJRJXAP3ZpLAgMBAAGjcjBwMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0OBBYE\n" +
27. "FIxvPSwEmjOMW10H+gn2gy5HvMmMMAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEE\n" +
28. "BAMCAAcwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTANBgkqhkiG9w0B\n" +
29. "AQsFAAOCAQEAWu0u72g5y1weexPoJQnUgcwVtuC+/tTS9YvyCtKYE91gn97LSWn9\n" +
30. "mXXGmLceU27B8JwhER9JeiQO1SUdDcvlfb5vt6eB+5cbZcgeERUBP8t0znh7DbMg\n" +
31. "4TFjt9gZ970PZ1OlTBNPoZNRBKIox61KVUhiVKTVSbXlVP1yUF1uSlSq+0NYayHw\n" +
32. "MnX1BeLxbAcAsTPYHjoeFJIrGkKlydLyt/8hDQzpLRW5uEUTjjqLh7vef0OaOP80\n" +
33. "MmADt6ojRYvwdMDHF0ASJyupLQ+hiRLVadciK8Z5W34JGN2jwEw5X3nXyAgErIJZ\n" +
34. "pqdTflnFLnSwy5M3QHB+xjYAcS9l1br2LA==\n" +
35. "-----END CERTIFICATE-----\n"

37. // 证书二进制数据，需业务自行赋值。
38. let encodingBlob: cert.EncodingBlob = {
39. data: stringToUint8Array(certData),
40. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
41. encodingFormat: cert.EncodingFormat.FORMAT_PEM
42. };

44. async function certGetSubjectX500DistinguishedName() {
45. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
46. try {
47. x509Cert = await cert.createX509Cert(encodingBlob);
48. console.info('createX509Cert success');
49. let name = x509Cert.getSubjectX500DistinguishedName();
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
```

### toString12+

支持设备PhonePC/2in1TabletTVWearable

toString(): string

获取对象的字符串类型数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID1TCCAr2gAwIBAgIITXr1++kFUU4wDQYJKoZIhvcNAQELBQAwcDELMAkGA1UE\n" +
15. "BhMCQ04xEjAQBgNVBAgTCWd1YW5nZG9uZzERMA8GA1UEBxMIc2hlbnpoZW4xEjAQ\n" +
16. "BgNVBAoTCXRlc3RTZWNDYTESMBAGA1UECxMJdGVzdFNlY0NhMRIwEAYDVQQDEwl0\n" +
17. "ZXN0U2VjQ2EwHhcNMjMxMjIxMDAwMDAwWhcNMjcxMjIwMjM1OTU5WjBxMQswCQYD\n" +
18. "VQQGEwJDTjEOMAwGA1UECBMFZ2Fuc3UxEDAOBgNVBAcTB2xhbnpob3UxFDASBgNV\n" +
19. "BAoTC3Rlc3RUaGlyZENhMRQwEgYDVQQLEwt0ZXN0VGhpcmRDYTEUMBIGA1UEAxML\n" +
20. "dGVzdFRoaXJkQ2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDJMKSq\n" +
21. "Fn4G4EJATauw+4s+n/JbINBAiuhzURzzdt2T8JJQLDV9RHj4mZt84yv6lqEpl2fm\n" +
22. "gIClfu173pEV51/PSq5IaV481u/Dz/OTy9TwfxmIXAWdNpyodDOg4I9K7LC01ge8\n" +
23. "xxyKFi7k7m2eTGA4dYQM0E0AEXzCpg2JN3IIIPhzHCIVJmYjcbVxiaFkvT4ZFFUk\n" +
24. "4rDSbAQdn6dJ29msrFm8iGhMGC/bzq9Bii38Qg4y4o89QYiboRWCxv3XfuibT+jw\n" +
25. "O3pmfsFuT8/bKOWVm94FmRxiKuj6iE8UVewxtByzDgAsBtJKDjaCv3IkqfbIu+sq\n" +
26. "/eeJkVJRJXAP3ZpLAgMBAAGjcjBwMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0OBBYE\n" +
27. "FIxvPSwEmjOMW10H+gn2gy5HvMmMMAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEE\n" +
28. "BAMCAAcwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTANBgkqhkiG9w0B\n" +
29. "AQsFAAOCAQEAWu0u72g5y1weexPoJQnUgcwVtuC+/tTS9YvyCtKYE91gn97LSWn9\n" +
30. "mXXGmLceU27B8JwhER9JeiQO1SUdDcvlfb5vt6eB+5cbZcgeERUBP8t0znh7DbMg\n" +
31. "4TFjt9gZ970PZ1OlTBNPoZNRBKIox61KVUhiVKTVSbXlVP1yUF1uSlSq+0NYayHw\n" +
32. "MnX1BeLxbAcAsTPYHjoeFJIrGkKlydLyt/8hDQzpLRW5uEUTjjqLh7vef0OaOP80\n" +
33. "MmADt6ojRYvwdMDHF0ASJyupLQ+hiRLVadciK8Z5W34JGN2jwEw5X3nXyAgErIJZ\n" +
34. "pqdTflnFLnSwy5M3QHB+xjYAcS9l1br2LA==\n" +
35. "-----END CERTIFICATE-----\n"

37. // 证书二进制数据，需业务自行赋值。
38. let encodingBlob: cert.EncodingBlob = {
39. data: stringToUint8Array(certData),
40. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
41. encodingFormat: cert.EncodingFormat.FORMAT_PEM
42. };

44. async function certToString() {
45. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
46. try {
47. x509Cert = await cert.createX509Cert(encodingBlob);
48. console.info('createX509Cert success');
49. console.info('certToString success: ' + x509Cert.toString());
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
```

### toString20+

支持设备PhonePC/2in1TabletTVWearable

toString(encodingType: EncodingType): string

根据编码类型获取对象的字符串类型数据。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIDgTCCAmmgAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMFcxCzAJBgNVBAYT\n' +
15. 'AkNOMQ8wDQYDVQQIDAbpmZXopb8xDzANBgNVBAcMBuilv+WuiTEPMA0GA1UECgwG\n' +
16. '5rWL6K+VMRUwEwYDVQQDDAzkuK3mlofmtYvor5UwHhcNMjUwMzA1MDk1MTIzWhcN\n' +
17. 'MzUwMzAzMDk1MTIzWjBXMQswCQYDVQQGEwJDTjEPMA0GA1UECAwG6ZmV6KW/MQ8w\n' +
18. 'DQYDVQQHDAbopb/lrokxDzANBgNVBAoMBua1i+ivlTEVMBMGA1UEAwwM5Lit5paH\n' +
19. '5rWL6K+VMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAkonJ4UIuxRzX\n' +
20. 'gr8fLU1PjadDWJp/GrxkYGe30TXqQHDh7O14Rc0xxacj3aLMNffzj+rhxUzl3C9p\n' +
21. 'wLzIVO2e3iC3Fx2csRzOSIdbimR8879/3uaW8CPkgqlKQw8FDwrGk0S26sdDV8of\n' +
22. '8AAHlrnUO2yyL53rAunn4ZKo4EyxHrvHmZKuv006onj0SByu8RNHx97v+4KaaY7p\n' +
23. 'HngTC55F0KVALiNGygJHeKP7GGxS7kpYV/CvBuABpA00WMqc7nmo2vCa4yC/mIk2\n' +
24. '5CF7l860rQ50HLjrmlDYJHpc8p88NJ2BEyHQWiN4YkSKDAKNr+SssD3Tf2wHSYxA\n' +
25. 'UwdgsatGlwIDAQABo1MwUTAdBgNVHQ4EFgQUMFEfTXLVm7D6fsC7LYtTMhIgVQUw\n' +
26. 'HwYDVR0jBBgwFoAUMFEfTXLVm7D6fsC7LYtTMhIgVQUwDwYDVR0TAQH/BAUwAwEB\n' +
27. '/zANBgkqhkiG9w0BAQsFAAOCAQEABCr9+iK30OSp67ksK1qhkKCzwKYDH2E5KEF4\n' +
28. '1E1/o4haXIR14V+5DGcX/1OH3Znd863TecQdNnCFMGArWygq8j7O0uStbWMb3Rhu\n' +
29. '+7RJ9GOCbBSeR3v2fC6+T3LI0Sm1G77xIYADmHGt33IW0DRKr44iOalwi6IbcqzD\n' +
30. 's9XlNO8e6ht2apeL656fjv1gCo/PA7e+A0QHn6zapggzEccEwKdFixCsw5ZMZaHm\n' +
31. 'adGz3lBCK+0QKYXYL1CtX/6wcDgQ9PuZSgdQgrudLKRN+843m3LJSUJ7AIyL1kQW\n' +
32. 'kY1ah7eSx4wwaKrLOM06ZkzORMnY5GAy8Aup+UCh6mWU3dPv3w==\n' +
33. '-----END CERTIFICATE-----\n';

35. // 证书二进制数据，需业务自行赋值。
36. let encodingBlob: cert.EncodingBlob = {
37. data: stringToUint8Array(certData),
38. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
39. encodingFormat: cert.EncodingFormat.FORMAT_PEM
40. };

42. async function certToString() {
43. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
44. try {
45. x509Cert = await cert.createX509Cert(encodingBlob);
46. console.info('createX509Cert success');
47. console.info('certToString success: ' + x509Cert.toString(cert.EncodingType.ENCODING_UTF8));
48. } catch (err) {
49. let e: BusinessError = err as BusinessError;
50. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
51. }
52. }
```

### hashCode12+

支持设备PhonePC/2in1TabletTVWearable

hashCode(): Uint8Array

获取DER格式数据的哈希值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Uint8Array | DER格式数据的哈希值。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID1TCCAr2gAwIBAgIITXr1++kFUU4wDQYJKoZIhvcNAQELBQAwcDELMAkGA1UE\n" +
15. "BhMCQ04xEjAQBgNVBAgTCWd1YW5nZG9uZzERMA8GA1UEBxMIc2hlbnpoZW4xEjAQ\n" +
16. "BgNVBAoTCXRlc3RTZWNDYTESMBAGA1UECxMJdGVzdFNlY0NhMRIwEAYDVQQDEwl0\n" +
17. "ZXN0U2VjQ2EwHhcNMjMxMjIxMDAwMDAwWhcNMjcxMjIwMjM1OTU5WjBxMQswCQYD\n" +
18. "VQQGEwJDTjEOMAwGA1UECBMFZ2Fuc3UxEDAOBgNVBAcTB2xhbnpob3UxFDASBgNV\n" +
19. "BAoTC3Rlc3RUaGlyZENhMRQwEgYDVQQLEwt0ZXN0VGhpcmRDYTEUMBIGA1UEAxML\n" +
20. "dGVzdFRoaXJkQ2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDJMKSq\n" +
21. "Fn4G4EJATauw+4s+n/JbINBAiuhzURzzdt2T8JJQLDV9RHj4mZt84yv6lqEpl2fm\n" +
22. "gIClfu173pEV51/PSq5IaV481u/Dz/OTy9TwfxmIXAWdNpyodDOg4I9K7LC01ge8\n" +
23. "xxyKFi7k7m2eTGA4dYQM0E0AEXzCpg2JN3IIIPhzHCIVJmYjcbVxiaFkvT4ZFFUk\n" +
24. "4rDSbAQdn6dJ29msrFm8iGhMGC/bzq9Bii38Qg4y4o89QYiboRWCxv3XfuibT+jw\n" +
25. "O3pmfsFuT8/bKOWVm94FmRxiKuj6iE8UVewxtByzDgAsBtJKDjaCv3IkqfbIu+sq\n" +
26. "/eeJkVJRJXAP3ZpLAgMBAAGjcjBwMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0OBBYE\n" +
27. "FIxvPSwEmjOMW10H+gn2gy5HvMmMMAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEE\n" +
28. "BAMCAAcwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTANBgkqhkiG9w0B\n" +
29. "AQsFAAOCAQEAWu0u72g5y1weexPoJQnUgcwVtuC+/tTS9YvyCtKYE91gn97LSWn9\n" +
30. "mXXGmLceU27B8JwhER9JeiQO1SUdDcvlfb5vt6eB+5cbZcgeERUBP8t0znh7DbMg\n" +
31. "4TFjt9gZ970PZ1OlTBNPoZNRBKIox61KVUhiVKTVSbXlVP1yUF1uSlSq+0NYayHw\n" +
32. "MnX1BeLxbAcAsTPYHjoeFJIrGkKlydLyt/8hDQzpLRW5uEUTjjqLh7vef0OaOP80\n" +
33. "MmADt6ojRYvwdMDHF0ASJyupLQ+hiRLVadciK8Z5W34JGN2jwEw5X3nXyAgErIJZ\n" +
34. "pqdTflnFLnSwy5M3QHB+xjYAcS9l1br2LA==\n" +
35. "-----END CERTIFICATE-----\n"

37. // 证书二进制数据，需业务自行赋值。
38. let encodingBlob: cert.EncodingBlob = {
39. data: stringToUint8Array(certData),
40. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
41. encodingFormat: cert.EncodingFormat.FORMAT_PEM
42. };

44. async function certHashCode() {
45. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
46. try {
47. x509Cert = await cert.createX509Cert(encodingBlob);
48. console.info('createX509Cert success');
49. console.info('certHashCode success: ' + x509Cert.hashCode());
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
```

### getExtensionsObject12+

支持设备PhonePC/2in1TabletTVWearable

getExtensionsObject(): CertExtension

获取对应实体的扩展域DER格式数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [CertExtension](js-apis-cert.md#certextension10) | 证书扩展域段类对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID1TCCAr2gAwIBAgIITXr1++kFUU4wDQYJKoZIhvcNAQELBQAwcDELMAkGA1UE\n" +
15. "BhMCQ04xEjAQBgNVBAgTCWd1YW5nZG9uZzERMA8GA1UEBxMIc2hlbnpoZW4xEjAQ\n" +
16. "BgNVBAoTCXRlc3RTZWNDYTESMBAGA1UECxMJdGVzdFNlY0NhMRIwEAYDVQQDEwl0\n" +
17. "ZXN0U2VjQ2EwHhcNMjMxMjIxMDAwMDAwWhcNMjcxMjIwMjM1OTU5WjBxMQswCQYD\n" +
18. "VQQGEwJDTjEOMAwGA1UECBMFZ2Fuc3UxEDAOBgNVBAcTB2xhbnpob3UxFDASBgNV\n" +
19. "BAoTC3Rlc3RUaGlyZENhMRQwEgYDVQQLEwt0ZXN0VGhpcmRDYTEUMBIGA1UEAxML\n" +
20. "dGVzdFRoaXJkQ2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDJMKSq\n" +
21. "Fn4G4EJATauw+4s+n/JbINBAiuhzURzzdt2T8JJQLDV9RHj4mZt84yv6lqEpl2fm\n" +
22. "gIClfu173pEV51/PSq5IaV481u/Dz/OTy9TwfxmIXAWdNpyodDOg4I9K7LC01ge8\n" +
23. "xxyKFi7k7m2eTGA4dYQM0E0AEXzCpg2JN3IIIPhzHCIVJmYjcbVxiaFkvT4ZFFUk\n" +
24. "4rDSbAQdn6dJ29msrFm8iGhMGC/bzq9Bii38Qg4y4o89QYiboRWCxv3XfuibT+jw\n" +
25. "O3pmfsFuT8/bKOWVm94FmRxiKuj6iE8UVewxtByzDgAsBtJKDjaCv3IkqfbIu+sq\n" +
26. "/eeJkVJRJXAP3ZpLAgMBAAGjcjBwMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0OBBYE\n" +
27. "FIxvPSwEmjOMW10H+gn2gy5HvMmMMAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEE\n" +
28. "BAMCAAcwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTANBgkqhkiG9w0B\n" +
29. "AQsFAAOCAQEAWu0u72g5y1weexPoJQnUgcwVtuC+/tTS9YvyCtKYE91gn97LSWn9\n" +
30. "mXXGmLceU27B8JwhER9JeiQO1SUdDcvlfb5vt6eB+5cbZcgeERUBP8t0znh7DbMg\n" +
31. "4TFjt9gZ970PZ1OlTBNPoZNRBKIox61KVUhiVKTVSbXlVP1yUF1uSlSq+0NYayHw\n" +
32. "MnX1BeLxbAcAsTPYHjoeFJIrGkKlydLyt/8hDQzpLRW5uEUTjjqLh7vef0OaOP80\n" +
33. "MmADt6ojRYvwdMDHF0ASJyupLQ+hiRLVadciK8Z5W34JGN2jwEw5X3nXyAgErIJZ\n" +
34. "pqdTflnFLnSwy5M3QHB+xjYAcS9l1br2LA==\n" +
35. "-----END CERTIFICATE-----\n"

37. // 证书二进制数据，需业务自行赋值。
38. let encodingBlob: cert.EncodingBlob = {
39. data: stringToUint8Array(certData),
40. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
41. encodingFormat: cert.EncodingFormat.FORMAT_PEM
42. };

44. async function certGetExtensionsObject() {
45. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
46. try {
47. x509Cert = await cert.createX509Cert(encodingBlob);
48. console.info('createX509Cert success');
49. let object = x509Cert.getExtensionsObject();
50. } catch (err) {
51. let e: BusinessError = err as BusinessError;
52. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
53. }
54. }
```

## cert.createCertExtension10+

支持设备PhonePC/2in1TabletTVWearable

createCertExtension(inStream : EncodingBlob, callback : AsyncCallback<CertExtension>) : void

表示创建证书扩展域段的对象，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书扩展域段序列化数据。 |
| callback | AsyncCallback<[CertExtension](js-apis-cert.md#certextension10)> | 是 | 回调函数，表示扩展域段对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // 证书扩展域段二进制数据，需业务自行赋值。
4. let extData = new Uint8Array([
5. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
6. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
7. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
8. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
9. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
10. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
11. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
12. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
13. 0xD9, 0xE4
14. ]);

16. let encodingBlob: cert.EncodingBlob = {
17. data: extData,
18. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
19. encodingFormat: cert.EncodingFormat.FORMAT_DER
20. };

22. cert.createCertExtension(encodingBlob, (error, certExt) => {
23. if (error) {
24. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
25. } else {
26. console.info('createCertExtension success');
27. }
28. });
```

## cert.createCertExtension10+

支持设备PhonePC/2in1TabletTVWearable

createCertExtension(inStream : EncodingBlob) : Promise<CertExtension>

表示创建证书扩展域段的对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书扩展域段序列化数据。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[CertExtension](js-apis-cert.md#certextension10)> | 表示证书扩展域段对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 证书扩展域段二进制数据，需业务自行赋值。
5. let extData = new Uint8Array([
6. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
7. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
8. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
9. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
10. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
11. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
12. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
13. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
14. 0xD9, 0xE4
15. ]);

17. let encodingBlob: cert.EncodingBlob = {
18. data: extData,
19. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
20. encodingFormat: cert.EncodingFormat.FORMAT_DER
21. };

23. cert.createCertExtension(encodingBlob).then(certExt => {
24. console.info('createCertExtension success');
25. }).catch((error: BusinessError) => {
26. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
27. });
```

## CertExtension10+

支持设备PhonePC/2in1TabletTVWearable

证书扩展域段类。

### getEncoded10+

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : EncodingBlob

表示获取证书扩展域段序列化数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [EncodingBlob](js-apis-cert.md#encodingblob) | 表示证书扩展域段序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 证书扩展域段二进制数据，需业务自行赋值。
5. let extData = new Uint8Array([
6. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
7. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
8. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
9. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
10. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
11. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
12. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
13. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
14. 0xD9, 0xE4
15. ]);

17. let encodingBlob: cert.EncodingBlob = {
18. data: extData,
19. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
20. encodingFormat: cert.EncodingFormat.FORMAT_DER
21. };

23. cert.createCertExtension(encodingBlob, (error, certExt) => {
24. if (error) {
25. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
26. } else {
27. console.info('createCertExtension success');
28. try {
29. let extEncodedBlob = certExt.getEncoded();
30. } catch (err) {
31. let e: BusinessError = err as BusinessError;
32. console.error('ext getEncoded failed, errCode: ' + e.code + ', errMsg: ' + e.message);
33. }
34. }
35. });
```

### getOidList10+

支持设备PhonePC/2in1TabletTVWearable

getOidList(valueType : ExtensionOidType) : DataArray

表示获取证书扩展域段对象标识符列表。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| valueType | [ExtensionOidType](js-apis-cert.md#extensionoidtype10) | 是 | 表示证书扩展域段对象标识符类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataArray](js-apis-cert.md#dataarray) | 表示证书扩展域段对象标识符列表。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 证书扩展域段二进制数据，需业务自行赋值。
5. let extData = new Uint8Array([
6. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
7. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
8. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
9. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
10. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
11. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
12. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
13. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
14. 0xD9, 0xE4
15. ]);

17. let encodingBlob: cert.EncodingBlob = {
18. data: extData,
19. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
20. encodingFormat: cert.EncodingFormat.FORMAT_DER
21. };

23. cert.createCertExtension(encodingBlob, (error, certExt) => {
24. if (error) {
25. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
26. } else {
27. console.info('createCertExtension success');
28. try {
29. let oidList = certExt.getOidList(cert.ExtensionOidType.EXTENSION_OID_TYPE_ALL);
30. } catch (err) {
31. let e: BusinessError = err as BusinessError;
32. console.error('ext getOidList failed, errCode: ' + e.code + ', errMsg: ' + e.message);
33. }
34. }
35. });
```

### getEntry10+

支持设备PhonePC/2in1TabletTVWearable

getEntry(valueType: ExtensionEntryType, oid : DataBlob) : DataBlob

表示获取证书扩展域段对象信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| valueType | [ExtensionEntryType](js-apis-cert.md#extensionentrytype10) | 是 | 表示证书扩展域段获取的类型。 |
| oid | [DataBlob](js-apis-cert.md#datablob) | 是 | 表示证书扩展域段获取的对象标识符。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示证书扩展域段对象的数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 证书扩展域段二进制数据，需业务自行赋值。
5. let extData = new Uint8Array([
6. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
7. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
8. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
9. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
10. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
11. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
12. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
13. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
14. 0xD9, 0xE4
15. ]);

17. let encodingBlob: cert.EncodingBlob = {
18. data: extData,
19. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
20. encodingFormat: cert.EncodingFormat.FORMAT_DER
21. };

23. cert.createCertExtension(encodingBlob, (error, certExt) => {
24. if (error) {
25. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
26. } else {
27. console.info('createCertExtension success');
28. let oid = new Uint8Array([0x32, 0x2e, 0x35, 0x2e, 0x32, 0x39, 0x2e, 0x31, 0x35]);
29. let oidBlob: cert.DataBlob = {
30. data: oid
31. }
32. try {
33. let entry = certExt.getEntry(cert.ExtensionEntryType.EXTENSION_ENTRY_TYPE_ENTRY, oidBlob);
34. } catch (err) {
35. let e: BusinessError = err as BusinessError;
36. console.error('ext getEntry failed, errCode: ' + e.code + ', errMsg: ' + e.message);
37. }
38. }
39. });
```

### checkCA10+

支持设备PhonePC/2in1TabletTVWearable

checkCA() : number

表示校验证书是否为CA证书。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 当证书扩展域段中密钥用途包含签名用途，并且基本约束中cA字段为true时，表示证书为CA证书。如果不是CA，则返回-1；否则返回基本约束中的路径长度。如果证书是CA证书，但是基本约束中未给定路径长度，则返回-2，表示无路径长度限制。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // 证书扩展域段二进制数据，需业务自行赋值。
5. let extData = new Uint8Array([
6. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
7. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
8. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
9. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
10. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
11. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
12. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
13. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
14. 0xD9, 0xE4
15. ]);

17. let encodingBlob: cert.EncodingBlob = {
18. data: extData,
19. // 根据encodingData的格式进行赋值，仅支持FORMAT_DER。
20. encodingFormat: cert.EncodingFormat.FORMAT_DER
21. };
22. cert.createCertExtension(encodingBlob, (error, certExt) => {
23. if (error) {
24. console.error('createCertExtension failed, errCode: ' + error.code + ', errMsg: ' + error.message);
25. } else {
26. console.info('createCertExtension success');
27. try {
28. let res = certExt.checkCA();
29. } catch (err) {
30. let e: BusinessError = err as BusinessError;
31. console.error('ext checkCA failed, errCode: ' + e.code + ', errMsg: ' + e.message);
32. }
33. }
34. });
```

### hasUnsupportedCriticalExtension11+

支持设备PhonePC/2in1TabletTVWearable

hasUnsupportedCriticalExtension(): boolean

判断是否存在不支持的关键扩展。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 当存在不支持的关键扩展时，该方法返回true，否则返回false。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let encodingData = new Uint8Array([
5. 0x30, 0x40, 0x30, 0x0F, 0x06, 0x03, 0x55, 0x1D,
6. 0x13, 0x01, 0x01, 0xFF, 0x04, 0x05, 0x30, 0x03,
7. 0x01, 0x01, 0xFF, 0x30, 0x0E, 0x06, 0x03, 0x55,
8. 0x1D, 0x0F, 0x01, 0x01, 0xFF, 0x04, 0x04, 0x03,
9. 0x02, 0x01, 0xC6, 0x30, 0x1D, 0x06, 0x03, 0x55,
10. 0x1D, 0x0E, 0x04, 0x16, 0x04, 0x14, 0xE0, 0x8C,
11. 0x9B, 0xDB, 0x25, 0x49, 0xB3, 0xF1, 0x7C, 0x86,
12. 0xD6, 0xB2, 0x42, 0x87, 0x0B, 0xD0, 0x6B, 0xA0,
13. 0xD9, 0xE4
14. ]);
15. let encodingBlob: cert.EncodingBlob = {
16. data: new Uint8Array(encodingData),
17. encodingFormat: cert.EncodingFormat.FORMAT_DER
18. };

20. cert.createCertExtension(encodingBlob).then((extensionObj) => {
21. console.info('createCertExtension success!');
22. const result = extensionObj.hasUnsupportedCriticalExtension()
23. console.info('has unsupported critical extension result is:' + result);
24. }).catch((err: BusinessError) => {
25. console.error('createCertExtension failed');
26. });
```

## cert.createX509Crl(deprecated)

支持设备PhonePC/2in1TabletTVWearable

createX509Crl(inStream : EncodingBlob, callback : AsyncCallback<X509Crl>) : void

表示创建X509证书吊销列表的对象，使用Callback回调异步返回结果。

说明

从API version 11开始废弃，建议使用[cert.createX509CRL](js-apis-cert.md#certcreatex509crl11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书吊销列表序列化数据。 |
| callback | AsyncCallback<[X509Crl](js-apis-cert.md#x509crldeprecated)> | 是 | 回调函数，表示证书吊销列表对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
29. if (error) {
30. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Crl success');
33. }
34. });
```

## cert.createX509Crl(deprecated)

支持设备PhonePC/2in1TabletTVWearable

createX509Crl(inStream : EncodingBlob) : Promise<X509Crl>

表示创建X509证书吊销列表的对象，使用Promise方式异步返回结果。

说明

从API version 11开始废弃，建议使用[cert.createX509CRL](js-apis-cert.md#certcreatex509crl11-1)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书吊销列表序列化数据。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[X509Crl](js-apis-cert.md#x509crldeprecated)> | 表示证书吊销列表对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob).then(x509Crl => {
30. console.info('createX509Crl success');
31. }).catch((error: BusinessError) => {
32. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. });
```

## cert.createX509CRL11+

支持设备PhonePC/2in1TabletTVWearable

createX509CRL(inStream : EncodingBlob, callback : AsyncCallback<X509CRL>) : void

表示创建X509证书吊销列表的对象，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书吊销列表序列化数据。当前支持的数据长度不超过8192字节。 |
| callback | AsyncCallback<[X509CRL](js-apis-cert.md#x509crl11)> | 是 | 回调函数，表示证书吊销列表对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (error, X509CRL) => {
29. if (error) {
30. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509CRL success');
33. }
34. });
```

## cert.createX509CRL11+

支持设备PhonePC/2in1TabletTVWearable

createX509CRL(inStream : EncodingBlob) : Promise<X509CRL>

表示创建X509证书吊销列表的对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | 表示证书吊销列表序列化数据。当前支持的数据长度不超过8192字节。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[X509CRL](js-apis-cert.md#x509crl11)> | 表示证书吊销列表对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob).then(X509CRL => {
30. console.info('createX509CRL success');
31. }).catch((error: BusinessError) => {
32. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
33. });
```

## X509Crl(deprecated)

支持设备PhonePC/2in1TabletTVWearable

X509证书吊销列表对象。

说明

从API version 11开始废弃，建议使用[X509CRL](js-apis-cert.md#x509crl11)替代。

### isRevoked(deprecated)

支持设备PhonePC/2in1TabletTVWearable

isRevoked(cert : X509Cert) : boolean

表示检查证书是否吊销。

说明

从API version 11开始废弃，建议使用[X509CRL.isRevoked](js-apis-cert.md#isrevoked11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | X509Cert | 是 | 表示被检查的证书对象。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 表示证书吊销状态，true表示已吊销，false表示未吊销。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. let certData = '-----BEGIN CERTIFICATE-----\n' +
23. 'MIIBLzCB1QIUO/QDVJwZLIpeJyPjyTvE43xvE5cwCgYIKoZIzj0EAwIwGjEYMBYG\n' +
24. 'A1UEAwwPRXhhbXBsZSBSb290IENBMB4XDTIzMDkwNDExMjAxOVoXDTI2MDUzMDEx\n' +
25. 'MjAxOVowGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYI\n' +
26. 'KoZIzj0DAQcDQgAEHjG74yMIueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTa\n' +
27. 'tUsU0i/sePnrKglj2H8Abbx9PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEA\n' +
28. '0ce/fvA4tckNZeB865aOApKXKlBjiRlaiuq5mEEqvNACIQDPD9WyC21MXqPBuRUf\n' +
29. 'BetUokslUfjT6+s/X4ByaxycAA==\n' +
30. '-----END CERTIFICATE-----\n';

32. // 证书吊销列表二进制数据，需业务自行赋值。
33. let encodingBlob: cert.EncodingBlob = {
34. data: stringToUint8Array(crlData),
35. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
36. encodingFormat: cert.EncodingFormat.FORMAT_PEM
37. };

39. let certEncodingBlob: cert.EncodingBlob = {
40. data: stringToUint8Array(certData),
41. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
42. encodingFormat: cert.EncodingFormat.FORMAT_PEM
43. };

45. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
46. if (error) {
47. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
48. } else {
49. console.info('createX509Crl success');
50. // Create an X509Cert instance.
51. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
52. if (error) {
53. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
54. } else {
55. try {
56. let revokedFlag = x509Crl.isRevoked(x509Cert);
57. } catch (error) {
58. let e: BusinessError = error as BusinessError;
59. console.error('isRevoked failed, errCode: ' + e.code + ', errMsg: ' + e.message);
60. }
61. }
62. });
63. }
64. });
```

### getType(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getType() : string

表示获取证书吊销列表类型。

说明

从API version 11开始废弃，建议使用[X509CRL.getType](js-apis-cert.md#gettype11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示证书吊销列表类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
29. if (error) {
30. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Crl success');
33. let type = x509Crl.getType();
34. }
35. });
```

### getEncoded(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getEncoded(callback : AsyncCallback<EncodingBlob>) : void

表示获取X509证书吊销列表的序列化数据，使用Callback回调异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRL.getEncoded](js-apis-cert.md#getencoded11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[EncodingBlob](js-apis-cert.md#encodingblob)> | 是 | 回调函数，表示X509证书吊销列表的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
29. if (error) {
30. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Crl success');
33. x509Crl.getEncoded((error, data) => {
34. if (error) {
35. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
36. } else {
37. console.info('getEncoded success');
38. }
39. });
40. }
41. });
```

### getEncoded(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : Promise<EncodingBlob>

表示获取X509证书吊销列表的序列化数据，使用Promise方式异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRL.getEncoded](js-apis-cert.md#getencoded11-1)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[EncodingBlob](js-apis-cert.md#encodingblob)> | 表示X509证书吊销列表的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob).then(x509Crl => {
30. console.info('createX509Crl success');
31. x509Crl.getEncoded().then(result => {
32. console.info('getEncoded success');
33. }).catch((error: BusinessError) => {
34. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. });
36. }).catch((error: BusinessError) => {
37. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. });
```

### verify(deprecated)

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey, callback : AsyncCallback<void>) : void

表示对X509证书吊销列表进行验签，使用Callback回调异步返回结果。验签支持RSA算法。

说明

从API version 11开始废弃，建议使用[X509CRL.verify](js-apis-cert.md#verify11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 表示用于验签的公钥对象。 |
| callback | AsyncCallback<void> | 是 | 回调函数,使用AsyncCallback的第一个error参数判断是否验签成功，error为null表示成功，error不为null表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { cryptoFramework } from '@kit.CryptoArchitectureKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';

23. let pubKeyData = new Uint8Array([
24. 0x30, 0x81, 0x9F, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x01, 0x01,
25. 0x05, 0x00, 0x03, 0x81, 0x8D, 0x00, 0x30, 0x81, 0x89, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D,
26. 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED, 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE,
27. 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67, 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C,
28. 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20, 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66,
29. 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4, 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0,
30. 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23, 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C,
31. 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22, 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65,
32. 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14, 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA,
33. 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91, 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01,
34. 0x00, 0x01
35. ]);

37. let priKeyData = new Uint8Array([
38. 0x30, 0x82, 0x02, 0x77, 0x02, 0x01, 0x00, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7,
39. 0x0D, 0x01, 0x01, 0x01, 0x05, 0x00, 0x04, 0x82, 0x02, 0x61, 0x30, 0x82, 0x02, 0x5D, 0x02, 0x01,
40. 0x00, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D, 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED,
41. 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE, 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67,
42. 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C, 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20,
43. 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66, 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4,
44. 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0, 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23,
45. 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C, 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22,
46. 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65, 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14,
47. 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA, 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91,
48. 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01, 0x00, 0x01, 0x02, 0x81, 0x80, 0x5A, 0xCF, 0x0F,
49. 0xF5, 0xA6, 0x1C, 0x19, 0x65, 0x8C, 0x94, 0x40, 0xF6, 0x84, 0x28, 0x74, 0x40, 0x42, 0x34, 0xDE,
50. 0xC3, 0x00, 0x5E, 0x72, 0x4D, 0x96, 0xE9, 0x4C, 0xBD, 0xC9, 0xDB, 0x14, 0x9F, 0xD5, 0xBB, 0xA9,
51. 0x0C, 0x20, 0xC2, 0xBE, 0x7A, 0x80, 0x89, 0xEC, 0x99, 0x04, 0xF0, 0xEE, 0x7B, 0x83, 0x20, 0x1D,
52. 0x37, 0x19, 0x55, 0x85, 0xF6, 0x8E, 0x3B, 0xFB, 0x16, 0xF3, 0xD3, 0x6F, 0xEE, 0x73, 0x12, 0x53,
53. 0xCA, 0x77, 0xD7, 0x6C, 0x29, 0xF5, 0x08, 0xA3, 0x09, 0x01, 0x0B, 0x00, 0x05, 0x57, 0xAD, 0x4D,
54. 0xF0, 0x92, 0xB2, 0x5A, 0x8B, 0x19, 0x09, 0x81, 0x86, 0xFE, 0x66, 0xB9, 0x33, 0x88, 0x28, 0xF3,
55. 0x37, 0x73, 0x09, 0x5F, 0xD7, 0xC9, 0xC6, 0xFA, 0x13, 0x74, 0xFE, 0xAE, 0x53, 0xA9, 0x71, 0x67,
56. 0xCE, 0x3A, 0xE6, 0x8D, 0x35, 0xD1, 0xB8, 0xFD, 0x6F, 0x0D, 0x43, 0xC2, 0xD1, 0x02, 0x41, 0x00,
57. 0xF7, 0x33, 0xE5, 0x6C, 0x29, 0x5A, 0x30, 0x58, 0xA4, 0x52, 0x65, 0xA0, 0x39, 0xC2, 0xE8, 0xAE,
58. 0x5F, 0xA3, 0x2D, 0x0C, 0x65, 0xB1, 0x7B, 0xFD, 0x92, 0xBF, 0x47, 0x87, 0x97, 0x40, 0xCB, 0x54,
59. 0xF9, 0xBB, 0x50, 0x27, 0x70, 0x51, 0xD0, 0xD8, 0x48, 0x0D, 0xC6, 0x47, 0x60, 0xF8, 0x4E, 0x0A,
60. 0x32, 0x76, 0x6D, 0xA4, 0xBA, 0x40, 0xE5, 0x58, 0xF8, 0x4A, 0x39, 0x4E, 0xF8, 0x3F, 0x4E, 0x2D,
61. 0x02, 0x41, 0x00, 0xE4, 0x23, 0x2A, 0x5F, 0x59, 0xCF, 0x7C, 0x91, 0x24, 0x0D, 0xA2, 0x44, 0x17,
62. 0xCD, 0x37, 0xDE, 0x1F, 0x53, 0x4D, 0x33, 0x9F, 0x90, 0x4D, 0xD9, 0x72, 0x64, 0x25, 0xBA, 0xAB,
63. 0x47, 0x91, 0xC4, 0x99, 0x95, 0x86, 0xB5, 0x8A, 0xEA, 0x77, 0xF7, 0x64, 0x72, 0x5E, 0xB7, 0xBB,
64. 0x16, 0xA1, 0x64, 0xA4, 0xE1, 0x2D, 0x76, 0x6D, 0xEF, 0xB1, 0x5E, 0xD6, 0x17, 0xE8, 0xAA, 0xB6,
65. 0xA0, 0xD9, 0x85, 0x02, 0x41, 0x00, 0xDF, 0xC8, 0x5B, 0x28, 0x4F, 0x47, 0x15, 0xFD, 0x28, 0xC4,
66. 0x6E, 0xBB, 0x5D, 0x8E, 0xD4, 0x95, 0x06, 0x7E, 0xF1, 0x89, 0x07, 0x86, 0x64, 0x78, 0x69, 0x20,
67. 0x3F, 0xE0, 0xBF, 0x4C, 0x28, 0xC6, 0x04, 0x4D, 0x4D, 0x82, 0x66, 0x6B, 0xAA, 0x64, 0x20, 0xD6,
68. 0x57, 0x68, 0xC6, 0xA0, 0x02, 0x05, 0xB9, 0x28, 0xFC, 0x98, 0xE3, 0x03, 0x5C, 0x9B, 0xEE, 0x29,
69. 0x43, 0x37, 0xFA, 0x03, 0x55, 0x01, 0x02, 0x40, 0x69, 0x5B, 0x7C, 0x24, 0x10, 0xDB, 0xEB, 0x91,
70. 0x33, 0xEF, 0x3F, 0xF2, 0xE6, 0x73, 0x15, 0xCB, 0xF4, 0xF7, 0x89, 0x7D, 0xBF, 0xC0, 0xEA, 0xD2,
71. 0xF3, 0x2B, 0x20, 0xE9, 0x76, 0x54, 0x55, 0x13, 0x50, 0x42, 0x67, 0xB5, 0xCB, 0x73, 0xC0, 0xF7,
72. 0x75, 0x62, 0x04, 0x30, 0x21, 0xAC, 0xAF, 0xD8, 0x44, 0xF4, 0xE1, 0x04, 0x02, 0x7D, 0x61, 0x92,
73. 0x84, 0x99, 0x02, 0x10, 0x64, 0xCB, 0x1F, 0xE9, 0x02, 0x41, 0x00, 0xAB, 0x4B, 0x7D, 0x90, 0x7C,
74. 0x57, 0x08, 0x6B, 0xC0, 0x43, 0x72, 0x09, 0x8A, 0x18, 0x35, 0x36, 0x64, 0x9D, 0x84, 0x8D, 0xF1,
75. 0x84, 0x94, 0x48, 0xC6, 0x80, 0x9D, 0xB9, 0xA2, 0x58, 0x0A, 0x4D, 0x0A, 0xCA, 0x1E, 0xD6, 0x05,
76. 0x55, 0x5B, 0xFE, 0xD7, 0xAA, 0x70, 0xED, 0x76, 0xB3, 0x40, 0x2E, 0xA0, 0xB3, 0x32, 0x37, 0xB0,
77. 0xA0, 0xB9, 0x96, 0x2D, 0xC4, 0x70, 0xE9, 0x99, 0x10, 0x67, 0x8D
78. ]);

80. // 证书吊销列表二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(crlData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
88. if (error) {
89. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
90. } else {
91. console.info('createX509Crl success');
92. try {
93. // Generate the public key by AsyKeyGenerator.
94. let keyGenerator = cryptoFramework.createAsyKeyGenerator('RSA1024|PRIMES_3');
95. console.info('createAsyKeyGenerator success');
96. let priEncodingBlob: cryptoFramework.DataBlob = {
97. data: priKeyData,
98. };
99. let pubEncodingBlob: cryptoFramework.DataBlob = {
100. data: pubKeyData,
101. };
102. keyGenerator.convertKey(pubEncodingBlob, priEncodingBlob, (e, keyPair) => {
103. if (e) {
104. console.error('convert key failed, message: ' + e.message + 'code: ' + e.code);
105. } else {
106. console.info('convert key success');
107. x509Crl.verify(keyPair.pubKey, (err, data) => {
108. if (err) {
109. console.error('verify failed, errCode: ' + err.code + ', errMsg: ' + err.message);
110. } else  {
111. console.info('verify success');
112. }
113. });
114. }
115. })
116. } catch (error) {
117. let e: BusinessError = error as BusinessError;
118. console.error('get pubKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
119. }
120. }
121. });
```

### verify(deprecated)

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey) : Promise<void>

表示对X509证书吊销列表进行验签，使用Promise方式异步返回结果。验签支持RSA算法。

说明

从API version 11开始废弃，建议使用[X509CRL.verify](js-apis-cert.md#verify11-1)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 表示用于验签的公钥对象。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { cryptoFramework } from '@kit.CryptoArchitectureKit'
3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';

23. let pubKeyData = new Uint8Array([
24. 0x30, 0x81, 0x9F, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x01, 0x01,
25. 0x05, 0x00, 0x03, 0x81, 0x8D, 0x00, 0x30, 0x81, 0x89, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D,
26. 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED, 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE,
27. 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67, 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C,
28. 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20, 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66,
29. 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4, 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0,
30. 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23, 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C,
31. 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22, 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65,
32. 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14, 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA,
33. 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91, 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01,
34. 0x00, 0x01
35. ]);

37. let priKeyData = new Uint8Array([
38. 0x30, 0x82, 0x02, 0x77, 0x02, 0x01, 0x00, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7,
39. 0x0D, 0x01, 0x01, 0x01, 0x05, 0x00, 0x04, 0x82, 0x02, 0x61, 0x30, 0x82, 0x02, 0x5D, 0x02, 0x01,
40. 0x00, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D, 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED,
41. 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE, 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67,
42. 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C, 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20,
43. 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66, 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4,
44. 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0, 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23,
45. 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C, 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22,
46. 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65, 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14,
47. 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA, 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91,
48. 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01, 0x00, 0x01, 0x02, 0x81, 0x80, 0x5A, 0xCF, 0x0F,
49. 0xF5, 0xA6, 0x1C, 0x19, 0x65, 0x8C, 0x94, 0x40, 0xF6, 0x84, 0x28, 0x74, 0x40, 0x42, 0x34, 0xDE,
50. 0xC3, 0x00, 0x5E, 0x72, 0x4D, 0x96, 0xE9, 0x4C, 0xBD, 0xC9, 0xDB, 0x14, 0x9F, 0xD5, 0xBB, 0xA9,
51. 0x0C, 0x20, 0xC2, 0xBE, 0x7A, 0x80, 0x89, 0xEC, 0x99, 0x04, 0xF0, 0xEE, 0x7B, 0x83, 0x20, 0x1D,
52. 0x37, 0x19, 0x55, 0x85, 0xF6, 0x8E, 0x3B, 0xFB, 0x16, 0xF3, 0xD3, 0x6F, 0xEE, 0x73, 0x12, 0x53,
53. 0xCA, 0x77, 0xD7, 0x6C, 0x29, 0xF5, 0x08, 0xA3, 0x09, 0x01, 0x0B, 0x00, 0x05, 0x57, 0xAD, 0x4D,
54. 0xF0, 0x92, 0xB2, 0x5A, 0x8B, 0x19, 0x09, 0x81, 0x86, 0xFE, 0x66, 0xB9, 0x33, 0x88, 0x28, 0xF3,
55. 0x37, 0x73, 0x09, 0x5F, 0xD7, 0xC9, 0xC6, 0xFA, 0x13, 0x74, 0xFE, 0xAE, 0x53, 0xA9, 0x71, 0x67,
56. 0xCE, 0x3A, 0xE6, 0x8D, 0x35, 0xD1, 0xB8, 0xFD, 0x6F, 0x0D, 0x43, 0xC2, 0xD1, 0x02, 0x41, 0x00,
57. 0xF7, 0x33, 0xE5, 0x6C, 0x29, 0x5A, 0x30, 0x58, 0xA4, 0x52, 0x65, 0xA0, 0x39, 0xC2, 0xE8, 0xAE,
58. 0x5F, 0xA3, 0x2D, 0x0C, 0x65, 0xB1, 0x7B, 0xFD, 0x92, 0xBF, 0x47, 0x87, 0x97, 0x40, 0xCB, 0x54,
59. 0xF9, 0xBB, 0x50, 0x27, 0x70, 0x51, 0xD0, 0xD8, 0x48, 0x0D, 0xC6, 0x47, 0x60, 0xF8, 0x4E, 0x0A,
60. 0x32, 0x76, 0x6D, 0xA4, 0xBA, 0x40, 0xE5, 0x58, 0xF8, 0x4A, 0x39, 0x4E, 0xF8, 0x3F, 0x4E, 0x2D,
61. 0x02, 0x41, 0x00, 0xE4, 0x23, 0x2A, 0x5F, 0x59, 0xCF, 0x7C, 0x91, 0x24, 0x0D, 0xA2, 0x44, 0x17,
62. 0xCD, 0x37, 0xDE, 0x1F, 0x53, 0x4D, 0x33, 0x9F, 0x90, 0x4D, 0xD9, 0x72, 0x64, 0x25, 0xBA, 0xAB,
63. 0x47, 0x91, 0xC4, 0x99, 0x95, 0x86, 0xB5, 0x8A, 0xEA, 0x77, 0xF7, 0x64, 0x72, 0x5E, 0xB7, 0xBB,
64. 0x16, 0xA1, 0x64, 0xA4, 0xE1, 0x2D, 0x76, 0x6D, 0xEF, 0xB1, 0x5E, 0xD6, 0x17, 0xE8, 0xAA, 0xB6,
65. 0xA0, 0xD9, 0x85, 0x02, 0x41, 0x00, 0xDF, 0xC8, 0x5B, 0x28, 0x4F, 0x47, 0x15, 0xFD, 0x28, 0xC4,
66. 0x6E, 0xBB, 0x5D, 0x8E, 0xD4, 0x95, 0x06, 0x7E, 0xF1, 0x89, 0x07, 0x86, 0x64, 0x78, 0x69, 0x20,
67. 0x3F, 0xE0, 0xBF, 0x4C, 0x28, 0xC6, 0x04, 0x4D, 0x4D, 0x82, 0x66, 0x6B, 0xAA, 0x64, 0x20, 0xD6,
68. 0x57, 0x68, 0xC6, 0xA0, 0x02, 0x05, 0xB9, 0x28, 0xFC, 0x98, 0xE3, 0x03, 0x5C, 0x9B, 0xEE, 0x29,
69. 0x43, 0x37, 0xFA, 0x03, 0x55, 0x01, 0x02, 0x40, 0x69, 0x5B, 0x7C, 0x24, 0x10, 0xDB, 0xEB, 0x91,
70. 0x33, 0xEF, 0x3F, 0xF2, 0xE6, 0x73, 0x15, 0xCB, 0xF4, 0xF7, 0x89, 0x7D, 0xBF, 0xC0, 0xEA, 0xD2,
71. 0xF3, 0x2B, 0x20, 0xE9, 0x76, 0x54, 0x55, 0x13, 0x50, 0x42, 0x67, 0xB5, 0xCB, 0x73, 0xC0, 0xF7,
72. 0x75, 0x62, 0x04, 0x30, 0x21, 0xAC, 0xAF, 0xD8, 0x44, 0xF4, 0xE1, 0x04, 0x02, 0x7D, 0x61, 0x92,
73. 0x84, 0x99, 0x02, 0x10, 0x64, 0xCB, 0x1F, 0xE9, 0x02, 0x41, 0x00, 0xAB, 0x4B, 0x7D, 0x90, 0x7C,
74. 0x57, 0x08, 0x6B, 0xC0, 0x43, 0x72, 0x09, 0x8A, 0x18, 0x35, 0x36, 0x64, 0x9D, 0x84, 0x8D, 0xF1,
75. 0x84, 0x94, 0x48, 0xC6, 0x80, 0x9D, 0xB9, 0xA2, 0x58, 0x0A, 0x4D, 0x0A, 0xCA, 0x1E, 0xD6, 0x05,
76. 0x55, 0x5B, 0xFE, 0xD7, 0xAA, 0x70, 0xED, 0x76, 0xB3, 0x40, 0x2E, 0xA0, 0xB3, 0x32, 0x37, 0xB0,
77. 0xA0, 0xB9, 0x96, 0x2D, 0xC4, 0x70, 0xE9, 0x99, 0x10, 0x67, 0x8D
78. ]);

80. // 证书吊销列表二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(crlData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. cert.createX509Crl(encodingBlob).then(x509Crl => {
88. console.info('createX509Crl success');

90. try {
91. // 生成公钥对象。
92. let keyGenerator = cryptoFramework.createAsyKeyGenerator('RSA1024|PRIMES_3');
93. console.info('createAsyKeyGenerator success');
94. let priEncodingBlob: cryptoFramework.DataBlob = {
95. data: priKeyData,
96. };
97. let pubEncodingBlob: cryptoFramework.DataBlob = {
98. data: pubKeyData,
99. };
100. keyGenerator.convertKey(pubEncodingBlob, priEncodingBlob).then((keyPair) => {
101. console.info('convert key success');
102. x509Crl.verify(keyPair.pubKey).then(result => {
103. console.info('verify success');
104. }).catch((error: BusinessError) => {
105. console.error('verify failed, errCode: ' + error.code + ', errMsg: ' + error.message);
106. });
107. }).catch((error: BusinessError) => {
108. console.error('convert key failed, message: ' + error.message + 'code: ' + error.code);
109. });
110. } catch (error) {
111. let e: BusinessError = error as BusinessError;
112. console.error('get pubKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
113. }
114. }).catch((error: BusinessError) => {
115. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
116. });
```

### getVersion(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getVersion() : number

表示获取X509证书吊销列表的版本号。

说明

从API version 11开始废弃，建议使用[X509CRL.getVersion](js-apis-cert.md#getversion11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示获取X509证书吊销列表的版本号。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
29. if (error) {
30. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Crl success');
33. let version = x509Crl.getVersion();
34. }
35. });
```

### getIssuerName(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getIssuerName() : DataBlob

表示获取X509证书吊销列表颁发者名称。

说明

从API version 11开始废弃，建议使用[X509CRL.getIssuerName](js-apis-cert.md#getissuername11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表颁发者名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let issuerName = x509Crl.getIssuerName();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getIssuerName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getLastUpdate(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getLastUpdate() : string

表示获取X509证书吊销列表最后一次更新日期，日期为ASN.1时间格式。

说明

从API version 11开始废弃，建议使用[X509CRL.getLastUpdate](js-apis-cert.md#getlastupdate11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表最后一次更新日期，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let lastUpdate = x509Crl.getLastUpdate();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getLastUpdate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getNextUpdate(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getNextUpdate() : string

表示获取证书吊销列表下一次更新的日期，日期为ASN.1时间格式。

说明

从API version 11开始废弃，建议使用[X509CRL.getNextUpdate](js-apis-cert.md#getnextupdate11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表下一次更新的日期，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let nextUpdate = x509Crl.getNextUpdate();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getNextUpdate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getRevokedCert(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRevokedCert(serialNumber : number) : X509CrlEntry

表示通过指定证书序列号获取被吊销X509证书对象。

说明

从API version 11开始废弃，建议使用[X509CRL.getRevokedCert](js-apis-cert.md#getrevokedcert11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| serialNumber | number | 是 | 表示证书序列号。 |

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [X509CrlEntry](js-apis-cert.md#x509crlentrydeprecated) | 表示被吊销X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. let serialNumber = 1000;
35. try {
36. let entry = x509Crl.getRevokedCert(serialNumber);
37. } catch (error) {
38. let e: BusinessError = error as BusinessError;
39. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getRevokedCertWithCert(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRevokedCertWithCert(cert : X509Cert) : X509CrlEntry

表示通过指定证书对象获取被吊销X509证书对象。

说明

从API version 11开始废弃，建议使用[X509CRL.getRevokedCertWithCert](js-apis-cert.md#getrevokedcertwithcert11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 表示证书对象。 |

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [X509CrlEntry](js-apis-cert.md#x509crlentrydeprecated) | 表示被吊销X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIBjjB4AgEBMA0GCSqGSIb3DQEBCwUAMBIxEDAOBgNVBAMMB1Jvb3QgQ0EXDTI0\n' +
15. 'MDMxOTAyMDQwN1oXDTI0MDQxODAyMDQwN1owIjAgAgEEFw0yNDAzMTkwMjA0MDZa\n' +
16. 'MAwwCgYDVR0VBAMKAQGgDjAMMAoGA1UdFAQDAgEAMA0GCSqGSIb3DQEBCwUAA4IB\n' +
17. 'AQCbjvmHxC8dW6WCS/ga73kx2b7f8I/2eVuDYyReuBiGWeJ9vDmGqimJ9VwOk+ph\n' +
18. 'LvG/2Zvh9I8qXxnOWeseA2C0bEshJGvXpquIjm00OUyLlK6jdfRbhXT8OyvDjqZs\n' +
19. 'e1IsMV7Zo11SUc8nR2d0QQ7EVDCN/XFKPsmoK7PhJnRh5gc8W3FKQ6b8H9kdjgTa\n' +
20. 'KQUap1OIDReVsjPBmRAbwMMLtbrAMllF7E6x7uHgHTGaK1ZPJDtsnCJ45ur3mk/o\n' +
21. 'HAJFwHNjNDltiEfvMSs76/X0cwitpeW4dFk6c3QtqhxJrHDD4gl8di+xHOyHXpzX\n' +
22. '+i2osvdPWRia0dJCL1PCA14k\n' +
23. '-----END X509 CRL-----\n';

25. // 证书二进制数据，需业务自行赋值。
26. let certData = '-----BEGIN CERTIFICATE-----\n' +
27. 'MIIDTjCCAjagAwIBAgIBBDANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
28. 'IENBMB4XDTI0MDMxOTAyMDQwMVoXDTM0MDMxNzAyMDQwMVowEjEQMA4GA1UEAwwH\n' +
29. 'ZGV2aWNlMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMIXL3e7UE/c\n' +
30. 'Z1dPVgRZ5L8gsQ/azuYVBvoFf7o8ksYrL7G1+qZIJjVRqZkuTirLW4GicbkIkPNW\n' +
31. 'eix5cDhkjkC+q5SBCOrSSTTlvX3xcOY1gMlA5MgeBfGixFusq4d5VPF2KceZ20/a\n' +
32. 'ygwGD0Uv0X81OERyPom/dYdJUvfaD9ifPFJ1fKIj/cPFG3yJK/ojpEfndZNdESQL\n' +
33. 'TkoDekilg2UGOLtY6fb9Ns37ncuIj33gCS/R9m1tgtmqCTcgOQ4hwKhjVF3InmPO\n' +
34. '2BbWKvD1RUX+rHC2a2HHDQILOOtDTy8dHvE+qZlK0efrpRgoFEERJAGPi1GDGWiA\n' +
35. '7UX1c4MCxIECAwEAAaOBrjCBqzAJBgNVHRMEAjAAMB0GA1UdDgQWBBQbkAcMT7ND\n' +
36. 'fGp3VPFzYHppZ1zxLTAfBgNVHSMEGDAWgBR0W/koCbvDtFGHUQZLM3j6HKsW2DAd\n' +
37. 'BgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwCwYDVR0PBAQDAgeAMDIGCCsG\n' +
38. 'AQUFBwEBBCYwJDAiBggrBgEFBQcwAYYWaHR0cHM6Ly8xMjcuMC4wLjE6OTk5OTAN\n' +
39. 'BgkqhkiG9w0BAQsFAAOCAQEAF1OTzTmbklFOdZCxrF3zg9owUPJR5RB+PbuBlUfI\n' +
40. '8tkGXkMltQ8PN1dv6Cq+d8BluiJdWEzqVoJa/e5SHHJyYQSOhlurRG0GBXllVQ1I\n' +
41. 'n1PFaI40+9X2X6wrEcdC5nbzogR1jSiksCiTcARMddj0Xrp5FMrFaaGY8M/xqzdW\n' +
42. 'LTDl4nfbuxtA71cIjnE4kOcaemly9/S2wYWdPktsPxQPY1nPUOeJFI7o0sH3rK0c\n' +
43. 'JSqtgAG8vnjK+jbx9RpkgqCsXgUbIahL573VTgxrNrsRjCuVal7XVxl/xOKXr6Er\n' +
44. 'Gpc+OCrXbHNZkUQE5fZH3yL2tXd7EASEb6J3aEWHfF8YBA==\n' +
45. '-----END CERTIFICATE-----\n';

47. let certEncodingBlob: cert.EncodingBlob = {
48. data: stringToUint8Array(certData),
49. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
50. encodingFormat: cert.EncodingFormat.FORMAT_PEM
51. };

53. // 证书吊销列表二进制数据，需业务自行赋值。
54. let encodingBlob: cert.EncodingBlob = {
55. data: stringToUint8Array(crlData),
56. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
57. encodingFormat: cert.EncodingFormat.FORMAT_PEM
58. };

60. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
61. if (error) {
62. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
63. } else {
64. console.info('createX509Crl success');
65. // 创建X509证书对象。
66. cert.createX509Cert(certEncodingBlob).then((x509Cert) => {
67. try {
68. let entry = x509Crl.getRevokedCertWithCert(x509Cert);
69. console.info('getRevokedCertWithCert success');
70. } catch (error) {
71. let e: BusinessError = error as BusinessError;
72. console.error('getRevokedCertWithCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
73. }
74. }).catch((error: BusinessError) => {
75. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
76. })
77. }
78. });
```

### getRevokedCerts(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRevokedCerts(callback : AsyncCallback<Array<X509CrlEntry>>) : void

表示获取被吊销X509证书列表，使用Callback回调异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRL.getRevokedCerts](js-apis-cert.md#getrevokedcerts11)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[X509CrlEntry](js-apis-cert.md#x509crlentrydeprecated)>> | 是 | 回调函数，表示被吊销X509证书列表。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
29. if (error) {
30. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509Crl success');
33. x509Crl.getRevokedCerts((error, array) => {
34. if (error) {
35. console.error('getRevokedCerts failed, errCode: ' + error.code + ', errMsg: ' + error.message);
36. } else {
37. console.info('getRevokedCerts success');
38. }
39. });
40. }
41. });
```

### getRevokedCerts(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRevokedCerts() : Promise<Array<X509CrlEntry>>

表示获取被吊销X509证书列表，使用Promise方式异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRL.getRevokedCerts](js-apis-cert.md#getrevokedcerts11-1)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**:

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[X509CrlEntry](js-apis-cert.md#x509crlentrydeprecated)>> | 表示被吊销X509证书列表。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob).then(x509Crl => {
30. console.info('createX509Crl success');
31. x509Crl.getRevokedCerts().then(array => {
32. console.info('getRevokedCerts success');
33. }).catch((error: BusinessError) => {
34. console.error('getRevokedCerts failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. });
36. }).catch((error: BusinessError) => {
37. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. });
```

### getTbsInfo(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getTbsInfo() : DataBlob

表示获取证书吊销列表的tbsCertList信息。

说明

从API version 11开始废弃，建议使用[X509CRL.getTBSInfo](js-apis-cert.md#gettbsinfo11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示证书吊销列表的tbsCertList信息。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let tbsInfo = x509Crl.getTbsInfo();
36. } catch (error) {
37. let e: BusinessError = error as BusinessError;
38. console.error('getTbsInfo failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignature(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSignature() : DataBlob

表示获取X509证书吊销列表的签名数据。

说明

从API version 11开始废弃，建议使用[X509CRL.getSignature](js-apis-cert.md#getsignature11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表的签名数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let signature = x509Crl.getSignature();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignature failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgName(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgName() : string

表示获取X509证书吊销列表签名的算法名称。

说明

从API version 11开始废弃，建议使用[X509CRL.getSignatureAlgName](js-apis-cert.md#getsignaturealgname11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表签名的算法名。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let sigAlgName = x509Crl.getSignatureAlgName();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgOid(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgOid() : string

表示获取X509证书吊销列表签名算法的对象标志符OID(Object Identifier)。OID是由国际标准组织(ISO)的名称注册机构分配。

说明

从API version 11开始废弃，建议使用[X509CRL.getSignatureAlgOid](js-apis-cert.md#getsignaturealgoid11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表签名算法的对象标志符OID。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let sigAlgOid = x509Crl.getSignatureAlgOid();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgOid failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgParams(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgParams() : DataBlob

表示获取X509证书吊销列表签名的算法参数。

说明

从API version 11开始废弃，建议使用[X509CRL.getSignatureAlgParams](js-apis-cert.md#getsignaturealgparams11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表签名的算法参数。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509Crl(encodingBlob, (error, x509Crl) => {
30. if (error) {
31. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509Crl success');
34. try {
35. let sigAlgParams = x509Crl.getSignatureAlgParams();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgParams failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

## X509CRL11+

支持设备PhonePC/2in1TabletTVWearable

被吊销证书列表对象。

### isRevoked11+

支持设备PhonePC/2in1TabletTVWearable

isRevoked(cert : X509Cert) : boolean

表示检查证书是否吊销。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 表示被检查的证书对象。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 表示证书吊销状态，true表示已吊销，false表示未吊销。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. let certData = '-----BEGIN CERTIFICATE-----\n' +
23. 'MIIBLzCB1QIUO/QDVJwZLIpeJyPjyTvE43xvE5cwCgYIKoZIzj0EAwIwGjEYMBYG\n' +
24. 'A1UEAwwPRXhhbXBsZSBSb290IENBMB4XDTIzMDkwNDExMjAxOVoXDTI2MDUzMDEx\n' +
25. 'MjAxOVowGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYI\n' +
26. 'KoZIzj0DAQcDQgAEHjG74yMIueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTa\n' +
27. 'tUsU0i/sePnrKglj2H8Abbx9PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEA\n' +
28. '0ce/fvA4tckNZeB865aOApKXKlBjiRlaiuq5mEEqvNACIQDPD9WyC21MXqPBuRUf\n' +
29. 'BetUokslUfjT6+s/X4ByaxycAA==\n' +
30. '-----END CERTIFICATE-----\n';

32. // 证书吊销列表二进制数据，需业务自行赋值。
33. let encodingBlob: cert.EncodingBlob = {
34. data: stringToUint8Array(crlData),
35. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
36. encodingFormat: cert.EncodingFormat.FORMAT_PEM
37. };

39. let certEncodingBlob: cert.EncodingBlob = {
40. data: stringToUint8Array(certData),
41. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
42. encodingFormat: cert.EncodingFormat.FORMAT_PEM
43. };

45. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
46. if (error) {
47. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
48. } else {
49. console.info('createX509CRL success');
50. // Create an X509Cert instance.
51. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
52. if (error) {
53. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
54. } else {
55. try {
56. let revokedFlag = x509CRL.isRevoked(x509Cert);
57. } catch (error) {
58. let e: BusinessError = error as BusinessError;
59. console.error('isRevoked failed, errCode: ' + e.code + ', errMsg: ' + e.message);
60. }
61. }
62. });
63. }
64. });
```

### getType11+

支持设备PhonePC/2in1TabletTVWearable

getType() : string

表示获取证书吊销列表类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示证书吊销列表类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
29. if (error) {
30. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509CRL success');
33. let type = x509CRL.getType();
34. }
35. });
```

### getEncoded11+

支持设备PhonePC/2in1TabletTVWearable

getEncoded(callback : AsyncCallback<EncodingBlob>) : void

表示获取X509证书吊销列表的序列化数据，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[EncodingBlob](js-apis-cert.md#encodingblob)> | 是 | 回调函数，表示X509证书吊销列表的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
29. if (error) {
30. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509CRL success');
33. x509CRL.getEncoded((error, data) => {
34. if (error) {
35. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
36. } else {
37. console.info('getEncoded success');
38. }
39. });
40. }
41. });
```

### getEncoded11+

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : Promise<EncodingBlob>

表示获取X509证书吊销列表的序列化数据，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[EncodingBlob](js-apis-cert.md#encodingblob)> | 表示X509证书吊销列表的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob).then(x509CRL => {
30. console.info('createX509CRL success');
31. x509CRL.getEncoded().then(result => {
32. console.info('getEncoded success');
33. }).catch((error: BusinessError) => {
34. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. });
36. }).catch((error: BusinessError) => {
37. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. });
```

### verify11+

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey, callback : AsyncCallback<void>) : void

表示对X509证书吊销列表进行验签，使用Callback回调异步返回结果。验签支持RSA算法。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 表示用于验签的公钥对象。 |
| callback | AsyncCallback<void> | 是 | 回调函数,使用AsyncCallback的第一个error参数判断是否验签成功，error为null表示成功，error不为null表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { cryptoFramework } from '@kit.CryptoArchitectureKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';

23. let pubKeyData = new Uint8Array([
24. 0x30, 0x81, 0x9F, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x01, 0x01,
25. 0x05, 0x00, 0x03, 0x81, 0x8D, 0x00, 0x30, 0x81, 0x89, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D,
26. 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED, 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE,
27. 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67, 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C,
28. 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20, 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66,
29. 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4, 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0,
30. 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23, 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C,
31. 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22, 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65,
32. 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14, 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA,
33. 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91, 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01,
34. 0x00, 0x01
35. ]);

37. let priKeyData = new Uint8Array([
38. 0x30, 0x82, 0x02, 0x77, 0x02, 0x01, 0x00, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7,
39. 0x0D, 0x01, 0x01, 0x01, 0x05, 0x00, 0x04, 0x82, 0x02, 0x61, 0x30, 0x82, 0x02, 0x5D, 0x02, 0x01,
40. 0x00, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D, 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED,
41. 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE, 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67,
42. 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C, 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20,
43. 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66, 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4,
44. 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0, 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23,
45. 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C, 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22,
46. 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65, 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14,
47. 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA, 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91,
48. 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01, 0x00, 0x01, 0x02, 0x81, 0x80, 0x5A, 0xCF, 0x0F,
49. 0xF5, 0xA6, 0x1C, 0x19, 0x65, 0x8C, 0x94, 0x40, 0xF6, 0x84, 0x28, 0x74, 0x40, 0x42, 0x34, 0xDE,
50. 0xC3, 0x00, 0x5E, 0x72, 0x4D, 0x96, 0xE9, 0x4C, 0xBD, 0xC9, 0xDB, 0x14, 0x9F, 0xD5, 0xBB, 0xA9,
51. 0x0C, 0x20, 0xC2, 0xBE, 0x7A, 0x80, 0x89, 0xEC, 0x99, 0x04, 0xF0, 0xEE, 0x7B, 0x83, 0x20, 0x1D,
52. 0x37, 0x19, 0x55, 0x85, 0xF6, 0x8E, 0x3B, 0xFB, 0x16, 0xF3, 0xD3, 0x6F, 0xEE, 0x73, 0x12, 0x53,
53. 0xCA, 0x77, 0xD7, 0x6C, 0x29, 0xF5, 0x08, 0xA3, 0x09, 0x01, 0x0B, 0x00, 0x05, 0x57, 0xAD, 0x4D,
54. 0xF0, 0x92, 0xB2, 0x5A, 0x8B, 0x19, 0x09, 0x81, 0x86, 0xFE, 0x66, 0xB9, 0x33, 0x88, 0x28, 0xF3,
55. 0x37, 0x73, 0x09, 0x5F, 0xD7, 0xC9, 0xC6, 0xFA, 0x13, 0x74, 0xFE, 0xAE, 0x53, 0xA9, 0x71, 0x67,
56. 0xCE, 0x3A, 0xE6, 0x8D, 0x35, 0xD1, 0xB8, 0xFD, 0x6F, 0x0D, 0x43, 0xC2, 0xD1, 0x02, 0x41, 0x00,
57. 0xF7, 0x33, 0xE5, 0x6C, 0x29, 0x5A, 0x30, 0x58, 0xA4, 0x52, 0x65, 0xA0, 0x39, 0xC2, 0xE8, 0xAE,
58. 0x5F, 0xA3, 0x2D, 0x0C, 0x65, 0xB1, 0x7B, 0xFD, 0x92, 0xBF, 0x47, 0x87, 0x97, 0x40, 0xCB, 0x54,
59. 0xF9, 0xBB, 0x50, 0x27, 0x70, 0x51, 0xD0, 0xD8, 0x48, 0x0D, 0xC6, 0x47, 0x60, 0xF8, 0x4E, 0x0A,
60. 0x32, 0x76, 0x6D, 0xA4, 0xBA, 0x40, 0xE5, 0x58, 0xF8, 0x4A, 0x39, 0x4E, 0xF8, 0x3F, 0x4E, 0x2D,
61. 0x02, 0x41, 0x00, 0xE4, 0x23, 0x2A, 0x5F, 0x59, 0xCF, 0x7C, 0x91, 0x24, 0x0D, 0xA2, 0x44, 0x17,
62. 0xCD, 0x37, 0xDE, 0x1F, 0x53, 0x4D, 0x33, 0x9F, 0x90, 0x4D, 0xD9, 0x72, 0x64, 0x25, 0xBA, 0xAB,
63. 0x47, 0x91, 0xC4, 0x99, 0x95, 0x86, 0xB5, 0x8A, 0xEA, 0x77, 0xF7, 0x64, 0x72, 0x5E, 0xB7, 0xBB,
64. 0x16, 0xA1, 0x64, 0xA4, 0xE1, 0x2D, 0x76, 0x6D, 0xEF, 0xB1, 0x5E, 0xD6, 0x17, 0xE8, 0xAA, 0xB6,
65. 0xA0, 0xD9, 0x85, 0x02, 0x41, 0x00, 0xDF, 0xC8, 0x5B, 0x28, 0x4F, 0x47, 0x15, 0xFD, 0x28, 0xC4,
66. 0x6E, 0xBB, 0x5D, 0x8E, 0xD4, 0x95, 0x06, 0x7E, 0xF1, 0x89, 0x07, 0x86, 0x64, 0x78, 0x69, 0x20,
67. 0x3F, 0xE0, 0xBF, 0x4C, 0x28, 0xC6, 0x04, 0x4D, 0x4D, 0x82, 0x66, 0x6B, 0xAA, 0x64, 0x20, 0xD6,
68. 0x57, 0x68, 0xC6, 0xA0, 0x02, 0x05, 0xB9, 0x28, 0xFC, 0x98, 0xE3, 0x03, 0x5C, 0x9B, 0xEE, 0x29,
69. 0x43, 0x37, 0xFA, 0x03, 0x55, 0x01, 0x02, 0x40, 0x69, 0x5B, 0x7C, 0x24, 0x10, 0xDB, 0xEB, 0x91,
70. 0x33, 0xEF, 0x3F, 0xF2, 0xE6, 0x73, 0x15, 0xCB, 0xF4, 0xF7, 0x89, 0x7D, 0xBF, 0xC0, 0xEA, 0xD2,
71. 0xF3, 0x2B, 0x20, 0xE9, 0x76, 0x54, 0x55, 0x13, 0x50, 0x42, 0x67, 0xB5, 0xCB, 0x73, 0xC0, 0xF7,
72. 0x75, 0x62, 0x04, 0x30, 0x21, 0xAC, 0xAF, 0xD8, 0x44, 0xF4, 0xE1, 0x04, 0x02, 0x7D, 0x61, 0x92,
73. 0x84, 0x99, 0x02, 0x10, 0x64, 0xCB, 0x1F, 0xE9, 0x02, 0x41, 0x00, 0xAB, 0x4B, 0x7D, 0x90, 0x7C,
74. 0x57, 0x08, 0x6B, 0xC0, 0x43, 0x72, 0x09, 0x8A, 0x18, 0x35, 0x36, 0x64, 0x9D, 0x84, 0x8D, 0xF1,
75. 0x84, 0x94, 0x48, 0xC6, 0x80, 0x9D, 0xB9, 0xA2, 0x58, 0x0A, 0x4D, 0x0A, 0xCA, 0x1E, 0xD6, 0x05,
76. 0x55, 0x5B, 0xFE, 0xD7, 0xAA, 0x70, 0xED, 0x76, 0xB3, 0x40, 0x2E, 0xA0, 0xB3, 0x32, 0x37, 0xB0,
77. 0xA0, 0xB9, 0x96, 0x2D, 0xC4, 0x70, 0xE9, 0x99, 0x10, 0x67, 0x8D
78. ]);

80. // 证书吊销列表二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(crlData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
88. if (error) {
89. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
90. } else {
91. console.info('createX509Crl success');
92. try {
93. // Generate the public key by AsyKeyGenerator.
94. let keyGenerator = cryptoFramework.createAsyKeyGenerator('RSA1024|PRIMES_3');
95. console.info('createAsyKeyGenerator success');
96. let priEncodingBlob: cryptoFramework.DataBlob = {
97. data: priKeyData,
98. };
99. let pubEncodingBlob: cryptoFramework.DataBlob = {
100. data: pubKeyData,
101. };
102. keyGenerator.convertKey(pubEncodingBlob, priEncodingBlob, (e, keyPair) => {
103. if (e) {
104. console.error('convert key failed, message: ' + e.message + 'code: ' + e.code);
105. } else {
106. console.info('convert key success');
107. x509CRL.verify(keyPair.pubKey, (err, data) => {
108. if (err) {
109. console.error('verify failed, errCode: ' + err.code + ', errMsg: ' + err.message);
110. } else {
111. console.info('verify success');
112. }
113. });
114. }
115. })
116. } catch (error) {
117. let e: BusinessError = error as BusinessError;
118. console.error('get pubKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
119. }
120. }
121. });
```

### verify11+

支持设备PhonePC/2in1TabletTVWearable

verify(key : cryptoFramework.PubKey) : Promise<void>

表示对X509证书吊销列表进行验签，使用Promise方式异步返回结果。验签支持RSA算法。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | [cryptoFramework.PubKey](js-apis-cryptoframework.md#pubkey) | 是 | 表示用于验签的公钥对象。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { cryptoFramework } from '@kit.CryptoArchitectureKit'
3. import { BusinessError } from '@kit.BasicServicesKit';

5. // string转Uint8Array。
6. function stringToUint8Array(str: string): Uint8Array {
7. let arr: Array<number> = [];
8. for (let i = 0, j = str.length; i < j; i++) {
9. arr.push(str.charCodeAt(i));
10. }
11. return new Uint8Array(arr);
12. }

14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';

23. let pubKeyData = new Uint8Array([
24. 0x30, 0x81, 0x9F, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x01, 0x01,
25. 0x05, 0x00, 0x03, 0x81, 0x8D, 0x00, 0x30, 0x81, 0x89, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D,
26. 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED, 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE,
27. 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67, 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C,
28. 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20, 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66,
29. 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4, 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0,
30. 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23, 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C,
31. 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22, 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65,
32. 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14, 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA,
33. 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91, 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01,
34. 0x00, 0x01
35. ]);

37. let priKeyData = new Uint8Array([
38. 0x30, 0x82, 0x02, 0x77, 0x02, 0x01, 0x00, 0x30, 0x0D, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7,
39. 0x0D, 0x01, 0x01, 0x01, 0x05, 0x00, 0x04, 0x82, 0x02, 0x61, 0x30, 0x82, 0x02, 0x5D, 0x02, 0x01,
40. 0x00, 0x02, 0x81, 0x81, 0x00, 0xDC, 0x4C, 0x2D, 0x57, 0x49, 0x3D, 0x42, 0x52, 0x1A, 0x09, 0xED,
41. 0x3E, 0x90, 0x29, 0x51, 0xF7, 0x70, 0x15, 0xFE, 0x76, 0xB0, 0xDB, 0xDF, 0xA1, 0x2C, 0x6C, 0x67,
42. 0x95, 0xDA, 0x63, 0x3D, 0x4F, 0x71, 0x48, 0x8C, 0x3E, 0xFA, 0x24, 0x79, 0xE9, 0xF2, 0xF2, 0x20,
43. 0xCB, 0xF1, 0x59, 0x6B, 0xED, 0xC8, 0x72, 0x66, 0x6E, 0x31, 0xD4, 0xF3, 0xCE, 0x0B, 0x12, 0xC4,
44. 0x17, 0x39, 0xB4, 0x52, 0x16, 0xD3, 0xE3, 0xC0, 0xF8, 0x48, 0xB3, 0xF6, 0x40, 0xD5, 0x47, 0x23,
45. 0x30, 0x7F, 0xA7, 0xC5, 0x5A, 0x5A, 0xBB, 0x5C, 0x7B, 0xEF, 0x69, 0xE2, 0x74, 0x35, 0x24, 0x22,
46. 0x25, 0x45, 0x7E, 0xFC, 0xE8, 0xC4, 0x52, 0x65, 0xA0, 0x4E, 0xBC, 0xFD, 0x3F, 0xD9, 0x85, 0x14,
47. 0x8A, 0x5A, 0x93, 0x02, 0x24, 0x6C, 0x19, 0xBA, 0x81, 0xBE, 0x65, 0x2E, 0xCB, 0xBB, 0xE9, 0x91,
48. 0x7B, 0x7C, 0x47, 0xC2, 0x61, 0x02, 0x03, 0x01, 0x00, 0x01, 0x02, 0x81, 0x80, 0x5A, 0xCF, 0x0F,
49. 0xF5, 0xA6, 0x1C, 0x19, 0x65, 0x8C, 0x94, 0x40, 0xF6, 0x84, 0x28, 0x74, 0x40, 0x42, 0x34, 0xDE,
50. 0xC3, 0x00, 0x5E, 0x72, 0x4D, 0x96, 0xE9, 0x4C, 0xBD, 0xC9, 0xDB, 0x14, 0x9F, 0xD5, 0xBB, 0xA9,
51. 0x0C, 0x20, 0xC2, 0xBE, 0x7A, 0x80, 0x89, 0xEC, 0x99, 0x04, 0xF0, 0xEE, 0x7B, 0x83, 0x20, 0x1D,
52. 0x37, 0x19, 0x55, 0x85, 0xF6, 0x8E, 0x3B, 0xFB, 0x16, 0xF3, 0xD3, 0x6F, 0xEE, 0x73, 0x12, 0x53,
53. 0xCA, 0x77, 0xD7, 0x6C, 0x29, 0xF5, 0x08, 0xA3, 0x09, 0x01, 0x0B, 0x00, 0x05, 0x57, 0xAD, 0x4D,
54. 0xF0, 0x92, 0xB2, 0x5A, 0x8B, 0x19, 0x09, 0x81, 0x86, 0xFE, 0x66, 0xB9, 0x33, 0x88, 0x28, 0xF3,
55. 0x37, 0x73, 0x09, 0x5F, 0xD7, 0xC9, 0xC6, 0xFA, 0x13, 0x74, 0xFE, 0xAE, 0x53, 0xA9, 0x71, 0x67,
56. 0xCE, 0x3A, 0xE6, 0x8D, 0x35, 0xD1, 0xB8, 0xFD, 0x6F, 0x0D, 0x43, 0xC2, 0xD1, 0x02, 0x41, 0x00,
57. 0xF7, 0x33, 0xE5, 0x6C, 0x29, 0x5A, 0x30, 0x58, 0xA4, 0x52, 0x65, 0xA0, 0x39, 0xC2, 0xE8, 0xAE,
58. 0x5F, 0xA3, 0x2D, 0x0C, 0x65, 0xB1, 0x7B, 0xFD, 0x92, 0xBF, 0x47, 0x87, 0x97, 0x40, 0xCB, 0x54,
59. 0xF9, 0xBB, 0x50, 0x27, 0x70, 0x51, 0xD0, 0xD8, 0x48, 0x0D, 0xC6, 0x47, 0x60, 0xF8, 0x4E, 0x0A,
60. 0x32, 0x76, 0x6D, 0xA4, 0xBA, 0x40, 0xE5, 0x58, 0xF8, 0x4A, 0x39, 0x4E, 0xF8, 0x3F, 0x4E, 0x2D,
61. 0x02, 0x41, 0x00, 0xE4, 0x23, 0x2A, 0x5F, 0x59, 0xCF, 0x7C, 0x91, 0x24, 0x0D, 0xA2, 0x44, 0x17,
62. 0xCD, 0x37, 0xDE, 0x1F, 0x53, 0x4D, 0x33, 0x9F, 0x90, 0x4D, 0xD9, 0x72, 0x64, 0x25, 0xBA, 0xAB,
63. 0x47, 0x91, 0xC4, 0x99, 0x95, 0x86, 0xB5, 0x8A, 0xEA, 0x77, 0xF7, 0x64, 0x72, 0x5E, 0xB7, 0xBB,
64. 0x16, 0xA1, 0x64, 0xA4, 0xE1, 0x2D, 0x76, 0x6D, 0xEF, 0xB1, 0x5E, 0xD6, 0x17, 0xE8, 0xAA, 0xB6,
65. 0xA0, 0xD9, 0x85, 0x02, 0x41, 0x00, 0xDF, 0xC8, 0x5B, 0x28, 0x4F, 0x47, 0x15, 0xFD, 0x28, 0xC4,
66. 0x6E, 0xBB, 0x5D, 0x8E, 0xD4, 0x95, 0x06, 0x7E, 0xF1, 0x89, 0x07, 0x86, 0x64, 0x78, 0x69, 0x20,
67. 0x3F, 0xE0, 0xBF, 0x4C, 0x28, 0xC6, 0x04, 0x4D, 0x4D, 0x82, 0x66, 0x6B, 0xAA, 0x64, 0x20, 0xD6,
68. 0x57, 0x68, 0xC6, 0xA0, 0x02, 0x05, 0xB9, 0x28, 0xFC, 0x98, 0xE3, 0x03, 0x5C, 0x9B, 0xEE, 0x29,
69. 0x43, 0x37, 0xFA, 0x03, 0x55, 0x01, 0x02, 0x40, 0x69, 0x5B, 0x7C, 0x24, 0x10, 0xDB, 0xEB, 0x91,
70. 0x33, 0xEF, 0x3F, 0xF2, 0xE6, 0x73, 0x15, 0xCB, 0xF4, 0xF7, 0x89, 0x7D, 0xBF, 0xC0, 0xEA, 0xD2,
71. 0xF3, 0x2B, 0x20, 0xE9, 0x76, 0x54, 0x55, 0x13, 0x50, 0x42, 0x67, 0xB5, 0xCB, 0x73, 0xC0, 0xF7,
72. 0x75, 0x62, 0x04, 0x30, 0x21, 0xAC, 0xAF, 0xD8, 0x44, 0xF4, 0xE1, 0x04, 0x02, 0x7D, 0x61, 0x92,
73. 0x84, 0x99, 0x02, 0x10, 0x64, 0xCB, 0x1F, 0xE9, 0x02, 0x41, 0x00, 0xAB, 0x4B, 0x7D, 0x90, 0x7C,
74. 0x57, 0x08, 0x6B, 0xC0, 0x43, 0x72, 0x09, 0x8A, 0x18, 0x35, 0x36, 0x64, 0x9D, 0x84, 0x8D, 0xF1,
75. 0x84, 0x94, 0x48, 0xC6, 0x80, 0x9D, 0xB9, 0xA2, 0x58, 0x0A, 0x4D, 0x0A, 0xCA, 0x1E, 0xD6, 0x05,
76. 0x55, 0x5B, 0xFE, 0xD7, 0xAA, 0x70, 0xED, 0x76, 0xB3, 0x40, 0x2E, 0xA0, 0xB3, 0x32, 0x37, 0xB0,
77. 0xA0, 0xB9, 0x96, 0x2D, 0xC4, 0x70, 0xE9, 0x99, 0x10, 0x67, 0x8D
78. ]);

80. // 证书吊销列表二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(crlData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. cert.createX509CRL(encodingBlob).then(x509CRL => {
88. console.info('createX509Crl success');

90. try {
91. // 生成公钥对象。
92. let keyGenerator = cryptoFramework.createAsyKeyGenerator('RSA1024|PRIMES_3');
93. console.info('createAsyKeyGenerator success');
94. let priEncodingBlob: cryptoFramework.DataBlob = {
95. data: priKeyData,
96. };
97. let pubEncodingBlob: cryptoFramework.DataBlob = {
98. data: pubKeyData,
99. };
100. keyGenerator.convertKey(pubEncodingBlob, priEncodingBlob).then((keyPair) => {
101. console.info('convert key success');
102. x509CRL.verify(keyPair.pubKey).then(result => {
103. console.info('verify success');
104. }).catch((error: BusinessError) => {
105. console.error('verify failed, errCode: ' + error.code + ', errMsg: ' + error.message);
106. });
107. }).catch((error: BusinessError) => {
108. console.error('convert key failed, message: ' + error.message + 'code: ' + error.code);
109. });
110. } catch (error) {
111. let e: BusinessError = error as BusinessError;
112. console.error('get pubKey failed, errCode: ' + e.code + ', errMsg: ' + e.message);
113. }
114. }).catch((error: BusinessError) => {
115. console.error('createX509Crl failed, errCode: ' + error.code + ', errMsg: ' + error.message);
116. });
```

### getVersion11+

支持设备PhonePC/2in1TabletTVWearable

getVersion() : number

表示获取X509证书吊销列表的版本号。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示获取X509证书吊销列表的版本号。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
29. if (error) {
30. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509CRL success');
33. let version = x509CRL.getVersion();
34. }
35. });
```

### getIssuerName11+

支持设备PhonePC/2in1TabletTVWearable

getIssuerName() : DataBlob

表示获取X509证书吊销列表颁发者名称。

说明

获取到的X509证书吊销列表颁发者名称数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表颁发者名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let issuerName = x509CRL.getIssuerName();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getIssuerName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getIssuerName20+

支持设备PhonePC/2in1TabletTVWearable

getIssuerName(encodingType: EncodingType): string

根据编码类型获取X509证书吊销列表颁发者名称。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表颁发者名称，使用逗号分隔相对可分辨名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIByzCBtAIBATANBgkqhkiG9w0BAQsFADBXMQswCQYDVQQGEwJDTjEPMA0GA1UE\n' +
15. 'CAwG6ZmV6KW/MQ8wDQYDVQQHDAbopb/lrokxDzANBgNVBAoMBua1i+ivlTEVMBMG\n' +
16. 'A1UEAwwM5Lit5paH5rWL6K+VFw0yNDEwMTYwODUwMDlaFw0yNDExMTUwODUwMDla\n' +
17. 'MBkwFwIGAXKnJjrAFw0yNDEwMTYwODQ5NDBaoA4wDDAKBgNVHRQEAwIBADANBgkq\n' +
18. 'hkiG9w0BAQsFAAOCAQEAU0JPK/DnGmjCi5lKyun506JE+FVDuQsEWuF5CZPqE2um\n' +
19. 'hA04Qffi+8AfwLpG2KPBaAYTteU4fx30y8Wm0kLutalk32FgrbQX0VQ7EaCOmkMU\n' +
20. '2dnQMmFmaFiVcOTaRzgqDOYKuzSAptCo6hqtk9kgjbda5HnsNiVC7dNMRp1Jlzwr\n' +
21. 'k/42mqZ3fFIy3wYLaxRlq368BX3u94J9Cx754V2V/XEApiRI/FsiSRzRX+jfUBa4\n' +
22. '+wwu3WhWxisQj6z3bBkQD4RTg3S+ic8hhP44wt/1MmSLG946Dc9uVYJKUVZqTco9\n' +
23. 'QDoDwYfBJBzcXjManSkPsGCb7RfTAr5HqcEtIHsK+w==\n' +
24. '-----END X509 CRL-----\n';
25. // 证书吊销列表二进制数据，需业务自行赋值。
26. let encodingBlob: cert.EncodingBlob = {
27. data: stringToUint8Array(crlData),
28. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
29. encodingFormat: cert.EncodingFormat.FORMAT_PEM
30. };

32. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
33. if (error) {
34. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. } else {
36. console.info('createX509CRL success');
37. try {
38. let issuerName = x509CRL.getIssuerName(cert.EncodingType.ENCODING_UTF8);
39. console.info('issuerName output is ' + issuerName);
40. } catch (err) {
41. let e: BusinessError = err as BusinessError;
42. console.error('getIssuerName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
43. }
44. }
45. });
```

### getLastUpdate11+

支持设备PhonePC/2in1TabletTVWearable

getLastUpdate() : string

表示获取X509证书吊销列表最后一次更新日期，日期为ASN.1时间格式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表最后一次更新日期，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let lastUpdate  = x509CRL.getLastUpdate();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getLastUpdate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getNextUpdate11+

支持设备PhonePC/2in1TabletTVWearable

getNextUpdate() : string

表示获取证书吊销列表下一次更新的日期，日期为ASN.1时间格式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表下一次更新的日期，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let nextUpdate = x509CRL.getNextUpdate();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getNextUpdate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getRevokedCert11+

支持设备PhonePC/2in1TabletTVWearable

getRevokedCert(serialNumber : bigint) : X509CRLEntry

表示通过指定证书序列号获取被吊销X509证书对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| serialNumber | bigint | 是 | 表示证书序列号。 |

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [X509CRLEntry](js-apis-cert.md#x509crlentry11) | 表示被吊销X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. let serialNumber = BigInt(1000);
35. try {
36. let entry = x509CRL.getRevokedCert(serialNumber);
37. } catch (error) {
38. let e: BusinessError = error as BusinessError;
39. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
40. }
41. }
42. });
```

### getRevokedCertWithCert11+

支持设备PhonePC/2in1TabletTVWearable

getRevokedCertWithCert(cert : X509Cert) : X509CRLEntry

表示通过指定证书对象获取被吊销X509证书对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 表示证书对象。 |

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [X509CRLEntry](js-apis-cert.md#x509crlentry11) | 表示被吊销X509证书对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIBjjB4AgEBMA0GCSqGSIb3DQEBCwUAMBIxEDAOBgNVBAMMB1Jvb3QgQ0EXDTI0\n' +
15. 'MDMxOTAyMDQwN1oXDTI0MDQxODAyMDQwN1owIjAgAgEEFw0yNDAzMTkwMjA0MDZa\n' +
16. 'MAwwCgYDVR0VBAMKAQGgDjAMMAoGA1UdFAQDAgEAMA0GCSqGSIb3DQEBCwUAA4IB\n' +
17. 'AQCbjvmHxC8dW6WCS/ga73kx2b7f8I/2eVuDYyReuBiGWeJ9vDmGqimJ9VwOk+ph\n' +
18. 'LvG/2Zvh9I8qXxnOWeseA2C0bEshJGvXpquIjm00OUyLlK6jdfRbhXT8OyvDjqZs\n' +
19. 'e1IsMV7Zo11SUc8nR2d0QQ7EVDCN/XFKPsmoK7PhJnRh5gc8W3FKQ6b8H9kdjgTa\n' +
20. 'KQUap1OIDReVsjPBmRAbwMMLtbrAMllF7E6x7uHgHTGaK1ZPJDtsnCJ45ur3mk/o\n' +
21. 'HAJFwHNjNDltiEfvMSs76/X0cwitpeW4dFk6c3QtqhxJrHDD4gl8di+xHOyHXpzX\n' +
22. '+i2osvdPWRia0dJCL1PCA14k\n' +
23. '-----END X509 CRL-----\n';

25. // 证书二进制数据，需业务自行赋值。
26. let certData = '-----BEGIN CERTIFICATE-----\n' +
27. 'MIIDTjCCAjagAwIBAgIBBDANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
28. 'IENBMB4XDTI0MDMxOTAyMDQwMVoXDTM0MDMxNzAyMDQwMVowEjEQMA4GA1UEAwwH\n' +
29. 'ZGV2aWNlMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMIXL3e7UE/c\n' +
30. 'Z1dPVgRZ5L8gsQ/azuYVBvoFf7o8ksYrL7G1+qZIJjVRqZkuTirLW4GicbkIkPNW\n' +
31. 'eix5cDhkjkC+q5SBCOrSSTTlvX3xcOY1gMlA5MgeBfGixFusq4d5VPF2KceZ20/a\n' +
32. 'ygwGD0Uv0X81OERyPom/dYdJUvfaD9ifPFJ1fKIj/cPFG3yJK/ojpEfndZNdESQL\n' +
33. 'TkoDekilg2UGOLtY6fb9Ns37ncuIj33gCS/R9m1tgtmqCTcgOQ4hwKhjVF3InmPO\n' +
34. '2BbWKvD1RUX+rHC2a2HHDQILOOtDTy8dHvE+qZlK0efrpRgoFEERJAGPi1GDGWiA\n' +
35. '7UX1c4MCxIECAwEAAaOBrjCBqzAJBgNVHRMEAjAAMB0GA1UdDgQWBBQbkAcMT7ND\n' +
36. 'fGp3VPFzYHppZ1zxLTAfBgNVHSMEGDAWgBR0W/koCbvDtFGHUQZLM3j6HKsW2DAd\n' +
37. 'BgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwCwYDVR0PBAQDAgeAMDIGCCsG\n' +
38. 'AQUFBwEBBCYwJDAiBggrBgEFBQcwAYYWaHR0cHM6Ly8xMjcuMC4wLjE6OTk5OTAN\n' +
39. 'BgkqhkiG9w0BAQsFAAOCAQEAF1OTzTmbklFOdZCxrF3zg9owUPJR5RB+PbuBlUfI\n' +
40. '8tkGXkMltQ8PN1dv6Cq+d8BluiJdWEzqVoJa/e5SHHJyYQSOhlurRG0GBXllVQ1I\n' +
41. 'n1PFaI40+9X2X6wrEcdC5nbzogR1jSiksCiTcARMddj0Xrp5FMrFaaGY8M/xqzdW\n' +
42. 'LTDl4nfbuxtA71cIjnE4kOcaemly9/S2wYWdPktsPxQPY1nPUOeJFI7o0sH3rK0c\n' +
43. 'JSqtgAG8vnjK+jbx9RpkgqCsXgUbIahL573VTgxrNrsRjCuVal7XVxl/xOKXr6Er\n' +
44. 'Gpc+OCrXbHNZkUQE5fZH3yL2tXd7EASEb6J3aEWHfF8YBA==\n' +
45. '-----END CERTIFICATE-----\n';

47. let certEncodingBlob: cert.EncodingBlob = {
48. data: stringToUint8Array(certData),
49. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
50. encodingFormat: cert.EncodingFormat.FORMAT_PEM
51. };

53. // 证书吊销列表二进制数据，需业务自行赋值。
54. let encodingBlob: cert.EncodingBlob = {
55. data: stringToUint8Array(crlData),
56. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
57. encodingFormat: cert.EncodingFormat.FORMAT_PEM
58. };

60. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
61. if (error) {
62. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
63. } else {
64. console.info('createX509CRL success');
65. // 创建X509证书对象。
66. cert.createX509Cert(certEncodingBlob).then((x509Cert) => {
67. try {
68. let entry = x509CRL.getRevokedCertWithCert(x509Cert);
69. console.info('getRevokedCertWithCert success');
70. } catch (error) {
71. let e: BusinessError = error as BusinessError;
72. console.error('getRevokedCertWithCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
73. }
74. }).catch((error: BusinessError) => {
75. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
76. })
77. }
78. });
```

### getRevokedCerts11+

支持设备PhonePC/2in1TabletTVWearable

getRevokedCerts(callback : AsyncCallback<Array<X509CRLEntry>>) : void

表示获取被吊销X509证书列表，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[X509CRLEntry](js-apis-cert.md#x509crlentry11)>> | 是 | 回调函数，表示被吊销X509证书列表。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let crlData = '-----BEGIN X509 CRL-----\n' +
13. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
14. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
15. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
16. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
17. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
18. 'eavsH0Q3\n' +
19. '-----END X509 CRL-----\n';

21. // 证书吊销列表二进制数据，需业务自行赋值。
22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
29. if (error) {
30. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
31. } else {
32. console.info('createX509CRL success');
33. x509CRL.getRevokedCerts((error, array) => {
34. if (error) {
35. console.error('getRevokedCerts failed, errCode: ' + error.code + ', errMsg: ' + error.message);
36. } else {
37. console.info('getRevokedCerts success');
38. }
39. });
40. }
41. });
```

### getRevokedCerts11+

支持设备PhonePC/2in1TabletTVWearable

getRevokedCerts() : Promise<Array<X509CRLEntry>>

表示获取被吊销X509证书列表，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**:

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[X509CRLEntry](js-apis-cert.md#x509crlentry11)>> | 表示被吊销X509证书列表。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob).then(x509CRL => {
30. console.info('createX509CRL success');
31. x509CRL.getRevokedCerts().then(array => {
32. console.info('getRevokedCerts success');
33. }).catch((error: BusinessError) => {
34. console.error('getRevokedCerts failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. });
36. }).catch((error: BusinessError) => {
37. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. });
```

### getSignature11+

支持设备PhonePC/2in1TabletTVWearable

getSignature() : DataBlob

表示获取X509证书吊销列表的签名数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表的签名数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let signature = x509CRL.getSignature();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignature failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgName11+

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgName() : string

表示获取X509证书吊销列表签名的算法名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表签名的算法名。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let sigAlgName = x509CRL.getSignatureAlgName();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgName failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgOid11+

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgOid() : string

表示获取X509证书吊销列表签名算法的对象标志符OID(Object Identifier)。OID是由国际标准组织(ISO)的名称注册机构分配。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示X509证书吊销列表签名算法的对象标志符OID。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let sigAlgOid = x509CRL.getSignatureAlgOid();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgOid failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getSignatureAlgParams11+

支持设备PhonePC/2in1TabletTVWearable

getSignatureAlgParams() : DataBlob

表示获取X509证书吊销列表签名的算法参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509证书吊销列表签名的算法参数。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let sigAlgParams = x509CRL.getSignatureAlgParams();
36. } catch (err) {
37. let e: BusinessError = err as BusinessError;
38. console.error('getSignatureAlgParams failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getTBSInfo11+

支持设备PhonePC/2in1TabletTVWearable

getTBSInfo() : DataBlob

表示获取证书吊销列表的tbsCertList信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示证书吊销列表的tbsCertList信息。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
30. if (error) {
31. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
32. } else {
33. console.info('createX509CRL success');
34. try {
35. let tbsInfo = x509CRL.getTBSInfo();
36. } catch (error) {
37. let e: BusinessError = error as BusinessError;
38. console.error('getTBSInfo failed, errCode: ' + e.code + ', errMsg: ' + e.message);
39. }
40. }
41. });
```

### getExtensions11+

支持设备PhonePC/2in1TabletTVWearable

getExtensions(): DataBlob

表示获取CRL的扩展。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509CRL扩展用途。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIBjjB4AgEBMA0GCSqGSIb3DQEBCwUAMBIxEDAOBgNVBAMMB1Jvb3QgQ0EXDTI0\n' +
15. 'MDMxOTAyMDQwN1oXDTI0MDQxODAyMDQwN1owIjAgAgEEFw0yNDAzMTkwMjA0MDZa\n' +
16. 'MAwwCgYDVR0VBAMKAQGgDjAMMAoGA1UdFAQDAgEAMA0GCSqGSIb3DQEBCwUAA4IB\n' +
17. 'AQCbjvmHxC8dW6WCS/ga73kx2b7f8I/2eVuDYyReuBiGWeJ9vDmGqimJ9VwOk+ph\n' +
18. 'LvG/2Zvh9I8qXxnOWeseA2C0bEshJGvXpquIjm00OUyLlK6jdfRbhXT8OyvDjqZs\n' +
19. 'e1IsMV7Zo11SUc8nR2d0QQ7EVDCN/XFKPsmoK7PhJnRh5gc8W3FKQ6b8H9kdjgTa\n' +
20. 'KQUap1OIDReVsjPBmRAbwMMLtbrAMllF7E6x7uHgHTGaK1ZPJDtsnCJ45ur3mk/o\n' +
21. 'HAJFwHNjNDltiEfvMSs76/X0cwitpeW4dFk6c3QtqhxJrHDD4gl8di+xHOyHXpzX\n' +
22. '+i2osvdPWRia0dJCL1PCA14k\n' +
23. '-----END X509 CRL-----\n';

25. // 证书吊销列表二进制数据，需业务自行赋值。
26. let encodingBlob: cert.EncodingBlob = {
27. data: stringToUint8Array(crlData),
28. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
29. encodingFormat: cert.EncodingFormat.FORMAT_PEM
30. };

32. cert.createX509CRL(encodingBlob, (error, x509CRL) => {
33. if (error) {
34. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
35. } else {
36. console.info('createX509CRL success');
37. try {
38. let extensions = x509CRL.getExtensions();
39. } catch (error) {
40. let e: BusinessError = error as BusinessError;
41. console.error('getExtensions failed, errCode: ' + e.code + ', errMsg: ' + e.message);
42. }
43. }
44. });
```

### match11+

支持设备PhonePC/2in1TabletTVWearable

match(param: X509CRLMatchParameters): boolean

判断证书吊销列表是否与输入参数匹配。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CRLMatchParameters](js-apis-cert.md#x509crlmatchparameters11) | 是 | 表示需要匹配的参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 当参数匹配时，该方法返回true，否则返回false。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';
22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let crlEncodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. }
;
29. const certData = "-----BEGIN CERTIFICATE-----\r\n" +
30. "MIIC8TCCAdmgAwIBAgIIFB75m06RTHwwDQYJKoZIhvcNAQELBQAwWDELMAkGA1UE\r\n" +
31. "BhMCQ04xEDAOBgNVBAgTB0ppYW5nc3UxEDAOBgNVBAcTB05hbmppbmcxCzAJBgNV\r\n" +
32. "BAoTAnRzMQswCQYDVQQLEwJ0czELMAkGA1UEAxMCdHMwHhcNMjMxMTIzMDMzMjAw\r\n" +
33. "WhcNMjQxMTIzMDMzMjAwWjBhMQswCQYDVQQGEwJDTjEQMA4GA1UECBMHSmlhbmdz\r\n" +
34. "dTEQMA4GA1UEBxMHTmFuamluZzEMMAoGA1UEChMDdHMxMQwwCgYDVQQLEwN0czEx\r\n" +
35. "EjAQBgNVBAMTCTEyNy4wLjAuMTAqMAUGAytlcAMhALsWnY9cMNC6jzduM69vI3Ej\r\n" +
36. "pUlgHtEHS8kRfmYBupJSo4GvMIGsMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYEFNSg\r\n" +
37. "poQvfxR8A1Y4St8NjOHkRpm4MAsGA1UdDwQEAwID+DAnBgNVHSUEIDAeBggrBgEF\r\n" +
38. "BQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEyNy4wLjAuMTAR\r\n" +
39. "BglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0\r\n" +
40. "ZTANBgkqhkiG9w0BAQsFAAOCAQEAfnLmPF6BtAUCZ9pjt1ITdXc5M4LJfMw5IPcv\r\n" +
41. "fUAvhdaUXtqBQcjGCWtDdhyb1n5Xp+N7oKz/Cnn0NGFTwVArtFiQ5NEP2CmrckLh\r\n" +
42. "Da4VnsDFU+zx2Bbfwo5Ms7iArxyx0fArbMZzN9D1lZcVjiIxp1+3k1/0sdCemcY/\r\n" +
43. "y7mw5NwkcczLWLBZl1/Ho8b4dlo1wTA7TZk9uu8UwYBwXDrQe6S9rMcvMcRKiJ9e\r\n" +
44. "V4SYZIO7ihr8+n4LQDQP+spvX4cf925a3kyZrftfvGCJ2ZNwvsPhyumYhaBqAgSy\r\n" +
45. "Up2BImymAqPi157q9EeYcQz170TtDZHGmjYzdQxhOAHRb6/IdQ==\r\n" +
46. "-----END CERTIFICATE-----\r\n";
47. const certEncodingBlob: cert.EncodingBlob = {
48. data: stringToUint8Array(certData),
49. encodingFormat: cert.EncodingFormat.FORMAT_PEM,
50. }
;
52. async function crlMatch() {

53. let x509Cert: cert.X509Cert = {}
as cert.X509Cert;
54. try {
55. x509Cert = await cert.createX509Cert(certEncodingBlob);
56. console.info('createX509Cert success');
57. }
catch (err) {

58. console.error('createX509Cert failed');
59. }
61. cert.createX509CRL(crlEncodingBlob, (error, x509CRL) => {
62. if (error) {

63. console.error('createX509CRL failed, errCode: ' + error.code + ', errMsg: ' + error.message);
64. }
else {
65. console.info('createX509CRL success');
66. try {
67. const param: cert.X509CRLMatchParameters = {
68. issuer: [new Uint8Array([0x30, 0x58, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x06, 0x13, 0x02, 0x43, 0x4E, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x08, 0x13, 0x07, 0x4A, 0x69, 0x61, 0x6E, 0x67, 0x73, 0x75, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x07, 0x13, 0x07, 0x4E, 0x61, 0x6E, 0x6A, 0x69, 0x6E, 0x67, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0A, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0B, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x03, 0x13, 0x02, 0x74, 0x73])],
69. x509Cert: x509Cert
70. }
71. const result = x509CRL.match(param);
72. }
catch (error) {

73. let e: BusinessError = error as BusinessError;
74. console.error('x509CRL match failed, errCode: ' + e.code + ', errMsg: ' + e.message);
75. }
76. }
77. }
);
78. }
```

### getIssuerX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

getIssuerX500DistinguishedName(): X500DistinguishedName

获取颁发者的X509可分辨名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [X500DistinguishedName](js-apis-cert.md#x500distinguishedname12) | X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let crlEncodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. async function crlGetIssuerX500DistinguishedName() {
30. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
31. try {
32. x509Crl = await cert.createX509CRL(crlEncodingBlob);
33. console.info('createX509CRL success');
34. let name = x509Crl.getIssuerX500DistinguishedName();
35. } catch (err) {
36. let e: BusinessError = err as BusinessError;
37. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
38. }
39. }
```

### toString12+

支持设备PhonePC/2in1TabletTVWearable

toString(): string

获取对象的字符串类型数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let crlEncodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. async function crlToString() {
30. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
31. try {
32. x509Crl = await cert.createX509CRL(crlEncodingBlob);
33. console.info('createX509CRL success');
34. console.info('crlToString success: ' + x509Crl.toString());
35. } catch (err) {
36. let e: BusinessError = err as BusinessError;
37. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
38. }
39. }
```

### toString20+

支持设备PhonePC/2in1TabletTVWearable

toString(encodingType: EncodingType): string

根据编码类型获取对象的字符串类型数据。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIByzCBtAIBATANBgkqhkiG9w0BAQsFADBXMQswCQYDVQQGEwJDTjEPMA0GA1UE\n' +
15. 'CAwG6ZmV6KW/MQ8wDQYDVQQHDAbopb/lrokxDzANBgNVBAoMBua1i+ivlTEVMBMG\n' +
16. 'A1UEAwwM5Lit5paH5rWL6K+VFw0yNDEwMTYwODUwMDlaFw0yNDExMTUwODUwMDla\n' +
17. 'MBkwFwIGAXKnJjrAFw0yNDEwMTYwODQ5NDBaoA4wDDAKBgNVHRQEAwIBADANBgkq\n' +
18. 'hkiG9w0BAQsFAAOCAQEAU0JPK/DnGmjCi5lKyun506JE+FVDuQsEWuF5CZPqE2um\n' +
19. 'hA04Qffi+8AfwLpG2KPBaAYTteU4fx30y8Wm0kLutalk32FgrbQX0VQ7EaCOmkMU\n' +
20. '2dnQMmFmaFiVcOTaRzgqDOYKuzSAptCo6hqtk9kgjbda5HnsNiVC7dNMRp1Jlzwr\n' +
21. 'k/42mqZ3fFIy3wYLaxRlq368BX3u94J9Cx754V2V/XEApiRI/FsiSRzRX+jfUBa4\n' +
22. '+wwu3WhWxisQj6z3bBkQD4RTg3S+ic8hhP44wt/1MmSLG946Dc9uVYJKUVZqTco9\n' +
23. 'QDoDwYfBJBzcXjManSkPsGCb7RfTAr5HqcEtIHsK+w==\n' +
24. '-----END X509 CRL-----\n';
25. // 证书吊销列表二进制数据，需业务自行赋值。
26. let crlEncodingBlob: cert.EncodingBlob = {
27. data: stringToUint8Array(crlData),
28. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
29. encodingFormat: cert.EncodingFormat.FORMAT_PEM
30. };

32. async function crlToString() {
33. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
34. try {
35. x509Crl = await cert.createX509CRL(crlEncodingBlob);
36. console.info('createX509CRL success');
37. console.info('crlToString success: ' + x509Crl.toString(cert.EncodingType.ENCODING_UTF8));
38. } catch (err) {
39. let e: BusinessError = err as BusinessError;
40. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
```

### hashCode12+

支持设备PhonePC/2in1TabletTVWearable

hashCode(): Uint8Array

获取DER格式数据的哈希值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Uint8Array | DER格式数据的哈希值。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n';

22. // 证书吊销列表二进制数据，需业务自行赋值。
23. let crlEncodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. async function crlHashCode() {
30. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
31. try {
32. x509Crl = await cert.createX509CRL(crlEncodingBlob);
33. console.info('createX509CRL success');
34. console.info('crlHashCode success: ' + x509Crl.hashCode());
35. } catch (err) {
36. let e: BusinessError = err as BusinessError;
37. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
38. }
39. }
```

### getExtensionsObject12+

支持设备PhonePC/2in1TabletTVWearable

getExtensionsObject(): CertExtension

获取对应实体的扩展域DER格式数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [CertExtension](js-apis-cert.md#certextension10) | 证书扩展域段类对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIB6DCB0QIBATANBgkqhkiG9w0BAQsFADCBjjELMAkGA1UEBhMCUlUxFTATBgNV\n' +
15. 'BAgMDNCc0L7RgdC60LLQsDELMAkGA1UECgwC0K8xCzAJBgNVBAsMAtCvMSowKAYD\n' +
16. 'VQQDDCHQlNC80LjRgtGA0LjQuSDQkdC10LvRj9Cy0YHQutC40LkxIjAgBgkqhkiG\n' +
17. '9w0BCQEWE2JlbGRtaXRAZXhhbXBsZS5jb20XDTE3MDQyNDEzMjUzMVoXDTE3MDUy\n' +
18. 'NDEzMjUzMVqgDjAMMAoGA1UdFAQDAgEBMA0GCSqGSIb3DQEBCwUAA4IBAQCF5eX+\n' +
19. '1BM/BxoHU2/3pQHJgPSKevN0/K/daiFHiJl7Kb9GCwKY14B1RvbN2rUP/58Mt+aq\n' +
20. 'jvauf1yBzlaJQeJKZcsCmG9p6Tr1y0BJXhrq5kC0SLyNDsfGUTfuxnwmo+clHXRU\n' +
21. '+gKuk+h0WkJL022ZYbJ38w588k4NT3CWVHeE23EDC264p942mlDE7en6MyL152Pe\n' +
22. 'Ld9YrWiq5iOIOrIbQLErq0EjwxvHG9sMiYFUa6VrwmRf26nyZ7u9RKJDP+o2dltw\n' +
23. 'diBaSXC3Qt3pZ8BIfv/l81lwp8Dr63SwCII2pIRplyICdQqmX/a+1q8kThXIP2Kx\n' +
24. '+X48g7VE2o2X4cfy\n' +
25. '-----END X509 CRL-----\n';

27. // 证书吊销列表二进制数据，需业务自行赋值。
28. let crlEncodingBlob: cert.EncodingBlob = {
29. data: stringToUint8Array(crlData),
30. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
31. encodingFormat: cert.EncodingFormat.FORMAT_PEM
32. };

34. async function crlHashCode() {
35. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
36. try {
37. x509Crl = await cert.createX509CRL(crlEncodingBlob);
38. console.info('createX509CRL success');
39. let object = x509Crl.getExtensionsObject();
40. } catch (err) {
41. let e: BusinessError = err as BusinessError;
42. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
43. }
44. }
```

## cert.createCertChainValidator

支持设备PhonePC/2in1TabletTVWearable

createCertChainValidator(algorithm :string) : CertChainValidator

表示创建证书链校验器对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| algorithm | string | 是 | 表示证书链校验器算法。当前仅支持输入“PKIX”。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [CertChainValidator](js-apis-cert.md#certchainvalidator) | 表示证书链校验器对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let validator = cert.createCertChainValidator('PKIX');
6. } catch (error) {
7. let e: BusinessError = error as BusinessError;
8. console.error('createCertChainValidator failed, errCode: ' + e.code + ', errMsg: ' + e.message);
9. }
```

## CertChainValidator

支持设备PhonePC/2in1TabletTVWearable

证书链校验器对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| algorithm | string | 是 | 否 | X509证书链校验器算法名称。 |

### validate

支持设备PhonePC/2in1TabletTVWearable

validate(certChain : CertChainData, callback : AsyncCallback<void>) : void

表示校验X509证书链，使用Callback回调异步返回结果。

由于端侧系统时间不可信，证书链校验不包含对证书有效时间的校验。如果需要检查证书的时间有效性，可使用X509证书的[checkValidityWithDate](js-apis-cert.md#checkvaliditywithdate)方法进行检查。详见[证书规格](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/certificate-framework-overview#证书规格)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| certChain | [CertChainData](js-apis-cert.md#certchaindata) | 是 | 表示X509证书链序列化数据。 |
| callback | AsyncCallback<void> | 是 | 回调函数，使用AsyncCallback的第一个error参数判断是否校验成功，error为null表示成功，error不为null表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书链二进制数据。
14. let certPem = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIDTjCCAjagAwIBAgIBBDANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
16. 'IENBMB4XDTI0MDMxOTAyMDQwMVoXDTM0MDMxNzAyMDQwMVowEjEQMA4GA1UEAwwH\n' +
17. 'ZGV2aWNlMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMIXL3e7UE/c\n' +
18. 'Z1dPVgRZ5L8gsQ/azuYVBvoFf7o8ksYrL7G1+qZIJjVRqZkuTirLW4GicbkIkPNW\n' +
19. 'eix5cDhkjkC+q5SBCOrSSTTlvX3xcOY1gMlA5MgeBfGixFusq4d5VPF2KceZ20/a\n' +
20. 'ygwGD0Uv0X81OERyPom/dYdJUvfaD9ifPFJ1fKIj/cPFG3yJK/ojpEfndZNdESQL\n' +
21. 'TkoDekilg2UGOLtY6fb9Ns37ncuIj33gCS/R9m1tgtmqCTcgOQ4hwKhjVF3InmPO\n' +
22. '2BbWKvD1RUX+rHC2a2HHDQILOOtDTy8dHvE+qZlK0efrpRgoFEERJAGPi1GDGWiA\n' +
23. '7UX1c4MCxIECAwEAAaOBrjCBqzAJBgNVHRMEAjAAMB0GA1UdDgQWBBQbkAcMT7ND\n' +
24. 'fGp3VPFzYHppZ1zxLTAfBgNVHSMEGDAWgBR0W/koCbvDtFGHUQZLM3j6HKsW2DAd\n' +
25. 'BgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwCwYDVR0PBAQDAgeAMDIGCCsG\n' +
26. 'AQUFBwEBBCYwJDAiBggrBgEFBQcwAYYWaHR0cHM6Ly8xMjcuMC4wLjE6OTk5OTAN\n' +
27. 'BgkqhkiG9w0BAQsFAAOCAQEAF1OTzTmbklFOdZCxrF3zg9owUPJR5RB+PbuBlUfI\n' +
28. '8tkGXkMltQ8PN1dv6Cq+d8BluiJdWEzqVoJa/e5SHHJyYQSOhlurRG0GBXllVQ1I\n' +
29. 'n1PFaI40+9X2X6wrEcdC5nbzogR1jSiksCiTcARMddj0Xrp5FMrFaaGY8M/xqzdW\n' +
30. 'LTDl4nfbuxtA71cIjnE4kOcaemly9/S2wYWdPktsPxQPY1nPUOeJFI7o0sH3rK0c\n' +
31. 'JSqtgAG8vnjK+jbx9RpkgqCsXgUbIahL573VTgxrNrsRjCuVal7XVxl/xOKXr6Er\n' +
32. 'Gpc+OCrXbHNZkUQE5fZH3yL2tXd7EASEb6J3aEWHfF8YBA==\n' +
33. '-----END CERTIFICATE-----';

35. let caPem = '-----BEGIN CERTIFICATE-----\n' +
36. 'MIIC/zCCAeegAwIBAgIBATANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
37. 'IENBMB4XDTI0MDMxOTAyMDIyNFoXDTM0MDMxNzAyMDIyNFowEjEQMA4GA1UEAwwH\n' +
38. 'Um9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALxI5SDvRfKU\n' +
39. '6XaTeyh2LHlUK0rVSeYfXkYf5Mc3Pgucg+ewzQjxkACMx5NYaW1zfGDNPG1i5IZl\n' +
40. 'cPeWNz1Tm2g6wTd+LyNoNOOmwfLV8pLXSfAukgNrBREf3BzVrbu7hvPd2MmLH23H\n' +
41. 'OBM9uDPTIqu3n2CDN2EzwULjaSk2g+jvhVKsDLInu5uKPmZBFhs1FWKgcnVnlbi1\n' +
42. 'AyAx4efheits6EO70oV6UufCEtS1VsBXQHZRAG4ogshWldRBVNxkU6yHAfg0mM/5\n' +
43. 'EhrZsfh51fWqlrhNWrInjgNV3xIt5ebTIgKZWUlSVHEA/UqDoGfY+CsAJdteZWOW\n' +
44. 'KjsrC/DK2O0CAwEAAaNgMF4wHQYDVR0OBBYEFHRb+SgJu8O0UYdRBkszePocqxbY\n' +
45. 'MB8GA1UdIwQYMBaAFHRb+SgJu8O0UYdRBkszePocqxbYMA8GA1UdEwEB/wQFMAMB\n' +
46. 'Af8wCwYDVR0PBAQDAgEGMA0GCSqGSIb3DQEBCwUAA4IBAQAKOT1ObfQNMN2wdfHq\n' +
47. 'PQgFDDp6rBMbZe70LswPirSXljo4S/vfbG+gBoWCdu/SfsV+lyP75kg1wX0IQvzW\n' +
48. 'xYNh864dgqPmGd0v8TIfM0UT0PpnowUyBHQ+E7LNYIOh/kjHbl3oERdEFA2PUyE9\n' +
49. 'j3GLdg8oe/LqhEQCSAlH+v2RQgBZ9eVN+mSdUxwywm9U3acb0uqVkGiWK/ywumpg\n' +
50. 'AmIZLMJtMVvg8uDkfy16Z4lChTEdNaJVUqPczUNk2kHXIF4we4be9HoOuTVz/SD/\n' +
51. 'IsOhXn/BjS3jnhyS9fxo+opJf9zVTWI02Hlh1WVVtH/m3nIZblyAJhcjCHA2wZSz\n' +
52. 'sSus\n' +
53. '-----END CERTIFICATE-----';

55. let certPemData = stringToUint8Array(certPem);
56. let caPemData = stringToUint8Array(caPem);

58. let certPemDataLenData = new Uint8Array(new Uint16Array([certPemData.length]).buffer)
59. let caPemDataLenData = new Uint8Array(new Uint16Array([caPemData.length]).buffer)

61. let certChainBuff = new Uint8Array(certPemDataLenData.length + certPemData.length + caPemDataLenData.length + caPemData.length)
62. certChainBuff.set(certPemDataLenData)
63. certChainBuff.set(certPemData, certPemDataLenData.length)
64. certChainBuff.set(caPemDataLenData, certPemDataLenData.length + certPemData.length)
65. certChainBuff.set(caPemData, certPemDataLenData.length + certPemData.length + caPemDataLenData.length)

67. let certChainData: cert.CertChainData = {
68. data: certChainBuff,
69. // 证书链包含的证书个数，需业务自行赋值。
70. count: 2,
71. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
72. encodingFormat: cert.EncodingFormat.FORMAT_PEM
73. };

75. try {
76. let validator = cert.createCertChainValidator('PKIX');
77. validator.validate(certChainData, (error, data) => {
78. if (error) {
79. console.error('validate failed, errCode: ' + error.code + ', errMsg: ' + error.message);
80. } else {
81. console.info('validate success');
82. }
83. });
84. } catch (error) {
85. let e: BusinessError = error as BusinessError;
86. console.error('validate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
87. }
```

### validate

支持设备PhonePC/2in1TabletTVWearable

validate(certChain : CertChainData) : Promise<void>

表示校验X509证书链，使用Promise方式异步返回结果。

由于端侧系统时间不可信，证书链校验不包含对证书有效时间的校验。如果需要检查证书的时间有效性，可使用X509证书的[checkValidityWithDate](js-apis-cert.md#checkvaliditywithdate)方法进行检查。详见[证书规格](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/certificate-framework-overview#证书规格)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| certChain | [CertChainData](js-apis-cert.md#certchaindata) | 是 | 表示X509证书链序列化数据。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书链数据。
14. let certPem = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIDTjCCAjagAwIBAgIBBDANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
16. 'IENBMB4XDTI0MDMxOTAyMDQwMVoXDTM0MDMxNzAyMDQwMVowEjEQMA4GA1UEAwwH\n' +
17. 'ZGV2aWNlMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMIXL3e7UE/c\n' +
18. 'Z1dPVgRZ5L8gsQ/azuYVBvoFf7o8ksYrL7G1+qZIJjVRqZkuTirLW4GicbkIkPNW\n' +
19. 'eix5cDhkjkC+q5SBCOrSSTTlvX3xcOY1gMlA5MgeBfGixFusq4d5VPF2KceZ20/a\n' +
20. 'ygwGD0Uv0X81OERyPom/dYdJUvfaD9ifPFJ1fKIj/cPFG3yJK/ojpEfndZNdESQL\n' +
21. 'TkoDekilg2UGOLtY6fb9Ns37ncuIj33gCS/R9m1tgtmqCTcgOQ4hwKhjVF3InmPO\n' +
22. '2BbWKvD1RUX+rHC2a2HHDQILOOtDTy8dHvE+qZlK0efrpRgoFEERJAGPi1GDGWiA\n' +
23. '7UX1c4MCxIECAwEAAaOBrjCBqzAJBgNVHRMEAjAAMB0GA1UdDgQWBBQbkAcMT7ND\n' +
24. 'fGp3VPFzYHppZ1zxLTAfBgNVHSMEGDAWgBR0W/koCbvDtFGHUQZLM3j6HKsW2DAd\n' +
25. 'BgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwCwYDVR0PBAQDAgeAMDIGCCsG\n' +
26. 'AQUFBwEBBCYwJDAiBggrBgEFBQcwAYYWaHR0cHM6Ly8xMjcuMC4wLjE6OTk5OTAN\n' +
27. 'BgkqhkiG9w0BAQsFAAOCAQEAF1OTzTmbklFOdZCxrF3zg9owUPJR5RB+PbuBlUfI\n' +
28. '8tkGXkMltQ8PN1dv6Cq+d8BluiJdWEzqVoJa/e5SHHJyYQSOhlurRG0GBXllVQ1I\n' +
29. 'n1PFaI40+9X2X6wrEcdC5nbzogR1jSiksCiTcARMddj0Xrp5FMrFaaGY8M/xqzdW\n' +
30. 'LTDl4nfbuxtA71cIjnE4kOcaemly9/S2wYWdPktsPxQPY1nPUOeJFI7o0sH3rK0c\n' +
31. 'JSqtgAG8vnjK+jbx9RpkgqCsXgUbIahL573VTgxrNrsRjCuVal7XVxl/xOKXr6Er\n' +
32. 'Gpc+OCrXbHNZkUQE5fZH3yL2tXd7EASEb6J3aEWHfF8YBA==\n' +
33. '-----END CERTIFICATE-----';

35. let caPem = '-----BEGIN CERTIFICATE-----\n' +
36. 'MIIC/zCCAeegAwIBAgIBATANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
37. 'IENBMB4XDTI0MDMxOTAyMDIyNFoXDTM0MDMxNzAyMDIyNFowEjEQMA4GA1UEAwwH\n' +
38. 'Um9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALxI5SDvRfKU\n' +
39. '6XaTeyh2LHlUK0rVSeYfXkYf5Mc3Pgucg+ewzQjxkACMx5NYaW1zfGDNPG1i5IZl\n' +
40. 'cPeWNz1Tm2g6wTd+LyNoNOOmwfLV8pLXSfAukgNrBREf3BzVrbu7hvPd2MmLH23H\n' +
41. 'OBM9uDPTIqu3n2CDN2EzwULjaSk2g+jvhVKsDLInu5uKPmZBFhs1FWKgcnVnlbi1\n' +
42. 'AyAx4efheits6EO70oV6UufCEtS1VsBXQHZRAG4ogshWldRBVNxkU6yHAfg0mM/5\n' +
43. 'EhrZsfh51fWqlrhNWrInjgNV3xIt5ebTIgKZWUlSVHEA/UqDoGfY+CsAJdteZWOW\n' +
44. 'KjsrC/DK2O0CAwEAAaNgMF4wHQYDVR0OBBYEFHRb+SgJu8O0UYdRBkszePocqxbY\n' +
45. 'MB8GA1UdIwQYMBaAFHRb+SgJu8O0UYdRBkszePocqxbYMA8GA1UdEwEB/wQFMAMB\n' +
46. 'Af8wCwYDVR0PBAQDAgEGMA0GCSqGSIb3DQEBCwUAA4IBAQAKOT1ObfQNMN2wdfHq\n' +
47. 'PQgFDDp6rBMbZe70LswPirSXljo4S/vfbG+gBoWCdu/SfsV+lyP75kg1wX0IQvzW\n' +
48. 'xYNh864dgqPmGd0v8TIfM0UT0PpnowUyBHQ+E7LNYIOh/kjHbl3oERdEFA2PUyE9\n' +
49. 'j3GLdg8oe/LqhEQCSAlH+v2RQgBZ9eVN+mSdUxwywm9U3acb0uqVkGiWK/ywumpg\n' +
50. 'AmIZLMJtMVvg8uDkfy16Z4lChTEdNaJVUqPczUNk2kHXIF4we4be9HoOuTVz/SD/\n' +
51. 'IsOhXn/BjS3jnhyS9fxo+opJf9zVTWI02Hlh1WVVtH/m3nIZblyAJhcjCHA2wZSz\n' +
52. 'sSus\n' +
53. '-----END CERTIFICATE-----';

55. let certPemData = stringToUint8Array(certPem);
56. let caPemData = stringToUint8Array(caPem);

58. let certPemDataLenData = new Uint8Array(new Uint16Array([certPemData.length]).buffer)
59. let caPemDataLenData = new Uint8Array(new Uint16Array([caPemData.length]).buffer)

61. let certChainBuff = new Uint8Array(certPemDataLenData.length + certPemData.length + caPemDataLenData.length + caPemData.length)
62. certChainBuff.set(certPemDataLenData)
63. certChainBuff.set(certPemData, certPemDataLenData.length)
64. certChainBuff.set(caPemDataLenData, certPemDataLenData.length + certPemData.length)
65. certChainBuff.set(caPemData, certPemDataLenData.length + certPemData.length + caPemDataLenData.length)

67. let certChainData: cert.CertChainData = {
68. data: certChainBuff,
69. // 证书链包含的证书个数，需业务自行赋值。
70. count: 2,
71. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
72. encodingFormat: cert.EncodingFormat.FORMAT_PEM
73. };

75. try {
76. let validator = cert.createCertChainValidator('PKIX');
77. validator.validate(certChainData).then(result => {
78. console.info('validate success');
79. }).catch((error: BusinessError) => {
80. console.error('validate failed, errCode: ' + error.code + ', errMsg: ' + error.message);
81. });
82. } catch (error) {
83. let e: BusinessError = error as BusinessError;
84. console.error('validate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
85. }
```

## X509CrlEntry(deprecated)

支持设备PhonePC/2in1TabletTVWearable

被吊销证书对象。

说明

从API version 11开始废弃，建议使用[X509CrlEntry](js-apis-cert.md#x509crlentry11)替代。

### getEncoded(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getEncoded(callback : AsyncCallback<EncodingBlob>) : void

表示获取被吊销证书的序列化数据，使用Callback回调异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRLEntry.getEncoded](js-apis-cert.md#getencoded11-2)替代。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[EncodingBlob](js-apis-cert.md#encodingblob)> | 是 | 回调函数，表示被吊销证书的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (err, x509Crl) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = 1000;
36. let crlEntry = x509Crl.getRevokedCert(serialNumber);
37. crlEntry.getEncoded((error, data) => {
38. if (error) {
39. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
40. } else {
41. console.info('getEncoded success');
42. }
43. });
44. } catch (error) {
45. let e: BusinessError = error as BusinessError;
46. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
47. }
48. }
49. })
```

### getEncoded(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : Promise<EncodingBlob>

表示获取被吊销证书的序列化数据，使用Promise方式异步返回结果。

说明

从API version 11开始废弃，建议使用[X509CRLEntry.getEncoded](js-apis-cert.md#getencoded11-3)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[EncodingBlob](js-apis-cert.md#encodingblob)> | 表示被吊销证书的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (err, x509Crl) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = 1000;
36. let crlEntry = x509Crl.getRevokedCert(serialNumber);
37. crlEntry.getEncoded().then(result => {
38. console.info('getEncoded success');
39. }).catch((error: BusinessError) => {
40. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
41. });
42. } catch (error) {
43. let e: BusinessError = error as BusinessError;
44. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
45. }
46. }
47. })
```

### getSerialNumber(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getSerialNumber() : number

表示获取被吊销证书的序列号。

说明

从API version 11开始废弃，建议使用[X509CRLEntry.getSerialNumber](js-apis-cert.md#getserialnumber11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| number | 表示被吊销证书的序列号。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (err, x509Crl) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = 1000;
36. let crlEntry = x509Crl.getRevokedCert(serialNumber);
37. serialNumber = crlEntry.getSerialNumber();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getSerialNumber failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getCertIssuer(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getCertIssuer() : DataBlob

表示获取被吊销证书的颁发者信息。

说明

从API version 11开始废弃，建议使用[X509CRLEntry.getCertIssuer](js-apis-cert.md#getcertissuer11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示被吊销证书的颁发者信息。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (err, x509Crl) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = 1000;
36. let crlEntry = x509Crl.getRevokedCert(serialNumber);
37. let issuer = crlEntry.getCertIssuer();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getCertIssuer failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getRevocationDate(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRevocationDate() : string

表示获取证书被吊销的日期，日期为ASN.1时间格式。

说明

从API version 11开始废弃，建议使用[X509CRLEntry.getRevocationDate](js-apis-cert.md#getrevocationdate11)替代。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示证书被吊销的日期，日期为ASN.1时间格式。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509Crl(encodingBlob, (err, x509Crl) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = 1000;
36. let crlEntry = x509Crl.getRevokedCert(serialNumber);
37. let date = crlEntry.getRevocationDate();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getRevocationDate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

## X509CRLEntry11+

支持设备PhonePC/2in1TabletTVWearable

被吊销证书对象。

### getEncoded11+

支持设备PhonePC/2in1TabletTVWearable

getEncoded(callback : AsyncCallback<EncodingBlob>) : void

表示获取被吊销证书的序列化数据，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[EncodingBlob](js-apis-cert.md#encodingblob)> | 是 | 回调函数，表示被吊销证书的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 CRL success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. crlEntry.getEncoded((error, data) => {
38. if (error) {
39. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
40. } else {
41. console.info('getEncoded success');
42. }
43. });
44. } catch (error) {
45. let e: BusinessError = error as BusinessError;
46. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
47. }
48. }
49. })
```

### getEncoded11+

支持设备PhonePC/2in1TabletTVWearable

getEncoded() : Promise<EncodingBlob>

表示获取被吊销证书的序列化数据，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[EncodingBlob](js-apis-cert.md#encodingblob)> | 表示被吊销证书的序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 CRL success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. crlEntry.getEncoded().then(result => {
38. console.info('getEncoded success');
39. }).catch((error: BusinessError) => {
40. console.error('getEncoded failed, errCode: ' + error.code + ', errMsg: ' + error.message);
41. });
42. } catch (error) {
43. let e: BusinessError = error as BusinessError;
44. console.error('getRevokedCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
45. }
46. }
47. })
```

### getSerialNumber11+

支持设备PhonePC/2in1TabletTVWearable

getSerialNumber() : bigint

表示获取被吊销证书的序列号。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| bigint | 表示被吊销证书的序列号。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509Crl failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 crl success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. serialNumber = crlEntry.getSerialNumber();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getSerialNumber failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getCertIssuer11+

支持设备PhonePC/2in1TabletTVWearable

getCertIssuer() : DataBlob

表示获取被吊销证书的颁发者信息。

说明

获取到的被吊销证书的颁发者信息数据带字符串结束符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示被吊销证书的颁发者信息。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 CRL success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. let issuer = crlEntry.getCertIssuer();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getCertIssuer failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getCertIssuer20+

支持设备PhonePC/2in1TabletTVWearable

getCertIssuer(encodingType: EncodingType): string

根据编码类型获取被吊销证书的颁发者信息。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示被吊销证书的颁发者信息，使用逗号分隔相对可分辨名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | this operation is not supported. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIBTDCBtgIBATANBgkqhkiG9w0BAQsFADBZMQswCQYDVQQGEwJDTjEPMA0GA1UE\n' +
15. 'CAwG6ZmV6KW/MQ8wDQYDVQQHDAbopb/lrokxDzANBgNVBAoMBua1i+ivlTEXMBUG\n' +
16. 'A1UEAwwO5Lit5paH5rWL6K+VIyMXDTI1MDMyNDA5MTExNVoXDTI1MDQyMzA5MTEx\n' +
17. 'NVowGTAXAgYBcqcmOsAXDTI1MDIyMDA2MTMwM1qgDjAMMAoGA1UdFAQDAgECMA0G\n' +
18. 'CSqGSIb3DQEBCwUAA4GBACedFnn4unfYLiRCl1ZAFXx6LFdX6U+IZ/buW44xKAWi\n' +
19. 'fyvcSxKIeGtMVjmQSs4HeNfNujIjaDN1+/J2nLSmHPiQ/c0LAc47zefVt2VnFuR4\n' +
20. 'TMUJEDUlnekYfDMxQqtihAO/Bpw33twK6otDvaAPm9vJoCu8JmGXxt6g+8vbYuNT\n' +
21. '-----END X509 CRL-----\n';

23. let encodingBlob: cert.EncodingBlob = {
24. data: stringToUint8Array(crlData),
25. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
26. encodingFormat: cert.EncodingFormat.FORMAT_PEM
27. };

29. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
30. if (err) {
31. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
32. } else {
33. console.info('create x509 CRL success');

35. try {
36. let serialNumber = BigInt(1591942200000);
37. let crlEntry = x509CRL.getRevokedCert(serialNumber);
38. let issuer = crlEntry.getCertIssuer(cert.EncodingType.ENCODING_UTF8);
39. console.info('issuer output is ' + issuer);
40. } catch (error) {
41. let e: BusinessError = error as BusinessError;
42. console.error('getRevokedCert or getCertIssuer failed, errCode: ' + e.code + ', errMsg: ' + e.message);
43. }
44. }
45. })
```

### getRevocationDate11+

支持设备PhonePC/2in1TabletTVWearable

getRevocationDate() : string

表示获取证书被吊销的日期。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示证书被吊销的日期。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 CRL success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. let date = crlEntry.getRevocationDate();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or getRevocationDate failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getExtensions11+

支持设备PhonePC/2in1TabletTVWearable

getExtensions(): DataBlob

表示获取CRL的扩展。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DataBlob](js-apis-cert.md#datablob) | 表示X509CRLEntry扩展用途。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIIBjjB4AgEBMA0GCSqGSIb3DQEBCwUAMBIxEDAOBgNVBAMMB1Jvb3QgQ0EXDTI0\n' +
15. 'MDMxOTAyMDQwN1oXDTI0MDQxODAyMDQwN1owIjAgAgEEFw0yNDAzMTkwMjA0MDZa\n' +
16. 'MAwwCgYDVR0VBAMKAQGgDjAMMAoGA1UdFAQDAgEAMA0GCSqGSIb3DQEBCwUAA4IB\n' +
17. 'AQCbjvmHxC8dW6WCS/ga73kx2b7f8I/2eVuDYyReuBiGWeJ9vDmGqimJ9VwOk+ph\n' +
18. 'LvG/2Zvh9I8qXxnOWeseA2C0bEshJGvXpquIjm00OUyLlK6jdfRbhXT8OyvDjqZs\n' +
19. 'e1IsMV7Zo11SUc8nR2d0QQ7EVDCN/XFKPsmoK7PhJnRh5gc8W3FKQ6b8H9kdjgTa\n' +
20. 'KQUap1OIDReVsjPBmRAbwMMLtbrAMllF7E6x7uHgHTGaK1ZPJDtsnCJ45ur3mk/o\n' +
21. 'HAJFwHNjNDltiEfvMSs76/X0cwitpeW4dFk6c3QtqhxJrHDD4gl8di+xHOyHXpzX\n' +
22. '+i2osvdPWRia0dJCL1PCA14k\n' +
23. '-----END X509 CRL-----\n';

25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(crlData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };

31. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
32. if (err) {
33. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
34. } else {
35. console.info('create x509 CRL success');

37. try {
38. let serialNumber = BigInt(4);
39. let crlEntry = x509CRL.getRevokedCert(serialNumber);
40. let extensions = crlEntry.getExtensions();
41. } catch (error) {
42. let e: BusinessError = error as BusinessError;
43. console.error('getRevokedCert or getExtensions failed, errCode: ' + e.code + ', errMsg: ' + e.message);
44. }
45. }
46. })
```

### hasExtensions11+

支持设备PhonePC/2in1TabletTVWearable

hasExtensions(): boolean

表示判断CRL Entry是否有扩展。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true则表示CRL Entry有扩展，返回false则表示无扩展。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. cert.createX509CRL(encodingBlob, (err, x509CRL) => {
29. if (err) {
30. console.error('createX509CRL failed, errCode: ' + err.code + ', errMsg: ' + err.message);
31. } else {
32. console.info('create x509 CRL success');

34. try {
35. let serialNumber = BigInt(1000);
36. let crlEntry = x509CRL.getRevokedCert(serialNumber);
37. let hasExtensions = crlEntry.hasExtensions();
38. } catch (error) {
39. let e: BusinessError = error as BusinessError;
40. console.error('getRevokedCert or hasExtensions failed, errCode: ' + e.code + ', errMsg: ' + e.message);
41. }
42. }
43. })
```

### getCertIssuerX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

getCertIssuerX500DistinguishedName(): X500DistinguishedName

获取证书颁发者的X509可分辨名称。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [X500DistinguishedName](js-apis-cert.md#x500distinguishedname12) | X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. async function certGetCertIssuerX500DistinguishedName() {
29. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
30. try {
31. x509Crl = await cert.createX509CRL(encodingBlob);
32. console.info('createX509CRL success');
33. let name = x509Crl.getRevokedCert(BigInt(1000)).getCertIssuerX500DistinguishedName();
34. } catch (error) {
35. let e: BusinessError = error as BusinessError;
36. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
37. }
38. }
```

### toString12+

支持设备PhonePC/2in1TabletTVWearable

toString(): string

获取对象的字符串类型数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. async function certToString() {
29. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
30. try {
31. x509Crl = await cert.createX509CRL(encodingBlob);
32. console.info('createX509CRL success');
33. console.info('toString success: ' + x509Crl.getRevokedCert(BigInt(1000)).toString());
34. } catch (error) {
35. let e: BusinessError = error as BusinessError;
36. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
37. }
38. }
```

### hashCode12+

支持设备PhonePC/2in1TabletTVWearable

hashCode(): Uint8Array

获取DER格式数据的哈希值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Uint8Array | DER格式数据的哈希值。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
15. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
16. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
17. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
18. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
19. 'eavsH0Q3\n' +
20. '-----END X509 CRL-----\n'

22. let encodingBlob: cert.EncodingBlob = {
23. data: stringToUint8Array(crlData),
24. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
25. encodingFormat: cert.EncodingFormat.FORMAT_PEM
26. };

28. async function certHashCode() {
29. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
30. try {
31. x509Crl = await cert.createX509CRL(encodingBlob);
32. console.info('createX509CRL success');
33. console.info('hashCode success: ' + x509Crl.getRevokedCert(BigInt(1000)).hashCode());
34. } catch (error) {
35. let e: BusinessError = error as BusinessError;
36. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
37. }
38. }
```

### getExtensionsObject12+

支持设备PhonePC/2in1TabletTVWearable

getExtensionsObject(): CertExtension

获取对应实体的扩展域DER格式数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [CertExtension](js-apis-cert.md#certextension10) | 证书扩展域段类对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let crlData = '-----BEGIN X509 CRL-----\n' +
14. 'MIINlTCCDH0CAQEwDQYJKoZIhvcNAQELBQAwTDELMAkGA1UEBhMCVVMxFTATBgNV\n' +
15. 'BAoTDERpZ2lDZXJ0IEluYzEmMCQGA1UEAxMdRGlnaUNlcnQgU2VjdXJlIFNpdGUg\n' +
16. 'Q04gQ0EgRzMXDTI0MDMxMjE4NDQ0NVoXDTI0MDMxOTE4NDQ0NVowggvJMCECEAbk\n' +
17. 'wC/+N2YXfpw7vgDJ2xAXDTIzMDIwNzA1NTg1OFowIQIQDonqcHww7uhlmWH+OfIe\n' +
18. 'PhcNMjMwMzA5MDcwMzI1WjAvAhAM4CTrULrJUEinWgT9AFPvFw0yMzAzMjAxOTE4\n' +
19. 'NTRaMAwwCgYDVR0VBAMKAQQwIQIQBQP4xflKkcRehoJ2NaA/jhcNMjMwMzIyMDk0\n' +
20. 'NTI5WjAvAhAOmgzoiIqznAaFec53PVPUFw0yMzAzMjcyMDI4MDNaMAwwCgYDVR0V\n' +
21. 'BAMKAQQwLwIQBaC2Z3D4dcQ/O7HnzFU9KBcNMjMwMzI5MTc1OTQ1WjAMMAoGA1Ud\n' +
22. 'FQQDCgEFMCECEAlz9Rg1b+9La4oFqsHUc4AXDTIzMDMzMTAyMzk0MVowIQIQD9yW\n' +
23. '92pX6BinUKVBVSSTmBcNMjMwNDExMDExNjI5WjAvAhAIIarHUWWee4V9W/Yzm86k\n' +
24. 'Fw0yMzA0MTQyMDE5MTJaMAwwCgYDVR0VBAMKAQQwIQIQC2OiM3VIJX2dEe8/pf8f\n' +
25. 'hRcNMjMwNDIxMDMzMDIyWjAhAhAP0ueyg5n/7b2Hotml7f42Fw0yMzA0MjYwMjU3\n' +
26. 'NDJaMCECEAqMu61nkOEmTOdMbUZTMrkXDTIzMDUxNzAxMzI0NVowLwIQDYv1rt0K\n' +
27. 'olvP+nQoi5LeLRcNMjMwNTIzMTc0MDE4WjAMMAoGA1UdFQQDCgEEMC8CEA8WMKlw\n' +
28. 'iCK36PruJvup5bUXDTIzMDUyMzE3NDA1M1owDDAKBgNVHRUEAwoBBDAvAhAJ5uwT\n' +
29. 'aqwgLzNVpxh4u9EPFw0yMzA1MjUxNzEwNTBaMAwwCgYDVR0VBAMKAQQwIQIQCg0k\n' +
30. '5UadwDH5xm14yxcgLRcNMjMwNjA3MDcyNDAwWjAhAhAEByUhbBR6/pZRFUH2PTxE\n' +
31. 'Fw0yMzA2MDgwMjIwMzBaMCECEATquAQcy3W1kUOkb4VoOvEXDTIzMDYyNjA5MDIw\n' +
32. 'NlowIQIQBrF5sueIjk1snKdO0ISOXhcNMjMwNjMwMDI0MDA0WjAhAhAJEG72WQtV\n' +
33. 'lTOYiA0xjVk5Fw0yMzA3MDUwMjEyMzdaMCECEAmXIuCMJv9gllYuKfCHm5EXDTIz\n' +
34. 'MDcwNTAyMTIzN1owIQIQAotQots0ngzRwACzrS9mCBcNMjMwNzA2MDU0NDU3WjAh\n' +
35. 'AhAG2hyGc9SfXrLc0Uk2J1BeFw0yMzA3MjQwMTUwNDBaMCECEAJhm5FSlVyTG9UK\n' +
36. 'zS+ecUgXDTIzMDcyNjA2NDQzM1owIQIQC4mlxBQuFxWC4pF7/P8BDxcNMjMwNzMx\n' +
37. 'MTAzMjU0WjAhAhADCEp333/avF3m6HZtBImOFw0yMzA3MzExMDMzNTBaMCECEAKd\n' +
38. 'P7fydlXUcS4v/YnZMMwXDTIzMDczMTEwMzQzOFowIQIQC+m5EUcRd1E0lEIPj17Z\n' +
39. 'rRcNMjMwODAxMDYwNDE4WjAvAhAF4QcgQQlWpAi4FVflzbKxFw0yMzA4MDMxNjIz\n' +
40. 'MTdaMAwwCgYDVR0VBAMKAQQwIQIQAn01GEZ50Y5ugIcEuGfF9BcNMjMwODA4MDE1\n' +
41. 'NzM1WjAhAhAFHj3FDKeP9q9CM924d8RIFw0yMzA4MDgwMTU5NDhaMC8CEAnkNPSD\n' +
42. 'U5yiMsV3fU06a6oXDTIzMDgwODE5MjIwMlowDDAKBgNVHRUEAwoBBDAvAhAETU4z\n' +
43. '13iMKiwQujsxJDRhFw0yMzA4MTAyMDU4NDdaMAwwCgYDVR0VBAMKAQQwIQIQB1oD\n' +
44. 'M2mOYuse7e/nTqx+8xcNMjMwOTA0MDUwOTU3WjAhAhALf3Bp63so6O+R5QbWPWu6\n' +
45. 'Fw0yMzEwMDkwNjE5NTVaMCECEAKFHdXcy/zBXRtMj3BVhO0XDTIzMTAwOTA2MTk1\n' +
46. 'N1owIQIQDNNmVHN4tMu1xth6IAe4ZhcNMjMxMDEyMDc0MjQ1WjAhAhACNNJA2oMM\n' +
47. 'pr+giIgczvHOFw0yMzEwMTYwNTEyMzdaMCECEAoQun7uSHhvy6GBoxG7XOkXDTIz\n' +
48. 'MTExNjA3MDAzN1owLwIQA1NsI22PLvohCvKwdtAJwBcNMjMxMjA2MTgyNzUzWjAM\n' +
49. 'MAoGA1UdFQQDCgEEMCECEAWagozDt4jfBzi+aDGFr88XDTIzMTIxMTA3MjM1OFow\n' +
50. 'IQIQD1g7NdEk7t05zg6yweYc5hcNMjMxMjExMDcyNTM3WjAhAhAMJnRjUQAzFQFH\n' +
51. 'kwIguRz2Fw0yMzEyMTEwNzI2NDJaMCECEAT0bVxyPKkeTV8JQuPxfcwXDTIzMTIx\n' +
52. 'MTA3MjcyNlowIQIQA/5BlE0Ushtw24Ol9L2sexcNMjMxMjExMDcyODA2WjAhAhAL\n' +
53. 'Ij6FAKVJDnKAwwt19+/RFw0yMzEyMTEwNzI5MDJaMCECEAmPyfX3FuOHgryS2i8c\n' +
54. 'SrUXDTIzMTIxMTA3Mjk0M1owIQIQC+uGa6tmPRPCB0jW+6WWUhcNMjMxMjExMDcz\n' +
55. 'MDIzWjAhAhAJCq59mFZj6SWLH/m18Fq2Fw0yMzEyMTEwNzMwNTJaMCECEAp0Po24\n' +
56. 'WHmdEMTVyp9AMssXDTIzMTIxMTA3MzEyNlowIQIQAcf+793qPEHipkAhjf7MghcN\n' +
57. 'MjMxMjExMDczMTQ5WjAhAhAElLuCARMBoDIH0Y2D1DpSFw0yMzEyMTEwNzMyMTla\n' +
58. 'MCECEAWlgWhTXqKOB61zA7Ao8vQXDTIzMTIxMTA3MzI0OFowIQIQAeZqfkFYc/6t\n' +
59. 'zO7j/FVYwBcNMjMxMjExMDczMzM1WjAhAhAHzftyRhskxV6opTfHb59OFw0yMzEy\n' +
60. 'MTEwNzM0MDNaMCECEASXrBHdRYUm9VIZ1wN4qAsXDTIzMTIxMTA3MzQyN1owIQIQ\n' +
61. 'BDFb/OY65CZ1sTdMPAc+IhcNMjMxMjExMDczNTEzWjAhAhAFg7mRyWvWXc+KT014\n' +
62. 'Ro5AFw0yMzEyMTEwNzM1NDhaMCECEA+wAstqfBUEkSvinYlWeOwXDTIzMTIxMTA3\n' +
63. 'MzYyNVowIQIQB3Z75ksHGnvGmuHbvwbheRcNMjMxMjExMDczNjU5WjAhAhALfrIn\n' +
64. 'OGRVeePivKkJ+d1xFw0yMzEyMTEwNzM4MDFaMCECEAnm5NfU36m+FXNlJiUsXpMX\n' +
65. 'DTIzMTIxMTA3MzgzNVowIQIQCrBoHo4X2md3Amteqh7h3RcNMjMxMjExMDczOTA3\n' +
66. 'WjAhAhAGxHlqrHu66ifOwTTMhHHFFw0yMzEyMTEwNzM5NDNaMCECEA2BDG1SI7Se\n' +
67. '2GAt+b9UnF8XDTIzMTIxMTA3NDAyNFowLwIQDZvl5jkmAwjTweDCtrXbLRcNMjMx\n' +
68. 'MjExMjA0NDQ3WjAMMAoGA1UdFQQDCgEEMCECEAzgcwGVpyXXZSmLLF4MExQXDTIz\n' +
69. 'MTIxOTE3MjczMlowIQIQARB9nVoMuE5GSFeb3U553hcNMjMxMjE5MTcyODA1WjAh\n' +
70. 'AhAD+JIH7lFcX9UNqTogrMcPFw0yMzEyMTkxNzI5MDZaMCECEAux1kd8ugXs4mI+\n' +
71. 'xMfXgpsXDTIzMTIxOTE3MjkyOFowIQIQCUO5VqAmbxA8Jdly97msLhcNMjMxMjE5\n' +
72. 'MTcyOTU0WjAhAhAFyzrU1JtsiPNPeWrfdvGvFw0yMzEyMTkxNzMwNDlaMCECEAwT\n' +
73. 'tMq5EsBTUhQwm6nWhnAXDTIzMTIyMDE3NDc1NlowIQIQBx3qL8rMclE9gxamaa14\n' +
74. 'xBcNMjMxMjIwMTc0ODM2WjAhAhAOnKUlrCaxs+lRqLrBmk2PFw0yNDAxMzAxOTMw\n' +
75. 'MTVaMCECEAtYs/5ZRsrMAxQVDA44eWYXDTI0MDIwNjA2MjYwMFowIQIQDjrMV1d3\n' +
76. '0NhxngX5rqqxjBcNMjQwMjIxMDc0ODEwWjAhAhAPGohz3+JyS6H4JzHCjLrXFw0y\n' +
77. 'NDAyMjgyMDQxMjZaMC8CEAqZ2QktAMprzZmtolbOXlgXDTI0MDIyOTE4MDYzMVow\n' +
78. 'DDAKBgNVHRUEAwoBBDAhAhAMAHgNfiburtKDp8OJuzRCFw0yNDAzMDQwNjA3MzJa\n' +
79. 'MCECEA/HgrXcSBqkb2JdfrFDAfgXDTI0MDMwNDA2MDczMlqgMDAuMB8GA1UdIwQY\n' +
80. 'MBaAFETZyEozjtNSjaeSlGEfmsilt+zLMAsGA1UdFAQEAgIFrDANBgkqhkiG9w0B\n' +
81. 'AQsFAAOCAQEAJ5rSr0Av5sH59J2LXW5hZ8SJTzDbR8ADdi/CCLolbUUnE0oaAZ+2\n' +
82. '9z0niAD5m8HQikNz8K+FKAsQatN/CAj4bzRMeF37hQCiZpqNtxP69JDGeWpGPiH2\n' +
83. 'K/YfpzL9iSbBOxFmosxUX8J/iX36mCUl+3OUHh+qSYeElboxeAmTCnY5Pl5Bq9is\n' +
84. 'gp0MmzNYCo7GEFrtS03p2msK25uRqQl6Qn0NZS0yGjdUG7RTZe4xua5drjEkB1o/\n' +
85. '15f+mtYj6DtWM1twi1q3VYVxhRSsk6XmmS0BViTEl+MT0BRAPwBSdlyt++1Pnnrd\n' +
86. 'BsQoO8O2EVpJ54fxKMCSDOkJf1hNCxi3eQ==\n' +
87. '-----END X509 CRL-----\n';

89. let encodingBlob: cert.EncodingBlob = {
90. data: stringToUint8Array(crlData),
91. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
92. encodingFormat: cert.EncodingFormat.FORMAT_PEM
93. };

95. async function certGetExtensionsObject() {
96. let x509Crl: cert.X509CRL = {} as cert.X509CRL;
97. try {
98. x509Crl = await cert.createX509CRL(encodingBlob);
99. console.info('createX509CRL success');
100. let object = x509Crl.getRevokedCert(BigInt('14091103387070223745671018446433705560')).getExtensionsObject();
101. } catch (error) {
102. let e: BusinessError = error as BusinessError;
103. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
104. }
105. }
```

## cert.createCertCRLCollection11+

支持设备PhonePC/2in1TabletTVWearable

createCertCRLCollection(certs: Array<X509Cert>, crls?: Array<X509CRL>): CertCRLCollection

表示创建证书和证书吊销列表集合对象，并返回相应的结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| certs | Array<[X509Cert](js-apis-cert.md#x509cert)> | 是 | X509Cert数组。 |
| crls | Array<[X509CRL](js-apis-cert.md#x509crl11)> | 否 | X509CRL数组。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [CertCRLCollection](js-apis-cert.md#certcrlcollection11) | 表示证书和证书吊销列表集合对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. async function createX509CRL(): Promise<cert.X509CRL> {
14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';

23. // 证书吊销列表二进制数据，需业务自行赋值。
24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(crlData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. };
29. let x509CRL: cert.X509CRL = {} as cert.X509CRL;
30. try {
31. x509CRL = await cert.createX509CRL(encodingBlob);
32. } catch (err) {
33. let e: BusinessError = err as BusinessError;
34. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
35. }
36. return x509CRL;
37. }

39. async function createX509Cert(): Promise<cert.X509Cert> {
40. let certData = '-----BEGIN CERTIFICATE-----\n' +
41. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
42. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
43. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
44. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
45. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
46. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
47. 'Qw==\n' +
48. '-----END CERTIFICATE-----\n';

50. let encodingBlob: cert.EncodingBlob = {
51. data: stringToUint8Array(certData),
52. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
53. encodingFormat: cert.EncodingFormat.FORMAT_PEM
54. };

56. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
57. try {
58. x509Cert = await cert.createX509Cert(encodingBlob);
59. } catch (err) {
60. let e: BusinessError = err as BusinessError;
61. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
62. }
63. return x509Cert;
64. }

66. async function createCollection() {
67. const x509Cert = await createX509Cert();
68. const x509CRL = await createX509CRL();
69. try {
70. const collection: cert.CertCRLCollection = cert.createCertCRLCollection([x509Cert], [x509CRL]);
71. console.info('createCertCRLCollection success');
72. } catch (err) {
73. console.error('createCertCRLCollection failed');
74. }
75. }
```

## CertCRLCollection11+

支持设备PhonePC/2in1TabletTVWearable

证书和证书吊销列表集合对象。

### selectCerts11+

支持设备PhonePC/2in1TabletTVWearable

selectCerts(param: X509CertMatchParameters): Promise<Array<X509Cert>>

查找证书和证书吊销列表集合中所有与参数匹配的证书对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CertMatchParameters](js-apis-cert.md#x509certmatchparameters11) | 是 | 表示证书需匹配的参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[X509Cert](js-apis-cert.md#x509cert)>> | Promise对象。表示匹配到的证书对象数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. async function createX509Cert(): Promise<cert.X509Cert> {
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';
24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. }
;
30. let x509Cert: cert.X509Cert = {}
as cert.X509Cert;
31. try {
32. x509Cert = await cert.createX509Cert(encodingBlob);
33. }
catch (err) {

34. let e: BusinessError = err as BusinessError;
35. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
36. }
37. return x509Cert;
38. }
40. async function selectCerts() {

41. const x509Cert = await createX509Cert();
42. const collection = cert.createCertCRLCollection([x509Cert]);
44. try {
45. const param: cert.X509CertMatchParameters = {
46. x509Cert,
47. validDate: '20231121074700Z',
48. issuer: new Uint8Array([0x30, 0x1a, 0x31, 0x18, 0x30, 0x16, 0x06, 0x03, 0x55, 0x04, 0x03, 0x0C, 0x0F, 0x45, 0x78, 0x61, 0x6D, 0x70, 0x6C, 0x65, 0x20, 0x52, 0x6F, 0x6F, 0x74, 0x20, 0x43, 0x41]),
49. subject: new Uint8Array([0x30, 0x1a, 0x31, 0x18, 0x30, 0x16, 0x06, 0x03, 0x55, 0x04, 0x03, 0x0C, 0x0F, 0x45, 0x78, 0x61, 0x6D, 0x70, 0x6C, 0x65, 0x20, 0x52, 0x6F, 0x6F, 0x74, 0x20, 0x43, 0x41]),
50. publicKeyAlgID: '1.2.840.10045.2.1'
51. }
;
52. const certs = await collection.selectCerts(param);
53. console.info('call selectCerts success');
54. }
catch (err) {

55. console.error('call selectCerts failed');
56. }
57. }
```

### selectCerts11+

支持设备PhonePC/2in1TabletTVWearable

selectCerts(param: X509CertMatchParameters, callback: AsyncCallback<Array<X509Cert>>): void

查找证书和证书吊销列表集合中所有与参数匹配的证书对象, 使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CertMatchParameters](js-apis-cert.md#x509certmatchparameters11) | 是 | 表示证书需匹配的参数。 |
| callback | AsyncCallback<Array<[X509Cert](js-apis-cert.md#x509cert)>> | 是 | 回调函数，表示匹配到的证书对象数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. async function createX509Cert(): Promise<cert.X509Cert> {
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';
24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(certData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. }
;
30. let x509Cert: cert.X509Cert = {}
as cert.X509Cert;
31. try {
32. x509Cert = await cert.createX509Cert(encodingBlob);
33. }
catch (err) {

34. let e: BusinessError = err as BusinessError;
35. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
36. }
37. return x509Cert;
38. }
40. async function selectCerts() {

41. const x509Cert = await createX509Cert();
42. const collection = cert.createCertCRLCollection([x509Cert]);
43. // 需业务自行赋值。
44. const param: cert.X509CertMatchParameters = {
45. x509Cert,
46. validDate: '20231121074700Z',
47. issuer: new Uint8Array([0x30, 0x1a, 0x31, 0x18, 0x30, 0x16, 0x06, 0x03, 0x55, 0x04, 0x03, 0x0C, 0x0F, 0x45, 0x78, 0x61, 0x6D, 0x70, 0x6C, 0x65, 0x20, 0x52, 0x6F, 0x6F, 0x74, 0x20, 0x43, 0x41]),
48. subject: new Uint8Array([0x30, 0x1a, 0x31, 0x18, 0x30, 0x16, 0x06, 0x03, 0x55, 0x04, 0x03, 0x0C, 0x0F, 0x45, 0x78, 0x61, 0x6D, 0x70, 0x6C, 0x65, 0x20, 0x52, 0x6F, 0x6F, 0x74, 0x20, 0x43, 0x41]),
49. publicKeyAlgID: '1.2.840.10045.2.1'
50. }
;
51. collection.selectCerts(param, (err, certs) => {
52. if (err) {

53. console.error('selectCerts failed, errCode: ' + err.code + ', errMsg: ' + err.message);
54. }
else {
55. console.info('selectCerts success');
56. }
57. }
);
58. }
```

### selectCRLs11+

支持设备PhonePC/2in1TabletTVWearable

selectCRLs(param: X509CRLMatchParameters): Promise<Array<X509CRL>>

查找证书和证书吊销列表集合中所有与参数匹配的证书吊销列表对象, 使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CRLMatchParameters](js-apis-cert.md#x509crlmatchparameters11) | 是 | 表示证书吊销列表需匹配的参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[X509CRL](js-apis-cert.md#x509crl11)>> | Promise对象，表示匹配到的证书吊销列表对象数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. async function createX509CRL(): Promise<cert.X509CRL> {
14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';
23. // 证书吊销列表二进制数据，需业务自行赋值。
24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(crlData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. }
;
29. let x509CRL: cert.X509CRL = {}
as cert.X509CRL;
30. try {
31. x509CRL = await cert.createX509CRL(encodingBlob);
32. }
catch (err) {

33. let e: BusinessError = err as BusinessError;
34. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
35. }
36. return x509CRL;
37. }
39. async function createX509Cert(): Promise<cert.X509Cert> {
40. const certData = "-----BEGIN CERTIFICATE-----\r\n" +
41. "MIIC8TCCAdmgAwIBAgIIFB75m06RTHwwDQYJKoZIhvcNAQELBQAwWDELMAkGA1UE\r\n" +
42. "BhMCQ04xEDAOBgNVBAgTB0ppYW5nc3UxEDAOBgNVBAcTB05hbmppbmcxCzAJBgNV\r\n" +
43. "BAoTAnRzMQswCQYDVQQLEwJ0czELMAkGA1UEAxMCdHMwHhcNMjMxMTIzMDMzMjAw\r\n" +
44. "WhcNMjQxMTIzMDMzMjAwWjBhMQswCQYDVQQGEwJDTjEQMA4GA1UECBMHSmlhbmdz\r\n" +
45. "dTEQMA4GA1UEBxMHTmFuamluZzEMMAoGA1UEChMDdHMxMQwwCgYDVQQLEwN0czEx\r\n" +
46. "EjAQBgNVBAMTCTEyNy4wLjAuMTAqMAUGAytlcAMhALsWnY9cMNC6jzduM69vI3Ej\r\n" +
47. "pUlgHtEHS8kRfmYBupJSo4GvMIGsMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYEFNSg\r\n" +
48. "poQvfxR8A1Y4St8NjOHkRpm4MAsGA1UdDwQEAwID+DAnBgNVHSUEIDAeBggrBgEF\r\n" +
49. "BQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEyNy4wLjAuMTAR\r\n" +
50. "BglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0\r\n" +
51. "ZTANBgkqhkiG9w0BAQsFAAOCAQEAfnLmPF6BtAUCZ9pjt1ITdXc5M4LJfMw5IPcv\r\n" +
52. "fUAvhdaUXtqBQcjGCWtDdhyb1n5Xp+N7oKz/Cnn0NGFTwVArtFiQ5NEP2CmrckLh\r\n" +
53. "Da4VnsDFU+zx2Bbfwo5Ms7iArxyx0fArbMZzN9D1lZcVjiIxp1+3k1/0sdCemcY/\r\n" +
54. "y7mw5NwkcczLWLBZl1/Ho8b4dlo1wTA7TZk9uu8UwYBwXDrQe6S9rMcvMcRKiJ9e\r\n" +
55. "V4SYZIO7ihr8+n4LQDQP+spvX4cf925a3kyZrftfvGCJ2ZNwvsPhyumYhaBqAgSy\r\n" +
56. "Up2BImymAqPi157q9EeYcQz170TtDZHGmjYzdQxhOAHRb6/IdQ==\r\n" +
57. "-----END CERTIFICATE-----\r\n";
58. const certEncodingBlob: cert.EncodingBlob = {
59. data: stringToUint8Array(certData),
60. encodingFormat: cert.EncodingFormat.FORMAT_PEM,
61. }
;
63. let x509Cert: cert.X509Cert = {}
as cert.X509Cert;
64. try {
65. x509Cert = await cert.createX509Cert(certEncodingBlob);
66. console.info('createX509Cert success');
67. }
catch (err) {

68. console.error('createX509Cert failed');
69. }
70. return x509Cert;
71. }
73. async function selectCRLs() {

74. const x509CRL = await createX509CRL();
75. const x509Cert = await createX509Cert();
76. const collection = cert.createCertCRLCollection([], [x509CRL]);
78. const param: cert.X509CRLMatchParameters = {
79. issuer: [new Uint8Array([0x30, 0x58, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x06, 0x13, 0x02, 0x43, 0x4E, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x08, 0x13, 0x07, 0x4A, 0x69, 0x61, 0x6E, 0x67, 0x73, 0x75, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x07, 0x13, 0x07, 0x4E, 0x61, 0x6E, 0x6A, 0x69, 0x6E, 0x67, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0A, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0B, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x03, 0x13, 0x02, 0x74, 0x73])],
80. x509Cert: x509Cert
81. }
82. try {
83. const crls = await collection.selectCRLs(param);
84. console.info('selectCRLs success');
85. }
catch (err) {

86. console.error('selectCRLs failed');
87. }
88. }
```

### selectCRLs11+

支持设备PhonePC/2in1TabletTVWearable

selectCRLs(param: X509CRLMatchParameters, callback: AsyncCallback<Array<X509CRL>>): void

查找证书和证书吊销列表集合中所有与参数匹配的证书吊销列表对象, 使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [X509CRLMatchParameters](js-apis-cert.md#x509crlmatchparameters11) | 是 | 表示证书吊销列表需匹配的参数对象。 |
| callback | AsyncCallback<Array<[X509CRL](js-apis-cert.md#x509crl11)>> | 是 | 回调函数，表示匹配到的证书吊销列表对象数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. async function createX509CRL(): Promise<cert.X509CRL> {
14. let crlData = '-----BEGIN X509 CRL-----\n' +
15. 'MIHzMF4CAQMwDQYJKoZIhvcNAQEEBQAwFTETMBEGA1UEAxMKQ1JMIGlzc3VlchcN\n' +
16. 'MTcwODA3MTExOTU1WhcNMzIxMjE0MDA1MzIwWjAVMBMCAgPoFw0zMjEyMTQwMDUz\n' +
17. 'MjBaMA0GCSqGSIb3DQEBBAUAA4GBACEPHhlaCTWA42ykeaOyR0SGQIHIOUR3gcDH\n' +
18. 'J1LaNwiL+gDxI9rMQmlhsUGJmPIPdRs9uYyI+f854lsWYisD2PUEpn3DbEvzwYeQ\n' +
19. '5SqQoPDoM+YfZZa23hoTLsu52toXobP74sf/9K501p/+8hm4ROMLBoRT86GQKY6g\n' +
20. 'eavsH0Q3\n' +
21. '-----END X509 CRL-----\n';
23. // 证书吊销列表二进制数据，需业务自行赋值。
24. let encodingBlob: cert.EncodingBlob = {
25. data: stringToUint8Array(crlData),
26. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
27. encodingFormat: cert.EncodingFormat.FORMAT_PEM
28. }
;
29. let x509CRL: cert.X509CRL = {}
as cert.X509CRL;
30. try {
31. x509CRL = await cert.createX509CRL(encodingBlob);
32. }
catch (err) {

33. let e: BusinessError = err as BusinessError;
34. console.error('createX509CRL failed, errCode: ' + e.code + ', errMsg: ' + e.message);
35. }
36. return x509CRL;
37. }
39. async function createX509Cert(): Promise<cert.X509Cert> {
40. const certData = "-----BEGIN CERTIFICATE-----\r\n" +
41. "MIIC8TCCAdmgAwIBAgIIFB75m06RTHwwDQYJKoZIhvcNAQELBQAwWDELMAkGA1UE\r\n" +
42. "BhMCQ04xEDAOBgNVBAgTB0ppYW5nc3UxEDAOBgNVBAcTB05hbmppbmcxCzAJBgNV\r\n" +
43. "BAoTAnRzMQswCQYDVQQLEwJ0czELMAkGA1UEAxMCdHMwHhcNMjMxMTIzMDMzMjAw\r\n" +
44. "WhcNMjQxMTIzMDMzMjAwWjBhMQswCQYDVQQGEwJDTjEQMA4GA1UECBMHSmlhbmdz\r\n" +
45. "dTEQMA4GA1UEBxMHTmFuamluZzEMMAoGA1UEChMDdHMxMQwwCgYDVQQLEwN0czEx\r\n" +
46. "EjAQBgNVBAMTCTEyNy4wLjAuMTAqMAUGAytlcAMhALsWnY9cMNC6jzduM69vI3Ej\r\n" +
47. "pUlgHtEHS8kRfmYBupJSo4GvMIGsMAwGA1UdEwEB/wQCMAAwHQYDVR0OBBYEFNSg\r\n" +
48. "poQvfxR8A1Y4St8NjOHkRpm4MAsGA1UdDwQEAwID+DAnBgNVHSUEIDAeBggrBgEF\r\n" +
49. "BQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEyNy4wLjAuMTAR\r\n" +
50. "BglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0\r\n" +
51. "ZTANBgkqhkiG9w0BAQsFAAOCAQEAfnLmPF6BtAUCZ9pjt1ITdXc5M4LJfMw5IPcv\r\n" +
52. "fUAvhdaUXtqBQcjGCWtDdhyb1n5Xp+N7oKz/Cnn0NGFTwVArtFiQ5NEP2CmrckLh\r\n" +
53. "Da4VnsDFU+zx2Bbfwo5Ms7iArxyx0fArbMZzN9D1lZcVjiIxp1+3k1/0sdCemcY/\r\n" +
54. "y7mw5NwkcczLWLBZl1/Ho8b4dlo1wTA7TZk9uu8UwYBwXDrQe6S9rMcvMcRKiJ9e\r\n" +
55. "V4SYZIO7ihr8+n4LQDQP+spvX4cf925a3kyZrftfvGCJ2ZNwvsPhyumYhaBqAgSy\r\n" +
56. "Up2BImymAqPi157q9EeYcQz170TtDZHGmjYzdQxhOAHRb6/IdQ==\r\n" +
57. "-----END CERTIFICATE-----\r\n";
58. const certEncodingBlob: cert.EncodingBlob = {
59. data: stringToUint8Array(certData),
60. encodingFormat: cert.EncodingFormat.FORMAT_PEM,
61. }
;
63. let x509Cert: cert.X509Cert = {}
as cert.X509Cert;
64. try {
65. x509Cert = await cert.createX509Cert(certEncodingBlob);
66. console.info('createX509Cert success');
67. }
catch (err) {

68. console.error('createX509Cert failed');
69. }
70. return x509Cert;
71. }
73. async function selectCRLs() {

74. const x509CRL = await createX509CRL();
75. const x509Cert = await createX509Cert();
76. const collection = cert.createCertCRLCollection([], [x509CRL]);
78. const param: cert.X509CRLMatchParameters = {
79. issuer: [new Uint8Array([0x30, 0x58, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x06, 0x13, 0x02, 0x43, 0x4E, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x08, 0x13, 0x07, 0x4A, 0x69, 0x61, 0x6E, 0x67, 0x73, 0x75, 0x31, 0x10, 0x30, 0x0E, 0x06, 0x03, 0x55, 0x04, 0x07, 0x13, 0x07, 0x4E, 0x61, 0x6E, 0x6A, 0x69, 0x6E, 0x67, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0A, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x0B, 0x13, 0x02, 0x74, 0x73, 0x31, 0x0B, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x03, 0x13, 0x02, 0x74, 0x73])],
80. x509Cert: x509Cert
81. }
82. collection.selectCRLs(param, (err, crls) => {
83. if (err) {

84. console.error('selectCRLs failed, errCode: ' + err.code + ', errMsg: ' + err.message);
85. }
else {
86. console.info('selectCRLs success');
87. }
88. }
);
89. }
```

## cert.createX509CertChain11+

支持设备PhonePC/2in1TabletTVWearable

createX509CertChain(inStream: EncodingBlob): Promise<X509CertChain>

表示创建X509证书链对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | X509证书序列化数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[X509CertChain](js-apis-cert.md#x509certchain11)> | 表示X509证书链对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. async function createX509CertChain(): Promise<cert.X509CertChain> {
14. let certChainData = "-----BEGIN CERTIFICATE-----\n" +
15. "MIID6jCCAtKgAwIBAgIIIM2q/TmRoLcwDQYJKoZIhvcNAQELBQAwWjELMAkGA1UE\n" +
16. "BhMCRU4xEDAOBgNVBAgTB0VuZ2xhbmQxDzANBgNVBAcTBkxvbmRvbjEMMAoGA1UE\n" +
17. "ChMDdHMyMQwwCgYDVQQLEwN0czIxDDAKBgNVBAMTA3RzMjAeFw0yMzEyMDUwNzM5\n" +
18. "MDBaFw0yNDEwMzEyMzU5MDBaMGExCzAJBgNVBAYTAkNOMRAwDgYDVQQIEwdKaWFu\n" +
19. "Z3N1MRAwDgYDVQQHEwdOYW5qaW5nMQwwCgYDVQQKEwN0czMxDDAKBgNVBAsTA3Rz\n" +
20. "MzESMBAGA1UEAxMJMTI3LjAuMC4xMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\n" +
21. "CgKCAQEAtt+2QxUevbolYLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLR\n" +
22. "p26LFV/F8ebwPyo8YEBKSwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmc\n" +
23. "rVvLBNMeVnxY86xHpo0MTNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0j\n" +
24. "zT9GjeUP6JLdLFUZJKUPSTK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/U\n" +
25. "T+p5ThAMH593zszlz330nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI3\n" +
26. "8MFQFJKvRHfgTAvVsvAvpBUM2DuBKwIDAQABo4GsMIGpMAkGA1UdEwQCMAAwHQYD\n" +
27. "VR0OBBYEFDfsHTMZwoA6eaDFlBUyDpka+sYtMAsGA1UdDwQEAwID+DAnBgNVHSUE\n" +
28. "IDAeBggrBgEFBQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEy\n" +
29. "Ny4wLjAuMTARBglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBj\n" +
30. "ZXJ0aWZpY2F0ZTANBgkqhkiG9w0BAQsFAAOCAQEAp5vTvXrt8ZpgRJVtzv9ss0lJ\n" +
31. "izp1fJf+ft5cDXrs7TSD5oHrSW2vk/ZieIMhexU4LFwhs4OE7jK6pgI48Dseqxx7\n" +
32. "B/KktxhVMJUmVXd9Ayjp6f+BtZlIk0cArPuoXToXjsV8caTGBXHRdzxpAk/w9syc\n" +
33. "GYrbH9TrdNMuTizOb+k268oKXUageZNxHmd7YvOXkcNgrd29jzwXKDYYiUa1DISz\n" +
34. "DnYaJOgPt0B/5izhoWNK7GhJDy9KEuLURcTSWFysbbnljwO9INPT9MmlS83PdAgN\n" +
35. "iS8VXF4pce1W9U5jH7d7k0JDVSXybebe1iPFphsZpYM/NE+jap+mPy1nTCbf9g==\n" +
36. "-----END CERTIFICATE-----\n" +
37. "-----BEGIN CERTIFICATE-----\n" +
38. "MIIC0zCCAoWgAwIBAgIIXpLoPpQVWnkwBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
39. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
40. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDczNzAwWhcNMjQw\n" +
41. "OTAxMjM1OTAwWjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
42. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czIxDDAKBgNVBAsTA3RzMjEMMAoGA1UE\n" +
43. "AxMDdHMyMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtt+2QxUevbol\n" +
44. "YLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLRp26LFV/F8ebwPyo8YEBK\n" +
45. "SwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmcrVvLBNMeVnxY86xHpo0M\n" +
46. "TNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0jzT9GjeUP6JLdLFUZJKUP\n" +
47. "STK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/UT+p5ThAMH593zszlz330\n" +
48. "nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI38MFQFJKvRHfgTAvVsvAv\n" +
49. "pBUM2DuBKwIDAQABo28wbTAMBgNVHRMEBTADAQH/MB0GA1UdDgQWBBQ37B0zGcKA\n" +
50. "OnmgxZQVMg6ZGvrGLTALBgNVHQ8EBAMCAQYwEQYJYIZIAYb4QgEBBAQDAgAHMB4G\n" +
51. "CWCGSAGG+EIBDQQRFg94Y2EgY2VydGlmaWNhdGUwBQYDK2VwA0EAuasLBe55YgvF\n" +
52. "b4wmHeohylc9r8cFGS1LNQ5UcSn3sGqMYf6ehnef16NLuCW6upHCs8Sui4iAMvsP\n" +
53. "uKPWR9dKBA==\n" +
54. "-----END CERTIFICATE-----\n" +
55. "-----BEGIN CERTIFICATE-----\n"  +
56. "MIIB3zCCAZGgAwIBAgIIWQvOEDl+ya4wBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
57. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
58. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDAwMDAwWhcNMjQx\n" +
59. "MjA0MjM1OTU5WjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
60. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czExDDAKBgNVBAsTA3RzMTEMMAoGA1UE\n" +
61. "AxMDdHMxMCowBQYDK2VwAyEAuxadj1ww0LqPN24zr28jcSOlSWAe0QdLyRF+ZgG6\n" +
62. "klKjdTBzMBIGA1UdEwEB/wQIMAYBAf8CARQwHQYDVR0OBBYEFNSgpoQvfxR8A1Y4\n" +
63. "St8NjOHkRpm4MAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEEBAMCAAcwHgYJYIZI\n" +
64. "AYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTAFBgMrZXADQQAblBgoa72X/K13WOvc\n" +
65. "KW0fqBgFKvLy85hWD6Ufi61k4ProQiZzMK+0+y9jReKelPx/zRdCCgSbQroAR2mV\n" +
66. "xjoE\n" +
67. "-----END CERTIFICATE-----\n";

69. // 证书链二进制数据，需业务自行赋值。
70. let encodingBlob: cert.EncodingBlob = {
71. data: stringToUint8Array(certChainData),
72. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
73. encodingFormat: cert.EncodingFormat.FORMAT_PEM
74. };
75. let x509CertChain: cert.X509CertChain = {} as cert.X509CertChain;
76. try {
77. x509CertChain = await cert.createX509CertChain(encodingBlob);
78. } catch (error) {
79. let e: BusinessError = error as BusinessError;
80. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
81. }
82. return x509CertChain;
83. }

85. createX509CertChain();
```

## cert.createX509CertChain11+

支持设备PhonePC/2in1TabletTVWearable

createX509CertChain(inStream: EncodingBlob, callback: AsyncCallback<X509CertChain>): void

表示创建X509证书链对象，使用Callback回调异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inStream | [EncodingBlob](js-apis-cert.md#encodingblob) | 是 | X509证书序列化数据。 |
| callback | AsyncCallback<[X509CertChain](js-apis-cert.md#x509certchain11)> | 是 | 回调函数，表示X509证书链对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for (let i = 0, j = str.length; i < j; i++) {
7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }

12. let certChainData = "-----BEGIN CERTIFICATE-----\n" +
13. "MIID6jCCAtKgAwIBAgIIIM2q/TmRoLcwDQYJKoZIhvcNAQELBQAwWjELMAkGA1UE\n" +
14. "BhMCRU4xEDAOBgNVBAgTB0VuZ2xhbmQxDzANBgNVBAcTBkxvbmRvbjEMMAoGA1UE\n" +
15. "ChMDdHMyMQwwCgYDVQQLEwN0czIxDDAKBgNVBAMTA3RzMjAeFw0yMzEyMDUwNzM5\n" +
16. "MDBaFw0yNDEwMzEyMzU5MDBaMGExCzAJBgNVBAYTAkNOMRAwDgYDVQQIEwdKaWFu\n" +
17. "Z3N1MRAwDgYDVQQHEwdOYW5qaW5nMQwwCgYDVQQKEwN0czMxDDAKBgNVBAsTA3Rz\n" +
18. "MzESMBAGA1UEAxMJMTI3LjAuMC4xMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\n" +
19. "CgKCAQEAtt+2QxUevbolYLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLR\n" +
20. "p26LFV/F8ebwPyo8YEBKSwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmc\n" +
21. "rVvLBNMeVnxY86xHpo0MTNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0j\n" +
22. "zT9GjeUP6JLdLFUZJKUPSTK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/U\n" +
23. "T+p5ThAMH593zszlz330nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI3\n" +
24. "8MFQFJKvRHfgTAvVsvAvpBUM2DuBKwIDAQABo4GsMIGpMAkGA1UdEwQCMAAwHQYD\n" +
25. "VR0OBBYEFDfsHTMZwoA6eaDFlBUyDpka+sYtMAsGA1UdDwQEAwID+DAnBgNVHSUE\n" +
26. "IDAeBggrBgEFBQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEy\n" +
27. "Ny4wLjAuMTARBglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBj\n" +
28. "ZXJ0aWZpY2F0ZTANBgkqhkiG9w0BAQsFAAOCAQEAp5vTvXrt8ZpgRJVtzv9ss0lJ\n" +
29. "izp1fJf+ft5cDXrs7TSD5oHrSW2vk/ZieIMhexU4LFwhs4OE7jK6pgI48Dseqxx7\n" +
30. "B/KktxhVMJUmVXd9Ayjp6f+BtZlIk0cArPuoXToXjsV8caTGBXHRdzxpAk/w9syc\n" +
31. "GYrbH9TrdNMuTizOb+k268oKXUageZNxHmd7YvOXkcNgrd29jzwXKDYYiUa1DISz\n" +
32. "DnYaJOgPt0B/5izhoWNK7GhJDy9KEuLURcTSWFysbbnljwO9INPT9MmlS83PdAgN\n" +
33. "iS8VXF4pce1W9U5jH7d7k0JDVSXybebe1iPFphsZpYM/NE+jap+mPy1nTCbf9g==\n" +
34. "-----END CERTIFICATE-----\n" +
35. "-----BEGIN CERTIFICATE-----\n" +
36. "MIIC0zCCAoWgAwIBAgIIXpLoPpQVWnkwBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
37. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
38. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDczNzAwWhcNMjQw\n" +
39. "OTAxMjM1OTAwWjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
40. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czIxDDAKBgNVBAsTA3RzMjEMMAoGA1UE\n" +
41. "AxMDdHMyMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtt+2QxUevbol\n" +
42. "YLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLRp26LFV/F8ebwPyo8YEBK\n" +
43. "SwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmcrVvLBNMeVnxY86xHpo0M\n" +
44. "TNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0jzT9GjeUP6JLdLFUZJKUP\n" +
45. "STK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/UT+p5ThAMH593zszlz330\n" +
46. "nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI38MFQFJKvRHfgTAvVsvAv\n" +
47. "pBUM2DuBKwIDAQABo28wbTAMBgNVHRMEBTADAQH/MB0GA1UdDgQWBBQ37B0zGcKA\n" +
48. "OnmgxZQVMg6ZGvrGLTALBgNVHQ8EBAMCAQYwEQYJYIZIAYb4QgEBBAQDAgAHMB4G\n" +
49. "CWCGSAGG+EIBDQQRFg94Y2EgY2VydGlmaWNhdGUwBQYDK2VwA0EAuasLBe55YgvF\n" +
50. "b4wmHeohylc9r8cFGS1LNQ5UcSn3sGqMYf6ehnef16NLuCW6upHCs8Sui4iAMvsP\n" +
51. "uKPWR9dKBA==\n" +
52. "-----END CERTIFICATE-----\n" +
53. "-----BEGIN CERTIFICATE-----\n"  +
54. "MIIB3zCCAZGgAwIBAgIIWQvOEDl+ya4wBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
55. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
56. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDAwMDAwWhcNMjQx\n" +
57. "MjA0MjM1OTU5WjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
58. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czExDDAKBgNVBAsTA3RzMTEMMAoGA1UE\n" +
59. "AxMDdHMxMCowBQYDK2VwAyEAuxadj1ww0LqPN24zr28jcSOlSWAe0QdLyRF+ZgG6\n" +
60. "klKjdTBzMBIGA1UdEwEB/wQIMAYBAf8CARQwHQYDVR0OBBYEFNSgpoQvfxR8A1Y4\n" +
61. "St8NjOHkRpm4MAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEEBAMCAAcwHgYJYIZI\n" +
62. "AYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTAFBgMrZXADQQAblBgoa72X/K13WOvc\n" +
63. "KW0fqBgFKvLy85hWD6Ufi61k4ProQiZzMK+0+y9jReKelPx/zRdCCgSbQroAR2mV\n" +
64. "xjoE\n" +
65. "-----END CERTIFICATE-----\n";

67. // 证书链二进制数据，需业务自行赋值。
68. let encodingBlob: cert.EncodingBlob = {
69. data: stringToUint8Array(certChainData),
70. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
71. encodingFormat: cert.EncodingFormat.FORMAT_PEM
72. };

74. cert.createX509CertChain(encodingBlob, (err, certChain) => {
75. if (err) {
76. console.error('createX509CertChain failed, errCode: ' + err.code + ', errMsg: ' + err.message);
77. } else {
78. console.info('createX509CertChain success');
79. }
80. });
```

## cert.createX509CertChain11+

支持设备PhonePC/2in1TabletTVWearable

createX509CertChain(certs: Array<X509Cert>): X509CertChain

表示使用X509Cert数组方式创建X509证书链对象，并同步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| certs | Array<[X509Cert](js-apis-cert.md#x509cert)> | 是 | X509证书对象数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [X509CertChain](js-apis-cert.md#x509certchain11) | 表示X509证书链对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. async function createX509Cert(): Promise<cert.X509Cert> {
14. let certData = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIBHTCBwwICA+gwCgYIKoZIzj0EAwIwGjEYMBYGA1UEAwwPRXhhbXBsZSBSb290\n' +
16. 'IENBMB4XDTIzMDkwNTAyNDgyMloXDTI2MDUzMTAyNDgyMlowGjEYMBYGA1UEAwwP\n' +
17. 'RXhhbXBsZSBSb290IENBMFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHjG74yMI\n' +
18. 'ueO7z3T+dyuEIrhxTg2fqgeNB3SGfsIXlsiUfLTatUsU0i/sePnrKglj2H8Abbx9\n' +
19. 'PK0tsW/VgqwDIDAKBggqhkjOPQQDAgNJADBGAiEApVZno/Z7WyDc/muRN1y57uaY\n' +
20. 'Mjrgnvp/AMdE8qmFiDwCIQCrIYdHVO1awaPgcdALZY+uLQi6mEs/oMJLUcmaag3E\n' +
21. 'Qw==\n' +
22. '-----END CERTIFICATE-----\n';

24. // 证书二进制数据，需业务自行赋值。
25. let encodingBlob: cert.EncodingBlob = {
26. data: stringToUint8Array(certData),
27. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
28. encodingFormat: cert.EncodingFormat.FORMAT_PEM
29. };

31. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
32. try {
33. x509Cert = await cert.createX509Cert(encodingBlob);
34. } catch (error) {
35. let e: BusinessError = error as BusinessError;
36. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
37. }
38. return x509Cert;
39. }

41. async function createX509CertChain(): Promise<cert.X509CertChain> {
42. const x509Cert = await createX509Cert();
43. let x509CertChain: cert.X509CertChain = {} as cert.X509CertChain;
44. try {
45. x509CertChain = cert.createX509CertChain([x509Cert]);
46. } catch (error) {
47. let e: BusinessError = error as BusinessError;
48. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
49. }
50. return x509CertChain;
51. }

53. createX509CertChain();
```

## cert.buildX509CertChain12+

支持设备PhonePC/2in1TabletTVWearable

buildX509CertChain(param: [CertChainBuildParameters](js-apis-cert.md#certchainbuildparameters12)): Promise<CertChainBuildResult>

表示使用CertChainBuildParameters对象方式创建X509证书链对象，并用Promise方式返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [CertChainBuildParameters](js-apis-cert.md#certchainbuildparameters12) | 是 | 构建证书链的参数对象。  [CertChainBuildParameters](js-apis-cert.md#certchainbuildparameters12)中的maxLength要小于证书集合中证书数量。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[CertChainBuildResult](js-apis-cert.md#certchainbuildresult12)> | 表示X509证书链对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. // 证书链数据。
14. let certPem = '-----BEGIN CERTIFICATE-----\n' +
15. 'MIIDTjCCAjagAwIBAgIBBDANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
16. 'IENBMB4XDTI0MDMxOTAyMDQwMVoXDTM0MDMxNzAyMDQwMVowEjEQMA4GA1UEAwwH\n' +
17. 'ZGV2aWNlMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMIXL3e7UE/c\n' +
18. 'Z1dPVgRZ5L8gsQ/azuYVBvoFf7o8ksYrL7G1+qZIJjVRqZkuTirLW4GicbkIkPNW\n' +
19. 'eix5cDhkjkC+q5SBCOrSSTTlvX3xcOY1gMlA5MgeBfGixFusq4d5VPF2KceZ20/a\n' +
20. 'ygwGD0Uv0X81OERyPom/dYdJUvfaD9ifPFJ1fKIj/cPFG3yJK/ojpEfndZNdESQL\n' +
21. 'TkoDekilg2UGOLtY6fb9Ns37ncuIj33gCS/R9m1tgtmqCTcgOQ4hwKhjVF3InmPO\n' +
22. '2BbWKvD1RUX+rHC2a2HHDQILOOtDTy8dHvE+qZlK0efrpRgoFEERJAGPi1GDGWiA\n' +
23. '7UX1c4MCxIECAwEAAaOBrjCBqzAJBgNVHRMEAjAAMB0GA1UdDgQWBBQbkAcMT7ND\n' +
24. 'fGp3VPFzYHppZ1zxLTAfBgNVHSMEGDAWgBR0W/koCbvDtFGHUQZLM3j6HKsW2DAd\n' +
25. 'BgNVHSUEFjAUBggrBgEFBQcDAQYIKwYBBQUHAwIwCwYDVR0PBAQDAgeAMDIGCCsG\n' +
26. 'AQUFBwEBBCYwJDAiBggrBgEFBQcwAYYWaHR0cHM6Ly8xMjcuMC4wLjE6OTk5OTAN\n' +
27. 'BgkqhkiG9w0BAQsFAAOCAQEAF1OTzTmbklFOdZCxrF3zg9owUPJR5RB+PbuBlUfI\n' +
28. '8tkGXkMltQ8PN1dv6Cq+d8BluiJdWEzqVoJa/e5SHHJyYQSOhlurRG0GBXllVQ1I\n' +
29. 'n1PFaI40+9X2X6wrEcdC5nbzogR1jSiksCiTcARMddj0Xrp5FMrFaaGY8M/xqzdW\n' +
30. 'LTDl4nfbuxtA71cIjnE4kOcaemly9/S2wYWdPktsPxQPY1nPUOeJFI7o0sH3rK0c\n' +
31. 'JSqtgAG8vnjK+jbx9RpkgqCsXgUbIahL573VTgxrNrsRjCuVal7XVxl/xOKXr6Er\n' +
32. 'Gpc+OCrXbHNZkUQE5fZH3yL2tXd7EASEb6J3aEWHfF8YBA==\n' +
33. '-----END CERTIFICATE-----';

35. let caPem = '-----BEGIN CERTIFICATE-----\n' +
36. 'MIIC/zCCAeegAwIBAgIBATANBgkqhkiG9w0BAQsFADASMRAwDgYDVQQDDAdSb290\n' +
37. 'IENBMB4XDTI0MDMxOTAyMDIyNFoXDTM0MDMxNzAyMDIyNFowEjEQMA4GA1UEAwwH\n' +
38. 'Um9vdCBDQTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALxI5SDvRfKU\n' +
39. '6XaTeyh2LHlUK0rVSeYfXkYf5Mc3Pgucg+ewzQjxkACMx5NYaW1zfGDNPG1i5IZl\n' +
40. 'cPeWNz1Tm2g6wTd+LyNoNOOmwfLV8pLXSfAukgNrBREf3BzVrbu7hvPd2MmLH23H\n' +
41. 'OBM9uDPTIqu3n2CDN2EzwULjaSk2g+jvhVKsDLInu5uKPmZBFhs1FWKgcnVnlbi1\n' +
42. 'AyAx4efheits6EO70oV6UufCEtS1VsBXQHZRAG4ogshWldRBVNxkU6yHAfg0mM/5\n' +
43. 'EhrZsfh51fWqlrhNWrInjgNV3xIt5ebTIgKZWUlSVHEA/UqDoGfY+CsAJdteZWOW\n' +
44. 'KjsrC/DK2O0CAwEAAaNgMF4wHQYDVR0OBBYEFHRb+SgJu8O0UYdRBkszePocqxbY\n' +
45. 'MB8GA1UdIwQYMBaAFHRb+SgJu8O0UYdRBkszePocqxbYMA8GA1UdEwEB/wQFMAMB\n' +
46. 'Af8wCwYDVR0PBAQDAgEGMA0GCSqGSIb3DQEBCwUAA4IBAQAKOT1ObfQNMN2wdfHq\n' +
47. 'PQgFDDp6rBMbZe70LswPirSXljo4S/vfbG+gBoWCdu/SfsV+lyP75kg1wX0IQvzW\n' +
48. 'xYNh864dgqPmGd0v8TIfM0UT0PpnowUyBHQ+E7LNYIOh/kjHbl3oERdEFA2PUyE9\n' +
49. 'j3GLdg8oe/LqhEQCSAlH+v2RQgBZ9eVN+mSdUxwywm9U3acb0uqVkGiWK/ywumpg\n' +
50. 'AmIZLMJtMVvg8uDkfy16Z4lChTEdNaJVUqPczUNk2kHXIF4we4be9HoOuTVz/SD/\n' +
51. 'IsOhXn/BjS3jnhyS9fxo+opJf9zVTWI02Hlh1WVVtH/m3nIZblyAJhcjCHA2wZSz\n' +
52. 'sSus\n' +
53. '-----END CERTIFICATE-----';

55. async function createX509Cert(certData: string): Promise<cert.X509Cert> {
56. // 证书二进制数据，需业务自行赋值。
57. let encodingBlob: cert.EncodingBlob = {
58. data: stringToUint8Array(certData),
59. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
60. encodingFormat: cert.EncodingFormat.FORMAT_PEM
61. };

63. let x509Cert: cert.X509Cert = {} as cert.X509Cert;
64. try {
65. x509Cert = await cert.createX509Cert(encodingBlob);
66. } catch (error) {
67. let e: BusinessError = error as BusinessError;
68. console.error('createX509Cert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
69. }
70. return x509Cert;
71. }

73. async function buildX509CertChain() {
74. try {
75. const caCert = await createX509Cert(caPem);
76. const x509Cert = await createX509Cert(certPem);
77. let certCrlCollection = cert.createCertCRLCollection([x509Cert]);
78. let param: cert.CertChainBuildParameters = {
79. certMatchParameters: {validDate:'20240812080000Z'},
80. maxLength: 3,
81. validationParameters: {
82. date: '20240812080000Z',
83. certCRLs: [certCrlCollection],
84. trustAnchors: [{CACert:caCert}, {CACert:caCert}],
85. }
86. }
87. let certChainBuildResult = await cert.buildX509CertChain(param);
88. console.info("cert issuer name: " + certChainBuildResult.validationResult.entityCert.getIssuerName().data)
89. console.info("ca subject name: " + certChainBuildResult.validationResult.trustAnchor.CACert?.getSubjectName().data)
90. } catch (error) {
91. let e: BusinessError = error as BusinessError;
92. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
93. }
94. }

96. buildX509CertChain();
```

## cert.parsePkcs1218+

支持设备PhonePC/2in1TabletTVWearable

parsePkcs12(data: Uint8Array, config: Pkcs12ParsingConfig): Pkcs12Data

表示从P12文件中解析证书、私钥及其他证书合集，并返回结果。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | Uint8Array | 是 | P12文件，DER格式。 |
| config | [Pkcs12ParsingConfig](js-apis-cert.md#pkcs12parsingconfig18) | 是 | P12文件的解析配置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Pkcs12Data](js-apis-cert.md#pkcs12data18) | 表示P12文件解析后的证书、私钥及其他证书合集。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030008 | maybe wrong password. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';

3. function doTestParsePkcs12() {
4. try {
5. let p12_cert = new Uint8Array([0x30, 0x82, 0x09, 0x51, 0x02, 0x01, 0x03, 0x30, 0x82, 0x09, 0x17, 0x06, 0x09, 0x2a, 0x86, 0x48,
6. 0x86, 0xf7, 0x0d, 0x01, 0x07, 0x01, 0xa0, 0x82, 0x09, 0x08, 0x04, 0x82, 0x09, 0x04, 0x30, 0x82,
7. 0x09, 0x00, 0x30, 0x82, 0x03, 0xb7, 0x06, 0x09, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x07,
8. 0x06, 0xa0, 0x82, 0x03, 0xa8, 0x30, 0x82, 0x03, 0xa4, 0x02, 0x01, 0x00, 0x30, 0x82, 0x03, 0x9d,
9. 0x06, 0x09, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x07, 0x01, 0x30, 0x1c, 0x06, 0x0a, 0x2a,
10. 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x0c, 0x01, 0x06, 0x30, 0x0e, 0x04, 0x08, 0x7c, 0xd8, 0x60,
11. 0x3a, 0x07, 0xfb, 0x87, 0x8b, 0x02, 0x02, 0x08, 0x00, 0x80, 0x82, 0x03, 0x70, 0x4d, 0x64, 0xbe,
12. 0x82, 0xc2, 0x59, 0x58, 0x65, 0xf0, 0x37, 0x46, 0x4f, 0x6b, 0xfa, 0x43, 0x2e, 0x9d, 0xd9, 0x4f,
13. 0xd3, 0x54, 0x71, 0x69, 0x6e, 0x03, 0xf8, 0xb8, 0xf9, 0x05, 0xa2, 0x70, 0xa8, 0x70, 0xfb, 0xe6,
14. 0xda, 0x73, 0xdb, 0x4e, 0xdf, 0x72, 0xcd, 0xb6, 0x88, 0x81, 0xec, 0x3f, 0x8d, 0x7b, 0xdc, 0xa6,
15. 0x62, 0xd3, 0xd1, 0xdc, 0xef, 0xb9, 0x76, 0xb5, 0xd3, 0xb3, 0xfb, 0x61, 0x50, 0xeb, 0x22, 0x9b,
16. 0x72, 0x20, 0xb4, 0xe9, 0x7c, 0x5e, 0xaf, 0xa9, 0xb6, 0x40, 0x69, 0x70, 0xea, 0x79, 0x02, 0x1d,
17. 0x66, 0x71, 0x62, 0x39, 0x31, 0xd3, 0x31, 0xb1, 0x6f, 0x2a, 0x2d, 0x13, 0x59, 0xe9, 0xb7, 0x98,
18. 0xbe, 0x67, 0xfa, 0x5d, 0x6f, 0x8f, 0x7a, 0x43, 0x10, 0x5a, 0x3f, 0x13, 0xda, 0xb0, 0x94, 0x08,
19. 0x82, 0xf4, 0x39, 0x1d, 0x42, 0x26, 0x4a, 0xbe, 0x13, 0xe9, 0x89, 0x55, 0x52, 0xa4, 0x16, 0x3d,
20. 0x50, 0x83, 0x5c, 0xb9, 0x00, 0x5e, 0x03, 0x35, 0x65, 0x13, 0x1f, 0xd8, 0xf8, 0xeb, 0x28, 0xe5,
21. 0x00, 0x09, 0x9a, 0x62, 0x65, 0xab, 0x28, 0x21, 0x2e, 0x55, 0x11, 0x77, 0x7e, 0x64, 0xae, 0x12,
22. 0xc1, 0x5e, 0x85, 0xf2, 0xe7, 0xf7, 0x2b, 0x51, 0x46, 0xa6, 0xf8, 0x55, 0x2c, 0xc4, 0x0a, 0x80,
23. 0x6a, 0xc2, 0xa8, 0xba, 0x94, 0xf8, 0xee, 0x18, 0xf7, 0x32, 0x50, 0x53, 0xcc, 0x1e, 0x53, 0x85,
24. 0xeb, 0x0d, 0x1e, 0xec, 0xe2, 0xbb, 0xc2, 0xf3, 0xf7, 0x80, 0xfd, 0x81, 0x63, 0x8f, 0x87, 0x98,
25. 0x09, 0x47, 0x72, 0xee, 0x2d, 0x5a, 0x18, 0x89, 0x6b, 0x95, 0xef, 0x52, 0xde, 0x4d, 0xf5, 0x48,
26. 0x2a, 0x38, 0x6f, 0x4b, 0x98, 0x3c, 0x6d, 0x41, 0xdd, 0x1b, 0xfd, 0x65, 0x1b, 0x87, 0x8a, 0xcf,
27. 0xec, 0x47, 0xe3, 0x7a, 0xa0, 0x56, 0xd9, 0x36, 0x36, 0xcb, 0x17, 0xaa, 0x1b, 0x24, 0x79, 0x96,
28. 0xc6, 0x60, 0xd4, 0xe4, 0xa8, 0x59, 0x35, 0x5e, 0x4e, 0x00, 0xbf, 0x9a, 0xf5, 0x5c, 0x2a, 0xd7,
29. 0xd7, 0x92, 0x98, 0x79, 0xad, 0x13, 0xda, 0xea, 0xde, 0xcd, 0x65, 0x81, 0x26, 0xbd, 0x55, 0x0f,
30. 0xa4, 0x73, 0x54, 0x7b, 0x2f, 0x55, 0x2a, 0x2f, 0xb9, 0x2d, 0x6e, 0x04, 0xc8, 0x37, 0x5e, 0x93,
31. 0x09, 0xa7, 0x7f, 0xb1, 0x6b, 0x4a, 0x9f, 0xea, 0x59, 0x19, 0x57, 0xd0, 0xc1, 0xa1, 0x6b, 0xaf,
32. 0x27, 0x2b, 0xac, 0x81, 0xec, 0xcd, 0x2e, 0xa2, 0xa6, 0x08, 0x01, 0xfc, 0xa1, 0xbc, 0xc9, 0xdc,
33. 0x97, 0xb9, 0x48, 0xa8, 0x65, 0x5d, 0x63, 0xdb, 0x5c, 0x7e, 0x55, 0xe7, 0x47, 0xf2, 0x74, 0x17,
34. 0x67, 0xfe, 0x56, 0x20, 0x54, 0x65, 0x11, 0xdf, 0xec, 0x75, 0x70, 0x49, 0x59, 0xd1, 0xea, 0x6b,
35. 0x8f, 0x39, 0xec, 0x5d, 0x81, 0x82, 0x9a, 0xec, 0xce, 0x6c, 0x0c, 0x32, 0x14, 0xbd, 0xef, 0xac,
36. 0xae, 0x04, 0xd0, 0x75, 0x62, 0xf5, 0x82, 0x16, 0xd1, 0xa8, 0xfb, 0x22, 0x2a, 0xc2, 0xe7, 0x7a,
37. 0x75, 0x08, 0x59, 0x99, 0x34, 0x3d, 0xd9, 0xd7, 0x66, 0xb8, 0xcd, 0xaa, 0xf4, 0x48, 0xcc, 0x21,
38. 0x25, 0x83, 0xae, 0xad, 0x55, 0x0e, 0xff, 0x44, 0xf3, 0xcc, 0xd1, 0x89, 0x72, 0x0f, 0x9f, 0xe3,
39. 0xe5, 0xc7, 0xd4, 0x53, 0x94, 0xd6, 0xfb, 0x35, 0xd5, 0xd8, 0x2f, 0xa7, 0x4b, 0xf9, 0x50, 0x15,
40. 0x1e, 0x35, 0xfc, 0x3d, 0xca, 0xad, 0xb6, 0x49, 0x16, 0xee, 0xff, 0xd7, 0x8a, 0xcc, 0xf0, 0x96,
41. 0x11, 0x97, 0x22, 0xf3, 0xf7, 0x7c, 0x7a, 0x50, 0x49, 0x12, 0x68, 0x6e, 0x0e, 0x62, 0x32, 0xc7,
42. 0xe9, 0xc3, 0xa0, 0x1b, 0xfe, 0x29, 0x8c, 0x46, 0xc2, 0x7e, 0xe1, 0xea, 0xc3, 0xcb, 0x30, 0xaf,
43. 0xe4, 0x60, 0xe5, 0xa5, 0xa5, 0xb8, 0xf4, 0x16, 0xfa, 0x19, 0xd0, 0x1c, 0x14, 0xce, 0xf9, 0xa8,
44. 0x0b, 0x3f, 0x87, 0x89, 0xd3, 0xed, 0x9e, 0x16, 0x14, 0xbb, 0xd3, 0x64, 0xeb, 0x00, 0xe7, 0x48,
45. 0x1f, 0xd4, 0x47, 0xbc, 0xa9, 0x6f, 0x03, 0xe0, 0x0e, 0xaf, 0xb9, 0xad, 0x05, 0xa0, 0x1d, 0xee,
46. 0x0a, 0xcd, 0x0f, 0xd0, 0xb8, 0xf1, 0x35, 0x80, 0xa7, 0x72, 0xcd, 0x36, 0x8e, 0xce, 0x72, 0xf9,
47. 0x9f, 0xd5, 0x29, 0xae, 0x02, 0xb7, 0xbe, 0x65, 0xff, 0x38, 0x45, 0xf8, 0x8d, 0x87, 0x2f, 0xf8,
48. 0xdd, 0xc1, 0x72, 0x17, 0x2b, 0xdd, 0x3e, 0xfe, 0x01, 0xa0, 0x59, 0xb3, 0x19, 0x92, 0xf0, 0x59,
49. 0xf5, 0x06, 0x77, 0x8b, 0x1a, 0x41, 0x1d, 0x8b, 0x80, 0x74, 0x95, 0x8b, 0x30, 0x03, 0x18, 0xdd,
50. 0x1e, 0x1b, 0x21, 0x36, 0xdf, 0xde, 0xc3, 0xa2, 0x68, 0xe0, 0x3d, 0x94, 0x37, 0x6b, 0x48, 0xb2,
51. 0xb9, 0x41, 0x53, 0xd6, 0x65, 0xef, 0x7a, 0x3d, 0xdc, 0x09, 0x17, 0x66, 0xb4, 0x05, 0x58, 0x8a,
52. 0x5d, 0x2f, 0x40, 0x4a, 0x91, 0x8a, 0xa5, 0xb7, 0x29, 0xfb, 0x37, 0x81, 0x71, 0x77, 0x50, 0x8d,
53. 0x34, 0x80, 0x7e, 0xab, 0xb9, 0xc8, 0xdc, 0xb7, 0x2c, 0x7e, 0xbc, 0xad, 0x7c, 0x14, 0x5c, 0xf6,
54. 0x90, 0x88, 0x0e, 0x0d, 0x50, 0x7a, 0x4e, 0xa6, 0x85, 0xe4, 0x2a, 0xe7, 0x67, 0x21, 0x53, 0xbb,
55. 0x73, 0xd5, 0x30, 0x78, 0xbd, 0x08, 0x2b, 0x42, 0x44, 0x3e, 0x5d, 0x2b, 0x2f, 0x09, 0x8e, 0x82,
56. 0xc3, 0x5b, 0x9e, 0xd8, 0x20, 0xc6, 0xb7, 0x42, 0xe5, 0xb3, 0x60, 0x0b, 0x9b, 0x01, 0x76, 0x26,
57. 0xf7, 0xc1, 0xf7, 0xe1, 0xd1, 0x46, 0xf7, 0x9c, 0x21, 0xfd, 0x66, 0xb7, 0x14, 0x1d, 0x89, 0xb5,
58. 0xd3, 0xa1, 0x4e, 0x57, 0x97, 0xe7, 0xe4, 0x63, 0x96, 0xe2, 0x6f, 0x10, 0x6a, 0xb7, 0x8e, 0x83,
59. 0x64, 0x22, 0x10, 0x02, 0x27, 0x87, 0x6d, 0xb6, 0x11, 0x51, 0xe9, 0xe6, 0x68, 0x1a, 0xc8, 0xd3,
60. 0x6b, 0x23, 0x33, 0x68, 0x66, 0xab, 0x4d, 0xf9, 0x92, 0x11, 0x67, 0x9d, 0x24, 0xee, 0x18, 0xa8,
61. 0x3c, 0x5a, 0xfe, 0x79, 0x76, 0x99, 0xeb, 0x9f, 0x19, 0x9d, 0x74, 0xee, 0x13, 0xd9, 0xb1, 0x7b,
62. 0x4e, 0xcf, 0x30, 0x05, 0xdb, 0x5a, 0x3e, 0x00, 0x7e, 0x0a, 0xed, 0x6f, 0xaf, 0x0d, 0x1b, 0xf3,
63. 0x61, 0x24, 0x06, 0xe7, 0xf2, 0x57, 0x72, 0xf8, 0x61, 0x4d, 0x5f, 0x00, 0x78, 0x1f, 0x4d, 0xc7,
64. 0x28, 0x5e, 0xc4, 0x9b, 0xed, 0xac, 0x4f, 0x16, 0xaf, 0x81, 0x85, 0x33, 0x16, 0xbd, 0x6a, 0xb9,
65. 0xb2, 0x8e, 0x25, 0xbc, 0xaf, 0xfd, 0xea, 0xb7, 0x20, 0x32, 0x15, 0x62, 0x77, 0x52, 0xa1, 0xf2,
66. 0xd0, 0x9d, 0x12, 0x4c, 0x85, 0x71, 0x08, 0x03, 0xa7, 0x94, 0x34, 0xb4, 0x96, 0x30, 0x82, 0x05,
67. 0x41, 0x06, 0x09, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x07, 0x01, 0xa0, 0x82, 0x05, 0x32,
68. 0x04, 0x82, 0x05, 0x2e, 0x30, 0x82, 0x05, 0x2a, 0x30, 0x82, 0x05, 0x26, 0x06, 0x0b, 0x2a, 0x86,
69. 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x0c, 0x0a, 0x01, 0x02, 0xa0, 0x82, 0x04, 0xee, 0x30, 0x82, 0x04,
70. 0xea, 0x30, 0x1c, 0x06, 0x0a, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x0c, 0x01, 0x03, 0x30,
71. 0x0e, 0x04, 0x08, 0x30, 0xee, 0xbd, 0x7c, 0xcb, 0xb5, 0xa5, 0x1b, 0x02, 0x02, 0x08, 0x00, 0x04,
72. 0x82, 0x04, 0xc8, 0x1e, 0xd0, 0x7f, 0x7e, 0x86, 0x1c, 0x6f, 0x0e, 0xac, 0x6c, 0xe3, 0x35, 0xcb,
73. 0xff, 0xe4, 0x84, 0x88, 0x97, 0x45, 0xf3, 0x48, 0xa9, 0x98, 0xeb, 0x74, 0x91, 0x53, 0x07, 0x7a,
74. 0xe4, 0x78, 0x89, 0x13, 0xe7, 0xce, 0xa3, 0xc5, 0xab, 0x2c, 0x16, 0xe5, 0x02, 0x64, 0xc6, 0xb5,
75. 0x11, 0x36, 0x69, 0x0b, 0x5f, 0x7e, 0x95, 0x27, 0x59, 0x9a, 0xac, 0x98, 0x12, 0x76, 0x39, 0x31,
76. 0xaa, 0x4f, 0x22, 0x55, 0x21, 0x71, 0x20, 0xeb, 0x4e, 0x5e, 0x2d, 0xd8, 0xab, 0xd9, 0x64, 0x38,
77. 0x13, 0x9a, 0x14, 0x48, 0x7f, 0x48, 0x05, 0xec, 0x49, 0x55, 0x80, 0x49, 0xaf, 0x4e, 0x29, 0xdf,
78. 0x4a, 0xfb, 0xa1, 0x20, 0x2f, 0x98, 0x35, 0xf7, 0x8f, 0xb9, 0x41, 0x8b, 0x00, 0x14, 0x23, 0x9a,
79. 0x43, 0xfe, 0x55, 0xfc, 0xe5, 0x57, 0x19, 0xa9, 0x74, 0x44, 0x1f, 0xdd, 0xc3, 0xc8, 0x9f, 0xfa,
80. 0x9f, 0x67, 0x93, 0xed, 0x79, 0x11, 0xe1, 0x4e, 0xed, 0xd6, 0x20, 0x82, 0xc8, 0x85, 0xdf, 0x4e,
81. 0xa0, 0xcd, 0xd8, 0x36, 0x37, 0x4f, 0x67, 0x9d, 0x84, 0x44, 0x14, 0xce, 0xc0, 0xc9, 0xa6, 0xbd,
82. 0x73, 0x06, 0x27, 0xb7, 0x16, 0x97, 0x8c, 0x61, 0xd9, 0x63, 0xb2, 0x56, 0x8d, 0x28, 0x9e, 0x2e,
83. 0xcf, 0xa3, 0xfe, 0x8d, 0xaa, 0xef, 0x69, 0x32, 0x7b, 0x32, 0xbe, 0xd5, 0x62, 0x2c, 0x2e, 0x7f,
84. 0x72, 0xdb, 0x3c, 0x4b, 0xe4, 0x76, 0xa3, 0xa9, 0xa1, 0x67, 0x84, 0x86, 0xea, 0x14, 0x15, 0x6c,
85. 0x74, 0xd2, 0xac, 0x0e, 0xe2, 0x54, 0x54, 0xd4, 0x31, 0xa3, 0x88, 0x66, 0x89, 0x31, 0x7b, 0xf7,
86. 0x3c, 0x92, 0xce, 0x3e, 0x86, 0xfb, 0x57, 0xc8, 0x65, 0xae, 0x85, 0x6d, 0x48, 0xf6, 0xe6, 0x37,
87. 0xeb, 0x77, 0xcf, 0x06, 0xd6, 0x9e, 0x54, 0xb4, 0xd8, 0x9a, 0x5f, 0xdd, 0xc5, 0xa5, 0x05, 0xa0,
88. 0x4b, 0xd1, 0x54, 0xab, 0x4f, 0xd0, 0x3e, 0x6b, 0x8f, 0x03, 0x66, 0xd4, 0xe2, 0x90, 0xea, 0x2d,
89. 0x9b, 0x6a, 0x2b, 0xc4, 0x7b, 0x9d, 0xf1, 0xb5, 0x22, 0xdf, 0x86, 0xc2, 0xfd, 0x13, 0x0a, 0x69,
90. 0x29, 0x59, 0xe9, 0x45, 0xcd, 0xdf, 0xcd, 0xa5, 0x71, 0x7e, 0x70, 0xc3, 0x60, 0x9e, 0x47, 0x5d,
91. 0xd4, 0x6c, 0xcc, 0x15, 0x51, 0x23, 0x5b, 0x4e, 0xee, 0x72, 0x80, 0x49, 0xd6, 0xac, 0x89, 0x16,
92. 0x65, 0xf4, 0x95, 0x57, 0x19, 0x13, 0xab, 0x9c, 0x08, 0xe8, 0xdf, 0x0a, 0xe2, 0x39, 0xfc, 0xff,
93. 0x42, 0x02, 0xac, 0xaf, 0xf1, 0xb6, 0x56, 0xef, 0x75, 0x60, 0x2f, 0xc2, 0x5d, 0xef, 0xf5, 0x79,
94. 0xb5, 0x46, 0xa0, 0xb5, 0x03, 0x67, 0xef, 0x78, 0x3d, 0x49, 0xd0, 0xc5, 0x0e, 0xff, 0x42, 0x72,
95. 0x02, 0x86, 0x99, 0x93, 0xaa, 0xa3, 0x9e, 0x2c, 0xc7, 0xec, 0xa2, 0xdf, 0x25, 0x4e, 0x28, 0x81,
96. 0x82, 0x3e, 0x29, 0xd3, 0x37, 0xfd, 0x32, 0xf4, 0x85, 0x46, 0x42, 0xb9, 0x94, 0x44, 0x8a, 0xbf,
97. 0xd9, 0x14, 0xcb, 0xb6, 0xd3, 0xc5, 0xe7, 0x6b, 0x28, 0x70, 0xc3, 0x9c, 0xc2, 0x93, 0x9d, 0x2f,
98. 0xab, 0xd6, 0xb2, 0x19, 0x28, 0x9a, 0xda, 0x0d, 0x90, 0x5b, 0xba, 0x64, 0x6f, 0xcc, 0x11, 0xef,
99. 0x6c, 0x88, 0x18, 0x4f, 0x86, 0x6e, 0xed, 0xcf, 0xde, 0x0d, 0xec, 0xe2, 0x12, 0xc3, 0x89, 0x0a,
100. 0x3f, 0xbb, 0x3d, 0x8c, 0x8f, 0xa9, 0x40, 0xe6, 0xf8, 0xd1, 0x1a, 0x9a, 0x7e, 0x8a, 0xd7, 0x7b,
101. 0x56, 0xf4, 0x5d, 0x80, 0x64, 0xd5, 0x88, 0x86, 0x85, 0x18, 0x30, 0x5d, 0x64, 0x04, 0xb3, 0xc2,
102. 0xc7, 0x80, 0xda, 0x3e, 0xc4, 0xd6, 0xf6, 0xc4, 0x95, 0x56, 0xd5, 0xad, 0x82, 0x86, 0xcc, 0x1a,
103. 0x05, 0x69, 0x06, 0x08, 0x5b, 0x19, 0xea, 0x10, 0xc5, 0xcd, 0x67, 0x93, 0xab, 0x0f, 0xe3, 0xba,
104. 0xb0, 0x0d, 0xac, 0x99, 0x0d, 0x35, 0x6f, 0xe5, 0x41, 0xb2, 0x7c, 0x87, 0x91, 0x6c, 0xe2, 0x75,
105. 0x9b, 0x64, 0x62, 0x06, 0x2a, 0x8b, 0xd9, 0x4d, 0x23, 0xcd, 0x2b, 0xef, 0xf5, 0x61, 0x82, 0x8e,
106. 0x3f, 0xf6, 0x2b, 0xe1, 0x6f, 0xcf, 0xbd, 0xaa, 0x07, 0x97, 0x49, 0x4e, 0x02, 0x9d, 0xa5, 0x9e,
107. 0xc5, 0xd7, 0x8b, 0xd3, 0xe1, 0xd9, 0x35, 0x96, 0x9d, 0x1f, 0xa2, 0xf6, 0x91, 0xee, 0xd1, 0x3b,
108. 0xa8, 0xfe, 0x4d, 0xeb, 0xf9, 0xfc, 0xe4, 0xab, 0x60, 0xb7, 0x86, 0x9d, 0x2a, 0x35, 0xb0, 0x00,
109. 0xd4, 0x3c, 0x2a, 0x7e, 0x6d, 0x65, 0x5f, 0xf3, 0x7c, 0x23, 0x57, 0x52, 0x2a, 0x8c, 0x5b, 0x36,
110. 0x74, 0xb7, 0x61, 0x49, 0xf0, 0xdf, 0xcf, 0x8a, 0x28, 0xc5, 0x8d, 0xbc, 0x20, 0xcc, 0xac, 0x86,
111. 0x20, 0xd8, 0x2d, 0x86, 0x99, 0xf5, 0xf0, 0xdb, 0xed, 0x8d, 0xf9, 0xd7, 0x4e, 0xa8, 0xde, 0x84,
112. 0x35, 0x50, 0xc1, 0x7c, 0xbd, 0xdf, 0xc2, 0x24, 0x1a, 0x49, 0x24, 0x9a, 0x37, 0x93, 0xca, 0x2d,
113. 0x73, 0x47, 0x8f, 0x83, 0xed, 0x4d, 0xca, 0xf8, 0xf0, 0xd3, 0x9b, 0xe0, 0x4b, 0x3b, 0xf1, 0x86,
114. 0xeb, 0x78, 0x7b, 0x42, 0xa1, 0xb9, 0x36, 0x15, 0xde, 0x63, 0xab, 0x8b, 0x8b, 0x5d, 0xa2, 0x92,
115. 0x10, 0x95, 0xdf, 0xda, 0xd7, 0xba, 0xa0, 0x26, 0xb9, 0xdc, 0x83, 0xeb, 0xdc, 0xd2, 0x1f, 0xf1,
116. 0xb1, 0x8d, 0x21, 0x51, 0x71, 0x59, 0x0e, 0xe8, 0x7e, 0xf1, 0x53, 0x08, 0x98, 0x79, 0x05, 0x3b,
117. 0x22, 0xf1, 0xda, 0x07, 0x0d, 0xf7, 0x89, 0x5e, 0xc4, 0x62, 0x8c, 0xf9, 0x19, 0xc8, 0xbc, 0xa4,
118. 0x0c, 0x6f, 0x41, 0x34, 0x56, 0x22, 0x6b, 0xe6, 0xee, 0x7c, 0x4a, 0xd9, 0x26, 0x8c, 0x56, 0x12,
119. 0xf3, 0x03, 0x12, 0x1c, 0x5b, 0x8d, 0x64, 0x5c, 0x1c, 0xb6, 0x0f, 0x93, 0xaf, 0xb1, 0x67, 0x6f,
120. 0x13, 0xdd, 0xe3, 0xcf, 0x0e, 0xe6, 0x06, 0xf3, 0xb2, 0xbc, 0x99, 0xf5, 0xb0, 0xd7, 0xe9, 0x7e,
121. 0xb0, 0x6a, 0xb9, 0xb5, 0xda, 0xcf, 0x88, 0xf1, 0xc5, 0x58, 0x54, 0x05, 0x5c, 0x9d, 0x79, 0xc2,
122. 0xcd, 0xbb, 0xc6, 0xf2, 0x69, 0xa9, 0xe3, 0x4e, 0x05, 0x0d, 0x02, 0xb6, 0x4d, 0x8e, 0x7d, 0x60,
123. 0x8e, 0xda, 0x4d, 0x28, 0xd2, 0xec, 0x8a, 0x11, 0xe3, 0xe7, 0x17, 0x20, 0x07, 0x7b, 0xfc, 0x9b,
124. 0x4e, 0xf7, 0x79, 0xf5, 0x0a, 0x6e, 0xd1, 0x1e, 0x7b, 0x83, 0x66, 0x5e, 0x1b, 0x9d, 0x36, 0x32,
125. 0x89, 0xf6, 0x72, 0xa5, 0x58, 0x54, 0x42, 0xba, 0x90, 0xf3, 0xbb, 0x05, 0x46, 0xa4, 0x91, 0x1c,
126. 0xdb, 0xab, 0xf3, 0x68, 0x56, 0x7a, 0xd3, 0xff, 0x3f, 0x9f, 0xc5, 0x4a, 0x47, 0xbd, 0x89, 0x46,
127. 0xf6, 0x94, 0x3a, 0x94, 0xd4, 0x30, 0xd3, 0xae, 0x0d, 0x99, 0x95, 0xf7, 0x75, 0xfe, 0x14, 0x10,
128. 0x9e, 0xed, 0x21, 0x0f, 0x0d, 0x54, 0x7d, 0x54, 0xc5, 0x80, 0x21, 0x4d, 0xf2, 0xaf, 0x67, 0xaf,
129. 0x8a, 0x76, 0x9e, 0x34, 0x32, 0x74, 0x89, 0x2a, 0x32, 0xf9, 0x48, 0x20, 0x90, 0xe6, 0x4a, 0xa3,
130. 0x7f, 0xf2, 0x2a, 0x51, 0x22, 0x93, 0xe5, 0xdd, 0x59, 0xb3, 0x83, 0xa8, 0x47, 0xf5, 0x6b, 0x38,
131. 0x24, 0xc2, 0xac, 0x2d, 0x03, 0xda, 0xb1, 0x17, 0x19, 0xe0, 0x38, 0x2c, 0xb3, 0xa6, 0x4c, 0x8e,
132. 0xae, 0x63, 0xa7, 0xae, 0x96, 0xb1, 0x07, 0x8c, 0x8f, 0x6a, 0x08, 0x32, 0x15, 0x1f, 0x33, 0x97,
133. 0x21, 0x3b, 0x51, 0x70, 0xc5, 0x1f, 0xa6, 0xa3, 0x8a, 0xd0, 0x8f, 0x0b, 0xda, 0x64, 0xab, 0xbe,
134. 0xee, 0x4b, 0x14, 0xfd, 0x32, 0x87, 0x9e, 0xa7, 0x19, 0x75, 0xc9, 0xaa, 0xd3, 0xed, 0xa7, 0xa0,
135. 0x01, 0xe7, 0xa0, 0xe5, 0x28, 0xdd, 0x3b, 0x7c, 0x49, 0xe4, 0x24, 0x7d, 0x92, 0x86, 0x25, 0x03,
136. 0xb3, 0x66, 0x04, 0xf3, 0xa1, 0x40, 0x11, 0x35, 0x3a, 0x1d, 0xbf, 0x1c, 0x02, 0x83, 0x3d, 0x37,
137. 0x51, 0x88, 0xa3, 0x2b, 0x10, 0x8c, 0x8e, 0x10, 0xdd, 0xdc, 0xef, 0xa4, 0xe9, 0x14, 0x77, 0xb6,
138. 0x8e, 0x75, 0xb6, 0x8e, 0xea, 0xaa, 0x57, 0x16, 0x1f, 0xb0, 0x0c, 0xbc, 0x44, 0xed, 0x92, 0x94,
139. 0x9a, 0xb4, 0xf3, 0x31, 0x64, 0x02, 0x5c, 0xa1, 0x51, 0x63, 0x39, 0x42, 0x74, 0x7a, 0x1d, 0xf2,
140. 0xf5, 0x92, 0x50, 0xf1, 0x5a, 0x8a, 0xde, 0xb3, 0x4e, 0xf1, 0x6e, 0x67, 0xd9, 0x5b, 0x00, 0xa7,
141. 0xd1, 0x90, 0x58, 0x36, 0xc4, 0x15, 0x80, 0xbb, 0xa5, 0xbb, 0x98, 0xc0, 0x8a, 0x9b, 0x17, 0x35,
142. 0x36, 0x3b, 0x62, 0x0f, 0x29, 0xcd, 0xe9, 0x04, 0x0e, 0x9d, 0xca, 0x43, 0x04, 0xdf, 0x17, 0x49,
143. 0xbf, 0xb6, 0x7a, 0x7a, 0x3c, 0xdb, 0x0d, 0x6d, 0xd5, 0x89, 0xb9, 0x69, 0x94, 0xd8, 0xb2, 0xd6,
144. 0x38, 0x8a, 0xcc, 0x78, 0x44, 0x40, 0x63, 0x9f, 0x1e, 0x0e, 0x40, 0x33, 0x51, 0xd3, 0x65, 0xf8,
145. 0xf1, 0x42, 0x06, 0x75, 0x84, 0xe7, 0xb1, 0xe9, 0xd6, 0xa4, 0x5e, 0x7f, 0xb0, 0x48, 0x6f, 0x80,
146. 0x92, 0xf8, 0xfc, 0x2a, 0xdb, 0x18, 0x97, 0xe5, 0xe7, 0xc7, 0x46, 0xb6, 0x59, 0x8c, 0x3a, 0x09,
147. 0x91, 0xc1, 0x49, 0x55, 0xf9, 0xf3, 0x87, 0x19, 0xdc, 0x72, 0x56, 0xd3, 0x20, 0x5e, 0xc5, 0x3d,
148. 0xfb, 0x19, 0xea, 0x6a, 0xdf, 0x09, 0xb2, 0x8f, 0xb6, 0xdd, 0x26, 0x31, 0x25, 0x30, 0x23, 0x06,
149. 0x09, 0x2a, 0x86, 0x48, 0x86, 0xf7, 0x0d, 0x01, 0x09, 0x15, 0x31, 0x16, 0x04, 0x14, 0x3b, 0xd2,
150. 0xb3, 0x51, 0x4c, 0x57, 0xd0, 0xca, 0x34, 0xa4, 0xf0, 0x06, 0xdd, 0xe9, 0x76, 0x08, 0xdb, 0x7b,
151. 0x3a, 0xb0, 0x30, 0x31, 0x30, 0x21, 0x30, 0x09, 0x06, 0x05, 0x2b, 0x0e, 0x03, 0x02, 0x1a, 0x05,
152. 0x00, 0x04, 0x14, 0x8e, 0x7f, 0x87, 0x67, 0x78, 0x64, 0x93, 0x36, 0x35, 0xe5, 0x93, 0x9d, 0xac,
153. 0x61, 0x09, 0x4f, 0xdc, 0x95, 0xd7, 0x4f, 0x04, 0x08, 0x23, 0xc2, 0xc0, 0xc6, 0x8d, 0x5f, 0x70,
154. 0x7e, 0x02, 0x02, 0x08, 0x00]);

156. let conf: cert.Pkcs12ParsingConfig = {
157. password: "123456",
158. needsCert: false,
159. needsPrivateKey: true,
160. privateKeyFormat: cert.EncodingBaseFormat.DER,
161. needsOtherCerts: false,
162. };
163. let p12: cert.Pkcs12Data = cert.parsePkcs12(p12_cert, conf);
164. console.info("parsePKCS12 succeed.");
165. if (p12.privateKey) {
166. console.info("privateKey:" + p12.privateKey.toString())
167. }
168. } catch (error) {
169. console.error(`parsePKCS12 failed: errCode: ${error.code}, message: ${error.message}`);
170. }
171. }
```

## cert.createTrustAnchorsWithKeyStore12+

支持设备PhonePC/2in1TabletTVWearable

createTrustAnchorsWithKeyStore(keystore: Uint8Array, pwd: string): Promise<Array<[X509TrustAnchor](js-apis-cert.md#x509trustanchor11)>>

表示从P12文件中读取ca证书来构造[TrustAnchor](js-apis-cert.md#x509trustanchor11)对象数组，并用Promise方式返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keystore | Uint8Array | 是 | P12文件，DER格式。 |
| pwd | string | 是 | P12文件的密码。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[X509TrustAnchor](js-apis-cert.md#x509trustanchor11)>> | 表示X509TrustAnchor对象数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. try {
5. cert.createTrustAnchorsWithKeyStore(
6. new Uint8Array([0x30, 0x82, 0x07, 0x5C, 0x02, 0x01, 0x03, 0x30, 0x82, 0x07, 0x12, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x07, 0x01, 0xA0, 0x82, 0x07, 0x03, 0x04, 0x82, 0x06, 0xFF, 0x30, 0x82, 0x06, 0xFB, 0x30, 0x82, 0x05, 0xB2, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x07, 0x06, 0xA0, 0x82, 0x05, 0xA3, 0x30, 0x82, 0x05, 0x9F, 0x02, 0x01, 0x00, 0x30, 0x82, 0x05, 0x98, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x07, 0x01, 0x30, 0x57, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x05, 0x0D, 0x30, 0x4A, 0x30, 0x29, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x05, 0x0C, 0x30, 0x1C, 0x04, 0x08, 0xA9, 0x1C, 0x1B, 0x19, 0x36, 0xDE, 0xD4, 0x20, 0x02, 0x02, 0x08, 0x00, 0x30, 0x0C, 0x06, 0x08, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x02, 0x09, 0x05, 0x00, 0x30, 0x1D, 0x06, 0x09, 0x60, 0x86, 0x48, 0x01, 0x65, 0x03, 0x04, 0x01, 0x2A, 0x04, 0x10, 0x7D, 0xE5, 0x23, 0x96, 0x18, 0x8B, 0xF4, 0xBC, 0x9F, 0x4E, 0xE8, 0xE9, 0xAA, 0x52, 0x18, 0x39, 0x80, 0x82, 0x05, 0x30, 0x02, 0x2D, 0x59, 0xA9, 0x96, 0x5A, 0xFE, 0x20, 0x18, 0xB2, 0x25, 0xEA, 0xFC, 0x86, 0x0F, 0xA8, 0x3C, 0x2B, 0x26, 0x2F, 0x44, 0x6E, 0xF3, 0x15, 0xB7, 0x94, 0xE4, 0x43, 0xEE, 0xE6, 0xC3, 0xBB, 0x3C, 0x9E, 0x60, 0x08, 0xF8, 0x15, 0x61, 0x44, 0xD0, 0xEA, 0xD5, 0x6D, 0x1A, 0x3B, 0x9F, 0x4E, 0x2A, 0x1E, 0xBB, 0xB9, 0x4E, 0x15, 0x43, 0xB8, 0x68, 0xDB, 0x1A, 0x4E, 0x41, 0xBA, 0x29, 0x8E, 0x75, 0xEB, 0x12, 0xC1, 0xF0, 0x4B, 0x0D, 0x13, 0xB2, 0xC2, 0x48, 0x6F, 0xC4, 0xC4, 0x82, 0xF2, 0x26, 0xD4, 0x3D, 0x1F, 0x42, 0x7D, 0x67, 0xB0, 0x37, 0x55, 0x9E, 0xD9, 0x46, 0x99, 0x98, 0xB4, 0xE7, 0x4B, 0x07, 0x08, 0x3F, 0xD3, 0x96, 0x9A, 0xC5, 0xDA, 0x37, 0x74, 0x08, 0x5D, 0x3B, 0x06, 0x8A, 0x16, 0x6D, 0x81, 0x63, 0x01, 0x83, 0x94, 0xDA, 0x1B, 0x0E, 0x04, 0xCE, 0x18, 0xF0, 0x51, 0x22, 0xD8, 0x2D, 0xF1, 0x69, 0x0C, 0xCB, 0xC9, 0x51, 0x17, 0x07, 0x1F, 0x2B, 0xCF, 0x74, 0x26, 0xD7, 0x73, 0xB3, 0x2D, 0xF2, 0x82, 0xF0, 0x38, 0x5B, 0x8A, 0x8F, 0xCD, 0x84, 0x69, 0x40, 0x59, 0xCE, 0xB3, 0x39, 0xFE, 0xF6, 0xB7, 0x24, 0x89, 0x34, 0xFF, 0xF4, 0x40, 0x50, 0x06, 0x4D, 0xC6, 0x13, 0x82, 0xAF, 0x7F, 0x84, 0xB1, 0x67, 0x3C, 0x89, 0xBB, 0x5D, 0x32, 0xC3, 0xA6, 0xF1, 0x7D, 0xF5, 0x72, 0x68, 0x75, 0xCE, 0x69, 0xAB, 0x6C, 0x32, 0xDA, 0x16, 0x3B, 0xC4, 0xCA, 0x47, 0x45, 0xE9, 0x59, 0x1E, 0xB1, 0x70, 0xDA, 0x8A, 0x00, 0x69, 0x80, 0x40, 0xCA, 0x60, 0xE6, 0x07, 0x16, 0xF0, 0xA2, 0xF9, 0x12, 0x7D, 0x09, 0x43, 0x66, 0x46, 0x78, 0x35, 0xA6, 0x94, 0x35, 0x60, 0x82, 0xFC, 0xB8, 0x5E, 0x39, 0xE7, 0xA1, 0x22, 0xAD, 0xCC, 0x6F, 0x5E, 0xCE, 0x01, 0x6B, 0xA1, 0xDD, 0xE5, 0xDD, 0x79, 0x9B, 0xA1, 0x28, 0xC4, 0x03, 0x84, 0x8D, 0x6C, 0x07, 0xD4, 0xFE, 0x57, 0xFB, 0x89, 0x3F, 0x43, 0x44, 0x69, 0xF1, 0x9E, 0x53, 0x6C, 0x11, 0x11, 0x96, 0x79, 0xE4, 0xB8, 0x3B, 0x49, 0x2E, 0xF6, 0x3B, 0xC5, 0x6C, 0x76, 0x21, 0x22, 0x15, 0x85, 0x77, 0x8A, 0xDD, 0xD2, 0x43, 0x85, 0x73, 0x39, 0x77, 0x9F, 0xFA, 0x8F, 0xCF, 0xCB, 0xEA, 0x62, 0xBD, 0x5C, 0x66, 0x45, 0xCD, 0xB0, 0xCA, 0x42, 0xCC, 0xB9, 0xCF, 0xE3, 0x84, 0x63, 0x9F, 0x63, 0xCE, 0x49, 0xE9, 0x74, 0x26, 0xCC, 0x26, 0x78, 0xCE, 0x9F, 0x4E, 0x38, 0xA2, 0x9C, 0xEB, 0x75, 0xC5, 0x33, 0x6B, 0x00, 0x83, 0x85, 0xA3, 0x0F, 0xE7, 0xE1, 0x11, 0xA6, 0x48, 0xDC, 0xEF, 0x0C, 0x05, 0xB3, 0xDE, 0x94, 0xB9, 0x69, 0xCB, 0x27, 0x09, 0xAB, 0x27, 0xD8, 0x06, 0xED, 0x25, 0xBC, 0xA6, 0x2E, 0xB7, 0xF9, 0x2E, 0xAD, 0x84, 0x1D, 0xDD, 0x73, 0xD8, 0xC0, 0x46, 0x8A, 0xFE, 0x9A, 0xDF, 0x07, 0xE1, 0x33, 0xE2, 0x1C, 0x37, 0x6A, 0x8E, 0xA2, 0x91, 0x0B, 0xD7, 0x76, 0xEF, 0x3C, 0x87, 0x4A, 0x53, 0x84, 0xFA, 0xFA, 0xC5, 0x71, 0x76, 0xC0, 0x75, 0x70, 0x67, 0x67, 0x71, 0x9D, 0x8B, 0x81, 0x6F, 0x68, 0xC5, 0xB1, 0xFC, 0xA3, 0x59, 0xB5, 0xD0, 0x03, 0x56, 0xE7, 0x89, 0x03, 0xD7, 0x99, 0xDE, 0x66, 0x33, 0xFA, 0x53, 0x50, 0x5F, 0xB4, 0x9D, 0xB3, 0x90, 0x8F, 0x57, 0x20, 0xF0, 0x8B, 0xDB, 0x73, 0xCA, 0xA4, 0x71, 0x61, 0x67, 0x6A, 0x6D, 0xA5, 0xCA, 0x88, 0xD4, 0xCC, 0x82, 0x34, 0xC9, 0x3E, 0x10, 0x10, 0x57, 0xD1, 0x08, 0x96, 0x80, 0x09, 0xA8, 0xBB, 0x6F, 0x53, 0x8F, 0xFD, 0x87, 0xCF, 0x73, 0xFC, 0xE1, 0x3A, 0x92, 0x2E, 0x78, 0x66, 0xFB, 0x86, 0x5D, 0x62, 0xE0, 0xC4, 0x58, 0x55, 0x3F, 0xA4, 0xEA, 0xA1, 0xBE, 0x5B, 0x5E, 0x8E, 0x46, 0x50, 0x5E, 0x7C, 0x01, 0xD6, 0x63, 0xAA, 0x6F, 0xD5, 0xFD, 0xAF, 0xC5, 0x1D, 0xB3, 0x90, 0x9C, 0xD8, 0x5F, 0x8D, 0xF2, 0x81, 0xEB, 0xBF, 0xA1, 0xDE, 0xB7, 0x9D, 0xCD, 0x24, 0x82, 0x06, 0x0B, 0x63, 0xE6, 0xBF, 0x57, 0x51, 0xF0, 0xB6, 0xE9, 0x7F, 0xAA, 0x7B, 0x10, 0xBD, 0xCD, 0x85, 0x41, 0xE0, 0xD7, 0xF1, 0x53, 0xB7, 0xF8, 0x46, 0x91, 0x9E, 0x8D, 0x4B, 0xCB, 0x28, 0x35, 0x40, 0x37, 0x1E, 0x83, 0x64, 0x6A, 0x70, 0x01, 0x9D, 0xBF, 0xF1, 0x0E, 0xB6, 0x2E, 0x7A, 0xB7, 0x8F, 0x0F, 0x8C, 0x69, 0xD6, 0xF2, 0xD1, 0xF6, 0x1E, 0xCD, 0x08, 0xA8, 0xD4, 0x1B, 0xCB, 0x38, 0xEA, 0x26, 0x37, 0x5C, 0x60, 0x3A, 0x38, 0x5B, 0x12, 0x1D, 0x00, 0x7B, 0xEC, 0xCE, 0xFB, 0x89, 0x23, 0x8A, 0x11, 0xE1, 0x1B, 0xDE, 0x54, 0x91, 0x6A, 0x26, 0x22, 0xD0, 0x1C, 0x2E, 0xBA, 0xD0, 0x92, 0x87, 0xDA, 0xF0, 0x93, 0xBB, 0x3A, 0x2C, 0x52, 0xFB, 0xB2, 0xA9, 0xA8, 0x92, 0x19, 0xE3, 0x19, 0xDC, 0xB0, 0x0E, 0xC5, 0xE7, 0x9D, 0xFB, 0xF9, 0xA3, 0x23, 0x32, 0xD0, 0x4E, 0x2C, 0x05, 0x2D, 0x76, 0xDB, 0x93, 0x53, 0x5B, 0x0E, 0x2A, 0xA3, 0xDD, 0x5F, 0xD3, 0x1A, 0x3B, 0x1E, 0x1F, 0x26, 0x88, 0x43, 0xAD, 0x10, 0x1F, 0xA9, 0xC4, 0xF9, 0x1F, 0xCD, 0xA5, 0xD2, 0xDC, 0x24, 0x95, 0x1D, 0xE7, 0x57, 0xE1, 0x02, 0x0A, 0x20, 0xEA, 0x6A, 0x78, 0x4E, 0x96, 0xE2, 0xE5, 0x6D, 0x6F, 0xFD, 0x81, 0x7B, 0x61, 0x85, 0xA3, 0x3D, 0xC5, 0x7B, 0xEF, 0xAE, 0x58, 0xA2, 0xDB, 0x91, 0x73, 0xDB, 0x47, 0x8E, 0xD1, 0x7D, 0xD7, 0x8F, 0x56, 0x06, 0x28, 0x8C, 0x78, 0x73, 0x02, 0x65, 0xB0, 0x16, 0x4B, 0xE6, 0xA3, 0xD7, 0x06, 0x7C, 0xEA, 0x7D, 0xE2, 0xAE, 0xBB, 0xE5, 0xD2, 0xEB, 0xF0, 0x91, 0x71, 0x7C, 0xBC, 0xA6, 0x1A, 0xE8, 0x9F, 0xD3, 0xA9, 0x3C, 0x5D, 0x60, 0xCF, 0x59, 0x26, 0x46, 0x45, 0xF2, 0x7F, 0x85, 0x6B, 0xE7, 0xC2, 0x58, 0x52, 0x90, 0x12, 0x07, 0xBA, 0xE6, 0xB8, 0xE5, 0xD7, 0x24, 0x93, 0xD5, 0x6E, 0xB1, 0x74, 0x6C, 0xAA, 0xA0, 0x60, 0xBF, 0xF3, 0x32, 0x41, 0x0B, 0xA2, 0x01, 0x84, 0x0D, 0x83, 0xE4, 0x43, 0xD1, 0xBA, 0xC1, 0x92, 0x84, 0x26, 0xF8, 0xF2, 0x77, 0x20, 0x1B, 0xF2, 0x8F, 0x00, 0x69, 0x18, 0x2F, 0x6C, 0xA8, 0x58, 0xB5, 0x5D, 0xFA, 0x27, 0xD2, 0x38, 0xD2, 0x49, 0x6E, 0xDF, 0x55, 0x79, 0xAF, 0x1C, 0x44, 0xDA, 0x5A, 0xD7, 0x44, 0x53, 0x50, 0x8B, 0x77, 0x70, 0x4D, 0x91, 0xEC, 0x07, 0xA5, 0x64, 0x21, 0x3C, 0x31, 0x09, 0x68, 0x65, 0xB4, 0xFA, 0xBE, 0x23, 0xF9, 0xDF, 0x77, 0x46, 0xA2, 0x9A, 0x5D, 0xE3, 0xBE, 0x1E, 0xE3, 0x84, 0xEF, 0xAE, 0x7D, 0xF8, 0x1C, 0x54, 0xE8, 0x4E, 0xAE, 0xB5, 0xBB, 0xD6, 0xC3, 0x8D, 0x56, 0x79, 0xE8, 0x7C, 0x43, 0xDC, 0xF3, 0xB3, 0x7A, 0x30, 0x22, 0x09, 0xBC, 0x10, 0xD6, 0x84, 0xC4, 0x0F, 0x4C, 0x0B, 0xA2, 0xD1, 0xCB, 0xCD, 0x1F, 0x50, 0x3D, 0xF7, 0x23, 0x45, 0x55, 0x18, 0x21, 0x3D, 0x64, 0x05, 0x2E, 0x52, 0x3A, 0x73, 0xFD, 0xF2, 0xA9, 0xCA, 0x3F, 0xF6, 0x7F, 0x87, 0xE8, 0x56, 0x9B, 0x68, 0x6B, 0x20, 0xB0, 0x1D, 0x83, 0x04, 0x2F, 0x59, 0xFD, 0x84, 0x57, 0x7D, 0x82, 0x97, 0x96, 0xE8, 0xFB, 0xDF, 0x71, 0x8C, 0x26, 0x47, 0x85, 0xA5, 0xBE, 0xFB, 0xF5, 0x05, 0x4C, 0xD3, 0x3D, 0x73, 0xF4, 0xA5, 0xF1, 0xA3, 0x99, 0x98, 0x1B, 0x84, 0x8B, 0xB3, 0x53, 0xCE, 0x4D, 0xEA, 0x5A, 0x48, 0xD2, 0xB9, 0x7E, 0xB6, 0xEB, 0x9B, 0x94, 0x6F, 0xDD, 0x44, 0x80, 0x89, 0xD2, 0x78, 0x6D, 0xB9, 0xDA, 0x8B, 0x83, 0x49, 0xE0, 0x4D, 0x49, 0xDF, 0x6B, 0xFF, 0xF7, 0x04, 0x00, 0x32, 0xAA, 0x1D, 0x4F, 0x8D, 0x4B, 0xDE, 0xB8, 0x0D, 0xC6, 0x54, 0x1C, 0xB2, 0xCD, 0x60, 0x29, 0x72, 0x0A, 0x7E, 0xE7, 0xEB, 0x7A, 0xF6, 0x5B, 0x04, 0x3F, 0x5B, 0x93, 0x12, 0x0D, 0xD5, 0xFF, 0x7A, 0x41, 0x44, 0x0B, 0x37, 0x12, 0x82, 0x3D, 0xDD, 0x1E, 0x59, 0xB9, 0xBE, 0x0F, 0x9E, 0xD6, 0xD0, 0x68, 0x69, 0x74, 0xF9, 0xB1, 0x21, 0xA3, 0x70, 0x4F, 0xDA, 0xF8, 0x9F, 0xB9, 0x49, 0x3F, 0xC6, 0xB2, 0x69, 0xC8, 0xD8, 0x60, 0xF1, 0x6A, 0x52, 0x07, 0xFA, 0x42, 0xFD, 0xA9, 0x06, 0xCF, 0x97, 0x4A, 0x0E, 0xC5, 0xFC, 0x63, 0x27, 0x54, 0xC8, 0xBE, 0x8B, 0x4F, 0xB6, 0x42, 0xBC, 0xA2, 0xCC, 0x70, 0x4A, 0x6B, 0x24, 0x5B, 0x68, 0x28, 0x47, 0xFA, 0x6B, 0x89, 0x28, 0x07, 0x5D, 0xE0, 0x2C, 0x4A, 0xD9, 0x22, 0xE3, 0xB3, 0x2F, 0xAA, 0xC2, 0xA0, 0x7C, 0x0F, 0x92, 0xC5, 0xDD, 0xB6, 0x23, 0x8F, 0x73, 0x73, 0x0F, 0xD7, 0x73, 0x71, 0x2F, 0x0A, 0x78, 0xE8, 0x5B, 0xDB, 0xC2, 0xE0, 0xDB, 0xC9, 0x3E, 0xC3, 0x72, 0x9C, 0x14, 0xD7, 0xD1, 0x28, 0xFD, 0xF4, 0xEE, 0xBC, 0x0E, 0x13, 0x37, 0xCA, 0x85, 0x9F, 0xB9, 0xA2, 0x0E, 0xF6, 0xE7, 0x49, 0xD1, 0xD0, 0x11, 0x76, 0x53, 0xA3, 0x73, 0x95, 0x2A, 0x23, 0xC8, 0x0E, 0x97, 0x83, 0x07, 0x64, 0xB2, 0x51, 0xB7, 0xC8, 0x51, 0x9F, 0xA4, 0x3E, 0x7B, 0xA4, 0x18, 0x6D, 0x99, 0xF0, 0x6E, 0xC3, 0x97, 0xAE, 0xF4, 0xB7, 0x66, 0x37, 0xFA, 0x65, 0xFC, 0x5E, 0xE2, 0x57, 0xFA, 0x8B, 0x4C, 0x86, 0x10, 0xB4, 0x5C, 0xA4, 0xD2, 0x60, 0x83, 0x69, 0x1E, 0xFF, 0x36, 0x9B, 0xF9, 0x84, 0xFB, 0xB8, 0x83, 0x64, 0xF1, 0x41, 0xA5, 0x25, 0x56, 0x21, 0xBA, 0x13, 0x98, 0x0C, 0x3B, 0x04, 0xAA, 0x6C, 0x9A, 0xD4, 0xE3, 0x13, 0x15, 0x54, 0x05, 0x4C, 0x5C, 0xE1, 0x7A, 0x31, 0x5E, 0x90, 0xCF, 0x48, 0x4E, 0x83, 0xD7, 0x7F, 0xED, 0x93, 0x22, 0xAB, 0x67, 0xE7, 0x76, 0x32, 0x64, 0xBA, 0x5A, 0x21, 0x3E, 0x30, 0x82, 0x01, 0x41, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x07, 0x01, 0xA0, 0x82, 0x01, 0x32, 0x04, 0x82, 0x01, 0x2E, 0x30, 0x82, 0x01, 0x2A, 0x30, 0x82, 0x01, 0x26, 0x06, 0x0B, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x0C, 0x0A, 0x01, 0x02, 0xA0, 0x81, 0xEF, 0x30, 0x81, 0xEC, 0x30, 0x57, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x05, 0x0D, 0x30, 0x4A, 0x30, 0x29, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x05, 0x0C, 0x30, 0x1C, 0x04, 0x08, 0xED, 0x3E, 0xED, 0x07, 0x5C, 0x1F, 0x71, 0xAD, 0x02, 0x02, 0x08, 0x00, 0x30, 0x0C, 0x06, 0x08, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x02, 0x09, 0x05, 0x00, 0x30, 0x1D, 0x06, 0x09, 0x60, 0x86, 0x48, 0x01, 0x65, 0x03, 0x04, 0x01, 0x2A, 0x04, 0x10, 0xA7, 0x49, 0xA4, 0x6E, 0x00, 0x19, 0x75, 0x59, 0x75, 0x59, 0xBA, 0x4B, 0xC7, 0x24, 0x88, 0x34, 0x04, 0x81, 0x90, 0xCA, 0x23, 0x82, 0xAA, 0x16, 0x57, 0x99, 0xFA, 0x94, 0x9F, 0xAE, 0x32, 0x5C, 0x5B, 0xE7, 0x01, 0xD0, 0xED, 0xA7, 0x58, 0x57, 0x52, 0xBF, 0x57, 0x13, 0xD4, 0x15, 0xB0, 0x06, 0xF5, 0x38, 0xCC, 0x64, 0x23, 0x09, 0xD5, 0x8C, 0x0D, 0x64, 0x31, 0xFA, 0x74, 0xAA, 0x96, 0x7E, 0x9B, 0x16, 0xCA, 0x21, 0xFD, 0xC0, 0x54, 0x91, 0x40, 0x7F, 0xB3, 0xF2, 0xA3, 0xEC, 0xA1, 0x4A, 0x07, 0xF0, 0x87, 0x22, 0xDB, 0x8A, 0x49, 0x89, 0xF7, 0xF2, 0x6A, 0xFC, 0x8D, 0x03, 0x6E, 0x32, 0x4F, 0xD0, 0xD8, 0x93, 0x92, 0xA5, 0xF1, 0x41, 0xBD, 0xEA, 0xE1, 0x38, 0xA9, 0xD8, 0x9D, 0xAB, 0xB4, 0x8E, 0x4A, 0x40, 0x0E, 0xC7, 0xE3, 0xE9, 0xBF, 0x0E, 0xBA, 0x8D, 0xAA, 0x3E, 0x93, 0x53, 0x88, 0xEE, 0x0A, 0x2C, 0x71, 0xF1, 0x61, 0x44, 0xA5, 0xAD, 0xED, 0x3E, 0xAB, 0x32, 0x9A, 0x32, 0x85, 0x08, 0xF5, 0x8B, 0xCC, 0x15, 0x35, 0xEE, 0xFA, 0x17, 0x27, 0x97, 0x8D, 0xD9, 0x1C, 0x5E, 0x74, 0x9D, 0x7B, 0x31, 0x25, 0x30, 0x23, 0x06, 0x09, 0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x09, 0x15, 0x31, 0x16, 0x04, 0x14, 0x5F, 0x8E, 0xAB, 0x9C, 0x5F, 0xE2, 0x3B, 0xB1, 0x5C, 0x1A, 0x36, 0x1D, 0x7D, 0xCB, 0x90, 0x45, 0x20, 0x3C, 0x3B, 0xAC, 0x30, 0x41, 0x30, 0x31, 0x30, 0x0D, 0x06, 0x09, 0x60, 0x86, 0x48, 0x01, 0x65, 0x03, 0x04, 0x02, 0x01, 0x05, 0x00, 0x04, 0x20, 0x93, 0x25, 0xC4, 0x3E, 0x2A, 0x6D, 0x4C, 0x30, 0x87, 0x0F, 0xE3, 0x5A, 0x95, 0xB0, 0xF2, 0x6C, 0xBA, 0x07, 0x89, 0x7D, 0xFB, 0xCF, 0xCF, 0x1D, 0x54, 0xA3, 0x36, 0x24, 0x7B, 0x30, 0x97, 0xB5, 0x04, 0x08, 0xE7, 0x96, 0x59, 0xCC, 0x42, 0x9F, 0xEF, 0xFC, 0x02, 0x02, 0x08, 0x00]),
7. '123456').then((data) => {
8. console.info('createTrustAnchorsWithKeyStore success, number of the result is: ' + data.length);
9. }
).catch((err : BusinessError) => {
10. console.error(`createTrustAnchorsWithKeyStore failed: errCode: ${err.code}
, message: ${err.message}
`);
11. }
)
12. }
catch (error) {

13. console.error(`createTrustAnchorsWithKeyStore failed: errCode: ${error.code}
, message: ${error.message}
`);
14. }
```

## X509CertChain11+

支持设备PhonePC/2in1TabletTVWearable

X509证书链对象。

### getCertList11+

支持设备PhonePC/2in1TabletTVWearable

getCertList(): Array<X509Cert>

获取X509证书列表。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Array<[X509Cert](js-apis-cert.md#x509cert)> | X509证书数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certChainData = "-----BEGIN CERTIFICATE-----\n" +
14. "MIID6jCCAtKgAwIBAgIIIM2q/TmRoLcwDQYJKoZIhvcNAQELBQAwWjELMAkGA1UE\n" +
15. "BhMCRU4xEDAOBgNVBAgTB0VuZ2xhbmQxDzANBgNVBAcTBkxvbmRvbjEMMAoGA1UE\n" +
16. "ChMDdHMyMQwwCgYDVQQLEwN0czIxDDAKBgNVBAMTA3RzMjAeFw0yMzEyMDUwNzM5\n" +
17. "MDBaFw0yNDEwMzEyMzU5MDBaMGExCzAJBgNVBAYTAkNOMRAwDgYDVQQIEwdKaWFu\n" +
18. "Z3N1MRAwDgYDVQQHEwdOYW5qaW5nMQwwCgYDVQQKEwN0czMxDDAKBgNVBAsTA3Rz\n" +
19. "MzESMBAGA1UEAxMJMTI3LjAuMC4xMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\n" +
20. "CgKCAQEAtt+2QxUevbolYLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLR\n" +
21. "p26LFV/F8ebwPyo8YEBKSwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmc\n" +
22. "rVvLBNMeVnxY86xHpo0MTNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0j\n" +
23. "zT9GjeUP6JLdLFUZJKUPSTK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/U\n" +
24. "T+p5ThAMH593zszlz330nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI3\n" +
25. "8MFQFJKvRHfgTAvVsvAvpBUM2DuBKwIDAQABo4GsMIGpMAkGA1UdEwQCMAAwHQYD\n" +
26. "VR0OBBYEFDfsHTMZwoA6eaDFlBUyDpka+sYtMAsGA1UdDwQEAwID+DAnBgNVHSUE\n" +
27. "IDAeBggrBgEFBQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEy\n" +
28. "Ny4wLjAuMTARBglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBj\n" +
29. "ZXJ0aWZpY2F0ZTANBgkqhkiG9w0BAQsFAAOCAQEAp5vTvXrt8ZpgRJVtzv9ss0lJ\n" +
30. "izp1fJf+ft5cDXrs7TSD5oHrSW2vk/ZieIMhexU4LFwhs4OE7jK6pgI48Dseqxx7\n" +
31. "B/KktxhVMJUmVXd9Ayjp6f+BtZlIk0cArPuoXToXjsV8caTGBXHRdzxpAk/w9syc\n" +
32. "GYrbH9TrdNMuTizOb+k268oKXUageZNxHmd7YvOXkcNgrd29jzwXKDYYiUa1DISz\n" +
33. "DnYaJOgPt0B/5izhoWNK7GhJDy9KEuLURcTSWFysbbnljwO9INPT9MmlS83PdAgN\n" +
34. "iS8VXF4pce1W9U5jH7d7k0JDVSXybebe1iPFphsZpYM/NE+jap+mPy1nTCbf9g==\n" +
35. "-----END CERTIFICATE-----\n" +
36. "-----BEGIN CERTIFICATE-----\n" +
37. "MIIC0zCCAoWgAwIBAgIIXpLoPpQVWnkwBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
38. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
39. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDczNzAwWhcNMjQw\n" +
40. "OTAxMjM1OTAwWjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
41. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czIxDDAKBgNVBAsTA3RzMjEMMAoGA1UE\n" +
42. "AxMDdHMyMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtt+2QxUevbol\n" +
43. "YLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLRp26LFV/F8ebwPyo8YEBK\n" +
44. "SwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmcrVvLBNMeVnxY86xHpo0M\n" +
45. "TNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0jzT9GjeUP6JLdLFUZJKUP\n" +
46. "STK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/UT+p5ThAMH593zszlz330\n" +
47. "nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI38MFQFJKvRHfgTAvVsvAv\n" +
48. "pBUM2DuBKwIDAQABo28wbTAMBgNVHRMEBTADAQH/MB0GA1UdDgQWBBQ37B0zGcKA\n" +
49. "OnmgxZQVMg6ZGvrGLTALBgNVHQ8EBAMCAQYwEQYJYIZIAYb4QgEBBAQDAgAHMB4G\n" +
50. "CWCGSAGG+EIBDQQRFg94Y2EgY2VydGlmaWNhdGUwBQYDK2VwA0EAuasLBe55YgvF\n" +
51. "b4wmHeohylc9r8cFGS1LNQ5UcSn3sGqMYf6ehnef16NLuCW6upHCs8Sui4iAMvsP\n" +
52. "uKPWR9dKBA==\n" +
53. "-----END CERTIFICATE-----\n" +
54. "-----BEGIN CERTIFICATE-----\n"  +
55. "MIIB3zCCAZGgAwIBAgIIWQvOEDl+ya4wBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
56. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
57. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDAwMDAwWhcNMjQx\n" +
58. "MjA0MjM1OTU5WjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
59. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czExDDAKBgNVBAsTA3RzMTEMMAoGA1UE\n" +
60. "AxMDdHMxMCowBQYDK2VwAyEAuxadj1ww0LqPN24zr28jcSOlSWAe0QdLyRF+ZgG6\n" +
61. "klKjdTBzMBIGA1UdEwEB/wQIMAYBAf8CARQwHQYDVR0OBBYEFNSgpoQvfxR8A1Y4\n" +
62. "St8NjOHkRpm4MAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEEBAMCAAcwHgYJYIZI\n" +
63. "AYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTAFBgMrZXADQQAblBgoa72X/K13WOvc\n" +
64. "KW0fqBgFKvLy85hWD6Ufi61k4ProQiZzMK+0+y9jReKelPx/zRdCCgSbQroAR2mV\n" +
65. "xjoE\n" +
66. "-----END CERTIFICATE-----\n";

68. // 证书链二进制数据，需业务自行赋值。
69. let encodingBlob: cert.EncodingBlob = {
70. data: stringToUint8Array(certChainData),
71. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
72. encodingFormat: cert.EncodingFormat.FORMAT_PEM
73. };

75. cert.createX509CertChain(encodingBlob, (err, certChain) => {
76. if (err) {
77. console.error('createX509CertChain failed, errCode: ' + err.code + ', errMsg: ' + err.message);
78. } else {
79. console.info('createX509CertChain success');
80. try {
81. let certList = certChain.getCertList();
82. } catch (err) {
83. let e: BusinessError = err as BusinessError;
84. console.error('X509CertChain getCertList failed, errCode: ' + e.code + ', errMsg: ' + e.message);
85. }
86. }
87. });
```

### validate11+

支持设备PhonePC/2in1TabletTVWearable

validate(param: CertChainValidationParameters): Promise<CertChainValidationResult>

校验证书链，并使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [CertChainValidationParameters](js-apis-cert.md#certchainvalidationparameters11) | 是 | 表示校验X509证书链的参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[CertChainValidationResult](js-apis-cert.md#certchainvalidationresult11)> | Promise对象，返回证书链校验结果。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for(let i = 0, j = str.length; i < j; i++) {

8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }
13. async function createX509CertChain(): Promise<cert.X509CertChain> {
14. let certChainData = "-----BEGIN CERTIFICATE-----\n" +
15. "MIID6jCCAtKgAwIBAgIIIM2q/TmRoLcwDQYJKoZIhvcNAQELBQAwWjELMAkGA1UE\n" +
16. "BhMCRU4xEDAOBgNVBAgTB0VuZ2xhbmQxDzANBgNVBAcTBkxvbmRvbjEMMAoGA1UE\n" +
17. "ChMDdHMyMQwwCgYDVQQLEwN0czIxDDAKBgNVBAMTA3RzMjAeFw0yMzEyMDUwNzM5\n" +
18. "MDBaFw0yNDEwMzEyMzU5MDBaMGExCzAJBgNVBAYTAkNOMRAwDgYDVQQIEwdKaWFu\n" +
19. "Z3N1MRAwDgYDVQQHEwdOYW5qaW5nMQwwCgYDVQQKEwN0czMxDDAKBgNVBAsTA3Rz\n" +
20. "MzESMBAGA1UEAxMJMTI3LjAuMC4xMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\n" +
21. "CgKCAQEAtt+2QxUevbolYLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLR\n" +
22. "p26LFV/F8ebwPyo8YEBKSwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmc\n" +
23. "rVvLBNMeVnxY86xHpo0MTNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0j\n" +
24. "zT9GjeUP6JLdLFUZJKUPSTK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/U\n" +
25. "T+p5ThAMH593zszlz330nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI3\n" +
26. "8MFQFJKvRHfgTAvVsvAvpBUM2DuBKwIDAQABo4GsMIGpMAkGA1UdEwQCMAAwHQYD\n" +
27. "VR0OBBYEFDfsHTMZwoA6eaDFlBUyDpka+sYtMAsGA1UdDwQEAwID+DAnBgNVHSUE\n" +
28. "IDAeBggrBgEFBQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEy\n" +
29. "Ny4wLjAuMTARBglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBj\n" +
30. "ZXJ0aWZpY2F0ZTANBgkqhkiG9w0BAQsFAAOCAQEAp5vTvXrt8ZpgRJVtzv9ss0lJ\n" +
31. "izp1fJf+ft5cDXrs7TSD5oHrSW2vk/ZieIMhexU4LFwhs4OE7jK6pgI48Dseqxx7\n" +
32. "B/KktxhVMJUmVXd9Ayjp6f+BtZlIk0cArPuoXToXjsV8caTGBXHRdzxpAk/w9syc\n" +
33. "GYrbH9TrdNMuTizOb+k268oKXUageZNxHmd7YvOXkcNgrd29jzwXKDYYiUa1DISz\n" +
34. "DnYaJOgPt0B/5izhoWNK7GhJDy9KEuLURcTSWFysbbnljwO9INPT9MmlS83PdAgN\n" +
35. "iS8VXF4pce1W9U5jH7d7k0JDVSXybebe1iPFphsZpYM/NE+jap+mPy1nTCbf9g==\n" +
36. "-----END CERTIFICATE-----\n" +
37. "-----BEGIN CERTIFICATE-----\n" +
38. "MIIC0zCCAoWgAwIBAgIIXpLoPpQVWnkwBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
39. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
40. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDczNzAwWhcNMjQw\n" +
41. "OTAxMjM1OTAwWjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
42. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czIxDDAKBgNVBAsTA3RzMjEMMAoGA1UE\n" +
43. "AxMDdHMyMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtt+2QxUevbol\n" +
44. "YLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLRp26LFV/F8ebwPyo8YEBK\n" +
45. "SwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmcrVvLBNMeVnxY86xHpo0M\n" +
46. "TNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0jzT9GjeUP6JLdLFUZJKUP\n" +
47. "STK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/UT+p5ThAMH593zszlz330\n" +
48. "nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI38MFQFJKvRHfgTAvVsvAv\n" +
49. "pBUM2DuBKwIDAQABo28wbTAMBgNVHRMEBTADAQH/MB0GA1UdDgQWBBQ37B0zGcKA\n" +
50. "OnmgxZQVMg6ZGvrGLTALBgNVHQ8EBAMCAQYwEQYJYIZIAYb4QgEBBAQDAgAHMB4G\n" +
51. "CWCGSAGG+EIBDQQRFg94Y2EgY2VydGlmaWNhdGUwBQYDK2VwA0EAuasLBe55YgvF\n" +
52. "b4wmHeohylc9r8cFGS1LNQ5UcSn3sGqMYf6ehnef16NLuCW6upHCs8Sui4iAMvsP\n" +
53. "uKPWR9dKBA==\n" +
54. "-----END CERTIFICATE-----\n" +
55. "-----BEGIN CERTIFICATE-----\n"  +
56. "MIIB3zCCAZGgAwIBAgIIWQvOEDl+ya4wBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
57. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
58. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDAwMDAwWhcNMjQx\n" +
59. "MjA0MjM1OTU5WjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
60. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czExDDAKBgNVBAsTA3RzMTEMMAoGA1UE\n" +
61. "AxMDdHMxMCowBQYDK2VwAyEAuxadj1ww0LqPN24zr28jcSOlSWAe0QdLyRF+ZgG6\n" +
62. "klKjdTBzMBIGA1UdEwEB/wQIMAYBAf8CARQwHQYDVR0OBBYEFNSgpoQvfxR8A1Y4\n" +
63. "St8NjOHkRpm4MAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEEBAMCAAcwHgYJYIZI\n" +
64. "AYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTAFBgMrZXADQQAblBgoa72X/K13WOvc\n" +
65. "KW0fqBgFKvLy85hWD6Ufi61k4ProQiZzMK+0+y9jReKelPx/zRdCCgSbQroAR2mV\n" +
66. "xjoE\n" +
67. "-----END CERTIFICATE-----\n";
69. // 证书链二进制数据，需业务自行赋值。
70. let encodingBlob: cert.EncodingBlob = {
71. data: stringToUint8Array(certChainData),
72. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
73. encodingFormat: cert.EncodingFormat.FORMAT_PEM
74. }
;
75. let x509CertChain: cert.X509CertChain = {}
as cert.X509CertChain;
76. try {
77. x509CertChain = await cert.createX509CertChain(encodingBlob);
78. }
79. catch (error) {

80. let e: BusinessError = error as BusinessError;
81. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
82. }
83. return x509CertChain;
84. }
86. async function validate() {

87. const certChain = await createX509CertChain();
88. // 证书链校验数据，需业务自行赋值。
89. const param: cert.CertChainValidationParameters = {
90. date: '20231212080000Z',
91. trustAnchors: [{
92. CAPubKey: new Uint8Array([0x30, 0x2a, 0x30, 0x05, 0x06, 0x03, 0x2b, 0x65, 0x70, 0x03, 0x21, 0x00, 0xbb, 0x16,0x9d, 0x8f, 0x5c, 0x30, 0xd0, 0xba, 0x8f, 0x37, 0x6e, 0x33, 0xaf, 0x6f, 0x23, 0x71, 0x23, 0xa5, 0x49, 0x60,0x1e, 0xd1, 0x07, 0x4b, 0xc9, 0x11, 0x7e, 0x66, 0x01, 0xba, 0x92, 0x52]),
93. CASubject: new Uint8Array([0x30, 0x5a, 0x31, 0x0b, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x06, 0x13, 0x02, 0x45,0x4e, 0x31, 0x10, 0x30, 0x0e, 0x06, 0x03, 0x55, 0x04, 0x08, 0x13, 0x07, 0x45, 0x6e, 0x67, 0x6c, 0x61, 0x6e,0x64, 0x31, 0x0f, 0x30, 0x0d, 0x06, 0x03, 0x55, 0x04, 0x07, 0x13, 0x06, 0x4c, 0x6f, 0x6e, 0x64, 0x6f, 0x6e,0x31, 0x0c, 0x30, 0x0a, 0x06, 0x03, 0x55, 0x04, 0x0a, 0x13, 0x03, 0x74, 0x73, 0x31, 0x31, 0x0c, 0x30, 0x0a,0x06, 0x03, 0x55, 0x04, 0x0b, 0x13, 0x03, 0x74, 0x73, 0x31, 0x31, 0x0c, 0x30, 0x0a, 0x06, 0x03, 0x55, 0x04,0x03, 0x13, 0x03, 0x74, 0x73, 0x31]),
94. }
]
95. }
96. try {
97. const validationRes = await certChain.validate(param);
98. console.info('X509CertChain validate success');
99. }
100. catch (err) {

101. console.error('X509CertChain validate failed');
102. }
103. }
105. validate();
```

### validate11+

支持设备PhonePC/2in1TabletTVWearable

validate(param: CertChainValidationParameters, callback: AsyncCallback<CertChainValidationResult>): void

使用校验参数校验证书链并使用callback方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [CertChainValidationParameters](js-apis-cert.md#certchainvalidationparameters11) | 是 | 表示校验X509证书链的参数。 |
| callback | AsyncCallback<[CertChainValidationResult](js-apis-cert.md#certchainvalidationresult11)> | 是 | 回调函数，返回证书链校验结果。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert }
from '@kit.DeviceCertificateKit';
3. // string转Uint8Array。
4. function stringToUint8Array(str: string): Uint8Array {
5. let arr: Array<number> = [];
6. for(let i = 0, j = str.length; i < j; i++) {

7. arr.push(str.charCodeAt(i));
8. }
9. return new Uint8Array(arr);
10. }
12. let certChainData = "-----BEGIN CERTIFICATE-----\n" +
13. "MIID6jCCAtKgAwIBAgIIIM2q/TmRoLcwDQYJKoZIhvcNAQELBQAwWjELMAkGA1UE\n" +
14. "BhMCRU4xEDAOBgNVBAgTB0VuZ2xhbmQxDzANBgNVBAcTBkxvbmRvbjEMMAoGA1UE\n" +
15. "ChMDdHMyMQwwCgYDVQQLEwN0czIxDDAKBgNVBAMTA3RzMjAeFw0yMzEyMDUwNzM5\n" +
16. "MDBaFw0yNDEwMzEyMzU5MDBaMGExCzAJBgNVBAYTAkNOMRAwDgYDVQQIEwdKaWFu\n" +
17. "Z3N1MRAwDgYDVQQHEwdOYW5qaW5nMQwwCgYDVQQKEwN0czMxDDAKBgNVBAsTA3Rz\n" +
18. "MzESMBAGA1UEAxMJMTI3LjAuMC4xMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\n" +
19. "CgKCAQEAtt+2QxUevbolYLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLR\n" +
20. "p26LFV/F8ebwPyo8YEBKSwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmc\n" +
21. "rVvLBNMeVnxY86xHpo0MTNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0j\n" +
22. "zT9GjeUP6JLdLFUZJKUPSTK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/U\n" +
23. "T+p5ThAMH593zszlz330nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI3\n" +
24. "8MFQFJKvRHfgTAvVsvAvpBUM2DuBKwIDAQABo4GsMIGpMAkGA1UdEwQCMAAwHQYD\n" +
25. "VR0OBBYEFDfsHTMZwoA6eaDFlBUyDpka+sYtMAsGA1UdDwQEAwID+DAnBgNVHSUE\n" +
26. "IDAeBggrBgEFBQcDAQYIKwYBBQUHAwIGCCsGAQUFBwMEMBQGA1UdEQQNMAuCCTEy\n" +
27. "Ny4wLjAuMTARBglghkgBhvhCAQEEBAMCBkAwHgYJYIZIAYb4QgENBBEWD3hjYSBj\n" +
28. "ZXJ0aWZpY2F0ZTANBgkqhkiG9w0BAQsFAAOCAQEAp5vTvXrt8ZpgRJVtzv9ss0lJ\n" +
29. "izp1fJf+ft5cDXrs7TSD5oHrSW2vk/ZieIMhexU4LFwhs4OE7jK6pgI48Dseqxx7\n" +
30. "B/KktxhVMJUmVXd9Ayjp6f+BtZlIk0cArPuoXToXjsV8caTGBXHRdzxpAk/w9syc\n" +
31. "GYrbH9TrdNMuTizOb+k268oKXUageZNxHmd7YvOXkcNgrd29jzwXKDYYiUa1DISz\n" +
32. "DnYaJOgPt0B/5izhoWNK7GhJDy9KEuLURcTSWFysbbnljwO9INPT9MmlS83PdAgN\n" +
33. "iS8VXF4pce1W9U5jH7d7k0JDVSXybebe1iPFphsZpYM/NE+jap+mPy1nTCbf9g==\n" +
34. "-----END CERTIFICATE-----\n" +
35. "-----BEGIN CERTIFICATE-----\n" +
36. "MIIC0zCCAoWgAwIBAgIIXpLoPpQVWnkwBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
37. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
38. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDczNzAwWhcNMjQw\n" +
39. "OTAxMjM1OTAwWjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
40. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czIxDDAKBgNVBAsTA3RzMjEMMAoGA1UE\n" +
41. "AxMDdHMyMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtt+2QxUevbol\n" +
42. "YLp51QGcUpageI4fwGLIqv4fj4aoVnHFOOBqVOVpfCLRp26LFV/F8ebwPyo8YEBK\n" +
43. "SwXzMD1573rMSbaH9BalscH5lZYAbetXoio6YRvzlcmcrVvLBNMeVnxY86xHpo0M\n" +
44. "TNyP7W024rZsxWO98xFQVdoiaBC+7+midlisx2Y+7u0jzT9GjeUP6JLdLFUZJKUP\n" +
45. "STK3jVzw9v1eZQZKYoNfU6vFMd6ndtwW6qEnwpzmmX/UT+p5ThAMH593zszlz330\n" +
46. "nTSXBjIsGkyvOz9gSB0Z0LAuJj06XUNhGL5xKJYKbdI38MFQFJKvRHfgTAvVsvAv\n" +
47. "pBUM2DuBKwIDAQABo28wbTAMBgNVHRMEBTADAQH/MB0GA1UdDgQWBBQ37B0zGcKA\n" +
48. "OnmgxZQVMg6ZGvrGLTALBgNVHQ8EBAMCAQYwEQYJYIZIAYb4QgEBBAQDAgAHMB4G\n" +
49. "CWCGSAGG+EIBDQQRFg94Y2EgY2VydGlmaWNhdGUwBQYDK2VwA0EAuasLBe55YgvF\n" +
50. "b4wmHeohylc9r8cFGS1LNQ5UcSn3sGqMYf6ehnef16NLuCW6upHCs8Sui4iAMvsP\n" +
51. "uKPWR9dKBA==\n" +
52. "-----END CERTIFICATE-----\n" +
53. "-----BEGIN CERTIFICATE-----\n"  +
54. "MIIB3zCCAZGgAwIBAgIIWQvOEDl+ya4wBQYDK2VwMFoxCzAJBgNVBAYTAkVOMRAw\n" +
55. "DgYDVQQIEwdFbmdsYW5kMQ8wDQYDVQQHEwZMb25kb24xDDAKBgNVBAoTA3RzMTEM\n" +
56. "MAoGA1UECxMDdHMxMQwwCgYDVQQDEwN0czEwHhcNMjMxMjA1MDAwMDAwWhcNMjQx\n" +
57. "MjA0MjM1OTU5WjBaMQswCQYDVQQGEwJFTjEQMA4GA1UECBMHRW5nbGFuZDEPMA0G\n" +
58. "A1UEBxMGTG9uZG9uMQwwCgYDVQQKEwN0czExDDAKBgNVBAsTA3RzMTEMMAoGA1UE\n" +
59. "AxMDdHMxMCowBQYDK2VwAyEAuxadj1ww0LqPN24zr28jcSOlSWAe0QdLyRF+ZgG6\n" +
60. "klKjdTBzMBIGA1UdEwEB/wQIMAYBAf8CARQwHQYDVR0OBBYEFNSgpoQvfxR8A1Y4\n" +
61. "St8NjOHkRpm4MAsGA1UdDwQEAwIBBjARBglghkgBhvhCAQEEBAMCAAcwHgYJYIZI\n" +
62. "AYb4QgENBBEWD3hjYSBjZXJ0aWZpY2F0ZTAFBgMrZXADQQAblBgoa72X/K13WOvc\n" +
63. "KW0fqBgFKvLy85hWD6Ufi61k4ProQiZzMK+0+y9jReKelPx/zRdCCgSbQroAR2mV\n" +
64. "xjoE\n" +
65. "-----END CERTIFICATE-----\n";
67. // 证书链二进制数据，需业务自行赋值。
68. let encodingBlob: cert.EncodingBlob = {
69. data: stringToUint8Array(certChainData),
70. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
71. encodingFormat: cert.EncodingFormat.FORMAT_PEM
72. }
;
74. // 证书链校验数据，需业务自行赋值。
75. let param: cert.CertChainValidationParameters = {
76. date: '20231212080000Z',
77. trustAnchors: [{
78. CAPubKey: new Uint8Array([0x30, 0x2a, 0x30, 0x05, 0x06, 0x03, 0x2b, 0x65, 0x70, 0x03, 0x21, 0x00, 0xbb, 0x16,0x9d, 0x8f, 0x5c, 0x30, 0xd0, 0xba, 0x8f, 0x37, 0x6e, 0x33, 0xaf, 0x6f, 0x23, 0x71, 0x23, 0xa5, 0x49, 0x60,0x1e, 0xd1, 0x07, 0x4b, 0xc9, 0x11, 0x7e, 0x66, 0x01, 0xba, 0x92, 0x52]),
79. CASubject: new Uint8Array([0x30, 0x5a, 0x31, 0x0b, 0x30, 0x09, 0x06, 0x03, 0x55, 0x04, 0x06, 0x13, 0x02, 0x45,0x4e, 0x31, 0x10, 0x30, 0x0e, 0x06, 0x03, 0x55, 0x04, 0x08, 0x13, 0x07, 0x45, 0x6e, 0x67, 0x6c, 0x61, 0x6e,0x64, 0x31, 0x0f, 0x30, 0x0d, 0x06, 0x03, 0x55, 0x04, 0x07, 0x13, 0x06, 0x4c, 0x6f, 0x6e, 0x64, 0x6f, 0x6e,0x31, 0x0c, 0x30, 0x0a, 0x06, 0x03, 0x55, 0x04, 0x0a, 0x13, 0x03, 0x74, 0x73, 0x31, 0x31, 0x0c, 0x30, 0x0a,0x06, 0x03, 0x55, 0x04, 0x0b, 0x13, 0x03, 0x74, 0x73, 0x31, 0x31, 0x0c, 0x30, 0x0a, 0x06, 0x03, 0x55, 0x04,0x03, 0x13, 0x03, 0x74, 0x73, 0x31]),
80. }
]
81. }
;
83. cert.createX509CertChain(encodingBlob, (err, certChain) => {
84. if (err) {

85. console.error('createX509CertChain failed, errCode: ' + err.code + ', errMsg: ' + err.message);
86. }
else {
87. console.info('createX509CertChain success');
88. certChain.validate(param, (error, validationRes) => {
89. if (error) {

90. console.error('X509CertChain validate failed, errCode: ' + error.code + ', errMsg: ' + error.message);
91. }
else {
92. console.info('X509CertChain validate success');
93. }
94. }
);
95. }
96. }
);
```

### toString12+

支持设备PhonePC/2in1TabletTVWearable

toString(): string

获取对象的字符串类型数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 对象的字符串类型数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certChainData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIGVjCCBT6gAwIBAgIQBMO0W3CU9LWVw1bE/jqYojANBgkqhkiG9w0BAQsFADBE\n' +
15. 'MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMR4wHAYDVQQDExVH\n' +
16. 'ZW9UcnVzdCBSU0EgQ04gQ0EgRzIwHhcNMjMwMzIzMDAwMDAwWhcNMjQwNDIyMjM1\n' +
17. 'OTU5WjB1MQswCQYDVQQGEwJDTjERMA8GA1UECBMIemhlamlhbmcxETAPBgNVBAcT\n' +
18. 'CGhhbmd6aG91MSwwKgYDVQQKEyNOZXRFYXNlIChIYW5nemhvdSkgTmV0d29yayBD\n' +
19. 'by4sIEx0ZDESMBAGA1UEAwwJKi4xNjMuY29tMIIBIjANBgkqhkiG9w0BAQEFAAOC\n' +
20. 'AQ8AMIIBCgKCAQEAwELks0Q1Z81u1OpbGdEFE2Snm/WpLfmiC5YFj5nFrinSX+UZ\n' +
21. 'MIk42euBdjYSsWFxbljmWDdUCjstMhG8vRAjz3Nt1QniMCunHHFGujR5rSNLWYHE\n' +
22. 'vCPhfptIhqOaE/rvkWGZZr2KjTQQN0dRf8dm9Oewy8DHu95c9jW6c9AVgKWUVOni\n' +
23. 'tTOcJCnrndWjgCIPfKmKgrwaNaMnuQyy5nPIUHl/5EGzuGHrwjwlF+w+cT+Fwdix\n' +
24. 'C3msEOCwX6wzo6baDs4og2EzuPNyTp4n4UqH5aHhLePgBFboOAyJwWp3+XJNpNGw\n' +
25. 'GkU56cUUy7+AAn268EVvUNr7uQ65t2t+Ys32bQIDAQABo4IDETCCAw0wHwYDVR0j\n' +
26. 'BBgwFoAUJG+RP4mHhw4ywkAY38VM60/ISTIwHQYDVR0OBBYEFD1HyRYJ5jqkvYL7\n' +
27. 'C6TSt8/y3e7hMB0GA1UdEQQWMBSCCSouMTYzLmNvbYIHMTYzLmNvbTAOBgNVHQ8B\n' +
28. 'Af8EBAMCBaAwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMD0GA1UdHwQ2\n' +
29. 'MDQwMqAwoC6GLGh0dHA6Ly9jcmwuZGlnaWNlcnQuY24vR2VvVHJ1c3RSU0FDTkNB\n' +
30. 'RzIuY3JsMD4GA1UdIAQ3MDUwMwYGZ4EMAQICMCkwJwYIKwYBBQUHAgEWG2h0dHA6\n' +
31. 'Ly93d3cuZGlnaWNlcnQuY29tL0NQUzBxBggrBgEFBQcBAQRlMGMwIwYIKwYBBQUH\n' +
32. 'MAGGF2h0dHA6Ly9vY3NwLmRpZ2ljZXJ0LmNuMDwGCCsGAQUFBzAChjBodHRwOi8v\n' +
33. 'Y2FjZXJ0cy5kaWdpY2VydC5jbi9HZW9UcnVzdFJTQUNOQ0FHMi5jcnQwCQYDVR0T\n' +
34. 'BAIwADCCAX4GCisGAQQB1nkCBAIEggFuBIIBagFoAHUA7s3QZNXbGs7FXLedtM0T\n' +
35. 'ojKHRny87N7DUUhZRnEftZsAAAGHDSE15QAABAMARjBEAiBRpmsJ3F9AI8wFxqOQ\n' +
36. 'bHp+RL6F8cvNydajQ0Bqxjvd3AIgefAU/po3jBm+96dFVdbX+AG1uss67DL3VL5I\n' +
37. 'nUmVva8AdgBz2Z6JG0yWeKAgfUed5rLGHNBRXnEZKoxrgBB6wXdytQAAAYcNITZS\n' +
38. 'AAAEAwBHMEUCID/sUP12odF7uTTEyE0PjCpKo3nF7A3ba3b5wJJsZrDrAiEAxrat\n' +
39. 'W2eeZTD458LPSPrMMBb1/o6zibWXqJCQye+bVFwAdwBIsONr2qZHNA/lagL6nTDr\n' +
40. 'HFIBy1bdLIHZu7+rOdiEcwAAAYcNITYeAAAEAwBIMEYCIQCCJ2ktM1F+d1I5mQju\n' +
41. 'Tn7oDYxy3GCGyG3u/yhu8k7EaAIhANSP8cAaMQFV6y8B2tubKY5eSQtgkF3a6NNq\n' +
42. 'QJjtPnoHMA0GCSqGSIb3DQEBCwUAA4IBAQC8dK/G4nvs/SyQe/mnK+rUYIdSFs+4\n' +
43. 'lgzatmq8V/I1tBly+Sv/FPhnn4F3iCrqy9j8y202FP51ev95DGbjlJRTIFPqVAO8\n' +
44. 'ywYrLhvl1SJhV0b/8NF0Pr3dZVnK5Vfn11+LSBUg0cBB2hcVV30nv3IuVhz3d12n\n' +
45. 'P+VseYQgMpQf7ad+ttpZtA7yqHzrUm4fzr03G7q88GztACRSHoYiPbOlz99SeTgW\n' +
46. '7bzZl1I4taxy2Q3b0ZBGfUt/kPY05tpKzKwDTbbqSErYszCt5X1RfVvf3coxF8Mo\n' +
47. '9bHbs2wYIzQBdujDQ/hU0u6ItERer3SUItZoxaSIxdrZ9eXFwVvXsT/g\n' +
48. '-----END CERTIFICATE-----\n' +
49. '-----BEGIN CERTIFICATE-----\n' +
50. 'MIIFDzCCA/egAwIBAgIQCxNitu5qnT6WiTDxbiB9OTANBgkqhkiG9w0BAQsFADBh\n' +
51. 'MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3\n' +
52. 'd3cuZGlnaWNlcnQuY29tMSAwHgYDVQQDExdEaWdpQ2VydCBHbG9iYWwgUm9vdCBD\n' +
53. 'QTAeFw0yMDAzMDQxMjA0NDBaFw0zMDAzMDQxMjA0NDBaMEQxCzAJBgNVBAYTAlVT\n' +
54. 'MRUwEwYDVQQKEwxEaWdpQ2VydCBJbmMxHjAcBgNVBAMTFUdlb1RydXN0IFJTQSBD\n' +
55. 'TiBDQSBHMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANA1OZJJtZUI\n' +
56. '7zj4qFHT79g+Otks4TEfmUEDhrNKBEEjb/i29GBfnpvFdT36azCg2VODJRSjIzFn\n' +
57. '4qADcc84EmfKiDEM97HFsQPp9RRkqxH5cB51EU2eBE9Ua95x+wQp/KSdCqITCQ/v\n' +
58. 'yvm3J4Upjl0wlW8wRCPCWcYw3pKClGRkNzVtI1KXnfpn7fG3N84n7wlBb9IGKJFa\n' +
59. 'c/6+hxvZx2qnfLsxdIKR0Q/biGoU6Z8Iy/R/p7GoPO8vamV090+QHEL5AdSzKtEh\n' +
60. 'U9vdvcuWjjLxVnaJLfj/6WoGZj8UWn3zFbEoTVaAfp2xqdzW7yRvi2r148m9ev7l\n' +
61. 'jDqHo8UX69sCAwEAAaOCAd4wggHaMB0GA1UdDgQWBBQkb5E/iYeHDjLCQBjfxUzr\n' +
62. 'T8hJMjAfBgNVHSMEGDAWgBQD3lA1VtFMu2bwo+IbG8OXsj3RVTAOBgNVHQ8BAf8E\n' +
63. 'BAMCAYYwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMBIGA1UdEwEB/wQI\n' +
64. 'MAYBAf8CAQAwMwYIKwYBBQUHAQEEJzAlMCMGCCsGAQUFBzABhhdodHRwOi8vb2Nz\n' +
65. 'cC5kaWdpY2VydC5jbjBABgNVHR8EOTA3MDWgM6Axhi9odHRwOi8vY3JsLmRpZ2lj\n' +
66. 'ZXJ0LmNuL0RpZ2lDZXJ0R2xvYmFsUm9vdENBLmNybDCB3QYDVR0gBIHVMIHSMIHF\n' +
67. 'BglghkgBhv1sAQEwgbcwKAYIKwYBBQUHAgEWHGh0dHBzOi8vd3d3LmRpZ2ljZXJ0\n' +
68. 'LmNvbS9DUFMwgYoGCCsGAQUFBwICMH4MfEFueSB1c2Ugb2YgdGhpcyBDZXJ0aWZp\n' +
69. 'Y2F0ZSBjb25zdGl0dXRlcyBhY2NlcHRhbmNlIG9mIHRoZSBSZWx5aW5nIFBhcnR5\n' +
70. 'IEFncmVlbWVudCBsb2NhdGVkIGF0IGh0dHBzOi8vd3d3LmRpZ2ljZXJ0LmNvbS9y\n' +
71. 'cGEtdWEwCAYGZ4EMAQICMA0GCSqGSIb3DQEBCwUAA4IBAQCzkcXq0TN0oSn4UeXp\n' +
72. 'FBW7U8zrHBIhH9MXHNBp+Yy/yN19133UY05uuHXHaU2Uv0hxefckjPdkaX7ARso+\n' +
73. 'O3Ar6nf7YfBwCqSpqsNckKT7KKtf3Ot95wYFpKDa64jcRUfxzRWnmq12IVzczqHI\n' +
74. 'sIvUZQINw/UHSQcWekdUnMg58bQSHyTjwkj9jcX2RURxaVZkr15wxo/Z3Ydo2PVK\n' +
75. '3afEr0/vcuFvE7QeGXiI2DJdVt3JefatZ3rj4VTW2aUZwHGUiWWIUudBfQKR0JEp\n' +
76. 'lJ8MFaKDh4/A2VEJnXILu1iwvc1m3jCaPuzZKdoHM/1234bznJI2aAfhfIhoHw90\n' +
77. 'tPO+\n' +
78. '-----END CERTIFICATE-----\n';

80. // 证书链二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(certChainData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. async function certChainToString() {
88. let x509CertChain: cert.X509CertChain = {} as cert.X509CertChain;
89. try {
90. x509CertChain = await cert.createX509CertChain(encodingBlob);
91. console.info('createX509CertChain success');
92. console.info('toString success: ' + x509CertChain.toString());
93. } catch (error) {
94. let e: BusinessError = error as BusinessError;
95. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
96. }
97. }
```

### hashCode12+

支持设备PhonePC/2in1TabletTVWearable

hashCode(): Uint8Array

获取DER格式数据的哈希值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Uint8Array | DER格式数据的哈希值。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let certChainData = '-----BEGIN CERTIFICATE-----\n' +
14. 'MIIGVjCCBT6gAwIBAgIQBMO0W3CU9LWVw1bE/jqYojANBgkqhkiG9w0BAQsFADBE\n' +
15. 'MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMR4wHAYDVQQDExVH\n' +
16. 'ZW9UcnVzdCBSU0EgQ04gQ0EgRzIwHhcNMjMwMzIzMDAwMDAwWhcNMjQwNDIyMjM1\n' +
17. 'OTU5WjB1MQswCQYDVQQGEwJDTjERMA8GA1UECBMIemhlamlhbmcxETAPBgNVBAcT\n' +
18. 'CGhhbmd6aG91MSwwKgYDVQQKEyNOZXRFYXNlIChIYW5nemhvdSkgTmV0d29yayBD\n' +
19. 'by4sIEx0ZDESMBAGA1UEAwwJKi4xNjMuY29tMIIBIjANBgkqhkiG9w0BAQEFAAOC\n' +
20. 'AQ8AMIIBCgKCAQEAwELks0Q1Z81u1OpbGdEFE2Snm/WpLfmiC5YFj5nFrinSX+UZ\n' +
21. 'MIk42euBdjYSsWFxbljmWDdUCjstMhG8vRAjz3Nt1QniMCunHHFGujR5rSNLWYHE\n' +
22. 'vCPhfptIhqOaE/rvkWGZZr2KjTQQN0dRf8dm9Oewy8DHu95c9jW6c9AVgKWUVOni\n' +
23. 'tTOcJCnrndWjgCIPfKmKgrwaNaMnuQyy5nPIUHl/5EGzuGHrwjwlF+w+cT+Fwdix\n' +
24. 'C3msEOCwX6wzo6baDs4og2EzuPNyTp4n4UqH5aHhLePgBFboOAyJwWp3+XJNpNGw\n' +
25. 'GkU56cUUy7+AAn268EVvUNr7uQ65t2t+Ys32bQIDAQABo4IDETCCAw0wHwYDVR0j\n' +
26. 'BBgwFoAUJG+RP4mHhw4ywkAY38VM60/ISTIwHQYDVR0OBBYEFD1HyRYJ5jqkvYL7\n' +
27. 'C6TSt8/y3e7hMB0GA1UdEQQWMBSCCSouMTYzLmNvbYIHMTYzLmNvbTAOBgNVHQ8B\n' +
28. 'Af8EBAMCBaAwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMD0GA1UdHwQ2\n' +
29. 'MDQwMqAwoC6GLGh0dHA6Ly9jcmwuZGlnaWNlcnQuY24vR2VvVHJ1c3RSU0FDTkNB\n' +
30. 'RzIuY3JsMD4GA1UdIAQ3MDUwMwYGZ4EMAQICMCkwJwYIKwYBBQUHAgEWG2h0dHA6\n' +
31. 'Ly93d3cuZGlnaWNlcnQuY29tL0NQUzBxBggrBgEFBQcBAQRlMGMwIwYIKwYBBQUH\n' +
32. 'MAGGF2h0dHA6Ly9vY3NwLmRpZ2ljZXJ0LmNuMDwGCCsGAQUFBzAChjBodHRwOi8v\n' +
33. 'Y2FjZXJ0cy5kaWdpY2VydC5jbi9HZW9UcnVzdFJTQUNOQ0FHMi5jcnQwCQYDVR0T\n' +
34. 'BAIwADCCAX4GCisGAQQB1nkCBAIEggFuBIIBagFoAHUA7s3QZNXbGs7FXLedtM0T\n' +
35. 'ojKHRny87N7DUUhZRnEftZsAAAGHDSE15QAABAMARjBEAiBRpmsJ3F9AI8wFxqOQ\n' +
36. 'bHp+RL6F8cvNydajQ0Bqxjvd3AIgefAU/po3jBm+96dFVdbX+AG1uss67DL3VL5I\n' +
37. 'nUmVva8AdgBz2Z6JG0yWeKAgfUed5rLGHNBRXnEZKoxrgBB6wXdytQAAAYcNITZS\n' +
38. 'AAAEAwBHMEUCID/sUP12odF7uTTEyE0PjCpKo3nF7A3ba3b5wJJsZrDrAiEAxrat\n' +
39. 'W2eeZTD458LPSPrMMBb1/o6zibWXqJCQye+bVFwAdwBIsONr2qZHNA/lagL6nTDr\n' +
40. 'HFIBy1bdLIHZu7+rOdiEcwAAAYcNITYeAAAEAwBIMEYCIQCCJ2ktM1F+d1I5mQju\n' +
41. 'Tn7oDYxy3GCGyG3u/yhu8k7EaAIhANSP8cAaMQFV6y8B2tubKY5eSQtgkF3a6NNq\n' +
42. 'QJjtPnoHMA0GCSqGSIb3DQEBCwUAA4IBAQC8dK/G4nvs/SyQe/mnK+rUYIdSFs+4\n' +
43. 'lgzatmq8V/I1tBly+Sv/FPhnn4F3iCrqy9j8y202FP51ev95DGbjlJRTIFPqVAO8\n' +
44. 'ywYrLhvl1SJhV0b/8NF0Pr3dZVnK5Vfn11+LSBUg0cBB2hcVV30nv3IuVhz3d12n\n' +
45. 'P+VseYQgMpQf7ad+ttpZtA7yqHzrUm4fzr03G7q88GztACRSHoYiPbOlz99SeTgW\n' +
46. '7bzZl1I4taxy2Q3b0ZBGfUt/kPY05tpKzKwDTbbqSErYszCt5X1RfVvf3coxF8Mo\n' +
47. '9bHbs2wYIzQBdujDQ/hU0u6ItERer3SUItZoxaSIxdrZ9eXFwVvXsT/g\n' +
48. '-----END CERTIFICATE-----\n' +
49. '-----BEGIN CERTIFICATE-----\n' +
50. 'MIIFDzCCA/egAwIBAgIQCxNitu5qnT6WiTDxbiB9OTANBgkqhkiG9w0BAQsFADBh\n' +
51. 'MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3\n' +
52. 'd3cuZGlnaWNlcnQuY29tMSAwHgYDVQQDExdEaWdpQ2VydCBHbG9iYWwgUm9vdCBD\n' +
53. 'QTAeFw0yMDAzMDQxMjA0NDBaFw0zMDAzMDQxMjA0NDBaMEQxCzAJBgNVBAYTAlVT\n' +
54. 'MRUwEwYDVQQKEwxEaWdpQ2VydCBJbmMxHjAcBgNVBAMTFUdlb1RydXN0IFJTQSBD\n' +
55. 'TiBDQSBHMjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBANA1OZJJtZUI\n' +
56. '7zj4qFHT79g+Otks4TEfmUEDhrNKBEEjb/i29GBfnpvFdT36azCg2VODJRSjIzFn\n' +
57. '4qADcc84EmfKiDEM97HFsQPp9RRkqxH5cB51EU2eBE9Ua95x+wQp/KSdCqITCQ/v\n' +
58. 'yvm3J4Upjl0wlW8wRCPCWcYw3pKClGRkNzVtI1KXnfpn7fG3N84n7wlBb9IGKJFa\n' +
59. 'c/6+hxvZx2qnfLsxdIKR0Q/biGoU6Z8Iy/R/p7GoPO8vamV090+QHEL5AdSzKtEh\n' +
60. 'U9vdvcuWjjLxVnaJLfj/6WoGZj8UWn3zFbEoTVaAfp2xqdzW7yRvi2r148m9ev7l\n' +
61. 'jDqHo8UX69sCAwEAAaOCAd4wggHaMB0GA1UdDgQWBBQkb5E/iYeHDjLCQBjfxUzr\n' +
62. 'T8hJMjAfBgNVHSMEGDAWgBQD3lA1VtFMu2bwo+IbG8OXsj3RVTAOBgNVHQ8BAf8E\n' +
63. 'BAMCAYYwHQYDVR0lBBYwFAYIKwYBBQUHAwEGCCsGAQUFBwMCMBIGA1UdEwEB/wQI\n' +
64. 'MAYBAf8CAQAwMwYIKwYBBQUHAQEEJzAlMCMGCCsGAQUFBzABhhdodHRwOi8vb2Nz\n' +
65. 'cC5kaWdpY2VydC5jbjBABgNVHR8EOTA3MDWgM6Axhi9odHRwOi8vY3JsLmRpZ2lj\n' +
66. 'ZXJ0LmNuL0RpZ2lDZXJ0R2xvYmFsUm9vdENBLmNybDCB3QYDVR0gBIHVMIHSMIHF\n' +
67. 'BglghkgBhv1sAQEwgbcwKAYIKwYBBQUHAgEWHGh0dHBzOi8vd3d3LmRpZ2ljZXJ0\n' +
68. 'LmNvbS9DUFMwgYoGCCsGAQUFBwICMH4MfEFueSB1c2Ugb2YgdGhpcyBDZXJ0aWZp\n' +
69. 'Y2F0ZSBjb25zdGl0dXRlcyBhY2NlcHRhbmNlIG9mIHRoZSBSZWx5aW5nIFBhcnR5\n' +
70. 'IEFncmVlbWVudCBsb2NhdGVkIGF0IGh0dHBzOi8vd3d3LmRpZ2ljZXJ0LmNvbS9y\n' +
71. 'cGEtdWEwCAYGZ4EMAQICMA0GCSqGSIb3DQEBCwUAA4IBAQCzkcXq0TN0oSn4UeXp\n' +
72. 'FBW7U8zrHBIhH9MXHNBp+Yy/yN19133UY05uuHXHaU2Uv0hxefckjPdkaX7ARso+\n' +
73. 'O3Ar6nf7YfBwCqSpqsNckKT7KKtf3Ot95wYFpKDa64jcRUfxzRWnmq12IVzczqHI\n' +
74. 'sIvUZQINw/UHSQcWekdUnMg58bQSHyTjwkj9jcX2RURxaVZkr15wxo/Z3Ydo2PVK\n' +
75. '3afEr0/vcuFvE7QeGXiI2DJdVt3JefatZ3rj4VTW2aUZwHGUiWWIUudBfQKR0JEp\n' +
76. 'lJ8MFaKDh4/A2VEJnXILu1iwvc1m3jCaPuzZKdoHM/1234bznJI2aAfhfIhoHw90\n' +
77. 'tPO+\n' +
78. '-----END CERTIFICATE-----\n';

80. // 证书链二进制数据，需业务自行赋值。
81. let encodingBlob: cert.EncodingBlob = {
82. data: stringToUint8Array(certChainData),
83. // 根据encodingData的格式进行赋值，支持FORMAT_PEM、FORMAT_DER和FORMAT_PKCS7。
84. encodingFormat: cert.EncodingFormat.FORMAT_PEM
85. };

87. async function certChainHashCode() {
88. let x509CertChain: cert.X509CertChain = {} as cert.X509CertChain;
89. try {
90. x509CertChain = await cert.createX509CertChain(encodingBlob);
91. console.info('createX509CertChain success');
92. console.info('hashCode success: ' + x509CertChain.hashCode());
93. } catch (error) {
94. let e: BusinessError = error as BusinessError;
95. console.error('createX509CertChain failed, errCode: ' + e.code + ', errMsg: ' + e.message);
96. }
97. }
```

## cert.generateCsr18+

支持设备PhonePC/2in1TabletTVWearable

generateCsr(keyInfo: PrivateKeyInfo, config: CsrGenerationConfig): string | Uint8Array

表示使用指定的RSA私钥，传入主体、扩展、摘要算法、输出格式等配置参数去生成CSR。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyInfo | [PrivateKeyInfo](js-apis-cert.md#privatekeyinfo18) | 是 | 包含私钥跟口令的配置参数。 |
| config | [CsrGenerationConfig](js-apis-cert.md#csrgenerationconfig18) | 是 | 包含生成CSR的配置参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | Uint8Array | 表示生成的CSR数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030008 | maybe wrong password. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function createCsrTest() {
5. let nameStr = '/CN=John Doe/OU=IT Department/O=ACME Inc./L=San Francisco/ST=California/C=US/CN=ALN C/CN=XTS';
6. let prikeyEnstr: string =
7. '-----BEGIN RSA PRIVATE KEY-----\n'                                  +
8. 'Proc-Type: 4,ENCRYPTED\n'                                           +
9. 'DEK-Info: AES-128-CBC,B5FFA3AEEE7176106FDDB0988B532F07\n\n'         +
10. 't3zNRGKp5X4BNkcsYATad/Le+94yMIX9CoNAGsBIDzQw+773UMGIoeGEYVlXWc8x\n' +
11. 'N1XWDinn4ytWw9x9OfUYgmNnrdkWRSaIuw+SpQfBgJip+MsNERYOHZ5TYWTR8n3k\n' +
12. '7/jHY8eCgTsP3hbNtyaePIrtbTLZGZAHG1YWY5UmLaYoI1O6/Vvobx72lx3b43Tx\n' +
13. '4j5lkknpLl85fcs1s4TYMOd8vEwhdpouR4VY8kfRSm44WQLtGXrce0An3MG3pXyZ\n' +
14. 'GhpmJyTcg0epTEYVzglENlBJrBVDL+bJ8uvHGH4tmeQb77e6ILXoxZntM7zQMMFo\n' +
15. 'A7dilqO6FBxu20n2TidVGCa0Yn+DZLpry2OdwVUC2nXyCHCehr3jAZz6k20FWg5B\n' +
16. 'EsU16yOIB+bp9BUKdTpJVtc/pmZJtnlA9pSCUVmWdltOsjjxkE94wfAUOYhO3Mvz\n' +
17. 'gF9KR1/bdAbLw4t7bGeuyV4N2iYr83FodLLXpupM6Qfb51+HVgHvm2aaHv2Q4sf3\n' +
18. 'poCVTNlegoVV9x3+7HqXY6MjlG8aU6LcWqH34ySqRBQrKL1PuDzQSY5/RmP7PUhG\n' +
19. 'ym4l6KbEaRC2H/XS2qKa4VCMgBCgA0hoiw4s48Xd4h2GUTuxLM9wGyW89OEaHky7\n' +
20. 'VE7t3O9a2zhkRTYDDYQ8QCycKhNrsKySyItRUWn/w2lXvuKM7PpAzYH7Ey3W1eZG\n' +
21. 'PyyeGG9exjpdIvD3tx5Hl/OWwBkW1DAzO40gT6sdD5FXzRv4fCHuCrIow5QMLF4T\n' +
22. 'd5Y4a6q13V4O5b73T5INmKl8rEbPGIw7WLR7BNj05QuzNcn5kA1aBFIJqsxQv46l\n' +
23. '-----END RSA PRIVATE KEY-----\n';
24. let priKeyInfo: cert.PrivateKeyInfo = {
25. key: prikeyEnstr,
26. password : "123abc"
27. }
28. let keyUsage: cert.CsrAttribute = {
29. type: "keyUsage",
30. value: "digitalSignature, keyEncipherment"
31. };

33. let challengePassword: cert.CsrAttribute = {
34. type:"challengePassword",
35. value: "123456"
36. };
37. let attribute: cert.CsrAttribute[] = [
38. keyUsage,challengePassword
39. ];
40. try {
41. let data = await cert.createX500DistinguishedName(nameStr);
42. console.info('createX500DistinguishedName success' + data.getName("CN").toString());
43. let conf: cert.CsrGenerationConfig = {
44. subject: data,
45. mdName: "SHA256",
46. outFormat: cert.EncodingBaseFormat.PEM,
47. attributes: attribute
48. }
49. try {
50. let csrStr = cert.generateCsr(priKeyInfo, conf)
51. console.info('generateCsr success return str is' + csrStr.toString())
52. } catch (error) {
53. let e: BusinessError = error as BusinessError;
54. console.error('generateCsr failed, errCode: ' + e.code + ', errMsg: ' + e.message);
55. }
56. } catch (error) {
57. let e: BusinessError = error as BusinessError;
58. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
59. }
60. }
```

## cert.createX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

createX500DistinguishedName(nameStr: string): Promise<X500DistinguishedName>

表示使用字符串格式的名称创建X500DistinguishedName对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nameStr | string | 是 | X509定义的string类型的Name字符串格式数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[X500DistinguishedName](js-apis-cert.md#x500distinguishedname12)> | 表示X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. // string转Uint8Array。
5. function stringToUint8Array(str: string): Uint8Array {
6. let arr: Array<number> = [];
7. for (let i = 0, j = str.length; i < j; i++) {
8. arr.push(str.charCodeAt(i));
9. }
10. return new Uint8Array(arr);
11. }

13. let nameStr = '/CN=John Doe/OU=IT Department/O=ACME Inc./L=San Francisco/ST=California/C=US/CN=ALN C/CN=XTS';
14. async function createX500DistinguishedName() {
15. try {
16. cert.createX500DistinguishedName(nameStr)
17. .then((data) => {
18. console.info('createX500DistinguishedName success');
19. })
20. .catch((err: BusinessError) => {
21. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
22. })
23. } catch (error) {
24. let e: BusinessError = error as BusinessError;
25. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
26. }
27. }
```

## cert.createX500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

createX500DistinguishedName(nameDer: Uint8Array): Promise<X500DistinguishedName>

表示使用DER格式的名称创建X500DistinguishedName对象，使用Promise方式异步返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nameDer | Uint8Array | 是 | X509定义的Uint8Array类型的DER格式数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[X500DistinguishedName](js-apis-cert.md#x500distinguishedname12)> | 表示X509的可分辨对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030002 | the certificate signature verification failed. |
| 19030003 | the certificate has not taken effect. |
| 19030004 | the certificate has expired. |
| 19030005 | failed to obtain the certificate issuer. |
| 19030006 | the key cannot be used for signing a certificate. |
| 19030007 | the key cannot be used for digital signature. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let nameDer = new Uint8Array([48,41,49,11,48,9,6,3,85,4,3,12,2,67,65,49,13,48,11,6,3,85,4,10,12,4,116,101,115,116,49,11,48,9,6,3,85,4,6,19,2,67,78]);
5. async function createX500DistinguishedName() {
6. try {
7. cert.createX500DistinguishedName(nameDer)
8. .then((data) => {
9. console.info('createX500DistinguishedName success');
10. })
11. .catch((err: BusinessError) => {
12. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
13. })
14. } catch (error) {
15. let e: BusinessError = error as BusinessError;
16. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
17. }
18. }
```

## X500DistinguishedName12+

支持设备PhonePC/2in1TabletTVWearable

X509定义的Name类型的对象。

### getName12+

支持设备PhonePC/2in1TabletTVWearable

getName(): string

获取可分辨名的字符串。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 可分辨名的字符串。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let nameDer = new Uint8Array([48,41,49,11,48,9,6,3,85,4,3,12,2,67,65,49,13,48,11,6,3,85,4,10,12,4,116,101,115,116,49,11,48,9,6,3,85,4,6,19,2,67,78]);
5. async function getName() {
6. try {
7. cert.createX500DistinguishedName(nameDer)
8. .then((data) => {
9. console.info('createX500DistinguishedName success');
10. console.info('createX500DistinguishedName getName: ' + data.getName());
11. })
12. .catch((err: BusinessError) => {
13. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
14. })
15. } catch (error) {
16. let e: BusinessError = error as BusinessError;
17. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
18. }
19. }
```

### getName12+

支持设备PhonePC/2in1TabletTVWearable

getName(type: string): Array<string>

按类型获取可分辨名的字符串。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 指定类型的名称。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Array<string> | 可分辨名的字符串数组。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let nameStr = '/CN=Example CA/OU=test cert/O=test/L=XA/ST=SX/C=CN/CN=RSA CA/CN=XTS';
5. async function getName() {
6. try {
7. cert.createX500DistinguishedName(nameStr)
8. .then((data) => {
9. console.info('createX500DistinguishedName success');
10. console.info('createX500DistinguishedName getName: ' + data.getName("CN"));
11. })
12. .catch((err: BusinessError) => {
13. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
14. })
15. } catch (error) {
16. let e: BusinessError = error as BusinessError;
17. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
18. }
19. }
```

### getName20+

支持设备PhonePC/2in1TabletTVWearable

getName(encodingType: EncodingType): string

根据指定的编码类型获取可分辨名的字符串。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| encodingType | [EncodingType](js-apis-cert.md#encodingtype12) | 是 | 表示编码类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| string | 表示可分辨名的字符串，使用逗号分隔相对可分辨名称。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19020003 | parameter check failed. Possible causes:  1. The value of encodingType is not in the EncodingType enumeration range. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let nameStr = '/CN=陕西@西安/OU=IT Department/O=ACME Inc./L=San Francisco/ST=California/C=US/CN=ALN C/CN=XTS';
5. async function getName() {
6. try {
7. cert.createX500DistinguishedName(nameStr)
8. .then((data) => {
9. console.info('createX500DistinguishedName success');
10. console.info('createX500DistinguishedName getName: ' + data.getName(cert.EncodingType.ENCODING_UTF8));
11. })
12. .catch((err: BusinessError) => {
13. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
14. })
15. } catch (error) {
16. let e: BusinessError = error as BusinessError;
17. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
18. }
19. }
```

### getEncoded12+

支持设备PhonePC/2in1TabletTVWearable

getEncoded(): EncodingBlob

获取X509证书扩展域的数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [EncodingBlob](js-apis-cert.md#encodingblob) | X509证书序列化数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let nameStr = '/CN=Example CA/OU=test cert/O=test/L=XA/ST=SX/C=CN/CN=RSA CA/CN=XTS';
5. async function getEncoded() {
6. try {
7. cert.createX500DistinguishedName(nameStr)
8. .then((data) => {
9. console.info('createX500DistinguishedName success');
10. let encodingBlobData = data.getEncoded();
11. })
12. .catch((err: BusinessError) => {
13. console.error('createX500DistinguishedName catch, errCode: ' + err.code + ', errMsg: ' + err.message);
14. })
15. } catch (error) {
16. let e: BusinessError = error as BusinessError;
17. console.error('createX500DistinguishedName catch, errCode: ' + e.code + ', errMsg: ' + e.message);
18. }
19. }
```

## cert.createCmsGenerator18+

支持设备PhonePC/2in1TabletTVWearable

createCmsGenerator(contentType: CmsContentType): CmsGenerator

表示创建CmsGenerator对象。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| contentType | [CmsContentType](js-apis-cert.md#cmscontenttype18) | 是 | 指定CMS内容类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [CmsGenerator](js-apis-cert.md#cmsgenerator18) | CmsGenerator对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let certData = '-----BEGIN CERTIFICATE-----\n' +
5. 'MIICXjCCAcegAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMEgxCzAJBgNVBAYT\n' +
6. 'AkNOMQwwCgYDVQQIDANzaGExDTALBgNVBAcMBHhpYW4xDTALBgNVBAoMBHRlc3Qx\n' +
7. 'DTALBgNVBAMMBHRlc3QwHhcNMjQxMTIyMDkwNTIyWhcNMzQxMTIwMDkwNTIyWjBI\n' +
8. 'MQswCQYDVQQGEwJDTjEMMAoGA1UECAwDc2hhMQ0wCwYDVQQHDAR4aWFuMQ0wCwYD\n' +
9. 'VQQKDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCB\n' +
10. 'iQKBgQC6nCZTM16Rk2c4P/hwfVm++jqe6GCA/PXXGe4YL218q1dTKMHBGEw8kXi0\n' +
11. 'XLDcyyC2yUn8ywN2QSyly6ke9EE6PGfZywStLp4g2PTTWB04sS3aXT2y+fToiTXQ\n' +
12. '3AxfFYRpB+EgSdSCkJs6jKXVwbzu54kEtQTfs8UdBQ9nVKaJLwIDAQABo1MwUTAd\n' +
13. 'BgNVHQ4EFgQU6QXnt1smb2HRSO/2zuRQnz/SDxowHwYDVR0jBBgwFoAU6QXnt1sm\n' +
14. 'b2HRSO/2zuRQnz/SDxowDwYDVR0TAQH/BAUwAwEB/zANBgkqhkiG9w0BAQsFAAOB\n' +
15. 'gQBPR/+5xzFG1XlTdgwWVvqVxvhGUkbMTGW0IviJ+jbKsi57vnVsOtFzEA6y+bYx\n' +
16. 'xG/kEOcwLtzeVHOQA+ZU5SVcc+qc0dfFiWjL2PSAG4bpqSTjujpuUk+g8ugixbG1\n' +
17. 'a26pkDJhNeB/E3eBIbeydSY0A/dIGb6vbGo6BSq2KvnWAA==\n' +
18. '-----END CERTIFICATE-----\n';

20. // string转Uint8Array
21. function stringToUint8Array(str: string): Uint8Array {
22. let arr: Array<number> = [];
23. for (let i = 0, j = str.length; i < j; i++) {
24. arr.push(str.charCodeAt(i));
25. }
26. return new Uint8Array(arr);
27. }

29. function testcreateCmsGenerator() {
30. let certEncodingBlob: cert.EncodingBlob = {
31. data: stringToUint8Array(certData),
32. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
33. encodingFormat: cert.EncodingFormat.FORMAT_PEM
34. };
35. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
36. if (error) {
37. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. } else {
39. try {
40. let cmsContentType = cert.CmsContentType.SIGNED_DATA;
41. let cmsGenerator = cert.createCmsGenerator(cmsContentType);
42. console.info('testcreateCmsGenerator createCmsGenerator success.');
43. } catch (err) {
44. let e: BusinessError = err as BusinessError;
45. console.error('createCmsGenerator failed, errCode: ' + e.code + ', errMsg: ' + e.message);
46. }
47. }
48. });
49. }
```

## CmsGenerator18+

支持设备PhonePC/2in1TabletTVWearable

CmsGenerator对象用于生成CMS（Cryptographic Message Syntax）格式的消息。

说明

PKCS#7是用于存储签名或加密数据的标准语法。注意CMS是PKCS#7的扩展，PKCS#7支持的数据类型包括数据、签名数据、信封数据、

签名和信封数据、摘要数据、加密数据。常用于保护数据的完整性和机密性。

### addSigner18+

支持设备PhonePC/2in1TabletTVWearable

addSigner(cert: X509Cert, keyInfo: PrivateKeyInfo, config: CmsSignerConfig): void;

用于添加签名者信息。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 指定X509证书。 |
| keyInfo | [PrivateKeyInfo](js-apis-cert.md#privatekeyinfo18) | 是 | 指定私钥信息。 |
| config | [CmsSignerConfig](js-apis-cert.md#cmssignerconfig18) | 是 | 指定签名者选项。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |
| 19030008 | maybe wrong password. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let certData = '-----BEGIN CERTIFICATE-----\n' +
5. 'MIICXjCCAcegAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMEgxCzAJBgNVBAYT\n' +
6. 'AkNOMQwwCgYDVQQIDANzaGExDTALBgNVBAcMBHhpYW4xDTALBgNVBAoMBHRlc3Qx\n' +
7. 'DTALBgNVBAMMBHRlc3QwHhcNMjQxMTIyMDkwNTIyWhcNMzQxMTIwMDkwNTIyWjBI\n' +
8. 'MQswCQYDVQQGEwJDTjEMMAoGA1UECAwDc2hhMQ0wCwYDVQQHDAR4aWFuMQ0wCwYD\n' +
9. 'VQQKDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCB\n' +
10. 'iQKBgQC6nCZTM16Rk2c4P/hwfVm++jqe6GCA/PXXGe4YL218q1dTKMHBGEw8kXi0\n' +
11. 'XLDcyyC2yUn8ywN2QSyly6ke9EE6PGfZywStLp4g2PTTWB04sS3aXT2y+fToiTXQ\n' +
12. '3AxfFYRpB+EgSdSCkJs6jKXVwbzu54kEtQTfs8UdBQ9nVKaJLwIDAQABo1MwUTAd\n' +
13. 'BgNVHQ4EFgQU6QXnt1smb2HRSO/2zuRQnz/SDxowHwYDVR0jBBgwFoAU6QXnt1sm\n' +
14. 'b2HRSO/2zuRQnz/SDxowDwYDVR0TAQH/BAUwAwEB/zANBgkqhkiG9w0BAQsFAAOB\n' +
15. 'gQBPR/+5xzFG1XlTdgwWVvqVxvhGUkbMTGW0IviJ+jbKsi57vnVsOtFzEA6y+bYx\n' +
16. 'xG/kEOcwLtzeVHOQA+ZU5SVcc+qc0dfFiWjL2PSAG4bpqSTjujpuUk+g8ugixbG1\n' +
17. 'a26pkDJhNeB/E3eBIbeydSY0A/dIGb6vbGo6BSq2KvnWAA==\n' +
18. '-----END CERTIFICATE-----\n';

20. let rsaStr1024: string  =
21. '-----BEGIN RSA PRIVATE KEY-----\n' +
22. 'Proc-Type: 4,ENCRYPTED\n' +
23. 'DEK-Info: DES-EDE3-CBC,DB0AC6E3BEE16420\n\n' +
24. '1N5xykdckthZnswMV7blxXm2RCqe/OByBfMwFI7JoXR8STtMiStd4xA3W405k1Ma\n' +
25. 'ExpsHgWwZaS23x+sQ1sL1dsqIPMrw1Vr+KrL20vQcCVjXPpGKauafVbtcWQ1r2PZ\n' +
26. 'QJ4KWP6FhUp+sGt2ItODW3dK+1GdqL22ZtANrgFzS42Wh8FSn0UMCf6RG62DK62J\n' +
27. 'z2jtf4XaorrGSjdTeY+fyyGfSyKidIMMBe+IXwlhCgAe7aHSaqXtMsv+BibB7PJ3\n' +
28. 'XmEp1D/0ptL3r46txyYcuy8jSNCkW8er93KKnlRN6KbuYZPvPNncWkzZBzV17t5d\n' +
29. 'QgtvVh32AKgqk5jm8YVnspOFiPrbrK9UN3IW15juFkfnhriM3IrKap4/kW+tfawZ\n' +
30. 'DmHkSyl8xqFK413Rv0UvYBTjOcGbs2BSJYEvp8CIjtA17SvLmNw70K2nXWuQYutY\n' +
31. '+HyucPtHfEqUPQRzWTAMMntTru77u7dxo2WMMMxOtMJO5h7MAnZH9bAFiuO3ewcY\n' +
32. 'eEePg10d8Owcfh9G6kc0HIGT9MMLMi0mTXhpoQTuWPYuSx6uUZL1fsp1x2fuM0qn\n' +
33. 'bdf3+UnATYUu4tgvBHrMV7405Y6Y3PnqOFxVMeAHeOTo6UThtJ10mfeCPXGcUaHo\n' +
34. 'P5enw7h4145cha3+S4hNrUwj3skrtavld7tY74p4DvgZSlCMF3JAm3DhpnEMVcYP\n' +
35. 'Y6TkSevvxOpBvEHE41Y4VBCBwd9clcixI6cSBJKPUU4A/sc/kkNdGFcbzLQCg/zR\n' +
36. '1m7YmBROb2qy4w3lv/uwVnPGLg/YV465irRaN3hgz7/1lm8STKQhmQ==\n' +
37. '-----END RSA PRIVATE KEY-----\n';

39. // string转Uint8Array。
40. function stringToUint8Array(str: string): Uint8Array {
41. let arr: Array<number> = [];
42. for (let i = 0, j = str.length; i < j; i++) {
43. arr.push(str.charCodeAt(i));
44. }
45. return new Uint8Array(arr);
46. }

48. function testAddSigner() {
49. let certEncodingBlob: cert.EncodingBlob = {
50. data: stringToUint8Array(certData),
51. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
52. encodingFormat: cert.EncodingFormat.FORMAT_PEM
53. };
54. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
55. if (error) {
56. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
57. } else {
58. try {
59. let cmsContentType = cert.CmsContentType.SIGNED_DATA;
60. let cmsGenerator = cert.createCmsGenerator(cmsContentType);
61. console.info('testAddSigner createCmsGenerator success.');
62. let privateKeyInfo: cert.PrivateKeyInfo = {
63. key: rsaStr1024,
64. password: '123456'
65. };
66. // addCert设置为true时，第二次addSigner增加相同的证书，会报错。
67. let config: cert.CmsSignerConfig = {
68. mdName:'SHA256',
69. addCert:false,
70. addAttr:false,
71. addSmimeCapAttr:false
72. }
73. cmsGenerator.addSigner(x509Cert, privateKeyInfo, config);
74. console.info('testAddSigner addSigner success.');
75. } catch (err) {
76. let e: BusinessError = err as BusinessError;
77. console.error('testAddSigner failed, errCode: ' + e.code + ', errMsg: ' + e.message);
78. }
79. }
80. });
81. }
```

### addCert18+

支持设备PhonePC/2in1TabletTVWearable

addCert(cert: X509Cert): void

用于添加证书，例如签名证书的颁发者证书。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cert | [X509Cert](js-apis-cert.md#x509cert) | 是 | 要添加的X509证书。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let certData = '-----BEGIN CERTIFICATE-----\n' +
5. 'MIICXjCCAcegAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMEgxCzAJBgNVBAYT\n' +
6. 'AkNOMQwwCgYDVQQIDANzaGExDTALBgNVBAcMBHhpYW4xDTALBgNVBAoMBHRlc3Qx\n' +
7. 'DTALBgNVBAMMBHRlc3QwHhcNMjQxMTIyMDkwNTIyWhcNMzQxMTIwMDkwNTIyWjBI\n' +
8. 'MQswCQYDVQQGEwJDTjEMMAoGA1UECAwDc2hhMQ0wCwYDVQQHDAR4aWFuMQ0wCwYD\n' +
9. 'VQQKDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCB\n' +
10. 'iQKBgQC6nCZTM16Rk2c4P/hwfVm++jqe6GCA/PXXGe4YL218q1dTKMHBGEw8kXi0\n' +
11. 'XLDcyyC2yUn8ywN2QSyly6ke9EE6PGfZywStLp4g2PTTWB04sS3aXT2y+fToiTXQ\n' +
12. '3AxfFYRpB+EgSdSCkJs6jKXVwbzu54kEtQTfs8UdBQ9nVKaJLwIDAQABo1MwUTAd\n' +
13. 'BgNVHQ4EFgQU6QXnt1smb2HRSO/2zuRQnz/SDxowHwYDVR0jBBgwFoAU6QXnt1sm\n' +
14. 'b2HRSO/2zuRQnz/SDxowDwYDVR0TAQH/BAUwAwEB/zANBgkqhkiG9w0BAQsFAAOB\n' +
15. 'gQBPR/+5xzFG1XlTdgwWVvqVxvhGUkbMTGW0IviJ+jbKsi57vnVsOtFzEA6y+bYx\n' +
16. 'xG/kEOcwLtzeVHOQA+ZU5SVcc+qc0dfFiWjL2PSAG4bpqSTjujpuUk+g8ugixbG1\n' +
17. 'a26pkDJhNeB/E3eBIbeydSY0A/dIGb6vbGo6BSq2KvnWAA==\n' +
18. '-----END CERTIFICATE-----\n';

20. // string转Uint8Array。
21. function stringToUint8Array(str: string): Uint8Array {
22. let arr: Array<number> = [];
23. for (let i = 0, j = str.length; i < j; i++) {
24. arr.push(str.charCodeAt(i));
25. }
26. return new Uint8Array(arr);
27. }

29. function testAddCert() {
30. let certEncodingBlob: cert.EncodingBlob = {
31. data: stringToUint8Array(certData),
32. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
33. encodingFormat: cert.EncodingFormat.FORMAT_PEM
34. };
35. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
36. if (error) {
37. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
38. } else {
39. try {
40. let cmsContentType = cert.CmsContentType.SIGNED_DATA;
41. let cmsGenerator = cert.createCmsGenerator(cmsContentType);
42. console.info('testAddCert createCmsGenerator success.');
43. // 第二次addCert增加相同的证书，会报错。
44. cmsGenerator.addCert(x509Cert);
45. console.info('testAddCert addCert success.');
46. } catch (err) {
47. let e: BusinessError = err as BusinessError;
48. console.error('testAddCert failed, errCode: ' + e.code + ', errMsg: ' + e.message);
49. }
50. }
51. });
52. }
```

### doFinal18+

支持设备PhonePC/2in1TabletTVWearable

doFinal(data: Uint8Array, options?: CmsGeneratorOptions): Promise<Uint8Array | string>

用于获取Cms最终数据，例如Cms签名数据。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | Uint8Array | 是 | Cms操作的内容。 |
| options | [CmsGeneratorOptions](js-apis-cert.md#cmsgeneratoroptions18) | 否 | Cms操作的配置选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Uint8Array | string> | 返回Cms最终数据的Promise。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let certData = '-----BEGIN CERTIFICATE-----\n' +
5. 'MIICXjCCAcegAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMEgxCzAJBgNVBAYT\n' +
6. 'AkNOMQwwCgYDVQQIDANzaGExDTALBgNVBAcMBHhpYW4xDTALBgNVBAoMBHRlc3Qx\n' +
7. 'DTALBgNVBAMMBHRlc3QwHhcNMjQxMTIyMDkwNTIyWhcNMzQxMTIwMDkwNTIyWjBI\n' +
8. 'MQswCQYDVQQGEwJDTjEMMAoGA1UECAwDc2hhMQ0wCwYDVQQHDAR4aWFuMQ0wCwYD\n' +
9. 'VQQKDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCB\n' +
10. 'iQKBgQC6nCZTM16Rk2c4P/hwfVm++jqe6GCA/PXXGe4YL218q1dTKMHBGEw8kXi0\n' +
11. 'XLDcyyC2yUn8ywN2QSyly6ke9EE6PGfZywStLp4g2PTTWB04sS3aXT2y+fToiTXQ\n' +
12. '3AxfFYRpB+EgSdSCkJs6jKXVwbzu54kEtQTfs8UdBQ9nVKaJLwIDAQABo1MwUTAd\n' +
13. 'BgNVHQ4EFgQU6QXnt1smb2HRSO/2zuRQnz/SDxowHwYDVR0jBBgwFoAU6QXnt1sm\n' +
14. 'b2HRSO/2zuRQnz/SDxowDwYDVR0TAQH/BAUwAwEB/zANBgkqhkiG9w0BAQsFAAOB\n' +
15. 'gQBPR/+5xzFG1XlTdgwWVvqVxvhGUkbMTGW0IviJ+jbKsi57vnVsOtFzEA6y+bYx\n' +
16. 'xG/kEOcwLtzeVHOQA+ZU5SVcc+qc0dfFiWjL2PSAG4bpqSTjujpuUk+g8ugixbG1\n' +
17. 'a26pkDJhNeB/E3eBIbeydSY0A/dIGb6vbGo6BSq2KvnWAA==\n' +
18. '-----END CERTIFICATE-----\n';

20. let rsaStr1024: string  =
21. '-----BEGIN RSA PRIVATE KEY-----\n' +
22. 'Proc-Type: 4,ENCRYPTED\n' +
23. 'DEK-Info: DES-EDE3-CBC,DB0AC6E3BEE16420\n\n' +
24. '1N5xykdckthZnswMV7blxXm2RCqe/OByBfMwFI7JoXR8STtMiStd4xA3W405k1Ma\n' +
25. 'ExpsHgWwZaS23x+sQ1sL1dsqIPMrw1Vr+KrL20vQcCVjXPpGKauafVbtcWQ1r2PZ\n' +
26. 'QJ4KWP6FhUp+sGt2ItODW3dK+1GdqL22ZtANrgFzS42Wh8FSn0UMCf6RG62DK62J\n' +
27. 'z2jtf4XaorrGSjdTeY+fyyGfSyKidIMMBe+IXwlhCgAe7aHSaqXtMsv+BibB7PJ3\n' +
28. 'XmEp1D/0ptL3r46txyYcuy8jSNCkW8er93KKnlRN6KbuYZPvPNncWkzZBzV17t5d\n' +
29. 'QgtvVh32AKgqk5jm8YVnspOFiPrbrK9UN3IW15juFkfnhriM3IrKap4/kW+tfawZ\n' +
30. 'DmHkSyl8xqFK413Rv0UvYBTjOcGbs2BSJYEvp8CIjtA17SvLmNw70K2nXWuQYutY\n' +
31. '+HyucPtHfEqUPQRzWTAMMntTru77u7dxo2WMMMxOtMJO5h7MAnZH9bAFiuO3ewcY\n' +
32. 'eEePg10d8Owcfh9G6kc0HIGT9MMLMi0mTXhpoQTuWPYuSx6uUZL1fsp1x2fuM0qn\n' +
33. 'bdf3+UnATYUu4tgvBHrMV7405Y6Y3PnqOFxVMeAHeOTo6UThtJ10mfeCPXGcUaHo\n' +
34. 'P5enw7h4145cha3+S4hNrUwj3skrtavld7tY74p4DvgZSlCMF3JAm3DhpnEMVcYP\n' +
35. 'Y6TkSevvxOpBvEHE41Y4VBCBwd9clcixI6cSBJKPUU4A/sc/kkNdGFcbzLQCg/zR\n' +
36. '1m7YmBROb2qy4w3lv/uwVnPGLg/YV465irRaN3hgz7/1lm8STKQhmQ==\n' +
37. '-----END RSA PRIVATE KEY-----\n';

39. // string转Uint8Array。
40. function stringToUint8Array(str: string): Uint8Array {
41. let arr: Array<number> = [];
42. for (let i = 0, j = str.length; i < j; i++) {
43. arr.push(str.charCodeAt(i));
44. }
45. return new Uint8Array(arr);
46. }

48. async function testDoFinalByPromise() {
49. let certEncodingBlob: cert.EncodingBlob = {
50. data: stringToUint8Array(certData),
51. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
52. encodingFormat: cert.EncodingFormat.FORMAT_PEM
53. };
54. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
55. if (error) {
56. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
57. } else {
58. try {
59. let cmsContentType = cert.CmsContentType.SIGNED_DATA;
60. let cmsGenerator = cert.createCmsGenerator(cmsContentType);
61. console.info('testDoFinalByPromise createCmsGenerator success.');
62. let privateKeyInfo: cert.PrivateKeyInfo = {
63. key: rsaStr1024,
64. password: '123456'
65. };
66. // addCert设置为true时，第二次addSigner或者addCert增加相同的证书，会报错。
67. let config: cert.CmsSignerConfig = {
68. mdName:'SHA256',
69. addCert:false,
70. addAttr:true,
71. addSmimeCapAttr:true
72. }
73. cmsGenerator.addSigner(x509Cert, privateKeyInfo, config);
74. console.info('testDoFinalByPromise addSigner success.');
75. cmsGenerator.addCert(x509Cert);
76. console.info('testDoFinalByPromise addCert success.');
77. let content = new Uint8Array([1,2,3,4]);
78. let optionsFinal: cert.CmsGeneratorOptions = {
79. contentDataFormat : cert.CmsContentDataFormat.BINARY,
80. outFormat : cert.CmsFormat.PEM,
81. isDetached : true
82. };
83. cmsGenerator.doFinal(content, optionsFinal).then(result => {
84. console.info('testDoFinalByPromise doFinal success, result = %s', result);
85. }).catch((error: BusinessError) => {
86. console.error('testDoFinalByPromise failed, errCode: ' + error.code + ', errMsg: ' + error.message);
87. });
88. } catch (err) {
89. let e: BusinessError = err as BusinessError;
90. console.error('testDoFinalByPromise failed, errCode: ' + e.code + ', errMsg: ' + e.message);
91. }
92. }
93. });
94. }
```

### doFinalSync18+

支持设备PhonePC/2in1TabletTVWearable

doFinalSync(data: Uint8Array, options?: CmsGeneratorOptions): Uint8Array | string

用于获取Cms最终数据，例如Cms签名数据（同步方法）。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Security.Cert

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | Uint8Array | 是 | Cms操作的内容。 |
| options | [CmsGeneratorOptions](js-apis-cert.md#cmsgeneratoroptions18) | 否 | Cms操作的配置选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Uint8Array | string | 返回Cms最终数据。 |

**错误码：**

以下错误码的详细介绍请参见[证书错误码](errorcode-cert.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid parameters. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types;  3. Parameter verification failed. |
| 19020001 | memory malloc failed. |
| 19020002 | runtime error. Possible causes:  1. Memory copy failed;  2. A null pointer occurs inside the system;  3. Failed to convert parameters between ArkTS and C. |
| 19030001 | crypto operation error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { cert } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let certData = '-----BEGIN CERTIFICATE-----\n' +
5. 'MIICXjCCAcegAwIBAgIGAXKnJjrAMA0GCSqGSIb3DQEBCwUAMEgxCzAJBgNVBAYT\n' +
6. 'AkNOMQwwCgYDVQQIDANzaGExDTALBgNVBAcMBHhpYW4xDTALBgNVBAoMBHRlc3Qx\n' +
7. 'DTALBgNVBAMMBHRlc3QwHhcNMjQxMTIyMDkwNTIyWhcNMzQxMTIwMDkwNTIyWjBI\n' +
8. 'MQswCQYDVQQGEwJDTjEMMAoGA1UECAwDc2hhMQ0wCwYDVQQHDAR4aWFuMQ0wCwYD\n' +
9. 'VQQKDAR0ZXN0MQ0wCwYDVQQDDAR0ZXN0MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCB\n' +
10. 'iQKBgQC6nCZTM16Rk2c4P/hwfVm++jqe6GCA/PXXGe4YL218q1dTKMHBGEw8kXi0\n' +
11. 'XLDcyyC2yUn8ywN2QSyly6ke9EE6PGfZywStLp4g2PTTWB04sS3aXT2y+fToiTXQ\n' +
12. '3AxfFYRpB+EgSdSCkJs6jKXVwbzu54kEtQTfs8UdBQ9nVKaJLwIDAQABo1MwUTAd\n' +
13. 'BgNVHQ4EFgQU6QXnt1smb2HRSO/2zuRQnz/SDxowHwYDVR0jBBgwFoAU6QXnt1sm\n' +
14. 'b2HRSO/2zuRQnz/SDxowDwYDVR0TAQH/BAUwAwEB/zANBgkqhkiG9w0BAQsFAAOB\n' +
15. 'gQBPR/+5xzFG1XlTdgwWVvqVxvhGUkbMTGW0IviJ+jbKsi57vnVsOtFzEA6y+bYx\n' +
16. 'xG/kEOcwLtzeVHOQA+ZU5SVcc+qc0dfFiWjL2PSAG4bpqSTjujpuUk+g8ugixbG1\n' +
17. 'a26pkDJhNeB/E3eBIbeydSY0A/dIGb6vbGo6BSq2KvnWAA==\n' +
18. '-----END CERTIFICATE-----\n';

20. let rsaStr1024: string  =
21. '-----BEGIN RSA PRIVATE KEY-----\n' +
22. 'Proc-Type: 4,ENCRYPTED\n' +
23. 'DEK-Info: DES-EDE3-CBC,DB0AC6E3BEE16420\n\n' +
24. '1N5xykdckthZnswMV7blxXm2RCqe/OByBfMwFI7JoXR8STtMiStd4xA3W405k1Ma\n' +
25. 'ExpsHgWwZaS23x+sQ1sL1dsqIPMrw1Vr+KrL20vQcCVjXPpGKauafVbtcWQ1r2PZ\n' +
26. 'QJ4KWP6FhUp+sGt2ItODW3dK+1GdqL22ZtANrgFzS42Wh8FSn0UMCf6RG62DK62J\n' +
27. 'z2jtf4XaorrGSjdTeY+fyyGfSyKidIMMBe+IXwlhCgAe7aHSaqXtMsv+BibB7PJ3\n' +
28. 'XmEp1D/0ptL3r46txyYcuy8jSNCkW8er93KKnlRN6KbuYZPvPNncWkzZBzV17t5d\n' +
29. 'QgtvVh32AKgqk5jm8YVnspOFiPrbrK9UN3IW15juFkfnhriM3IrKap4/kW+tfawZ\n' +
30. 'DmHkSyl8xqFK413Rv0UvYBTjOcGbs2BSJYEvp8CIjtA17SvLmNw70K2nXWuQYutY\n' +
31. '+HyucPtHfEqUPQRzWTAMMntTru77u7dxo2WMMMxOtMJO5h7MAnZH9bAFiuO3ewcY\n' +
32. 'eEePg10d8Owcfh9G6kc0HIGT9MMLMi0mTXhpoQTuWPYuSx6uUZL1fsp1x2fuM0qn\n' +
33. 'bdf3+UnATYUu4tgvBHrMV7405Y6Y3PnqOFxVMeAHeOTo6UThtJ10mfeCPXGcUaHo\n' +
34. 'P5enw7h4145cha3+S4hNrUwj3skrtavld7tY74p4DvgZSlCMF3JAm3DhpnEMVcYP\n' +
35. 'Y6TkSevvxOpBvEHE41Y4VBCBwd9clcixI6cSBJKPUU4A/sc/kkNdGFcbzLQCg/zR\n' +
36. '1m7YmBROb2qy4w3lv/uwVnPGLg/YV465irRaN3hgz7/1lm8STKQhmQ==\n' +
37. '-----END RSA PRIVATE KEY-----\n';

39. // string转Uint8Array。
40. function stringToUint8Array(str: string): Uint8Array {
41. let arr: Array<number> = [];
42. for (let i = 0, j = str.length; i < j; i++) {
43. arr.push(str.charCodeAt(i));
44. }
45. return new Uint8Array(arr);
46. }

48. function testDoFinalSync() {
49. let certEncodingBlob: cert.EncodingBlob = {
50. data: stringToUint8Array(certData),
51. // 根据encodingData的格式进行赋值，支持FORMAT_PEM和FORMAT_DER。
52. encodingFormat: cert.EncodingFormat.FORMAT_PEM
53. };
54. cert.createX509Cert(certEncodingBlob, (error, x509Cert) => {
55. if (error) {
56. console.error('createX509Cert failed, errCode: ' + error.code + ', errMsg: ' + error.message);
57. } else {
58. try {
59. let cmsContentType = cert.CmsContentType.SIGNED_DATA;
60. let cmsGenerator = cert.createCmsGenerator(cmsContentType);
61. console.info('testDoFinalSync createCmsGenerator success.');
62. let privateKeyInfo: cert.PrivateKeyInfo = {
63. key: rsaStr1024,
64. password: '123456'
65. };
66. // addCert设置为true时，第二次addSigner或者addCert增加相同的证书，会报错。
67. let config: cert.CmsSignerConfig = {
68. mdName:'SHA256',
69. addCert:false,
70. addAttr:false,
71. addSmimeCapAttr:false
72. }
73. cmsGenerator.addSigner(x509Cert, privateKeyInfo, config);
74. console.info('testDoFinalSync addSigner success.');
75. cmsGenerator.addCert(x509Cert);
76. console.info('testDoFinalSync addCert success.');
77. let content = new Uint8Array([1,2,3,4]);
78. let optionsFinal: cert.CmsGeneratorOptions = {
79. contentDataFormat : cert.CmsContentDataFormat.BINARY,
80. outFormat : cert.CmsFormat.DER,
81. isDetached : false
82. };
83. let output = cmsGenerator.doFinalSync(content, optionsFinal);
84. console.info('testDoFinalSync doFinalSync success, output = %s.',output);
85. } catch (err) {
86. let e: BusinessError = err as BusinessError;
87. console.error('testDoFinalSync failed, errCode: ' + e.code + ', errMsg: ' + e.message);
88. }
89. }
90. });
91. }
```
