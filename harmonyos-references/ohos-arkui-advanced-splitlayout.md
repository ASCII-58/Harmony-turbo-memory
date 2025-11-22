---
title: SplitLayout-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-splitlayout
generated: '2025-10-18 07:06:42'
---

上下结构布局介绍了常用的页面布局样式。主要分为上下文本和上下图文两种类型。

说明

该组件从API version 10开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { SplitLayout }
from '@kit.ArkUI';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## SplitLayout

支持设备PhonePC/2in1TabletTVWearable

SplitLayout({mainImage: Resource, primaryText: string, secondaryText?: string, tertiaryText?: string, container: () => void })

**装饰器类型：**@Component

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| mainImage | [ResourceStr](ts-types.md#resourcestr) | 是 | @State | 传入图片。 |
| primaryText | [ResourceStr](ts-types.md#resourcestr) | 是 | @Prop | 标题内容。 |
| secondaryText | [ResourceStr](ts-types.md#resourcestr) | 否 | @Prop | 副标题内容。 |
| tertiaryText | [ResourceStr](ts-types.md#resourcestr) | 否 | @Prop | 辅助文本。 |
| container | () => void | 是 | @BuilderParam | 容器内组件。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过SplitLayout实现了页面布局，并具备自适应能力。

收起

自动换行

深色代码主题

复制

```typescript
1. import { SplitLayout } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State demoImage: Resource = $r("app.media.background");

8. build() {
9. Column() {
10. SplitLayout({
11. mainImage: this.demoImage,
12. primaryText: '新歌推荐',
13. secondaryText: '私人订制新歌精选站，为你推荐专属优质新歌;',
14. tertiaryText: '每日更新',
15. }) {
16. Text('示例：空白区域容器内可添加组件')
17. .margin({ top: 36 })
18. }
19. }
20. .justifyContent(FlexAlign.SpaceBetween)
21. .height('100%')
22. .width('100%')
23. }
24. }
```

小于等于600vp布局：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163743.57742614970342181875556644864931:50001231000000:2800:051132BB5228F4713D5A1E2D1D11254426378BA7F4F3529D833A4239B4CA837E.png)

大于600vp且小于等于840vp的布局：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163743.68808200512240715267001467319930:50001231000000:2800:BD95C9606650A1771B7C4963378207D057CDCB2982A246E251B9820ADD90EAA4.png)

大于840vp布局：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163743.96925223670703767910341555932563:50001231000000:2800:701FB395FE92CACCA7B30D94D14369484382B5ED352CA6854E732BD3C143ACBD.png)
