---
title: 系统能力SystemCapability使用指南-API参考概述 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/syscap
generated: '2025-10-18 00:06:31'
---

## 概述

### 系统能力与 API

SysCap，全称SystemCapability，即系统能力，指操作系统中每一个相对独立的特性，如蓝牙，WIFI，NFC，摄像头等，都是系统能力之一。每个系统能力对应多个API，随着目标设备是否支持该系统能力共同存在或消失，也会随着DevEco Studio一起提供给开发者做联想。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.33044555079402491560194455600479:50001231000000:2800:F11A8A1CF95593CC4A5CC03DF8A100C8982BB937C2ADE827CE9421A487BE7D81.png)

### 支持能力集，联想能力集与要求能力集

支持能力集，联想能力集与要求能力集都是系统能力的集合。

支持能力集描述的是设备能力，要求能力集描述的是应用能力。若应用A的要求能力集是设备N的支持能力集的子集，则应用A可分发到设备N上安装运行，否则不能分发。

联想能力集是该应用开发时，DevEco Studio可联想的API所在的系统能力集合。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.92217985206803238727584820846588:50001231000000:2800:6286F40E99BE52411C0033DB5924659CDD9F8D35EE7420A23E3614908DBFA268.png)

### 设备与支持能力集

每个设备根据其硬件能力，对应不同的支持能力集。

SDK将设备分为两组，典型设备和自定义设备，典型设备的支持能力集由HarmonyOS来定义，自定义设备由设备厂商给出。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.84340148176414648215151166065788:50001231000000:2800:CC2C2A55A5286119BD0D0C5DDA9BD3B56540BB74650C9FF22B4FA9F1F6051658.png)

### 设备与SDK能力的对应

SDK向DevEco Studio提供全量API，DevEco Studio识别开发者项目中选择的设备形态，找到该设备的支持能力集，筛选支持能力集包含的API并提供API联想。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.89305805511918521710410320800441:50001231000000:2800:8F4053A85DEDA015A492BF3DDB8378296794D812F0A7A11F182A5140A185B91F.png)

## SysCap开发指导

### 加入自定义syscap

在某具体的设备型号上，能力可能超出工程默认设备定义的能力集范围，如果需要使用此部分能力，需要额外配置自定义的syscap。

请在DevEco Studio工程的模块/src/main目录下，手动创建syscap.json文件。如在entry/src/main目录右键，点击New > File。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.88733020815131064236292040494265:50001231000000:2800:C98F8B801618612F5B6B916B29ADBC6BE0EBB1705D4816367379A08446926338.png)

新建文件命名为syscap.json。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.30799124026878857217082069711444:50001231000000:2800:999E6EE923D8BD1DB1FDD8DE7CAB1D06B533731EED37BDFE1D862C0EC1B4F629.png)

打开新建的syscap.json文件。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163107.25074748333705980945811352322335:50001231000000:2800:85DD4EEF6E5A33A3DD3F8EDC2E4296CA73A0318CCE3FDB30408D1ED66BE2DBB7.png)

按如下格式填入所需要使用的SysCaps。以使用NFC能力为例，syscap.json文件示例如下。

收起

自动换行

深色代码主题

复制

```json
1. {
2. "devices": {
3. "general": [
4. // 每一个典型设备对应一个syscap支持能力集，可配置多个典型设备，应与工程所选择的设备一致
5. "phone"
6. ]
7. },
8. "development": {
9. // addedSysCaps内的sycap集合与devices中配置的各设备支持的syscap集合的并集共同构成联想能力集。
10. "addedSysCaps": [
11. "SystemCapability.Communication.NFC.Core",
12. "SystemCapability.Communication.NFC.CardEmulation",
13. "SystemCapability.Communication.NFC.Tag"
14. ]
15. }
16. }
```

### 单设备应用开发

默认应用的联想能力集，要求系统能力集和设备的支持系统能力集相等，开发者修改要求能力集需要慎重。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163108.00995692609328421962025933418897:50001231000000:2800:83F9026A3FD260F55DD95CA238A449F360F558295F9C4F57BF6BFC7FC3692238.png)

### 跨设备应用开发

默认应用的联想能力集是多个设备支持能力集的并集，要求能力集则是交集。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163108.27172719501644441581596545749400:50001231000000:2800:8C900EC4C794FB310DE4FB02602E46C3A353449A081957081FCDC077F85E0F25.png)

### 判断 API 是否可以使用

