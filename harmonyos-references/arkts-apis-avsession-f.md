---
title: Functions-@ohos.multimedia.avsession (媒体会话管理)-ArkTS API-AVSession Kit（音视频播控服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-f
generated: '2025-10-18 12:52:45'
---

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { avSession }
from '@kit.AVSessionKit';
```

## avSession.createAVSession10+

支持设备PhonePC/2in1TabletTVWearable

createAVSession(context: Context, tag: string, type: AVSessionType): Promise<AVSession>

创建会话对象，一个应用进程仅允许存在一个会话，重复创建会失败，结果通过Promise异步回调方式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-app-context.md) | 是 | 需要使用UIAbilityContext，用于系统获取应用组件的相关信息。 |
| tag | string | 是 | 会话的自定义名称。 |
| type | [AVSessionType](arkts-apis-avsession-t.md#avsessiontype10) | 是 | 会话类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AVSession](arkts-apis-avsession-avsession.md)> | Promise对象。回调返回会话实例对象，可用于获取会话ID，以及设置元数据、播放状态，发送按键事件等操作。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;
15. let sessionId: string;  // 供后续函数入参使用。

17. avSession.createAVSession(context, tag, "audio").then(async (data: avSession.AVSession) => {
18. currentAVSession = data;
19. sessionId = currentAVSession.sessionId;
20. console.info(`CreateAVSession : SUCCESS : sessionId = ${sessionId}`);
21. }).catch((err: BusinessError) => {
22. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
23. });
24. })
25. }
26. .width('100%')
27. .height('100%')
28. }
29. }
```

## avSession.createAVSession10+

支持设备PhonePC/2in1TabletTVWearable

createAVSession(context: Context, tag: string, type: AVSessionType, callback: AsyncCallback<AVSession>): void

创建会话对象，一个应用程序仅允许存在一个会话，重复创建会失败，结果通过callback异步回调方式返回。

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-app-context.md) | 是 | 需要使用UIAbilityContext，用于系统获取应用组件的相关信息。 |
| tag | string | 是 | 会话的自定义名称。 |
| type | [AVSessionType](arkts-apis-avsession-t.md#avsessiontype10) | 是 | 会话类型。 |
| callback | AsyncCallback<[AVSession](arkts-apis-avsession-avsession.md)> | 是 | 回调函数。回调返回会话实例对象，可用于获取会话ID，以及设置元数据、播放状态，发送按键事件等操作。 |

**错误码：**

以下错误码的详细介绍请参见[媒体会话管理错误码](errorcode-avsession.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | parameter check failed. 1.Mandatory parameters are left unspecified. 2.Parameter verification failed. |
| 6600101 | Session service exception. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { avSession } from '@kit.AVSessionKit';
3. @Entry
4. @Component
5. struct Index {
6. @State message: string = 'hello world';

8. build() {
9. Column() {
10. Text(this.message)
11. .onClick(()=>{
12. let currentAVSession: avSession.AVSession;
13. let tag = "createNewSession";
14. let context: Context = this.getUIContext().getHostContext() as Context;
15. let sessionId: string;  // 供后续函数入参使用。

17. avSession.createAVSession(context, tag, "audio", async (err: BusinessError, data: avSession.AVSession) => {
18. if (err) {
19. console.error(`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}`);
20. } else {
21. currentAVSession = data;
22. sessionId = currentAVSession.sessionId;
23. console.info(`CreateAVSession : SUCCESS : sessionId = ${sessionId}`);
24. }
25. });
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```
