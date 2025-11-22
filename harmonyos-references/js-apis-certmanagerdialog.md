---
title: '@ohos.security.certManagerDialog (证书管理对话框模块)-ArkTS API-Device Certificate
  Kit（设备证书服务）-安全-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-certmanagerdialog
generated: '2025-10-18 11:19:45'
---

证书管理对话框主要提供拉起证书管理界面的能力，用户在拉起的证书管理对话框可对证书进行管理（安装，存储，使用，销毁）。

说明

本模块首批接口从API version 13开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import certificateManagerDialog from '@kit.DeviceCertificateKit';
```

## CertificateDialogPageType

支持设备PhonePC/2in1TabletTV

表示证书管理对话框的页面类型。

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PAGE_MAIN | 1 | 证书管理应用主页面。 |
| PAGE_CA_CERTIFICATE | 2 | CA证书列表页面。 |
| PAGE_CREDENTIAL | 3 | 凭据列表页面。 |
| PAGE_INSTALL_CERTIFICATE | 4 | 安装证书页面。 |

## CertificateType14+

支持设备PhonePC/2in1TabletTV

表示安装证书的类型。

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CA_CERT | 1 | CA证书。 |

## CertificateScope14+

支持设备PhonePC/2in1TabletTV

表示安装证书的使用范围。

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NOT_SPECIFIED18+ | 0 | 未指定用户。 |
| CURRENT_USER | 1 | 当前用户。 |
| GLOBAL_USER18+ | 2 | 公共目录。 |

## CertificateDialogErrorCode

支持设备PhonePC/2in1TabletTV

表示调用证书管理对话框相关API的错误码。

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ERROR_GENERIC | 29700001 | 表示调用接口时发生内部错误。 |
| ERROR_OPERATION_CANCELED14+ | 29700002 | 表示调用接口时用户取消操作。 |
| ERROR_OPERATION_FAILED14+ | 29700003 | 表示调用接口时安装证书失败。 |
| ERROR_DEVICE_NOT_SUPPORTED14+ | 29700004 | 表示调用接口时设备类型不支持。 |
| ERROR_NOT_COMPLY_SECURITY_POLICY18+ | 29700005 | 表示调用接口时不符合设备安全策略。 |

## CertificateDialogProperty18+

支持设备PhonePC/2in1TabletTV

表示证书管理对话框的属性。

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| showInstallButton | boolean | 否 | 否 | 表示是否显示安装证书的按钮，true为显示，false为不显示。 |

## certificateManagerDialog.openCertificateManagerDialog

支持设备PhonePC/2in1TabletTV

openCertificateManagerDialog(context: common.Context, pageType: CertificateDialogPageType): Promise<void>

表示拉起证书管理对话框，显示相应的页面，使用Promise方式异步返回结果。

**需要权限：** ohos.permission.ACCESS_CERT_MANAGER

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 表示应用的上下文信息。 |
| pageType | [CertificateDialogPageType](js-apis-certmanagerdialog.md#certificatedialogpagetype) | 是 | 表示页面类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书管理对话框错误码](errorcode-certmanagerdialog.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { common } from '@kit.AbilityKit';
4. import { UIContext } from '@kit.ArkUI';

6. /* context为应用的上下文信息，调用方自行获取，此处仅为示例 */
7. let context: common.Context = new UIContext().getHostContext() as common.Context;
8. /* pageType为页面类型，此处赋值PAGE_MAIN，即拉起证书管理主界面 */
9. let pageType: certificateManagerDialog.CertificateDialogPageType = certificateManagerDialog.CertificateDialogPageType.PAGE_MAIN;
10. try {
11. certificateManagerDialog.openCertificateManagerDialog(context, pageType).then(() => {
12. console.info('Succeeded in opening certificate manager dialog.');
13. }).catch((err: BusinessError) => {
14. console.error(`Failed to open certificate manager dialog. Code: ${err.code}, message: ${err.message}`);
15. })
16. } catch (error) {
17. console.error(`Failed to open certificate manager dialog. Code: ${error.code}, message: ${error.message}`);
18. }
```

## certificateManagerDialog.openInstallCertificateDialog14+

支持设备PhonePC/2in1TabletTV

openInstallCertificateDialog(context: common.Context, certType: CertificateType, certScope: CertificateScope, cert: Uint8Array): Promise<string>

