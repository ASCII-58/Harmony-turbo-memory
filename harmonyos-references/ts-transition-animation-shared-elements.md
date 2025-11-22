---
title: 共享元素转场 (sharedTransition)-动画-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-transition-animation-shared-elements
generated: '2025-10-18 06:30:39'
---

可以通过设置组件的 sharedTransition 属性将该元素标记为共享元素并设置对应的共享元素转场动效。sharedTransition仅发生在页面路由（router）跳转时。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## sharedTransition

支持设备PhonePC/2in1TabletTVWearable

sharedTransition(id: string, options?: sharedTransitionOptions): T

设置共享元素转场动效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 两个页面中id值相同且不为空字符串的组件即为共享元素，在页面转场时可显示共享元素转场动效。 |
| options | [sharedTransitionOptions](ts-transition-animation-shared-elements.md#sharedtransitionoptions) | 否 | 共享元素转场动画参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

type为SharedTransitionEffectType.Exchange时motionPath才会生效。

type为SharedTransitionEffectType.Exchange时，效果为对匹配的共享元素产生位置、大小的过渡（可通过配置组件的border观察），不支持内容的过渡效果。例如，Text组件在两个页面上使用不同的fontSize属性值，即绘制内容有大小差异，在sharedTransition动画结束后的最后一帧，Text的fontSize效果会突变为跳转目标页fontSize的效果。

## sharedTransitionOptions

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| duration | number | 否 | 是 | 描述共享元素转场动效播放时长。  默认值：1000。  单位：毫秒。  取值范围：[0, +∞)。 |
| curve | [Curve](ts-appendix-enums.md#curve) | string | [ICurve](js-apis-curve.md#icurve9) | 否 | 是 | 动画曲线。  推荐以Curve或ICurve形式指定。  当类型为string时，为动画插值曲线，取值参考[AnimateParam](ts-explicit-animation.md#animateparam对象说明)的curve参数。  默认值：Curve.Linear |
| delay | number | 否 | 是 | 延迟播放时间。  默认值：0。  单位：毫秒。 |
| motionPath | [MotionPathOptions](ts-motion-path-animation.md) | 否 | 是 | 运动路径信息。 |
| zIndex | number | 否 | 是 | 设置Z轴。  取值范围：(-∞, +∞)。 |
| type | [SharedTransitionEffectType](ts-appendix-enums.md#sharedtransitioneffecttype) | 否 | 是 | 动画类型。  默认值：SharedTransitionEffectType.Exchange。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

示例代码为点击图片跳转页面时，显示共享元素图片的自定义转场动效。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct SharedTransitionExample {

6. build() {
7. Column() {
8. // $r('app.media.ic_health_heart')需要替换为开发者所需的图像资源文件。
9. Image($r('app.media.ic_health_heart')).width(50).height(50).margin({ left: 20, top: 20 })
10. .sharedTransition('sharedImage', { duration: 800, curve: Curve.Linear, delay: 100 })
11. }.width('100%').height('100%').alignItems(HorizontalAlign.Start)
12. .onClick(() => {
13. this.getUIContext().getRouter().pushUrl({ url: 'pages/PageB' })
14. })
15. }
16. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // PageB.ets
2. @Entry
3. @Component
4. struct PageBExample {
5. build() {
6. Stack() {
7. // $r('app.media.ic_health_heart')需要替换为开发者所需的图像资源文件。
8. Image($r('app.media.ic_health_heart')).width(150).height(150)
9. .sharedTransition('sharedImage', { duration: 800, curve: Curve.Linear, delay: 100 })
10. }.width('100%').height('100%')
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163610.20302632579099687308340545044699:50001231000000:2800:2CA14D1FF07A05274405C3BAA6C864EE922C595444B6864746596298ED991752.gif)
