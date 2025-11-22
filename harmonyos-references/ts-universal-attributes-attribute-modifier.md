---
title: 动态属性设置-动态属性与自定义-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-attribute-modifier
generated: '2025-10-18 05:04:13'
---

动态设置组件的属性，支持开发者在属性设置时使用if/else语法，且根据需要使用多态样式设置属性。

说明

从API version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

在attributeModifier中设置的属性尽量不要与其他方法设置的属性相同，避免在页面刷新时attributeModifier不生效。

对于仅需根据条件设置组件单一属性的简单场景，可以使用[三目表达式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-declarative-ui-description#配置属性)（如.width(isFullScreen ? 200 : 100)）。

从API version 20开始，attributeModifier支持自定义组件。

## attributeModifier

支持设备PhonePC/2in1TabletTVWearable

attributeModifier(modifier: AttributeModifier<T>): T

动态设置组件的属性方法。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modifier | [AttributeModifier<T>](ts-universal-attributes-attribute-modifier.md#attributemodifiert) | 是 | 在当前组件上，动态设置属性方法，支持使用if/else语法。  modifier：属性修改器，开发者需要自定义class实现AttributeModifier接口。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## AttributeModifier<T>

支持设备PhonePC/2in1TabletTVWearable

开发者需要自定义class实现AttributeModifier接口。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

说明

在以下回调函数中，当对instance对象的同一个属性重复设置相同的值或对象时，不会触发该属性的更新。

### applyNormalAttribute

支持设备PhonePC/2in1TabletTVWearable

applyNormalAttribute?(instance: T) : void

组件普通状态时的样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| instance | T | 是 | 组件的属性类，用来标识进行属性设置的组件的类型，比如[Button](ts-basic-components-button.md)组件的[ButtonAttribute](ts-basic-components-button.md#属性)，[Text](ts-basic-components-text.md)组件的[TextAttribute](ts-basic-components-text.md#属性)等。 |

### applyPressedAttribute

支持设备PhonePC/2in1TabletTVWearable

applyPressedAttribute?(instance: T) : void

组件按压状态的样式。参考[示例2（组件绑定Modifier实现按压态效果）](ts-universal-attributes-attribute-modifier.md#示例2组件绑定modifier实现按压态效果)、[示例8（自定义组件绑定Modifier实现按压态效果）](ts-universal-attributes-attribute-modifier.md#示例8自定义组件绑定modifier实现按压态效果)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| instance | T | 是 | 组件的属性类，用来标识进行属性设置的组件的类型，比如[Button](ts-basic-components-button.md)组件的[ButtonAttribute](ts-basic-components-button.md#属性)，[Text](ts-basic-components-text.md)组件的[TextAttribute](ts-basic-components-text.md#属性)等。 |

### applyFocusedAttribute

支持设备PhonePC/2in1TabletTVWearable

applyFocusedAttribute?(instance: T) : void

组件获焦状态的样式。参考[示例5（组件绑定Modifier获焦样式）](ts-universal-attributes-attribute-modifier.md#示例5组件绑定modifier获焦样式)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| instance | T | 是 | 组件的属性类，用来标识进行属性设置的组件的类型，比如[Button](ts-basic-components-button.md)组件的[ButtonAttribute](ts-basic-components-button.md#属性)，[Text](ts-basic-components-text.md)组件的[TextAttribute](ts-basic-components-text.md#属性)等。 |

### applyDisabledAttribute

支持设备PhonePC/2in1TabletTVWearable

applyDisabledAttribute?(instance: T) : void

组件禁用状态的样式。参考[示例6（组件绑定modifier禁用状态的样式）](ts-universal-attributes-attribute-modifier.md#示例6组件绑定modifier禁用状态的样式)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| instance | T | 是 | 组件的属性类，用来标识进行属性设置的组件的类型，比如[Button](ts-basic-components-button.md)组件的[ButtonAttribute](ts-basic-components-button.md#属性)，[Text](ts-basic-components-text.md)组件的[TextAttribute](ts-basic-components-text.md#属性)等。 |

### applySelectedAttribute

支持设备PhonePC/2in1TabletTVWearable

applySelectedAttribute?(instance: T) : void

组件选中状态的样式。

开发者可根据需要自定义实现这些方法，通过传入的参数识别组件类型，对instance设置属性，支持使用if/else语法进行动态设置。参考[示例7（组件绑定modifier选中状态样式）](ts-universal-attributes-attribute-modifier.md#示例7组件绑定modifier选中状态样式)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| instance | T | 是 | 组件的属性类，用来标识进行属性设置的组件的类型，比如[Button](ts-basic-components-button.md)组件的[ButtonAttribute](ts-basic-components-button.md#属性)，[Text](ts-basic-components-text.md)组件的[TextAttribute](ts-basic-components-text.md#属性)等。 |

**instance参数支持范围：**

[AlphabetIndexerAttribute](ts-container-alphabet-indexer.md#属性)、[BadgeAttribute](ts-container-badge.md#属性)、[BlankAttribute](ts-basic-components-blank.md#属性)、[ButtonAttribute](ts-basic-components-button.md#属性)、[CalendarPickerAttribute](ts-basic-components-calendarpicker.md#属性)、[CanvasAttribute](ts-components-canvas-canvas.md#属性)、[CheckboxAttribute](ts-basic-components-checkbox.md#属性)、[CheckboxGroupAttribute](ts-basic-components-checkboxgroup.md#属性)、[CircleAttribute](ts-drawing-components-circle.md#属性)、[ColumnAttribute](ts-container-column.md#属性)、[ColumnSplitAttribute](ts-container-columnsplit.md#属性)、[ShapeAttribute](ts-drawing-components-shape.md#属性)、[CommonAttribute](ts-component-general-attributes.md)、[CounterAttribute](ts-container-counter.md#属性)、[DataPanelAttribute](ts-basic-components-datapanel.md#属性)、[DatePickerAttribute](ts-basic-components-datepicker.md#属性)、[DividerAttribute](ts-basic-components-divider.md#属性)、[EllipseAttribute](ts-drawing-components-ellipse.md#属性)、[FlexAttribute](ts-container-flex.md#属性)、[FlowItemAttribute](ts-container-flowitem.md#属性)、[FormLinkAttribute](ts-container-formlink.md#属性)、[GaugeAttribute](ts-basic-components-gauge.md#属性)、[GridAttribute](ts-container-grid.md#属性)、[GridColAttribute](ts-container-gridcol.md#属性)、[ColumnAttribute](ts-container-column.md#属性)、[GridItemAttribute](ts-container-griditem.md#属性)、[GridRowAttribute](ts-container-gridrow.md#属性)、[HyperlinkAttribute](ts-container-hyperlink.md#属性)、[IndicatorComponentAttribute](ts-swiper-components-indicator.md#属性)、[ImageAttribute](ts-basic-components-image.md#属性)、[ImageAnimatorAttribute](ts-basic-components-imageanimator.md#属性)、[ImageSpanAttribute](ts-basic-components-imagespan.md#属性)、[LineAttribute](ts-drawing-components-line.md#属性)、LinearIndicatorAttribute、[ListAttribute](ts-container-list.md#属性)、[ListItemAttribute](ts-container-listitem.md#属性)、[ListItemGroupAttribute](ts-container-listitemgroup.md#属性)、[LoadingProgressAttribute](ts-basic-components-loadingprogress.md#属性)、[MarqueeAttribute](ts-basic-components-marquee.md#属性)、[MenuAttribute](ts-basic-components-menu.md#属性)、[MenuItemAttribute](ts-basic-components-menuitem.md#属性)、MenuItemGroupAttribute、[NavDestinationAttribute](ts-basic-components-navdestination.md#属性)、[NavigationAttribute](ts-basic-components-navigation.md#属性)、[NavigatorAttribute](ts-container-navigator.md#属性)、[NavRouterAttribute](ts-basic-components-navrouter.md#属性)、[PanelAttribute](ts-container-panel.md#属性)、[PathAttribute](ts-drawing-components-path.md#属性)、[PatternLockAttribute](ts-basic-components-patternlock.md#属性)、[PolygonAttribute](ts-drawing-components-polygon.md#属性)、[PolylineAttribute](ts-drawing-components-polyline.md#属性)、[ProgressAttribute](ts-basic-components-progress.md#属性)、[QRCodeAttribute](ts-basic-components-qrcode.md#属性)、[RadioAttribute](ts-basic-components-radio.md#属性)、[RatingAttribute](ts-basic-components-rating.md#属性)、[RectAttribute](ts-drawing-components-rect.md#属性)、[RefreshAttribute](ts-container-refresh.md#属性)、[RelativeContainerAttribute](ts-container-relativecontainer.md#属性)、[RichEditorAttribute](ts-basic-components-richeditor.md#属性)、[RichTextAttribute](ts-basic-components-richtext.md#属性)、[RowAttribute](ts-container-row.md#属性)、[RowSplitAttribute](ts-container-rowsplit.md#属性)、[ScrollAttribute](ts-container-scroll.md#属性)、[ScrollBarAttribute](ts-basic-components-scrollbar.md#属性)、[SearchAttribute](ts-basic-components-search.md#属性)、[SelectAttribute](ts-basic-components-select.md#属性)、[ShapeAttribute](ts-drawing-components-shape.md#属性)、[SideBarContainerAttribute](ts-container-sidebarcontainer.md#属性)、[SliderAttribute](ts-basic-components-slider.md#属性)、[SpanAttribute](ts-basic-components-span.md#属性)、[StackAttribute](ts-container-stack.md#属性)、[StepperAttribute](ts-basic-components-stepper.md#属性)、[StepperItemAttribute](ts-basic-components-stepperitem.md#属性)、[SwiperAttribute](ts-container-swiper.md#属性)、[SymbolGlyphAttribute](ts-basic-components-symbolglyph.md#属性)、[TabContentAttribute](ts-container-tabcontent.md#属性)、[TabsAttribute](ts-container-tabs.md#属性)、[TextAttribute](ts-basic-components-text.md#属性)、[TextAreaAttribute](ts-basic-components-textarea.md#属性)、[TextClockAttribute](ts-basic-components-textclock.md#属性)、[TextInputAttribute](ts-basic-components-textinput.md#属性)、[TextPickerAttribute](ts-basic-components-textpicker.md#属性)、[TextTimerAttribute](ts-basic-components-texttimer.md#属性)、[TimePickerAttribute](ts-basic-components-timepicker.md#属性)、[ToggleAttribute](ts-basic-components-toggle.md#属性)、[VideoAttribute](ts-media-components-video.md#属性)、[WaterFlowAttribute](ts-container-waterflow.md#属性)、[XComponentAttribute](ts-basic-components-xcomponent.md#属性)、[ParticleAttribute](ts-particle-animation.md#属性)。

**属性支持范围：**

1. 不支持入参或者返回值为[CustomBuilder](ts-types.md#custombuilder8)的属性。
2. 不支持入参为[modifier](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-user-defined-modifier)类型的属性，具体为以下属性方法：[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)，[drawModifier](ts-universal-attributes-draw-modifier.md)和[gestureModifier](ts-universal-attributes-gesture-modifier.md)。
3. 不支持[animation](ts-animatorproperty.md)属性。
4. 不支持[gesture](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-gesture-events-binding)类型的属性。
5. 不支持[stateStyles](ts-universal-attributes-polymorphic-style.md)属性。
6. 不支持已废弃属性。

不支持或者未实现的属性在使用时会抛出"Method not implemented."、"is not callable"、"Builder is not supported."等异常信息。具体Modifier支持范围同基类属性接口的支持范围，详见表格[Attribute支持范围](ts-universal-attributes-attribute-modifier.md#attribute支持范围)。

## 自定义Modifier

支持设备PhonePC/2in1TabletTVWearable

从API version 12开始，开发者可使用自定义Modifier构建组件并配置属性，通过此自定义的Modifier可调用所封装组件的属性和样式接口。

**自定义Modifier支持范围：**

CommonModifier、ColumnModifier、ColumnSplitModifier、RowModifier、RowSplitModifier、SideBarContainerModifier、BlankModifier、DividerModifier、GridColModifier、GridRowModifier、NavDestinationModifier、NavigatorModifier、StackModifier、NavigationModifier、NavRouterModifier、StepperItemModifier、TabsModifier、GridModifier、GridItemModifier、ListModifier、ListItemModifier、ListItemGroupModifier、ScrollModifier、SwiperModifier、WaterFlowModifier、ButtonModifier、CounterModifier、TextPickerModifier、TimePickerModifier、ToggleModifier、CalendarPickerModifier、CheckboxModifier、CheckboxGroupModifier、DatePickerModifier、RadioModifier、RatingModifier、SelectModifier、SliderModifier、PatternLockModifier、SpanModifier、RichEditorModifier、RefreshModifier、SearchModifier、TextAreaModifier、TextModifier、TextInputModifier、ImageSpanModifier、ImageAnimatorModifier、ImageModifier、VideoModifier、DataPanelModifier、GaugeModifier、LoadingProgressModifier、MarqueeModifier、ProgressModifier、QRCodeModifier、TextClockModifier、TextTimerModifier、LineModifier、PathModifier、PolygonModifier、PolylineModifier、RectModifier、ShapeModifier、AlphabetIndexerModifier、FormComponentModifier、HyperlinkModifier、MenuModifier、MenuItemModifier、PanelModifier、SymbolGlyphModifier、ParticleModifier。

未暴露的组件Modifier可以使用CommonModifier。

**注意事项**

1. 设置自定义Modifier给一个组件，该组件对应属性生效。
2. 自定义Modifier属性值变化，组件对应属性也会变化。自定义Modifier类型为基类，构造的对象为子类对象，使用时要通过as进行类型断言为子类。
3. 一个自定义Modifier设置给两个组件，Modifier属性变化的时候对两个组件同时生效。
4. 一个Modifier设置了属性A和属性B，再设置属性C和属性D，4个属性同时在组件上生效。
5. 自定义Modifier不支持@State标注的状态数据的变化感知，见[示例3（自定义Modifier不支持感知@State装饰的状态数据变化）](ts-universal-attributes-attribute-modifier.md#示例3自定义modifier不支持感知state装饰的状态数据变化)。
6. 多次通过attributeModifier设置属性时，生效的属性为所有属性的并集，相同属性按照设置顺序生效。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（组件绑定Modifier切换背景颜色）

该示例通过Button绑定Modifier实现了点击切换背景颜色的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. // 设置Button组件属性的自定义AttributeModifier
3. class MyButtonModifier implements AttributeModifier<ButtonAttribute> {
4. public isDark: boolean = false;

6. applyNormalAttribute(instance: ButtonAttribute): void {
7. if (this.isDark) {
8. instance.backgroundColor(Color.Black);
9. } else {
10. instance.backgroundColor(Color.Red);
11. }
12. }
13. }

15. @Entry
16. @Component
17. struct attributeDemo {
18. @State modifier: MyButtonModifier = new MyButtonModifier();

20. build() {
21. Row() {
22. Column() {
23. Button("Button")
24. .attributeModifier(this.modifier)
25. .onClick(() => {
26. this.modifier.isDark = !this.modifier.isDark;
27. })
28. }
29. .width('100%')
30. }
31. .height('100%')
32. }
33. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.19770617052478828198591395468062:50001231000000:2800:DE0E9FFFBB68B1538A056A21AA621C744CBC279BF9B1557D7B3E5DECB4FBE0FC.gif)

### 示例2（组件绑定Modifier实现按压态效果）

该示例通过Button绑定Modifier实现了按压态的效果。如果配合状态管理V2使用，详情见：[Modifier与makeObserved](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-migration-application-and-others#modifier)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. // 设置Button组件属性的自定义AttributeModifier
3. class MyButtonModifier implements AttributeModifier<ButtonAttribute> {
4. applyNormalAttribute(instance: ButtonAttribute): void {
5. instance.backgroundColor(Color.Black);
6. }

8. applyPressedAttribute(instance: ButtonAttribute): void {
9. instance.backgroundColor(Color.Red);
10. }
11. }

13. @Entry
14. @Component
15. struct attributePressedDemo {
16. @State modifier: MyButtonModifier = new MyButtonModifier();

18. build() {
19. Row() {
20. Column() {
21. Button("Button")
22. .attributeModifier(this.modifier)
23. }
24. .width('100%')
25. }
26. .height('100%')
27. }
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.08355874500933026712475778330747:50001231000000:2800:CC14A04453BE48B4778ABF97246C217317FA1441C04E3EA036400C50DAA3937E.gif)

### 示例3（自定义Modifier不支持感知@State装饰的状态数据变化）

该示例通过状态数据设置自定义Modifier的宽度，自定义Modifier不支持感知@State装饰的状态数据变化，点击按钮后宽度不发生改变。

收起

自动换行

深色代码主题

复制

```typescript
1. import { CommonModifier } from "@kit.ArkUI";

3. const TEST_TAG : string = "AttributeModifier";
4. // 设置通用组件属性的自定义AttributeModifier
5. class MyModifier extends CommonModifier {
6. applyNormalAttribute(instance: CommonAttribute): void {
7. super.applyNormalAttribute?.(instance);
8. }
9. }

11. @Component
12. struct MyImage1 {
13. @Link modifier: CommonModifier;

15. build() {
16. Image($r("app.media.startIcon")).attributeModifier(this.modifier as MyModifier)
17. }
18. }

20. @Entry
21. @Component
22. struct Index {
23. index: number = 0;
24. @State width1: number = 100;
25. @State height1: number = 100;
26. @State myModifier: CommonModifier = new MyModifier().width(this.width1).height(this.height1).margin(10);

28. build() {
29. Column() {
30. Button($r("app.string.EntryAbility_label"))
31. .margin(10)
32. .onClick(() => {
33. console.info(TEST_TAG, "onClick");
34. this.index++;
35. if (this.index % 2 === 1) {
36. this.width1 = 10;
37. console.info(TEST_TAG, "setGroup1");
38. } else {
39. this.height1 = 10;
40. console.info(TEST_TAG, "setGroup2");
41. }
42. })
43. MyImage1({ modifier: this.myModifier })
44. }
45. .width('100%')
46. }
47. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.42248280696738335892878625960134:50001231000000:2800:44F03E769DF3D997CBEE8EE7C5212B6614816698CBE5173F84A9B2C7D569F5DA.gif)

### 示例4（Modifier和自定义Modifier的属性同时生效）

该示例通过自定义Modifier设置了width和height，点击按钮时设置[borderStyle](ts-appendix-enums.md#borderstyle)和[borderWidth](ts-universal-attributes-border.md#borderwidth)，点击后4个属性同时生效。

收起

自动换行

深色代码主题

复制

```typescript
1. import { CommonModifier } from "@kit.ArkUI";

3. const TEST_TAG: string = "AttributeModifier";

5. // 设置通用组件属性的自定义AttributeModifier
6. class MyModifier extends CommonModifier {
7. applyNormalAttribute(instance: CommonAttribute): void {
8. super.applyNormalAttribute?.(instance);
9. }

11. public setGroup1(): void {
12. this.borderStyle(BorderStyle.Dotted);
13. this.borderWidth(8);
14. }

16. public setGroup2(): void {
17. this.borderStyle(BorderStyle.Dashed);
18. this.borderWidth(8);
19. }
20. }

22. @Component
23. struct MyImage1 {
24. @Link modifier: CommonModifier;

26. build() {
27. Image($r("app.media.startIcon")).attributeModifier(this.modifier as MyModifier)
28. }
29. }

31. @Entry
32. @Component
33. struct Index {
34. @State myModifier: CommonModifier = new MyModifier().width(100).height(100).margin(10);
35. index: number = 0;

37. build() {
38. Column() {
39. Button($r("app.string.EntryAbility_label"))
40. .margin(10)
41. .onClick(() => {
42. console.info(TEST_TAG, "onClick");
43. this.index++;
44. if (this.index % 2 === 1) {
45. (this.myModifier as MyModifier).setGroup1();
46. console.info(TEST_TAG, "setGroup1");
47. } else {
48. (this.myModifier as MyModifier).setGroup2();
49. console.info(TEST_TAG, "setGroup2");
50. }
51. })
52. MyImage1({ modifier: this.myModifier })
53. }
54. .width('100%')
55. }
56. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.75332206557090486467267452317924:50001231000000:2800:6D9BE7C7B1A430BDFA4FAAE64733B6B3DCCAF61755CB4B716E3C10A51BFAAA7E.gif)

### 示例5（组件绑定Modifier获焦样式）

该示例通过Button绑定Modifier实现了组件在获得焦点时的样式效果。点击Button2后，Button会显示获得焦点后的样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // 设置Button组件属性的自定义AttributeModifier
2. class MyButtonModifier implements AttributeModifier<ButtonAttribute> {

4. applyNormalAttribute(instance: ButtonAttribute): void {
5. instance.backgroundColor(Color.Blue);
6. }
7. applyFocusedAttribute(instance: ButtonAttribute): void {
8. instance.backgroundColor(Color.Green);
9. }
10. }

12. @Entry
13. @Component
14. struct attributeDemo {
15. @State modifier: MyButtonModifier = new MyButtonModifier();
16. @State isDisable: boolean = true;

18. build() {
19. Row() {
20. Column() {
21. Button("Button")
22. .attributeModifier(this.modifier)
23. .enabled(this.isDisable)
24. .id("app")
25. Divider().vertical(false).strokeWidth(15).color(Color.Transparent)
26. Button("Button2")
27. .onClick(() => {
28. this.getUIContext().getFocusController().activate(true);
29. this.getUIContext().getFocusController().requestFocus("app");
30. })
31. }
32. .width('100%')
33. }
34. .height('100%')
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.31344283101890791602709748037762:50001231000000:2800:37EB4823D1E33B851C6B55372FF2DA22B200BA504DDA2BE9973C74D9B31DCC0C.gif)

### 示例6（组件绑定Modifier禁用状态的样式）

该示例通过Button绑定Modifier实现了组件禁用时的样式效果。点击Button2后，Button会显示禁用状态的样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // 设置Button组件属性的自定义AttributeModifier
2. class MyButtonModifier implements AttributeModifier<ButtonAttribute> {
3. applyDisabledAttribute(instance: ButtonAttribute): void {
4. instance.width(200);
5. }
6. }

8. @Entry
9. @Component
10. struct attributeDemo {
11. @State modifier: MyButtonModifier = new MyButtonModifier();
12. @State isDisable: boolean = true;

14. build() {
15. Row() {
16. Column() {
17. Button("Button")
18. .attributeModifier(this.modifier)
19. .enabled(this.isDisable)
20. Divider().vertical(false).strokeWidth(15).color(Color.Transparent)
21. Button("Button2")
22. .onClick(() => {
23. this.isDisable = !this.isDisable;
24. })
25. }
26. .width('100%')
27. }
28. .height('100%')
29. }
30. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.39684027225496332260802145047186:50001231000000:2800:9F3C75AD28C8696D3CF8F667999F21FC577B9FB250F9ED288FCC8347FEA9CCB1.gif)

### 示例7（组件绑定Modifier选中状态样式）

该示例通过Radio绑定Modifier实现了展示组件选中时样式的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // 设置Radio组件属性的自定义AttributeModifier
2. class MyRadioModifier implements AttributeModifier<RadioAttribute> {
3. applyNormalAttribute(instance: RadioAttribute): void {
4. instance.backgroundColor(Color.Blue);
5. }
6. applySelectedAttribute(instance: RadioAttribute): void {
7. instance.backgroundColor(Color.Red);
8. instance.borderWidth(2);
9. }
10. }

12. @Entry
13. @Component
14. struct attributeDemo {
15. @State modifier: MyRadioModifier = new MyRadioModifier();
16. @State value: boolean = false;
17. @State value2: boolean = false;

19. build() {
20. Row() {
21. Column() {
22. Radio({ value: 'Radio1', group: 'radioGroup1' })
23. .checked(this.value)
24. .height(50)
25. .width(50)
26. .borderWidth(0)
27. .borderRadius(30)
28. .onClick(() => {
29. this.value = !this.value;
30. })
31. .attributeModifier(this.modifier)
32. }
33. .width('100%')
34. }
35. .height('100%')
36. }
37. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.66664553444575455172843382252373:50001231000000:2800:7A23196FC7ACD23C6F86C87C5597EE198A1F9E38C95DFCE76E4EE5FDB80446D7.gif)

### 示例8（自定义组件绑定Modifier实现按压态效果）

该示例通过Common（自定义）绑定Modifier实现了按压态的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. // 设置自定义组件属性的自定义AttributeModifier
3. class CustomModifier implements AttributeModifier<CommonAttribute> {
4. applyNormalAttribute(instance: CommonAttribute): void {
5. instance.backgroundColor(Color.Blue)
6. }

8. applyPressedAttribute(instance: CommonAttribute): void {
9. instance.backgroundColor(Color.Red)
10. }
11. }

13. @Entry
14. @Component
15. struct attributePressedDemo {
16. @State  modifier: CustomModifier = new CustomModifier()

18. build() {
19. Row() {
20. Column() {
21. ChildComponent()
22. .attributeModifier(this.modifier)
23. }
24. .width('100%')
25. }
26. .height('100%')
27. }
28. }

30. // 自定义组件
31. @Component
32. struct ChildComponent {
33. build() {
34. Text("common").fontColor(Color.Green).fontSize(28).textAlign(TextAlign.Center)
35. .width('35%')
36. .height('10%')
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163805.53431947244509735380533637904650:50001231000000:2800:5FA7E27A3988E5DFFA42B0A2D20ECF09648C3D2724B9EF2070CC31011A2F2948.gif)

## Attribute支持范围

支持设备PhonePC/2in1TabletTVWearable

未在表格中列举的属性默认为支持。

**表1** CommonAttribute属性接口支持例外范围

| 属性 | 支持情况 | 告警信息 | 备注 |
| --- | --- | --- | --- |
| [accessibilityChecked](ts-universal-attributes-accessibility.md#accessibilitychecked13) | 不支持 | is not callable | - |
| [accessibilitySelected](ts-universal-attributes-accessibility.md#accessibilityselected13) | 不支持 | is not callable | - |
| [accessibilityTextHint](ts-universal-attributes-accessibility.md#accessibilitytexthint12) | 不支持 | is not callable | - |
| [accessibilityVirtualNode](ts-universal-attributes-accessibility.md#accessibilityvirtualnode11) | 不支持 | is not callable | 不支持入参为CustomBuilder。 |
| [animation](ts-animatorproperty.md#animation) | 不支持 | Method not implemented. | 不支持animation相关属性。 |
| [attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifiert) | 不支持 | - | attributeModifier不支持嵌套使用，不生效。 |
| [background](ts-universal-attributes-background.md#background10) | 不支持 | Method not implemented. | 不支持入参为CustomBuilder。 |
| [backgroundFilter](ts-universal-attributes-filter-effect.md#backgroundfilter) | 不支持 | is not callable | - |
| [bindContentCover](ts-universal-attributes-modal-transition.md#bindcontentcover) | 不支持 | Method not implemented. | 不支持入参为CustomBuilder。 |
| [bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12) | 不支持 | Method not implemented. | 不支持入参为CustomBuilder。 |
| [bindPopup](ts-universal-attributes-popup.md#bindpopup) | 不支持 | Method not implemented. | 不支持入参为CustomBuilder。 |
| [bindSheet](ts-universal-attributes-sheet-transition.md#bindsheet) | 不支持 | Method not implemented. | 不支持入参为CustomBuilder。 |
| [chainWeight](ts-universal-attributes-location.md#chainweight14) | 不支持 | is not callable | - |
| [compositingFilter](ts-universal-attributes-filter-effect.md#compositingfilter) | 不支持 | is not callable | - |
| [drawModifier](ts-universal-attributes-draw-modifier.md#drawmodifier) | 不支持 | is not callable | 不支持modifier相关的属性。 |
| [foregroundFilter](ts-universal-attributes-filter-effect.md#foregroundfilter) | 不支持 | is not callable | - |
| [freeze](ts-universal-attributes-image-effect.md#freeze18) | 不支持 | is not callable | - |
| [gesture](ts-gesture-settings.md#gesture) | 不支持 | Method not implemented. | 不支持gesture相关的属性。 |
| [gestureModifier](ts-universal-attributes-gesture-modifier.md#gesturemodifier) | 不支持 | is not callable | 不支持modifier相关的属性。 |
| [onAccessibilityHover](ts-universal-accessibility-hover-event.md#onaccessibilityhover) | 不支持 | is not callable | - |
| [onDigitalCrown](ts-universal-events-crown.md#ondigitalcrown) | 不支持 | is not callable. | - |
| [onDragStart](ts-universal-events-drag-drop.md#ondragstart) | 不支持 | Method not implemented. | 不支持返回值为CustomBuilder。 |
| [parallelGesture](ts-gesture-settings.md#parallelgesture) | 不支持 | Method not implemented. | 不支持gesture相关的属性。 |
| [priorityGesture](ts-gesture-settings.md#prioritygesture) | 不支持 | Method not implemented. | 不支持gesture相关的属性。 |
| [reuseId](ts-universal-attributes-reuse-id.md#reuseid) | 不支持 | Method not implemented. | - |
| [stateStyles](ts-universal-attributes-polymorphic-style.md#statestyles) | 不支持 | Method not implemented. | 不支持stateStyles相关的属性。 |
| useSizeTypedeprecated | 不支持 | Method not implemented. | 不支持已废弃属性。 |
| [visualEffect](ts-universal-attributes-filter-effect.md#visualeffect) | 不支持 | is not callable | - |
| [bindMenu](ts-universal-attributes-menu.md#bindmenu11) | 部分支持 | - | 不支持入参为CustomBuilder。 |
| [dragPreview](ts-universal-attributes-drag-drop.md#dragpreview15) | 部分支持 | Builder is not supported. | 不支持入参为CustomBuilder。 |
| [onVisibleAreaChange](ts-universal-component-visible-area-change-event.md#onvisibleareachange) | 部分支持 | Method not implemented. | 从API version 20开始支持。 |
| [onTouchIntercept](ts-universal-attributes-on-touch-intercept.md#ontouchintercept) | 部分支持 | is not callable. | 从API version 20开始支持。 |
| [onPreDrag](ts-universal-events-drag-drop.md#onpredrag12) | 部分支持 | Method not implemented. | 从API version 20开始支持。 |
| [onChildTouchTest](ts-universal-attributes-on-child-touch-test.md#onchildtouchtest11) | 部分支持 | is not callable. | 从API version 20开始支持。 |
