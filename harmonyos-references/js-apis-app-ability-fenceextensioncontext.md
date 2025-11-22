---
title: '@ohos.app.ability.FenceExtensionContext (FenceExtensionContext)-ArkTS API-Location
  Kit（位置服务）-应用服务 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-fenceextensioncontext
generated: '2025-10-18 18:07:20'
---

FenceExtensionContext是FenceExtensionAbility的上下文环境，继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)，提供FenceExtensionAbility的相关配置信息以及启动Ability接口。

说明

本模块首批接口从API version 14开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 导入模块

收起

自动换行

深色代码主题

复制

```typescript
1. import { FenceExtensionContext }
from '@kit.LocationKit';
```

## 使用说明

在使用FenceExtensionContext的功能前，需要通过FenceExtensionAbility获取。

收起

自动换行

深色代码主题

复制

```typescript
1. import { FenceExtensionAbility, FenceExtensionContext } from '@kit.LocationKit';

3. class MyFenceExtensionAbility extends FenceExtensionAbility {
4. onCreate() {
5. let fenceExtensionContext: FenceExtensionContext = this.context;
6. }
7. }
```
