---
title: AbilityBase-模块-C API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-abilitybase
generated: '2025-10-18 01:32:29'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

作为Ability Kit的基础定义模块，AbilityBase提供了组件启动参数[Want](capi-want-h.md)的定义与接口，可以用于应用组件间的信息传递。

**系统能力：** SystemCapability.Ability.AbilityBase

**起始版本：** 15

## 文件汇总

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [ability_base_common.h](capi-ability-base-common-h.md) | 声明AbilityBase定义的相关错误码。 |
| [want.h](capi-want-h.md) | Want是对象间信息传递的载体, 可以用于应用组件间的信息传递。 Want的使用场景之一是作为startAbility的参数, 其包含了指定的启动目标, 以及启动时需携带的相关数据, 如bundleName和abilityName字段分别指明目标Ability所在应用的Bundle名称以及对应包内的Ability名称。当Ability A需要启动Ability B并传入一些数据时, 可使用Want作为载体将这些数据传递给Ability B。 |
