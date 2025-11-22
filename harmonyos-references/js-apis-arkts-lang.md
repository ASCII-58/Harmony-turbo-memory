---
title: '@arkts.lang (ArkTS语言基础能力)-ArkTS API-ArkTS（方舟编程语言）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkts-lang
generated: '2025-10-18 03:11:27'
---

本模块提供的ArkTS语言的基础类型定义。当前提供ISendable接口。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

此模块仅支持在ArkTS文件（文件后缀为.ets）中导入使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { lang }
from '@kit.ArkTS';
```

## lang.ISendable

支持设备PhonePC/2in1TabletTVWearable

是所有Sendable类型（除null和undefined）的父类型。自身没有任何必须的方法和属性。

ISendable类型的对象是ArkTS中的Object类型的实例。

ISendable主要用在开发者自定义Sendable数据结构的场景中，ArkTS语言标准库中的容器类型隐式地继承并实现了ISendable。

**元服务API**：从API version 12 开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Utils.Lang

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 构造一个用户自定义的Sendable数据结构
2. @Sendable
3. class CustomData implements lang.ISendable {
4. data1: number;
5. data2: string;
6. constructor(data1: number, data2: string) {
7. this.data1 = data1;
8. this.data2 = data2;
9. }
10. }
```
