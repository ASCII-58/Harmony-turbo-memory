---
title: IFAA-ArkTS API错误码-ArkTS API-Online Authentication Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/onlineauthentication-error-code-ifaa
generated: '2025-10-18 11:15:22'
---

## 401 入参不合法

支持设备PhonePC/2in1Tablet

**错误信息**

Parameter error.

**错误描述**

输入参数不符合规范时，系统会返回此错误码。

**可能原因**

输入参数不符合规范。

**处理步骤**

1 排查入参是否为空。

2 根据[IIFAA本地免密技术规范](https://www.iifaa.org.cn/technical#standard)（参见[网站链接免责声明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/onlineauthentication-website-disclaimer)）检查输入参数是否符合要求。

## 1006100001 系统中断

支持设备PhonePC/2in1Tablet

**错误信息**

System Interruption.

**错误描述**

系统出现异常时，系统会产生此错误码。

**可能原因**

运行环境异常。

**处理步骤**

1 重启系统。

2 重试操作。

## 1006100002 服务异常

支持设备PhonePC/2in1Tablet

**错误信息**

The service is abnormal.

**错误描述**

IFAA服务异常时，系统会产生此错误码。

**可能原因**

IFAA服务异常。

**处理步骤**

1 重试操作。

2 重启系统，重试操作。
