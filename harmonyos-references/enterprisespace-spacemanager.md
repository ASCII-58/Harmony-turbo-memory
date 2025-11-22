---
title: spaceManager (空间管理)-ArkTS API-Enterprise Space Kit（企业数字空间服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprisespace-spacemanager
generated: '2025-10-18 17:27:17'
---

空间管理服务提供统一的空间管理能力，包括创建工作空间、移除工作空间、订阅空间事件等功能，满足用户空间使用和企业对空间的管理诉求。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager }
from '@kit.EnterpriseSpaceKit';
```

## CreateWorkspaceParams

支持设备PC/2in1

创建工作空间参数。

**系统能力**：SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| shortName | string | 否 | 否 | 工作空间的本地简称，其值与localName一致。 |

## WorkspaceDomainInfo

支持设备PC/2in1

工作空间域账号信息。

**系统能力**：SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| domain | string | 否 | 否 | 域名，仅在企业空间有值，例如“xx.com”，在个人空间中，其值为空。 |
| workspaceName | string | 否 | 否 | 工作空间域账号名称，仅在企业空间中有效，而在个人空间中则为空。 |
| accountId | string | 否 | 是 | 域中的账号标识符，仅在企业空间中有效，而在个人空间中则为空。其创建空间时，由系统自动生成的字符串，在[setWorkspaceInfo](enterprisespace-spacemanager.md#section15245021163318)中可设置为空。 |
| isAuthenticated | boolean | 否 | 是 | 工作空间是否已鉴权。   - true：已鉴权 - false：未鉴权   默认值为false。 |
| serverConfigId | string | 否 | 是 | 工作空间所属域的服务器配置标识符。由创建空间时系统自动生成的，仅在企业空间中有效，例如“xx:test.com”，而在个人空间中则为空。 |

## WorkspaceInfo

支持设备PC/2in1

工作空间信息。

**系统能力**：SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| workspaceId | number | 否 | 否 | 工作空间ID。  首个空间ID为100，后续创建的工作空间ID逐一递增。 |
| localName | string | 否 | 否 | 工作空间的本地账号名称，例如，“test”。 |
| shortName | string | 否 | 是 | 工作空间的本地简称，其值与localName一致。 |
| isUnlocked | boolean | 否 | 否 | 工作空间是否处于解锁状态。   - true：解锁状态 - false：锁屏状态   默认值为false。 |
| photo | string | 否 | 否 | 工作空间的照片，是本地照片所在的文件路径名，例如“resource/path1/path2/avatar.png”。 |
| createTime | number | 否 | 否 | 工作空间的创建时间戳，为系统生成的10位数字组成的时间戳。 |
| lastLoginTime | number | 否 | 否 | 工作空间的最后登录时间，通常为系统生成的10位数字组成的时间戳。 |
| serialNumber | number | 否 | 否 | 通常为由9位数字组成的工作空间序列号。 |
| isActivated | boolean | 否 | 否 | 工作空间是否处于激活状态。   - true：激活状态 - false：未激活状态   默认值为false。 |
| isCreateCompleted | boolean | 否 | 否 | 工作空间创建是否完成。   - true：创建工作空间已完成状态 - false：创建工作空间未完成状态   默认值为true。 |
| isAllowedToBeDeleted | boolean | 否 | 否 | 工作空间是否允许被删除。   - true：允许被删除 - false：不允许被删除   默认值为true。 |
| domainInfo | [WorkspaceDomainInfo](enterprisespace-spacemanager.md#section1457564515610) | 否 | 否 | 工作空间域信息，具体可参见[WorkspaceDomainInfo](enterprisespace-spacemanager.md#section1457564515610)。 |

## WorkspaceType

支持设备PC/2in1

工作空间类型。

**系统能力**：SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ADMIN | 0 | 管理员工作空间，具有管理其他工作空间的权限。 |

## QueryType

支持设备PC/2in1

查询的工作空间类型。

**系统能力**：SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ALL | 0 | 查询所有的工作空间。 |
| NON_DELETABLE | 1 | 查询不允许被删除的工作空间。 |

## EventType

支持设备PC/2in1

订阅事件类型。

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EVENT_WORKSPACE_SWITCHED | 0 | 工作空间切换事件。 |

## EventData

支持设备PC/2in1

与空间事件相关的详细信息。

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| event | [EventType](enterprisespace-spacemanager.md#section3338122511597) | 否 | 否 | 事件类型，取值可参见[EventType](enterprisespace-spacemanager.md#section3338122511597)。 |
| currentWorkspaceId | number | 否 | 是 | 当前工作空间ID。 |

## createWorkspace

支持设备PC/2in1

createWorkspace(localName: string, workspaceType: WorkspaceType, params?: CreateWorkspaceParams): Promise<WorkspaceInfo>

创建工作空间。使用Promise异步回调。

**需要权限：**ohos.permission.ENTERPRISE_MANAGE_LOCAL_PUBLICSPACES或ohos.permission.MANAGE_LOCAL_WORKSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| localName | string | 是 | 工作空间的本地名称。 |
| workspaceType | [WorkspaceType](enterprisespace-spacemanager.md#section3637177173919) | 是 | 工作空间的类型，取值可参见[WorkspaceType](enterprisespace-spacemanager.md#section3637177173919)。 |
| params | [CreateWorkspaceParams](enterprisespace-spacemanager.md#section2818219505) | 否 | 创建工作空间配置，具体可参见[CreateWorkspaceParams](enterprisespace-spacemanager.md#section2818219505)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[WorkspaceInfo](enterprisespace-spacemanager.md#section1528202625516)> | Promise对象，返回工作空间信息。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400003 | Invalid workspace. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const localName: string = '111111';
4. const workspaceType: spaceManager.WorkspaceType = 0;
5. const params: spaceManager.CreateWorkspaceParams = {
6. shortName: 'test'
7. };
8. try {
9. const workspaceInfo: spaceManager.WorkspaceInfo = await spaceManager.createWorkspace(localName, workspaceType, params);
10. console.info(`Succeeded in creating workspace, workspaceInfo:` + JSON.stringify(workspaceInfo));
11. } catch (err) {
12. console.error(`Failed to create workspace. Code: ${err.code}, message: ${err.message}`);
13. }
```

