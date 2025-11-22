---
title: arViewController（AR场景管理能力）-ArkTS API-AR Engine（AR引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-api-arviewcontroller
generated: '2025-10-18 13:55:30'
---

本模块提供AR Engine（AR引擎服务）的arViewController（AR场景管理能力）相关接口。

基础核心能力包括AR会话管理、空间对象管理与场景化管理。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

## 导入模块

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController }
from '@kit.AREngine';
```

## ARViewContext

支持设备PhoneTablet

ARView上下文，用于AR场景管理，包括初始化、暂停、恢复及销毁。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

### ARViewContext.init

支持设备PhoneTablet

init(): Promise<void>

初始化[ARViewContext](arengine-api-arviewcontroller.md#section12681656121519)，初始化AR会话和设置AR渲染场景等。

使用Promise异步回调。

**需要权限：**ohos.permission.CAMERA and ohos.permission.GYROSCOPE and ohos.permission.ACCELEROMETER

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**返回值：**

| **类型** | **说明** |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permissions not granted, such as the camera permission. |
| 801 | Device not compatible. |
| 1009200001 | Failure. |
| 1009200007 | Configuration not supported. |
| 1009200008 | Resource exhausted. |
| 1009200009 | Service unavailable. |
| 1009200010 | Camera unavailable. |
| 1009200201 | ARView invalid operation. |
| 1009200202 | Graphics3D AR scene required. |
| 1009200203 | AREngine config required. |
| 1009200204 | AR session setup failed. |
| 1009200205 | AR scene camera setup failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arViewController } from '@kit.AREngine';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
5. context.init().then(() => {
6. console.info('Initialization successful.');
7. }).catch((error: BusinessError) => {
8. console.error(`Initialization failed. error code: ${error.code}`);
9. })
```

### ARViewContext.pause

支持设备PhoneTablet

pause(): void

暂停相机跟踪与AR场景渲染。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200001 | Failure. |
| 1009200201 | ARView invalid operation. |
| 1009200204 | AR session setup failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arViewController } from '@kit.AREngine';

3. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
4. context.pause();
```

### ARViewContext.destroy

支持设备PhoneTablet

destroy(): Promise<void>

销毁[ARViewContext](arengine-api-arviewcontroller.md#section12681656121519)，释放ARView使用资源，包括AR会话与呈现场景销毁，在退出ARView时使用。

使用Promise异步回调。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**返回值：**

| **类型** | **说明** |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200001 | Failure. |
| 1009200201 | ARView invalid operation. |
| 1009200204 | AR session setup failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arViewController } from '@kit.AREngine';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
5. context.destroy().then(() => {
6. console.info('Destruction successful.');
7. }).catch((error: BusinessError) => {
8. console.error(`Destruction failed. error code: ${error.code}`);
9. })
```

### ARViewContext.resume

支持设备PhoneTablet

resume(): void

用于恢复暂停的相机跟踪与AR场景渲染。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200001 | Failure. |
| 1009200010 | Camera unavailable. |
| 1009200201 | ARView invalid operation. |
| 1009200204 | AR session setup failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arViewController } from '@kit.AREngine';

3. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
4. context.resume();
```

### ARViewContext.scene

支持设备PhoneTablet

set scene(scene: Scene)

设置ARView的AR场景。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scene | [Scene](js-apis-inner-scene.md#scene-1) | 是 | AR呈现场景，用于管理空间节点。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200201 | ARView invalid operation. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene } from '@kit.ArkGraphics3D';
2. import { arViewController } from '@kit.AREngine';

4. Scene.load().then(async (scene: Scene) => {
5. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
6. context.scene = scene;
7. })
```

### ARViewContext.scene

支持设备PhoneTablet

get scene(): Scene

