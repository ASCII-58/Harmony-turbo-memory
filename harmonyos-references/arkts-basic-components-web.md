---
title: 组件描述-Web-ArkTS 组件-ArkWeb（方舟Web）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-basic-components-web
generated: '2025-10-18 10:28:04'
---

提供具有网页显示能力的Web组件，[@ohos.web.webview](arkts-apis-webview.md)提供Web控制能力。

说明

- 该组件首批接口从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。

该模块提供以下Web组件网页显示相关的常用功能：

- [ClientAuthenticationHandler](s-basic-components-web-clientauthenticationhandler.md)：客户端证书请求事件。
- [ConsoleMessage](arkts-basic-components-web-consolemessage.md)：控制台信息。
- [ControllerHandler](arkts-basic-components-web-controllerhandler.md)：新建Web组件的WebviewController对象。
- [DataResubmissionHandler](arkts-basic-components-web-dataresubmissionhandler.md)：表单数据操作对象。
- [EventResult](arkts-basic-components-web-eventresult.md)：同层事件消费结果。
- [FileSelectorParam](arkts-basic-components-web-fileselectorparam.md)：Web组件获取文件对象。
- [FileSelectorResult](arkts-basic-components-web-fileselectorresult.md)：Web组件文件选择结果。
- [FullScreenExitHandler](arkts-basic-components-web-fullscreenexithandler.md)：Web组件退出全屏的操作对象。
- [HttpAuthHandler](arkts-basic-components-web-httpauthhandler.md)：HttpAuth认证请求相关操作功能对象。
- [JsGeolocation](arkts-basic-components-web-jsgeolocation.md)：地理位置信息权限功能。
- [JsResult](arkts-basic-components-web-jsresult.md)：弹窗操作。
- [PermissionRequest](arkts-basic-components-web-permissionrequest.md)：权限请求。
- [ScreenCaptureHandler](arkts-basic-components-web-screencapturehandler.md)：屏幕捕获相关权限操作。
- [SslErrorHandler](arkts-basic-components-web-sslerrorhandler.md)：SSL错误事件操作功能。
- [WebContextMenuParam](arkts-basic-components-web-webcontextmenuparam.md)：长按或鼠标右键弹出菜单信息。
- [WebContextMenuResult](arkts-basic-components-web-webcontextmenuresult.md)：控制长按或鼠标右键弹出菜单。
- [WebCookie](arkts-basic-components-web-webcookie.md)：当前应用中Web组件的Cookie管理操作。
- [WebKeyboardController](arkts-basic-components-web-webkeyboardcontroller.md)：控制自定义键盘。
- [WebResourceError](arkts-basic-components-web-webresourceerror.md)：资源管理错误。
- [WebResourceRequest](arkts-basic-components-web-webresourcerequest.md)：资源获取请求。
- [WebResourceResponse](arkts-basic-components-web-webresourceresponse.md)：资源获取响应。

## 需要权限

支持设备PhonePC/2in1TabletTVWearable

访问在线网页时需添加网络权限：ohos.permission.INTERNET，具体申请方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 接口

支持设备PhonePC/2in1TabletTVWearable

Web(value: WebOptions)

说明

不支持转场动画。

同一页面的多个Web组件，必须绑定不同的WebviewController。

**系统能力：** SystemCapability.Web.Webview.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [WebOptions](arkts-basic-components-web-i.md#weboptions) | 是 | 定义Web选项。 |

**示例：**

加载在线网页。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller: webview.WebviewController = new webview.WebviewController();

9. build() {
10. Column() {
11. Web({ src: 'www.example.com', controller: this.controller })
12. }
13. }
14. }
```

隐私模式Webview加载在线网页。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller: webview.WebviewController = new webview.WebviewController();

9. build() {
10. Column() {
11. Web({ src: 'www.example.com', controller: this.controller, incognitoMode: true })
12. }
13. }
14. }
```

Web组件同步渲染模式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller: webview.WebviewController = new webview.WebviewController();

9. build() {
10. Column() {
11. Web({ src: 'www.example.com', controller: this.controller, renderMode: RenderMode.SYNC_RENDER })
12. }
13. }
14. }
```

Web组件指定共享渲染进程。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller1: webview.WebviewController = new webview.WebviewController();
8. controller2: webview.WebviewController = new webview.WebviewController();

10. build() {
11. Column() {
12. Web({ src: 'www.example.com', controller: this.controller1, sharedRenderProcessToken: "111" })
13. Web({ src: 'www.w3.org', controller: this.controller2, sharedRenderProcessToken: "111" })
14. }
15. }
16. }
```

