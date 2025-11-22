---
title: ArkWeb_WebMessageAPI-结构体-C API-ArkWeb（方舟Web）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-web-arkweb-webmessageapi
generated: '2025-10-18 10:34:48'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

Post Message数据相关的Native API结构体。在调用接口前建议通过[ARKWEB_MEMBER_MISSING](capi-arkweb-type-h.md#宏定义)校验该函数结构体是否有对应函数指针，避免SDK与设备ROM不匹配导致crash问题。

**起始版本：** 12

**相关模块：** [Web](capi-web.md)

**所在头文件：** [arkweb_type.h](capi-arkweb-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| size_t size | 结构体的大小。 |

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr (\*createWebMessage)()](capi-web-arkweb-webmessageapi.md#createwebmessage) | 创建消息。 |
| [void (\*destroyWebMessage)(ArkWeb_WebMessagePtr\* webMessage)](capi-web-arkweb-webmessageapi.md#destroywebmessage) | 销毁消息。 |
| [void (\*setType)(ArkWeb_WebMessagePtr webMessage, ArkWeb_WebMessageType type)](capi-web-arkweb-webmessageapi.md#settype) | 设置消息类型。 |
| [ArkWeb_WebMessageType (\*getType)(ArkWeb_WebMessagePtr webMessage)](capi-web-arkweb-webmessageapi.md#gettype) | 获取消息类型。 |
| [void (\*setData)(ArkWeb_WebMessagePtr webMessage, void\* data, size_t dataLength)](capi-web-arkweb-webmessageapi.md#setdata) | 设置数据。 |
| [void\* (\*getData)(ArkWeb_WebMessagePtr webMessage, size_t\* dataLength)](capi-web-arkweb-webmessageapi.md#getdata) | 获取数据。 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### createWebMessage()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. ArkWeb_WebMessagePtr (*createWebMessage)()
```

**描述**

创建消息。

**返回：**

| 类型 | 说明 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md) | 消息结构体。 |

### destroyWebMessage()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. void (*destroyWebMessage)(ArkWeb_WebMessagePtr* webMessage)
```

**描述**

销毁消息。

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md)\* webMessage | 需要销毁的消息。 |

### setType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. void (*setType)(ArkWeb_WebMessagePtr webMessage, ArkWeb_WebMessageType type)
```

**描述**

设置消息类型。@param webMessage 消息结构体指针。@param type 消息类型。

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md) webMessage | 消息结构体指针。 |
| [ArkWeb_WebMessageType](capi-arkweb-type-h.md#arkweb_webmessagetype) type | 消息类型。 |

### getType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. ArkWeb_WebMessageType (*getType)(ArkWeb_WebMessagePtr webMessage)
```

**描述**

获取消息类型。

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md) webMessage | 消息结构体指针。 |

### setData()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void (*setData)(ArkWeb_WebMessagePtr webMessage, void* data, size_t dataLength)
```

**描述**

设置数据。

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md) webMessage | 消息结构体指针。 |
| void\* data | 数据指针。 |
| size_t dataLength | 数据长度。 |

### getData()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* (*getData)(ArkWeb_WebMessagePtr webMessage, size_t* dataLength)
```

**描述**

获取数据。

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkWeb_WebMessagePtr](capi-web-arkweb-webmessage8h.md) webMessage | 消息结构体指针。 |
| size_t\* dataLength | 出参，数据长度。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| void\* | 数据指针。 |
