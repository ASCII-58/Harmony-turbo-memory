---
title: '@ohos.application.formBindingData (卡片数据绑定类)-已停止维护的接口-Form Kit（卡片开发服务）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-application-formbindingdata
generated: '2025-10-18 10:46:33'
---

卡片数据绑定模块提供卡片数据绑定的能力。包括FormBindingData对象的创建、相关信息的描述。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

从API version 9开始不再维护，建议使用[formBindingData](js-apis-app-form-formbindingdata.md)替代。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import formBindingData from '@ohos.application.formBindingData';
```

## FormBindingData

支持设备PhonePC/2in1TabletTVWearable

FormBindingData相关描述。

**系统能力：** SystemCapability.Ability.Form

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| data | Object | 否 | 否 | js卡片要展示的数据。可以是包含若干键值对的Object或者 json 格式的字符串。 |

## formBindingData.createFormBindingData

支持设备PhonePC/2in1TabletTVWearable

createFormBindingData(obj?: Object | string): FormBindingData

创建一个FormBindingData对象。

**系统能力：** SystemCapability.Ability.Form

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| obj | Object|string | 否 | JS卡片要展示的数据。可以是包含若干键值对的Object或者 json 格式的字符串。其中图片数据以'formImages'作为标识，内容为图片标识与图片文件描述符的键值对{'formImages': {'key1': fd1, 'key2': fd2}}。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [FormBindingData](js-apis-application-formbindingdata.md#formbindingdata) | 根据传入数据创建的FormBindingData对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { formBindingData } from '@kit.FormKit';
2. import { fileIo } from '@kit.CoreFileKit';
3. import { common } from '@kit.AbilityKit';
4. @Entry
5. @Component
6. struct Index {
7. content = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. pathDir: string = this.content.filesDir;
9. createFormBindingData() {
10. try {
11. let filePath = this.pathDir + "/form.png";
12. let file = fileIo.openSync(filePath);
13. let formImagesParam: Record<string, number> = {
14. 'image': file.fd
15. };
16. let createFormBindingDataParam: Record<string, string | Record<string, number>> = {
17. 'name': '21°',
18. 'imgSrc': 'image',
19. 'formImages': formImagesParam
20. };
21. formBindingData.createFormBindingData(createFormBindingDataParam);
22. } catch (error) {
23. console.error(`catch error, error: ${JSON.stringify(error)}`);
24. }
25. }
26. build() {
27. Button('createFormBindingData')
28. .onClick((event: ClickEvent)=>{
29. this.createFormBindingData();
30. })
31. }
32. }
```
