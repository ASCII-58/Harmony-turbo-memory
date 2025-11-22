---
title: NetworkBoost_HandoverComplete-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-handover_complete
generated: '2025-10-18 11:43:01'
---

## 概述

支持设备PhonePC/2in1Tablet

连接迁移完成信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga98419dae6f140b89cac79821f9cbbc9d) [result](network-boost-c-struct-handover_complete.md#a940df802a9744d5ea6f1c1c4e4460371) | 连接迁移结果。 |
| bool [handoverContinue](network-boost-c-struct-handover_complete.md#a0bf437c3ed4b6a4677cc33ede5e98e32) | 是否继续等待HandoverComplete消息，当存在两条以上路径时，会存在多个HandoverComplete消息。  true表示还有新链路待激活，系统还会上报HandoverComplete消息，一般发生在连接迁移到多个网络的场景。  false表示当前已经是最后一个HandoverComplete消息，连接迁移流程完成。 |
| uint32_t [oldPathLifetime](network-boost-c-struct-handover_complete.md#a4b9a08e22f33ca1f09c30f3ca3b01425) | 老链路的剩余生存时长，单位为秒，取值为任意正整数或0。 |
| [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) [oldDataSpeedAction](network-boost-c-struct-handover_complete.md#ae0dfbb93116a17a8df951ab5ee40b437) | 老链路发包建议。 |
| bool [pathTypeChanged](network-boost-c-struct-handover_complete.md#a610d963e22ad2c6151dc5c3f1770a42b) | 新老链路类型是否发生变更。true表示发生变化，如Wi-Fi<->蜂窝。false表示没有发生变化。 |
| [NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md) [newNetHandle](network-boost-c-struct-handover_complete.md#a9de97d7518d5b5da314053ae4b4df8a3) | 新链路的NetHandle信息。 |
| [NetworkBoost_ReEstAction](network-boost-c-overview.md#ga99d4ae084f2d5e3744231152e58e51aa) [reEstAction](network-boost-c-struct-handover_complete.md#a29c0a1d7ce857c5e3bfb5e775344250b) | 链路重建类型。 |
| [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) [newDataSpeedAction](network-boost-c-struct-handover_complete.md#a5588fe3f833622f5eb81d34cc6fcbe5f) | 新链路发包建议。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### handoverContinue

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool NetworkBoost_HandoverComplete::handoverContinue
```

**描述**

是否继续等待HandoverComplete消息，当存在两条以上路径时，会存在多个HandoverComplete消息。

true表示还有新链路待激活，系统还会上报HandoverComplete消息，一般发生在连接迁移到多个网络的场景。

false表示当前已经是最后一个HandoverComplete消息，连接迁移流程完成。

### newDataSpeedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_DataSpeedAction NetworkBoost_HandoverComplete::newDataSpeedAction
```

**描述**

新链路发包建议。

### newNetHandle

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_NetHandle NetworkBoost_HandoverComplete::newNetHandle
```

**描述**

新链路的NetHandle信息。

### oldDataSpeedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_DataSpeedAction NetworkBoost_HandoverComplete::oldDataSpeedAction
```

**描述**

老链路发包建议。

### oldPathLifetime

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_HandoverComplete::oldPathLifetime
```

**描述**

老链路的剩余生存时长，单位为秒，取值为任意正整数或0。

### pathTypeChanged

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool NetworkBoost_HandoverComplete::pathTypeChanged
```

**描述**

新老链路类型是否发生变更。true表示发生变化，如Wi-Fi<->蜂窝。false表示没有发生变化。

### reEstAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_ReEstAction NetworkBoost_HandoverComplete::reEstAction
```

**描述**

链路重建类型。

### result

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_ErrorResult NetworkBoost_HandoverComplete::result
```

**描述**

连接迁移结果。
