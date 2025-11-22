---
title: '@ohos.systemDateTime (系统时间、时区)-其他-ArkTS API-Basic Services Kit（基础服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-date-time
generated: '2025-10-18 11:59:22'
---

本模块主要由系统时间和系统时区功能组成。开发者可以设置、获取系统时间及系统时区。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { systemDateTime }
from '@kit.BasicServicesKit';
```

## TimeType10+

支持设备PhonePC/2in1TabletTVWearable

定义获取时间的枚举类型。

**系统能力**: SystemCapability.MiscServices.Time

| 名称 | 值 | 说明 |
| --- | --- | --- |
| STARTUP | 0 | 自系统启动以来经过的毫秒数，包括深度睡眠时间。 |
| ACTIVE | 1 | 自系统启动以来经过的毫秒数，不包括深度睡眠时间。 |

## systemDateTime.getCurrentTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getCurrentTime(isNano: boolean, callback: AsyncCallback<number>): void

获取自Unix纪元以来经过的时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getTime10+](js-apis-date-time.md#systemdatetimegettime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 是 | 返回结果是否为纳秒数。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自Unix纪元以来经过的时间戳。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getCurrentTime(true, (error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting currentTime : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getCurrentTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getCurrentTime(callback: AsyncCallback<number>): void

获取自Unix纪元以来经过的时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getTime10+](js-apis-date-time.md#systemdatetimegettime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自Unix纪元以来经过的时间戳(ms)。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getCurrentTime((error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting currentTime : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getCurrentTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getCurrentTime(isNano?: boolean): Promise<number>

获取自Unix纪元以来经过的时间，使用Promise异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getTime10+](js-apis-date-time.md#systemdatetimegettime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 否 | 返回结果是否为纳秒数,默认值为false。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回自Unix纪元以来经过的时间戳。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getCurrentTime().then((time: number) => {
5. console.info(`Succeeded in getting currentTime : ${time}`);
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
8. });
9. } catch(e) {
10. let error = e as BusinessError;
11. console.error(`Failed to get currentTime. message: ${error.message}, code: ${error.code}`);
12. }
```

## systemDateTime.getRealActiveTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealActiveTime(isNano: boolean, callback: AsyncCallback<number>): void

