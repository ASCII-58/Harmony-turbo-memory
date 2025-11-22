---
title: ComponentContent-arkui-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-componentcontent
generated: '2025-10-18 04:03:32'
---

ComponentContent表示组件内容的实体封装，其对象支持在非UI组件中创建与传递，便于开发者对弹窗类组件进行解耦封装。其底层使用了BuilderNode，具体使用规格参考[BuilderNode](js-apis-arkui-buildernode.md)。

说明

本模块从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

当前不支持在预览器中使用ComponentContent。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { ComponentContent }
from '@kit.ArkUI';
```

## ComponentContent

支持设备PhonePC/2in1TabletTVWearable

继承自[Content](js-apis-arkui-content.md#content-1)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(uiContext: UIContext, builder: WrappedBuilder<[]>)

ComponentContent的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 是 | 创建对应节点时所需要的UI上下文。 |
| builder | [WrappedBuilder<[]>](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder) | 是 | 封装不带参builder函数的WrappedBuilder对象。 |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(uiContext: UIContext, builder: WrappedBuilder<[T]>, args: T)

ComponentContent的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 是 | 创建对应节点时候所需要的UI上下文。 |
| builder | [WrappedBuilder<[T]>](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder) | 是 | 封装带参builder函数的WrappedBuilder对象。 |
| args | T | 是 | WrappedBuilder对象封装的builder函数的参数。 |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(uiContext: UIContext, builder: WrappedBuilder<[T]>, args: T, options: BuildOptions)

ComponentContent的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 是 | 创建对应节点时候所需要的UI上下文。 |
| builder | [WrappedBuilder<[T]>](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder) | 是 | 封装带参builder函数的WrappedBuilder对象。 |
| args | T | 是 | WrappedBuilder对象封装的builder函数的参数。 |
| options | [BuildOptions](js-apis-arkui-buildernode.md#buildoptions12) | 是 | build的配置参数，判断是否支持@Builder中嵌套@Builder的行为。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { ComponentContent, NodeContent, typeNode } from "@kit.ArkUI";

3. interface ParamsInterface {
4. text: string;
5. func: Function;
6. }

8. @Builder
9. function buildTextWithFunc(fun: Function) {
10. Text(fun())
11. .fontSize(50)
12. .fontWeight(FontWeight.Bold)
13. .margin({ bottom: 36 })
14. }

16. @Builder
17. function buildText(params: ParamsInterface) {
18. Column() {
19. Text(params.text)
20. .fontSize(50)
21. .fontWeight(FontWeight.Bold)
22. .margin({ bottom: 36 })
23. buildTextWithFunc(params.func)
24. }
25. }

27. @Entry
28. @Component
29. struct Index {
30. @State message: string = "HELLO";
31. private content: NodeContent = new NodeContent();

33. build() {
34. Row() {
35. Column() {
36. Button('addComponentContent')
37. .onClick(() => {
38. let column = typeNode.createNode(this.getUIContext(), "Column");
39. column.initialize();
40. column.addComponentContent(new ComponentContent<ParamsInterface>(this.getUIContext(),
41. wrapBuilder<[ParamsInterface]>(buildText), {
42. text: this.message, func: () => {
43. return "FUNCTION"
44. }
45. }, { nestingBuilderSupported: true }));
46. this.content.addFrameNode(column);
47. })
48. ContentSlot(this.content)
49. }
50. .id("column")
51. .width('100%')
52. .height('100%')
53. }
54. .height('100%')
55. }
56. }
```

### update

支持设备PhonePC/2in1TabletTVWearable

update(args: T): void

用于更新[WrappedBuilder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder)对象封装的builder函数参数，与constructor传入的参数类型保持一致。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| args | T | 是 | 用于更新[WrappedBuilder](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-wrapbuilder)对象封装的builder函数参数，与constructor传入的参数类型保持一致。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { ComponentContent } from "@kit.ArkUI";

3. class Params {
4. text: string = "";
5. constructor(text: string) {
6. this.text = text;
7. }
8. }

10. @Builder
11. function buildText(params: Params) {
12. Column() {
13. Text(params.text)
14. .fontSize(50)
15. .fontWeight(FontWeight.Bold)
16. .margin({bottom: 36})
17. }.backgroundColor('#FFF0F0F0')
18. }

