---
title: readerCore（阅读核心能力）-ArkTS API-Reader Kit（阅读服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/reader-read-core
generated: '2025-10-18 18:58:13'
---

本模块为Reader Kit核心能力。提供阅读页面数据基础类、页面状态、内容分页信息、页面排版属性、组件控制器等能力。

**起始版本：**5.0.4(16)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore }
from '@kit.ReaderKit';
```

## PageDatabaseBean

支持设备PhonePC/2in1Tablet

页面数据基础类。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| nodeType | string | 否 | 否 | 节点类型，固定值为“ReaderCoreIdentity”，表示阅读器节点。 |
| dataId | string | 否 | 否 | 节点标识，根据资源索引、页面偏移量自动生成。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor(nodeType: string, nodeDataId: string)

页面数据构造函数。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nodeType | string | 是 | 节点类型，固定值为“ReaderCoreIdentity”，表示阅读器节点。 |
| nodeDataId | string | 是 | 节点标识，根据子类[PageDataInfo](reader-read-core.md#section1064382518239).resourceIndex、[PageDataInfo](reader-read-core.md#section1064382518239).pageOffset字段自动生成。 |

## PageState

支持设备PhonePC/2in1Tablet

页面状态。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PAGE_WAITING | 1 | 等待加载。 |
| PAGE_LOADING | 2 | 加载中。 |
| PAGE_ON_SHOW | 3 | 加载成功。 |
| OPEN_BOOK_FAIL | 4 | 加载失败。 |

## PageDataInfo

支持设备PhonePC/2in1Tablet

内容分页信息，继承[PageDatabaseBean](reader-read-core.md#section393123711811)。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| nodeType | string | 否 | 否 | 节点类型，固定值为"ReaderCoreIdentity"，表示阅读器节点。 |
| dataId | string | 否 | 否 | 节点标识，根据“resourceIndex”、“pageOffset”字段自动生成。 |
| pageHeaderContent | string | 否 | 否 | 页眉文本。（预留字段，暂不支持。） |
| pageFooterContent | string | 否 | 否 | 页脚文本。（预留字段，暂不支持。） |
| startDomPos | string | 否 | 否 | 当前页的起始位置信息。 |
| endDomPos | string | 否 | 否 | 当前页的结束位置信息。 |
| state | [PageState](reader-read-core.md#section143420551333) | 否 | 否 | 页面状态。 |
| resourceIndex | number | 否 | 否 | 书脊内容节点索引[SpineItem](reader-book-parser.md#section1029864651619).index。 |
| pageOffset | number | 否 | 否 | 页数偏移值，从0开始取值。  例如：一个内容资源文件有50页，这个值的取值范围则为0-49。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor(nodeType: string, nodeId: string)

内容分页信息构造函数。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nodeType | string | 是 | 节点类型，固定值为“ReaderCoreIdentity”。 |
| nodeId | string | 是 | 节点标识，根据子类[PageDataInfo](reader-read-core.md#section1064382518239).resourceIndex、[PageDataInfo](reader-read-core.md#section1064382518239).pageOffset字段自动生成。 |

## ReaderSetting

支持设备PhonePC/2in1Tablet

页面排版属性。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| fontName | string | 否 | 否 | 字体名称。 |
| fontSize | number | 否 | 否 | 字号大小，单位：px。 |
| fontWeight | number | 否 | 否 | 文本的字体粗细，依赖所引用的字体文件是否支持设置文本的粗细。（预留字段，暂不支持。） |
| fontColor | string | 否 | 否 | 字体颜色。例如'#ffffff'、'rgba(248, 249, 250, 1)'。  注意  字体颜色的值限制如下：   - 对于16进制颜色值，只支持6位颜色值，不支持透明度。 - 对于rgba颜色值，透明度的值只支持1。 |
| fontPath | string | 否 | 否 | 字体文件本地路径。  支持两种存放路径：   - 工程目录resources/rawfile文件夹。 - 应用[沙箱路径](../harmonyos-guides/app-sandbox-directory.md)。 |
| lineHeight | number | 否 | 否 | 行高系数。一行文本实际显示高度为fontSize \* lineHeight。 |
| nightMode | boolean | 否 | 否 | 是否深色模式，需要开发者在监听到深、浅模式变化时手动设置。  用于仿真翻页时背面主题色的绘制。   - true：深色模式 - false：浅色模式，默认是false |
| themeColor | string | 否 | 否 | 主题背景色。示例：'#ffffff'、'rgba(248, 249, 250, 1)'。  如果有设置背景图的情况下，通常用于仿真翻页时背面主题色的绘制。  如果没有设置背景图片，还会用于渲染阅读页的背景色。  注意  背景色的值限制如下：   - 对于16进制颜色值，只支持6位颜色值，不支持透明度。 - 对于rgba颜色值，透明度的值只支持1。 |
| themeBgImg | string | 否 | 否 | 主题背景图路径，用于阅读页背景的绘制。  支持两种存放路径：   - 工程目录resources/rawfile文件夹。 - 应用[沙箱路径](../harmonyos-guides/app-sandbox-directory.md)。 |
| flipMode | string | 否 | 否 | 翻页方式。   - '0'：仿真 - '1'：横滑   默认值为0。 |
| scaledDensity | number | 否 | 否 | 系统显示文本的缩放因子，该值通过[display.getDefaultDisplaySync().scaledDensity](js-apis-display.md#displaygetdefaultdisplaysync9)字段获取。  在智慧多窗等场景，文本缩放因子发生变化时，开发者需要调用ReaderComponentController组件控制器的[setPageConfig](reader-read-core.md#section6297758718)接口更新该属性。 |
| viewPortWidth | number | 否 | 否 | 排版视口宽度，单位：px。 |
| viewPortHeight | number | 否 | 否 | 排版视口高度，单位：px。 |

## ReaderComponentController

支持设备PhonePC/2in1Tablet

[ReadPageComponent](reader-api-readpagecomponent.md#section3730195311450)组件控制器，需要配合ReadPageComponent组件一起使用。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

### init

支持设备PhonePC/2in1Tablet

init(context: common.UIAbilityContext): Promise<void>

初始化ReaderComponentController，使用Promise异步回调。

注意

在集成ReaderComponentController时，初始化接口一定要优先于controller的其他接口之前执行。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 当前应用上下文。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](errorcode-universal.md#section401-参数检查失败) | Parameter error. |
| [1016910004](reader-error-code.md#section11556619102) | Invalid caller. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { common } from '@kit.AbilityKit';

5. private async init(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context);
10. } catch (err) {
11. hilog.error(0x0000, 'testTag', `failed to init, Code is ${err.code}, message is ${err.message}`);
12. }
13. }
```

