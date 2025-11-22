---
title: '@system.configuration (应用配置)-已停止维护的接口-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-configuration
generated: '2025-10-18 04:17:17'
---

说明

- 从API Version 7 开始，该接口不再维护，推荐使用新接口[@ohos.i18n](js-apis-i18n.md)和[@ohos.intl](js-apis-intl.md)。
- 本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import Configuration from '@system.configuration';
```

## configuration.getLocale

支持设备PhonePC/2in1TabletTVWearableLite Wearable

static getLocale(): LocaleResponse

获取应用当前的语言和地区。默认与系统的语言和地区同步。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Lite

**返回值：**

| 类型 | 说明 |
| --- | --- |
| LocaleResponse | 应用当前Locale相关信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. export default {
2. getLocale() {
3. const localeInfo = configuration.getLocale();
4. console.info(localeInfo.language);
5. }
6. }
```

## LocaleResponse

支持设备PhonePC/2in1TabletTVWearableLite Wearable

表示应用当前Locale的属性。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Lite

| 名称 | 类型 | 可读 | 可写 | 说明 |
| --- | --- | --- | --- | --- |
| language | string | 是 | 否 | 语言。例如：zh。 |
| countryOrRegion | string | 是 | 否 | 国家或地区。例如：CN。 |
| dir | string | 是 | 否 | 文字布局方向。取值范围：  - ltr：从左到右。  - rtl：从右到左。 |
