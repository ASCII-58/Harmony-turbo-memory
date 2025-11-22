---
title: attributionManager（应用归因服务）-ArkTS API-AppGallery Kit（应用市场服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-attributionmanager
generated: '2025-10-18 17:05:05'
---

为媒体/分发平台提供向应用归因服务登记归因来源、开发者/归因监测平台向应用归因服务登记转化事件功能。

说明

调用接口需捕获异常。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { attributionManager }
from '@kit.AppGalleryKit';
```

## AdSourceInfo

支持设备PhoneTablet

媒体/分发平台登记的归因来源信息。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.AttributionManager

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| adTechId | string | 否 | 否 | 分发平台对应的归因角色ID，本次登记归因来源对应营销任务所归属的分发平台的标识符。  分发平台向应用归因云侧[注册归因角色](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-register#section11218192952612)时，由应用归因服务分配，长度固定为8字符。 |
| campaignId | string | 否 | 否 | 营销任务ID，登记归因来源对应的营销任务的ID，长度不超过6字符。 |
| destinationId | string | 否 | 否 | 开发者应用上架华为应用市场的AppId，长度不超过64个字符。  说明  您的应用ID参考[查看应用基本信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-appinfo-0000001100014694)获取。 |
| sourceType | [SourceType](store-attributionmanager.md#section648111185221) | 否 | 否 | 归因来源类型：   - 0：曝光。 - 1：点击。 |
| mmpIds | string[] | 否 | 是 | 本次广告投放，使用的归因监测平台对应的归因角色ID。最大数量2个，每个ID字符串长度固定为8字符。  如果调用方传递了归因监测平台ID，应用归因服务会向归因监测平台回传归因结果；如果调用方没有传递归因监测平台ID，则归因监测平台收不到回传的归因结果。 |
| serviceTag | string | 否 | 是 | 分发平台关注的业务信息，如创意、素材等，长度不超过32字符。  如果调用方传递了serviceTag，应用归因服务通过白名单方式向分发平台开放（白名单开放方式请联系华为运营）；如果调用方没有传递serviceTag，则分发平台收不到回传的serviceTag。 |
| nonce | string | 否 | 否 | 用于计算签名的随机数，每次广告请求，nonce唯一。长度固定为32字符。  同一个adTechId下，同一个nonce最多可以登记5次曝光，5次点击类型的归因来源信息。 |
| timestamp | number | 否 | 否 | unix时间戳，单位：毫秒，请求广告的时间戳。（即广告投放时间，登记归因来源时，要求广告时间与当前时间偏差不超过10分钟） |
| signature | string | 否 | 否 | 签名值，分发平台/媒体根据广告相应信息按照[归因来源签名计算规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appgallery-attribution-appendix-triger#section4208115642013)计算生成签名并提供，长度不超过800字符。 |

## AdTriggerInfo

支持设备PhoneTablet

开发者登记的转化事件信息。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.AttributionManager

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| businessScene | number | 否 | 是 | 业务场景值，在开发者登记转化时，用于标识开发者的业务场景。  取值范围：[0,99]。 |
| triggerData | number | 否 | 否 | 转化事件编码。  [标准转化事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-standard)取值范围：[1, 200]。  [自定义转化事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-attribution-trigger-custom)取值范围：[501, 600]。 |

## SourceType

支持设备PhoneTablet

归因来源类型的枚举。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.AttributionManager

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| IMPRESSION | 0 | 归因来源类型：曝光。 |
| CLICK | 1 | 归因来源类型：点击。 |

## attributionManager.registerSource

支持设备PhoneTablet

registerSource(adSourceInfo: AdSourceInfo): Promise<void>

登记归因来源接口，由媒体/分发平台接入注册。通过Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.AttributionManager

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| adSourceInfo | [AdSourceInfo](store-attributionmanager.md#section0594928105511) | 是 | 媒体/分发平台登记归因来源信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1009300001 | The specified service extension connect failed. |
| 1009300002 | System internal error. |
| 1009300003 | The identity check error. |
| 1009300004 | The sign check error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { hilog } from '@kit.PerformanceAnalysisKit';
2. import { attributionManager } from '@kit.AppGalleryKit';
3. import { SignUtil } from '../common/utils/SignUtil';  //参考指南附录生成签名方法部分代码
4. import { util } from '@kit.ArkTS';
5. import { BusinessError } from '@kit.BasicServicesKit';

7. const TAG: string = 'Attribution';

9. class  Attribution {
10. async registerSource(): Promise<void> {
11. try {
12. // 使用在应用归因服务云侧注册角色时，提供的公钥所对应的私钥
13. let privateKey: string =" ";
14. // 在应用归因云侧注册广告生态伙伴角色时，由应用归因服务分配
15. let adTechId: string = '20****8';
16. // 分发平台创建的营销任务id
17. let campaignId: string = '123456';
18. // 开发者应用上架华为应用市场的appId，不带C
19. let destinationId: string = '691****4';
20. // 归因监测平台id
21. let mmpIds: string[] = ['2f76e815'];
22. // 分发平台关注的业务信息
23. let serviceTag: string = 'testServiceTag';
24. // 用于计算签名的随机数，不带'-'
25. let nonce: string = util.generateRandomUUID().replace(/-/g, '');
26. // 时间戳
27. let timestamp: number = Date.now()
28. let adSourceInfo: attributionManager.AdSourceInfo = {
29. adTechId: adTechId,
30. campaignId: campaignId,
31. destinationId: destinationId,
32. // 归因来源类型：曝光
33. sourceType: attributionManager.SourceType.IMPRESSION,
34. mmpIds: mmpIds,
35. serviceTag: serviceTag,
36. nonce: nonce,
37. timestamp: timestamp,
38. // 签名值
39. signature: await SignUtil.getSign(SignUtil.genSignContent(adTechId, campaignId, destinationId, mmpIds, serviceTag, nonce, timestamp), privateKey)
40. };

42. attributionManager.registerSource(adSourceInfo).then(() => {
43. hilog.info(0, TAG, 'Succeeded in registering source.');
44. }).catch((error: BusinessError) => {
45. hilog.error(0, TAG, `registerSource error.code is ${error.code}, message is ${error.message}`);
46. })
47. } catch (error) {
48. hilog.error(0, TAG, `registerSource error.code is ${error.code}, message is ${error.message}`);
49. }
50. }
51. }
```

