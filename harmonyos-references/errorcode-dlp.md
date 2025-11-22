---
title: DLP服务错误码-错误码-Data Protection Kit（数据保护服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-dlp
generated: '2025-10-18 11:09:39'
---

说明

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

## 19100001 入参错误

支持设备PhonePC/2in1TabletTV

**错误信息**

Invalid parameter value.

**错误描述**

非法参数。

**可能原因**

1. 账号长度为空或长度大于1024。
2. 账号类型错误。
3. aeskey或iv非法。
4. 授权到期时间低于系统时间。
5. Fd小于0。
6. tokenid等于0。
7. 包名为空。
8. appIndex小于0。
9. userId小于0。

**处理步骤**

请传入正确的参数。

## 19100006 非DLP沙箱应用

支持设备PhonePC/2in1TabletTV

**错误信息**

No permission to call this API, which is available only for DLP sandbox applications.

**错误描述**

调用方不是DLP沙箱应用。

**可能原因**

调用方不是DLP沙箱应用。

**处理步骤**

请确认调用场景后重试。

## 19100007 DLP沙箱应用不允许调用此接口

支持设备PhonePC/2in1TabletTV

**错误信息**

No permission to call this API, which is available only for non-DLP sandbox applications.

**错误描述**

调用方不可以是DLP沙箱应用。

**可能原因**

调用方不可以是DLP沙箱应用。

**处理步骤**

请确认调用场景后重试。

## 19100011 系统服务工作异常

支持设备PhonePC/2in1TabletTV

**错误信息**

The system ability works abnormally.

**错误描述**

系统服务工作异常。

**可能原因**

1. DLP权限服务无法正常启动。
2. DLP权限服务的RPC对象无法获取。
3. DLP权限服务依赖的其他服务无法正常启动。
4. IPC数据读取写入失败。
5. 服务未初始化。

**处理步骤**

系统服务内部工作异常，请稍后重试，或者重启设备尝试。

## 19100012 内存申请失败

**错误信息**

System memory is insufficient.

**错误描述**

内存申请失败。

**可能原因**

系统内存不足。

**处理步骤**

系统内存不足，请稍后重试，或者重启设备。

## 19100016 want参数中没有uri

支持设备PhonePC/2in1TabletTV

**错误信息**

The uri field is missing in the want parameter.

**错误描述**

want参数中没有uri。

**处理步骤**

请传入正确的参数。

## 19100017 want参数中parameters内没有displayName

支持设备PhonePC/2in1TabletTV

**错误信息**

The displayName field is missing in the want parameter.

**错误描述**

want参数中parameters内没有displayName。

**处理步骤**

请传入正确的参数。

## 19100018 应用未授权

支持设备PhonePC/2in1TabletTV

**错误信息**

The application is not authorized.

**错误描述**

应用未授权。

**可能原因**

应用不在授信应用白名单中。

**处理步骤**

请设置授信应用白名单。
