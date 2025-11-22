---
title: '@ohos.net.vpnExtension (VPN 增强管理)-ArkTS API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-net-vpnextension
generated: '2025-10-18 11:33:00'
---

三方VPN管理模块，支持三方VPN的启动和停止功能。三方VPN是指由第三方提供的VPN服务，它们通常提供更多的功能和更广泛的网络连接选项，包括更多的安全和隐私功能，以及更全面的定制选项。当前提供三方VPN能力主要用于创建虚拟网卡及配置VPN路由信息，连接隧道过程及内部连接的协议需要应用内部自行实现。

说明

本模块首批接口从 API version 11 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { vpnExtension }
from '@kit.NetworkKit';
```

## LinkAddress11+

支持设备PhonePC/2in1TabletTVWearable

type LinkAddress = connection.LinkAddress

获取网络链接信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型 | 说明 |
| --- | --- |
| [connection.LinkAddress](js-apis-net-connection.md#linkaddress) | 网络链路信息。 |

## RouteInfo11+

支持设备PhonePC/2in1TabletTVWearable

type RouteInfo = connection.RouteInfo

获取网络路由信息。

**系统能力**：SystemCapability.Communication.NetManager.Core

| 类型 | 说明 |
| --- | --- |
| [connection.RouteInfo](js-apis-net-connection.md#routeinfo) | 网络路由信息。 |

## VpnExtensionContext11+

支持设备PhonePC/2in1TabletTVWearable

type VpnExtensionContext = _VpnExtensionContext

VPN扩展的上下文。它允许访问serviceExtension特定资源。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 类型 | 说明 |
| --- | --- |
| [_VpnExtensionContext](js-apis-inner-application-vpnextensioncontext.md) | VPN扩展的上下文。 |

## vpnExtension.startVpnExtensionAbility

支持设备PhonePC/2in1TabletTVWearable

startVpnExtensionAbility(want: Want): Promise<void>

启动新的三方VPN功能。使用Promise异步回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 指示要启动的信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[元能力子系统错误码](errorcode-ability.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | If the input parameter is not valid parameter. |
| 16000001 | The specified ability does not exist. |
| 16000002 | Incorrect ability type. |
| 16000006 | Cross-user operations are not allowed. |
| 16000008 | The crowdtesting application expires. |
| 16000011 | The context does not exist. |
| 16000050 | Internal error. |
| 16200001 | The caller has been released. |

**示例：**

Stage 模型示例：

收起

自动换行

深色代码主题

复制

```typescript
1. import { common, Want } from '@kit.AbilityKit';
2. import { vpnExtension } from '@kit.NetworkKit';

4. let want: Want = {
5. deviceId: "",
6. bundleName: "com.example.myvpndemo",
7. abilityName: "MyVpnExtAbility",
8. };

10. @Entry
11. @Component
12. struct Index {
13. @State message: string = 'Hello World'

15. build() {
16. Row() {
17. Column() {
18. Text(this.message)
19. .fontSize(50)
20. .fontWeight(FontWeight.Bold).onClick(() => {
21. console.info("btn click") })
22. Button('Start Extension').onClick(() => {
23. vpnExtension.startVpnExtensionAbility(want);
24. }).width('70%').fontSize(45).margin(16)
25. }.width('100%')
26. }.height('100%')
27. }
28. }
```

## vpnExtension.stopVpnExtensionAbility

支持设备PhonePC/2in1TabletTVWearable

stopVpnExtensionAbility(want: Want): Promise<void>

停止同一应用程序中的服务。使用Promise异步回调。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 指示要启动的信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[元能力子系统错误码](errorcode-ability.md)和[通用错误码](errorcode-universal.md)。

| 错误码 ID | 错误信息 |
| --- | --- |
| 401 | If the input parameter is not valid parameter. |
| 16000001 | The specified ability does not exist. |
| 16000002 | Incorrect ability type. |
| 16000006 | Cross-user operations are not allowed. |
| 16000011 | The context does not exist. |
| 16000050 | Internal error. |
| 16200001 | The caller has been released. |

**示例：**

Stage 模型示例：

收起

自动换行

深色代码主题

复制

```typescript
1. import { common, Want } from '@kit.AbilityKit';
2. import { vpnExtension } from '@kit.NetworkKit';