当前提供了ArkTS API和Native API用于帮助判断某个API是否可以使用。

- ArkTS API

  - 方法1：HarmonyOS定义了API canIUse帮助开发者来判断该设备是否支持某个特定的syscap。

    收起

    自动换行

    深色代码主题

    复制

    ```typescript
    1. if (canIUse("SystemCapability.ArkUI.ArkUI.Full")) {
    2. console.log("该设备支持SystemCapability.ArkUI.ArkUI.Full");
    3. } else {
    4. console.log("该设备不支持SystemCapability.ArkUI.ArkUI.Full");
    5. }
    ```
  - 方法2：开发者可通过import的方式将模块导入，若当前设备不支持该模块，import的结果为undefined，开发者在使用其API时，需要判断其是否存在。

    收起

    自动换行

    深色代码主题

    复制

    ```typescript
    1. import geolocationManager from '@ohos.geoLocationManager';

    3. try {
    4. geolocationManager.getCurrentLocation((location) => {
    5. console.log('current location: ' + JSON.stringify(location));
    6. });
    7. } catch(err) {
    8. console.error('该设备不支持位置信息' + err);
    9. }
    ```
- Native API

  收起

  自动换行

  深色代码主题

  复制

  ```c
  1. #include <stdio.h>
  2. #include <stdlib.h>
  3. #include "syscap_ndk.h"

  5. char syscap[] = "SystemCapability.ArkUI.ArkUI.Full";
  6. bool result = canIUse(syscap);
  7. if (result) {
  8. printf("SysCap: %s is supported!\n", syscap);
  9. } else {
  10. printf("SysCap: %s is not supported!\n", syscap);
  11. }
  ```

除此之外，开发者可以通过API参考文档查询API接口所属的SysCap。

### 不同设备相同能力的差异检查

即使是相同的系统能力，在不同的设备下，也会有能力的差异。比如同是摄像头的能力，平板设备优于智能穿戴设备。

以下示例通过人脸识别功能进行举例：

收起

自动换行

深色代码主题

复制

```typescript
1. import userAuth from '@ohos.userIAM.userAuth';

3. const authParam : userAuth.AuthParam = {
4. challenge: new Uint8Array(),
5. authType: [userAuth.UserAuthType.PIN],
6. authTrustLevel: userAuth.AuthTrustLevel.ATL1,
7. };
8. const widgetParam :userAuth.WidgetParam = {
9. title: '请输入密码',
10. };

12. // 在使用接口时可通过try...catch捕获异常。如果接口的SysCap不支持当前设备，将返回801错误码。
13. try {
14. let userAuthInstance = userAuth.getUserAuthInstance(authParam, widgetParam);
15. userAuthInstance.start();
16. console.log('设备认证成功');
17. } catch (error) {
18. console.error('auth catch error: ' + JSON.stringify(error));
19. }
```

### 设备间的SysCap差异如何产生的

设备的SysCap因产品解决方案厂商拼装的部件组合不同而不同，整体流程如下图：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163108.47538033798199964924550266976023:50001231000000:2800:AD2A1063513720A0331407727B53ACF372F261BD41C49BF853E07D86CE84D218.png)

1. 一套操作系统源码由可选和必选部件集组成，不同的部件为对外体现的系统能力不同，即部件与 SysCap 之间映射关系。
2. 发布归一化的SDK，API与SysCap之间存在映射关系。
3. 产品解决方案厂商按硬件能力和产品诉求，可按需拼装部件。
4. 产品配置的部件可以是系统部件，也可以是三方开发的私有部件，由于部件与SysCap间存在映射，所有拼装后即可得到该产品的SysCap集合。
5. SysCap集编码生成 PCID (Product Compatibility ID， 产品兼容性标识)，应用开发者可将PCID导入IDE解码成SysCap，开发时对设备的SysCap差异做兼容性处理。
6. 部署到设备上的系统参数中包含了SysCap集，系统提供了native的接口和应用接口，可供系统内的部件和应用查询某个SysCap是否存在。
7. 应用开发过程中，应用必要的SysCap将被编码成RPCID（Required Product Compatibility ID），并写入应用安装包中。应用安装时，包管理器将解码RPCID得到应用需要的 SysCap，与设备当前具备的SysCap比较，若应用要求的SysCap都被满足，则安装成功。
8. 应用运行时，可通过canIUse接口查询设备的SysCap，保证在不同设备上的兼容性。
