---
title: Print_PrintDocCallback-结构体-C API-Basic Services Kit（基础服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_print___print_doc_callback
generated: '2025-10-18 12:03:30'
---

## 概述

支持设备PhonePC/2in1Tablet

打印文档任务回调结构体。

**起始版本：** 13

**相关模块：**[OH_Print](_o_h___print.md)

**所在头文件：**[ohprint.h](ohprint_8h.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Print_OnStartLayoutWrite](_o_h___print.md#print_onstartlayoutwrite) [startLayoutWriteCb](_print___print_doc_callback.md#startlayoutwritecb) | 文件开始回写回调函数。 |
| [Print_OnJobStateChanged](_o_h___print.md#print_onjobstatechanged) [jobStateChangedCb](_print___print_doc_callback.md#jobstatechangedcb) | 打印任务状态回调。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### jobStateChangedCb

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Print_OnJobStateChanged Print_PrintDocCallback::jobStateChangedCb
```

**描述**

打印任务状态回调。

### startLayoutWriteCb

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Print_OnStartLayoutWrite Print_PrintDocCallback::startLayoutWriteCb
```

**描述**

文件开始回写回调函数。
