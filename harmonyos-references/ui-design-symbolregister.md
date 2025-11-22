---
title: symbolRegister-ArkTS API-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-symbolregister
generated: '2025-10-18 10:57:54'
---

本模块提供自定义Symbol图标资源与动效参数资源注册加载能力。

**起始版本：**5.1.1(19)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { symbolRegister }
from '@kit.UIDesignKit';
```

## symbolRegister.registerSymbol

支持设备PhonePC/2in1TabletTV

registerSymbol(ttfSrc: resourceManager.Resource, jsonSrc: resourceManager.Resource): boolean

注册自定义Symbol资源。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.1.1(19)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| ttfSrc | [resourceManager.Resource](ts-types.md#resource) | 是 | 自定义Symbol图标资源。 |
| jsonSrc | [resourceManager.Resource](ts-types.md#resource) | 是 | 自定义Symbol动效参数资源。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回注册结果，true：注册成功，false：注册失败。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 801 | Device Type error. |
| 1012600002 | TTF or JSON resource out of size. |
| 1012600003 | TTF or JSON resource content error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { symbolRegister } from '@kit.UIDesignKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. @Entry
5. @Component
6. struct test {
7. aboutToAppear(): void {
8. try {
9. // 注册自定义的Symbol资源,在resource/rawfile目录下配置图标资源
10. let result = symbolRegister.registerSymbol($rawfile("symbol/symbol_register.ttf"), $rawfile("symbol/symbol_register.json"));
11. } catch (error) {
12. let err = error as BusinessError;
13. console.error("errCode:" + err.code)
14. console.error("error " + err.message);
15. }
16. }
17. build() {
18. Column(){
19. SymbolGlyph($r('app.string.symbol_custom_phone_fill_1'))
20. }
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163340.69863873921594453682297088435084:50001231000000:2800:5D4FC5DA8A7ED663A6D2D4F9A26F8396145E2C6AAD21837EDBD18FB03F9D82B4.png)