20. @Entry
21. @Component
22. struct Index {
23. @State message: string = "hello";

25. build() {
26. Row() {
27. Column() {
28. Button("click me")
29. .onClick(() => {
30. let uiContext = this.getUIContext();
31. let promptAction = uiContext.getPromptAction();
32. let contentNode = new ComponentContent(uiContext, wrapBuilder(buildText), new Params(this.message));
33. promptAction.openCustomDialog(contentNode);

35. setTimeout(() => {
36. contentNode.update(new Params("new message"));
37. }, 2000);    //2秒后自动更新弹窗内容文本
38. })
39. }
40. .width('100%')
41. .height('100%')
42. }
43. .height('100%')
44. }
45. }
```

### reuse

支持设备PhonePC/2in1TabletTVWearable

reuse(param?: Object): void

触发ComponentContent中的自定义组件的复用。组件复用请参见[@Reusable装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)。关于ComponentContent的解绑场景请参见[解除实体节点引用关系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#解除实体节点引用关系)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | Object | 否 | 用于复用WrappedBuilder对象封装的builder函数参数，与constructor传入的参数类型保持一致。 |

### recycle

支持设备PhonePC/2in1TabletTVWearable

recycle(): void

- 触发ComponentContent中自定义组件的回收。自定义组件的回收是组件复用机制中的环节，具体信息请参见[@Reusable装饰器：组件复用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)。
- ComponentContent通过reuse和recycle完成其内外自定义组件之间的复用事件传递，具体使用场景请参见[BuilderNode调用reuse和recycle接口实现节点复用能力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#buildernode调用reuse和recycle接口实现节点复用能力)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeContent, typeNode, ComponentContent } from "@kit.ArkUI";

3. const TEST_TAG: string = "Reuse+Recycle";

5. class MyDataSource {
6. private dataArray: string[] = [];
7. private listener: DataChangeListener | null = null;

9. public totalCount(): number {
10. return this.dataArray.length;
11. }

13. public getData(index: number) {
14. return this.dataArray[index];
15. }

17. public pushData(data: string) {
18. this.dataArray.push(data);
19. }

21. public reloadListener(): void {
22. this.listener?.onDataReloaded();
23. }

25. public registerDataChangeListener(listener: DataChangeListener): void {
26. this.listener = listener;
27. }

29. public unregisterDataChangeListener(): void {
30. this.listener = null;
31. }
32. }

34. class Params {
35. item: string = '';

37. constructor(item: string) {
38. this.item = item;
39. }
40. }

42. @Builder
43. function buildNode(param: Params = new Params("hello")) {
44. Row() {
45. Text(`C${param.item} -- `)
46. ReusableChildComponent2({ item: param.item }) //该自定义组件在ComponentContent中无法被正确复用
47. }
48. }

50. // 被回收复用的自定义组件，其状态变量会更新，而子自定义组件ReusableChildComponent3中的状态变量也会更新，但ComponentContent会阻断这一传递过程
51. @Reusable
52. @Component
53. struct ReusableChildComponent {
54. @Prop item: string = '';
55. @Prop switch: string = '';
56. private content: NodeContent = new NodeContent();
57. private componentContent: ComponentContent<Params> = new ComponentContent<Params>(
58. this.getUIContext(),
59. wrapBuilder<[Params]>(buildNode),
60. new Params(this.item),
61. { nestingBuilderSupported: true });

63. aboutToAppear() {
64. let column = typeNode.createNode(this.getUIContext(), "Column");
65. column.initialize();
66. column.addComponentContent(this.componentContent);
67. this.content.addFrameNode(column);
68. }

70. aboutToRecycle(): void {
71. console.info(`${TEST_TAG} ReusableChildComponent aboutToRecycle ${this.item}`);

73. // 当开关为open，通过ComponentContent的reuse接口和recycle接口传递给其下的自定义组件，例如ReusableChildComponent2，完成复用
74. if (this.switch === 'open') {
75. this.componentContent.recycle();
76. }
77. }

79. aboutToReuse(params: object): void {
80. console.info(`${TEST_TAG} ReusableChildComponent aboutToReuse ${JSON.stringify(params)}`);

82. // 当开关为open，通过ComponentContent的reuse接口和recycle接口传递给其下的自定义组件，例如ReusableChildComponent2，完成复用
83. if (this.switch === 'open') {
84. this.componentContent.reuse(params);
85. }
86. }

88. build() {
89. Row() {
90. Text(`A${this.item}--`)
91. ReusableChildComponent3({ item: this.item })
92. ContentSlot(this.content)
93. }
94. }
95. }

97. @Component
98. struct ReusableChildComponent2 {
99. @Prop item: string = "false";

101. aboutToReuse(params: Record<string, object>) {
102. console.info(`${TEST_TAG} ReusableChildComponent2 aboutToReuse ${JSON.stringify(params)}`);
103. }

105. aboutToRecycle(): void {
106. console.info(`${TEST_TAG} ReusableChildComponent2 aboutToRecycle ${this.item}`);
107. }

109. build() {
110. Row() {
111. Text(`D${this.item}`)
112. .fontSize(20)
113. .backgroundColor(Color.Yellow)
114. .margin({ left: 10 })
115. }.margin({ left: 10, right: 10 })
116. }
117. }

119. @Component
120. struct ReusableChildComponent3 {
121. @Prop item: string = "false";

123. aboutToReuse(params: Record<string, object>) {
124. console.info(`${TEST_TAG} ReusableChildComponent3 aboutToReuse ${JSON.stringify(params)}`);
125. }

127. aboutToRecycle(): void {
128. console.info(`${TEST_TAG} ReusableChildComponent3 aboutToRecycle ${this.item}`);
129. }

131. build() {
132. Row() {
133. Text(`B${this.item}`)
134. .fontSize(20)
135. .backgroundColor(Color.Yellow)
136. .margin({ left: 10 })
137. }.margin({ left: 10, right: 10 })
138. }
139. }

142. @Entry
143. @Component
144. struct Index {
145. @State data: MyDataSource = new MyDataSource();

147. aboutToAppear() {
148. for (let i = 0; i < 100; i++) {
149. this.data.pushData(i.toString());
150. }
151. }

153. build() {
154. Column() {
155. List({ space: 3 }) {
156. LazyForEach(this.data, (item: string) => {
157. ListItem() {
158. ReusableChildComponent({
159. item: item,
160. switch: 'open' // 将open改为close可观察到，ComponentContent不通过reuse和recycle接口传递复用时，ComponentContent内部的自定义组件的行为表现
161. })
162. }
163. }, (item: string) => item)
164. }
165. .width('100%')
166. .height('100%')
167. }
168. }
169. }
```

