---
title: SceneNode-graphics3d-ArkTS API-ArkGraphics 3D（方舟3D图形）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-scene-nodes
generated: '2025-10-18 15:56:30'
---

本模块提供3D图形中场景资源结点的类型及操作方法。

说明

本模块首批接口从API version 12开始支持，后续版本的新增接口，采用上角标标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayerMask, NodeType, Container, Node, Geometry, LightType, Light, SpotLight, DirectionalLight,
2. Camera } from '@kit.ArkGraphics3D';
```

## LayerMask

支持设备PhonePC/2in1TabletTVWearable

用于定义结点的图层掩码。

### getEnabled

支持设备PhonePC/2in1TabletTVWearable

getEnabled(index: number): boolean

获取指定图层下标图层掩码的使能状态。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 要使能图层的下标，值域为大于等于0的整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回特定下标的图层是否使能。true表示使用图层掩码，false表示不使用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function layerMask(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode_");
9. if (node) {
10. // 获取掩码的使能状态
11. let enabled: boolean = node.layerMask.getEnabled(1);
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

### setEnabled

支持设备PhonePC/2in1TabletTVWearable

setEnabled(index: number, enabled: boolean): void

将特定下标的图层掩码使能。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 要使能图层的下标，值域为大于等于0的整数。 |
| enabled | boolean | 是 | 要设置的使能状态。true表示使用图层掩码，false表示不使用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function layerMask(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. if (node) {
10. // 设置掩码状态
11. node.layerMask.setEnabled(1, true);
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

## NodeType

支持设备PhonePC/2in1TabletTVWearable

结点类型枚举。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NODE | 1 | 结点是空结点。 |
| GEOMETRY | 2 | 几何类型结点。 |
| CAMERA | 3 | 相机类型结点。 |
| LIGHT | 4 | 灯光类型结点。 |

## Container<T>

支持设备PhonePC/2in1TabletTVWearable

定义场景对象的容器。容器提供了一种将场景对象分组到层次结构中的方法。

### append

支持设备PhonePC/2in1TabletTVWearable

append(item: T): void

追加一个对象到容器。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | T类型对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function append(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. if (node) {
10. // append 结点，如果node已经在children中，数量不会增加，但操作仍然生效
11. result.root?.children.get(0)?.children.append(node);
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

### insertAfter

支持设备PhonePC/2in1TabletTVWearable

insertAfter(item: T, sibling: T | null): void

在兄弟结点后面插入对象。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | 要插入结点。 |
| sibling | T | null | 是 | 兄弟结点。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function insertAfter(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. if (node) {
10. // insertAfter 结点，如果node已经在children中，数量不会增加，但操作仍然生效
11. result.root?.children.get(0)?.children.insertAfter(node, null);
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

### remove

支持设备PhonePC/2in1TabletTVWearable

remove(item: T): void

移除指定对象。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | 要移除的对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function remove(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. if (node) {
10. // remove 节点
11. result.root?.children.remove(node);
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

### get

支持设备PhonePC/2in1TabletTVWearable

get(index: number): T | null

获取特定下标对象，获取不到则返回空。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 要获取对象的下标，取值范围是大于等于0的整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | null | 返回获取到的对象，获取不到则返回空值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function get(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. // 从children中get 0号节点
10. result.root?.children.get(0)?.children.insertAfter(node, null);
11. }
12. }).catch((error: Error) => {
13. console.error('Scene load failed:', error);
14. });
15. }
```

### clear

支持设备PhonePC/2in1TabletTVWearable

clear(): void

清空容器内的所有对象。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function clear(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode/Scene/");
9. if (node) {
10. // 清空 node 节点下的所有子节点
11. node.children.clear();
12. }
13. }
14. }).catch((error: Error) => {
15. console.error('Scene load failed:', error);
16. });
17. }
```

### count

支持设备PhonePC/2in1TabletTVWearable

count(): number

获取容器中对象的数量。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回容器中对象个数，取值范围是非负整数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Container, Scene, Node } from '@kit.ArkGraphics3D';

3. function count(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result) {
8. let node : Node | null = result.getNodeByPath("rootNode_");
9. if (node) {
10. let container: Container<Node> = node.children;
11. // 获取children中的节点数
12. let count: number = container.count();
13. }
14. }
15. });
16. }
```

## Node

支持设备PhonePC/2in1TabletTVWearable

