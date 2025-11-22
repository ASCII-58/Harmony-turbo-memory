---
title: 设置主题样式-框架说明-JS服务卡片UI组件-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-theme
generated: '2025-10-18 08:43:46'
---

卡片目前支持修改的主题样式如下：

| 名称 | 描述 |
| --- | --- |
| app_background | 设置卡片背景颜色。默认为纯白色。 |

修改主题样式需要在widget文件夹下手动创建与pages同级的resources文件夹，在widget/resources/styles/default.json文件中配置主题样式。例如，修改卡片默认的背景色为浅灰色：

收起

自动换行

深色代码主题

复制

```json
1. {
2. "style": {
3. "app_background": "#dcdcdc"
4. }
5. }
```