### registerBookParser

支持设备PhonePC/2in1Tablet

registerBookParser(bookParserHandler: bookParser.BookParserHandler): void

注册书籍解析器。

注意

registerBookParser接口需要在[startPlay](reader-read-core.md#section3667128165411)接口之前调用，否则将会抛出异常。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bookParserHandler | bookParser.[BookParserHandler](reader-book-parser.md#section59035422210) | 是 | 书籍解析器。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](errorcode-universal.md#section401-参数检查失败) | Parameter error. |
| [1016900002](reader-error-code.md#section174762013118) | Read Page Component is not initialized. |
| [1016900003](reader-error-code.md#section16343120935) | Invalid request. |
| [1016900999](reader-error-code.md#section14689171516514) | Other error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bookParser, readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async registerBookParser(){
6. try {
7. let path:string='./download/ebook/abc.epub';
8. let bookParserHandler: bookParser.BookParserHandler = await bookParser.getDefaultHandler(path);
9. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
10. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
11. await readerComponentController.init(context);
12. readerComponentController.registerBookParser(bookParserHandler);
13. } catch (err) {
14. hilog.error(0x0000, 'testTag', `failed to registerBookParser, Code is ${err.code}, message is ${err.message}`);
15. }
16. }
```

### setPageConfig

支持设备PhonePC/2in1Tablet

setPageConfig(pageConfig: ReaderSetting): void

设置或者修改页面排版属性。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pageConfig | [ReaderSetting](reader-read-core.md#section13615732174218) | 是 | 页面排版属性。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](errorcode-universal.md#section401-参数检查失败) | Parameter error. |
| [1016900002](reader-error-code.md#section174762013118) | Read Page Component is not initialized. |
| [1016900003](reader-error-code.md#section16343120935) | Invalid request. |
| [1016900999](reader-error-code.md#section14689171516514) | Other error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { display } from '@kit.ArkUI';

6. private async setPageConfig(){
7. try {
8. let readerSetting: readerCore.ReaderSetting = {
9. fontName: '系统字体',
10. fontPath: '',
11. fontSize: 18,
12. fontColor: '#000000',
13. fontWeight: 400,
14. lineHeight: 1.9,
15. nightMode: false,
16. themeColor: 'rgba(248, 249, 250, 1)',
17. themeBgImg: '',
18. flipMode: '0',
19. scaledDensity: display.getDefaultDisplaySync().scaledDensity > 0 ? display.getDefaultDisplaySync().scaledDensity :
20. 1,
21. viewPortWidth: 370, // 视口宽度，需要根据设备实际情况获取
22. viewPortHeight: 800, // 视口高度，需要根据设备实际情况获取
23. };

25. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
26. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
27. await readerComponentController.init(context);
28. readerComponentController.setPageConfig(readerSetting);
29. } catch (err) {
30. hilog.error(0x0000, 'testTag', `failed to setPageConfig, Code is ${err.code}, message is ${err.message}`);
31. }
32. }
```

### startPlay

支持设备PhonePC/2in1Tablet

startPlay(spineIndex: number, domPos: string): Promise<void>

以指定阅读进度打开书籍，使用Promise异步回调。

注意

startPlay接口需在[registerBookParser](reader-read-core.md#section181215815104)事件成功触发后，才能调用。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| spineIndex | number | 是 | 内容资源索引[SpineItem](reader-book-parser.md#section1029864651619).index。 |
| domPos | string | 是 | 用户上次阅读进度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](errorcode-universal.md#section401-参数检查失败) | Parameter error. |
| [1016900002](reader-error-code.md#section174762013118) | Read Page Component is not initialized. |
| [1016900003](reader-error-code.md#section16343120935) | Invalid request. |
| [1016900999](reader-error-code.md#section14689171516514) | Other error. |
| [1016910001](reader-error-code.md#section13763141364) | Invalid spine item. |
| [1016910002](reader-error-code.md#section15116730175) | Unexpected spine item resource data. |
| [1016910003](reader-error-code.md#section216871194) | Spine item resource data out of range. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bookParser, readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async startPlay(){
6. try {
7. // 当前应用下资源的沙箱路径地址
8. let path: string = './download/ebook/abc.epub';
9. let bookParserHandler: bookParser.BookParserHandler = await bookParser.getDefaultHandler(path);
10. let spineList: bookParser.SpineItem[] = bookParserHandler.getSpineList();
11. let spineIndex: number = spineList[0].index;
12. let domPos: string = '';

14. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
15. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
16. await readerComponentController.init(context);
17. readerComponentController.registerBookParser(bookParserHandler);
18. // 调用startPlay接口初始化书籍内容显示
19. readerComponentController.startPlay(spineIndex|| 0, domPos);
20. } catch (err) {
21. hilog.error(0x0000, 'testTag', `failed to startPlay, Code is ${err.code}, message is ${err.message}`);
22. }
23. }
```

### flipPage

支持设备PhonePC/2in1Tablet

flipPage(isNext: boolean): void

触发[ReadPageComponent](reader-api-readpagecomponent.md#section3730195311450)组件进行翻页。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNext | boolean | 是 | 是否翻到下一页。  true：往下一页翻页。  false：往上一页翻页。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](errorcode-universal.md#section401-参数检查失败) | Parameter error. |
| [1016900002](reader-error-code.md#section174762013118) | Read Page Component is not initialized. |
| [1016900003](reader-error-code.md#section16343120935) | Invalid request. |
| [1016900999](reader-error-code.md#section14689171516514) | Other error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async flipPage(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context);
10. // 翻下一页
11. readerComponentController.flipPage(true);
12. } catch (err) {
13. hilog.error(0x0000, 'testTag', `failed to flipPage, Code is ${err.code}, message is ${err.message}`);
14. }
15. }
```

### releaseBook

支持设备PhonePC/2in1Tablet

releaseBook(): void

释放书籍资源，在退出阅读器等释放资源场景时使用。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async releaseBook(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context);
10. // 释放加载书籍时的资源
11. readerComponentController.releaseBook();
12. } catch (err) {
13. hilog.error(0x0000, 'testTag', `failed to init, Code is ${err.code}, message is ${err.message}`);
14. }
15. }
```

### on('pageShow')

支持设备PhonePC/2in1Tablet

on(type: 'pageShow', callback: Callback<PageDataInfo>): void

注册章节内容分页展示结果回调。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为“pageShow”。 |
| callback | Callback<[PageDataInfo](reader-read-core.md#section1064382518239)> | 是 | 回调函数，返回内容分页排版信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async registerListener(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context)
10. readerComponentController.on('pageShow', (data: readerCore.PageDataInfo): void => {
11. // 开发者可在此保存内容分布排版数据，利用data.resourceIndex及data.startDomPos数据调用startPlay接口继续阅读
12. hilog.info(0x0000, 'testTag', 'pageshow: data is: ' + JSON.stringify(data));
13. })
14. } catch (err) {
15. hilog.error(0x0000, 'testTag', `failed to registerListener, Code is ${err.code}, message is ${err.message}`);
16. }
17. }
```

### off('pageShow')

支持设备PhonePC/2in1Tablet

off(type: 'pageShow', callback?: Callback<PageDataInfo>): void

注销章节内容分页展示结果回调，可在页面销毁时调用。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为“pageShow”。 |
| callback | Callback<[PageDataInfo](reader-read-core.md#section1064382518239)> | 否 | 回调函数，需要传“on('pageShow')”同样的回调函数，若不传则注销所有的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async unregisterListener(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context);
10. readerComponentController.off('pageShow');
11. } catch (err) {
12. hilog.error(0x0000, 'testTag', `failed to unregisterListener, Code is ${err.code}, message is ${err.message}`);
13. }
14. }
```

### on('resourceRequest')

支持设备PhonePC/2in1Tablet

on(type: 'resourceRequest', callback: bookParser.CallbackRes<string, ArrayBuffer>): void

注册资源请求回调，如果设置了自定义背景，字体时，排版引擎会通过此接口获取对应的资源ArrayBuffer。

注意

注册多个资源请求回调时，只会生效最后一个。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为“resourceRequest”。 |
| callback | bookParser.[CallbackRes](reader-book-parser.md#section174676520576)<string, ArrayBuffer> | 是 | 回调函数，string：请求资源路径。ArrayBuffer：请求资源对应的二进制数据。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bookParser, readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. private selectFontPath = 'fonts/SourceHanSerifCN-VF.ttf';

8. private async registerListener(){
9. try {
10. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
11. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
12. await readerComponentController.init(context)
13. readerComponentController.on('resourceRequest', this.resourceRequest);
14. } catch (err) {
15. hilog.error(0x0000, 'testTag', `failed to registerListener, Code is ${err.code}, message is ${err.message}`);
16. }
17. }

19. private resourceRequest: bookParser.CallbackRes<string,ArrayBuffer> = (fileName: string): ArrayBuffer => {
20. if (this.isFont(fileName)) {
21. let res = $rawfile(this.selectFontPath);
22. let context = this.getUIContext().getHostContext();
23. if (res && context) {
24. try {
25. // 获取资源路径下的字体数据
26. let value: Uint8Array = context.resourceManager.getRawFileContentSync(this.selectFontPath);
27. hilog.info(0x0000, 'testTag', 'resourceRequest : get success');
28. return value.buffer as ArrayBuffer;
29. } catch (error) {
30. let code = (error as BusinessError).code;
31. let message = (error as BusinessError).message;
32. hilog.error(0x0000, 'testTag', `callback getRawFileContent failed, error code: ${code}, message: ${message}.`);
33. }
34. }
35. }
36. return new ArrayBuffer(0);
37. }

39. private isFont(filePath: string): boolean {
40. let options = [".ttf", ".woff2", ".otf"];
41. let path = filePath.toLowerCase();
42. let result = path.indexOf(options[0]) != -1 || path.indexOf(options[1]) != -1 || path.indexOf(options[2]) != -1;
43. hilog.info(0x0000, 'testTag', 'isFont = ' + result);
44. return result;
45. }
```

### off('resourceRequest')

支持设备PhonePC/2in1Tablet

off(type: 'resourceRequest', callback?: bookParser.CallbackRes<string, ArrayBuffer>): void

注销资源请求回调接口，可在页面销毁时调用。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，支持的事件为“resourceRequest”。 |
| callback | bookParser.[CallbackRes](reader-book-parser.md#section174676520576)<string, ArrayBuffer> | 否 | 回调函数，需要传与“on('resourceRequest')”同样的回调函数，若不传则注销所有的回调函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { readerCore } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private async unregisterListener(){
6. try {
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();
9. await readerComponentController.init(context);
10. readerComponentController.off('resourceRequest');
11. } catch (err) {
12. hilog.error(0x0000, 'testTag', `failed to unregisterListener, Code is ${err.code}, message is ${err.message}`);
13. }
14. }
```
