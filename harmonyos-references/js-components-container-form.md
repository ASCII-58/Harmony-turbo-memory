---
title: form-容器组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-container-form
generated: '2025-10-18 07:32:21'
---

说明

从API version 6开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

表单容器，支持容器内input元素的内容提交和重置。

## 权限列表

支持设备PhonePC/2in1TabletTVWearable

无

## 子组件

支持设备PhonePC/2in1TabletTVWearable

支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持[通用属性](js-components-common-attributes.md)。

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[组件通用样式](js-components-common-styles.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](js-components-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| submit | FormResult | 点击提交按钮，进行表单提交时，触发该事件。 |
| reset | - | 点击重置按钮后，触发该事件。 |

**表1** FormResult

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| value | Object | input元素的name和value的值。 |

## 方法

支持设备PhonePC/2in1TabletTVWearable

支持[通用方法](js-components-common-methods.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <form onsubmit='onSubmit' onreset='onReset'>
3. <div style="width: 600px;height: 150px;flex-direction: row;justify-content: space-around;">
4. <label>选项一</label>
5. <input type='radio' name='radioGroup' value='radio1'></input>
6. <label>选项二</label>
7. <input type='radio' name='radioGroup' value='radio2'></input>
8. </div>
9. <text style="margin-left: 50px;margin-bottom: 50px;">输入文本</text>
10. <input type='text' name='user'></input>
11. <div style="width: 600px;height: 150px;margin-top: 50px;flex-direction: row;justify-content: space-around;">
12. <input type='submit'>Submit</input>
13. <input type='reset'>Reset</input>
14. </div>
15. </form>
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default{
3. onSubmit(result) {
4. console.log(result.value.radioGroup) // radio1 or radio2
5. console.log(result.value.user) // text input value
6. },
7. onReset() {
8. console.log('reset all value')
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163855.21170107767614587040375097268512:50001231000000:2800:E2EC29B1353A81ABEFE70B436659366EB3C2967A8591AEB3212B1AAB70A3CD3C.gif)