## enableWorkspace

支持设备PC/2in1

enableWorkspace(enable: boolean): Promise<void>

使能双空间特性。双空间分别为企业空间和个人空间，企业空间为完全受企业管控的通用办公空间，个人空间为因工作需要对外交流、作业、开源开发等用途的空间。使用Promise异步回调。

**需要权限：**ohos.permission.ENTERPRISE_MANAGE_LOCAL_PUBLICSPACES或ohos.permission.MANAGE_LOCAL_WORKSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 双空间特性是否启用。   - true：支持双空间特性 - false：不支持双空间特性 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const enable: boolean = true;
4. try {
5. await spaceManager.enableWorkspace(enable);
6. console.info('Succeeded in enabling workspace');
7. } catch (err) {
8. console.error(`Failed to enable workspace. Code: ${err.code}, message: ${err.message}`);
9. }
```

## queryWorkspace

支持设备PC/2in1

queryWorkspace(queryFlag: QueryType): Promise<WorkspaceInfo[]>

查询工作空间。使用Promise异步回调。

**需要权限：**ohos.permission.QUERY_LOCAL_WORKSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| queryFlag | [QueryType](enterprisespace-spacemanager.md#section87287517554) | 是 | 工作空间类型，其取值可参见[QueryType](enterprisespace-spacemanager.md#section87287517554)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[WorkspaceInfo](enterprisespace-spacemanager.md#section1528202625516)[]> | Promise对象，返回工作空间信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const queryFlag: spaceManager.QueryType = 0;
4. try {
5. const spaces: spaceManager.WorkspaceInfo[] = await spaceManager.queryWorkspace(queryFlag);
6. console.info(`Succeeded in querying workspace` + JSON.stringify(spaces));
7. } catch (err) {
8. console.error(`Failed to query workspace. Code: ${err.code}, message: ${err.message}`);
9. }
```

## removeWorkspace

支持设备PC/2in1

removeWorkspace(workspaceId: number): Promise<void>

移除工作空间。使用Promise异步回调。

