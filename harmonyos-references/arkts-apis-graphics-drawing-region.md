---
title: Class (Region)-@ohos.graphics.drawing (绘制模块)-ArkTS API-ArkGraphics 2D（方舟2D图形服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-graphics-drawing-region
generated: '2025-10-18 14:15:35'
---

说明

- 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Class首批接口从API version 12开始支持。
- 本模块使用屏幕物理像素单位px。
- 本模块为单线程模型策略，需要调用方自行管理线程安全和上下文状态的切换。

区域对象，用于描述所绘制图形的区域信息。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { drawing }
from '@kit.ArkGraphics2D';
```

## constructor20+

支持设备PhonePC/2in1TabletWearable

constructor()

构造一个区域对象。

**系统能力：** SystemCapability.Graphics.Drawing

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';
3. class DrawingRenderNode extends RenderNode {
4. draw(context : DrawContext) {
5. const canvas = context.canvas;
6. const pen = new drawing.Pen();
7. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
8. pen.setStrokeWidth(10);
9. canvas.attachPen(pen);
10. let region = new drawing.Region();
11. region.setRect(200, 200, 400, 400);
12. canvas.drawRegion(region);
13. canvas.detachPen();
14. }
15. }
```

## constructor20+

支持设备PhonePC/2in1TabletWearable

constructor(region: Region)

拷贝一个区域对象。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| region | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 用于拷贝的区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';
3. class DrawingRenderNode extends RenderNode {
4. draw(context : DrawContext) {
5. const canvas = context.canvas;
6. const pen = new drawing.Pen();
7. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
8. pen.setStrokeWidth(10);
9. canvas.attachPen(pen);
10. let region = new drawing.Region();
11. region.setRect(200, 200, 400, 400);
12. let region2 = new drawing.Region(region);
13. canvas.drawRegion(region2);
14. canvas.detachPen();
15. }
16. }
```

## constructor20+

支持设备PhonePC/2in1TabletWearable

constructor(left: number, top: number, right: number, bottom: number)

构造矩形区域。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| left | number | 是 | 矩形区域的左侧位置（矩形左上角横坐标）。该参数必须为整数。0表示坐标原点，负数表示位于坐标原点左侧，正数表示位于坐标原点右侧。 |
| top | number | 是 | 矩形区域的顶部位置（矩形左上角纵坐标）。该参数必须为整数。0表示坐标原点，负数表示位于坐标原点上侧，正数表示位于坐标原点下侧。 |
| right | number | 是 | 矩形区域的右侧位置（矩形右下角横坐标）。该参数必须为整数。0表示坐标原点，负数表示位于坐标原点左侧，正数表示位于坐标原点右侧。 |
| bottom | number | 是 | 矩形区域的底部位置（矩形右下角纵坐标）。该参数必须为整数。0表示坐标原点，负数表示位于坐标原点上侧，正数表示位于坐标原点下侧。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';
3. class DrawingRenderNode extends RenderNode {
4. draw(context : DrawContext) {
5. const canvas = context.canvas;
6. const pen = new drawing.Pen();
7. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
8. pen.setStrokeWidth(10);
9. canvas.attachPen(pen);
10. let region = new drawing.Region(100, 100, 200, 200);
11. canvas.drawRegion(region);
12. canvas.detachPen();
13. }
14. }
```

## isEqual20+

支持设备PhonePC/2in1TabletWearable

isEqual(other: Region): boolean

用于判断其他区域是否与当前区域相等。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| other | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 区域对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回其他区域是否与当前区域相等的结果。true表示相等，false表示不相等。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';
3. class DrawingRenderNode extends RenderNode {
4. draw(context : DrawContext) {
5. const canvas = context.canvas;
6. const pen = new drawing.Pen();
7. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
8. pen.setStrokeWidth(10);
9. canvas.attachPen(pen);
10. let region = new drawing.Region();
11. let other = new drawing.Region();
12. region.setRect(100, 100, 400, 400);
13. other.setRect(150, 150, 250 ,250);
14. let flag: boolean = false;
15. flag = region.isEqual(other);
16. console.info('flag: ', flag);
17. canvas.drawRegion(region);
18. canvas.drawRegion(other);
19. canvas.detachPen();
20. }
21. }
```

## isComplex20+

支持设备PhonePC/2in1TabletWearable

isComplex(): boolean

判断当前区域是否包含多个矩形。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回当前区域是否包含多个矩形的结果。true表示当前区域包含多个矩形，false表示当前区域不包含多个矩形。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common2D, drawing } from '@kit.ArkGraphics2D';
2. import { RenderNode } from '@kit.ArkUI';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let other = new drawing.Region();
13. region.setRect(100, 100, 200, 200);
14. region.op(new drawing.Region(220, 200, 280, 280), drawing.RegionOp.UNION);
15. let flag: boolean = false;
16. flag = region.isComplex();
17. console.info('flag :', flag);
18. canvas.drawRegion(region);
19. canvas.drawRegion(other);
20. canvas.detachPen();
21. }
22. }
```

