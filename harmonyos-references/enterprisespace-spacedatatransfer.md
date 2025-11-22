---
title: spaceDataTransfer (空间数据传输)-ArkTS API-Enterprise Space Kit（企业数字空间服务）-应用服务 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/enterprisespace-spacedatatransfer
generated: '2025-10-18 17:26:44'
---

空间数据传输为企业安全管控类[MDM](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/mdm-kit)应用提供下发空间互传策略能力，提供设置审计信息、获取审计信息的能力。

供企业安全管控类MDM应用申请权限后使用。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileTransfer }
from '@kit.EnterpriseSpaceKit';
```

## AuditInfo

支持设备PC/2in1

审计信息。

**系统能力**：SystemCapability.EnterpriseSpace.SpaceDataTransfer

**起始版本：**6.0.0(20)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| auditId | string | 否 | 否 | 表示在发起审批时由数据库自动生成的审计ID，通常为由9位数字组成的字符串。不能为空字符串。 |
| userId | string | 否 | 否 | 表示用户ID。 |
| userName | string | 否 | 否 | 表示用户名称。 |
| time | number | 否 | 否 | 表示整形转换后的审计时间戳，以ms为单位。 |
| comments | string | 否 | 否 | 表示审计评论。无位数限制。 |
| status | string | 否 | 否 | 表示文件审批状态。其中，"1"表示等待审批，"2"表示取消审批，"3"表示拒绝审批，"4"表示同意审批。 |

## setAuditInfo

支持设备PC/2in1

setAuditInfo(transactionNum: string, info: AuditInfo): number

设置审计信息，将审计结果返回给空间互传应用。

**需要权限：**ohos.permission.ENTERPRISE_FILE_TRANSFER_AUDIT_POLICY_MANAGEMENT

**系统能力：**SystemCapability.EnterpriseSpace.SpaceDataTransfer

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transactionNum | string | 是 | 在传输文件时由数据库自动生成的传输编号，通常为由19位数字组成的字符串。不能为空字符串。 |
| info | [AuditInfo](enterprisespace-spacedatatransfer.md#section14605182931520) | 是 | 表示审计信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回设置审计信息的结果。结果为0代表设置审计信息成功。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | the application does not have permission to call this function. |
| 1020300001 | System service exception. |
| 1020300002 | Parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileTransfer } from '@kit.EnterpriseSpaceKit';

3. const transactionNum: string = '1111111';
4. const info: fileTransfer.AuditInfo = {
5. auditId: '123456',
6. userId: '100',
7. userName: 'test',
8. time: Date.now(),
9. comments: 'Waiting approval',
10. status: '1'
11. };
12. try {
13. const ret: number = fileTransfer.setAuditInfo(transactionNum, info);
14. console.info(`Succeeded in setting audit info, number:`, ret);
15. } catch (err) {
16. console.error(`Failed to set audit info. Code: ${err.code}, message: ${err.message}`);
17. }
```

## getAuditInfo

支持设备PC/2in1

getAuditInfo(transactionNum: string): AuditInfo

获取审计信息。

**需要权限：**ohos.permission.ENTERPRISE_FILE_TRANSFER_AUDIT_POLICY_MANAGEMENT

**系统能力：**SystemCapability.EnterpriseSpace.SpaceDataTransfer

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transactionNum | string | 是 | 在传输文件时由数据库自动生成的传输编号，通常为由19位数字组成的字符串。不能为空字符串。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [AuditInfo](enterprisespace-spacedatatransfer.md#section14605182931520) | 表示审计信息。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | the application does not have permission to call this function. |
| 1020300001 | System service exception. |
| 1020300002 | Parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileTransfer } from '@kit.EnterpriseSpaceKit';

