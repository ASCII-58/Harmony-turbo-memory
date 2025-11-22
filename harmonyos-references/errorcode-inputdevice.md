---
title: 输入设备错误码-错误码-Input Kit（多模输入服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-inputdevice
generated: '2025-10-18 12:13:46'
---

说明

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

## 3900002 键盘设备没有连接

支持设备PhonePC/2in1TabletTVWearable

**错误信息**

There is currently no keyboard device connected.

**错误描述**

当前未检测到已连接的键盘设备。

**可能原因**

输入设备的物理连接断开。

**处理步骤**

检查设备的物理连接是否断开。

## 3900003 非输入法应用调用

支持设备PhonePC/2in1TabletTVWearable

**错误信息**

It is prohibited for non-input applications.

**错误描述**

禁止非输入法应用调用此接口。

**可能原因**

非输入法应用调用此接口。

**处理步骤**

请使用输入法应用调用该接口。