### dispose

支持设备PhonePC/2in1TabletTVWearable

dispose(): void

立即释放当前ComponentContent对象对[基本概念：实体节点](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-node#基本概念)的引用关系。关于ComponentContent的解绑场景请参见[解除实体节点引用关系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-arktsnode-buildernode#解除实体节点引用关系)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

说明

当ComponentContent对象调用dispose之后，会与后端实体节点解除引用关系。若前端对象ComponentContent无法释放，容易导致内存泄漏。建议在不再需要操作该ComponentContent对象时，开发者主动调用dispose释放后端节点，以减少引用关系的复杂性，降低内存泄漏的风险。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { ComponentContent } from '@kit.ArkUI';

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
17. .margin({ bottom: 36 })
18. }.backgroundColor('#FFF0F0F0')
19. }

21. @Entry
22. @Component
23. struct Index {
24. @State message: string = "hello";

26. build() {
27. Row() {
28. Column() {
29. Button("click me")
30. .onClick(() => {
31. let uiContext = this.getUIContext();
32. let promptAction = uiContext.getPromptAction();
33. let contentNode = new ComponentContent(uiContext, wrapBuilder(buildText), new Params(this.message));
34. promptAction.openCustomDialog(contentNode);

36. setTimeout(() => {
37. promptAction.closeCustomDialog(contentNode)
38. .then(() => {
39. console.info('customDialog closed.');
40. if (contentNode !== null) {
41. contentNode.dispose();   //释放contentNode
42. }
43. }).catch((error: BusinessError) => {
44. let message = (error as BusinessError).message;
45. let code = (error as BusinessError).code;
46. console.error(`closeCustomDialog args error code is ${code}, message is ${message}`);
47. })
48. }, 2000);     //2秒后自动关闭
49. })
50. }
51. .width('100%')
52. .height('100%')
53. }
54. .height('100%')
55. }
56. }
```

### updateConfiguration

支持设备PhonePC/2in1TabletTVWearable

updateConfiguration(): void

传递[系统环境变化](js-apis-app-ability-configuration.md)事件，触发节点的全量更新。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

说明

updateConfiguration接口用于通知对象更新当前的系统环境变化。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, FrameNode, ComponentContent, UIContext, FrameCallback } from '@kit.ArkUI';
2. import { AbilityConstant, Configuration, EnvironmentCallback, ConfigurationConstant } from '@kit.AbilityKit';

4. @Builder
5. function buildText() {
6. Column() {
7. Text('Hello')
8. .fontSize(36)
9. .fontWeight(FontWeight.Bold)
10. }
11. .backgroundColor($r('sys.color.ohos_id_color_background'))
12. .width('100%')
13. .alignItems(HorizontalAlign.Center)
14. .padding(16)
15. }

17. const componentContentMap: Array<ComponentContent<[Object]>> = new Array();

19. class MyNodeController extends NodeController {
20. private rootNode: FrameNode | null = null;

22. makeNode(uiContext: UIContext): FrameNode | null {
23. return this.rootNode;
24. }

26. createNode(context: UIContext) {
27. this.rootNode = new FrameNode(context);
28. let component = new ComponentContent<Object>(context, wrapBuilder(buildText));
29. componentContentMap.push(component);
30. this.rootNode.addComponentContent(component);
31. }

33. deleteNode() {
34. let node = componentContentMap.pop();
35. this.rootNode?.dispose();
36. node?.dispose();
37. }
38. }

40. class MyFrameCallback extends FrameCallback {
41. onFrame() {
42. updateColorMode();
43. }
44. }

46. function updateColorMode() {
47. componentContentMap.forEach((value, index) => {
48. value.updateConfiguration();
49. })
50. }

52. @Entry
53. @Component
54. struct FrameNodeTypeTest {
55. private myNodeController: MyNodeController = new MyNodeController();

57. aboutToAppear(): void {
58. let environmentCallback: EnvironmentCallback = {
59. onMemoryLevel: (level: AbilityConstant.MemoryLevel): void => {
60. console.info('onMemoryLevel');
61. },
62. onConfigurationUpdated: (config: Configuration): void => {
63. console.info(`onConfigurationUpdated ${config}`);
64. this.getUIContext()?.postFrameCallback(new MyFrameCallback());
65. }
66. }
67. // 注册监听回调
68. this.getUIContext().getHostContext()?.getApplicationContext().on('environment', environmentCallback);
69. // 设置应用深浅色跟随系统
70. this.getUIContext()
71. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_NOT_SET);
72. this.myNodeController.createNode(this.getUIContext());
73. }

75. aboutToDisappear(): void {
76. //移除map中的引用，并将自定义节点释放
77. this.myNodeController.deleteNode();
78. }

80. build() {
81. Column({ space: 16 }) {
82. NodeContainer(this.myNodeController);
83. Button('切换深色')
84. .onClick(() => {
85. this.getUIContext()
86. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_DARK);
87. })
88. Button('设置浅色')
89. .onClick(() => {
90. this.getUIContext()
91. .getHostContext()?.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_LIGHT);
92. })
93. }
94. }
95. }
```

