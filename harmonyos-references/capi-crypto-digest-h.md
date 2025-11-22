---
title: crypto_digest.h-头文件-C API-Crypto Architecture Kit（加解密算法框架服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-crypto-digest-h
generated: '2025-10-18 11:04:49'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义摘要算法API。

**引用文件：** <CryptoArchitectureKit/crypto_digest.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 12

**相关模块：** [CryptoDigestApi](capi-cryptodigestapi.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) | OH_CryptoDigest | 定义摘要结构体。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Crypto_ErrCode OH_CryptoDigest_Create(const char \*algoName, OH_CryptoDigest \*\*ctx)](capi-crypto-digest-h.md#oh_cryptodigest_create) | 根据给定的算法名称创建一个摘要实例。 |
| [OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest \*ctx, Crypto_DataBlob \*in)](capi-crypto-digest-h.md#oh_cryptodigest_update) | 更新摘要数据。 |
| [OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest \*ctx, Crypto_DataBlob \*out)](capi-crypto-digest-h.md#oh_cryptodigest_final) | 完成摘要计算。 |
| [uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest \*ctx)](capi-crypto-digest-h.md#oh_cryptodigest_getlength) | 获取摘要长度。 |
| [const char \*OH_CryptoDigest_GetAlgoName(OH_CryptoDigest \*ctx)](capi-crypto-digest-h.md#oh_cryptodigest_getalgoname) | 获取摘要算法名称。 |
| [void OH_DigestCrypto_Destroy(OH_CryptoDigest \*ctx)](capi-crypto-digest-h.md#oh_digestcrypto_destroy) | 销毁摘要实例。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_CryptoDigest_Create()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. OH_Crypto_ErrCode OH_CryptoDigest_Create(const char *algoName, OH_CryptoDigest **ctx)
```

**描述**

根据给定的算法名称创建一个摘要实例。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| const char \*algoName | 用于生成摘要实例的算法名称。  例如"SHA256"。 |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*\*ctx | 指向摘要实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_INVALID_PARAMS：参数无效。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

### OH_CryptoDigest_Update()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Crypto_ErrCode OH_CryptoDigest_Update(OH_CryptoDigest *ctx, Crypto_DataBlob *in)
```

**描述**

更新摘要数据。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | 指向摘要实例。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*in | 传入的消息。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_INVALID_PARAMS：参数无效。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

**参考：**

[OH_CryptoDigest_Final](capi-crypto-digest-h.md#oh_cryptodigest_final)

### OH_CryptoDigest_Final()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Crypto_ErrCode OH_CryptoDigest_Final(OH_CryptoDigest *ctx, Crypto_DataBlob *out)
```

**描述**

完成摘要计算。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | 指向摘要实例。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*out | 返回的Md的计算结果。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_INVALID_PARAMS：参数无效。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

**参考：**

[OH_CryptoDigest_Update](capi-crypto-digest-h.md#oh_cryptodigest_update)

### OH_CryptoDigest_GetLength()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. uint32_t OH_CryptoDigest_GetLength(OH_CryptoDigest *ctx)
```

**描述**

获取摘要长度。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | 指向摘要实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| uint32_t | 返回摘要长度。  如果输入参数ctx为NULL，则返回401，其他情况下返回0。 |

### OH_CryptoDigest_GetAlgoName()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. const char *OH_CryptoDigest_GetAlgoName(OH_CryptoDigest *ctx)
```

**描述**

获取摘要算法名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | 指向摘要实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char \* | 返回摘要算法名称。 |

### OH_DigestCrypto_Destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_DigestCrypto_Destroy(OH_CryptoDigest *ctx)
```

**描述**

销毁摘要实例。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md) \*ctx | 指向摘要实例。 |
