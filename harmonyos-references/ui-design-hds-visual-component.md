---
title: HdsVisualComponent-ArkTS组件-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hds-visual-component
generated: '2025-10-18 10:59:41'
---

HdsVisualComponent组件承载复杂视效实现，应用开发者通过HdsVisualComponent选择具体视效场景完成复杂视效的开发。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsVisualComponent, HdsSceneController, HdsSceneType, HdsVisualComponentAttribute, hdsEffect }
from '@kit.UIDesignKit';
```

## 子组件

支持设备PhonePC/2in1TabletTV

无

## 接口

支持设备PhonePC/2in1TabletTV

HdsVisualComponent()

创建HdsVisualComponent通用视效组件。

**系统能力****：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

## 属性

支持设备PhonePC/2in1TabletTV

除支持[通用属性](ts-component-general-attributes.md)，还支持以下属性：

#### scene

scene(sceneType: HdsSceneType, controller: HdsSceneController, callback?: HdsSceneFinishCallback, frameRateRange?: hdsEffect.ExpectedFrameRateRange)

设置视效场景

**系统能力****：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sceneType | [HdsSceneType](ui-design-hds-visual-component.md#section92774418495) | 是 | 视效场景类型。 |
| controller | [HdsSceneController](ui-design-hds-visual-component.md#section19696213112) | 是 | 视效场景控制器。 |
| callback | [HdsSceneFinishCallback](ui-design-hds-visual-component.md#section010418487170) | 否 | 视效场景结束回调。 |
| frameRateRange | hdsEffect.[ExpectedFrameRateRange](ui-design-hdseffect.md#section19809172171211) | 否 | 视效场景帧率配置。 |

## 事件

支持设备PhonePC/2in1TabletTV

支持[通用事件](ts-component-general-events.md)。

## HdsSceneType

支持设备PhonePC/2in1TabletTV

视效场景。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 名称 | 值 | **说明** |
| --- | --- | --- |
| DUAL_EDGE_FLOW_LIGHT_WITH_BACKGROUND_MASK | 0 | 自带背景的双边流光。  说明  该场景在TV中无效果，在其他设备类型中可正常显示。 |

## HdsSceneFinishCallback

支持设备PhonePC/2in1TabletTV

type HdsSceneFinishCallback = () => void

场景视效结束回调函数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

## HdsSceneController

支持设备PhonePC/2in1TabletTV

场景控制器。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### constructor

支持设备PhonePC/2in1TabletTV

constructor()

HdsSceneController的构造函数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### start

支持设备PhonePC/2in1TabletTV

start(): void

开始视效场景。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### pause

支持设备PhonePC/2in1TabletTV

pause(): void

暂停视效场景。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### resume

支持设备PhonePC/2in1TabletTV

resume(): void

恢复视效场景。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### stop

支持设备PhonePC/2in1TabletTV

stop(): void

停止视效场景。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### setSceneParams

支持设备PhonePC/2in1TabletTV

setSceneParams(params: SceneParams): HdsSceneController

设置场景参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [SceneParams](ui-design-hds-visual-component.md#section1636545113020) | 是 | 场景参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [HdsSceneController](ui-design-hds-visual-component.md#section19696213112) | 返回[HdsSceneController](ui-design-hds-visual-component.md#section19696213112)对象。 |

## SceneParams

支持设备PhonePC/2in1TabletTV

type SceneParams = DualEdgeFlowLightWithMaskParam

场景视效参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 类型 | 说明 |
| --- | --- |
| [DualEdgeFlowLightWithMaskParam](ui-design-hds-visual-component.md#section12461104631817) | 双边边缘流光视效参数。 |

## DualEdgeFlowLightWithMaskParam

支持设备PhonePC/2in1TabletTV

双边边缘流光视效参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| backgroundMaskColors | Array<[ResourceColor](ts-types.md#resourcecolor)> | 否 | 否 | 背景蒙层颜色数组。 |
| firstEdgeFlowLight | hdsEffect.[EdgeFlowLightParam](ui-design-hdseffect.md#section63471415181915) | 否 | 否 | 第一条流光参数配置。 |
| secondEdgeFlowLight | hdsEffect.[EdgeFlowLightParam](ui-design-hdseffect.md#section63471415181915) | 否 | 否 | 第二条流光参数配置。 |

## 示例

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsVisualComponent, HdsSceneController, HdsSceneType, HdsVisualComponentAttribute } from '@kit.UIDesignKit';

3. @Entry
4. @Component
5. struct EdgeFlowLightVisualComponent {
6. @State sceneController: HdsSceneController = new HdsSceneController()
7. .setSceneParams({
8. backgroundMaskColors: [Color.Green, Color.Red],
9. firstEdgeFlowLight: {
10. startPos: 0,
11. endPos: 0.5,
12. color: Color.Red
13. },
14. secondEdgeFlowLight: {
15. startPos: 0,
16. endPos: -0.5,
17. color: Color.Green
18. }
19. })

21. build() {
22. Stack() {
23. HdsVisualComponent()
24. .scene(HdsSceneType.DUAL_EDGE_FLOW_LIGHT_WITH_BACKGROUND_MASK, this.sceneController, () => {
25. console.info('Succeeded in finishing');
26. })
27. .width('100%')
28. .height('50%')
29. }
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163408.62588211420675680714654906481658:50001231000000:2800:5CA46A391463A6CBF09DD0E04B64C7619B8966506F9CF6688DC69E2BE3188416.gif "点击放大")
