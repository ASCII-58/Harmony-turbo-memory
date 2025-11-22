---
title: GamePerformance-模块-C API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice_game_performance
generated: '2025-10-18 17:35:24'
---

## 概述

支持设备PhonePC/2in1Tablet

为游戏场景感知模块提供C接口的定义。

**系统能力：** SystemCapability.GameService.GamePerformance

**起始版本：**5.0.2(14)

## 汇总

支持设备PhonePC/2in1Tablet

### 文件

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [game_performance.h](gameservice_game_performance_8h.md) | 声明游戏场景感知的基本概念。 |

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef struct [GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) [GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) | 定义设备信息。 |
| typedef struct [GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) [GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) | 定义GPU信息。 |
| typedef struct [GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) [GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) | 定义温度信息。 |
| typedef struct [GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) [GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) | 定义温度信息的查询参数。 |
| typedef struct [GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) [GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) | 定义初始化参数。 |
| typedef struct [GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) [GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) | 定义游戏包信息。 |
| typedef struct [GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) [GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) | 定义游戏配置信息。 |
| typedef struct [GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) [GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) | 定义游戏场景信息。 |
| typedef struct [GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) [GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) | 定义游戏网络信息。 |
| typedef struct [GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) [GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) | 定义游戏玩家信息。 |
| typedef enum [GamePerformance_EngineType](gameservice_game_performance.md#gab7f3d09e6dd4af1692872b6b5815af45) [GamePerformance_EngineType](gameservice_game_performance.md#ga449d5fa8c8ee0fbea9188fd345401462) | 定义游戏引擎类型。 |
| typedef enum [GamePerformance_GameType](gameservice_game_performance.md#ga9c1b6f00c4769f13c510a7a871c7afd3) [GamePerformance_GameType](gameservice_game_performance.md#ga1e1370020b763cb4cce215d955ebb78d) | 定义游戏类型。 |
| typedef enum [GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd) [GamePerformance_PictureQualityLevel](gameservice_game_performance.md#gab726f445d701d96ff647efa723ef993d) | 定义画质等级。 |
| typedef enum [GamePerformance_SceneImportanceLevel](gameservice_game_performance.md#gaf6bbf14a7010d4e99e6c758a718a08a6) [GamePerformance_SceneImportanceLevel](gameservice_game_performance.md#ga59c720e67f9586ae4f24223be1ae3dc5) | 定义游戏场景重要程度。 |
| typedef enum [GamePerformance_CpuLevel](gameservice_game_performance.md#ga11ac456fd1b33d0b1f6220af5e5cd1ce) [GamePerformance_CpuLevel](gameservice_game_performance.md#ga4d30bee20aca3ea7082302ae7164a196) | 定义CPU等级。 |
| typedef enum [GamePerformance_GpuLevel](gameservice_game_performance.md#ga48d14f66a8d484b497157458dd13a473) [GamePerformance_GpuLevel](gameservice_game_performance.md#ga12e1ee7ac06fc6bd25a87cce66d2a632) | 定义GPU等级。 |
| typedef enum [GamePerformance_DdrLevel](gameservice_game_performance.md#gaec1b60b592a13ea85774a4d2ec8581bb) [GamePerformance_DdrLevel](gameservice_game_performance.md#ga57b549a68edbc9c84843040beb886389) | 定义DDR等级。 |
| typedef enum [GamePerformance_NetLoad](gameservice_game_performance.md#ga517e25164876d3727c407c887943aee2) [GamePerformance_NetLoad](gameservice_game_performance.md#ga638c2b6f6d0dda3138e34869635b2dd4) | 定义网络负载等级。 |
| typedef enum [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [GamePerformance_ErrorCode](gameservice_game_performance.md#gad952c8a450a72955d4dc24c43df7eee6) | 定义错误码。 |
| typedef enum [GamePerformance_DeviceInfoType](gameservice_game_performance.md#ga3ebb81788405856534d8fb3cd6194ca4) [GamePerformance_DeviceInfoType](gameservice_game_performance.md#gac1d8c407b85cedf00dc6f6cf1f3ac202) | 定义设备信息类型。 |
| typedef void(\*[GamePerformance_ThermalLevelChangedCallback](gameservice_game_performance.md#ga94e7e85a3f0ad0b495b2c525a15ebc8e)) ([GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) \*deviceInfo, void \*userData) | [HMS_GamePerformance_RegisterThermalLevelChangedCallback](gameservice_game_performance.md#gaa73a9464dbe4a973e7aed559835adbc6)中使用的回调函数。当温度等级改变并且温度等级小于3档时，该函数将被调用一次。当温度等级大于或等于3档时，该函数将每10秒调用一次。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [GamePerformance_EngineType](gameservice_game_performance.md#gab7f3d09e6dd4af1692872b6b5815af45) {  GAME_PERFORMANCE_ENGINE_TYPE_UNITY = 1,  GAME_PERFORMANCE_ENGINE_TYPE_UNREAL = 2,  GAME_PERFORMANCE_ENGINE_TYPE_MESSIAH = 3,  GAME_PERFORMANCE_ENGINE_TYPE_COCOS = 4,  GAME_PERFORMANCE_ENGINE_TYPE_OTHERS = 200  } | 此枚举描述引擎类型。 |
| [GamePerformance_GameType](gameservice_game_performance.md#ga9c1b6f00c4769f13c510a7a871c7afd3) {  GAME_PERFORMANCE_GAME_TYPE_MOBA = 1,  GAME_PERFORMANCE_GAME_TYPE_RPG = 2,  GAME_PERFORMANCE_GAME_TYPE_FPS = 3,  GAME_PERFORMANCE_GAME_TYPE_FTG = 4,  GAME_PERFORMANCE_GAME_TYPE_RAC = 5,  GAME_PERFORMANCE_GAME_TYPE_OTHERS = 200  } | 此枚举描述游戏类型。 |
| [GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd) {  GAME_PERFORMANCE_PQL_SMOOTH = 1,  GAME_PERFORMANCE_PQL_BALANCED = 2,  GAME_PERFORMANCE_PQL_HD = 3,  GAME_PERFORMANCE_PQL_HDR = 4,  GAME_PERFORMANCE_PQL_UHD = 5  } | 此枚举描述画质等级。 |
| [GamePerformance_SceneImportanceLevel](gameservice_game_performance.md#gaf6bbf14a7010d4e99e6c758a718a08a6) {  GAME_PERFORMANCE_SIL_LEVEL1 = 1,  GAME_PERFORMANCE_SIL_LEVEL2 = 2,  GAME_PERFORMANCE_SIL_LEVEL3 = 3,  GAME_PERFORMANCE_SIL_LEVEL4 = 4,  GAME_PERFORMANCE_SIL_LEVEL5 = 5  } | 此枚举描述场景重要程度。 |
| [GamePerformance_CpuLevel](gameservice_game_performance.md#ga11ac456fd1b33d0b1f6220af5e5cd1ce) {  GAME_PERFORMANCE_CPU_LEVEL_LOW = 1,  GAME_PERFORMANCE_CPU_LEVEL_MIDDLE = 2,  GAME_PERFORMANCE_CPU_LEVEL_HIGH = 3  } | 此枚举描述CPU等级。 |
| [GamePerformance_GpuLevel](gameservice_game_performance.md#ga48d14f66a8d484b497157458dd13a473) {  GAME_PERFORMANCE_GPU_LEVEL_LOW = 1,  GAME_PERFORMANCE_GPU_LEVEL_MIDDLE = 2,  GAME_PERFORMANCE_GPU_LEVEL_HIGH = 3  } | 此枚举描述GPU等级。 |
| [GamePerformance_DdrLevel](gameservice_game_performance.md#gaec1b60b592a13ea85774a4d2ec8581bb) {  GAME_PERFORMANCE_DDR_LEVEL_LOW = 1,  GAME_PERFORMANCE_DDR_LEVEL_MIDDLE = 2,  GAME_PERFORMANCE_DDR_LEVEL_HIGH = 3  } | 此枚举描述DDR等级。 |
| [GamePerformance_NetLoad](gameservice_game_performance.md#ga517e25164876d3727c407c887943aee2) {  GAME_PERFORMANCE_NET_LOAD_LIGHT = 1,  GAME_PERFORMANCE_NET_LOAD_MODERATE = 2,  GAME_PERFORMANCE_NET_LOAD_HEAVY = 3  } | 此枚举描述网络负载等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) {  GAME_PERFORMANCE_SUCCESS = 0,  GAME_PERFORMANCE_PARAM_INVALID = 401,  GAME_PERFORMANCE_INTERNAL_ERROR = 1010300001,  GAME_PERFORMANCE_AUTH_FAILED = 1010300002,  GAME_PERFORMANCE_INVALID_REQUEST = 1010300003  } | 此枚举描述错误码。 |
| [GamePerformance_DeviceInfoType](gameservice_game_performance.md#ga3ebb81788405856534d8fb3cd6194ca4) {  GAME_PERFORMANCE_DEVICEINFO_TYPE_THERMAL = 0,  GAME_PERFORMANCE_DEVICEINFO_TYPE_GPU = 1  } | 此枚举描述设备信息类型。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| **初始化（init）相关**  调用HMS_GamePerformance_Init前，必须已设置bundleName，appVersion。 | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreateInitParameters](gameservice_game_performance.md#ga82a96cb32e0980c6650b262b268158a2) ([GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) \*\*initParameters) | 创建[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例，该实例在[HMS_GamePerformance_Init](gameservice_game_performance.md#ga1045d9d8f4e7972b44ff95571afca8f9)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyInitParameters](gameservice_game_performance.md#gaef8a6ecaefc0f7ca4b8e2c88a84f5db0) ([GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) \*\*initParameters) | 当[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_InitParameters_SetBundleName](gameservice_game_performance.md#ga35962b201b42b841202d0986e7e80250) ([GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) \*initParameters, const char \*bundleName) | 为[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例设置包名。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_InitParameters_SetAppVersion](gameservice_game_performance.md#gab19d551d38ea087012ba205f975ec5ed) ([GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) \*initParameters, const char \*appVersion) | 为[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例设置版本号。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_Init](gameservice_game_performance.md#ga1045d9d8f4e7972b44ff95571afca8f9) ([GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411) \*initParameters) | 初始化游戏场景感知。 |
| **游戏包信息（PackageInfo）相关**  调用HMS_GamePerformance_UpdatePackageInfo前，必须已设置bundleName，appVersion。 | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreatePackageInfo](gameservice_game_performance.md#ga6b54d67769794ce6833cbecf7a0fb9ab) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*\*packageInfo) | 创建[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例，该实例在[HMS_GamePerformance_UpdatePackageInfo](gameservice_game_performance.md#ga317ba7027076ce06ae73a6188bc3b129)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyPackageInfo](gameservice_game_performance.md#ga2019dcc34f428ae80868c0af612237c3) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*\*packageInfo) | 当[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetBundleName](gameservice_game_performance.md#ga623a88c7ea2c5eb022dd8a784e8b6661) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const char \*bundleName) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置包名。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetAppVersion](gameservice_game_performance.md#ga0afa327f6afed7acfc998c3f79bfeb76) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const char \*appVersion) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置版本号。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetEngineType](gameservice_game_performance.md#ga1436072d310ec40ddc2a85d6bafd0ee2) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const [GamePerformance_EngineType](gameservice_game_performance.md#gab7f3d09e6dd4af1692872b6b5815af45) engineType) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置引擎类型。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetEngineVersion](gameservice_game_performance.md#ga73b762ef177488deecf97f04395f70d5) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const char \*engineVersion) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置引擎版本号。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetGameType](gameservice_game_performance.md#gac5f6695702063b61b4f7cc885129dfe2) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const [GamePerformance_GameType](gameservice_game_performance.md#ga9c1b6f00c4769f13c510a7a871c7afd3) gameType) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置游戏类型。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PackageInfo_SetVulkanSupported](gameservice_game_performance.md#gadfbc32fbe65b9763d2cb393af8485dbb) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo, const bool vulkanSupported) | 为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置是否支持vulkan。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UpdatePackageInfo](gameservice_game_performance.md#ga317ba7027076ce06ae73a6188bc3b129) ([GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87) \*packageInfo) | 更新游戏包信息。 |
| **游戏配置信息（ConfigInfo）相关** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreateConfigInfo](gameservice_game_performance.md#ga2124abdf7dfed3b2c37242228a442128) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*\*configInfo) | 创建[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例，该实例在[HMS_GamePerformance_UpdateConfigInfo](gameservice_game_performance.md#ga6fe77ea4f43939333c7c3b07e1204448)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyConfigInfo](gameservice_game_performance.md#ga8328d927012e4b868175ad3c192a947b) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*\*configInfo) | 当[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetMaxPictureQualityLevel](gameservice_game_performance.md#ga5f85d32e8f74f4ab008abd49f1109c46) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const [GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd) maxPictureQualityLevel) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大画质等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetCurrentPictureQualityLevel](gameservice_game_performance.md#gad44e9925a145ab621f4d8ff348de4034) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const [GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd) currentPictureQualityLevel) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前画质等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetMaxFrameRate](gameservice_game_performance.md#ga6665850e826d430bba7525351ef2df70) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const int64_t maxFrameRate) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大帧率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetCurrentFrameRate](gameservice_game_performance.md#ga89845a005ea8f0a5069ef2563f55936e) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const int64_t currentFrameRate) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前帧率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetMaxResolution](gameservice_game_performance.md#gad34b019dfa3a973512c7157dcba92ad1) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const char \*maxResolution) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大分辨率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetCurrentResolution](gameservice_game_performance.md#ga9bee7c2052d81a0dd6c6f93ce57ddc1f) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const char \*currentResolution) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前分辨率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetAntiAliasingEnabled](gameservice_game_performance.md#ga5657a6e00ba9e08803a201a8d0c1cecd) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const bool antiAliasingEnabled) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置是否开启抗锯齿。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetShadowEnabled](gameservice_game_performance.md#ga1beebb2eabcea33e37de8015ac29ef9c) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const bool shadowEnabled) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置是否开启阴影。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetMultithreadingEnabled](gameservice_game_performance.md#gab69ed9d7e95fe067d618514a6472c2b3) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const bool multithreadingEnabled) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置开启多线程。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetParticleEnabled](gameservice_game_performance.md#ga808ed7b13bc8ed4fd97267a65c8f4469) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const bool particleEnabled) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置粒子效果。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ConfigInfo_SetHdModeEnabled](gameservice_game_performance.md#ga5ef09e013a67def087e5f6b5442ff0b0) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo, const bool hdModeEnabled) | 为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置开启高清模式。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UpdateConfigInfo](gameservice_game_performance.md#ga6fe77ea4f43939333c7c3b07e1204448) ([GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9) \*configInfo) | 更新游戏配置信息。 |
| **游戏场景信息（SceneInfo）相关**  调用HMS_GamePerformance_UpdateSceneInfo前，必须已设置sceneID，importanceLevel。 | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreateSceneInfo](gameservice_game_performance.md#ga20ba3d28237372a1f44652f50d0850c4) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*\*sceneInfo) | 创建[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例，该实例在[HMS_GamePerformance_UpdateSceneInfo](gameservice_game_performance.md#gad9504bae5e5b570e55bdf7f84a7a05bf)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroySceneInfo](gameservice_game_performance.md#gadc5f2c4b6b7258830736fb194d06bdd8) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*\*sceneInfo) | 当[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetSceneID](gameservice_game_performance.md#gaaf792159ff58c372c80106a3e050e7bc) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t sceneID) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景ID。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetDescription](gameservice_game_performance.md#ga32193247c7f59a29920b5ec084a89a6c) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const char \*description) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景描述。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetSubSceneID](gameservice_game_performance.md#gaf66ab2b453b1f9e5df8173f839490540) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const char \*subSceneID) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置子场景ID。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetSubDescription](gameservice_game_performance.md#ga1d6ed7ffa24f5002ffbd799877467056) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const char \*subDescription) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置子场景描述。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetImportanceLevel](gameservice_game_performance.md#ga5a7748133e83c9aebaa439e0d97fe742) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const [GamePerformance_SceneImportanceLevel](gameservice_game_performance.md#gaf6bbf14a7010d4e99e6c758a718a08a6) importanceLevel) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景重要程度。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetSceneFrequency](gameservice_game_performance.md#ga3743a3ad2a364d6b039b2dbc1213f04a) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t sceneFrequency) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置该场景在一局游戏中出现的次数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetSceneTime](gameservice_game_performance.md#gaa7d8eab6076c00e220da385a51016847) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t sceneTime) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景持续时间。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetRecommendedCpuLevel](gameservice_game_performance.md#ga423176ac542a8058fd4bdc31e19e49fb) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const [GamePerformance_CpuLevel](gameservice_game_performance.md#ga11ac456fd1b33d0b1f6220af5e5cd1ce) recommendedCpuLevel) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的CPU等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetRecommendedGpuLevel](gameservice_game_performance.md#gaf7bb4de842d1045434417997abb12365) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const [GamePerformance_GpuLevel](gameservice_game_performance.md#ga48d14f66a8d484b497157458dd13a473) recommendedGpuLevel) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的GPU等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetRecommendedDdrLevel](gameservice_game_performance.md#ga919d39c5eaa6e8e0a1f88c42f4d55264) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const [GamePerformance_DdrLevel](gameservice_game_performance.md#gaec1b60b592a13ea85774a4d2ec8581bb) recommendedDdrLevel) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的DDR等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetMaxFrameRate](gameservice_game_performance.md#gad672cb46e420b0cee29da39d4009a7c9) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t maxFrameRate) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景最大帧率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetCurrentFrameRate](gameservice_game_performance.md#ga70f297a098b963e0216cf1fc0b2d3075) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t currentFrameRate) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景当前帧率。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetKeyThread](gameservice_game_performance.md#gaa41913e398bd82a136497889c4c40435) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const char \*keyThread) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置关键线程。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetDrawCallCount](gameservice_game_performance.md#ga8504590e1f52eba1ab01f9e29d5344e3) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t drawCallCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均Drawcall数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetVertexCount](gameservice_game_performance.md#ga5a10d96f46fbc5353d4c077970b5b3b7) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t vertexCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均模型顶点数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetTriangleCount](gameservice_game_performance.md#ga98ba98ee175a97bc9b40dfb4576194ea) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t triangleCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均模型三角形数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetShaderCount](gameservice_game_performance.md#gacc04bf99a463910cfdf3e96e0d1f7168) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t shaderCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均shader数量。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetTextureCount](gameservice_game_performance.md#gac374255a0c99f721ff7227e2c9a599d3) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t textureCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均纹理数量。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetMeshCount](gameservice_game_performance.md#ga00ab8ad16a928499daf8359fed8343b8) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t meshCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均mesh数量。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetChannelCount](gameservice_game_performance.md#ga4d6f34ef3b653c79c110c0fd35a5cca6) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t channelCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧渲染的通道数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_SceneInfo_SetParticipantCount](gameservice_game_performance.md#ga3a3eaf50d555e6539c0f61543bc7898e) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo, const int64_t participantCount) | 为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景下的同屏人数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UpdateSceneInfo](gameservice_game_performance.md#gad9504bae5e5b570e55bdf7f84a7a05bf) ([GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7) \*sceneInfo) | 更新游戏场景信息。 |
| **游戏网络信息（NetInfo）相关**  调用HMS_GamePerformance_UpdateNetInfo前必须已设置totalLatency。 | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreateNetInfo](gameservice_game_performance.md#ga7c2084205b1c6402f6c7697aa93ea08e) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*\*netInfo) | 创建[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例，该实例在[HMS_GamePerformance_UpdateNetInfo](gameservice_game_performance.md#ga29ff530f9f37560359fdd0d28ba6275b)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyNetInfo](gameservice_game_performance.md#ga7e97470d2e305c3777438ba7cc524cac) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*\*netInfo) | 当[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_NetInfo_SetTotalLatency](gameservice_game_performance.md#gaf2b2757c599992d8eb90767513abef59) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo, const int64_t total) | 为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置总网络时延。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_NetInfo_SetUplinkLatency](gameservice_game_performance.md#gaa0876f5a71061d68f084d40d2b1039e2) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo, const int64_t up) | 为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置上行网络时延。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_NetInfo_SetDownlinkLatency](gameservice_game_performance.md#ga1edfa8aa64d9773b3b768e1653690479) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo, const int64_t down) | 为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置下行网络时延。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_NetInfo_SetServerLatency](gameservice_game_performance.md#ga5920ded727e6ca21760b82d5586064b9) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo, const int64_t server) | 为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置服务器网络时延。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_NetInfo_SetNetLoad](gameservice_game_performance.md#ga74aab7c053e2bf62aacef57ea223aa28) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo, const [GamePerformance_NetLoad](gameservice_game_performance.md#ga517e25164876d3727c407c887943aee2) netLoad) | 为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置网络负载。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UpdateNetInfo](gameservice_game_performance.md#ga29ff530f9f37560359fdd0d28ba6275b) ([GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097) \*netInfo) | 更新游戏网络信息。 |
| **游戏玩家信息（PlayerInfo）相关**  gamePlayerId、teamPlayerId和thirdOpenId不能同时为空。 | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreatePlayerInfo](gameservice_game_performance.md#ga97925740bdc7df3aefbd482304294208) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*\*playerInfo) | 创建[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例，该实例在[HMS_GamePerformance_UpdatePlayerInfo](gameservice_game_performance.md#ga71c7be26b9531af9bcd807e3255c4e6f)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyPlayerInfo](gameservice_game_performance.md#ga42254ab6d5c9a8ec61f512d1e2903256) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*\*playerInfo) | 当[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PlayerInfo_SetGamePlayerId](gameservice_game_performance.md#gaccabd2811fc0e84e95a50219b34f1814) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*playerInfo, const char \*gamePlayerId) | 为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置游戏玩家ID。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PlayerInfo_SetTeamPlayerId](gameservice_game_performance.md#gaa5068c2f80ffc184cbebb03f22ece595) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*playerInfo, const char \*teamPlayerId) | 为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置团队玩家ID。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_PlayerInfo_SetThirdOpenId](gameservice_game_performance.md#ga875a2f1dad9091927ada365f6e9b6d5d) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*playerInfo, const char \*thirdOpenId) | 为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置游戏官方账号。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UpdatePlayerInfo](gameservice_game_performance.md#ga71c7be26b9531af9bcd807e3255c4e6f) ([GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842) \*playerInfo) | 更新游戏玩家信息。 |
| **订阅相关** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_RegisterThermalLevelChangedCallback](gameservice_game_performance.md#gaa73a9464dbe4a973e7aed559835adbc6) ([GamePerformance_DeviceInfoType](gameservice_game_performance.md#ga3ebb81788405856534d8fb3cd6194ca4) \*types[], size_t size, [GamePerformance_ThermalLevelChangedCallback](gameservice_game_performance.md#ga94e7e85a3f0ad0b495b2c525a15ebc8e) callback, void \*userData) | 订阅温度变化事件，注册温度变化回调，当达到触发点时，将调用回调函数。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UnregisterThermalLevelChangedCallback](gameservice_game_performance.md#ga306734f0bee9af7697b5fbfa19bafec0) ([GamePerformance_ThermalLevelChangedCallback](gameservice_game_performance.md#ga94e7e85a3f0ad0b495b2c525a15ebc8e) callback) | 取消注册指定温度变化回调。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_UnregisterAllThermalLevelChangedCallbacks](gameservice_game_performance.md#ga0f2cf9152a9421d00bb0c03683b3f57d) (void) | 取消注册所有温度变化回调。 |
| **查询温度信息** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_CreateThermalInfoQueryParameters](gameservice_game_performance.md#gad3e60ec2d47a5068206bc3e1f217acc2) ([GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) \*\*parameters) | 创建[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例，该实例在[HMS_GamePerformance_QueryThermalInfo](gameservice_game_performance.md#gab7cb47e0dc3cce1169a8104827f7edb7)方法中使用。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyThermalInfoQueryParameters](gameservice_game_performance.md#ga6b9314f647ed520b11b9dfa4fbc40351) ([GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) \*\*parameters) | 当[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例不再使用，销毁该实例。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ThermalInfoQueryParameters_SetNeedsPrediction](gameservice_game_performance.md#ga7ce2e82b511a0158d93d2ee147536ee7) ([GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) \*parameters, const bool needsPrediction) | 为[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例设置是否需要预测温升趋势。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ThermalInfoQueryParameters_SetTargetThermalLevel](gameservice_game_performance.md#ga5cb94581ca23d465933e9316fdb0605d) ([GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) \*parameters, const int32_t targetThermalLevel) | 为[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例设置预测温升趋势的目标温度等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_QueryThermalInfo](gameservice_game_performance.md#gab7cb47e0dc3cce1169a8104827f7edb7) ([GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788) \*parameters，[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*\*thermalInfo) | 查询温度信息。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyThermalInfo](gameservice_game_performance.md#gacc640a4e15fe9cab1f8bccb652d77e59) ([GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*\*thermalInfo) | 当[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例不再使用，销毁该实例。 |
| **查询GPU信息** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_QueryGpuInfo](gameservice_game_performance.md#ga93f67c2befdb52f4b59893a7a300f292) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*\*gpuInfo) | 查询GPU信息。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyGpuInfo](gameservice_game_performance.md#ga249433eea6a463cb2401e7bbbbcd19dd) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*\*gpuInfo) | 当[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例不再使用，销毁该实例。 |
| **解析温度信息** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DeviceInfo_GetThermalInfo](gameservice_game_performance.md#ga233f517841cc5ab435a1e4fa8cd1d2de) ([GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) \*deviceInfo, [GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*\*thermalInfo) | 从设备信息[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)中获取温度信息[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ThermalInfo_GetThermalMargin](gameservice_game_performance.md#gaf64ba82ad7342aeef688f5f515e86765) ([GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*thermalInfo, int32_t \*thermalMargin) | 从温度信息[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温度时间裕量。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ThermalInfo_GetThermalTrend](gameservice_game_performance.md#ga4e0b7380232ea2120f017cf717d66f5f) ([GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*thermalInfo, int32_t \*thermalTrend) | 从[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温升趋势。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_ThermalInfo_GetThermalLevel](gameservice_game_performance.md#ga36713ebcb8a94fd99772965437c18b7f) ([GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a) \*thermalInfo, int32_t \*thermalLevel) | 从[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温度等级。 |
| **解析GPU信息** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DeviceInfo_GetGpuInfo](gameservice_game_performance.md#ga028805183830f3638fb9b122a934d30a) ([GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) \*deviceInfo, [GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*\*gpuInfo) | 从设备信息[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)中获取GPU信息[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetGpuLoadLevel](gameservice_game_performance.md#ga2542ab4c2a7a8ea411f5ca78236f3057) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*gpuLoadLevel) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU负载信息。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetVertexLoadLevel](gameservice_game_performance.md#gab2c0f4d08ce347fc2ce57cd4f75a207d) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*vertexLoadLevel) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU顶点处理负载等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetFragmentLoadLevel](gameservice_game_performance.md#ga9ed72dbe4214471b0c62888e220c535b) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*fragmentLoadLevel) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU片元处理负载等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetTextureLoadLevel](gameservice_game_performance.md#ga0b690f0f661dcc5b552e1c3b0a6c48b0) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*textureLoadLevel) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU纹理处理负载等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetBandwidthLoadLevel](gameservice_game_performance.md#ga798a410d53057a8735c342c41066e286) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*bandwidthLoadLevel) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU带宽负载等级。 |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_GpuInfo_GetCurrentFrequency](gameservice_game_performance.md#ga54d57643697d513fb1d2f94fa5d01633) ([GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113) \*gpuInfo, int32_t \*currentFrequency) | 从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU频点信息。 |
| **设备信息（DeviceInfo）相关** | |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) [HMS_GamePerformance_DestroyDeviceInfo](gameservice_game_performance.md#gaf8031fd101ee970aa0339aed14d4507e) ([GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80) \*\*deviceInfo) | 当[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)实例不再使用，销毁该实例。 |

## 类型定义说明

支持设备PhonePC/2in1Tablet

### GamePerformance_ConfigInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_ConfigInfo GamePerformance_ConfigInfo
```

**描述**

定义游戏配置信息。

**起始版本：**5.0.2(14)

### GamePerformance_CpuLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_CpuLevel GamePerformance_CpuLevel
```

**描述**

定义CPU等级。

**起始版本：**5.0.2(14)

### GamePerformance_DdrLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_DdrLevel GamePerformance_DdrLevel
```

**描述**

定义DDR等级。

**起始版本：**5.0.2(14)

### GamePerformance_DeviceInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_DeviceInfo GamePerformance_DeviceInfo
```

**描述**

定义设备信息。

**起始版本：**5.0.2(14)

### GamePerformance_DeviceInfoType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_DeviceInfoType GamePerformance_DeviceInfoType
```

**描述**

定义设备信息类型。

**起始版本：**5.0.2(14)

### GamePerformance_EngineType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_EngineType GamePerformance_EngineType
```

**描述**

定义游戏引擎类型。

**起始版本：**5.0.2(14)

### GamePerformance_ErrorCode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_ErrorCode GamePerformance_ErrorCode
```

**描述**

定义错误码。

**起始版本：**5.0.2(14)

### GamePerformance_GameType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_GameType GamePerformance_GameType
```

**描述**

定义游戏类型。

**起始版本：**5.0.2(14)

### GamePerformance_GpuInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_GpuInfo GamePerformance_GpuInfo
```

**描述**

定义GPU信息。

**起始版本：**5.0.2(14)

### GamePerformance_GpuLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_GpuLevel GamePerformance_GpuLevel
```

**描述**

定义GPU等级。

**起始版本：**5.0.2(14)

### GamePerformance_InitParameters

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_InitParameters GamePerformance_InitParameters
```

**描述**

定义初始化参数。

**起始版本：**5.0.2(14)

### GamePerformance_NetInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_NetInfo GamePerformance_NetInfo
```

**描述**

定义游戏网络信息。

**起始版本：**5.0.2(14)

### GamePerformance_NetLoad

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_NetLoad GamePerformance_NetLoad
```

**描述**

定义网络负载等级。

**起始版本：**5.0.2(14)

### GamePerformance_PackageInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_PackageInfo GamePerformance_PackageInfo
```

**描述**

定义包信息。

**起始版本：**5.0.2(14)

### GamePerformance_PictureQualityLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_PictureQualityLevel GamePerformance_PictureQualityLevel
```

**描述**

定义画质等级。

**起始版本：**5.0.2(14)

### GamePerformance_PlayerInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_PlayerInfo GamePerformance_PlayerInfo
```

**描述**

定义游戏玩家信息。

**起始版本：**5.0.2(14)

### GamePerformance_SceneImportanceLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum GamePerformance_SceneImportanceLevel GamePerformance_SceneImportanceLevel
```

**描述**

定义场景重要程度。

**起始版本：**5.0.2(14)

### GamePerformance_SceneInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_SceneInfo GamePerformance_SceneInfo
```

**描述**

定义游戏场景信息。

**起始版本：**5.0.2(14)

### GamePerformance_ThermalInfo

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_ThermalInfo GamePerformance_ThermalInfo
```

**描述**

定义温度信息。

**起始版本：**5.0.2(14)

### GamePerformance_ThermalInfoQueryParameters

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct GamePerformance_ThermalInfoQueryParameters GamePerformance_ThermalInfoQueryParameters
```

**描述**

定义温度信息的查询参数。

**起始版本：**5.0.2(14)

### GamePerformance_ThermalLevelChangedCallback

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void(*GamePerformance_ThermalLevelChangedCallback) (GamePerformance_DeviceInfo *deviceInfo, void *userData)
```

**描述**

[HMS_GamePerformance_RegisterThermalLevelChangedCallback](gameservice_game_performance.md#gaa73a9464dbe4a973e7aed559835adbc6)中使用的回调函数。当温度等级改变并且温度等级小于3时，该函数将被调用一次。当温度等级大于或等于3级时，该函数将每10秒调用一次。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| deviceInfo | 设备详细信息[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)。 |
| userData | 用户指定的数据。用户自定义传参。 |

## 枚举类型说明

支持设备PhonePC/2in1Tablet

### GamePerformance_CpuLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_CpuLevel
```

**描述**

定义CPU等级。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_CPU_LEVEL_LOW | 低。 |
| GAME_PERFORMANCE_CPU_LEVEL_MIDDLE | 中。 |
| GAME_PERFORMANCE_CPU_LEVEL_HIGH | 高。 |

### GamePerformance_DdrLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_DdrLevel
```

**描述**

定义DDR等级。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_DDR_LEVEL_LOW | 低。 |
| GAME_PERFORMANCE_DDR_LEVEL_MIDDLE | 中。 |
| GAME_PERFORMANCE_DDR_LEVEL_HIGH | 高。 |

### GamePerformance_DeviceInfoType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_DeviceInfoType
```

**描述**

定义设备信息类型。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_DEVICEINFO_TYPE_THERMAL | 温度。 |
| GAME_PERFORMANCE_DEVICEINFO_TYPE_GPU | GPU。 |

### GamePerformance_EngineType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_EngineType
```

**描述**

定义游戏引擎类型。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_ENGINE_TYPE_UNITY | UNITY。 |
| GAME_PERFORMANCE_ENGINE_TYPE_UNREAL | UNREAL。 |
| GAME_PERFORMANCE_ENGINE_TYPE_MESSIAH | MESSIAH。 |
| GAME_PERFORMANCE_ENGINE_TYPE_COCOS | COCOS。 |
| GAME_PERFORMANCE_ENGINE_TYPE_OTHERS | 其他引擎类型。 |

### GamePerformance_ErrorCode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_ErrorCode
```

**描述**

定义错误码。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_SUCCESS | 成功。 |
| GAME_PERFORMANCE_PARAM_INVALID | 无效参数。 |
| GAME_PERFORMANCE_INTERNAL_ERROR | 系统内部错误。 |
| GAME_PERFORMANCE_AUTH_FAILED | 认证失败。 |
| GAME_PERFORMANCE_INVALID_REQUEST | 无效请求。 |

### GamePerformance_GameType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_GameType
```

**描述**

定义游戏类型。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_GAME_TYPE_MOBA | 多人在线战术竞技。 |
| GAME_PERFORMANCE_GAME_TYPE_RPG | 角色扮演。 |
| GAME_PERFORMANCE_GAME_TYPE_FPS | 第一人称射击类。 |
| GAME_PERFORMANCE_GAME_TYPE_FTG | 格斗游戏。 |
| GAME_PERFORMANCE_GAME_TYPE_RAC | 竞速游戏。 |
| GAME_PERFORMANCE_GAME_TYPE_OTHERS | 其他游戏类型。 |

### GamePerformance_GpuLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_GpuLevel
```

**描述**

定义GPU等级。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_GPU_LEVEL_LOW | 低。 |
| GAME_PERFORMANCE_GPU_LEVEL_MIDDLE | 中。 |
| GAME_PERFORMANCE_GPU_LEVEL_HIGH | 高。 |

### GamePerformance_NetLoad

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_NetLoad
```

**描述**

定义网络负载等级。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_NET_LOAD_LIGHT | 轻度负载。 |
| GAME_PERFORMANCE_NET_LOAD_MODERATE | 中度负载。 |
| GAME_PERFORMANCE_NET_LOAD_HEAVY | 重度负载。 |

### GamePerformance_PictureQualityLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_PictureQualityLevel
```

**描述**

定义画质等级。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_PQL_SMOOTH | 流畅。 |
| GAME_PERFORMANCE_PQL_BALANCED | 均衡。 |
| GAME_PERFORMANCE_PQL_HD | 高清。 |
| GAME_PERFORMANCE_PQL_HDR | HDR高清。 |
| GAME_PERFORMANCE_PQL_UHD | 超高清。 |

### GamePerformance_SceneImportanceLevel

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum GamePerformance_SceneImportanceLevel
```

**描述**

定义游戏场景重要程度，重要程度从1到5递增。

**起始版本：**5.0.2(14)

| 枚举值 | 描述 |
| --- | --- |
| GAME_PERFORMANCE_SIL_LEVEL1 | 等级1。 |
| GAME_PERFORMANCE_SIL_LEVEL2 | 等级2。 |
| GAME_PERFORMANCE_SIL_LEVEL3 | 等级3。 |
| GAME_PERFORMANCE_SIL_LEVEL4 | 等级4。 |
| GAME_PERFORMANCE_SIL_LEVEL5 | 等级5。 |

## 函数说明

支持设备PhonePC/2in1Tablet

### HMS_GamePerformance_ConfigInfo_SetAntiAliasingEnabled()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetAntiAliasingEnabled (GamePerformance_ConfigInfo *configInfo, const bool antiAliasingEnabled)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置是否开启抗锯齿。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| antiAliasingEnabled | 是否开启抗锯齿。   - true：开启 - false：不开启   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetCurrentFrameRate()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetCurrentFrameRate (GamePerformance_ConfigInfo *configInfo, const int64_t currentFrameRate)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前帧率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| currentFrameRate | 当前帧率。取值范围为[1, 144]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetCurrentPictureQualityLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetCurrentPictureQualityLevel (GamePerformance_ConfigInfo *configInfo, const GamePerformance_PictureQualityLevel currentPictureQualityLevel)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前画质等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| currentPictureQualityLevel | 当前画质等级[GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetCurrentResolution()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetCurrentResolution (GamePerformance_ConfigInfo *configInfo, const char *currentResolution)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置当前分辨率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| currentResolution | 当前分辨率。格式AxB（如1260x1980），字符长度范围：[1, 32]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetHdModeEnabled()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetHdModeEnabled (GamePerformance_ConfigInfo *configInfo, const bool hdModeEnabled)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置开启高清模式。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| hdModeEnabled | 是否开启高清模式。   - true：开启 - false：不开启   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetMaxFrameRate()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetMaxFrameRate (GamePerformance_ConfigInfo *configInfo, const int64_t maxFrameRate)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大帧率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| maxFrameRate | 最大帧率。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetMaxPictureQualityLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetMaxPictureQualityLevel (GamePerformance_ConfigInfo *configInfo, const GamePerformance_PictureQualityLevel maxPictureQualityLevel)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大画质等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| maxPictureQualityLevel | 支持的画质最高等级[GamePerformance_PictureQualityLevel](gameservice_game_performance.md#ga64fd3d566be9f8240d0f474d52c292dd)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetMaxResolution()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetMaxResolution (GamePerformance_ConfigInfo *configInfo, const char *maxResolution)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置最大分辨率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| maxResolution | 最大分辨率。格式AxB（如1260x1980），字符长度范围：[1, 32]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetMultithreadingEnabled()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetMultithreadingEnabled (GamePerformance_ConfigInfo *configInfo, const bool multithreadingEnabled)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置开启多线程。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| multithreadingEnabled | 是否开启多线程。   - true：开启 - false：不开启   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetParticleEnabled()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetParticleEnabled (GamePerformance_ConfigInfo *configInfo, const bool particleEnabled)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置粒子效果。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| particleEnabled | 是否开启粒子效果。   - true：开启 - false：不开启   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ConfigInfo_SetShadowEnabled()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ConfigInfo_SetShadowEnabled (GamePerformance_ConfigInfo *configInfo, const bool shadowEnabled)
```

**描述**

为[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例设置是否开启阴影。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |
| shadowEnabled | 是否开启阴影。   - true：开启 - false：不开启   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_CreateConfigInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreateConfigInfo (GamePerformance_ConfigInfo **configInfo)
```

**描述**

创建[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例，该实例在[HMS_GamePerformance_UpdateConfigInfo](gameservice_game_performance.md#ga6fe77ea4f43939333c7c3b07e1204448)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 二级指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreateInitParameters()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreateInitParameters (GamePerformance_InitParameters **initParameters)
```

**描述**

创建[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例，该实例在[HMS_GamePerformance_Init](gameservice_game_performance.md#ga1045d9d8f4e7972b44ff95571afca8f9)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| initParameters | 二级指针指向[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)初始化参数实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreateNetInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreateNetInfo (GamePerformance_NetInfo **netInfo)
```

**描述**

创建[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例，该实例在[HMS_GamePerformance_UpdateNetInfo](gameservice_game_performance.md#ga29ff530f9f37560359fdd0d28ba6275b)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 二级指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreatePackageInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreatePackageInfo (GamePerformance_PackageInfo **packageInfo)
```

**描述**

创建[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例，该实例在[HMS_GamePerformance_UpdatePackageInfo](gameservice_game_performance.md#ga317ba7027076ce06ae73a6188bc3b129)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 二级指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreatePlayerInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreatePlayerInfo (GamePerformance_PlayerInfo **playerInfo)
```

**描述**

创建[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例，该实例在[HMS_GamePerformance_UpdatePlayerInfo](gameservice_game_performance.md#ga71c7be26b9531af9bcd807e3255c4e6f)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 二级指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreateSceneInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreateSceneInfo (GamePerformance_SceneInfo **sceneInfo)
```

**描述**

创建[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例，该实例在[HMS_GamePerformance_UpdateSceneInfo](gameservice_game_performance.md#gad9504bae5e5b570e55bdf7f84a7a05bf)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 二级指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_CreateThermalInfoQueryParameters()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_CreateThermalInfoQueryParameters (GamePerformance_ThermalInfoQueryParameters **parameters)
```

**描述**

创建[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例，该实例在[HMS_GamePerformance_QueryThermalInfo](gameservice_game_performance.md#gab7cb47e0dc3cce1169a8104827f7edb7)方法中使用。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| parameters | 二级指针指向[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。 |

### HMS_GamePerformance_DestroyConfigInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyConfigInfo (GamePerformance_ConfigInfo **configInfo)
```

**描述**

当[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 二级指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyDeviceInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyDeviceInfo (GamePerformance_DeviceInfo **deviceInfo)
```

**描述**

当[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| deviceInfo | 二级指针指向[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyGpuInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyGpuInfo (GamePerformance_GpuInfo **gpuInfo)
```

**描述**

当[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 二级指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyInitParameters()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyInitParameters (GamePerformance_InitParameters **initParameters)
```

**描述**

当[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| initParameters | 二级指针指向[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyNetInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyNetInfo (GamePerformance_NetInfo **netInfo)
```

**描述**

当[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 二级指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyPackageInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyPackageInfo (GamePerformance_PackageInfo **packageInfo)
```

**描述**

当[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 二级指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyPlayerInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyPlayerInfo (GamePerformance_PlayerInfo **playerInfo)
```

**描述**

当[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 二级指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroySceneInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroySceneInfo (GamePerformance_SceneInfo **sceneInfo)
```

**描述**

当[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 二级指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyThermalInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyThermalInfo (GamePerformance_ThermalInfo **thermalInfo)
```

**描述**

当[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| thermalInfo | 二级指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DestroyThermalInfoQueryParameters()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DestroyThermalInfoQueryParameters (GamePerformance_ThermalInfoQueryParameters **parameters)
```

**描述**

当[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例不再使用，销毁该实例。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| parameters | 二级指针指向[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DeviceInfo_GetGpuInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DeviceInfo_GetGpuInfo (GamePerformance_DeviceInfo *deviceInfo, GamePerformance_GpuInfo **gpuInfo)
```

**描述**

从设备信息[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)中获取GPU信息[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| deviceInfo | 指针指向[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)实例。该值不可以为空，否则将返回错误码。 |
| gpuInfo | 二级指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_DeviceInfo_GetThermalInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_DeviceInfo_GetThermalInfo (GamePerformance_DeviceInfo *deviceInfo, GamePerformance_ThermalInfo **thermalInfo)
```

**描述**

从设备信息[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)中获取温度信息[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| deviceInfo | 指针指向[GamePerformance_DeviceInfo](gameservice_game_performance.md#ga530e1cf28aa5c4d0b355dc053ce27e80)实例。该值不可以为空，否则将返回错误码。 |
| thermalInfo | 二级指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetBandwidthLoadLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetBandwidthLoadLevel (GamePerformance_GpuInfo *gpuInfo, int32_t *bandwidthLoadLevel)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU带宽负载等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码。 |
| bandwidthLoadLevel | GPU带宽负载等级，取值范围为[1,10]区间的整数。值越大表示负载越高。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetCurrentFrequency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetCurrentFrequency (GamePerformance_GpuInfo *gpuInfo, int32_t *currentFrequency)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU频点信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码。 |
| currentFrequency | GPU频点信息，单位：KHz。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetFragmentLoadLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetFragmentLoadLevel (GamePerformance_GpuInfo *gpuInfo, int32_t *fragmentLoadLevel)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU片元处理负载等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码 |
| fragmentLoadLevel | GPU片元处理负载等级，取值范围为[1,10]区间的整数。值越大表示负载越高。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetGpuLoadLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetGpuLoadLevel (GamePerformance_GpuInfo *gpuInfo, int32_t *gpuLoadLevel)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU负载信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码。 |
| gpuLoadLevel | GPU负载信息，取值范围为[1,10]区间的整数。值越大表示负载越高。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetTextureLoadLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetTextureLoadLevel (GamePerformance_GpuInfo *gpuInfo, int32_t *textureLoadLevel)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU纹理处理负载等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码 |
| textureLoadLevel | GPU纹理处理负载等级，取值范围为[1,10]区间的整数。值越高表示负载越高。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_GpuInfo_GetVertexLoadLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_GpuInfo_GetVertexLoadLevel (GamePerformance_GpuInfo *gpuInfo, int32_t *vertexLoadLevel)
```

**描述**

从[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)中获取GPU顶点处理负载等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码 |
| vertexLoadLevel | GPU顶点处理负载等级，取值范围为[1,10]区间的整数。值越大表示负载越高。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_Init()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_Init (GamePerformance_InitParameters *initParameters)
```

**描述**

初始化游戏场景感知。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| initParameters | 指针指向[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_AUTH_FAILED：认证失败。 |

### HMS_GamePerformance_InitParameters_SetAppVersion()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_InitParameters_SetAppVersion (GamePerformance_InitParameters *initParameters,const char *appVersion)
```

**描述**

为[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例设置版本号。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| initParameters | 指针指向[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例。该值不可以为空，否则将返回错误码。 |
| appVersion | 游戏版本号。字符长度范围：[1, 64]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_InitParameters_SetBundleName()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_InitParameters_SetBundleName (GamePerformance_InitParameters *initParameters, const char *bundleName)
```

**描述**

为[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例设置包名。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| initParameters | 指针指向[GamePerformance_InitParameters](gameservice_game_performance.md#ga9ba0e813bb05d37656f9973a35fa0411)实例。该值不可以为空，否则将返回错误码。 |
| bundleName | 游戏包名。字符长度范围：[1, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_NetInfo_SetDownlinkLatency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_NetInfo_SetDownlinkLatency (GamePerformance_NetInfo *netInfo, const int64_t down)
```

**描述**

为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置下行网络时延。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |
| down | 下行网络时延，单位：毫秒（ms）。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_NetInfo_SetNetLoad()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_NetInfo_SetNetLoad (GamePerformance_NetInfo *netInfo, const GamePerformance_NetLoad netLoad)
```

**描述**

为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置网络负载。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |
| netLoad | 网络负载[GamePerformance_NetLoad](gameservice_game_performance.md#ga638c2b6f6d0dda3138e34869635b2dd4)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_NetInfo_SetServerLatency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_NetInfo_SetServerLatency (GamePerformance_NetInfo *netInfo, const int64_t server)
```

**描述**

为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置服务器网络时延。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |
| server | 服务器网络时延，单位：毫秒（ms）。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_NetInfo_SetTotalLatency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_NetInfo_SetTotalLatency (GamePerformance_NetInfo *netInfo, const int64_t total)
```

**描述**

为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置总网络时延。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |
| total | 总网络时延，单位：毫秒（ms）。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_NetInfo_SetUplinkLatency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_NetInfo_SetUplinkLatency (GamePerformance_NetInfo *netInfo, const int64_t up)
```

**描述**

为[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例设置上行网络时延。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |
| up | 上行网络时延，单位：毫秒（ms）。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetAppVersion()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetAppVersion (GamePerformance_PackageInfo *packageInfo, const char *appVersion)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置游戏版本号。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| appVersion | 游戏版本号。字符长度范围：[1, 64]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetBundleName()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetBundleName (GamePerformance_PackageInfo *packageInfo, const char *bundleName)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置包名。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| bundleName | 游戏包名。字符长度范围：[1, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetEngineType()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetEngineType (GamePerformance_PackageInfo *packageInfo, const GamePerformance_EngineType engineType)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置引擎类型。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| engineType | 引擎类型[GamePerformance_EngineType](gameservice_game_performance.md#ga449d5fa8c8ee0fbea9188fd345401462)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetEngineVersion()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetEngineVersion (GamePerformance_PackageInfo *packageInfo, const char *engineVersion)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置引擎版本号。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| engineVersion | 游戏引擎版本号。字符长度范围：[0, 64]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetGameType()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetGameType (GamePerformance_PackageInfo *packageInfo, const GamePerformance_GameType gameType)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置游戏类型。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| gameType | 游戏类型[GamePerformance_GameType](gameservice_game_performance.md#ga1e1370020b763cb4cce215d955ebb78d)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PackageInfo_SetVulkanSupported()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PackageInfo_SetVulkanSupported (GamePerformance_PackageInfo *packageInfo, const bool vulkanSupported)
```

**描述**

为[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例设置是否支持vulkan。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |
| vulkanSupported | 是否支持vulkan。   - true：支持 - false：不支持   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PlayerInfo_SetGamePlayerId()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PlayerInfo_SetGamePlayerId (GamePerformance_PlayerInfo *playerInfo, const char *gamePlayerId)
```

**描述**

为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置游戏玩家ID。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。该值不可以为空，否则将返回错误码。 |
| gamePlayerId | 游戏玩家ID。字符长度范围：[0, 256]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PlayerInfo_SetTeamPlayerId()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PlayerInfo_SetTeamPlayerId (GamePerformance_PlayerInfo *playerInfo, const char *teamPlayerId)
```

**描述**

为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置团队玩家ID。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。该值不可以为空，否则将返回错误码。 |
| teamPlayerId | 团队玩家ID。字符长度范围：[0, 256]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_PlayerInfo_SetThirdOpenId()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_PlayerInfo_SetThirdOpenId (GamePerformance_PlayerInfo *playerInfo, const char *thirdOpenId)
```

**描述**

为[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例设置游戏官方账号。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。该值不可以为空，否则将返回错误码。 |
| thirdOpenId | 游戏官方账号。字符长度范围：[0, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_QueryGpuInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_QueryGpuInfo (GamePerformance_GpuInfo **gpuInfo)
```

**描述**

查询GPU信息。

说明

Mali系列GPU不支持采集GPU信息，无法获取设备GPU信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| gpuInfo | 二级指针指向[GamePerformance_GpuInfo](gameservice_game_performance.md#gae85f740f82b3ca3f7ec9892d2f81a113)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_QueryThermalInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_QueryThermalInfo (GamePerformance_ThermalInfoQueryParameters *parameters, GamePerformance_ThermalInfo **thermalInfo)
```

**描述**

查询温度信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| parameters | 指针指向[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例。该值不可以为空，否则将返回错误码。 |
| thermalInfo | 二级指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_RegisterThermalLevelChangedCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_RegisterThermalLevelChangedCallback (GamePerformance_DeviceInfoType *types[], size_t size, GamePerformance_ThermalLevelChangedCallback callback, void *userData)
```

**描述**

订阅温度变化事件，注册温度变化回调，当达到触发点时，将调用回调函数。

当温度等级改变并且温度等级小于3档时，该函数将被调用一次。当温度等级大于或等于3档时，该函数将每10秒调用一次。

说明

Mali系列GPU不支持采集GPU信息，无法获取设备GPU信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| types[] | 注册回调的设备信息类型[GamePerformance_DeviceInfoType](gameservice_game_performance.md#ga3ebb81788405856534d8fb3cd6194ca4)。 |
| size | types数组的长度。 |
| callback | 回调函数[GamePerformance_ThermalLevelChangedCallback](gameservice_game_performance.md#ga94e7e85a3f0ad0b495b2c525a15ebc8e)。 |
| userData | 用户指定数据。用户自定义任意类型，callback透传返回。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_SceneInfo_SetChannelCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetChannelCount (GamePerformance_SceneInfo *sceneInfo, const int64_t channelCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧渲染的通道数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| channelCount | 每帧渲染的通道数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetCurrentFrameRate()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetCurrentFrameRate (GamePerformance_SceneInfo *sceneInfo, const int64_t currentFrameRate)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景当前帧率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| currentFrameRate | 场景当前帧率。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetDescription()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetDescription (GamePerformance_SceneInfo *sceneInfo, const char *description)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景描述。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| description | 游戏场景描述（自定义描述）。字符长度范围：[0, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetDrawCallCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetDrawCallCount (GamePerformance_SceneInfo *sceneInfo, const int64_t drawCallCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均Drawcall数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| drawCallCount | 每帧的平均Drawcall数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetImportanceLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetImportanceLevel (GamePerformance_SceneInfo *sceneInfo, const GamePerformance_SceneImportanceLevel importanceLevel)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景重要程度。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| importanceLevel | 场景重要程度[GamePerformance_SceneImportanceLevel](gameservice_game_performance.md#ga59c720e67f9586ae4f24223be1ae3dc5)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetKeyThread()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetKeyThread (GamePerformance_SceneInfo *sceneInfo, const char *keyThread)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置关键线程。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| keyThread | 该场景下的关键线程。   - render：渲染线程 - logic：逻辑线程 - net：网络线程   按照 render|xxx|logic|xxx 格式传入。字符长度范围：[0, 32]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetMaxFrameRate()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetMaxFrameRate (GamePerformance_SceneInfo *sceneInfo, const int64_t maxFrameRate)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景最大帧率。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| maxFrameRate | 场景最大帧率。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetMeshCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetMeshCount (GamePerformance_SceneInfo *sceneInfo, const int64_t meshCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均mesh数量。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| meshCount | 每帧的平均mesh数量。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetParticipantCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetParticipantCount (GamePerformance_SceneInfo *sceneInfo, const int64_t participantCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景下的同屏人数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| participantCount | 场景下的同屏人数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetRecommendedCpuLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetRecommendedCpuLevel (GamePerformance_SceneInfo *sceneInfo, const GamePerformance_CpuLevel recommendedCpuLevel)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的CPU等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| recommendedCpuLevel | 推荐的CPU等级[GamePerformance_CpuLevel](gameservice_game_performance.md#ga4d30bee20aca3ea7082302ae7164a196)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetRecommendedDdrLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetRecommendedDdrLevel (GamePerformance_SceneInfo *sceneInfo, const GamePerformance_DdrLevel recommendedDdrLevel)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的DDR等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| recommendedDdrLevel | 推荐的DDR等级[GamePerformance_DdrLevel](gameservice_game_performance.md#ga57b549a68edbc9c84843040beb886389)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetRecommendedGpuLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetRecommendedGpuLevel (GamePerformance_SceneInfo *sceneInfo, const GamePerformance_GpuLevel recommendedGpuLevel)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置推荐的GPU等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| recommendedGpuLevel | 推荐的GPU等级[GamePerformance_GpuLevel](gameservice_game_performance.md#ga12e1ee7ac06fc6bd25a87cce66d2a632)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetSceneFrequency()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetSceneFrequency (GamePerformance_SceneInfo *sceneInfo, const int64_t sceneFrequency)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置该场景在一局游戏中出现的次数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| sceneFrequency | 该场景在一局游戏中出现的次数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetSceneID()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetSceneID (GamePerformance_SceneInfo *sceneInfo, const int64_t sceneID)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景ID。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| sceneID | 场景ID。   - 0：回切场景标识结束 - 1：游戏启动 - 2：游戏内更新 - 3：登录过程 - 4：主界面 - 5：加载一局游戏（自己加载） - 6：加载一局游戏（自己加载完毕，等待其他玩家） - 7：游戏中 - 8：观战模式 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetSceneTime()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetSceneTime (GamePerformance_SceneInfo *sceneInfo, const int64_t sceneTime)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置场景持续时间。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| sceneTime | 场景持续时间，单位：毫秒（ms）。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetShaderCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetShaderCount (GamePerformance_SceneInfo *sceneInfo, const int64_t shaderCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均shader数量。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| shaderCount | 每帧的平均shader数量。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetSubDescription()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetSubDescription (GamePerformance_SceneInfo *sceneInfo, const char *subDescription)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置子场景描述。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| subDescription | 游戏子场景描述（自定义描述）。字符长度范围：[0, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetSubSceneID()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetSubSceneID (GamePerformance_SceneInfo *sceneInfo, const char *subSceneID)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置子场景ID。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| subSceneID | 游戏子场景ID。字符长度范围：[0, 128]。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetTextureCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetTextureCount (GamePerformance_SceneInfo *sceneInfo, const int64_t textureCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均纹理数量。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| textureCount | 每帧的平均纹理数量。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetTriangleCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetTriangleCount (GamePerformance_SceneInfo *sceneInfo, const int64_t triangleCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均模型三角形数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| triangleCount | 每帧的平均模型三角形数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_SceneInfo_SetVertexCount()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_SceneInfo_SetVertexCount (GamePerformance_SceneInfo *sceneInfo, const int64_t vertexCount)
```

**描述**

为[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例设置每帧的平均模型顶点数。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |
| vertexCount | 每帧的平均模型顶点数。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ThermalInfo_GetThermalLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ThermalInfo_GetThermalLevel (GamePerformance_ThermalInfo *thermalInfo, int32_t *thermalLevel)
```

**描述**

从[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温度等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| thermalInfo | 指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。该值不可以为空，否则将返回错误码。 |
| thermalLevel | 温度等级，即温控档位，档位越高表示温度越高。不同档位及其建议如下：   - 1：无需处理。 - 2：建议降低无感知业务规格，例如后台更新降速或延迟运行。 - 3：建议暂停无感知业务，降低游戏非核心业务的规格，例如前台更新降速。 - 4：建议减少游戏特效，降低分辨率，画质。 - 5：建议降低全场景规格，进一步降低分辨率、画质等。 - 6：建议游戏降至最低规格。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ThermalInfo_GetThermalMargin()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ThermalInfo_GetThermalMargin (GamePerformance_ThermalInfo *thermalInfo, int32_t *thermalMargin)
```

**描述**

从温度信息[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温度时间裕量。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| thermalInfo | 指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。该值不可以为空，否则将返回错误码。 |
| thermalMargin | 时间裕量，温控到达指定档位的时间，负值表示系统无法预测。单位：秒（s）。  说明  - 该数值超过60时，可信度降低。 - 0：已达到查询的温控档位。 - -1：表示不能到达。 - -2：查询的档位低于当前档位。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ThermalInfo_GetThermalTrend()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ThermalInfo_GetThermalTrend (GamePerformance_ThermalInfo *thermalInfo, int32_t *thermalTrend)
```

**描述**

从温度信息[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)中获取温升趋势。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| thermalInfo | 指针指向[GamePerformance_ThermalInfo](gameservice_game_performance.md#ga6767ea8a1d76ed32db95dc0d3a265a8a)实例。该值不可以为空，否则将返回错误码。 |
| thermalTrend | 温升趋势，取值范围为[-100,100]，负号代表降温，数值越大说明当前温度变化越快。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ThermalInfoQueryParameters_SetNeedsPrediction()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ThermalInfoQueryParameters_SetNeedsPrediction (GamePerformance_ThermalInfoQueryParameters *parameters, const bool needsPrediction)
```

**描述**

为[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例设置是否需要预测温升趋势。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| parameters | 指针指向[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例。该值不可以为空，否则将返回错误码。 |
| needsPrediction | 是否需要预测温升趋势。如果需要预测温升趋势，将返回温度时间裕量和温升趋势。   - true：需要 - false：不需要   默认为false。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_ThermalInfoQueryParameters_SetTargetThermalLevel()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. GamePerformance_ErrorCode HMS_GamePerformance_ThermalInfoQueryParameters_SetTargetThermalLevel (GamePerformance_ThermalInfoQueryParameters *parameters, const int32_t targetThermalLevel)
```

**描述**

为[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例设置预测温升趋势的目标温度等级。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| parameters | 指针指向[GamePerformance_ThermalInfoQueryParameters](gameservice_game_performance.md#ga0e825c8963101d40a987d4057033c788)实例。该值不可以为空，否则将返回错误码。 |
| targetThermalLevel | 预测温升趋势的目标温度等级。如果需要预测温升趋势，将根据该目标温度等级计算返回温度时间裕量和温度趋势。取值请参见[温度等级](gameservice_game_performance.md#ga36713ebcb8a94fd99772965437c18b7f)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。 |

### HMS_GamePerformance_UnregisterAllThermalLevelChangedCallbacks()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UnregisterAllThermalLevelChangedCallbacks (void)
```

**描述**

取消注册所有温度变化回调。

**起始版本：**5.0.2(14)

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UnregisterThermalLevelChangedCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UnregisterThermalLevelChangedCallback (GamePerformance_ThermalLevelChangedCallback callback)
```

**描述**

取消注册指定温度变化回调。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callback | 回调函数[GamePerformance_ThermalLevelChangedCallback](gameservice_game_performance.md#ga94e7e85a3f0ad0b495b2c525a15ebc8e)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UpdateConfigInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UpdateConfigInfo (GamePerformance_ConfigInfo *configInfo)
```

**描述**

更新游戏配置信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configInfo | 指针指向[GamePerformance_ConfigInfo](gameservice_game_performance.md#gab05a6dca6b3570c3b45d74a9cb8ffdc9)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UpdateNetInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UpdateNetInfo (GamePerformance_NetInfo *netInfo)
```

**描述**

更新游戏网络信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| netInfo | 指针指向[GamePerformance_NetInfo](gameservice_game_performance.md#gaba275a8588101424676258ffa7217097)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UpdatePackageInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UpdatePackageInfo (GamePerformance_PackageInfo *packageInfo)
```

**描述**

更新游戏包信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| packageInfo | 指针指向[GamePerformance_PackageInfo](gameservice_game_performance.md#gab57ecb4bce0af8b741ef4aa069df2d87)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UpdatePlayerInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UpdatePlayerInfo (GamePerformance_PlayerInfo *playerInfo)
```

**描述**

更新游戏玩家信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| playerInfo | 指针指向[GamePerformance_PlayerInfo](gameservice_game_performance.md#ga804b472fc080d73a2ce23da927ffd842)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |

### HMS_GamePerformance_UpdateSceneInfo()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```java
1. GamePerformance_ErrorCode HMS_GamePerformance_UpdateSceneInfo (GamePerformance_SceneInfo *sceneInfo)
```

**描述**

更新游戏场景信息。

**起始版本：**5.0.2(14)

**参数:**

| 名称 | 描述 |
| --- | --- |
| sceneInfo | 指针指向[GamePerformance_SceneInfo](gameservice_game_performance.md#ga64047fc82c0783c507e34e10c735e4d7)实例。该值不可以为空，否则将返回错误码。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [GamePerformance_ErrorCode](gameservice_game_performance.md#ga615243fda2406a6f9cd3a406874b6316) | GAME_PERFORMANCE_SUCCESS：成功。  GAME_PERFORMANCE_PARAM_INVALID：无效参数。  GAME_PERFORMANCE_INTERNAL_ERROR：系统内部错误。  GAME_PERFORMANCE_INVALID_REQUEST：无效请求。 |
