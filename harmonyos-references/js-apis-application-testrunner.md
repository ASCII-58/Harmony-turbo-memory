---
title: '@ohos.application.testRunner (TestRunner)-ArkTS API-Test Kit（应用测试服务）-调测调优-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-application-testrunner
generated: '2025-10-18 12:38:52'
---

TestRunner模块提供了框架测试的能力。包括准备单元测试环境、运行测试用例。

如果您想实现自己的单元测试框架，您必须继承这个类并覆盖它的所有方法。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在[自动化测试框架arkxtest](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)中使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { TestRunner }
from '@kit.TestKit';
```

## TestRunner.onPrepare

支持设备PhonePC/2in1TabletTVWearable

onPrepare(): void

为运行测试用例准备单元测试环境。

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { TestRunner } from '@kit.TestKit';

3. export default class UserTestRunner implements TestRunner {
4. onPrepare() {
5. console.info('Trigger onPrepare');
6. }

8. onRun() {
9. }
10. }
```

## TestRunner.onRun

支持设备PhonePC/2in1TabletTVWearable

onRun(): void

运行测试用例。

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { TestRunner } from '@kit.TestKit';

3. export default class UserTestRunner implements TestRunner {
4. onPrepare() {
5. }

7. onRun() {
8. console.info('Trigger onRun');
9. }
10. }
```
