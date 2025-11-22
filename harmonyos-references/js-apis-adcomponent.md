---
title: '@ohos.advertising.AdComponent (广告展示组件)-ArkTS组件-Ads Kit（广告服务）-应用服务 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-adcomponent
generated: '2025-10-18 16:59:08'
---

本模块提供展示广告的能力，覆盖了原生、贴片、开屏等广告样式。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { AdComponent }
from '@kit.AdsKit';
```

## AdComponent

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. AdComponent({
2. ads: advertising.Advertisement[],
3. displayOptions: advertising.AdDisplayOptions,
4. interactionListener: advertising.AdInteractionListener,
5. @BuilderParam adRenderer?: () => void,
6. @Prop rollPlayState?: number
7. })
```

**装饰器类型：**@Component

**系统能力：** SystemCapability.Advertising.Ads

**参数：**

| **参数名** | **类型** | 必填 | **装饰器类型** | 说明 |
| --- | --- | --- | --- | --- |
| ads | advertising.[Advertisement](js-apis-advertising.md#advertisement)[] | 是 | - | 广告对象数组。  注意  非贴片广告类型，组件只展示数组第一个数据。  **元服务API：**从API version 12开始，该接口支持在元服务中使用。 |
| displayOptions | advertising.[AdDisplayOptions](js-apis-advertising.md#addisplayoptions) | 是 | - | 广告展示参数。  **元服务API：**从API version 12开始，该接口支持在元服务中使用。 |
| interactionListener | advertising.[AdInteractionListener](js-apis-advertising.md#adinteractionlistener) | 是 | - | 广告状态变化回调。  **元服务API：**从API version 12开始，该接口支持在元服务中使用。 |
| adRenderer12+ | () => void | 否 | @BuilderParam | 应用自渲染广告样式。应用自渲染广告样式为受限使用能力，具体请前往[流量变现官网客服支持](https://developer.huawei.com/consumer/cn/doc/monetize/kefuzhichi-0000001104461922)进行咨询。  **元服务API：**从API version 20开始，该接口支持在元服务中使用。 |
| rollPlayState15+ | number | 否 | @Prop | 用于对外提供贴片广告播放状态，设置1为播放，2为暂停，默认值为2，其他值为非法值，不改变之前的播放状态。在贴片广告所在页面需要通过@State关联属性，使用方法参考[示例代码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ads-publisher-service-roll#section231103013613)。  **元服务API：**从API version 20开始，该接口支持在元服务中使用。 |

说明

为了保证广告能正确展示，该接口必须和请求广告接口配套使用。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { AdComponent, advertising } from '@kit.AdsKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. @Entry
5. @Component
6. struct Index {
7. // 请求到的广告内容
8. private ads: advertising.Advertisement[] = [];
9. // 广告展示参数
10. private adDisplayOptions: advertising.AdDisplayOptions = {};

12. build() {
13. Column() {
14. AdComponent({
15. ads: this.ads,
16. displayOptions: this.adDisplayOptions,
17. interactionListener: {
18. onStatusChanged: (status: string, ad: advertising.Advertisement, data: string) => {
19. switch (status) {
20. case 'onAdOpen':
21. hilog.info(0x0000, 'testTag', 'onAdOpen');
22. break;
23. case 'onAdClick':
24. hilog.info(0x0000, 'testTag', 'onAdClick');
25. break;
26. case 'onAdClose':
27. hilog.info(0x0000, 'testTag', 'onAdClose');
28. break;
29. }
30. }
31. }
32. })
33. .width('100%')
34. .height('100%')
35. }
36. .width('100%')
37. .height('100%')
38. }
39. }
```

### build

支持设备PhonePC/2in1Tablet

build(): void

用于创建AdComponent对象的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Advertising.Ads
