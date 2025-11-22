---
title: '@ohos.hiTraceMeter (性能打点)-ArkTS API-Performance Analysis Kit（性能分析服务）-调测调优-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-hitracemeter
generated: '2025-10-18 12:32:59'
---

本模块提供了跟踪进程轨迹，度量程序执行性能的打点能力。本模块打点的数据供hiTraceMeter工具分析使用。

详细开发流程请参考：[性能打点跟踪开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hitracemeter-guidelines-arkts)。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

建议使用API version 19的性能打点接口，后续性能打点接口[startTrace()](js-apis-hitracemeter.md#hitracemeterstarttrace)、[finishTrace()](js-apis-hitracemeter.md#hitracemeterfinishtrace)、[traceByValue()](js-apis-hitracemeter.md#hitracemetertracebyvalue)将逐步废弃。

性能打点接口[startTrace()](js-apis-hitracemeter.md#hitracemeterstarttrace)、[finishTrace()](js-apis-hitracemeter.md#hitracemeterfinishtrace)、[traceByValue()](js-apis-hitracemeter.md#hitracemetertracebyvalue)无法指定跟踪输出级别，默认均为COMMERCIAL级别性能打点。

[用户态trace格式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hitracemeter-view#用户态trace格式说明)使用竖线 | 作为分隔符，所以通过性能打点接口传递的字符串类型参数应避免包含该字符，防止trace解析异常。

[用户态trace](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hitracemeter-view#用户态trace格式说明)总长度限制512字符，超过的部分将会被截断。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { hiTraceMeter }
from '@kit.PerformanceAnalysisKit';
```

## hiTraceMeter.startTrace

支持设备PhonePC/2in1TabletTVWearable

startTrace(name: string, taskId: number): void

标记一个异步跟踪耗时任务的开始。

如果有多个相同name的任务需要跟踪或者对同一个任务要跟踪多次，并且任务同时被执行，则开发者每次调用startTrace传入的taskId需不同。

如果具有相同name的任务是串行执行的，则taskId可以相同。具体示例可参考[finishTrace()](js-apis-hitracemeter.md#hitracemeterfinishtrace)中的示例。

从API version 19开始，建议使用[startAsyncTrace()](js-apis-hitracemeter.md#hitracemeterstartasynctrace19)接口（需与[finishAsyncTrace()](js-apis-hitracemeter.md#hitracemeterfinishasynctrace19)接口配套使用），以便分级控制跟踪输出与跟踪聚类。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 要跟踪的任务名称。 |
| taskId | number | 是 | 任务id。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. hiTraceMeter.startTrace("myTestFunc", 1);
```

## hiTraceMeter.finishTrace

支持设备PhonePC/2in1TabletTVWearable

finishTrace(name: string, taskId: number): void

标记一个异步跟踪耗时任务的结束。

finishTrace的name和taskId必须与流程开始的[startTrace()](js-apis-hitracemeter.md#hitracemeterstarttrace)对应参数值一致。

从API version 19开始，建议使用[finishAsyncTrace()](js-apis-hitracemeter.md#hitracemeterfinishasynctrace19)接口（需与[startAsyncTrace()](js-apis-hitracemeter.md#hitracemeterstartasynctrace19)接口配套使用）。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 要跟踪的任务名称。 |
| taskId | number | 是 | 任务id。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. hiTraceMeter.finishTrace("myTestFunc", 1);
```

收起

自动换行

深色代码主题

复制

```javascript
1. // 跟踪并行执行的同名任务
2. hiTraceMeter.startTrace("myTestFunc", 1);
3. // 业务流程......
4. hiTraceMeter.startTrace("myTestFunc", 2);  // 第二个跟踪的任务开始，同时第一个跟踪的同名任务还没结束，出现了并行执行，对应接口的taskId需要不同
5. // 业务流程......
6. hiTraceMeter.finishTrace("myTestFunc", 1);
7. // 业务流程......
8. hiTraceMeter.finishTrace("myTestFunc", 2);
```

收起

自动换行

深色代码主题

复制

```javascript
1. // 跟踪串行执行的同名任务
2. hiTraceMeter.startTrace("myTestFunc", 1);
3. // 业务流程......
4. hiTraceMeter.finishTrace("myTestFunc", 1);  // 第一个跟踪的任务结束
5. // 业务流程......
6. hiTraceMeter.startTrace("myTestFunc", 1);   // 第二个跟踪的同名任务开始，同名的待跟踪任务串行执行。
7. // 业务流程......
8. hiTraceMeter.finishTrace("myTestFunc", 1);
```

## hiTraceMeter.traceByValue

支持设备PhonePC/2in1TabletTVWearable

traceByValue(name: string, count: number): void

用来标记一个跟踪的整数变量，该变量的数值会不断变化。

从API version 19开始，建议使用[traceByValue19+()](js-apis-hitracemeter.md#hitracemetertracebyvalue19)接口，以便分级控制跟踪输出。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| name | string | 是 | 要跟踪的整数变量名称。 |
| count | number | 是 | 整数变量的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. let traceCount = 3;
2. hiTraceMeter.traceByValue("myTestCount", traceCount);
3. traceCount = 4;
4. hiTraceMeter.traceByValue("myTestCount", traceCount);
5. // 业务流程......
```

## HiTraceOutputLevel19+

支持设备PhonePC/2in1TabletTVWearable

枚举，跟踪输出级别。

低于系统跟踪输出级别阈值的打点将不会生效。log版本阈值为INFO；nolog版本阈值为COMMERCIAL。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DEBUG | 0 | 仅用于调试的输出级别，优先级最低。 |
| INFO | 1 | 用于log版本的输出级别。 |
| CRITICAL | 2 | 用于log版本的输出级别，优先级高于INFO。 |
| COMMERCIAL | 3 | 用于nolog版本的输出级别，优先级最高。 |
| MAX | 3 | 输出级别范围限制，MAX = COMMERCIAL。 |

## hiTraceMeter.startAsyncTrace19+

支持设备PhonePC/2in1TabletTVWearable

startAsyncTrace(level: HiTraceOutputLevel, name: string, taskId: number, customCategory: string, customArgs?: string): void

标记一个异步跟踪耗时任务的开始，分级控制跟踪输出。

如果有多个相同name的任务需要跟踪或者对同一个任务要跟踪多次，并且任务同时被执行，则开发者每次调用startAsyncTrace传入的taskId需不同。

如果具有相同name的任务是串行执行的，则taskId可以相同。具体示例可参考[finishAsyncTrace()](js-apis-hitracemeter.md#hitracemeterfinishasynctrace19)中的示例。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [HiTraceOutputLevel](js-apis-hitracemeter.md#hitraceoutputlevel19) | 是 | 跟踪输出级别。 |
| name | string | 是 | 要跟踪的任务名称。 |
| taskId | number | 是 | 任务id。 |
| customCategory | string | 是 | 自定义聚类名称，用于聚合同一类异步跟踪打点。 |
| customArgs | string | 否 | 自定义键值对，格式key=value，多个键值对用逗号分隔。  不传入该参数等同于传入空字符串。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. // 不需要customCategory参数时，可传入空字符串
2. // 不需要customArgs参数时，可不传入该参数或传入空字符串
3. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
4. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 1, "", "");
5. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 2, "");
6. // 多个键值对用逗号分隔
7. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 3, "categoryTest", "key1=value");
8. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 4, "categoryTest", "key1=value1,key2=value2");
```

## hiTraceMeter.finishAsyncTrace19+

支持设备PhonePC/2in1TabletTVWearable

finishAsyncTrace(level: HiTraceOutputLevel, name: string, taskId: number): void

标记一个异步跟踪耗时任务的结束，分级控制跟踪输出。

finishAsyncTrace的level、name和taskId必须与流程开始的[startAsyncTrace()](js-apis-hitracemeter.md#hitracemeterstartasynctrace19)对应参数值一致。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [HiTraceOutputLevel](js-apis-hitracemeter.md#hitraceoutputlevel19) | 是 | 跟踪输出级别。 |
| name | string | 是 | 要跟踪的任务名称。 |
| taskId | number | 是 | 任务id。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. hiTraceMeter.finishAsyncTrace(COMMERCIAL, "myTestFunc", 1);
```

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. // 跟踪并行执行的同名任务
3. // 第一个跟踪的任务开始
4. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 1, "categoryTest", "key=value");
5. // 业务流程......
6. // 第二个跟踪的任务开始，同时第一个跟踪的同名任务还没结束，出现了并行执行，对应接口的taskId需要不同
7. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 2, "categoryTest", "key=value");
8. // 业务流程......
9. // 第一个跟踪的任务结束
10. hiTraceMeter.finishAsyncTrace(COMMERCIAL, "myTestFunc", 1);
11. // 业务流程......
12. // 第二个跟踪的任务结束
13. hiTraceMeter.finishAsyncTrace(COMMERCIAL, "myTestFunc", 2);
```

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. // 跟踪串行执行的同名任务
3. // 第一个跟踪的任务开始
4. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 1, "categoryTest", "key=value");
5. // 业务流程......
6. // 第一个跟踪的任务结束
7. hiTraceMeter.finishAsyncTrace(COMMERCIAL, "myTestFunc", 1);
8. // 业务流程......
9. // 第二个跟踪的同名任务开始，同名的待跟踪任务串行执行
10. hiTraceMeter.startAsyncTrace(COMMERCIAL, "myTestFunc", 1, "categoryTest", "key=value");
11. // 业务流程......
12. // 第二个跟踪的同名任务结束
13. hiTraceMeter.finishAsyncTrace(COMMERCIAL, "myTestFunc", 1);
```

## hiTraceMeter.startSyncTrace19+

支持设备PhonePC/2in1TabletTVWearable

startSyncTrace(level: HiTraceOutputLevel, name: string, customArgs?: string): void

标记一个同步跟踪耗时任务的开始，分级控制跟踪输出。具体示例可参考[finishSyncTrace()](js-apis-hitracemeter.md#hitracemeterfinishsynctrace19)中的示例。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [HiTraceOutputLevel](js-apis-hitracemeter.md#hitraceoutputlevel19) | 是 | 跟踪输出级别。 |
| name | string | 是 | 要跟踪的任务名称。 |
| customArgs | string | 否 | 键值对，格式key=value，多个键值对用逗号分隔。  不传入该参数等同于传入空字符串。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. // 不需要customArgs参数时，可不传入该参数或传入空字符串
3. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc");
4. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc", "");
5. // 多个键值对用逗号分隔
6. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc", "key=value");
7. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc", "key1=value1,key2=value2");
```

## hiTraceMeter.finishSyncTrace19+

支持设备PhonePC/2in1TabletTVWearable

finishSyncTrace(level: HiTraceOutputLevel): void

标记一个同步跟踪耗时任务的结束，分级控制跟踪输出。

finishSyncTrace的level必须与流程开始的[startSyncTrace()](js-apis-hitracemeter.md#hitracemeterstartsynctrace19)对应参数值一致。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [HiTraceOutputLevel](js-apis-hitracemeter.md#hitraceoutputlevel19) | 是 | 跟踪输出级别。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. hiTraceMeter.finishSyncTrace(COMMERCIAL);
```

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. // 可嵌套使用，相邻的startSyncTrace与finishSyncTrace匹配
3. // 第一个跟踪的任务开始
4. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc1", "key=value");
5. // 业务流程......
6. // 第二个跟踪的任务开始
7. hiTraceMeter.startSyncTrace(COMMERCIAL, "myTestFunc2", "key=value");
8. // 业务流程......
9. // 第二个跟踪的任务结束
10. hiTraceMeter.finishSyncTrace(COMMERCIAL);
11. // 业务流程......
12. // 第一个跟踪的任务结束
13. hiTraceMeter.finishSyncTrace(COMMERCIAL);
```

## hiTraceMeter.traceByValue19+

支持设备PhonePC/2in1TabletTVWearable

traceByValue(level: HiTraceOutputLevel, name: string, count: number): void

整数跟踪事件，分级控制跟踪输出。用来标记一个预跟踪的整数变量名及整数值。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| level | [HiTraceOutputLevel](js-apis-hitracemeter.md#hitraceoutputlevel19) | 是 | 跟踪输出级别。 |
| name | string | 是 | 要跟踪的整数变量名称。 |
| count | number | 是 | 整数变量的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. const COMMERCIAL = hiTraceMeter.HiTraceOutputLevel.COMMERCIAL;
2. let traceCount = 3;
3. hiTraceMeter.traceByValue(COMMERCIAL, "myTestCount", traceCount);
4. traceCount = 4;
5. hiTraceMeter.traceByValue(COMMERCIAL, "myTestCount", traceCount);
6. // 业务流程......
```

## hiTraceMeter.isTraceEnabled19+

支持设备PhonePC/2in1TabletTVWearable

isTraceEnabled(): boolean

判断当前是否开启应用trace捕获。

**元服务API**：从API version 19开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.HiviewDFX.HiTrace

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 使用[hitrace](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hitrace)命令行工具等方式开启采集时返回true。未开启采集或停止采集后返回false，此时调用HiTraceMeter性能跟踪打点接口无效。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. if (hiTraceMeter.isTraceEnabled()) {
2. // 业务流程......
3. } else {
4. // 业务流程......
5. }
```