4. let want: Want = {
5. deviceId: "",
6. bundleName: "com.example.myvpndemo",
7. abilityName: "MyVpnExtAbility",
8. };

10. @Entry
11. @Component
12. struct Index {
13. @State message: string = 'Hello World'

15. build() {
16. Row() {
17. Column() {
18. Text(this.message)
19. .fontSize(50)
20. .fontWeight(FontWeight.Bold).onClick(() => {
21. console.info("btn click") })
22. Button('Start Extension').onClick(() => {
23. vpnExtension.startVpnExtensionAbility(want);
24. }).width('70%').fontSize(45).margin(16)
25. Button('Stop Extension').onClick(() => {
26. console.info("btn end")
27. vpnExtension.stopVpnExtensionAbility(want);
28. }).width('70%').fontSize(45).margin(16)

30. }.width('100%')
31. }.height('100%')
32. }
33. }
```

## vpnExtension.createVpnConnection

支持设备PhonePC/2in1TabletWearable

createVpnConnection(context: VpnExtensionContext): VpnConnection

创建一个三方VPN连接对象。

说明

调用createVpnConnection接口前，需要先调用startVpnExtensionAbility接口启用VPN功能。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**模型约束**：此接口仅可在Stage模型下使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [VpnExtensionContext](js-apis-inner-application-vpnextensioncontext.md) | 是 | 指定 context。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VpnConnection](js-apis-net-vpnextension.md#vpnconnection) | 返回一个VPN连接对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |

**示例：**

Stage 模型示例：

收起

自动换行

深色代码主题

复制

```typescript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { common, Want } from '@kit.AbilityKit';

4. let context: vpnExtension.VpnExtensionContext;
5. export default class MyVpnExtAbility extends VpnExtensionAbility {
6. onCreate(want: Want) {
7. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
8. console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
9. }
10. }
```

## VpnConnection

支持设备PhonePC/2in1TabletWearable

VPN连接对象。在调用VpnConnection的方法前，需要先通过vpnExt.createVpnConnection创建VPN连接对象。

### create

支持设备PhonePC/2in1TabletWearable

create(config: VpnConfig): Promise<number>

使用config创建一个VPN网络。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| config | [VpnConfig](js-apis-net-vpnextension.md#vpnconfig) | 是 | 指定VPN网络的配置信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | 以 Promise 形式返回获取结果，返回指定虚拟网卡的文件描述符 fd。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2200001 | Invalid parameter value. |
| 2200002 | Operation failed. Cannot connect to service. |
| 2200003 | System internal error. |
| 2203001 | VPN creation denied, please check the user type. |
| 2203002 | VPN exist already, please execute destroy first. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { common, Want } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let context: vpnExtension.VpnExtensionContext;
6. export default class MyVpnExtAbility extends VpnExtensionAbility {
7. private tunIp: string = '10.0.0.5';
8. private blockedAppName: string = 'com.example.myvpndemo';
9. onCreate(want: Want) {
10. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
11. console.info("vpn createVpnConnection: " + JSON.stringify(vpnConnection));
12. this.SetupVpn();
13. }
14. SetupVpn() {
15. class Address {
16. address: string;
17. family: number;

19. constructor(address: string, family: number) {
20. this.address = address;
21. this.family = family;
22. }
23. }

25. class AddressWithPrefix {
26. address: Address;
27. prefixLength: number;

29. constructor(address: Address, prefixLength: number) {
30. this.address = address;
31. this.prefixLength = prefixLength;
32. }
33. }

35. class Config {
36. addresses: AddressWithPrefix[];
37. mtu: number;
38. dnsAddresses: string[];
39. trustedApplications: string[];
40. blockedApplications: string[];

42. constructor(
43. tunIp: string,
44. blockedAppName: string
45. ) {
46. this.addresses = [
47. new AddressWithPrefix(new Address(tunIp, 1), 24)
48. ];
49. this.mtu = 1400;
50. this.dnsAddresses = ["114.114.114.114"];
51. this.trustedApplications = [];
52. this.blockedApplications = [blockedAppName];
53. }
54. }

56. let config = new Config(this.tunIp, this.blockedAppName);

58. try {
59. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
60. vpnConnection.create(config).then((data) => {
61. hilog.error(0x0000, 'developTag', 'tunfd: %{public}s', JSON.stringify(data) ?? '');
62. })
63. } catch (error) {
64. hilog.error(0x0000, 'developTag', 'VPN setUp fail: %{public}s', JSON.stringify(error) ?? '');
65. }
66. }
67. }
```