## attributionManager.registerTrigger

支持设备PhoneTablet

registerTrigger(adTriggerInfo: AdTriggerInfo): Promise<void>

登记转化接口，由开发者接入注册。通过Promise异步回调。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.AppGalleryService.AttributionManager

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| adTriggerInfo | [AdTriggerInfo](store-attributionmanager.md#section6127112918554) | 是 | 转化事件信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](store-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1009300001 | The specified service extension connect failed. |
| 1009300002 | System internal error. |
| 1009300003 | The identity check error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { attributionManager } from '@kit.AppGalleryKit';

5. const TAG: string = 'Attribution';

7. class Attribution {
8. registerTrigger(): void {
9. try {
10. let adTriggerInfo: attributionManager.AdTriggerInfo = {
11. businessScene: 5,
12. // 转化事件编码，从应用归因云端管理平台获取
13. triggerData: 123
14. };

16. attributionManager.registerTrigger(adTriggerInfo).then(() => {
17. hilog.info(0, TAG, 'Succeeded in registering triggerdata.');
18. }).catch((error: BusinessError) => {
19. hilog.error(0, TAG, `registerTrigger error.code is ${error.code}, message is ${error.message}`);
20. })
21. } catch (error) {
22. hilog.error(0, TAG, `registerTrigger error.code is ${error.code}, message is ${error.message}`);
23. }
24. }
25. }
```
