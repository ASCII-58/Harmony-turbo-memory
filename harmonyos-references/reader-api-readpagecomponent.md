---
title: ReadPageComponent（阅读页组件）-ArkTS组件-Reader Kit（阅读服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/reader-api-readpagecomponent
generated: '2025-10-18 18:58:15'
---

本模块提供ReadPageComponent组件，HarmonyOS应用通过集成该组件可快速构建书籍阅读功能。

**起始版本：**5.0.4(16)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { ReadPageComponent }
from '@kit.ReaderKit';
```

## ReadPageComponent

支持设备PhonePC/2in1Tablet

阅读页组件，支持对书籍排版内容的显示、多种翻页交互和翻页动效，以及翻页阅读过程中阅读器所需要的进度、行为感知能力。

说明

- 支持根据阅读排版设置[ReaderSetting](reader-read-core.md#section13615732174218)对书籍内容进行按页进行排版、渲染。
- 支持适配不同的设备屏幕尺寸（Phone、PC/2in1、Tablet，包括横竖屏适配），并在此基础上支持通过点击、滑动的方式进行阅读交互，支持仿真、横滑翻页方式（包括翻页过程动效）。
- 支持排版结果通知能力，打开书籍或者触发翻页后按页提供当前页的排版结果信息[PageDataInfo](reader-read-core.md#section1064382518239)。

**装饰器类型：**@Component

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**参数：**

| 参数名 | 类型 | 装饰器类型 | 说明 |
| --- | --- | --- | --- |
| controller | [ReaderComponentController](reader-read-core.md#section1917812014110) | _ | ReadPageComponent控制器。 |
| readerCallback | AsyncCallback<readerCore.[ReaderComponentController](reader-read-core.md#section1917812014110)> | _ | 回调函数。 |

### build

支持设备PhonePC/2in1Tablet

build(): void

用于创建ReadPageComponent对象的构造函数。

**元服务API：**从版本5.0.4(16)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Reader.ReaderService.ReaderCore

**起始版本：**5.0.4(16)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bookParser, readerCore, ReadPageComponent } from '@kit.ReaderKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. @Entry
7. @Component
8. struct Reader {
9. private readerComponentController: readerCore.ReaderComponentController = new readerCore.ReaderComponentController();

11. aboutToAppear(): void {
12. this.init();
13. }

15. private async init() {
16. try {
17. // 当前应用下资源的沙箱路径地址
18. let path: string = './download/ebook/abc.epub';
19. let bookParserHandler: bookParser.BookParserHandler = await bookParser.getDefaultHandler(path);
20. let spineList: bookParser.SpineItem[] = bookParserHandler.getSpineList();
21. let spineIndex: number = spineList[0].index;
22. let domPos: string = '';

24. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
25. let initPromise: Promise<void> = this.readerComponentController.init(context);
26. let defaultHandlerPromise: Promise<bookParser.BookParserHandler> = bookParser.getDefaultHandler(path);
27. let result: [bookParser.BookParserHandler, void] = await Promise.all([defaultHandlerPromise, initPromise]);
28. let defaultHandler = result[0];
29. this.readerComponentController.registerBookParser(defaultHandler);
30. this.readerComponentController.startPlay(spineIndex || 0, domPos);
31. } catch (err) {
32. hilog.error(0x0000, 'testTag', `failed to startPlay, Code is ${err.code}, message is ${err.message}`);
33. }
34. }

36. aboutToDisappear(): void {
37. this.readerComponentController.releaseBook();
38. }

40. build() {
41. Stack() {
42. ReadPageComponent({
43. controller: this.readerComponentController,
44. readerCallback: (err: BusinessError, data: readerCore.ReaderComponentController) => {
45. this.readerComponentController = data;
46. }
47. })
48. }.width('100%').height('100%').onClick(() => {
49. // 支持在此实现点击拉起菜单栏功能
50. })
51. }
52. }
```