表示拉起证书管理安装证书向导，显示相应的页面，使用Promise方式异步返回结果。

**需要权限：** ohos.permission.ACCESS_CERT_MANAGER

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**设备行为差异：** 该接口在PC/2in1设备可正常调用，在其他设备中返回29700004错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 表示应用的上下文信息。 |
| certType | [CertificateType](js-apis-certmanagerdialog.md#certificatetype14) | 是 | 表示安装证书类型。 |
| certScope | [CertificateScope](js-apis-certmanagerdialog.md#certificatescope14) | 是 | 表示安装证书的使用范围。 |
| cert | Uint8Array | 是 | 表示安装证书数据。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。表示返回证书uri的结果，最大长度为256字节。 |

**错误码：**

以下错误码的详细介绍请参见[证书管理对话框错误码](errorcode-certmanagerdialog.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. |
| 29700002 | The user cancels the installation operation. |
| 29700003 | The user install certificate failed in the certificate manager dialog, such as the certificate is in an invalid format. |
| 29700004 | The API is not supported on this device. |
| 2970000518+ | The operation does not comply with the device security policy, such as the device does not allow users to manage the ca certificate of the global user. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { common } from '@kit.AbilityKit';
4. import { UIContext } from '@kit.ArkUI';

6. /* context为应用的上下文信息，调用方自行获取，此处仅为示例 */
7. let context: common.Context = new UIContext().getHostContext() as common.Context;
8. /* certificateType为证书类型，此处赋值CA_CERT，即安装CA证书 */
9. let certificateType: certificateManagerDialog.CertificateType = certificateManagerDialog.CertificateType.CA_CERT;
10. /* certificateScope为证书使用范围，此处赋值CURRENT_USER，即当前用户下可用 */
11. let certificateScope: certificateManagerDialog.CertificateScope = certificateManagerDialog.CertificateScope.CURRENT_USER;
12. /* 安装的CA证书数据需要业务赋值，本例数据非CA证书数据 */
13. let caCert: Uint8Array = new Uint8Array([
14. 0x30, 0x82, 0x0b, 0xc1, 0x02, 0x01,
15. ]);
16. try {
17. certificateManagerDialog.openInstallCertificateDialog(context, certificateType, certificateScope, caCert).then((uri: string) => {
18. console.info('Succeeded opening install certificate');
19. }).catch((err: BusinessError) => {
20. console.error(`Failed to open install certificate dialog. Code: ${err.code}, message: ${err.message}`);
21. })
22. } catch (error) {
23. console.error(`Failed to open install certificate dialog. Code: ${error.code}, message: ${error.message}`);
24. }
```

## certificateManagerDialog.openUninstallCertificateDialog18+

支持设备PhonePC/2in1TabletTV

openUninstallCertificateDialog(context: common.Context, certType: CertificateType, certUri: string): Promise<void>

表示拉起证书管理删除证书向导，显示相应的页面，使用Promise方式异步返回结果。

**需要权限：** ohos.permission.ACCESS_CERT_MANAGER

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**设备行为差异：** 该接口在PC/2in1设备可正常调用，在其他设备中返回29700004错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 表示应用的上下文信息。 |
| certType | [CertificateType](js-apis-certmanagerdialog.md#certificatetype14) | 是 | 表示删除证书类型。 |
| certUri | string | 是 | 表示待删除证书的唯一标识符，最大长度为256字节。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书管理对话框错误码](errorcode-certmanagerdialog.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. |
| 29700002 | The user cancels the uninstallation operation. |
| 29700003 | The user uninstall certificate failed in the certificate manager dialog, such as the certificate uri is not exist. |
| 29700004 | The API is not supported on this device. |
| 29700005 | The operation does not comply with the device security policy, such as the device does not allow users to manage the ca certificate of the global user. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { common } from '@kit.AbilityKit';
4. import { UIContext } from '@kit.ArkUI';

6. /* context为应用的上下文信息，调用方自行获取，此处仅为示例 */
7. let context: common.Context = new UIContext().getHostContext() as common.Context;
8. /* certificateType为证书类型，此处赋值CA_CERT，即安装CA证书 */
9. let certificateType: certificateManagerDialog.CertificateType = certificateManagerDialog.CertificateType.CA_CERT;
10. /* certUri为业务安装证书返回的唯一标识符，此处仅为示例 */
11. let certUri: string = "test";
12. try {
13. certificateManagerDialog.openUninstallCertificateDialog(context, certificateType, certUri).then(() => {
14. console.info('Succeeded opening uninstall certificate');
15. }).catch((err: BusinessError) => {
16. console.error(`Failed to open uninstall certificate dialog. Code: ${err.code}, message: ${err.message}`);
17. })
18. } catch (error) {
19. console.error(`Failed to open uninstall certificate dialog. Code: ${error.code}, message: ${error.message}`);
20. }
```

## certificateManagerDialog.openCertificateDetailDialog18+

支持设备PhonePC/2in1TabletTV

openCertificateDetailDialog(context: common.Context, cert: Uint8Array, property: CertificateDialogProperty): Promise<void>

表示拉起证书管理对话框显示证书的详情，使用Promise方式异步返回结果。

**需要权限：** ohos.permission.ACCESS_CERT_MANAGER

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**设备行为差异：** 该接口在PC/2in1设备可正常调用，在其他设备中返回29700004错误码。

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 表示应用的上下文信息。 |
| cert | Uint8Array | 是 | 表示安装证书数据。 |
| property | [CertificateDialogProperty](js-apis-certmanagerdialog.md#certificatedialogproperty18) | 是 | 表示拉起证书管理对话框的属性。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[证书管理对话框错误码](errorcode-certmanagerdialog.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. |
| 29700003 | Show the certificate detail dialog fail, such as the certificate is in an invalid format. |
| 29700004 | The API is not supported on this device. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { common } from '@kit.AbilityKit';
4. import { UIContext } from '@kit.ArkUI';

6. /* context为应用的上下文信息，调用方自行获取，此处仅为示例 */
7. let context: common.Context = new UIContext().getHostContext() as common.Context;
8. /* 安装的CA证书数据需要业务赋值，本例数据非CA证书数据 */
9. let caCert: Uint8Array = new Uint8Array([
10. 0x30, 0x82, 0x0b, 0xc1, 0x02, 0x01,
11. ]);
12. let property: certificateManagerDialog.CertificateDialogProperty = {
13. showInstallButton: false /* 不显示安装按钮 */
14. };
15. try {
16. certificateManagerDialog.openCertificateDetailDialog(context, caCert, property).then(() => {
17. console.info('Succeeded opening certificate detail dialog.');
18. }).catch((err: BusinessError) => {
19. console.error(`Failed to open certificate detail dialog. Code: ${err.code}, message: ${err.message}`);
20. })
21. } catch (error) {
22. console.error(`Failed to open certificate detail dialog. Code: ${error.code}, message: ${error.message}`);
23. }
```

## certificateManagerDialog.openAuthorizeDialog20+

支持设备PhonePC/2in1TabletTV

openAuthorizeDialog(context: common.Context): Promise<string>

打开证书管理对话框的授权页面。在弹出的页面中，用户可以为应用授权证书。使用Promise方式异步返回结果。

**需要权限：** ohos.permission.ACCESS_CERT_MANAGER

**系统能力：** SystemCapability.Security.CertificateManagerDialog

**模型约束：** 此接口仅可在Stage模型下使用。

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-app-ability-common.md) | 是 | 表示应用的上下文信息。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。表示返回授权证书uri的结果，最大长度为256字节。 |

**错误码：**

以下错误码的详细介绍请参见[证书管理对话框错误码](errorcode-certmanagerdialog.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Invalid parameter. Possible causes: 1. A mandatory parameter is left unspecified. 2. Incorrect parameter type. 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. |
| 29700002 | The user cancels the authorization. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { common } from '@kit.AbilityKit';
4. import { UIContext } from '@kit.ArkUI';

6. /* context为应用的上下文信息，调用方自行获取，此处仅为示例 */
7. let context: common.Context = new UIContext().getHostContext() as common.Context;
8. try {
9. certificateManagerDialog.openAuthorizeDialog(context).then((uri: string) => {
10. console.info(`Success to authorize certificate, uri: ${uri}`)
11. }).catch((err: BusinessError) => {
12. console.error(`Failed to authorize certificate. Code: ${err.code}, message: ${err.message}`);
13. });
14. } catch (err) {
15. let error = err as BusinessError;
16. console.error(`Failed to authorize certificate. Code: ${error.code}, message: ${error.message}`);
17. }
```