### isDisposed20+

支持设备PhonePC/2in1TabletTVWearable

isDisposed(): boolean

查询当前ComponentContent对象是否已解除与后端实体节点的引用关系。前端节点均绑定有相应的后端实体节点，当节点调用dispose接口解除绑定后，再次调用接口可能会出现crash、返回默认值的情况。由于业务需求，可能存在节点在dispose后仍被调用接口的情况。为此，提供此接口以供开发者在操作节点前检查其有效性，避免潜在风险。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 后端实体节点是否解除引用。true为节点已与后端实体节点解除引用，false为节点未与后端实体节点解除引用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { ComponentContent } from '@kit.ArkUI';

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
17. .margin({ bottom: 36 })
18. }.backgroundColor('#FFF0F0F0')
19. }

21. @Entry
22. @Component
23. struct Index {
24. @State message: string = "hello";
25. @State beforeDispose: string = ''
26. @State afterDispose: string = ''

28. build() {
29. Row() {
30. Column() {
31. Button("click me")
32. .onClick(() => {
33. let uiContext = this.getUIContext();
34. let promptAction = uiContext.getPromptAction();
35. let contentNode = new ComponentContent(uiContext, wrapBuilder(buildText), new Params(this.message));
36. promptAction.openCustomDialog(contentNode);

38. setTimeout(() => {
39. promptAction.closeCustomDialog(contentNode)
40. .then(() => {
41. console.info('customDialog closed.');
42. if (contentNode !== null) {
43. this.beforeDispose = contentNode.isDisposed() ? 'before dispose componentContent isDisposed is true' : 'before dispose componentContent isDisposed is false';
44. contentNode.dispose();   //释放contentNode
45. this.afterDispose = contentNode.isDisposed() ? 'after dispose componentContent isDisposed is true' : 'after dispose componentContent isDisposed is false';
46. }
47. }).catch((error: BusinessError) => {
48. let message = (error as BusinessError).message;
49. let code = (error as BusinessError).code;
50. console.error(`closeCustomDialog args error code is ${code}, message is ${message}`);
51. })
52. }, 1000);     //1秒后自动关闭
53. })
54. Text(this.beforeDispose)
55. .fontSize(25)
56. .margin({ top: 10, bottom: 10 })
57. Text(this.afterDispose)
58. .fontSize(25)
59. }
60. .width('100%')
61. .height('100%')
62. }
63. .height('100%')
64. }
65. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163811.79059398608640367315799682608773:50001231000000:2800:950FA439590503113BE7AF215E04A94969A0530843CEC7C712F7E0D04ECD69D5.gif)

