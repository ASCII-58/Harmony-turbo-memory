---
title: ContextMenu-菜单-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-menu
generated: '2025-10-18 06:26:49'
---

在页面范围内关闭通过[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12)属性绑定的菜单。

说明

从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## ContextMenu.close(deprecated)

支持设备PhonePC/2in1TabletTVWearable

static close()

可以通过该方法在页面范围内关闭通过[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12)给组件绑定的菜单。

说明

从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getContextMenuController](arkts-apis-uicontext-uicontext.md#getcontextmenucontroller12)获取[ContextMenuController](arkts-apis-uicontext-contextmenucontroller.md)实例，再通过此实例调用替代方法[close](arkts-apis-uicontext-contextmenucontroller.md#close12)。

从API version 12开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getContextMenuController](arkts-apis-uicontext-contextmenucontroller.md)来明确UI的执行上下文。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例为ContextMenu.close关闭通过bindContextMenu属性绑定的菜单。

说明

推荐通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getContextMenuController](arkts-apis-uicontext-contextmenucontroller.md)来明确UI的执行上下文。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. @Builder MenuBuilder() {
6. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
7. Button('ContextMenu1')
8. Divider().strokeWidth(2).margin(5).color(Color.Black)
9. Button('ContextMenu2')
10. Divider().strokeWidth(2).margin(5).color(Color.Black)
11. Button('ContextMenu3')
12. }
13. .width(200)
14. .height(160)
15. }

17. build() {
18. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
19. Column() {
20. Text('Long press to show ContextMenu')
21. .fontSize(20)
22. .width('100%')
23. .height(500)
24. .backgroundColor(0xAFEEEE)
25. .textAlign(TextAlign.Center)
26. }
27. .bindContextMenu(this.MenuBuilder, ResponseType.LongPress)
28. .onDragStart(()=>{
29. // 拖拽时关闭菜单
30. ContextMenu.close() // 建议使用 this.getUIContext().getContextMenuController().close()
31. })
32. }
33. .width('100%')
34. .height('100%')
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163548.96029971188294356914798454393184:50001231000000:2800:B6AF61AAE3D97F241651F0187F5EF6B88CC31054BE1F545655C292952B7752D0.gif)
