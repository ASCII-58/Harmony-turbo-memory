---
title: Class (CursorController)-@ohos.arkui.UIContext (UIContext)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-cursorcontroller
generated: '2025-10-18 03:43:50'
---

提供光标样式设置的能力。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Class首批接口从API version 12开始支持。
- 以下API需先使用UIContext中的[getCursorController()](arkts-apis-uicontext-uicontext.md#getcursorcontroller12)方法获取CursorController实例，再通过此实例调用对应方法。

## restoreDefault12+

支持设备PhonePC/2in1TabletTVWearable

restoreDefault(): void

恢复默认的光标样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

当光标移出绿框时，通过CursorController的restoreDefault方法恢复默认光标样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import { pointer } from '@kit.InputKit';
2. import { UIContext, CursorController } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct CursorControlExample {
7. @State text: string = '';
8. cursorCustom: CursorController = this.getUIContext().getCursorController();

10. build() {
11. Column() {
12. Row().height(200).width(200).backgroundColor(Color.Green).position({x: 150 ,y:70})
13. .onHover((flag) => {
14. if (flag) {
15. this.cursorCustom.setCursor(pointer.PointerStyle.EAST);
16. } else {
17. console.info("restoreDefault");
18. this.cursorCustom.restoreDefault();
19. }
20. })
21. }.width('100%')
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163858.72097308431463978001826777773904:50001231000000:2800:8D8A64153185F8433E1C00E27430FE3CB65AD37969A57B1F23DE447A7051CE29.gif)

## setCursor12+

支持设备PhonePC/2in1TabletTVWearable

setCursor(value: PointerStyle): void

更改当前的鼠标光标样式。

说明

该接口调用后不会立即生效，而是在下一帧改变鼠标光标样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PointerStyle](arkts-apis-uicontext-t.md#pointerstyle12) | 是 | 光标样式。 |

**示例：**

当光标进入蓝框时，通过CursorController的setCursor方法修改光标样式为PointerStyle.WEST。

收起

自动换行

深色代码主题

复制

```typescript
1. import { pointer } from '@kit.InputKit';
2. import { UIContext, CursorController } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct CursorControlExample {
7. @State text: string = '';
8. cursorCustom: CursorController = this.getUIContext().getCursorController();

10. build() {
11. Column() {
12. Row().height(200).width(200).backgroundColor(Color.Blue).position({x: 100 ,y:70})
13. .onHover((flag) => {
14. if (flag) {
15. this.cursorCustom.setCursor(pointer.PointerStyle.WEST);
16. } else {
17. this.cursorCustom.restoreDefault();
18. }
19. })
20. }.width('100%')
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163858.29037915596508090263331852642835:50001231000000:2800:13CF0DD5C0025C04B675C164C321B759A166ABFF434692C103C5D35D35B00CE7.gif)
