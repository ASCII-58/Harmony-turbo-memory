---
title: InsightIntentUIExtensionAbility (意图调用UI扩展能力)-ArkTS API-Intents Kit（意图框架服务）-AI
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/intents-arkts-api-insightintent-uiextension
generated: '2025-10-18 19:03:41'
---

InsightIntentUIExtensionAbility用于小艺对话过程中的意图调用时的信息展示，为意图调用UI扩展能力，应用可以声明一个或多个InsightIntentUI来展示其意图的窗口化界面，继承自[UIExtensionAbility](js-apis-app-ability-uiextensionability.md)。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { InsightIntentUIExtensionAbility }
from '@kit.IntentsKit';
```

## InsightIntentUIExtensionAbility

支持设备PhonePC/2in1Tablet

**模型约束：**该类仅可在Stage模型下使用。

**系统能力：**SystemCapability.AI.InsightIntent

**起始版本：**5.0.0(12)

## 示例

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { InsightIntentUIExtensionAbility } from '@kit.IntentsKit';
2. import { UIExtensionContentSession, Want } from '@kit.AbilityKit';

4. // 此处以TestUiExtAbility继承InsightIntentUIExtensionAbility为例
5. export default class TestUiExtAbility extends InsightIntentUIExtensionAbility {
6. onCreate() {
7. }

9. onForeground() {
10. }

12. onBackground() {
13. }

15. onDestroy() {
16. }

18. onSessionCreate(want: Want, session: UIExtensionContentSession) {
19. }

21. onSessionDestroy(session: UIExtensionContentSession) {
22. }
23. }
```
