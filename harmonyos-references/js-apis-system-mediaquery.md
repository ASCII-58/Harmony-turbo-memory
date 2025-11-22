---
title: '@system.mediaquery (媒体查询)-已停止维护的接口-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-mediaquery
generated: '2025-10-18 04:17:50'
---

提供根据不同媒体类型定义不同的样式。

说明

- 从API Version 7 开始，该接口不再维护，推荐使用新接口[@ohos.mediaquery](js-apis-mediaquery.md)。
- 本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import mediaquery from '@system.mediaquery';
```

## mediaquery.matchMedia

支持设备PhonePC/2in1TabletTVWearable

matchMedia(condition: string): MediaQueryList

根据媒体查询条件，创建MediaQueryList对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| condition | string | 是 | 用于查询的条件。 |

**返回值：**

| 参数类型 | 说明 |
| --- | --- |
| MediaQueryList | 表示创建MediaQueryList对象的属性，详情见下表 MediaQueryList说明。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let mMediaQueryList = mediaquery.matchMedia('(max-width: 466)');
```

## MediaQueryEvent

支持设备PhonePC/2in1TabletTVWearable

定义MediaQuery事件。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| matches | boolean | 是 | 匹配结果。true表示满足查询条件，false表示不满足查询条件。 |

## MediaQueryList

支持设备PhonePC/2in1TabletTVWearable

定义MediaQuery列表信息。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| media | string | 否 | 序列化媒体查询条件，该参数为只读。 |
| matches | boolean | 是 | 匹配结果。 true表示满足查询条件，false表示不满足查询条件。 |

### onchange

支持设备PhonePC/2in1TabletTVWearable

onchange?: (matches: boolean) => void

matches状态变化时的执行函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| matches | boolean | 是 | matches状态变化时值。true表示满足查询条件，false表示不满足查询条件。 |

### MediaQueryList.addListener

支持设备PhonePC/2in1TabletTVWearable

addListener(callback: (event: MediaQueryEvent) => void): void

给MediaQueryList添加回调函数，回调函数应在onShow生命周期之前添加，即需要在onInit或onReady生命周期里添加。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | (event: MediaQueryEvent) => void | 是 | 匹配条件发生变化的响应函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import mediaquery, { MediaQueryEvent } from '@system.mediaquery';
2. let mMediaQueryList = mediaquery.matchMedia('(max-width: 466)');

4. function maxWidthMatch(e: MediaQueryEvent): void {
5. if(e.matches){
6. // do something
7. }
8. }
9. mMediaQueryList.addListener(maxWidthMatch);
```

### MediaQueryList.removeListener

支持设备PhonePC/2in1TabletTVWearable

removeListener(callback: (event: MediaQueryEvent) => void): void

移除MediaQueryList中的回调函数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | (event: MediaQueryEvent) => void) | 是 | 匹配条件发生变化的响应函数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import mediaquery, { MediaQueryEvent } from '@system.mediaquery';
2. let mMediaQueryList = mediaquery.matchMedia('(max-width: 466)');

4. function maxWidthMatch(e: MediaQueryEvent): void {
5. if(e.matches){
6. // do something
7. }
8. }
9. mMediaQueryList.removeListener(maxWidthMatch);
```
