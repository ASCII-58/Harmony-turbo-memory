---
title: '@ohos.convertxml (xml转换JavaScript)-ArkTS API-ArkTS（方舟编程语言）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-convertxml
generated: '2025-10-18 03:16:24'
---

本模块提供转换xml文本为JavaScript对象的功能。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { convertxml }
from '@kit.ArkTS';
```

## ConvertXML

支持设备PhonePC/2in1TabletTVWearable

### fastConvertToJSObject14+

支持设备PhonePC/2in1TabletTVWearable

fastConvertToJSObject(xml: string, options?: ConvertOptions) : Object

转换xml文本为Object类型对象。

说明

该接口无法满足解析大数据量的XML文件，当单元素文本内容超过10M时，会打印异常信息并返回一个仅包含XML标签头的基础Object对象。

在Windows环境中，通常以回车符（CR）和换行符（LF）一对字符来表示换行。fastConvertToJSObject接口转换后的对象以换行符（LF）表示换行。

**元服务API**：从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Utils.Lang

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| xml | string | 是 | xml文本，若包含“&”字符，请使用实体引用“&amp;”替换。 |
| options | [ConvertOptions](js-apis-convertxml.md#convertoptions) | 否 | 转换选项，默认值是ConvertOptions对象，由其中各个属性的默认值组成。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 转换后的JavaScript对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[语言基础类库错误码](errorcode-utils.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 10200002 | Invalid xml string. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. try {
2. let xml =
3. '<?xml version="1.0" encoding="utf-8"?>' +
4. '<note importance="high" logged="true">' +
5. '   <title>Hello\r\nWorld</title>' +
6. '   <todo><![CDATA[Work\r\n]]></todo>' +
7. '</note>';
8. let conv = new convertxml.ConvertXML();
9. let options: convertxml.ConvertOptions = {
10. trim: false, declarationKey: "_declaration",
11. instructionKey: "_instruction", attributesKey: "_attributes",
12. textKey: "_text", cdataKey: "_cdata", doctypeKey: "_doctype",
13. commentKey: "_comment", parentKey: "_parent", typeKey: "_type",
14. nameKey: "_name", elementsKey: "_elements"
15. }
16. let result = JSON.stringify(conv.fastConvertToJSObject(xml, options));
17. console.info(result);
18. }
catch (e) {

19. console.error((e as Object).toString());
20. }
21. // 输出(宽泛型)
22. // {"_declaration":{"_attributes":{"version":"1.0","encoding":"utf-8"}
}
,"_elements":[{"_type":"element","_name":"note","_attributes":{"importance":"high","logged":"true"}
,"_elements":[{"_type":"element","_name":"title","_elements":[{"_type":"text","_text":"Hello\nWorld"}
]}
,{"_type":"element","_name":"todo","_elements":[{"_type":"cdata","_cdata":"Work\n"}
]}
]}
]}
```

### convertToJSObject(deprecated)

支持设备PhonePC/2in1TabletTVWearable

convertToJSObject(xml: string, options?: ConvertOptions) : Object

转换xml文本为Object类型对象。

说明

