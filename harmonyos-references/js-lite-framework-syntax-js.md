---
title: JS语法参考-语法-框架说明-兼容JS的类Web开发范式（ArkUI.Lite）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-framework-syntax-js
generated: '2025-10-18 08:24:08'
---

JS文件用来定义HML页面的业务逻辑，支持ECMA规范的JavaScript语言。基于JavaScript语言的动态化能力，可以使应用更加富有表现力，具备更加灵活的设计。下面讲述JS文件的编译和运行的支持情况。

## 语法

支持设备PhonePC/2in1TabletTVWearableLite Wearable

支持ES6语法。轻量级智能穿戴支持的ES6语法有限，仅支持以下ES6 语法：

1. let/const
2. arrow functions
3. class
4. default value
5. destructuring assignment
6. destructuring binding pattern
7. enhanced object initializer
8. for-of
9. rest parameter
10. template strings

- 模块声明

  使用import方法引入功能模块：

  收起

  自动换行

  深色代码主题

  复制

  ```javascript
  1. import router from '@ohos.router';
  ```
- 代码引用

  使用import方法导入js代码：

  收起

  自动换行

  深色代码主题

  复制

  ```javascript
  1. import utils from '../../common/utils.js';
  ```

## 对象

支持设备PhonePC/2in1TabletTVWearableLite Wearable

- 页面对象

  | 属性 | 类型 | 描述 |
  | --- | --- | --- |
  | data | Object/Function | 页面的数据模型，类型是对象或者函数，如果类型是函数，返回值必须是对象。属性名不能以$或_开头，不要使用保留字for, if, show, tid。 |
  | $refs | Object | 持有注册过ref 属性的DOM元素或子组件实例的对象。示例见[获取DOM元素](js-lite-framework-syntax-js.md#获取dom元素)。 |

## 获取DOM元素

支持设备PhonePC/2in1TabletTVWearableLite Wearable

1. 通过$refs获取DOM元素

   收起

   自动换行

   深色代码主题

   复制

   ```xml
   1. <!-- index.hml -->
   2. <div class="container">
   3. <image-animator class="image-player" ref="animator" images="{{images}}" duration="1s" onclick="handleClick"></image-animator>
   4. </div>
   ```

   收起

   自动换行

   深色代码主题

   复制

   ```javascript
   1. // index.js
   2. export default {
   3. data: {
   4. images: [
   5. { src: '/common/frame1.png' },
   6. { src: '/common/frame2.png' },
   7. { src: '/common/frame3.png' },
   8. ],
   9. },
   10. handleClick() {
   11. const animator = this.$refs.animator; // 获取ref属性为animator的DOM元素
   12. const state = animator.getState();
   13. if (state === 'paused') {
   14. animator.resume();
   15. } else if (state === 'stopped') {
   16. animator.start();
   17. } else {
   18. animator.pause();
   19. }
   20. },
   21. };
   ```
