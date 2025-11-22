---
title: '@ohos.mediaquery (媒体查询)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-mediaquery
generated: '2025-10-18 03:58:36'
---

提供根据不同媒体类型定义不同的样式。

说明

- 本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 该模块不支持在[UIAbility](js-apis-app-ability-uiability.md)的文件声明处使用，即不能在UIAbility的生命周期中调用，需要在创建组件实例后使用。
- 本模块功能依赖UI的执行上下文，不可在[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的地方使用，参见[UIContext](arkts-apis-uicontext-uicontext.md)说明。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { mediaquery }
from '@kit.ArkUI';
```

## mediaquery.matchMediaSync(deprecated)

支持设备PhonePC/2in1TabletTVWearable

matchMediaSync(condition: string): MediaQueryListener

设置媒体查询的查询条件，并返回对应的监听句柄。

说明

- 从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getMediaQuery](arkts-apis-uicontext-uicontext.md#getmediaquery)获取[MediaQuery](arkts-apis-uicontext-mediaquery.md)对象，再通过此对象调用替代方法[matchMediaSync](arkts-apis-uicontext-mediaquery.md#matchmediasync)。
- 从API version 10开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getMediaQuery](arkts-apis-uicontext-uicontext.md#getmediaquery)方法获取当前UI上下文关联的[MediaQuery](arkts-apis-uicontext-mediaquery.md)对象。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| condition | string | 是 | 媒体事件的匹配条件，具体可参考[媒体查询语法规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-media-query#语法规则)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [MediaQueryListener](js-apis-mediaquery.md#mediaquerylistener) | 媒体事件监听句柄，用于注册和去注册监听回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { mediaquery } from '@kit.ArkUI';

3. let listener: mediaquery.MediaQueryListener = mediaquery.matchMediaSync('(orientation: landscape)'); //监听横屏事件
```

## MediaQueryListener

支持设备PhonePC/2in1TabletTVWearable

媒体查询的句柄，并包含了申请句柄时的首次查询结果。媒体查询根据设置的条件语句，比如'(width <= 600vp)'，比较系统信息，若首次查询时相关信息未初始化，matches返回false。

继承自[MediaQueryResult](js-apis-mediaquery.md#mediaqueryresult)。

**卡片能力：** 从API version 12开始，该类型支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### on('change')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'change', callback: Callback<MediaQueryResult>): void

通过句柄向对应的查询条件注册回调，当媒体属性发生变更时会触发该回调。

说明

注册的回调中不允许进一步调用on或off。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 必须填写字符串'change'。 |
| callback | Callback<[MediaQueryResult](js-apis-mediaquery.md#mediaqueryresult)> | 是 | 向媒体查询注册的回调。 |

**示例：**

详见[off示例](js-apis-mediaquery.md#offchange)。

### off('change')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'change', callback?: Callback<MediaQueryResult>): void

通过句柄向对应的查询条件取消注册回调，当媒体属性发生变更时不再触发指定的回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 必须填写字符串'change'。 |
| callback | Callback<[MediaQueryResult](js-apis-mediaquery.md#mediaqueryresult)> | 否 | 需要去注册的回调，如果参数缺省则去注册该句柄下所有的回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { mediaquery } from '@kit.ArkUI';

3. let listener: mediaquery.MediaQueryListener = mediaquery.matchMediaSync('(orientation: landscape)'); //监听横屏事件
4. function onPortrait(mediaQueryResult:mediaquery.MediaQueryResult) {
5. if (mediaQueryResult.matches) {
6. // do something here
7. } else {
8. // do something here
9. }
10. }
11. listener.on('change', onPortrait) // 注册回调
12. listener.off('change', onPortrait) // 去取消注册回调
```

## MediaQueryResult

支持设备PhonePC/2in1TabletTVWearable

用于执行媒体查询操作。

**卡片能力：** 从API version 12开始，该类型支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| matches | boolean | 是 | 否 | 是否符合匹配条件。true表示满足查询条件，false表示不满足查询条件。 |
| media | string | 是 | 否 | 媒体事件的匹配条件。 |

### 示例

说明

推荐通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getMediaQuery](arkts-apis-uicontext-uicontext.md#getmediaquery)方法获取当前UI上下文关联的[MediaQuery](arkts-apis-uicontext-mediaquery.md)对象。

收起

自动换行

深色代码主题

复制

```typescript
1. import { mediaquery }
from '@kit.ArkUI';
3. @Entry
4. @Component
5. struct MediaQueryExample {
6. @State color: string = '#DB7093'
7. @State text: string = 'Portrait'
8. listener: mediaquery.MediaQueryListener = this.getUIContext().getMediaQuery().matchMediaSync('(orientation: landscape)');
//监听横屏事件，mediaquery.matchMediaSync接口已废弃，建议使用this.getUIContext().getMediaQuery().matchMediaSync()来获取

10. onPortrait(mediaQueryResult:mediaquery.MediaQueryResult) {

11. if (mediaQueryResult.matches) {

12. this.color = '#FFD700'
13. this.text = 'Landscape'
14. }
else {
15. this.color = '#DB7093'
16. this.text = 'Portrait'
17. }
18. }
20. aboutToAppear() {

21. let portraitFunc = (mediaQueryResult: mediaquery.MediaQueryResult): void => this.onPortrait(mediaQueryResult)
22. // 绑定回调函数
23. this.listener.on('change', portraitFunc);
24. }
26. aboutToDisappear() {

27. // 解绑listener中注册的回调函数
28. this.listener.off('change');
29. }
31. build() {

32. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }
) {

33. Text(this.text).fontSize(24).fontColor(this.color)
34. }
35. .width('100%').height('100%')
36. }
37. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163735.05082411617166005052409302742015:50001231000000:2800:98ABFA0104C1B37432FFF512C6D4FAA60707E609ED42E69AC99F29CE405C76B3.png)
