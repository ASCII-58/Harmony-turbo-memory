---
title: quickBarManager（快捷栏管理服务）-ArkTS API-Desktop Extension Kit（桌面拓展服务）-基础功能-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/desktop-quickbar-extension-manager
generated: '2025-10-18 12:06:28'
---

本模块为应用提供接入快捷栏能力。应用可以通过接入相应的API，可自定义应用在快捷栏右键菜单。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager }
from '@kit.DeskTopExtensionKit';
```

## quickBarManager.QuickTaskInfo

支持设备PC/2in1

快捷栏菜单任务的详细参数。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

| **名称** | **类型** | **只读** | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| taskName | string | 否 | 否 | 快捷栏图标菜单任务的任务名称。  取值范围：小于512个字符。 |
| abilityName | string | 否 | 否 | 点击菜单任务拉起的应用的Ability名称。  取值范围：小于512个字符。 |
| moduleName | string | 否 | 是 | 点击菜单项任务拉起的应用的Ability所在的模块名称。  取值范围：小于512个字符。  默认值：'' |
| taskIcon | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | 是 | 快捷栏图标菜单任务的图片信息，支持JPEG、PNG、GIF、WebP、BMP、SVG、ICO、DNG等图片类型。  默认值：undefined  说明  建议使用512vp \* 512vp大小的图片，若不传入图片信息，则使用应用图标作为任务图标。 |
| taskDetail | string | 否 | 是 | 快捷栏图标菜单任务的描述信息。  默认值：'' |
| parameters | [ParameterItem](desktop-quickbar-extension-manager.md#section1217412444191)[] | 否 | 是 | 快捷栏图标菜单任务的自定义参数。  默认值：undefined |

## quickBarManager.QuickTask

支持设备PC/2in1

应用的快捷栏菜单任务的信息。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

| **名称** | **类型** | **只读** | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| taskId | number | 是 | 否 | 快捷栏图标菜单任务的任务Id。  取值范围：大于0。 |
| categoryId | number | 是 | 否 | 快捷栏图标菜单分组的分组Id。  取值范围：大于0。 |
| taskInfo | [QuickTaskInfo](desktop-quickbar-extension-manager.md#section105181855219) | 否 | 否 | 接入快捷栏的任务信息。 |

## quickBarManager.ParameterItem

支持设备PC/2in1

快捷栏菜单任务的自定义参数，表示WantParams，由开发者自行决定传入的键值对。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

| **名称** | **类型** | **只读** | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| key | string | 否 | 否 | 自定义参数的key值。 |
| value | string | 否 | 否 | 自定义参数的value值。 |

## quickBarManager.CustomCategory

支持设备PC/2in1

应用的快捷栏菜单分组的信息。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

| **名称** | **类型** | **只读** | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| categoryId | number | 是 | 否 | 快捷栏图标菜单分组的分组Id。  取值范围：大于0。 |
| categoryName | string | 否 | 否 | 快捷栏图标菜单分组的分组名称。  取值范围：小于512个字符，超长显示省略号。 |

## quickBarManager.addCustomCategory

支持设备PC/2in1

addCustomCategory(context: common.Context, categoryName: string): Promise<CustomCategory>

应用接入快捷栏方法，应用可通过addCustomCategory接口添加快捷栏分组。添加一个分组后才可以往分组里添加任务。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| categoryName | string | 是 | 快捷栏图标菜单分组的分组名称。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<[CustomCategory](desktop-quickbar-extension-manager.md#section19779819185015)> | Promise对象，返回菜单分组信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210001 | Maximum number of categories reached |
| 1020210002 | Duplicate category name. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function updateQuickOperationHeight(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. try {
13. const res = await quickBarManager.addCustomCategory(context, '最近任务')
14. console.log(`customCategory info: ${JSON.stringify(res)}`)
15. } catch (error) {
16. console.error(`addCustomCategory failed. error code: ${error.code}, error message: ${error.message}`);
17. }
18. }
```

## quickBarManager.addQuickTask

支持设备PC/2in1

