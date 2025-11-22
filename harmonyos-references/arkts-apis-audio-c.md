---
title: Constants-@ohos.multimedia.audio (音频管理)-ArkTS API-Audio Kit（音频服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-c
generated: '2025-10-18 12:42:14'
---

说明

本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

| 名称 | 类型 | 只读 | 说明 |
| --- | --- | --- | --- |
| DEFAULT_VOLUME_GROUP_ID9+ | number | 是 | 默认音量组id。  **系统能力：** SystemCapability.Multimedia.Audio.Volume |
| DEFAULT_INTERRUPT_GROUP_ID9+ | number | 是 | 默认音频中断组id。  **系统能力：** SystemCapability.Multimedia.Audio.Interrupt |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { audio } from '@kit.AudioKit';

3. const defaultVolumeGroupId = audio.DEFAULT_VOLUME_GROUP_ID;
4. const defaultInterruptGroupId = audio.DEFAULT_INTERRUPT_GROUP_ID;
```
