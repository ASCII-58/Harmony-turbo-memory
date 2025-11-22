---
title: '@ohos.net.sharing (网络共享管理)-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-net-sharing
generated: '2025-10-18 11:32:59'
---

网络共享管理模块用于将设备网络连接共享给其他连接设备。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { sharing }
from '@kit.NetworkKit';
```

## NetHandle

支持设备PhonePC/2in1TabletTVWearable

type NetHandle = connection.NetHandle

数据网络的句柄。在调用NetHandle的方法之前，需要先获取NetHandle对象。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型 | 说明 |
| --- | --- |
| [connection.NetHandle](js-apis-net-connection.md#nethandle) | 网络链路信息。 |
