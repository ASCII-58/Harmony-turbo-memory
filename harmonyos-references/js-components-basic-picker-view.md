---
title: picker-view-基础组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-picker-view
generated: '2025-10-18 07:46:32'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

嵌入页面的滑动选择器。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](js-components-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| type | string | text | 否 | 设置滑动选择器的类型，该属性不支持动态修改，可选项有：  - text：文本选择器。  - time：时间选择器。  - date：日期选择器。  - datetime：日期时间选择器。  - multi-text：多列文本选择器。 |

### 文本选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| range | Array | - | 否 | 设置文本选择器的取值范围。  使用时需要使用数据绑定的方式range ={{data}}，js中声明相应变量data：["15","20","25"]。 |
| selected | string | 0 | 否 | 设置文本选择器的默认选择值，该值需要为range的索引。 |
| indicatorprefix | string | - | 否 | 文本选择器选定值增加的前缀字段。 |
| indicatorsuffix | string | - | 否 | 文本选择器选定值增加的后缀字段。 |

### 时间选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| containsecond | boolean | false | 否 | 时间选择器是否包含秒。  默认值：false，表示时间选择器不包含秒。 |
| selected | string | 当前时间 | 否 | 设置时间选择器的默认取值，格式为 HH:mm；  当包含秒时，格式为HH:mm:ss。 |
| hours | number | 241-4  -5+ | 否 | 设置时间选择器采用的时间格式，可选值：  - 12：按照12小时制显示，用上午和下午进行区分；  - 24：按照24小时制显示。  从API Version 5开始，默认值会依据系统当前所选地区和语言选择当地习惯的小时制(12小时制或24小时制)。 |

### 日期选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| start | <time> | 1970-1-1 | 否 | 设置日期选择器的起始时间，格式为 YYYY-MM-DD。 |
| end | <time> | 2100-12-31 | 否 | 设置日期选择器的结束时间，格式为 YYYY-MM-DD。 |
| selected | string | 当前日期 | 否 | 设置日期选择器的默认选择值，格式为 YYYY-MM-DD。 |
| lunar5+ | boolean | false | 否 | 设置日期选择器弹窗界面是否为农历展示。  默认值：false，表示设置日期选择器弹窗界面为公历展示。 |
| lunarswitch | boolean | false | 否 | 设置日期选择器是否显示农历开关，显示农历开关时，可以在弹窗界面展现农历的开关由于公历和农历切换。在设置显示农历时，开关状态为开，当设置不显示农历时，开关状态为关。 |

### 日期时间选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| selected | string | 当前日期时间 | 否 | 设置日期时间选择器的默认取值，格式有两种，为月日时分MM-DD-HH-mm或者年月日时分YYYY-MM-DD-HH-mm，不设置年时，默认使用当前年，该取值表示选择器弹窗时弹窗界面的默认选择值。 |
| hours | number | 241-4  -5+ | 否 | 设置日期时间选择器采用的时间格式，可选值：  - 12：按照12小时制显示，用上午和下午进行区分；  - 24：按照24小时制显示。  从API Version 5开始，默认值会依据系统当前所选地区和语言选择当地习惯的小时制(12小时制或24小时制)。 |
| lunar5+ | boolean | false | 否 | 设置日期时间选择器弹窗界面是否为农历展示。  默认值：false，表示设置日期选择器弹窗界面为公历展示。 |
| lunarswitch | boolean | false | 否 | 设置日期时间选择器是否显示农历开关，显示农历开关时，可以在弹窗界面展现农历的开关由于公历和农历切换。在设置显示农历时，开关状态为开，当设置不显示农历时，开关状态为关。 |

### 多列文本选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| columns | number | - | 是 | 设置多列文本选择器的列数。 |
| range | 二维Array | - | 否 | 设置多列文本选择器的选择值，该值为二维数组。长度表示多少列，数组的每项表示每列的数据，如 [["a","b"], ["c","d"]]。  使用时需要使用数据绑定的方式range ={{data}}，js中声明相应变量data：["15","20","25"]。 |
| selected | Array | [0,0,0,…] | 否 | 设置多列文本选择器的默认值，每一列被选中项对应的索引构成的数组，该取值表示选择器弹窗时弹窗界面的默认选择值。 |

## 样式

支持设备PhonePC/2in1TabletTVWearable

除支持[通用样式](js-components-common-styles.md)外，还支持如下样式：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| color | <color> | #ffffff | 否 | 候选项字体颜色。 |
| font-size | <length> | 16px | 否 | 候选项字体尺寸，类型length，单位px。 |
| selected-color | <color> | #ff0a69f7 | 否 | 选中项字体颜色。 |
| selected-font-size | <length> | 20px | 否 | 选中项字体尺寸，类型length，单位px。 |
| disappear-color5+ | <color> | #ffffff | 否 | 渐变消失项的字体颜色。消失项是在一列中有五个选项场景下最上和最下的两个选项。 |
| disappear-font-size5+ | <length> | 14px | 否 | 渐变消失项的字体尺寸。消失项是在一列中有五个选项场景下最上和最下的两个选项。 |
| font-family | string | sans-serif | 否 | 选项字体类型。字体列表，用逗号分隔，每个字体用字体名或者字体族名设置。列表中第一个系统中存在的或者通过[自定义字体](js-components-common-customizing-font.md)指定的字体，会被选中作为文本的字体。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

仅支持如下事件：

### 文本选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { newValue: newValue, newSelected: newSelected } | 文本选择器选定值后触发该事件。 |

### 时间选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { hour: hour, minute: minute, [second:second]} | 时间选择器选定值后触发该事件。  包含秒时，返回时分秒。 |

### 日期选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { year:year, month:month, day:day } | 日期选择器选择值后触发该事件。 |

### 日期时间选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { year:year, month:month, day:day, hour:hour, minute:minute } | 日期时间选择器选择值后触发该事件。 |

### 多列文本选择器

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| columnchange | { column:column, newValue:newValue, newSelected:newSelected } | 多列文本选择器某一列的值改变时触发该事件，column：第几列修改，newValue：选中的值，newSelected：选中值对应的索引。 |

## 方法

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 文本选择器

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <text class="title">
4. 选中值：{{value}}  选中下标： {{index}}
5. </text>
6. <picker-view class="text-picker" type="text" range="{{options}}" selected="0" indicatorprefix="prefix" indicatorsuffix="suffix" @change="handleChange"></picker-view>
7. </div>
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
6. width: 100%;
7. height: 50%;
8. }
9. .title {
10. font-size: 30px;
11. text-align: center;
12. margin-top: 50%;
13. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. /* xxx.js */
2. export default {
3. data: {
4. options: ['选项1', '选项2', '选项3'],
5. value: "选项1",
6. index: 0
7. },
8. handleChange(data) {
9. this.value = data.newValue;
10. this.index = data.newSelected;
11. },
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163921.65689850417960393182945853998886:50001231000000:2800:7201823F20ABBAF7FEB9BA3613E40B97AAF9DDFDF9FFFE4D1649C176388318E6.gif)

### 时间选择器

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <text class="title">
4. Selected：{{time}}
5. </text>
6. <picker-view class="time-picker" type="time" selected="{{defaultTime}}" @change="handleChange"></picker-view>
7. </div>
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
6. width: 100%;
7. height: 50%;
8. }
9. .title {
10. font-size: 31px;
11. text-align: center;
12. margin-top: 50%;
13. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. /* xxx.js */
2. export default {
3. data: {
4. defaultTime: "",
5. time: "",
6. },
7. onInit() {
8. this.defaultTime = this.now();
9. },
10. handleChange(data) {
11. this.time = this.concat(data.hour, data.minute);
12. },
13. now() {
14. const date = new Date();
15. const hours = date.getHours();
16. const minutes = date.getMinutes();
17. return this.concat(hours, minutes);
18. },
19. fill(value) {
20. return (value > 9 ? "" : "0") + value;
21. },
22. concat(hours, minutes) {
23. return `${this.fill(hours)}:${this.fill(minutes)}`;
24. },
25. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163921.98876298245248876662029235277130:50001231000000:2800:4217391701FD8B9F6356EAF89F99C755696CD0631C5DA2DB653AB6D6299621A1.png)

### 日期选择器

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <text class="title">
4. Selected：{{date}}
5. </text>
6. <picker-view class="time-picker" type="date" selected="{{defaultTime}}" @change="handleChange" lunarswitch="true"></picker-view>
7. </div>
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
6. width: 100%;
7. height: 50%;
8. }
9. .title {
10. font-size: 31px;
11. text-align: center;
12. margin-top: 50%;
13. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. /* xxx.js */
2. export default {
3. data: {
4. date: "",
5. },
6. handleChange(data) {
7. this.date = data.year + "年" + data.month + "月" + data.day + "日";
8. },
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163921.33260637367773146186807112720015:50001231000000:2800:8FD67C6F4652D3363E20179C2ED2AF79011024CDAE9106C5AA2ADF60CB92ED86.png)

### 日期时间选择器

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <text class="title">
4. Selected：{{datetime}}
5. </text>
6. <picker-view class="date-picker" type="datetime"  hours="24" lunarswitch="true" @change="handleChange"></picker-view>
7. </div>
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
6. width: 100%;
7. height: 50%;
8. }
9. .title {
10. font-size: 31px;
11. text-align: center;
12. margin-top: 50%;
13. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. /* xxx.js */
2. export default {
3. data: {
4. datetime: "",
5. },
6. handleChange(data) {
7. this.datetime = data.year + "年" + data.month + "月" + data.day + "日" + data.hour + "时" + data.minute + "分";
8. },
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163921.16024787230516643209555737413020:50001231000000:2800:CCFF2B4752DF19C8B975D404FC2C728EDC1D24165326F2189325B773C37F7E5E.png)

### 多列文本选择器

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <text class="title">
4. Selected：{{ value }}
5. </text>
6. <picker-view class="multitype-picker" type="multi-text" columns="3" range="{{ multitext }}" @columnchange="handleChange"></picker-view>
7. </div>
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
6. width: 100%;
7. height: 50%;
8. }
9. .title {
10. font-size: 31px;
11. text-align: center;
12. margin-top: 50%;
13. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. /* xxx.js */
2. export default {
3. data: {
4. multitext: [
5. [1, 2, 3],
6. [4, 5, 6],
7. [7, 8, 9],
8. ],
9. value: ""
10. },
11. handleChange(data) {
12. this.value = data.column + "列，" + "值为" + data.newValue + "，下标为" + data.newSelected;
13. },
14. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163922.13657259833347019659031907468430:50001231000000:2800:EB22513A233F84EEE012B07DF4D4CC3A7535D57ED7CC745991E029DBF8813C63.png)
