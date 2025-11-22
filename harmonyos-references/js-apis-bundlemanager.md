---
title: '@ohos.bundle.bundleManager (应用程序包管理模块)-通用能力的接口(推荐)-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundlemanager
generated: '2025-10-18 00:47:08'
---

本模块提供应用信息的查询能力，支持应用包信息[BundleInfo](js-apis-bundlemanager-bundleinfo.md)、应用程序信息[ApplicationInfo](js-apis-bundlemanager-applicationinfo.md)、UIAbility组件信息[AbilityInfo](js-apis-bundlemanager-abilityinfo.md)、ExtensionAbility组件信息[ExtensionAbilityInfo](js-apis-bundlemanager-extensionabilityinfo.md)等信息的查询。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager }
from '@kit.AbilityKit';
```

## BundleFlag

支持设备PhonePC/2in1TabletWearable

包信息标志，指示需要获取的包信息的内容。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| GET_BUNDLE_INFO_DEFAULT | 0x00000000 | 获取默认包信息，不包含signatureInfo、applicationInfo、hapModuleInfo、ability、extensionAbility和permission的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_APPLICATION | 0x00000001 | 用于获取包含applicationInfo的bundleInfo，获取的bundleInfo不包含signatureInfo、hapModuleInfo、ability、extensionAbility和permission的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_HAP_MODULE | 0x00000002 | 用于获取包含hapModuleInfo的bundleInfo，获取的bundleInfo不包含signatureInfo、applicationInfo、ability、extensionAbility和permission的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_ABILITY | 0x00000004 | 用于获取包含ability的bundleInfo，获取的bundleInfo不包含signatureInfo、applicationInfo、extensionAbility和permission的信息。单独使用不生效，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE一起使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_EXTENSION_ABILITY | 0x00000008 | 用于获取包含extensionAbility的bundleInfo，获取的bundleInfo不包含signatureInfo、applicationInfo、ability 和permission的信息。单独使用不生效，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE一起使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_REQUESTED_PERMISSION | 0x00000010 | 用于获取包含permission的bundleInfo。获取的bundleInfo不包含signatureInfo、applicationInfo、hapModuleInfo、extensionAbility和ability的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_METADATA | 0x00000020 | 用于获取applicationInfo、moduleInfo、abilityInfo和extensionAbilityInfo中包含的metadata。单独使用不生效，它需要与GET_BUNDLE_INFO_WITH_APPLICATION、GET_BUNDLE_INFO_WITH_HAP_MODULE、GET_BUNDLE_INFO_WITH_ABILITY、GET_BUNDLE_INFO_WITH_EXTENSION_ABILITY配合使用，其中：  - 获取applicationInfo中包含的metadata，需要与GET_BUNDLE_INFO_WITH_APPLICATION一起使用。  - 获取moduleInfo中包含的metadata，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE一起使用。  - 获取abilityInfo中包含的metadata，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE、GET_BUNDLE_INFO_WITH_ABILITY一起使用。  - 获取extensionAbilityInfo中包含的metadata，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE、GET_BUNDLE_INFO_WITH_EXTENSION_ABILITY一起使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_DISABLE | 0x00000040 | 用于获取application被禁用的BundleInfo和被禁用的Ability信息。获取的bundleInfo不包含signatureInfo、applicationInfo、hapModuleInfo、ability、extensionAbility和permission的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_SIGNATURE_INFO | 0x00000080 | 用于获取包含signatureInfo的bundleInfo。获取的bundleInfo不包含applicationInfo、hapModuleInfo、extensionAbility、ability和permission的信息。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_MENU11+ | 0x00000100 | 用于获取包含fileContextMenuConfig的bundleInfo。单独使用不生效，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE一起使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_ROUTER_MAP12+ | 0x00000200 | 用于获取包含routerMap的bundleInfo。单独使用不生效，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE一起使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| GET_BUNDLE_INFO_WITH_SKILL12+ | 0x00000800 | 用于获取包含skills的bundleInfo。单独使用不生效，需要与GET_BUNDLE_INFO_WITH_HAP_MODULE、GET_BUNDLE_INFO_WITH_ABILITY、GET_BUNDLE_INFO_WITH_EXTENSION_ABILITY一起使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## ExtensionAbilityType

支持设备PhonePC/2in1TabletWearable

扩展组件的类型。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FORM | 0 | [FormExtensionAbility](js-apis-app-form-formextensionability.md)：卡片扩展能力，提供卡片开发能力。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| WORK_SCHEDULER | 1 | [WorkSchedulerExtensionAbility](js-apis-workschedulerextensionability.md)：延时任务扩展能力，允许应用在系统闲时执行实时性不高的任务。 |
| INPUT_METHOD | 2 | [InputMethodExtensionAbility](js-apis-inputmethod-extension-ability.md)：输入法扩展能力，用于开发输入法应用。 |
| ACCESSIBILITY | 4 | [AccessibilityExtensionAbility](js-apis-application-accessibilityextensionability.md)：无障碍服务扩展能力，支持访问与操作前台界面。 |
| BACKUP | 9 | [BackupExtensionAbility](js-apis-application-backupextensionability.md)：数据备份扩展能力，提供应用数据的备份恢复能力。 |
| ENTERPRISE_ADMIN | 11 | [EnterpriseAdminExtensionAbility](js-apis-enterpriseadminextensionability.md)：企业设备管理扩展能力，提供企业管理时处理管理事件的能力，比如设备上应用安装事件、锁屏密码输入错误次数过多事件等。 |
| SHARE10+ | 16 | [ShareExtensionAbility](js-apis-app-ability-shareextensionability.md)：提供分享业务能力，为开发者提供基于UIExtension的分享业务模板。 |
| DRIVER10+ | 18 | [DriverExtensionAbility](js-apis-app-ability-driverextensionability.md)：驱动扩展能力，提供外设驱动扩展能力。应用配置了driver类型的ExtensionAbility后会被视为驱动应用，驱动应用在安装、卸载和恢复时不会区分用户，且创建新用户时也会安装设备上已有的驱动应用。例如，创建子用户时会默认安装主用户已有的驱动应用，在子用户上卸载驱动应用时，主用户上对应的驱动应用也会同时被卸载。 |
| ACTION10+ | 19 | [ActionExtensionAbility](js-apis-app-ability-actionextensionability.md)：自定义服务扩展能力，为开发者提供基于UIExtension的自定义操作业务模板。 |
| EMBEDDED_UI12+ | 21 | [EmbeddedUIExtensionAbility](js-apis-app-ability-embeddeduiextensionability.md)：嵌入式UI扩展能力，提供跨进程界面嵌入的能力。 |
| INSIGHT_INTENT_UI12+ | 22 | InsightIntentUIExtensionAbility：为开发者提供能被小艺意图调用，以窗口形态呈现内容的扩展能力。 |
| FENCE18+ | 24 | [FenceExtensionAbility](js-apis-app-ability-fenceextensionability.md)：为开发者提供地理围栏相关的能力，继承自ExtensionAbility。 |
| ASSET_ACCELERATION18+ | 26 | AssetAccelerationExtensionAbility：资源预下载扩展能力，提供在设备闲时状态，进行后台资源预下载的能力。 |
| FORM_EDIT18+ | 27 | [FormEditExtensionAbility](js-apis-app-form-formeditextensionability.md)：为开发者提供卡片编辑的能力，继承自UIExtensionAbility。 |
| DISTRIBUTED20+ | 28 | [DistributedExtensionAbility](js-apis-distributedextensionability.md)：提供分布式相关扩展能力，提供分布式创建、销毁、连接的生命周期回调。 |
| APP_SERVICE20+ | 29 | [AppServiceExtensionAbility](js-apis-app-ability-appserviceextensionability.md)：为企业普通应用提供后台服务能力。 |
| LIVE_FORM20+ | 30 | [LiveFormExtensionAbility](js-apis-app-form-liveformextensionability.md)：互动卡片相关扩展能力，提供互动卡片创建、销毁的生命周期回调。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| UNSPECIFIED | 255 | 不指定类型。 |
| CALLER_INFO_QUERY19+ | 25 | [CallerInfoQueryExtensionAbility](callservicekit-callerinfoquery-extension-ability.md)：为开发者提供来去电信息查询能力。 |

## PermissionGrantState

支持设备PhonePC/2in1TabletWearable

权限授予状态。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PERMISSION_DENIED | -1 | 拒绝授予权限。 |
| PERMISSION_GRANTED | 0 | 授予权限。 |

## SupportWindowMode

支持设备PhonePC/2in1TabletWearable

标识该组件所支持的窗口模式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FULL_SCREEN | 0 | 窗口支持全屏显示。 |
| SPLIT | 1 | 窗口支持分屏显示。 |
| FLOATING | 2 | 支持窗口化显示，即显示悬浮窗口。 |

## LaunchType

支持设备PhonePC/2in1TabletWearable

标识组件的[启动模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/uiability-launch-type)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SINGLETON | 0 | UIAbility的启动模式，表示单实例。 |
| MULTITON | 1 | UIAbility的启动模式，表示普通多实例。 |
| SPECIFIED | 2 | UIAbility的启动模式，表示该UIAbility内部根据业务自己指定多实例。 |

## AbilityType

支持设备PhonePC/2in1TabletWearable

标识Ability组件的类型。

**模型约束：** 仅可在FA模型下使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PAGE | 1 | UI界面类型的Ability。表示基于Page模板开发的FA，用于提供与用户交互的能力。 |
| SERVICE | 2 | 后台服务类型的Ability，无UI界面。表示基于Service模板开发的PA，用于提供后台运行任务的能力。 |
| DATA | 3 | 表示基于Data模板开发的PA，用于对外部提供统一的数据访问对象。 |

## DisplayOrientation

支持设备PhonePC/2in1TabletWearable

标识该Ability的显示模式。仅适用于FA模型的[PageAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pageability-overview)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNSPECIFIED | 0 | 表示未定义方向模式，由系统判定。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| LANDSCAPE | 1 | 表示横屏显示模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| PORTRAIT | 2 | 表示竖屏显示模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| FOLLOW_RECENT | 3 | 表示跟随上一个显示模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| LANDSCAPE_INVERTED | 4 | 表示反向横屏显示模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| PORTRAIT_INVERTED | 5 | 表示反向竖屏显示模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION | 6 | 表示传感器在旋转到横向和竖向时，页面会自动旋转。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_LANDSCAPE | 7 | 表示传感器在旋转到横向时，页面会自动旋转。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_PORTRAIT | 8 | 表示传感器在旋转到竖向时，页面会自动旋转。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_RESTRICTED | 9 | 表示受开关控制的自动旋转模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_LANDSCAPE_RESTRICTED | 10 | 表述受开关控制的自动横向旋转模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_PORTRAIT_RESTRICTED | 11 | 表示受开关控制的自动竖向旋转模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| LOCKED | 12 | 表示锁定模式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| AUTO_ROTATION_UNSPECIFIED12+ | 13 | 受开关控制和由系统判定的自动旋转模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| FOLLOW_DESKTOP12+ | 14 | 跟随桌面的旋转模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## CompatiblePolicy10+

支持设备PhonePC/2in1TabletWearable

标识动态共享库的版本兼容类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BACKWARD_COMPATIBILITY | 1 | 共享库是向后兼容类型。 |

## ModuleType

支持设备PhonePC/2in1TabletWearable

标识模块类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ENTRY | 1 | 应用的主模块，作为应用的入口，提供了应用的基础功能。 |
| FEATURE | 2 | 应用的动态特性模块，作为应用能力的扩展，可以根据用户的需求和设备类型进行选择性安装。 |
| SHARED | 3 | 应用的[动态共享库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)模块。 |

## BundleType

支持设备PhonePC/2in1TabletWearable

标识应用的类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| APP | 0 | 该Bundle是应用。 |
| ATOMIC_SERVICE | 1 | 该Bundle是元服务。 |

## MultiAppModeType12+

支持设备PhonePC/2in1TabletWearable

标识应用多开的模式类型。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNSPECIFIED | 0 | 未指定类型，表示[multiAppMode配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file#multiappmode标签)未配置时的默认状态。 |
| MULTI_INSTANCE | 1 | [多实例模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multiinstance)。常驻进程不支持该字段。 |
| APP_CLONE | 2 | [分身模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-clone)。 |

## AbilityFlag20+

支持设备PhonePC/2in1TabletWearable

Ability组件信息标志，指示需要获取的Ability组件信息的内容。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| GET_ABILITY_INFO_DEFAULT | 0x00000000 | 获取默认[AbilityInfo](js-apis-bundlemanager-abilityinfo.md)，获取的AbilityInfo不包含permissions、metadata、被禁用Ability对应的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_PERMISSION | 0x00000001 | 获取包含permissions的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_APPLICATION | 0x00000002 | 获取包含applicationInfo的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_METADATA | 0x00000004 | 获取包含metadata的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_DISABLE | 0x00000008 | 获取被禁用Ability对应的AbilityInfo。 |
| GET_ABILITY_INFO_ONLY_SYSTEM_APP | 0x00000010 | 获取系统应用对应的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_APP_LINKING | 0x00000040 | 获取通过[域名校验](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startup#section4452103365213)筛选的AbilityInfo。 |
| GET_ABILITY_INFO_WITH_SKILL | 0x00000080 | 获取包含skills的AbilityInfo。 |

## bundleManager.getBundleInfoForSelf

支持设备PhonePC/2in1TabletWearable

getBundleInfoForSelf(bundleFlags: number): Promise<BundleInfo>

根据给定的bundleFlags获取当前应用的BundleInfo，使用Promise异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[BundleInfo](js-apis-bundlemanager-bundleinfo.md)> | Promise对象，返回当前应用的BundleInfo。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 获取bundleInfo，包含带有metadataArray信息的appInfo信息
2. import { bundleManager } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_METADATA;

8. try {
9. bundleManager.getBundleInfoForSelf(bundleFlags).then((data) => {
10. hilog.info(0x0000, 'testTag', 'getBundleInfoForSelf successfully. Data: %{public}s', JSON.stringify(data));
11. }).catch((err: BusinessError) => {
12. hilog.error(0x0000, 'testTag', 'getBundleInfoForSelf failed. Cause: %{public}s', err.message);
13. });
14. } catch (err) {
15. let message = (err as BusinessError).message;
16. hilog.error(0x0000, 'testTag', 'getBundleInfoForSelf failed: %{public}s', message);
17. }
```

