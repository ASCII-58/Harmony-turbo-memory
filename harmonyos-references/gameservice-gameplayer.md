---
title: gamePlayer（基础游戏服务）-ArkTS API-Game Service Kit（游戏服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameplayer
generated: '2025-10-18 17:32:08'
---

本模块提供接入Game Service Kit（游戏服务）的基础游戏服务能力。

**起始版本：**4.0.0(10)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer }
from '@kit.GameServiceKit';
```

## GSKLocalPlayer

支持设备PhonePC/2in1TabletTV

玩家信息类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| gamePlayerId | string | 否 | 否 | 游戏玩家ID。转移场景下gamePlayerId不为空。最大长度256个字符。 |
| teamPlayerId | string | 否 | 否 | 团队玩家ID。绑定场景下teamPlayerId不为空。最大长度256个字符。 |
| idCompatibleType | number | 否 | 否 | ID兼容类型。   - 0：gamePlayerId与openId、playerId不兼容，即调用[getLocalPlayer](gameservice-gameplayer.md#section17453143012584)接口时，玩家首次登录游戏生成的玩家标识；teamPlayerId与unionId不兼容，即调用[unionLogin](gameservice-gameplayer.md#section157848375136)接口时，玩家首次登录游戏未选择转移APK游戏数据生成的玩家标识。 - 1：gamePlayerId兼容playerId，即玩家首次登录游戏时选择转移APK游戏数据，且APK游戏使用了playerId作为玩家标识，Game Service Kit将playerId作为新的gamePlayerId。 - 2：gamePlayerId兼容openId，即玩家首次登录游戏时选择转移APK游戏数据，且APK游戏使用了openId作为玩家标识，Game Service Kit将openId作为新的gamePlayerId。 |
| level | number | 否 | 否 | 玩家等级。**此参数为预留参数，当前固定返回0。** |
| playableTime | number | 否 | 否 | 玩家本次可玩时长，单位：分钟。**此参数为预留参数，当前固定返回-1。**  说明  -1表示成年玩家返回的当前可玩时长，大于等于0则表示未成年玩家当前的可玩时长。 |
| loginIdType | number | 否 | 否 | 登录游戏时，玩家使用的账号ID类型。   - 1：gamePlayerId - 2：teamPlayerId   **起始版本：**5.0.0(12)。 |

## GSKPlayerRole

支持设备PhonePC/2in1TabletTV

玩家角色信息类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

注意

gamePlayerId、teamPlayerId和thirdOpenId不能同时为空。

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| roleId | string | 否 | 否 | 玩家角色ID，请勿传""和null，最大长度128个字符。如果游戏没有角色系统，请传入“0”。 |
| roleName | string | 否 | 否 | 玩家角色名，请勿传""和null，最大长度128个字符。如果游戏没有角色系统，请传入“default”。 |
| serverId | string | 否 | 是 | 玩家区服ID。最大长度128个字符。 |
| serverName | string | 否 | 是 | 玩家区服名。最大长度128个字符。 |
| gamePlayerId | string | 否 | 是 | 游戏玩家ID。最大长度256个字符。 |
| teamPlayerId | string | 否 | 是 | 团队玩家ID。游戏官方账号与华为teamPlayerId绑定场景下可传入此参数。最大长度256个字符。 |
| thirdOpenId | string | 否 | 是 | 游戏官方账号ID。最大长度128个字符。  **起始版本：**5.0.0(12)。 |

## ThirdUserInfo

支持设备PhonePC/2in1TabletTV

账号合规信息类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

说明

华为账号合规校验时，无需传isRealName、isAdult、ageRange参数。

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| thirdOpenId | string | 否 | 否 | 游戏官方账号ID。最大长度128个字符。如无，则传空字符串""。 |
| isRealName | boolean | 否 | 是 | 玩家是否实名。   - true：已实名 - false：未实名 |
| isAdult | boolean | 否 | 是 | 玩家账号实名认证是否为成年人。   - true：已成年 - false：未成年 |
| ageRange | [ThirdUserAgeRange](gameservice-gameplayer.md#section12735946153615) | 否 | 是 | 玩家当前年龄段信息。 |

## UnionLoginParam

支持设备PhonePC/2in1TabletTV

联合登录参数。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| thirdAccountInfos | Array<[ThirdAccountInfo](gameservice-gameplayer.md#section412355692217)> | 否 | 否 | 游戏官方账号信息，用于在联合登录面板中显示。不同账号的账号名称不能相同。  说明  若只需实现华为账号快速登录，此参数传空数组。 |
| showLoginDialog | boolean | 否 | 否 | 是否强制弹出联合登录面板，允许玩家选择重新登录。   - true：调用[unionLogin](gameservice-gameplayer.md#section157848375136)接口时，强制弹出联合登录面板。 注意  当需要切换账号或进行其他操作时，请将此值设置为true。 - false：调用[unionLogin](gameservice-gameplayer.md#section157848375136)接口时，优先使用玩家上一次的选择，不强制弹出联合登录面板。   默认为false。 |
| loginPanelType | [LoginPanelType](gameservice-gameplayer.md#section20129173413913) | 否 | 是 | 联合登录面板上“游戏官方账号”按钮的类型：   - BUTTON - ICON   默认为ICON。  说明  - 若使用BUTTON类型，支持玩家点击后跳转至游戏官方自己的登录界面。 - 若使用ICON类型，支持在联合登录面板向玩家展示三种登录方式（包括跳转至官方账号登录页面）。 |

## ThirdAccountInfo

支持设备PhonePC/2in1TabletTV

游戏官方账号信息。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| accountIcon | [Resource](ts-types.md#resource) | 否 | 否 | 游戏官方账号图标资源信息。总和最大支持35KB。  说明  当前仅支持**media**目录下的图片。 |
| accountName | string | 否 | 否 | 游戏开放给玩家接入的账号类型名字，例如“官方账号”、“xx账号”等，并不是具体某个玩家ID或开发者ID。最大长度19个字符。 |

## BoundPlayerInfo

支持设备PhonePC/2in1TabletTV

绑定信息类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| thirdOpenId | string | 否 | 否 | 游戏官方账号ID。 |
| bindType | [BindType](gameservice-gameplayer.md#section198841412616) | 否 | 否 | 与游戏官方账号绑定的类型。 |

## BindType

支持设备PhonePC/2in1TabletTV

账号绑定枚举类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| CP_ACCOUNT_LEVEL | 0 | 开发者级别。 |
| APP_LEVEL | 1 | 游戏级别。 |

## UnionLoginResult

支持设备PhonePC/2in1TabletTV

联合登录结果。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| accountName | string | 否 | 否 | 账号名。   - 如玩家选择华为账号，则返回“hw_account”。 - 如玩家选择开发者提供的游戏官方账号，返回游戏官方账号名。 - 如果登录过程中出现异常，则返回“official_account”，表示目前无法返回具体的账号名。建议从开发者提供的游戏官方账号中选择其中一个登录。   最大长度19个字符。 |
| needBinding | boolean | 否 | 否 | 玩家标识是否需要绑定游戏官方账号。   - true：为绑定场景，需要绑定游戏官方账号。 - false：为转移场景，无需绑定游戏官方账号。   说明  游戏服务器需要根据玩家选择的登录场景进行适配：   - 转移场景下，服务器需与HarmonyOS系统的渠道包策略保持一致。 - 绑定场景下/选择游戏官方账号登录场景下，服务器策略和游戏官方包保持一致。 |
| boundPlayerInfo | [BoundPlayerInfo](gameservice-gameplayer.md#section331911518595) | 否 | 否 | 与华为PlayerId绑定的游戏官方账号信息。 |
| localPlayer | [GSKLocalPlayer](gameservice-gameplayer.md#section1033653365917) | 否 | 否 | 玩家信息。 |

## PlayerChangedResult

支持设备PhonePC/2in1TabletTV

玩家变化结果。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| event | [PlayerChangedEvent](gameservice-gameplayer.md#section57008633419) | 否 | 否 | 玩家变化事件。 |
| resultInfo | string | 否 | 否 | JSON字符串，返回当前事件的相关信息，最大长度1024个字符。 |

## PlayerChangedEvent

支持设备PhonePC/2in1TabletTV

玩家变化事件枚举类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| SWITCH_GAME_ACCOUNT | 0 | 玩家切换游戏账号。 |

## ThirdUserAgeRange

支持设备PhonePC/2in1TabletTV

游戏官方账号的年龄信息枚举类。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| AGE_RANGE_8 | 1 | 玩家实名认证年龄小于8周岁。 |
| AGE_RANGE_16 | 2 | 玩家实名认证年龄大于等于8周岁，且小于16周岁。 |
| AGE_RANGE_18 | 3 | 玩家实名认证年龄大于等于16周岁，且小于18周岁。 |
| AGE_RANGE_ADULT | 4 | 玩家实名认证年龄大于等于18周岁。 |

## LoginPanelType

支持设备PhonePC/2in1TabletTV

登录面板枚举类。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

| **名称** | 值 | **说明** |
| --- | --- | --- |
| ICON | 0 | 游戏官方账号入口显示为账号图标。 |
| BUTTON | 1 | 游戏官方账号入口显示为按钮。 |

## GameErrorCode

支持设备PhonePC/2in1TabletTV

错误码枚举类。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.1.0(11)

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)。

| **名称** | 值 | **说明** |
| --- | --- | --- |
| INTERNAL_ERROR | 1002000001 | 游戏内部通用错误。 |
| NETWORK_ERROR | 1002000002 | 网络连接错误。 |
| GET_HWID_INFO_FAILED | 1002000003 | 未查到华为账号相关信息。 |
| REALNAME_CANCELED_OR_NOT_REALNAME | 1002000004 | 实名认证返回强制实名但用户取消，或需要强制实名但没有实名。 |
| COUNTRY_OR_REGION_NOT_SUPPORTED | 1002000005 | 只支持服务地和注册地均为中国境内（不包含中国香港、中国澳门、中国台湾）的华为账号。 |
| ANTI_ADDICTION_ERROR | 1002000006 | 玩家未成年并且当前不在可游戏时间。  **起始版本：**5.0.0(12)。 |
| PRODUCT_BELONG_REGION_ERROR | 1002000007 | 商品所属的应用未在指定国家/地区上架。 |
| HWID_IN_BLOCKLIST | 1002000008 | 该华为账号在禁止名单中。 |
| GAME_ACCOUNT_UNAVAILABLE | 1002000009 | 当前游戏不支持第三方游戏账号。  **起始版本：**5.0.0(12)。 |
| PLAYER_ID_INVALID | 1002000010 | 华为teamPlayerId与当前玩家不匹配。  **起始版本：**5.0.0(12)。 |
| AGREEMENT_NOT_AGREED | 1002000011 | 玩家未同意隐私协议。  **起始版本：**5.0.0(12)。 |
| OPEN_ID_OR_PLAYER_ID_BOUND | 1002000012 | 游戏官方账号与华为teamPlayerId已绑定。  **起始版本：**5.0.0(12)。 |
| OPEN_ID_AND_PLAYER_ID_NOT_BOUND | 1002000013 | 游戏官方账号与华为teamPlayerId未绑定。  **起始版本：**5.0.0(12)。 |
| CURRENT_API_NOT_AVAILABLE_FOR_GAME | 1002000014 | 此接口不适用于此游戏。  **起始版本：**5.0.0(12)。 |
| CURRENT_PLAYER_INFO_INVALID | 1002000015 | 当前玩家信息无效。  **起始版本：**5.0.0(12)。 |
| UNION_LOGIN_CANCELED | 1002000016 | 玩家取消联合登录。  **起始版本：**5.0.0(12)。 |
| ILLEGAL_APPLICATION | 1002000017 | 非法应用。  **起始版本：**5.0.0(12)。 |

## gamePlayer.init

支持设备PhonePC/2in1TabletTV

init(context: common.UIAbilityContext): Promise<void>

游戏启动时，需要对Game Service Kit进行初始化。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数：**

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。  注意  严格要求继承UIAbility，并且获取上下文的时机是onWindowStageCreate生命周期中页面加载成功后。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. onWindowStageCreate(windowStage: window.WindowStage) {
6. windowStage.loadContent("pages/index", (err, data) => {
7. try {
8. gamePlayer.init(this.context).then(() => {
9. hilog.info(0x0000, 'testTag', `Succeeded in initing.`);
10. });
11. } catch (error) {
12. let err = error as BusinessError;
13. hilog.error(0x0000, 'testTag', `Failed to init. Code: ${err.code}, message: ${err.message}`);
14. }
15. });
16. }
```