### inheritFreezeOptions20+

支持设备PhonePC/2in1TabletTVWearable

inheritFreezeOptions(enabled: boolean): void

查询当前ComponentContent对象是否设置为继承父组件中自定义组件的冻结策略。如果设置继承状态为false，则ComponentContent对象的冻结策略为false。在这种情况下，节点在不活跃状态下不会被冻结。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | ComponentContent对象是否设置为继承父组件中自定义组件的冻结策略。true为继承父组件中自定义组件的冻结策略，false为不继承父组件中自定义组件的冻结策略。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { ComponentContent, FrameNode, NodeController } from '@kit.ArkUI';

3. class Params {
4. count: number = 0;

6. constructor(count: number) {
7. this.count = count;
8. }
9. }

11. @Builder // builder组件
12. function buildText(params: Params) {

14. Column() {
15. TextBuilder({ message: params.count })
16. }
17. }

19. class TextNodeController extends NodeController {
20. private rootNode: FrameNode | null = null;
21. private contentNode: ComponentContent<Params> | null = null;
22. private count: number = 0;

24. makeNode(context: UIContext): FrameNode | null {
25. this.rootNode = new FrameNode(context);
26. this.contentNode = new ComponentContent(context, wrapBuilder(buildText), new Params(this.count)); // 通过buildText创建ComponentContent
27. this.contentNode.inheritFreezeOptions(true); // 设置ComponentContent的冻结继承状态为True
28. if (this.rootNode !== null) {
29. this.rootNode.addComponentContent(this.contentNode); // 将ComponentContent上树
30. }
31. return this.rootNode;
32. }

34. update(): void {
35. if (this.contentNode !== null) {
36. this.count += 1;
37. this.contentNode.update(new Params(this.count)); // 更新ComponentContent中的数据，可以触发Log
38. }
39. }
40. }

42. const textNodeController: TextNodeController = new TextNodeController();