## isEmpty20+

支持设备PhonePC/2in1TabletWearable

isEmpty(): boolean

判断当前区域是否为空。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回当前区域是否为空。true表示当前区域为空，false表示当前区域不为空。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let flag: boolean = region.isEmpty();
13. console.info('flag: ', flag);
14. region.setRect(100, 100, 400, 400);
15. flag = region.isEmpty();
16. console.info('flag: ', flag);
17. canvas.drawRegion(region);
18. canvas.detachPen();
19. }
20. }
```

## getBounds20+

支持设备PhonePC/2in1TabletWearable

getBounds(): common2D.Rect

获取区域的边界。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [common2D.Rect](js-apis-graphics-common2d.md#rect) | 返回当前区域的边界矩形。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { drawing } from '@kit.ArkGraphics2D';

3. let region = new drawing.Region();
4. let rect = region.getBounds();
```

## getBoundaryPath20+

支持设备PhonePC/2in1TabletWearable

getBoundaryPath(): Path

返回一个新路径，该路径取自当前区域的边界。

**系统能力：** SystemCapability.Graphics.Drawing

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Path](arkts-apis-graphics-drawing-path.md) | 返回当前区域边界的路径。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { drawing } from '@kit.ArkGraphics2D';
2. let region = new drawing.Region();
3. let path = region.getBoundaryPath();
```

## isPointContained12+

支持设备PhonePC/2in1TabletWearable

isPointContained(x: number, y: number) : boolean

判断测试点是否在区域内。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 测试点的x轴坐标。该参数必须为整数。如果输入的数字包含小数部分，小数部分将被舍去。 |
| y | number | 是 | 测试点的y轴坐标。该参数必须为整数。如果输入的数字包含小数部分，小数部分将被舍去。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回测试点是否在区域内的结果。true表示测试点在区域内，false表示测试点不在区域内。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. region.setRect(100, 100, 400, 400);
13. let flag: boolean = false;
14. flag = region.isPointContained(200,200);
15. console.info("region isPointContained : " + flag);
16. canvas.drawPoint(200,200);
17. canvas.drawRegion(region);
18. canvas.detachPen();
19. }
20. }
```

## offset20+

支持设备PhonePC/2in1TabletWearable

offset(dx: number, dy: number): void

对区域进行平移。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| dx | number | 是 | x轴方向平移量，正数往x轴正方向平移，负数往x轴负方向平移，该参数为整数。 |
| dy | number | 是 | y轴方向平移量，正数往y轴正方向平移，负数往y轴负方向平移，该参数为整数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';
3. class DrawingRenderNode extends RenderNode {
4. draw(context : DrawContext) {
5. const canvas = context.canvas;
6. const pen = new drawing.Pen();
7. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
8. pen.setStrokeWidth(10);
9. canvas.attachPen(pen);
10. let region = new drawing.Region();
11. region.setRect(100, 100, 400, 400);
12. region.offset(10, 20);
13. canvas.drawPoint(200,200);
14. canvas.drawRegion(region);
15. canvas.detachPen();
16. }
17. }
```

## isRegionContained12+

支持设备PhonePC/2in1TabletWearable

isRegionContained(other: Region) : boolean

判断其他区域是否在当前区域内。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| other | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 区域对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回其他区域是否在当前区域内的结果。true表示其他区域在当前区域内，false表示其他区域不在当前区域内。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let other = new drawing.Region();
13. region.setRect(100, 100, 400, 400);
14. other.setRect(150, 150, 250 ,250);
15. let flag: boolean = false;
16. flag = region.isRegionContained(other);
17. console.info("region isRegionContained : " + flag);
18. canvas.drawRegion(region);
19. canvas.drawRegion(other);
20. canvas.detachPen();
21. }
22. }
```

## op12+

支持设备PhonePC/2in1TabletWearable

op(region: Region, regionOp: RegionOp) : boolean

