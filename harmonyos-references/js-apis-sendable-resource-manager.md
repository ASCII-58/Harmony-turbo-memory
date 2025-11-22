---
title: '@ohos.sendableResourceManager (资源管理)-ArkTS API-Localization Kit（本地化开发服务）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-sendable-resource-manager
generated: '2025-10-18 10:54:14'
---

资源管理导入sendableResourceManager模块，通过调用[resourceToSendableResource](js-apis-sendable-resource-manager.md#sendableresourcemanagerresourcetosendableresource)和[sendableResourceToResource](js-apis-sendable-resource-manager.md#sendableresourcemanagersendableresourcetoresource)方法可以将[Resource](js-apis-sendable-resource-manager.md#resource)对象和[SendableResource](js-apis-sendable-resource-manager.md#sendableresource)对象进行互转。

Resource对象通过转换为SendableResource对象后，可以被[Sendable类](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-sendable)持有。Sendable类在跨线程传输后，取出持有的SendableResource对象转为Resource对象，作为参数获取资源。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import sendableResourceManager from '@ohos.sendableResourceManager';
```

## sendableResourceManager.resourceToSendableResource

支持设备PhonePC/2in1TabletTVWearable

resourceToSendableResource(resource: Resource): SendableResource

将Resource对象转换为SendableResource对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Global.ResourceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| resource | [Resource](js-apis-sendable-resource-manager.md#resource) | 是 | Resource对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SendableResource](js-apis-sendable-resource-manager.md#sendableresource) | 转换后的SendableResource对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | If the input parameter invalid. Possible causes: 1.Incorrect parameter types; 2.Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```json
1. // 资源文件路径: src/main/resources/base/element/string.json
2. {
3. "string": [
4. {
5. "name": "test",
6. "value": "I'm a test string resource."
7. }
8. ]
9. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. import sendableResourceManager from '@ohos.sendableResourceManager';
2. import { BusinessError } from '@ohos.base';

4. try {
5. let sendableResource: sendableResourceManager.SendableResource = sendableResourceManager.resourceToSendableResource($r('app.string.test'));
6. } catch (error) {
7. let code = (error as BusinessError).code;
8. let message = (error as BusinessError).message;
9. console.error(`resourceToSendableResource failed, error code: ${code}, message: ${message}.`);
10. }
```

## sendableResourceManager.sendableResourceToResource

支持设备PhonePC/2in1TabletTVWearable

sendableResourceToResource(resource: SendableResource): Resource

将SendableResource对象转换为Resource对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Global.ResourceManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| resource | [SendableResource](js-apis-sendable-resource-manager.md#sendableresource) | 是 | SendableResource对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Resource](js-apis-sendable-resource-manager.md#resource) | 转换后的Resource对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | If the input parameter invalid. Possible causes: 1.Incorrect parameter types; 2.Parameter verification failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```json
1. // 资源文件路径: src/main/resources/base/element/string.json
2. {
3. "string": [
4. {
5. "name": "test",
6. "value": "I'm a test string resource."
7. }
8. ]
9. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. import sendableResourceManager from '@ohos.sendableResourceManager';
2. import { BusinessError } from '@ohos.base';

4. try {
5. let resource: sendableResourceManager.Resource = sendableResourceManager.sendableResourceToResource(sendableResourceManager.resourceToSendableResource($r('app.string.test')));
6. } catch (error) {
7. let code = (error as BusinessError).code;
8. let message = (error as BusinessError).message;
9. console.error(`resourceToSendableResource failed, error code: ${code}, message: ${message}.`);
10. }
```

## Resource

支持设备PhonePC/2in1TabletTVWearable

type Resource = _Resource

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Global.ResourceManager

| 类型 | 说明 |
| --- | --- |
| [_Resource](js-apis-resource.md#resource-1) | 表示Resource资源信息。 |

## SendableResource

支持设备PhonePC/2in1TabletTVWearable

type SendableResource = _SendableResource

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Global.ResourceManager

| 类型 | 说明 |
| --- | --- |
| [_SendableResource](js-apis-sendableresource.md#sendableresource-1) | 表示SendableResource资源信息。 |
