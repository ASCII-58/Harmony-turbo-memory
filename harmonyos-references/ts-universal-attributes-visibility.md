---
title: 显隐控制-基础属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-visibility
generated: '2025-10-18 04:36:22'
---

控制组件是否可见。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## visibility

支持设备PhonePC/2in1TabletTVWearable

visibility(value: Visibility): T

控制组件的显示或隐藏。当未设置visibility时，组件默认为显示。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Visibility](ts-appendix-enums.md#visibility) | 是 | 控制当前组件显示或隐藏。根据具体场景需要可使用[条件渲染](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)代替。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过配置visibility的不同值，实现不同的显隐控制效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct VisibilityExample {
5. build() {
6. Column() {
7. Column() {
8. // 隐藏不参与占位
9. Text('None').fontSize(9).width('90%').fontColor(0xCCCCCC)
10. Row().visibility(Visibility.None).width('90%').height(80).backgroundColor(0xAFEEEE)

12. // 隐藏参与占位
13. Text('Hidden').fontSize(9).width('90%').fontColor(0xCCCCCC)
14. Row().visibility(Visibility.Hidden).width('90%').height(80).backgroundColor(0xAFEEEE)

16. // 正常显示，组件默认的显示模式
17. Text('Visible').fontSize(9).width('90%').fontColor(0xCCCCCC)
18. Row().visibility(Visibility.Visible).width('90%').height(80).backgroundColor(0xAFEEEE)
19. }.width('90%').border({ width: 1 })
20. }.width('100%').margin({ top: 5 })
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163833.81074408158624938329539840459146:50001231000000:2800:2C484F1E47062C002D9A73F11EE17745B7FD563F0D025390E55F938636FAAA8D.png)