addQuickTask(context: common.Context, categoryId: number, taskInfo: QuickTaskInfo): Promise<QuickTask>

应用接入快捷栏方法，应用可通过addQuickTask接口添加快捷栏任务。打开应用图标在快捷栏的右键菜单，即可看到添加后对应的菜单项。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| categoryId | number | 是 | 快捷栏图标菜单分组的分组Id。 |
| taskInfo | [QuickTaskInfo](desktop-quickbar-extension-manager.md#section105181855219) | 是 | 快捷栏图标菜单任务的详细信息。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<[QuickTask](desktop-quickbar-extension-manager.md#section16180063819)> | Promise对象，返回菜单任务信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210003 | The category not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function addQuickTask(context: Context) {
9. if (context === undefined) {
10. return
11. }
12. // 将media目录下的图片转换为pixelMap类型，作为任务的图标
13. let imagePixelMap: PixelMap = context.resourceManager.getDrawableDescriptor($r("app.media.testImage")).getPixelMap();
14. // 构建parameters信息
15. let parameters: quickBarManager.ParameterItem = {
16. key: 'testKey',
17. value: 'testValue'
18. }
19. // 构建QuickTaskInfo信息
20. let task: quickBarManager.QuickTaskInfo = {
21. taskName: '测试任务名称',
22. abilityName: 'TestAbility1',
23. moduleName: 'entry',
24. // 参数可选
25. taskIcon: imagePixelMap,
26. // 参数可选
27. taskDetail: '任务的描述',
28. parameters: [parameters]
29. }
30. try {
31. // 获取所有的分组信息，将任务添加到想要的分组中
32. const categoryList = await quickBarManager.getCustomCategories(context);
33. // 选择添加任务到第一个分组中
34. let res = await quickBarManager.addQuickTask(context, categoryList[0].categoryId, task);
35. console.log(`quickTask info: ${JSON.stringify(res)}`);
36. } catch (error) {
37. console.error(`addQuickTask failed. error code: ${error.code}, error message: ${error.message}`);
38. }
39. }
```

## quickBarManager.getCustomCategories

支持设备PC/2in1

getCustomCategories(context: common.Context): Promise<CustomCategory[]>

应用接入快捷栏方法，应用可通过getCustomCategories接口获取在快捷栏定义的所有分组。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<[CustomCategory](desktop-quickbar-extension-manager.md#section19779819185015)[]> | Promise对象，返回所以菜单分组信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210003 | The category not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function getCustomCategories(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. try {
13. const res = await quickBarManager.getCustomCategories(context);
14. console.log(`customCategoryList info: ${JSON.stringify(res)}`);
15. } catch (error) {
16. console.error(`getCustomCategories failed. error code: ${error.code}, error message: ${error.message}`);
17. }
18. }
```

## quickBarManager.getTasksFromCategory

支持设备PC/2in1

getTasksFromCategory(context: common.Context, categoryId: number): Promise<QuickTask[]>

