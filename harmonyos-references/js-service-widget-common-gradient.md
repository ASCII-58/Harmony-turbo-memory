---
title: 渐变样式-组件通用信息-JS服务卡片UI组件-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-common-gradient
generated: '2025-10-18 08:46:29'
---

组件普遍支持的在style或css中设置的 可以平稳过渡两个或多个指定的颜色。

说明

从API Version 8 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

开发框架支持线性渐变 (linear-gradient)和重复线性渐变 (repeating-linear-gradient)两种渐变效果。

## 线性渐变/重复线性渐变

支持设备PhonePC/2in1TabletTVWearable

使用渐变样式，需要定义过渡方向和过渡颜色。

### 过渡方向

支持设备PhonePC/2in1TabletTVWearable

通过direction或者angle指定过渡方向。

- direction：进行方向渐变。
- angle：进行角度渐变。

收起

自动换行

深色代码主题

复制

```css
1. background: linear-gradient(direction/angle, color, color, ...);
2. background: repeating-linear-gradient(direction/angle, color, color, ...);
```

### 过渡颜色

支持设备PhonePC/2in1TabletTVWearable

支持以下四种方式：#ff0000、#ffff0000、rgb(255, 0, 0)、rgba(255, 0, 0, 1)，需要指定至少两种颜色。

**参数：**

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| direction | to <side-or-corner> <side-or-corner> = [left | right] || [top | bottom] | to bottom (由上到下渐变) | 否 | 指定过渡方向，如：to left (从右向左渐变) ，或者to bottom right (从左上角到右下角)。 |
| angle | <deg> | 180deg | 否 | 指定过渡方向，以元素几何中心为坐标原点，水平方向为X轴，angle指定了渐变线与Y轴的夹角(顺时针方向)。 |
| color | <color> [<length>|<percentage>] | - | 是 | 定义使用渐变样式区域内颜色的渐变效果。 |

**示例：**

1. 默认渐变方向为从上向下渐变。

   收起

   自动换行

   深色代码主题

   复制

   ```css
   1. #gradient {
   2. height: 300px;
   3. width: 600px;
   4. /* 从顶部开始向底部由红色向绿色渐变 */
   5. background: linear-gradient(red, #00ff00);
   6. }
   ```

   ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163857.73260679537821197015384219840818:50001231000000:2800:66A269F28364585A6F785612DBDC8F13E0F4861492D22E6055D1A1CCADE3B3D0.png)
2. 45度夹角渐变。

   收起

   自动换行

   深色代码主题

   复制

   ```css
   1. /* 45度夹角，从红色渐变到绿色 */
   2. background: linear-gradient(45deg, rgb(255, 0, 0),rgb(0, 255, 0));
   ```

   ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163857.25414381526598565414566824208154:50001231000000:2800:D295D1900871B08C2205B9F34B4E806AB256AA8751DD2E2AC7A16D6712C1D230.png)
3. 设置方向从左向右渐变。

   收起

   自动换行

   深色代码主题

   复制

   ```css
   1. /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   2. background: linear-gradient(to right, rgb(255, 0, 0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163857.67867876066455405610000056616910:50001231000000:2800:08E2A095A2247D5917516BD9F4FD791D78E56B029BF79F09BCEDA83FA13A72DB.png)
4. 重复渐变。

   收起

   自动换行

   深色代码主题

   复制

   ```css
   1. /* 从左向右重复渐变，重复渐变区域30px（60-30）透明度0.5 */
   2. background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30vp,rgba(0, 0, 255, .5) 60vp);
   ```

   ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163857.38090432821457614876065614866113:50001231000000:2800:28939E8F9BEE2AEDCF7BFD2EA434260C887E61E574E503C2122E94D6F83ED1CE.png)