将当前区域与指定区域进行运算，并替换为运算结果。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| region | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 区域对象。 |
| regionOp | [RegionOp](arkts-apis-graphics-drawing-e.md#regionop12) | 是 | 区域合并操作类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回区域运算结果是否成功替换当前区域。true表示区域运算结果替换当前区域成功，false表示区域运算结果替换当前区域失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. region.setRect(200, 200, 400, 400);
13. let othregion = new drawing.Region();
14. othregion.setRect(110, 110, 240, 240);
15. let flag: boolean = false;
16. flag = region.op(othregion,drawing.RegionOp.REPLACE);
17. console.info("region op : " + flag);
18. canvas.drawRegion(region);
19. canvas.detachPen();
20. }
21. }
```

## quickReject12+

支持设备PhonePC/2in1TabletWearable

quickReject(left: number, top: number, right: number, bottom: number) : boolean

快速判断矩形和区域是否不相交，实际上比较的是矩形和区域的外接矩形是否不相交，因此会有误差。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| left | number | 是 | 矩形区域的左侧位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| top | number | 是 | 矩形区域的顶部位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| right | number | 是 | 矩形区域的右侧位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| bottom | number | 是 | 矩形区域的底部位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回矩形是否与区域不相交的结果。true表示矩形与区域不相交，false表示矩形与区域相交。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. region.setRect(100, 100, 400, 400);
13. let flag: boolean = false;
14. flag = region.quickReject(50, 50, 70, 70);
15. console.info("region quickReject : " + flag);
16. canvas.drawRegion(region);
17. canvas.detachPen();
18. }
19. }
```

## quickRejectRegion20+

支持设备PhonePC/2in1TabletWearable

quickRejectRegion(region: Region): boolean

判断当前区域是否与另一个区域不相交。实际上比较的是两个区域的外接矩形是否不相交，因此会有误差。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| region | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 指定的区域对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回是否当前区域与另外的区域不相交的结果。true表示不相交，false表示相交。仅点和边相交返回true。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let region2 = new drawing.Region();
13. region2.setRect(100, 100, 400, 400);
14. let flag: boolean = false;
15. flag = region.quickRejectRegion(region2);
16. console.info("region quickRejectRegion: " + flag);
17. canvas.drawRegion(region);
18. canvas.detachPen();
19. }
20. }
```

## setPath12+

支持设备PhonePC/2in1TabletWearable

setPath(path: Path, clip: Region) : boolean

设置一个与裁剪区域内路径轮廓相匹配的区域。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | [Path](arkts-apis-graphics-drawing-path.md) | 是 | 路径对象。 |
| clip | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 区域对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回设置一个与裁剪区域内路径轮廓相匹配的区域是否成功。true表示设置成功，false表示设置失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let path = new drawing.Path();
13. region.setRect(100, 100, 400, 400);
14. path.arcTo(50, 50, 300, 300, 0, 359);
15. let flag: boolean = false;
16. flag = region.setPath(path,region);
17. console.info("region setPath : " + flag);
18. canvas.drawRegion(region);
19. canvas.detachPen();
20. }
21. }
```

## setRegion20+

支持设备PhonePC/2in1TabletWearable

setRegion(region: Region): void

设置当前区域为另一块区域。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| region | [Region](arkts-apis-graphics-drawing-region.md) | 是 | 用于赋值的区域。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. region.setRect(100, 100, 200, 200);
13. let region2 = new drawing.Region();
14. region2.setRegion(region);
15. canvas.drawRegion(region2);
16. canvas.detachPen();
17. }
18. }
```

## setEmpty20+

支持设备PhonePC/2in1TabletWearable

setEmpty(): void

设置当前区域为空。

**系统能力：** SystemCapability.Graphics.Drawing

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. let region = new drawing.Region();
7. region.setRect(100, 100, 200, 200);
8. let isEmpty = region.isEmpty();
9. console.info("isEmpty :" + isEmpty);
10. region.setEmpty();
11. isEmpty = region.isEmpty();
12. console.info("isEmpty :" + isEmpty);
13. }
14. }
```

## setRect12+

支持设备PhonePC/2in1TabletWearable

setRect(left: number, top: number, right: number, bottom: number) : boolean

设置一个矩形区域。

**系统能力：** SystemCapability.Graphics.Drawing

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| left | number | 是 | 矩形区域的左侧位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| top | number | 是 | 矩形区域的顶部位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| right | number | 是 | 矩形区域的右侧位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |
| bottom | number | 是 | 矩形区域的底部位置。该参数必须为整数。当输入的数字带小数时，小数部分会被舍去。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回设置矩形区域是否成功的结果。true表示设置矩形区域成功，false表示设置矩形区域失败。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { RenderNode } from '@kit.ArkUI';
2. import { drawing } from '@kit.ArkGraphics2D';

4. class DrawingRenderNode extends RenderNode {
5. draw(context : DrawContext) {
6. const canvas = context.canvas;
7. const pen = new drawing.Pen();
8. pen.setColor({ alpha: 255, red: 255, green: 0, blue: 0 });
9. pen.setStrokeWidth(10);
10. canvas.attachPen(pen);
11. let region = new drawing.Region();
12. let flag: boolean = false;
13. flag = region.setRect(50, 50, 300, 300);
14. console.info("region setRect : " + flag);
15. canvas.drawRegion(region);
16. canvas.detachPen();
17. }
18. }
```