**需要权限：**ohos.permission.ENTERPRISE_MANAGE_LOCAL_PUBLICSPACES或ohos.permission.MANAGE_LOCAL_WORKSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| workspaceId | number | 是 | 工作空间ID。首个空间ID为100，后续创建的工作空间ID逐一递增。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400003 | Invalid workspace. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const workspaceId: number = 100;
4. try {
5. await spaceManager.removeWorkspace(workspaceId);
6. console.info('Succeeded in removing workspace');
7. } catch (err) {
8. console.error(`Failed to remove workspace. Code: ${err.code}, message: ${err.message}`);
9. }
```

## setWorkspaceInfo

支持设备PC/2in1

setWorkspaceInfo(workspaceId: number, domainInfo: WorkspaceDomainInfo): Promise<void>

设置工作空间域信息。使用Promise异步回调。

**需要权限：**ohos.permission.ENTERPRISE_MANAGE_LOCAL_PUBLICSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| workspaceId | number | 是 | 工作空间ID。首个空间ID为100，后续创建的工作空间ID逐一递增。 |
| domainInfo | [WorkspaceDomainInfo](enterprisespace-spacemanager.md#section1457564515610) | 是 | 工作空间域信息，具体可参见[WorkspaceDomainInfo](enterprisespace-spacemanager.md#section1457564515610)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400003 | Invalid workspace. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const workspaceId: number = 100;
4. const domainInfo: spaceManager.WorkspaceDomainInfo = {
5. domain: 'test1',
6. workspaceName: 'test2',
7. accountId: 'test3',
8. isAuthenticated: false,
9. serverConfigId: 'test4'
10. };

12. try {
13. await spaceManager.setWorkspaceInfo(workspaceId, domainInfo);
14. console.info('Succeeded in setting workspace info');
15. } catch (err) {
16. console.error(`Failed to set workspace info. Code: ${err.code}, message: ${err.message}`);
17. }
```

## setWorkspaceProfilePhoto

支持设备PC/2in1

setWorkspaceProfilePhoto(workspaceId: number, photo: string): Promise<void>

根据工作空间ID设置工作空间资料照片。使用Promise异步回调。

**需要权限：**ohos.permission.ENTERPRISE_MANAGE_LOCAL_PUBLICSPACES

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| workspaceId | number | 是 | 工作空间ID。首个空间ID为100，后续创建的工作空间ID逐一递增。 |
| photo | string | 是 | 设置的工作空间资料照片，是本地照片所在的文件路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400003 | Invalid workspace. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const workspaceId: number = 100;
4. const photo: string = 'resource/path1/path2/avatar.png';
5. try {
6. await spaceManager.setWorkspaceProfilePhoto(workspaceId, photo);
7. console.info('Succeeded in setting workspace profile photo');
8. } catch (err) {
9. console.error(`Failed to set workspace profile photo. Code: ${err.code}, message: ${err.message}`);
10. }
```

## subscribeEvent

支持设备PC/2in1

subscribeEvent(eventId: EventType[], callback: AsyncCallback<EventData>): number

订阅空间事件。使用callback回调。

**需要权限：**ohos.permission.ENTERPRISE_WORKSPACES_EVENT_SUBSCRIBE

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| eventId | [EventType](enterprisespace-spacemanager.md#section3338122511597)[] | 是 | 订阅的空间事件类型列表。 |
| callback | AsyncCallback<[EventData](enterprisespace-spacemanager.md#section1831382917492)> | 是 | 回调函数，当订阅空间事件成功，[EventData](enterprisespace-spacemanager.md#section1831382917492)为与空间事件相关的详细信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 订阅ID，用于在取消空间事件中使用。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400006 | Session disconnected. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. const subscribeId = spaceManager.subscribeEvent([0],
6. (error: BusinessError, data: spaceManager.EventData) => {
7. if (error) {
8. console.error(`error info:${error?.code}, err message:${error?.message}`);
9. } else {
10. console.info(`event: ${data.event},currentWorkSpaceId: ${data.currentWorkspaceId}`);
11. }
12. });
13. console.info(`Succeeded in subscribing event. subscribeId: ${subscribeId}`);
14. } catch (err) {
15. console.error(`Failed to subscribe event. Code: ${err.code}, message: ${err.message}`);
16. }
```

## unsubscribeEvent

支持设备PC/2in1

unsubscribeEvent(subscribeId: number): void

取消订阅空间事件。

**需要权限：**ohos.permission.ENTERPRISE_WORKSPACES_EVENT_SUBSCRIBE

**系统能力：**SystemCapability.EnterpriseSpace.ServiceManage

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| subscribeId | number | 是 | 由订阅空间事件得到的订阅ID，用于取消订阅对应的空间事件。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | The application does not have permission to call this function. |
| 1020400001 | System service exception. |
| 1020400002 | Parameter error. |
| 1020400007 | Enterprise workspace not enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { spaceManager } from '@kit.EnterpriseSpaceKit';

3. const subscribeId: number = 100;
4. try {
5. spaceManager.unsubscribeEvent(subscribeId);
6. console.info('Succeeded in unsubscribing event');
7. } catch (err) {
8. console.error(`Failed to unsubscribe event. Code: ${err.code}, message: ${err.message}`);
9. }
```
