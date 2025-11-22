---
title: pdfService（PDF服务）-ArkTS API-PDF Kit（PDF服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pdf-arkts-pdfservice
generated: '2025-10-18 18:54:58'
---

本模块为应用提供统一的管理PDF页面的页眉页脚、水印和背景、文档的多种批注风格和书签便捷的PDF能力。

**注：**涉及到尺寸和坐标的属性都是以点（Points）为单位，一英寸等于72点。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService }
from '@kit.PDFKit';
```

## 注意事项

支持设备PhonePC/2in1Tablet

对PDF文件进行编辑操作后，需要调用[saveDocument](pdf-arkts-pdfservice.md#section660833016157)接口将PDF文件保存，确保编辑操作生效。

## PdfDocument

支持设备PhonePC/2in1Tablet

PDF文件类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### constructor

支持设备PhonePC/2in1Tablet

constructor()

构造函数。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let pdfDocument = new pdfService.PdfDocument();
```

### loadDocument

支持设备PhonePC/2in1Tablet

loadDocument(path: string, password?: string, onProgress?: (progress: number) => number): ParseResult

加载指定文件路径。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文档路径。 |
| password | string | 否 | 文档加密密码。默认值：空字符串 |
| onProgress | (progress: number) => number | 否 | 进度条回调函数，传此参数返回文档加载进度，不传不返回文档加载进度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ParseResult](pdf-arkts-pdfservice.md#section913412299528) | ParseResult枚举类型。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
```

### releaseDocument

支持设备PhonePC/2in1Tablet

releaseDocument(): void

释放PDF文档。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let pdfDocument = new pdfService.PdfDocument();
4. // 将测试文件上传至应用沙箱路径
5. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. pdfDocument.releaseDocument();
10. }
```

### saveDocument

支持设备PhonePC/2in1Tablet

saveDocument(path: string, onProgress?: (progress: number) => number): boolean

保存文档。

说明

由于文档不可同时读写，如果需要覆盖回原文档，请创建临时文档作为过渡。具体请参见下方示例代码。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文档的沙箱路径。 |
| onProgress | (progress: number) => number | 否 | 进度条回调函数，传此参数返回文档保存进度，不传不返回文档保存进度 。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否保存文档成功，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs } from '@kit.CoreFileKit';
2. import { pdfService } from '@kit.PDFKit';
3. import { Font } from '@kit.ArkUI';

5. // 将测试文件上传至应用沙箱路径
6. let context = this.getUIContext().getHostContext() as Context;
7. let dir = context.filesDir;
8. let tempDir = context.tempDir;
9. // 确保该路径下的源文档有读写的权限
10. let filePath = dir + `/input.pdf`;
11. let tempFilePath = tempDir + `/temp${Math.random()}.pdf`;
12. fs.copyFileSync(filePath, tempFilePath);
13. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
14. // 加载临时文件
15. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
16. // 对文档加一些水印
17. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
18. let wminfo: pdfService.TextWatermarkInfo = new pdfService.TextWatermarkInfo();
19. wminfo.watermarkType = pdfService.WatermarkType.WATERMARK_TEXT;
20. wminfo.content = "This is Watermark";
21. wminfo.textSize = 30;
22. wminfo.textColor = 200;
23. wminfo.fontInfo = new pdfService.FontInfo();
24. let font: Font = new Font()
25. wminfo.fontInfo.fontPath = font.getFontByName("HarmonyOS Sans").path;
26. wminfo.opacity = 0.5;
27. wminfo.isOnTop = true;
28. wminfo.rotation = 45;
29. wminfo.scale = 1.5;
30. wminfo.verticalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_TOP;
31. wminfo.horizontalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_LEFT;
32. wminfo.horizontalSpace = 1.0;
33. wminfo.verticalSpace = 1.0;
34. pdfDocument.addWatermark(wminfo, 0, 1, true, true);
35. // 保存文件将覆盖源文档
36. let result = pdfDocument.saveDocument(filePath);
37. }
```

### createDocument

支持设备PhonePC/2in1Tablet

createDocument(width: number, height: number): boolean

创建空白文档。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | 文档宽度，必须大于0，单位为Points（一英寸等于72Points）。 |
| height | number | 是 | 文档高度，必须大于0，单位为Points（一英寸等于72Points）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功创建文档，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let pdfDocument = new pdfService.PdfDocument();
4. pdfDocument.createDocument(600, 900);
```

### isEncrypted

支持设备PhonePC/2in1Tablet

isEncrypted(path: string): boolean

文档是否加密。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 文档是否加密，true表示加密，false表示没有加密。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let isEncrypted = pdfDocument.isEncrypted(tempFilePath);
9. }
```

### removeSecurity

支持设备PhonePC/2in1Tablet

removeSecurity(): boolean

删除文档加密锁。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功删除文档加密锁，true表示成功，false表示失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let result = pdfDocument.removeSecurity();
9. }
```

### getPageCount

支持设备PhonePC/2in1Tablet

getPageCount(): number

获取文档页数。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 文档总页数，取值范围大于0。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let pageCount = pdfDocument.getPageCount();
9. }
```

### getPage

支持设备PhonePC/2in1Tablet

getPage(index: number): PdfPage

获取指定页的对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 获取第几页对象，大于等于0，小于总页数，0为起始页。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfPage](pdf-arkts-pdfservice.md#section1643717123816) | 指定页的对象 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let pdfPage = pdfDocument.getPage(0);
10. }
```

### insertBlankPage

支持设备PhonePC/2in1Tablet

insertBlankPage(index: number, width: number, height: number): PdfPage

在指定位置插入PDF页。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| index | number | 是 | 在第几页插入PDF页，必须大于等于0，小于总页数，0为起始页。 |
| width | number | 是 | 插入PDF页宽度，必须大于0，单位为Points（一英寸等于72Points）。 |
| height | number | 是 | 插入PDF页高度，必须大于0，单位为Points（一英寸等于72Points）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfPage](pdf-arkts-pdfservice.md#section1643717123816) | 插入的PDF页 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if (pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let pdfPage = pdfDocument.insertBlankPage(1, 600, 900);
10. }
```

### insertPageFromDocument

支持设备PhonePC/2in1Tablet

insertPageFromDocument(document: PdfDocument, fromIndex: number, pageCount: number, index: number): PdfPage

将其他Document的Page添加到当前Document，Page中的批注不支持插入到当前Document。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| document | [PdfDocument](pdf-arkts-pdfservice.md#section1319183318231) | 是 | PdfDocument对象。 |
| fromIndex | number | 是 | 从其他文档第几页开始添加，大于等于0，0为起始页。 |
| pageCount | number | 是 | 添加页数量，大于0，小于等于总页数。 |
| index | number | 是 | 从当前文档第几页开始添加，大于等于0，小于总页数，0为起始页。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfPage](pdf-arkts-pdfservice.md#section1643717123816) | 插入的PDF最后一页。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath1 = '/data/storage/el2/base/temp/test1.pdf';
5. let document: pdfService.PdfDocument = new pdfService.PdfDocument();
6. let loadResult1 = document.loadDocument(tempFilePath1, '');
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult1) {
8. // 将测试文件上传至应用沙箱路径
9. let tempFilePath2 = '/data/storage/el2/base/temp/test2.pdf';
10. let pdfDocument2 = new pdfService.PdfDocument();
11. // 加载临时文件
12. let loadResult2 = pdfDocument2.loadDocument(tempFilePath2, '');
13. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult2) {
14. let page = pdfDocument2.insertPageFromDocument(document, 1, 2, 3);
15. }
16. }
```

### deletePage

支持设备PhonePC/2in1Tablet

deletePage(index: number, count: number): void

删除指定位置PDF页。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| index | number | 是 | 从当前文档第几页开始，索引大于等于0，小于总页数，0为起始页。 |
| count | number | 是 | 删除几个PDF页面，大于0，小于等于总页数。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. pdfDocument.deletePage(1, 2);
10. }
```

### movePage

支持设备PhonePC/2in1Tablet

movePage(index: number, dest: number): boolean

将指定页面移到索引位置。

说明

movePage(2, 3)，不会有变化，2是第3页，3是第4页，第3页只能移动到第4页后面，就是第5页，应该是movePage(2, 4)，顺序：0，1，3，2，4。

movePage(3, 2)，会有变化，顺序：0，1，3，2，4。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163244.16364984564127884998529330256672:50001231000000:2800:7A92811FD11A70BAEE02BE9010127A6911AF69A577AA955B32F610A008924607.jpg)

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| index | number | 是 | 指定页面索引，大于等于0，小于总页数，0为起始页。 |
| dest | number | 是 | 目标页面索引，大于等于0，小于等于总页数，0为起始页。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功将指定页面移到索引位置，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. pdfDocument.movePage(2, 4);
10. }
```

### getFontWeight

支持设备PhonePC/2in1Tablet

getFontWeight(): number

获取字体粗细。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 字体粗细，必须大于0，单位为Points（一英寸等于72Points）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let weight = pdfDocument.getFontWeight();
10. }
```

### setFontWeight

支持设备PhonePC/2in1Tablet

setFontWeight(weight: number): void

设置字体粗细。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| weight | number | 是 | 字体粗细，必须大于0，单位为Points（一英寸等于72Points）。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let weight = pdfDocument.setFontWeight(10);
10. }
```

### getMetadata

支持设备PhonePC/2in1Tablet

getMetadata(): Metadata

