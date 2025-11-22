---
title: Class (WebSchemeHandler)-@ohos.web.webview (Webview)-ArkTS API-ArkWeb（方舟Web）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-webschemehandler
generated: '2025-10-18 10:26:41'
---

用于拦截指定scheme的请求的拦截器。

说明

- 本模块首批接口从API version 9开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 本Class首批接口从API version 12开始支持。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { webview }
from '@kit.ArkWeb';
```

## onRequestStart12+

支持设备PhonePC/2in1TabletTVWearable

onRequestStart(callback: (request: WebSchemeHandlerRequest, handler: WebResourceHandler) => boolean): void

当请求开始时的回调，在该回调函数中可以决定是否拦截该请求。当回调返回false时，表示不拦截此请求，此时handler失效；当回调返回true时，表示拦截此请求。

**系统能力：** SystemCapability.Web.Webview.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | (request: [WebSchemeHandlerRequest](arkts-apis-webview-webschemehandlerrequest.md), handler: [WebResourceHandler](arkts-apis-webview-webresourcehandler.md)) => boolean | 是 | 拦截对应scheme请求开始时触发的回调。request为请求，handler用于提供自定义的返回头以及返回体给Web组件，返回值表示该请求是否拦截。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { buffer } from '@kit.ArkTS';
5. import { WebNetErrorList } from '@ohos.web.netErrorList';

7. @Entry
8. @Component
9. struct WebComponent {
10. controller: webview.WebviewController = new webview.WebviewController();
11. schemeHandler: webview.WebSchemeHandler = new webview.WebSchemeHandler();
12. htmlData: string = "<html><body bgcolor=\"white\">Source:<pre>source</pre></body></html>";

14. build() {
15. Column() {
16. Web({ src: 'https://www.example.com', controller: this.controller })
17. .onControllerAttached(() => {
18. try {
19. this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
20. console.info("[schemeHandler] onRequestStart");
21. try {
22. console.info("[schemeHandler] onRequestStart url:" + request.getRequestUrl());
23. console.info("[schemeHandler] onRequestStart method:" + request.getRequestMethod());
24. console.info("[schemeHandler] onRequestStart referrer:" + request.getReferrer());
25. console.info("[schemeHandler] onRequestStart isMainFrame:" + request.isMainFrame());
26. console.info("[schemeHandler] onRequestStart hasGesture:" + request.hasGesture());
27. console.info("[schemeHandler] onRequestStart header size:" + request.getHeader().length);
28. console.info("[schemeHandler] onRequestStart resource type:" + request.getRequestResourceType());
29. console.info("[schemeHandler] onRequestStart frame url:" + request.getFrameUrl());
30. let header = request.getHeader();
31. for (let i = 0; i < header.length; i++) {
32. console.info("[schemeHandler] onRequestStart header:" + header[i].headerKey + " " + header[i].headerValue);
33. }
34. let stream = request.getHttpBodyStream();
35. if (stream) {
36. console.info("[schemeHandler] onRequestStart has http body stream");
37. } else {
38. console.info("[schemeHandler] onRequestStart has no http body stream");
39. }
40. } catch (error) {
41. console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
42. }

44. if (request.getRequestUrl().endsWith("example.com")) {
45. return false;
46. }

48. let response = new webview.WebSchemeHandlerResponse();
49. try {
50. response.setNetErrorCode(WebNetErrorList.NET_OK);
51. response.setStatus(200);
52. response.setStatusText("OK");
53. response.setMimeType("text/html");
54. response.setEncoding("utf-8");
55. response.setHeaderByName("header1", "value1", false);
56. } catch (error) {
57. console.error(`[schemeHandler] ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
58. }

60. // 调用 didFinish/didFail 前需要优先调用 didReceiveResponse 将构造的响应头传递给被拦截的请求。
61. let buf = buffer.from(this.htmlData)
62. try {
63. if (buf.length == 0) {
64. console.info("[schemeHandler] length 0");
65. resourceHandler.didReceiveResponse(response);
66. // 如果认为buf.length为0是正常情况，则调用resourceHandler.didFinish，否则调用resourceHandler.didFail
67. resourceHandler.didFail(WebNetErrorList.ERR_FAILED);
68. } else {
69. console.info("[schemeHandler] length 1");
70. resourceHandler.didReceiveResponse(response);
71. resourceHandler.didReceiveResponseBody(buf.buffer);
72. resourceHandler.didFinish();
73. }
74. } catch (error) {
75. console.error(`[schemeHandler] ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
76. }
77. return true;
78. })

80. this.schemeHandler.onRequestStop((request: webview.WebSchemeHandlerRequest) => {
81. console.info("[schemeHandler] onRequestStop");
82. });

84. this.controller.setWebSchemeHandler('https', this.schemeHandler);
85. } catch (error) {
86. console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
87. }
88. })
89. .javaScriptAccess(true)
90. .domStorageAccess(true)
91. }
92. }
93. }
```

## onRequestStop12+

支持设备PhonePC/2in1TabletTVWearable

onRequestStop(callback: Callback<WebSchemeHandlerRequest>): void

当请求完成时的回调，仅当[onRequestStart](arkts-apis-webview-webschemehandler.md#onrequeststart12)回调决定拦截此请求时触发。触发的时机有以下两点：

1.WebResourceHandler调用didFail或者didFinish。

2.此请求因为其他原因中断。

**系统能力：** SystemCapability.Web.Webview.Core

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[WebSchemeHandlerRequest](arkts-apis-webview-webschemehandlerrequest.md)> | 是 | 对应请求结束的回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Invalid input parameter. |

**示例：**

完整示例代码参考[onRequestStart](arkts-apis-webview-webschemehandler.md#onrequeststart12)。
