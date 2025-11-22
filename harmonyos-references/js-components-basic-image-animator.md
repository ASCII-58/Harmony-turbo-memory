---
title: image-animator-基础组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-image-animator
generated: '2025-10-18 07:42:42'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

图片帧动画播放器。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](js-components-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| images | Array<ImageFrame> | - | 是 | 设置图片帧信息集合。每一帧的帧信息包含图片路径、图片大小和图片位置信息。目前支持以下图片格式：png、jpg。ImageFrame的详细说明请见表 ImageFrame说明。  使用时需要使用数据绑定的方式：  - hml文件中引用图片资源：images = {{images}}，  - js文件中声明相应变量：  images: [{src: "/common/heart-rate01.png",duration:"100"}]。从API version 6开始，支持配置每一帧图片的时长，单位毫秒。 |
| predecode6+ | number | 0 | 否 | 是否启用预解码，默认值为0，即不启用预解码，如该值设为2，则播放当前页时会提前加载后面两张图片至缓存以提升性能。 |
| iteration | number | string | infinite | 否 | 设置帧动画播放次数。number表示固定次数，infinite枚举表示无限次数播放。 |
| reverse | boolean | false | 否 | 设置播放顺序。false表示从第1张图片播放到最后1张图片； true表示从最后1张图片播放到第1张图片。 |
| fixedsize | boolean | true | 否 | 设置图片大小是否固定为组件大小。 true表示图片大小与组件大小一致，此时设置图片的width 、height 、top 和left属性是无效的。false表示每一张图片的 width 、height 、top和left属性都要单独设置。 |
| duration | string | - | 是 | 设置单次播放时长。单位支持[s(秒)|ms(毫秒)]，默认单位为ms。 duration为0时，不播放图片。 值改变只会在下一次循环开始时生效，当images中设置了单独的duration后，该属性设置无效。 |
| fillmode5+ | string | forwards | 否 | 指定帧动画执行结束后的状态。可选项有：  - none：恢复初始状态。  - forwards：保持帧动画结束时的状态（在最后一个关键帧中定义）。 |

**表1** ImageFrame说明

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| src | <uri> | - | 是 | 图片路径，图片格式支持svg、png、jpg和heif。 |
| width | <length> | 0 | 否 | 图片宽度。 |
| height | <length> | 0 | 否 | 图片高度。 |
| top | <length> | 0 | 否 | 图片相对于组件左上角的纵向坐标。 |
| left | <length> | 0 | 否 | 图片相对于组件左上角的横向坐标。 |
| duration6+ | number | - | 否 | 每一帧图片的播放时长，单位毫秒。 |

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[通用样式](js-components-common-styles.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](js-components-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| start | - | 帧动画启动时触发。 |
| pause | - | 帧动画暂停时触发。 |
| stop | - | 帧动画结束时触发。 |
| resume | - | 帧动画恢复时触发。 |

## 方法

支持设备PhonePC/2in1TabletTVWearable

支持[通用方法](js-components-common-methods.md)外，还支持如下方法：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| start | - | 开始播放图片帧动画。再次调用，重新从第1帧开始播放。 |
| pause | - | 暂停播放图片帧动画。 |
| stop | - | 停止播放图片帧动画。 |
| resume | - | 继续播放图片帧。 |
| getState | - | 获取播放状态。  - playing：播放中。  - paused：已暂停。  - stopped：已停止。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <image-animator class="animator" ref="animator" images="{{frames}}" duration="1s" />
4. <div class="btn-box">
5. <input class="btn" type="button" value="start" @click="handleStart" />
6. <input class="btn" type="button" value="stop" @click="handleStop" />
7. <input class="btn" type="button" value="pause" @click="handlePause" />
8. <input class="btn" type="button" value="resume" @click="handleResume" />
9. </div>
10. </div>
```

收起

自动换行

深色代码主题

复制

```css
1. /* xxx.css */
2. .container {
3. flex-direction: column;
4. justify-content: center;
5. align-items: center;
6. left: 0px;
7. top: 0px;
8. width: 454px;
9. height: 454px;
10. }
11. .animator {
12. width: 70px;
13. height: 70px;
14. }
15. .btn-box {
16. width: 264px;
17. height: 120px;
18. flex-wrap: wrap;
19. justify-content: space-around;
20. align-items: center;
21. }
22. .btn {
23. border-radius: 8px;
24. width: 120px;
25. margin-top: 8px;
26. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. data: {
4. frames: [
5. {
6. src: "/common/assets/heart78.png",
7. },
8. {
9. src: "/common/assets/heart79.png",
10. },
11. {
12. src: "/common/assets/heart80.png",
13. },
14. {
15. src: "/common/assets/heart81.png",
16. },
17. {
18. src: "/common/assets/heart82.png",
19. },
20. {
21. src: "/common/assets/heart83.png",
22. },
23. {
24. src: "/common/assets/heart84.png",
25. },
26. {
27. src: "/common/assets/heart85.png",
28. },
29. {
30. src: "/common/assets/heart86.png",
31. },
32. {
33. src: "/common/assets/heart87.png",
34. },
35. {
36. src: "/common/assets/heart88.png",
37. },
38. {
39. src: "/common/assets/heart89.png",
40. },
41. {
42. src: "/common/assets/heart90.png",
43. },
44. {
45. src: "/common/assets/heart91.png",
46. },
47. {
48. src: "/common/assets/heart92.png",
49. },
50. {
51. src: "/common/assets/heart93.png",
52. },
53. {
54. src: "/common/assets/heart94.png",
55. },
56. {
57. src: "/common/assets/heart95.png",
58. },
59. {
60. src: "/common/assets/heart96.png",
61. },
62. ],
63. },
64. handleStart() {
65. this.$refs.animator.start();
66. },
67. handlePause() {
68. this.$refs.animator.pause();
69. },
70. handleResume() {
71. this.$refs.animator.resume();
72. },
73. handleStop() {
74. this.$refs.animator.stop();
75. },
76. };
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163902.67555682687505321410082350045915:50001231000000:2800:E1A2BF68554B6700F7647E67D90707FFE7F207FABBE88EE50E54DA285F98F55E.gif)