获得的AR呈现场景，用于管理空间节点。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [Scene](js-apis-inner-scene.md#scene-1) | AR呈现场景，用于管理空间节点。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200201 | ARView invalid operation. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene } from '@kit.ArkGraphics3D';
2. import { arViewController } from '@kit.AREngine';

4. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
5. let scene: Scene = context.scene;
```

### ARViewContext.session

支持设备PhoneTablet

get session(): arEngine.ARSession | undefined

获取AR会话，用于获取相关AR环境跟踪、相机跟踪、命中检测等能力，如相机位姿、平面信息、创建锚点等。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**返回值**:

| 类型 | 说明 |
| --- | --- |
| [arEngine](arengine-api-arengine.md).[ARSession](arengine-api-arengine.md#section19193165314510) | undefined | 获得的AR会话内容，AR会话正常设置之后返回为arEngine.ARSession，异常设置或异常操作导致ARViewContext未初始化成功，返回undefined。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';

3. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
4. let arSession: arEngine.ARSession | undefined = context.session;
```

### ARViewContext.config

支持设备PhoneTablet

set config(conf: arEngine.ARConfig)

设置AR会话的配置文件，如北向坐标、性能模式等。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| conf | [arEngine](arengine-api-arengine.md).[ARConfig](arengine-api-arengine.md#section1262116345111) | 是 | [ARSession](arengine-api-arengine.md#section19193165314510)的功能配置参数。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200201 | ARView invalid operation. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';

3. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
4. context.config = {
5. type: arEngine.ARType.WORLD,
6. poseMode: arEngine.ARPoseMode.GRAVITY_AND_HEADING,
7. powerMode: arEngine.ARPowerMode.POWER_SAVING,
8. depthMode: arEngine.ARDepthMode.AUTOMATIC
9. }
```

### ARViewContext.callback

支持设备PhoneTablet

set callback(callback: ARViewCallback);

回调函数，可根据回调功能实现对应业务逻辑。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [ARViewCallback](arengine-api-arviewcontroller.md#section9396615174614) | 是 | ARViewCallback抽象类，声明ARView的回调接口。 |

**错误码**：

以下错误码的详细介绍请参见[AR Engine错误码](arengine-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1009200201 | ARView invalid operation. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';
2. import { Node } from '@kit.ArkGraphics3D';

4. class ARViewCallbackImpl extends arViewController.ARViewCallback {

6. onAnchorAdd(ctx: arViewController.ARViewContext, node: Node, anchor: arEngine.ARAnchor): void {
7. console.info('onAnchorAdd');
8. console.info(`add anchor id = ${String(anchor.id)}`);
9. console.info(`add anchor translation = ${anchor.getPose().translation}`);
10. console.info(`add node pose = ${node.position}`);
11. }

13. onAnchorUpdate(ctx: arViewController.ARViewContext, node: Node, anchor: arEngine.ARAnchor): void {
14. console.info('onAnchorUpdate');
15. console.info(`update anchor id = ${String(anchor.id)}`);
16. console.info(`update anchor translation = ${anchor.getPose().translation}`);
17. console.info(`update node pose = ${node.position}`);
18. }

20. onFrameUpdate(ctx: arViewController.ARViewContext, sysBootTs: number): void {
21. let arSession: arEngine.ARSession | undefined = ctx.session;
22. if (arSession) {
23. let frame = arSession.getFrame();
24. if (!frame) {
25. console.error('Failed to get arSession.frame, it is undefined or null');
26. } else {
27. console.info(`Succeeded in getting arSession.frame = ${frame.timestamp}`);
28. frame.release();
29. }
30. } else {
31. console.error('Failed to get arSession, arSession is undefined');
32. }
33. }
34. }

36. let context: arViewController.ARViewContext = new arViewController.ARViewContext();
37. context.callback = new ARViewCallbackImpl();
```

## ARViewCallback

支持设备PhoneTablet

ARViewCallback抽象类，声明ARView的回调接口。

开发者需继承此类并且根据业务逻辑实现回调子类。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

### ARViewCallback.onAnchorAdd

支持设备PhoneTablet

abstract onAnchorAdd(ctx: ARViewContext, node: Node, anchor: arEngine.ARAnchor): void

当AR会话检测到新平面时，平面自动创建锚点以及对应的场景节点，并在帧刷新逻辑中自动触发此回调函数。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ctx | [ARViewContext](arengine-api-arviewcontroller.md#section12681656121519) | 是 | 当前ARView的上下文信息（ARViewContext）。 |
| node | [Node](js-apis-inner-scene-nodes.md#node) | 是 | 新建锚点对应的AR场景节点。  注意  Node属于AGP（Ark Graphics Platform）渲染引擎能力，使用了AGP齐世界坐标系，与AR Engine所使用的的重力对齐世界坐标系不一致，与anchor参数一同使用时需注意区分。具体参见[AR Engine重力对齐世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section51232054151614)与[AGP世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section7594451483)。 |
| anchor | [arEngine](arengine-api-arengine.md).[ARAnchor](arengine-api-arengine.md#section106411242143016) | 是 | 新平面对应的新创建的锚点。  注意  [ARAnchor](arengine-api-arengine.md#section106411242143016)的位姿使用了AR Engine重力对齐世界坐标系。具体参见[AR Engine重力对齐世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section51232054151614)。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';
2. import { Node } from '@kit.ArkGraphics3D';

4. // 参考ARViewContext.callback接口示例代码创建callback类再实现该接口
5. onAnchorAdd(ctx: arViewController.ARViewContext, node: Node, anchor: arEngine.ARAnchor): void {
6. // 其他操作
7. }
```

### ARViewCallback.onAnchorUpdate

支持设备PhoneTablet

abstract onAnchorUpdate(ctx: ARViewContext, node: Node, anchor: arEngine.ARAnchor): void

更新AR会话中的锚点时，ARView自动检测该锚点对应的场景节点，并调用该回调函数。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ctx | [ARViewContext](arengine-api-arviewcontroller.md#section12681656121519) | 是 | 当前ARView的上下文信息（ARViewContext）。 |
| node | [Node](js-apis-inner-scene-nodes.md#node) | 是 | 新建锚点对应的AR场景节点。  注意  Node属于AGP（Ark Graphics Platform）渲染引擎能力，使用了AGP齐世界坐标系，与AR Engine所使用的的重力对齐世界坐标系不一致，与anchor参数一同使用时需注意区分。具体参见[AR Engine重力对齐世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section51232054151614)与[AGP世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section7594451483)。 |
| anchor | [arEngine](arengine-api-arengine.md).[ARAnchor](arengine-api-arengine.md#section106411242143016) | 是 | 更新锚点。  注意  [ARAnchor](arengine-api-arengine.md#section106411242143016)的位姿使用了AR Engine重力对齐世界坐标系。具体参见[AR Engine重力对齐世界坐标系](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arengine-coordinate#section51232054151614)。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';
2. import { Node } from '@kit.ArkGraphics3D';

4. // 参考ARViewContext.callback接口示例代码创建callback类再实现该接口
5. onAnchorUpdate(ctx: arViewController.ARViewContext, node: Node, anchor: arEngine.ARAnchor): void {
6. // 其他操作
7. }
```

### ARViewCallback.onFrameUpdate

支持设备PhoneTablet

abstract onFrameUpdate(ctx: ARViewContext, sysBootTs: number): void

AR场景每帧刷新前会自动触发该回调，开发者可以基于此回调进行AR实体摆放位姿调整、动画调整以及相机位姿调整等。

**系统能力：**SystemCapability.AREngine.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ctx | [ARViewContext](arengine-api-arviewcontroller.md#section12681656121519) | 是 | 当前ARView的上下文信息。 |
| sysBootTs | number | 是 | 时间戳，单位为us。 |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { arEngine, arViewController } from '@kit.AREngine';

3. // 参考ARViewContext.callback接口示例代码创建callback类再实现该接口
4. onFrameUpdate(ctx: arViewController.ARViewContext, sysBootTs: number): void {
5. let arSession: arEngine.ARSession | undefined = ctx.session;
6. if (arSession) {
7. let frame = arSession.getFrame();
8. if (!frame){
9. console.error('Failed to get arSession.frame, it is undefined or null');
10. } else {
11. console.info(`Succeeded in getting arSession.frame = ${frame.timestamp}`);
12. frame.release();
13. }
14. } else {
15. console.error('Failed to get arSession, arSession is undefined');
16. }
17. }
```