## gamePlayer.init

支持设备PhonePC/2in1TabletTV

init(context: common.UIAbilityContext, callback: AsyncCallback<void>): void

游戏启动时，需要对Game Service Kit进行初始化。使用callback回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。  注意  严格要求继承UIAbility，并且获取上下文的时机是onWindowStageCreate生命周期中页面加载成功后。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当初始化成功，err为undefined，否则为错误对象。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. onWindowStageCreate(windowStage: window.WindowStage) {
6. windowStage.loadContent("pages/index", (err, data) => {
7. try {
8. gamePlayer.init(this.context,()=>{
9. hilog.info(0x0000, 'testTag', `Succeeded in initing.`);
10. });
11. } catch (error) {
12. let err = error as BusinessError;
13. hilog.error(0x0000, 'testTag', `Failed to init. Code: ${err.code}, message: ${err.message}`);
14. }
15. });
16. }
```

## gamePlayer.unionLogin

支持设备PhonePC/2in1TabletTV

unionLogin(context: common.UIAbilityContext, loginParam: UnionLoginParam): Promise<UnionLoginResult>

华为账号和游戏官方账号联合登录。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| loginParam | [UnionLoginParam](gameservice-gameplayer.md#section1030452961619) | 是 | 联合登录参数。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[UnionLoginResult](gameservice-gameplayer.md#section556415719255)> | Promise对象。返回联合登录结果对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000004 | User cancels real name authentication or not real name. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000008 | The HUAWEI ID is in the blocklist. |
| 1002000011 | Agreement not agreed. |
| 1002000014 | This interface is not available for this game. |
| 1002000016 | Union login canceled by user. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let thirdAccountInfo1: gamePlayer.ThirdAccountInfo = {
8. 'accountName': 'testName1', // 游戏开放给玩家接入的账号类型名字，例如“官方账号”、“xx账号”等，并不是具体某个玩家ID或开发者ID。
9. 'accountIcon': $r('app.media.icon') // 游戏官方账号图标资源信息，图标大小总和不能超过35KB。
10. };
11. let request: gamePlayer.UnionLoginParam = {
12. showLoginDialog: true, // 是否弹出联合登录面板。true表示强制弹出面板，false表示优先使用玩家上一次的登录选择，不弹出联合登录面板，若玩家首次登录或卸载重装，则正常弹出。
13. thirdAccountInfos: [
14. thirdAccountInfo1 // 若游戏无官包或无官方账号体系，请传空数组。
15. ]
16. };
17. try {
18. gamePlayer.unionLogin(context, request).then((result: gamePlayer.UnionLoginResult) => {
19. hilog.info(0x0000, 'testTag', `Succeeded in logining: ${result?.accountName}`);
20. }).catch((error: BusinessError) => {
21. hilog.error(0x0000, 'testTag', `Failed to login. Code: ${error.code}, message: ${error.message}`);
22. });
23. } catch (error) {
24. let err = error as BusinessError;
25. hilog.error(0x0000, 'testTag', `Failed to login. Code: ${err.code}, message: ${err.message}`);
26. }
```