从API version 9开始支持，从API version 14开始废弃，建议使用[fastConvertToJSObject14+](js-apis-convertxml.md#fastconverttojsobject14)替代。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Utils.Lang

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| xml | string | 是 | 传入的xml文本，若包含“&”字符，请使用实体引用“&amp;”替换。 |
| options | [ConvertOptions](js-apis-convertxml.md#convertoptions) | 否 | 转换选项，默认值是ConvertOptions对象，由其中各个属性的默认值组成。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 处理后返回的JavaScript对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[语言基础类库错误码](errorcode-utils.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 10200002 | Invalid xml string. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. try {
2. let xml =
3. '<?xml version="1.0" encoding="utf-8"?>' +
4. '<note importance="high" logged="true">' +
5. '    <title>Happy</title>' +
6. '    <todo>Work</todo>' +
7. '    <todo>Play</todo>' +
8. '</note>';
9. let conv = new convertxml.ConvertXML();
10. let options: convertxml.ConvertOptions = {
11. trim: false, declarationKey: "_declaration",
12. instructionKey: "_instruction", attributesKey: "_attributes",
13. textKey: "_text", cdataKey: "_cdata", doctypeKey: "_doctype",
14. commentKey: "_comment", parentKey: "_parent", typeKey: "_type",
15. nameKey: "_name", elementsKey: "_elements"
16. }
17. let result = JSON.stringify(conv.convertToJSObject(xml, options));
18. console.info(result);
19. }
catch (e) {

20. console.error((e as Object).toString());
21. }
22. // 输出(宽泛型)
23. // {"_declaration":{"_attributes":{"version":"1.0","encoding":"utf-8"}
}
,"_elements":[{"_type":"element","_name":"note","_attributes":{"importance":"high","logged":"true"}
,"_elements":[{"_type":"element","_name":"title","_elements":[{"_type":"text","_text":"Happy"}
]}
,{"_type":"element","_name":"todo","_elements":[{"_type":"text","_text":"Work"}
]}
,{"_type":"element","_name":"todo","_elements":[{"_type":"text","_text":"Play"}
]}
]}
]}
```

### convert(deprecated)

支持设备PhonePC/2in1TabletTVWearable

convert(xml: string, options?: ConvertOptions) : Object

转换xml文本为JavaScript对象。

说明

从API version 8开始支持，从API version 9开始废弃，建议使用[fastConvertToJSObject14+](js-apis-convertxml.md#fastconverttojsobject14)替代。

**系统能力：** SystemCapability.Utils.Lang

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| xml | string | 是 | 传入的xml文本。 |
| options | [ConvertOptions](js-apis-convertxml.md#convertoptions) | 否 | 转换选项，默认值是ConvertOptions对象，由其中各个属性的默认值组成。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 处理后返回的JavaScript对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let xml =
2. '<?xml version="1.0" encoding="utf-8"?>' +
3. '<note importance="high" logged="true">' +
4. '    <title>Happy</title>' +
5. '    <todo>Work</todo>' +
6. '    <todo>Play</todo>' +
7. '</note>';
8. let conv = new convertxml.ConvertXML();
9. let options: convertxml.ConvertOptions = {trim : false, declarationKey:"_declaration",
10. instructionKey : "_instruction", attributesKey : "_attributes",
11. textKey : "_text", cdataKey:"_cdata", doctypeKey : "_doctype",
12. commentKey : "_comment", parentKey : "_parent", typeKey : "_type",
13. nameKey : "_name", elementsKey : "_elements"}
14. let result = JSON.stringify(conv.convert(xml, options));
15. console.info(result);
16. // 输出(宽泛型)
17. // {"_declaration":{"_attributes":{"version":"1.0","encoding":"utf-8"}
}
,"_elements":[{"_type":"element","_name":"note","_attributes":{"importance":"high","logged":"true"}
,"_elements":[{"_type":"element","_name":"title","_elements":[{"_type":"text","_text":"Happy"}
]}
,{"_type":"element","_name":"todo","_elements":[{"_type":"text","_text":"Work"}
]}
,{"_type":"element","_name":"todo","_elements":[{"_type":"text","_text":"Play"}
]}
]}
]}
```

## ConvertOptions

支持设备PhonePC/2in1TabletTVWearable

转换选项。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Utils.Lang

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| trim | boolean | 否 | 否 | 是否修剪位于文本前后的空白字符，true表示xml文本前后的空白字符将会被修剪，false则表示空白字符会被保留。 |
| ignoreDeclaration | boolean | 否 | 是 | 是否忽略xml写入声明指示，true表示忽略xml写入声明指示，false则相反，默认false。 |
| ignoreInstruction | boolean | 否 | 是 | 是否忽略xml的写入处理指令，true表示忽略xml的写入处理指令，false则相反，默认false。 |
| ignoreAttributes | boolean | 否 | 是 | 是否忽略元素的属性信息，true表示忽略元素的属性信息，false则相反，默认false。 |
| ignoreComment | boolean | 否 | 是 | 是否忽略元素的注释信息，true表示忽略元素的注释信息，false则相反，默认false。 |
| ignoreCDATA | boolean | 否 | 是 | 是否忽略元素的CDATA信息，true表示忽略元素的CDATA信息，false则相反，默认false。 |
| ignoreDoctype | boolean | 否 | 是 | 是否忽略元素的Doctype信息，true表示忽略元素的Doctype信息，false则相反，默认false。 |
| ignoreText | boolean | 否 | 是 | 是否忽略元素的文本信息，true表示忽略元素的文本信息，false则相反，默认false。 |
| declarationKey | string | 否 | 否 | 用于输出对象中declaration的属性键的名称。 |
| instructionKey | string | 否 | 否 | 用于输出对象中instruction的属性键的名称。 |
| attributesKey | string | 否 | 否 | 用于输出对象中attributes的属性键的名称。 |
| textKey | string | 否 | 否 | 用于输出对象中text的属性键的名称。 |
| cdataKey | string | 否 | 否 | 用于输出对象中cdata的属性键的名称 |
| doctypeKey | string | 否 | 否 | 用于输出对象中doctype的属性键的名称。 |
| commentKey | string | 否 | 否 | 用于输出对象中comment的属性键的名称。 |
| parentKey | string | 否 | 否 | 用于输出对象中parent的属性键的名称。 |
| typeKey | string | 否 | 否 | 用于输出对象中type的属性键的名称。 |
| nameKey | string | 否 | 否 | 用于输出对象中name的属性键的名称。 |
| elementsKey | string | 否 | 否 | 用于输出对象中elements的属性键的名称。 |