3D场景由树状层次结构的结点组成，其中每个结点都实现了Node接口。继承自[SceneResource](js-apis-inner-scene-resources.md#sceneresource-1)。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| position | [Position3](js-apis-inner-scene-types.md#position3) | 否 | 否 | 结点位置。 |
| rotation | [Quaternion](js-apis-inner-scene-types.md#quaternion) | 否 | 否 | 结点旋转角度。 |
| scale | [Scale3](js-apis-inner-scene-types.md#scale3) | 否 | 否 | 结点缩放。 |
| visible | boolean | 否 | 否 | 结点是否可见。true表示该节点可见，false表示不可见。 |
| nodeType | [NodeType](js-apis-inner-scene-nodes.md#nodetype) | 是 | 否 | 结点类型。 |
| layerMask | [LayerMask](js-apis-inner-scene-nodes.md#layermask) | 是 | 否 | 结点的图层掩码。 |
| path | string | 是 | 否 | 结点路径。 |
| parent | [Node](js-apis-inner-scene-nodes.md#node) | null | 是 | 否 | 结点的父结点，不存在则为空值。 |
| children | [Container](js-apis-inner-scene-nodes.md#containert)<[Node](js-apis-inner-scene-nodes.md#node)> | 是 | 否 | 结点的子结点，不存在则为空值。为只读属性，表示不能替换整个children容器，但可以通过容器方法操作子结点（如[append()](js-apis-inner-scene-nodes.md#append)、[insertAfter()](js-apis-inner-scene-nodes.md#insertafter)、[remove()](js-apis-inner-scene-nodes.md#remove)或[clear()](js-apis-inner-scene-nodes.md#clear)）。如果append或insertAfter的结点已存在于容器中，容器会先移除该结点再插入，因此数量不会增加，看似“无效”；添加新结点才会真正增加子结点数量。 |

### getNodeByPath

支持设备PhonePC/2in1TabletTVWearable

getNodeByPath(path: string): Node | null

根据路径获取结点，如果获取不到则返回空。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 场景结点层次中的路径。每层之间使用'/'符号进行分割。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Node](js-apis-inner-scene-nodes.md#node) | null | 返回结点对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Scene, Node } from '@kit.ArkGraphics3D';

3. function getNode(): void {
4. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
5. let scene: Promise<Scene> = Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"));
6. scene.then(async (result: Scene) => {
7. if (result && result.root) {
8. // 查找节点
9. let geo : Node | null = result.root.getNodeByPath("scene/node");
10. }
11. });
12. }
```

## Geometry

支持设备PhonePC/2in1TabletTVWearable

几何节点类型，用于承载可渲染的网格数据，并支持可选的形变功能，继承自[Node](js-apis-inner-scene-nodes.md#node)。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| mesh | [Mesh](js-apis-inner-scene-resources.md#mesh) | 是 | 否 | 网格属性。 |
| morpher20+ | [Morpher](js-apis-inner-scene-resources.md#morpher20) | 是 | 是 | 可选的形变器，用于为几何体添加基于顶点的形变或动画效果。若未设置，则该几何体不支持形变功能。 |

## LightType

支持设备PhonePC/2in1TabletTVWearable

光源类型枚举。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DIRECTIONAL | 1 | 平行光类型。 |
| SPOT | 2 | 点光源类型。 |

## Light

支持设备PhonePC/2in1TabletTVWearable

光源，继承自[Node](js-apis-inner-scene-nodes.md#node)。

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| lightType | [LightType](js-apis-inner-scene-nodes.md#lighttype) | 是 | 否 | 光源类型。 |
| color | [Color](js-apis-inner-scene-types.md#color) | 否 | 否 | 颜色。 |
| intensity | number | 否 | 否 | 光照密度，取值范围是大于0的实数。 |
| shadowEnabled | boolean | 否 | 否 | 是否使能阴影。true表示添加阴影，false表示没有阴影效果。 |
| enabled | boolean | 否 | 否 | 是否使能光源。true表示使用光源，false表示不使用。 |

## SpotLight

支持设备PhonePC/2in1TabletTVWearable

点光源类型，继承自[Light](js-apis-inner-scene-nodes.md#light)。

**系统能力：** SystemCapability.ArkUi.Graphics3D

## DirectionalLight

支持设备PhonePC/2in1TabletTVWearable

平行光类型，继承自[Light](js-apis-inner-scene-nodes.md#light)。

**系统能力：** SystemCapability.ArkUi.Graphics3D

## Camera

支持设备PhonePC/2in1TabletTVWearable

相机类型，Camera继承自[Node](js-apis-inner-scene-nodes.md#node)。

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUi.Graphics3D

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fov | number | 否 | 否 | 视场，取值在0到π弧度之间。 |
| nearPlane | number | 否 | 否 | 近平面，取值大于0。 |
| farPlane | number | 否 | 否 | 远平面，取值大于nearPlane。 |
| enabled | boolean | 否 | 否 | 是否使能相机。true表示使用相机，false表示不使用相机。 |
| postProcess | [PostProcessSettings](js-apis-inner-scene-post-process-settings.md#postprocesssettings) | null | 否 | 否 | 后处理设置。 |
| clearColor | [Color](js-apis-inner-scene-types.md#color) | null | 否 | 否 | 将渲染目标（render target）清空后的特定颜色。 |

### raycast20+

支持设备PhonePC/2in1TabletTVWearable

raycast(viewPosition: Vec2, params: RaycastParameters): Promise<RaycastResult[]>

从屏幕指定位置发射射线，检测并返回所有命中的3D物体信息。使用Promise异步回调。

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| viewPosition | [Vec2](js-apis-inner-scene-types.md#vec2) | 是 | 标准化设备坐标(NDC)，范围[-1, 1]。(-1, -1)为屏幕左下角，(1, 1)为屏幕右上角。 |
| params | [RaycastParameters](js-apis-inner-scene.md#raycastparameters20) | 是 | 射线检测的配置参数（如检测范围、过滤节点等）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[RaycastResult](js-apis-inner-scene.md#raycastresult20)[]> | 返回命中的结果数组（按距离从近到远排序），若无命中则返回空数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { SceneNodeParameters, Camera, SceneResourceFactory, Scene, Node, Vec2, Vec3, Quaternion,
2. RaycastParameters } from '@kit.ArkGraphics3D';

4. function Raycast(): void {
5. // 加载场景资源，支持.gltf和.glb格式，路径和文件名可根据项目实际资源自定义
6. Scene.load($rawfile("gltf/CubeWithFloor/glTF/AnimatedCube.glb"))
7. .then(async (result: Scene) => {
8. if (!result.root) {
9. return;
10. }
11. let node: Node | null | undefined = result.root.getNodeByPath("rootNode_/Unnamed Node 1/AnimatedCube");
12. let sceneFactory: SceneResourceFactory = result.getResourceFactory();
13. let sceneCameraParameter: SceneNodeParameters = { name: "camera1" };
14. // 创建相机
15. let camera: Camera = await sceneFactory.createCamera(sceneCameraParameter);
16. camera.enabled = true;
17. // 设置相机视角
18. lookAt(camera, { x: 0, y: 0, z: -3 }, { x: 0, y: 0, z: 0 }, { x: 0, y: 1, z: 0 });

20. let viewPos: Vec2 = { x: 0.5, y: 0.5 };
21. let raycastParams: RaycastParameters = {};
22. if (node) {
23. raycastParams.rootNode = node;
24. }
25. return camera.raycast(viewPos, raycastParams);
26. });
27. }

29. function Sub(l: Vec3, r: Vec3): Vec3 {
30. return { x: l.x - r.x, y: l.y - r.y, z: l.z - r.z };
31. }
32. function Dot(l: Vec3, r: Vec3): number {
33. return l.x * r.x + l.y * r.y + r.z * l.z;
34. }
35. function Normalize(l: Vec3): Vec3 {
36. let d = Math.sqrt(Dot(l, l));
37. return { x: l.x / d, y: l.y / d, z: l.z / d };
38. }
39. function Cross(l: Vec3, r: Vec3): Vec3 {
40. return { x: (l.y * r.z - l.z * r.y), y: (l.z * r.x - l.x * r.z), z: (l.x * r.y - l.y * r.x) };
41. }
42. function Mul(l: Quaternion, d: number): Quaternion {
43. return {
44. x: l.x * d,
45. y: l.y * d,
46. z: l.z * d,
47. w: l.w * d
48. };
49. }
50. function lookAt(node: Node, eye: Vec3, center: Vec3, up: Vec3) {

52. let t: number;

54. let q: Quaternion = {
55. x: 0.0,
56. y: 0.0,
57. z: 0.0,
58. w: 0.0
59. };
60. let f = Normalize(Sub(center, eye));
61. let m0 = Normalize(Cross(f, up));
62. let m1 = Cross(m0, f);
63. let m2: Vec3 = { x: -f.x, y: -f.y, z: -f.z };
64. if (m2.z < 0) {
65. if (m0.x > m1.y) {
66. t = 1.0 + m0.x - m1.y - m2.z;
67. q = {
68. x: t,
69. y: m0.y + m1.x,
70. z: m2.x + m0.z,
71. w: m1.z - m2.y
72. };
73. } else {
74. t = 1.0 - m0.x + m1.y - m2.z;
75. q = {
76. x: m0.y + m1.x,
77. y: t,
78. z: m1.z + m2.y,
79. w: m2.x - m0.z
80. };
81. }
82. } else {
83. if (m0.x < -m1.y) {
84. t = 1.0 - m0.x - m1.y + m2.z;
85. q = {
86. x: m2.x + m0.z,
87. y: m1.z + m2.y,
88. z: t,
89. w: m0.y - m1.x
90. };
91. } else {
92. t = 1.0 + m0.x + m1.y + m2.z;
93. q = {
94. x: m1.z - m2.y,
95. y: m2.x - m0.z,
96. z: m0.y - m1.x,
97. w: t
98. }
99. }
100. }
101. node.position = eye;
102. node.rotation = Mul(q, 0.5 / Math.sqrt(t));
103. }
```
