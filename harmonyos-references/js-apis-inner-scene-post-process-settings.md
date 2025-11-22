---
title: ScenePostProcessSettings-graphics3d-ArkTS API-ArkGraphics 3D（方舟3D图形）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-scene-post-process-settings
generated: '2025-10-18 15:58:07'
---

本模块提供3D图形中的色调映射等图像后处理方法。

说明

- 本模块首批接口从API version 12开始支持，后续版本的新增接口，采用上角标标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { ToneMappingType, ToneMappingSettings, BloomSettings, PostProcessSettings }
from '@kit.ArkGraphics3D';
```

## ToneMappingType

支持设备PhonePC/2in1TabletTVWearable

色调映射类型枚举。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ACES | 0 | ACES类型。 |
| ACES_2020 | 1 | ACES_2020类型。 |
| FILMIC | 2 | FILMIC类型。 |

## ToneMappingSettings

支持设备PhonePC/2in1TabletTVWearable

色调映射设置接口。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [ToneMappingType](js-apis-inner-scene-post-process-settings.md#tonemappingtype) | 否 | 是 | 色调映射类型，默认值为undefined。 |
| exposure | number | 否 | 是 | 曝光度，取值大于0，默认值为undefined。 |

## BloomSettings18+

支持设备PhonePC/2in1TabletTVWearable

泛光设置接口。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| thresholdHard | number | 否 | 是 | 硬阈值，取值范围是非负数，默认值为1.0。 |
| thresholdSoft | number | 否 | 是 | 软阈值，取值范围是非负数，默认值为2.0。 |
| scaleFactor | number | 否 | 是 | 缩放因子，取值范围大于0，默认值为1.0。 |
| scatter | number | 否 | 是 | 扩散量，取值范围大于0，默认值为1.0。 |

## PostProcessSettings

支持设备PhonePC/2in1TabletTVWearable

后处理设置。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| toneMapping | [ToneMappingSettings](js-apis-inner-scene-post-process-settings.md#tonemappingsettings) | 否 | 是 | 色调映射，默认值为undefined。 |
| bloom18+ | [BloomSettings](js-apis-inner-scene-post-process-settings.md#bloomsettings18) | 否 | 是 | 泛光，默认值为undefined。 |