获取PDF元数据，包括作者、创建者、创建日期等。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Metadata](pdf-arkts-pdfservice.md#section183223109272) | PDF元数据 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. pdfDocument.getMetadata();
10. }
```

### convertToImage

支持设备PhonePC/2in1Tablet

convertToImage(path: string, format: ImageFormat, onProgress?: (progress: number) => number): boolean

转换PDF文档为图片。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| format | [ImageFormat](pdf-arkts-pdfservice.md#section1713111745313) | 是 | 图片枚举类型。 |
| onProgress | (progress: number) => number | 否 | 转换成图片进度，传此参数返回转换进度，不传不返回转换进度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功转换图片，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';
2. import { fileIo } from '@kit.CoreFileKit';

4. // 将测试文件上传至应用沙箱路径
5. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
6. let pdfDocument = new pdfService.PdfDocument();
7. // 加载临时文件
8. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
9. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
10. let context = this.getUIContext().getHostContext() as Context;
11. let dir = context.filesDir + '/output/';
12. fileIo.mkdir(dir);
13. let result = pdfDocument.convertToImage(dir, pdfService.ImageFormat.PNG);
14. }
```

### getRootBookmark

支持设备PhonePC/2in1Tablet

getRootBookmark(): Bookmark

获取PDF文档第一个根书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 第一个根书签。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let rootBookmark = pdfDocument.getRootBookmark();
10. }
```

### getRootBookmarks

支持设备PhonePC/2in1Tablet

getRootBookmarks(): Array<Bookmark>

PDF文档获取根书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[Bookmark](pdf-arkts-pdfservice.md#section1435010204319)> | 根书签。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let rootBookmark = pdfDocument.getRootBookmarks();
10. }
```

### createBookmark

支持设备PhonePC/2in1Tablet

createBookmark(): Bookmark

创建PDF文档书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 成功创建的书签，并返回Bookmark信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let rootBookmark: pdfService.Bookmark = pdfDocument.createBookmark();
10. }
```

### removeBookmark

支持设备PhonePC/2in1Tablet

removeBookmark(bookmark: Bookmark): boolean

移除PDF文档书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bookmark | [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 是 | Bookmark类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功移除书签，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let bookmarks: Array<pdfService.Bookmark> = pdfDocument.getRootBookmarks();
10. if (bookmarks.length && bookmarks[0].isRootBookmark()) {
11. let rootBookmark: boolean = pdfDocument.removeBookmark(bookmarks[0]);
12. }
13. }
```

### insertBookmark

支持设备PhonePC/2in1Tablet

insertBookmark(bookmark: Bookmark, parent: Bookmark, position: number): boolean

插入PDF文档书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bookmark | [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 是 | 书签的信息。 |
| parent | [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 是 | 父类书签信息，可以传null。 |
| position | number | 是 | 子书签位置，从1开始，找到子书签的位置，则插在该子书签的后面，如果没找到子书签的位置，则插在第一个。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功插入书签，true表示成功，false表示失败。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. // 将测试文件上传至应用沙箱路径
4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. // 加载临时文件
7. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
8. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
9. let parentBookmark: pdfService.Bookmark = pdfDocument.createBookmark();
10. let bookmark: pdfService.Bookmark = pdfDocument.createBookmark();
11. pdfDocument.insertBookmark(bookmark, null, 1);
12. pdfDocument.insertBookmark(bookmark, parentBookmark, 1);
13. let bool1: boolean = parentBookmark.isRootBookmark();
14. let bool2: boolean = bookmark.isRootBookmark();
15. }
```

### addHeaderFooter

支持设备PhonePC/2in1Tablet

addHeaderFooter(info: HeaderFooterInfo, startIndex: number, endIndex: number, oddPages: boolean, evenPages: boolean): void

插入PDF文档页眉页脚。该方法属于耗时业务，需要遍历每一页去添加页眉页脚，添加页面较多时建议放到线程里去处理。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| info | [HeaderFooterInfo](pdf-arkts-pdfservice.md#section3237995481) | 是 | 页眉页脚的信息。 |
| startIndex | number | 是 | 起始页，必须大于等于0，0为起始页。 |
| endIndex | number | 是 | 结束页，小于总页数。 |
| oddPages | boolean | 是 | 奇数页是否添加，true表示是，false表示否。 |
| evenPages | boolean | 是 | 偶数页是否添加，true表示是，false表示否。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { pdfService } from '@kit.PDFKit';
2. import { Font } from '@kit.ArkUI';

4. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
5. let document: pdfService.PdfDocument = new pdfService.PdfDocument();
6. let loadResult = document.loadDocument(filePath);
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let hfInfo: pdfService.HeaderFooterInfo = new pdfService.HeaderFooterInfo();
9. hfInfo.fontInfo = new pdfService.FontInfo();
10. let font: Font = new Font()
11. hfInfo.fontInfo.fontPath = font.getFontByName("HarmonyOS Sans")?.path; // 确保字体存在
12. hfInfo.fontInfo.fontName = '';
13. hfInfo.textSize = 10;
14. hfInfo.charset = pdfService.CharsetType.PDF_FONT_DEFAULT_CHARSET;
15. hfInfo.underline = false;
16. hfInfo.textColor = 0x00000000;
17. hfInfo.leftMargin = 1.0;
18. hfInfo.topMargin = 40.0;
19. hfInfo.rightMargin = 1.0;
20. hfInfo.bottomMargin = 40.0;
21. hfInfo.headerLeftText = "left H <<dd.mm.yyyy>><<1/n>>";
22. hfInfo.headerCenterText = "center H <<m/d/yyyy>><<1>>";
23. hfInfo.headerRightText = "right H <<m/d>><<1/n>>";
24. hfInfo.footerLeftText = "left F <<m/d>><<1>>";
25. hfInfo.footerCenterText = "center F <<m/d>><<1>>";
26. hfInfo.footerRightText = "right F <<dd.mm.yyyy>><<1>>";
27. document.addHeaderFooter(hfInfo, 1, 5, true, true);
28. }
```

### getHeaderFooter

支持设备PhonePC/2in1Tablet

getHeaderFooter(): HeaderFooterInfo

获取PDF文档页眉页脚。没有页眉页脚的PDF文档获取的HeaderFooterInfo的属性是默认值。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [HeaderFooterInfo](pdf-arkts-pdfservice.md#section3237995481) | 获取到的页眉页脚信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let headerFooterInfo = pdfDocument.getHeaderFooter();
8. }
```

### hasHeaderFooter

支持设备PhonePC/2in1Tablet

hasHeaderFooter(): boolean

PDF文档是否有页眉页脚。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | PDF文档是否有页眉页脚，true表示有，false表示没有。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let hasHeaderFooter: boolean = pdfDocument.hasHeaderFooter();
8. }
```

### removeHeaderFooter

支持设备PhonePC/2in1Tablet

removeHeaderFooter(): boolean

删除PDF文档页眉页脚。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 删除PDF文档页眉页脚，true表示成功，false表示失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. if (pdfDocument.hasHeaderFooter()) {
8. let delHeaderFooter: boolean = pdfDocument.removeHeaderFooter();
9. }
10. }
```

### addWatermark

支持设备PhonePC/2in1Tablet

addWatermark(info: WatermarkInfo, startIndex: number, endIndex: number, oddPages: boolean, evenPages: boolean): void

插入PDF文档水印。该方法属于耗时业务，需要遍历每一页去添加水印，添加页面较多时建议放到线程里去处理。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| info | [WatermarkInfo](pdf-arkts-pdfservice.md#section4749820144811) | 是 | 水印的信息。 |
| startIndex | number | 是 | 起始页，必须大于等于0，0为起始页。 |
| endIndex | number | 是 | 结束页，小于总页数。 |
| oddPages | boolean | 是 | 奇数页是否添加，true表示是，false表示否。 |
| evenPages | boolean | 是 | 偶数页是否添加，true表示是，false表示否。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

- 添加文本水印

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';
2. import { Font } from '@kit.ArkUI';

4. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
5. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(filePath);
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let wminfo: pdfService.TextWatermarkInfo = new pdfService.TextWatermarkInfo();
9. wminfo.watermarkType = pdfService.WatermarkType.WATERMARK_TEXT;
10. wminfo.content = "This is watermark";
11. wminfo.textSize = 30;
12. wminfo.textColor = 200;
13. wminfo.fontInfo = new pdfService.FontInfo();
14. let font: Font = new Font()
15. wminfo.fontInfo.fontPath = font.getFontByName("HarmonyOS Sans").path;
16. wminfo.opacity = 0.5;
17. wminfo.isOnTop = true;
18. wminfo.rotation = 45;
19. wminfo.scale = 1.5;
20. wminfo.verticalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_TOP;
21. wminfo.horizontalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_LEFT;
22. wminfo.horizontalSpace = 1.0;
23. wminfo.verticalSpace = 1.0;
24. pdfDocument.addWatermark(wminfo, 1, 18, true, true);
25. }
```

