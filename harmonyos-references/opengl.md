---
title: OpenGL-标准库 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/opengl
generated: '2025-10-18 19:11:53'
---

[OpenGL](https://www.khronos.org/opengl/)是一种跨平台的图形API，用于为3D图形处理硬件指定标准的软件接口。HarmonyOS现已支持OpenGL 3.0。

## 支持的能力

从API version 20开始，支持使用OpenGL 3.0。

## 标准库中导出的符号列表

[native api中导出的OpenGL 3.0符号列表](opengl-symbol.md)

## OpenGL扩展接口及示例

OpenGL扩展接口及使用，可参考[OpenGL ES扩展接口](opengles.md#opengl-es扩展接口)。

相关接口使用示例，可参考[OpenGL ES简单示例](opengles.md#简单示例)。

## 引入OpenGL能力

如果开发者需要使用OpenGL的相关能力，需要添加相关动态链接库和头文件。

**添加动态链接库**

CMakeLists.txt中添加以下lib。

收起

自动换行

深色代码主题

复制

```plaintext
1. libace_ndk.z.so
2. libace_napi.z.so
3. libGLv4.so
4. libEGL.so
```

**头文件**

收起

自动换行

深色代码主题

复制

```cpp
1. #include <ace/xcomponent/native_interface_xcomponent.h>
2. #include <EGL/egl.h>
3. #include <EGL/eglext.h>
4. #include <EGL/eglplatform.h>
5. #include <GL/gl.h>
6. #include <GL/glcorearb.h>
```

**修改app.json5配置文件**

收起

自动换行

深色代码主题

复制

```cangjie
1. “appEnvironments”: [
2. {
3. "name":"NEED_OPENGL",
4. "value": "1"
5. }
6. ],
```

## 相关参考

针对OpenGL的使用和相关开发，需要同步了解NDK的开发过程，以及XComponent组件等的使用。具体可参考:

- [NDK开发参考](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ndk-development-overview)
- [NodeAPI参考](napi.md)
- [XComponentNode参考](js-apis-arkui-xcomponentnode.md)
- [XComponent参考](ts-basic-components-xcomponent.md)
