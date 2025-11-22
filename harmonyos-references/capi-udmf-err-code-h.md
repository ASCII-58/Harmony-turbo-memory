---
title: udmf_err_code.h-头文件-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-udmf-err-code-h
generated: '2025-10-18 02:28:52'
---

## 概述

支持设备PhonePC/2in1TabletTV

声明统一数据管理框架错误码信息。

**引用文件：** <database/udmf/udmf_err_code.h>

**库：** libudmf.so

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

**起始版本：** 12

**相关模块：** [UDMF](capi-udmf.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode) | Udmf_ErrCode | 错误码信息。 |
| [Udmf_ListenerStatus](capi-udmf-err-code-h.md#udmf_listenerstatus) | Udmf_ListenerStatus | 异步获取数据时的状态码枚举。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTV

### Udmf_ErrCode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. enum Udmf_ErrCode
```

**描述**

错误码信息。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| UDMF_E_OK = 0 | 执行成功。 |
| UDMF_ERR = 20400000 | 通用错误码。 |
| UDMF_E_INVALID_PARAM = (UDMF_ERR + 1) | 非法参数。 |

### Udmf_ListenerStatus

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. enum Udmf_ListenerStatus
```

**描述**

异步获取数据时的状态码枚举。

**起始版本：** 15

| 枚举项 | 描述 |
| --- | --- |
| UDMF_FINISHED = 0 | 表示获取数据成功。 |
| UDMF_PROCESSING | 表示正在处理中。 |
| UDMF_CANCELED | 表示本次任务已被取消。 |
| UDMF_INNER_ERROR = 200 | 表示有内部错误发生。 |
| UDMF_INVALID_PARAMETERS | 表示包含无效参数。 |
| UDMF_DATA_NOT_FOUND | 表示没有获取到数据。 |
| UDMF_SYNC_FAILED | 表示同步数据过程中出现错误。 |
| UDMF_COPY_FILE_FAILED | 表示文件拷贝过程中出现错误。 |
