---
title: ARView（AR场景可视化）-ArkTS 组件-AR Engine（AR引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-api-component-arview
generated: '2025-10-18 13:56:35'
---

用于承载ARViewContext，实现AR场景可视化呈现。

需要与[arViewController](arengine-api-arviewcontroller.md)配合一起使用，完成AR场景的可视化呈现。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { ARView, arViewController }
from '@kit.AREngine';
```

## ARView

支持设备PhoneTablet

该类为AR场景可视化呈现组件。

**装饰器类型：**@Component

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数：**

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| context | [arViewController](arengine-api-arviewcontroller.md).[ARViewContext](arengine-api-arviewcontroller.md#section12681656121519) | 是 | @Require  @State | ARView上下文、AR会话和场景的状态管理。 |

### build

支持设备PhoneTablet

build(): void

用于创建ARView对象的构造函数。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { ARView, arViewController } from '@kit.AREngine';

3. let arContext: arViewController.ARViewContext = new arViewController.ARViewContext();

5. @Entry
6. @Component
7. struct ARWorld {
8. // context配置及初始化
9. build() {
10. RelativeContainer() {
11. if (arContext) {
12. ARView({ context: arContext })
13. .height('100%')
14. .width('100%')
15. }
16. }
17. }
18. }
```