- 添加图片水印

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let wminfo: pdfService.ImageWatermarkInfo = new pdfService.ImageWatermarkInfo();
8. wminfo.watermarkType = pdfService.WatermarkType.WATERMARK_IMAGE;
9. wminfo.imagePath = "/data/storage/el2/base/haps/View/files/img.jpg";
10. wminfo.opacity = 0.5;
11. wminfo.isOnTop = true;
12. wminfo.rotation = 45;
13. wminfo.scale = 1.5;
14. wminfo.verticalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_TOP;
15. wminfo.horizontalAlignment = pdfService.WatermarkAlignment.WATERMARK_ALIGNMENT_LEFT;
16. wminfo.horizontalSpace = 1.0;
17. wminfo.verticalSpace = 1.0;
18. pdfDocument.addWatermark(wminfo, 1, 18, true, true);
19. }
```

### getWatermark

支持设备PhonePC/2in1Tablet

getWatermark(): WatermarkInfo

获取PDF文档水印。没有水印的PDF文档获取的WatermarkInfo的属性是默认值。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [WatermarkInfo](pdf-arkts-pdfservice.md#section4749820144811) | 获取PDF文档水印信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let watermarkInfo: pdfService.WatermarkInfo = pdfDocument.getWatermark();
8. }
```

### hasWatermark

支持设备PhonePC/2in1Tablet

hasWatermark(): boolean

PDF文档是否有水印。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | PDF文档是否有水印，true表示有，false表示没有。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let hasWatermark: boolean = pdfDocument.hasWatermark();
8. }
```

### removeWatermark

支持设备PhonePC/2in1Tablet

removeWatermark(): boolean

删除PDF文档水印。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否删除PDF文档水印成功，true表示成功，false表示失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/input.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let hasWatermark: boolean = pdfDocument.hasWatermark();
8. if (hasWatermark) {
9. let hasRemoveWatermark = pdfDocument.removeWatermark();
10. }
11. }
```

### addBackground

支持设备PhonePC/2in1Tablet

addBackground(info: BackgroundInfo, startIndex: number, endIndex: number, oddPages: boolean, evenPages: boolean): void

插入PDF文档背景。该方法属于耗时业务，需要遍历每一页去添加背景，添加页面较多时建议放到线程里去处理。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| info | [BackgroundInfo](pdf-arkts-pdfservice.md#section165811065495) | 是 | 背景的信息。 |
| startIndex | number | 是 | 起始页，必须大于等于0，0为起始页。 |
| endIndex | number | 是 | 结束页，小于总页数。 |
| oddPages | boolean | 是 | 奇数页是否添加，true表示是，false表示否。 |
| evenPages | boolean | 是 | 偶数页是否添加，true表示是，false表示否。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/output.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let bginfo: pdfService.BackgroundInfo = new pdfService.BackgroundInfo();
8. bginfo.imagePath = "/data/storage/el2/base/haps/View/files/img.jpg";
9. bginfo.backgroundColor = 50;
10. bginfo.isOnTop = true;
11. bginfo.rotation = 90;
12. bginfo.scale = 0.5;
13. bginfo.opacity = 0.3;
14. bginfo.verticalAlignment = pdfService.BackgroundAlignment.BACKGROUND_ALIGNMENT_TOP;
15. bginfo.horizontalAlignment = pdfService.BackgroundAlignment.BACKGROUND_ALIGNMENT_LEFT;
16. bginfo.horizontalSpace = 1.0;
17. bginfo.verticalSpace = 1.0;
18. pdfDocument.addBackground(bginfo, 2, 18, true, true);
19. }
```

### getBackground

支持设备PhonePC/2in1Tablet

getBackground(): BackgroundInfo

获取PDF文档背景信息 。没有背景的PDF文档获取的BackgroundInfo的属性是默认值。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [BackgroundInfo](pdf-arkts-pdfservice.md#section165811065495) | 获取PDF文档背景信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/output.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. if (pdfDocument.hasBackground()) {
8. let backgroundInfo: pdfService.BackgroundInfo = pdfDocument.getBackground();
9. }
10. }
```

### hasBackground

支持设备PhonePC/2in1Tablet

hasBackground(): boolean

PDF文档是否有背景。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | PDF文档是否有背景，true表示有，false表示没有。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/output.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let hasBackground: boolean = pdfDocument.hasBackground();
8. }
```

### removeBackground

支持设备PhonePC/2in1Tablet

removeBackground(): boolean

删除PDF文档背景。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否成功删除背景，true表示成功，false表示失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/output.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. if (pdfDocument.hasBackground()) {
8. let delBackground: boolean = pdfDocument.removeBackground();
9. }
10. }
```

### setPdfPassword

支持设备PhonePC/2in1Tablet

setPdfPassword(password: string): boolean

给PDF文件添加密码。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.5(17)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| password | string | 是 | 密码（只支持0-127以内的ASCII字符）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否添加密码成功。   - true：添加成功 - false：添加失败 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let filePath = String.raw`/data/storage/el2/base/haps/View/files/output.pdf`;
4. let pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(filePath);
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let setPassword: boolean = pdfDocument.setPdfPassword('123456');
8. }
```

## Metadata

支持设备PhonePC/2in1Tablet

PDF元数据类型。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| title | string | 否 | 否 | 获取标题。 |
| author | string | 否 | 否 | 获取作者。 |
| subject | string | 否 | 否 | 获取主题。 |
| keywords | string | 否 | 否 | 获取关键字。 |
| creator | string | 否 | 否 | 获取创建者，如果文件是从另一种格式转换到PDF 格式的，创建的原始文件的程序的名字。 |
| producer | string | 否 | 否 | 获取转化者，如果文件是从另一种格式转换到PDF 格式的，转化到PDF 格式的应用程序。 |
| creationDate | Date | 否 | 否 | 获取创建日期。 |
| modifiedDate | Date | 否 | 否 | 获取修改日期。 |

## PdfAnnotation

支持设备PhonePC/2in1Tablet

PDF页面的批注类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AnnotationType](pdf-arkts-pdfservice.md#section5365193011530) | 否 | 否 | 批注类型。 |
| uniqueId | string | 否 | 否 | 批注ID。 |

### getPdfPage

支持设备PhonePC/2in1Tablet

getPdfPage(): PdfPage

获取PDF页面。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfPage](pdf-arkts-pdfservice.md#section1643717123816) | PDF页面数据。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. let annot: pdfService.PdfAnnotation = annotations[0]; // 获取当前页的批注
10. let pdfPage: pdfService.PdfPage = annot.getPdfPage();
11. }
```

### getAnnotationIndex

支持设备PhonePC/2in1Tablet

getAnnotationIndex(): number

获取PDF页面批注的索引。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | PDF页面批注的索引。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. let annot: pdfService.PdfAnnotation = annotations[0]; // 获取当前页的批注
10. let annoIndex: number = annot.getAnnotationIndex(); // 返回当前页的批注索引
11. }
```

### getAnnotationInfo

支持设备PhonePC/2in1Tablet

getAnnotationInfo(): PdfAnnotationInfo

获取PDF页面的当前批注的信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017) | PDF页面批注。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. let annot: pdfService.PdfAnnotation = annotations[0]; // 获取当前页的一个批注
10. let pdfPage: pdfService.PdfPage = annot.getPdfPage();
11. let annoIndex: number = annot.getAnnotationIndex(); // 返回当前页的批注索引
12. let annotat: pdfService.TextAnnotationInfo = annot.getAnnotationInfo() as pdfService.TextAnnotationInfo;
13. let annot1: pdfService.PdfAnnotation = annotations[1];
14. let annot2: pdfService.PdfAnnotation = annotations[2];
15. // 如果页面的第二个批注有页内跳转链接
16. let gotoAction = annot1.getAnnotationInfo().action as pdfService.PdfActionGoTo;
17. // 如果页面的第三个批注有超链接
18. let hyperlinkAction = annot2.getAnnotationInfo().action as pdfService.PdfActionHyperlink;
19. }
```

### moveTo

支持设备PhonePC/2in1Tablet

moveTo(x: number, y: number): void

增量移动PDF页面批注x，y的距离。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 增量移动PDF页面x的距离，单位为Points（一英寸等于72Points）。 |
| y | number | 是 | 增量移动PDF页面y的距离，单位为Points（一英寸等于72Points）。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. let annot: pdfService.PdfAnnotation = annotations[0]; // 获取当前页的批注
10. let pdfPage: pdfService.PdfPage = annot.getPdfPage();
11. let annoIndex: number = annot.getAnnotationIndex(); // 返回当前批注页的索引
12. let annotat: pdfService.TextAnnotationInfo = annot.getAnnotationInfo() as pdfService.TextAnnotationInfo;
13. annot.moveTo(50, 50); // 当前页批注移动到 x为50， y为50的位置
14. let isMarkupAnno: boolean = annot.isMarkup();
15. }
```

### isMarkup

支持设备PhonePC/2in1Tablet

isMarkup(): boolean

当前批注是否为标记类型批注。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 当前批注是否为标记类型批注，true表示是，false表示否。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. let annot: pdfService.PdfAnnotation = annotations[0]; // 获取 当前页的批注
10. let pdfPage: pdfService.PdfPage = annot.getPdfPage();
11. let annoIndex: number = annot.getAnnotationIndex(); // 返回当前批注页的索引
12. let annotat: pdfService.TextAnnotationInfo = annot.getAnnotationInfo() as pdfService.TextAnnotationInfo;
13. annot.moveTo(50, 50); // 当前页批注移动到 x为50， y为50的位置
14. let isMarkupAnno: boolean =  annot.isMarkup();
15. }
```

## PdfAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的点位置类，自己属于父类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AnnotationType](pdf-arkts-pdfservice.md#section5365193011530) | 否 | 否 | 批注类型。 |
| uniqueId | string | 否 | 否 | 批注ID。 |
| content | string | 否 | 是 | 批注内容。 |
| modifiedTime | Date | 否 | 是 | 批注修改时间。 |
| border | [PdfBorder](pdf-arkts-pdfservice.md#section5949183733615) | 否 | 是 | 线框类型。 |
| flag | [AnnotationFlag](pdf-arkts-pdfservice.md#section266974511502) | 否 | 是 | 批注显示类型。 |
| title | string | 否 | 是 | 批注标题。 |
| opacity | number | 否 | 是 | 透明度，取值 0~1。0表示透明，1表示不透明。 |
| subject | string | 否 | 是 | 注释的主题。 |
| creationDate | Date | 否 | 是 | 注释创建日期，例如：2024-01-01。 |
| action | [PdfAction](pdf-arkts-pdfservice.md#section1136285384812) | 否 | 是 | 页面链接跳转，PDF文档内跳转到相应页面和超链接跳转（如：网页地址），目前只支持获取链接，暂不支持添加或编辑链接。  **起始版本：**5.1.0(18) |

## TextAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的文本批注类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| iconName | string | 否 | 否 | 文本类型标注的图标名称。 |
| state | [TextAnnotationState](pdf-arkts-pdfservice.md#section3149139155118) | 否 | 否 | 文本批注状态类型枚举。 |
| x | number | 否 | 否 | x坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| y | number | 否 | 否 | y坐标，必须大于等于0，单位为Points（一英寸等于72Points）。  说明：底层做了处理，传值和取值会有偏差。 |
| color | number | 否 | 是 | 批注文本颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## LinkAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的链接类型注释的信息，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottom | number | 否 | 否 | 底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| right | number | 否 | 否 | 右间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| top | number | 否 | 否 | 顶部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| highlightMode | [HighlightMode](pdf-arkts-pdfservice.md#section1343075435110) | 否 | 是 | 高亮模式类型。  说明：目前只支持表单注释类型，返回值-1。 |
| color | number | 否 | 是 | 颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## FreeTextAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的自由文本类型注释的信息，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | x坐标，必须大于等于0，单位为Points（一英寸等于72Points）。  说明：底层做了处理，传值和取值会有偏差。 |
| y | number | 否 | 否 | y坐标，必须大于等于0，单位为Points（一英寸等于72Points）。  说明：底层做了处理，传值和取值会有偏差。 |
| width | number | 否 | 是 | 宽，必须大于0，单位为Points（一英寸等于72Points）。  说明：底层做了处理，传值和取值会有偏差。 |
| fillColor | number | 否 | 是 | 填充颜色，取值范围 0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| textStyle | [TextStyle](pdf-arkts-pdfservice.md#section8549131255014) | 否 | 是 | 文本类型。  说明：传值取值会有差异，有些传入的是布尔值，如果是true，则取值是1，如果是false，取值是0。传入的字体参数，因字体文件名称有多个，返回字体名称会有偏差。 |
| textAlignment | [AlignmentType](pdf-arkts-pdfservice.md#section96379535210) | 否 | 是 | 对齐类型。 |

## SquareAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的方块类型标注信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottom | number | 否 | 否 | 底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| right | number | 否 | 否 | 右间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| top | number | 否 | 否 | 顶部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| fillColor | number | 否 | 是 | 填充颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## OvalAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的椭圆型标注的信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottom | number | 否 | 否 | 底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| right | number | 否 | 否 | 右间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| top | number | 否 | 否 | 顶部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| fillColor | number | 否 | 是 | 填充颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## PolygonAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的多边形批注信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| vertexes | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | 按顺序描述多边形的PdfPoint类型的数组。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| fillColor | number | 否 | 是 | 填充颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## LineAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的线型标注信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| startX | number | 否 | 否 | 起点的x坐标（到左边缘的距离），单位为Points（一英寸等于72Points）。  说明：传参和取值会有偏差，底层对数据做了处理。 |
| startY | number | 否 | 否 | 起点的y坐标（到下边缘的距离），单位为Points（一英寸等于72Points）。  说明：传参和取值会有偏差，底层对数据做了处理。 |
| endX | number | 否 | 否 | 终点的x坐标（到左边缘的距离），单位为Points（一英寸等于72Points）。  说明：传参和取值会有偏差，底层对数据做了处理。 |
| endY | number | 否 | 否 | 终点的y坐标（到下边缘的距离），单位为Points（一英寸等于72Points）。  说明：传参和取值会有偏差，底层对数据做了处理。 |
| startPointStyle | [LineEndStyle](pdf-arkts-pdfservice.md#section16189171745220) | 否 | 否 | 线条开始端点的线条样式。 |
| endPointStyle | [LineEndStyle](pdf-arkts-pdfservice.md#section16189171745220) | 否 | 否 | 线条结束端点的线条样式。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000 ~ 0xFFFFFF。（例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## PolylineAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的折线类型标注的信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| vertexes | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | 按顺序描述折线的PdfPoint类型的数组。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000~0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## HighlightAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的高亮类型标注信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| quadPoints | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | 高亮区域的PdfPoint数组。  每个链接标注有4\*n个点，每组4个点分别是：  第1个点：矩形左上角的点。  第2个点：矩形的右上点。  第3个点：矩形左下角的点。  第4个点：矩形的右下角点。  说明：传参和取值会有差异，底层对数据做了处理。 |
| color | number | 否 | 是 | 突出显示的RGB颜色，取值范围0x000000~0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## UnderlineAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的下划线类型标注的信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| quadPoints | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | 下划线区域的PdfPoint数组。  每个链接标注有4\*n个点，每组4个点分别是：  第1个点：矩形左上角的点。  第2个点：矩形的右上点。  第3个点：矩形左下角的点。  第4个点：矩形的右下角点。  说明：传参和取值会有差异，底层对数据做了处理。 |

## StrikethroughAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的删除线类型批注的信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| quadPoints | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | 删除线区域的PdfPoint数组。  每个链接标注有4\*n个点，每组4个点分别是：  第1个点：矩形左上角的点。  第2个点：矩形的右上点。  第3个点：矩形左下角的点。  第4个点：矩形的右下角点。  说明：传参和取值会有差异，底层对数据做了处理。 |

## InkAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的墨水类型注释信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| inkPoints | Array<[PdfPoint](pdf-arkts-pdfservice.md#section174855274363)> | 否 | 否 | PdfPoint数组按顺序描述墨迹批注  每个链接标注有4\*n个点，每组4个点分别是：  第1个点：矩形左上角的点。  第2个点：矩形的右上点。  第3个点：矩形左下角的点。  第4个点：矩形的右下角点。 |
| lineColor | number | 否 | 是 | 线框颜色，取值范围0x000000~0xFFFFFF，默认值：0x000000。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## StampAnnotationInfo

支持设备PhonePC/2in1Tablet

PDF页面的图章类型注释的信息类，继承[PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| imagePath | string | 否 | 否 | 标记为的图像的文件路径。 |
| left | number | 否 | 否 | 左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottom | number | 否 | 否 | 底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| right | number | 否 | 否 | 右间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| top | number | 否 | 否 | 顶部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |

## PdfPoint

支持设备PhonePC/2in1Tablet

PDF页面的点位置类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | x坐标，单位为Points（一英寸等于72Points）。 |
| y | number | 否 | 否 | y坐标，单位为Points（一英寸等于72Points）。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建点位置类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## PdfBorder

支持设备PhonePC/2in1Tablet

PDF页面的边框类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| borderStyle | [BorderStyle](pdf-arkts-pdfservice.md#section12517112715502) | 否 | 否 | 线框类型。 |
| borderWidth | number | 否 | 否 | 线框宽度，必须大于0，单位为Points（一英寸等于72Points）。 |
| borderColor | number | 否 | 否 | 线框颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建边框类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## PdfRect

支持设备PhonePC/2in1Tablet

PDF页面的矩形类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 左边距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| top | number | 否 | 否 | 上边距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| right | number | 否 | 否 | 右边距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottom | number | 否 | 否 | 下边距，必须大于等于0，单位为Points（一英寸等于72Points）。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建矩形类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## PdfMatrix

支持设备PhonePC/2in1Tablet

PDF页面中矩形区域的PDF矩阵。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | x坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| y | number | 否 | 否 | y坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| width | number | 否 | 否 | 宽，必须大于0，单位为Points（一英寸等于72Points）。 |
| height | number | 否 | 否 | 高，必须大于0，单位为Points（一英寸等于72Points）。 |
| rotate | number | 否 | 否 | 旋转角度，1个单位为90度，不能使用Infinity和-Infinity。  取值1，2，3，4，代表90，180，270，360度。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建矩形区域的PDF矩阵类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## PdfPage

支持设备PhonePC/2in1Tablet

PDF页面类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### getDocument

支持设备PhonePC/2in1Tablet

getDocument(): PdfDocument

获取PDFDocument对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfDocument](pdf-arkts-pdfservice.md#section1319183318231) | PdfDocument对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let document:pdfService.PdfDocument = page.getDocument();
9. }
```

### getAnnotations

支持设备PhonePC/2in1Tablet

getAnnotations(): Array<PdfAnnotation>

获取文档批注。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[PdfAnnotation](pdf-arkts-pdfservice.md#section7542143132912)> | 文档批注数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let page: pdfService.PdfPage = pdfDocument.getPage(0);
8. let annotations: Array<pdfService.PdfAnnotation> = page.getAnnotations();
9. }
```

### addAnnotation

支持设备PhonePC/2in1Tablet

addAnnotation(annotationInfo: PdfAnnotationInfo): PdfAnnotation

在当前页添加批注。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| annotationInfo | [PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017) | 是 | 文档批注类。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfAnnotation](pdf-arkts-pdfservice.md#section7542143132912) | 文档批注。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let aInfo = new pdfService.TextAnnotationInfo();
9. aInfo.iconName = "test iconName";
10. aInfo.x = 200;
11. aInfo.y = 200;
12. aInfo.state = pdfService.TextAnnotationState.MARKED;
13. aInfo.flag = pdfService.AnnotationFlag.PRINTED;
14. let doc = pdfPage.addAnnotation(aInfo);
15. }
```

### setAnnotation

支持设备PhonePC/2in1Tablet

setAnnotation(annotation: PdfAnnotation, annotationInfo: PdfAnnotationInfo): void

在当前页设置批注。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| annotation | [PdfAnnotation](pdf-arkts-pdfservice.md#section7542143132912) | 是 | 文档批注。 |
| annotationInfo | [PdfAnnotationInfo](pdf-arkts-pdfservice.md#section1463555133017) | 是 | 文档批注类。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let aInfo = new pdfService.TextAnnotationInfo();
9. // Text param
10. aInfo.iconName = "test iconName";
11. aInfo.state = pdfService.TextAnnotationState.UNMARKED;
12. aInfo.x = 200;
13. aInfo.y = 200;
14. aInfo.state = pdfService.TextAnnotationState.MARKED;
15. aInfo.flag = pdfService.AnnotationFlag.PRINTED;
16. let annotation = pdfPage.addAnnotation(aInfo);
17. let bInfo = new pdfService.TextAnnotationInfo();
18. bInfo.iconName = "yet another test iconName";
19. bInfo.state = pdfService.TextAnnotationState.MARKED;
20. bInfo.x = 200;
21. bInfo.y = 200;
22. bInfo.subject = "this is a subject";
23. bInfo.content = "this is a content";
24. pdfPage.setAnnotation(annotation, bInfo);
25. }
```

### removeAnnotation

支持设备PhonePC/2in1Tablet

removeAnnotation(annotation: PdfAnnotation): void

删除当前页批注。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| annotation | [PdfAnnotation](pdf-arkts-pdfservice.md#section7542143132912) | 是 | 文档批注。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let aInfo = new pdfService.TextAnnotationInfo();
9. // Text param
10. aInfo.iconName = "test iconName";
11. aInfo.x = 200;
12. aInfo.y = 200;
13. aInfo.state = pdfService.TextAnnotationState.MARKED;
14. aInfo.flag = pdfService.AnnotationFlag.PRINTED;
15. let annotation = pdfPage.addAnnotation(aInfo);pdfPage.removeAnnotation(annotation);
16. }
```

### getIndex

支持设备PhonePC/2in1Tablet

getIndex(): number

获取当前页的索引。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 索引，取值范围大于等于0，小于总页数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let index = pdfPage.getIndex();
9. }
```

### getWidth

支持设备PhonePC/2in1Tablet

getWidth(): number

获取当前页的宽。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 宽度值，单位为Points（一英寸等于72Points）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let width = pdfPage.getWidth();
9. }
```

### getHeight

支持设备PhonePC/2in1Tablet

getHeight(): number

获取当前页的高。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 高度值，单位为Points（一英寸等于72Points）。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let height = pdfPage.getHeight();
9. }
```

### setBox

支持设备PhonePC/2in1Tablet

setBox(boxtype: BoxType, rect: PdfRect): void

设置页边界。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| boxtype | [BoxType](pdf-arkts-pdfservice.md#section8653184295318) | 是 | 页边界。 |
| rect | [PdfRect](pdf-arkts-pdfservice.md#section19829174815360) | 是 | 矩形。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let pdfRect = new pdfService.PdfRect();
9. pdfRect.left = 100;
10. pdfRect.top = 100;
11. pdfRect.right = 100;
12. pdfRect.bottom = 100;
13. pdfPage.setBox(pdfService.BoxType.BOX_MEDIA , pdfRect);
14. }
```

### getBox

支持设备PhonePC/2in1Tablet

getBox(boxtype: BoxType): PdfRect

获取页边界。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| boxtype | [BoxType](pdf-arkts-pdfservice.md#section8653184295318) | 是 | 页边界。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PdfRect](pdf-arkts-pdfservice.md#section19829174815360) | 返回页边界矩形。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let box: pdfService.PdfRect = pdfPage.getBox(pdfService.BoxType.BOX_MEDIA);
9. }
```

### setRotation

支持设备PhonePC/2in1Tablet

setRotation(rotation: RotationAngle): void

设置页面的旋转角度。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rotation | [RotationAngle](pdf-arkts-pdfservice.md#section554915414532) | 是 | 旋转角度枚举值。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. pdfPage.setRotation(pdfService.RotationAngle.ANGLE_90);
9. }
```

### getRotation

支持设备PhonePC/2in1Tablet

getRotation(): RotationAngle

获取页面的旋转角度。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [RotationAngle](pdf-arkts-pdfservice.md#section554915414532) | 旋转角度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let rotation = pdfPage.getRotation();
9. }
```

### getPagePixelMap

支持设备PhonePC/2in1Tablet

getPagePixelMap(): image.PixelMap

获取当前页的图片。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 当前页的image.PixelMap类型。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let img = pdfPage.getPagePixelMap();
9. }
```

### getCustomPagePixelMap

支持设备PhonePC/2in1Tablet

getCustomPagePixelMap(matrix: PdfMatrix, isGray: boolean, drawAnnotations: boolean): image.PixelMap

获取指定PdfPage区间的图片内容。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| matrix | [PdfMatrix](pdf-arkts-pdfservice.md#section113572873718) | 是 | 坐标变换矩阵。 |
| isGray | boolean | 是 | 是否只获取黑白色，true：黑白色，false：彩色。 |
| drawAnnotations | boolean | 是 | 是否在图像中绘制注释，true：是，false：否。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 当前页PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';
2. import { image } from '@kit.ImageKit';

4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
9. let pdfMatrix: pdfService.PdfMatrix = new pdfService.PdfMatrix();
10. let pixelMap: image.PixelMap = pdfPage.getCustomPagePixelMap(pdfMatrix, true, true);
11. }
```

### getAreaPixelMap

支持设备PhonePC/2in1Tablet

getAreaPixelMap(matrix: PdfMatrix, bitmapwidth: number, bitmapHeight: number, isGray: boolean, drawAnnotations: boolean): image.PixelMap

获取指定PdfPage区间的图片内容，并指定图片的宽和高。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| matrix | [PdfMatrix](pdf-arkts-pdfservice.md#section113572873718) | 是 | 坐标变换矩阵。 |
| bitmapwidth | number | 是 | 图片宽度，取值范围：大于0。 |
| bitmapHeight | number | 是 | 图片高度，取值范围：大于0。 |
| isGray | boolean | 是 | 是否只获取黑白色，true：黑白色，false：彩色。 |
| drawAnnotations | boolean | 是 | 是否在图像中绘制注释，true：是，false：否。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 当前页PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';
2. import { image } from '@kit.ImageKit';

4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
9. let pdfMatrix: pdfService.PdfMatrix = new pdfService.PdfMatrix();
10. let pixelMap: image.PixelMap = pdfPage.getAreaPixelMap(pdfMatrix, 200, 300, true, true);
11. }
```

### addTextObject

支持设备PhonePC/2in1Tablet

addTextObject(text: string, x: number, y: number, style: TextStyle): void

添加文本内容，只可按行添加。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

说明

系统版本请使用5.0.0.126(SP8)及其以上的版本。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 是 | 文本内容。 |
| x | number | 是 | x坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| y | number | 是 | y坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| style | [TextStyle](pdf-arkts-pdfservice.md#section8549131255014) | 是 | 文本Style。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let textStyle = new pdfService.TextStyle();
9. let fontInfo = new pdfService.FontInfo();
10. fontInfo.fontPath = "/system/fonts/HarmonyOS_Sans_SC_Black.ttf"
11. textStyle.fontInfo = fontInfo;
12. textStyle.textSize = 11;
13. textStyle.textColor = 234;
14. textStyle.isBold = true;
15. textStyle.isItalic = false;
16. textStyle.isUnderline = true;
17. pdfPage.addTextObject('a', 20, 20, textStyle);
18. }
```

### addImageObject

支持设备PhonePC/2in1Tablet

addImageObject(path: string, x: number, y: number, width: number, height: number): void

在PDF文档的页面中添加图片。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| x | number | 是 | x坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| y | number | 是 | y坐标，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| width | number | 是 | 宽，必须大于0，单位为Points（一英寸等于72Points）。 |
| height | number | 是 | 高，必须大于0，单位为Points（一英寸等于72Points）。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let context = this.getUIContext().getHostContext() as Context;
9. let dir = context.filesDir;
10. let imgPath = dir + "/img.jpg";
11. pdfPage.addImageObject(imgPath, 0, 0, 200, 200);
12. pdfDocument.saveDocument("/data/storage/el2/base/haps/entry/files/testAddImageToDocument.pdf");
13. }
```

### getGraphicsObjects

支持设备PhonePC/2in1Tablet

getGraphicsObjects(): Array<GraphicsObject>

获取所有图形对象。按位置顺序返回，如从左向右、从上向下。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[GraphicsObject](pdf-arkts-pdfservice.md#section1251812324215)> | 所有图形对象数组。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let allImgObj = pdfPage.getGraphicsObjects();
9. }
```

### deleteGraphicsObject

支持设备PhonePC/2in1Tablet

deleteGraphicsObject(object: GraphicsObject): void

删除指定的[GraphicsObject](pdf-arkts-pdfservice.md#section1251812324215)类型对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| object | [GraphicsObject](pdf-arkts-pdfservice.md#section1251812324215) | 是 | 图形对象。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. let graphs: Array<pdfService.GraphicsObject> = pdfPage.getGraphicsObjects();
9. if (graphs.length > 0) {
10. pdfPage.deleteGraphicsObject(graphs[0]);
11. }
12. }
13. pdfDocument.releaseDocument();
```

### release

支持设备PhonePC/2in1Tablet

release(): void

释放已加载的PDF页面。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
8. pdfPage.release();
9. }
```

### getAreaPixelMapWithOptions

支持设备PhonePC/2in1Tablet

getAreaPixelMapWithOptions(matrix: PdfMatrix, bitmapwidth: number, bitmapHeight: number, options?: PixelOptions): image.PixelMap

获取当前PDF页面pixelMap类型的图片。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| matrix | [PdfMatrix](pdf-arkts-pdfservice.md#section113572873718) | 是 | 坐标变换矩阵。 |
| bitmapwidth | number | 是 | 图片宽度，单位为Points（一英寸等于72Points），取值范围：大于0。 |
| bitmapHeight | number | 是 | 图片高度，单位为Points（一英寸等于72Points），取值范围：大于0。 |
| options | [PixelOptions](pdf-arkts-pdfservice.md#section820410147548) | 否 | PDF页面转图片参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 当前页PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';
2. import { image } from '@kit.ImageKit';

4. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
5. let pdfDocument = new pdfService.PdfDocument();
6. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
7. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
8. let pdfPage: pdfService.PdfPage = pdfDocument.getPage(0);
9. let pdfMatrix: pdfService.PdfMatrix = new pdfService.PdfMatrix();
10. pdfMatrix.x = 0;
11. pdfMatrix.y = 0;
12. pdfMatrix.width = pdfPage.getWidth();
13. pdfMatrix.height = pdfPage.getHeight();
14. pdfMatrix.rotate = 0;
15. let options: pdfService.PixelOptions = new pdfService.PixelOptions();
16. options.isGray = false;
17. options.drawAnnotations = true;
18. options.isTransparent = false;
19. let pixelMap: image.PixelMap = pdfPage.getAreaPixelMapWithOptions(pdfMatrix, 200, 300, options);
20. }
```

## GraphicsObject

支持设备PhonePC/2in1Tablet

图形对象的类型。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [GraphicsObjectType](pdf-arkts-pdfservice.md#section1083715225311) | 否 | 否 | 获取当前图形对象的类型,type是枚举值。 |
| x | number | 否 | 否 | 获取当前图形左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| y | number | 否 | 否 | 获取当前图形到底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| clipRect | [PdfRect](pdf-arkts-pdfservice.md#section19829174815360) | 否 | 否 | 获取Clip Rect信息。 |
| strokeColor | number | 否 | 否 | 获取笔画颜色(RGB)，取值0x000000 ~ 0xFFFFFF。 |
| strokeOpacity | number | 否 | 否 | 获取笔画透明度，取值 0 ~ 1。 |
| fillColor | number | 否 | 否 | 获取填充颜色(RGB)，取值0x000000 ~ 0xFFFFFF。 |
| fillOpacity | number | 否 | 否 | 获取填充透明度，取值0 ~ 1。 |
| rotate | number | 否 | 否 | 获取当前图形旋转角度。 |

## TextObject

支持设备PhonePC/2in1Tablet

文本对象的类型，继承[GraphicsObject](pdf-arkts-pdfservice.md#section1251812324215)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| text | string | 否 | 否 | 获取文本。 |
| fontInfo | [FontInfo](pdf-arkts-pdfservice.md#section6845112510495) | 否 | 否 | 字体信息 |
| textSize | number | 否 | 否 | 字体大小，必须大于0，单位为Points（一英寸等于72Points）。 |
| charspace | number | 否 | 否 | 获取字符间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| wordspace | number | 否 | 否 | 获取单词间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| charRects | Array<[PdfRect](pdf-arkts-pdfservice.md#section19829174815360)> | 否 | 否 | 获取字符的区域。 |
| charUnicodes | Array<number> | 否 | 否 | 获取字符的Unicode。 |

## ImageObject

支持设备PhonePC/2in1Tablet

图片对象的类型，继承[GraphicsObject](pdf-arkts-pdfservice.md#section1251812324215)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | 否 | 使用一种特殊的语法来表示直接在内容流内的小图像数据。 |
| width | number | 否 | 否 | 图像宽度，必须大于0，单位为Points（一英寸等于72Points）。 |
| height | number | 否 | 否 | 图像高度，必须大于0，单位为Points（一英寸等于72Points）。 |

## Bookmark

支持设备PhonePC/2in1Tablet

书签对象的相关方法。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### isRootBookmark

支持设备PhonePC/2in1Tablet

isRootBookmark(): boolean

是否是根书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否是根书签，true表示是，false表示否。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let isRootBookmark = mark1.isRootBookmark();
12. }
```

### getParent

支持设备PhonePC/2in1Tablet

getParent(): Bookmark

获取书签父类相关的信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Bookmark](pdf-arkts-pdfservice.md#section1435010204319) | 父书签。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let parentBookmark = mark2.getParent();
12. }
```

### hasChild

支持设备PhonePC/2in1Tablet

hasChild(): boolean

是否有子书签。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否有子书签，true表示是，false表示否。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let hasChildBookmark = mark1.hasChild();
12. }
```

### getChildren

支持设备PhonePC/2in1Tablet

getChildren(): Array<Bookmark>

获取子书签列表。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[Bookmark](pdf-arkts-pdfservice.md#section1435010204319)> | 子书签列表。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let childBookmark = mark1.getChildren();
12. }
```

### getDestInfo

支持设备PhonePC/2in1Tablet

getDestInfo(): DestInfo

获取书签的跳转信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DestInfo](pdf-arkts-pdfservice.md#section1531112425499) | 书签的跳转信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let destInfo: pdfService.DestInfo = mark1.getDestInfo();
12. destInfo.fitMode = pdfService.FitMode.FIT_MODE_XYZ;
13. destInfo.pageIndex = 1;
14. destInfo.left = 20;
15. destInfo.top = 30;
16. destInfo.zoom = 1.5;
17. mark1.setDestInfo(destInfo);
18. let bookInfo: pdfService.BookmarkInfo = mark1.getBookmarkInfo();
19. bookInfo.title = "hh";
20. bookInfo.titleColor = 12;
21. bookInfo.isBold = true;
22. bookInfo.isItalic = true;
23. mark1.setBookmarkInfo(bookInfo);
24. }
```

### setDestInfo

支持设备PhonePC/2in1Tablet

setDestInfo(info: DestInfo): void

设置书签的跳转信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [DestInfo](pdf-arkts-pdfservice.md#section1531112425499) | 是 | 书签的跳转信息。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let destInfo: pdfService.DestInfo = mark1.getDestInfo();
12. destInfo.fitMode = pdfService.FitMode.FIT_MODE_XYZ;
13. destInfo.pageIndex = 1;
14. destInfo.left = 20;
15. destInfo.top = 30;
16. destInfo.zoom = 1.5;
17. mark1.setDestInfo(destInfo);
18. let bookInfo: pdfService.BookmarkInfo = mark1.getBookmarkInfo();
19. bookInfo.title = "hh";
20. bookInfo.titleColor = 12;
21. bookInfo.isBold = true;
22. bookInfo.isItalic = true;
23. mark1.setBookmarkInfo(bookInfo);
24. }
```

### getBookmarkInfo

支持设备PhonePC/2in1Tablet

getBookmarkInfo(): BookmarkInfo

获取书签信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [BookmarkInfo](pdf-arkts-pdfservice.md#section10885185510474) | 书签信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let destInfo: pdfService.DestInfo = mark1.getDestInfo();
12. destInfo.fitMode = pdfService.FitMode.FIT_MODE_XYZ;
13. destInfo.pageIndex = 1;
14. destInfo.left = 20;
15. destInfo.top = 30;
16. destInfo.zoom = 1.5;
17. mark1.setDestInfo(destInfo);
18. let bookInfo: pdfService.BookmarkInfo = mark1.getBookmarkInfo();
19. bookInfo.title = "hh";
20. bookInfo.titleColor = 12;
21. bookInfo.isBold = true;
22. bookInfo.isItalic = true;
23. mark1.setBookmarkInfo(bookInfo);
24. }
```

### setBookmarkInfo

支持设备PhonePC/2in1Tablet

setBookmarkInfo(info: BookmarkInfo): void

设置书签信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [BookmarkInfo](pdf-arkts-pdfservice.md#section10885185510474) | 是 | 书签信息。 |

**错误码：**

以下错误码的详细介绍请参见[错误码](pdf-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | invalid input parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { pdfService } from '@kit.PDFKit';

3. let tempFilePath = '/data/storage/el2/base/temp/test.pdf';
4. let pdfDocument = new pdfService.PdfDocument();
5. let loadResult = pdfDocument.loadDocument(tempFilePath, '');
6. if(pdfService.ParseResult.PARSE_SUCCESS === loadResult) {
7. let mark1: pdfService.Bookmark = pdfDocument.createBookmark();
8. let mark2: pdfService.Bookmark = pdfDocument.createBookmark();
9. pdfDocument.insertBookmark(mark1, null, 1);
10. pdfDocument.insertBookmark(mark2, mark1, 1);
11. let destInfo: pdfService.DestInfo = mark1.getDestInfo();
12. destInfo.fitMode = pdfService.FitMode.FIT_MODE_XYZ;
13. destInfo.pageIndex = 1;
14. destInfo.left = 20;
15. destInfo.top = 30;
16. destInfo.zoom = 1.5;
17. mark1.setDestInfo(destInfo);
18. let bookInfo: pdfService.BookmarkInfo = mark1.getBookmarkInfo();
19. bookInfo.title = "hh";
20. bookInfo.titleColor = 12;
21. bookInfo.isBold = true;
22. bookInfo.isItalic = true;
23. mark1.setBookmarkInfo(bookInfo);
24. }
```

## BookmarkInfo

支持设备PhonePC/2in1Tablet

书签类的相关属性。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| title | string | 否 | 否 | 使用一种特殊的语法来表示直接在内容流内的小图像数据。 |
| titleColor | number | 否 | 是 | 标题颜色，取值范围0x000000 ~ 0xFFFFFF，默认值：0x000000。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| isBold | boolean | 否 | 是 | 标题是否粗体，true表示是，false表示否  ，默认值：false。 |
| isItalic | boolean | 否 | 是 | 标题是否斜体，true表示是，false表示否，默认值：false。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建书签类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## HeaderFooterInfo

支持设备PhonePC/2in1Tablet

页眉页脚类的相关属性。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fontInfo | [FontInfo](pdf-arkts-pdfservice.md#section6845112510495) | 否 | 否 | 字体的信息。 |
| textSize | number | 否 | 否 | 页眉页脚文本大小，必须大于0，单位为Points（一英寸等于72Points）。 |
| charset | [CharsetType](pdf-arkts-pdfservice.md#section415817717544) | 否 | 否 | 文本字符集。 |
| underline | boolean | 否 | 否 | 下划线是否添加，true表示是，false表示否。 |
| textColor | number | 否 | 否 | 文字颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| leftMargin | number | 否 | 否 | 页眉页脚左间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| topMargin | number | 否 | 否 | 页眉页脚顶部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| rightMargin | number | 否 | 否 | 页眉页脚右间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| bottomMargin | number | 否 | 否 | 页眉页脚底部间距，必须大于等于0，单位为Points（一英寸等于72Points）。 |
| headerLeftText | string | 否 | 否 | 页眉左边文字。 |
| headerCenterText | string | 否 | 否 | 页眉中间文字。 |
| headerRightText | string | 否 | 否 | 页眉右边文字。 |
| footerLeftText | string | 否 | 否 | 页脚左边文字。 |
| footerCenterText | string | 否 | 否 | 页脚中间文字。 |
| footerRightText | string | 否 | 否 | 页脚右边文字。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建页眉页脚类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## WatermarkInfo

支持设备PhonePC/2in1Tablet

水印类的相关属性，自己属于父类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| watermarkType | [WatermarkType](pdf-arkts-pdfservice.md#section990936155517) | 否 | 否 | 水印类型。 |
| isOnTop | boolean | 否 | 否 | 是否置顶，true表示是，false表示否。 |
| scale | number | 否 | 否 | 缩放，必须大于0，小于等于5。 |
| rotation | number | 否 | 否 | 旋转。 |
| opacity | number | 否 | 否 | 透明度，取值范围 0~1。 |
| horizontalAlignment | [WatermarkAlignment](pdf-arkts-pdfservice.md#section76861950135416) | 否 | 否 | 水平对齐。 |
| horizontalSpace | number | 否 | 否 | 水平间距，必须大于等于0。 |
| verticalAlignment | [WatermarkAlignment](pdf-arkts-pdfservice.md#section76861950135416) | 否 | 否 | 垂直对齐。 |
| verticalSpace | number | 否 | 否 | 垂直间距，必须大于等于0。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建水印类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## TextWatermarkInfo

支持设备PhonePC/2in1Tablet

文本水印类的相关属性，继承[WatermarkInfo](pdf-arkts-pdfservice.md#section4749820144811)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| content | string | 否 | 否 | 文本水印内容。 |
| fontInfo | [FontInfo](pdf-arkts-pdfservice.md#section6845112510495) | 否 | 否 | 字体的信息。 |
| textSize | number | 否 | 否 | 文本大小，必须大于0。 |
| textColor | number | 否 | 否 | 文本颜色，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |

## ImageWatermarkInfo

支持设备PhonePC/2in1Tablet

图片水印类的相关属性，继承[WatermarkInfo](pdf-arkts-pdfservice.md#section4749820144811)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| imagePath | string | 否 | 否 | 图片路径。 |

## BackgroundInfo

支持设备PhonePC/2in1Tablet

背景类的相关属性。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| imagePath | string | 否 | 否 | 图片路径（图片路径不填则背景色必填）。 |
| backgroundColor | number | 否 | 否 | 背景颜色（背景色不填则图片路径必填）  ，取值范围0x000000 ~ 0xFFFFFF。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| isOnTop | boolean | 否 | 否 | 是否置顶，true表示是，false表示否。 |
| scale | number | 否 | 否 | 缩放，必须大于0，小于等于5。 |
| rotation | number | 否 | 否 | 旋转。 |
| opacity | number | 否 | 否 | 透明度，取值范围0~1。 |
| horizontalAlignment | [BackgroundAlignment](pdf-arkts-pdfservice.md#section4661112045519) | 否 | 否 | 水平对齐。 |
| horizontalSpace | number | 否 | 否 | 水平间距，必须大于等于0，单位为英寸（一英寸等于72Points）。 |
| verticalAlignment | [BackgroundAlignment](pdf-arkts-pdfservice.md#section4661112045519) | 否 | 否 | 垂直对齐。 |
| verticalSpace | number | 否 | 否 | 垂直间距，必须大于等于0，单位为英寸（一英寸等于72Points）。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建背景类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## PdfAction

支持设备PhonePC/2in1Tablet

批注链接跳转，属于父类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [PdfActionType](pdf-arkts-pdfservice.md#section238632825816) | 否 | 否 | 批注链接跳转类型。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建批注链接类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

## PdfActionGoTo

支持设备PhonePC/2in1Tablet

页面内的跳转，继承[PdfAction](pdf-arkts-pdfservice.md#section1136285384812)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| destInfo | [DestInfo](pdf-arkts-pdfservice.md#section1531112425499) | 否 | 否 | 跳转信息。 |

## PdfActionHyperlink

支持设备PhonePC/2in1Tablet

超链接跳转，继承[PdfAction](pdf-arkts-pdfservice.md#section1136285384812)。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| hyperlink | string | 否 | 否 | 超链接跳转。 |

## PixelOptions

支持设备PhonePC/2in1Tablet

PDF页面转图片相关参数选项。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| isGray | boolean | 否 | 是 | 是否获取仅灰度的图像，true: 是，false: 否。  默认值：true。 |
| drawAnnotations | boolean | 否 | 是 | 是否在图像中注释，true: 是，false: 否。  默认值：true。 |
| isTransparent | boolean | 否 | 是 | 是否获取透明图像，true: 是，false: 否。  默认值：false。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建图片类参数选项的对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

## FontInfo

支持设备PhonePC/2in1Tablet

字体类。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fontPath | string | 否 | 是 | 字体的路径。 |
| fontName | string | 否 | 是 | 字体的名称。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建字体类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## DestInfo

支持设备PhonePC/2in1Tablet

书签跳转信息。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fitMode | [FitMode](pdf-arkts-pdfservice.md#section103491426145411) | 否 | 否 | 跳转到目标时的页面适合模式。 |
| pageIndex | number | 否 | 否 | 页面索引，大于等于0，小于总页数，0为起始页。 |
| left | number | 否 | 是 | 左间距，必须大于等于0，单位为Points（一英寸等于72Points），默认值：0。 |
| top | number | 否 | 是 | 上间距，必须大于等于0，单位为Points（一英寸等于72Points），默认值：0。 |
| right | number | 否 | 是 | 右间距，必须大于等于0，单位为Points（一英寸等于72Points），默认值：0。 |
| bottom | number | 否 | 是 | 下间距，必须大于等于0，单位为Points（一英寸等于72Points），默认值：0。 |
| zoom | number | 否 | 是 | 缩放，必须大于0，小于等于5，默认值：1。 |

### constructor

支持设备PhonePC/2in1Tablet

constructor()

用于创建书签跳转类对象。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

## TextStyle

支持设备PhonePC/2in1Tablet

文本样式的类型。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fontInfo | [FontInfo](pdf-arkts-pdfservice.md#section6845112510495) | 否 | 是 | 字体信息，默认字体：HarmonyOS_Sans。 |
| textSize | number | 否 | 是 | 字体大小，必须大于0，默认值：20。 |
| textColor | number | 否 | 是 | 字体颜色，取值范围0x000000 ~ 0xFFFFFF，默认值：0x000000。  (例如：0xFF0000代表蓝色，0x0000FF代表红色) |
| isBold | boolean | 否 | 是 | 是否粗体，true表示是，false表示否，默认值：false。 |
| isItalic | boolean | 否 | 是 | 是否斜体，true表示是，false表示否，默认值：false。 |
| isUnderline | boolean | 否 | 是 | 是否有下划线，true表示是，false表示否，默认值：false。 |
| isStrikethrough | boolean | 否 | 是 | 是否有删除线，true表示是，false表示否，默认值：false。 |

## BorderStyle

支持设备PhonePC/2in1Tablet

线框枚举类型。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 无边框。 |
| SOLID | 1 | 实线边框。 |
| BEVELED | 2 | 斜边边框。 |
| INSET | 3 | 插入边框。 |
| UNDERLINE | 4 | 下划线边框。 |
| DASH | 5 | 虚线边框。 |

## AnnotationFlag

支持设备PhonePC/2in1Tablet

批注标识举类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| INVISIBLE | 1 | 不可见。 |
| HIDDEN | 2 | 隐藏。 |
| PRINTED | 4 | 注释。 |

## TextAnnotationState

支持设备PhonePC/2in1Tablet

文本批注状态类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNMARKED | 0 | 由用户评论和标记。 |
| MARKED | 1 | 默认情况下，用户不用再标记注释。 |

## HighlightMode

支持设备PhonePC/2in1Tablet

文本高亮模式类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HIGHLIGHT_INVERT | 1 | 附件注释的内容。 |
| HIGHLIGHT_OUTLINE | 2 | 反转批注边框。 |
| HIGHLIGHT_PUSH | 3 | 用于显示注释的压制外观。 |
| HIGHLIGHT_TOGGLE | 4 | 切换，仅对小工具注释有用。 |

## AlignmentType

支持设备PhonePC/2in1Tablet

文本对齐方式枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| LEFT | 0 | 到页面左边缘的距离。 |
| MIDDLE | 1 | 到页面中心线的距离。 |
| RIGHT | 2 | 到页面右边缘的距离。 |

## LineEndStyle

支持设备PhonePC/2in1Tablet

线条端点的线条样式枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| STYLE_NONE | 0 | 默认样式。 |
| STYLE_SQUARE | 1 | 方形样式。 |
| STYLE_CIRCLE | 2 | 圆形样式。 |
| STYLE_DIAMOND | 3 | 钻石样式。 |
| STYLE_OPEN_ARROW | 4 | 开放箭头样式。 |
| STYLE_CLOSED_ARROW | 5 | 闭合箭头样式。 |
| STYLE_BUTT | 6 | 平角接合样式。 |
| STYLE_R_OPEN_ARROW | 7 | 右开放箭头样式。 |
| STYLE_R_CLOSED_ARROW | 8 | 右闭合箭头样式 |
| STYLE_SLASH | 9 | 斜线样式 |

## ParseResult

支持设备PhonePC/2in1Tablet

打开文档返回值枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PARSE_SUCCESS | 0 | 成功解析。 |
| PARSE_ERROR_FILE | 1 | 文件错误。 |
| PARSE_ERROR_FORMAT | 2 | 格式错误。 |
| PARSE_ERROR_PASSWORD | 3 | 密码错误。 |
| PARSE_ERROR_HANDLER | 4 | 处理程序错误。 |
| PARSE_ERROR_CERT | 5 | 证书错误。 |

## PageLayout

支持设备PhonePC/2in1Tablet

页面布局显示方式枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| LAYOUT_SINGLE | 1 | 单页面。 |
| LAYOUT_DOUBLE | 2 | 双页面。 |

## PageFit

支持设备PhonePC/2in1Tablet

页面适配方式枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FIT_NONE | 0 | 实际大小。 |
| FIT_PAGE | 1 | 按页缩放。 |
| FIT_WIDTH | 2 | 按宽度。 |
| FIT_HEIGHT | 3 | 按高度。 |

## RotationAngle

支持设备PhonePC/2in1Tablet

旋转角度枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ANGLE_0 | 0 | 0度。 |
| ANGLE_90 | 90 | 90度。 |
| ANGLE_180 | 180 | 180度。 |
| ANGLE_270 | 270 | 270度。 |

## ImageFormat

支持设备PhonePC/2in1Tablet

图片类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PNG | 0 | png类型。 |
| BMP | 1 | bmp类型。 |
| JPEG | 2 | jpeg类型。 |

## AnnotationType

支持设备PhonePC/2in1Tablet

批注类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNKNOWN | 0 | 未知文本。 |
| TEXT | 1 | 严格文本。 |
| LINK | 2 | 链接。 |
| FREETEXT | 3 | 自由文本。 |
| LINE | 4 | 线。 |
| SQUARE | 5 | 正方形，包括长方形。 |
| OVAL | 6 | 椭圆，包括圆。 |
| POLYGON | 7 | 多边形。 |
| POLYLINE | 8 | 折线。 |
| HIGHLIGHT | 9 | 高亮。 |
| UNDERLINE | 10 | 下划线。 |
| STRIKETHROUGH | 12 | 删除线。 |
| STAMP | 13 | 印章。 |
| INK | 15 | 水墨。 |
| POPUP | 16 | 弹窗。 |

## BoxType

支持设备PhonePC/2in1Tablet

页边界枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BOX_MEDIA | 0 | 定义页面显示或打印的物理介质的边界。 |
| BOX_CROP | 1 | 定义默认用户空间的可见区域。 |
| BOX_BLEED | 2 | 定义在生产环境中输出时页面内容应剪裁到的区域。 |
| BOX_TRIM | 3 | 修剪后完成页面的预期尺寸。 |
| BOX_ART | 4 | 定义页面创建者想要的页面有意义内容的范围。 |

## GraphicsObjectType

支持设备PhonePC/2in1Tablet

图形对象类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| OBJECT_TEXT | 1 | Text. |
| OBJECT_PATH | 2 | Path. |
| OBJECT_IMAGE | 3 | Image. |
| OBJECT_SHADING | 4 | Shading. |
| OBJECT_FORM | 5 | Form. |

## CharsetType

支持设备PhonePC/2in1Tablet

字符集对象类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PDF_FONT_CID_FONT_CHARSET | 0x100000 | CID. |
| PDF_FONT_ANSI_CHARSET | 0 | ANSI. |
| PDF_FONT_DEFAULT_CHARSET | 1 | Default. |
| PDF_FONT_SYMBOL_CHARSET | 2 | Symbol. |
| PDF_FONT_SHIFT_JIS_CHARSET | 128 | Shift JIS. |
| PDF_FONT_HANGUL_CHARSET | 129 | Hangeul. |
| PDF_FONT_GB2312_CHARSET | 134 | GB2312. |
| PDF_FONT_CHINESE_BIG5_CHARSET | 136 | Chinese BIG5. |
| PDF_FONT_THAI_CHARSET | 222 | Thai. |
| PDF_FONT_EAST_EUROPE_CHARSET | 238 | East Europe. |
| PDF_FONT_RUSSIAN_CHARSET | 204 | Russian. |
| PDF_FONT_GREEK_CHARSET | 161 | Greek. |
| PDF_FONT_TURKISH_CHARSET | 162 | Turkish. |
| PDF_FONT_VIETNAMESE_CHARSET | 163 | Vietnamese. |
| PDF_FONT_HEBREW_CHARSET | 177 | Hebrew. |
| PDF_FONT_ARABIC_CHARSET | 178 | Arabic. |
| PDF_FONT_BALTIC_CHARSET | 186 | Baltic. |

## FitMode

支持设备PhonePC/2in1Tablet

页面适合模式枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FIT_MODE_XYZ | 1 | 按页面左上角的点缩放页面，页面内容按缩放比例放大。 |
| FIT_MODE_HORIZONTAL | 2 | 使页面适应窗口内的整个页面宽度。 |
| FIT_MODE_VERTICAL | 3 | 使页面适应窗口内的整个页面高度。 |
| FIT_MODE_RECT | 4 | 使页面适合窗口内的页面矩形。 |

## WatermarkType

支持设备PhonePC/2in1Tablet

页面水印类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| WATERMARK_TEXT | 1 | 文本水印。 |
| WATERMARK_IMAGE | 2 | 图片水印。 |

## WatermarkAlignment

支持设备PhonePC/2in1Tablet

文档水印位置类型枚举

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| WATERMARK_ALIGNMENT_TOP | 0 | 垂直置顶。 |
| WATERMARK_ALIGNMENT_VCENTER | 1 | 垂直居中。 |
| WATERMARK_ALIGNMENT_BOTTOM | 2 | 垂直置底。 |
| WATERMARK_ALIGNMENT_LEFT | 3 | 水平居左。 |
| WATERMARK_ALIGNMENT_HCENTER | 4 | 水平居中。 |
| WATERMARK_ALIGNMENT_RIGHT | 5 | 水平居右。 |

## BackgroundAlignment

支持设备PhonePC/2in1Tablet

文档背景位置类型枚举。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.0.0(12)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| BACKGROUND_ALIGNMENT_TOP | 0 | 垂直置顶。 |
| BACKGROUND_ALIGNMENT_VCENTER | 1 | 垂直居中。 |
| BACKGROUND_ALIGNMENT_BOTTOM | 2 | 垂直置底。 |
| BACKGROUND_ALIGNMENT_LEFT | 3 | 水平居左。 |
| BACKGROUND_ALIGNMENT_HCENTER | 4 | 水平居中。 |
| BACKGROUND_ALIGNMENT_RIGHT | 5 | 水平居右。 |

## PdfActionType

支持设备PhonePC/2in1Tablet

链接跳转类型。

**系统能力：**SystemCapability.OfficeService.PDFService.Core

**起始版本：**5.1.0(18)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| UNKNOWN | 0 | 未知类型 |
| GOTO | 1 | 文档内链接类型 |
| HYPERLINK | 2 | 超链接类型 |
