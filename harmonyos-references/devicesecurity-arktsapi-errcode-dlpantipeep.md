---
title: DlpAntiPeep（防窥保护）-ArkTS API错误码-ArkTS API-Device Security Kit（设备安全服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-arktsapi-errcode-dlpantipeep
generated: '2025-10-18 11:11:44'
---

## 201 权限校验失败

支持设备Phone

**错误描述**

权限校验失败。

**可能原因**

应用hap未申请ohos.permission.DLP_GET_HIDE_STATUS权限。

**处理步骤**

只允许清单内的应用申请该权限，申请方式请参考：[申请使用受限权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions-in-acl)。

## 801 设备不支持该能力

支持设备Phone

**错误描述**

当前设备不支持该接口。

**可能原因**

当前设备不具备该功能。

**处理步骤**

在不支持该接口的设备上，不再调用该接口。

## 1020600001 内部错误

支持设备Phone

**错误描述**

防窥保护接口内部错误。

**可能原因**

内部功能错误，防窥保护总开关没有开启。

**处理步骤**

1、业务场景重试。

2、开发者在线提单。
