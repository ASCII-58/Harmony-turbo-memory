---
title: '@ohos.customization.customConfig (定制配置)-其他-ArkTS API-Basic Services Kit（基础服务）-基础功能-系统
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-customization-customconfig
generated: '2025-10-18 11:59:06'
---

本模块接口为应用提供定制配置的获取能力，如渠道号等。

说明

本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { customConfig }
from '@kit.BasicServicesKit';
```

## customConfig.getChannelId

支持设备PhonePC/2in1TabletTVWearable

getChannelId(): string

根据应用的BundleName获取渠道号。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Customization.CustomConfig

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 渠道号 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { customConfig } from '@kit.BasicServicesKit';

3. let channelId: string = customConfig.getChannelId();
4. console.info('app channelId is ' + channelId);
```
