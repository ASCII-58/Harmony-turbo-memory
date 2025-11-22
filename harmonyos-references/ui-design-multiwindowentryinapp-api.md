---
title: MultiWindowEntryInAPP-ArkTS组件-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-multiwindowentryinapp-api
generated: '2025-10-18 10:59:47'
---

说明

依赖全景多窗特性，只有当前设备及屏幕状态支持全景多窗，才支持设置此功能。目前支持全景多窗的设备形态有：

- 双折叠：展开态。
- 三折叠：双屏态，三屏态的横屏态。
- 平板：横屏态。

对于不支持的设备形态，该组件不可交互，不响应点击事件。

MultiWindowEntryInAPP组件承载单应用多窗口并行逻辑的实现，应用开发者结合本应用业务特点，通过MultiWindowEntryInAPP实现一个应用多个窗口任务并行场景的开发。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { MultiWindowEntryInAPP, MultiWindowEntryInAPPParams, MultiWindowEntryInAPPAttribute, MultiWindowEntryInAPPIconOptions, MultiWindowEntryInAPPSubtitleOptions }
from '@kit.UIDesignKit';
```

## 子组件

支持设备PhoneTablet

无

## 接口

支持设备PhoneTablet

MultiWindowEntryInAPP(params: MultiWindowEntryInAPPParams)

创建应用内多窗组件接口。

**系统能力****：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [MultiWindowEntryInAPPParams](ui-design-multiwindowentryinapp-api.md#section1967092315545) | 是 | 应用内多窗组件参数。 |

## MultiWindowEntryInAPPParams

支持设备PhoneTablet

MultiWindowEntryInAPP组件参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 否 | 否 | 要启动窗口的参数，有以下要求：  1. 必填字段：abilityName, moduleName和bundleName；  2. 应用限制：所有指定的名称（abilityName, moduleName 和bundleName）必须属于当前应用；  3. 跨应用限制：多窗口功能不支持跨应用的能力。 |
| isShowSubtitle | boolean | 否 | 是 | 是否显示组件文本标题。  true：显示默认文本标题。  false：不显示默认文本标题。  默认值：false。 |
| multiWindowEntryInAPPStyle | [MultiWindowEntryInAPPStyle](ui-design-multiwindowentryinapp-api.md#section126113816421) | 否 | 是 | 组件风格参数。 |

## MultiWindowEntryInAPPStyle

支持设备PhoneTablet

MultiWindowEntryInAPP组件风格参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| iconOptions | [MultiWindowEntryInAPPIconOptions](ui-design-multiwindowentryinapp-api.md#section754554610522) | 否 | 是 | 组件图标参数。 |
| subtitleOptions | [MultiWindowEntryInAPPSubtitleOptions](ui-design-multiwindowentryinapp-api.md#section15788112816535) | 否 | 是 | 组件文本标题参数。 |

## MultiWindowEntryInAPPIconOptions

支持设备PhoneTablet

MultiWindowEntryInAPP组件图标参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| iconColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 组件图标颜色。  默认值：$r('sys.color.font_primary')。 |
| iconWeight | number | [FontWeight](ts-appendix-enums.md#fontweight) | string | 否 | 是 | 组件图标粗细。  默认值：400。  说明  - number类型取值[100,900]，取值间隔为100，默认为400，取值越大，字体越粗。 - string类型仅支持number类型取值的字符串形式，例如“400”，以及“Bold”、“Bolder”、“Lighter”、“Regular” 、“Medium”分别对应FontWeight中相应的枚举值。 |
| iconSize | number | string | [Resource](ts-types.md#resource) | 否 | 是 | 组件图标尺寸。  默认值：24\*24 vp。  说明  暂不支持百分比。 |
| backgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 组件背景颜色。  默认值：$r('sys.color.comp_background_tertiary')。 |

## MultiWindowEntryInAPPSubtitleOptions

支持设备PhoneTablet

MultiWindowEntryInAPP组件标题文本参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| modifier | [TextModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否 | 是 | 组件文本标题修改器。 |

## 属性

支持设备PhoneTablet

支持大部分[通用属性](ts-component-general-attributes.md)。

说明

width、height、size属性暂不支持百分比。

该组件暂不支持accessibilityDescription、accessibilityText属性。

## 事件

支持设备PhoneTablet

支持大部分[通用事件](ts-component-general-events.md)。

说明

该组件暂不支持onClick事件，如要监听点击请使用onTouch事件。

## 示例

支持设备PhoneTablet

集成应用内多窗组件，用户点击按钮后可与应用内的其他UIAbility组成分屏或进入全景多窗。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. MultiWindowEntryInAPP,
3. MultiWindowEntryInAPPAttribute,
4. } from '@kit.UIDesignKit';
5. import { Want } from '@kit.AbilityKit';
6. import { TextModifier }  from '@kit.ArkUI';

8. @Entry
9. @Component
10. struct MultiWindowEntryInAPPTest {
11. @State textModifier: TextModifier = new TextModifier();
12. private want: Want = {
13. // 修改为当前应用的bundleName、moduleName、abilityName，启动应用内的UIAbility
14. bundleName: "com.example.myapplication",
15. moduleName: "entry",
16. abilityName: "FuncAbility",
17. };

19. build() {
20. Row() {
21. MultiWindowEntryInAPP({
22. want: this.want, isShowSubtitle: true, multiWindowEntryInAPPStyle: {
23. iconOptions: {
24. iconSize: 24,
25. iconColor: $r('sys.color.font_primary'),
26. iconWeight: FontWeight.Normal,
27. backgroundColor: $r('sys.color.comp_background_tertiary')
28. },
29. subtitleOptions: {
30. modifier: this.textModifier.fontColor(Color.Black)
31. }
32. }
33. })
34. .size({ width: 48, height: 48 })
35. .position({ x: 400, y: 30 })
36. }
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163410.22298209539321607504785829897100:50001231000000:2800:A683AA51810CE4A178B53BFE2B048ABD4A3EBF2FCF2E90E2B5B35206DF3980D6.jpg "点击放大")