应用接入快捷栏方法，应用可通过getTasksFromCategory接口获取某个快捷栏分组下的所有任务信息。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| categoryId | number | 是 | 快捷栏图标菜单分组的分组Id。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<[QuickTask](desktop-quickbar-extension-manager.md#section16180063819)[]> | Promise对象，返回一个分组下的所有任务信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210003 | The category not found. |
| 1020210004 | The quick task not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function getTasksFromCategory(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. try {
13. // 获取所有的分组信息，用于获取分组下所有的任务
14. const category = await quickBarManager.getCustomCategories(context);
15. // 选择获取第一个分组下的所有任务
16. const res = await quickBarManager.getTasksFromCategory(context, category[0].categoryId)
17. console.log(`quickTaskList info: ${JSON.stringify(res)}`);
18. } catch (error) {
19. console.error(`getTasksFromCategory failed. error code: ${error.code}, error message: ${error.message}`);
20. }
21. }
```

## quickBarManager.updateCustomCategory

支持设备PC/2in1

updateCustomCategory(context: common.Context, category: CustomCategory): Promise<void>

应用接入快捷栏方法，应用可通过updateCustomCategory接口更新快捷栏分组。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| category | [CustomCategory](desktop-quickbar-extension-manager.md#section19779819185015) | 是 | 快捷栏图标的菜单分组信息。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210003 | The category not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function updateCustomCategory(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. const category: quickBarManager.CustomCategory = {
13. categoryId: 1,
14. categoryName: 'demo'
15. }
16. try {
17. await quickBarManager.updateCustomCategory(context, category);
18. } catch (error) {
19. console.error(`updateCustomCategory failed. error code: ${error.code}, error message: ${error.message}`);
20. }
21. }
```

## quickBarManager.updateQuickTask

支持设备PC/2in1

updateQuickTask(context: common.Context, task: QuickTask): Promise<void>

应用接入快捷栏方法，应用可通过updateQuickTask接口更新快捷栏任务。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| task | [QuickTask](desktop-quickbar-extension-manager.md#section16180063819) | 是 | 快捷栏图标的菜单任务信息。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210004 | The quick task not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function updateQuickTask(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. // 获取图片资源
13. let imagePixelMap: PixelMap = context.resourceManager.getDrawableDescriptor($r("app.media.testUpdateImage")).getPixelMap();
14. // 构建parameters
15. let parameters: quickBarManager.ParameterItem = {
16. key: 'testKey',
17. value: 'testValue'
18. }
19. let taskInfo: quickBarManager.QuickTaskInfo = {
20. taskName: 'newTaskName',
21. abilityName: 'newEntryAbility',
22. moduleName: 'newModuleName',
23. // 参数可选
24. taskIcon: imagePixelMap,
25. // 参数可选
26. taskDetail: '任务的描述',
27. // 参数可选
28. parameters: [parameters]
29. }

31. const task: quickBarManager.QuickTask = {
32. taskId: 1,
33. categoryId: 1,
34. taskInfo: taskInfo
35. }

37. try {
38. await quickBarManager.updateQuickTask(context,task);
39. } catch (error) {
40. console.error(`updateQuickTask failed. error code: ${error.code}, error message: ${error.message}`);
41. }
42. }
```

## quickBarManager.deleteQuickTask

支持设备PC/2in1

deleteQuickTask(context: common.Context, taskId: number): Promise<void>

应用接入快捷栏方法，应用可通过deleteQuickTask接口删除快捷栏任务。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| taskId | number | 是 | 快捷栏图标的菜单任务的Id。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210004 | The quick task not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function deleteQuickTask(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. try {
13. // 删除任务id为1的任务
14. await quickBarManager.deleteQuickTask(context, 1);
15. } catch (error) {
16. console.error(`deleteQuickTask failed. error code: ${error.code}, error message: ${error.message}`);
17. }
18. }
```

## quickBarManager.deleteCustomCategory

支持设备PC/2in1

deleteCustomCategory(context: common.Context, categoryId: number): Promise<void>

应用接入快捷栏方法，应用可通过deleteCustomCategory接口删除快捷栏分组，其下的所有任务也会随着一起删除。

**系统能力：**SystemCapability.PCService.QuickBarManager

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md#context) | 是 | 上下文信息。 |
| taskId | number | 是 | 快捷栏图标的菜单任务的Id。 |

**返回值：**

| 参数名 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回值。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](statusbar-extension-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | The parameter check failed. |
| 1020210003 | The category not found. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { quickBarManager } from '@kit.DeskTopExtensionKit';
2. import context from '@ohos.app.ability.common';

4. /**
5. * 可以通过自定义组件的内置方法获取Context信息
6. * 具体方法：this.getUIContext().getHostContext();
7. */
8. async function deleteCustomCategory(context: Context) {
9. if (context === undefined) {
10. return;
11. }
12. try {
13. // 删除分组id为1的分组
14. await quickBarManager.deleteCustomCategory(context, 3);
15. } catch (error) {
16. console.error(`deleteCustomCategory failed. error code: ${error.code}, error message: ${error.message}`);
17. }
18. }
```
