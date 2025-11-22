---
title: Class (PdfData)-@ohos.web.webview (Webview)-ArkTS API-ArkWeb（方舟Web）-应用框架 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-pdfdata
generated: '2025-10-18 10:25:06'
---

createPdf函数输出数据流类。

说明

- 本模块首批接口从API version 9开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 本Class首批接口从API version 14开始支持。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。
- 在网页生成PDF过程中，返回的是数据流，由PdfData类封装。

## pdfArrayBuffer14+

支持设备PhonePC/2in1TabletTVWearable

pdfArrayBuffer(): Uint8Array

获取网页生成的数据流。完整示例代码参考[createPdf](arkts-apis-webview-webviewcontroller.md#createpdf14)。

**系统能力：** SystemCapability.Web.Webview.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Uint8Array | 数据流。 |
