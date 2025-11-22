---
title: crypto framework错误码-错误码-Crypto Architecture Kit（加解密算法框架服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-crypto-framework
generated: '2025-10-18 11:08:33'
---

说明

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

## 17620001 内存错误

支持设备PhonePC/2in1TabletTVWearableLite Wearable

**错误信息**

Memory error.

**错误描述**

内存错误。

**可能原因**

当前系统内存分配失败。

**处理步骤**

1. 检查当前系统功能是否正常。
2. 业务检查数据是否超长，导致系统无法分配内存。

## 17620002 运行时错误

支持设备PhonePC/2in1TabletTVWearableLite Wearable

**错误信息**

Runtime error.

**错误描述**

运行时外部错误。

**可能原因**

系统出现的不可预料的错误。

**处理步骤**

检查当前系统功能是否正常。

## 17630001 算法相关的操作错误，调用三方算法库API出错

支持设备PhonePC/2in1TabletTVWearableLite Wearable

**错误信息**

Crypto operation error.

**错误描述**

调用三方算法库API出错。

**可能原因**

加解密算法框架与三方算法库交互时，出现错误。

**处理步骤**

1. 检查输入参数的正确性。
2. 检查三方算法库功能是否正常。