### protect

支持设备PhonePC/2in1TabletWearable

protect(socketFd: number): Promise<void>

保护套接字不受VPN连接影响，通过该套接字发送的数据将直接基于物理网络收发，因此其流量不会通过VPN转发。使用Promise方式作为异步方法。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| socketFd | number | 是 | 指定保护的 socketfd，该文件描述符通过[getSocketFd](js-apis-socket.md#getsocketfd10-1)获取。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2200001 | Invalid parameter value. |
| 2200002 | Operation failed. Cannot connect to service. |
| 2200003 | System internal error. |
| 2203004 | Invalid socket file descriptor. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { common, Want } from '@kit.AbilityKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. let g_tunnelFd = -1;
6. let context: vpnExtension.VpnExtensionContext;
7. export default class MyVpnExtAbility extends VpnExtensionAbility {
8. private vpnServerIp: string = '192.168.31.13';
9. onCreate(want: Want) {
10. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
11. console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
12. this.CreateTunnel();
13. this.Protect();
14. }
15. CreateTunnel() {
16. g_tunnelFd = 8888;
17. }
18. Protect() {
19. hilog.info(0x0000, 'developTag', '%{public}s', 'VPN Protect');
20. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
21. vpnConnection.protect(g_tunnelFd).then(() => {
22. hilog.info(0x0000, 'developTag', '%{public}s', 'VPN Protect Success');
23. }).catch((err : Error) => {
24. hilog.error(0x0000, 'developTag', 'VPN Protect Failed %{public}s', JSON.stringify(err) ?? '');
25. })
26. }
27. }
```

### destroy

支持设备PhonePC/2in1TabletWearable

destroy(): Promise<void>

销毁启动的VPN网络。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 2200002 | Operation failed. Cannot connect to service. |
| 2200003 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { common, Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let context: vpnExtension.VpnExtensionContext;
6. export default class MyVpnExtAbility extends VpnExtensionAbility {
7. onCreate(want: Want) {
8. let vpnConnection : vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
9. console.info("VPN createVpnConnection: " + JSON.stringify(vpnConnection));
10. vpnConnection.destroy().then(() => {
11. console.info("destroy success.");
12. }).catch((error : BusinessError) => {
13. console.error("destroy fail" + JSON.stringify(error));
14. });
15. }
16. }
```

### destroy20+

支持设备PhonePC/2in1TabletWearable

destroy(vpnId: string): Promise<void>

根据vpnId销毁指定的VPN网络。使用Promise异步回调。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| vpnId | string | 是 | vpn唯一标识。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19900001 | Invalid parameter value. |
| 19900002 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { BusinessError } from "@kit.BasicServicesKit";

4. export default class MyVpnExtAbility extends VpnExtensionAbility {
5. onCreate() {
6. let vpnConnection = vpnExtension.createVpnConnection(this.context);

8. // 可通过generateVpnId()获取vpnId
9. let vpnId = 'testVpnId';
10. vpnConnection.destroy(vpnId).then(() => {
11. console.info("destroy success");
12. }).catch((error: BusinessError) => {
13. console.error(`destroy fail, Code is ${error.code}, message is ${error.message}`);
14. });
15. }
16. }
```

### generateVpnId20+

支持设备PhonePC/2in1TabletWearable

generateVpnId(): Promise<string>

生成VPN唯一标识。使用Promise异步回调。

如需使用系统多VPN能力，需调用该接口生成vpnId，配置到VpnConfig中。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | 以Promise形式返回获取结果，返回vpnId。 |

**错误码：**

以下错误码的详细介绍请参见[VPN错误码](errorcode-net-vpn.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19900001 | Invalid parameter value. |
| 19900002 | System internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { vpnExtension, VpnExtensionAbility } from '@kit.NetworkKit';
2. import { BusinessError } from "@kit.BasicServicesKit";

4. export default class MyVpnExtAbility extends VpnExtensionAbility {
5. onCreate() {
6. let vpnConnection = vpnExtension.createVpnConnection(this.context);
7. vpnConnection.generateVpnId().then((data) => {
8. if (data) {
9. console.info("generateVpnId success, vpnId = " + JSON.stringify(data));
10. }
11. }).catch((error: BusinessError) => {
12. console.error(`generateVpnId fail, Code is ${error.code}, message is ${error.message}`);
13. });
14. }
15. }
```

## VpnConfig

支持设备PhonePC/2in1TabletWearable

三方VPN配置参数。

**系统能力**：SystemCapability.Communication.NetManager.Vpn

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| addresses | Array<[LinkAddress](js-apis-net-connection.md#linkaddress)> | 否 | 否 | VPN虚拟网卡的IP地址。 |
| vpnId20+ | string | 否 | 是 | VPN唯一标识。 |
| routes | Array<[RouteInfo](js-apis-net-connection.md#routeinfo)> | 否 | 是 | VPN虚拟网卡的路由信息（目前最多可配置1024条路由）。 |
| dnsAddresses | Array<string> | 否 | 是 | DNS服务器地址信息。当配置DNS服务器地址后，VPN启动状态下被代理的应用上网时，使用配置的DNS服务器做DNS查询。 |
| searchDomains | Array<string> | 否 | 是 | DNS的搜索域列表。 |
| mtu | number | 否 | 是 | 最大传输单元MTU值（单位：字节）。取值范围：[576，1500]。 |
| isIPv4Accepted | boolean | 否 | 是 | 是否支持IPV4。true表示支持，false表示不支持, 默认值为true。 |
| isIPv6Accepted | boolean | 否 | 是 | 是否支持IPV6。true表示支持，false表示不支持, 默认值为false。 |
| isInternal | boolean | 否 | 是 | 是否支持内置VPN。true表示支持，false表示不支持, 默认值为false。 |
| isBlocking | boolean | 否 | 是 | 是否阻塞模式。true表示阻塞模式，false表示非阻塞模式, 默认值为false。 |
| trustedApplications | Array<string> | 否 | 是 | 受信任的应用信息列表，string类型表示的包名。当配置该列表后，仅该列表中的应用数据才能根据routes被VPN代理。  **注意**：trustedApplications和blockedApplications列表不能同时配置。 |
| blockedApplications | Array<string> | 否 | 是 | 被阻止的应用信息列表，string类型表示的包名。当配置该列表后，该列表中的应用数据不会被VPN代理，其他应用可以根据routes配置被VPN代理。  **注意**：trustedApplications和blockedApplications列表不能同时配置。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { vpnExtension} from '@kit.NetworkKit';

3. let vpnConfig: vpnExtension.VpnConfig = {
4. addresses: [],
5. vpnId: '123',
6. routes: [{
7. interface: "eth0",
8. destination: {
9. address: {
10. address:'',
11. family:1,
12. port:8080
13. },
14. prefixLength:1
15. },
16. gateway: {
17. address:'',
18. family:1,
19. port:8080
20. },
21. hasGateway: true,
22. isDefaultRoute: true,
23. }],
24. mtu: 1400,
25. dnsAddresses: ["223.5.5.5", "223.6.6.6"],
26. trustedApplications: [],
27. blockedApplications: [],
28. }
29. let context: vpnExtension.VpnExtensionContext;

31. function vpnCreate(){
32. let vpnConnection: vpnExtension.VpnConnection = vpnExtension.createVpnConnection(context);
33. vpnConnection.create(vpnConfig).then((data) => {
34. console.info("VPN create " + JSON.stringify(data));
35. })
36. }
```
