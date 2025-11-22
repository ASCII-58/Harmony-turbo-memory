---
title: crypto_common.h-头文件-C API-Crypto Architecture Kit（加解密算法框架服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-crypto-common-h
generated: '2025-10-18 11:04:43'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义通用API接口。

**引用文件：** <CryptoArchitectureKit/crypto_common.h>

**库：** libohcrypto.so

**系统能力：** SystemCapability.Security.CryptoFramework

**起始版本：** 12

**相关模块：** [CryptoCommonApi](capi-cryptocommonapi.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) | Crypto_DataBlob | 加解密数据结构体。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_Crypto_ErrCode](capi-crypto-common-h.md#oh_crypto_errcode) | OH_Crypto_ErrCode | 加解密错误返回码枚举。 |
| [Crypto_CipherMode](capi-crypto-common-h.md#crypto_ciphermode) | Crypto_CipherMode | 定义加解密操作类型。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void OH_Crypto_FreeDataBlob(Crypto_DataBlob \*dataBlob)](capi-crypto-common-h.md#oh_crypto_freedatablob) | 释放dataBlob数据。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Crypto_ErrCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum OH_Crypto_ErrCode
```

**描述**

加解密错误返回码枚举。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| CRYPTO_SUCCESS = 0 | 表示操作成功。 |
| CRYPTO_INVALID_PARAMS = 401 | 输入参数不合法。 |
| CRYPTO_NOT_SUPPORTED = 801 | 不支持的函数或算法。 |
| CRYPTO_MEMORY_ERROR = 17620001 | 内存错误。 |
| CRYPTO_PARAMETER_CHECK_FAILED = 17620003 | 参数检查失败。  **起始版本：** 20 |
| CRYPTO_OPERTION_ERROR = 17630001 | 表示加解密操作错误。 |

### Crypto_CipherMode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Crypto_CipherMode
```

**描述**

定义加解密操作类型。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| CRYPTO_ENCRYPT_MODE = 0 | 加密操作。 |
| CRYPTO_DECRYPT_MODE = 1 | 解密操作。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Crypto_FreeDataBlob()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Crypto_FreeDataBlob(Crypto_DataBlob *dataBlob)
```

**描述**

释放dataBlob数据。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md) \*dataBlob | 需要释放的dataBlob数据。 |
