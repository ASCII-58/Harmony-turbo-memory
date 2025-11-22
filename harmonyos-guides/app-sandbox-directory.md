---
title: 应用沙箱目录-应用文件-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-sandbox-directory
generated: '2025-10-18 19:14:24'
---

- 禁止直接使用上图中四级目录之前的目录名组成的路径字符串，否则可能导致后续应用版本因应用文件路径变化导致不兼容问题。
- 应通过Context属性获取应用文件路径，包括但不限于上图中绿色背景的路径。 Context上下文获取及上述应用文件路径的获取，详见[应用上下文Context](application-context-stage.md)。