获取自系统启动以来经过的时间，不包括深度睡眠时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 是 | 返回结果是否为纳秒数。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自系统启动以来经过的时间，但不包括深度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealActiveTime(true, (error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting real active time : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getRealActiveTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealActiveTime(callback: AsyncCallback<number>): void

获取自系统启动以来经过的时间，不包括深度睡眠时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自系统启动以来经过的时间，但不包括度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealActiveTime((error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting real active time : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getRealActiveTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealActiveTime(isNano?: boolean): Promise<number>

获取自系统启动以来经过的时间，不包括深度睡眠时间，使用Promise异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 否 | 返回结果是否为纳秒数,默认值为false。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回自系统启动以来经过的时间，但不包括深度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealActiveTime().then((time: number) => {
5. console.info(`Succeeded in getting real active time : ${time}`);
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
8. });
9. } catch(e) {
10. let error = e as BusinessError;
11. console.error(`Failed to get real active time. message: ${error.message}, code: ${error.code}`);
12. }
```

## systemDateTime.getRealTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealTime(isNano: boolean, callback: AsyncCallback<number>): void

获取自系统启动以来经过的时间，包括深度睡眠时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 是 | 返回结果是否为纳秒数。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自系统启动以来经过的时间，包括深度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealTime(true, (error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting real time : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getRealTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealTime(callback: AsyncCallback<number>): void

获取自系统启动以来经过的时间，包括深度睡眠时间，使用callback异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<number> | 是 | 回调函数，返回自系统启动以来经过的时间，包括深度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealTime((error: BusinessError, time: number) => {
5. if (error) {
6. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting real time : ${time}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getRealTime(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getRealTime(isNano?: boolean): Promise<number>

获取自系统启动以来经过的时间，包括深度睡眠时间，使用Promise异步回调。

说明

从API version 9开始支持，从API Version 12开始废弃，建议使用[systemDateTime.getUptime10+](js-apis-date-time.md#systemdatetimegetuptime10)替代。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNano | boolean | 否 | 返回结果是否为纳秒数,默认值为false。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回自系统启动以来经过的时间，包括深度睡眠时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getRealTime().then((time: number) => {
5. console.info(`Succeeded in getting real time : ${time}`);
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
8. });
9. } catch(e) {
10. let error = e as BusinessError;
11. console.error(`Failed to get real time. message: ${error.message}, code: ${error.code}`);
12. }
```

## systemDateTime.getTime10+

支持设备PhonePC/2in1TabletTVWearable

getTime(isNanoseconds?: boolean): number

使用同步方式获取自Unix纪元以来到当前系统时间所经过的时间。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isNanoseconds | boolean | 否 | 返回结果是否为纳秒数。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。  默认值为false。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 自Unix纪元以来到当前系统时间所经过的时间。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let time: number = systemDateTime.getTime(true)
5. } catch(e) {
6. let error = e as BusinessError;
7. console.error(`Failed to get time. message: ${error.message}, code: ${error.code}`);
8. }
```

## systemDateTime.getUptime10+

支持设备PhonePC/2in1TabletTVWearable

getUptime(timeType: TimeType, isNanoseconds?: boolean): number

使用同步方式获取自系统启动以来经过的时间。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| timeType | [TimeType](js-apis-date-time.md#timetype10) | 是 | 获取时间的类型，仅能为STARTUP或者ACTIVE。 |
| isNanoseconds | boolean | 否 | 返回结果是否为纳秒数。  - true：表示返回结果为纳秒数(ns)。  - false：表示返回结果为毫秒数(ms)。  默认值为false。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 自系统启动以来经过的时间。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2.Incorrect parameter types; 3.Parameter verification  failed.This error code was added due to missing issues. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let time: number = systemDateTime.getUptime(systemDateTime.TimeType.ACTIVE, false);
5. } catch(e) {
6. let error = e as BusinessError;
7. console.error(`Failed to get uptime. message: ${error.message}, code: ${error.code}`);
8. }
```

## systemDateTime.getDate(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getDate(callback: AsyncCallback<Date>): void

获取当前系统日期，使用callback异步回调。

说明

从API version 9开始支持，从API 10开始废弃，建议使用new Date()替代，new Date()返回Date实例对象。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Date> | 是 | 回调函数，返回当前系统日期。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.System error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getDate((error: BusinessError, date: Date) => {
5. if (error) {
6. console.error(`Failed to get date. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in getting date : ${date}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get date. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getDate(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getDate(): Promise<Date>

获取当前系统日期，使用Promise异步回调。

说明

从API version 9开始支持，从API 10开始废弃，建议使用new Date()替代，new Date()返回Date实例对象。

**系统能力：** SystemCapability.MiscServices.Time

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Date> | Promise对象，返回当前系统日期。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1.System error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getDate().then((date: Date) => {
5. console.info(`Succeeded in getting date : ${date}`);
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to get date. message: ${error.message}, code: ${error.code}`);
8. });
9. } catch(e) {
10. let error = e as BusinessError;
11. console.error(`Failed to get date. message: ${error.message}, code: ${error.code}`);
12. }
```

## systemDateTime.getTimezone

支持设备PhonePC/2in1TabletTVWearable

getTimezone(callback: AsyncCallback<string>): void

获取系统时区，使用callback异步回调。

**系统能力：** SystemCapability.MiscServices.Time

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<string> | 是 | 回调函数，返回系统时区。具体可见[支持的系统时区](js-apis-date-time.md#支持的系统时区)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getTimezone((error: BusinessError, data: string) => {
5. if (error) {
6. console.error(`Failed to get timezone. message: ${error.message}, code: ${error.code}`);
7. return;
8. }
9. console.info(`Succeeded in get timezone : ${data}`);
10. });
11. } catch(e) {
12. let error = e as BusinessError;
13. console.error(`Failed to get timezone. message: ${error.message}, code: ${error.code}`);
14. }
```

## systemDateTime.getTimezone

支持设备PhonePC/2in1TabletTVWearable

getTimezone(): Promise<string>

获取系统时区，使用Promise异步回调。

**系统能力：** SystemCapability.MiscServices.Time

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回系统时区。具体可见[支持的系统时区](js-apis-date-time.md#支持的系统时区)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. systemDateTime.getTimezone().then((data: string) => {
5. console.info(`Succeeded in getting timezone: ${data}`);
6. }).catch((error: BusinessError) => {
7. console.error(`Failed to get timezone. message: ${error.message}, code: ${error.code}`);
8. });
9. } catch(e) {
10. let error = e as BusinessError;
11. console.error(`Failed to get timezone. message: ${error.message}, code: ${error.code}`);
12. }
```

## systemDateTime.getTimezoneSync10+

支持设备PhonePC/2in1TabletTVWearable

getTimezoneSync(): string

获取系统时区，使用同步方式。

**系统能力：** SystemCapability.MiscServices.Time

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回系统时区。具体可见[支持的系统时区](js-apis-date-time.md#支持的系统时区)。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. try {
4. let timezone: string = systemDateTime.getTimezoneSync();
5. } catch(e) {
6. let error = e as BusinessError;
7. console.error(`Failed to get timezone. message: ${error.message}, code: ${error.code}`);
8. }
```

## 支持的系统时区

支持设备PhonePC/2in1TabletTVWearable

支持的系统时区及各时区与0时区相比的偏移量(单位：h)可见下表。

| 时区 | 偏移量 |
| --- | --- |
| Antarctica/McMurdo | 12 |
| America/Argentina/Buenos_Aires | -3 |
| Australia/Sydney | 10 |
| America/Noronha | -2 |
| America/St_Johns | -3 |
| Africa/Kinshasa | 1 |
| America/Santiago | -3 |
| Asia/Shanghai | 8 |
| Asia/Nicosia | 3 |
| Europe/Berlin | 2 |
| America/Guayaquil | -5 |
| Europe/Madrid | 2 |
| Pacific/Pohnpei | 11 |
| America/Godthab | -2 |
| Asia/Jakarta | 7 |
| Pacific/Tarawa | 12 |
| Asia/Almaty | 6 |
| Pacific/Majuro | 12 |
| Asia/Ulaanbaatar | 8 |
| America/Mexico_City | -5 |
| Asia/Kuala_Lumpur | 8 |
| Pacific/Auckland | 12 |
| Pacific/Tahiti | -10 |
| Pacific/Port_Moresby | 10 |
| Asia/Gaza | 3 |
| Europe/Lisbon | 1 |
| Europe/Moscow | 3 |
| Europe/Kiev | 3 |
| Pacific/Wake | 12 |
| America/New_York | -4 |
| Asia/Tashkent | 5 |
