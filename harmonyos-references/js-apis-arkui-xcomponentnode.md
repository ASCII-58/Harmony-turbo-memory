---
title: XComponentNode-已停止维护的接口-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-xcomponentnode
generated: '2025-10-18 04:19:28'
---

提供XComponent节点XComponentNode，表示组件树中的[XComponent组件](ts-basic-components-xcomponent.md)，用于[EGL](egl.md)/[OpenGLES](opengles.md)和媒体数据写入，并支持动态修改节点渲染类型。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

当前不支持在预览器中使用XComponentNode。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { XComponentNode }
from "@kit.ArkUI";
```

## XComponentNode

支持设备PhonePC/2in1TabletTVWearable

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(uiContext: UIContext, options: RenderOptions, id: string, type: XComponentType, libraryName?: string)

XComponentNode的构造函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 是 | UI上下文，获取方式可参考[UIContext获取方法](js-apis-arkui-node.md#uicontext获取方法)。 |
| options | [RenderOptions](js-apis-arkui-buildernode.md#renderoptions) | 是 | XComponentNode的构造可选参数。 |
| id | string | 是 | XComponent的唯一标识，支持最大的字符串长度128。详见[XComponent组件](ts-basic-components-xcomponent.md)。 |
| type | [XComponentType](ts-appendix-enums.md#xcomponenttype10) | 是 | 用于指定XComponent组件类型。详见[XComponent组件](ts-basic-components-xcomponent.md)。 |
| libraryName | string | 否 | Native层编译输出动态库名称。详见[XComponent组件](ts-basic-components-xcomponent.md)。 |

说明

需要显式指定[RenderOptions](js-apis-arkui-buildernode.md#renderoptions)中的selfIdealSize，否则XComponentNode内容大小为空，不显示任何内容。

### onCreate

支持设备PhonePC/2in1TabletTVWearable

onCreate(event?: Object): void

XComponentNode加载完成时触发该回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | Object | 否 | 获取XComponent实例对象的context，context上挂载的方法由开发者在C++层定义。 |

### onDestroy

支持设备PhonePC/2in1TabletTVWearable

onDestroy(): void

XComponentNode销毁时触发该回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### changeRenderType

支持设备PhonePC/2in1TabletTVWearable

changeRenderType(type: NodeRenderType): boolean

修改XComponentNode的渲染类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [NodeRenderType](js-apis-arkui-buildernode.md#noderendertype) | 是 | 需要修改的渲染类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 修改渲染类型是否成功。  true：修改渲染类型成功；false：修改渲染类型失败。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, FrameNode, XComponentNode, NodeRenderType, UIContext} from '@kit.ArkUI'

3. class XComponentNodeController extends NodeController {
4. private xComponentNode: MyXComponentNode | null = null;
5. private soName: string = "tetrahedron_napi" // 该 so 由开发者通过 NAPI 编写并生成

7. constructor() {
8. super();
9. }

11. makeNode(context: UIContext): FrameNode | null {
12. this.xComponentNode = new MyXComponentNode(context, {
13. selfIdealSize: { width: 200, height: 200 }
14. }, "xComponentId", XComponentType.SURFACE, this.soName);
15. return this.xComponentNode;
16. }

18. changeRenderType(renderType: NodeRenderType): void {
19. if (this.xComponentNode) {
20. this.xComponentNode.changeRenderType(renderType);
21. }
22. }
23. }

25. class MyXComponentNode extends XComponentNode {
26. onCreate(event: Object) {
27. // do something when XComponentNode has created
28. }

30. onDestroy() {
31. // do something when XComponentNode is destroying
32. }
33. }

35. @Entry
36. @Component
37. struct Index {
38. build() {
39. Row() {
40. Column() {
41. NodeContainer(new XComponentNodeController())
42. }
43. .width('100%')
44. .height('100%')
45. }
46. .height('100%')
47. }
48. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163624.82282101934796158687094241495736:50001231000000:2800:4F3E6D54C92076F42D3B9B445E8FFF89047AFEE1B49B07FC5D26507F64436186.jpg)
