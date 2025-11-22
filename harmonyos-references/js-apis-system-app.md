---
title: '@system.app (应用上下文)-已停止维护的接口-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-app
generated: '2025-10-18 04:16:44'
---

说明

本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearableLite Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import app, { AppResponse }
from '@system.app';
```

## App

支持设备PhonePC/2in1TabletTVWearableLite Wearable

### getInfo

支持设备PhonePC/2in1TabletTVWearableLite Wearable

static getInfo(): AppResponse

获取当前应用配置文件中声明的信息。在Stage模型下接口返回值为null。

从API Version9开始，推荐使用[bundleManager.getBundleInfoForSelf](js-apis-bundlemanager.md#bundlemanagergetbundleinfoforself)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Lite

**返回值：**

| 参数类型 | 说明 |
| --- | --- |
| [AppResponse](js-apis-system-app.md#appresponse) | 定义AppResponse信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import app, { AppResponse } from '@system.app';
2. export default class Info {
3. getInfo() {
4. let info:AppResponse = app.getInfo();
5. console.log(JSON.stringify(info));
6. }
7. }
```

### terminate

支持设备PhonePC/2in1TabletTVWearableLite Wearable

static terminate(): void

退出当前Ability。在Stage模型下接口功能不生效。

从API Version 7开始，推荐使用[@ohos.ability.featureAbility](js-apis-ability-featureability.md)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Lite

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import app, { AppResponse } from '@system.app';
2. export default class TerM {
3. terminate() {
4. app.terminate();
5. }
6. }
```

### setImageCacheCount7+

支持设备PhonePC/2in1TabletTVWearable

static setImageCacheCount(value: number): void

设置内存中缓存解码后图片的数量上限，提升再次加载同源图片的加载速度。如果不设置则默认为0，不进行缓存。缓存采用内置的LRU策略，新图片加载后，如果超过缓存上限，会删除最久未再次加载的缓存。建议根据应用内存需求，设置合理缓存数量，数字过大可能导致内存使用过高。

setImageCacheCount方法需要在@Entry标记的页面，[onPageShow](ts-custom-component-lifecycle.md#onpageshow)或[aboutToAppear](ts-custom-component-lifecycle.md#abouttoappear)里面设置才生效。

setImageCacheCount、setImageRawDataCacheSize、和setImageFileCacheSize并不灵活，后续不继续演进，对于复杂情况，更推荐使用[ImageKnife](https://gitcode.com/openharmony-tpc/ImageKnife)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 内存中解码后图片的缓存数量。number取值需大于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import app, { AppResponse } from '@system.app';

4. @Entry
5. @Component
6. struct Index {
7. onPageShow() {
8. // 设置解码后图片内存缓存上限为100张
9. app.setImageCacheCount(100);
10. console.info('Application onPageShow');
11. }
12. onDestroy() {
13. console.info('Application onDestroy');
14. }

16. build() {
17. Row(){
18. // xxxxxxxxxxxxx为图片地址
19. Image('xxxxxxxxxxxxx')
20. .width(200)
21. .height(50)
22. }.width('100%')
23. }
24. }
```

### setImageRawDataCacheSize7+

支持设备PhonePC/2in1TabletTVWearable

static setImageRawDataCacheSize(value: number): void

设置内存中缓存解码前图片数据的大小上限，单位为字节，提升再次加载同源图片的加载速度。如果不设置则默认为0，不进行缓存。缓存采用内置的LRU策略，新图片加载后，如果解码前数据超过缓存上限，会删除最久未再次加载的图片数据缓存。建议根据应用内存需求，设置合理缓存上限，过大可能导致应用内存使用过高。

