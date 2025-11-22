---
title: ModuleInstall-模块-C API-AppGallery Kit（应用市场服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-c-moduleinstall
generated: '2025-10-18 17:09:24'
---

## 概述

支持设备PhonePC/2in1TabletTV

描述AppGallery kit提供按需分发能力。

**起始版本：** 5.0.2(14)

## 汇总

支持设备PhonePC/2in1TabletTV

### 文件

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [module_install.h](store-c-module_install.md) | 声明按需分发能力提供的API。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef struct [ModuleInstall_InstalledModule](store-c-moduleinstall.md#osaccount_errcode) [ModuleInstall_InstalledModule](store-c-moduleinstall.md#osaccount_errcode) | 安装模块信息。 |
| typedef struct [ModuleInstall_FetchModulesResult](store-c-moduleinstall.md#section115389533615) [ModuleInstall_FetchModulesResult](store-c-moduleinstall.md#section115389533615) | 安装模块结果。 |
| typedef struct [ModuleInstall_StatusCallback](store-c-moduleinstall.md#section48269177812) [ModuleInstall_StatusCallback](store-c-moduleinstall.md#section48269177812) | 模块安装状态回调。 |
| typedef void (\*[ModuleInstall_OnStatusCallback](store-c-moduleinstall.md#section9881414171010))(char \*bundleName, char \*eventInfo) | 监听回调函数。 |

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [ModuleInstall_ErrCode](store-c-moduleinstall.md#osaccount_errcode-1) | 枚举错误码。 |
| [ModuleInstall_InstallStatus](store-c-moduleinstall.md#section19925459265) | 枚举安装状态。 |
| [ModuleInstall_RequestCode](store-c-moduleinstall.md#section10742174163618) | 枚举请求码。 |
| [ModuleInstall_TaskStatus](store-c-moduleinstall.md#section14463723193715) | 枚举任务状态。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HMS_ModuleInstall_GetInstalledModule](store-c-moduleinstall.md#oh_osaccount_getname) | 查询模块是否安装。 |
| [HMS_ModuleInstall_GetInstalledModuleName](store-c-moduleinstall.md#section19475184213526) | 获取模块名。 |
| [HMS_ModuleInstall_GetInstalledModuleType](store-c-moduleinstall.md#section39341746155513) | 获取模块类型。 |
| [HMS_ModuleInstall_GetModuleInstallStatus](store-c-moduleinstall.md#section84699521566) | 获取模块安装状态。 |
| [HMS_ModuleInstall_FetchModules](store-c-moduleinstall.md#section1533121613581) | 请求下载模块。 |
| [HMS_ModuleInstall_GetFetchModulesRequestCode](store-c-moduleinstall.md#section191414113614) | 获取模块下载请求码。 |
| [HMS_ModuleInstall_GetFetchModulesTaskStatus](store-c-moduleinstall.md#section142448141910) | 获取模块下载任务状态。 |
| [HMS_ModuleInstall_GetFetchModulesTaskId](store-c-moduleinstall.md#section979412409101) | 获取模块下载任务id。 |
| [HMS_ModuleInstall_GetFetchModulesDesc](store-c-moduleinstall.md#section762681812121) | 获取模块下载描述。 |
| [HMS_ModuleInstall_GetFetchModules](store-c-moduleinstall.md#section55521545111313) | 获取模块下载模块名。 |
| [HMS_ModuleInstall_GetFetchModulesTotalSize](store-c-moduleinstall.md#section1071043411515) | 获取模块下载总大小。 |
| [HMS_ModuleInstall_GetFetchModulesDownloadedSize](store-c-moduleinstall.md#section04641118168) | 获取模块下载已下载大小。 |
| [HMS_ModuleInstall_CancelTask](store-c-moduleinstall.md#section1177619221712) | 取消下载任务。 |
| [HMS_ModuleInstall_ShowCellularDataConfirmation](store-c-moduleinstall.md#section1897653081720) | 展示流量弹窗。 |
| [HMS_ModuleInstall_CreateStatusCallback](store-c-moduleinstall.md#section1710031151816) | 创建下载进度监听回调。 |
| [HMS_ModuleInstall_On](store-c-moduleinstall.md#section18492123951816) | 下载进度监听。 |
| [HMS_ModuleInstall_ReleaseStatusCallback](store-c-moduleinstall.md#section1541418516194) | 释放下载进度监听回调。 |
| [HMS_ModuleInstall_Off](store-c-moduleinstall.md#section1260162551917) | 取消下载进度监听。 |

## 类型定义说明

支持设备PhonePC/2in1TabletTV

### ModuleInstall_InstalledModule

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. typedef struct ModuleInstall_InstalledModule ModuleInstall_InstalledModule
```

**描述**

安装模块信息。

**起始版本：** 5.0.2(14)

### ModuleInstall_FetchModulesResult

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. typedef struct ModuleInstall_FetchModulesResult ModuleInstall_FetchModulesResult
```

**描述**

安装模块结果。

**起始版本：** 5.0.2(14)

### ModuleInstall_StatusCallback

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. typedef struct ModuleInstall_StatusCallback ModuleInstall_StatusCallback
```

**描述**

模块安装状态回调。

**起始版本：** 5.0.2(14)

### ModuleInstall_OnStatusCallback

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. typedef void (*ModuleInstall_OnStatusCallback)(char *bundleName, char *eventInfo)
```

**描述**

监听回调函数。

**起始版本：** 5.0.2(14)

## 枚举类型说明

支持设备PhonePC/2in1TabletTV

### ModuleInstall_ErrCode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. enum ModuleInstall_ErrCode
```

**描述**

枚举错误码。

**起始版本：** 5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| E_NO_ERROR = 0 | 成功。 |
| E_PARAMS = 401 | 无效的参数。 |
| E_QUERY_MODULE = 1006500001 | 调用包管理模块接口异常。 |
| E_REPEATED_CALL = 1006500002 | 重复调用接口，输入相同。 |
| E_CONNECT_SA = 1006500004 | 服务异常。 |
| E_OFF_WITHOUT_ON = 1006500006 | 未与[HMS_ModuleInstall_On](store-c-moduleinstall.md#section18492123951816)接口共同使用。 |
| E_CONNECT_SERVICE_EXTENSION = 1006500007 | 服务连接失败。 |
| E_WRITE_PARAM = 1006500008 | 参数写入异常。 |
| E_REQUEST_SERVER = 1006500009 | 请求服务异常。 |
| E_RESPONSE_INVALID = 1006500010 | 响应参数无法解析。 |
| E_INNER_ERROR = 1006500011 | 内部错误。 |

### ModuleInstall_InstallStatus

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. enum ModuleInstall_InstallStatus
```

**描述**

枚举安装状态。

**起始版本：** 5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| INSTALLED = 0 | 已安装。 |
| NOT_INSTALLED = 1 | 未安装。 |

### ModuleInstall_RequestCode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. enum ModuleInstall_RequestCode
```

**描述**

枚举按需下载模块请求码。

**起始版本：** 5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| MODULE_ALREADY_EXISTS = -8 | 模块已存在。 |
| MODULE_UNAVAILABLE = -7 | 要下载的模块不存在或者模块不适配该设备。 |
| INVALID_REQUEST = -6 | 该请求无效，请求中包含的信息不准确。 |
| NETWORK_ERROR = -5 | 网络异常，请求失败。 |
| INVOKER_VERIFICATION_FAILED = -4 | 调用者信息异常。 |
| FOREGROUND_REQUIRED = -3 | 仅允许应用在前台时请求按需加载。 |
| ACTIVE_SESSION_LIMIT_EXCEEDED = -2 | 请求被拒绝，因为当前至少有一个请求正在下载。 |
| FAILURE = -1 | 失败。 |
| SUCCESS = 0 | 成功。 |
| DOWNLOAD_WAIT_WIFI = 1 | 当前使用的是流量，开发者需要调用  [HMS_ModuleInstall_ShowCellularDataConfirmation](store-c-moduleinstall.md#section1897653081720)接口，提醒用户确认是否使用流量下载。 |

### ModuleInstall_TaskStatus

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. enum ModuleInstall_TaskStatus
```

**描述**

枚举任务状态。

**起始版本：** 5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| CREATE_TASK_FAILED = -4 | 创建下载任务失败。 |
| HIGHER_VERSION_INSTALLED = -3 | 本地存在相同或者更高版本。 |
| TASK_ALREADY_EXISTS = -2 | 下载任务已存在。 |
| TASK_UNFOUND = -1 | 下载任务不存在。 |
| TASK_CREATED = 0 | 创建下载任务成功。 |
| DOWNLOADING = 1 | 下载中。 |
| DOWNLOAD_PAUSED = 2 | 暂停中。 |
| DOWNLOAD_WAITING = 3 | 等待下载中。 |
| DOWNLOAD_SUCCESSFUL = 4 | 下载成功。 |
| DOWNLOAD_FAILED = 5 | 下载失败。 |
| DOWNLOAD_WAIT_FOR_WIFI = 6 | Wi-Fi预约。 |
| INSTALL_WAITING = 20 | 等待安装。 |
| INSTALLING = 21 | 安装中。 |
| INSTALL_SUCCESSFUL = 22 | 安装完成。 |
| INSTALL_FAILED = 23 | 安装失败。 |

## 函数说明

支持设备PhonePC/2in1TabletTV

### HMS_ModuleInstall_GetInstalledModule

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_GetInstalledModule(const char *moduleName, unsigned int length,
2. ModuleInstall_InstalledModule **installedModule)
```

**描述**

查询模块是否安装。

**系统能力：** SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| moduleName | 模块名。 |
| length | 模块名长度，最大长度512。 |
| installedModule | 模块信息。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_QUERY_MODULE表示调用包管理模块接口异常。

### HMS_ModuleInstall_GetInstalledModuleName

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. char *HMS_ModuleInstall_GetInstalledModuleName(const ModuleInstall_InstalledModule *installedModule)
```

**描述**

获取模块名。

**系统能力：** SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| installedModule | 模块信息。 |

**返回：**

返回模块名。

### HMS_ModuleInstall_GetInstalledModuleType

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. int HMS_ModuleInstall_GetInstalledModuleType(const ModuleInstall_InstalledModule *installedModule)
```

**描述**

获取模块类型。

**系统能力：** SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| installedModule | 模块信息。 |

**返回：**

返回模块类型, 取值参考：[bundleManager.ModuleType](js-apis-bundlemanager.md#moduletype)。当[ModuleInstall_InstallStatus](store-c-moduleinstall.md#section19925459265)=1时，默认返回0。

### HMS_ModuleInstall_GetModuleInstallStatus

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_InstallStatus HMS_ModuleInstall_GetModuleInstallStatus(const ModuleInstall_InstalledModule *installedModule)
```

**描述**

获取模块安装状态。

**系统能力：** SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| installedModule | 模块信息。 |

**返回：**

模块安装状态，取值参考：[ModuleInstall_InstallStatus](store-c-moduleinstall.md#section19925459265)。

### HMS_ModuleInstall_FetchModules

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_FetchModules(const char *bundleName, unsigned int length, char **moduleNames, unsigned int moduleNamesLength, ModuleInstall_FetchModulesResult **fetchModulesResult)
```

**描述**

请求下载模块。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| bundleName | 包名。 |
| length | 包名长度，最大长度512。 |
| moduleNames | 模块名数组。 |
| moduleNamesLength | 模块名数组长度，最大长度512。 |
| fetchModulesResult | 模块安装结果。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_CONNECT_SA表示服务异常；返回E_CONNECT_SERVICE_EXTENSION表示服务连接失败；返回E_WRITE_PARAM表示参数写入异常；返回E_REQUEST_SERVER表示请求服务异常；返回E_RESPONSE_INVALID表示响应参数无法解析；返回E_INNER_ERROR表示内部错误。

### HMS_ModuleInstall_GetFetchModulesRequestCode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_RequestCode HMS_ModuleInstall_GetFetchModulesRequestCode(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载请求码。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

按需下载模块请求码，取值参考: [ModuleInstall_RequestCode](store-c-moduleinstall.md#section10742174163618)。

### HMS_ModuleInstall_GetFetchModulesTaskStatus

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_TaskStatus HMS_ModuleInstall_GetFetchModulesTaskStatus(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载任务状态。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

模块下载任务状态，取值参考：[ModuleInstall_TaskStatus](store-c-moduleinstall.md#section14463723193715)。

### HMS_ModuleInstall_GetFetchModulesTaskId

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. char *HMS_ModuleInstall_GetFetchModulesTaskId(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载任务id。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

任务id。

### HMS_ModuleInstall_GetFetchModulesDesc

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. char *HMS_ModuleInstall_GetFetchModulesDesc(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载描述。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

下载描述。

### HMS_ModuleInstall_GetFetchModules

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. char* HMS_ModuleInstall_GetFetchModules(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载模块名。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

下载模块名。

### HMS_ModuleInstall_GetFetchModulesTotalSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. int HMS_ModuleInstall_GetFetchModulesTotalSize(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载总大小。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

下载模块总大小。

### HMS_ModuleInstall_GetFetchModulesDownloadedSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. int HMS_ModuleInstall_GetFetchModulesDownloadedSize(const ModuleInstall_FetchModulesResult *fetchModulesResult)
```

**描述**

获取模块下载已下载大小。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| fetchModulesResult | 模块安装结果。 |

**返回：**

已下载模块大小。

### HMS_ModuleInstall_CancelTask

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_CancelTask(const char *taskId, unsigned int length, unsigned int cancelResult)
```

**描述**

取消下载任务。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| taskId | 任务id。 |
| length | 任务id长度，最大长度512。 |
| cancelResult | 取消下载结果。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_CONNECT_SERVICE_EXTENSION表示服务连接失败；返回E_WRITE_PARAM表示参数写入异常；返回E_REQUEST_SERVER表示请求服务异常；返回E_RESPONSE_INVALID表示响应参数无法解析；

### HMS_ModuleInstall_ShowCellularDataConfirmation

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_ShowCellularDataConfirmation(const char *taskId, unsigned int length, unsigned int showResult)
```

**描述**

展示流量弹窗。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| taskId | 任务id。 |
| length | 任务id长度，最大长度512。 |
| showResult | 展示流量弹窗结果。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_CONNECT_SERVICE_EXTENSION表示服务连接失败；返回E_WRITE_PARAM表示参数写入异常；返回E_REQUEST_SERVER表示请求服务异常；返回E_RESPONSE_INVALID表示响应参数无法解析。

### HMS_ModuleInstall_CreateStatusCallback

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_StatusCallback *HMS_ModuleInstall_CreateStatusCallback(ModuleInstall_OnStatusCallback *onStatusCallback)
```

**描述**

创建下载进度监听回调。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| onStatusCallback | 回调函数。 |

**返回：**

下载进度监听回调。

### HMS_ModuleInstall_On

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_On(const char *bundleName, unsigned int length, unsigned int appIndex, unsigned int period, ModuleInstall_StatusCallback **callback)
```

**描述**

下载进度监听。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| bundleName | 包名。 |
| length | 包名长度，最大长度512。 |
| appIndex | 应用分身索引。 |
| period | 监听周期。 |
| callback | 下载进度监听回调。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_REPEATED_CALL表示重复调用接口；返回E_CONNECT_SA表示服务异常。

### HMS_ModuleInstall_ReleaseStatusCallback

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. void HMS_ModuleInstall_ReleaseStatusCallback(ModuleInstall_StatusCallback *statusCallback)
```

**描述**

释放下载进度监听回调。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| statusCallback | 下载进度监听回调。 |

### HMS_ModuleInstall_Off

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```c
1. ModuleInstall_ErrCode HMS_ModuleInstall_Off(const char *bundleName, unsigned int length, unsigned int appIndex)
```

**描述**

取消下载进度监听。

**系统能力：**SystemCapability.AppGalleryService.Distribution.OnDemandInstall

**起始版本：** 5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| bundleName | 包名。 |
| length | 包名长度，最大长度512。 |
| appIndex | 应用分身索引。 |

**返回：**

返回E_NO_ERROR表示成功；返回E_PARAMS表示输入参数错误；返回E_OFF_WITHOUT_ON表示未与监听接口共同使用；返回E_CONNECT_SA表示服务异常。
