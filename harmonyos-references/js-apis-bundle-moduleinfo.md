---
title: ModuleInfo-bundle-已停止维护的接口-ArkTS API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-bundle-moduleinfo
generated: '2025-10-18 01:29:45'
---

应用程序的模块信息。

说明

本模块首批接口从API version 7 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

从API Version 9开始，该模块不再维护，建议使用[bundleManager-HapModuleInfo](js-apis-bundlemanager-hapmoduleinfo.md)替代。

## ModuleInfo(deprecated)

支持设备PhonePC/2in1TabletWearable

从API version 9开始不再维护，建议使用[bundleManager-HapModuleInfo](js-apis-bundlemanager-hapmoduleinfo.md#hapmoduleinfo-1)替代。

**系统能力：** SystemCapability.BundleManager.BundleFramework

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| moduleName | string | 是 | 否 | 模块名称。 |
| moduleSourceDir | string | 是 | 否 | 安装目录。不能拼接路径访问资源文件，请使用[资源管理接口](js-apis-resource-manager.md)访问资源。 |
