---
title: Rcp_ResponseCookies-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___response_cookies
generated: '2025-10-18 11:49:09'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

响应Cookie。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [name](_rcp___response_cookies.md#a4fb5e327e05b807620387ee2500d314d) | 响应Cookie名称。 |
| char \* [value](_rcp___response_cookies.md#a7fb6c2177d99ffae4f13f411352196b2) | 响应Cookie值。 |
| char \* [domain](_rcp___response_cookies.md#a6f836af033fc293b012d49070c15dbd0) | 响应Cookie域属性。 |
| char \* [path](_rcp___response_cookies.md#a56c12937ae44e3ecb7d6c85e2d2ded03) | 响应Cookie路径属性。 |
| char \* [expires](_rcp___response_cookies.md#ac6870a218b3c8cf7f70d4666e1a9f9ad) | 响应Cookie过期属性。 |
| uint64_t [maxAge](_rcp___response_cookies.md#aa3607ffbf45b1d9fb297d826df3b250a) | 响应Cookie maxAge属性。 |
| bool [secure](_rcp___response_cookies.md#a81a2dd49c05c77313928d7843c49950b) | 响应Cookie安全属性。 |
| bool [httpOnly](_rcp___response_cookies.md#a9b26fb82d3e441c63128bf1e88c6ce5c) | 响应Cookie httpOnly属性。 |
| char \* [sameSite](_rcp___response_cookies.md#ad4cb031c71dacc43b4deafbbe2c8e5ae) | 响应Cookie sameSite属性。 |
| uint64_t [rawSize](_rcp___response_cookies.md#a395f93dbd2c0f272495ebcc2fb8aeae5) | 此响应Cookie的原始大小。 |
| char \* [originString](_rcp___response_cookies.md#a29a4b1bfb8eefa5accf5b2844524a80b) | 原始字符串。 |
| [Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651) \* [cookieAttributes](_rcp___response_cookies.md#a355c49aca4e4fe1bc799e83e115c60bf) | 响应Cookie中的所有属性。 |
| struct [Rcp_ResponseCookies](_rcp___response_cookies.md) \* [next](_rcp___response_cookies.md#aed191dfba2a7e291b08df92f48be033f) | 链式存储。指向下一个[Rcp_ResponseCookies](_rcp___response_cookies.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### cookieAttributes

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_CookieAttributes* Rcp_ResponseCookies::cookieAttributes
```

**描述**

响应Cookie中的所有属性。

### domain

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::domain
```

**描述**

响应Cookie域属性。

### expires

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::expires
```

**描述**

响应Cookie过期属性。

### httpOnly

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_ResponseCookies::httpOnly
```

**描述**

响应Cookie httpOnly属性。

### maxAge

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t Rcp_ResponseCookies::maxAge
```

**描述**

响应Cookie maxAge属性。

### name

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::name
```

**描述**

响应Cookie名称。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_ResponseCookies* Rcp_ResponseCookies::next
```

**描述**

链式存储。指向下一个[Rcp_ResponseCookies](_rcp___response_cookies.md)的指针。

### originString

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::originString
```

**描述**

原始字符串。

### path

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::path
```

**描述**

响应Cookie路径属性。

### rawSize

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t Rcp_ResponseCookies::rawSize
```

**描述**

此响应Cookie的原始大小。

### sameSite

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::sameSite
```

**描述**

响应Cookie sameSite属性。

### secure

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_ResponseCookies::secure
```

**描述**

响应Cookie安全属性。

### value

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ResponseCookies::value
```

**描述**

响应Cookie值。