## bundleManager.getBundleInfoForSelf

支持设备PhonePC/2in1TabletWearable

getBundleInfoForSelf(bundleFlags: number, callback: AsyncCallback<BundleInfo>): void

根据给定的bundleFlags获取当前应用的BundleInfo，使用callback异步回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |
| callback | AsyncCallback<[BundleInfo](js-apis-bundlemanager-bundleinfo.md)> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的当前应用的BundleInfo；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 获取bundleInfo，包含permissions信息的abilitiesInfo信息
2. import { bundleManager }
from '@kit.AbilityKit';
3. import { BusinessError }
from '@kit.BasicServicesKit';
4. import { hilog }
from '@kit.PerformanceAnalysisKit';
6. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_HAP_MODULE | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_ABILITY | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_REQUESTED_PERMISSION;
8. try {
9. bundleManager.getBundleInfoForSelf(bundleFlags, (err, data) => {
10. if (err) {

11. hilog.error(0x0000, 'testTag', 'getBundleInfoForSelf failed: %{public}
s', err.message);
12. }
else {
13. hilog.info(0x0000, 'testTag', 'getBundleInfoForSelf successfully: %{public}
s', JSON.stringify(data));
14. }
15. }
);
16. }
catch (err) {

17. let message = (err as BusinessError).message;
18. hilog.error(0x0000, 'testTag', 'getBundleInfoForSelf failed: %{public}
s', message);
19. }
```

## bundleManager.getProfileByAbility

支持设备PhonePC/2in1TabletWearable

getProfileByAbility(moduleName: string, abilityName: string, metadataName: string, callback: AsyncCallback<Array<string>>): void

根据给定的moduleName、abilityName和metadataName（module.json5中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下的metadata标签的name）获取自身相应配置文件的json格式字符串，使用callback异步回调。

说明：

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| abilityName | string | 是 | 表示UIAbility组件的名称。 |
| metadataName | string | 是 | 表示UIAbility组件的[元信息名称](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#metadata标签)，即module.json5配置文件中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下的metadata标签的name。 |
| callback | AsyncCallback<Array<string>> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的Array<string>；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified abilityName is not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |
| 17700029 | The specified ability is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let abilityName = 'EntryAbility';
7. let metadataName = 'ability_metadata';

9. try {
10. bundleManager.getProfileByAbility(moduleName, abilityName, metadataName, (err, data) => {
11. if (err) {
12. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', err.message);
13. } else {
14. hilog.info(0x0000, 'testTag', 'getProfileByAbility successfully: %{public}s', JSON.stringify(data));
15. }
16. });
17. } catch (err) {
18. let message = (err as BusinessError).message;
19. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', message);
20. }
```

## bundleManager.getProfileByAbility

支持设备PhonePC/2in1TabletWearable

getProfileByAbility(moduleName: string, abilityName: string, metadataName?: string): Promise<Array<string>>

根据给定的moduleName、abilityName和metadataName（module.json5中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下的metadata标签的name）获取自身相应配置文件的json格式字符串，使用Promise异步回调。

说明：

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| abilityName | string | 是 | 表示UIAbility组件的名称。 |
| metadataName | string | 否 | 表示UIAbility组件的元信息名称，即module.json5配置文件中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下的metadata标签的name，默认值为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<string>> | Promise对象，返回Array<string>。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified abilityName is not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |
| 17700029 | The specified ability is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let abilityName = 'EntryAbility';

8. try {
9. // 通过模块名称和ability名称获取相应配置文件的json格式字符串信息
10. bundleManager.getProfileByAbility(moduleName, abilityName).then((data) => {
11. hilog.info(0x0000, 'testTag', 'getProfileByAbility successfully. Data: %{public}s', JSON.stringify(data));
12. }).catch((err: BusinessError) => {
13. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', err.message);
14. });
15. } catch (err) {
16. let message = (err as BusinessError).message;
17. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', message);
18. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let abilityName = 'EntryAbility';
7. let metadataName = 'ability_metadata';

9. try {
10. // 通过模块名称，ability名称和UIAbility组件的元信息名称获取自身相应配置文件的json格式字符串信息
11. bundleManager.getProfileByAbility(moduleName, abilityName, metadataName).then((data) => {
12. hilog.info(0x0000, 'testTag', 'getProfileByAbility successfully. Data: %{public}s', JSON.stringify(data));
13. }).catch((err: BusinessError) => {
14. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', err.message);
15. });
16. } catch (err) {
17. let message = (err as BusinessError).message;
18. hilog.error(0x0000, 'testTag', 'getProfileByAbility failed. Cause: %{public}s', message);
19. }
```

## bundleManager.getProfileByAbilitySync10+

支持设备PhonePC/2in1TabletWearable

getProfileByAbilitySync(moduleName: string, abilityName: string, metadataName?: string): Array<string>

以同步方法根据给定的moduleName、abilityName和metadataName（module.json5中[metadata标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#metadata标签)下的name）获取自身相应配置文件的json格式字符串，返回对象为string数组。

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| abilityName | string | 是 | 表示UIAbility组件的名称。 |
| metadataName | string | 否 | 表示UIAbility组件的元信息名称，即module.json5配置文件中[abilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#abilities标签)下的metadata标签的name，默认值为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 数组对象，返回Array<string>。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified abilityName is not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |
| 17700029 | The specified ability is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let abilityName = 'EntryAbility';

8. try {
9. // 通过模块名称和ability名称获取相应配置文件的json格式字符串信息
10. let data = bundleManager.getProfileByAbilitySync(moduleName, abilityName);
11. hilog.info(0x0000, 'testTag', 'getProfileByAbilitySync successfully. Data: %{public}s', JSON.stringify(data));
12. } catch (err) {
13. let message = (err as BusinessError).message;
14. hilog.error(0x0000, 'testTag', 'getProfileByAbilitySync failed. Cause: %{public}s', message);
15. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName: string = 'entry';
6. let abilityName: string = 'EntryAbility';
7. let metadataName: string = 'ability_metadata';

9. try {
10. // 通过模块名称，ability名称和UIAbility组件的元信息名称获取相应配置文件的json格式字符串信息
11. let data = bundleManager.getProfileByAbilitySync(moduleName, abilityName, metadataName);
12. hilog.info(0x0000, 'testTag', 'getProfileByAbilitySync successfully. Data: %{public}s', JSON.stringify(data));
13. } catch (err) {
14. let message = (err as BusinessError).message;
15. hilog.error(0x0000, 'testTag', 'getProfileByAbilitySync failed. Cause: %{public}s', message);
16. }
```

## bundleManager.getProfileByExtensionAbility

支持设备PhonePC/2in1TabletWearable

getProfileByExtensionAbility(moduleName: string, extensionAbilityName: string, metadataName: string, callback: AsyncCallback<Array<string>>): void

根据给定的moduleName、extensionAbilityName和metadataName（module.json5中[metadata标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#metadata标签)下的name）获取自身相应配置文件的json格式字符串，使用callback异步回调。

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| extensionAbilityName | string | 是 | 表示ExtensionAbility组件的名称。 |
| metadataName | string | 是 | 表示ExtensionAbility组件的元信息名称，即module.json5配置文件中[extensionAbilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#extensionabilities标签)下的metadata标签的name。 |
| callback | AsyncCallback<Array<string>> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的Array<string>；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified extensionAbilityName not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let extensionAbilityName = 'com.example.myapplication.extension';
7. let metadataName = 'ability_metadata';

9. try {
10. bundleManager.getProfileByExtensionAbility(moduleName, extensionAbilityName, metadataName, (err, data) => {
11. if (err) {
12. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed: %{public}s', err.message);
13. } else {
14. hilog.info(0x0000, 'testTag', 'getProfileByExtensionAbility successfully: %{public}s', JSON.stringify(data));
15. }
16. });
17. } catch (err) {
18. let message = (err as BusinessError).message;
19. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed: %{public}s', message);
20. }
```

## bundleManager.getProfileByExtensionAbility

支持设备PhonePC/2in1TabletWearable

getProfileByExtensionAbility(moduleName: string, extensionAbilityName: string, metadataName?: string): Promise<Array<string>>

根据给定的moduleName、extensionAbilityName和metadataName（module.json5中[metadata标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#metadata标签)下的name）获取自身相应配置文件的json格式字符串，使用Promise异步回调。

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| extensionAbilityName | string | 是 | 表示ExtensionAbility组件的名称。 |
| metadataName | string | 否 | 表示ExtensionAbility组件的元信息名称，即module.json5配置文件中[extensionAbilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#extensionabilities标签)下的metadata标签的name，默认值为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<string>> | Promise对象，返回Array<string>对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified extensionAbilityName not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let extensionAbilityName = 'com.example.myapplication.extension';
7. let metadataName = 'ability_metadata';

9. try {
10. bundleManager.getProfileByExtensionAbility(moduleName, extensionAbilityName).then((data) => {
11. hilog.info(0x0000, 'testTag', 'getProfileByExtensionAbility successfully. Data: %{public}s', JSON.stringify(data));
12. }).catch((err: BusinessError) => {
13. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed. Cause: %{public}s', err.message);
14. });
15. } catch (err) {
16. let message = (err as BusinessError).message;
17. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed. Cause: %{public}s', message);
18. }

20. try {
21. bundleManager.getProfileByExtensionAbility(moduleName, extensionAbilityName, metadataName).then((data) => {
22. hilog.info(0x0000, 'testTag', 'getProfileByExtensionAbility successfully. Data: %{public}s', JSON.stringify(data));
23. }).catch((err: BusinessError) => {
24. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed. Cause: %{public}s', err.message);
25. });
26. } catch (err) {
27. let message = (err as BusinessError).message;
28. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbility failed. Cause: %{public}s', message);
29. }
```

## bundleManager.getProfileByExtensionAbilitySync10+

支持设备PhonePC/2in1TabletWearable

getProfileByExtensionAbilitySync(moduleName: string, extensionAbilityName: string, metadataName?: string): Array<string>

以同步方法根据给定的moduleName、extensionAbilityName和metadataName（module.json5中[metadata标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#metadata标签)下的name）获取自身相应配置文件的json格式字符串，返回对象为string数组。

如果配置文件信息采用了资源引用格式，则返回值将保持资源引用格式（例如 $string:res_id），开发者可以通过[资源管理模块](js-apis-resource-manager.md)的相关接口，来获取引用的资源。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| moduleName | string | 是 | 表示Module名称。 |
| extensionAbilityName | string | 是 | 表示ExtensionAbility组件的名称。 |
| metadataName | string | 否 | 表示ExtensionAbility组件的元信息名称，即module.json5配置文件中[extensionAbilities标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#extensionabilities标签)下的metadata标签的name，默认值为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 返回Array<string>对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700002 | The specified moduleName is not existed. |
| 17700003 | The specified extensionAbilityName not existed. |
| 17700024 | Failed to get the profile because there is no profile in the HAP. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let moduleName = 'entry';
6. let extensionAbilityName = 'com.example.myapplication.extension';
7. let metadataName = 'ability_metadata';

9. try {
10. let data = bundleManager.getProfileByExtensionAbilitySync(moduleName, extensionAbilityName);
11. hilog.info(0x0000, 'testTag', 'getProfileByExtensionAbilitySync successfully. Data: %{public}s', JSON.stringify(data));
12. } catch (err) {
13. let message = (err as BusinessError).message;
14. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbilitySync failed. Cause: %{public}s', message);
15. }

17. try {
18. let data = bundleManager.getProfileByExtensionAbilitySync(moduleName, extensionAbilityName, metadataName);
19. hilog.info(0x0000, 'testTag', 'getProfileByExtensionAbilitySync successfully. Data: %{public}s', JSON.stringify(data));
20. } catch (err) {
21. let message = (err as BusinessError).message;
22. hilog.error(0x0000, 'testTag', 'getProfileByExtensionAbilitySync failed. Cause: %{public}s', message);
23. }
```

## bundleManager.getBundleInfoForSelfSync10+

支持设备PhonePC/2in1TabletWearable

getBundleInfoForSelfSync(bundleFlags: number): BundleInfo

以同步方法根据给定的bundleFlags获取当前应用的BundleInfo。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [BundleInfo](js-apis-bundlemanager-bundleinfo.md) | 返回BundleInfo对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_REQUESTED_PERMISSION;

7. try {
8. let data = bundleManager.getBundleInfoForSelfSync(bundleFlags);
9. hilog.info(0x0000, 'testTag', 'getBundleInfoForSelfSync successfully: %{public}s', JSON.stringify(data));
10. } catch (err) {
11. let message = (err as BusinessError).message;
12. hilog.error(0x0000, 'testTag', 'getBundleInfoForSelfSync failed: %{public}s', message);
13. }
```

## bundleManager.canOpenLink12+

支持设备PhonePC/2in1TabletWearable

canOpenLink(link: string): boolean

根据给定的链接判断目标应用是否可访问，链接中的scheme需要在[module.json5文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)的querySchemes字段下配置。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| link | string | 是 | 表示需要查询的链接。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true表示给定的链接可以打开，返回false表示给定的链接不能打开。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700055 | The specified link is invalid. |
| 17700056 | The scheme of the specified link is not in the querySchemes. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. try {
6. let link = 'welink://';
7. let data = bundleManager.canOpenLink(link);
8. hilog.info(0x0000, 'testTag', 'canOpenLink successfully: %{public}s', JSON.stringify(data));
9. } catch (err) {
10. let message = (err as BusinessError).message;
11. hilog.error(0x0000, 'testTag', 'canOpenLink failed: %{public}s', message);
12. }
```

## bundleManager.getLaunchWant13+

支持设备PhonePC/2in1TabletWearable

getLaunchWant(): Want

获取本应用[入口UIAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-glossary#uiability)的Want参数。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Want](js-apis-app-ability-want.md) | 返回包含bundleName和abilityName的Want对象。 |

**错误码：**

以下错误码的详细介绍请参见[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 17700072 | The launch want is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { bundleManager } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. try {
6. let want = bundleManager.getLaunchWant();
7. hilog.info(0x0000, 'testTag', 'getLaunchWant ability name: %{public}s', want.abilityName);
8. hilog.info(0x0000, 'testTag', 'getLaunchWant bundle name: %{public}s', want.bundleName);
9. } catch (error) {
10. let message = (error as BusinessError).message;
11. hilog.error(0x0000, 'testTag', 'getLaunchWant failed: %{public}s', message);
12. }
```

## bundleManager.getBundleInfo14+

支持设备PhonePC/2in1TabletWearable

getBundleInfo(bundleName: string, bundleFlags: number, userId: number, callback: AsyncCallback<BundleInfo>): void

根据给定的bundleName、bundleFlags和userId获取[BundleInfo](js-apis-bundlemanager-bundleinfo.md)，使用callback异步回调。

获取调用方自身信息时不需要权限。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要查询的应用Bundle名称。 |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |
| userId | number | 是 | 表示用户ID，可以通过[getOsAccountLocalId接口](js-apis-osaccount.md#getosaccountlocalid9)获取。 |
| callback | AsyncCallback<[BundleInfo](js-apis-bundlemanager-bundleinfo.md)> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的bundleInfo；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700001 | The specified bundleName is not found. |
| 17700004 | The specified user ID is not found. |
| 17700026 | The specified bundle is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 额外获取包含AbilityInfo信息的bundleInfo
2. import { bundleManager } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. let bundleName = 'com.example.myapplication';
7. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_HAP_MODULE | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_ABILITY;
8. let userId = 100;

10. try {
11. bundleManager.getBundleInfo(bundleName, bundleFlags, userId, (err, data) => {
12. if (err) {
13. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', err.message);
14. } else {
15. hilog.info(0x0000, 'testTag', 'getBundleInfo successfully: %{public}s', JSON.stringify(data));
16. }
17. });
18. } catch (err) {
19. let message = (err as BusinessError).message;
20. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', message);
21. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // 额外获取包含ApplicationInfo中的metadata的bundleInfo
2. import { bundleManager } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. let bundleName = 'com.example.myapplication';
7. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_METADATA;
8. let userId = 100;

10. try {
11. bundleManager.getBundleInfo(bundleName, bundleFlags, userId, (err, data) => {
12. if (err) {
13. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', err.message);
14. } else {
15. hilog.info(0x0000, 'testTag', 'getBundleInfo successfully: %{public}s', JSON.stringify(data));
16. }
17. });
18. } catch (err) {
19. let message = (err as BusinessError).message;
20. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', message);
21. }
```

## bundleManager.getBundleInfo14+

支持设备PhonePC/2in1TabletWearable

getBundleInfo(bundleName: string, bundleFlags: number, callback: AsyncCallback<BundleInfo>): void

根据给定的bundleName和bundleFlags获取BundleInfo，使用callback异步回调。

获取调用方自身的信息时不需要权限。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要查询的应用Bundle名称。 |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |
| callback | AsyncCallback<[BundleInfo](js-apis-bundlemanager-bundleinfo.md)> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的BundleInfo；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700001 | The specified bundleName is not found. |
| 17700026 | The specified bundle is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 额外获取extensionAbility
2. import { bundleManager } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. let bundleName = 'com.example.myapplication';
7. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_HAP_MODULE | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_EXTENSION_ABILITY;

9. try {
10. bundleManager.getBundleInfo(bundleName, bundleFlags, (err, data) => {
11. if (err) {
12. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', err.message);
13. } else {
14. hilog.info(0x0000, 'testTag', 'getBundleInfo successfully: %{public}s', JSON.stringify(data));
15. }
16. });
17. } catch (err) {
18. let message = (err as BusinessError).message;
19. hilog.error(0x0000, 'testTag', 'getBundleInfo failed: %{public}s', message);
20. }
```

## bundleManager.getBundleInfo14+

支持设备PhonePC/2in1TabletWearable

getBundleInfo(bundleName: string, bundleFlags: number, userId?: number): Promise<BundleInfo>

根据给定的bundleName、bundleFlags和userId获取BundleInfo，使用Promise异步回调。

获取调用方自身的信息时不需要权限。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要查询的应用Bundle名称。 |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |
| userId | number | 否 | 表示用户ID，可以通过[getOsAccountLocalId接口](js-apis-osaccount.md#getosaccountlocalid9)获取，默认值：调用方所在用户，取值范围：大于等于0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[BundleInfo](js-apis-bundlemanager-bundleinfo.md)> | Promise对象，返回BundleInfo。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700001 | The specified bundleName is not found. |
| 17700004 | The specified user ID is not found. |
| 17700026 | The specified bundle is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 额外获取ApplicationInfo和SignatureInfo
2. import { bundleManager } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. let bundleName = 'com.example.myapplication';
7. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION | bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_SIGNATURE_INFO;
8. let userId = 100;

10. try {
11. bundleManager.getBundleInfo(bundleName, bundleFlags, userId).then((data) => {
12. hilog.info(0x0000, 'testTag', 'getBundleInfo successfully. Data: %{public}s', JSON.stringify(data));
13. }).catch((err: BusinessError) => {
14. hilog.error(0x0000, 'testTag', 'getBundleInfo failed. Cause: %{public}s', err.message);
15. });
16. } catch (err) {
17. let message = (err as BusinessError).message;
18. hilog.error(0x0000, 'testTag', 'getBundleInfo failed. Cause: %{public}s', message);
19. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let bundleName = 'com.example.myapplication';
6. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_DEFAULT;

8. try {
9. bundleManager.getBundleInfo(bundleName, bundleFlags).then((data) => {
10. hilog.info(0x0000, 'testTag', 'getBundleInfo successfully. Data: %{public}s', JSON.stringify(data));
11. }).catch((err: BusinessError) => {
12. hilog.error(0x0000, 'testTag', 'getBundleInfo failed. Cause: %{public}s', err.message);
13. });
14. } catch (err) {
15. let message = (err as BusinessError).message;
16. hilog.error(0x0000, 'testTag', 'getBundleInfo failed. Cause: %{public}s', message);
17. }
```

## bundleManager.getBundleInfoSync14+

支持设备PhonePC/2in1TabletWearable

getBundleInfoSync(bundleName: string, bundleFlags: number, userId: number): BundleInfo

以同步方法根据给定的bundleName、bundleFlags和userId获取BundleInfo。

获取调用方自身的信息时不需要权限。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要查询的应用Bundle名称。 |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |
| userId | number | 是 | 表示用户ID，可以通过[getOsAccountLocalId接口](js-apis-osaccount.md#getosaccountlocalid9)获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [BundleInfo](js-apis-bundlemanager-bundleinfo.md) | 返回BundleInfo对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700001 | The specified bundleName is not found. |
| 17700004 | The specified user ID is not found. |
| 17700026 | The specified bundle is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let bundleName = 'com.example.myapplication';
6. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_REQUESTED_PERMISSION;
7. let userId = 100;

9. try {
10. let data = bundleManager.getBundleInfoSync(bundleName, bundleFlags, userId);
11. hilog.info(0x0000, 'testTag', 'getBundleInfoSync successfully: %{public}s', JSON.stringify(data));
12. } catch (err) {
13. let message = (err as BusinessError).message;
14. hilog.error(0x0000, 'testTag', 'getBundleInfoSync failed: %{public}s', message);
15. }
```

## bundleManager.getBundleInfoSync14+

支持设备PhonePC/2in1TabletWearable

getBundleInfoSync(bundleName: string, bundleFlags: number): BundleInfo

以同步方法根据给定的bundleName、bundleFlags获取调用方所在用户下的BundleInfo。

获取调用方自身的信息时不需要权限。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 表示要查询的应用Bundle名称。 |
| [bundleFlags](js-apis-bundlemanager.md#bundleflag) | number | 是 | 指定返回的BundleInfo所包含的信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [BundleInfo](js-apis-bundlemanager-bundleinfo.md) | 返回BundleInfo对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700001 | The specified bundleName is not found. |
| 17700026 | The specified bundle is disabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let bundleName = 'com.example.myapplication';
6. let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_REQUESTED_PERMISSION;
7. try {
8. let data = bundleManager.getBundleInfoSync(bundleName, bundleFlags);
9. hilog.info(0x0000, 'testTag', 'getBundleInfoSync successfully: %{public}s', JSON.stringify(data));
10. } catch (err) {
11. let message = (err as BusinessError).message;
12. hilog.error(0x0000, 'testTag', 'getBundleInfoSync failed: %{public}s', message);
13. }
```

## bundleManager.getBundleNameByUid14+

支持设备PhonePC/2in1TabletWearable

getBundleNameByUid(uid: number, callback: AsyncCallback<string>): void

根据给定的uid获取对应应用的bundleName，使用callback异步回调。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 表示应用程序的UID。 |
| callback | AsyncCallback<string> | 是 | [回调函数](js-apis-base.md#asynccallback)，当获取成功时，err为null，data为获取到的BundleName；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700021 | The uid is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let uid = 20010005;
6. try {
7. bundleManager.getBundleNameByUid(uid, (err, data) => {
8. if (err) {
9. hilog.error(0x0000, 'testTag', 'getBundleNameByUid failed: %{public}s', err.message);
10. } else {
11. hilog.info(0x0000, 'testTag', 'getBundleNameByUid successfully: %{public}s', JSON.stringify(data));
12. }
13. });
14. } catch (err) {
15. let message = (err as BusinessError).message;
16. hilog.error(0x0000, 'testTag', 'getBundleNameByUid failed: %{public}s', message);
17. }
```

## bundleManager.getBundleNameByUid14+

支持设备PhonePC/2in1TabletWearable

getBundleNameByUid(uid: number): Promise<string>

根据给定的uid获取对应应用的bundleName，使用Promise异步回调。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 表示应用程序的UID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象，返回bundleName。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700021 | The uid is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let uid = 20010005;
6. try {
7. bundleManager.getBundleNameByUid(uid).then((data) => {
8. hilog.info(0x0000, 'testTag', 'getBundleNameByUid successfully. Data: %{public}s', JSON.stringify(data));
9. }).catch((err: BusinessError) => {
10. hilog.error(0x0000, 'testTag', 'getBundleNameByUid failed. Cause: %{public}s', err.message);
11. });
12. } catch (err) {
13. let message = (err as BusinessError).message;
14. hilog.error(0x0000, 'testTag', 'getBundleNameByUid failed. Cause: %{public}s', message);
15. }
```

## bundleManager.getBundleNameByUidSync14+

支持设备PhonePC/2in1TabletWearable

getBundleNameByUidSync(uid: number): string

以同步方法根据给定的uid获取对应应用的bundleName。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 表示应用程序的UID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回获取到的bundleName。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700021 | The uid is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let uid = 20010005;
6. try {
7. let data = bundleManager.getBundleNameByUidSync(uid);
8. hilog.info(0x0000, 'testTag', 'getBundleNameByUidSync successfully. Data: %{public}s', JSON.stringify(data));
9. } catch (err) {
10. let message = (err as BusinessError).message;
11. hilog.error(0x0000, 'testTag', 'getBundleNameByUidSync failed. Cause: %{public}s', message);
12. }
```

## bundleManager.getAppCloneIdentity14+

支持设备PhonePC/2in1TabletWearable

getAppCloneIdentity(uid: number): Promise<AppCloneIdentity>;

根据uid查询分身应用的包名和分身索引。使用Promise异步回调。

**需要权限：** ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 表示应用程序的UID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AppCloneIdentity](js-apis-bundlemanager-bundleinfo.md#appcloneidentity14)> | Promise对象，返回<AppCloneIdentity>。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 17700021 | The uid is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let uid = 20010005;

7. try {
8. bundleManager.getAppCloneIdentity(uid).then((res) => {
9. hilog.info(0x0000, 'testTag', 'getAppCloneIdentity res = %{public}s', JSON.stringify(res));
10. }).catch((err: BusinessError) => {
11. hilog.error(0x0000, 'testTag', 'getAppCloneIdentity failed. Cause: %{public}s', err.message);
12. });
13. } catch (err) {
14. let message = (err as BusinessError).message;
15. hilog.error(0x0000, 'testTag', 'getAppCloneIdentity failed. Cause: %{public}s', message);
16. }
```

## bundleManager.getSignatureInfo18+

支持设备PhonePC/2in1TabletWearable

getSignatureInfo(uid: number): SignatureInfo

根据给定的uid获取对应应用的[签名信息](js-apis-bundlemanager-bundleinfo.md#signatureinfo)。

**需要权限：** ohos.permission.GET_SIGNATURE_INFO

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uid | number | 是 | 表示应用程序的UID。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SignatureInfo](js-apis-bundlemanager-bundleinfo.md#signatureinfo) | 返回SignatureInfo对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 17700021 | The uid is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let uid = 20010005; // uid需要替换为对应应用程序的UID。
6. try {
7. let data = bundleManager.getSignatureInfo(uid);
8. hilog.info(0x0000, 'testTag', 'getSignatureInfo successfully. Data: %{public}s', JSON.stringify(data));
9. } catch (err) {
10. let message = (err as BusinessError).message;
11. hilog.error(0x0000, 'testTag', 'getSignatureInfo failed. Cause: %{public}s', message);
12. }
```

## bundleManager.getAbilityInfo20+

支持设备PhonePC/2in1TabletWearable

getAbilityInfo(uri: string, abilityFlags: number): Promise<Array<AbilityInfo>>

获取指定资源标识符和组件信息标志对应的Ability信息，使用Promise异步回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**需要权限：** ohos.permission.GET_ABILITY_INFO

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

**设备行为差异：** 该接口仅在PC/2in1设备中可正常调用，在其他设备中返回201错误码。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 是 | 表示统一资源标识符URI，取值与[module.json5配置文件中skills下的uris字段](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#skills标签)相对应。 |
| abilityFlags | number | 是 | 表示[Ability组件信息标志](js-apis-bundlemanager.md#abilityflag20)，指示需要获取的Ability组件信息的内容。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[AbilityInfo](js-apis-bundlemanager-abilityinfo.md)>> | Promise对象，返回获取到的Ability信息数组。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ohos.bundle错误码](errorcode-bundle.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 17700003 | The ability is not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { bundleManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let abilityFlags = bundleManager.AbilityFlag.GET_ABILITY_INFO_WITH_APPLICATION;
5. let uri = "https://www.example.com";

7. try {
8. bundleManager.getAbilityInfo(uri, abilityFlags).then((data) => {
9. console.info('getAbilityInfo successfully. Data: ' + JSON.stringify(data));
10. }).catch((err: BusinessError) => {
11. let message = (err as BusinessError).message;
12. console.error('getAbilityInfo failed. Cause: ' + message);
13. });
14. } catch (err) {
15. let message = (err as BusinessError).message;
16. console.error('getAbilityInfo failed. Cause: ' + message);
17. }
```

## ApplicationInfo

支持设备PhonePC/2in1TabletWearable

type ApplicationInfo = _ApplicationInfo

应用程序信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_ApplicationInfo](js-apis-bundlemanager-applicationinfo.md#applicationinfo-1) | 应用程序信息。 |

## ModuleMetadata10+

支持设备PhonePC/2in1TabletWearable

type ModuleMetadata = _ModuleMetadata

模块的元数据信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_ModuleMetadata](js-apis-bundlemanager-applicationinfo.md#modulemetadata10) | 模块的元数据信息。 |

## Metadata

支持设备PhonePC/2in1TabletWearable

type Metadata = _Metadata

元数据信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**: SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_Metadata](js-apis-bundlemanager-metadata.md#metadata-1) | 元数据信息。 |

## BundleInfo

支持设备PhonePC/2in1TabletWearable

type BundleInfo = _BundleInfo.BundleInfo

应用包信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**: SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_BundleInfo.BundleInfo](js-apis-bundlemanager-bundleinfo.md#bundleinfo-1) | 应用包信息。 |

## UsedScene

支持设备PhonePC/2in1TabletWearable

type UsedScene = _BundleInfo.UsedScene

权限使用的场景和时机。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_BundleInfo.UsedScene](js-apis-bundlemanager-bundleinfo.md#usedscene) | 权限使用的场景和时机。 |

## ReqPermissionDetail

支持设备PhonePC/2in1TabletWearable

type ReqPermissionDetail = _BundleInfo.ReqPermissionDetail

应用运行时需向系统申请的权限集合的详细信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_BundleInfo.ReqPermissionDetail](js-apis-bundlemanager-bundleinfo.md#reqpermissiondetail) | 应用运行时需向系统申请的权限集合的详细信息。 |

## SignatureInfo

支持设备PhonePC/2in1TabletWearable

type SignatureInfo = _BundleInfo.SignatureInfo

应用包的签名信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_BundleInfo.SignatureInfo](js-apis-bundlemanager-bundleinfo.md#signatureinfo) | 应用包的签名信息。 |

## HapModuleInfo

支持设备PhonePC/2in1TabletWearable

type HapModuleInfo = _HapModuleInfo.HapModuleInfo

模块信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_HapModuleInfo.HapModuleInfo](js-apis-bundlemanager-hapmoduleinfo.md#hapmoduleinfo-1) | 模块信息。 |

## PreloadItem

支持设备PhonePC/2in1TabletWearable

type PreloadItem = _HapModuleInfo.PreloadItem

元服务中模块的预加载模块信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_HapModuleInfo.PreloadItem](js-apis-bundlemanager-hapmoduleinfo.md#preloaditem) | 元服务中模块的预加载模块信息。 |

## Dependency

支持设备PhonePC/2in1TabletWearable

type Dependency = _HapModuleInfo.Dependency

模块所依赖的动态共享库信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_HapModuleInfo.Dependency](js-apis-bundlemanager-hapmoduleinfo.md#dependency) | 模块所依赖的动态共享库信息。 |

## RouterItem12+

支持设备PhonePC/2in1TabletWearable

type RouterItem = _HapModuleInfo.RouterItem

模块配置的路由表信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_HapModuleInfo.RouterItem](js-apis-bundlemanager-hapmoduleinfo.md#routeritem12) | 模块配置的路由表信息。 |

## DataItem12+

支持设备PhonePC/2in1TabletWearable

type DataItem = _HapModuleInfo.DataItem

模块配置的路由表中的自定义数据。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_HapModuleInfo.DataItem](js-apis-bundlemanager-hapmoduleinfo.md#dataitem12) | 模块配置的路由表中的自定义数据。 |

## AbilityInfo

支持设备PhonePC/2in1TabletWearable

type AbilityInfo = _AbilityInfo.AbilityInfo

Ability信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_AbilityInfo.AbilityInfo](js-apis-bundlemanager-abilityinfo.md#abilityinfo-1) | Ability信息。 |

## WindowSize

支持设备PhonePC/2in1TabletWearable

type WindowSize = _AbilityInfo.WindowSize

窗口尺寸。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_AbilityInfo.WindowSize](js-apis-bundlemanager-abilityinfo.md#windowsize) | 窗口尺寸。 |

## ExtensionAbilityInfo

支持设备PhonePC/2in1TabletWearable

type ExtensionAbilityInfo = _ExtensionAbilityInfo.ExtensionAbilityInfo

ExtensionAbility信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_ExtensionAbilityInfo.ExtensionAbilityInfo](js-apis-bundlemanager-extensionabilityinfo.md#extensionabilityinfo-1) | ExtensionAbility信息。 |

## ElementName

支持设备PhonePC/2in1TabletWearable

type ElementName = _ElementName

ElementName信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_ElementName](js-apis-bundlemanager-elementname.md#elementname-1) | ElementName信息。 |

## Skill12+

支持设备PhonePC/2in1TabletWearable

type Skill = _Skill.Skill

skill信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_Skill.Skill](js-apis-bundlemanager-skill.md#skill-1) | skill信息。 |

## SkillUrl12+

支持设备PhonePC/2in1TabletWearable

type SkillUrl = _Skill.SkillUri

SkillUri信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_Skill.SkillUri](js-apis-bundlemanager-skill.md#skilluri) | SkillUri信息。 |

## AppCloneIdentity15+

支持设备PhonePC/2in1TabletWearable

type AppCloneIdentity = _BundleInfo.AppCloneIdentity

描述应用包的身份信息。

**系统能力：** SystemCapability.BundleManager.BundleFramework.Core

| 类型 | 说明 |
| --- | --- |
| [_BundleInfo.AppCloneIdentity](js-apis-bundlemanager-bundleinfo.md#appcloneidentity14) | 应用包的身份信息。 |