setImageRawDataCacheSize方法需要在@Entry标记的页面，[onPageShow](ts-custom-component-lifecycle.md#onpageshow)或[aboutToAppear](ts-custom-component-lifecycle.md#abouttoappear)里面设置才生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 内存中解码前图片数据的缓存大小，单位为字节。number取值需大于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import app, { AppResponse } from '@system.app';

4. @Entry
5. @Component
6. struct Index {
7. onPageShow() {
8. // 设置解码前图片数据内存缓存上限为100MB (100MB=100*1024*1024B=104857600B)
9. app.setImageRawDataCacheSize(104857600);
10. console.info('Application onPageShow');
11. }
12. onDestroy() {
13. console.info('Application onDestroy');
14. }

16. build() {
17. Row(){
18. // xxxxxxxxxxxxx为图片地址
19. Image('xxxxxxxxxxxxx')
20. .width(200)
21. .height(50)
22. }.width('100%')
23. }
24. }
```

### setImageFileCacheSize7+

支持设备PhonePC/2in1TabletTVWearable

static setImageFileCacheSize(value: number): void

设置图片文件缓存的大小上限，单位为字节，提升再次加载同源图片的加载速度，特别是对网络图源会有较明显提升。如果不设置则默认为100MB。缓存采用内置的LRU策略，新图片加载后，如果超过文件缓存上限，会按照时间由远到近删除缓存图片文件直到缓存图片大小满足缓存上限。建议根据应用实际需求，设置合理文件缓存上限，数字过大可能导致磁盘空间占用过高。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 图片文件的缓存大小，单位为字节。number取值需大于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // app.ets
2. import app, { AppResponse } from '@system.app';

4. export default class OnC {
5. onCreate() {
6. app.setImageFileCacheSize(209715200);
7. // 设置图片文件数据缓存上限为200MB (200MB=200*1024*1024B=209715200B)
8. console.info('Application onCreate');
9. }
10. onDestroy() {
11. console.info('Application onDestroy');
12. }
13. }
```

### ScreenOnVisible(deprecated)

支持设备PhonePC/2in1TabletTVWearable

static screenOnVisible(options?: ScreenOnVisibleOptions): void

定义屏幕唤醒时是否保持应用可见。

该接口从API Version 8 开始废弃。

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ScreenOnVisibleOptions](js-apis-system-app.md#screenonvisibleoptions) | 否 | 当启动保活时，锁屏时将阻止系统返回桌面显示，以保持屏幕唤醒时应用可见。 |

### requestFullWindow(deprecated)

支持设备PhonePC/2in1TabletTVWearable

static requestFullWindow(options?: RequestFullWindowOptions): void

请求应用以全窗口运行，FA在某些场景下（如半模态FA）会以非全窗口运行，调用该接口会从非全窗口切换为全窗口运行，如果已经以全窗口运行则该接口调用无效。

从API Version 7开始，推荐使用[@ohos.window](arkts-apis-window.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [RequestFullWindowOptions](js-apis-system-app.md#requestfullwindowoptions) | 否 | 请求全屏时，设定非全屏到全屏的过渡时间，单位为毫秒，默认时间与非全屏到全屏的距离成正比。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import app, { AppResponse } from '@system.app';
2. export default class Req {
3. requestFullWindow() {
4. app.requestFullWindow({
5. duration: 200
6. });
7. }
8. }
```

## AppResponse

支持设备PhonePC/2in1TabletTVWearableLite Wearable

定义AppResponse信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** 以下各项对应的系统能力有所不同，详见下表。

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appID6+ | string | 是 | 表示应用的包名，用于标识应用的唯一性。  **系统能力：** SystemCapability.ArkUI.ArkUI.Full |
| appName | string | 是 | 表示应用的名称。  **系统能力：** SystemCapability.ArkUI.ArkUI.Lite |
| versionName | string | 是 | 表示应用的版本名称。  **系统能力：** SystemCapability.ArkUI.ArkUI.Lite |
| versionCode | number | 是 | 表示应用的版本号。  **系统能力：** SystemCapability.ArkUI.ArkUI.Lite |

## ScreenOnVisibleOptions

支持设备PhonePC/2in1TabletTVWearable

定义屏幕上可见接口的选项。

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| visible | boolean | 否 | 是否启动保活，默认值false。 |
| success | () => void | 否 | 接口调用成功的回调函数。 |
| fail | (data: string, code: number) => void | 否 | 接口调用失败的回调函数。 |
| complete | () => void | 否 | 接口调用结束的回调函数。 |

## RequestFullWindowOptions

支持设备PhonePC/2in1TabletTVWearable

定义RequestFullWindow接口的选项。

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| duration | number | 是 | 定义动画选项的持续时间，单位为毫秒。 |
