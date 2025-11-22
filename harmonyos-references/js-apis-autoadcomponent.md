---
title: '@ohos.advertising.AutoAdComponent (轮播广告展示组件)-ArkTS组件-Ads Kit（广告服务）-应用服务 -
  华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-autoadcomponent
generated: '2025-10-18 16:59:41'
---

本模块提供展示轮播广告的能力。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { AutoAdComponent }
from '@kit.AdsKit';
```

## AutoAdComponent

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. AutoAdComponent({
2. adParam: advertising.AdRequestParams,
3. adOptions: advertising.AdOptions,
4. displayOptions: advertising.AdDisplayOptions,
5. interactionListener: advertising.AdInteractionListener
6. })
```

**装饰器类型：**@Component

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Advertising.Ads

**参数：**

| **参数名** | **类型** | 必填 | **装饰器类型** | 说明 |
| --- | --- | --- | --- | --- |
| adParam | advertising.[AdRequestParams](js-apis-advertising.md#adrequestparams) | 是 | - | 广告请求参数。 |
| adOptions | advertising.[AdOptions](js-apis-advertising.md#adoptions) | 是 | - | 广告配置参数。 |
| displayOptions | advertising.[AdDisplayOptions](js-apis-advertising.md#addisplayoptions) | 是 | - | 广告展示参数。 |
| interactionListener | advertising.[AdInteractionListener](js-apis-advertising.md#adinteractionlistener) | 是 | - | 广告状态变化回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { advertising, AutoAdComponent } from '@kit.AdsKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. @Entry
5. @Component
6. struct Index {
7. // 广告请求参数
8. private adRequestParams: advertising.AdRequestParams = {
9. // 广告位ID
10. adId: 'testw6vs28auh3',
11. // 广告类型
12. adType: 8
13. };
14. // 广告配置参数
15. private adOptions: advertising.AdOptions = {};
16. // 广告展示参数
17. private adDisplayOptions: advertising.AdDisplayOptions = {
18. // 广告轮播的时间间隔，单位ms，取值范围[30000, 120000]
19. refreshTime: 30000
20. };

22. build() {
23. Column() {
24. AutoAdComponent({
25. adParam: this.adRequestParams,
26. adOptions: this.adOptions,
27. displayOptions: this.adDisplayOptions,
28. interactionListener: {
29. onStatusChanged: (status: string, ad: advertising.Advertisement, data: string) => {
30. switch (status) {
31. case 'onAdOpen':
32. hilog.info(0x0000, 'testTag', 'onAdOpen');
33. break;
34. case 'onAdClick':
35. hilog.info(0x0000, 'testTag', 'onAdClick');
36. break;
37. case 'onAdClose':
38. hilog.info(0x0000, 'testTag', 'onAdClose');
39. break;
40. }
41. }
42. }
43. })
44. .width('100%')
45. .height('100%')
46. }
47. .width('100%')
48. .height('100%')
49. }
50. }
```

### build

支持设备PhonePC/2in1Tablet

build(): void

用于创建AutoAdComponent对象的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Advertising.Ads
