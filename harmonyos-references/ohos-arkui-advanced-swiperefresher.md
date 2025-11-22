---
title: SwipeRefresher-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-swiperefresher
generated: '2025-10-18 07:08:20'
---

内容加载指获取内容并加载出来，常用于衔接展示下拉加载的内容。

说明

该组件及其子组件从 API version 10 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { SwipeRefresher }
from '@kit.ArkUI';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## SwipeRefresher

支持设备PhonePC/2in1TabletTVWearable

SwipeRefresher ({content?: ResourceStr, isLoading: boolean})

**装饰器类型：**@Component

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常， 异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| content | [ResourceStr](ts-types.md#resourcestr) | 否 | @Prop | 内容加载时显示的文本。  默认值：空字符串。  **说明**：如果文本大于列宽时，文本被截断。从API version 20开始，支持Resource类型。 |
| isLoading | boolean | 是 | @Prop | 当前是否正在加载。  isLoading为true时，表示正在加载。  isLoading为false时，表示未在加载。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

展示设置属性content为空字串及不为空、isLoading为true和false的不同加载效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { SwipeRefresher } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. build() {
7. Column() {
8. SwipeRefresher({
9. content: '正在加载中',
10. isLoading: true
11. })
12. SwipeRefresher({
13. content: '',
14. isLoading: true
15. })
16. SwipeRefresher({
17. content: '正在加载中',
18. isLoading: false
19. })
20. }
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163749.15170445888643235160848797746803:50001231000000:2800:68BCCF6982A6740D9C924D2DA665F7D633DE6D7F9078D33F977CC9880EBB9584.gif)
