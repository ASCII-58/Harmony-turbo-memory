---
title: 状态变量变化监听-状态管理与渲染控制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-state-management-watch-monitor
generated: '2025-10-18 07:13:15'
---

状态变量监听模块提供了对状态变量变化的感知能力。

本文档仅为API参考说明。实际功能使用与限制见各接口对应的开发指南。

说明

本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## Watch

支持设备PhonePC/2in1TabletTVWearable

Watch: (value: string) => PropertyDecorator

@Watch装饰器用于状态管理V1中对状态变量变化的监听。@Watch的详细使用方式见[@Watch装饰器：状态变量更改通知](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-watch)。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 用于监听的回调函数名，内容由开发者指定。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| PropertyDecorator | 属性装饰器，开发者无需关注该返回值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Index {
4. @State @Watch('onChange') num: number = 0; // @Watch入参为函数名
5. onChange() {
6. console.info(`num change to ${this.num}`);
7. }
8. build() {
9. Column() {
10. Text(`num is: ${this.num}`)
11. .onClick(() => {
12. this.num++; // 会触发onChange函数回调
13. })
14. }
15. }
16. }
```

## Monitor12+

支持设备PhonePC/2in1TabletTVWearable

Monitor: MonitorDecorator

@Monitor装饰器用于状态管理V2中对状态变量变化的监听。@Monitor相关内容的详细使用方式见[@Monitor装饰器：状态变量修改监听](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-monitor)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## MonitorDecorator12+

支持设备PhonePC/2in1TabletTVWearable

type MonitorDecorator = (value: string, ...args: string[]) => MethodDecorator

@Monitor装饰器的实际类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 用于监听的变量名路径，内容由开发者指定。当开发者仅传入一个字符串时，入参为该类型。 |
| args | string[] | 是 | 用于监听的变量名路径数组，内容由开发者指定。当开发者传入多个字符串时，入参为该类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| MethodDecorator | 方法装饰器，开发者无需关注该返回值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @ObservedV2
2. class Info {
3. @Trace name: string = 'Tom';
4. @Trace age: number = 25;
5. @Trace height: number = 175;
6. @Monitor('name') // 监听一个变量
7. onNameChange(monitor: IMonitor) {
8. console.info(`name change to ${this.name}`);
9. }
10. @Monitor('age', 'height') // 监听多个变量
11. onRecordChange(monitor: IMonitor) {
12. monitor.dirty.forEach((path: string) => {
13. console.info(`${path} change from ${monitor.value(path)?.before} to ${monitor.value(path)?.now}`);
14. })
15. }
16. }
17. @Entry
18. @ComponentV2
19. struct Index {
20. @Local info: Info = new Info();
21. build() {
22. Column() {
23. Text(`info.name: ${this.info.name}`)
24. .onClick(() => {
25. this.info.name = 'Bob'; // 输出日志：name change to Bob
26. })
27. Text(`info.age: ${this.info.age}, info.height: ${this.info.height}`)
28. .onClick(() => {
29. this.info.age++; // 输出日志：age change from 25 to 26
30. this.info.height++; // 输出日志：height change from 175 to 176
31. })
32. }
33. }
34. }
```

## IMonitor12+

支持设备PhonePC/2in1TabletTVWearable

当监听的变量变化时，状态管理框架侧将回调开发者注册的函数，并传入变化信息。变化信息的类型即为IMonitor类型。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| dirty12+ | Array<string> | 否 | 否 | 变化路径的数组。 |

### value12+

支持设备PhonePC/2in1TabletTVWearable

value<T>(path?: string): IMonitorValue<T> | undefined

获取指定path的变化信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 否 | 可选，被监听的变量路径名。未指定时默认使用变化路径数组dirty中的第一个路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [IMonitorValue<T>](ts-state-management-watch-monitor.md#imonitorvaluet12) | undefined | @Monitor监听变量的路径以及变化前后值信息。  T为监听变量的类型。  当监听的路径不存在时，返回undefined。  当未指定路径时，默认返回变化路径数组dirty中第一个路径对应的信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @ObservedV2
2. class Info {
3. @Trace name: string = 'Tom';
4. @Trace age: number = 25;
5. @Trace height: number = 175;
6. @Monitor('name') // 监听一个变量
7. onNameChange(monitor: IMonitor) {
8. // 未指定value的入参时，默认使用dirty中的第一个路径作为入参
9. console.info(`path: ${monitor.value()?.path} change from ${monitor.value()?.before} to ${monitor.value()?.now}`);
10. }
11. @Monitor('age', 'height') // 监听多个变量
12. onRecordChange(monitor: IMonitor) {
13. // 指定value的入参时，将返回入参路径path对应的变量变化值信息
14. monitor.dirty.forEach((path: string) => {
15. console.info(`path: ${path} change from ${monitor.value(path)?.before} to ${monitor.value(path)?.now}`);
16. })
17. }
18. }
19. @Entry
20. @ComponentV2
21. struct Index {
22. @Local info: Info = new Info();
23. build() {
24. Column() {
25. Text(`info.name: ${this.info.name}`)
26. .onClick(() => {
27. this.info.name = 'Bob'; // 输出日志：path: name change from Tom to Bob
28. })
29. Text(`info.age: ${this.info.age}, info.name: ${this.info.height}`)
30. .onClick(() => {
31. this.info.age++; // 输出日志：path: age change from 25 to 26
32. this.info.height++; // 输出日志：path: height change from 175 to 176
33. })
34. }
35. }
36. }
```

## IMonitorValue<T>12+

支持设备PhonePC/2in1TabletTVWearable

@Monitor监听变量变化的具体信息，通过IMonitor的value接口获取。T为变量类型。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| before12+ | T | 否 | 否 | 变量变化前的值。 |
| now12+ | T | 否 | 否 | 变量当前的值。 |
| path12+ | string | 否 | 否 | 变量的路径。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @ObservedV2
2. class Info {
3. @Trace name: string = 'Tom';
4. @Monitor('name')
5. onNameChange(monitor: IMonitor) {
6. // value的返回值为IMonitorValue类型，可以通过该返回值获取变量变化的信息
7. console.info(`path: ${monitor.value()?.path} change from ${monitor.value()?.before} to ${monitor.value()?.now}`);
8. }
9. }
10. @Entry
11. @ComponentV2
12. struct Index {
13. @Local info: Info = new Info();
14. build() {
15. Column() {
16. Text(`info.name: ${this.info.name}`)
17. .onClick(() => {
18. this.info.name = 'Bob'; // 输出日志：path: name change from Tom to Bob
19. })
20. }
21. }
22. }
```
