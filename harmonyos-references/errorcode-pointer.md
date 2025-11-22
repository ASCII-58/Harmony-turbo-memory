---
title: 鼠标光标错误码-错误码-Input Kit（多模输入服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-pointer
generated: '2025-10-18 12:13:57'
---

说明

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

## 26500001 无效的windowId

支持设备PhonePC/2in1TabletTV

**错误信息**

Invalid windowId. Possible causes: The window id does not belong to the current process.

**错误描述**

无效的窗口id。

**可能原因**

窗口id不属于当前进程。

**处理步骤**

请检查并传入当前进程的窗口id，可通过windowClass.[getWindowProperties()](arkts-apis-window-window.md#getwindowproperties9)接口获取当前窗口属性，窗口属性中含有窗口id。