3. const transactionNum: string = '1111111';
4. try {
5. const auditInfo: fileTransfer.AuditInfo = fileTransfer.getAuditInfo(transactionNum);
6. console.info(`Succeeded in getting audit info:` + JSON.stringify(auditInfo));
7. } catch (err) {
8. console.error(`Failed to get audit info. Code: ${err.code}, message: ${err.message}`);
9. }
```

## policyPush

支持设备PC/2in1

policyPush(policyContext: string): void

配置工作空间互传单双通策略。具体而言，分别配置是否允许个人工作空间和企业工作空间向对端空间发送文件。

**需要权限：**ohos.permission.ENTERPRISE_FILE_TRANSFER_AUDIT_POLICY_MANAGEMENT or ohos.permission.FILE_TRANSFER_OPERATION

**系统能力：**SystemCapability.EnterpriseSpace.SpaceDataTransfer

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policyContext | string | 是 | 下发单双通策略的内容。一级节点为**config**，其有5个二级节点，分别为**inEnable**、**incoming_check**、**outEnable**、**outgoing_check**和**checkpoint_config****。**   - **inEnable**：控制个人空间向企业空间发送文件的权限。参数格式为字符串，其值为“0”时，表示禁止；为“1”时，表示允许。 - **incoming_check**：定义个人空间向企业空间发送文件时的检测规则。参数格式为字符串，内容会在后续详细解释。 - **outEnable** ：控制企业空间向个人空间发送文件的权限。参数格式为字符串，其值为“0”时，表示禁止；为“1”时，表示允许。 - **outgoing_check**：定义企业空间向个人空间发送文件时的检测规则。参数格式为字符串，内容会在后续详细解释。 - **checkpoint_config**：配置检测应用的信息，包括应用的包名、组件名、参数、检测函数编码。参数格式为字符串，内容会在后续详细解释。   **incoming_check**、**outgoing_check**和**checkpoint_config**均有三级节点**data_list**，其为中间参数，用于多检测点情况下，多个检测点对象的配置。  具体而言，**incoming_check**和**outgoing_check**下的三级节点**data_list**有如下四级节点：  - allow：放通动作配置，通过表达式配置。例如，"allow": "result == 1"，代表当result为1时，放通。  - order：检测点顺序号。例如，"order": "0"。  - approval：审批动作配置，通过表达式配置。例如，"allow": "result == 2"，代表当result为2时，审批。  - forbidden：拦截动作配置，通过表达式配置。例如，"allow": "result == 3"，代表当result为3时，拦截。  - encryption：加密动作配置，通过表达式配置。例如，"allow": "result == 4"，代表当result为4时，加密。  - check_point：检测点类型。例如，"check_point": "Test"。  - check_sequence：是否启用，1：启用，0：不启用。  - check_point_name：检测点名称。例如，"check_point": "TestName"。  **checkpoint_config**下的三级节点**data_list**有如下四级节点：  - check_point_name：检测点名称。例如，"check_point": "TestName"。  - bundle_name：包名。例如，"bundle_name": "com.example.test"。  - ability_name：组件名。例如，"ability_name": "EntryAbility"。  - fun_code：检测函数编码，表示为检测点的函数序号，取值为正整数。  - send_param：检测发起的参数配置，当前取值为空字符串。  - recv_msg：检测响应的参数配置，当前取值为空字符串。  例如，policyContext内容可写成'{\'config\': {\'inEnable\': \'1\', \'incoming_check\': {\'data_list\': {\'allow\': \'result == 1\', \'order\': \'0\', \'approval\': \'result == 2\', \'forbidden\': \'result == 3\', \'encryption\': \'result == 4\', \'check_point\': \'Test\', \'check_sequence\': \'1\', \'check_point_name\': \'TestName\'}}, \'outEnable\': \'1\', \'outgoing_check\': {\'data_list\': {\'allow\': \'result == 1\', \'order\': \'0\', \'approval\': \'result == 2\', \'forbidden\': \'result == 3\', \'encryption\': \'result == 4\', \'check_point\': \'Test\', \'check_sequence\': \'1\', \'check_point_name\': \'TestName\'}}, \'checkpoint_config\': {\'data_list\': {\'check_point_name\': \'TestName\', \'bundle_name\': \'com.example.test\', \'ability_name\': \'EntryAbility\', \'fun_code\': \'1\', \'send_param\': \'\', \'recv_msg\': \'\'}}}}'。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](enterprisespace-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | the application does not have permission to call this function. |
| 1020300001 | System service exception. |
| 1020300002 | Parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileTransfer }
from '@kit.EnterpriseSpaceKit';
3. const policyContext: string =
4. '{\'config\': {\'inEnable\': \'1\', \'incoming_check\': {\'data_list\': {\'allow\': \'result == 1\', \'order\': \'0\', \'approval\': \'result == 2\', \'forbidden\': \'result == 3\', \'encryption\': \'result == 4\', \'check_point\': \'Test\', \'check_sequence\': \'1\', \'check_point_name\': \'TestName\'}
}
, \'outEnable\': \'1\', \'outgoing_check\': {\'data_list\': {\'allow\': \'result == 1\', \'order\': \'0\', \'approval\': \'result == 2\', \'forbidden\': \'result == 3\', \'encryption\': \'result == 4\', \'check_point\': \'Test\', \'check_sequence\': \'1\', \'check_point_name\': \'TestName\'}
}
, \'checkpoint_config\': {\'data_list\': {\'check_point_name\': \'TestName\', \'bundle_name\': \'com.example.test\', \'ability_name\': \'EntryAbility\', \'fun_code\': \'1\', \'send_param\': \'\', \'recv_msg\': \'\'}
}
}
}
';
5. try {
6. fileTransfer.policyPush(policyContext);
7. console.info(`Succeeded in pushing policy`);
8. }
catch (err) {

9. console.error(`Failed to push policy. Code: ${err.code}
, message: ${err.message}
`);
10. }
```
