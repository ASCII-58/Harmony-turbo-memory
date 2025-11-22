---
title: C API错误码-C API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-c-error-code
generated: '2025-10-18 17:37:34'
---

说明

以下仅介绍Game Service Kit特有错误码，通用错误码请参考[通用错误码](errorcode-universal.md)。

## 1010300001 游戏内部通用错误

支持设备PhonePC/2in1Tablet

**错误信息**

System internal error.

**错误描述**

游戏内部通用错误。

**可能原因**

Game Service Kit系统内部错误。

**处理步骤**

通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/add/101704353566310877?level2=101704353626565886&level3=101704354579010004&keyWord=Game Service Kit)提交问题，华为工程师会及时处理。

## 1010300002 鉴权失败

支持设备PhonePC/2in1Tablet

**错误信息**

Auth failed.

**错误描述**

鉴权失败。

**可能原因**

网络连接或传参错误。

**处理步骤**

1. 首次使用设备进行登录时，请确认网络连接正常。
2. 请检查[HMS_GamePerformance_Init](gameservice_game_performance.md#ga1045d9d8f4e7972b44ff95571afca8f9)接口传参是否正确。

## 1010300003 非法请求

支持设备PhonePC/2in1Tablet

**错误信息**

Invalid request.

**错误描述**

非法请求。

**可能原因**

未初始化或初始化未成功时，调用了其他接口。

**处理步骤**

请先调用[HMS_GamePerformance_Init](gameservice_game_performance.md#ga1045d9d8f4e7972b44ff95571afca8f9)接口，并确保调用成功。
