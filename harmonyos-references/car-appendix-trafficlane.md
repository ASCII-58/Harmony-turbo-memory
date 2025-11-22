---
title: trafficLane-附录-ArkTS API-Car Kit（车服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/car-appendix-trafficlane
generated: '2025-10-18 12:18:27'
---

[Created with Pixso.](javascript:void(0);)

简体中文

- 简体中文
- English
- Русский

[App](https://developer.huawei.com/consumer/cn/huawei-app/)

[Created with Pixso.](https://developer.huawei.com/consumer/cn/)

- 探索
- 设计
- 开发
- 分发
- 推广与变现
- 生态合作
- 支持

- 更多

- [探索](https://developer.huawei.com/consumer/cn/discover/)
- [设计](https://developer.huawei.com/consumer/cn/design/)
- [开发](https://developer.huawei.com/consumer/cn/develop/)
- [分发](https://developer.huawei.com/consumer/cn/distribute/)
- [推广与变现](https://developer.huawei.com/consumer/cn/promote/)
- [生态合作](https://developer.huawei.com/consumer/cn/cooperate/)
- [支持](https://developer.huawei.com/consumer/cn/support/)

搜索

[文档](https://developer.huawei.com/consumer/cn/doc/)[管理中心](https://developer.huawei.com/consumer/cn/console)

我的

Hello，

欢迎来到开发者联盟

[- 管理中心](https://developer.huawei.com/consumer/cn/console)[- 个人中心](https://developer.huawei.com/consumer/cn/personalcenter/overview)

[- 我的学堂](https://developer.huawei.com/consumer/cn/training/mine/)[- 我的收藏](https://developer.huawei.com/consumer/cn/personalcenter/myInfo/myCollection)[- 我的活动](https://developer.huawei.com/consumer/cn/personalcenter/myActivity/activityList)[- 我的工单](https://developer.huawei.com/consumer/cn/personalcenter/myCustom/ticketlist)

立即登录

HarmonyOS

API参考

- [版本说明](../harmonyos-releases/overview-503-beta1.md)
- [指南](../harmonyos-guides/application-dev-guide.md)
- [API参考](development-intro-api.md)
- [最佳实践](../best-practices/bpta-app-architecture-overview.md)
- [FAQ](../harmonyos-faqs/faqs-ability-kit.md)
- [变更预告](../harmonyos-roadmap/changelogs-pre.md)
- 更多

高级筛选

*Created with Pixso.*

API version全部版本

设备全部

元服务API集不筛选

只看筛选内容

API参考概述

[开发说明](development-intro-api.md)

[系统能力SystemCapability使用指南](syscap.md)

[通用错误码](errorcode-universal.md)

应用框架

[Ability Kit（程序框架服务）](ability-api.md)

[ArkTS API](ability-arkts.md)

[Stage模型能力的接口](stage-model.md)

[@ohos.app.ability.Ability (Ability基类)](js-apis-app-ability-ability.md)

[@ohos.app.ability.AbilityConstant (Ability相关常量)](js-apis-app-ability-abilityconstant.md)

[@ohos.app.ability.abilityLifecycleCallback (UIAbility生命周期回调监听器)](js-apis-app-ability-abilitylifecyclecallback.md)

[@ohos.app.ability.AbilityStage (AbilityStage组件管理器)](js-apis-app-ability-abilitystage.md)

[@ohos.app.ability.ActionExtensionAbility (支持业务操作自定义的ExtensionAbility组件)](js-apis-app-ability-actionextensionability.md)

[@ohos.app.ability.application (应用工具类)](js-apis-app-ability-application.md)

[@ohos.app.ability.ApplicationStateChangeCallback (应用进程状态变化监听器)](js-apis-app-ability-applicationstatechangecallback.md)

[@ohos.app.ability.AppServiceExtensionAbility (应用后台服务扩展组件)](js-apis-app-ability-appserviceextensionability.md)

[@ohos.app.ability.AtomicServiceOptions (openAtomicService可选参数)](js-apis-app-ability-atomicserviceoptions.md)

[@ohos.app.ability.autoFillManager (自动填充框架)](js-apis-app-ability-autofillmanager.md)

[@ohos.app.ability.ChildProcess (子进程基类)](js-apis-app-ability-childprocess.md)

[@ohos.app.ability.childProcessManager (子进程管理)](js-apis-app-ability-childprocessmanager.md)

[@ohos.app.ability.ChildProcessArgs (子进程参数)](js-apis-app-ability-childprocessargs.md)

[@ohos.app.ability.ChildProcessOptions (子进程启动选项)](js-apis-app-ability-childprocessoptions.md)

[@ohos.app.ability.common (Ability公共模块)](js-apis-app-ability-common.md)

[@ohos.app.ability.CompletionHandler (拉起应用结果的操作类)](js-apis-app-ability-completionhandler.md)

[@ohos.app.ability.CompletionHandlerForAtomicService (打开元服务结果的操作类)](apis-app-ability-completionhandlerforatomicservice.md)

[@ohos.app.ability.contextConstant (Context相关常量)](js-apis-app-ability-contextconstant.md)

[@ohos.app.ability.EmbeddableUIAbility (可嵌入式UIAbility组件)](js-apis-app-ability-embeddableuiability.md)

[@ohos.app.ability.EmbeddedUIExtensionAbility (支持跨进程界面嵌入的ExtensionAbility组件)](js-apis-app-ability-embeddeduiextensionability.md)

[@ohos.app.ability.EnvironmentCallback (系统环境变化监听器)](js-apis-app-ability-environmentcallback.md)

[@ohos.app.ability.ExtensionAbility (扩展能力基类)](js-apis-app-ability-extensionability.md)

[@ohos.app.ability.insightIntent (意图框架基础定义)](js-apis-app-ability-insightintent.md)

[@ohos.app.ability.InsightIntentContext (意图执行上下文)](js-apis-app-ability-insightintentcontext.md)

[@ohos.app.ability.InsightIntentDecorator (意图装饰器定义)](js-apis-app-ability-insightintentdecorator.md)

[@ohos.app.ability.InsightIntentEntryExecutor (@InsightIntentEntry的意图执行基类)](js-apis-app-ability-insightintententryexecutor.md)

[@ohos.app.ability.InsightIntentExecutor (意图执行基类)](js-apis-app-ability-insightintentexecutor.md)

[@ohos.app.ability.PhotoEditorExtensionAbility (支持图片编辑能力的ExtensionAbility组件)](js-apis-app-ability-photoeditorextensionability.md)

[@ohos.app.ability.OpenLinkOptions (openLink的可选参数)](js-apis-app-ability-openlinkoptions.md)

[@ohos.app.ability.ShareExtensionAbility (支持分享详情页接入的ExtensionAbility组件)](js-apis-app-ability-shareextensionability.md)

[@ohos.app.ability.StartOptions (startAbility的可选参数)](js-apis-app-ability-startoptions.md)

[@ohos.app.ability.UIAbility (带界面的应用组件)](js-apis-app-ability-uiability.md)

[@ohos.app.ability.UIExtensionAbility (带界面的ExtensionAbility组件)](js-apis-app-ability-uiextensionability.md)

[@ohos.app.ability.UIExtensionContentSession (UIExtensionAbility界面操作类)](js-apis-app-ability-uiextensioncontentsession.md)

[@ohos.app.ability.sendableContextManager (sendable上下文管理)](js-apis-app-ability-sendablecontextmanager.md)

[@ohos.app.appstartup.StartupConfig (启动框架配置信息)](js-apis-app-appstartup-startupconfig.md)

[@ohos.app.appstartup.StartupConfigEntry (启动框架配置)](js-apis-app-appstartup-startupconfigentry.md)

[@ohos.app.appstartup.StartupListener (启动框架任务监听器)](js-apis-app-appstartup-startuplistener.md)

[@ohos.app.appstartup.startupManager (启动框架管理能力)](js-apis-app-appstartup-startupmanager.md)

[@ohos.app.appstartup.StartupTask (启动框架任务)](js-apis-app-appstartup-startuptask.md)

[FA模型能力的接口](fa-model.md)

[@ohos.ability.ability (Ability模块)](js-apis-ability-ability.md)

[@ohos.ability.featureAbility (FeatureAbility模块)](js-apis-ability-featureability.md)

[@ohos.ability.particleAbility (ParticleAbility模块)](js-apis-ability-particleability.md)

[ability](fa-model-ability.md)

[DataAbilityOperation](js-apis-inner-ability-dataabilityoperation.md)

[DataAbilityResult](js-apis-inner-ability-dataabilityresult.md)

[StartAbilityParameter](js-apis-inner-ability-startabilityparameter.md)

[app](app.md)

[AppVersionInfo](js-apis-inner-app-appversioninfo.md)

[Context (FA模型的上下文基类)](js-apis-inner-app-context.md)

[ProcessInfo](js-apis-inner-app-processinfo.md)

[通用能力的接口(推荐)](both-models.md)

[@ohos.abilityAccessCtrl (程序访问控制管理)](js-apis-abilityaccessctrl.md)

[@ohos.ability.screenLockFileManager (锁屏敏感数据管理)](js-apis-screenlockfilemanager.md)

[@ohos.app.ability.abilityManager (Ability信息管理)](js-apis-app-ability-abilitymanager.md)

[@ohos.app.ability.appManager (应用管理)](js-apis-app-ability-appmanager.md)

[@ohos.app.ability.appRecovery (应用故障恢复)](js-apis-app-ability-apprecovery.md)

[@ohos.app.ability.Configuration (环境变量)](js-apis-app-ability-configuration.md)

[@ohos.app.ability.ConfigurationConstant (环境变量相关的常量定义)](js-apis-app-ability-configurationconstant.md)

[@ohos.app.ability.continueManager (跨端迁移)](js-apis-app-ability-continuemanager.md)

[@ohos.app.ability.dataUriUtils (DataUriUtils模块)](js-apis-app-ability-datauriutils.md)

[@ohos.app.ability.dialogRequest (dialogRequest模块)](js-apis-app-ability-dialogrequest.md)

[@ohos.app.ability.errorManager (错误管理模块)](js-apis-app-ability-errormanager.md)

[@ohos.app.ability.kioskManager (Kiosk模式管理)](js-apis-app-ability-kioskmanager.md)

[@ohos.app.ability.Want (Want)](js-apis-app-ability-want.md)

[@ohos.app.ability.wantAgent (WantAgent模块)](js-apis-app-ability-wantagent.md)

[@ohos.app.ability.wantConstant (Want常量)](js-apis-app-ability-wantconstant.md)

[@ohos.continuation.continuationManager (流转/协同管理)](js-apis-continuation-continuationmanager.md)

[@ohos.bundle.bundleManager (应用程序包管理模块)](js-apis-bundlemanager.md)

[@ohos.bundle.defaultAppManager (默认应用管理)](js-apis-defaultappmanager.md)

[@ohos.bundle.launcherBundleManager (launcherBundleManager模块)](js-apis-launcherbundlemanager.md)

[@ohos.bundle.overlay (overlay模块)](js-apis-overlay.md)

[@ohos.bundle.shortcutManager (shortcutManager模块)](js-apis-shortcutmanager.md)

[接口依赖的元素及定义](ability-api-interface-depend.md)

[ability](ability.md)

[AbilityResult](js-apis-inner-ability-abilityresult.md)

[ConnectOptions](js-apis-inner-ability-connectoptions.md)

[DataAbilityHelper](js-apis-inner-ability-dataabilityhelper.md)

[application](ability-arkts-application.md)

[AbilityMonitor](js-apis-inner-application-abilitymonitor.md)

[AbilityRunningInfo](js-apis-inner-application-abilityrunninginfo.md)

[AbilityStageContext](js-apis-inner-application-abilitystagecontext.md)

[AbilityStageMonitor](js-apis-inner-application-abilitystagemonitor.md)

[AbilityStartCallback](js-apis-inner-application-abilitystartcallback.md)

[AbilityStateData](js-apis-inner-application-abilitystatedata.md)

[ApplicationContext (应用上下文)](js-apis-inner-application-applicationcontext.md)

[ApplicationStateObserver](js-apis-inner-application-applicationstateobserver.md)

[AppServiceExtensionContext (应用后台服务扩展组件上下文)](-apis-inner-application-appserviceextensioncontext.md)

[AppStateData](js-apis-inner-application-appstatedata.md)

[BaseContext](js-apis-inner-application-basecontext.md)

[Context (Stage模型的上下文基类)](js-apis-inner-application-context.md)

[EmbeddableUIAbilityContext](-apis-inner-application-embeddableuiabilitycontext.md)

[ErrorObserver](js-apis-inner-application-errorobserver.md)

[EventHub](js-apis-inner-application-eventhub.md)

[ExtensionContext](js-apis-inner-application-extensioncontext.md)

[KioskStatus (Kiosk状态信息)](js-apis-application-kioskstatus.md)

[LoopObserver](js-apis-inner-application-loopobserver.md)

[ProcessInformation](js-apis-inner-application-processinformation.md)

[ProcessRunningInfo](js-apis-inner-application-processrunninginfo.md)

[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md)

[UIExtensionContext](js-apis-inner-application-uiextensioncontext.md)

[UIServiceExtensionConnectCallback](nner-application-uiserviceextensionconnectcallback.md)

[UIServiceProxy](js-apis-inner-application-uiserviceproxy.md)

[ProcessData](js-apis-inner-application-processdata.md)

[PhotoEditorExtensionContext](js-apis-app-ability-photoeditorextensioncontext.md)

[SendableContext](js-apis-inner-application-sendablecontext.md)

[bundleManager](bundlemanager.md)

[AbilityInfo](js-apis-bundlemanager-abilityinfo.md)

[ApplicationInfo](js-apis-bundlemanager-applicationinfo.md)

[BundleInfo](js-apis-bundlemanager-bundleinfo.md)

[ElementName](js-apis-bundlemanager-elementname.md)

[ExtensionAbilityInfo](js-apis-bundlemanager-extensionabilityinfo.md)

[HapModuleInfo](js-apis-bundlemanager-hapmoduleinfo.md)

[LauncherAbilityInfo](js-apis-bundlemanager-launcherabilityinfo.md)

[Metadata](js-apis-bundlemanager-metadata.md)

[OverlayModuleInfo](js-apis-bundlemanager-overlaymoduleinfo.md)

[Skill](js-apis-bundlemanager-skill.md)

[ShortcutInfo](js-apis-bundlemanager-shortcutinfo.md)

[continuation](ability-continuation.md)

[ContinuationExtraParams](js-apis-continuation-continuationextraparams.md)

[ContinuationResult](js-apis-continuation-continuationresult.md)

[security](ability-security.md)

[PermissionRequestResult](js-apis-permissionrequestresult.md)

[wantAgent](wantagent.md)

[TriggerInfo](js-apis-inner-wantagent-triggerinfo.md)

[WantAgentInfo](js-apis-inner-wantagent-wantagentinfo.md)

[已停止维护的接口](ability-arkts-dep.md)

[@ohos.ability.dataUriUtils (DataUriUtils模块)](js-apis-ability-datauriutils.md)

[@ohos.ability.errorCode (ErrorCode)](js-apis-ability-errorcode.md)

[@ohos.ability.wantConstant (wantConstant)](js-apis-ability-wantconstant.md)

[@ohos.application.appManager (appManager)](js-apis-application-appmanager.md)

[@ohos.application.Configuration (Configuration)](js-apis-application-configuration.md)

[@ohos.application.ConfigurationConstant (ConfigurationConstant)](js-apis-application-configurationconstant.md)

[@ohos.application.Want (Want)](js-apis-application-want.md)

[@ohos.wantAgent (WantAgent模块)](js-apis-wantagent.md)

[@ohos.bundle (Bundle模块)](js-apis-bundle.md)

[@system.package (应用管理)](js-apis-system-package.md)

[ability](ability-deprecated.md)

[Want](js-apis-inner-ability-want.md)

[bundle](bundle.md)

[AbilityInfo](js-apis-bundle-abilityinfo.md)

[ApplicationInfo](js-apis-bundle-applicationinfo.md)

[BundleInfo](js-apis-bundle-bundleinfo.md)

[CustomizeData](js-apis-bundle-customizedata.md)

[ElementName](js-apis-bundle-elementname.md)

[HapModuleInfo](js-apis-bundle-hapmoduleinfo.md)

[ModuleInfo](js-apis-bundle-moduleinfo.md)

[ShortcutInfo](js-apis-bundle-shortcutinfo.md)

[C API](ability-c.md)

[模块](ability-module.md)

[AbilityAccessControl](capi-abilityaccesscontrol.md)

[AbilityBase](capi-abilitybase.md)

[AbilityRuntime](capi-abilityruntime.md)

[Native_Bundle](capi-native-bundle.md)

[ChildProcess](capi-childprocess.md)

[头文件](ability-headerfile.md)

[ability_access_control.h](capi-ability-access-control-h.md)

[ability_base_common.h](capi-ability-base-common-h.md)

[ability_runtime_common.h](capi-ability-runtime-common-h.md)

[application_context.h](capi-application-context-h.md)

[context_constant.h](capi-context-constant-h.md)

[native_child_process.h](capi-native-child-process-h.md)

[native_interface_bundle.h](capi-native-interface-bundle-h.md)

[start_options.h](capi-start-options-h.md)

[want.h](capi-want-h.md)

[结构体](ability-struct.md)

[AbilityBase_Element](capi-abilitybase-element.md)

[AbilityBase_Want](capi-abilitybase-want.md)

[AbilityRuntime_StartOptions](capi-abilityruntime-startoptions.md)

[NativeChildProcess_Fd](capi-nativechildprocess-fd.md)

[NativeChildProcess_FdList](capi-nativechildprocess-fdlist.md)

[NativeChildProcess_Options](capi-nativechildprocess-options.md)

[NativeChildProcess_Args](capi-nativechildprocess-args.md)

[Ability_ChildProcessConfigs](capi-ability-childprocessconfigs.md)

[OH_NativeBundle_ApplicationInfo](capi-native-bundle-oh-nativebundle-applicationinfo.md)

[OH_NativeBundle_ElementName](capi-native-bundle-oh-nativebundle-elementname.md)

[OH_NativeBundle_Metadata](capi-native-bundle-oh-nativebundle-metadata.md)

[OH_NativeBundle_ModuleMetadata](capi-native-bundle-oh-nativebundle-modulemetadata.md)

[错误码](ability-arkts-errcode.md)

[元能力子系统错误码](errorcode-ability.md)

[DistributedSchedule错误码](errorcode-distributedschedule.md)

[包管理子系统通用错误码](errorcode-bundle.md)

[访问控制错误码](errorcode-access-token.md)

[锁屏敏感数据管理错误码](errorcode-screenlockfilemanager.md)

[应用域名校验错误码](errorcode-appdomainverify.md)

[Accessibility Kit（无障碍服务）](accessibility-api.md)

[ArkTS API](accessibility-arkts.md)

[@ohos.accessibility (辅助应用)](js-apis-accessibility.md)

[@ohos.accessibility.GesturePath (手势路径)](js-apis-accessibility-gesturepath.md)

[@ohos.accessibility.GesturePoint (手势触摸点)](js-apis-accessibility-gesturepoint.md)

[@ohos.application.AccessibilityExtensionAbility (辅助功能扩展能力)](js-apis-application-accessibilityextensionability.md)

[AccessibilityExtensionContext (辅助功能扩展上下文)](is-inner-application-accessibilityextensioncontext.md)

[错误码](accessibility-arkts-errcode.md)

[无障碍子系统错误码](errorcode-accessibility.md)

[ArkData（方舟数据管理）](arkdata-api.md)

[ArkTS API](arkdata-arkts.md)

[@ohos.data.commonType (数据通用类型)](js-apis-data-commontype.md)

[@ohos.data.dataAbility (DataAbility谓词)](js-apis-data-ability.md)

[@ohos.data.dataShare (数据共享)](js-apis-data-datashare.md)

[@ohos.data.dataSharePredicates (数据共享谓词)](js-apis-data-datasharepredicates.md)

[@ohos.data.distributedDataObject (分布式数据对象)](js-apis-data-distributedobject.md)

[@ohos.data.distributedKVStore (分布式键值数据库)](js-apis-distributedkvstore.md)

[@ohos.data.preferences (用户首选项)](js-apis-data-preferences.md)

[@ohos.data.sendablePreferences (共享用户首选项)](js-apis-data-sendablepreferences.md)

[@ohos.data.relationalStore (关系型数据库)](js-apis-data-relationalstore.md)

[模块描述](arkts-apis-data-relationalstore.md)

[Functions](arkts-apis-data-relationalstore-f.md)

[Interface (RdbStore)](arkts-apis-data-relationalstore-rdbstore.md)

[Interface (ResultSet)](arkts-apis-data-relationalstore-resultset.md)

[Interface (Transaction)](arkts-apis-data-relationalstore-transaction.md)

[Interfaces (其他)](arkts-apis-data-relationalstore-i.md)

[Class (RdbPredicates)](arkts-apis-data-relationalstore-rdbpredicates.md)

[Enums](arkts-apis-data-relationalstore-e.md)

[Types](arkts-apis-data-relationalstore-t.md)

[@ohos.data.sendableRelationalStore (共享关系型数据库)](js-apis-data-sendablerelationalstore.md)

[@ohos.data.unifiedDataChannel (标准化数据通路)](js-apis-data-unifieddatachannel.md)

[@ohos.data.uniformDataStruct (标准化数据结构)](js-apis-data-uniformdatastruct.md)

[@ohos.data.uniformTypeDescriptor (标准化数据定义与描述)](js-apis-data-uniformtypedescriptor.md)

[@ohos.data.ValuesBucket (数据集)](js-apis-data-valuesbucket.md)

[@ohos.data.intelligence (智慧数据平台)](js-apis-data-intelligence.md)

[@ohos.data.cloudData (端云服务)](js-apis-data-clouddata.md)

[已停止维护的接口](arkdata-arkts-dep.md)

[@ohos.data.distributedData (分布式数据管理)](js-apis-distributed-data.md)

[@ohos.data.rdb (关系型数据库)](js-apis-data-rdb.md)

[@ohos.data.storage (轻量级存储)](js-apis-data-storage.md)

[@system.storage (数据存储)](js-apis-system-storage.md)

[data/rdb](data-rdb.md)

[resultSet (结果集)](js-apis-data-resultset.md)

[ArkTS组件](arkdata-comp.md)

[@ohos.data.UdmfComponents(内容卡片)](js-apis-data-udmfcomponents.md)

[C API](arkdata-c.md)

[模块](arkdata-module.md)

[Preferences](capi-preferences.md)

[RDB](capi-rdb.md)

[UDMF](capi-udmf.md)

[头文件](arkdata-headerfile.md)

[oh_preferences.h](capi-oh-preferences-h.md)

[oh_preferences_err_code.h](capi-oh-preferences-err-code-h.md)

[oh_preferences_option.h](capi-oh-preferences-option-h.md)

[oh_preferences_value.h](capi-oh-preferences-value-h.md)

[data_asset.h](capi-data-asset-h.md)

[oh_cursor.h](capi-oh-cursor-h.md)

[oh_data_value.h](capi-oh-data-value-h.md)

[oh_data_values.h](capi-oh-data-values-h.md)

[oh_data_values_buckets.h](capi-oh-data-values-buckets-h.md)

[oh_predicates.h](capi-oh-predicates-h.md)

[oh_rdb_crypto_param.h](capi-oh-rdb-crypto-param-h.md)

[oh_rdb_transaction.h](capi-oh-rdb-transaction-h.md)

[oh_rdb_types.h](capi-oh-rdb-types-h.md)

[oh_value_object.h](capi-oh-value-object-h.md)

[oh_values_bucket.h](capi-oh-values-bucket-h.md)

[relational_store.h](capi-relational-store-h.md)

[relational_store_error_code.h](capi-relational-store-error-code-h.md)

[udmf.h](capi-udmf-h.md)

[udmf_err_code.h](capi-udmf-err-code-h.md)

[udmf_meta.h](capi-udmf-meta-h.md)

[uds.h](capi-uds-h.md)

[utd.h](capi-utd-h.md)

[结构体](arkdata-struct.md)

[OH_Cursor](capi-rdb-oh-cursor.md)

[OH_Predicates](capi-rdb-oh-predicates.md)

[OH_VObject](capi-rdb-oh-vobject.md)

[OH_VBucket](capi-rdb-oh-vbucket.md)

[OH_Rdb_Config](capi-rdb-oh-rdb-config.md)

[OH_Rdb_Store](capi-rdb-oh-rdb-store.md)

[Rdb_DistributedConfig](capi-rdb-rdb-distributedconfig.md)

[Rdb_KeyInfo](capi-rdb-rdb-keyinfo.md)

[Rdb_KeyData](capi-rdb-rdb-keydata.md)

[Rdb_ChangeInfo](capi-rdb-rdb-changeinfo.md)

[Rdb_SubscribeCallback](capi-rdb-rdb-subscribecallback.md)

[Rdb_DataObserver](capi-rdb-rdb-dataobserver.md)

[Rdb_Statistic](capi-rdb-rdb-statistic.md)

[Rdb_TableDetails](capi-rdb-rdb-tabledetails.md)

[Rdb_ProgressDetails](capi-rdb-rdb-progressdetails.md)

[Rdb_ProgressObserver](capi-rdb-rdb-progressobserver.md)

[OH_Preferences](capi-preferences-oh-preferences.md)

[OH_PreferencesOption](capi-preferences-oh-preferencesoption.md)

[OH_PreferencesPair](capi-preferences-oh-preferencespair.md)

[OH_PreferencesValue](capi-preferences-oh-preferencesvalue.md)

[Data_Asset](capi-rdb-data-asset.md)

[OH_Data_Value](capi-rdb-oh-data-value.md)

[OH_Data_Values](capi-rdb-oh-data-values.md)

[OH_Data_VBuckets](capi-rdb-oh-data-vbuckets.md)

[OH_Rdb_CryptoParam](capi-rdb-oh-rdb-cryptoparam.md)

[OH_RDB_TransOptions](capi-rdb-oh-rdb-transoptions.md)

[OH_Rdb_Transaction](capi-rdb-oh-rdb-transaction.md)

[OH_Rdb_ConfigV2](capi-rdb-oh-rdb-configv2.md)

[OH_UdmfData](capi-udmf-oh-udmfdata.md)

[OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)

[OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md)

[OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)

[OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md)

[OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)

[OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)

[OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)

[OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)

[OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)

[OH_UdsHtml](capi-udmf-oh-udshtml.md)

[OH_UdsAppItem](capi-udmf-oh-udsappitem.md)

[OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)

[OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)

[OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)

[OH_UdsContentForm](capi-udmf-oh-udscontentform.md)

[OH_Utd](capi-udmf-oh-utd.md)

[错误码](arkdata-arkts-errcode.md)

[关系型数据库错误码](errorcode-data-rdb.md)

[数据共享错误码](errorcode-datashare.md)

[分布式数据对象错误码](errorcode-distributed-dataobject.md)

[分布式键值数据库错误码](errorcode-distributedkvstore.md)

[用户首选项错误码](errorcode-preferences.md)

[统一数据管理框架错误码](errorcode-udmf.md)

[智慧数据平台错误码](errorcode-intelligence.md)

[ArkTS（方舟编程语言）](arkts-api.md)

[ArkTS API](arkts-arkts.md)

[@arkts.collections (ArkTS容器集)](js-apis-arkts-collections.md)

[模块描述](arkts-apis-arkts-collections.md)

[Class (Array)](arkts-apis-arkts-collections-array.md)

[Class (Map)](arkts-apis-arkts-collections-map.md)

[Class (Set)](arkts-apis-arkts-collections-set.md)

[Class (ArrayBuffer)](arkts-apis-arkts-collections-arraybuffer.md)

[Class (Int8Array)](arkts-apis-arkts-collections-int8array.md)

[Class (Uint8Array)](arkts-apis-arkts-collections-uint8array.md)

[Class (Int16Array)](arkts-apis-arkts-collections-int16array.md)

[Class (Uint16Array)](arkts-apis-arkts-collections-uint16array.md)

[Class (Int32Array)](arkts-apis-arkts-collections-int32array.md)

[Class (Uint32Array)](arkts-apis-arkts-collections-uint32array.md)

[Class (Uint8ClampedArray)](arkts-apis-arkts-collections-uint8clampedarray.md)

[Class (Float32Array)](arkts-apis-arkts-collections-float32array.md)

[Class (BitVector)](arkts-apis-arkts-collections-bitvector.md)

[Interface (ConcatArray)](arkts-apis-arkts-collections-concatarray.md)

[Types](arkts-apis-arkts-collections-types.md)

[@arkts.lang (ArkTS语言基础能力)](js-apis-arkts-lang.md)

[@arkts.math.Decimal (高精度数学库Decimal)](js-apis-arkts-decimal.md)

[@arkts.utils (ArkTS工具库)](js-apis-arkts-utils.md)

[模块描述](arkts-apis-arkts-utils.md)

[Functions](arkts-apis-arkts-utils-f.md)

[ArkTSUtils.locks](arkts-apis-arkts-utils-locks.md)

[ArkTSUtils.ASON](arkts-apis-arkts-utils-ason.md)

[SendableLruCache<K, V>](arkts-apis-arkts-utils-sendablelrucache.md)

[@ohos.buffer (Buffer)](js-apis-buffer.md)

[@ohos.convertxml (xml转换JavaScript)](js-apis-convertxml.md)

[@ohos.fastbuffer (FastBuffer)](js-apis-fastbuffer.md)

[@ohos.process (获取进程相关的信息)](js-apis-process.md)

[@ohos.taskpool（启动任务池）](js-apis-taskpool.md)

[@ohos.uri (URI字符串解析)](js-apis-uri.md)

[@ohos.url (URL字符串解析)](js-apis-url.md)

[@ohos.util (util工具函数)](js-apis-util.md)

[@ohos.util.ArrayList (线性容器ArrayList)](js-apis-arraylist.md)

[@ohos.util.Deque (线性容器Deque)](js-apis-deque.md)

[@ohos.util.HashMap (非线性容器HashMap)](js-apis-hashmap.md)

[@ohos.util.HashSet (非线性容器HashSet)](js-apis-hashset.md)

[@ohos.util.json (JSON解析与生成)](js-apis-json.md)

[@ohos.util.LightWeightMap (非线性容器LightWeightMap)](js-apis-lightweightmap.md)

[@ohos.util.LightWeightSet (非线性容器LightWeightSet)](js-apis-lightweightset.md)

[@ohos.util.LinkedList (线性容器LinkedList)](js-apis-linkedlist.md)

[@ohos.util.List (线性容器List)](js-apis-list.md)

[@ohos.util.PlainArray (非线性容器PlainArray)](js-apis-plainarray.md)

[@ohos.util.Queue (线性容器Queue)](js-apis-queue.md)

[@ohos.util.Stack (线性容器Stack)](js-apis-stack.md)

[@ohos.util.stream (数据流基类stream)](js-apis-stream.md)

[@ohos.util.TreeMap (非线性容器TreeMap)](js-apis-treemap.md)

[@ohos.util.TreeSet (非线性容器TreeSet)](js-apis-treeset.md)

[@ohos.worker (启动一个Worker)](js-apis-worker.md)

[@ohos.xml (XML解析与生成)](js-apis-xml.md)

[已停止维护的接口](arkts-arkts-dep.md)

[@ohos.util.Vector (线性容器Vector)](js-apis-vector.md)

[错误码](arkts-arkts-errcode.md)

[语言基础类库错误码](errorcode-utils.md)

[Typescript Compiler错误码介绍](errorcode-tsc.md)

[编译工具链错误码](errorcode-ets-loader.md)

[Es2abc 编译器错误码](errorcode-es2abc.md)

[ArkUI（方舟UI框架）](arkui-api.md)

[ArkTS API](arkui-arkts.md)

[UI界面](ui.md)

[@ohos.animator (动画)](js-apis-animator.md)

[@ohos.arkui.componentSnapshot (组件截图)](js-apis-arkui-componentsnapshot.md)

[@ohos.arkui.componentUtils (componentUtils)](js-apis-arkui-componentutils.md)

[@ohos.arkui.dragController (DragController)](js-apis-arkui-dragcontroller.md)

[@ohos.arkui.drawableDescriptor (DrawableDescriptor)](js-apis-arkui-drawabledescriptor.md)

[@ohos.arkui.inspector (布局回调)](js-apis-arkui-inspector.md)

[@ohos.arkui.node](js-apis-arkui-node.md)

[@ohos.arkui.observer (无感监听)](js-apis-arkui-observer.md)

[@ohos.arkui.Prefetcher (Prefetching)](js-apis-arkui-prefetcher.md)

[@ohos.arkui.shape (形状)](js-apis-arkui-shape.md)

[@ohos.arkui.theme(主题换肤)](js-apis-arkui-theme.md)

[@ohos.arkui.UIContext (UIContext)](js-apis-arkui-uicontext.md)

[模块描述](arkts-apis-uicontext.md)

[Class (ComponentSnapshot)](arkts-apis-uicontext-componentsnapshot.md)

[Class (ComponentUtils)](arkts-apis-uicontext-componentutils.md)

[Class (ContextMenuController)](arkts-apis-uicontext-contextmenucontroller.md)

[Class (CursorController)](arkts-apis-uicontext-cursorcontroller.md)

[Class (DragController)](arkts-apis-uicontext-dragcontroller.md)

[Class (DynamicSyncScene)](arkts-apis-uicontext-dynamicsyncscene.md)

[Class (FocusController)](arkts-apis-uicontext-focuscontroller.md)

[Class (Font)](arkts-apis-uicontext-font.md)

[Class (FrameCallback)](arkts-apis-uicontext-framecallback.md)

[Class (MarqueeDynamicSyncScene)](arkts-apis-uicontext-marqueedynamicsyncscene.md)

[Class (MeasureUtils)](arkts-apis-uicontext-measureutils.md)

[Class (MediaQuery)](arkts-apis-uicontext-mediaquery.md)

[Class (OverlayManager)](arkts-apis-uicontext-overlaymanager.md)

[Class (PromptAction)](arkts-apis-uicontext-promptaction.md)

[Class (Router)](arkts-apis-uicontext-router.md)

[Class (SwiperDynamicSyncScene)](arkts-apis-uicontext-swiperdynamicsyncscene.md)

[Class (TextMenuController)](arkts-apis-uicontext-textmenucontroller.md)

[Class (UIContext)](arkts-apis-uicontext-uicontext.md)

[Class (UIInspector)](arkts-apis-uicontext-uiinspector.md)

[Class (UIObserver)](arkts-apis-uicontext-uiobserver.md)

[Interface (AtomicServiceBar)](arkts-apis-uicontext-atomicservicebar.md)

[Interfaces (其他)](arkts-apis-uicontext-i.md)

[Enums](arkts-apis-uicontext-e.md)

[Types](arkts-apis-uicontext-t.md)

[@ohos.arkui.uiExtension (uiExtension)](js-apis-arkui-uiextension.md)

[@ohos.arkui.StateManagement (状态管理)](js-apis-statemanagement.md)

[@ohos.curves (插值计算)](js-apis-curve.md)

[@ohos.font (注册自定义字体)](js-apis-font.md)

[@ohos.matrix4 (矩阵变换)](js-apis-matrix4.md)

[@ohos.measure (文本计算)](js-apis-measure.md)

[@ohos.mediaquery (媒体查询)](js-apis-mediaquery.md)

[@ohos.pluginComponent (PluginComponentManager)](js-apis-plugincomponent.md)

[@ohos.promptAction (弹窗)](js-apis-promptaction.md)

[@ohos.router (页面路由)(不推荐)](js-apis-router.md)

[@ohos.uiAppearance (用户界面外观)](js-apis-uiappearance.md)

[getContext](js-apis-getcontext.md)

[postCardAction](js-apis-postcardaction.md)

[arkui](ui-interface-arkui.md)

[BuilderNode](js-apis-arkui-buildernode.md)

[ComponentContent](js-apis-arkui-componentcontent.md)

[FrameNode](js-apis-arkui-framenode.md)

[Graphics](js-apis-arkui-graphics.md)

[NodeController](js-apis-arkui-nodecontroller.md)

[RenderNode](js-apis-arkui-rendernode.md)

[AttributeUpdater](js-apis-arkui-attributeupdater.md)

[Content](js-apis-arkui-content.md)

[NodeContent](js-apis-arkui-nodecontent.md)

[窗口管理](window-manager-api.md)

[@ohos.PiPWindow (画中画窗口)](js-apis-pipwindow.md)

[@ohos.window.floatingBall (闪控球窗口)](js-apis-floatingball.md)

[@ohos.window (窗口)](js-apis-window.md)

[模块描述](arkts-apis-window.md)

[Functions](arkts-apis-window-f.md)

[Interface (Window)](arkts-apis-window-window.md)

[Interface (WindowStage)](arkts-apis-window-windowstage.md)

[Interfaces (其他)](arkts-apis-window-i.md)

[Enums](arkts-apis-window-e.md)

[Types](arkts-apis-window-t.md)

[屏幕管理](display-manager-api.md)

[@ohos.display (屏幕属性)](js-apis-display.md)

[@ohos.screenshot (屏幕截图)](js-apis-screenshot.md)

[已停止维护的接口](arkui-arkts-dep.md)

[@ohos.prompt (弹窗)](js-apis-prompt.md)

[@system.app (应用上下文)](js-apis-system-app.md)

[@system.configuration (应用配置)](js-apis-system-configuration.md)

[@system.mediaquery (媒体查询)](js-apis-system-mediaquery.md)

[@system.prompt (弹窗)](js-apis-system-prompt.md)

[@system.router (页面路由)](js-apis-system-router.md)

[XComponentNode](js-apis-arkui-xcomponentnode.md)

[ArkTS组件](arkui-declarative-comp.md)

[通用事件](ts-component-general-events.md)

[基础输入事件](basic-raw-input-event.md)

[触摸事件](ts-universal-events-touch.md)

[鼠标事件](ts-universal-mouse-key.md)

[轴事件](ts-universal-events-axis.md)

[按键事件](ts-universal-events-key.md)

[表冠事件](ts-universal-events-crown.md)

[焦点轴事件](ts-universal-events-focus_axis.md)

[交互响应事件](interaction-events.md)

[点击事件](ts-universal-events-click.md)

[拖拽事件](ts-universal-events-drag-drop.md)

[焦点事件](ts-universal-focus-event.md)

[悬浮事件](ts-universal-events-hover.md)

[组件快捷键事件](ts-universal-events-keyboardshortcut.md)

[交互事件分发控制](event-dispatch-control.md)

[自定义事件拦截](ts-universal-attributes-on-touch-intercept.md)

[自定义事件分发](ts-universal-attributes-on-child-touch-test.md)

[无障碍相关](accessibility-related.md)

[无障碍控制操作](ts-universal-accessibility-event.md)

[无障碍悬浮事件](ts-universal-accessibility-hover-event.md)

[组件变化事件](component-change.md)

[挂载卸载事件](ts-universal-events-show-hide.md)

[组件区域变化事件](ts-universal-component-area-change-event.md)

[组件尺寸变化事件](ts-universal-component-size-change-event.md)

[组件可见区域变化事件](ts-universal-component-visible-area-change-event.md)

[通用属性](ts-component-general-attributes.md)

[基础属性](basic-property.md)

[组件标识](ts-universal-attributes-component-id.md)

[分布式迁移标识](ts-universal-attributes-restoreid.md)

[显隐控制](ts-universal-attributes-visibility.md)

[背景设置](ts-universal-attributes-background.md)

[浮层](ts-universal-attributes-overlay.md)

[Z序控制](ts-universal-attributes-z-order.md)

[隐私遮罩](ts-universal-attributes-obscured.md)

[布局与边框](layout-property.md)

[尺寸设置](ts-universal-attributes-size.md)

[位置设置](ts-universal-attributes-location.md)

[布局约束](ts-universal-attributes-layout-constraints.md)

[Flex布局](ts-universal-attributes-flex-layout.md)

[安全区域](ts-universal-attributes-expand-safe-area.md)

[组件级像素取整](ts-universal-attributes-pixelroundforcomponent.md)

[页面级像素取整](ts-universal-attributes-pixelroundforpage.md)

[边框设置](ts-universal-attributes-border.md)

[图片边框设置](ts-universal-attributes-border-image.md)

[视效与模糊](visual-effect-property.md)

[透明度设置](ts-universal-attributes-opacity.md)

[图形变换](ts-universal-attributes-transformation.md)

[图像效果](ts-universal-attributes-image-effect.md)

[形状裁剪](ts-universal-attributes-sharp-clipping.md)

[颜色渐变](ts-universal-attributes-gradient-color.md)

[前景色设置](ts-universal-attributes-foreground-color.md)

[前景属性设置](ts-universal-attributes-foreground-effect.md)

[外描边设置](ts-universal-attributes-outline.md)

[视效设置](ts-universal-attributes-filter-effect.md)

[组件内容模糊](ts-universal-attributes-foreground-blur-style.md)

[运动模糊](ts-universal-attributes-motionblur.md)

[点击回弹效果](ts-universal-attributes-click-effect.md)

[特效绘制合并](ts-universal-attributes-use-effect.md)

[组件内容填充方式](ts-universal-attributes-renderfit.md)

[交互属性](interaction-property.md)

[禁用控制](ts-universal-attributes-enable.md)

[焦点控制](ts-universal-attributes-focus.md)

[拖拽控制](ts-universal-attributes-drag-drop.md)

[拖拽排序](ts-universal-attributes-drag-sorting.md)

[悬浮态效果](ts-universal-attributes-hover-effect.md)

[触摸交互控制](touch-interactions.md)

[触摸热区设置](ts-universal-attributes-touch-target.md)

[触摸测试控制](ts-universal-attributes-hit-test-behavior.md)

[事件独占控制](ts-universal-attributes-monopolize-events.md)

[鼠标光标控制](ts-universal-attributes-cursor.md)

[多态样式](ts-universal-attributes-polymorphic-style.md)

[弹窗控制](popup-property.md)

[Popup控制](ts-universal-attributes-popup.md)

[Tips控制](ts-universal-attributes-tips.md)

[菜单控制](ts-universal-attributes-menu.md)

[无障碍属性](ts-universal-attributes-accessibility.md)

[模态转场设置](transition.md)

[全屏模态转场](ts-universal-attributes-modal-transition.md)

[半模态转场](ts-universal-attributes-sheet-transition.md)

[动态属性与自定义](attibute-modifier-property.md)

[动态属性设置](ts-universal-attributes-attribute-modifier.md)

[动态手势设置](ts-universal-attributes-gesture-modifier.md)

[自定义绘制设置](ts-universal-attributes-draw-modifier.md)

[自定义内容](ts-universal-attributes-content-modifier.md)

[自定义属性设置](ts-universal-attributes-custom-property.md)

[动态SymbolGlyphModifier属性设置](universal-attributes-attribute-symbolglyphmodifier.md)

[其他](other-property.md)

[复用标识](ts-universal-attributes-reuse-id.md)

[复用选项](ts-universal-attributes-reuse.md)

[工具栏设置](ts-universal-attributes-toolbar.md)

[手势处理](gesture-handling.md)

[绑定手势](gesture-binding.md)

[绑定手势方法](ts-gesture-settings.md)

[设置组件绑定的手势](ts-uigestureevent.md)

[手势处理器](ts-gesturehandler.md)

[基础手势](basic-gestures.md)

[TapGesture](ts-basic-gestures-tapgesture.md)

[LongPressGesture](ts-basic-gestures-longpressgesture.md)

[PanGesture](ts-basic-gestures-pangesture.md)

[PinchGesture](ts-basic-gestures-pinchgesture.md)

[RotationGesture](ts-basic-gestures-rotationgesture.md)

[SwipeGesture](ts-basic-gestures-swipegesture.md)

[组合手势](ts-combined-gestures.md)

[手势控制](gesture-control.md)

[自定义手势判定](ts-gesture-customize-judge.md)

[手势拦截增强](ts-gesture-blocking-enhancement.md)

[手势公共接口](ts-gesture-common.md)

[行列与堆叠](rows-columns-and-stacking.md)

[Flex](ts-container-flex.md)

[Column](ts-container-column.md)

[Row](ts-container-row.md)

[Stack](ts-container-stack.md)

[RelativeContainer](ts-container-relativecontainer.md)

[栅格与分栏](grid-and-column-layout.md)

[GridRow](ts-container-gridrow.md)

[GridCol](ts-container-gridcol.md)

[ColumnSplit](ts-container-columnsplit.md)

[RowSplit](ts-container-rowsplit.md)

[SideBarContainer](ts-container-sidebarcontainer.md)

[滚动与滑动](scroll-and-swipe.md)

[List](ts-container-list.md)

[ListItem](ts-container-listitem.md)

[ListItemGroup](ts-container-listitemgroup.md)

[ArcList](ts-container-arclist.md)

[ArcListItem](ts-container-arclistitem.md)

[Grid](ts-container-grid.md)

[GridItem](ts-container-griditem.md)

[Scroll](ts-container-scroll.md)

[Swiper](ts-container-swiper.md)

[ArcSwiper](ts-container-arcswiper.md)

[WaterFlow](ts-container-waterflow.md)

[FlowItem](ts-container-flowitem.md)

[LazyVGridLayout](ts-container-lazyvgridlayout.md)

[ScrollBar](ts-basic-components-scrollbar.md)

[Refresh](ts-container-refresh.md)

[ArcScrollBar](ts-basic-components-arcscrollbar.md)

[滚动组件通用接口](ts-container-scrollable-common.md)

[导航与切换](navigation-and-switching.md)

[Indicator](ts-swiper-components-indicator.md)

[Navigation](ts-basic-components-navigation.md)

[NavDestination](ts-basic-components-navdestination.md)

[MultiNavigation](ohos-arkui-advanced-multinavigation.md)

[Stepper](ts-basic-components-stepper.md)

[StepperItem](ts-basic-components-stepperitem.md)

[Tabs](ts-container-tabs.md)

[TabContent](ts-container-tabcontent.md)

[ToolBarItem](ts-basic-components-toolbaritem.md)

[按钮与选择](buttons-and-selections.md)

[Button](ts-basic-components-button.md)

[Toggle](ts-basic-components-toggle.md)

[Checkbox](ts-basic-components-checkbox.md)

[CheckboxGroup](ts-basic-components-checkboxgroup.md)

[CalendarPicker](ts-basic-components-calendarpicker.md)

[DatePicker](ts-basic-components-datepicker.md)

[TextPicker](ts-basic-components-textpicker.md)

[TimePicker](ts-basic-components-timepicker.md)

[Radio](ts-basic-components-radio.md)

[Rating](ts-basic-components-rating.md)

[Select](ts-basic-components-select.md)

[Slider](ts-basic-components-slider.md)

[ArcButton](ohos-arkui-advanced-arcbutton.md)

[ArcSlider](ohos-arkui-advanced-arcslider.md)

[选择器（Picker）公共接口](ts-picker-common.md)

[文本与输入](text-and-input.md)

[Text](ts-basic-components-text.md)

[TextArea](ts-basic-components-textarea.md)

[TextInput](ts-basic-components-textinput.md)

[RichEditor](ts-basic-components-richeditor.md)

[Search](ts-basic-components-search.md)

[Span](ts-basic-components-span.md)

[ImageSpan](ts-basic-components-imagespan.md)

[ContainerSpan](ts-basic-components-containerspan.md)

[SymbolSpan](ts-basic-components-symbolspan.md)

[SymbolGlyph](ts-basic-components-symbolglyph.md)

[Hyperlink](ts-container-hyperlink.md)

[RichText](ts-basic-components-richtext.md)

[属性字符串](ts-universal-styled-string.md)

[输入框类组件通用接口](ts-universal-attributes-text-style.md)

[文本组件公共接口](ts-text-common.md)

[图片与视频](images-and-videos.md)

[Image](ts-basic-components-image.md)

[ImageAnimator](ts-basic-components-imageanimator.md)

[Video](ts-media-components-video.md)

[图像类型定义](ts-image-common.md)

[信息展示](information-display.md)

[AlphabetIndexer](ts-container-alphabet-indexer.md)

[ArcAlphabetIndexer](ts-container-arc-alphabet-indexer.md)

[Badge](ts-container-badge.md)

[Counter](ts-container-counter.md)

[DataPanel](ts-basic-components-datapanel.md)

[Gauge](ts-basic-components-gauge.md)

[LoadingProgress](ts-basic-components-loadingprogress.md)

[Marquee](ts-basic-components-marquee.md)

[PatternLock](ts-basic-components-patternlock.md)

[Progress](ts-basic-components-progress.md)

[QRCode](ts-basic-components-qrcode.md)

[TextClock](ts-basic-components-textclock.md)

[TextTimer](ts-basic-components-texttimer.md)

[信息展示公共接口](ts-information-display-common.md)

[空白与分隔](blank-and-divider.md)

[Blank](ts-basic-components-blank.md)

[Divider](ts-basic-components-divider.md)

[画布绘制](canvas-drawing.md)

[Canvas](ts-components-canvas-canvas.md)

[CanvasGradient](ts-components-canvas-canvasgradient.md)

[CanvasPattern](ts-components-canvas-canvaspattern.md)

[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)

[DrawingRenderingContext](ts-drawingrenderingcontext.md)

[ImageBitmap](ts-components-canvas-imagebitmap.md)

[ImageData](ts-components-canvas-imagedata.md)

[Matrix2D](ts-components-canvas-matrix2d.md)

[OffscreenCanvas](ts-components-offscreencanvas.md)

[OffscreenCanvasRenderingContext2D](ts-offscreencanvasrenderingcontext2d.md)

[Path2D](ts-components-canvas-path2d.md)

[图形绘制](graphic-drawing.md)

[Circle](ts-drawing-components-circle.md)

[Ellipse](ts-drawing-components-ellipse.md)

[Line](ts-drawing-components-line.md)

[Polyline](ts-drawing-components-polyline.md)

[Polygon](ts-drawing-components-polygon.md)

[Path](ts-drawing-components-path.md)

[Rect](ts-drawing-components-rect.md)

[Shape](ts-drawing-components-shape.md)

[渲染绘制](rendering-drawing.md)

[XComponent](ts-basic-components-xcomponent.md)

[Component3D](ts-basic-components-component3d.md)

[EmbeddedComponent](ts-container-embedded-component.md)

[菜单](menus.md)

[Menu](ts-basic-components-menu.md)

[MenuItem](ts-basic-components-menuitem.md)

[MenuItemGroup](ts-basic-components-menuitemgroup.md)

[ContextMenu](ts-methods-menu.md)

[动画](animation.md)

[属性动画 (animation)](ts-animatorproperty.md)

[显式动画 (animateTo)](ts-explicit-animation.md)

[关键帧动画 (keyframeAnimateTo)](ts-keyframeanimateto.md)

[页面间转场 (pageTransition)](ts-page-transition-animation.md)

[组件内转场 (transition)](ts-transition-animation-component.md)

[共享元素转场 (sharedTransition)](ts-transition-animation-shared-elements.md)

[组件内隐式共享元素转场 (geometryTransition)](ts-transition-animation-geometrytransition.md)

[路径动画 (motionPath)](ts-motion-path-animation.md)

[粒子动画 (Particle)](ts-particle-animation.md)

[显式动画立即下发 (animateToImmediately)](ts-explicit-animatetoimmediately.md)

[弹窗](dialog-boxes.md)

[警告弹窗 (AlertDialog)](ts-methods-alert-dialog-box.md)

[列表选择弹窗 (ActionSheet)](ts-methods-action-sheet.md)

[自定义弹窗 (CustomDialog)](ts-methods-custom-dialog-box.md)

[日历选择器弹窗 (CalendarPickerDialog)](ts-methods-calendarpicker-dialog.md)

[日期滑动选择器弹窗 (DatePickerDialog)](ts-methods-datepicker-dialog.md)

[时间滑动选择器弹窗 (TimePickerDialog)](ts-methods-timepicker-dialog.md)

[文本滑动选择器弹窗 (TextPickerDialog)](ts-methods-textpicker-dialog.md)

[弹出框 (Dialog)](ohos-arkui-advanced-dialog.md)

[卡片](service-widgets.md)

[FormLink](ts-container-formlink.md)

[安全](arkui-security.md)

[安全控件通用属性](ts-securitycomponent-attributes.md)

[PasteButton](ts-security-components-pastebutton.md)

[SaveButton](ts-security-components-savebutton.md)

[主题](themes.md)

[WithTheme](ts-container-with-theme.md)

[原子化服务](atomic-services.md)

[AtomicServiceNavigation](ohos-atomicservice-atomicservicenavigation.md)

[AtomicServiceSearch](ohos-atomicservice-atomicservicesearch.md)

[AtomicServiceTabs](ohos-atomicservice-atomicservicetabs.md)

[AtomicServiceWeb](ohos-atomicservice-atomicserviceweb.md)

[InterstitialDialogAction](ohos-atomicservice-interstitialdialogaction.md)

[HalfScreenLaunchComponent](ohos-atomicservice-halfscreenlaunchcomponent.md)

[NavPushPathHelper](ohos-atomicservice-navpushpathhelper.md)

[自定义占位组件](custom-placeholder-comp.md)

[NodeContainer](ts-basic-components-nodecontainer.md)

[ContentSlot](ts-components-contentslot.md)

[自定义组件](custom-comp.md)

[自定义组件的生命周期](ts-custom-component-lifecycle.md)

[自定义组件的自定义布局](ts-custom-component-layout.md)

[自定义组件内置方法](ts-custom-component-api.md)

[自定义组件参数](ts-custom-component-parameter.md)

[组件扩展装饰器](arkts-extend-component-decorator.md)

[定义可动画属性 (@AnimatableExtend)](ts-animatable-extend.md)

[@Entry：页面入口](ts-universal-entry.md)

[wrapBuilder](ts-universal-wrapbuilder.md)

[组件预览](component-preview.md)

[组件预览](ts-universal-component-previewer.md)

[系统预置UI组件库](system-preset-ui-component-library.md)

[Chip](ohos-arkui-advanced-chip.md)

[ChipGroup](ohos-arkui-advanced-chipgroup.md)

[ComposeListItem](ohos-arkui-advanced-composelistitem.md)

[ComposeTitleBar](ohos-arkui-advanced-composetitlebar.md)

[DownloadFileButton](ohos-arkui-advanced-downloadfilebutton.md)

[DialogV2](ohos-arkui-advanced-dialogv2.md)

[EditableTitleBar](ohos-arkui-advanced-editabletitlebar.md)

[ExceptionPrompt](ohos-arkui-advanced-exceptionprompt.md)

[Filter](ohos-arkui-advanced-filter.md)

[FolderStack](ts-container-folderstack.md)

[FoldSplitContainer](ohos-arkui-advanced-foldsplitcontainer.md)

[FormMenu](ohos-arkui-advanced-formmenu.md)

[FullScreenLaunchComponent](ohos-arkui-advanced-fullscreenlaunchcomponent.md)

[GridObjectSortComponent](ohos-arkui-advanced-gridobjectsortcomponent.md)

[Popup](ohos-arkui-advanced-popup.md)

[ProgressButton](ohos-arkui-advanced-progressbutton.md)

[ProgressButtonV2](ohos-arkui-advanced-progressbuttonv2.md)

[SegmentButton](ohos-arkui-advanced-segmentbutton.md)

[SegmentButtonV2](ohos-arkui-advanced-segmentbuttonv2.md)

[SelectTitleBar](ohos-arkui-advanced-selecttitlebar.md)

[SelectionMenu](ohos-arkui-advanced-selectionmenu.md)

[SplitLayout](ohos-arkui-advanced-splitlayout.md)

[SubHeader](ohos-arkui-advanced-subheader.md)

[SubHeaderV2](ohos-arkui-advanced-subheaderv2.md)

[SwipeRefresher](ohos-arkui-advanced-swiperefresher.md)

[TabTitleBar](ohos-arkui-advanced-tabtitlebar.md)

[ToolBar](ohos-arkui-advanced-toolbar.md)

[ToolBarV2](ohos-arkui-advanced-toolbarv2.md)

[TreeView](ohos-arkui-advanced-treeview.md)

[advanced.Counter](ohos-arkui-advanced-counter.md)

[状态管理与渲染控制](state-management-and-rendering-control.md)

[应用级变量的状态管理](ts-state-management.md)

[状态管理V1装饰器参数](ts-state-management-v1-parameter.md)

[状态变量变化监听](ts-state-management-watch-monitor.md)

[内置环境变量说明](ts-state-management-environment-variables.md)

[ForEach](ts-rendering-control-foreach.md)

[LazyForEach](ts-rendering-control-lazyforeach.md)

[Repeat](ts-rendering-control-repeat.md)

[公共定义](common-definitions.md)

[基础类型定义](ts-types.md)

[像素单位](ts-pixel-units.md)

[枚举说明](ts-appendix-enums.md)

[设置事件回调](ts-uicommonevent.md)

[SVG标签说明](ts-basic-svg.md)

[已停止维护的组件与接口](arkui-declarative-comp-dep.md)

[GridContainer](ts-container-gridcontainer.md)

[Panel](ts-container-panel.md)

[NavRouter](ts-basic-components-navrouter.md)

[Navigator](ts-container-navigator.md)

[点击控制](ts-universal-attributes-click.md)

[栅格设置](ts-universal-attributes-grid.md)

[JS组件](arkui-js-comp.md)

[兼容JS的类Web开发范式（ArkUI.Full）](arkui-js-full-comp.md)

[组件通用信息](js-full-universal-comp-infor.md)

[通用属性](js-components-common-attributes.md)

[通用样式](js-components-common-styles.md)

[通用事件](js-components-common-events.md)

[通用方法](js-components-common-methods.md)

[动画样式](js-components-common-animation.md)

[渐变样式](js-components-common-gradient.md)

[转场样式](js-components-common-transition.md)

[媒体查询](js-components-common-mediaquery.md)

[自定义字体样式](js-components-common-customizing-font.md)

[原子布局](js-components-common-atomic-layout.md)

[容器组件](js-full-container-comp.md)

[badge](js-components-container-badge.md)

[dialog](js-components-container-dialog.md)

[div](js-components-container-div.md)

[form](js-components-container-form.md)

[list](js-components-container-list.md)

[list-item](js-components-container-list-item.md)

[list-item-group](js-components-container-list-item-group.md)

[panel](js-components-container-panel.md)

[popup](js-components-container-popup.md)

[refresh](js-components-container-refresh.md)

[stack](js-components-container-stack.md)

[stepper](js-components-container-stepper.md)

[stepper-item](js-components-container-stepper-item.md)

[swiper](js-components-container-swiper.md)

[tabs](js-components-container-tabs.md)

[tab-bar](js-components-container-tab-bar.md)

[tab-content](js-components-container-tab-content.md)

[基础组件](js-full-basic-comp.md)

[button](js-components-basic-button.md)

[chart](js-components-basic-chart.md)

[divider](js-components-basic-divider.md)

[image](js-components-basic-image.md)

[image-animator](js-components-basic-image-animator.md)

[input](js-components-basic-input.md)

[label](js-components-basic-label.md)

[marquee](js-components-basic-marquee.md)

[menu](js-components-basic-menu.md)

[option](js-components-basic-option.md)

[picker](js-components-basic-picker.md)

[picker-view](js-components-basic-picker-view.md)

[piece](js-components-basic-piece.md)

[progress](js-components-basic-progress.md)

[qrcode](js-components-basic-qrcode.md)

[rating](js-components-basic-rating.md)

[richtext](js-components-basic-richtext.md)

[search](js-components-basic-search.md)

[select](js-components-basic-select.md)

[slider](js-components-basic-slider.md)

[span](js-components-basic-span.md)

[switch](js-components-basic-switch.md)

[text](js-components-basic-text.md)

[textarea](js-components-basic-textarea.md)

[toolbar](js-components-basic-toolbar.md)

[toolbar-item](js-components-basic-toolbar-item.md)

[toggle](js-components-basic-toggle.md)

[web](js-components-basic-web.md)

[xcomponent](js-components-basic-xcomponent.md)

[媒体组件](js-full-media-comp.md)

[video](js-components-media-video.md)

[画布组件](js-full-canvas-comp.md)

[canvas组件](js-components-canvas-canvas.md)

[CanvasRenderingContext2D对象](js-components-canvas-canvasrenderingcontext2d.md)

[Image对象](js-components-canvas-image.md)

[CanvasGradient对象](js-components-canvas-canvasgradient.md)

[ImageData对象](js-components-canvas-imagedata.md)

[Path2D对象](js-components-canvas-path2d.md)

[ImageBitmap对象](js-components-canvas-imagebitmap.md)

[OffscreenCanvas对象](js-components-canvas-offscreencanvas.md)

[OffscreenCanvasRenderingContext2D对象](js-offscreencanvasrenderingcontext2d.md)

[栅格组件](js-full-grid-comp.md)

[基本概念](js-components-grid-basic-concepts.md)

[grid-container](js-components-grid-container.md)

[grid-row](js-components-grid-row.md)

[grid-col](js-components-grid-col.md)

[svg组件](js-full-svg-comp.md)

[通用属性](js-components-svg-common-attributes.md)

[svg](js-components-svg.md)

[rect](js-components-svg-rect.md)

[circle](js-components-svg-circle.md)

[ellipse](js-components-svg-ellipse.md)

[path](js-components-svg-path.md)

[line](js-components-svg-line.md)

[polyline](js-components-svg-polyline.md)

[polygon](js-components-svg-polygon.md)

[text](js-components-svg-text.md)

[tspan](js-components-svg-tspan.md)

[textPath](js-components-svg-textpath.md)

[animate](js-components-svg-animate.md)

[animateMotion](js-components-svg-animatemotion.md)

[animateTransform](js-components-svg-animatetransform.md)

[自定义组件](js-full-custom-comp.md)

[自定义组件的基本用法](js-components-custom-basic-usage.md)

[数据传递与处理](js-components-custom-props.md)

[继承样式](js-components-custom-style.md)

[slot插槽](js-components-custom-slot.md)

[生命周期定义](js-components-custom-lifecycle.md)

[动态创建组件](js-components-create-elements.md)

[数据类型说明](js-appendix-types.md)

[兼容JS的类Web开发范式（ArkUI.Lite）](arkui-js-lite-comp.md)

[框架说明](js-lite-framework-overview.md)

[文件组织](js-lite-framework-file.md)

[js标签配置](js-lite-framework-js-tag.md)

[app.js](js-lite-framework-js-file.md)

[生命周期](js-lite-framework-lifecycle.md)

[多语言支持](js-lite-framework-localization.md)

[语法](js-lite-syntax.md)

[HML语法参考](js-lite-framework-syntax-hml.md)

[CSS语法参考](js-lite-framework-syntax-css.md)

[JS语法参考](js-lite-framework-syntax-js.md)

[组件通用信息](js-lite-universal-comp-infor.md)

[通用事件](js-lite-common-events.md)

[通用属性](js-lite-common-attributes.md)

[通用样式](js-lite-common-styles.md)

[动画样式](js-lite-components-common-animation.md)

[媒体查询](js-lite-components-common-mediaquery.md)

[容器组件](js-lite-container-comp.md)

[div](js-lite-components-container-div.md)

[list](js-lite-components-container-list.md)

[list-item](js-lite-components-container-list-item.md)

[stack](js-lite-components-container-stack.md)

[swiper](js-lite-components-container-swiper.md)

[基础组件](js-lite-basic-comp.md)

[chart](js-lite-components-basic-chart.md)

[image](js-lite-components-basic-image.md)

[image-animator](js-lite-components-basic-image-animator.md)

[input](js-lite-components-basic-input.md)

[marquee](js-lite-components-basic-marquee.md)

[picker-view](js-lite-components-basic-picker-view.md)

[progress](js-lite-components-basic-progress.md)

[qrcode](js-lite-components-basic-qrcode.md)

[slider](js-lite-components-basic-slider.md)

[switch](js-lite-components-basic-switch.md)

[text](js-lite-components-basic-text.md)

[画布组件](js-lite-canvas-comp.md)

[canvas组件](js-lite-components-canvas-canvas.md)

[CanvasRenderingContext2D对象](js-lite-components-canvas-canvasrenderingcontext2d.md)

[JS服务卡片UI组件](arkui-card-comp.md)

[框架说明](card-comp-framework-overview.md)

[文件组织](js-service-widget-file.md)

[语法](card-comp-syntax.md)

[HML语法参考](js-service-widget-syntax-hml.md)

[CSS语法参考](js-service-widget-syntax-css.md)

[多语言支持](js-service-widget-multiple-languages.md)

[版本兼容适配](js-service-widget-version-compatibility.md)

[设置主题样式](js-service-widget-theme.md)

[组件通用信息](card-comp-universal-comp-infor.md)

[通用属性](js-service-widget-common-attributes.md)

[通用样式](js-service-widget-common-styles.md)

[通用事件](js-service-widget-common-events.md)

[渐变样式](js-service-widget-common-gradient.md)

[媒体查询](js-service-widget-common-mediaquery.md)

[自定义字体样式](js-service-widget-common-customizing-font.md)

[无障碍](js-service-widget-common-accessibility.md)

[原子布局](js-service-widget-common-atomic-layout.md)

[容器组件](card-comp-container-comp.md)

[badge](js-service-widget-container-badge.md)

[div](js-service-widget-container-div.md)

[list](js-service-widget-container-list.md)

[list-item](js-service-widget-container-list-item.md)

[stack](js-service-widget-container-stack.md)

[swiper](js-service-widget-container-swiper.md)

[基础组件](card-comp-basic-comp.md)

[button](js-service-widget-basic-button.md)

[calendar](js-service-widget-basic-calendar.md)

[chart](js-service-widget-basic-chart.md)

[clock](js-service-widget-basic-clock.md)

[divider](js-service-widget-basic-divider.md)

[image](js-service-widget-basic-image.md)

[input](js-service-widget-basic-input.md)

[progress](js-service-widget-basic-progress.md)

[span](js-service-widget-basic-span.md)

[text](js-service-widget-basic-text.md)

[自定义组件使用说明](js-service-widget-custom-basic-usage.md)

[数据类型说明](js-service-widget-appendix-types.md)

[C API](arkui-c.md)

[模块](arkui-module.md)

[ArkUI_NativeModule](capi-arkui-nativemodule.md)

[ArkUI_Accessibility](capi-arkui-accessibility.md)

[OH_NativeXComponent Native XComponent](capi-oh-nativexcomponent-native-xcomponent.md)

[ArkUI_EventModule](capi-arkui-eventmodule.md)

[WindowManager](capi-windowmanager.md)

[OH_DisplayManager](capi-oh-displaymanager.md)

[头文件](arkui-headerfile.md)

[drag_and_drop.h](capi-drag-and-drop-h.md)

[drawable_descriptor.h](capi-drawable-descriptor-h.md)

[native_animate.h](capi-native-animate-h.md)

[native_dialog.h](capi-native-dialog-h.md)

[native_gesture.h](capi-native-gesture-h.md)

[native_interface.h](capi-native-interface-h.md)

[native_interface_accessibility.h](capi-native-interface-accessibility-h.md)

[native_interface_focus.h](capi-native-interface-focus-h.md)

[native_interface_xcomponent.h](capi-native-interface-xcomponent-h.md)

[native_key_event.h](capi-native-key-event-h.md)

[native_node.h](capi-native-node-h.md)

[native_node_napi.h](capi-native-node-napi-h.md)

[native_render.h](capi-native-render-h.md)

[native_type.h](capi-native-type-h.md)

[native_xcomponent_key_event.h](capi-native-xcomponent-key-event-h.md)

[styled_string.h](capi-styled-string-h.md)

[ui_input_event.h](capi-ui-input-event-h.md)

[oh_window.h](capi-oh-window-h.md)

[oh_window_comm.h](capi-oh-window-comm-h.md)

[oh_window_event_filter.h](capi-oh-window-event-filter-h.md)

[oh_window_pip.h](capi-oh-window-pip-h.md)

[oh_display_capture.h](capi-oh-display-capture-h.md)

[oh_display_info.h](capi-oh-display-info-h.md)

[oh_display_manager.h](capi-oh-display-manager-h.md)

[结构体](arkui-struct.md)

[ArkUI_NodeEvent](capi-arkui-nativemodule-arkui-nodeevent.md)

[ArkUI_Context](capi-arkui-nativemodule-arkui-context.md)

[ArkUI_Context\*](capi-arkui-nativemodule-arkui-context8h.md)

[ArkUI_DragEvent](capi-arkui-nativemodule-arkui-dragevent.md)

[ArkUI_DragPreviewOption](capi-arkui-nativemodule-arkui-dragpreviewoption.md)

[ArkUI_DragAction](capi-arkui-nativemodule-arkui-dragaction.md)

[ArkUI_DragAndDropInfo](capi-arkui-nativemodule-arkui-draganddropinfo.md)

[ArkUI_DrawableDescriptor](capi-arkui-nativemodule-arkui-drawabledescriptor.md)

[OH_PixelmapNative\*](capi-arkui-nativemodule-oh-pixelmapnative8h.md)

[ArkUI_ExpectedFrameRateRange](pi-arkui-nativemodule-arkui-expectedframeraterange.md)

[ArkUI_AnimateCompleteCallback](i-arkui-nativemodule-arkui-animatecompletecallback.md)

[ArkUI_NativeAnimateAPI_1](capi-arkui-nativemodule-arkui-nativeanimateapi-1.md)

[ArkUI_AnimateOption](capi-arkui-nativemodule-arkui-animateoption.md)

[ArkUI_Curve](capi-arkui-nativemodule-arkui-curve.md)

[ArkUI_Curve\*](capi-arkui-nativemodule-arkui-curve8h.md)

[ArkUI_KeyframeAnimateOption](api-arkui-nativemodule-arkui-keyframeanimateoption.md)

[ArkUI_AnimatorOption](capi-arkui-nativemodule-arkui-animatoroption.md)

[ArkUI_Animator\*](capi-arkui-nativemodule-arkui-animator8h.md)

[ArkUI_AnimatorEvent](capi-arkui-nativemodule-arkui-animatorevent.md)

[ArkUI_AnimatorOnFrameEvent](capi-arkui-nativemodule-arkui-animatoronframeevent.md)

[ArkUI_TransitionEffect](capi-arkui-nativemodule-arkui-transitioneffect.md)

[ArkUI_NativeDialogAPI_1](capi-arkui-nativemodule-arkui-nativedialogapi-1.md)

[ArkUI_NativeDialogAPI_2](capi-arkui-nativemodule-arkui-nativedialogapi-2.md)

[ArkUI_NativeDialogAPI_3](capi-arkui-nativemodule-arkui-nativedialogapi-3.md)

[ArkUI_DialogDismissEvent](capi-arkui-nativemodule-arkui-dialogdismissevent.md)

[ArkUI_CustomDialogOptions](capi-arkui-nativemodule-arkui-customdialogoptions.md)

[ArkUI_NativeGestureAPI_1](capi-arkui-nativemodule-arkui-nativegestureapi-1.md)

[ArkUI_NativeGestureAPI_2](capi-arkui-nativemodule-arkui-nativegestureapi-2.md)

[ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)

[ArkUI_GestureInterruptInfo](capi-arkui-nativemodule-arkui-gestureinterruptinfo.md)

[ArkUI_GestureEvent](capi-arkui-nativemodule-arkui-gestureevent.md)

[ArkUI_GestureEventTargetInfo](pi-arkui-nativemodule-arkui-gestureeventtargetinfo.md)

[ArkUI_ParallelInnerGestureEvent](arkui-nativemodule-arkui-parallelinnergestureevent.md)

[ArkUI_TouchRecognizer](capi-arkui-nativemodule-arkui-touchrecognizer.md)

[ArkUI_TouchRecognizerHandle\*](rkui-nativemodule-arkui-touchrecognizerhandlearray.md)

[ArkUI_GestureRecognizerHandle\*](i-arkui-nativemodule-arkui-gesturerecognizerhandle.md)

[ArkUI_AccessibleAction](capi-arkui-accessibility-arkui-accessibleaction.md)

[ArkUI_AccessibleRect](capi-arkui-accessibility-arkui-accessiblerect.md)

[ArkUI_AccessibleRangeInfo](capi-arkui-accessibility-arkui-accessiblerangeinfo.md)

[ArkUI_AccessibleGridInfo](capi-arkui-accessibility-arkui-accessiblegridinfo.md)

[ArkUI_AccessibleGridItemInfo](i-arkui-accessibility-arkui-accessiblegriditeminfo.md)

[ArkUI_AccessibilityProviderCallbacks](accessibility-arkui-accessibilityprovidercallbacks.md)

[ArkUI_AccessibilityProviderCallbacksWithInstance](y-arkui-accessibilityprovidercallbackswithinstance.md)

[ArkUI_AccessibilityElementInfo](arkui-accessibility-arkui-accessibilityelementinfo.md)

[ArkUI_AccessibilityEventInfo](i-arkui-accessibility-arkui-accessibilityeventinfo.md)

[ArkUI_AccessibilityProvider](pi-arkui-accessibility-arkui-accessibilityprovider.md)

[ArkUI_AccessibilityActionArguments](i-accessibility-arkui-accessibilityactionarguments.md)

[ArkUI_AccessibilityElementInfoList](i-accessibility-arkui-accessibilityelementinfolist.md)

[OH_NativeXComponent_HistoricalPoint](ive-xcomponent-oh-nativexcomponent-historicalpoint.md)

[OH_NativeXComponent_TouchPoint](t-native-xcomponent-oh-nativexcomponent-touchpoint.md)

[OH_NativeXComponent_TouchEvent](t-native-xcomponent-oh-nativexcomponent-touchevent.md)

[OH_NativeXComponent_MouseEvent](t-native-xcomponent-oh-nativexcomponent-mouseevent.md)

[OH_NativeXComponent_Callback](ent-native-xcomponent-oh-nativexcomponent-callback.md)

[OH_NativeXComponent_MouseEvent_Callback](xcomponent-oh-nativexcomponent-mouseevent-callback.md)

[OH_NativeXComponent_ExpectedRateRange](e-xcomponent-oh-nativexcomponent-expectedraterange.md)

[OH_NativeXComponent](vexcomponent-native-xcomponent-oh-nativexcomponent.md)

[OH_NativeXComponent_KeyEvent](ent-native-xcomponent-oh-nativexcomponent-keyevent.md)

[OH_NativeXComponent_ExtraMouseEventInfo](xcomponent-oh-nativexcomponent-extramouseeventinfo.md)

[OH_ArkUI_SurfaceHolder](component-native-xcomponent-oh-arkui-surfaceholder.md)

[OH_ArkUI_SurfaceCallback](mponent-native-xcomponent-oh-arkui-surfacecallback.md)

[OHNativeWindow](oh-nativexcomponent-native-xcomponent-nativewindow.md)

[ArkUI_AttributeItem](capi-arkui-nativemodule-arkui-attributeitem.md)

[ArkUI_NodeComponentEvent](capi-arkui-nativemodule-arkui-nodecomponentevent.md)

[ArkUI_StringAsyncEvent](capi-arkui-nativemodule-arkui-stringasyncevent.md)

[ArkUI_TextChangeEvent](capi-arkui-nativemodule-arkui-textchangeevent.md)

[ArkUI_NativeNodeAPI_1](capi-arkui-nativemodule-arkui-nativenodeapi-1.md)

[ArkUI_NodeCustomEvent](capi-arkui-nativemodule-arkui-nodecustomevent.md)

[ArkUI_NodeAdapter\*](capi-arkui-nativemodule-arkui-nodeadapter8h.md)

[ArkUI_NodeAdapterEvent](capi-arkui-nativemodule-arkui-nodeadapterevent.md)

[ArkUI_NodeContentEvent](capi-arkui-nativemodule-arkui-nodecontentevent.md)

[ArkUI_ContextCallback](capi-arkui-nativemodule-arkui-contextcallback.md)

[ArkUI_NumberValue](capi-arkui-nativemodule-arkui-numbervalue.md)

[ARKUI_TextPickerRangeContent](pi-arkui-nativemodule-arkui-textpickerrangecontent.md)

[ARKUI_TextPickerCascadeRangeContent](i-nativemodule-arkui-textpickercascaderangecontent.md)

[ArkUI_ColorStop](capi-arkui-nativemodule-arkui-colorstop.md)

[ArkUI_Rect](capi-arkui-nativemodule-arkui-rect.md)

[ArkUI_IntSize](capi-arkui-nativemodule-arkui-intsize.md)

[ArkUI_IntOffset](capi-arkui-nativemodule-arkui-intoffset.md)

[ArkUI_Margin](capi-arkui-nativemodule-arkui-margin.md)

[ArkUI_TranslationOptions](capi-arkui-nativemodule-arkui-translationoptions.md)

[ArkUI_ScaleOptions](capi-arkui-nativemodule-arkui-scaleoptions.md)

[ArkUI_RotationOptions](capi-arkui-nativemodule-arkui-rotationoptions.md)

[ArkUI_LayoutConstraint](capi-arkui-nativemodule-arkui-layoutconstraint.md)

[ArkUI_DrawContext](capi-arkui-nativemodule-arkui-drawcontext.md)

[ArkUI_Node\*](capi-arkui-nativemodule-arkui-node8h.md)

[ArkUI_NativeDialog\*](capi-arkui-nativemodule-arkui-nativedialog8h.md)

[ArkUI_WaterFlowSectionOption](pi-arkui-nativemodule-arkui-waterflowsectionoption.md)

[ArkUI_ListItemSwipeActionItem](i-arkui-nativemodule-arkui-listitemswipeactionitem.md)

[ArkUI_ListItemSwipeActionOption](arkui-nativemodule-arkui-listitemswipeactionoption.md)

[ArkUI_NodeContent\*](capi-arkui-nativemodule-arkui-nodecontent8h.md)

[ArkUI_AlignmentRuleOption](capi-arkui-nativemodule-arkui-alignmentruleoption.md)

[ArkUI_GuidelineOption](capi-arkui-nativemodule-arkui-guidelineoption.md)

[ArkUI_BarrierOption](capi-arkui-nativemodule-arkui-barrieroption.md)

[ArkUI_ImageAnimatorFrameInfo](pi-arkui-nativemodule-arkui-imageanimatorframeinfo.md)

[ArkUI_ListChildrenMainSize](capi-arkui-nativemodule-arkui-listchildrenmainsize.md)

[ArkUI_ProgressLinearStyleOption](arkui-nativemodule-arkui-progresslinearstyleoption.md)

[ArkUI_CustomProperty](capi-arkui-nativemodule-arkui-customproperty.md)

[ArkUI_HostWindowInfo](capi-arkui-nativemodule-arkui-hostwindowinfo.md)

[ArkUI_ActiveChildrenInfo](capi-arkui-nativemodule-arkui-activechildreninfo.md)

[ArkUI_CrossLanguageOption](capi-arkui-nativemodule-arkui-crosslanguageoption.md)

[AbilityBase_Want](capi-arkui-nativemodule-abilitybase-want.md)

[ArkUI_EmbeddedComponentOption](i-arkui-nativemodule-arkui-embeddedcomponentoption.md)

[ArkUI_AccessibilityState](capi-arkui-nativemodule-arkui-accessibilitystate.md)

[ArkUI_AccessibilityValue](capi-arkui-nativemodule-arkui-accessibilityvalue.md)

[ArkUI_SystemFontStyleEvent](capi-arkui-nativemodule-arkui-systemfontstyleevent.md)

[ArkUI_CustomSpanMeasureInfo](api-arkui-nativemodule-arkui-customspanmeasureinfo.md)

[ArkUI_CustomSpanMetrics](capi-arkui-nativemodule-arkui-customspanmetrics.md)

[ArkUI_CustomSpanDrawInfo](capi-arkui-nativemodule-arkui-customspandrawinfo.md)

[ArkUI_SwiperIndicator](capi-arkui-nativemodule-arkui-swiperindicator.md)

[ArkUI_SwiperDigitIndicator](capi-arkui-nativemodule-arkui-swiperdigitindicator.md)

[ArkUI_SwiperArrowStyle](capi-arkui-nativemodule-arkui-swiperarrowstyle.md)

[ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)

[ArkUI_SnapshotOptions](capi-arkui-nativemodule-arkui-snapshotoptions.md)

[ArkUI_TextPickerRangeContentArray](kui-nativemodule-arkui-textpickerrangecontentarray.md)

[ArkUI_TextCascadePickerRangeContentArray](ivemodule-arkui-textcascadepickerrangecontentarray.md)

[ArkUI_VisibleAreaEventOptions](i-arkui-nativemodule-arkui-visibleareaeventoptions.md)

[ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)

[ArkUI_UIInputEvent](capi-arkui-eventmodule-arkui-uiinputevent.md)

[PictureInPicture_PipConfig](capi-pictureinpicture-pipconfig.md)

[WindowManager_Rect](capi-windowmanager-rect.md)

[OH_PixelmapNative](capi-struct.md)

[WindowManager_WindowProperties](capi-windowmanager-windowproperties.md)

[WindowManager_AvoidArea](capi-windowmanager-avoidarea.md)

[NativeDisplayManager_Rect](capi-nativedisplaymanager-rect.md)

[NativeDisplayManager_WaterfallDisplayAreaRects](api-nativedisplaymanager-waterfalldisplayarearects.md)

[NativeDisplayManager_CutoutInfo](capi-nativedisplaymanager-cutoutinfo.md)

[NativeDisplayManager_DisplayHdrFormat](capi-nativedisplaymanager-displayhdrformat.md)

[NativeDisplayManager_DisplayColorSpace](capi-nativedisplaymanager-displaycolorspace.md)

[NativeDisplayManager_DisplayInfo](capi-nativedisplaymanager-displayinfo.md)

[NativeDisplayManager_DisplaysInfo](capi-nativedisplaymanager-displaysinfo.md)

[ArkUI_CircleShapeOption](capi-arkui-nativemodule-arkui-circleshapeoption.md)

[ArkUI_ColorAnimatablePropertyHandle](i-nativemodule-arkui-coloranimatablepropertyhandle.md)

[ArkUI_ColorPropertyHandle](capi-arkui-nativemodule-arkui-colorpropertyhandle.md)

[ArkUI_CommandPathOption](capi-arkui-nativemodule-arkui-commandpathoption.md)

[ArkUI_FloatAnimatablePropertyHandle](i-nativemodule-arkui-floatanimatablepropertyhandle.md)

[ArkUI_FloatPropertyHandle](capi-arkui-nativemodule-arkui-floatpropertyhandle.md)

[ArkUI_NodeBorderColorOption](api-arkui-nativemodule-arkui-nodebordercoloroption.md)

[ArkUI_NodeBorderRadiusOption](pi-arkui-nativemodule-arkui-nodeborderradiusoption.md)

[ArkUI_NodeBorderStyleOption](api-arkui-nativemodule-arkui-nodeborderstyleoption.md)

[ArkUI_NodeBorderWidthOption](api-arkui-nativemodule-arkui-nodeborderwidthoption.md)

[ArkUI_RectShapeOption](capi-arkui-nativemodule-arkui-rectshapeoption.md)

[ArkUI_RenderContentModifierHandle](kui-nativemodule-arkui-rendercontentmodifierhandle.md)

[ArkUI_RenderNodeClipOption](capi-arkui-nativemodule-arkui-rendernodeclipoption.md)

[ArkUI_RenderNodeHandle](capi-arkui-nativemodule-arkui-rendernodehandle.md)

[ArkUI_RenderNodeMaskOption](capi-arkui-nativemodule-arkui-rendernodemaskoption.md)

[ArkUI_RoundRectShapeOption](capi-arkui-nativemodule-arkui-roundrectshapeoption.md)

[ArkUI_Vector2AnimatablePropertyHandle](nativemodule-arkui-vector2animatablepropertyhandle.md)

[ArkUI_Vector2PropertyHandle](api-arkui-nativemodule-arkui-vector2propertyhandle.md)

[错误码](arkui-arkts-errcode.md)

[UI界面](arkui-ui-arkts-errcode.md)

[动画错误码](errorcode-animator.md)

[弹窗错误码](errorcode-promptaction.md)

[页面路由错误码](errorcode-router.md)

[拖拽事件错误码](errorcode-drag-event.md)

[图像AI分析错误码](errorcode-image-analyzer.md)

[焦点错误码](errorcode-focus.md)

[系统资源错误码](errorcode-system-resource.md)

[半模态错误码](errorcode-bindsheet.md)

[滚动类组件错误码](errorcode-scroll.md)

[截图错误码](errorcode-snapshot.md)

[属性字符串错误码](errorcode-styled-string.md)

[UI上下文错误码](errorcode-uicontext.md)

[注册节点渲染状态监听错误码](errorcode-node-render-monitor.md)

[交互事件错误码](errorcode-event.md)

[Canvas组件错误码](errorcode-canvas.md)

[自定义节点错误码](errorcode-node.md)

[UIExtension错误码](errorcode-uiextension.md)

[用户界面外观服务错误码](errorcode-uiappearance.md)

[NodeAdapter错误码](errorcode-nodeadapter.md)

[XComponent组件错误码](errorcode-xcomponent.md)

[Video组件错误码](errorcode-video.md)

[状态管理错误码](errorcode-statemanagement.md)

[渲染节点错误码](errorcode-node-render.md)

[图形图像](arkui-graphics-images-arkts-errcode.md)

[屏幕错误码](errorcode-display.md)

[窗口错误码](errorcode-window.md)

[UI编译](arkui-compile-arkts-errcode.md)

[编译错误码](_ark_ui_compile.md)

[ArkWeb（方舟Web）](arkweb-api.md)

[ArkTS API](arkweb-arkts.md)

[@ohos.web.webview (Webview)](js-apis-webview.md)

[模块描述](arkts-apis-webview.md)

[Functions](arkts-apis-webview-f.md)

[Class (AdsBlockManager)](arkts-apis-webview-adsblockmanager.md)

[Class (BackForwardCacheOptions)](arkts-apis-webview-backforwardcacheoptions.md)

[Class (BackForwardCacheSupportedFeatures)](kts-apis-webview-backforwardcachesupportedfeatures.md)

[Class (GeolocationPermissions)](arkts-apis-webview-geolocationpermissions.md)

[Class (JsMessageExt)](arkts-apis-webview-jsmessageext.md)

[Class (MediaSourceInfo)](arkts-apis-webview-mediasourceinfo.md)

[Class (NativeMediaPlayerSurfaceInfo)](arkts-apis-webview-nativemediaplayersurfaceinfo.md)

[Class (PdfData)](arkts-apis-webview-pdfdata.md)

[Class (ProxyConfig)](arkts-apis-webview-proxyconfig.md)

[Class (ProxyController)](arkts-apis-webview-proxycontroller.md)

[Class (ProxyRule)](arkts-apis-webview-proxyrule.md)

[Class (WebviewController)](arkts-apis-webview-webviewcontroller.md)

[Class (WebCookieManager)](arkts-apis-webview-webcookiemanager.md)

[Class (WebDataBase)](arkts-apis-webview-webdatabase.md)

[Class (WebDownloadDelegate)](arkts-apis-webview-webdownloaddelegate.md)

[Class (WebDownloadItem)](arkts-apis-webview-webdownloaditem.md)

[Class (WebDownloadManager)](arkts-apis-webview-webdownloadmanager.md)

[Class (WebHttpBodyStream)](arkts-apis-webview-webhttpbodystream.md)

[Class (WebMessageExt)](arkts-apis-webview-webmessageext.md)

[Class (WebResourceHandler)](arkts-apis-webview-webresourcehandler.md)

[Class (WebSchemeHandler)](arkts-apis-webview-webschemehandler.md)

[Class (WebSchemeHandlerRequest)](arkts-apis-webview-webschemehandlerrequest.md)

[Class (WebSchemeHandlerResponse)](arkts-apis-webview-webschemehandlerresponse.md)

[Class (WebStorage)](arkts-apis-webview-webstorage.md)

[Interface (BackForwardList)](arkts-apis-webview-backforwardlist.md)

[Interface (NativeMediaPlayerBridge)](arkts-apis-webview-nativemediaplayerbridge.md)

[Interface (NativeMediaPlayerHandler)](arkts-apis-webview-nativemediaplayerhandler.md)

[Interface (WebMessagePort)](arkts-apis-webview-webmessageport.md)

[Interfaces (其他)](arkts-apis-webview-i.md)

[Enums](arkts-apis-webview-e.md)

[Types](arkts-apis-webview-t.md)

[@ohos.web.netErrorList (ArkWeb网络协议栈错误列表)](arkts-apis-neterrorlist.md)

[ArkTS 组件](arkweb-comp.md)

[Web](ts-basic-components-web.md)

[组件描述](arkts-basic-components-web.md)

[属性](arkts-basic-components-web-attributes.md)

[事件](arkts-basic-components-web-events.md)

[Class (ClientAuthenticationHandler)](s-basic-components-web-clientauthenticationhandler.md)

[Class (ConsoleMessage)](arkts-basic-components-web-consolemessage.md)

[Class (ControllerHandler)](arkts-basic-components-web-controllerhandler.md)

[Class (DataResubmissionHandler)](arkts-basic-components-web-dataresubmissionhandler.md)

[Class (EventResult)](arkts-basic-components-web-eventresult.md)

[Class (FileSelectorParam)](arkts-basic-components-web-fileselectorparam.md)

[Class (FileSelectorResult)](arkts-basic-components-web-fileselectorresult.md)

[Class (FullScreenExitHandler)](arkts-basic-components-web-fullscreenexithandler.md)

[Class (HttpAuthHandler)](arkts-basic-components-web-httpauthhandler.md)

[Class (JsGeolocation)](arkts-basic-components-web-jsgeolocation.md)

[Class (JsResult)](arkts-basic-components-web-jsresult.md)

[Class (PermissionRequest)](arkts-basic-components-web-permissionrequest.md)

[Class (ScreenCaptureHandler)](arkts-basic-components-web-screencapturehandler.md)

[Class (SslErrorHandler)](arkts-basic-components-web-sslerrorhandler.md)

[Class (WebContextMenuParam)](arkts-basic-components-web-webcontextmenuparam.md)

[Class (WebContextMenuResult)](arkts-basic-components-web-webcontextmenuresult.md)

[Class (WebCookie)](arkts-basic-components-web-webcookie.md)

[Class (WebKeyboardController)](arkts-basic-components-web-webkeyboardcontroller.md)

[Class (WebResourceError)](arkts-basic-components-web-webresourceerror.md)

[Class (WebResourceRequest)](arkts-basic-components-web-webresourcerequest.md)

[Class (WebResourceResponse)](arkts-basic-components-web-webresourceresponse.md)

[Interfaces（其他）](arkts-basic-components-web-i.md)

[Enums](arkts-basic-components-web-e.md)

[Types](arkts-basic-components-web-t.md)

[Class (WebController, deprecated)](arkts-basic-components-web-webcontroller.md)

[C API](arkweb-c.md)

[模块](arkweb-module.md)

[Web](capi-web.md)

[头文件](arkweb-headerfile.md)

[arkweb_error_code.h](capi-arkweb-error-code-h.md)

[arkweb_interface.h](capi-arkweb-interface-h.md)

[arkweb_net_error_list.h](capi-arkweb-net-error-list-h.md)

[arkweb_scheme_handler.h](capi-arkweb-scheme-handler-h.md)

[arkweb_type.h](capi-arkweb-type-h.md)

[native_interface_arkweb.h](capi-native-interface-arkweb-h.md)

[结构体](arkweb-struct.md)

[ArkWeb_AnyNativeAPI](capi-web-arkweb-anynativeapi.md)

[ArkWeb_BlanklessInfo](capi-web-arkweb-blanklessinfo.md)

[ArkWeb_SchemeHandler_](capi-web-arkweb-schemehandler.md)

[ArkWeb_ResourceHandler_](capi-web-arkweb-resourcehandler.md)

[ArkWeb_Response_](capi-web-arkweb-response.md)

[ArkWeb_ResourceRequest_](capi-web-arkweb-resourcerequest.md)

[ArkWeb_RequestHeaderList_](capi-web-arkweb-requestheaderlist.md)

[ArkWeb_HttpBodyStream_](capi-web-arkweb-httpbodystream.md)

[ArkWeb_JavaScriptBridgeData](capi-web-arkweb-javascriptbridgedata.md)

[ArkWeb_WebMessage\*](capi-web-arkweb-webmessage8h.md)

[ArkWeb_JavaScriptValue\*](capi-web-arkweb-javascriptvalue8h.md)

[ArkWeb_WebMessagePort\*](capi-web-arkweb-webmessageport8h.md)

[ArkWeb_JavaScriptObject](capi-web-arkweb-javascriptobject.md)

[ArkWeb_ProxyMethod](capi-web-arkweb-proxymethod.md)

[ArkWeb_ProxyMethodWithResult](capi-web-arkweb-proxymethodwithresult.md)

[ArkWeb_ProxyObject](capi-web-arkweb-proxyobject.md)

[ArkWeb_ProxyObjectWithResult](capi-web-arkweb-proxyobjectwithresult.md)

[ArkWeb_ControllerAPI](capi-web-arkweb-controllerapi.md)

[ArkWeb_ComponentAPI](capi-web-arkweb-componentapi.md)

[ArkWeb_WebMessagePortAPI](capi-web-arkweb-webmessageportapi.md)

[ArkWeb_WebMessageAPI](capi-web-arkweb-webmessageapi.md)

[ArkWeb_CookieManagerAPI](capi-web-arkweb-cookiemanagerapi.md)

[ArkWeb_JavaScriptValueAPI](capi-web-arkweb-javascriptvalueapi.md)

[错误码](arkweb-arkts-errcode.md)

[Webview错误码](errorcode-webview.md)

[Background Tasks Kit（后台任务开发服务）](background-tasks-api.md)

[ArkTS API](background-tasks-arkts.md)

[@ohos.reminderAgentManager (后台代理提醒)](js-apis-reminderagentmanager.md)

[@ohos.resourceschedule.backgroundTaskManager (后台任务管理)](js-apis-resourceschedule-backgroundtaskmanager.md)

[@ohos.resourceschedule.workScheduler (延迟任务调度)](js-apis-resourceschedule-workscheduler.md)

[@ohos.WorkSchedulerExtensionAbility (延迟任务调度回调)](js-apis-workschedulerextensionability.md)

[@ohos.resourceschedule.backgroundProcessManager (后台子进程管控)](js-apis-backgroundprocessmanager.md)

[application](background-tasks-arkts-application.md)

[WorkSchedulerExtensionContext](is-inner-application-workschedulerextensioncontext.md)

[已停止维护的接口](background-tasks-arkts-dep.md)

[@ohos.backgroundTaskManager (后台任务管理)](js-apis-backgroundtaskmanager.md)

[@ohos.bundleState (设备使用信息统计)](js-apis-deviceusagestatistics.md)

[@ohos.reminderAgent (后台代理提醒)](js-apis-reminderagent.md)

[C API](background-tasks-c.md)

[模块](background-tasks-module.md)

[BackgroundProcessManager](capi-backgroundprocessmanager.md)

[TransientTask](capi-transienttask.md)

[头文件](background-tasks-headerfile.md)

[background_process_manager.h](capi-background-process-manager-h.md)

[transient_task_api.h](capi-transient-task-api-h.md)

[transient_task_type.h](capi-transient-task-type-h.md)

[结构体](background-tasks-struct.md)

[TransientTask_DelaySuspendInfo](capi-transienttask-transienttask-delaysuspendinfo.md)

[TransientTask_TransientTaskInfo](capi-transienttask-transienttask-transienttaskinfo.md)

[错误码](background-tasks-arkts-errcode.md)

[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)

[backgroundProcessManager错误码](errorcode-backgroundprocessmanager.md)

[reminderAgentManager错误码](errorcode-reminderagentmanager.md)

[workScheduler错误码](errorcode-workscheduler.md)

[Core File Kit（文件基础服务）](core-file-api.md)

[ArkTS API](core-file-arkts.md)

[@ohos.application.BackupExtensionAbility (备份恢复扩展能力)](js-apis-application-backupextensionability.md)

[@ohos.file.cloudSync (端云同步能力)](js-apis-file-cloudsync.md)

[@ohos.file.cloudSyncManager (端云同步管理能力)](js-apis-file-cloudsyncmanager.md)

[@ohos.file.environment (目录环境能力)](js-apis-file-environment.md)

[@ohos.file.fileuri (文件URI)](js-apis-file-fileuri.md)

[@ohos.file.fs (文件管理)](js-apis-file-fs.md)

[@ohos.file.hash (文件哈希处理)](js-apis-file-hash.md)

[@ohos.file.picker (选择器)](js-apis-file-picker.md)

[@ohos.file.securityLabel (数据标签)](js-apis-file-securitylabel.md)

[@ohos.file.statvfs (文件系统空间统计)](js-apis-file-statvfs.md)

[@ohos.file.storageStatistics (应用空间统计)](js-apis-file-storage-statistics.md)

[@ohos.fileshare (文件分享)](js-apis-fileshare.md)

[@ohos.file.BackupExtensionContext (备份恢复扩展能力)](js-apis-file-backupextensioncontext.md)

[已停止维护的接口](core-file-arkts-dep.md)

[@ohos.document (文件交互)](js-apis-document.md)

[@ohos.fileio (文件管理)](js-apis-fileio.md)

[@ohos.statfs (statfs)](js-apis-statfs.md)

[@system.file (文件存储)](js-apis-system-file.md)

[C API](core-file-c.md)

[模块](core-file-module.md)

[Environment](capi-environment.md)

[FileIO](capi-fileio.md)

[fileShare](capi-fileshare.md)

[fileUri](capi-fileuri.md)

[头文件](core-file-headerfile.md)

[oh_environment.h](capi-oh-environment-h.md)

[error_code.h](capi-error-code-h.md)

[oh_fileio.h](capi-oh-fileio-h.md)

[oh_file_share.h](capi-oh-file-share-h.md)

[oh_file_uri.h](capi-oh-file-uri-h.md)

[结构体](core-file-struct.md)

[FileShare_PolicyErrorResult](capi-fileshare-fileshare-policyerrorresult.md)

[FileShare_PolicyInfo](capi-fileshare-fileshare-policyinfo.md)

[错误码](core-file-arkts-errcode.md)

[文件管理错误码](errorcode-filemanagement.md)

[Data Augmentation Kit（数据增强服务）](data-augmentation-api.md)

[ArkTS API](dataaugmentation-arkts.md)

[rag（检索增强生成）](dataaugmentation-rag-api.md)

[retrieval（智慧化数据平台）](dataaugmentation-retrieval-api.md)

[knowledgeProcessor（知识加工）](dataaugmentation-knowledgeprocessor-api.md)

[localChatModel（端侧问答模型）](dataaugmentation-localchatmodel-api.md)

[ArkTS API错误码](dataaugmentation-error-code.md)

[C API](dataaugmentation-capi.md)

[模块](dataaugmentation-capi-module.md)

[AIP](dataaugmentation-capi-aip.md)

[Retrieval](dataaugmentation-capi-retrieval.md)

[头文件和结构体](dataaugmentation-capi-header-struct.md)

[aip_error_code.h](dataaugmentation-aip-error-code.md)

[aip_retrieval.h](dataaugmentation-aip-retrieval.md)

[aip_retrieval_condition.h](dataaugmentation-aip-retrieval-condition.md)

[aip_retrieval_condition_vector.h](dataaugmentation-aip-retrieval-condition-vector.md)

[aip_retrieval_query.h](dataaugmentation-aip-retrieval-query.md)

[aip_retrieval_record.h](dataaugmentation-aip-retrieval-record.md)

[Form Kit（卡片开发服务）](form-api.md)

[ArkTS API](form-arkts.md)

[@ohos.app.form.formBindingData (卡片数据绑定类)](js-apis-app-form-formbindingdata.md)

[@ohos.app.form.FormExtensionAbility (FormExtensionAbility)](js-apis-app-form-formextensionability.md)

[@ohos.app.form.formInfo (formInfo)](js-apis-app-form-forminfo.md)

[@ohos.app.form.formProvider (formProvider)](js-apis-app-form-formprovider.md)

[@ohos.app.form.FormEditExtensionAbility (FormEditExtensionAbility)](js-apis-app-form-formeditextensionability.md)

[@ohos.app.form.LiveFormExtensionAbility (LiveFormExtensionAbility)](js-apis-app-form-liveformextensionability.md)

[application](form-arkts-application.md)

[FormExtensionContext](js-apis-inner-application-formextensioncontext.md)

[FormEditExtensionContext](js-apis-inner-application-formeditextensioncontext.md)

[LiveFormExtensionContext](js-apis-application-liveformextensioncontext.md)

[已停止维护的接口](form-arkts-dep.md)

[@ohos.application.formBindingData (卡片数据绑定类)](js-apis-application-formbindingdata.md)

[@ohos.application.formError (formError)](js-apis-application-formerror.md)

[@ohos.application.formInfo (formInfo)](js-apis-application-forminfo.md)

[@ohos.application.formProvider (formProvider)](js-apis-application-formprovider.md)

[错误码](form-arkts-errcode.md)

[卡片错误码](errorcode-form.md)

[IME Kit（输入法开发服务）](ime-api.md)

[ArkTS API](ime-arkts.md)

[@ohos.InputMethodExtensionAbility (InputMethodExtensionAbility)](js-apis-inputmethod-extension-ability.md)

[@ohos.InputMethodExtensionContext (InputMethodExtensionContext)](js-apis-inputmethod-extension-context.md)

[@ohos.inputMethod.Panel (输入法面板)](js-apis-inputmethod-panel.md)

[@ohos.InputMethodSubtype (输入法子类型)](js-apis-inputmethod-subtype.md)

[@ohos.inputMethod (输入法框架)](js-apis-inputmethod.md)

[@ohos.inputMethodEngine (输入法服务)](js-apis-inputmethodengine.md)

[@ohos.inputMethodList (输入法切换列表控件)](js-apis-inputmethodlist.md)

[C API](ime-c.md)

[模块](ime-module.md)

[InputMethod](capi-inputmethod.md)

[头文件](ime-headerfile.md)

[inputmethod_attach_options_capi.h](capi-inputmethod-attach-options-capi-h.md)

[inputmethod_controller_capi.h](capi-inputmethod-controller-capi-h.md)

[inputmethod_cursor_info_capi.h](capi-inputmethod-cursor-info-capi-h.md)

[inputmethod_inputmethod_proxy_capi.h](capi-inputmethod-inputmethod-proxy-capi-h.md)

[inputmethod_private_command_capi.h](capi-inputmethod-private-command-capi-h.md)

[inputmethod_text_avoid_info_capi.h](capi-inputmethod-text-avoid-info-capi-h.md)

[inputmethod_text_config_capi.h](capi-inputmethod-text-config-capi-h.md)

[inputmethod_text_editor_proxy_capi.h](capi-inputmethod-text-editor-proxy-capi-h.md)

[inputmethod_types_capi.h](capi-inputmethod-types-capi-h.md)

[结构体](ime-struct.md)

[InputMethod_AttachOptions](capi-inputmethod-inputmethod-attachoptions.md)

[InputMethod_CursorInfo](capi-inputmethod-inputmethod-cursorinfo.md)

[InputMethod_InputMethodProxy](capi-inputmethod-inputmethod-inputmethodproxy.md)

[InputMethod_PrivateCommand](capi-inputmethod-inputmethod-privatecommand.md)

[InputMethod_TextAvoidInfo](capi-inputmethod-inputmethod-textavoidinfo.md)

[InputMethod_TextConfig](capi-inputmethod-inputmethod-textconfig.md)

[InputMethod_TextEditorProxy](capi-inputmethod-inputmethod-texteditorproxy.md)

[错误码](ime-arkts-errcode.md)

[输入法框架错误码](errorcode-inputmethod-framework.md)

[IPC Kit（进程间通信服务）](ipc-api.md)

[ArkTS API](ipc-arkts.md)

[@ohos.rpc (RPC通信)](js-apis-rpc.md)

[C API](ipc-c.md)

[模块](ipc-moudle.md)

[OHIPCParcel](capi-ohipcparcel.md)

[OHIPCRemoteObject](capi-ohipcremoteobject.md)

[OHIPCSkeleton](capi-ohipcskeleton.md)

[OHIPCErrorCode](capi-ohipcerrorcode.md)

[IPCKit](capi-ipckit.md)

[头文件](ipc-headerfile.md)

[ipc_cparcel.h](capi-ipc-cparcel-h.md)

[ipc_cremote_object.h](capi-ipc-cremote-object-h.md)

[ipc_cskeleton.h](capi-ipc-cskeleton-h.md)

[ipc_error_code.h](capi-ipc-error-code-h.md)

[ipc_kit.h](capi-ipc-kit-h.md)

[结构体](ipc-struct.md)

[OH_IPC_MessageOption](capi-ohipcremoteobject-oh-ipc-messageoption.md)

[OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md)

[OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md)

[OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md)

[错误码](ipc-arkts-errcode.md)

[RPC错误码](errorcode-rpc.md)

[Localization Kit（本地化开发服务）](localization-api.md)

[ArkTS API](localization-arkts.md)

[@ohos.i18n (国际化-I18n)](js-apis-i18n.md)

[@ohos.intl (国际化-Intl)](js-apis-intl.md)

[@ohos.resourceManager (资源管理)](js-apis-resource-manager.md)

[@ohos.sendableResourceManager (资源管理)](js-apis-sendable-resource-manager.md)

[global](localization-global-arkts.md)

[RawFileDescriptor](js-apis-rawfiledescriptor.md)

[Resource](js-apis-resource.md)

[SendableResource](js-apis-sendableresource.md)

[C API](localization-c.md)

[模块](localization-module.md)

[rawfile](capi-rawfile.md)

[resourcemanager](capi-resourcemanager.md)

[头文件](localization-headerfile.md)

[ohresmgr.h](capi-ohresmgr-h.md)

[raw_dir.h](capi-raw-dir-h.md)

[raw_file.h](capi-raw-file-h.md)

[raw_file_manager.h](capi-raw-file-manager-h.md)

[resmgr_common.h](capi-resmgr-common-h.md)

[结构体](localization-struct.md)

[RawDir](capi-rawfile-rawdir.md)

[RawFileDescriptor](capi-rawfile-rawfiledescriptor.md)

[RawFileDescriptor64](capi-rawfile-rawfiledescriptor64.md)

[RawFile](capi-rawfile-rawfile.md)

[RawFile64](capi-rawfile-rawfile64.md)

[NativeResourceManager](capi-rawfile-nativeresourcemanager.md)

[ResourceManager_Configuration](capi-resourcemanager-resourcemanager-configuration.md)

[错误码](localization-arkts-errcode.md)

[I18n错误码](errorcode-i18n.md)

[资源管理错误码](errorcode-resource-manager.md)

[UI Design Kit（UI设计套件）](ui-design-api.md)

[ArkTS API](ui-design-arkts.md)

[hdsDrawable](ui-design-hdsdrawable.md)

[symbolRegister](ui-design-symbolregister.md)

[hdsEffect](ui-design-hdseffect.md)

[ArkTS API错误码](ui-design-error-code.md)

[ArkTS组件](ui-design-arkts-component.md)

[HdsNavigation](ui-design-hdsnavigation.md)

[HdsNavDestination](ui-design-hdsnavdestination.md)

[HdsSideBar](ui-design-hdssidebar.md)

[HdsSnackBar](ui-design-hdssnackbar.md)

[HdsSideMenu](ui-design-hdssidemenu.md)

[HdsActionBar](ui-design-hdsactionbar.md)

[HdsTabs](ui-design-hdstabs.md)

[HdsListItem](ui-design-hdslistitem.md)

[HdsListItemCard](ui-design-hdslistitemcard.md)

[HdsVisualComponent](ui-design-hds-visual-component.md)

[MultiWindowEntryInAPP](ui-design-multiwindowentryinapp-api.md)

系统

[安全](system-security-api.md)

[Asset Store Kit（关键资产存储服务）](asset-store-api.md)

[ArkTS API](asset-store-arkts.md)

[@ohos.security.asset (关键资产存储服务)](js-apis-asset.md)

[C API](asset-store-c.md)

[模块](asset-store-module.md)

[AssetApi](capi-assetapi.md)

[AssetType](capi-assettype.md)

[头文件](asset-store-headerfile.md)

[asset_api.h](capi-asset-api-h.md)

[asset_type.h](capi-asset-type-h.md)

[结构体](asset-store-struct.md)

[Asset_Blob](capi-assettype-asset-blob.md)

[Asset_Value](capi-assettype-asset-value.md)

[Asset_Attr](capi-assettype-asset-attr.md)

[Asset_Result](capi-assettype-asset-result.md)

[Asset_ResultSet](capi-assettype-asset-resultset.md)

[Asset_SyncResult](capi-assettype-asset-syncresult.md)

[错误码](asset-store-arkts-errcode.md)

[关键资产存储服务(ASSET)错误码](errorcode-asset.md)

[Crypto Architecture Kit（加解密算法框架服务）](crypto-architecture-api.md)

[ArkTS API](crypto-architecture-arkts.md)

[@ohos.security.cryptoFramework (加解密算法库框架)](js-apis-cryptoframework.md)

[已停止维护的接口](crypto-architecture-arkts-dep.md)

[@system.cipher (加密算法)](js-apis-system-cipher.md)

[C API](crypto-architecture-c.md)

[模块](crypto-architecture-module.md)

[CryptoArchitectureKit](capi-cryptoarchitecturekit.md)

[CryptoAsymCipherApi](capi-cryptoasymcipherapi.md)

[CryptoAsymKeyApi](capi-cryptoasymkeyapi.md)

[CryptoCommonApi](capi-cryptocommonapi.md)

[CryptoDigestApi](capi-cryptodigestapi.md)

[CryptoKdfApi](capi-cryptokdfapi.md)

[CryptoKeyAgreementApi](capi-cryptokeyagreementapi.md)

[CryptoMacApi](capi-cryptomacapi.md)

[CryptoRandApi](capi-cryptorandapi.md)

[CryptoSignatureApi](capi-cryptosignatureapi.md)

[CryptoSymCipherApi](capi-cryptosymcipherapi.md)

[CryptoSymKeyApi](capi-cryptosymkeyapi.md)

[头文件](crypto-architecture-headerfile.md)

[crypto_architecture_kit.h](capi-crypto-architecture-kit-h.md)

[crypto_asym_cipher.h](capi-crypto-asym-cipher-h.md)

[crypto_asym_key.h](capi-crypto-asym-key-h.md)

[crypto_common.h](capi-crypto-common-h.md)

[crypto_digest.h](capi-crypto-digest-h.md)

[crypto_kdf.h](capi-crypto-kdf-h.md)

[crypto_key_agreement.h](capi-crypto-key-agreement-h.md)

[crypto_mac.h](capi-crypto-mac-h.md)

[crypto_rand.h](capi-crypto-rand-h.md)

[crypto_signature.h](capi-crypto-signature-h.md)

[crypto_sym_cipher.h](capi-crypto-sym-cipher-h.md)

[crypto_sym_key.h](capi-crypto-sym-key-h.md)

[结构体](crypto-architecture-struct.md)

[Crypto_DataBlob](capi-cryptocommonapi-crypto-datablob.md)

[OH_CryptoAsymCipher](capi-cryptoasymcipherapi-oh-cryptoasymcipher.md)

[OH_CryptoSm2CiphertextSpec](api-cryptoasymcipherapi-oh-cryptosm2ciphertextspec.md)

[OH_CryptoKeyPair](capi-cryptoasymkeyapi-oh-cryptokeypair.md)

[OH_CryptoPubKey](capi-cryptoasymkeyapi-oh-cryptopubkey.md)

[OH_CryptoPrivKey](capi-cryptoasymkeyapi-oh-cryptoprivkey.md)

[OH_CryptoAsymKeyGenerator](capi-cryptoasymkeyapi-oh-cryptoasymkeygenerator.md)

[OH_CryptoPrivKeyEncodingParams](pi-cryptoasymkeyapi-oh-cryptoprivkeyencodingparams.md)

[OH_CryptoAsymKeySpec](capi-cryptoasymkeyapi-oh-cryptoasymkeyspec.md)

[OH_CryptoAsymKeyGeneratorWithSpec](cryptoasymkeyapi-oh-cryptoasymkeygeneratorwithspec.md)

[OH_CryptoEcPoint](capi-cryptoasymkeyapi-oh-cryptoecpoint.md)

[OH_CryptoDigest](capi-cryptodigestapi-oh-cryptodigest.md)

[OH_CryptoKdf](capi-cryptokdfapi-oh-cryptokdf.md)

[OH_CryptoKdfParams](capi-cryptokdfapi-oh-cryptokdfparams.md)

[OH_CryptoKeyAgreement](capi-cryptokeyagreementapi-oh-cryptokeyagreement.md)

[OH_CryptoMac](capi-cryptomacapi-oh-cryptomac.md)

[OH_CryptoRand](capi-cryptorandapi-oh-cryptorand.md)

[OH_CryptoVerify](capi-cryptosignatureapi-oh-cryptoverify.md)

[OH_CryptoSign](capi-cryptosignatureapi-oh-cryptosign.md)

[OH_CryptoEccSignatureSpec](capi-cryptosignatureapi-oh-cryptoeccsignaturespec.md)

[OH_CryptoSymCipher](capi-cryptosymcipherapi-oh-cryptosymcipher.md)

[OH_CryptoSymCipherParams](capi-cryptosymcipherapi-oh-cryptosymcipherparams.md)

[OH_CryptoSymKey](capi-cryptosymkeyapi-oh-cryptosymkey.md)

[OH_CryptoSymKeyGenerator](capi-cryptosymkeyapi-oh-cryptosymkeygenerator.md)

[错误码](crypto-architecture-arkts-errcode.md)

[crypto framework错误码](errorcode-crypto-framework.md)

[Data Protection Kit（数据保护服务）](data-protection-api.md)

[ArkTS API](data-protection-arkts.md)

[@ohos.dlpPermission (数据防泄漏)](js-apis-dlppermission.md)

[C API](data-protection-c.md)

[模块](data-protection-module.md)

[DlpPermissionApi](capi-dlppermissionapi.md)

[头文件](data-protection-headerfile.md)

[dlp_permission_api.h](capi-dlp-permission-api-h.md)

[错误码](data-protection-arkts-errcode.md)

[DLP服务错误码](errorcode-dlp.md)

[Device Security Kit（设备安全服务）](device-security-api.md)

[ArkTS API](devicesecurity-arktsapi.md)

[DeviceVerify（应用设备状态检测）](devicesecurity-deviceverify-api.md)

[SafetyDetect（安全检测）](devicesecurity-safetydetectenhanced-api.md)

[TrustedAppService（可信应用服务）](devicesecurity-taas-api.md)

[BusinessRiskIntelligentDetection（业务风险检测）](devicesecurity-brid-api.md)

[SecurityAudit（安全审计）](devicesecurity-securityaudit-api.md)

[AntifraudPicker（反诈选择器）](devicesecurity-antifraudpicker-api.md)

[TrustedAuthentication（数字盾服务）](devicesecurity-trusted-auth-api.md)

[DlpAntiPeep（防窥保护）](devicesecurity-dlpantipeep-api.md)

[ArkTS API错误码](devicesecurity-arktsapi-errcode.md)

[DeviceVerify（应用设备状态检测）](devicesecurity-arktsapi-errcode-deviceverify.md)

[SafetyDetect（安全检测）](devicesecurity-arktsapi-errcode-safetydetect.md)

[TrustedAppService（可信应用服务）](devicesecurity-arktsapi-errcode-taas.md)

[BusinessRiskIntelligentDetection（业务风险检测）](devicesecurity-arktsapi-errcode-brid.md)

[SecurityAudit（安全审计）](devicesecurity-arktsapi-errcode-securityaudit.md)

[AntifraudPicker（反诈选择器）](devicesecurity-arktsapi-errcode-antifraudpicker.md)

[TrustedAuthentication （数字盾服务）](devicesecurity-arktsapi-errcode-trusted-auth.md)

[DlpAntiPeep（防窥保护）](devicesecurity-arktsapi-errcode-dlpantipeep.md)

[C API](devicesecurity-c.md)

[模块](devicesecurity-capi-index.md)

[DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md)

[SecurityAudit](devicesecurity-capi-securityaudit.md)

[SecurityAntivirus](devicesecurity-capi-securityantivirus.md)

[头文件](devicesecurity-capi-files.md)

[device_security_mode.h](devicesecurity-capi-device-security-mode-8h.md)

[security_audit.h](devicesecurity-capi-security-audit-8h.md)

[security_antivirus.h](devicesecurity-capi-security-antivirus-8h.md)

[结构体](devicesecurity-capi-structs.md)

[SecurityAudit_Event](devicesecurity-capi-structs-securityaudit-event.md)

[SecurityAudit_Filter](devicesecurity-capi-structs-securityaudit-filter.md)

[SecurityAntivirus_Antivirus](devicesecurity-capi-structs-securityantivirus.md)

[REST API](devicesecurity-restapi.md)

[验证deviceToken](devicesecurity-deviceverify-checkdevicetoken.md)

[查询设备标记状态](devicesecurity-deviceverify-getdevicestatus.md)

[更新设备标记状态](devicesecurity-deviceverify-updatedevicestatus.md)

[删除设备标记状态](devicesecurity-deviceverify-deletedevicestatus.md)

[REST API错误码](devicesecurity-restapi-errcode.md)

[Enterprise Data Guard Kit（企业数据保护服务）](data-guard-api.md)

[ArkTS API](data-guard-arkts.md)

[fileGuard (文件分级管控)](dataguard-fileguard.md)

[recoveryKey（企业恢复密钥）](dataguard-recoverykey.md)

[ArkTS API 错误码](dataguard-error-code.md)

[Online Authentication Kit（在线认证服务）](online-authentication-api.md)

[ArkTS API](onlineauthentication_arkts.md)

[FIDO](onlineauthentication-fido-api.md)

[IFAA](onlineauthentication-ifaa-api.md)

[SOTER](onlineauthentication-soter-api.md)

[通行密钥](onlineauthentication-passkey-api.md)

[ArkTS API错误码](onlineauthentication-error-code.md)

[FIDO](onlineauthentication-error-code-fido.md)

[IFAA](onlineauthentication-error-code-ifaa.md)

[SOTER](onlineauthentication-error-code-soter.md)

[通行密钥](onlineauthentication-error-code-passkey.md)

[C API](online-authentication-c.md)

[模块](onlineauthentication_capi_module.md)

[通行密钥](passkey.md)

[头文件和结构体](onlineauthentication_capi_headerandstruct.md)

[头文件](onlineauthentication_capi_header.md)

[fido2_api.h](onlineauthentication_capi_header_fido2.md)

[结构体](onlineauthentication_capi_struct.md)

[AuthenticationExtensionsClientOutputs](_authentication_extensions_client_outputs.md)

[FIDO2_AttestationFormatsArray](_f_i_d_o2___attestation_formats_array.md)

[FIDO2_AuthenticatorAttestationResponse](_f_i_d_o2___authenticator_attestation_response.md)

[FIDO2_AuthenticatorMetadata](_f_i_d_o2___authenticator_metadata.md)

[FIDO2_AuthenticatorMetadataArray](_f_i_d_o2___authenticator_metadata_array.md)

[FIDO2_AuthenticatorResponse](_f_i_d_o2___authenticator_response.md)

[FIDO2_AuthenticatorSelectionCriteria](_f_i_d_o2___authenticator_selection_criteria.md)

[FIDO2_AuthenticatorTransportArray](_f_i_d_o2___authenticator_transport_array.md)

[FIDO2_Capability](_f_i_d_o2___capability.md)

[FIDO2_CapabilityArray](_f_i_d_o2___capability_array.md)

[FIDO2_CredentialCreationOptionArray](_f_i_d_o2___credential_creation_option_array.md)

[FIDO2_CredentialCreationOptions](_f_i_d_o2___credential_creation_options.md)

[FIDO2_CredentialRequestOptions](_f_i_d_o2___credential_request_options.md)

[FIDO2_PublicKeyAssertionCredential](_f_i_d_o2___public_key_assertion_credential.md)

[FIDO2_PublicKeyAttestationCredential](_f_i_d_o2___public_key_attestation_credential.md)

[FIDO2_PublicKeyCredentialCreationOptions](_f_i_d_o2___public_key_credential_creation_options.md)

[FIDO2_PublicKeyCredentialDescriptor](_f_i_d_o2___public_key_credential_descriptor.md)

[FIDO2_PublicKeyCredentialDescriptorArray](_f_i_d_o2___public_key_credential_descriptor_array.md)

[FIDO2_PublicKeyCredentialHintArray](_f_i_d_o2___public_key_credential_hint_array.md)

[FIDO2_PublicKeyCredentialParameters](_f_i_d_o2___public_key_credential_parameters.md)

[FIDO2_PublicKeyCredentialRequestOptions](_f_i_d_o2___public_key_credential_request_options.md)

[FIDO2_PublicKeyCredentialRpEntity](_f_i_d_o2___public_key_credential_rp_entity.md)

[FIDO2_PublicKeyCredentialUserEntity](_f_i_d_o2___public_key_credential_user_entity.md)

[FIDO2_TokenBinding](_f_i_d_o2___token_binding.md)

[Uint8Buff](_uint8_buff.md)

[Device Certificate Kit（设备证书服务）](device-certificate-api.md)

[ArkTS API](device-certificate-arkts.md)

[@ohos.security.cert (证书模块)](js-apis-cert.md)

[@ohos.security.certManager (证书管理模块)](js-apis-certmanager.md)

[@ohos.security.certManagerDialog (证书管理对话框模块)](js-apis-certmanagerdialog.md)

[错误码](device-certificate-arkts-errcode.md)

[证书错误码](errorcode-cert.md)

[证书管理错误码](errorcode-certmanager.md)

[证书管理对话框错误码](errorcode-certmanagerdialog.md)

[Universal Keystore Kit（密钥管理服务）](universal-keystore-api.md)

[ArkTS API](universal-keystore-arkts.md)

[@ohos.security.huks (通用密钥库系统)](js-apis-huks.md)

[C API](universal-keystore-c.md)

[模块](universal-keystore-module.md)

[HuksKeyApi](capi-hukskeyapi.md)

[HuksParamSetApi](capi-huksparamsetapi.md)

[HuksTypeApi](capi-hukstypeapi.md)

[头文件](universal-keystore-headerfile.md)

[native_huks_api.h](capi-native-huks-api-h.md)

[native_huks_param.h](capi-native-huks-param-h.md)

[native_huks_type.h](capi-native-huks-type-h.md)

[结构体](universal-keystore-struct.md)

[OH_Huks_Result](capi-hukstypeapi-oh-huks-result.md)

[OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md)

[OH_Huks_Param](capi-hukstypeapi-oh-huks-param.md)

[OH_Huks_ParamSet](capi-hukstypeapi-oh-huks-paramset.md)

[OH_Huks_CertChain](capi-hukstypeapi-oh-huks-certchain.md)

[OH_Huks_KeyInfo](capi-hukstypeapi-oh-huks-keyinfo.md)

[OH_Huks_PubKeyInfo](capi-hukstypeapi-oh-huks-pubkeyinfo.md)

[OH_Huks_KeyMaterialRsa](capi-hukstypeapi-oh-huks-keymaterialrsa.md)

[OH_Huks_KeyMaterialEcc](capi-hukstypeapi-oh-huks-keymaterialecc.md)

[OH_Huks_KeyMaterialDsa](capi-hukstypeapi-oh-huks-keymaterialdsa.md)

[OH_Huks_KeyMaterialDh](capi-hukstypeapi-oh-huks-keymaterialdh.md)

[OH_Huks_KeyMaterial25519](capi-hukstypeapi-oh-huks-keymaterial25519.md)

[OH_Huks_KeyAliasSet](capi-hukstypeapi-oh-huks-keyaliasset.md)

[错误码](universal-keystore-arkts-errcode.md)

[HUKS错误码](errorcode-huks.md)

[User Authentication Kit（用户认证服务）](user-authentication-api.md)

[ArkTS API](user-authentication-arkts.md)

[@ohos.userIAM.userAuth (用户认证)](js-apis-useriam-userauth.md)

[ArkTS组件](user-authentication-comp.md)

[@ohos.userIAM.userAuthIcon (嵌入式用户身份认证控件)](ohos-useriam-userauthicon.md)

[错误码](user-authentication-arkts-errcode.md)

[用户认证错误码](errorcode-useriam.md)

[网络](system-network-api.md)

[Connectivity Kit（短距通信服务）](connectivity-api.md)

[ArkTS API](connectivity-arkts.md)

[@ohos.bluetooth.a2dp (蓝牙a2dp模块)](js-apis-bluetooth-a2dp.md)

[@ohos.bluetooth.access (蓝牙access模块)](js-apis-bluetooth-access.md)

[@ohos.bluetooth.baseProfile (蓝牙baseProfile模块)](js-apis-bluetooth-baseprofile.md)

[@ohos.bluetooth.ble (蓝牙ble模块)](js-apis-bluetooth-ble.md)

[@ohos.bluetooth.connection (蓝牙connection模块)](js-apis-bluetooth-connection.md)

[@ohos.bluetooth.constant (蓝牙constant模块)](js-apis-bluetooth-constant.md)

[@ohos.bluetooth.hfp (蓝牙hfp模块)](js-apis-bluetooth-hfp.md)

[@ohos.bluetooth.hid (蓝牙hid模块)](js-apis-bluetooth-hid.md)

[@ohos.bluetooth.pan (蓝牙pan模块)](js-apis-bluetooth-pan.md)

[@ohos.bluetooth.socket (蓝牙socket模块)](js-apis-bluetooth-socket.md)

[@ohos.bluetooth.pbap (蓝牙pbap模块)](js-apis-bluetooth-pbap.md)

[@ohos.bluetooth.map (蓝牙map模块)](js-apis-bluetooth-map.md)

[@ohos.connectedTag (有源标签)](js-apis-connectedtag.md)

[@ohos.nfc.cardEmulation (标准NFC-cardEmulation)](js-apis-cardemulation.md)

[@ohos.nfc.controller (标准NFC)](js-apis-nfccontroller.md)

[@ohos.nfc.tag (标准NFC-Tag)](js-apis-nfctag.md)

[@ohos.secureElement (安全单元的通道管理)](js-apis-secureelement.md)

[@ohos.wifiManager (WLAN)](js-apis-wifimanager.md)

[@ohos.wifiManagerExt (WLAN扩展接口)](js-apis-wifimanagerext.md)

[tag](connectivity-nfc-tag-arkts.md)

[nfctech (标准NFC-Tag Nfc 技术)](js-apis-nfctech.md)

[tagSession (标准NFC-Tag TagSession)](js-apis-tagsession.md)

[C API](connectivity-c.md)

[模块](connectivity-module.md)

[Bluetooth](capi-bluetooth.md)

[Wifi](capi-wifi.md)

[头文件](connectivity-headerfile.md)

[oh_bluetooth.h](capi-oh-bluetooth-h.md)

[oh_wifi.h](capi-oh-wifi-h.md)

[错误码](connectivity-arkts-errcode.md)

[蓝牙服务子系统错误码](errorcode-bluetoothmanager.md)

[WIFI错误码](errorcode-wifi.md)

[NFC错误码](errorcode-nfc.md)

[SE(secureElement)错误码](errorcode-se.md)

[已停止维护的接口](connectivity-arkts-dep.md)

[@ohos.bluetooth (蓝牙)](js-apis-bluetooth.md)

[@ohos.bluetoothManager (蓝牙)](js-apis-bluetoothmanager.md)

[@ohos.wifi (WLAN)](js-apis-wifi.md)

[@ohos.wifiext (WLAN扩展接口)](js-apis-wifiext.md)

[@system.bluetooth (蓝牙)](js-apis-system-bluetooth.md)

[Distributed Service Kit（分布式管理服务）](distributed-service-api.md)

[ArkTS API](distributed-service-arkts.md)

[@ohos.distributedDeviceManager (设备管理)](js-apis-distributeddevicemanager.md)

[@ohos.distributedsched.abilityConnectionManager (应用多端协同管理)](js-apis-distributed-abilityconnectionmanager.md)

[@ohos.application.DistributedExtensionAbility (协同Extension)](js-apis-distributedextensionability.md)

[@ohos.distributedsched.linkEnhance (增强连接)](js-apis-link-enhance.md)

[@ohos.distributedsched.proxyChannelManager (代理通道管理)](js-apis-proxychannelmanager.md)

[错误码](distributed-service-arkts-errcode.md)

[设备管理错误码](errorcode-device-manager.md)

[增强连接错误码](errorcode-link-enhance.md)

[代理通道管理错误码](errorcode-proxychannelmanager.md)

[C API](distributed-service-c.md)

[模块](distributed-service-module.md)

[DeviceManager](capi-devicemanager.md)

[头文件](distributed-service-headerfile.md)

[oh_device_manager.h](capi-oh-device-manager-h.md)

[oh_device_manager_err_code.h](capi-oh-device-manager-err-code-h.md)

[NearLink Kit（星闪服务）](nearlink-api.md)

[ArkTS API参考](nearlink-arkts.md)

[manager（星闪开关能力）](nearlink-manager.md)

[remoteDevice（对端设备的连接能力）](nearlink-remote-device.md)

[advertising（星闪广播能力）](nearlink-advertising.md)

[scan（星闪扫描能力）](nearlink-scan.md)

[ssap（星闪SSAP连接能力）](nearlink-ssap.md)

[dataTransfer（星闪数传能力）](nearlink-data-transfer-api.md)

[constant（星闪公共常量定义）](nearlink-constant.md)

[ArkTS API错误码](nearlink-error-code.md)

[Network Kit（网络服务）](network-api.md)

[ArkTS API](network-api-arkts.md)

[@ohos.net.connection (网络连接管理)](js-apis-net-connection.md)

[@ohos.net.ethernet (以太网连接管理)](js-apis-net-ethernet.md)

[@ohos.net.http (数据请求)](js-apis-http.md)

[@ohos.net.mdns (MDNS管理)](js-apis-net-mdns.md)

[@ohos.net.policy (网络策略管理)](js-apis-net-policy.md)

[@ohos.net.socket (Socket连接)](js-apis-socket.md)

[@ohos.net.statistics (流量管理)](js-apis-net-statistics.md)

[@ohos.net.sharing (网络共享管理)](js-apis-net-sharing.md)

[@ohos.net.vpnExtension (VPN 增强管理)](js-apis-net-vpnextension.md)

[@ohos.net.vpn (VPN 管理)](js-apis-net-vpn.md)

[@ohos.net.webSocket (WebSocket连接)](js-apis-websocket.md)

[@ohos.net.netFirewall (网络防火墙)](js-apis-net-netfirewall.md)

[@ohos.net.networkSecurity (网络安全校验)](js-apis-networksecurity.md)

[@ohos.net.eap (扩展认证)](js-apis-net-eap.md)

[@ohos.app.ability.VpnExtensionAbility (三方VPN能力)](js-apis-vpnextensionability.md)

[VpnExtensionContext](js-apis-inner-application-vpnextensioncontext.md)

[C API](network-c.md)

[模块](network-module.md)

[NetConnection](capi-netconnection.md)

[Netstack](capi-netstack.md)

[头文件](network-headerfile.md)

[net_connection.h](capi-net-connection-h.md)

[net_connection_type.h](capi-net-connection-type-h.md)

[net_ssl_c.h](capi-net-ssl-c-h.md)

[net_ssl_c_type.h](capi-net-ssl-c-type-h.md)

[net_websocket.h](capi-net-websocket-h.md)

[net_websocket_type.h](capi-net-websocket-type-h.md)

[net_http.h](capi-net-http-h.md)

[net_http_type.h](capi-net-http-type-h.md)

[结构体](network-struct.md)

[NetConn_NetHandle](capi-netconnection-netconn-nethandle.md)

[NetConn_NetCapabilities](capi-netconnection-netconn-netcapabilities.md)

[NetConn_NetAddr](capi-netconnection-netconn-netaddr.md)

[NetConn_Route](capi-netconnection-netconn-route.md)

[NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md)

[NetConn_ConnectionProperties](capi-netconnection-netconn-connectionproperties.md)

[NetConn_NetHandleList](capi-netconnection-netconn-nethandlelist.md)

[NetConn_NetSpecifier](capi-netconnection-netconn-netspecifier.md)

[NetConn_NetConnCallback](capi-netconnection-netconn-netconncallback.md)

[NetConn_ProbeResultInfo](capi-netconnection-netconn-proberesultinfo.md)

[NetConn_TraceRouteInfo](capi-netconnection-netconn-tracerouteinfo.md)

[NetConn_TraceRouteOption](capi-netconnection-netconn-tracerouteoption.md)

[NetStack_CertBlob](capi-netstack-netstack-certblob.md)

[NetStack_CertificatePinning](capi-netstack-netstack-certificatepinning.md)

[NetStack_Certificates](capi-netstack-netstack-certificates.md)

[WebSocket](capi-netstack-websocket.md)

[WebSocket_CloseResult](capi-netstack-websocket-closeresult.md)

[WebSocket_CloseOption](capi-netstack-websocket-closeoption.md)

[WebSocket_ErrorResult](capi-netstack-websocket-errorresult.md)

[WebSocket_OpenResult](capi-netstack-websocket-openresult.md)

[WebSocket_Header](capi-netstack-websocket-header.md)

[WebSocket_RequestOptions](capi-netstack-websocket-requestoptions.md)

[Http_Buffer](capi-netstack-http-buffer.md)

[Http_HeaderValue](capi-netstack-http-headervalue.md)

[Http_HeaderEntry](capi-netstack-http-headerentry.md)

[Http_ClientCert](capi-netstack-http-clientcert.md)

[Http_CustomProxy](capi-netstack-http-customproxy.md)

[Http_Proxy](capi-netstack-http-proxy.md)

[Http_PerformanceTiming](capi-netstack-http-performancetiming.md)

[Http_RequestOptions](capi-netstack-http-requestoptions.md)

[Http_Response](capi-netstack-http-response.md)

[Http_Request](capi-netstack-http-request.md)

[Http_EventsHandler](capi-netstack-http-eventshandler.md)

[Http_Headers](capi-netstack-http-headers.md)

[已停止维护的接口](network-arkts-dep.md)

[@system.network (网络状态)](js-apis-system-network.md)

[@system.fetch (数据请求)（已废弃）](js-apis-system-fetch.md)

[错误码](network-arkts-errcode.md)

[HTTP错误码](errorcode-net-http.md)

[SOCKET 错误码](errorcode-net-socket.md)

[webSocket错误码](errorcode-net-websocket.md)

[网络连接管理错误码](errorcode-net-connection.md)

[以太网连接错误码](errorcode-net-ethernet.md)

[扩展认证错误码](errorcode-net-eap.md)

[网络共享错误码](errorcode-net-sharing.md)

[策略管理错误码](errorcode-net-policy.md)

[MDNS错误码](errorcode-net-mdns.md)

[流量管理错误码](errorcode-net-statistics.md)

[VPN错误码](errorcode-net-vpn.md)

[网络安全校验错误码](errorcode-net-networksecurity.md)

[内核错误码](errorcode-kernel.md)

[Network Boost Kit（网络加速服务）](network-boost-api.md)

[ArkTS API](networkboost-arkts.md)

[netQuality（网络质量）](networkboost-netquality.md)

[netHandover（连接迁移）](networkboost-nethandover.md)

[netBoost（网络加速）](networkboost-netboost.md)

[ArkTS API错误码](networkboost-arkts-errorcode.md)

[C API](networkboost-c.md)

[模块](network-boost-c-module.md)

[NetworkBoost](network-boost-c-overview.md)

[头文件和结构体](network-boost-c-total.md)

[头文件](network-boost-c-files.md)

[network_boost_handover.h](network-boost-c-files-handover.md)

[network_boost_quality.h](network-boost-c-files-quality.md)

[结构体](network-boost-c-struct.md)

[HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md)

[NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md)

[NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md)

[NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md)

[NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md)

[NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md)

[NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md)

[NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md)

[NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md)

[Remote Communication Kit（远场通信服务）](remote-communication-api.md)

[ArkTS API](remote-communication-arkts.md)

[rcp](remote-communication-rcp.md)

[urpc](remote-communication-urpcapi.md)

[ArkTS API错误码](remote-communication-error-code.md)

[C API](remote-communication-c.md)

[模块](remote-communication-module.md)

[RemoteCommunication](remote-communication-overview.md)

[头文件和结构体](remote-communication-overview-c.md)

[头文件](remote-communication-headerfile.md)

[rcp.h](rcp_8h.md)

[结构体](remote-communication-struct.md)

[Rcp_Buffer](_rcp___buffer.md)

[Rcp_CertificateAuthority](_rcp___certificate_authority.md)

[Rcp_ClientCertificate](_rcp___client_certificate.md)

[Rcp_Configuration](_rcp___configuration.md)

[Rcp_ConnectionConfiguration](_rcp___connection_configuration.md)

[Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md)

[Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md)

[Rcp_Credential](_rcp___credential.md)

[Rcp_DebugInfo](_rcp___debug_info.md)

[Rcp_DnsConfiguration](_rcp___dns_configuration.md)

[Rcp_DnsOverHttps](_rcp___dns_over_https.md)

[Rcp_DnsRule](_rcp___dns_rule.md)

[Rcp_DnsServers](_rcp___dns_servers.md)

[Rcp_EventsHandler](_rcp___events_handler.md)

[Rcp_Exclusions](_rcp___exclusions.md)

[Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)

[Rcp_FormFieldValue](_rcp___form_field_value.md)

[Rcp_HeaderEntry](_rcp___header_entry.md)

[Rcp_HeaderValue](_rcp___header_value.md)

[Rcp_InfoToCollect](_rcp___info_to_collect.md)

[Rcp_Interceptor](_rcp___interceptor.md)

[Rcp_InterceptorArray](_rcp___interceptor_array.md)

[Rcp_IpAddress](_rcp___ip_address.md)

[Rcp_IpAndPort](_rcp___ip_and_port.md)

[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)

[Rcp_OnDataReceiveCallback](_rcp___on_data_receive_callback.md)

[Rcp_OnHeaderReceiveCallback](_rcp___on_header_receive_callback.md)

[Rcp_OnProgressCallback](_rcp___on_progress_callback.md)

[Rcp_OnVoidCallback](_rcp___on_void_callback.md)

[Rcp_ProxyConfiguration](_rcp___proxy_configuration.md)

[Rcp_Request](_rcp___request.md)

[Rcp_RequestContent](_rcp___request_content.md)

[Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md)

[Rcp_Response](_rcp___response.md)

[Rcp_ResponseCallbackObject](_rcp___response_callback_object.md)

[Rcp_ResponseCookies](_rcp___response_cookies.md)

[Rcp_SecurityConfiguration](_rcp___security_configuration.md)

[Rcp_ServerAuthentication](_rcp___server_authentication.md)

[Rcp_SessionConfiguration](_rcp___session_configuration.md)

[Rcp_SessionListener](_rcp___session_listener.md)

[Rcp_StaticDnsRule](_rcp___static_dns_rule.md)

[Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md)

[Rcp_SyncInterceptor](_rcp___sync_interceptor.md)

[Rcp_SyncInterceptorArray](_rcp___sync_interceptor_array.md)

[Rcp_TimeInfo](_rcp___time_info.md)

[Rcp_Timeout](_rcp___timeout.md)

[Rcp_TracingConfiguration](_rcp___tracing_configuration.md)

[Rcp_TransferConfiguration](_rcp___transfer_configuration.md)

[Rcp_TransferRange](_rcp___transfer_range.md)

[Rcp_Urls](_rcp___urls.md)

[Rcp_WebProxy](_rcp___web_proxy.md)

[Rcp_OnBinaryReceiveCallback](_rcp___on_binary_receive_callback.md)

[Service Collaboration Kit（协同服务）](service-collaboration-api.md)

[ArkTS 组件](servicecollaboration-arkts.md)

[CollaborationCamera (跨设备互通组件)](servicecollaboration-collaborationcamera.md)

[CollaborationService (跨设备互通组件)](servicecollaboration-collaborationservice.md)

[CollaborationDevicePicker (流转控件)](servicecollaboration-collaborationdevicepicker.md)

[devicePicker (设备选择控制器)](servicecollaboration-devicepicker.md)

[ArkTS 错误码](servicecollaboration-error-code.md)

[C API](servicecollaboration-capi.md)

[模块](servicecollaboration-capi-model.md)

[ServiceCollaboration](servicecollaboration-capi-module.md)

[头文件和结构体](servicecollaboration-capi-total.md)

[头文件](servicecollaboration-capi-header.md)

[service_collaboration_api.h](servicecollaboration-capi-h.md)

[结构体](servicecollaboration-capi-struct.md)

[ServiceCollaboration_CollaborationDeviceInfo](servicecollaboration-collaborationdeviceinfo.md)

[ServiceCollaboration_CollaborationDeviceInfoSets](servicecollaboration-collaborationdeviceinfosets.md)

[ServiceCollaboration_SelectInfo](servicecollaboration-selectinfo.md)

[ServiceCollaborationCallback](servicecollaborationcallback.md)

[Telephony Kit（蜂窝通信服务）](telephony-api.md)

[ArkTS API](telephony-arkts.md)

[@ohos.telephony.call (拨打电话)](js-apis-call.md)

[@ohos.telephony.data (蜂窝数据)](js-apis-telephony-data.md)

[@ohos.telephony.esim (eSIM卡管理)](js-apis-esim.md)

[@ohos.telephony.observer (observer)](js-apis-observer.md)

[@ohos.telephony.radio (网络搜索)](js-apis-radio.md)

[@ohos.telephony.sim (SIM卡管理)](js-apis-sim.md)

[@ohos.telephony.sms (短信服务)](js-apis-sms.md)

[C API](telephony-c.md)

[模块](telephony-module.md)

[Telephony](capi-telephony.md)

[头文件](telephony-headerfile.md)

[telephony_data.h](capi-telephony-data-h.md)

[telephony_radio.h](capi-telephony-radio-h.md)

[telephony_radio_type.h](capi-telephony-radio-type-h.md)

[结构体](telephony-struct.md)

[Telephony_NetworkState](capi-telephony-telephony-networkstate.md)

[错误码](telephony-arkts-errcode.md)

[电话子系统错误码](errorcode-telephony.md)

[基础功能](system-basicfun-api.md)

[Basic Services Kit（基础服务）](basic-services-api.md)

[ArkTS API](basic-services-arkts.md)

[账号管理](account-management-arkts.md)

[@ohos.account.appAccount (应用账号管理)](js-apis-appaccount.md)

[@ohos.account.distributedAccount (分布式账号管理)](js-apis-distributed-account.md)

[@ohos.account.osAccount (系统账号管理)](js-apis-osaccount.md)

[设备管理](device-management-arkts.md)

[@ohos.batteryInfo (电量信息)](js-apis-battery-info.md)

[@ohos.deviceInfo (设备信息)](js-apis-device-info.md)

[@ohos.power (系统电源管理)](js-apis-power.md)

[@ohos.runningLock (RunningLock锁)](js-apis-runninglock.md)

[@ohos.thermal (热管理)](js-apis-thermal.md)

[@ohos.usbManager (USB管理)](js-apis-usbmanager.md)

[@ohos.usbManager.serial (串口管理)](js-apis-serialmanager.md)

[数据文件处理](data-file-processing-arkts.md)

[@ohos.app.ability.PrintExtensionAbility (打印扩展能力)](js-apis-app-ability-printextensionability.md)

[@ohos.pasteboard (剪贴板)](js-apis-pasteboard.md)

[@ohos.print (打印)](js-apis-print.md)

[@ohos.scan (扫描)](js-apis-scan.md)

[@ohos.request (上传下载)](js-apis-request.md)

[@ohos.request.cacheDownload (缓存下载)](js-apis-request-cachedownload.md)

[@ohos.zlib (Zip模块)](js-apis-zlib.md)

[进程线程通信](process-thread-communi-arkts.md)

[系统定义的公共事件](commoneventmanager-definitions.md)

[@ohos.commonEventManager (公共事件模块)](js-apis-commoneventmanager.md)

[@ohos.events.emitter (Emitter)](js-apis-emitter.md)

[commonEvent](commonevent.md)

[CommonEventData](js-apis-inner-commonevent-commoneventdata.md)

[CommonEventPublishData](js-apis-inner-commonevent-commoneventpublishdata.md)

[commonEventSubscriber](js-apis-inner-commonevent-commoneventsubscriber.md)

[CommonEventSubscribeInfo](js-apis-inner-commonevent-commoneventsubscribeinfo.md)

[其他](basic-services-others.md)

[@ohos.base (公共回调信息)](js-apis-base.md)

[@ohos.customization.customConfig (定制配置)](js-apis-customization-customconfig.md)

[@ohos.settings (设置数据项名称)](js-apis-settings.md)

[@ohos.wallpaper (壁纸)](js-apis-wallpaper.md)

[@ohos.resourceschedule.systemload (性能功耗热融合档位)](js-apis-resourceschedule-systemload.md)

[@ohos.systemDateTime (系统时间、时区)](js-apis-date-time.md)

[已停止维护的接口](basic-services-arkts-dep.md)

[系统公共事件定义(待停用)](commonevent-definitions.md)

[@ohos.commonEvent (公共事件模块)](js-apis-commonevent.md)

[@ohos.usb (USB管理)(已停止维护)](js-apis-usb-deprecated.md)

[@system.brightness (屏幕亮度)](js-apis-system-brightness.md)

[@system.battery (电量信息)](js-apis-system-battery.md)

[@system.device (设备信息)](js-apis-system-device.md)

[@system.request (上传下载)](js-apis-system-request.md)

[@ohos.screenLock (锁屏管理)](js-apis-screen-lock.md)

[@ohos.systemTime (系统时间、时区)](js-apis-system-time.md)

[C API](basic-services-c.md)

[模块](basic-services-module.md)

[OH_CommonEvent](capi-oh-commonevent.md)

[DeviceInfo](capi-deviceinfo.md)

[OsAccount](capi-osaccount.md)

[OH_BatteryInfo](capi-oh-batteryinfo.md)

[OH_Print](_o_h___print.md)

[Pasteboard](capi-pasteboard.md)

[TimeService](capi-timeservice.md)

[头文件](basic-services-headerfile.md)

[deviceinfo.h](capi-deviceinfo-h.md)

[ohbattery_info.h](capi-ohbattery-info-h.md)

[oh_commonevent.h](capi-oh-commonevent-h.md)

[oh_commonevent_support.h](capi-oh-commonevent-support-h.md)

[oh_pasteboard.h](capi-oh-pasteboard-h.md)

[oh_pasteboard_err_code.h](capi-oh-pasteboard-err-code-h.md)

[os_account.h](capi-os-account-h.md)

[os_account_common.h](capi-os-account-common-h.md)

[ohprint.h](ohprint_8h.md)

[ohscan.h](c-apis-scan.md)

[time_service.h](capi-time-service-h.md)

[结构体](basic-services-struct.md)

[Print_Margin](_print___margin.md)

[Print_PageSize](_print___page_size.md)

[Print_PrintAttributes](_print___print_attributes.md)

[Print_PrintDocCallback](_print___print_doc_callback.md)

[Print_Range](_print___range.md)

[CommonEvent_SubscribeInfo](capi-oh-commonevent-commonevent-subscribeinfo.md)

[CommonEvent_PublishInfo](capi-oh-commonevent-commonevent-publishinfo.md)

[CommonEvent_RcvData](capi-oh-commonevent-commonevent-rcvdata.md)

[Pasteboard_ProgressInfo](capi-pasteboard-progressinfo.md)

[Pasteboard_GetDataParams](capi-pasteboard-getdataparams.md)

[OH_PasteboardObserver](capi-pasteboard-oh-pasteboardobserver.md)

[OH_Pasteboard](capi-pasteboard-oh-pasteboard.md)

[错误码](basic-services-arkts-errcode.md)

[USB服务错误码](errorcode-usb.md)

[RunningLock锁错误码](errorcode-runninglock.md)

[zlib子系统错误码](errorcode-zlib.md)

[剪贴板错误码](errorcode-pasteboard.md)

[热管理错误码](errorcode-thermal.md)

[上传下载错误码](errorcode-request.md)

[时间时区服务错误码](errorcode-time.md)

[事件错误码](errorcode-commoneventservice.md)

[系统参数错误码](errorcode-system-parameterv9.md)

[系统电源管理错误码](errorcode-power.md)

[账号管理错误码](errorcode-account.md)

[升级错误码](errorcode-update.md)

[打印服务错误码](errorcode-print.md)

[设置数据项错误码](errorcode-settings.md)

[Desktop Extension Kit（桌面拓展服务）](status-bar-extension-api.md)

[ArkTS API](statusbar-extension-arkts.md)

[statusBarManager（状态栏管理服务）](statusbar-extension-manager.md)

[StatusBarViewExtensionAbility（状态栏扩展Ability）](statusbar-extension-ability.md)

[quickBarManager（快捷栏管理服务）](desktop-quickbar-extension-manager.md)

[ArkTS API错误码](statusbar-extension-error-code.md)

[Function Flow Runtime Kit（任务并发调度服务）](function-flow-runtime-api.md)

[C API](function-flow-runtime-c.md)

[模块](function-flow-runtime-module.md)

[FFRT](capi-ffrt.md)

[头文件](function-flow-runtime-headerfile.md)

[condition_variable.h](capi-condition-variable-h.md)

[loop.h](capi-loop-h.md)

[mutex.h](capi-mutex-h.md)

[queue.h](capi-queue-h.md)

[shared_mutex.h](capi-shared-mutex-h.md)

[sleep.h](capi-sleep-h.md)

[task.h](capi-task-h.md)

[timer.h](capi-timer-h.md)

[fiber.h](capi-fiber-h.md)

[type_def.h](capi-type-def-h.md)

[结构体](function-flow-runtime-struct.md)

[ffrt_function_header_t](capi-ffrt-ffrt-function-header-t.md)

[ffrt_dependence_t](capi-ffrt-ffrt-dependence-t.md)

[ffrt_deps_t](capi-ffrt-ffrt-deps-t.md)

[ffrt_task_attr_t](capi-ffrt-ffrt-task-attr-t.md)

[ffrt_queue_attr_t](capi-ffrt-ffrt-queue-attr-t.md)

[ffrt_condattr_t](capi-ffrt-ffrt-condattr-t.md)

[ffrt_mutexattr_t](capi-ffrt-ffrt-mutexattr-t.md)

[ffrt_rwlockattr_t](capi-ffrt-ffrt-rwlockattr-t.md)

[ffrt_mutex_t](capi-ffrt-ffrt-mutex-t.md)

[ffrt_rwlock_t](capi-ffrt-ffrt-rwlock-t.md)

[ffrt_cond_t](capi-ffrt-ffrt-cond-t.md)

[ffrt_loop_t](capi-ffrt-ffrt-loop-t.md)

[ffrt_queue_t](capi-ffrt-ffrt-queue-t.md)

[ffrt_task_handle_t](capi-ffrt-ffrt-task-handle-t.md)

[ffrt_fiber_t](capi-ffrt-ffrt-fiber-t.md)

[Input Kit（多模输入服务）](input-api.md)

[ArkTS API](input-arkts.md)

[@ohos.multimodalInput.inputDevice (输入设备)](js-apis-inputdevice.md)

[@ohos.multimodalInput.inputEvent (输入事件)](js-apis-inputevent.md)

[@ohos.multimodalInput.intentionCode (意图事件)](js-apis-intentioncode.md)

[@ohos.multimodalInput.keyCode (键值)](js-apis-keycode.md)

[@ohos.multimodalInput.keyEvent (按键输入事件)](js-apis-keyevent.md)

[@ohos.multimodalInput.mouseEvent (鼠标输入事件)](js-apis-mouseevent.md)

[@ohos.multimodalInput.gestureEvent (手势事件)](js-apis-multimodalinput-gestureevent.md)

[@ohos.multimodalInput.pointer (鼠标光标)](js-apis-pointer.md)

[@ohos.multimodalInput.touchEvent (触屏输入事件)](js-apis-touchevent.md)

[@ohos.multimodalInput.infraredEmitter (红外管理)](js-apis-infraredemitter.md)

[@ohos.multimodalInput.inputConsumer (全局快捷键)](js-apis-inputconsumer.md)

[C API](input-c.md)

[模块](input-module.md)

[input](capi-input.md)

[头文件](input-headerfile.md)

[oh_axis_type.h](capi-oh-axis-type-h.md)

[oh_input_manager.h](capi-oh-input-manager-h.md)

[oh_key_code.h](capi-oh-key-code-h.md)

[结构体](input-struct.md)

[Input_InterceptorEventCallback](capi-input-input-interceptoreventcallback.md)

[Input_DeviceListener](capi-input-input-devicelistener.md)

[Input_KeyState](capi-input-input-keystate.md)

[Input_KeyEvent](capi-input-input-keyevent.md)

[Input_MouseEvent](capi-input-input-mouseevent.md)

[Input_TouchEvent](capi-input-input-touchevent.md)

[Input_AxisEvent](capi-input-input-axisevent.md)

[Input_Hotkey](capi-input-input-hotkey.md)

[Input_DeviceInfo](capi-input-input-deviceinfo.md)

[Input_InterceptorOptions](capi-input-input-interceptoroptions.md)

[错误码](input-arkts-errcode.md)

[全局快捷键管理错误码](errorcode-inputconsumer.md)

[输入设备错误码](errorcode-inputdevice.md)

[鼠标光标错误码](errorcode-pointer.md)

[MDM Kit（企业设备管理服务）](mdm-api.md)

[ArkTS API](mdm-arkts.md)

[@ohos.enterprise.accountManager（账户管理）](js-apis-enterprise-accountmanager.md)

[@ohos.enterprise.adminManager (admin权限管理)](js-apis-enterprise-adminmanager.md)

[@ohos.enterprise.applicationManager（应用管理）](js-apis-enterprise-applicationmanager.md)

[@ohos.enterprise.bluetoothManager（蓝牙管理）](js-apis-enterprise-bluetoothmanager.md)

[@ohos.enterprise.browser（浏览器管理）](js-apis-enterprise-browser.md)

[@ohos.enterprise.bundleManager（包管理）](js-apis-enterprise-bundlemanager.md)

[@ohos.enterprise.deviceControl（设备控制管理）](js-apis-enterprise-devicecontrol.md)

[@ohos.enterprise.deviceInfo（设备信息管理）](js-apis-enterprise-deviceinfo.md)

[@ohos.enterprise.deviceSettings （设备设置管理）](js-apis-enterprise-devicesettings.md)

[@ohos.enterprise.locationManager（位置服务管理）](js-apis-enterprise-locationmanager.md)

[@ohos.enterprise.networkManager（网络管理）](js-apis-enterprise-networkmanager.md)

[@ohos.enterprise.restrictions （限制类策略）](js-apis-enterprise-restrictions.md)

[@ohos.enterprise.securityManager（安全管理）](js-apis-enterprise-securitymanager.md)

[@ohos.enterprise.systemManager （系统管理）](js-apis-enterprise-systemmanager.md)

[@ohos.enterprise.usbManager（USB管理）](js-apis-enterprise-usbmanager.md)

[@ohos.enterprise.wifiManager（Wi-Fi管理）](js-apis-enterprise-wifimanager.md)

[@ohos.enterprise.EnterpriseAdminExtensionAbility（企业设备管理扩展能力）](js-apis-enterpriseadminextensionability.md)

[@ohos.enterprise.telephonyManager（通话管理）](js-apis-enterprise-telephonymanager.md)

[错误码](mdm-arkts-errcode.md)

[企业设备管理错误码](errorcode-enterprisedevicemanager.md)

[硬件](system-hardware-api.md)

[Car Kit（车服务）](car-api.md)

[ArkTS API](car-api-references.md)

[navigationInfoMgr（导航信息管理）](car-navigationinfomgr.md)

[smartMobilityCommon（智慧出行场景）](car-smartmobilitycommon.md)

[附录](car-appendix.md)

[naviTurnMode](car-appendix-naviturnmode.md)

[trafficLane](car-appendix-trafficlane.md)

[Driver Development Kit（驱动开发服务）](driver-development-api.md)

[ArkTS API](driver-development-arkts.md)

[@ohos.app.ability.DriverExtensionAbility (驱动程序扩展能力)](js-apis-app-ability-driverextensionability.md)

[@ohos.driver.deviceManager (外设管理)](js-apis-driver-devicemanager.md)

[application](driver-development-arkts-application.md)

[DriverExtensionContext](js-apis-inner-application-driverextensioncontext.md)

[C API](driver-development-c.md)

[模块](driver-development-module.md)

[BaseDdk](capi-baseddk.md)

[HidDdk](capi-hidddk.md)

[SCSIPeripheralDDK](capi-scsiperipheralddk.md)

[UsbDDK](capi-usbddk.md)

[USBSerialDdk](capi-serialddk.md)

[头文件](driver-development-headerfile.md)

[ddk_api.h](capi-ddk-api-h.md)

[ddk_types.h](capi-ddk-types-h.md)

[hid_ddk_api.h](capi-hid-ddk-api-h.md)

[hid_ddk_types.h](capi-hid-ddk-types-h.md)

[scsi_peripheral_api.h](capi-scsi-peripheral-api-h.md)

[scsi_peripheral_types.h](capi-scsi-peripheral-types-h.md)

[usb_ddk_api.h](capi-usb-ddk-api-h.md)

[usb_ddk_types.h](capi-usb-ddk-types-h.md)

[usb_serial_api.h](capi-usb-serial-api-h.md)

[usb_serial_types.h](capi-usb-serial-types-h.md)

[结构体](driver-development-struct.md)

[DDK_Ashmem](capi-baseddk-ddk-ashmem.md)

[Hid_EmitItem](capi-hidddk-hid-emititem.md)

[Hid_Device](capi-hidddk-hid-device.md)

[Hid_EventTypeArray](capi-hidddk-hid-eventtypearray.md)

[Hid_KeyCodeArray](capi-hidddk-hid-keycodearray.md)

[Hid_AbsAxesArray](capi-hidddk-hid-absaxesarray.md)

[Hid_RelAxesArray](capi-hidddk-hid-relaxesarray.md)

[Hid_MscEventArray](capi-hidddk-hid-msceventarray.md)

[Hid_EventProperties](capi-hidddk-hid-eventproperties.md)

[Hid_RawDevInfo](capi-hidddk-hid-rawdevinfo.md)

[Hid_DeviceHandle](capi-hidddk-hid-devicehandle.md)

[ScsiPeripheral_DeviceMemMap](capi-scsiperipheralddk-scsiperipheral-devicememmap.md)

[ScsiPeripheral_IORequest](capi-scsiperipheralddk-scsiperipheral-iorequest.md)

[ScsiPeripheral_Request](capi-scsiperipheralddk-scsiperipheral-request.md)

[ScsiPeripheral_Response](capi-scsiperipheralddk-scsiperipheral-response.md)

[ScsiPeripheral_TestUnitReadyRequest](iperipheralddk-scsiperipheral-testunitreadyrequest.md)

[ScsiPeripheral_InquiryRequest](pi-scsiperipheralddk-scsiperipheral-inquiryrequest.md)

[ScsiPeripheral_InquiryInfo](capi-scsiperipheralddk-scsiperipheral-inquiryinfo.md)

[ScsiPeripheral_ReadCapacityRequest](siperipheralddk-scsiperipheral-readcapacityrequest.md)

[ScsiPeripheral_CapacityInfo](capi-scsiperipheralddk-scsiperipheral-capacityinfo.md)

[ScsiPeripheral_RequestSenseRequest](siperipheralddk-scsiperipheral-requestsenserequest.md)

[ScsiPeripheral_BasicSenseInfo](pi-scsiperipheralddk-scsiperipheral-basicsenseinfo.md)

[ScsiPeripheral_VerifyRequest](api-scsiperipheralddk-scsiperipheral-verifyrequest.md)

[ScsiPeripheral_Device](capi-scsiperipheralddk-scsiperipheral-device.md)

[UsbControlRequestSetup](capi-usbddk-usbcontrolrequestsetup.md)

[UsbDeviceDescriptor](capi-usbddk-usbdevicedescriptor.md)

[UsbConfigDescriptor](capi-usbddk-usbconfigdescriptor.md)

[UsbInterfaceDescriptor](capi-usbddk-usbinterfacedescriptor.md)

[UsbEndpointDescriptor](capi-usbddk-usbendpointdescriptor.md)

[UsbDdkEndpointDescriptor](capi-usbddk-usbddkendpointdescriptor.md)

[UsbDdkInterfaceDescriptor](capi-usbddk-usbddkinterfacedescriptor.md)

[UsbDdkInterface](capi-usbddk-usbddkinterface.md)

[UsbDdkConfigDescriptor](capi-usbddk-usbddkconfigdescriptor.md)

[UsbRequestPipe](capi-usbddk-usbrequestpipe.md)

[UsbDeviceMemMap](capi-usbddk-usbdevicememmap.md)

[Usb_DeviceArray](capi-usbddk-usb-devicearray.md)

[UsbSerial_Params](capi-serialddk-usbserial-params.md)

[UsbSerial_DeviceHandle](capi-serialddk-usbserial-devicehandle.md)

[错误码](driver-development-errcode.md)

[驱动错误码](errorcode-devicemanager.md)

[Multimodal Awareness Kit（多模态融合感知服务）](multimodal-awareness-api.md)

[ArkTS API](multimodal-awareness-arkts.md)

[@ohos.stationary (设备状态感知框架)](js-apis-stationary.md)

[@ohos.multimodalAwareness.motion (动作感知)](js-apis-awareness-motion.md)

[@ohos.multimodalAwareness.metadataBinding (记忆链接)](js-apis-awareness-metadatabinding.md)

[@ohos.multimodalAwareness.deviceStatus（设备状态感知）](js-apis-awareness-devicestatus.md)

[@ohos.multimodalAwareness.userStatus (用户状态感知)](js-apis-awareness-userstatus.md)

[错误码](ultimodal-awareness-arkts-errcode.md)

[动作感知错误码](errorcode-motion.md)

[记忆链接错误码](errorcode-metadatabinding.md)

[设备状态感知错误码](errorcode-devicestatus.md)

[用户状态感知错误码](errorcode-userstatus.md)

[Pen Kit（手写笔服务）](pen-api.md)

[ArkTS API](pen-arkts.md)

[HandwriteController (手写套件功能)](pen-handwritecontroller.md)

[PointPredictor（报点预测功能）](pen-pointpredictor.md)

[InstantShapeGenerator（一笔成形功能）](pen-instantsshapegenerator.md)

[imageFeaturePicker (全局取色功能)](pen-imagefeaturepicker.md)

[stylusInteraction (手写笔交互功能)](pen-stylusinteraction.md)

[ArkTS组件](pen-arkts-component.md)

[HandwriteComponent（手写套件组件）](pen-handwritecomponent.md)

[C API](pen-c-api.md)

[模块](pen-module.md)

[GlobalColorPicker](pen-imagefeaturepicker-c.md)

[HandWrite](pen-handwrite-c.md)

[头文件和结构体](pen-headerfile-and-struct.md)

[头文件](pen-headerfile.md)

[native_gcp_api.h](pen-headerfile-declare.md)

[native_handwrite_api.h](pen-handwrite-headerfile-declare.md)

[结构体](pen-struct.md)

[HMS_GCP_Color](pen-imagefeaturepicker-struct-color.md)

[HMS_GCP_PickedColorInfo](pen-imagefeaturepicker-struct-colorinfo.md)

[HandWrite_HistoricalPoint](pen-handwrite-struct-historicalpoint.md)

[ArkTS API 错误码](pen-error-code.md)

[Sensor Service Kit（传感器服务）](sensor-service-api.md)

[ArkTS API](sensor-service-arkts.md)

[@ohos.sensor (传感器)](js-apis-sensor.md)

[@ohos.vibrator (振动)](js-apis-vibrator.md)

[@system.sensor (传感器)](js-apis-system-sensor.md)

[@system.vibrator (振动)](js-apis-system-vibrate.md)

[C API](sensor-service-c.md)

[模块](sensor-service-module.md)

[Sensor](_sensor.md)

[Vibrator](_vibrator.md)

[头文件](sensor-service-headerfile.md)

[oh_sensor.h](oh_sensor_8h.md)

[oh_sensor_type.h](oh_sensor_type_8h.md)

[vibrator.h](vibrator_8h.md)

[vibrator_type.h](vibrator_type_8h.md)

[结构体](sensor-service-struct.md)

[Vibrator_Attribute](_vibrator_attribute.md)

[Vibrator_FileDescription](_vibrator_file_description.md)

[错误码](sensor-service-arkts-errcode.md)

[传感器错误码](errorcode-sensor.md)

[振动错误码](errorcode-vibrator.md)

[Mechanic Kit（机械体设备控制服务）](mechanic-api.md)

[ArkTS API](mechanic-arkts.md)

[@ohos.distributedHardware.mechanicManager (机械体控制模块)](js-apis-mechanicmanager.md)

[错误码](mechanic-service-arkts-errcode.md)

[机械体控制模块错误码](errorcode-mechanic.md)

[Wear Engine Kit（穿戴服务）](wear-engine-api.md)

[ArkTS API](wearengine_arkts_api.md)

[wearEngine(穿戴设备能力开放)](wearengine_api.md)

[ArkTS API错误码](wearengine_api_error_code.md)

[调测调优](system-debug-optimize-api.md)

[Performance Analysis Kit（性能分析服务）](performance-analysis-api.md)

[ArkTS API](performance-analysis-arkts.md)

[@ohos.hichecker (检测模式)](js-apis-hichecker.md)

[@ohos.hidebug (Debug调试)](js-apis-hidebug.md)

[@ohos.hilog (HiLog日志打印)](js-apis-hilog.md)

[@ohos.hiTraceChain (分布式跟踪)](js-apis-hitracechain.md)

[@ohos.hiTraceMeter (性能打点)](js-apis-hitracemeter.md)

[@ohos.hiviewdfx.hiAppEvent (应用事件打点)](js-apis-hiviewdfx-hiappevent.md)

[@ohos.hiviewdfx.jsLeakWatcher (js泄露检测)](js-apis-jsleakwatcher.md)

[已停止维护的接口](performance-analysis-arkts-dep.md)

[@ohos.bytrace (性能打点)](js-apis-bytrace.md)

[@ohos.hiAppEvent (应用打点)](js-apis-hiappevent.md)

[@ohos.faultLogger (故障日志获取)](js-apis-faultlogger.md)

[C API](performance-analysis-c.md)

[模块](performance-analysis-module.md)

[HiAppEvent](capi-hiappevent.md)

[HiCollie](capi-hicollie.md)

[HiDebug](capi-hidebug.md)

[HiLog](capi-hilog.md)

[Hitrace](capi-hitrace.md)

[头文件](performance-analysis-headerfile.md)

[hiappevent.h](capi-hiappevent-h.md)

[hiappevent_cfg.h](capi-hiappevent-cfg-h.md)

[hiappevent_event.h](capi-hiappevent-event-h.md)

[hiappevent_param.h](capi-hiappevent-param-h.md)

[hicollie.h](capi-hicollie-h.md)

[hidebug.h](capi-hidebug-h.md)

[hidebug_type.h](capi-hidebug-type-h.md)

[log.h](capi-log-h.md)

[trace.h](capi-trace-h.md)

[结构体](performance-analysis-struct.md)

[HiAppEvent_AppEventInfo](capi-hiappevent-hiappevent-appeventinfo.md)

[HiAppEvent_AppEventGroup](capi-hiappevent-hiappevent-appeventgroup.md)

[ParamListNode\*](capi-hiappevent-paramlistnode8h.md)

[HiAppEvent_Watcher](capi-hiappevent-hiappevent-watcher.md)

[HiAppEvent_Processor](capi-hiappevent-hiappevent-processor.md)

[HiAppEvent_Config](capi-hiappevent-hiappevent-config.md)

[HiCollie_DetectionParam](capi-hicollie-hicollie-detectionparam.md)

[HiCollie_SetTimerParam](capi-hicollie-hicollie-settimerparam.md)

[HiDebug_ThreadCpuUsage](capi-hidebug-hidebug-threadcpuusage.md)

[HiDebug_SystemMemInfo](capi-hidebug-hidebug-systemmeminfo.md)

[HiDebug_NativeMemInfo](capi-hidebug-hidebug-nativememinfo.md)

[HiDebug_MemoryLimit](capi-hidebug-hidebug-memorylimit.md)

[HiDebug_JsStackFrame](capi-hidebug-hidebug-jsstackframe.md)

[HiDebug_NativeStackFrame](capi-hidebug-hidebug-nativestackframe.md)

[HiDebug_StackFrame](capi-hidebug-hidebug-stackframe.md)

[HiDebug_MallocDispatch](capi-hidebug-hidebug-mallocdispatch.md)

[HiDebug_Backtrace_Object__\*](capi-hidebug-hidebug-backtrace-object--8h.md)

[HiTraceId](capi-hitrace-hitraceid.md)

[错误码](performance-analysis-errcode.md)

[Faultlogger 错误码](errorcode-faultlogger.md)

[应用事件打点错误码](errorcode-hiappevent.md)

[HiDebug错误码](errorcode-hiviewdfx-hidebug.md)

[HiDebug CpuUsage错误码](errorcode-hiviewdfx-hidebug-cpuusage.md)

[HiDebug Trace错误码](errorcode-hiviewdfx-hidebug-trace.md)

[HiCollie错误码](errorcode-hiviewdfx-hicollie.md)

[JsLeakWatcher错误码](errorcode-jsleakwatcher.md)

[Test Kit（应用测试服务）](test-api.md)

[ArkTS API](test-arkts.md)

[@ohos.app.ability.abilityDelegatorRegistry (AbilityDelegatorRegistry)](js-apis-app-ability-abilitydelegatorregistry.md)

[@ohos.application.testRunner (TestRunner)](js-apis-application-testrunner.md)

[@ohos.UiTest](js-apis-uitest.md)

[@ohos.test.PerfTest](js-apis-perftest.md)

[接口依赖的元素及定义](test-api-interface-depend.md)

[AbilityDelegator](js-apis-inner-application-abilitydelegator.md)

[AbilityDelegatorArgs](js-apis-inner-application-abilitydelegatorargs.md)

[ShellCmdResult](js-apis-inner-application-shellcmdresult.md)

[已停止维护的接口](test-arkts-dep.md)

[@ohos.application.abilityDelegatorRegistry (AbilityDelegatorRegistry)](js-apis-application-abilitydelegatorregistry.md)

[错误码](test-arkts-errcode.md)

[uitest错误码](errorcode-uitest.md)

[perftest错误码](errorcode-perftest.md)

媒体

[Audio Kit（音频服务）](audio-api.md)

[ArkTS API](audio-arkts.md)

[@ohos.multimedia.audio (音频管理)](js-apis-audio.md)

[模块描述](arkts-apis-audio.md)

[Functions](arkts-apis-audio-f.md)

[Interface (AudioCapturer)](arkts-apis-audio-audiocapturer.md)

[Interface (AudioManager)](arkts-apis-audio-audiomanager.md)

[Interface (AudioRenderer)](arkts-apis-audio-audiorenderer.md)

[Interface (AudioRoutingManager)](arkts-apis-audio-audioroutingmanager.md)

[Interface (AudioSessionManager)](arkts-apis-audio-audiosessionmanager.md)

[Interface (AudioSpatializationManager)](arkts-apis-audio-audiospatializationmanager.md)

[Interface (AudioStreamManager)](arkts-apis-audio-audiostreammanager.md)

[Interface (AudioVolumeGroupManager)](arkts-apis-audio-audiovolumegroupmanager.md)

[Interface (AudioVolumeManager)](arkts-apis-audio-audiovolumemanager.md)

[Interface (AudioLoopback)](arkts-apis-audio-audioloopback.md)

[Interfaces (其他)](arkts-apis-audio-i.md)

[Enums](arkts-apis-audio-e.md)

[Constants](arkts-apis-audio-c.md)

[Types](arkts-apis-audio-t.md)

[@ohos.multimedia.audioHaptic (音振协同)](js-apis-audiohaptic.md)

[ArkTS组件](audio-comp.md)

[@ohos.multimedia.avVolumePanel (音量面板)](ohos-multimedia-avvolumepanel.md)

[C API](audio-c.md)

[模块](audio-module.md)

[OHAudio](capi-ohaudio.md)

[头文件](audio-headerfile.md)

[native_audiocapturer.h](capi-native-audiocapturer-h.md)

[native_audio_manager.h](capi-native-audio-manager-h.md)

[native_audio_routing_manager.h](capi-native-audio-routing-manager-h.md)

[native_audio_session_manager.h](capi-native-audio-session-manager-h.md)

[native_audio_stream_manager.h](capi-native-audio-stream-manager-h.md)

[native_audio_volume_manager.h](capi-native-audio-volume-manager-h.md)

[native_audiorenderer.h](capi-native-audiorenderer-h.md)

[native_audio_common.h](capi-native-audio-common-h.md)

[native_audio_device_base.h](capi-native-audio-device-base-h.md)

[native_audio_resource_manager.h](capi-native-audio-resource-manager-h.md)

[native_audiostream_base.h](capi-native-audiostream-base-h.md)

[native_audiostreambuilder.h](capi-native-audiostreambuilder-h.md)

[结构体](audio-struct.md)

[OH_AudioManager](capi-ohaudio-oh-audiomanager.md)

[OH_AudioRoutingManager](capi-ohaudio-oh-audioroutingmanager.md)

[OH_AudioSession_Strategy](capi-ohaudio-oh-audiosession-strategy.md)

[OH_AudioSession_DeactivatedEvent](capi-ohaudio-oh-audiosession-deactivatedevent.md)

[OH_AudioSession_StateChangedEvent](capi-ohaudio-oh-audiosession-statechangedevent.md)

[OH_AudioSessionManager](capi-ohaudio-oh-audiosessionmanager.md)

[OH_AudioStreamManager](capi-ohaudio-oh-audiostreammanager.md)

[OH_AudioVolumeManager](capi-ohaudio-oh-audiovolumemanager.md)

[OH_AudioDeviceDescriptorArray](capi-ohaudio-oh-audiodevicedescriptorarray.md)

[OH_AudioDeviceDescriptor](capi-ohaudio-oh-audiodevicedescriptor.md)

[OH_AudioResourceManager](capi-ohaudio-oh-audioresourcemanager.md)

[OH_AudioWorkgroup](capi-ohaudio-oh-audioworkgroup.md)

[OH_AudioStreamInfo](capi-ohaudio-oh-audiostreaminfo.md)

[OH_AudioRenderer_Callbacks_Struct](capi-ohaudio-oh-audiorenderer-callbacks-struct.md)

[OH_AudioCapturer_Callbacks_Struct](capi-ohaudio-oh-audiocapturer-callbacks-struct.md)

[OH_AudioStreamBuilderStruct](capi-ohaudio-oh-audiostreambuilderstruct.md)

[OH_AudioRendererStruct](capi-ohaudio-oh-audiorendererstruct.md)

[OH_AudioCapturerStruct](capi-ohaudio-oh-audiocapturerstruct.md)

[错误码](audio-arkts-errcode.md)

[Audio错误码](errorcode-audio.md)

[AVCodec Kit（音视频编解码服务）](avcodec-api.md)

[C API](avcodec-c.md)

[模块](avcodec-module.md)

[AudioCodec](_audio_codec.md)

[AVCapability](_a_v_capability.md)

[AVDemuxer](_a_v_demuxer.md)

[AVMuxer](_a_v_muxer.md)

[AVSource](_a_v_source.md)

[CodecBase](_codec_base.md)

[Core](_core.md)

[VideoDecoder](_video_decoder.md)

[VideoEncoder](_video_encoder.md)

[Multimedia_Drm](_multimedia___drm.md)

[头文件](avcodec-headerfile.md)

[media_types.h](media__types_8h.md)

[native_audio_channel_layout.h](native__audio__channel__layout_8h.md)

[native_avbuffer.h](native__avbuffer_8h.md)

[native_avbuffer_info.h](native__avbuffer__info_8h.md)

[native_avcapability.h](native__avcapability_8h.md)

[native_avcodec_audiocodec.h](native__avcodec__audiocodec_8h.md)

[native_avcodec_base.h](native__avcodec__base_8h.md)

[native_avcodec_videodecoder.h](native__avcodec__videodecoder_8h.md)

[native_avcodec_videoencoder.h](native__avcodec__videoencoder_8h.md)

[native_avdemuxer.h](native__avdemuxer_8h.md)

[native_averrors.h](native__averrors_8h.md)

[native_avformat.h](native__avformat_8h.md)

[native_avmemory.h](native__avmemory_8h.md)

[native_avmuxer.h](native__avmuxer_8h.md)

[native_avsource.h](native__avsource_8h.md)

[native_cencinfo.h](native__cencinfo_8h.md)

[结构体](avcodec-struct.md)

[OH_AVCodecAsyncCallback](_o_h___a_v_codec_async_callback.md)

[OH_AVCodecBufferAttr](_o_h___a_v_codec_buffer_attr.md)

[OH_AVCodecCallback](_o_h___a_v_codec_callback.md)

[OH_AVDataSource](_o_h___a_v_data_source.md)

[OH_AVDataSourceExt](_o_h___a_v_data_source_ext.md)

[OH_AVRange](_o_h___a_v_range.md)

[DrmSubsample](_drm_subsample.md)

[已停止维护的接口](avcodec-arkts-dep.md)

[模块](avcodec-module-arkts-dep.md)

[AudioDecoder](_audio_decoder.md)

[AudioEncoder](_audio_encoder.md)

[头文件](avcodec-headerfile-arkts-dep.md)

[avcodec_audio_channel_layout.h](avcodec__audio__channel__layout_8h.md)

[native_avcodec_audiodecoder.h](native__avcodec__audiodecoder_8h.md)

[native_avcodec_audioencoder.h](native__avcodec__audioencoder_8h.md)

[AVSession Kit（音视频播控服务）](avsession-api.md)

[ArkTS API](avsession-arkts.md)

[@ohos.multimedia.avsession (媒体会话管理)](js-apis-avsession.md)

[模块描述](arkts-apis-avsession.md)

[Functions](arkts-apis-avsession-f.md)

[Class (AVCastPickerHelper)](arkts-apis-avsession-avcastpickerhelper.md)

[Interface (AVCastController)](arkts-apis-avsession-avcastcontroller.md)

[Interface (AVSession)](arkts-apis-avsession-avsession.md)

[Interface (AVSessionController)](arkts-apis-avsession-avsessioncontroller.md)

[Interfaces (其他)](arkts-apis-avsession-i.md)

[Enums](arkts-apis-avsession-e.md)

[Types](arkts-apis-avsession-t.md)

[@ohos.multimedia.avCastPickerParam (投播组件参数)](js-apis-avcastpickerparam.md)

[ArkTS组件](avsession-comp.md)

[@ohos.multimedia.avCastPicker (投播组件)](ohos-multimedia-avcastpicker.md)

[@ohos.multimedia.avInputCastPicker (录音设备选择组件)](ohos-multimedia-avinputcastpicker.md)

[C API](avsession-c.md)

[模块](avsession-module.md)

[OHAVSession](capi-ohavsession.md)

[头文件](avsession-headerfile.md)

[native_avmetadata.h](capi-native-avmetadata-h.md)

[native_avsession.h](capi-native-avsession-h.md)

[native_avsession_errors.h](capi-native-avsession-errors-h.md)

[结构体](avsession-struct.md)

[OH_AVMetadataBuilderStruct](capi-ohavsession-oh-avmetadatabuilderstruct.md)

[OH_AVMetadataStruct](capi-ohavsession-oh-avmetadatastruct.md)

[AVSession_PlaybackPosition](capi-ohavsession-avsession-playbackposition.md)

[OH_AVSession](capi-ohavsession-oh-avsession.md)

[错误码](avsession-arkts-errcode.md)

[媒体会话管理错误码](errorcode-avsession.md)

[Camera Kit（相机服务）](camera-api.md)

[ArkTS API](camera-arkts.md)

[@ohos.multimedia.camera (相机管理)](js-apis-camera.md)

[模块描述](arkts-apis-camera.md)

[Functions](arkts-apis-camera-f.md)

[Interface (AutoDeviceSwitch)](arkts-apis-camera-autodeviceswitch.md)

[Interface (AutoDeviceSwitchQuery)](arkts-apis-camera-autodeviceswitchquery.md)

[Interface (AutoExposure)](arkts-apis-camera-autoexposure.md)

[Interface (AutoExposureQuery)](arkts-apis-camera-autoexposurequery.md)

[Interface (CameraInput)](arkts-apis-camera-camerainput.md)

[Interface (CameraManager)](arkts-apis-camera-cameramanager.md)

[Interface (CameraOutput)](arkts-apis-camera-cameraoutput.md)

[Interface (ColorManagement)](arkts-apis-camera-colormanagement.md)

[Interface (ColorManagementQuery)](arkts-apis-camera-colormanagementquery.md)

[Interface (ControlCenter)](arkts-apis-camera-controlcenter.md)

[Interface (ControlCenterQuery)](arkts-apis-camera-controlcenterquery.md)

[Interface (Flash)](arkts-apis-camera-flash.md)

[Interface (FlashQuery)](arkts-apis-camera-flashquery.md)

[Interface (Focus)](arkts-apis-camera-focus.md)

[Interface (FocusQuery)](arkts-apis-camera-focusquery.md)

[Interface (Macro)](arkts-apis-camera-macro.md)

[Interface (MacroQuery)](arkts-apis-camera-macroquery.md)

[Interface (MetadataOutput)](arkts-apis-camera-metadataoutput.md)

[Interface (Photo)](arkts-apis-camera-photo.md)

[Interface (PhotoOutput)](arkts-apis-camera-photooutput.md)

[Interface (PhotoSession)](arkts-apis-camera-photosession.md)

[Interface (PreviewOutput)](arkts-apis-camera-previewoutput.md)

[Interface (SecureSession)](arkts-apis-camera-securesession.md)

[Interface (Session)](arkts-apis-camera-session.md)

[Interface (Stabilization)](arkts-apis-camera-stabilization.md)

[Interface (StabilizationQuery)](arkts-apis-camera-stabilizationquery.md)

[Interface (VideoOutput)](arkts-apis-camera-videooutput.md)

[Interface (VideoSession)](arkts-apis-camera-videosession.md)

[Interface (WhiteBalance)](arkts-apis-camera-whitebalance.md)

[Interface (WhiteBalanceQuery)](arkts-apis-camera-whitebalancequery.md)

[Interface (Zoom)](arkts-apis-camera-zoom.md)

[Interface (ZoomQuery)](arkts-apis-camera-zoomquery.md)

[Interfaces (其他)](arkts-apis-camera-i.md)

[Enums](arkts-apis-camera-e.md)

[废弃的Interface (CaptureSession, deprecated)](arkts-apis-camera-capturesession.md)

[@ohos.multimedia.cameraPicker (相机选择器)](js-apis-camerapicker.md)

[C API](camera-c.md)

[模块](camera-module.md)

[OH_Camera](capi-oh-camera.md)

[头文件](camera-headerfile.md)

[camera.h](capi-camera-h.md)

[camera_device.h](capi-camera-device-h.md)

[camera_input.h](capi-camera-input-h.md)

[camera_manager.h](capi-camera-manager-h.md)

[capture_session.h](capi-capture-session-h.md)

[metadata_output.h](capi-metadata-output-h.md)

[photo_native.h](capi-photo-native-h.md)

[photo_output.h](capi-photo-output-h.md)

[preview_output.h](capi-preview-output-h.md)

[video_output.h](capi-video-output-h.md)

[结构体](camera-struct.md)

[Camera_Size](capi-oh-camera-camera-size.md)

[Camera_Profile](capi-oh-camera-camera-profile.md)

[Camera_FrameRateRange](capi-oh-camera-camera-frameraterange.md)

[Camera_VideoProfile](capi-oh-camera-camera-videoprofile.md)

[Camera_OutputCapability](capi-oh-camera-camera-outputcapability.md)

[Camera_Device](capi-oh-camera-camera-device.md)

[Camera_StatusInfo](capi-oh-camera-camera-statusinfo.md)

[Camera_Point](capi-oh-camera-camera-point.md)

[Camera_Location](capi-oh-camera-camera-location.md)

[Camera_PhotoCaptureSetting](capi-oh-camera-camera-photocapturesetting.md)

[Camera_FrameShutterInfo](capi-oh-camera-camera-frameshutterinfo.md)

[Camera_CaptureEndInfo](capi-oh-camera-camera-captureendinfo.md)

[Camera_Rect](capi-oh-camera-camera-rect.md)

[Camera_MetadataObject](capi-oh-camera-camera-metadataobject.md)

[Camera_TorchStatusInfo](capi-oh-camera-camera-torchstatusinfo.md)

[Camera_SmoothZoomInfo](capi-oh-camera-camera-smoothzoominfo.md)

[Camera_CaptureStartInfo](capi-oh-camera-camera-capturestartinfo.md)

[Camera_FrameShutterEndInfo](capi-oh-camera-camera-frameshutterendinfo.md)

[Camera_FoldStatusInfo](capi-oh-camera-camera-foldstatusinfo.md)

[Camera_AutoDeviceSwitchStatusInfo](capi-oh-camera-camera-autodeviceswitchstatusinfo.md)

[Camera_ConcurrentInfo](capi-oh-camera-camera-concurrentinfo.md)

[Camera_ControlCenterStatusInfo](capi-oh-camera-camera-controlcenterstatusinfo.md)

[Camera_Manager](capi-oh-camera-camera-manager.md)

[CameraInput_Callbacks](capi-oh-camera-camerainput-callbacks.md)

[Camera_Input](capi-oh-camera-camera-input.md)

[CameraManager_Callbacks](capi-oh-camera-cameramanager-callbacks.md)

[CaptureSession_Callbacks](capi-oh-camera-capturesession-callbacks.md)

[Camera_CaptureSession](capi-oh-camera-camera-capturesession.md)

[MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)

[Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)

[OH_PhotoNative](capi-oh-camera-oh-photonative.md)

[PhotoOutput_Callbacks](capi-oh-camera-photooutput-callbacks.md)

[Camera_PhotoOutput](capi-oh-camera-camera-photooutput.md)

[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)

[Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)

[VideoOutput_Callbacks](capi-oh-camera-videooutput-callbacks.md)

[Camera_VideoOutput](capi-oh-camera-camera-videooutput.md)

[错误码](camera-arkts-errcode.md)

[Camera错误码](errorcode-camera.md)

[DRM Kit（数字版权保护服务）](drm-api.md)

[ArkTS API](drm-arkts.md)

[@ohos.multimedia.drm (数字版权保护)](js-apis-drm.md)

[模块描述](arkts-apis-drm.md)

[Functions](arkts-apis-drm-f.md)

[Interface (MediaKeySession)](arkts-apis-drm-mediakeysession.md)

[Interface (MediaKeySystem)](arkts-apis-drm-mediakeysystem.md)

[Interfaces (其他)](arkts-apis-drm-i.md)

[Enums](arkts-apis-drm-e.md)

[C API](drm-c.md)

[模块](drm-module.md)

[Drm](capi-drm.md)

[头文件](drm-headerfile.md)

[native_drm_common.h](capi-native-drm-common-h.md)

[native_drm_err.h](capi-native-drm-err-h.md)

[native_mediakeysession.h](capi-native-mediakeysession-h.md)

[native_mediakeysystem.h](capi-native-mediakeysystem-h.md)

[结构体](drm-struct.md)

[DRM_MediaKeyRequestInfo](capi-drm-drm-mediakeyrequestinfo.md)

[DRM_MediaKeyRequest](capi-drm-drm-mediakeyrequest.md)

[DRM_Statistics](capi-drm-drm-statistics.md)

[DRM_OfflineMediakeyIdArray](capi-drm-drm-offlinemediakeyidarray.md)

[DRM_KeysInfo](capi-drm-drm-keysinfo.md)

[DRM_MediaKeyStatus](capi-drm-drm-mediakeystatus.md)

[DRM_PsshInfo](capi-drm-drm-psshinfo.md)

[DRM_MediaKeySystemInfo](capi-drm-drm-mediakeysysteminfo.md)

[DRM_MediaKeySystemDescription](capi-drm-drm-mediakeysystemdescription.md)

[MediaKeySystem](capi-drm-mediakeysystem.md)

[MediaKeySession](capi-drm-mediakeysession.md)

[MediaKeySession_Callback](capi-drm-mediakeysession-callback.md)

[OH_MediaKeySession_Callback](capi-drm-oh-mediakeysession-callback.md)

[错误码](drm-arkts-errcode.md)

[DRM错误码](errorcode-drm.md)

[Image Kit（图片处理服务）](image-api.md)

[ArkTS API](image-arkts.md)

[@ohos.multimedia.image (图片处理)](js-apis-image.md)

[模块描述](arkts-apis-image.md)

[Functions](arkts-apis-image-f.md)

[Interface (AuxiliaryPicture)](arkts-apis-image-auxiliarypicture.md)

[Interface (Image)](arkts-apis-image-image.md)

[Interface (ImageCreator)](arkts-apis-image-imagecreator.md)

[Interface (ImagePacker)](arkts-apis-image-imagepacker.md)

[Interface (ImageReceiver)](arkts-apis-image-imagereceiver.md)

[Interface (ImageSource)](arkts-apis-image-imagesource.md)

[Interface (Metadata)](arkts-apis-image-metadata.md)

[Interface (Picture)](arkts-apis-image-picture.md)

[Interface (PixelMap)](arkts-apis-image-pixelmap.md)

[Interfaces (其他)](arkts-apis-image-i.md)

[Enums](arkts-apis-image-e.md)

[Types](arkts-apis-image-t.md)

[@ohos.multimedia.sendableImage (基于Sendable对象的图片处理)](js-apis-sendableimage.md)

[@ohos.multimedia.videoProcessingEngine (视频处理引擎)](js-apis-videoprocessingengine.md)

[C API](image-c.md)

[模块](image-module.md)

[Image_NativeModule](capi-image-nativemodule.md)

[Image](capi-image.md)

[ImageEffect](capi-imageeffect.md)

[ImageProcessing](capi-imageprocessing.md)

[头文件](image-headerfile.md)

[image_common.h](capi-image-common-h.md)

[image_native.h](capi-image-native-h.md)

[image_packer_native.h](capi-image-packer-native-h.md)

[image_receiver_native.h](capi-image-receiver-native-h.md)

[image_source_native.h](capi-image-source-native-h.md)

[picture_native.h](capi-picture-native-h.md)

[pixelmap_native.h](capi-pixelmap-native-h.md)

[image_mdk.h](capi-image-mdk-h.md)

[image_mdk_common.h](capi-image-mdk-common-h.md)

[image_packer_mdk.h](capi-image-packer-mdk-h.md)

[image_pixel_map_mdk.h](capi-image-pixel-map-mdk-h.md)

[image_pixel_map_napi.h](capi-image-pixel-map-napi-h.md)

[image_receiver_mdk.h](capi-image-receiver-mdk-h.md)

[image_source_mdk.h](capi-image-source-mdk-h.md)

[image_effect.h](capi-image-effect-h.md)

[image_effect_errors.h](capi-image-effect-errors-h.md)

[image_effect_filter.h](capi-image-effect-filter-h.md)

[image_processing.h](capi-image-processing-h.md)

[image_processing_types.h](capi-image-processing-types-h.md)

[结构体](image-struct.md)

[OH_ImageSourceNative](capi-image-nativemodule-oh-imagesourcenative.md)

[OH_ImageSource_Info](capi-image-nativemodule-imagesource-info.md)

[OH_DecodingOptionsForPicture](pi-image-nativemodule-oh-decodingoptionsforpicture.md)

[OH_DecodingOptions](capi-image-nativemodule-oh-decodingoptions.md)

[OH_PixelmapNative](capi-image-nativemodule-oh-pixelmapnative.md)

[OH_NativeBuffer](ge-nativemodule-image-nativemodule-oh-nativebuffer.md)

[OH_Pixelmap_HdrStaticMetadata](i-image-nativemodule-oh-pixelmap-hdrstaticmetadata.md)

[OH_NativeColorSpaceManager](capi-image-nativemodule-oh-nativecolorspacemanager.md)

[OH_Pixelmap_HdrDynamicMetadata](-image-nativemodule-oh-pixelmap-hdrdynamicmetadata.md)

[OH_Pixelmap_HdrGainmapMetadata](-image-nativemodule-oh-pixelmap-hdrgainmapmetadata.md)

[OH_Pixelmap_HdrMetadataValue](pi-image-nativemodule-oh-pixelmap-hdrmetadatavalue.md)

[OH_Pixelmap_InitializationOptions](age-nativemodule-oh-pixelmap-initializationoptions.md)

[OH_Pixelmap_ImageInfo](capi-image-nativemodule-oh-pixelmap-imageinfo.md)

[Image_Size](capi-image-nativemodule-image-size.md)

[Image_Region](capi-image-nativemodule-image-region.md)

[OH_PictureMetadata](capi-image-nativemodule-oh-picturemetadata.md)

[Image_String](capi-image-nativemodule-image-string.md)

[OH_ImageNative](capi-image-nativemodule-oh-imagenative.md)

[OH_ImagePackerNative](capi-image-nativemodule-oh-imagepackernative.md)

[OH_PackingOptions](capi-image-nativemodule-oh-packingoptions.md)

[OH_PackingOptionsForSequence](pi-image-nativemodule-oh-packingoptionsforsequence.md)

[OH_ImageReceiverNative](capi-image-nativemodule-oh-imagereceivernative.md)

[OH_ImageReceiverOptions](capi-image-nativemodule-oh-imagereceiveroptions.md)

[OH_PictureNative](capi-image-nativemodule-oh-picturenative.md)

[OH_AuxiliaryPictureNative](capi-image-nativemodule-oh-auxiliarypicturenative.md)

[OH_AuxiliaryPictureInfo](capi-image-nativemodule-oh-auxiliarypictureinfo.md)

[OhosImageRect](capi-image-ohosimagerect.md)

[ImageNative_](capi-image-imagenative-.md)

[OhosImageComponent](capi-image-ohosimagecomponent.md)

[OhosImageSize](capi-image-ohosimagesize.md)

[ImagePacker_Opts_](capi-image-imagepacker-opts-.md)

[ImagePacker_Native_](capi-image-imagepacker-native-.md)

[OhosPixelMapInfos](capi-image-ohospixelmapinfos.md)

[NativePixelMap_](capi-image-nativepixelmap-.md)

[OhosPixelMapCreateOps](capi-image-ohospixelmapcreateops.md)

[OhosPixelMapInfo](capi-image-ohospixelmapinfo.md)

[OhosImageReceiverInfo](capi-image-ohosimagereceiverinfo.md)

[ImageReceiverNative_](capi-image-imagereceivernative-.md)

[OhosImageRegion](capi-image-ohosimageregion.md)

[ImageSourceNative_](capi-image-imagesourcenative-.md)

[OhosImageSourceOps](capi-image-ohosimagesourceops.md)

[OhosImageDecodingOps](capi-image-ohosimagedecodingops.md)

[OhosImageSourceInfo](capi-image-ohosimagesourceinfo.md)

[OhosImageSource](capi-image-ohosimagesource.md)

[OhosImageSourceDelayTimeList](capi-image-ohosimagesourcedelaytimelist.md)

[OhosImageSourceSupportedFormat](capi-image-ohosimagesourcesupportedformat.md)

[OhosImageSourceSupportedFormatList](capi-image-ohosimagesourcesupportedformatlist.md)

[OhosImageSourceProperty](capi-image-ohosimagesourceproperty.md)

[OhosImageSourceUpdateData](capi-image-ohosimagesourceupdatedata.md)

[OH_ImageEffect](capi-imageeffect-oh-imageeffect.md)

[ImageEffect_DataValue](capi-imageeffect-imageeffect-datavalue.md)

[OH_EffectFilter](capi-imageeffect-oh-effectfilter.md)

[OH_EffectFilterInfo](capi-imageeffect-oh-effectfilterinfo.md)

[OH_EffectBufferInfo](capi-imageeffect-oh-effectbufferinfo.md)

[ImageEffect_Any](capi-imageeffect-imageeffect-any.md)

[ImageEffect_FilterNames](capi-imageeffect-imageeffect-filternames.md)

[ImageEffect_FilterDelegate](capi-imageeffect-imageeffect-filterdelegate.md)

[ImageEffect_Region](capi-imageeffect-imageeffect-region.md)

[ImageEffect_Size](capi-imageeffect-imageeffect-size.md)

[ImageProcessing_ColorSpaceInfo](api-imageprocessing-imageprocessing-colorspaceinfo.md)

[OH_ImageProcessing](capi-imageprocessing-oh-imageprocessing.md)

[错误码](image-arkts-errcode.md)

[Image错误码](errorcode-image.md)

[视频处理引擎错误码](errorcode-videoprocessingengine.md)

[Media Kit（媒体服务）](media-api.md)

[ArkTS API](media-arkts.md)

[@ohos.multimedia.media (媒体服务)](js-apis-media.md)

[模块描述](arkts-apis-media.md)

[Functions](arkts-apis-media-f.md)

[Interface (AVImageGenerator)](arkts-apis-media-avimagegenerator.md)

[Interface (AVMetadataExtractor)](arkts-apis-media-avmetadataextractor.md)

[Interface (AVPlayer)](arkts-apis-media-avplayer.md)

[Interface (AVRecorder)](arkts-apis-media-avrecorder.md)

[Interface (AVScreenCaptureRecorder)](arkts-apis-media-avscreencapturerecorder.md)

[Interface (AVTranscoder)](arkts-apis-media-avtranscoder.md)

[Interface (MediaSource)](arkts-apis-media-mediasource.md)

[Interface (MediaSourceLoadingRequest)](arkts-apis-media-mediasourceloadingrequest.md)

[Interfaces (其他)](arkts-apis-media-i.md)

[Enums](arkts-apis-media-e.md)

[Types](arkts-apis-media-t.md)

[废弃的Interface (AudioPlayer, deprecated)](arkts-apis-media-audioplayer.md)

[废弃的Interface (AudioRecorder, deprecated)](arkts-apis-media-audiorecorder.md)

[废弃的Interface (VideoPlayer, deprecated)](arkts-apis-media-videoplayer.md)

[multimedia](media-multimedia-arkts.md)

[SoundPool (音频池)](js-apis-inner-multimedia-soundpool.md)

[C API](media-c.md)

[模块](media-module.md)

[AVImageGenerator](capi-avimagegenerator.md)

[AVMetadataExtractor](capi-avmetadataextractor.md)

[AVPlayer](capi-avplayer.md)

[AVRecorder](capi-avrecorder.md)

[AVTranscoder](capi-avtranscoder.md)

[AVScreenCapture](capi-avscreencapture.md)

[AVSinkBase](capi-avsinkbase.md)

[LowPowerAudioSink](capi-lowpoweraudiosink.md)

[LowPowerVideoSink](capi-lowpowervideosink.md)

[VideoProcessing](capi-videoprocessing.md)

[头文件](media-headerfile.md)

[avimage_generator.h](capi-avimage-generator-h.md)

[avimage_generator_base.h](capi-avimage-generator-base-h.md)

[avmetadata_extractor.h](capi-avmetadata-extractor-h.md)

[avmetadata_extractor_base.h](capi-avmetadata-extractor-base-h.md)

[avplayer.h](capi-avplayer-h.md)

[avplayer_base.h](capi-avplayer-base-h.md)

[avrecorder.h](capi-avrecorder-h.md)

[avrecorder_base.h](capi-avrecorder-base-h.md)

[avtranscoder.h](capi-avtranscoder-h.md)

[avtranscoder_base.h](capi-avtranscoder-base-h.md)

[native_avscreen_capture.h](capi-native-avscreen-capture-h.md)

[native_avscreen_capture_base.h](capi-native-avscreen-capture-base-h.md)

[native_avscreen_capture_errors.h](capi-native-avscreen-capture-errors-h.md)

[lowpower_audio_sink.h](capi-lowpower-audio-sink-h.md)

[lowpower_audio_sink_base.h](capi-lowpower-audio-sink-base-h.md)

[lowpower_avsink_base.h](capi-lowpower-avsink-base-h.md)

[lowpower_video_sink.h](capi-lowpower-video-sink-h.md)

[lowpower_video_sink_base.h](capi-lowpower-video-sink-base-h.md)

[video_processing.h](capi-video-processing-h.md)

[video_processing_types.h](capi-video-processing-types-h.md)

[结构体](media-struct.md)

[OH_AVImageGenerator](capi-avimagegenerator-oh-avimagegenerator.md)

[OH_AVMetadataExtractor](capi-avmetadataextractor-oh-avmetadataextractor.md)

[MediaKeySession](capi-avplayer-mediakeysession.md)

[DRM_MediaKeySystemInfo](capi-avplayer-drm-mediakeysysteminfo.md)

[AVPlayerCallback](capi-avplayer-avplayercallback.md)

[OH_AVPlayer](capi-avplayer-oh-avplayer.md)

[OH_AVRecorder_Profile](capi-avrecorder-oh-avrecorder-profile.md)

[OH_AVRecorder_Location](capi-avrecorder-oh-avrecorder-location.md)

[OH_AVRecorder_MetadataTemplate](capi-avrecorder-oh-avrecorder-metadatatemplate.md)

[OH_AVRecorder_Metadata](capi-avrecorder-oh-avrecorder-metadata.md)

[OH_AVRecorder_Config](capi-avrecorder-oh-avrecorder-config.md)

[OH_AVRecorder_Range](capi-avrecorder-oh-avrecorder-range.md)

[OH_AVRecorder_EncoderInfo](capi-avrecorder-oh-avrecorder-encoderinfo.md)

[OH_AVRecorder](capi-avrecorder-oh-avrecorder.md)

[OH_AVTranscoder](capi-avtranscoder-oh-avtranscoder.md)

[OH_AVTranscoder_Config](capi-avtranscoder-oh-avtranscoder-config.md)

[OH_AudioCaptureInfo](capi-avscreencapture-oh-audiocaptureinfo.md)

[OH_AudioEncInfo](capi-avscreencapture-oh-audioencinfo.md)

[OH_AudioInfo](capi-avscreencapture-oh-audioinfo.md)

[OH_VideoCaptureInfo](capi-avscreencapture-oh-videocaptureinfo.md)

[OH_VideoEncInfo](capi-avscreencapture-oh-videoencinfo.md)

[OH_VideoInfo](capi-avscreencapture-oh-videoinfo.md)

[OH_RecorderInfo](capi-avscreencapture-oh-recorderinfo.md)

[OH_AVScreenCaptureConfig](capi-avscreencapture-oh-avscreencaptureconfig.md)

[OH_AVScreenCaptureCallback](capi-avscreencapture-oh-avscreencapturecallback.md)

[OH_Rect](capi-avscreencapture-oh-rect.md)

[OH_AudioBuffer](capi-avscreencapture-oh-audiobuffer.md)

[OH_NativeBuffer](pi-avscreencapture-avscreencapture-oh-nativebuffer.md)

[OH_AVScreenCapture](capi-avscreencapture-oh-avscreencapture.md)

[OH_AVScreenCapture_ContentFilter](i-avscreencapture-oh-avscreencapture-contentfilter.md)

[OH_AVScreenCapture_CaptureStrategy](avscreencapture-oh-avscreencapture-capturestrategy.md)

[OH_AVScreenCapture_UserSelectionInfo](screencapture-oh-avscreencapture-userselectioninfo.md)

[OH_LowPowerAudioSink](capi-lowpoweraudiosink-oh-lowpoweraudiosink.md)

[OH_LowPowerAudioSinkCallback](api-lowpoweraudiosink-oh-lowpoweraudiosinkcallback.md)

[OH_AVSamplesBuffer](capi-avsinkbase-oh-avsamplesbuffer.md)

[OH_LowPowerVideoSink](capi-lowpowervideosink-oh-lowpowervideosink.md)

[OH_LowPowerVideoSinkCallback](api-lowpowervideosink-oh-lowpowervideosinkcallback.md)

[VideoProcessing_ColorSpaceInfo](api-videoprocessing-videoprocessing-colorspaceinfo.md)

[OH_VideoProcessing](capi-videoprocessing-oh-videoprocessing.md)

[NativeWindow](capi-videoprocessing-nativewindow.md)

[OH_AVFormat](capi-videoprocessing-oh-avformat.md)

[VideoProcessing_Callback](capi-videoprocessing-videoprocessing-callback.md)

[错误码](media-arkts-errcode.md)

[Media错误码](errorcode-media.md)

[Media Library Kit（媒体文件管理服务）](media-library-api.md)

[ArkTS API](media-library-arkts.md)

[@ohos.file.photoAccessHelper (相册管理模块)](js-apis-photoaccesshelper.md)

[模块描述](arkts-apis-photoaccesshelper.md)

[Functions](arkts-apis-photoaccesshelper-f.md)

[Class (MediaAlbumChangeRequest)](kts-apis-photoaccesshelper-mediaalbumchangerequest.md)

[Class (MediaAssetChangeRequest)](kts-apis-photoaccesshelper-mediaassetchangerequest.md)

[Class (MediaAssetManager)](arkts-apis-photoaccesshelper-mediaassetmanager.md)

[Class (PhotoViewPicker)](arkts-apis-photoaccesshelper-photoviewpicker.md)

[Classes (其他)](arkts-apis-photoaccesshelper-class.md)

[Interface (AbsAlbum)](arkts-apis-photoaccesshelper-absalbum.md)

[Interface (Album)](arkts-apis-photoaccesshelper-album.md)

[Interface (FetchResult)](arkts-apis-photoaccesshelper-fetchresult.md)

[Interface (MediaAssetDataHandler)](arkts-apis-photoaccesshelper-mediaassetdatahandler.md)

[Interface (MediaAssetProgressHandler)](s-apis-photoaccesshelper-mediaassetprogresshandler.md)

[Interface (MovingPhoto)](arkts-apis-photoaccesshelper-movingphoto.md)

[Interface (PhotoAccessHelper)](arkts-apis-photoaccesshelper-photoaccesshelper.md)

[Interface (PhotoAsset)](arkts-apis-photoaccesshelper-photoasset.md)

[Interface (QuickImageDataHandler)](arkts-apis-photoaccesshelper-quickimagedatahandler.md)

[Interfaces (其他)](arkts-apis-photoaccesshelper-i.md)

[Enums](arkts-apis-photoaccesshelper-e.md)

[Types](arkts-apis-photoaccesshelper-t.md)

[@ohos.file.sendablePhotoAccessHelper (基于Sendable对象的相册管理模块)](js-apis-sendablephotoaccesshelper.md)

[ArkTS组件](media-library-comp.md)

[@ohos.file.AlbumPickerComponent (Album Picker组件)](ohos-file-albumpickercomponent.md)

[@ohos.file.PhotoPickerComponent (PhotoPicker组件)](ohos-file-photopickercomponent.md)

[@ohos.file.RecentPhotoComponent (最近图片组件)](ohos-file-recentphotocomponent.md)

[@ohos.multimedia.movingphotoview (动态照片)](ohos-multimedia-movingphotoview.md)

[C API](media-library-c.md)

[模块](media-library-module.md)

[MediaAssetManager](capi-mediaassetmanager.md)

[头文件](media-library-headerfile.md)

[media_access_helper_capi.h](capi-media-access-helper-capi-h.md)

[media_asset_base_capi.h](capi-media-asset-base-capi-h.md)

[media_asset_capi.h](capi-media-asset-capi-h.md)

[media_asset_change_request_capi.h](capi-media-asset-change-request-capi-h.md)

[media_asset_manager_capi.h](capi-media-asset-manager-capi-h.md)

[moving_photo_capi.h](capi-moving-photo-capi-h.md)

[结构体](media-library-struct.md)

[MediaLibrary_RequestId](capi-mediaassetmanager-medialibrary-requestid.md)

[OH_MediaAssetManager](capi-mediaassetmanager-oh-mediaassetmanager.md)

[OH_MediaAssetChangeRequest](capi-mediaassetmanager-oh-mediaassetchangerequest.md)

[OH_MovingPhoto](capi-mediaassetmanager-oh-movingphoto.md)

[OH_MediaAsset](capi-mediaassetmanager-oh-mediaasset.md)

[MediaLibrary_RequestOptions](capi-mediaassetmanager-medialibrary-requestoptions.md)

[错误码](media-library-errcode.md)

[媒体库错误码](errcode-medialibrary.md)

[Ringtone Kit（铃声服务）](ringtone-api.md)

[ArkTS API](ringtone-arkts.md)

[ringtone（铃声服务）](ringtone-ringtone.md)

[ArkTS API 错误码](ringtone-error-code.md)

[Scan Kit（统一扫码服务）](scan-api.md)

[ArkTS API](scan-arkts.md)

[customScan (自定义界面扫码)](scan-customscan-api.md)

[detectBarcode (图像识码）](scan-imagedecode.md)

[generateBarcode (码图生成)](scan-generatebarcode.md)

[scanBarcode (默认界面扫码)](scan-scanbarcode-api.md)

[scanCore (扫码公共信息)](scan-scancore.md)

[ArkTS API错误码](scan-error-code.md)

图形

[AR Engine（AR引擎服务）](ar-engine-api.md)

[ArkTS API](arengine-arkts-api.md)

[arEngine（AR增强现实能力）](arengine-api-arengine.md)

[arViewController（AR场景管理能力）](arengine-api-arviewcontroller.md)

[ArkTS 组件](arengine-arkts-api-component.md)

[ARView（AR场景可视化）](arengine-api-component-arview.md)

[C API](arengine-capi.md)

[模块](arengine-modular.md)

[AR Engine](arengine-capi-arengine.md)

[头文件和结构体](arengine-header-struct.md)

[头文件](arengine-header.md)

[ar_engine_core.h](arengine-header-file.md)

[结构体](arengine-struct.md)

[AREngine_ARAugmentedImageSource](arengine-struct-araugmentedimagesource.md)

[AREngine_ClipPlaneDistance](arengine-struct-clipplanedistance.md)

[AREngine_ARSemanticDensePointData](arengine-struct-arsemanticdensepointdata.md)

[AREngine_ARSemanticDenseCubeData](arengine-struct-arsemanticdensecubedata.md)

[AR Engine错误码](arengine-error-code.md)

[ArkGraphics 2D（方舟2D图形服务）](arkgraphics-api.md)

[ArkTS API](arkgraphics-arkts.md)

[@ohos.effectKit (图像效果)](js-apis-effectkit.md)

[@ohos.graphics.colorSpaceManager (色彩管理)](js-apis-colorspacemanager.md)

[@ohos.graphics.sendableColorSpaceManager (可共享的色彩管理)](js-apis-sendablecolorspacemanager.md)

[@ohos.graphics.common2D (2D图形通用数据类型)](js-apis-graphics-common2d.md)

[@ohos.graphics.displaySync (可变帧率)](js-apis-graphics-displaysync.md)

[@ohos.graphics.drawing (绘制模块)](js-apis-graphics-drawing.md)

[模块描述](arkts-apis-graphics-drawing.md)

[Class (Brush)](arkts-apis-graphics-drawing-brush.md)

[Class (Canvas)](arkts-apis-graphics-drawing-canvas.md)

[Class (ColorFilter)](arkts-apis-graphics-drawing-colorfilter.md)

[Class (Font)](arkts-apis-graphics-drawing-font.md)

[Class (ImageFilter)](arkts-apis-graphics-drawing-imagefilter.md)

[Class (Lattice)](arkts-apis-graphics-drawing-lattice.md)

[Class (MaskFilter)](arkts-apis-graphics-drawing-maskfilter.md)

[Class (Matrix)](arkts-apis-graphics-drawing-matrix.md)

[Class (Path)](arkts-apis-graphics-drawing-path.md)

[Class (PathEffect)](arkts-apis-graphics-drawing-patheffect.md)

[Class (PathIterator)](arkts-apis-graphics-drawing-pathiterator.md)

[Class (Pen)](arkts-apis-graphics-drawing-pen.md)

[Class (RectUtils)](arkts-apis-graphics-drawing-rectutils.md)

[Class (Region)](arkts-apis-graphics-drawing-region.md)

[Class (RoundRect)](arkts-apis-graphics-drawing-roundrect.md)

[Class (SamplingOptions)](arkts-apis-graphics-drawing-samplingoptions.md)

[Class (ShaderEffect)](arkts-apis-graphics-drawing-shadereffect.md)

[Class (ShadowLayer)](arkts-apis-graphics-drawing-shadowlayer.md)

[Class (TextBlob)](arkts-apis-graphics-drawing-textblob.md)

[Class (Tool)](arkts-apis-graphics-drawing-tool.md)

[Class (Typeface)](arkts-apis-graphics-drawing-typeface.md)

[Class (TypefaceArguments)](arkts-apis-graphics-drawing-typefacearguments.md)

[Interfaces (其他)](arkts-apis-graphics-drawing-i.md)

[Enums](arkts-apis-graphics-drawing-e.md)

[@ohos.graphics.hdrCapability (HDR能力)](js-apis-hdrcapability.md)

[@ohos.graphics.text (文本模块)](js-apis-graphics-text.md)

[@ohos.graphics.uiEffect (效果级联)](js-apis-uieffect.md)

[C API](arkgraphics-c.md)

[模块](arkgraphics-module.md)

[OH_NativeBuffer](capi-oh-nativebuffer.md)

[NativeColorSpaceManager](capi-nativecolorspacemanager.md)

[NativeDisplaySoloist](capi-nativedisplaysoloist.md)

[Drawing](capi-drawing.md)

[effectKit](capi-effectkit.md)

[OH_NativeImage](capi-oh-nativeimage.md)

[NativeVsync](capi-nativevsync.md)

[NativeWindow](capi-nativewindow.md)

[NativeFence](capi-nativefence.md)

[头文件](arkgraphics-headerfile.md)

[buffer_common.h](capi-buffer-common-h.md)

[native_buffer.h](capi-native-buffer-h.md)

[native_color_space_manager.h](capi-native-color-space-manager-h.md)

[native_display_soloist.h](capi-native-display-soloist-h.md)

[drawing_bitmap.h](capi-drawing-bitmap-h.md)

[drawing_brush.h](capi-drawing-brush-h.md)

[drawing_canvas.h](capi-drawing-canvas-h.md)

[drawing_color.h](capi-drawing-color-h.md)

[drawing_color_filter.h](capi-drawing-color-filter-h.md)

[drawing_color_space.h](capi-drawing-color-space-h.md)

[drawing_error_code.h](capi-drawing-error-code-h.md)

[drawing_filter.h](capi-drawing-filter-h.md)

[drawing_font.h](capi-drawing-font-h.md)

[drawing_font_collection.h](capi-drawing-font-collection-h.md)

[drawing_font_mgr.h](capi-drawing-font-mgr-h.md)

[drawing_gpu_context.h](capi-drawing-gpu-context-h.md)

[drawing_image.h](capi-drawing-image-h.md)

[drawing_image_filter.h](capi-drawing-image-filter-h.md)

[drawing_mask_filter.h](capi-drawing-mask-filter-h.md)

[drawing_matrix.h](capi-drawing-matrix-h.md)

[drawing_memory_stream.h](capi-drawing-memory-stream-h.md)

[drawing_path.h](capi-drawing-path-h.md)

[drawing_path_effect.h](capi-drawing-path-effect-h.md)

[drawing_pen.h](capi-drawing-pen-h.md)

[drawing_pixel_map.h](capi-drawing-pixel-map-h.md)

[drawing_point.h](capi-drawing-point-h.md)

[drawing_record_cmd.h](capi-drawing-record-cmd-h.md)

[drawing_rect.h](capi-drawing-rect-h.md)

[drawing_region.h](capi-drawing-region-h.md)

[drawing_register_font.h](capi-drawing-register-font-h.md)

[drawing_round_rect.h](capi-drawing-round-rect-h.md)

[drawing_sampling_options.h](capi-drawing-sampling-options-h.md)

[drawing_shader_effect.h](capi-drawing-shader-effect-h.md)

[drawing_shadow_layer.h](capi-drawing-shadow-layer-h.md)

[drawing_surface.h](capi-drawing-surface-h.md)

[drawing_text_blob.h](capi-drawing-text-blob-h.md)

[drawing_text_declaration.h](capi-drawing-text-declaration-h.md)

[drawing_text_font_descriptor.h](capi-drawing-text-font-descriptor-h.md)

[drawing_text_global.h](capi-drawing-text-global-h.md)

[drawing_text_line.h](capi-drawing-text-line-h.md)

[drawing_text_lineTypography.h](capi-drawing-text-linetypography-h.md)

[drawing_text_run.h](capi-drawing-text-run-h.md)

[drawing_text_typography.h](capi-drawing-text-typography-h.md)

[drawing_typeface.h](capi-drawing-typeface-h.md)

[drawing_types.h](capi-drawing-types-h.md)

[effect_filter.h](capi-effect-filter-h.md)

[effect_types.h](capi-effect-types-h.md)

[native_image.h](capi-native-image-h.md)

[native_vsync.h](capi-native-vsync-h.md)

[buffer_handle.h](capi-buffer-handle-h.md)

[external_window.h](capi-external-window-h.md)

[graphic_error_code.h](capi-graphic-error-code-h.md)

[native_fence.h](capi-native-fence-h.md)

[结构体](arkgraphics-struct.md)

[OH_NativeBuffer_ColorXY](capi-oh-nativebuffer-oh-nativebuffer-colorxy.md)

[OH_NativeBuffer_Smpte2086](capi-oh-nativebuffer-oh-nativebuffer-smpte2086.md)

[OH_NativeBuffer_Cta861](capi-oh-nativebuffer-oh-nativebuffer-cta861.md)

[OH_NativeBuffer_StaticMetadata](api-oh-nativebuffer-oh-nativebuffer-staticmetadata.md)

[OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)

[OH_NativeBuffer_Plane](capi-oh-nativebuffer-oh-nativebuffer-plane.md)

[OH_NativeBuffer_Planes](capi-oh-nativebuffer-oh-nativebuffer-planes.md)

[ColorSpacePrimaries](capi-nativecolorspacemanager-colorspaceprimaries.md)

[WhitePointArray](capi-nativecolorspacemanager-whitepointarray.md)

[DisplaySoloist_ExpectedRateRange](ivedisplaysoloist-displaysoloist-expectedraterange.md)

[OH_Drawing_BitmapFormat](capi-drawing-oh-drawing-bitmapformat.md)

[OH_Drawing_Font_Metrics](capi-drawing-oh-drawing-font-metrics.md)

[OH_Drawing_GpuContextOptions](capi-drawing-oh-drawing-gpucontextoptions.md)

[OH_Drawing_RunBuffer](capi-drawing-oh-drawing-runbuffer.md)

[OH_Drawing_PlaceholderSpan](capi-drawing-oh-drawing-placeholderspan.md)

[OH_Drawing_FontDescriptor](capi-drawing-oh-drawing-fontdescriptor.md)

[OH_Drawing_LineMetrics](capi-drawing-oh-drawing-linemetrics.md)

[OH_Drawing_FontFallbackInfo](capi-drawing-oh-drawing-fontfallbackinfo.md)

[OH_Drawing_FontFallbackGroup](capi-drawing-oh-drawing-fontfallbackgroup.md)

[OH_Drawing_FontAdjustInfo](capi-drawing-oh-drawing-fontadjustinfo.md)

[OH_Drawing_FontAliasInfo](capi-drawing-oh-drawing-fontaliasinfo.md)

[OH_Drawing_FontGenericInfo](capi-drawing-oh-drawing-fontgenericinfo.md)

[OH_Drawing_FontConfigInfo](capi-drawing-oh-drawing-fontconfiginfo.md)

[OH_Drawing_FontStyleStruct](capi-drawing-oh-drawing-fontstylestruct.md)

[OH_Drawing_FontFeature](capi-drawing-oh-drawing-fontfeature.md)

[OH_Drawing_StrutStyle](capi-drawing-oh-drawing-strutstyle.md)

[OH_Drawing_Point2D](capi-drawing-oh-drawing-point2d.md)

[OH_Drawing_Point3D](capi-drawing-oh-drawing-point3d.md)

[OH_Drawing_Image_Info](capi-drawing-oh-drawing-image-info.md)

[OH_Drawing_RectStyle_Info](capi-drawing-oh-drawing-rectstyle-info.md)

[OH_Drawing_String](capi-drawing-oh-drawing-string.md)

[OH_Filter_ColorMatrix](capi-effectkit-oh-filter-colormatrix.md)

[OH_OnFrameAvailableListener](capi-oh-nativeimage-oh-onframeavailablelistener.md)

[OH_NativeVSync_ExpectedRateRange](capi-nativevsync-oh-nativevsync-expectedraterange.md)

[BufferHandle](capi-nativewindow-bufferhandle.md)

[Region](capi-nativewindow-region.md)

[Rect](capi-nativewindow-rect.md)

[OHHDRMetaData](capi-nativewindow-ohhdrmetadata.md)

[OHExtDataHandle](capi-nativewindow-ohextdatahandle.md)

[OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md)

[OH_NativeColorSpaceManager](nativecolorspacemanager-oh-nativecolorspacemanager.md)

[OH_DisplaySoloist](capi-nativedisplaysoloist-oh-displaysoloist.md)

[NativePixelMap_](capi-drawing-nativepixelmap-.md)

[OH_PixelmapNative](capi-drawing-oh-pixelmapnative.md)

[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)

[OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)

[OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)

[OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)

[OH_Drawing_LineTypography](capi-drawing-oh-drawing-linetypography.md)

[OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)

[OH_Drawing_TextBox](capi-drawing-oh-drawing-textbox.md)

[OH_Drawing_PositionAndAffinity](capi-drawing-oh-drawing-positionandaffinity.md)

[OH_Drawing_Range](capi-drawing-oh-drawing-range.md)

[OH_Drawing_TextShadow](capi-drawing-oh-drawing-textshadow.md)

[OH_Drawing_FontParser](capi-drawing-oh-drawing-fontparser.md)

[OH_Drawing_TextTab](capi-drawing-oh-drawing-texttab.md)

[OH_Drawing_TextLine](capi-drawing-oh-drawing-textline.md)

[OH_Drawing_Run](capi-drawing-oh-drawing-run.md)

[OH_Drawing_Canvas](capi-drawing-oh-drawing-canvas.md)

[OH_Drawing_Pen](capi-drawing-oh-drawing-pen.md)

[OH_Drawing_Region](capi-drawing-oh-drawing-region.md)

[OH_Drawing_Brush](capi-drawing-oh-drawing-brush.md)

[OH_Drawing_Path](capi-drawing-oh-drawing-path.md)

[OH_Drawing_Bitmap](capi-drawing-oh-drawing-bitmap.md)

[OH_Drawing_Point](capi-drawing-oh-drawing-point.md)

[OH_Drawing_PixelMap](capi-drawing-oh-drawing-pixelmap.md)

[OH_Drawing_ColorSpace](capi-drawing-oh-drawing-colorspace.md)

[OH_Drawing_PathEffect](capi-drawing-oh-drawing-patheffect.md)

[OH_Drawing_Rect](capi-drawing-oh-drawing-rect.md)

[OH_Drawing_RoundRect](capi-drawing-oh-drawing-roundrect.md)

[OH_Drawing_Matrix](capi-drawing-oh-drawing-matrix.md)

[OH_Drawing_ShaderEffect](capi-drawing-oh-drawing-shadereffect.md)

[OH_Drawing_ShadowLayer](capi-drawing-oh-drawing-shadowlayer.md)

[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)

[OH_Drawing_MaskFilter](capi-drawing-oh-drawing-maskfilter.md)

[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)

[OH_Drawing_Font](capi-drawing-oh-drawing-font.md)

[OH_Drawing_FontFeatures](capi-drawing-oh-drawing-fontfeatures.md)

[OH_Drawing_MemoryStream](capi-drawing-oh-drawing-memorystream.md)

[OH_Drawing_FontArguments](capi-drawing-oh-drawing-fontarguments.md)

[OH_Drawing_Typeface](capi-drawing-oh-drawing-typeface.md)

[OH_Drawing_TextBlob](capi-drawing-oh-drawing-textblob.md)

[OH_Drawing_Image](capi-drawing-oh-drawing-image.md)

[OH_Drawing_ImageFilter](capi-drawing-oh-drawing-imagefilter.md)

[OH_Drawing_SamplingOptions](capi-drawing-oh-drawing-samplingoptions.md)

[OH_Drawing_TextBlobBuilder](capi-drawing-oh-drawing-textblobbuilder.md)

[OH_Drawing_GpuContext](capi-drawing-oh-drawing-gpucontext.md)

[OH_Drawing_Surface](capi-drawing-oh-drawing-surface.md)

[OH_Drawing_FontMgr](capi-drawing-oh-drawing-fontmgr.md)

[OH_Drawing_FontStyleSet](capi-drawing-oh-drawing-fontstyleset.md)

[OH_Drawing_RecordCmdUtils](capi-drawing-oh-drawing-recordcmdutils.md)

[OH_Drawing_RecordCmd](capi-drawing-oh-drawing-recordcmd.md)

[OH_Drawing_Array](capi-drawing-oh-drawing-array.md)

[OH_Filter](capi-effectkit-oh-filter.md)

[OH_NativeImage](capi-oh-nativeimage-oh-nativeimage.md)

[NativeWindow](capi-nativewindow-nativewindow.md)

[NativeWindowBuffer](capi-nativewindow-nativewindowbuffer.md)

[OH_NativeVSync](capi-nativevsync-oh-nativevsync.md)

[OHIPCParcel](capi-nativewindow-ohipcparcel.md)

[错误码](arkgraphics-arkts-errcode.md)

[色彩管理错误码](errorcode-colorspace-manager.md)

[图形绘制与显示错误码](errorcode-drawing.md)

[ArkGraphics 3D（方舟3D图形）](arkgraphics-3d-api.md)

[ArkTS API](arkgraphics-3d-arkts.md)

[@ohos.graphics.scene (ArkGraphics 3D模块)](js-apis-scene.md)

[graphics3d](graphics3d.md)

[Scene](js-apis-inner-scene.md)

[SceneNode](js-apis-inner-scene-nodes.md)

[SceneType](js-apis-inner-scene-types.md)

[SceneResource](js-apis-inner-scene-resources.md)

[ScenePostProcessSettings](js-apis-inner-scene-post-process-settings.md)

[Graphics Accelerate Kit（图形加速服务）](graphics-accelerate-api.md)

[ArkTS API](graphics-accelerate-arkts.md)

[assetDownloadManager（资源包下载管理）](graphics-accelerate-assetdownloadmanager.md)

[AssetAccelerationExtensionAbility（资源加速ExtensionAbility）](graphics-accelerate-extensionability.md)

[AssetAccelerationExtensionContext（资源加速ExtensionContext）](graphics-accelerate-extensioncontext.md)

[launchAcceleration（游戏启动加速）](graphics-accelerate-launchacceleration.md)

[ArkTS API错误码](graphics-accelerate-arkts-errorcode.md)

[C API](graphics_accelerate_c_api.md)

[模块](index.md)

[GraphicsAccelerate](_graphics_accelerate.md)

[头文件和结构体](total.md)

[头文件](files.md)

[abr_base.h](abr__base_8h.md)

[abr_gles.h](abr__gles_8h.md)

[frame_generation_base.h](frame__generation__base_8h.md)

[frame_generation_gles.h](frame__generation__gles_8h.md)

[frame_generation_vk.h](frame__generation__vk_8h.md)

[opengtx_base.h](opengtx__base_8h.md)

[结构体](annotated.md)

[ABR_CameraData](_a_b_r___camera_data.md)

[ABR_Vector3](_a_b_r___vector3.md)

[FG_AlgorithmModeInfo](_f_g___algorithm_mode_info.md)

[FG_ContextDescription_VK](_f_g___context_description___v_k.md)

[FG_Dimension2D](_f_g___dimension2_d.md)

[FG_DispatchDescription_GLES](_f_g___dispatch_description___g_l_e_s.md)

[FG_DispatchDescription_VK](_f_g___dispatch_description___v_k.md)

[FG_ImageFormat_VK](_f_g___image_format___v_k.md)

[FG_ImageInfo_VK](_f_g___image_info___v_k.md)

[FG_ImageSync_VK](_f_g___image_sync___v_k.md)

[FG_Mat4x4](_f_g___mat4x4.md)

[FG_ResolutionInfo](_f_g___resolution_info.md)

[FG_Vec3D](_f_g___vec3_d.md)

[FG_PerFrameExtendedCameraInfo](_f_g___per_frame_extended_camera_info.md)

[FG_IntegrationInfo](_f_g___intergration_info.md)

[OpenGTX_ConfigDescription](_open_g_t_x___config_description.md)

[OpenGTX_FrameRenderInfo](_open_g_t_x___frame_render_info.md)

[OpenGTX_GameSceneInfo](_open_g_t_x___game_scene_info.md)

[OpenGTX_NetworkInfo](_open_g_t_x___network_info.md)

[OpenGTX_NetworkLatency](_open_g_t_x___network_latency.md)

[OpenGTX_ResolutionValue](_open_g_t_x___resolution_value.md)

[OpenGTX_Vector3](_open_g_t_x___vector3.md)

[XEngine Kit（GPU加速引擎服务）](xengine-api.md)

[C API](xengine-c.md)

[模块](xengine-kit-index.md)

[XEngine](xengine-kit-xengine.md)

[头文件和结构体](xengine-kit-total.md)

[头文件](xengine-kit-files.md)

[xeg_extension_defs.h](xengine-kit-xeg-extension-defs-8h.md)

[xeg_gles_adaptive_vrs.h](xengine-kit-xeg-gles-adaptive-vrs-8h.md)

[xeg_gles_extension.h](xengine-kit-xeg-gles-extension-8h.md)

[xeg_gles_neural_upscale.h](xengine-kit-xeg-gles-neural-upscale-8h.md)

[xeg_gles_spatial_upscale.h](xengine-kit-xeg-gles-spatial-upscale-8h.md)

[xeg_vulkan_adaptive_vrs.h](xengine-kit-xeg-vulkan-adaptive-vrs-8h.md)

[xeg_vulkan_extension.h](xengine-kit-xeg-vulkan-extension-8h.md)

[xeg_vulkan_spatial_upscale.h](xengine-kit-xeg-vulkan-spatial-upscale-8h.md)

[xeg_vulkan_temporal_upscale.h](xengine-kit-xeg-vulkan-temporal-upscale-8h.md)

[结构体](xengine-kit-annotated.md)

[XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md)

[XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md)

[XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md)

[XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md)

[XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md)

[XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md)

[XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md)

应用服务

[Account Kit（华为账号服务）](account-api.md)

[ArkTS API](account-api-arkts.md)

[authentication (华为账号应用统一认证服务)](account-api-authentication.md)

[extendService (华为账号增强服务)](account-api-extendservice.md)

[shippingAddress (华为账号收货地址管理服务)](account-choose-address.md)

[minorsProtection (华为账号未成年人模式)](account-api-minorsprotection.md)

[invoiceAssistant (华为账号发票助手服务)](account-api-invoiceassistant.md)

[realName (华为账号实名认证服务)](account-api-realname.md)

[ArkTS组件](account-arkts-component.md)

[LoginPanel (华为账号Panel登录组件)](account-api-loginpanel.md)

[LoginWithHuaweiIDButton (华为账号Button登录组件)](account-api-huawei-id-button.md)

[loginComponentManager (华为账号登录组件管理)](account-api-component-manager.md)

[ArkTS错误码](account-api-error-code.md)

[REST API](account-api-rest.md)

[公共说明](account-api-common.md)

[开放接口调用凭证](account-api-obtain-token.md)

[概述](account-api-obtain-token-overview.md)

[获取用户级凭证](account-api-obtain-user-token.md)

[刷新用户级凭证](account-api-obtain-refresh-token.md)

[解析凭证](account-api-get-token-info.md)

[取消用户级凭证授权](account-api-obtain-revoke-token.md)

[获取应用级凭证](account-api-obtain-app-token.md)

[获取用户信息](account-api-get-user-info.md)

[概述](account-api-get-user-info-overview.md)

[一键登录获取华为账号绑定号码和UnionID/OpenID](account-api-get-user-info-quicklogin-by-code.md)

[获取华为账号用户信息-获取头像昵称](account-api-get-user-info-get-nickname-and-avatar.md)

[获取华为账号用户信息-获取手机号](account-api-get-user-info-get-phone.md)

[获取用户风险等级](account-api-getuserrisklevel.md)

[实名认证](account-api-realname-authentication.md)

[概述](account-api-realname-overview.md)

[获取实名信息](account-api-get-realname.md)

[实名信息校验](account-api-verify-realname.md)

[扩展能力](account-api-extend-function.md)

[通过OpenID获取UnionID](account-api-get-unionid.md)

[通过Authorization Code获取GroupUnionID](account-api-get-groupunionid-code.md)

[通过OpenID或UnionID获取GroupUnionID](account-api-get-groupunionid.md)

[获取验证ID Token的JWT公钥信息](account-rest-jwt-public-key.md)

[验证ID Token有效性](account-api-verify-id-token.md)

[获取OpenID Connect配置公开信息](account-rest-openid-configuration.md)

[附录](account-api-appendix.md)

[一键登录获取华为账号绑定号码和UnionID/OpenID（不推荐）](account-api-get-user-info-quicklogin-getid.md)

[REST API错误码](account-server-error-code.md)

[Ads Kit（广告服务）](ads-api.md)

[ArkTS API](ads-arkts.md)

[@ohos.advertising (广告服务框架)](js-apis-advertising.md)

[@ohos.identifier.oaid (开放匿名设备标识服务)](js-apis-oaid.md)

[@ohos.advertising.AdsServiceExtensionAbility(广告扩展服务)](js-apis-adsserviceextensionability.md)

[ArkTS组件](ads-comp.md)

[@ohos.advertising.AdComponent (广告展示组件)](js-apis-adcomponent.md)

[@ohos.advertising.AutoAdComponent (轮播广告展示组件)](js-apis-autoadcomponent.md)

[错误码](ads-arkts-errcode.md)

[广告服务框架错误码](errorcode-ads.md)

[开放匿名设备标识服务错误码](errorcode-oaid.md)

[AppGallery Kit（应用市场服务）](store-api.md)

[ArkTS API](store-arkts.md)

[moduleInstallManager (产品特性按需分发)](store-moduleinstallmanager.md)

[productViewManager (应用市场推荐)](store-productviewmanager.md)

[sceneManager （生态查询服务）](store-scenemanager.md)

[updateManager（更新功能）](store-updatemanager.md)

[attributionManager（应用归因服务）](store-attributionmanager.md)

[attributionTestManager（应用归因接入调试功能）](store-attributiontestmanager.md)

[privacyManager（隐私管理服务）](store-privacymanager.md)

[appInfoManager（应用元数据管理服务）](appgallery-appinfomanager.md)

[commentManager（应用评论服务）](appgallery-commentmanager.md)

[ArkTS API错误码](store-error-code.md)

[C API](store-c.md)

[模块](store-c-module.md)

[ModuleInstall](store-c-moduleinstall.md)

[头文件](store-c-h.md)

[module_install.h](store-c-module_install.md)

[REST API](store-rest.md)

[归因结果回传](store-rest-recive.md)

[App Linking Kit（应用链接服务）](app-linking-api.md)

[ArkTS API](applinking-arkts-api.md)

[deferredLink (延迟链接能力)](applinking-deferredlink-api.md)

[Calendar Kit（日历服务）](calendar-api.md)

[ArkTS API](calendar-arkts.md)

[@ohos.calendarManager (日程管理能力)](js-apis-calendarmanager.md)

[Call Service Kit（通话服务）](call-api.md)

[ArkTS API](call-arkts.md)

[voipCall (应用内通话管理)](call-voipcall.md)

[CallerInfoQueryExtensionAbility (来去电信息查询扩展Ability)](callservicekit-callerinfoquery-extension-ability.md)

[CallerInfoQueryExtensionContext (来去电信息查询扩展Context)](callservicekit-callerinfoquery-extension-context.md)

[ArkTS API错误码](call-error-code.md)

[Cloud Foundation Kit（云开发服务）](cloud-foundation-api.md)

[ArkTS API](cloudfoundation-arkts-api.md)

[cloudCommon (公共模块)](cloudfoundation-cloudcommon.md)

[cloudFunction (云函数模块)](cloudfoundation-cloudfunction.md)

[cloudStorage (云存储模块)](cloudfoundation-cloudstorage.md)

[cloudDatabase (云数据库模块)](cloudfoundation-clouddatabase.md)

[cloudResPrefetch（预加载模块）](cloudfoundation-cloudresprefetch.md)

[ArkTS错误码](cloudfoundation-arkts-error-code.md)

[Contacts Kit（联系人服务）](contacts.md)

[ArkTS API](contacts-arkts.md)

[@ohos.contact (联系人)](js-apis-contact.md)

[错误码](contacts-arkts-errcode.md)

[Contacts错误码](errorcode-contacts.md)

[Enterprise Space Kit（企业数字空间服务）](enterprise-space-api.md)

[ArkTS API](enterprisespace-arkts.md)

[spaceDataTransfer (空间数据传输)](enterprisespace-spacedatatransfer.md)

[spaceManager (空间管理)](enterprisespace-spacemanager.md)

[ArkTS API错误码](enterprisespace-error-code.md)

[File Manager Service Kit（文件管理服务）](file-manager-service-api.md)

[ArkTS API](filemanagerservice-arkts.md)

[fileManagerService](filemanagerservice-arkts-filemanagerservice.md)

[ArkTS API错误码](filemanagerservice-arkts-errorcode.md)

[图标格式说明](filemanagerservice-iconformat.md)

[Game Service Kit（游戏服务）](game-service-api.md)

[ArkTS API](gameservice-arkts.md)

[gamePlayer（基础游戏服务）](gameservice-gameplayer.md)

[gamePerformance (游戏场景感知)](gameservice-gameperformance.md)

[gameNearbyTransfer(游戏近场快传)](gameservice-nearbytransfer.md)

[ArkTS API错误码](gameservice-error-code.md)

[C API](gameservice-c.md)

[模块](gameservice-module.md)

[GamePerformance](gameservice_game_performance.md)

[头文件和结构体](gameservice-total.md)

[头文件](gameservice-files.md)

[game_performance.h](gameservice_game_performance_8h.md)

[C API错误码](gameservice-c-error-code.md)

[REST API](gameservice-rest.md)

[获取玩家标识](gameservice-getplayerinfo.md)

[转换ID](gameservice-convertid.md)

[批量转换teamPlayerId](gameservice-teamplayerid.md)

[解绑账号](gameservice-unbindplayer.md)

[解绑账号通知](gameservice-unbindplayer-notification.md)

[Health Service Kit（运动健康服务）](health-service-api.md)

[ArkTS API](health-api-arkts.md)

[healthStore(运动健康数据服务)](health-api-healthstore.md)

[healthService(运动健康联动服务)](health-api-healthservice.md)

[运动健康数据类型常量及模型定义](health-api-constants-and-models.md)

[healthDataTypes(运动健康数据类型常量)](health-api-healthdatatypes.md)

[healthFields(运动健康数据字段)](health-api-healthfields.md)

[healthModels(运动健康数据模型)](health-api-healthmodels.md)

[samplePointHelper(采样数据类型常量)](health-api-samplepointhelper.md)

[healthSequenceHelper(健康记录类型常量)](health-api-healthsequencehelper.md)

[exerciseSequenceHelper(锻炼记录类型常量)](health-api-exercisedequencehelper.md)

[ArkTS API错误码](health-api-error-code.md)

[IAP Kit（应用内支付服务）](iap-api.md)

[ArkTS API](iap-arkts.md)

[IAP](iap-iap.md)

[数据类型说明](iap-data-model.md)

[ArkTS API错误码](iap-error-code.md)

[REST API](iap-rest.md)

[公共说明](iap-rest-common-statement.md)

[生成服务端请求的token](iap-jwt-description.md)

[对返回结果验签](iap-verifying-signature.md)

[订单状态查询（消耗型/非消耗型/非续期订阅商品）](iap-query-order-status.md)

[订单确认发货（消耗型/非消耗型/非续期订阅商品）](iap-confirm-purchase-for-order.md)

[应用购买记录相关支付订单查询](iap-order-query.md)

[订阅状态查询](iap-query-subscription-status.md)

[订阅确认发货](iap-confirm-purchase-for-sub.md)

[延迟订阅续订日期](iap-date-delay-for-sub.md)

[根据交易号查询订单状态信息](iap-order-info-query-by-transaction-number.md)

[查询用户的历史购买记录](iap-order-info-query-by-order-history.md)

[服务端通知记录查询](iap-server-notifications-record-query.md)

[测试服务端通知](iap-server-notifications-test.md)

[生成优惠签名购买参数](iap-server-subscribe-offer-sign.md)

[服务端关键事件通知](iap-key-event-notifications.md)

[退款申请通知与处理](iap-server-refund-notify-and-handle.md)

[接收退款申请事件通知](iap-server-refund-receive-notify.md)

[返回退款审核结果](iap-server-refund-return-result.md)

[数据类型说明](iap-server-data-model.md)

[REST API错误码](iap-server-error-code.md)

[Live View Kit（实况窗服务）](live-view-api.md)

[ArkTS API](liveview-arkts.md)

[liveViewManager](liveveiw-liveviewmanager.md)

[LiveViewLockScreenExtensionAbility](liveview-lock-screen-ability.md)

[LiveViewLockScreenExtensionContext](liveview-lock-screen-context.md)

[ArkTS API错误码](liveview-error-code.md)

[Location Kit（位置服务）](location-api.md)

[ArkTS API](location-arkts.md)

[@ohos.geoLocationManager (位置服务)](js-apis-geolocationmanager.md)

[@ohos.app.ability.FenceExtensionAbility (FenceExtensionAbility)](js-apis-app-ability-fenceextensionability.md)

[@ohos.app.ability.FenceExtensionContext (FenceExtensionContext)](js-apis-app-ability-fenceextensioncontext.md)

[已停止维护的接口](location-arkts-dep.md)

[@ohos.geolocation (位置服务)](js-apis-geolocation.md)

[@system.geolocation (地理位置)](js-apis-system-location.md)

[C API](location-c.md)

[模块](location-module.md)

[Location](_location.md)

[头文件](location-headerfile.md)

[oh_location.h](oh__location_8h.md)

[oh_location_type.h](oh__location__type_8h.md)

[结构体](location-struct.md)

[Location_BasicInfo](_location___basic_info.md)

[错误码](location-arkts-errcode.md)

[位置服务错误码](errorcode-geolocationmanager.md)

[Map Kit（地图服务）](map-api.md)

[ArkTS API](map-arkts.md)

[map（地图显示功能）](map-map.md)

[mapCommon（地图属性模型）](map-common.md)

[navi（路径规划）](map-navi-api.md)

[petalMaps（拉起地图应用）](map-petal-maps.md)

[sceneMap（场景化控件）](map-scenemap.md)

[site（地点搜索）](map-site.md)

[staticMap（静态图）](map-staticmap.md)

[ArkTS API错误码](map-errorcode.md)

[附录](map-appendix-api.md)

[POI类型值](map-poi.md)

[城市码及区划代码表](map-citycode.md)

[路径规划支持的国家/地区](map-navisupported.md)

[ArkTS组件](map-arkts-component.md)

[MapComponent（地图组件）](map-mapcomponent.md)

[Notification Kit（用户通知服务）](notification-api.md)

[ArkTS API](notification-arkts.md)

[@ohos.notificationManager (NotificationManager模块)](js-apis-notificationmanager.md)

[notification](notification.md)

[NotificationActionButton](s-apis-inner-notification-notificationactionbutton.md)

[NotificationCommonDef](js-apis-inner-notification-notificationcommondef.md)

[NotificationContent](js-apis-inner-notification-notificationcontent.md)

[NotificationFlags](js-apis-inner-notification-notificationflags.md)

[NotificationRequest](js-apis-inner-notification-notificationrequest.md)

[NotificationSlot](js-apis-inner-notification-notificationslot.md)

[NotificationTemplate](js-apis-inner-notification-notificationtemplate.md)

[NotificationUserInput](js-apis-inner-notification-notificationuserinput.md)

[已停止维护的接口](notification-arkts-dep.md)

[@ohos.notification (Notification模块)](js-apis-notification.md)

[@system.notification (通知消息)](js-apis-system-notification.md)

[C API](notification-c.md)

[模块](notification-module.md)

[NOTIFICATION](capi-notification.md)

[头文件](notification-struct.md)

[notification.h](capi-notification-h.md)

[错误码](notification-arkts-errcode.md)

[通知错误码](errorcode-notification.md)

[Payment Kit（鸿蒙支付服务）](payment-api.md)

[ArkTS API](payment-arkts.md)

[paymentService (鸿蒙支付服务)](payment-paymentservice.md)

[realNameService(身份验证服务)](payment-realnameservice.md)

[ecnyPaymentService (数字人民币服务)](payment-digitalcnyservice.md)

[thirdPaymentService(三方支付服务)](payment-third-payment-service.md)

[ArkTS API错误码](payment-error-code.md)

[REST API](payment-rest.md)

[公共说明](payment-rest-overview.md)

[直连商户](payment-merc.md)

[基础支付](payment-pay.md)

[预下单](payment-prepay.md)

[支付结果回调通知](payment-pay-notify.md)

[查询支付订单](payment-query-order.md)

[通过sysTransOrderNo查询订单信息](payment-sys-query-order.md)

[通过mercOrderNo查询订单信息](payment-merc-query-order.md)

[申请退款](payment-service--refund.md)

[退款结果回调通知](payment-refund-notify.md)

[查询退款订单](payment-query-refund.md)

[通过sysRefundOrderNo查询退款订单信息](payment-sys-query-refund.md)

[通过mercRefundOrderNo查询退款订单信息](payment-merc-query-refund.md)

[支付并签约](payment-pay-and-sign-api.md)

[预下单](payment-pas-prepay.md)

[支付结果回调通知](payment-pas-pay-notify.md)

[查询支付订单](payment-pas-query-order.md)

[通过sysTransOrderNo查询订单信息](payment-pas-sys-query-order.md)

[通过mercOrderNo查询订单信息](payment-pas-merc-query-order.md)

[申请退款](payment-pas--refund.md)

[退款结果回调通知](payment-pas-refund-notify.md)

[查询退款订单](payment-pas-query-refund.md)

[通过sysRefundOrderNo查询退款订单信息](payment-pas-sys-query-refund.md)

[通过mercRefundOrderNo查询退款订单信息](payment-pas-merc-query-refund.md)

[签约结果回调通知](payment-pas-withhold-sign-notify.md)

[查询签约订单](payment-pas-sign-query.md)

[通过mercContractCode查询签约订单信息](payment-pas-withhold-query-contractcode.md)

[通过contractId查询签约订单信息](payment-pas-withhold-query-contractid.md)

[申请解约](payment-pas-withhold-unsign.md)

[解约结果回调通知](payment-pas-withhold-unsign-notify.md)

[签约代扣](payment-withhold.md)

[预签约](payment-withhold-presign.md)

[签约结果回调通知](payment-withhold-sign-notify.md)

[申请免密代扣](payment-withhold-apply.md)

[代扣结果回调通知](payment-withhold-notify.md)

[查询签约订单](payment-sign-query.md)

[通过mercContractCode查询签约订单信息](payment-withhold-query-contractcode.md)

[通过contractId查询签约订单信息](payment-withhold-query-contractid.md)

[查询代扣订单](payment-withhold-query.md)

[通过sysTransOrderNo查询订单信息](payment-withhold-query-sys-order.md)

[通过mercOrderNo查询订单信息](payment-withhold-query-merc-order.md)

[申请解约](payment-withhold-unsign.md)

[解约结果回调通知](payment-withhold-unsign-notify.md)

[申请退款](payment-withhold-refunds.md)

[退款结果回调通知](payment-withhold-refunds-notify.md)

[查询退款订单](payment-withhold-query-refunds.md)

[通过sysRefundOrderNo查询退款订单信息](payment-withhold-query-sys-refund-order.md)

[通过mercRefundOrderNo查询退款订单信息](payment-withhold-query-merc-refund-order.md)

[账单](payment-bill.md)

[查询对账单](payment-query-trade-bill.md)

[查询结算账单](payment-query-settle-bill.md)

[平台类商户/服务商](payment-agent-merc.md)

[基础支付](payment-partner-pay.md)

[预下单](payment-agent-prepay.md)

[支付结果回调通知](payment-agent-pay-notify.md)

[查询支付订单](payment-agent-query-order.md)

[通过sysTransOrderNo查询订单信息](payment-agent-sys-query-order.md)

[通过mercOrderNo查询订单信息](payment-agent-merc-query-order.md)

[申请退款](payment-agent-refund.md)

[退款结果回调通知](payment-agent-refund-notify.md)

[查询退款订单](payment-agentmerc-query-refund.md)

[通过sysRefundOrderNo查询退款订单信息](payment-agent-sys-query-refund.md)

[通过mercRefundOrderNo查询退款订单信息](payment-agent-merc-query-refund.md)

[支付并签约](payment-partner-pay-and-sign.md)

[预下单](payment-partner-pas-prepay.md)

[支付结果回调通知](payment-partner-pas-pay-notify.md)

[查询支付订单](payment-partner-pas-query-order.md)

[通过sysTransOrderNo查询订单信息](payment-partner-pas-sys-query-order.md)

[通过mercOrderNo查询订单信息](payment-partner-pas-merc-query-order.md)

[申请退款](payment-partner-pas-refund.md)

[退款结果回调通知](payment-partner-pas-refund-notify.md)

[查询退款订单](payment-partner-pas-query-refund.md)

[通过sysRefundOrderNo查询退款订单信息](payment-partner-pas-sys-query-refund.md)

[通过mercRefundOrderNo查询退款订单信息](payment-partner-pas-merc-query-refund.md)

[签约结果回调通知](payment-partner-pas-sign-notify.md)

[查询签约订单](payment-partner-pas-sign-query.md)

[通过mercContractCode查询签约信息](payment-partner-pas-query-contractcode.md)

[通过contractId查询签约信息](payment-partner-pas-query-contractid.md)

[申请解约](payment-partner-pas-unsign.md)

[解约结果回调通知](payment-partner-pas-unsign-notify.md)

[签约代扣](payment-partner-withhold.md)

[预签约](payment-partner-withhold-presign.md)

[签约结果回调通知](payment-partner-withhold-sign-notify.md)

[申请免密代扣](payment-partner-withhold-apply.md)

[代扣结果回调通知](payment-partner-withhold-notify.md)

[查询签约订单](payment-partner-sign-query.md)

[通过mercContractCode查询签约信息](payment-partner-withhold-query-contractcode.md)

[通过contractId查询签约信息](payment-partner-withhold-query-contractid.md)

[查询代扣订单](payment-partner-withhold-query.md)

[通过sysTransOrderNo查询订单信息](payment-partner-withhold-query-sys-order.md)

[通过mercOrderNo查询订单信息](payment-partner-withhold-query-merc-order.md)

[申请解约](payment-partner-withhold-unsign.md)

[解约结果回调通知](payment-partner-withhold-unsign-notify.md)

[申请退款](payment-partner-withhold-refunds.md)

[退款结果回调通知](payment-partner-withhold-refunds-notify.md)

[查询退款订单](payment-partner-withhold-query-refunds.md)

[通过sysRefundOrderNo查询退款订单信息](payment-partner-withhold-query-sys-refund-order.md)

[通过mercRefundOrderNo查询退款订单信息](payment-partner-withhold-query-merc-refund-order.md)

[合单支付（仅支持平台类商户）](payment-partner-combined-pay.md)

[预下单](payment-partner-combined-app-prepay.md)

[合单支付结果回调通知](payment-partner-combined-notify.md)

[查询合单支付订单](payment-partner-combined-query-order.md)

[通过combinedSysTransOrderNo查询订单信息](payment-partner-combined-sys-query-order.md)

[通过combinedMercOrderNo查询订单信息](payment-partner-combined-merc-query-order.md)

[申请退款](payment-partner-combined-refund.md)

[退款结果回调通知](payment-partner-combined-refund-notify.md)

[查询退款订单](payment-partner-combined-query-refund.md)

[通过sysRefundOrderNo查询退款订单信息](payment-partner-combined-sys-query-refund.md)

[通过mercRefundOrderNo查询退款订单信息](payment-partner-combined-merc-query-refund.md)

[账单](payment-partner-bill.md)

[查询对账单](payment-partner-agent-query-trade-bill.md)

[查询结算账单](payment-partner-agent-query-settle-bill.md)

[通用接口](payment-api-common.md)

[获取应用级凭证](payment-api-common-get-app-token.md)

[实名信息验证与授权](payment-api-common-verifacation.md)

[实名信息预验证](payment-api-common-verification-preverify.md)

[实名信息验证结果查询](payment-api-common-verification-result.md)

[实名信息授权结果查询](payment-api-common-auth-result.md)

[人脸核身实人验证](payment-api-common-face-verifactaion.md)

[人脸核身实人预验证](payment-api-common-face-verifactaion-preverify.md)

[人脸核身实人验证结果查询](payment-api-common-face-verifactaion-result.md)

[REST API错误码](payment-error-code-rest.md)

[数据模型说明](payment-model.md)

[PDF Kit（PDF服务）](pdf-api.md)

[ArkTS API](pdf-arkts.md)

[pdfService（PDF服务）](pdf-arkts-pdfservice.md)

[pdfViewManager（PDF预览）](pdf-arkts-pdfviewmanage.md)

[ArkTS组件](pdf-arkts-conponent.md)

[PdfView（PDF预览组件）](pdf-arkts-pdfview-component.md)

[ArkTS API 错误码](pdf-error-code.md)

[Preview Kit（文件预览服务）](preview-api.md)

[ArkTS API](preview-api-reference.md)

[filePreview（文件预览）](preview-arkts.md)

[openFileBoost（文件打开加速）](preview-arkts-openfileboost-api.md)

[ArkTS API错误码](preview-arkts-errcode.md)

[C API](preview-c.md)

[模块](openfileboost-index.md)

[Preview](openfileboost_preview.md)

[头文件和结构体](openfileboost-total.md)

[头文件](openfileboost-files.md)

[open_file_boost.h](openfileboost-open__file__boost_8h.md)

[preview_kit.h](openfileboost-preview__kit_8h.md)

[Push Kit（推送服务）](push-api.md)

[ArkTS API](push-arkts.md)

[AAID（应用匿名标识符）](push-aaid-api.md)

[pushCommon（推送服务公共信息）](push-pushcommon.md)

[pushService（推送服务基础能力）](push-pushservice.md)

[RemoteNotificationExtensionAbility（通知扩展Ability）](push-remote-notification-extension-ability.md)

[RemoteNotificationExtensionContext（通知扩展Context）](push-remote-notification-extension-context.md)

[serviceNotification（服务通知）](push-servicenotification.md)

[VoIPExtensionAbility（应用内通话消息扩展Ability）](push-voip-ability.md)

[VoIPExtensionContext（应用内通话消息扩展Context）](push-voip-context.md)

[PushExtensionAbility（推送扩展Ability）](push-extension-ability.md)

[PushExtensionContext（推送扩展Context）](push-extension-context.md)

[RemoteLocationExtensionAbility（定位扩展Ability）](remote-location-ability.md)

[RemoteLocationExtensionContext（定位扩展Context）](remote-location-context.md)

[ArkTS API错误码](push-error-code.md)

[REST API](push-rest-api.md)

[图片风控](push-image-control.md)

[场景化消息](push-rest-api-scenes.md)

[功能介绍](push-scenariozed-api-intro.md)

[请求体结构说明](push-scenariozed-api-request-struct.md)

[请求体参数说明](push-scenariozed-api-request-param.md)

[响应参数](push-scenariozed-api-response.md)

[请求示例](push-scenariozed-api-request-example.md)

[消息频控](push-msg-freq-control.md)

[消息撤回](push-msg-revoke.md)

[消息回执](push-api-msg-receipt.md)

[服务通知](push-api-service-noti.md)

[服务动态](push-api-service-timeline.md)

[服务动态推送接口](push-api-service-timeline-send.md)

[服务动态参数说明](push-api-service-timeline-param.md)

[Reader Kit（阅读服务）](reader-api.md)

[ArkTS API](reader-arkts.md)

[bookParser（书籍解析能力）](reader-book-parser.md)

[readerCore（阅读核心能力）](reader-read-core.md)

[ArkTS组件](reader-api-component.md)

[ReadPageComponent（阅读页组件）](reader-api-readpagecomponent.md)

[ArkTS API错误码](reader-error-code.md)

[Scenario Fusion Kit（融合场景服务）](scenario-fusion-api.md)

[ArkTS API](scenario-fusion-arktsapi.md)

[atomicService（融合场景化API）](scenario-fusion-atomicservice.md)

[fileUriService（文件路径转换API）](scenario-fusion-fileuriresult.md)

[ArkTS API错误码](scenario-fusion-arkts-api-error-code.md)

[ArkTS组件](scenario-fusion-kit-arkts-components.md)

[FunctionalButton（Button组件）](scenario-fusion-functionalbutton.md)

[functionalButtonComponentManager(场景化融合Button组件管理)](scenario-fusion-functionalbuttoncomponentmanager.md)

[FunctionalInput（Input组件）](scenario-fusion-functionalinput.md)

[functionalInputComponentManager(场景化融合Input组件管理)](scenario-fusion-functionalinputcomponentmanager.md)

[ArkTS组件错误码](scenario-fusion-error-code.md)

[Screen Time Guard Kit（屏幕时间守护服务）](screen-time-guard-api.md)

[ArkTS API](screentimeguard-arkts.md)

[GuardService（屏幕时间守护服务）](screentimeguard-guardservice.md)

[AppPicker（应用选择页）](screentimeguard-app-picker.md)

[TimeGuardExtensionAbility（屏幕时间守护扩展Ability）](screentimeguard-timeguardextensionability.md)

[TimeGuardExtensionContext（屏幕时间守护扩展Context）](screentimeguard-timeguardextensioncontext.md)

[ArkTS API错误码](screentimeguard-error-code.md)

[Share Kit（分享服务）](share-api.md)

[ArkTS API](share-arkts.md)

[systemShare（分享）](share-system-share.md)

[harmonyShare（华为分享）](share-harmony-share.md)

[ArkTS API错误码](share-error-code.md)

[Wallet Kit（钱包服务）](wallet-api.md)

[ArkTS API参考](wallet-arkts.md)

[walletPass（Pass卡片能力）](wallet-walletpass.md)

[walletTransitCard（交通卡能力）](wallet-wallettransitcard.md)

[ArkTS API错误码](wallet-error-code.md)

[REST API参考](wallet-rest-api.md)

[公共说明](wallet-rest-api-introduction.md)

[公共接口](wallet-rest-api-public.md)

[数字车钥匙接口](wallet-rest-api-carkey.md)

[REST API错误码](wallet-rest-api-error-code.md)

[Weather Service Kit（天气服务）](weather-service-api.md)

[ArkTs API参考](weather-service-arkts.md)

[weatherService（天气数据服务）](weather-service-weatherservice.md)

[ArkTS API错误码](weather-service-error-code.md)

AI

[Agent Framework Kit（智能体框架服务）](harmony-agent-framework-api.md)

[ArkTS 组件](hmaf-arkts.md)

[FunctionComponent（功能组件）](hmaf-function-component.md)

[ArkTS API 错误码](hmaf-error-code.md)

[CANN Kit（CANN 服务）](cann-api.md)

[C API](hiai-foundation-c.md)

[模块](cannkit-index.md)

[CANN](cannkit.md)

[头文件和结构体](cannkit-total.md)

[头文件](cannkit-files.md)

[hiai_aipp_param.h](cannkit-hiai-aipp-param-8h.md)

[hiai_helper.h](cannkit-hiai-helper-8h.md)

[hiai_options.h](cannkit-hiai-options-8h.md)

[hiai_single_op.h](cannkit-hiai-single-op-8h.md)

[hiai_tensor.h](cannkit-hiai-tensor-8h.md)

[结构体](cannkit-structs.md)

[HiAISingleOpDescriptor_ConvolutionParam](cannkit-sopdesc-convparam.md)

[HiAI_SingleOpExecutorConvolutionParam](cannkit-sopexec-convparam.md)

[HiAI_SingleOpExecutorFusedConvolutionActivationParam](cannkit-sopexec-fusedconv-actparam.md)

[Core Speech Kit（基础语音服务）](core-speech-api.md)

[ArkTS API](core-speech-arkts.md)

[textToSpeech (文本转语音)](hms-ai-texttospeech.md)

[speechRecognizer (语音识别)](hms-ai-speechrecognizer.md)

[ArkTS API错误码](errorcode-corespeech.md)

[Core Vision Kit（基础视觉服务）](core-vision-api.md)

[ArkTS API](core-vision-arkts.md)

[textRecognition（文字识别）](core-vision-text-recognition-api.md)

[faceDetector（人脸检测）](core-vision-face-detector-api.md)

[faceComparator（人脸比对）](core-vision-facecomparator-api.md)

[subjectSegmentation（主体分割）](core-vision-subjectsegmentation-api.md)

[VisionBase（Core Vision Kit基类）](core-vision-vision-base-api.md)

[objectDetection（多目标识别）](core-vision-object-detection-api.md)

[skeletonDetection（骨骼点检测）](core-vision-skeleton-detection-api.md)

[ArkTS API错误码](core-vision-error-code.md)

[Intents Kit（意图框架服务）](intents-api.md)

[ArkTS API](intents-arkts-api.md)

[insightIntent](intents-arkts-api-insightintent.md)

[InsightIntentUIExtensionAbility (意图调用UI扩展能力)](intents-arkts-api-insightintent-uiextension.md)

[ArkTS API错误码](intents-arkts-api-errorcodes-insightintent.md)

[REST API](intents-rest-api.md)

[意图共享](intents-rest-api-intent-share.md)

[事件撤销](intents-rest-api-revoke-event.md)

[Natural Language Kit（自然语言理解服务）](natural-language-api.md)

[ArkTS API](natural-language-arkts.md)

[textProcessing（文本处理）](natural-language-text-processing-api.md)

[wordTag（词性）](natural-language-word-tag-api.md)

[jsonObject（实体的其他字段）](natural-language-json-object-api.md)

[ArkTS API错误码](natural-language-error-code.md)

[MindSpore Lite Kit（昇思推理框架服务）](mindspore-lite-api.md)

[ArkTS API](mindspore-lite-arkts.md)

[@ohos.ai.mindSporeLite (端侧AI框架)](js-apis-mindsporelite.md)

[C API](mindspore-lite-c.md)

[模块](mindspore-lite-module.md)

[MindSpore](capi-mindspore.md)

[头文件](mindspore-lite-headerfile.md)

[context.h](capi-context-h.md)

[data_type.h](capi-data-type-h.md)

[format.h](capi-format-h.md)

[model.h](capi-model-h.md)

[status.h](capi-status-h.md)

[tensor.h](capi-tensor-h.md)

[types.h](capi-types-h.md)

[结构体](mindspore-lite-struct.md)

[OH_AI_TensorHandleArray](capi-mindspore-oh-ai-tensorhandlearray.md)

[OH_AI_ShapeInfo](capi-mindspore-oh-ai-shapeinfo.md)

[OH_AI_CallBackParam](capi-mindspore-oh-ai-callbackparam.md)

[NNRTDeviceDesc](capi-mindspore-nnrtdevicedesc.md)

[OH_AI_ContextHandle](capi-mindspore-oh-ai-contexthandle.md)

[OH_AI_DeviceInfoHandle](capi-mindspore-oh-ai-deviceinfohandle.md)

[OH_AI_TensorHandle](capi-mindspore-oh-ai-tensorhandle.md)

[OH_AI_AllocatorHandle](capi-mindspore-oh-ai-allocatorhandle.md)

[OH_AI_ModelHandle](capi-mindspore-oh-ai-modelhandle.md)

[OH_AI_TrainCfgHandle](capi-mindspore-oh-ai-traincfghandle.md)

[Neural Network Runtime Kit（Neural Network运行时服务）](neural-network-runtime-api.md)

[C API](neural-network-runtime-c.md)

[模块](neural-network-runtime-module.md)

[NeuralNetworkRuntime](capi-neuralnetworkruntime.md)

[头文件](neural-network-runtime-headerfile.md)

[neural_network_core.h](capi-neural-network-core-h.md)

[neural_network_runtime.h](capi-neural-network-runtime-h.md)

[neural_network_runtime_type.h](capi-neural-network-runtime-type-h.md)

[结构体](neural-network-runtime-struct.md)

[OH_NN_UInt32Array](capi-neuralnetworkruntime-oh-nn-uint32array.md)

[OH_NN_QuantParam](capi-neuralnetworkruntime-oh-nn-quantparam.md)

[OH_NN_Tensor](capi-neuralnetworkruntime-oh-nn-tensor.md)

[OH_NN_Memory](capi-neuralnetworkruntime-oh-nn-memory.md)

[OH_NNModel](capi-neuralnetworkruntime-oh-nnmodel.md)

[OH_NNCompilation](capi-neuralnetworkruntime-oh-nncompilation.md)

[OH_NNExecutor](capi-neuralnetworkruntime-oh-nnexecutor.md)

[NN_QuantParam](capi-neuralnetworkruntime-nn-quantparam.md)

[NN_TensorDesc](capi-neuralnetworkruntime-nn-tensordesc.md)

[NN_Tensor](capi-neuralnetworkruntime-nn-tensor.md)

[Speech Kit（场景化语音服务）](speech-api.md)

[ArkTS API](speech-arkts.md)

[TextReader（朗读控件）](speech-textreader-api.md)

[ReadStateCode (播报状态)](speech-readstatecode.md)

[WindowManager (窗口管理)](speech-windowmanager.md)

[ArkTS组件](speech-arkts-component.md)

[TextReaderIcon (朗读听筒图标)](speech-textreadericon.md)

[AICaptionComponent (AI字幕组件)](speech-aicaptioncomponent.md)

[ArkTS API错误码](speech-errorcode.md)

[Vision Kit（场景化视觉服务）](vision-api.md)

[ArkTS API](vision-arkts.md)

[interactiveLiveness（人脸活体检测）](vision-interactive-liveness.md)

[visionImageAnalyzer（AI识图控件）](vision-image-analyzer.md)

[ArkTS 组件](vision-component.md)

[CardRecognition（卡证识别控件）](vision-card-recognition.md)

[DocumentScanner（文档扫描控件）](vision-document-scanner.md)

[ArkTS API错误码](vision-error-code.md)

公共基础能力

[ArkTS API](common-basic-arkts.md)

[Console (控制台)](js-apis-logs.md)

[loadNativeModule (同步动态加载系统库接口)](js-apis-common-load-native-module.md)

[SysCap (系统能力)](js-apis-syscap.md)

[Timer (定时器)](js-apis-timer.md)

[C API](common-basic-c.md)

[模块](common-basic-module.md)

[Init](init.md)

[memory](capi-memory.md)

[JSVM](capi-jsvm.md)

[头文件](common-basic-headerfile.md)

[syscap_ndk.h](syscap__ndk_8h.md)

[purgeable_memory.h](capi-purgeable-memory-h.md)

[jsvm.h](capi-jsvm-h.md)

[jsvm_types.h](capi-jsvm-types-h.md)

[结构体](common-basic-struct.md)

[JSVM_CallbackStruct](capi-jsvm-jsvm-callbackstruct.md)

[JSVM_HeapStatistics](capi-jsvm-jsvm-heapstatistics.md)

[JSVM_InitOptions](capi-jsvm-jsvm-initoptions.md)

[JSVM_CreateVMOptions](capi-jsvm-jsvm-createvmoptions.md)

[JSVM_VMInfo](capi-jsvm-jsvm-vminfo.md)

[JSVM_PropertyDescriptor](capi-jsvm-jsvm-propertydescriptor.md)

[JSVM_ExtendedErrorInfo](capi-jsvm-jsvm-extendederrorinfo.md)

[JSVM_TypeTag](capi-jsvm-jsvm-typetag.md)

[JSVM_PropertyHandlerConfigurationStruct](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md)

[JSVM_ScriptOrigin](capi-jsvm-jsvm-scriptorigin.md)

[JSVM_PropertyHandler](capi-jsvm-jsvm-propertyhandler.md)

[JSVM_DefineClassOptions](capi-jsvm-jsvm-defineclassoptions.md)

[JSVM_VM__\*](capi-jsvm-jsvm-vm--8h.md)

[JSVM_VMScope__\*](capi-jsvm-jsvm-vmscope--8h.md)

[JSVM_EnvScope__\*](capi-jsvm-jsvm-envscope--8h.md)

[JSVM_Script__\*](capi-jsvm-jsvm-script--8h.md)

[JSVM_Env__\*](capi-jsvm-jsvm-env--8h.md)

[JSVM_CpuProfiler__\*](capi-jsvm-jsvm-cpuprofiler--8h.md)

[JSVM_Value__\*](capi-jsvm-jsvm-value--8h.md)

[JSVM_Data__\*](capi-jsvm-jsvm-data--8h.md)

[JSVM_Ref__\*](capi-jsvm-jsvm-ref--8h.md)

[JSVM_HandleScope__\*](capi-jsvm-jsvm-handlescope--8h.md)

[JSVM_EscapableHandleScope__\*](capi-jsvm-jsvm-escapablehandlescope--8h.md)

[JSVM_CallbackInfo__\*](capi-jsvm-jsvm-callbackinfo--8h.md)

[JSVM_Deferred__\*](capi-jsvm-jsvm-deferred--8h.md)

[JSVM_CallbackStruct\*](capi-jsvm-jsvm-callbackstruct8h.md)

[JSVM_PropertyHandlerConfigurationStruct\*](api-jsvm-jsvm-propertyhandlerconfigurationstruct8h.md)

[PurgMem](capi-memory-purgmem.md)

标准库

[libc标准库](musl.md)

[标准C++库](cpp.md)

[Node-API](napi.md)

[libuv](libuv.md)

[OpenSL ES](opensles.md)

[OpenGL](opengl.md)

[OpenGL ES](opengles.md)

[EGL](egl.md)

[ICU4C](icu4c.md)

[zlib](zlib.md)

[Vulkan](vulkan-guide.md)

[Vulkan开发指导](vulkan-guidelines.md)

[Vulkan支持能力](vulkan.md)

[Vulkan扩展能力](vulkan-extensions.md)

[Vulkan](capi-vulkan.md)

[vulkan_ohos.h](capi-vulkan-ohos-h.md)

[VkSurfaceCreateInfoOHOS](capi-vulkan-vksurfacecreateinfoohos.md)

[VkNativeBufferUsageOHOS](capi-vulkan-vknativebufferusageohos.md)

[VkNativeBufferPropertiesOHOS](capi-vulkan-vknativebufferpropertiesohos.md)

[VkNativeBufferFormatPropertiesOHOS](capi-vulkan-vknativebufferformatpropertiesohos.md)

[VkImportNativeBufferInfoOHOS](capi-vulkan-vkimportnativebufferinfoohos.md)

[VkMemoryGetNativeBufferInfoOHOS](capi-vulkan-vkmemorygetnativebufferinfoohos.md)

[VkExternalFormatOHOS](capi-vulkan-vkexternalformatohos.md)

[NativeWindow](capi-vulkan-nativewindow.md)

[OH_NativeBuffer](capi-vulkan-oh-nativebuffer.md)

[HiTSS](hitss-api-ref.md)

[附录](appendixes.md)

[Native api中没有导出的符号列表](musl-peculiar-symbol.md)

[NDK涉及的musl libc接口使用限制的说明](nce-on-ndk-libc-interfaces-affected-by-permissions.md)

[Native api中导出的EGL符号列表](egl-symbol.md)

[Native api中导出的ICU4C符号列表](icu4c-symbol.md)

[Native api中导出的OpenGL ES 3.2符号列表](openglesv3-symbol.md)

[Native api中导出的OpenGL 3.0符号列表](opengl-symbol.md)

您当前正在浏览HarmonyOS最新文档，覆盖已发布的所有API版本，可在API参考中[筛选您使用的API版本](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/doc-updates#section1810915471038)。详细的版本配套关系请参考[版本说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-allversion)。

API参考系统[硬件](system-hardware-api.md)[Car Kit（车服务）](car-api.md)[ArkTS API](car-api-references.md)[附录](car-appendix.md)trafficLane

# trafficLane

更新时间: 2025-10-17 16:41

车道线映射关系。

| trafficLane（16进制) | 显示内容参考样式 | 含义 |
| --- | --- | --- |
| 0001 |  | 公交车道。 |
| 0002 |  | 未选中车道-公交车道。 |
| 0003 |  | 可变车道。 |
| 0004 |  | 未选中车道-可变车道。 |
| 0005 |  | 未划线车道。 |
| 0006 |  | 未选中车道-未划线车道。 |
| 0007 |  | 左转掉头车道。 |
| 0008 |  | 未选中车道-左转掉头车道。 |
| 0009 |  | 左转车道。 |
| 000A |  | 未选中车道-左转车道。 |
| 000B |  | 直行车道。 |
| 000C |  | 未选中车道-直行车道。 |
| 000D |  | 右转车道。 |
| 000E |  | 未选中车道-右转车道。 |
| 000F |  | 右转掉头车道。 |
| 0010 |  | 未选中车道-右转掉头车道。 |
| 0011 |  | 双向行驶车道。 |
| 0012 |  | 双向左转车道。 |
| 0013 |  | 双向右转车道。 |
| 0014 |  | 未选中车道-双向车道。 |
| 0015 |  | 左转直行双向行驶车道。 |
| 0016 |  | 左转直行双向直行车道。 |
| 0017 |  | 左转直行双向左转车道。 |
| 0018 |  | 未选中车道-左转直行双向行驶车道。 |
| 0019 |  | 右转直行双向行驶车道。 |
| 001A |  | 右转直行双向右转车道。 |
| 001B |  | 右转直行双向直行车道。 |
| 001C |  | 未选中车道-右转直行双向行驶车道。 |
| 001D |  | 左转掉头直行双向行驶车道。 |
| 001E |  | 左转掉头直行双向左转掉头车道。 |
| 001F |  | 左转掉头直行双向直行车道。 |
| 0020 |  | 未选中车道-左转掉头直行双向行驶车道。 |
| 0021 |  | 右转掉头直行双向行驶车道。 |
| 0022 |  | 右转掉头直行双向直行车道。 |
| 0023 |  | 右转掉头直行双向右转掉头车道。 |
| 0024 |  | 未选中车道-右转掉头直行双向行驶车道。 |
| 0025 |  | 左转掉头左转双向行驶车道。 |
| 0026 |  | 左转掉头左转双向左转掉头车道。 |
| 0027 |  | 左转掉头左转双向左转车道。 |
| 0028 |  | 未选中车道-左转掉头左转双向行驶车道。 |
| 0029 |  | 右转掉头右转双向行驶车道。 |
| 002A |  | 右转掉头右转双向右转车道。 |
| 002B |  | 右转掉头右转双向右转掉头车道。 |
| 002C |  | 未选中车道-右转掉头右转双向行驶车道。 |
| 002D |  | 右转掉头左转双向行驶车道。 |
| 002E |  | 右转掉头左转双向右转掉头车道。 |
| 002F |  | 右转掉头左转双向左转车道。 |
| 0030 |  | 未选中车道-右转掉头左转双向行驶车道。 |
| 0031 |  | 右转左转掉头双向行驶车道。 |
| 0032 |  | 右转左转掉头双向右转车道。 |
| 0033 |  | 右转左转掉头双向左转掉头车道。 |
| 0034 |  | 未选中车道-右转左转掉头双向行驶车道。 |
| 0035 |  | 左转直行右转三向行驶车道。 |
| 0036 |  | 左转直行右转三向直行车道。 |
| 0037 |  | 左转直行右转三向右转车道。 |
| 0038 |  | 左转直行右转三向左转车道。 |
| 0039 |  | 未选中车道-左转直行右转三向行驶车道。 |
| 003A |  | 左转掉头左转直行三向行驶车道。 |
| 003B |  | 左转掉头左转直行三向直行车道。 |
| 003C |  | 左转掉头左转直行三向左转车道。 |
| 003D |  | 左转掉头左转直行三向左转掉头车道。 |
| 003E |  | 未选中车道-左转掉头左转直行三向行驶车道。 |
| 003F |  | 左转掉头直行右转三向行驶车道。 |
| 0040 |  | 左转掉头直行右转三向左转掉头车道。 |
| 0041 |  | 左转掉头直行右转三向直行车道。 |
| 0042 |  | 左转掉头直行右转三向右转车道。 |
| 0043 |  | 未选中车道-左转掉头直行右转三向行驶车道。 |
| 0044 |  | 左转掉头左转右转三向行驶车道。 |
| 0045 |  | 左转掉头左转右转三向右转车道。 |
| 0046 |  | 左转掉头左转右转三向左转掉头车道。 |
| 0047 |  | 左转掉头左转右转三向左转车道。 |
| 0048 |  | 未选中车道-左转掉头左转右转三向行驶车道。 |
| 0049 |  | 左转掉头左转直行右转四向直行车道。 |
| 004A |  | 左转掉头左转直行右转四向左转车道。 |
| 004B |  | 左转掉头左转直行右转四向右转车道。 |
| 004C |  | 左转掉头左转直行右转四向左转掉头车道。 |
| 004D |  | 左转掉头左转直行右转四向行驶车道。 |
| 004E |  | 未选中车道-左转掉头左转直行右转四向行驶车道。 |
| 004F |  | 向右前方行驶车道。 |
| 0050 |  | 未选中车道-向右前方行驶车道。 |
| 0051 |  | 直行右前方行驶双向直行车道。 |
| 0052 |  | 直行右前方行驶双向右前方行驶车道。 |
| 0053 |  | 直行右前方行驶双向车道。 |
| 0054 |  | 未选中车道-直行右前方行驶双向车道。 |
| 0055 |  | 右前方行驶右转双向右前方行驶车道。 |
| 0056 |  | 右前方行驶右转双向右转车道。 |
| 0057 |  | 右前方行驶右转双向车道。 |
| 0058 |  | 未选中车道-右前方行驶右转双向车道。 |
| 0059 |  | 直行右前方行驶右转三向直行车道。 |
| 005A |  | 直行右前方行驶右转三向右前方行驶车道。 |
| 005B |  | 直行右前方行驶右转三向右转车道。 |
| 005C |  | 直行右前方行驶右转三向车道。 |
| 005D |  | 未选中车道-直行右前方行驶右转三向车道。 |
| 005E |  | 向右后方行驶车道。 |
| 005F |  | 未选中车道-向右后方行驶车道。 |
| 0060 |  | 直行右后方行驶双向直行车道。 |
| 0061 |  | 直行右后方行驶双向右后行驶车道。 |
| 0062 |  | 直行右后方行驶双向行驶车道。 |
| 0063 |  | 未选中车道-直行右后方行驶双向行驶车道。 |
| 0064 |  | 右前右后行驶双向右前方行驶车道。 |
| 0065 |  | 右前右后行驶双向右后方行驶车道。 |
| 0066 |  | 右前右后行驶双向行驶车道。 |
| 0067 |  | 未选中车道-右前右后行驶双向行驶车道。 |
| 0068 |  | 直行右前右后行驶三向直行车道。 |
| 0069 |  | 直行右前右后行驶三向右前行驶车道。 |
| 006A |  | 直行右前右后行驶三向右后行驶车道。 |
| 006B |  | 直行右前右后行驶三向行驶车道。 |
| 006C |  | 未选中车道-直行右前右后行驶三向行驶车道。 |
| 006D |  | 右转右后行驶双向右转车道。 |
| 006E |  | 右转右后行驶双向向右后行驶车道。 |
| 006F |  | 右转右后行驶双向行驶车道。 |
| 0070 |  | 未选中车道-右转右后行驶双向行驶车道。 |
| 0071 |  | 直行右转右后行驶三向直行车道。 |
| 0072 |  | 直行右转右后行驶三向右转车道。 |
| 0073 |  | 直行右转右后行驶三向右后行驶车道。 |
| 0074 |  | 直行右转右后行驶三向行驶车道。 |
| 0075 |  | 未选中车道-直行右转右后行驶三向行驶车道。 |
| 0076 |  | 直行右前右转右后四向直行车道。 |
| 0077 |  | 直行右前右转右后四向右前行驶车道。 |
| 0078 |  | 直行右前右转右后四向右转车道。 |
| 0079 |  | 直行右前右转右后四向右后行驶车道。 |
| 007A |  | 直行右前右转右后四向行驶车道。 |
| 007B |  | 未选中车道-直行右前右转右后四向行驶车道。 |
| 007C |  | 右前左转掉头双向右前行驶车道。 |
| 007D |  | 右前左转掉头双向左转掉头车道。 |
| 007E |  | 右前左转掉头双向行驶车道。 |
| 007F |  | 未选中车道-右前左转掉头双向行驶车道。 |
| 0080 |  | 左转掉头直行右前三向直行车道。 |
| 0081 |  | 左转掉头直行右前三向右前行驶车道。 |
| 0082 |  | 左转掉头直行右前三向左转掉头车道。 |
| 0083 |  | 左转掉头直行右前三向行驶车道。 |
| 0084 |  | 未选中车道-左转掉头直行右前三向行驶车道。 |
| 0085 |  | 左转掉头直行右后三向直行车道。 |
| 0086 |  | 左转掉头直行右后三向右后行驶车道。 |
| 0087 |  | 左转掉头直行右后三向左转掉头车道。 |
| 0088 |  | 左转掉头直行右后三向行驶车道。 |
| 0089 |  | 未选中车道-左转掉头直行右后三向行驶车道。 |
| 008A |  | 左转掉头直行右转右后四向直行车道。 |
| 008B |  | 左转掉头直行右转右后四向右转车道。 |
| 008C |  | 左转掉头直行右转右后四向右后行驶车道 |
| 008D |  | 左转掉头直行右转右后四向左转掉头车道。 |
| 008E |  | 左转掉头直行右转右后四向行驶车道。 |
| 008F |  | 未选中车道-左转掉头直行右转右后四向行驶车道。 |
| 0090 |  | 向左后行驶车道。 |
| 0091 |  | 未选中车道-向左后行驶车道。 |
| 0092 |  | 左后直行双向直行车道。 |
| 0093 |  | 左后直行双向左后行驶车道。 |
| 0094 |  | 左后直行双向行驶车道。 |
| 0095 |  | 未选中车道-左后直行双向行驶车道。 |
| 0096 |  | 左后右前双向右前行驶车道。 |
| 0097 |  | 左后右前双向左后行驶车道。 |
| 0098 |  | 左后右前双向行驶车道。 |
| 0099 |  | 未选中车道-左后右前双向行驶车道。 |
| 009A |  | 左后直行右前三向直行车道。 |
| 009B |  | 左后直行右前三向右前行驶车道。 |
| 009C |  | 左后直行右前三向左后行驶车道。 |
| 009D |  | 左后直行右前三向行驶车道。 |
| 009E |  | 未选中车道-左后直行右前三向行驶车道。 |
| 009F |  | 左后右转双向右转车道。 |
| 00A0 |  | 左后右转双向左后行驶车道。 |
| 00A1 |  | 左后右转双向行驶车道。 |
| 00A2 |  | 未选中车道-左后右转双向行驶车道。 |
| 00A3 |  | 左后直行右转三向直行车道。 |
| 00A4 |  | 左后直行右转三向右转车道。 |
| 00A5 |  | 左后直行右转三向左后行驶车道。 |
| 00A6 |  | 左后直行右转三向行驶车道。 |
| 00A7 |  | 未选中车道-左后直行右转三向行驶车道。 |
| 00A8 |  | 左后右后双向右后行驶车道。 |
| 00A9 |  | 左后右后双向左后行驶车道。 |
| 00AA |  | 左后右后双向行驶车道。 |
| 00AB |  | 未选中车道-左后右后双向行驶车道。 |
| 00AC |  | 左后直行右后三向直行车道。 |
| 00AD |  | 左后直行右后三向右后行驶车道。 |
| 00AE |  | 左后直行右后三向左后行驶车道。 |
| 00AF |  | 左后直行右后三向行驶车道。 |
| 00B0 |  | 未选中车道-左后直行右后三向行驶车道。 |
| 00B1 |  | 左后右前右后三向右前行驶车道。 |
| 00B2 |  | 左后右前右后三向右后行驶车道。 |
| 00B3 |  | 左后右前右后三向左后行驶车道。 |
| 00B4 |  | 左后右前右后三向行驶车道。 |
| 00B5 |  | 未选中车道-左后右前右后三向行驶车道。 |
| 00B6 |  | 左后右转右后三向右转车道。 |
| 00B7 |  | 左后右转右后三向右后行驶车道。 |
| 00B8 |  | 左后右转右后三向左后行驶车道。 |
| 00B9 |  | 左后右转右后三向行驶车道。 |
| 00BA |  | 未选中车道-左后右转右后三向行驶车道。 |
| 00BB |  | 左后车道左转掉头双向左转掉头车道。 |
| 00BC |  | 左后车道左转掉头双向左后行驶车道。 |
| 00BD |  | 左后车道左转掉头双向行驶车道。 |
| 00BE |  | 未选中车道-左后车道左转掉头双向行驶车道。 |
| 00BF |  | 直行左转掉头左后行驶三向直行车道。 |
| 00C0 |  | 直行左转掉头左后行驶三向左转掉头车道。 |
| 00C1 |  | 直行左转掉头左后行驶三向左后行驶车道。 |
| 00C2 |  | 直行左转掉头左后行驶三向行驶车道。 |
| 00C3 |  | 未选中车道-直行左转掉头左后行驶三向行驶车道。 |
| 00C4 |  | 直行左后行驶左后掉头右转四向直行车道。 |
| 00C5 |  | 直行左后行驶左后掉头右转四向右转车道。 |
| 00C6 |  | 直行左后行驶左后掉头右转四向左转掉头车道。 |
| 00C7 |  | 直行左后行驶左后掉头右转四向左后行驶车道。 |
| 00C8 |  | 直行左后行驶左后掉头右转四向行驶车道。 |
| 00C9 |  | 未选中车道-直行左后行驶左后掉头右转四向行驶车道。 |
| 00CA |  | 右前行驶左转双向右前行驶车道。 |
| 00CB |  | 右前行驶左转双向左转车道。 |
| 00CC |  | 右前行驶左转双向行驶车道。 |
| 00CD |  | 未选中车道-右前行驶左转双向行驶车道。 |
| 00CE |  | 左转直行右前行驶三向直行车道。 |
| 00CF |  | 左转直行右前行驶三向右前行驶车道。 |
| 00D0 |  | 左转直行右前行驶三向左转车道。 |
| 00D1 |  | 左转直行右前行驶三向行驶车道。 |
| 00D2 |  | 未选中车道-左转直行右前行驶三向行驶车道。 |
| 00D3 |  | 左转右前行驶右转三向右前行驶车道。 |
| 00D4 |  | 左转右前行驶右转三向右转车道。 |
| 00D5 |  | 左转右前行驶右转三向左转车道。 |
| 00D6 |  | 左转右前行驶右转三向行驶车道。 |
| 00D7 |  | 未选中车道-左转右前行驶右转三向行驶车道。 |
| 00D8 |  | 左转直行右前行驶右转四向直行车道。 |
| 00D9 |  | 左转直行右前行驶右转四向右前行驶车道。 |
| 00DA |  | 左转直行右前行驶右转四向右转车道。 |
| 00DB |  | 左转直行右前行驶右转四向左转车道。 |
| 00DC |  | 左转直行右前行驶右转四向行驶车道。 |
| 00DD |  | 未选中车道-左转直行右前行驶右转四向行驶车道。 |
| 00DE |  | 左转右后行驶双向右后行驶车道。 |
| 00DF |  | 左转右后行驶双向左转车道。 |
| 00E0 |  | 左转右后行驶双向行驶车道。 |
| 00E1 |  | 未选中车道-左转右后行驶双向行驶车道。 |
| 00E2 |  | 左转直行右后行驶三向直行车道。 |
| 00E3 |  | 左转直行右后行驶三向右后行驶车道。 |
| 00E4 |  | 左转直行右后行驶三向左转车道。 |
| 00E5 |  | 左转直行右后行驶三向行驶车道。 |
| 00E6 |  | 未选中车道-左转直行右后行驶三向行驶车道。 |
| 00E7 |  | 左转直行右前右后行驶四向直行车道。 |
| 00E8 |  | 左转直行右前右后行驶四向右前行驶车道。 |
| 00E9 |  | 左转直行右前右后行驶四向右后行驶车道。 |
| 00EA |  | 左转直行右前右后行驶四向左转车道。 |
| 00EB |  | 左转直行右前右后行驶四向行驶车道。 |
| 00EC |  | 未选中车道-左转直行右前右后行驶四向行驶车道。 |
| 00ED |  | 左转右转右后行驶三向右转车道。 |
| 00EE |  | 左转右转右后行驶三向右后行驶车道。 |
| 00EF |  | 左转右转右后行驶三向左转车道。 |
| 00F0 |  | 左转右转右后行驶三向行驶车道。 |
| 00F1 |  | 未选中车道-左转右转右后行驶三向行驶车道。 |
| 00F2 |  | 左转直行右转右后行驶四向直行车道。 |
| 00F3 |  | 左转直行右转右后行驶四向右转车道。 |
| 00F4 |  | 左转直行右转右后行驶四向右后行驶车道。 |
| 00F5 |  | 左转直行右转右后行驶四向左转车道。 |
| 00F6 |  | 左转直行右转右后行驶四向行驶车道。 |
| 00F7 |  | 未选中车道-左转直行右转右后行驶四向行驶车道。 |
| 00F8 |  | 左转掉头左转直行右后行驶四向直行车道。 |
| 00F9 |  | 左转掉头左转直行右后行驶四向右后行驶车道。 |
| 00FA |  | 左转掉头左转直行右后行驶四向左转掉头车道。 |
| 00FB |  | 左转掉头左转直行右后行驶四向左转车道。 |
| 00FC |  | 左转掉头左转直行右后行驶四向行驶车道。 |
| 00FD |  | 未选中车道-左转掉头左转直行右后行驶四向行驶车道。 |
| 00FE |  | 左后行驶左转双向左后行驶车道。 |
| 00FF |  | 左后行驶左转双向左转车道。 |
| 0100 |  | 左后行驶左转双向行驶车道。 |
| 0101 |  | 未选中车道-左后行驶左转双向行驶车道。 |
| 0102 |  | 左后行驶左转直行三向直行车道。 |
| 0103 |  | 左后行驶左转直行三向左后行驶车道。 |
| 0104 |  | 左后行驶左转直行三向左转车道。 |
| 0105 |  | 左后行驶左转直行三向行驶车道。 |
| 0106 |  | 未选中车道-左后行驶左转直行三向行驶车道。 |
| 0107 |  | 左后行驶左转直行右转四向直行车道。 |
| 0108 |  | 左后行驶左转直行右转四向右转车道。 |
| 0109 |  | 左后行驶左转直行右转四向左后行驶车道。 |
| 010A |  | 左后行驶左转直行右转四向左转车道。 |
| 010B |  | 左后行驶左转直行右转四向行驶车道。 |
| 010C |  | 未选中车道-左后行驶左转直行右转四向行驶车道。 |
| 010D |  | 左转掉头左后行驶左转直行四向直行车道。 |
| 010E |  | 左转掉头左后行驶左转直行四向左转掉头车道。 |
| 010F |  | 左转掉头左后行驶左转直行四向左后行驶车道。 |
| 0110 |  | 左转掉头左后行驶左转直行四向左转车道。 |
| 0111 |  | 左转掉头左后行驶左转直行四向行驶车道。 |
| 0112 |  | 未选中车道-左转掉头左后行驶左转直行四向行驶车道。 |
| 0113 |  | 左转掉头左后行驶左转直行右前行驶右转六向直行车道。 |
| 0114 |  | 左转掉头左后行驶左转直行右前行驶右转六向右前行驶车道。 |
| 0115 |  | 左转掉头左后行驶左转直行右前行驶右转六向右转车道。 |
| 0116 |  | 左转掉头左后行驶左转直行右前行驶右转六向左转掉头车道。 |
| 0117 |  | 左转掉头左后行驶左转直行右前行驶右转六向左后行驶车道。 |
| 0118 |  | 左转掉头左后行驶左转直行右前行驶右转六向左转车道。 |
| 0119 |  | 左转掉头左后行驶左转直行右前行驶右转六向行驶车道。 |
| 011A |  | 未选中车道-左转掉头左后行驶左转直行右前行驶右转六向行驶车道。 |
| 011B |  | 向左前行驶车道。 |
| 011C |  | 未选中车道-向左前行驶车道。 |
| 011D |  | 左前行驶直行双向直行车道。 |
| 011E |  | 左前行驶直行双向左前行驶车道。 |
| 011F |  | 左前行驶直行双向行驶车道。 |
| 0120 |  | 未选中车道-左前行驶直行双向行驶车道。 |
| 0121 |  | 左前右前行驶双向右前行驶车道。 |
| 0122 |  | 左前右前行驶双向左前行驶车道。 |
| 0123 |  | 左前右前行驶双向行驶车道。 |
| 0124 |  | 未选中车道-左前右前行驶双向行驶车道。 |
| 0125 |  | 左前行驶直行右前行驶三向直行车道。 |
| 0126 |  | 左前行驶直行右前行驶三向右前行驶车道。 |
| 0127 |  | 左前行驶直行右前行驶三向左前行驶车道。 |
| 0128 |  | 左前行驶直行右前行驶三向行驶车道。 |
| 0129 |  | 未选中车道-左前行驶直行右前行驶三向行驶车道。 |
| 012A |  | 左前行驶右转双向右转车道。 |
| 012B |  | 左前行驶右转双向左前行驶车道。 |
| 012C |  | 左前行驶右转双向行驶车道。 |
| 012D |  | 未选中车道-左前行驶右转双向行驶车道。 |
| 012E |  | 左前行驶直行右转三向直行车道。 |
| 012F |  | 左前行驶直行右转三向右转车道。 |
| 0130 |  | 左前行驶直行右转三向左前行驶车道。 |
| 0131 |  | 左前行驶直行右转三向行驶车道。 |
| 0132 |  | 未选中车道-左前行驶直行右转三向行驶车道。 |
| 0133 |  | 左前右前行驶右转三向右前行驶车道。 |
| 0134 |  | 左前右前行驶右转三向右转车道。 |
| 0135 |  | 左前右前行驶右转三向左前行驶车道。 |
| 0136 |  | 左前右前行驶右转三向行驶车道。 |
| 0137 |  | 未选中车道-左前右前行驶右转三向行驶车道。 |
| 0138 |  | 左前行驶直行右前行驶右转四向直行车道。 |
| 0139 |  | 左前行驶直行右前行驶右转四向右前行驶车道。 |
| 013A |  | 左前行驶直行右前行驶右转四向右转车道。 |
| 013B |  | 左前行驶直行右前行驶右转四向左前行驶车道。 |
| 013C |  | 左前行驶直行右前行驶右转四向行驶车道。 |
| 013D |  | 未选中车道-左前行驶直行右前行驶右转四向行驶车道。 |
| 013E |  | 左前行驶右后行驶双向右后行驶车道。 |
| 013F |  | 左前行驶右后行驶双向左前行驶车道。 |
| 0140 |  | 左前行驶右后行驶双向行驶车道。 |
| 0141 |  | 未选中车道-左前行驶右后行驶双向行驶车道。 |
| 0142 |  | 左前行驶直行右后行驶三向直行车道。 |
| 0143 |  | 左前行驶直行右后行驶三向右后行驶车道。 |
| 0144 |  | 左前行驶直行右后行驶三向左前行驶车道。 |
| 0145 |  | 左前行驶直行右后行驶三向行驶车道。 |
| 0146 |  | 未选中车道-左前行驶直行右后行驶三向行驶车道。 |
| 0147 |  | 左前行驶直行右前右后行驶四向直行车道。 |
| 0148 |  | 左前行驶直行右前右后行驶四向右前行驶车道。 |
| 0149 |  | 左前行驶直行右前右后行驶四向右后行驶车道。 |
| 014A |  | 左前行驶直行右前右后行驶四向左前行驶车道。 |
| 014B |  | 左前行驶直行右前右后行驶四向行驶车道。 |
| 014C |  | 未选中车道-左前行驶直行右前右后行驶四向行驶车道。 |
| 014D |  | 左前行驶直行右转右后行驶四向直行车道。 |
| 014E |  | 左前行驶直行右转右后行驶四向右转车道。 |
| 014F |  | 左前行驶直行右转右后行驶四向右后行驶车道。 |
| 0150 |  | 左前行驶直行右转右后行驶四向左前行驶车道。 |
| 0151 |  | 左前行驶直行右转右后行驶四向行驶车道。 |
| 0152 |  | 未选中车道-左前行驶直行右转右后行驶四向行驶车道。 |
| 0153 |  | 左转掉头左前行驶双向左转掉头车道。 |
| 0154 |  | 左转掉头左前行驶双向左前行驶车道。 |
| 0155 |  | 左转掉头左前行驶双向行驶车道。 |
| 0156 |  | 未选中车道-左转掉头左前行驶双向行驶车道。 |
| 0157 |  | 左转掉头左前行驶直行三向直行车道。 |
| 0158 |  | 左转掉头左前行驶直行三向左转掉头车道。 |
| 0159 |  | 左转掉头左前行驶直行三向左前行驶车道。 |
| 015A |  | 左转掉头左前行驶直行三向行驶车道。 |
| 015B |  | 未选中车道-左转掉头左前行驶直行三向行驶车道。 |
| 015C |  | 左转掉头左前行驶直行右前行驶四向直行车道。 |
| 015D |  | 左转掉头左前行驶直行右前行驶四向右前行驶车道。 |
| 015E |  | 左转掉头左前行驶直行右前行驶四向左转掉头车道。 |
| 015F |  | 左转掉头左前行驶直行右前行驶四向左前行驶车道。 |
| 0160 |  | 左转掉头左前行驶直行右前行驶四向行驶车道。 |
| 0161 |  | 未选中车道-左转掉头左前行驶直行右前行驶四向行驶车道。 |
| 0162 |  | 左转掉头左前行驶右转三向右转车道。 |
| 0163 |  | 左转掉头左前行驶右转三向左转掉头车道。 |
| 0164 |  | 左转掉头左前行驶右转三向左前行驶车道。 |
| 0165 |  | 左转掉头左前行驶右转三向行驶车道。 |
| 0166 |  | 未选中车道-左转掉头左前行驶右转三向行驶车道。 |
| 0167 |  | 左转掉头左前行驶直行右转四向直行车道。 |
| 0168 |  | 左转掉头左前行驶直行右转四向右转车道。 |
| 0169 |  | 左转掉头左前行驶直行右转四向左转掉头车道。 |
| 016A |  | 左转掉头左前行驶直行右转四向左前行驶车道。 |
| 016B |  | 左转掉头左前行驶直行右转四向行驶车道。 |
| 016C |  | 未选中车道-左转掉头左前行驶直行右转四向行驶车道。 |
| 016D |  | 左后左前行驶双向左后行驶车道。 |
| 016E |  | 左后左前行驶双向左前行驶车道。 |
| 016F |  | 左后左前行驶双向行驶车道。 |
| 0170 |  | 未选中车道-左后左前行驶双向行驶车道。 |
| 0171 |  | 左后左前行驶直行三向直行车道。 |
| 0172 |  | 左后左前行驶直行三向左后行驶车道。 |
| 0173 |  | 左后左前行驶直行三向左前行驶车道。 |
| 0174 |  | 左后左前行驶直行三向行驶车道。 |
| 0175 |  | 未选中车道-左后左前行驶直行三向行驶车道。 |
| 0176 |  | 左后左前行驶直行右转四向直行车道。 |
| 0177 |  | 左后左前行驶直行右转四向右转车道。 |
| 0178 |  | 左后左前行驶直行右转四向左后行驶车道。 |
| 0179 |  | 左后左前行驶直行右转四向左前行驶车道。 |
| 017A |  | 左后左前行驶直行右转四向行驶车道。 |
| 017B |  | 未选中车道-左后左前行驶直行右转四向行驶车道。 |
| 017C |  | 左后左前右后行驶三向右后行驶车道。 |
| 017D |  | 左后左前右后行驶三向左后行驶车道。 |
| 017E |  | 左后左前右后行驶三向左前行驶车道。 |
| 017F |  | 左后左前右后行驶三向行驶车道。 |
| 0180 |  | 未选中车道-左后左前右后行驶三向行驶车道。 |
| 0181 |  | 左后左前行驶直行右后行驶四向直行车道。 |
| 0182 |  | 左后左前行驶直行右后行驶四向右后行驶车道。 |
| 0183 |  | 左后左前行驶直行右后行驶四向左后行驶车道。 |
| 0184 |  | 左后左前行驶直行右后行驶四向左前行驶车道。 |
| 0185 |  | 左后左前行驶直行右后行驶四向行驶车道。 |
| 0186 |  | 未选中车道-左后左前行驶直行右后行驶四向行驶车道。 |
| 0187 |  | 左转掉头左后左前行驶直行四向直行车道。 |
| 0188 |  | 左转掉头左后左前行驶直行四向左转掉头车道。 |
| 0189 |  | 左转掉头左后左前行驶直行四向左后行驶车道。 |
| 018A |  | 左转掉头左后左前行驶直行四向左前行驶车道。 |
| 018B |  | 左转掉头左后左前行驶直行四向行驶车道。 |
| 018C |  | 未选中车道-左转掉头左后左前行驶直行四向行驶车道。 |
| 018D |  | 左转左前行驶双向左转车道。 |
| 018E |  | 左转左前行驶双向左前行驶车道。 |
| 018F |  | 左转左前行驶双向行驶车道。 |
| 0190 |  | 未选中车道-左转左前行驶双向行驶车道。 |
| 0191 |  | 左转左前行驶直行三向直行车道。 |
| 0192 |  | 左转左前行驶直行三向左转车道。 |
| 0193 |  | 左转左前行驶直行三向左前行驶车道。 |
| 0194 |  | 左转左前行驶直行三向行驶车道。 |
| 0195 |  | 未选中车道-左转左前行驶直行三向行驶车道。 |
| 0196 |  | 左转左前行驶直行右前行驶四向直行车道。 |
| 0197 |  | 左转左前行驶直行右前行驶四向右前行驶车道。 |
| 0198 |  | 左转左前行驶直行右前行驶四向左转车道。 |
| 0199 |  | 左转左前行驶直行右前行驶四向左前行驶车道。 |
| 019A |  | 左转左前行驶直行右前行驶四向行驶车道。 |
| 019B |  | 未选中车道-左转左前行驶直行右前行驶四向行驶车道。 |
| 019C |  | 左转左前行驶右转三向右转车道。 |
| 019D |  | 左转左前行驶右转三向左转车道。 |
| 019E |  | 左转左前行驶右转三向左前行驶车道。 |
| 019F |  | 左转左前行驶右转三向行驶车道。 |
| 01A0 |  | 未选中车道-左转左前行驶右转三向行驶车道。 |
| 01A1 |  | 左转左前行驶直行右转四向直行车道。 |
| 01A2 |  | 左转左前行驶直行右转四向右转车道。 |
| 01A3 |  | 左转左前行驶直行右转四向左转车道。 |
| 01A4 |  | 左转左前行驶直行右转四向左前行驶车道。 |
| 01A5 |  | 左转左前行驶直行右转四向行驶车道。 |
| 01A6 |  | 未选中车道-左转左前行驶直行右转四向行驶车道。 |
| 01A7 |  | 左转左前行驶右前行驶右转四向右前行驶车道。 |
| 01A8 |  | 左转左前行驶右前行驶右转四向右转车道。 |
| 01A9 |  | 左转左前行驶右前行驶右转四向左转车道。 |
| 01AA |  | 左转左前行驶右前行驶右转四向左前行驶车道。 |
| 01AB |  | 左转左前行驶右前行驶右转四向行驶车道。 |
| 01AC |  | 未选中车道-左转左前行驶右前行驶右转四向行驶车道。 |
| 01AD |  | 左转左前行驶直行右后行驶四向直行车道。 |
| 01AE |  | 左转左前行驶直行右后行驶四向右后行驶车道。 |
| 01AF |  | 左转左前行驶直行右后行驶四向左转车道。 |
| 01B0 |  | 左转左前行驶直行右后行驶四向左前行驶车道。 |
| 01B1 |  | 左转左前行驶直行右后行驶四向行驶车道。 |
| 01B2 |  | 未选中车道-左转左前行驶直行右后行驶四向行驶车道。 |
| 01B3 |  | 左转左前行驶直行右转右后行驶五向直行车道。 |
| 01B4 |  | 左转左前行驶直行右转右后行驶五向右转车道。 |
| 01B5 |  | 左转左前行驶直行右转右后行驶五向右后行驶车道。 |
| 01B6 |  | 左转左前行驶直行右转右后行驶五向左转车道。 |
| 01B7 |  | 左转左前行驶直行右转右后行驶五向左前行驶车道。 |
| 01B8 |  | 左转左前行驶直行右转右后行驶五向行驶车道。 |
| 01B9 |  | 未选中车道-左转左前行驶直行右转右后行驶五向行驶车道。 |
| 01BA |  | 左转掉头左转左前行驶三向左转掉头车道。 |
| 01BB |  | 左转掉头左转左前行驶三向左转车道。 |
| 01BC |  | 左转掉头左转左前行驶三向左前行驶车道。 |
| 01BD |  | 左转掉头左转左前行驶三向行驶车道。 |
| 01BE |  | 未选中车道-左转掉头左转左前行驶三向行驶车道。 |
| 01BF |  | 左转掉头左转左前行驶直行四向直行车道。 |
| 01C0 |  | 左转掉头左转左前行驶直行四向左转掉头车道。 |
| 01C1 |  | 左转掉头左转左前行驶直行四向左转车道。 |
| 01C2 |  | 左转掉头左转左前行驶直行四向左前行驶车道。 |
| 01C3 |  | 左转掉头左转左前行驶直行四向行驶车道。 |
| 01C4 |  | 未选中车道-左转掉头左转左前行驶直行四向行驶车道。 |
| 01C5 |  | 左后行驶左转左前行驶直行四向直行车道。 |
| 01C6 |  | 左后行驶左转左前行驶直行四向左后行驶车道。 |
| 01C7 |  | 左后行驶左转左前行驶直行四向左转车道。 |
| 01C8 |  | 左后行驶左转左前行驶直行四向左前行驶车道。 |
| 01C9 |  | 左后行驶左转左前行驶直行四向行驶车道。 |
| 01CA |  | 未选中车道-左后行驶左转左前行驶直行四向行驶车道。 |
| 01CB |  | 左转掉头左后行驶左转左前行驶直行五向直行车道。 |
| 01CC |  | 左转掉头左后行驶左转左前行驶直行五向左转掉头车道。 |
| 01CD |  | 左转掉头左后行驶左转左前行驶直行五向左后行驶车道。 |
| 01CE |  | 左转掉头左后行驶左转左前行驶直行五向左转车道。 |
| 01CF |  | 左转掉头左后行驶左转左前行驶直行五向左前行驶车道。 |
| 01D0 |  | 左转掉头左后行驶左转左前行驶直行五向行驶车道。 |
| 01D1 |  | 未选中车道-左转掉头左后行驶左转左前行驶直行五向行驶车道。 |
| 01D2 |  | 右前行驶右转掉头双向右前行驶车道。 |
| 01D3 |  | 右前行驶右转掉头双向右转掉头车道。 |
| 01D4 |  | 右前行驶右转掉头双向行驶车道。 |
| 01D5 |  | 未选中车道-右前行驶右转掉头双向行驶车道。 |
| 01D6 |  | 直行右前行驶右转掉头三向直行车道。 |
| 01D7 |  | 直行右前行驶右转掉头三向右前行驶车道。 |
| 01D8 |  | 直行右前行驶右转掉头三向右转掉头车道。 |
| 01D9 |  | 直行右前行驶右转掉头三向行驶车道。 |
| 01DA |  | 未选中车道-直行右前行驶右转掉头三向行驶车道。 |
| 01DB |  | 直行右转右转掉头三向直行车道。 |
| 01DC |  | 直行右转右转掉头三向右转车道。 |
| 01DD |  | 直行右转右转掉头三向右转掉头车道。 |
| 01DE |  | 直行右转右转掉头三向行驶车道。 |
| 01DF |  | 未选中车道-直行右转右转掉头三向行驶车道。 |
| 01E0 |  | 左转直行右转掉头三向直行车道。 |
| 01E1 |  | 左转直行右转掉头三向左转车道。 |
| 01E2 |  | 左转直行右转掉头三向右转掉头车道。 |
| 01E3 |  | 左转直行右转掉头三向行驶车道。 |
| 01E4 |  | 未选中车道-左转直行右转掉头三向行驶车道。 |
| 01E5 |  | 左前行驶直行右转掉头三向直行车道。 |
| 01E6 |  | 左前行驶直行右转掉头三向左前行驶车道。 |
| 01E7 |  | 左前行驶直行右转掉头三向右转掉头车道。 |
| 01E8 |  | 左前行驶直行右转掉头三向行驶车道。 |
| 01E9 |  | 未选中车道-左前行驶直行右转掉头三向行驶车道。 |
| 01EA |  | 潮汐车道。 |
| 03E7 | - | 无效值。 |

[naviTurnMode](car-appendix-naviturnmode.md "naviTurnMode")

[Driver Development Kit（驱动开发服务）](driver-development-api.md "Driver Development Kit（驱动开发服务）")

相关推荐

*文档*[APP备案补充指引](https://developer.huawei.com/consumer/cn/doc/app/50130-FAQ "APP备案补充指引")

*文档*[应用开发导读](../harmonyos-guides/application-dev-guide.md "应用开发导读")

*文档*[所有HarmonyOS版本](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-allversion "所有HarmonyOS版本")

*文档*[华为推送服务使用协议](https://developer.huawei.com/consumer/cn/doc/app/20213 "华为推送服务使用协议")

*文档*[bm工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bm-tool "bm工具")

*文档*[ArkTS语言介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/introduction-to-arkts "ArkTS语言介绍")

*考试认证*[HarmonyOS 应用开发者基础认证](https://developer.huawei.com/consumer/cn/training/dev-cert-detail/101666948302721398 "HarmonyOS 应用开发者基础认证")

*Codelabs*[开发入门：Hello World](https://developer.huawei.com/consumer/cn/codelabsPortal/carddetails/tutorials_Next-HelloWorld "开发入门：Hello World")

*视频课程*[HarmonyOS介绍](https://developer.huawei.com/consumer/cn/training/course/introduction/C101717496599725471 "HarmonyOS介绍")

*考试认证*[HarmonyOS 应用开发者高级认证](https://developer.huawei.com/consumer/cn/training/dev-cert-detail/101684223987951077 "HarmonyOS 应用开发者高级认证")

意见反馈

以上内容对您是否有帮助？

意见反馈

如果您有其他疑问，您也可以通过开发者社区问答频道来和我们联系探讨。

[社区提问](https://developer.huawei.com/consumer/cn/forum/)[智能客服提问](https://developer.huawei.com/consumer/cn/customerService/#/bot-dev-top/faq-top/faq-talk-top)

简体中文

- ![](https://developer.huawei.com/images/foot/1xinlang.png)
- ![](https://developer.huawei.com/images/foot/2bz.png)
- ![](https://developer.huawei.com/images/foot/3wx.png)

  ![](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/assets/images/head/hua_wei_kai_fa_zhe_lian_meng_fu_wu_wei_xin_er_wei_ma_fu_ben_0.jpg)

  微信公众号
- ![](https://developer.huawei.com/images/foot/4app.png)

  ![](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/assets/images/head/APPerweima.png)

  下载APP
- ![](https://developer.huawei.com/images/foot/5luntan.png)
- ![](https://developer.huawei.com/images/foot/6youxiang.png)

华为开发者联盟 版权所有 ©2025

[使用条款](https://developer.huawei.com/consumer/cn/devservice/use)

[华为开发者联盟用户协议](https://developer.huawei.com/consumer/cn/doc/start/useragreement-0000001494912825)

[关于华为开发者联盟与隐私的声明](https://developer.huawei.com/consumer/cn/devservice/term)

[cookies](https://consumer.huawei.com/cn/legal/cookie-policy/)

[开源软件声明](https://developer.huawei.com/consumer/cn/opensource/)

在 API参考 中进行搜索

只在 系统 中搜索只搜索章节标题

请输入您想要搜索的关键词

- 智能客服

  你问我答，随时在线为你解决问题

- 合作咨询

  我们的专家服务团队将竭诚为您提供专业的合作咨询服务

- 解决方案

  精准高效的一站式服务支持，助力开发者商业成功
