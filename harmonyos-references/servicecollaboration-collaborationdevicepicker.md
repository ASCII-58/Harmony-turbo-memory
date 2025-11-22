---
title: CollaborationDevicePicker (流转控件)-ArkTS 组件-Service Collaboration Kit（协同服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/servicecollaboration-collaborationdevicepicker
generated: '2025-10-18 11:51:25'
---

该模块提供流转入口组件，点击流转入口组件后，会拉起设备选择面板。

与devicePicker.[createDevicePickerController](servicecollaboration-devicepicker.md#section25961963517)配合使用，通过创建的controller可以与设备选择面板进行交互。

**起始版本：**4.0.0(10)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { CollaborationDevicePicker }
from '@kit.ServiceCollaborationKit'
```

## CollaborationDevicePicker

支持设备PhonePC/2in1TabletTV

**装饰器类型：**@Component

**系统能力：**SystemCapability.Collaboration.DevicePicker

**起始版本：**4.0.0(10)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| controller | devicePicker.[DevicePickerController](servicecollaboration-devicepicker.md#section132821135550) | 否 | 否 | 设备选择控制器，通过该控制器与设备选择界面进行交互。 |
| attribute | devicePicker.[DevicePickerAttribute](servicecollaboration-devicepicker.md#section13112135131715) | 否 | 否 | 设备选择属性，指定设备选择界面的应用描述信息，如果不指定，默认使用调用者所属ability配置文件中的信息。 |

### build

build(): void

struct的默认构造函数，开发者无法直接调用此方法。

**系统能力：**SystemCapability.Collaboration.DevicePicker

**起始版本：**4.0.0(10)

**示例：**

收起

自动换行

深色代码主题

复制

```cangjie
1. import { devicePicker, CollaborationDevicePicker } from '@kit.ServiceCollaborationKit'

3. @Entry
4. @Component
5. struct Index {
6. controller: devicePicker.DevicePickerController = devicePicker.createDevicePickerController()

8. build() {
9. Column() {
10. // 流转控件，应用流转的入口
11. CollaborationDevicePicker({
12. controller: this.controller, attribute: {
13. abilityName: '流转测试',
14. abilityDesc: '这是一个流转测试的控件',
15. abilityIcon: $r('sys.media.ohos_app_icon'),
16. businessDesc: '流转到'
17. }
18. })
19. }.width('100%').alignItems(HorizontalAlign.Center)
20. }
21. }
```

|  |  |  |  |
| --- | --- | --- | --- |
| **图1** 设备选择界面的应用描述信息效果图（设备选择界面最上方为应用描述部分，包括应用图标、应用名称、应用描述信息） | **图2** 点击流转入口组件后，拉起设备选择面板效果图（页面右上角为流转图标，点击后会从设备底部弹出设备选择面板） | **图3** 设备流转成功后效果图（流转图标和设备信息会变蓝色） | **图4** 流转失败效果图 |
