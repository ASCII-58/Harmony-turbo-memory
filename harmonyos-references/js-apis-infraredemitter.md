---
title: '@ohos.multimodalInput.infraredEmitter (红外管理)-ArkTS API-Input Kit（多模输入服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-infraredemitter
generated: '2025-10-18 12:11:24'
---

红外管理模块提供产生特定频率和大小的红外信号，以及查询设备支持的频率范围等功能。

说明

- 本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhoneTV

收起

自动换行

深色代码主题

复制

```javascript
1. import { infraredEmitter }
from '@kit.InputKit';
```

## infraredEmitter.transmitInfrared15+

支持设备PhoneTV

transmitInfrared(infraredFrequency: number, pattern: Array<number>): void

产生特定频率和特定电平大小的红外信号。

**需要权限**：ohos.permission.MANAGE_INPUT_INFRARED_EMITTER

**系统能力**：SystemCapability.MultimodalInput.Input. InfraredEmitter

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| infraredFrequency | number | 是 | 红外频率，单位：Hz。 |
| pattern | Array<number> | 是 | 红外电平信号，单位：μs。电平信号的数量取值范围为[0,1024]。电平信号的取值需大于0。  比如[100,200,300,400]该电平信号数组，其中100us为高电平信号、200us为低电平信号、300us为高电平信号、400us为低电平信号。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified.2.Incorrect parameter types.3.Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { infraredEmitter } from '@kit.InputKit';

3. @Entry
4. @Component
5. struct Index {
6. build() {
7. RelativeContainer() {
8. Text()
9. .onClick(() => {
10. try {
11. infraredEmitter.transmitInfrared(38000, [100, 200, 300, 400]);
12. } catch (error) {
13. console.error(`transmitInfrared failed, error: ${JSON.stringify(error, [`code`, `message`])}`);
14. }
15. })
16. }
17. }
18. }
```

## infraredEmitter.getInfraredFrequencies15+

支持设备PhoneTV

getInfraredFrequencies(): Array<InfraredFrequency>

查询设备支持的红外信号的频率范围。

**需要权限**：ohos.permission.MANAGE_INPUT_INFRARED_EMITTER

**系统能力**：SystemCapability.MultimodalInput.Input.InfraredEmitter

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Array<[InfraredFrequency](js-apis-infraredemitter.md#infraredfrequency15)> | 红外信号的频率范围，包含多组最大和最小频率。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { infraredEmitter } from '@kit.InputKit';

3. @Entry
4. @Component
5. struct Index {
6. build() {
7. RelativeContainer() {
8. Text()
9. .onClick(() => {
10. try {
11. let frequencies = infraredEmitter.getInfraredFrequencies();
12. console.info(`frequencies: ${JSON.stringify(frequencies)}`);
13. } catch (error) {
14. console.error(`Get infrared frequencies failed, error: ${JSON.stringify(error, [`code`, `message`])}`);
15. }
16. })
17. }
18. }
19. }
```

## InfraredFrequency15+

支持设备PhoneTV

红外信号的频率范围。

**系统能力**：SystemCapability.MultimodalInput.Input.InfraredEmitter

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| max | number | 否 | 否 | 最大支持频率，单位：Hz。 |
| min | number | 否 | 否 | 最小支持频率，单位：Hz。 |