加载本地网页。

通过$rawfile方式加载。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller: webview.WebviewController = new webview.WebviewController();

9. build() {
10. Column() {
11. // 通过$rawfile加载本地资源文件。
12. Web({ src: $rawfile("index.html"), controller: this.controller })
13. }
14. }
15. }
```

通过resources协议加载。

使用 resource://rawfile/ 协议前缀可以避免常规 $rawfile 方式在处理带有“#”路由链接时的局限性。当URL中包含“#”号时，“#”后面的内容会被视为锚点（fragment）。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { webview } from '@kit.ArkWeb';

4. @Entry
5. @Component
6. struct WebComponent {
7. controller: webview.WebviewController = new webview.WebviewController();

9. build() {
10. Column() {
11. // 通过resource协议加载本地资源文件。
12. Web({ src: "resource://rawfile/index.html#home", controller: this.controller })
13. }
14. }
15. }
```

在“src\main\resources\rawfile”文件夹下创建index.html：

收起

自动换行

深色代码主题

复制

```xml
1. <!-- index.html -->
2. <!DOCTYPE html>
3. <html>
4. <body>
5. <div id="content"></div>

7. <script>
8. function loadContent() {
9. var hash = window.location.hash;
10. var contentDiv = document.getElementById('content');

12. if (hash === '#home') {
13. contentDiv.innerHTML = '<h1>Home Page</h1><p>Welcome to the Home Page!</p>';
14. } else {
15. contentDiv.innerHTML = '<h1>Default Page</h1><p>This is the default content.</p>';
16. }
17. }

19. // 加载界面
20. window.addEventListener('load', loadContent);

22. // 当hash变化时，更新界面
23. window.addEventListener('hashchange', loadContent);
24. </script>
25. </body>
26. </html>
```

加载沙箱路径下的本地资源文件，需要开启应用中文件系统的访问[fileAccess](arkts-basic-components-web-attributes.md#fileaccess)权限。

1. 通过构造的单例对象GlobalContext获取沙箱路径。

   收起

   自动换行

   深色代码主题

   复制

   ```typescript
   1. // GlobalContext.ets
   2. export class GlobalContext {
   3. private constructor() {}
   4. private static instance: GlobalContext;
   5. private _objects = new Map<string, Object>();

   7. public static getContext(): GlobalContext {
   8. if (!GlobalContext.instance) {
   9. GlobalContext.instance = new GlobalContext();
   10. }
   11. return GlobalContext.instance;
   12. }

   14. getObject(value: string): Object | undefined {
   15. return this._objects.get(value);
   16. }

   18. setObject(key: string, objectClass: Object): void {
   19. this._objects.set(key, objectClass);
   20. }
   21. }
   ```

   收起

   自动换行

   深色代码主题

   复制

   ```typescript
   1. // xxx.ets
   2. import { webview } from '@kit.ArkWeb';
   3. import { GlobalContext } from '../GlobalContext';

   5. let url = 'file://' + GlobalContext.getContext().getObject("filesDir") + '/index.html';

   7. @Entry
   8. @Component
   9. struct WebComponent {
   10. controller: webview.WebviewController = new webview.WebviewController();

   12. build() {
   13. Column() {
   14. // 加载沙箱路径文件。
   15. Web({ src: url, controller: this.controller })
   16. .fileAccess(true)
   17. }
   18. }
   19. }
   ```
2. 修改EntryAbility.ets。

   以filesDir为例，获取沙箱路径。若想获取其他路径，请参考[应用文件路径](../harmonyos-guides/application-context-stage.md#获取应用文件路径)。

   收起

   自动换行

   深色代码主题

   复制

   ```typescript
   1. // xxx.ets
   2. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
   3. import { webview } from '@kit.ArkWeb';
   4. import { GlobalContext } from '../GlobalContext';

   6. export default class EntryAbility extends UIAbility {
   7. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
   8. // 通过在GlobalContext对象上绑定filesDir，可以实现UIAbility组件与UI之间的数据同步。
   9. GlobalContext.getContext().setObject("filesDir", this.context.filesDir);
   10. console.log("Sandbox path is " + GlobalContext.getContext().getObject("filesDir"));
   11. }
   12. }
   ```

   加载的html文件。

   收起

   自动换行

   深色代码主题

   复制

   ```xml
   1. <!-- index.html -->
   2. <!DOCTYPE html>
   3. <html>
   4. <body>
   5. <p>Hello World</p>
   6. </body>
   7. </html>
   ```