44. @Entry
45. @Component
46. struct MyNavigationTestStack {
47. @Provide('pageInfo') pageInfo: NavPathStack = new NavPathStack();
48. @State message: number = 0;
49. @State logNumber: number = 0;

51. @Builder
52. PageMap(name: string) {
53. if (name === 'pageOne') {
54. pageOneStack({ message: this.message, logNumber: this.logNumber })
55. } else if (name === 'pageTwo') {
56. pageTwoStack({ message: this.message, logNumber: this.logNumber })
57. }
58. }

60. build() {
61. Column() {
62. Button('update ComponentContent') // 点击更新ComponentContent
63. .onClick(() => {
64. textNodeController.update();
65. })
66. Navigation(this.pageInfo) {
67. Column() {
68. Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
69. .width('80%')
70. .height(40)
71. .margin(20)
72. .onClick(() => {
73. this.pageInfo.pushPath({ name: 'pageOne' }); // 将name指定的NavDestination页面信息入栈
74. })
75. }
76. }.title('NavIndex')
77. .navDestination(this.PageMap)
78. .mode(NavigationMode.Stack)
79. }
80. }
81. }

83. @Component
84. struct pageOneStack { // 页面一
85. @Consume('pageInfo') pageInfo: NavPathStack;
86. @State index: number = 1;
87. @Link message: number;
88. @Link logNumber: number;

90. build() {
91. NavDestination() {
92. Column() {
93. NavigationContentMsgStack({ message: this.message, index: this.index, logNumber: this.logNumber })
94. Button('Next Page', { stateEffect: true, type: ButtonType.Capsule }) // 切换至页面二
95. .width('80%')
96. .height(40)
97. .margin(20)
98. .onClick(() => {
99. this.pageInfo.pushPathByName('pageTwo', null);
100. })
101. Button('Back Page', { stateEffect: true, type: ButtonType.Capsule }) // 返回主页面
102. .width('80%')
103. .height(40)
104. .margin(20)
105. .onClick(() => {
106. this.pageInfo.pop();
107. })
108. }.width('100%').height('100%')
109. }.title('pageOne')
110. .onBackPressed(() => {
111. this.pageInfo.pop();
112. return true;
113. })
114. }
115. }

117. @Component
118. struct pageTwoStack { // 页面二
119. @Consume('pageInfo') pageInfo: NavPathStack;
120. @State index: number = 2;
121. @Link message: number;
122. @Link logNumber: number;

124. build() {
125. NavDestination() {
126. Column() {
127. NavigationContentMsgStack({ message: this.message, index: this.index, logNumber: this.logNumber })
128. Text('BuilderNode处于冻结')
129. .fontWeight(FontWeight.Bold)
130. .margin({ top: 48, bottom: 48 })
131. Button('Back Page', { stateEffect: true, type: ButtonType.Capsule }) // 返回至页面一
132. .width('80%')
133. .height(40)
134. .margin(20)
135. .onClick(() => {
136. this.pageInfo.pop();
137. })
138. }.width('100%').height('100%')
139. }.title('pageTwo')
140. .onBackPressed(() => {
141. this.pageInfo.pop();
142. return true;
143. })
144. }
145. }

147. @Component({ freezeWhenInactive: true }) // 设置冻结策略为不活跃冻结
148. struct NavigationContentMsgStack {
149. @Link message: number;
150. @Link index: number;
151. @Link logNumber: number;

153. build() {
154. Column() {
155. if (this.index === 1) {
156. NodeContainer(textNodeController)
157. }
158. }
159. }
160. }

162. @Component({ freezeWhenInactive: true }) // 设置冻结策略为不活跃冻结
163. struct TextBuilder {
164. @Prop @Watch("info") message: number = 0;

166. info() {
167. console.info(`freeze-test TextBuilder message callback ${this.message}`); // 根据message内容变化来打印日志来判断是否冻结
168. }

170. build() {
171. Row() {
172. Column() {
173. Text(`文本更新次数： ${this.message}`)
174. .fontWeight(FontWeight.Bold)
175. .margin({ top: 48, bottom: 48 })
176. }
177. }
178. }
179. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163811.45451834704274338198665094773685:50001231000000:2800:2EBC0D7E86D5F6D4EB58669A7222DA9859F026DC1DF3594170AE99DEDE8B5432.gif)
