---
title: uds.h-头文件-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-uds-h
generated: '2025-10-18 02:29:58'
---

## 概述

支持设备PhonePC/2in1TabletTV

提供标准化数据结构相关接口函数、结构体定义。

**引用文件：** <database/udmf/uds.h>

**库：** libudmf.so

**系统能力：** SystemCapability.DistributedDataManager.UDMF.Core

**起始版本：** 12

**相关模块：** [UDMF](capi-udmf.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md) | OH_UdsPlainText | 描述纯文本类型数据的统一数据结构。 |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md) | OH_UdsHyperlink | 描述超链接类型的统一数据结构。 |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md) | OH_UdsHtml | 描述超文本标记语言类型的统一数据结构。 |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md) | OH_UdsAppItem | 描述桌面图标类型的统一数据结构。 |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md) | OH_UdsFileUri | 描述文件Uri类型的统一数据结构。 |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md) | OH_UdsPixelMap | 描述像素图片类型的统一数据结构。 |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md) | OH_UdsArrayBuffer | 描述ArrayBuffer类型的统一数据结构。 |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md) | OH_UdsContentForm | 描述内容卡片类型的统一数据结构。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [OH_UdsPlainText\* OH_UdsPlainText_Create()](capi-uds-h.md#oh_udsplaintext_create) | 创建纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsPlainText_Destroy](capi-uds-h.md#oh_udsplaintext_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsPlainText_Destroy(OH_UdsPlainText\* pThis)](capi-uds-h.md#oh_udsplaintext_destroy) | 销毁纯文本类型数据[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)指针指向的实例对象。 |
| [const char\* OH_UdsPlainText_GetType(OH_UdsPlainText\* pThis)](capi-uds-h.md#oh_udsplaintext_gettype) | 从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取类型ID。 |
| [const char\* OH_UdsPlainText_GetContent(OH_UdsPlainText\* pThis)](capi-uds-h.md#oh_udsplaintext_getcontent) | 从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取纯文本内容信息。 |
| [const char\* OH_UdsPlainText_GetAbstract(OH_UdsPlainText\* pThis)](capi-uds-h.md#oh_udsplaintext_getabstract) | 从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取纯文本摘要信息。 |
| [int OH_UdsPlainText_SetContent(OH_UdsPlainText\* pThis, const char\* content)](capi-uds-h.md#oh_udsplaintext_setcontent) | 设置纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中的纯文本内容参数。 |
| [int OH_UdsPlainText_SetAbstract(OH_UdsPlainText\* pThis, const char\* abstract)](capi-uds-h.md#oh_udsplaintext_setabstract) | 设置纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中的纯文本摘要参数。 |
| [OH_UdsHyperlink\* OH_UdsHyperlink_Create()](capi-uds-h.md#oh_udshyperlink_create) | 创建超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsHyperlink_Destroy](capi-uds-h.md#oh_udshyperlink_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsHyperlink_Destroy(OH_UdsHyperlink\* pThis)](capi-uds-h.md#oh_udshyperlink_destroy) | 销毁超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)指针指向的实例对象。 |
| [const char\* OH_UdsHyperlink_GetType(OH_UdsHyperlink\* pThis)](capi-uds-h.md#oh_udshyperlink_gettype) | 从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取类型ID。 |
| [const char\* OH_UdsHyperlink_GetUrl(OH_UdsHyperlink\* pThis)](capi-uds-h.md#oh_udshyperlink_geturl) | 从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取URL参数。 |
| [const char\* OH_UdsHyperlink_GetDescription(OH_UdsHyperlink\* pThis)](capi-uds-h.md#oh_udshyperlink_getdescription) | 从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取描述参数。 |
| [int OH_UdsHyperlink_SetUrl(OH_UdsHyperlink\* pThis, const char\* url)](capi-uds-h.md#oh_udshyperlink_seturl) | 设置超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例中URL参数。 |
| [int OH_UdsHyperlink_SetDescription(OH_UdsHyperlink\* pThis, const char\* description)](capi-uds-h.md#oh_udshyperlink_setdescription) | 设置超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例中描述参数。 |
| [OH_UdsHtml\* OH_UdsHtml_Create()](capi-uds-h.md#oh_udshtml_create) | 创建超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsHtml_Destroy](capi-uds-h.md#oh_udshtml_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsHtml_Destroy(OH_UdsHtml\* pThis)](capi-uds-h.md#oh_udshtml_destroy) | 销毁超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)指针指向的实例对象。 |
| [const char\* OH_UdsHtml_GetType(OH_UdsHtml\* pThis)](capi-uds-h.md#oh_udshtml_gettype) | 获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中类型ID。 |
| [const char\* OH_UdsHtml_GetContent(OH_UdsHtml\* pThis)](capi-uds-h.md#oh_udshtml_getcontent) | 获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中HTML格式内容参数。 |
| [const char\* OH_UdsHtml_GetPlainContent(OH_UdsHtml\* pThis)](capi-uds-h.md#oh_udshtml_getplaincontent) | 获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中的纯文本内容参数。 |
| [int OH_UdsHtml_SetContent(OH_UdsHtml\* pThis, const char\* content)](capi-uds-h.md#oh_udshtml_setcontent) | 设置超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)中的HTML格式内容参数。 |
| [int OH_UdsHtml_SetPlainContent(OH_UdsHtml\* pThis, const char\* plainContent)](capi-uds-h.md#oh_udshtml_setplaincontent) | 设置超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)中的纯文本内容参数。 |
| [OH_UdsAppItem\* OH_UdsAppItem_Create()](capi-uds-h.md#oh_udsappitem_create) | 创建桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsAppItem_Destroy](capi-uds-h.md#oh_udsappitem_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsAppItem_Destroy(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_destroy) | 销毁桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)指针指向的实例对象。 |
| [const char\* OH_UdsAppItem_GetType(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_gettype) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例获取类型ID。 |
| [const char\* OH_UdsAppItem_GetId(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_getid) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取应用ID。 |
| [const char\* OH_UdsAppItem_GetName(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_getname) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取应用名称。 |
| [const char\* OH_UdsAppItem_GetIconId(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_geticonid) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取图片ID。 |
| [const char\* OH_UdsAppItem_GetLabelId(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_getlabelid) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取标签ID。 |
| [const char\* OH_UdsAppItem_GetBundleName(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_getbundlename) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取bundle名称。 |
| [const char\* OH_UdsAppItem_GetAbilityName(OH_UdsAppItem\* pThis)](capi-uds-h.md#oh_udsappitem_getabilityname) | 从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中ability名称。 |
| [int OH_UdsAppItem_SetId(OH_UdsAppItem\* pThis, const char\* appId)](capi-uds-h.md#oh_udsappitem_setid) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的应用ID。 |
| [int OH_UdsAppItem_SetName(OH_UdsAppItem\* pThis, const char\* appName)](capi-uds-h.md#oh_udsappitem_setname) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的应用名称。 |
| [int OH_UdsAppItem_SetIconId(OH_UdsAppItem\* pThis, const char\* appIconId)](capi-uds-h.md#oh_udsappitem_seticonid) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的图片ID。 |
| [int OH_UdsAppItem_SetLabelId(OH_UdsAppItem\* pThis, const char\* appLabelId)](capi-uds-h.md#oh_udsappitem_setlabelid) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的标签ID。 |
| [int OH_UdsAppItem_SetBundleName(OH_UdsAppItem\* pThis, const char\* bundleName)](capi-uds-h.md#oh_udsappitem_setbundlename) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的bundle名称。 |
| [int OH_UdsAppItem_SetAbilityName(OH_UdsAppItem\* pThis, const char\* abilityName)](capi-uds-h.md#oh_udsappitem_setabilityname) | 设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的ability名称。 |
| [OH_UdsFileUri\* OH_UdsFileUri_Create()](capi-uds-h.md#oh_udsfileuri_create) | 创建文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsFileUri_Destroy](capi-uds-h.md#oh_udsfileuri_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsFileUri_Destroy(OH_UdsFileUri\* pThis)](capi-uds-h.md#oh_udsfileuri_destroy) | 销毁文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)的实例对象。 |
| [const char\* OH_UdsFileUri_GetType(OH_UdsFileUri\* pThis)](capi-uds-h.md#oh_udsfileuri_gettype) | 从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取类型ID。 |
| [const char\* OH_UdsFileUri_GetFileUri(OH_UdsFileUri\* pThis)](capi-uds-h.md#oh_udsfileuri_getfileuri) | 从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取文件Uri。 |
| [const char\* OH_UdsFileUri_GetFileType(OH_UdsFileUri\* pThis)](capi-uds-h.md#oh_udsfileuri_getfiletype) | 从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取文件类型。 |
| [int OH_UdsFileUri_SetFileUri(OH_UdsFileUri\* pThis, const char\* fileUri)](capi-uds-h.md#oh_udsfileuri_setfileuri) | 设置文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)对象的Uri信息。 |
| [int OH_UdsFileUri_SetFileType(OH_UdsFileUri\* pThis, const char\* fileType)](capi-uds-h.md#oh_udsfileuri_setfiletype) | 设置文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)对象的文件类型。 |
| [OH_UdsPixelMap\* OH_UdsPixelMap_Create()](capi-uds-h.md#oh_udspixelmap_create) | 创建像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsPixelMap_Destroy](capi-uds-h.md#oh_udspixelmap_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [void OH_UdsPixelMap_Destroy(OH_UdsPixelMap\* pThis)](capi-uds-h.md#oh_udspixelmap_destroy) | 销毁像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)的实例对象。 |
| [const char\* OH_UdsPixelMap_GetType(OH_UdsPixelMap\* pThis)](capi-uds-h.md#oh_udspixelmap_gettype) | 从像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例中获取类型ID。 |
| [void OH_UdsPixelMap_GetPixelMap(OH_UdsPixelMap\* pThis, OH_PixelmapNative\* pixelmapNative)](capi-uds-h.md#oh_udspixelmap_getpixelmap) | 从像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例中获取像素图片[OH_PixelmapNative](capi-pixelmap-native-h.md#oh_pixelmapnative_antialiasinglevel)实例的指针。 |
| [int OH_UdsPixelMap_SetPixelMap(OH_UdsPixelMap\* pThis, OH_PixelmapNative\* pixelmapNative)](capi-uds-h.md#oh_udspixelmap_setpixelmap) | 设置像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)对象的像素图片内容。 |
| [OH_UdsArrayBuffer\* OH_UdsArrayBuffer_Create()](capi-uds-h.md#oh_udsarraybuffer_create) | 创建ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsArrayBuffer_Destroy](capi-uds-h.md#oh_udsarraybuffer_destroy)销毁实例对象，否则会导致内存泄漏。 |
| [int OH_UdsArrayBuffer_Destroy(OH_UdsArrayBuffer\* buffer)](capi-uds-h.md#oh_udsarraybuffer_destroy) | 销毁ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)的实例对象。 |
| [int OH_UdsArrayBuffer_SetData(OH_UdsArrayBuffer\* buffer, unsigned char\* data, unsigned int len)](capi-uds-h.md#oh_udsarraybuffer_setdata) | 设置ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)对象的数据内容。 |
| [int OH_UdsArrayBuffer_GetData(OH_UdsArrayBuffer\* buffer, unsigned char\*\* data, unsigned int\* len)](capi-uds-h.md#oh_udsarraybuffer_getdata) | 从ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例中获取用户自定义的ArrayBuffer数据内容。 |
| [OH_UdsContentForm\* OH_UdsContentForm_Create()](capi-uds-h.md#oh_udscontentform_create) | 创建内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)指针及实例对象。 |
| [void OH_UdsContentForm_Destroy(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_destroy) | 销毁内容卡片类型数据[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)指针指向的实例对象。 |
| [const char\* OH_UdsContentForm_GetType(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_gettype) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取类型ID。 |
| [int OH_UdsContentForm_GetThumbData(OH_UdsContentForm\* pThis, unsigned char\*\* thumbData, unsigned int\* len)](capi-uds-h.md#oh_udscontentform_getthumbdata) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取图片数据。 |
| [const char\* OH_UdsContentForm_GetDescription(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_getdescription) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取描述信息。 |
| [const char\* OH_UdsContentForm_GetTitle(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_gettitle) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取标题信息。 |
| [int OH_UdsContentForm_GetAppIcon(OH_UdsContentForm\* pThis, unsigned char\*\* appIcon, unsigned int\* len)](capi-uds-h.md#oh_udscontentform_getappicon) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取应用图标数据。 |
| [const char\* OH_UdsContentForm_GetAppName(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_getappname) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取应用名称信息。 |
| [const char\* OH_UdsContentForm_GetLinkUri(OH_UdsContentForm\* pThis)](capi-uds-h.md#oh_udscontentform_getlinkuri) | 从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取超链接信息。 |
| [int OH_UdsContentForm_SetThumbData(OH_UdsContentForm\* pThis, const unsigned char\* thumbData, unsigned int len)](capi-uds-h.md#oh_udscontentform_setthumbdata) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的图片数据。 |
| [int OH_UdsContentForm_SetDescription(OH_UdsContentForm\* pThis, const char\* description)](capi-uds-h.md#oh_udscontentform_setdescription) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的描述信息。 |
| [int OH_UdsContentForm_SetTitle(OH_UdsContentForm\* pThis, const char\* title)](capi-uds-h.md#oh_udscontentform_settitle) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的标题信息。 |
| [int OH_UdsContentForm_SetAppIcon(OH_UdsContentForm\* pThis, const unsigned char\* appIcon, unsigned int len)](capi-uds-h.md#oh_udscontentform_setappicon) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的应用图标数据。 |
| [int OH_UdsContentForm_SetAppName(OH_UdsContentForm\* pThis, const char\* appName)](capi-uds-h.md#oh_udscontentform_setappname) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的应用名称数据。 |
| [int OH_UdsContentForm_SetLinkUri(OH_UdsContentForm\* pThis, const char\* linkUri)](capi-uds-h.md#oh_udscontentform_setlinkuri) | 设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的超链接数据。 |

## 函数说明

支持设备PhonePC/2in1TabletTV

### OH_UdsPlainText_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsPlainText* OH_UdsPlainText_Create()
```

**描述**

创建纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsPlainText_Destroy](capi-uds-h.md#oh_udsplaintext_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 12

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* | 执行成功则返回一个指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsPlainText_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsPlainText_Destroy(OH_UdsPlainText* pThis)
```

**描述**

销毁纯文本类型数据[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)指针指向的实例对象。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |

### OH_UdsPlainText_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsPlainText_GetType(OH_UdsPlainText* pThis)
```

**描述**

从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取类型ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsPlainText_GetContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsPlainText_GetContent(OH_UdsPlainText* pThis)
```

**描述**

从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取纯文本内容信息。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回纯文本内容信息的字符串指针，否则返回nullptr。 |

### OH_UdsPlainText_GetAbstract()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsPlainText_GetAbstract(OH_UdsPlainText* pThis)
```

**描述**

从纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中获取纯文本摘要信息。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回纯文本摘要信息的字符串指针，否则返回nullptr。 |

OH_UdsPlainText

### OH_UdsPlainText_SetContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsPlainText_SetContent(OH_UdsPlainText* pThis, const char* content)
```

**描述**

设置纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中的纯文本内容参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |
| const char\* content | 表示纯文本内容参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsPlainText_SetAbstract()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```csharp
1. int OH_UdsPlainText_SetAbstract(OH_UdsPlainText* pThis, const char* abstract)
```

**描述**

设置纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)中的纯文本摘要参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* pThis | 表示指向纯文本类型[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)实例的指针。 |
| const char\* abstract | 表示纯文本摘要参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsHyperlink_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsHyperlink* OH_UdsHyperlink_Create()
```

**描述**

创建超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsHyperlink_Destroy](capi-uds-h.md#oh_udshyperlink_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 12

**返回：**

| 类型 | 说明 |
| --- | --- |
| OH_UdsHyperlink\* | 执行则成功返回一个指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsHyperlink_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsHyperlink_Destroy(OH_UdsHyperlink* pThis)
```

**描述**

销毁超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)指针指向的实例对象。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |

### OH_UdsHyperlink_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHyperlink_GetType(OH_UdsHyperlink* pThis)
```

**描述**

从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取类型ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsHyperlink_GetUrl()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHyperlink_GetUrl(OH_UdsHyperlink* pThis)
```

**描述**

从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取URL参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回URL参数的字符串指针，否则返回nullptr。 |

### OH_UdsHyperlink_GetDescription()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHyperlink_GetDescription(OH_UdsHyperlink* pThis)
```

**描述**

从超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)中获取描述参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回描述参数的字符串指针，否则返回nullptr。 |

### OH_UdsHyperlink_SetUrl()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsHyperlink_SetUrl(OH_UdsHyperlink* pThis, const char* url)
```

**描述**

设置超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例中URL参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |
| const char\* url | 表示URL参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsHyperlink_SetDescription()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsHyperlink_SetDescription(OH_UdsHyperlink* pThis, const char* description)
```

**描述**

设置超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例中描述参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* pThis | 表示指向超链接类型[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)实例的指针。 |
| const char\* description | 表示描述信息。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsHtml_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsHtml* OH_UdsHtml_Create()
```

**描述**

创建超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsHtml_Destroy](capi-uds-h.md#oh_udshtml_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 12

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* | 执行成功则返回一个指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsHtml_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsHtml_Destroy(OH_UdsHtml* pThis)
```

**描述**

销毁超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)指针指向的实例对象。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |

### OH_UdsHtml_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHtml_GetType(OH_UdsHtml* pThis)
```

**描述**

获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中类型ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsHtml_GetContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHtml_GetContent(OH_UdsHtml* pThis)
```

**描述**

获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中HTML格式内容参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回HTML格式内容的字符串指针，否则返回nullptr。 |

### OH_UdsHtml_GetPlainContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsHtml_GetPlainContent(OH_UdsHtml* pThis)
```

**描述**

获取超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)对象中的纯文本内容参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回纯文本内容的字符串指针，否则返回nullptr。 |

### OH_UdsHtml_SetContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsHtml_SetContent(OH_UdsHtml* pThis, const char* content)
```

**描述**

设置超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)中的HTML格式内容参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |
| const char\* content | 表示HTML格式内容参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsHtml_SetPlainContent()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsHtml_SetPlainContent(OH_UdsHtml* pThis, const char* plainContent)
```

**描述**

设置超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)中的纯文本内容参数。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* pThis | 表示指向超文本标记语言类型[OH_UdsHtml](capi-udmf-oh-udshtml.md)实例的指针。 |
| const char\* plainContent | 表示纯文本内容参数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsAppItem* OH_UdsAppItem_Create()
```

**描述**

创建桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)指针及实例对象。当不再需要使用指针时，请使用[OH_UdsAppItem_Destroy](capi-uds-h.md#oh_udsappitem_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 12

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* | 执行成功返则回一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsAppItem_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsAppItem_Destroy(OH_UdsAppItem* pThis)
```

**描述**

销毁桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)指针指向的实例对象。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

### OH_UdsAppItem_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetType(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例获取类型ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetId(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取应用ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回应用ID的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetName(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取应用名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回应用名称的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetIconId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetIconId(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取图片ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回图片ID的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetLabelId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetLabelId(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取标签ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回标签ID的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetBundleName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetBundleName(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中获取bundle名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回bundle名称的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_GetAbilityName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsAppItem_GetAbilityName(OH_UdsAppItem* pThis)
```

**描述**

从桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)实例中ability名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回ability名称的字符串指针，否则返回nullptr。 |

### OH_UdsAppItem_SetId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetId(OH_UdsAppItem* pThis, const char* appId)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的应用ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* appId | 表示应用ID。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_SetName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetName(OH_UdsAppItem* pThis, const char* appName)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的应用名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* appName | 表示应用名称。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_SetIconId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetIconId(OH_UdsAppItem* pThis, const char* appIconId)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的图片ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* appIconId | 表示图片ID。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_SetLabelId()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetLabelId(OH_UdsAppItem* pThis, const char* appLabelId)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的标签ID。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* appLabelId | 表示标签ID。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_SetBundleName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetBundleName(OH_UdsAppItem* pThis, const char* bundleName)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的bundle名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* bundleName | 表示bundle名称。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsAppItem_SetAbilityName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsAppItem_SetAbilityName(OH_UdsAppItem* pThis, const char* abilityName)
```

**描述**

设置桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的ability名称。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* pThis | 表示一个指向桌面图标类型[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)对象的指针。 |
| const char\* abilityName | 表示ability名称。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsFileUri_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsFileUri* OH_UdsFileUri_Create()
```

**描述**

创建文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsFileUri_Destroy](capi-uds-h.md#oh_udsfileuri_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* | 执行成功则返回一个指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsFileUri_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsFileUri_Destroy(OH_UdsFileUri* pThis)
```

**描述**

销毁文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)的实例对象。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |

### OH_UdsFileUri_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsFileUri_GetType(OH_UdsFileUri* pThis)
```

**描述**

从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取类型ID。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsFileUri_GetFileUri()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsFileUri_GetFileUri(OH_UdsFileUri* pThis)
```

**描述**

从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取文件Uri。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回文件Uri的字符串指针，否则返回nullptr。 |

### OH_UdsFileUri_GetFileType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsFileUri_GetFileType(OH_UdsFileUri* pThis)
```

**描述**

从文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例中获取文件类型。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回文件类型的字符串指针，否则返回nullptr。 |

### OH_UdsFileUri_SetFileUri()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsFileUri_SetFileUri(OH_UdsFileUri* pThis, const char* fileUri)
```

**描述**

设置文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)对象的Uri信息。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |
| const char\* fileUri | 表示文件Uri。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsFileUri_SetFileType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsFileUri_SetFileType(OH_UdsFileUri* pThis, const char* fileType)
```

**描述**

设置文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)对象的文件类型。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* pThis | 表示指向文件Uri类型[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)实例的指针。 |
| const char\* fileType | 表示文件类型。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsPixelMap_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsPixelMap* OH_UdsPixelMap_Create()
```

**描述**

创建像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsPixelMap_Destroy](capi-uds-h.md#oh_udspixelmap_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* | 执行成功则返回一个指向像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsPixelMap_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsPixelMap_Destroy(OH_UdsPixelMap* pThis)
```

**描述**

销毁像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)的实例对象。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pThis | 表示指向像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例的指针。 |

### OH_UdsPixelMap_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsPixelMap_GetType(OH_UdsPixelMap* pThis)
```

**描述**

从像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例中获取类型ID。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pThis | 表示指向像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsPixelMap_GetPixelMap()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsPixelMap_GetPixelMap(OH_UdsPixelMap* pThis, OH_PixelmapNative* pixelmapNative)
```

**描述**

从像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例中获取像素图片[OH_PixelmapNative](capi-pixelmap-native-h.md#oh_pixelmapnative_antialiasinglevel)实例的指针。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pThis | 表示指向像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例的指针。 |
| OH_PixelmapNative\* pixelmapNative | 该参数是输出参数，表示指向像素图片[OH_PixelmapNative](capi-pixelmap-native-h.md#oh_pixelmapnative_antialiasinglevel)实例的指针。 |

### OH_UdsPixelMap_SetPixelMap()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. int OH_UdsPixelMap_SetPixelMap(OH_UdsPixelMap* pThis, OH_PixelmapNative* pixelmapNative)
```

**描述**

设置像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)对象的像素图片内容。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pThis | 表示指向像素图片类型[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)实例的指针。 |
| OH_PixelmapNative\* pixelmapNative | 表示指向像素图片[OH_PixelmapNative](capi-pixelmap-native-h.md#oh_pixelmapnative_antialiasinglevel)实例的指针 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsArrayBuffer_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsArrayBuffer* OH_UdsArrayBuffer_Create()
```

**描述**

创建ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)的实例对象以及指向它的指针。当不再需要使用指针时，请使用[OH_UdsArrayBuffer_Destroy](capi-uds-h.md#oh_udsarraybuffer_destroy)销毁实例对象，否则会导致内存泄漏。

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* | 执行成功则返回一个指向ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsArrayBuffer_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. int OH_UdsArrayBuffer_Destroy(OH_UdsArrayBuffer* buffer)
```

**描述**

销毁ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)的实例对象。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* buffer | 表示指向ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsArrayBuffer_SetData()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsArrayBuffer_SetData(OH_UdsArrayBuffer* buffer, unsigned char* data, unsigned int len)
```

**描述**

设置ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)对象的数据内容。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* buffer | 表示指向ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例的指针。 |
| unsigned char\* data | 表示用户自定义的ArrayBuffer数据。 |
| unsigned int len | 表示用户自定义的ArrayBuffer数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsArrayBuffer_GetData()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsArrayBuffer_GetData(OH_UdsArrayBuffer* buffer, unsigned char** data, unsigned int* len)
```

**描述**

从ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例中获取用户自定义的ArrayBuffer数据内容。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* buffer | 表示指向ArrayBuffer类型[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)实例的指针。 |
| unsigned char\*\* data | 该参数是输出参数，表示用户自定义的ArrayBuffer数据。 |
| unsigned int\* len | 该参数是输出参数，表示用户自定义的ArrayBuffer数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。 |

### OH_UdsContentForm_Create()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. OH_UdsContentForm* OH_UdsContentForm_Create()
```

**描述**

创建内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)指针及实例对象。

**起始版本：** 14

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* | 执行成功则返回一个指向内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例对象的指针，否则返回nullptr。 |

### OH_UdsContentForm_Destroy()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. void OH_UdsContentForm_Destroy(OH_UdsContentForm* pThis)
```

**描述**

销毁内容卡片类型数据[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)指针指向的实例对象。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

### OH_UdsContentForm_GetType()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsContentForm_GetType(OH_UdsContentForm* pThis)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取类型ID。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回类型ID的字符串指针，否则返回nullptr。 |

### OH_UdsContentForm_GetThumbData()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_GetThumbData(OH_UdsContentForm* pThis, unsigned char** thumbData, unsigned int* len)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取图片数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| unsigned char\*\* thumbData | 该参数是输出参数，表示内容卡片中的图片二进制数据。 |
| unsigned int\* len | 该参数是输出参数，表示内容卡片中的图片二进制数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。  若返回UDMF_ERR，表示出现了内部系统错误。 |

### OH_UdsContentForm_GetDescription()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsContentForm_GetDescription(OH_UdsContentForm* pThis)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取描述信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回描述信息的字符串指针，否则返回nullptr。 |

### OH_UdsContentForm_GetTitle()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsContentForm_GetTitle(OH_UdsContentForm* pThis)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取标题信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回标题信息的字符串指针，否则返回nullptr。 |

### OH_UdsContentForm_GetAppIcon()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_GetAppIcon(OH_UdsContentForm* pThis, unsigned char** appIcon, unsigned int* len)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取应用图标数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| unsigned char\*\* appIcon | 该参数是输出参数，表示内容卡片中的应用图标二进制数据。 |
| unsigned int\* len | 该参数是输出参数，表示内容卡片中的应用图标二进制数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效参数。  若返回UDMF_ERR，表示出现了内部系统错误。 |

### OH_UdsContentForm_GetAppName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsContentForm_GetAppName(OH_UdsContentForm* pThis)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取应用名称信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回应用名称信息的字符串指针，否则返回nullptr。 |

### OH_UdsContentForm_GetLinkUri()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_UdsContentForm_GetLinkUri(OH_UdsContentForm* pThis)
```

**描述**

从内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中获取超链接信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | 输入有效入参时返回超链接的字符串指针，否则返回nullptr。 |

### OH_UdsContentForm_SetThumbData()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetThumbData(OH_UdsContentForm* pThis, const unsigned char* thumbData, unsigned int len)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的图片数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const unsigned char\* thumbData | 表示内容卡片中的图片二进制数据。 |
| unsigned int len | 表示内容卡片中的图片二进制数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |

### OH_UdsContentForm_SetDescription()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetDescription(OH_UdsContentForm* pThis, const char* description)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的描述信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const char\* description | 表示描述信息。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |

### OH_UdsContentForm_SetTitle()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetTitle(OH_UdsContentForm* pThis, const char* title)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的标题信息。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const char\* title | 表示标题信息。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |

### OH_UdsContentForm_SetAppIcon()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetAppIcon(OH_UdsContentForm* pThis, const unsigned char* appIcon, unsigned int len)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的应用图标数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const unsigned char\* appIcon | 表示内容卡片中的应用图标二进制数据。 |
| unsigned int len | 表示内容卡片中的应用图标二进制数据的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |

### OH_UdsContentForm_SetAppName()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetAppName(OH_UdsContentForm* pThis, const char* appName)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的应用名称数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const char\* appName | 表示内容卡片中的应用名称。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |

### OH_UdsContentForm_SetLinkUri()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_UdsContentForm_SetLinkUri(OH_UdsContentForm* pThis, const char* linkUri)
```

**描述**

设置内容卡片类型[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)中的超链接数据。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* pThis | 表示指向[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)实例的指针。 |
| const char\* linkUri | 表示内容卡片中的超链接。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行的错误码。请参阅错误码定义[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)。  若返回UDMF_E_OK，表示执行成功。  若返回UDMF_E_INVALID_PARAM，表示传入了无效的参数。 |
