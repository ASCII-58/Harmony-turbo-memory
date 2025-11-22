---
title: Rcp_CertificateAuthority-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___certificate_authority
generated: '2025-10-18 11:45:20'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

用于验证远程服务器标识的证书颁发机构（CA）。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [content](_rcp___certificate_authority.md#aca1038d6d4cc49da8dd95906030ed8ae) | 用于验证对等的证书颁发机构证书捆绑包。应采用PEM格式。 |
| char \* [filePath](_rcp___certificate_authority.md#abf23a6dbed9c18fd2a23fb21059abc2c) | 用于验证对等方的证书颁发机构证书文件的路径。文件应为PEM格式。 |
| char \* [folderPath](_rcp___certificate_authority.md#section1593319310222) | 包含用于验证对等项的多个CA证书的目录的路径。 此目录中的文件应为PEM格式。  文件必须以主题名称的哈希和扩展名“.0”命名。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### content

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_CertificateAuthority::content
```

**描述**

用于验证对等的证书颁发机构证书捆绑包。它应采用PEM格式。

### filePath

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_CertificateAuthority::filePath
```

**描述**

用于验证对等方的证书颁发机构证书文件的路径。文件应为PEM格式。

### folderPath

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_CertificateAuthority::folderPath
```

**描述**

包含用于验证对等项的多个CA证书的目录的路径。 此目录中的文件应为PEM格式。

文件必须以主题名称的哈希和扩展名“.0”命名。
