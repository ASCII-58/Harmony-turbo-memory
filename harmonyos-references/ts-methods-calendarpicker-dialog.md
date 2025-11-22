---
title: 日历选择器弹窗 (CalendarPickerDialog)-弹窗-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-calendarpicker-dialog
generated: '2025-10-18 06:35:34'
---

点击日期弹出日历选择器弹窗，可在弹窗内选择日期。

说明

- 该组件从API version 10开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 本模块功能依赖UI的执行上下文，不可在[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的地方使用，参见[UIContext](arkts-apis-uicontext-uicontext.md)说明。
- 本模块不支持深浅色模式热更新，如果需要进行深浅色模式切换，请重新打开弹窗。

## CalendarPickerDialog

支持设备PhonePC/2in1TabletTVWearable

### show

支持设备PhonePC/2in1TabletTVWearable

static show(options?: CalendarDialogOptions): void

定义日历选择器弹窗。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CalendarDialogOptions](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明) | 否 | 配置日历选择器弹窗参数。 |

## CalendarDialogOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

日历选择器弹窗选项。

继承自[CalendarOptions](ts-basic-components-calendarpicker.md#calendaroptions对象说明)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| onAccept | [Callback](ts-types.md#callback12)<Date> | 否 | 是 | 点击弹窗中的“确定”按钮时触发该回调。  回调函数的参数表示选中的日期值。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onCancel | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 点击弹窗中的“取消”按钮时触发该回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onChange | [Callback](ts-types.md#callback12)<Date> | 否 | 是 | 选择弹窗中日期使当前选中项改变时触发该回调。  回调函数的参数表示选中的日期值。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| backgroundColor11+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 弹窗背板颜色。  默认值：Color.Transparent  **说明：**  当设置了backgroundColor为非透明色时，backgroundBlurStyle需要设置为BlurStyle.NONE，否则显示的颜色将不符合预期效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyle11+ | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 弹窗背板模糊材质。  默认值：BlurStyle.COMPONENT_ULTRA_THICK  **说明：**  设置为BlurStyle.NONE即可关闭背景虚化。当设置了backgroundBlurStyle为非NONE值时，则不要设置backgroundColor，否则显示的颜色将不符合预期效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyleOptions19+ | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 是 | 背景模糊效果。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |
| backgroundEffect19+ | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | 是 | 背景效果参数。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |
| acceptButtonStyle12+ | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置确认按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，二者primary字段均配置为true时均不生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| cancelButtonStyle12+ | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置取消按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，二者primary字段均配置为true时均不生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onDidAppear12+ | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗弹出时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange)>>onWillDisappear>>onDidDisappear。  2.在onDidAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。  3.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。  4. 当弹窗入场动效未完成时关闭弹窗，该回调不会触发。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onDidDisappear12+ | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗消失时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange)>>onWillDisappear>>onDidDisappear。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onWillAppear12+ | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗显示动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange)>>onWillDisappear>>onDidDisappear。  2.在onWillAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onWillDisappear12+ | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗退出动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange)>>onWillDisappear>>onDidDisappear。  2.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| shadow12+ | [ShadowOptions](ts-universal-attributes-image-effect.md#shadowoptions对象说明) | [ShadowStyle](ts-universal-attributes-image-effect.md#shadowstyle10枚举说明) | 否 | 是 | 设置弹窗背板的阴影。  当设备为2in1时，默认场景下，获焦时阴影值为ShadowStyle.OUTER_FLOATING_MD，失焦时为ShadowStyle.OUTER_FLOATING_SM。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| enableHoverMode14+ | boolean | 否 | 是 | 是否响应悬停态。  - true：响应悬停态。  - false：不响应悬停态。  默认值：false  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| hoverModeArea14+ | [HoverModeAreaType](ts-universal-attributes-sheet-transition.md#hovermodeareatype14) | 否 | 是 | 悬停态下弹窗默认展示区域。  默认值：HoverModeAreaType.BOTTOM_SCREEN。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| markToday19+ | boolean | 否 | 是 | 设置日历选择器弹窗中系统当前日期是否保持高亮显示。  - true：系统当前日期在日历选择器弹窗内保持高亮显示。  - false：系统当前日期在日历选择器弹窗内不保持高亮显示。  默认值：false  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

说明

在应用窗口缩小过程中，弹窗的宽度会被不断压缩，当缩小到一定程度时会导致其内容无法完整显示，保证CalendarPickerDialog内容能够完整显示的最小窗口宽度为386vp。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置弹窗背板）

该示例通过[CalendarDialogOptions](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)的backgroundColor、backgroundBlurStyle、shadow设置日历选择器弹窗背板。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CalendarPickerDialogExample {
5. private selectedDate: Date = new Date('2024-04-23');

7. build() {
8. Column() {
9. Button("Show CalendarPicker Dialog")
10. .margin(20)
11. .onClick(() => {
12. console.info("CalendarDialog.show");
13. CalendarPickerDialog.show({
14. selected: this.selectedDate,
15. backgroundColor: Color.Gray,
16. backgroundBlurStyle: BlurStyle.NONE,
17. shadow: ShadowStyle.OUTER_FLOATING_SM,
18. onAccept: (value) => {
19. this.selectedDate = value;
20. console.info("calendar onAccept:" + JSON.stringify(value));
21. },
22. onCancel: () => {
23. console.info("calendar onCancel");
24. },
25. onChange: (value) => {
26. console.info("calendar onChange:" + JSON.stringify(value));
27. },
28. onDidAppear: () => {
29. console.info("calendar onDidAppear");
30. },
31. onDidDisappear: () => {
32. console.info("calendar onDidDisappear");
33. },
34. onWillAppear: () => {
35. console.info("calendar onWillAppear");
36. },
37. onWillDisappear: () => {
38. console.info("calendar onWillDisappear");
39. }
40. });
41. })
42. }.width('100%')
43. }
44. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.31924510863215681456588839977173:50001231000000:2800:88270D2A27303D3F863A5F5DA813E7328C478AB3D65CE3472A9F932D828E676C.gif)

### 示例2（自定义按钮样式）

该示例通过配置[CalendarDialogOptions](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)的acceptButtonStyle、cancelButtonStyle实现自定义日历选择器弹窗按钮样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CalendarPickerDialogExample {
5. private selectedDate: Date = new Date();

7. build() {
8. Column() {
9. Button("Show CalendarPicker Dialog")
10. .margin(20)
11. .onClick(() => {
12. console.info("CalendarDialog.show");
13. CalendarPickerDialog.show({
14. selected: this.selectedDate,
15. acceptButtonStyle: {
16. type: ButtonType.Normal,
17. style: ButtonStyleMode.NORMAL,
18. role: ButtonRole.NORMAL,
19. fontColor: 'rgb(81, 81, 216)',
20. fontSize: '26fp',
21. fontWeight: FontWeight.Bolder,
22. fontStyle: FontStyle.Normal,
23. fontFamily: 'sans-serif',
24. backgroundColor: '#A6ACAF',
25. borderRadius: 20
26. },
27. cancelButtonStyle: {
28. type: ButtonType.Normal,
29. style: ButtonStyleMode.NORMAL,
30. role: ButtonRole.NORMAL,
31. fontColor: Color.Blue,
32. fontSize: '16fp',
33. fontWeight: FontWeight.Normal,
34. fontStyle: FontStyle.Italic,
35. fontFamily: 'sans-serif',
36. backgroundColor: '#50182431',
37. borderRadius: 10
38. },
39. onAccept: (value) => {
40. this.selectedDate = value;
41. console.info("calendar onAccept:" + JSON.stringify(value));
42. }
43. });
44. })
45. }.width('100%')
46. }
47. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.98838237475509737439714096774072:50001231000000:2800:4B21E49F7BD7ECAF3896FBDCB9BAFE1932139C3D5DBC7A8DCAB1BBB64B666E2F.png)

### 示例3（悬停态弹窗）

该示例展示了在折叠屏悬停态下设置dialog布局区域的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct CalendarPickerDialogExample {
4. private selectedDate: Date = new Date('2024-04-23');

6. build() {
7. Column() {
8. Button("Show CalendarPicker Dialog")
9. .margin(20)
10. .onClick(() => {
11. console.info("CalendarDialog.show");
12. CalendarPickerDialog.show({
13. selected: this.selectedDate,
14. onAccept: (value) => {
15. console.info("calendar onAccept:" + JSON.stringify(value));
16. },
17. onCancel: () => {
18. console.info("calendar onCancel");
19. },
20. onChange: (value) => {
21. console.info("calendar onChange:" + JSON.stringify(value));
22. },
23. onDidAppear: () => {
24. console.info("calendar onDidAppear");
25. },
26. onDidDisappear: () => {
27. console.info("calendar onDidDisappear");
28. },
29. onWillAppear: () => {
30. console.info("calendar onWillAppear");
31. },
32. onWillDisappear: () => {
33. console.info("calendar onWillDisappear");
34. },
35. enableHoverMode: true,
36. hoverModeArea: HoverModeAreaType.TOP_SCREEN,
37. });
38. })
39. }.width('100%')
40. }
41. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.02137400235674606683249293539736:50001231000000:2800:B85AEB65E71999BFAC658A3C7383379C374D9813C74F06344EB70BB2CAD86284.gif)

### 示例4（设置日期选中态底板样式）

该示例通过[CalendarOptions](ts-basic-components-calendarpicker.md#calendaroptions对象说明)的hintRadius设置日期选中态底板样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CalendarPickerDialogExample {
5. private selectedDate: Date = new Date('2024-04-23');

7. build() {
8. Column() {
9. Button("Show CalendarPicker Dialog")
10. .margin(20)
11. .onClick(() => {
12. console.info("CalendarDialog.show");
13. CalendarPickerDialog.show({
14. selected: this.selectedDate,
15. hintRadius: 1,
16. onAccept: (value) => {
17. this.selectedDate = value;
18. console.info("calendar onAccept:" + JSON.stringify(value));
19. }
20. });
21. })
22. }.width('100%')
23. }
24. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.74861716885934885265137974510962:50001231000000:2800:B3C39EE6850A20FC5CBEAA6C00137A92360C6CB2F380E8263E7EA0B7F48A8184.png)

### 示例5（设置开始日期和结束日期）

该示例通过[CalendarOptions](ts-basic-components-calendarpicker.md#calendaroptions对象说明)的start和end设置日历选择器弹窗的开始日期和结束日期。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CalendarPickerDialogExample {
5. private selectedDate: Date = new Date('2025-01-01');
6. private startDate: Date = new Date('2024-01-10');
7. private endDate: Date = new Date('2025-1-10');

9. build() {
10. Column() {
11. Text('月历日期选择器').fontSize(30)
12. Button("Show CalendarPicker Dialog")
13. .margin(20)
14. .onClick(() => {
15. console.info("CalendarDialog.show");
16. CalendarPickerDialog.show({
17. start: this.startDate,
18. end: this.endDate,
19. selected: this.selectedDate,
20. });
21. })
22. }.width('100%').margin({ top: 350 })
23. }
24. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.71923515115047014616106178295615:50001231000000:2800:EB92EB7BB156855FA106A408A16B8A77E1CE5A5BCC0092DA57D70CE9DA20AFD1.gif)

### 示例6（设置系统当前日期在日历选择器弹窗内保持高亮显示，并设置禁用日期区间）

该示例通过配置[CalendarDialogOptions](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)的markToday，使系统当前日期在日历选择器弹窗内保持高亮显示，并通过配置[CalendarOptions](ts-basic-components-calendarpicker.md#calendaroptions对象说明)的disabledDateRange设置禁用的日期区间。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CalendarPickerExample {
5. private disabledDateRange: DateRange[] = [
6. { start: new Date('2025-01-01'), end: new Date('2025-01-02') },
7. { start: new Date('2025-01-09'), end: new Date('2025-01-10') },
8. { start: new Date('2025-01-15'), end: new Date('2025-01-16') },
9. { start: new Date('2025-01-19'), end: new Date('2025-01-19') },
10. { start: new Date('2025-01-22'), end: new Date('2025-01-25') }
11. ];

13. build() {
14. Column() {
15. Button("Show CalendarPicker Dialog")
16. .margin(20)
17. .onClick(() => {
18. console.info("CalendarDialog.show");
19. CalendarPickerDialog.show({ markToday: true, disabledDateRange: this.disabledDateRange });
20. })
21. }.width('100%').margin({ top: 350 })
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163549.76352582446195283462811853081690:50001231000000:2800:33D9BEA9B1856A5DC4EE87B3847049F7138B5FD98BCF6DD29FBDF525041EF3D1.gif)

### 示例7（自定义背景模糊效果参数）

从API version 19开始，该示例通过配置[backgroundBlurStyleOptions](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)，实现自定义背景模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct CalendarPickerDialogExample {
4. private selectedDate: Date = new Date('2025-08-05');

6. build() {
7. Stack({ alignContent: Alignment.Top }) {
8. Image($r('app.media.bg'))
9. Column() {
10. Button("Show CalendarPicker Dialog")
11. .margin(20)
12. .onClick(() => {
13. CalendarPickerDialog.show({
14. selected: this.selectedDate,
15. hintRadius: 1,
16. backgroundColor: undefined,
17. backgroundBlurStyle: BlurStyle.Thin,
18. backgroundBlurStyleOptions: {
19. colorMode: ThemeColorMode.LIGHT,
20. adaptiveColor: AdaptiveColor.AVERAGE,
21. scale: 1,
22. blurOptions: { grayscale: [20, 20] },
23. },
24. });
25. })
26. }.width('100%')
27. }
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163550.29991599360932242256968067055152:50001231000000:2800:D423483C3CE7EBA785CDF24FC4E91751EFC7334912E1AA1271800832354F94BB.png)

### 示例8（自定义背景效果参数）

从API version 19开始，该示例通过配置[backgroundEffect](ts-methods-calendarpicker-dialog.md#calendardialogoptions对象说明)，实现自定义背景效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct CalendarPickerDialogExample {
4. private selectedDate: Date = new Date('2025-08-05');

6. build() {
7. Stack({ alignContent: Alignment.Top }) {
8. Image($r('app.media.bg'))
9. Column() {
10. Button("Show CalendarPicker Dialog")
11. .margin(20)
12. .onClick(() => {
13. CalendarPickerDialog.show({
14. selected: this.selectedDate,
15. hintRadius: 1,
16. backgroundColor: undefined,
17. backgroundBlurStyle: BlurStyle.Thin,
18. backgroundEffect: {
19. radius: 60,
20. saturation: 0,
21. brightness: 1,
22. color: Color.White,
23. blurOptions: { grayscale: [20, 20] }
24. },
25. });
26. })
27. }.width('100%')
28. }
29. }
30. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163550.71007621467796236808883492962390:50001231000000:2800:EBC5222E04314EDFF97063C412FC79DE61BC85C5585D72E6CAEAD2304BE7B554.png)
