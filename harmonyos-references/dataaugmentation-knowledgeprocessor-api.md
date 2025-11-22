---
title: knowledgeProcessor（知识加工）-ArkTS API-Data Augmentation Kit（数据增强服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/dataaugmentation-knowledgeprocessor-api
generated: '2025-10-18 10:43:21'
---

本模块提供获取知识加工对象（KnowledgeProcessor）以及获取知识加工状态（ProcessorStatus）的能力。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { knowledgeProcessor }
from '@kit.DataAugmentationKit';
```

## getKnowledgeProcessor

支持设备PhonePC/2in1Tablet

getKnowledgeProcessor(context: common.BaseContext, config: KnowledgeProcessorConfig): Promise<KnowledgeProcessor>

获取知识加工对象，用于获取知识加工状态。

**系统能力：** SystemCapability.DataAugmentation.KnowledgeProcessor

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.BaseContext](js-apis-inner-application-basecontext.md) | 是 | 知识加工对象的上下文。 |
| config | [KnowledgeProcessorConfig](dataaugmentation-knowledgeprocessor-api.md#section7916104025215) | 是 | 知识加工配置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[KnowledgeProcessor](dataaugmentation-knowledgeprocessor-api.md#section395619456396)> | Promise对象，返回知识加工对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [1021400000](dataaugmentation-error-code.md#section184111958125913) | Internal error. |
| [1021400001](dataaugmentation-error-code.md#section8963194719118) | The knowledge source is not configured. |
| [1021400002](dataaugmentation-error-code.md#section18580829439) | The knowledge schema file is not found. |
| [1021400003](dataaugmentation-error-code.md#section581782218519) | The knowledge schema content is invalid. |
| [1021400004](dataaugmentation-error-code.md#section0678102120612) | An error occurred during operations on the RDB source. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { knowledgeProcessor } from '@kit.DataAugmentationKit';
2. import { common } from '@kit.AbilityKit';
3. import { relationalStore } from '@kit.ArkData';

5. const storeName: string = "testmail_store.db";
6. const storeConfig: relationalStore.StoreConfig = {
7. name: storeName, // 已触发知识加工的数据库名
8. securityLevel: relationalStore.SecurityLevel.S3,
9. tokenizer: relationalStore.Tokenizer.CUSTOM_TOKENIZER,
10. };
11. const knowledgeSourceConfig: knowledgeProcessor.KnowledgeSourceConfig = {
12. rdbSource: storeConfig,
13. };
14. const knowledgeProcessorConfig: knowledgeProcessor.KnowledgeProcessorConfig = {
15. sourceConfig: knowledgeSourceConfig,
16. };
17. // 获取知识加工器的异步函数
18. async function getProcessor() {
19. const context = AppStorage.get<common.UIAbilityContext>("Context") as common.UIAbilityContext;
20. try {
21. // 获取知识加工对象
22. const processor = await knowledgeProcessor.getKnowledgeProcessor(context, knowledgeProcessorConfig);
23. return processor;
24. } catch (err) {
25. console.error("Error: " + err.message + " code: " + err.code);
26. return undefined;
27. }
28. }
```

## KnowledgeProcessorConfig

支持设备PhonePC/2in1Tablet

管理知识加工对象的配置。

**系统能力：**SystemCapability.DataAugmentation.KnowledgeProcessor

**起始版本：**6.0.0(20)

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sourceConfig | [KnowledgeSourceConfig](dataaugmentation-knowledgeprocessor-api.md#section5324144573013) | 是 | 当前知识加工数据源配置。 |

## KnowledgeSourceConfig

支持设备PhonePC/2in1Tablet

管理知识数据源配置。

**系统能力：**SystemCapability.DataAugmentation.KnowledgeProcessor

**起始版本：**6.0.0(20)

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rdbSource | [relationalStore.StoreConfig](arkts-apis-data-relationalstore-i.md#storeconfig) | 否 | RDB数据库配置。加工数据源为RDB数据库时配置，当前版本仅支持RDB数据源，若不填该参数，接口返回错误码[1021400001](dataaugmentation-error-code.md#section8963194719118)。 |

## KnowledgeProcessor

支持设备PhonePC/2in1Tablet

知识加工对象，用于获取知识加工状态等操作。

**系统能力：**SystemCapability.DataAugmentation.KnowledgeProcessor

**起始版本：**6.0.0(20)

### getStatus

支持设备PhonePC/2in1Tablet

getStatus(): Promise<ProcessorStatus>

获取知识加工状态。

**系统能力：** SystemCapability.DataAugmentation.KnowledgeProcessor

**设备行为差异：**该接口在PC/2in1设备可以正常调用，在Phone、Tablet中依赖数据源表中是否存在数据记录返回知识加工状态，如果数据源表中无数据记录返回所有数据已完成加工（DATA_PROCESSING_COMPLETE），否则返回存在待加工的数据（DATA_REMAINING_TO_PROCESS）。

**起始版本：**6.0.0(20)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ProcessorStatus](dataaugmentation-knowledgeprocessor-api.md#section174782032163713)> | Promise对象，返回知识加工状态。 |

**错误码：**

| **错误码ID** | **错误信息** |
| --- | --- |
| [1021400000](dataaugmentation-error-code.md#section184111958125913) | Internal error. |
| [1021400004](dataaugmentation-error-code.md#section0678102120612) | An error occurred during operations on the RDB source. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { knowledgeProcessor } from '@kit.DataAugmentationKit';
2. import { common } from '@kit.AbilityKit';
3. import { relationalStore } from '@kit.ArkData';

5. const storeName: string = "testmail_store.db";
6. const storeConfig: relationalStore.StoreConfig = {
7. name: storeName, // 已触发知识加工的数据库名
8. securityLevel: relationalStore.SecurityLevel.S3,
9. tokenizer: relationalStore.Tokenizer.CUSTOM_TOKENIZER,
10. };
11. const knowledgeSourceConfig: knowledgeProcessor.KnowledgeSourceConfig = {
12. rdbSource: storeConfig,
13. };
14. const knowledgeProcessorConfig: knowledgeProcessor.KnowledgeProcessorConfig = {
15. sourceConfig: knowledgeSourceConfig,
16. };
17. // 获取知识加工状态的异步函数
18. async function getStatus() {
19. const context = AppStorage.get<common.UIAbilityContext>("Context") as common.UIAbilityContext;
20. try {
21. // 获取知识加工对象
22. const processor = await knowledgeProcessor.getKnowledgeProcessor(context, knowledgeProcessorConfig);
23. // 获取知识加工状态
24. const status: knowledgeProcessor.ProcessorStatus = await processor.getStatus();
25. return status;
26. } catch (err) {
27. console.error("Error: " + err.message + " code: " + err.code);
28. return undefined;
29. }
30. }
```

## ProcessorStatus

支持设备PhonePC/2in1Tablet

知识加工状态。

**系统能力：**SystemCapability.DataAugmentation.KnowledgeProcessor

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DATA_REMAINING_TO_PROCESS | 0 | 存在待加工的数据。 |
| DATA_PROCESSING_IN_PROGRESS | 1 | 数据正在进行知识加工中。 |
| DATA_PROCESSING_COMPLETE | 2 | 所有数据已完成加工。 |