## gamePlayer.getLocalPlayer

支持设备PhonePC/2in1TabletTV

getLocalPlayer(context: common.UIAbilityContext): Promise<GSKLocalPlayer>

获取玩家信息。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[GSKLocalPlayer](gameservice-gameplayer.md#section1033653365917)> | Promise对象。返回玩家信息。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000004 | User cancels real name authentication or not real name. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000006 | User is underage and has no playable time. |
| 1002000011 | Agreement not agreed. |
| 1002000014 | This interface is not available for this game. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. try {
8. gamePlayer.getLocalPlayer(context).then((result) => {
9. hilog.info(0x0000, 'testTag', `Succeeded in getting: ${result?.gamePlayerId}`);
10. }).catch((error: BusinessError) => {
11. hilog.error(0x0000, 'testTag', `Failed to get. Code: ${error.code}, message: ${error.message}`);
12. });
13. } catch (error) {
14. let err = error as BusinessError;
15. hilog.error(0x0000, 'testTag', `Failed to get. Code: ${err.code}, message: ${err.message}`);
16. }
```

## gamePlayer.getLocalPlayer

支持设备PhonePC/2in1TabletTV

getLocalPlayer(context: common.UIAbilityContext, callback: AsyncCallback<GSKLocalPlayer>): void

获取玩家信息。使用callback回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| callback | AsyncCallback<[GSKLocalPlayer](gameservice-gameplayer.md#section1033653365917)> | 是 | 回调函数。当获取玩家信息成功，err为undefined，否则为错误对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000004 | User cancels real name authentication or not real name. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000006 | User is underage and has no playable time. |
| 1002000011 | Agreement not agreed. |
| 1002000014 | This interface is not available for this game. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. try {
8. gamePlayer.getLocalPlayer(context, (error, result) => {
9. if (error) {
10. hilog.error(0x0000, 'testTag', `Failed to get. Code: ${error.code}, message: ${error.message}`);
11. return;
12. }
13. hilog.info(0x0000, 'testTag', `Succeeded in getting: ${result?.gamePlayerId}`);
14. });
15. } catch (error) {
16. let err = error as BusinessError;
17. hilog.error(0x0000, 'testTag', `Failed to get. Code: ${err.code}, message: ${err.message}`);
18. }
```

## gamePlayer.bindPlayer

支持设备PhonePC/2in1TabletTV

bindPlayer(context: common.UIAbilityContext, thirdOpenId: string, teamPlayerId: string): Promise<void>

将玩家华为账号对应的teamPlayerId与游戏官方账号绑定。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| thirdOpenId | string | 是 | 游戏官方账号ID。最大长度128个字符。 |
| teamPlayerId | string | 是 | 玩家华为账号对应的teamPlayerId。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000010 | The playerId is not current player. |
| 1002000011 | Agreement not agreed. |
| 1002000012 | The thirdOpenId or teamPlayerId has been bound. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let thirdOpenId = '123xxxx';
8. let teamPlayerId = '456xxx';
9. try {
10. gamePlayer.bindPlayer(context, thirdOpenId, teamPlayerId).then(() => {
11. hilog.info(0x0000, 'testTag', `Succeeded in binding.`);
12. }).catch((error: BusinessError) => {
13. hilog.error(0x0000, 'testTag', `Failed to bind. Code: ${error.code}, message: ${error.message}`);
14. });
15. } catch (error) {
16. let err = error as BusinessError;
17. hilog.error(0x0000, 'testTag', `Failed to bind. Code: ${err.code}, message: ${err.message}`);
18. }
```

## gamePlayer.unbindPlayer

支持设备PhonePC/2in1TabletTV

unbindPlayer(context: common.UIAbilityContext, thirdOpenId: string, teamPlayerId: string): Promise<void>

将玩家华为账号对应的teamPlayerId与游戏官方账号解绑。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| thirdOpenId | string | 是 | 游戏官方账号ID。 |
| teamPlayerId | string | 是 | 玩家华为账号对应的teamPlayerId。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000010 | The playerId is not current player. |
| 1002000011 | Agreement not agreed. |
| 1002000013 | The thirdOpenId and teamPlayerId are not bound. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let thirdOpenId = '123xxxx';
8. let teamPlayerId = '456xxx';
9. try {
10. gamePlayer.unbindPlayer(context, thirdOpenId, teamPlayerId).then(() => {
11. hilog.info(0x0000, 'testTag', `Succeeded in unbinding.`);
12. }).catch((error: BusinessError) => {
13. hilog.error(0x0000, 'testTag', `Failed to unbind. Code: ${error.code}, message: ${error.message}`);
14. });
15. } catch (error) {
16. let err = error as BusinessError;
17. hilog.error(0x0000, 'testTag', `Failed to unbind. Code: ${err.code}, message: ${err.message}`);
18. }
```

## gamePlayer.verifyLocalPlayer

支持设备PhonePC/2in1TabletTV

verifyLocalPlayer(context: common.UIAbilityContext, thirdUserInfo: ThirdUserInfo): Promise<void>

合规校验接口，校验当前设备登录的账号的实名认证、游戏防沉迷信息。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| thirdUserInfo | [ThirdUserInfo](gameservice-gameplayer.md#section1036174617108) | 是 | 游戏自己维护的玩家合规信息。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码**：

错误码的详细介绍请参见[ArkTS API错误码](gameservice-error-code.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1002000001 | System internal error. |
| 1002000002 | Network connection error. |
| 1002000003 | The HUAWEI ID is not signed in or not authorized. |
| 1002000004 | User cancels real name authentication or not real name. |
| 1002000005 | The country or region of the signed-in Huawei ID does not support. |
| 1002000006 | User is underage and has no playable time. |
| 1002000008 | The HUAWEI ID is in the blocklist. |
| 1002000011 | Agreement not agreed. |
| 1002000015 | The current player information is invalid. Execute the login process again to obtain the player information. |
| 1002000017 | Illegal application identity. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. // thirdUserInfo是使用游戏官方账号登录游戏的玩家合规信息，接入华为账号登录方式时无需传入该信息，但在接入游戏官方账号登录时要求传入相关信息。
8. let request: gamePlayer.ThirdUserInfo = {
9. thirdOpenId: '123xxxx', // 游戏官方账号ID，接入华为账号登录方式时传空。
10. isRealName: true // 玩家是否实名,该值为true时表示已实名,为false时表示未实名，接入华为账号登录方式时不传该字段。
11. };
12. try {
13. gamePlayer.verifyLocalPlayer(context, request).then(() => {
14. hilog.info(0x0000, 'testTag', `Succeeded in verifying.`);
15. }).catch((error: BusinessError) => {
16. hilog.error(0x0000, 'testTag', `Failed to verify. Code: ${error.code}, message: ${error.message}`);
17. });
18. } catch (error) {
19. let err = error as BusinessError;
20. hilog.error(0x0000, 'testTag', `Failed to verify. Code: ${err.code}, message: ${err.message}`);
21. }
```

## gamePlayer.savePlayerRole

支持设备PhonePC/2in1TabletTV

savePlayerRole(context: common.UIAbilityContext, request: GSKPlayerRole): Promise<void>

保存角色信息到游戏服务器。使用Promise异步回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| request | [GSKPlayerRole](gameservice-gameplayer.md#section116223815415) | 是 | 上报角色信息，玩家选择角色及区服后上报。如果游戏没有角色系统，roleId请传入“0”，roleName请传入“default”。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let request: gamePlayer.GSKPlayerRole = {
8. roleId: '123', // 玩家角色ID，如游戏没有角色系统，请传入“0”，务必不要传""和null。
9. roleName: 'Jason', // 玩家角色名，如游戏没有角色系统，请传入“default”，务必不要传""和null。
10. serverId: '456',
11. serverName: 'Zhangshan',
12. gamePlayerId: '789' // 请根据实际获取到的gamePlayerId传值。
13. };
14. try {
15. gamePlayer.savePlayerRole(context, request).then(() => {
16. hilog.info(0x0000, 'testTag', `Succeeded in saving.`);
17. });
18. } catch (error) {
19. let err = error as BusinessError;
20. hilog.error(0x0000, 'testTag', `Failed to save. Code: ${err.code}, message: ${err.message}`);
21. }
```

## gamePlayer.savePlayerRole

支持设备PhonePC/2in1TabletTV

savePlayerRole(context: common.UIAbilityContext, request: GSKPlayerRole, callback: AsyncCallback<void>): void

保存角色信息到游戏服务器。使用callback回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| context | common.[UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 上下文信息。 |
| request | [GSKPlayerRole](gameservice-gameplayer.md#section116223815415) | 是 | 上报角色信息，玩家选择角色及区服后上报。如果游戏没有角色系统，roleId请传入“0”，roleName请传入“default”。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当保存角色信息成功，err为undefined，否则为错误对象。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { common } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';

6. let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
7. let request: gamePlayer.GSKPlayerRole = {
8. roleId: '123', // 玩家角色ID，如游戏没有角色系统，请传入“0”，务必不要传""和null。
9. roleName: 'Jason', // 玩家角色名，如游戏没有角色系统，请传入“default”，务必不要传""和null。
10. serverId: '456',
11. serverName: 'Zhangshan',
12. gamePlayerId: '789' // 请根据实际获取到的gamePlayerId传值。
13. };
14. try {
15. gamePlayer.savePlayerRole(context, request, () => {
16. hilog.info(0x0000, 'testTag', `Succeeded in saving.`);
17. });
18. } catch (error) {
19. let err = error as BusinessError;
20. hilog.error(0x0000, 'testTag', `Failed to save. Code: ${err.code}, message: ${err.message}`);
21. }
```

## gamePlayer.on('playerChanged')

支持设备PhonePC/2in1TabletTV

on(type: 'playerChanged', callback: Callback<PlayerChangedResult>): void

玩家变化事件监听。使用callback回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 监听的事件类型，固定为'playerChanged'事件。 |
| callback | Callback<[PlayerChangedResult](gameservice-gameplayer.md#section7712953312)> | 是 | 回调函数，返回玩家变化结果。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. private onPlayerChangedEventCallback(result: gamePlayer.PlayerChangedResult) {
6. if (result.event === gamePlayer.PlayerChangedEvent.SWITCH_GAME_ACCOUNT) {
7. // ...
8. // 游戏号已切换，完成本地缓存清理工作后，再次调用unionLogin接口等
9. }
10. }
11. // ...
12. // 调用on接口注册playerChanged事件监听
13. try {
14. gamePlayer.on('playerChanged', this.onPlayerChangedEventCallback);
15. } catch (error) {
16. let err = error as BusinessError;
17. hilog.error(0x0000, 'testTag', `Failed to register. Code: ${err.code}, message: ${err.message}`);
18. }
```

## gamePlayer.off('playerChanged')

支持设备PhonePC/2in1TabletTV

off(type: 'playerChanged', callback?: Callback<PlayerChangedResult>): void

取消玩家变化事件监听。使用callback回调。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**5.0.0(12)

**参数**：

| **参数名** | **类型** | **必填** | **说明** |
| --- | --- | --- | --- |
| type | string | 是 | 取消监听的事件类型，固定为'playerChanged'事件。 |
| callback | Callback<[PlayerChangedResult](gameservice-gameplayer.md#section7712953312)> | 否 | 回调函数，返回玩家变化结果。  如果该参数不为空，则取消当前callback订阅。如果该参数为空，则取消playerChanged事件的所有callback订阅。 |

**错误码**：

错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |

**示例1**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. try {
6. gamePlayer.off('playerChanged');
7. } catch (error) {
8. let err = error as BusinessError;
9. hilog.error(0x0000, 'testTag', `Failed to unregister. Code: ${err.code}, message: ${err.message}`);
10. }
```

**示例2**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { gamePlayer } from '@kit.GameServiceKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. try {
6. // 参数this.onPlayerChangedEventCallback为gamePlayer.on('playerChanged', this.onPlayerChangedEventCallback)中第二个参数
7. gamePlayer.off('playerChanged', this.onPlayerChangedEventCallback);
8. } catch (error) {
9. let err = error as BusinessError;
10. hilog.error(0x0000, 'testTag', `Failed to unregister. Code: ${err.code}, message: ${err.message}`);
11. }
```

## PurchaseParameter

支持设备PhonePC/2in1TabletTV

购买商品参数，仅供IAP Kit使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| productId | string | 否 | 否 | 待支付的商品ID。 |
| productType | [ProductType](gameservice-gameplayer.md#section183551656122815) | 否 | 否 | 待查询的商品类型。 |
| developerPayload | string | 否 | 是 | 商户侧保留信息，该参数长度限制为[0, 256]。若该字段有值，在支付成功后的回调结果中会原样返回给应用。 |
| reservedInfo | string | 否 | 是 | 要求JSON String格式，商户可以将额外需要传入的字段以key-value的形式设置在JSON String中，并通过该参数传入。例如：  收起  自动换行  深色代码主题  复制  ```swift 1. let reservedInfo = "{\"key1\":\"value1\",\"key2\":\"value2\"}"; ```  说明  该字段为预留字段，可选传入，开发者暂时无需关注。 |

## ProductType

支持设备PhonePC/2in1TabletTV

商品类型，仅供IAP Kit使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CONSUMABLE | 0 | 消耗型商品。 |
| NONCONSUMABLE | 1 | 非消耗型商品。 |
| AUTORENEWABLE | 2 | 自动续期订阅商品。  **起始版本：**5.0.0(12) |

## PurchaseResult

支持设备PhonePC/2in1TabletTV

订购商品结果信息，仅供IAP Kit使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.0.0(10)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| inAppPurchaseData | string | 否 | 否 | 订单数据的JSON字符串。 |
| signature | string | 否 | 否 | 返回使用IAP私钥签署paymentData字符串生成的签名字符串。 |
| signatureAlgorithm | string | 否 | 否 | 签名算法，固定为SHA256WithRSA/PSS。 |

## CreatePurchaseResult

支持设备PhonePC/2in1TabletTV

创建商品结果信息，仅供IAP Kit使用。

**系统能力：**SystemCapability.Game.GameService.GamePlayer

**起始版本：**4.1.0(11)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| purchaseData | string | 否 | 否 | 包含支付结果的JSON字符串。 |
