---
title: Class (BackForwardCacheOptions)-@ohos.web.webview (Webview)-ArkTS API-ArkWeb（方舟Web）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-backforwardcacheoptions
generated: '2025-10-18 10:24:28'
---

前进后退缓存相关设置对象，用来控制Web组件前进后退缓存相关选项。

说明

- 本模块接口从API version 9开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 本Class首批接口从API version 12开始支持。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。

**系统能力：** SystemCapability.Web.Webview.Core

## 属性

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| size12+ | number | 否 | 否 | 设置每个Web组件允许缓存的最大页面个数。  默认为1，最大可设置为50。  设置为0或负数时，前进后退缓存功能不生效。  Web会根据内存压力对缓存进行回收。 |
| timeToLive12+ | number | 否 | 否 | 设置每个Web组件允许页面在前进后退缓存中停留的时间。  设置为0或负数时，前进后退缓存功能不生效。  默认值：600。  单位：秒。 |

## constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor()

BackForwardCacheOptions的构造函数。

**系统能力：** SystemCapability.Web.Webview.Core
