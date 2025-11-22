---
title: 应用上下文Context-Stage模型应用组件-Stage模型开发指导-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-context-stage
generated: '2025-10-18 19:14:17'
---

不同类型的Context具有不同的能力，不可相互替代或强行转换。例如，[ApplicationContext](../harmonyos-references/js-apis-inner-application-applicationcontext.md)绑定了[setFontSizeScale](../harmonyos-references/js-apis-inner-application-applicationcontext.md#applicationcontextsetfontsizescale13)方法，但[UIAbilityContext](../harmonyos-references/js-apis-inner-application-uiabilitycontext.md)中没有此方法。因此，即使将UIAbilityContext强行转换为ApplicationContext，也无法调用setFontSizeScale方法。
