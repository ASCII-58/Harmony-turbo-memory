---
title: crypto_kdf.h-头文件-C API-Crypto Architecture Kit（加解密算法框架服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-crypto-kdf-h
generated: '2025-10-18 11:04:49'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义密钥派生接口。

**引用文件：** <CryptoArchitectureKit/crypto_kdf.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 20

**相关模块：** [CryptoKdfApi](capi-cryptokdfapi.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) | OH_CryptoKdf | 定义密钥派生函数（KDF）结构。 |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) | OH_CryptoKdfParams | 定义密钥派生函数（KDF）参数结构。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [CryptoKdf_ParamType](capi-crypto-kdf-h.md#cryptokdf_paramtype) | CryptoKdf_ParamType | 定义密钥派生函数（KDF）参数类型。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char \*algoName, OH_CryptoKdfParams \*\*params)](capi-crypto-kdf-h.md#oh_cryptokdfparams_create) | 创建密钥派生函数（KDF）参数。 |
| [OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams \*params, CryptoKdf_ParamType type, Crypto_DataBlob \*value)](capi-crypto-kdf-h.md#oh_cryptokdfparams_setparam) | 设置密钥派生函数（KDF）参数。 |
| [void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams \*params)](capi-crypto-kdf-h.md#oh_cryptokdfparams_destroy) | 销毁密钥派生函数（KDF）参数。 |
| [OH_Crypto_ErrCode OH_CryptoKdf_Create(const char \*algoName, OH_CryptoKdf \*\*ctx)](capi-crypto-kdf-h.md#oh_cryptokdf_create) | 创建密钥派生函数（KDF）实例。 |
| [OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf \*ctx, const OH_CryptoKdfParams \*params, int keyLen,Crypto_DataBlob \*key)](capi-crypto-kdf-h.md#oh_cryptokdf_derive) | 派生密钥。 |
| [void OH_CryptoKdf_Destroy(OH_CryptoKdf \*ctx)](capi-crypto-kdf-h.md#oh_cryptokdf_destroy) | 销毁密钥派生函数（KDF）实例。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### CryptoKdf_ParamType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum CryptoKdf_ParamType
```

**描述**

定义密钥派生函数（KDF）参数类型。

**起始版本：** 20

| 枚举项 | 描述 |
| --- | --- |
| CRYPTO_KDF_KEY_DATABLOB = 0 | 表示KDF的密钥或密码。 |
| CRYPTO_KDF_SALT_DATABLOB = 1 | 表示KDF的盐值。 |
| CRYPTO_KDF_INFO_DATABLOB = 2 | 表示KDF的信息。 |
| CRYPTO_KDF_ITER_COUNT_INT = 3 | 表示PBKDF2的迭代次数。 |
| CRYPTO_KDF_SCRYPT_N_UINT64 = 4 | 表示SCRYPT KDF的n参数。 |
| CRYPTO_KDF_SCRYPT_R_UINT64 = 5 | 表示SCRYPT KDF的r参数。 |
| CRYPTO_KDF_SCRYPT_P_UINT64 = 6 | 表示SCRYPT KDF的p参数。 |
| CRYPTO_KDF_SCRYPT_MAX_MEM_UINT64 = 7 | 表示SCRYPT KDF的最大内存使用量。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_CryptoKdfParams_Create()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. OH_Crypto_ErrCode OH_CryptoKdfParams_Create(const char *algoName, OH_CryptoKdfParams **params)
```

**描述**

创建密钥派生函数（KDF）参数。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| const char \*algoName | KDF算法名称。  例如"HKDF|SHA384|EXTRACT_AND_EXPAND"、"PBKDF2|SHA384"。 |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*\*params | KDF参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_PARAMETER_CHECK_FAILED：参数检查失败。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

### OH_CryptoKdfParams_SetParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Crypto_ErrCode OH_CryptoKdfParams_SetParam(OH_CryptoKdfParams *params, CryptoKdf_ParamType type,Crypto_DataBlob *value)
```

**描述**

设置密钥派生函数（KDF）参数。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | KDF参数。 |
| [CryptoKdf_ParamType](capi-crypto-kdf-h.md#cryptokdf_paramtype) type | KDF参数类型。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*value | KDF参数值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_PARAMETER_CHECK_FAILED：参数检查失败。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

### OH_CryptoKdfParams_Destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. void OH_CryptoKdfParams_Destroy(OH_CryptoKdfParams *params)
```

**描述**

销毁密钥派生函数（KDF）参数。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | KDF参数。 |

### OH_CryptoKdf_Create()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. OH_Crypto_ErrCode OH_CryptoKdf_Create(const char *algoName, OH_CryptoKdf **ctx)
```

**描述**

创建密钥派生函数（KDF）实例。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| const char \*algoName | KDF算法名称。 |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*\*ctx | KDF实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_PARAMETER_CHECK_FAILED：参数检查失败。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

### OH_CryptoKdf_Derive()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. OH_Crypto_ErrCode OH_CryptoKdf_Derive(OH_CryptoKdf *ctx, const OH_CryptoKdfParams *params, int keyLen,Crypto_DataBlob *key)
```

**描述**

派生密钥。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*ctx | KDF实例。 |
| [const OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md) \*params | KDF参数。 |
| int keyLen | 密钥派生长度。 |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*key | 派生出的密钥。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | CRYPTO_SUCCESS：操作成功。  CRYPTO_NOT_SUPPORTED：操作不支持。  CRYPTO_MEMORY_ERROR：内存错误。  CRYPTO_PARAMETER_CHECK_FAILED：参数检查失败。  CRYPTO_OPERTION_ERROR：调用三方算法库API出错。 |

### OH_CryptoKdf_Destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_CryptoKdf_Destroy(OH_CryptoKdf *ctx)
```

**描述**

销毁密钥派生函数（KDF）实例。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md) \*ctx | KDF实例。 |
