---
title: BuilderNode-arkui-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-buildernode
generated: '2025-10-18 04:02:59'
---

提供能够挂载系统组件的自定义节点BuilderNode。BuilderNode仅可作为叶子节点使用。使用方式参考[BuilderNode开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode)。最佳实践请参考[组件动态创建-组件动态添加、更新和删除](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-ui-dynamic-operations#section153921947151012)。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

若传入的Builder的根节点为语法节点（[Ifelse](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)/[foreach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)/[lazyforeach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)/[ContentSlot](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-contentslot)…）、[Span](ts-basic-components-span.md)、[ContainerSpan](ts-basic-components-containerspan.md)、[SymbolSpan](ts-basic-components-symbolspan.md)或自定义组件，将额外生成一个[FrameNode](js-apis-arkui-framenode.md)，在节点树中显示为“BuilderProxyNode”，这会导致树结构变化，影响某些测试的传递过程。详情参见[BuilderNode内的BuilderProxyNode导致树结构发生变化](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#buildernode内的builderproxynode导致树结构发生变化)。

如果在跨页面复用BuilderNode时显示异常，可参考[跨页面复用注意事项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#跨页面复用注意事项)。

当前不支持在预览器中使用BuilderNode。

BuilderNode下的自定义组件支持使用[@Prop](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-prop)装饰器。不支持使用[@Link](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-link)装饰器来跨越BuilderNode同步外界的数据和状态。

如果BuilderNode的子节点是自定义组件，不支持该自定义组件使用[@Reusable](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)装饰器，详细内容参见[BuilderNode在子自定义组件中使用@Reusable装饰器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#buildernode在子自定义组件中使用reusable装饰器)。

从API version 12开始，自定义组件支持接收[LocalStorage](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage)实例。可以通过[传递LocalStorage实例](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage#自定义组件接收localstorage实例)来使用LocalStorage相关的装饰器[@LocalStorageProp](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage#localstorageprop)、[@LocalStorageLink](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage#localstoragelink)。

从API version 20开始，通过配置[BuildOptions](js-apis-arkui-buildernode.md#buildoptions12)，内部自定义组件的[@Consume](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-provide-and-consume)支持接收所在页面的[@Provide](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-provide-and-consume)数据。

其余装饰器行为未定义，不建议使用。

仅支持在自定义组件中使用[Repeat](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { BuilderNode, RenderOptions, NodeRenderType }
from "@kit.ArkUI";
```

## NodeRenderType

支持设备PhonePC/2in1TabletTVWearable

节点渲染类型枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| RENDER_TYPE_DISPLAY | 0 | 表示该节点将被显示到屏幕上。 |
| RENDER_TYPE_TEXTURE | 1 | 表示该节点将被导出为纹理。 |

说明

RENDER_TYPE_TEXTURE类型目前仅在[BuilderNode](js-apis-arkui-buildernode.md#buildernode-1)持有组件树的根节点为自定义组件时以及[XComponentNode](js-apis-arkui-xcomponentnode.md)中设置生效。

在[BuilderNode](js-apis-arkui-buildernode.md#buildernode-1)的情况下，目前在作为根节点的自定义组件中支持纹理导出的有以下组件：[Badge](ts-container-badge.md)、[Blank](ts-basic-components-blank.md)、[Button](ts-basic-components-button.md)、[CanvasGradient](ts-components-canvas-canvasgradient.md)、[CanvasPattern](ts-components-canvas-canvaspattern.md)、[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)、[Canvas](ts-components-canvas-canvas.md)、[CheckboxGroup](ts-basic-components-checkboxgroup.md)、[Checkbox](ts-basic-components-checkbox.md)、[Circle](ts-drawing-components-circle.md)、[ColumnSplit](ts-container-columnsplit.md)、[Column](ts-container-column.md)、[ContainerSpan](ts-basic-components-containerspan.md)、[Counter](ts-container-counter.md)、[DataPanel](ts-basic-components-datapanel.md)、[Divider](ts-basic-components-divider.md)、[Ellipse](ts-drawing-components-ellipse.md)、[Flex](ts-container-flex.md)、[Gauge](ts-basic-components-gauge.md)、[Hyperlink](ts-container-hyperlink.md)、[ImageBitmap](ts-components-canvas-imagebitmap.md)、[ImageData](ts-components-canvas-imagedata.md)、[Image](ts-basic-components-image.md)、[Line](ts-drawing-components-line.md)、[LoadingProgress](ts-basic-components-loadingprogress.md)、[Marquee](ts-basic-components-marquee.md)、[Matrix2D](ts-components-canvas-matrix2d.md)、[OffscreenCanvasRenderingContext2D](ts-offscreencanvasrenderingcontext2d.md)、[OffscreenCanvas](ts-components-offscreencanvas.md)、[Path2D](ts-components-canvas-path2d.md)、[Path](ts-drawing-components-path.md)、[PatternLock](ts-basic-components-patternlock.md)、[Polygon](ts-drawing-components-polygon.md)、[Polyline](ts-drawing-components-polyline.md)、[Progress](ts-basic-components-progress.md)、[QRCode](ts-basic-components-qrcode.md)、[Radio](ts-basic-components-radio.md)、[Rating](ts-basic-components-rating.md)、[Rect](ts-drawing-components-rect.md)、[RelativeContainer](ts-container-relativecontainer.md)、[RowSplit](ts-container-rowsplit.md)、[Row](ts-container-row.md)、[Shape](ts-drawing-components-shape.md)、[Slider](ts-basic-components-slider.md)、[Span](ts-basic-components-span.md)、[Stack](ts-container-stack.md)、[TextArea](ts-basic-components-textarea.md)、[TextClock](ts-basic-components-textclock.md)、[TextInput](ts-basic-components-textinput.md)、[TextTimer](ts-basic-components-texttimer.md)、[Text](ts-basic-components-text.md)、[Toggle](ts-basic-components-toggle.md)、[Video](ts-media-components-video.md)（不含全屏播放能力）、[Web](arkts-basic-components-web.md)、[XComponent](ts-basic-components-xcomponent.md)。

从API version 12开始，新增以下组件支持纹理导出：[DatePicker](ts-basic-components-datepicker.md)、[ForEach](ts-rendering-control-foreach.md)、[Grid](ts-container-grid.md)、[IfElse](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[LazyForEach](ts-rendering-control-lazyforeach.md)、[List](ts-container-list.md)、[Scroll](ts-container-scroll.md)、[Swiper](ts-container-swiper.md)、[TimePicker](ts-basic-components-timepicker.md)、[@Component](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-create-custom-components#component)修饰的自定义组件、[NodeContainer](ts-basic-components-nodecontainer.md)以及[NodeContainer](ts-basic-components-nodecontainer.md)下挂载的[FrameNode](js-apis-arkui-framenode.md)和[RenderNode](js-apis-arkui-rendernode.md)。

使用方式可参考[同层渲染绘制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-same-layer)。

## RenderOptions

支持设备PhonePC/2in1TabletTVWearable

创建BuilderNode时的可选参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| selfIdealSize | [Size](js-apis-arkui-graphics.md#size) | 否 | 是 | 节点的理想大小。  默认值：{ width: 0, height: 0 } |
| type | [NodeRenderType](js-apis-arkui-buildernode.md#noderendertype) | 否 | 是 | 节点的渲染类型。  默认值：NodeRenderType.RENDER_TYPE_DISPLAY |
| surfaceId | string | 否 | 是 | 纹理接收方的surfaceId。纹理接收方一般为[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)。  surfaceId仅当type为NodeRenderType.RENDER_TYPE_TEXTURE时生效。  默认值："" |

## BuildOptions12+

支持设备PhonePC/2in1TabletTVWearable

build的可选参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| nestingBuilderSupported | boolean | 否 | 是 | 是否支持Builder嵌套Builder进行使用。其中，true表示支持，false表示不支持。默认值：false  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localStorage20+ | [LocalStorage](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage) | 否 | 是 | 给当前BuilderNode设置LocalStorage，挂载在此BuilderNode下的自定义组件共享该LocalStorage。如果自定义组件构造函数同时也传入LocalStorage，优先使用构造函数中传入的LocalStorage。默认值：null  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| enableProvideConsumeCrossing20+ | boolean | 否 | 是 | 定义BuilderNode内自定义组件的@Consume是否与BuilderNode外部的@Provide状态互通。true表示支持，false表示不支持。默认值：false  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## InputEventType20+

支持设备PhonePC/2in1TabletTVWearable

type InputEventType = TouchEvent | MouseEvent | AxisEvent

[postInputEvent](js-apis-arkui-buildernode.md#postinputevent20)的参数，定义要发送的输入事件类型。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [TouchEvent](ts-universal-events-touch.md#touchevent对象说明) | 触摸事件。 |
| [MouseEvent](ts-universal-mouse-key.md#mouseevent对象说明) | 鼠标事件。 |
| [AxisEvent](ts-universal-events-axis.md#axisevent) | 轴事件。 |

## BuilderNode

支持设备PhonePC/2in1TabletTVWearable

class BuilderNode<Args extends Object[]>

BuilderNode支持通过无状态的UI方法[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)生成组件树，并持有组件树的根节点。不支持定义为状态变量。BuilderNode中持有的FrameNode仅用于将该BuilderNode作为子节点挂载到其他FrameNode上。对BuilderNode持有的FrameNode进行属性设置与子节点操作可能会产生未定义行为，因此不建议通过BuilderNode的[getFrameNode](js-apis-arkui-buildernode.md#getframenode)方法和[FrameNode](js-apis-arkui-framenode.md)的[getRenderNode](js-apis-arkui-framenode.md#getrendernode)方法获取RenderNode，并通过[RenderNode](js-apis-arkui-rendernode.md)的接口对其进行属性设置与子节点操作。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(uiContext: UIContext, options?: RenderOptions)

当将BuilderNode生成的内容嵌入到其它RenderNode中显示时，需要显式指定RenderOptions中的selfIdealSize，否则Builder内的节点默认父组件布局约束为[0, 0]。该场景下，若不设置selfIdealSize则认为BuilderNode中子树的根节点大小为[0, 0]。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 是 | UI上下文，获取方式可参考[UIContext获取方法](js-apis-arkui-node.md#uicontext获取方法)。 |
| options | [RenderOptions](js-apis-arkui-buildernode.md#renderoptions) | 否 | BuilderNode的构造可选参数。  默认值：undefined |

说明

uiContext的入参需要为一个有效的值，即UI上下文正确，如果传入非法值或者未设置，会导致创建失败。

### build

支持设备PhonePC/2in1TabletTVWearable

build(builder: WrappedBuilder<Args>, arg?: Object): void

依照传入的对象创建组件树，并持有组件树的根节点。无状态的UI方法[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)最多拥有一个根节点。

支持自定义组件。

说明

@Builder嵌套使用的时候需要保证内外的@Builder方法的入参对象一致。

最外层的@Builder只支持一个入参。

build的参数是值传递，需要使用[update](js-apis-arkui-buildernode.md#update)接口进行更新。

需要操作BuilderNode中的对象时，需要保证其引用不被回收。当BuilderNode对象被虚拟机回收之后，它的[FrameNode](js-apis-arkui-framenode.md)、[RenderNode](js-apis-arkui-rendernode.md)对象也会与后端节点解引用。即从BuilderNode中获取的FrameNode对象不对应任何一个节点。

BuilderNode对象会持有实体节点的引用。如果不需要使用BuilderNode前端对象管理后端节点，可以调用[dispose](js-apis-arkui-buildernode.md#dispose12)接口，实现前后端对象的解绑。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [WrappedBuilder<Args>](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder) | 是 | 创建对应节点树的时候所需的无状态UI方法[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)。 |
| arg | Object | 否 | builder的入参。当前仅支持一个入参，且入参对象类型与@Builder定义的入参类型保持一致。  默认值：undefined |

### build12+

支持设备PhonePC/2in1TabletTVWearable

build(builder: WrappedBuilder<Args>, arg: Object, options: [BuildOptions](js-apis-arkui-buildernode.md#buildoptions12)): void

依照传入的对象创建组件树，并持有组件树的根节点。无状态的UI方法[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)最多拥有一个根节点。

支持自定义组件。

说明

@Builder进行创建和更新的规格参考[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)。

最外层的@Builder只支持一个入参。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [WrappedBuilder<Args>](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder) | 是 | 创建对应节点树的时候所需的无状态UI方法[@Builder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-builder)。 |
| arg | Object | 是 | builder的入参。当前仅支持一个入参，且入参对象类型与@Builder定义的入参类型保持一致。 |
| options | [BuildOptions](js-apis-arkui-buildernode.md#buildoptions12) | 是 | build的配置参数，判断是否支持@Builder中嵌套@Builder的行为。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BuilderNode, NodeContent } from "@kit.ArkUI";

3. // 定义传递参数的接口
4. interface ParamsInterface {
5. text: string;
6. func: Function;
7. }

9. @Builder
10. function buildTextWithFunc(fun: Function) {
11. Text(fun())
12. .fontSize(50)
13. .fontWeight(FontWeight.Bold)
14. .margin({ bottom: 36 })
15. }

17. @Builder
18. function buildText(params: ParamsInterface) {
19. Column() {
20. Text(params.text)
21. .fontSize(50)
22. .fontWeight(FontWeight.Bold)
23. .margin({ bottom: 36 })
24. buildTextWithFunc(params.func)
25. }
26. }

29. @Entry
30. @Component
31. struct Index {
32. @State message: string = "HELLO";
33. private content: NodeContent = new NodeContent();

35. build() {
36. Row() {
37. Column() {
38. Button('addBuilderNode')
39. .onClick(() => {
40. let buildNode = new BuilderNode<[ParamsInterface]>(this.getUIContext());
41. // 创建节点树
42. buildNode.build(wrapBuilder<[ParamsInterface]>(buildText), {
43. text: this.message, func: () => {
44. return "FUNCTION";
45. }
46. }, { nestingBuilderSupported: true });
47. this.content.addFrameNode(buildNode.getFrameNode());
48. buildNode.dispose();
49. })
50. ContentSlot(this.content)
51. }
52. .id("column")
53. .width('100%')
54. .height('100%')
55. }
56. .height('100%')
57. }
58. }
```

### getFrameNode

支持设备PhonePC/2in1TabletTVWearable

getFrameNode(): FrameNode | null

获取BuilderNode中的[FrameNode](js-apis-arkui-framenode.md)。在BuilderNode执行build操作之后，才会生成FrameNode。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [FrameNode](js-apis-arkui-framenode.md) | null | 一个FrameNode对象。若该BuilderNode不包含FrameNode，则返回空对象null。 |

**示例1：**

BuilderNode作为[NodeContainer](ts-basic-components-nodecontainer.md)的根节点返回。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext } from "@kit.ArkUI";

3. // 定义传递参数的类
4. class Params {
5. text: string = "";
6. constructor(text: string) {
7. this.text = text;
8. }
9. }

11. @Builder
12. function buildText(params: Params) {
13. Column() {
14. Text(params.text)
15. .fontSize(50)
16. .fontWeight(FontWeight.Bold)
17. .margin({bottom: 36})
18. }
19. }

21. // 继承NodeController实现自定义textNode控制器
22. class TextNodeController extends NodeController {
23. private textNode: BuilderNode<[Params]> | null = null;
24. private message: string = "DEFAULT";

26. constructor(message: string) {
27. super();
28. this.message = message;
29. }

31. makeNode(context: UIContext): FrameNode | null {
32. this.textNode = new BuilderNode(context);
33. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
34. // 返回当前BuiderNode包含的FrameNode
35. return this.textNode.getFrameNode();
36. }
37. }

39. @Entry
40. @Component
41. struct Index {
42. @State message: string = "hello";

44. build() {
45. Row() {
46. Column() {
47. NodeContainer(new TextNodeController(this.message))
48. .width('100%')
49. .height(100)
50. .backgroundColor('#FFF0F0F0')
51. }
52. .width('100%')
53. .height('100%')
54. }
55. .height('100%')
56. }
57. }
```

**示例2：**

BuilderNode的[FrameNode](js-apis-arkui-framenode.md)挂到其它FrameNode下。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext } from "@kit.ArkUI";

3. // 定义传递参数的类
4. class Params {
5. text: string = "";

7. constructor(text: string) {
8. this.text = text;
9. }
10. }

12. @Builder
13. function buildText(params: Params) {
14. Column() {
15. Text(params.text)
16. .fontSize(50)
17. .fontWeight(FontWeight.Bold)
18. .margin({ bottom: 36 })
19. }
20. }

22. // 继承NodeController实现自定义textNode控制器
23. class TextNodeController extends NodeController {
24. private rootNode: FrameNode | null = null;
25. private textNode: BuilderNode<[Params]> | null = null;
26. private message: string = "DEFAULT";

28. constructor(message: string) {
29. super();
30. this.message = message;
31. }

33. makeNode(context: UIContext): FrameNode | null {
34. this.rootNode = new FrameNode(context);
35. this.textNode = new BuilderNode(context, { selfIdealSize: { width: 150, height: 150 } });
36. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
37. if (this.rootNode !== null) {
38. // 将BuilderNode的FrameNode挂至其他FrameNode
39. this.rootNode.appendChild(this.textNode?.getFrameNode());
40. }

42. return this.rootNode;
43. }
44. }

46. @Entry
47. @Component
48. struct Index {
49. @State message: string = "hello";

51. build() {
52. Row() {
53. Column() {
54. NodeContainer(new TextNodeController(this.message))
55. .width('100%')
56. .height(100)
57. .backgroundColor('#FFF0F0F0')
58. }
59. .width('100%')
60. .height('100%')
61. }
62. .height('100%')
63. }
64. }
```

**示例3：**

BuilderNode的[RenderNode](js-apis-arkui-rendernode.md)挂到其它RenderNode下。由于RenderNode不传递布局约束，不推荐通过该方式挂载节点。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext, RenderNode } from "@kit.ArkUI";
2. // 自定义传递参数的类
3. class Params {
4. text: string = "";

6. constructor(text: string) {
7. this.text = text;
8. }
9. }

11. @Builder
12. function buildText(params: Params) {
13. Column() {
14. Text(params.text)
15. .fontSize(50)
16. .fontWeight(FontWeight.Bold)
17. .margin({ bottom: 36 })
18. }
19. }

21. // 继承NodeController实现自定义textNode控制器
22. class TextNodeController extends NodeController {
23. private rootNode: FrameNode | null = null;
24. private textNode: BuilderNode<[Params]> | null = null;
25. private message: string = "DEFAULT";

27. constructor(message: string) {
28. super();
29. this.message = message;
30. }

32. makeNode(context: UIContext): FrameNode | null {
33. this.rootNode = new FrameNode(context);
34. let renderNode = new RenderNode();
35. renderNode.clipToFrame = false;
36. this.textNode = new BuilderNode(context, { selfIdealSize: { width: 150, height: 150 } });
37. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
38. const textRenderNode = this.textNode?.getFrameNode()?.getRenderNode();

40. const rootRenderNode = this.rootNode.getRenderNode();
41. if (rootRenderNode !== null) {
42. rootRenderNode.appendChild(renderNode);
43. // 将BuiderNode的RenderNode挂至其他RenderNode
44. renderNode.appendChild(textRenderNode);
45. }

47. return this.rootNode;
48. }
49. }

51. @Entry
52. @Component
53. struct Index {
54. @State message: string = "hello";

56. build() {
57. Row() {
58. Column() {
59. NodeContainer(new TextNodeController(this.message))
60. .width('100%')
61. .height(100)
62. .backgroundColor('#FFF0F0F0')
63. }
64. .width('100%')
65. .height('100%')
66. }
67. .height('100%')
68. }
69. }
```

### update

支持设备PhonePC/2in1TabletTVWearable

update(arg: Object): void

根据提供的参数更新BuilderNode，该参数与[build](js-apis-arkui-buildernode.md#build)方法调用时传入的参数类型相同。对自定义组件进行update的时候需要在自定义组件中将使用的变量定义为[@Prop](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-prop)类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| arg | Object | 是 | 用于更新BuilderNode的参数，和[build](js-apis-arkui-buildernode.md#build)调用时传入的参数类型一致。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext } from "@kit.ArkUI";

3. // 自定义传递参数的类
4. class Params {
5. text: string = "";
6. constructor(text: string) {
7. this.text = text;
8. }
9. }

11. // 自定义组件
12. @Component
13. struct TextBuilder {
14. @Prop message: string = "TextBuilder";

16. build() {
17. Row() {
18. Column() {
19. Text(this.message)
20. .fontSize(50)
21. .fontWeight(FontWeight.Bold)
22. .margin({bottom: 36})
23. .backgroundColor(Color.Gray)
24. }
25. }
26. }
27. }

29. @Builder
30. function buildText(params: Params) {
31. Column() {
32. Text(params.text)
33. .fontSize(50)
34. .fontWeight(FontWeight.Bold)
35. .margin({ bottom: 36 })
36. TextBuilder({message: params.text}) // 自定义组件
37. }
38. }

40. // 继承NodeController实现自定义textNode控制器
41. class TextNodeController extends NodeController {
42. private rootNode: FrameNode | null = null;
43. private textNode: BuilderNode<[Params]> | null = null;
44. private message: string = "";

46. constructor(message: string) {
47. super();
48. this.message = message;
49. }

51. makeNode(context: UIContext): FrameNode | null {
52. this.textNode = new BuilderNode(context);
53. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
54. return this.textNode.getFrameNode();
55. }

57. // 根据传入参数更新BuiderNode
58. update(message: string) {
59. if (this.textNode !== null) {
60. this.textNode.update(new Params(message));
61. }
62. }
63. }

65. @Entry
66. @Component
67. struct Index {
68. @State message: string = "hello";
69. private textNodeController: TextNodeController = new TextNodeController(this.message);
70. private count = 0;

72. build() {
73. Row() {
74. Column() {
75. NodeContainer(this.textNodeController)
76. .width('100%')
77. .height(200)
78. .backgroundColor('#FFF0F0F0')
79. Button('Update')
80. .onClick(() => {
81. this.count += 1;
82. const message = "Update " + this.count.toString();
83. this.textNodeController.update(message);
84. })
85. }
86. .width('100%')
87. .height('100%')
88. }
89. .height('100%')
90. }
91. }
```

### postTouchEvent

支持设备PhonePC/2in1TabletTVWearable

postTouchEvent(event: TouchEvent): boolean

将原始事件派发到某个BuilderNode创建出的FrameNode上。

postTouchEvent是从组件树的中间节点往下分发，需要变换到父组件坐标系才能分发成功，参考下图。

OffsetA为buildNode相对于父组件的偏移量，可以通过FrameNode中的[getPositionToParent](js-apis-arkui-framenode.md#getpositiontoparent12)获取。OffsetB为point点相对于buildNode的偏移量，可以通过[TouchEvent](ts-universal-events-touch.md#touchevent对象说明) 获取。OffsetC为OffsetA与OffsetB的和，是传给postTouchEvent的最终结果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163800.94724303780626410317948571827988:50001231000000:2800:F07231A20BB4D15B0661B21BA452958022F23B80E61481AFE5AF2A3F7970CF25.png)

说明

传入的坐标值需要转换为px，如果builderNode有仿射变换，则需要再叠加仿射变换。

在[webview](arkts-apis-webview.md)中，内部已经处理过坐标系变换，可以将TouchEvent事件直接下发。

同一时间戳，postTouchEvent只能调用一次。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [TouchEvent](ts-universal-events-touch.md#touchevent对象说明) | 是 | 触摸事件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 派发事件是否成功。true为已命中响应事件的组件，false为未命中任何可响应事件的组件。  **说明：**  如果未按照预期命中组件，需要确认以下几点：  1.坐标系是否转换正确。  2.组件是否可交互状态。  3.是否绑定事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext } from '@kit.ArkUI';

3. // 自定义传递参数的类
4. class Params {
5. text: string = "this is a text";
6. }

8. @Builder
9. function ButtonBuilder(params: Params) {
10. Column() {
11. Button(`button ` + params.text)
12. .borderWidth(2)
13. .backgroundColor(Color.Orange)
14. .width("100%")
15. .height("100%")
16. .gesture(
17. TapGesture()
18. .onAction((event: GestureEvent) => {
19. console.info("TapGesture");
20. })
21. )
22. }
23. .width(500)
24. .height(300)
25. .backgroundColor(Color.Gray)
26. }

28. // 继承NodeController实现自定义UI控制器
29. class MyNodeController extends NodeController {
30. private rootNode: BuilderNode<[Params]> | null = null;
31. private wrapBuilder: WrappedBuilder<[Params]> = wrapBuilder(ButtonBuilder);

33. makeNode(uiContext: UIContext): FrameNode | null {
34. this.rootNode = new BuilderNode(uiContext);
35. this.rootNode.build(this.wrapBuilder, { text: "this is a string" });
36. return this.rootNode.getFrameNode();
37. }

39. // 坐标转换示例
40. postTouchEvent(event: TouchEvent, uiContext: UIContext): boolean {
41. if (this.rootNode == null) {
42. return false;
43. }
44. let node: FrameNode | null = this.rootNode.getFrameNode();
45. let offsetX: number | null | undefined = node?.getPositionToParent().x;
46. let offsetY: number | null | undefined = node?.getPositionToParent().y;

48. let changedTouchLen = event.changedTouches.length;
49. for (let i = 0; i < changedTouchLen; i++) {
50. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
51. event.changedTouches[i].x = uiContext.vp2px(offsetX + event.changedTouches[i].x);
52. event.changedTouches[i].y = uiContext.vp2px(offsetY + event.changedTouches[i].y);
53. }
54. }
55. // 将事件派发至BuiderNode创建的FrameNode上，result记录派发是否成功
56. let result = this.rootNode.postTouchEvent(event);
57. console.info("result " + result);
58. return result;
59. }
60. }

62. @Entry
63. @Component
64. struct MyComponent {
65. private nodeController: MyNodeController = new MyNodeController();

67. build() {
68. Column() {
69. NodeContainer(this.nodeController)
70. .height(300)
71. .width(500)

73. Column()
74. .width(500)
75. .height(300)
76. .backgroundColor(Color.Pink)
77. .onTouch((event) => {
78. if (event != undefined) {
79. this.nodeController.postTouchEvent(event, this.getUIContext());
80. }
81. })
82. }
83. }
84. }
```

### dispose12+

支持设备PhonePC/2in1TabletTVWearable

dispose(): void

立即释放当前BuilderNode对象对[实体节点](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-node#基本概念)的引用关系。关于BuilderNode的解绑场景请参见[节点解绑](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#解除实体节点引用关系)。

说明

当BuilderNode对象调用dispose之后，会与后端实体节点解除引用关系。若前端对象BuilderNode无法释放，容易导致内存泄漏。建议在不再需要对该BuilderNode对象进行操作时，开发者主动调用dispose释放后端节点，以减少引用关系的复杂性，降低内存泄漏的风险。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

收起

自动换行

深色代码主题

复制

```typescript
1. import { FrameNode, NodeController, BuilderNode } from '@kit.ArkUI';

3. // 自定义组件
4. @Component
5. struct TestComponent {
6. build() {
7. Column() {
8. Text('This is a BuilderNode.')
9. .fontSize(16)
10. .fontWeight(FontWeight.Bold)
11. }
12. .width('100%')
13. .backgroundColor(Color.Gray)
14. }

16. aboutToAppear() {
17. console.info('aboutToAppear');
18. }

20. aboutToDisappear() {
21. console.info('aboutToDisappear');
22. }
23. }

25. @Builder
26. function buildComponent() {
27. TestComponent()
28. }

30. // 继承NodeController实现自定义UI控制器
31. class MyNodeController extends NodeController {
32. private rootNode: FrameNode | null = null;
33. private builderNode: BuilderNode<[]> | null = null;

35. makeNode(uiContext: UIContext): FrameNode | null {
36. this.rootNode = new FrameNode(uiContext);
37. this.builderNode = new BuilderNode(uiContext, { selfIdealSize: { width: 200, height: 100 } });
38. this.builderNode.build(new WrappedBuilder(buildComponent));

40. const rootRenderNode = this.rootNode!.getRenderNode();
41. if (rootRenderNode !== null) {
42. rootRenderNode.size = { width: 200, height: 200 };
43. rootRenderNode.backgroundColor = 0xff00ff00;
44. rootRenderNode.appendChild(this.builderNode!.getFrameNode()!.getRenderNode());
45. }

47. return this.rootNode;
48. }

50. // 解除当前builderNode与后端实体的引用关系
51. dispose() {
52. if (this.builderNode !== null) {
53. this.builderNode.dispose();
54. }
55. }

57. removeBuilderNode() {
58. const rootRenderNode = this.rootNode!.getRenderNode();
59. if (rootRenderNode !== null && this.builderNode !== null && this.builderNode.getFrameNode() !== null) {
60. rootRenderNode.removeChild(this.builderNode!.getFrameNode()!.getRenderNode());
61. }
62. }
63. }

65. @Entry
66. @Component
67. struct Index {
68. private myNodeController: MyNodeController = new MyNodeController();

70. build() {
71. Column({ space: 4 }) {
72. NodeContainer(this.myNodeController)
73. Button('BuilderNode dispose')
74. .onClick(() => {
75. this.myNodeController.removeBuilderNode();
76. this.myNodeController.dispose();
77. })
78. .width('100%')
79. }
80. }
81. }
```

### reuse12+

支持设备PhonePC/2in1TabletTVWearable

reuse(param?: Object): void

触发BuilderNode中的自定义组件的复用。组件复用请参见[@Reusable装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)。关于BuilderNode的解绑场景请参见[节点解绑](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#解除实体节点引用关系)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | Object | 否 | 用于复用BuilderNode的参数，和[build](js-apis-arkui-buildernode.md#build)调用时传入的参数类型一致。 |

### recycle12+

支持设备PhonePC/2in1TabletTVWearable

recycle(): void

- 触发BuilderNode中自定义组件的回收。自定义组件的回收是组件复用机制中的环节，具体信息请参见[@Reusable装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)。
- BuilderNode通过reuse和recycle完成其内外自定义组件之间的复用事件传递，具体使用场景请参见[BuilderNode调用reuse和recycle接口实现节点复用能力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#buildernode调用reuse和recycle接口实现节点复用能力)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

收起

自动换行

深色代码主题

复制

```typescript
1. import { FrameNode, NodeController, BuilderNode, UIContext } from "@kit.ArkUI";

3. const TEST_TAG: string = "Reuse+Recycle";

5. // 自定义管理数据的类
6. class MyDataSource {
7. private dataArray: string[] = [];
8. private listener: DataChangeListener | null = null;

10. public totalCount(): number {
11. return this.dataArray.length;
12. }

14. public getData(index: number) {
15. return this.dataArray[index];
16. }

18. public pushData(data: string) {
19. this.dataArray.push(data);
20. }

22. public reloadListener(): void {
23. this.listener?.onDataReloaded();
24. }

26. public registerDataChangeListener(listener: DataChangeListener): void {
27. this.listener = listener;
28. }

30. public unregisterDataChangeListener(): void {
31. this.listener = null;
32. }
33. }

35. // 自定义传递参数的类
36. class Params {
37. item: string = '';

39. constructor(item: string) {
40. this.item = item;
41. }
42. }

44. @Builder
45. function buildNode(param: Params = new Params("hello")) {
46. Row() {
47. Text(`C${param.item} -- `)
48. ReusableChildComponent2({ item: param.item }) //该自定义组件在BuilderNode中无法被正确复用
49. }
50. }

52. // 继承NodeController实现自定义UI控制器
53. class MyNodeController extends NodeController {
54. public builderNode: BuilderNode<[Params]> | null = null;
55. public item: string = "";

57. makeNode(uiContext: UIContext): FrameNode | null {
58. if (this.builderNode == null) {
59. this.builderNode = new BuilderNode(uiContext, { selfIdealSize: { width: 300, height: 200 } });
60. this.builderNode.build(wrapBuilder<[Params]>(buildNode), new Params(this.item));
61. }
62. return this.builderNode.getFrameNode();
63. }
64. }

66. // 被回收复用的自定义组件，其状态变量会更新，而子自定义组件ReusableChildComponent3中的状态变量也会更新，但BuilderNode会阻断这一传递过程
67. @Reusable
68. @Component
69. struct ReusableChildComponent {
70. @Prop item: string = '';
71. @Prop switch: string = '';
72. private controller: MyNodeController = new MyNodeController();

74. aboutToAppear() {
75. this.controller.item = this.item;
76. }

78. aboutToRecycle(): void {
79. console.info(`${TEST_TAG} ReusableChildComponent aboutToRecycle ${this.item}`);

81. // 当开关为open，通过BuilderNode的reuse接口和recycle接口传递给其下的自定义组件，例如ReusableChildComponent2，完成复用
82. if (this.switch === 'open') {
83. this.controller?.builderNode?.recycle();
84. }
85. }

87. aboutToReuse(params: object): void {
88. console.info(`${TEST_TAG} ReusableChildComponent aboutToReuse ${JSON.stringify(params)}`);

90. // 当开关为open，通过BuilderNode的reuse接口和recycle接口传递给其下的自定义组件，例如ReusableChildComponent2，完成复用
91. if (this.switch === 'open') {
92. this.controller?.builderNode?.reuse(params);
93. }
94. }

96. build() {
97. Row() {
98. Text(`A${this.item}--`)
99. ReusableChildComponent3({ item: this.item })
100. NodeContainer(this.controller);
101. }
102. }
103. }

105. // 自定义组件
106. @Component
107. struct ReusableChildComponent2 {
108. @Prop item: string = "false";

110. aboutToReuse(params: Record<string, object>) {
111. console.info(`${TEST_TAG} ReusableChildComponent2 aboutToReuse ${JSON.stringify(params)}`);
112. }

114. aboutToRecycle(): void {
115. console.info(`${TEST_TAG} ReusableChildComponent2 aboutToRecycle ${this.item}`);
116. }

118. build() {
119. Row() {
120. Text(`D${this.item}`)
121. .fontSize(20)
122. .backgroundColor(Color.Yellow)
123. .margin({ left: 10 })
124. }.margin({ left: 10, right: 10 })
125. }
126. }

128. @Component
129. struct ReusableChildComponent3 {
130. @Prop item: string = "false";

132. aboutToReuse(params: Record<string, object>) {
133. console.info(`${TEST_TAG} ReusableChildComponent3 aboutToReuse ${JSON.stringify(params)}`);
134. }

136. aboutToRecycle(): void {
137. console.info(`${TEST_TAG} ReusableChildComponent3 aboutToRecycle ${this.item}`);
138. }

140. build() {
141. Row() {
142. Text(`B${this.item}`)
143. .fontSize(20)
144. .backgroundColor(Color.Yellow)
145. .margin({ left: 10 })
146. }.margin({ left: 10, right: 10 })
147. }
148. }

151. @Entry
152. @Component
153. struct Index {
154. @State data: MyDataSource = new MyDataSource();

156. aboutToAppear() {
157. for (let i = 0; i < 100; i++) {
158. this.data.pushData(i.toString());
159. }
160. }

162. build() {
163. Column() {
164. List({ space: 3 }) {
165. LazyForEach(this.data, (item: string) => {
166. ListItem() {
167. ReusableChildComponent({
168. item: item,
169. switch: 'open' // 将open改为close可观察到，BuilderNode不通过reuse和recycle接口传递复用时，BuilderNode内部的自定义组件的行为表现
170. })
171. }
172. }, (item: string) => item)
173. }
174. .width('100%')
175. .height('100%')
176. }
177. }
178. }
```

### updateConfiguration12+

支持设备PhonePC/2in1TabletTVWearable

updateConfiguration(): void

传递[系统环境变化](js-apis-app-ability-configuration.md)事件，触发节点的全量更新。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

说明

updateConfiguration接口用于通知对象更新，更新所使用的系统环境由应用当前的系统环境变化决定。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext, FrameCallback } from "@kit.ArkUI";
2. import { AbilityConstant, Configuration, ConfigurationConstant, EnvironmentCallback } from '@kit.AbilityKit';

4. class Params {
5. text: string = "";

7. constructor(text: string) {
8. this.text = text;
9. }
10. }

12. // 自定义组件
13. @Component
14. struct TextBuilder {
15. // 作为自定义组件中需要更新的属性，数据类型为基础属性，定义为@Prop
16. @Prop message: string = "TextBuilder";

18. build() {
19. Row() {
20. Column() {
21. Text(this.message)
22. .fontSize(50)
23. .fontWeight(FontWeight.Bold)
24. .margin({ bottom: 36 })
25. }
26. }
27. }
28. }

30. @Builder
31. function buildText(params: Params) {
32. Column() {
33. Text(params.text)
34. .fontSize(50)
35. .fontWeight(FontWeight.Bold)
36. .margin({ bottom: 36 })
37. TextBuilder({ message: params.text }) // 自定义组件
38. }.backgroundColor($r('sys.color.ohos_id_color_background'))
39. }

41. // 继承NodeController实现自定义textNode控制器
42. class TextNodeController extends NodeController {
43. private textNode: BuilderNode<[Params]> | null = null;
44. private message: string = "";

46. constructor(message: string) {
47. super();
48. this.message = message;
49. }

51. makeNode(context: UIContext): FrameNode | null {
52. return this.textNode?.getFrameNode() ? this.textNode?.getFrameNode() : null;
53. }

55. createNode(context: UIContext) {
56. this.textNode = new BuilderNode(context);
57. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
58. builderNodeMap.push(this.textNode);
59. }

61. deleteNode() {
62. let node = builderNodeMap.pop();
63. node?.dispose();
64. }

66. update(message: string) {
67. if (this.textNode !== null) {
68. // 调用update进行更新
69. this.textNode.update(new Params(message));
70. }
71. }
72. }

74. // 记录创建的自定义节点对象
75. const builderNodeMap: Array<BuilderNode<[Params]>> = new Array();

77. class MyFrameCallback extends FrameCallback {
78. onFrame() {
79. updateColorMode();
80. }
81. }

83. function updateColorMode() {
84. builderNodeMap.forEach((value, index) => {
85. // 通知BuilderNode环境变量改变，触发深浅色切换
86. value.updateConfiguration();
87. })
88. }

90. @Entry
91. @Component
92. struct Index {
93. @State message: string = "hello";
94. private textNodeController: TextNodeController = new TextNodeController(this.message);
95. private count = 0;

97. aboutToAppear(): void {
98. let environmentCallback: EnvironmentCallback = {
99. onMemoryLevel: (level: AbilityConstant.MemoryLevel): void => {
100. console.info('onMemoryLevel');
101. },
102. onConfigurationUpdated: (config: Configuration): void => {
103. console.info('onConfigurationUpdated ' + JSON.stringify(config));
104. this.getUIContext()?.postFrameCallback(new MyFrameCallback());
105. }
106. };
107. // 注册监听回调
108. this.getUIContext().getHostContext()?.getApplicationContext().on('environment', environmentCallback);
109. // 设置应用深浅色跟随系统
110. this.getUIContext()
111. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_NOT_SET);
112. //创建自定义节点并添加至map
113. this.textNodeController.createNode(this.getUIContext());
114. }

116. aboutToDisappear(): void {
117. //移除map中的引用，并将自定义节点释放
118. this.textNodeController.deleteNode();
119. }

121. build() {
122. Row() {
123. Column() {
124. NodeContainer(this.textNodeController)
125. .width('100%')
126. .height(200)
127. .backgroundColor('#FFF0F0F0')
128. Button('Update')
129. .onClick(() => {
130. this.count += 1;
131. const message = "Update " + this.count.toString();
132. this.textNodeController.update(message);
133. })
134. Button('切换深色')
135. .onClick(() => {
136. this.getUIContext()
137. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_DARK);
138. })
139. Button('设置浅色')
140. .onClick(() => {
141. this.getUIContext()
142. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_LIGHT);
143. })
144. }
145. .width('100%')
146. .height('100%')
147. }
148. .height('100%')
149. }
150. }
```

### isDisposed20+

支持设备PhonePC/2in1TabletTVWearable

isDisposed(): boolean

查询当前BuilderNode对象是否已解除与后端实体节点的引用关系。前端节点均绑定有相应的后端实体节点，当节点调用dispose接口解除绑定后，再次调用接口可能会出现crash、返回默认值的情况。由于业务需求，可能存在节点在dispose后仍被调用接口的情况。为此，提供此接口以供开发者在操作节点前检查其有效性，避免潜在风险。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 后端实体节点是否解除引用。true为节点已与后端实体节点解除引用，false为节点未与后端实体节点解除引用。 |

**示例：**

该示例演示了BuilderNode释放节点前后分别使用[isDisposed](js-apis-arkui-buildernode.md#isdisposed20)接口验证节点的状态，释放节点前节点调用isDisposed接口返回true，释放节点后节点调用isDisposed接口返回false。

收起

自动换行

深色代码主题

复制

```typescript
1. import { FrameNode, NodeController, BuilderNode } from '@kit.ArkUI';

3. // 自定义组件
4. @Component
5. struct TestComponent {
6. build() {
7. Column() {
8. Text('This is a BuilderNode.')
9. .fontSize(25)
10. .fontWeight(FontWeight.Bold)
11. }
12. .width('100%')
13. .height(30)
14. .backgroundColor(Color.Gray)
15. }

17. aboutToAppear() {
18. console.info('aboutToAppear');
19. }

21. aboutToDisappear() {
22. console.info('aboutToDisappear');
23. }
24. }

26. @Builder
27. function buildComponent() {
28. TestComponent()
29. }

31. // 继承NodeController实现自定义UI控制器
32. class MyNodeController extends NodeController {
33. private rootNode: FrameNode | null = null;
34. private builderNode: BuilderNode<[]> | null = null;

36. makeNode(uiContext: UIContext): FrameNode | null {
37. this.rootNode = new FrameNode(uiContext);
38. this.builderNode = new BuilderNode(uiContext, { selfIdealSize: { width: 200, height: 100 } });
39. this.builderNode.build(new WrappedBuilder(buildComponent));

41. const rootRenderNode = this.rootNode!.getRenderNode();
42. if (rootRenderNode !== null) {
43. rootRenderNode.size = { width: 300, height: 300 };
44. rootRenderNode.backgroundColor = 0xffd5d5d5;
45. rootRenderNode.appendChild(this.builderNode!.getFrameNode()!.getRenderNode());
46. }

48. return this.rootNode;
49. }

51. // 释放当前builderNode
52. dispose() {
53. if (this.builderNode !== null) {
54. this.builderNode.dispose();
55. }
56. }

58. // 检验当前builderNode是否已被释放
59. isDisposed() : string{
60. if (this.builderNode !== null) {
61. if (this.builderNode.isDisposed()) {
62. return 'builderNode isDisposed is true';
63. }
64. else {
65. return 'builderNode isDisposed is false';
66. }
67. }
68. return 'builderNode is null';
69. }

71. removeBuilderNode() {
72. const rootRenderNode = this.rootNode!.getRenderNode();
73. if (rootRenderNode !== null && this.builderNode !== null && this.builderNode.getFrameNode() !== null) {
74. rootRenderNode.removeChild(this.builderNode!.getFrameNode()!.getRenderNode());
75. }
76. }
77. }

79. @Entry
80. @Component
81. struct Index {
82. @State text: string = ''
83. private myNodeController: MyNodeController = new MyNodeController();

85. build() {
86. Column({ space: 4 }) {
87. NodeContainer(this.myNodeController)
88. Button('BuilderNode dispose')
89. .onClick(() => {
90. this.myNodeController.removeBuilderNode();
91. this.myNodeController.dispose();
92. this.text = '';
93. })
94. .width(200)
95. .height(50)
96. Button('BuilderNode isDisposed')
97. .onClick(() => {
98. this.text = this.myNodeController.isDisposed();
99. })
100. .width(200)
101. .height(50)
102. Text(this.text)
103. .fontSize(25)
104. }
105. .width('100%')
106. .height('100%')
107. }
108. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163800.75265641550247844995464339497301:50001231000000:2800:025DD11BB4684C38FBB1A290E4B5AFD991C63E721EA6828B6E26F3B16289513F.gif)

### postInputEvent20+

支持设备PhonePC/2in1TabletTVWearable

postInputEvent(event: InputEventType): boolean

将事件分发到目标节点。

offsetA为builderNode相对于父组件的偏移，offsetB为命中位置相对于builderNode的偏移，offsetC为offsetA+offsetB，最终输入给postInputEvent中的window信息。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.62670182772530520427018228572879:50001231000000:2800:10F5FA4993A9829790605FAED49249407139A6033AA30641FB8A65FA5DE3C334.png)

说明

传入的坐标值需要转换为px，坐标转换示例可以参考下面示例代码。

鼠标左键点击事件将转换为触摸事件，转发时应注意不在外层同时绑定触摸事件与鼠标事件，否则可能导致坐标偏移。这是由于在事件转换过程中，SourceType不会发生变化，规格可查看[onTouch](ts-universal-events-touch.md#ontouch)。

注入事件为[轴事件](ts-universal-events-axis.md#axisevent)时，由于轴事件中缺少旋转轴信息，因此注入的事件无法触发[rotate旋转手势](ts-basic-gestures-rotationgesture.md)。

转发的事件会在被分发到的目标组件所在的子树里做touchtest，并触发对应手势，原始事件也会触发当前组件所在组件树中的手势。不保证两类手势的竞争结果。

如果是开发者构造的事件，必填字段必须赋值，比如触摸事件的touches字段，轴事件的scrollStep字段。要保证事件的完整，比如触摸事件的[TouchType](ts-appendix-enums.md#touchtype)中DOWN和UP字段都要有，防止出现未定义行为。

[webview](arkts-apis-webview.md)已经处理过坐标系变换，可以将事件直接下发。

postTouchEvent接口需要提供手势坐标相对于post事件对端内的局部坐标，postInputEvent接口需要提供手势坐标相对于post事件对端内的窗口坐标。

不建议同一个事件转发多次。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [InputEventType](js-apis-arkui-buildernode.md#inputeventtype20) | 是 | 用于透传的输入事件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 事件是否被成功派发。如果事件派发成功，则返回true；否则，返回false。 |

**示例：**

请参考[示例1（鼠标事件）](js-apis-arkui-buildernode.md#示例1鼠标事件)、[示例2（触摸事件）](js-apis-arkui-buildernode.md#示例2触摸事件)、[示例3（轴事件）](js-apis-arkui-buildernode.md#示例3轴事件)。

### inheritFreezeOptions20+

支持设备PhonePC/2in1TabletTVWearable

inheritFreezeOptions(enabled: boolean): void

查询当前BuilderNode对象是否设置为继承父组件中自定义组件的冻结策略。如果设置继承状态为false，则BuilderNode对象的冻结策略为false。在这种情况下，节点在不活跃状态下不会被冻结。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | BuilderNode对象是否设置为继承父组件中自定义组件的冻结策略。true为继承父组件中自定义组件的冻结策略，false为不继承父组件中自定义组件的冻结策略。 |

**示例：**

该示例演示了BuilderNode设置继承状态为True，继承父自定义组件的冻结策略，在不活跃的时候进行冻结，切换为活跃状态解冻，更新缓存的数据。

收起

自动换行

深色代码主题

复制

```typescript
1. import { BuilderNode, FrameNode, NodeController } from '@kit.ArkUI';

3. // 自定义传递参数的类
4. class Params {
5. count: number = 0;

7. constructor(count: number) {
8. this.count = count;
9. }
10. }

12. @Builder // builder组件
13. function buildText(params: Params) {

15. Column() {
16. TextBuilder({ message: params.count })
17. }
18. }

20. // 继承NodeController实现自定义textNode控制器
21. class TextNodeController extends NodeController {
22. private rootNode: FrameNode | null = null;
23. private textNode: BuilderNode<[Params]> | null = null;
24. private count: number = 0;

26. makeNode(context: UIContext): FrameNode | null {
27. this.rootNode = new FrameNode(context);
28. this.textNode = new BuilderNode(context, { selfIdealSize: { width: 150, height: 150 } });
29. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.count)); // 创建BuilderNode节点
30. this.textNode.inheritFreezeOptions(true); // 设置BuilderNode的冻结继承状态为True
31. if (this.rootNode !== null) {
32. this.rootNode.appendChild(this.textNode.getFrameNode()); // 将BuilderNode上树
33. }
34. return this.rootNode;
35. }

37. update(): void {
38. if (this.textNode !== null) {
39. this.count += 1;
40. this.textNode.update(new Params(this.count)); // 更新BuilderNode中的数据，可以触发Log
41. }

43. }
44. }

46. const textNodeController: TextNodeController = new TextNodeController();

48. @Entry
49. @Component
50. struct MyNavigationTestStack {
51. @Provide('pageInfo') pageInfo: NavPathStack = new NavPathStack();
52. @State message: number = 0;
53. @State logNumber: number = 0;

55. @Builder
56. PageMap(name: string) {
57. if (name === 'pageOne') {
58. pageOneStack({ message: this.message, logNumber: this.logNumber })
59. } else if (name === 'pageTwo') {
60. pageTwoStack({ message: this.message, logNumber: this.logNumber })
61. }
62. }

64. build() {
65. Column() {
66. Button('update builderNode') // 点击更新BuildrNode
67. .onClick(() => {
68. textNodeController.update();
69. })
70. Navigation(this.pageInfo) {
71. Column() {
72. Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
73. .width('80%')
74. .height(40)
75. .margin(20)
76. .onClick(() => {
77. this.pageInfo.pushPath({ name: 'pageOne' }); // 将name指定的NavDestination页面信息入栈
78. })
79. }
80. }.title('NavIndex')
81. .navDestination(this.PageMap)
82. .mode(NavigationMode.Stack)
83. }
84. }
85. }

87. @Component
88. struct pageOneStack { // 页面一
89. @Consume('pageInfo') pageInfo: NavPathStack;
90. @State index: number = 1;
91. @Link message: number;
92. @Link logNumber: number;

94. build() {
95. NavDestination() {
96. Column() {
97. NavigationContentMsgStack({ message: this.message, index: this.index, logNumber: this.logNumber })
98. Button('Next Page', { stateEffect: true, type: ButtonType.Capsule }) // 切换至页面二
99. .width('80%')
100. .height(40)
101. .margin(20)
102. .onClick(() => {
103. this.pageInfo.pushPathByName('pageTwo', null);
104. })
105. Button('Back Page', { stateEffect: true, type: ButtonType.Capsule }) // 返回主页面
106. .width('80%')
107. .height(40)
108. .margin(20)
109. .onClick(() => {
110. this.pageInfo.pop();
111. })
112. }.width('100%').height('100%')
113. }.title('pageOne')
114. .onBackPressed(() => {
115. this.pageInfo.pop();
116. return true;
117. })
118. }
119. }

121. @Component
122. struct pageTwoStack { // 页面二
123. @Consume('pageInfo') pageInfo: NavPathStack;
124. @State index: number = 2;
125. @Link message: number;
126. @Link logNumber: number;

128. build() {
129. NavDestination() {
130. Column() {
131. NavigationContentMsgStack({ message: this.message, index: this.index, logNumber: this.logNumber })
132. Text('BuilderNode处于冻结')
133. .fontWeight(FontWeight.Bold)
134. .margin({ top: 48, bottom: 48 })
135. Button('Back Page', { stateEffect: true, type: ButtonType.Capsule }) // 返回至页面一
136. .width('80%')
137. .height(40)
138. .margin(20)
139. .onClick(() => {
140. this.pageInfo.pop();
141. })
142. }.width('100%').height('100%')
143. }.title('pageTwo')
144. .onBackPressed(() => {
145. this.pageInfo.pop();
146. return true;
147. })
148. }
149. }

151. @Component({ freezeWhenInactive: true }) // 设置冻结策略为不活跃冻结
152. struct NavigationContentMsgStack {
153. @Link message: number;
154. @Link index: number;
155. @Link logNumber: number;

157. build() {
158. Column() {
159. if (this.index === 1) {
160. NodeContainer(textNodeController)
161. }
162. }
163. }
164. }

166. @Component({ freezeWhenInactive: true }) // 设置冻结策略为不活跃冻结
167. struct TextBuilder {
168. @Prop @Watch("info") message: number = 0;
169. @State count : number = 0;

171. info() {
172. this.count++;
173. console.info(`freeze-test TextBuilder message callback change time ${this.count}`); // 根据message内容变化来打印日志来判断是否冻结
174. console.info(`freeze-test TextBuilder message callback change massage ${this.message}`); // 根据message内容变化来打印日志来判断是否冻结
175. }

177. build() {
178. Row() {
179. Column() {
180. Text(`文本更新内容： ${this.message}`)
181. .fontWeight(FontWeight.Bold)
182. .margin({ top: 48, bottom: 48 })
183. Text(`文本更新次数： ${this.count}`)
184. .fontWeight(FontWeight.Bold)
185. .margin({ top: 48, bottom: 48 })
186. }
187. }
188. }
189. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.60396293265123167502993452028294:50001231000000:2800:9F17515C380E8A84A4C9C87AED676C7AAC658BD618415C39ED368975AC565867.gif)

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（鼠标事件）

该示例演示了在自定义组件中截获鼠标事件并进行坐标转换的完整流程。组件通过[onMouse](ts-universal-mouse-key.md#onmouse)回调读取本地x/y，再结合FrameNode.[getPositionToParent](js-apis-arkui-framenode.md#getpositiontoparent12)()得到的偏移量，调用vp2px将相对坐标转换为像素坐标，更新[MouseEvent](ts-universal-mouse-key.md#mouseevent对象说明)的windowX/windowY、displayX/displayY。最后通过rootNode.[postInputEvent](js-apis-arkui-buildernode.md#postinputevent20)(event)将转换后的鼠标事件分发给子节点进行处理。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, PromptAction, UIContext, InputEventType } from '@kit.ArkUI';

3. // 自定义参数传递的类
4. class Params {
5. text: string = "this is a text"
6. uiContext: UIContext | null = null
7. }

9. @Builder
10. function ButtonBuilder(params: Params) {
11. Column() {
12. Button(params.text)
13. .borderWidth(2)
14. .align(Alignment.Center)
15. .backgroundColor(Color.Orange)
16. .fontSize(20)
17. .width("45%")
18. .height("30%")
19. .offset({ x: 100, y: 100 })
20. .onMouse((event) => {
21. let promptAction: PromptAction = params.uiContext!.getPromptAction();
22. promptAction.showToast({
23. message: 'onMouse',
24. duration: 3000
25. });
26. console.info('onMouse')
27. })
28. .onTouch((event) => {
29. let promptAction: PromptAction = params.uiContext!.getPromptAction();
30. promptAction.showToast({
31. message: 'onTouch',
32. duration: 3000
33. });
34. console.info('onTouch')
35. })
36. }
37. .width(500)
38. .height(300)
39. .backgroundColor(Color.Gray)
40. }

42. // 继承NodeController实现自定义UI控制器
43. class MyNodeController extends NodeController {
44. private rootNode: BuilderNode<[Params]> | null = null;
45. private wrapBuilder: WrappedBuilder<[Params]> = wrapBuilder(ButtonBuilder);

47. makeNode(uiContext: UIContext): FrameNode | null {
48. this.rootNode = new BuilderNode(uiContext);
49. this.rootNode.build(this.wrapBuilder, { text: "This is a string", uiContext })
50. return this.rootNode.getFrameNode();
51. }

53. postMouseEvent(event: InputEventType, uiContext: UIContext): boolean {
54. if (this.rootNode == null) {
55. return false;
56. }
57. // 读取本地x、y与buildNode相对于父组件的偏移量，转换为像素坐标
58. let node: FrameNode | null = this.rootNode.getFrameNode();
59. let offsetX: number | null | undefined = node?.getPositionToParent().x;
60. let offsetY: number | null | undefined = node?.getPositionToParent().y;

62. let mouseEvent = event as MouseEvent;
63. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
64. mouseEvent.windowX = uiContext.vp2px(offsetX + mouseEvent.x)
65. mouseEvent.windowY = uiContext.vp2px(offsetY + mouseEvent.y)
66. mouseEvent.displayX = uiContext.vp2px(offsetX + mouseEvent.x)
67. mouseEvent.displayY = uiContext.vp2px(offsetY + mouseEvent.y)
68. mouseEvent.x = uiContext.vp2px(mouseEvent.x)
69. mouseEvent.y = uiContext.vp2px(mouseEvent.y)
70. }
71. // 将鼠标事件派发至BuiderNode创建的FrameNode上，result记录派发是否成功
72. let result = this.rootNode.postInputEvent(event);
73. return result;
74. }

76. postTouchEvent(event: InputEventType, uiContext: UIContext): boolean {
77. if (this.rootNode == null) {
78. return false;
79. }
80. // 读取本地x、y与buildNode相对于父组件的偏移量，转换为像素坐标
81. let node: FrameNode | null = this.rootNode.getFrameNode();
82. let offsetX: number | null | undefined = node?.getPositionToParent().x;
83. let offsetY: number | null | undefined = node?.getPositionToParent().y;

85. let touchEvent = event as TouchEvent;
86. let changedTouchLen = touchEvent.changedTouches.length;
87. for (let i = 0; i < changedTouchLen; i++) {
88. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
89. touchEvent.changedTouches[i].windowX = uiContext.vp2px(offsetX + touchEvent.changedTouches[i].x);
90. touchEvent.changedTouches[i].windowY = uiContext.vp2px(offsetY + touchEvent.changedTouches[i].y);
91. touchEvent.changedTouches[i].displayX = uiContext.vp2px(offsetX + touchEvent.changedTouches[i].x);
92. touchEvent.changedTouches[i].displayY = uiContext.vp2px(offsetY + touchEvent.changedTouches[i].y);
93. }
94. }
95. let touchesLen = touchEvent.touches.length;
96. for (let i = 0; i < touchesLen; i++) {
97. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
98. touchEvent.touches[i].windowX = uiContext.vp2px(offsetX + touchEvent.touches[i].x);
99. touchEvent.touches[i].windowY = uiContext.vp2px(offsetY + touchEvent.touches[i].y);
100. touchEvent.touches[i].displayX = uiContext.vp2px(offsetX + touchEvent.touches[i].x);
101. touchEvent.touches[i].displayY = uiContext.vp2px(offsetY + touchEvent.touches[i].y);
102. }
103. }
104. // 将触摸事件派发至BuiderNode创建的FrameNode上，result记录派发是否成功
105. let result = this.rootNode.postInputEvent(event);
106. return result;
107. }
108. }

110. @Entry
111. @Component
112. struct MyComponent {
113. private nodeController: MyNodeController = new MyNodeController();

115. build() {
116. Stack() {
117. NodeContainer(this.nodeController)
118. .height(300)
119. .width(500)
120. Column()
121. .width(500)
122. .height(300)
123. .backgroundColor(Color.Transparent)
124. .onMouse((event) => {
125. if (event != undefined) {
126. this.nodeController.postMouseEvent(event, this.getUIContext());
127. }
128. })
129. .onTouch((event) => {
130. if (event != undefined) {
131. this.nodeController.postTouchEvent(event, this.getUIContext());
132. }
133. })
134. }.offset({ top: 100 })
135. }
136. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.77919440562119518199408687246178:50001231000000:2800:6CF8077FD6EE5660D00F53338149A0E8AD7ABDE2C8327C8C5EE7DFE11888A95D.gif)

### 示例2（触摸事件）

该示例演示了在自定义组件中截获触摸事件并对触点坐标进行转换的完整流程。在[onTouch](ts-universal-events-touch.md#ontouch)回调中，遍历[TouchEvent](ts-universal-events-touch.md#touchevent对象说明)的changedTouches和touches数组，对每个触点的x/y加上组件偏移量并调用vp2px转换为像素，更新各自的windowX/windowY、displayX/displayY。最后同样通过rootNode.postInputEvent(event)将转换后的触摸事件分发给子节点处理。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext, PromptAction, InputEventType  } from '@kit.ArkUI';

3. // 自定义传递参数的类
4. class Params {
5. text: string = "this is a text"
6. uiContext: UIContext | null = null
7. }
8. @Builder
9. function ButtonBuilder(params: Params) {
10. Column() {
11. Button(params.text)
12. .borderWidth(2)
13. .align(Alignment.Center)
14. .backgroundColor(Color.Orange)
15. .fontSize(20)
16. .width("45%")
17. .height("30%")
18. .offset({x: 100, y: 100})
19. .onTouch((event) => {
20. let promptAction: PromptAction = params.uiContext!.getPromptAction();
21. promptAction.showToast({
22. message: 'onTouch',
23. duration: 3000
24. });
25. console.info('onTouch')
26. })
27. }
28. .width(500)
29. .height(300)
30. .backgroundColor(Color.Gray)
31. }
32. // 继承NodeController实现自定义UI控制器
33. class MyNodeController extends NodeController {
34. private rootNode: BuilderNode<[Params]> | null = null;
35. private wrapBuilder: WrappedBuilder<[Params]> = wrapBuilder(ButtonBuilder);
36. makeNode(uiContext: UIContext): FrameNode | null {
37. this.rootNode = new BuilderNode(uiContext);
38. this.rootNode.build(this.wrapBuilder, { text: "This is a string", uiContext })
39. return this.rootNode.getFrameNode();
40. }

42. postInputEvent(event: InputEventType, uiContext: UIContext): boolean {
43. if (this.rootNode == null) {
44. return false;
45. }
46. // 读取本地x、y与buildNode相对于父组件的偏移量，转换为像素坐标
47. let node: FrameNode | null = this.rootNode.getFrameNode();
48. let offsetX: number | null | undefined = node?.getPositionToParent().x;
49. let offsetY: number | null | undefined = node?.getPositionToParent().y;

51. // 只转发原始事件，不转发鼠标模拟的触摸事件
52. if (event.source == SourceType.TouchScreen) {
53. let touchEvent = event as TouchEvent;
54. let changedTouchLen = touchEvent.changedTouches.length;
55. for (let i = 0; i < changedTouchLen; i++) {
56. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
57. touchEvent.changedTouches[i].windowX = uiContext.vp2px(offsetX + touchEvent.changedTouches[i].x);
58. touchEvent.changedTouches[i].windowY = uiContext.vp2px(offsetY + touchEvent.changedTouches[i].y);
59. touchEvent.changedTouches[i].displayX = uiContext.vp2px(offsetX + touchEvent.changedTouches[i].x);
60. touchEvent.changedTouches[i].displayY = uiContext.vp2px(offsetY + touchEvent.changedTouches[i].y);
61. }
62. }
63. let touchesLen = touchEvent.touches.length;
64. for (let i = 0; i < touchesLen; i++) {
65. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
66. touchEvent.touches[i].windowX = uiContext.vp2px(offsetX + touchEvent.touches[i].x);
67. touchEvent.touches[i].windowY = uiContext.vp2px(offsetY + touchEvent.touches[i].y);
68. touchEvent.touches[i].displayX = uiContext.vp2px(offsetX + touchEvent.touches[i].x);
69. touchEvent.touches[i].displayY = uiContext.vp2px(offsetY + touchEvent.touches[i].y);
70. }
71. }
72. }

74. // 将触摸事件派发至BuiderNode创建的FrameNode上，result记录派发是否成功
75. let result = this.rootNode.postInputEvent(event);
76. return result;
77. }
78. }
79. @Entry
80. @Component
81. struct MyComponent {
82. private nodeController: MyNodeController = new MyNodeController();
83. build() {
84. Stack() {
85. NodeContainer(this.nodeController)
86. .height(300)
87. .width(500)
88. Column()
89. .width(500)
90. .height(300)
91. .backgroundColor(Color.Transparent)
92. .onTouch((event) => {
93. if (event != undefined) {
94. this.nodeController.postInputEvent(event, this.getUIContext());
95. }
96. })
97. }.offset({top: 100})
98. }
99. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.52844052703738091465489278207364:50001231000000:2800:82E94DC096B43D71A6B72C307ADB42CFE3481130274201CAF9351D099BDEB922.gif)

### 示例3（轴事件）

该示例演示了在自定义组件中截获滚轮或触控板轴事件并进行坐标转换的完整流程。在[onAxisEvent](ts-universal-events-axis.md#onaxisevent)回调中，先获取事件的相对x/y，再加上组件偏移量后调用vp2px转换为像素，更新AxisEvent的windowX/windowY、displayX/displayY，最后通过rootNode.postInputEvent(event)将转换后的轴事件分发给子节点进行处理。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext, PromptAction, InputEventType } from '@kit.ArkUI';

3. // 自定义传递参数的类
4. class Params {
5. text: string = "this is a text"
6. uiContext: UIContext | null = null
7. }
8. @Builder
9. function ButtonBuilder(params: Params) {
10. Column() {
11. Button(params.text)
12. .borderWidth(2)
13. .align(Alignment.Center)
14. .backgroundColor(Color.Orange)
15. .fontSize(20)
16. .width("45%")
17. .height("30%")
18. .offset({x: 100, y: 100})
19. .onAxisEvent((event) => {
20. let promptAction: PromptAction = params.uiContext!.getPromptAction();
21. promptAction.showToast({
22. message: 'onAxisEvent',
23. duration: 3000
24. });
25. console.info('onAxisEvent')
26. })
27. }
28. .width(500)
29. .height(300)
30. .backgroundColor(Color.Gray)
31. }
32. // 继承NodeController实现自定义UI控制器
33. class MyNodeController extends NodeController {
34. private rootNode: BuilderNode<[Params]> | null = null;
35. private wrapBuilder: WrappedBuilder<[Params]> = wrapBuilder(ButtonBuilder);
36. makeNode(uiContext: UIContext): FrameNode | null {
37. this.rootNode = new BuilderNode(uiContext);
38. this.rootNode.build(this.wrapBuilder, { text: "This is a string", uiContext })
39. return this.rootNode.getFrameNode();
40. }

42. postInputEvent(event: InputEventType, uiContext: UIContext): boolean {
43. if (this.rootNode == null) {
44. return false;
45. }
46. // 读取本地x、y与buildNode相对于父组件的偏移量，转换为像素坐标
47. let node: FrameNode | null = this.rootNode.getFrameNode();
48. let offsetX: number | null | undefined = node?.getPositionToParent().x;
49. let offsetY: number | null | undefined = node?.getPositionToParent().y;

51. let axisEvent = event as AxisEvent;
52. if (offsetX != null && offsetY != null && offsetX != undefined && offsetY != undefined) {
53. axisEvent.windowX = uiContext.vp2px(offsetX + axisEvent.x)
54. axisEvent.windowY = uiContext.vp2px(offsetY + axisEvent.y)
55. axisEvent.displayX = uiContext.vp2px(offsetX + axisEvent.x)
56. axisEvent.displayY = uiContext.vp2px(offsetY + axisEvent.y)
57. axisEvent.x = uiContext.vp2px(axisEvent.x)
58. axisEvent.y = uiContext.vp2px(axisEvent.y)
59. }
60. // 将轴事件派发至BuiderNode创建的FrameNode上，result记录派发是否成功
61. let result = this.rootNode.postInputEvent(event);
62. return result;
63. }
64. }
65. @Entry
66. @Component
67. struct MyComponent {
68. private nodeController: MyNodeController = new MyNodeController();
69. build() {
70. Stack() {
71. NodeContainer(this.nodeController)
72. .height(300)
73. .width(500)
74. Column()
75. .width(500)
76. .height(300)
77. .backgroundColor(Color.Transparent)
78. .onAxisEvent((event) => {
79. if (event != undefined) {
80. this.nodeController.postInputEvent(event, this.getUIContext());
81. }
82. })
83. }.offset({top: 100})
84. }
85. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.67304608242479922842401261591431:50001231000000:2800:00E2716D6648A6A62B36072504369BFDA5193AE2F51FA5E62F03DDF18F0422F8.gif)

### 示例4（BuilderNode共享localStorage）

该示例演示了如何在BuilderNode通过build方法传入外部[localStorage](ts-state-management.md#localstorage9)，此时挂载在BuilderNode的所有自定义组件共享该localStorage。

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, BuilderNode, FrameNode, UIContext } from '@kit.ArkUI';

3. // 自定义传递参数的类
4. class Params {
5. text: string = ""
6. constructor(text: string) {
7. this.text = text;
8. }
9. }

11. let globalBuilderNode: BuilderNode<[Params]> | null = null;

13. @Builder
14. function buildText(params: Params) {
15. Column() {
16. Text('BuildNodeContentArea')
17. .fontSize(25)
18. CustomComp()
19. }
20. }

22. // 继承NodeController实现自定义textNode控制器
23. class TextNodeController extends NodeController {
24. private rootNode: FrameNode | null = null;
25. makeNode(context: UIContext): FrameNode | null {
26. this.rootNode = new FrameNode(context);
27. if (globalBuilderNode === null) {
28. globalBuilderNode = new BuilderNode(context);
29. // 传入外部localStorage，共享给挂载在当前BuilderNode的所有自定义组件
30. globalBuilderNode.build(wrapBuilder<[Params]>(buildText), new Params('builder node text'), { localStorage: localStorage1 })
31. }
32. this.rootNode.appendChild(globalBuilderNode.getFrameNode());
33. return this.rootNode;
34. }
35. }

37. // 创建LocalStorage并设置初始值
38. let localStorage1: LocalStorage = new LocalStorage();
39. localStorage1.setOrCreate('PropA', 'PropA');

41. @Entry(localStorage1)
42. @Component
43. struct Index {
44. private controller: TextNodeController = new TextNodeController();
45. @LocalStorageLink('PropA') PropA: string = 'Hello World';
46. build() {
47. Row() {
48. Column() {
49. Text(this.PropA)
50. NodeContainer(this.controller)
51. Button('changeLocalstorage').onClick(()=>{
52. localStorage1.set('PropA','AfterChange')
53. })
54. }
55. }
56. }
57. }
58. @Component
59. struct CustomComp {
60. @LocalStorageLink('PropA') PropA: string = 'Hello World';
61. build() {
62. Row() {
63. Column() {
64. Text(this.PropA)
65. }
66. }
67. }
68. }
```

### 示例5（BuilderNode支持内部@Consume接收外部的@Provide数据）

设置BuilderNode的[BuildOptions](js-apis-arkui-buildernode.md#buildoptions12)中enableProvideConsumeCrossing为true，以实现BuilderNode内部自定义组件的@Consume与所在自定义组件的@Provide数据互通。

收起

自动换行

深色代码主题

复制

```typescript
1. import { BuilderNode, NodeContent } from '@kit.ArkUI';

3. // 自定义组件
4. @Component
5. struct ConsumeChild {
6. // 与外部的@Provider数据互通
7. @Consume @Watch("ChangeData") message: string = ""

9. ChangeData() {
10. console.info(`ChangeData ${this.message}`);
11. }

13. build() {
14. Column() {
15. Text(this.message)
16. .fontWeight(FontWeight.Bold)
17. .fontSize(20)
18. Button("Click to change message to append C")
19. .fontWeight(FontWeight.Bold)
20. .onClick(() => {
21. // 修改Consume的变量
22. this.message = this.message + "C"
23. })
24. }
25. }
26. }

28. @Builder
29. function CreateText(textMessage: string) {
30. Column() {
31. Text(textMessage)
32. .fontWeight(FontWeight.Bold)
33. .fontSize(20)
34. ConsumeChild()
35. }
36. }

38. @Entry
39. @Component
40. struct Index {
41. // 与内部的@Consumer数据互通
42. @Provide message: string = 'Hello World';
43. private content: NodeContent = new NodeContent();
44. private builderNode: BuilderNode<[string]> = new BuilderNode<[string]>(this.getUIContext());

46. aboutToAppear(): void {
47. // 设置enableProvideConsumeCrossing为true，支持BuilderNode内部自定义组件ConsumeChild的@Consume与其所在页面中的@Provide数据互通
48. this.builderNode.build(wrapBuilder(CreateText), "Test Consume", { enableProvideConsumeCrossing: true })
49. this.content.addFrameNode(this.builderNode.getFrameNode())
50. }

52. build() {
53. Column() {
54. Text(this.message)
55. .fontWeight(FontWeight.Bold)
56. .fontSize(20)
57. Button("Click to change message to append I")
58. .fontWeight(FontWeight.Bold)
59. .onClick(() => {
60. this.message = this.message + "I";
61. })
62. Column() {
63. ContentSlot(this.content)
64. }
65. }
66. .height('100%')
67. .width('100%')
68. }
69. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163801.09869984061411428926029465140248:50001231000000:2800:042677D8AECE9EFCE3CBC4B519CA257B9B425CC2D23EDCDED10DB359E3F66011.gif)
