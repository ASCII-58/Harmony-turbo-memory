---
title: RemoteCommunication-模块-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/remote-communication-overview
generated: '2025-10-18 11:44:46'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供远程通信能力相关接口。

支持http会话功能。

**起始版本：** 5.0.0(12)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 文件

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [rcp.h](rcp_8h.md) | 声明用于访问远程通信的API。提供基本的函数，结构体和const定义。 |

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| struct [Rcp_Buffer](_rcp___buffer.md) | 文本存储结构。 |
| struct [Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md) | [Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)中使用的简单表单数据字段值。 |
| struct [Rcp_FormFieldFileValue](_rcp___form_field_file_value.md) | 表单字段文件值。 |
| struct [Rcp_FormFieldValue](_rcp___form_field_value.md) | 简单表单数据字段值，参见[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)和[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。 |
| struct [Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md) | 多部分表单域值，在[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)中使用。 |
| struct [Rcp_RequestContent](_rcp___request_content.md) | 请求的内容。 |
| struct [Rcp_HeaderValue](_rcp___header_value.md) | 请求或响应的标头映射的值类型。 |
| struct [Rcp_HeaderEntry](_rcp___header_entry.md) | 请求或响应的标头的所有键值对。 |
| struct [Rcp_Credential](_rcp___credential.md) | 凭据。某些服务器或代理服务器需要。 |
| struct [Rcp_ServerAuthentication](_rcp___server_authentication.md) | 服务器身份验证。 |
| struct [Rcp_Urls](_rcp___urls.md) | URL，用于确定主机是否正在使用代理。 |
| struct [Rcp_Exclusions](_rcp___exclusions.md) | 代理配置中用于过滤不使用代理的URLs。 |
| struct [Rcp_CertificateAuthority](_rcp___certificate_authority.md) | 用于验证远程服务器标识的证书颁发机构（CA）。 |
| struct [Rcp_ClientCertificate](_rcp___client_certificate.md) | 发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。 |
| struct [Rcp_SecurityConfiguration](_rcp___security_configuration.md) | 请求的安全配置。 |
| struct [Rcp_WebProxy](_rcp___web_proxy.md) | 自定义代理配置。 |
| struct [Rcp_IpAndPort](_rcp___ip_and_port.md) | 该接口用在[Rcp_DnsServers](_rcp___dns_servers.md)中，表示一个DNS服务器的地址和端口。 |
| struct [Rcp_DnsServers](_rcp___dns_servers.md) | DNS服务器。[Rcp_DnsConfiguration.dnsRules](_rcp___dns_configuration.md#ab09aacb68c682d9beea100cae481eaa4)中的类型之一。 |
| struct [Rcp_IpAddress](_rcp___ip_address.md) | 指定静态DNS规则使用的IP地址组。用于[Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md)。 |
| struct [Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md) | 描述单个静态DNS规则。 |
| struct [Rcp_StaticDnsRule](_rcp___static_dns_rule.md) | 静态DNS规则。 |
| struct [Rcp_DnsRule](_rcp___dns_rule.md) | DNS规则配置。 |
| struct [Rcp_OnDataReceiveCallback](_rcp___on_data_receive_callback.md) | 接收到数据时回调。[Rcp_EventsHandler](_rcp___events_handler.md)中的配置。 |
| struct [Rcp_OnProgressCallback](_rcp___on_progress_callback.md) | 收发时回调配置，在[Rcp_EventsHandler](_rcp___events_handler.md)中配置。 |
| struct [Rcp_OnHeaderReceiveCallback](_rcp___on_header_receive_callback.md) | [Rcp_EventsHandler](_rcp___events_handler.md)中配置的接收到的header的回调配置。 |
| struct [Rcp_OnVoidCallback](_rcp___on_void_callback.md) | 在[Rcp_EventsHandler](_rcp___events_handler.md)中配置的数据结束或取消事件的回调配置。 |
| struct [Rcp_EventsHandler](_rcp___events_handler.md) | 监听不同HTTP事件的回调函数。 |
| struct [Rcp_Timeout](_rcp___timeout.md) | 请求的超时配置。 |
| struct [Rcp_DnsOverHttps](_rcp___dns_over_https.md) | HTTPS上的DNS配置如果设置，则首选由DOH dns服务器解析的地址。 |
| struct [Rcp_TransferConfiguration](_rcp___transfer_configuration.md) | 传输配置。 |
| struct [Rcp_InfoToCollect](_rcp___info_to_collect.md) | 指定要收集的请求处理事件。可以通过响应对象检查收集的事件。 |
| struct [Rcp_TracingConfiguration](_rcp___tracing_configuration.md) | 请求追踪配置。 |
| struct [Rcp_ProxyConfiguration](_rcp___proxy_configuration.md) | 代理配置。 |
| struct [Rcp_DnsConfiguration](_rcp___dns_configuration.md) | DNS解析配置。 |
| struct [Rcp_Configuration](_rcp___configuration.md) | 请求配置。 |
| struct [Rcp_TransferRange](_rcp___transfer_range.md) | HTTP传输范围。该设置将转换为HTTP Range标头。具有范围标头的HTTP请求要求服务器仅发送回HTTP响应的一部分。 |
| struct [Rcp_Request](_rcp___request.md) | 网络请求。 |
| struct [Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md) | 描述请求的所有Cookie键值对。 |
| struct [Rcp_DebugInfo](_rcp___debug_info.md) | 描述存储在[Rcp_Response](_rcp___response.md)中的调试信息的结构。 |
| struct [Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) | 响应Cookie属性条目。 |
| struct [Rcp_ResponseCookies](_rcp___response_cookies.md) | 响应Cookie。 |
| struct [Rcp_TimeInfo](_rcp___time_info.md) | 响应计时信息。 |
| struct [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) | 响应回调结构体。 |
| struct [Rcp_Response](_rcp___response.md) | 网络请求的响应。 |
| struct [Rcp_Interceptor](_rcp___interceptor.md) | 异步拦截器。 |
| struct [Rcp_SyncInterceptor](_rcp___sync_interceptor.md) | 同步拦截器。 |
| struct [Rcp_InterceptorArray](_rcp___interceptor_array.md) | 异步拦截器数组。 |
| struct [Rcp_SyncInterceptorArray](_rcp___sync_interceptor_array.md) | 同步拦截器数组。 |
| struct [Rcp_SessionListener](_rcp___session_listener.md) | 关闭或取消会话事件的回调函数。 |
| struct [Rcp_ConnectionConfiguration](_rcp___connection_configuration.md) | 连接配置。 |
| struct [Rcp_SessionConfiguration](_rcp___session_configuration.md) | 会话配置。 |
| struct [Rcp_OnBinaryReceiveCallback](_rcp___on_binary_receive_callback.md) | 接收到响应的二进制数据时的回调。 |

### 宏定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [RCP_MAX_REQUEST_ID_LEN](remote-communication-overview.md#ga34b7468983f894581c9e908295c6d92e) 32 | 请求ID的最大长度。 |
| [RCP_MAX_CONTENT_TYPE_LEN](remote-communication-overview.md#ga994193494eac9591a85c49f1e3200930) 64 | 内容类型最大长度。 |
| [RCP_MAX_FILENAME_LEN](remote-communication-overview.md#gaef0f15d9c2cacf9df70ba148cfff171b) 128 | 文件名最大长度。 |
| [RCP_MAX_PATH_LEN](remote-communication-overview.md#ga3dac667ae8b6fa64f2fede1e77804e12) 128 | 路径的最大长度。 |
| [RCP_METHOD_GET](remote-communication-overview.md#ga2f2cc4bec6023047b63a1b3aaca7e8ff) "GET" | HTTP get方法。 |
| [RCP_METHOD_HEAD](remote-communication-overview.md#ga01f80464137185de1b1c9d4a84a20328) "HEAD" | HTTP head方法。 |
| [RCP_METHOD_OPTIONS](remote-communication-overview.md#gac3a9a3250402418f4a59875e5e98cfc7) "OPTIONS" | HTTP options方法。 |
| [RCP_METHOD_TRACE](remote-communication-overview.md#ga3676dd73393ff05d3c487140ac5c3a88) "TRACE" | HTTP trace方法。 |
| [RCP_METHOD_DELETE](remote-communication-overview.md#ga865bfb4de54f47a05b3adc17eccfccf7) "DELETE" | HTTP delete方法。 |
| [RCP_METHOD_POST](remote-communication-overview.md#ga5c3de5092bf8c0b6556ccdf35b433b85) "POST" | HTTP post方法。 |
| [RCP_METHOD_PUT](remote-communication-overview.md#gada60d0d101fce537636d5d38ebdcd5b1) "PUT" | HTTP put方法。 |
| [RCP_METHOD_PATCH](remote-communication-overview.md#ga34617da18b0341c7111d0853834a12a1) "PATCH" | HTTP patch方法。 |
| [RCP_IP_MAX_LEN](remote-communication-overview.md#gaedd78171e1671e9ec89b59ecf6e96730) 40 | IP地址的最大长度。 |
| [RCP_HOST_MAX_LEN](remote-communication-overview.md#gaf8dd4d8c5c99712c29f29211ad2a76ae) 256 | 主机名的最大长度。 |

### 类型定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| typedef enum [Rcp_FormValueType](remote-communication-overview.md#ga9d851389347a39bd4bb849ac31cfa478) [Rcp_FormValueType](remote-communication-overview.md#gaa1493419cc430c47cef7ec7ddfb74220) | 表单值类型。 |
| typedef int(\* [Rcp_GetDataCallback](remote-communication-overview.md#gac0ac73f33252239ff47a648fe3aa6bd5)) (char \*out, uint32_t size) | 通过回调函数获取数据。当API需要将数据的下一部分发送到服务器时，将调用此回调。 |
| typedef enum [Rcp_ContentOrPathOrCallbackType](remote-communication-overview.md#gaa5a592f4e68a1dd43f5f41e95199a5e4) [Rcp_ContentOrPathOrCallbackType](remote-communication-overview.md#gaa0382cf2e96821ed741ad9f99dd9e37a) | 回调的内容、路径或类型。用于区分[Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md)中使用的数据。 |
| typedef struct [Rcp_Buffer](_rcp___buffer.md) [Rcp_Buffer](remote-communication-overview.md#ga74d7d9dd56fabaa773cf1659c2d2eace) | 文本存储结构。 |
| typedef struct [Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md) [Rcp_ContentOrPathOrCallback](remote-communication-overview.md#gaebb5b634a56751ae23ac2610e230ec72) | [Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)中使用的简单表单数据字段值。 |
| typedef enum [Rcp_MultipartValueType](remote-communication-overview.md#ga76d003b4f9a244c9d11def4128ceeda8) [Rcp_MultipartValueType](remote-communication-overview.md#gafeeacbc819f33dae11912a0c59f4a678) | 多部分值类型。用于区分[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)中使用的数据。 |
| typedef struct [Rcp_FormFieldFileValue](_rcp___form_field_file_value.md) [Rcp_FormFieldFileValue](remote-communication-overview.md#ga774f6381467f16c39aaa2988c69ad7fd) | 表单字段文件值。 |
| typedef struct [Rcp_FormFieldValue](_rcp___form_field_value.md) [Rcp_FormFieldValue](remote-communication-overview.md#gaf68638c39567d0c7b1e9ed0f145ebc65) | 简单表单数据字段值，参见[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)和[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。 |
| typedef struct [Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md) [Rcp_MultipartFormFieldValue](remote-communication-overview.md#ga64c7e2addc25dd589c5f65237eded576) | 多部分表单域值，在[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)中使用。 |
| typedef enum [Rcp_ContentType](remote-communication-overview.md#ga05daeab5ad8d265834b4a1b4e61cd8fa) [Rcp_ContentType](remote-communication-overview.md#gacb1c467d93e50c5cdd7ace89f1369975) | 内容类型。用于区分[Rcp_RequestContent](_rcp___request_content.md)中使用的数据。 |
| typedef struct [Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) [Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) | 简单表单。 |
| typedef struct [Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) [Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) | 多部分表单。 |
| typedef struct [Rcp_RequestContent](_rcp___request_content.md) [Rcp_RequestContent](remote-communication-overview.md#gaaf7ad4248342bb42ae9af6eb883e7679) | 请求的内容。 |
| typedef struct [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) | 请求或响应的标头。 |
| typedef struct [Rcp_HeaderValue](_rcp___header_value.md) [Rcp_HeaderValue](remote-communication-overview.md#gac6096559a00691522790022a9335922a) | 请求或响应的标头映射的值类型。 |
| typedef struct [Rcp_HeaderEntry](_rcp___header_entry.md) [Rcp_HeaderEntry](remote-communication-overview.md#gae0d149375558a4b9de6058ee281a49c3) | 请求或响应的标头的所有键值对。 |
| typedef enum [Rcp_AuthenticationType](remote-communication-overview.md#gaa1b9ec2bd61b2c95492f45eb0a447bff) [Rcp_AuthenticationType](remote-communication-overview.md#ga60aa25edf4cc00a574abb8ffebcb7f60) | 枚举类型。服务器的身份验证类型。如果未设置，请与服务器协商。 |
| typedef struct [Rcp_Credential](_rcp___credential.md) [Rcp_Credential](remote-communication-overview.md#ga15452ad2af919bfffeb3a1f723e1eb5d) | 凭据。某些服务器或代理服务器需要。 |
| typedef struct [Rcp_ServerAuthentication](_rcp___server_authentication.md) [Rcp_ServerAuthentication](remote-communication-overview.md#ga9977de0042837319e439fdfe28ec6af8) | 服务器身份验证。 |
| typedef bool(\* [Rcp_ExclusionFunction](remote-communication-overview.md#gac6517b72e4a8c0feaf864f3669d2c127)) (const char \*url) | 判断host是否使用代理的函数指针。 |
| typedef struct [Rcp_Urls](_rcp___urls.md) [Rcp_Urls](remote-communication-overview.md#ga4580ece64cbef2ce6cd66e0153f31721) | url，用于确定主机是否正在使用代理。 |
| typedef enum [Rcp_ExclusionsValueType](remote-communication-overview.md#ga1f5ed8748d80bca8e803ea26d63d1ecf) [Rcp_ExclusionsValueType](remote-communication-overview.md#gae691e3a52b7d410309e096d3a6083385) | 代理排除中使用的数据类型. 用于区分[Rcp_Exclusions](_rcp___exclusions.md)中使用的数据。 |
| typedef struct [Rcp_Exclusions](_rcp___exclusions.md) [Rcp_Exclusions](remote-communication-overview.md#gac98e0508b4e76da5550bdf49b00a28de) | 代理配置中用于过滤不使用代理的URLs。 |
| typedef enum [Rcp_CertType](remote-communication-overview.md#ga4f79c1d41b9c586d99f1c22ed81b9aee) [Rcp_CertType](remote-communication-overview.md#ga1862154a92f9f18850df7981e4eb7835) | 客户端证书类型。 |
| typedef struct [Rcp_CertificateAuthority](_rcp___certificate_authority.md) [Rcp_CertificateAuthority](remote-communication-overview.md#ga5f3dcd559a5c06922af97232ef415a25) | 用于验证远程服务器标识的证书颁发机构（CA）。 |
| typedef struct [Rcp_ClientCertificate](_rcp___client_certificate.md) [Rcp_ClientCertificate](remote-communication-overview.md#ga845e91b33e622fea75ca06bda166e5e9) | 发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。 |
| typedef enum [Rcp_RemoteValidationType](remote-communication-overview.md#gaf9356aea6a8c2e447efe3cf7fa889b87) [Rcp_RemoteValidationType](remote-communication-overview.md#ga188c30a5aa5e064b2b366cfc04c901e7) | 远程验证类型。 |
| typedef struct [Rcp_SecurityConfiguration](_rcp___security_configuration.md) [Rcp_SecurityConfiguration](remote-communication-overview.md#gae90019e06749ddcbc625d7b466b39d6b) | 请求的安全配置。 |
| typedef enum [Rcp_ProxyTunnelMode](remote-communication-overview.md#ga7ae11929cb19cd85be3dd97e712e2ac6) [Rcp_ProxyTunnelMode](remote-communication-overview.md#ga2c01e03e43784509918e5d3641371e6b) | 用于控制何时创建代理隧道。 隧道或隧道传输意味着向代理发送HTTP CONNECT请求，要求它连接到特定端口号上的远程主机，然后流量只是通过代理。“auto”表示为HTTPS创建隧道，而不是为HTTP创建隧道。“always”表示始终创建隧道。 |
| typedef struct [Rcp_WebProxy](_rcp___web_proxy.md) [Rcp_WebProxy](remote-communication-overview.md#ga389f9fb59be18ed6ac4ae970eeb4a1a8) | 自定义代理配置。 |
| typedef struct [Rcp_IpAndPort](_rcp___ip_and_port.md) [Rcp_IpAndPort](remote-communication-overview.md#gaad7a7752372c8b74f57204678240ad56) | 该接口用在[Rcp_DnsServers](_rcp___dns_servers.md)中，表示一个DNS服务器的地址和端口。 |
| typedef struct [Rcp_DnsServers](_rcp___dns_servers.md) [Rcp_DnsServers](remote-communication-overview.md#ga58948b274c22ba906ac5527c6b5a8a75) | DNS服务器。[Rcp_DnsConfiguration.dnsRules](_rcp___dns_configuration.md#ab09aacb68c682d9beea100cae481eaa4)中的类型之一。 |
| typedef struct [Rcp_IpAddress](_rcp___ip_address.md) [Rcp_IpAddress](remote-communication-overview.md#gaeaf532cd57e6cfc944f77bd0ac9cd205) | 指定静态DNS规则使用的IP地址组。用于[Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md)。 |
| typedef struct [Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md) [Rcp_StaticDnsRuleItem](remote-communication-overview.md#gad8ad9f5130bca04060b5ffad30a915e8) | 描述单个静态DNS规则。 |
| typedef struct [Rcp_StaticDnsRule](_rcp___static_dns_rule.md) [Rcp_StaticDnsRule](remote-communication-overview.md#ga2fb8b04fec14262d27e95ec33f5a8349) | 静态DNS规则。 |
| typedef [Rcp_IpAddress](_rcp___ip_address.md) \*(\* [Rcp_DynamicDnsRuleFunction](remote-communication-overview.md#gad0ace0c83dd20972b34ff1538700eab3)) (const char \*host, uint16_t port) | 一个可以根据主机名和端口直接返回IP地址的函数。用于动态DNS解析。 |
| typedef enum [Rcp_DnsRuleType](remote-communication-overview.md#ga995c92778c5b31c9b4b586c737cfdd3c) [Rcp_DnsRuleType](remote-communication-overview.md#ga925086d48b97774cc082773be635e3a1) | DNS规则类型。用于区分[Rcp_DnsRule](_rcp___dns_rule.md)中使用的dns规则类型。 |
| typedef struct [Rcp_DnsRule](_rcp___dns_rule.md) [Rcp_DnsRule](remote-communication-overview.md#ga8acd52cb973f1ce65afffb719fe4026d) | DNS规则配置。 |
| typedef size_t(\* [Rcp_OnDataReceiveCallbackFunc](remote-communication-overview.md#gadc4e28c213ddc694e3c0ec76296ef5c0)) (void \*usrObject, const char \*data) | 接收到响应正文时调用的回调函数（字符数据）。 |
| typedef size_t(\* [Rcp_OnBinaryReceiveCallbackFunc](remote-communication-overview.md#section1476912410533)) (void \*usrObject, [Rcp_Buffer](_rcp___buffer.md) \*buffer) | 接收到响应正文时调用的回调函数（二进制数据）。 |
| typedef void(\* [Rcp_OnProgressCallbackFunc](remote-communication-overview.md#gaaf74ce6d5578d28829955208318d3fbe)) (void \*usrObject, uint64_t totalSize, uint64_t transferredSize) | 请求/响应数据传输过程中调用的回调函数。 |
| typedef void(\* [Rcp_OnHeaderReceiveCallbackFunc](remote-communication-overview.md#gae90a801a6c386c246e5005eadfe7da0a)) (void \*usrObject, [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \*headers) | 收到所有请求时调用的回调。 |
| typedef void(\* [Rcp_OnVoidCallbackFunc](remote-communication-overview.md#ga3d6a448e8f0bdcc2b4e70fa6ca00d475)) (void \*usrObject) | 请求的DataEnd或Canceled事件回调的回调函数。 |
| typedef struct [Rcp_OnDataReceiveCallback](_rcp___on_data_receive_callback.md) [Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4) | 接收到数据时回调。[Rcp_EventsHandler](_rcp___events_handler.md)中的配置。 |
| typedef struct [Rcp_OnProgressCallback](_rcp___on_progress_callback.md) [Rcp_OnProgressCallback](remote-communication-overview.md#gabd25a25747d1c91772677f68ec8afc67) | 收发时回调配置，在[Rcp_EventsHandler](_rcp___events_handler.md)中配置。 |
| typedef struct [Rcp_OnHeaderReceiveCallback](_rcp___on_header_receive_callback.md) [Rcp_OnHeaderReceiveCallback](remote-communication-overview.md#gab23c23acd8c159dfbaf00e439a08caf4) | [Rcp_EventsHandler](_rcp___events_handler.md)中配置的接收到的header回调配置。 |
| typedef struct [Rcp_OnVoidCallback](_rcp___on_void_callback.md) [Rcp_OnVoidCallback](remote-communication-overview.md#gadda85b3a46176f92d45f30d97a78494f) | 在[Rcp_EventsHandler](_rcp___events_handler.md)中配置的数据结束或已取消事件的回调配置。 |
| typedef struct [Rcp_EventsHandler](_rcp___events_handler.md) [Rcp_EventsHandler](remote-communication-overview.md#ga7d9b30e24c4f42e2da0938c04977b6a4) | 监听不同HTTP事件的回调函数。 |
| typedef struct [Rcp_Timeout](_rcp___timeout.md) [Rcp_Timeout](remote-communication-overview.md#ga4e16d4d91f394ab2070adc42d07b16fa) | 请求的超时配置。 |
| typedef struct [Rcp_DnsOverHttps](_rcp___dns_over_https.md) [Rcp_DnsOverHttps](remote-communication-overview.md#ga514d31fc0e2abc3d0138226287c35aa4) | HTTPS上的DNS配置如果设置，则首选由DOH DNS服务器解析的地址。 |
| typedef enum [Rcp_PathPreference](remote-communication-overview.md#ga9498d24addbd529f258fd6faacfd9c67) [Rcp_PathPreference](remote-communication-overview.md#ga4f6c04d042df5e2835f1d771205aad24) | 请求路径首选项。 |
| typedef struct [Rcp_TransferConfiguration](_rcp___transfer_configuration.md) [Rcp_TransferConfiguration](remote-communication-overview.md#ga1b92400a50ef056d4490220cf2cefbda) | 传输配置。 |
| typedef struct [Rcp_InfoToCollect](_rcp___info_to_collect.md) [Rcp_InfoToCollect](remote-communication-overview.md#ga571eceac21f6acbf6fb846ac5a1abd55) | 指定要收集的请求处理事件。可以通过响应对象检查收集的事件。 |
| typedef struct [Rcp_TracingConfiguration](_rcp___tracing_configuration.md) [Rcp_TracingConfiguration](remote-communication-overview.md#ga8a0a1aa17cd22e2ac5389d55101fe4c5) | 请求追踪配置。 |
| typedef enum [Rcp_ProxyType](remote-communication-overview.md#gacfad61d189683cbc02c969a63e246ca1) [Rcp_ProxyType](remote-communication-overview.md#ga54cfc687bda5aafc6199dfe678e3a2c9) | 代理类型。用于区分不同的代理配置。 |
| typedef struct [Rcp_ProxyConfiguration](_rcp___proxy_configuration.md) [Rcp_ProxyConfiguration](remote-communication-overview.md#gabc9a05c4bd32b7293392423797fb8e73) | 代理配置。 |
| typedef struct [Rcp_DnsConfiguration](_rcp___dns_configuration.md) [Rcp_DnsConfiguration](remote-communication-overview.md#ga5f45694c1825bec6ceb5c7a8591d5127) | DNS解析配置。 |
| typedef struct [Rcp_Configuration](_rcp___configuration.md) [Rcp_Configuration](remote-communication-overview.md#ga4ecea20272b8fe673f842e5486ba463b) | 请求配置。 |
| typedef struct [Rcp_TransferRange](_rcp___transfer_range.md) [Rcp_TransferRange](remote-communication-overview.md#gaf0e1f4ea19d1c9efa13dc794c6c6590b) | HTTP传输范围。该设置将转换为HTTP Range标头。具有范围标头的HTTP请求要求服务器仅返回HTTP响应的一部分。 |
| typedef struct [Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) [Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) | 请求Cookie。 |
| typedef struct [Rcp_Request](_rcp___request.md) [Rcp_Request](remote-communication-overview.md#ga98dde966841135537e05053bf4da4d5b) | 网络请求。 |
| typedef struct [Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md) [Rcp_RequestCookieEntry](remote-communication-overview.md#gab2690d1fbefb9998606757527f1b7b15) | 描述请求的所有Cookie键值对。 |
| typedef enum [Rcp_StatusCode](remote-communication-overview.md#ga97929a5349f04300f50318f50393b93e) [Rcp_StatusCode](remote-communication-overview.md#gae926416f69908e790e9bc67bb1e2d1f3) | 请求响应的状态码。 |
| typedef enum [Rcp_DebugEvent](remote-communication-overview.md#gadff9eaa1b517bf01defd1273b2eeddbc) [Rcp_DebugEvent](remote-communication-overview.md#ga79f61404bcc66d914e298c5362d73d69) | 描述调试信息的事件类型。 |
| typedef struct [Rcp_DebugInfo](_rcp___debug_info.md) [Rcp_DebugInfo](remote-communication-overview.md#ga5738cb7a4a2768ecf909a22cfba77e0f) | 描述存储在[Rcp_Response](_rcp___response.md)中的调试信息的结构。 |
| typedef struct [Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651) [Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651) | 描述[Rcp_Response](_rcp___response.md)中Cookie属性的类型。 |
| typedef struct [Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) [Rcp_CookieAttributeEntry](remote-communication-overview.md#gaaff95756175ea20a41b1134c6aefb45e) | 响应Cookie属性条目。 |
| typedef struct [Rcp_ResponseCookies](_rcp___response_cookies.md) [Rcp_ResponseCookies](remote-communication-overview.md#ga71bcf6497f4d94dc7bbc50adcfee081f) | 响应Cookie。 |
| typedef struct [Rcp_TimeInfo](_rcp___time_info.md) [Rcp_TimeInfo](remote-communication-overview.md#ga0ca30b26b3aeba0a436ac9bbd41c484b) | 响应计时信息。 |
| typedef struct [Rcp_Response](_rcp___response.md) [Rcp_Response](remote-communication-overview.md#gaefca0869b44c6d31f91db0b3476f7863) | 网络请求的响应。 |
| typedef void(\* [Rcp_ResponseCallback](remote-communication-overview.md#ga9403920c5b3bbe62d14816c693f5e024)) (void \*usrCtx, [Rcp_Response](_rcp___response.md) \*response, uint32_t errCode) | 响应回调函数指针。 |
| typedef struct [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) [Rcp_ResponseCallbackObject](remote-communication-overview.md#ga815137188d22749aff74afef7387860a) | 响应回调结构体。 |
| typedef struct [Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b) [Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b) | 与[Rcp_Interceptor](_rcp___interceptor.md)关联的异步处理器。 |
| typedef struct [Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea) [Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea) | 与[Rcp_SyncInterceptor](_rcp___sync_interceptor.md)关联的同步处理器。 |
| typedef struct [Rcp_Interceptor](_rcp___interceptor.md) [Rcp_Interceptor](remote-communication-overview.md#ga574aa47231df9c57b58c3aff0736c5e5) | 异步拦截器。 |
| typedef struct [Rcp_SyncInterceptor](_rcp___sync_interceptor.md) [Rcp_SyncInterceptor](remote-communication-overview.md#ga43a43cc8e864121ada235f484ffefece) | 同步拦截器。 |
| typedef struct [Rcp_InterceptorArray](_rcp___interceptor_array.md) [Rcp_InterceptorArray](remote-communication-overview.md#ga58ca95fc666a9a5694e92da1ce9b5c0b) | 异步拦截器数组。 |
| typedef struct [Rcp_SyncInterceptorArray](_rcp___sync_interceptor_array.md) [Rcp_SyncInterceptorArray](remote-communication-overview.md#ga8612d3521508093ed36be72b7f5cb373) | 同步拦截器数组。 |
| typedef enum [Rcp_SessionType](remote-communication-overview.md#ga4fa3aa6821b16425c260d837deace956) [Rcp_SessionType](remote-communication-overview.md#ga5254a5bead7a2562f9593d33018f460c) | 会话类型。 |
| typedef struct [Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) [Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) | 会话。 |
| typedef struct [Rcp_SessionListener](_rcp___session_listener.md) [Rcp_SessionListener](remote-communication-overview.md#ga43cd805167e33b051ccbe940d75f5966) | 关闭或取消会话事件的回调函数。 |
| typedef struct [Rcp_ConnectionConfiguration](_rcp___connection_configuration.md) [Rcp_ConnectionConfiguration](remote-communication-overview.md#gac814a198390d0e7a094b241542c9139d) | 连接配置。 |
| typedef struct [Rcp_SessionConfiguration](_rcp___session_configuration.md) [Rcp_SessionConfiguration](remote-communication-overview.md#ga2d8aab48bdb45313f589dbd8ec00e36c) | 会话配置。 |
| typedef struct [Rcp_OnBinaryReceiveCallback](_rcp___on_binary_receive_callback.md) [Rcp_OnBinaryReceiveCallback](remote-communication-overview.md#section118171139416) | 接收到响应的二进制数据时的回调。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_FormValueType](remote-communication-overview.md#ga9d851389347a39bd4bb849ac31cfa478) {  RCP_FORM_VALUE_TYPE_INT32, RCP_FORM_VALUE_TYPE_INT64, RCP_FORM_VALUE_TYPE_BOOL, RCP_FORM_VALUE_TYPE_STRING,  RCP_FORM_VALUE_TYPE_DOUBLE  } | 表单值类型。 |
| [Rcp_ContentOrPathOrCallbackType](remote-communication-overview.md#gaa5a592f4e68a1dd43f5f41e95199a5e4) { RCP_FILE_VALUE_TYPE_CONTENT, RCP_FILE_VALUE_TYPE_PATH, RCP_FILE_VALUE_TYPE_CALLBACK } | 回调的内容、路径或类型。用于区分[Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md)中使用的数据。 |
| [Rcp_MultipartValueType](remote-communication-overview.md#ga76d003b4f9a244c9d11def4128ceeda8) { RCP_TYPE_FORM_FIELD_VALUE, RCP_TYPE_FORM_FIELD_FILE_VALUE } | 多部分值类型。用于区分[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)中使用的数据。 |
| [Rcp_ContentType](remote-communication-overview.md#ga05daeab5ad8d265834b4a1b4e61cd8fa) { RCP_CONTENT_TYPE_STRING, RCP_CONTENT_TYPE_FORM, RCP_CONTENT_TYPE_MULTIPARTFORM, RCP_CONTENT_TYPE_GETCALLBACK } | 内容类型。用于区分[Rcp_RequestContent](_rcp___request_content.md)中使用的数据。 |
| [Rcp_AuthenticationType](remote-communication-overview.md#gaa1b9ec2bd61b2c95492f45eb0a447bff) { RCP_AUTHENTICATION_AUTO, RCP_AUTHENTICATION_BASIC, RCP_AUTHENTICATION_NTLM, RCP_AUTHENTICATION_DIGEST } | 枚举类型。服务器的身份验证类型。如果未设置，请与服务器协商。 |
| [Rcp_ExclusionsValueType](remote-communication-overview.md#ga1f5ed8748d80bca8e803ea26d63d1ecf) { RCP_EXCLUSION_USE_URL_ARRAY, RCP_EXCLUSION_USE_CALLBACK } | 代理排除中使用的数据类型，用于区分[Rcp_Exclusions](_rcp___exclusions.md)中使用的数据。 |
| [Rcp_CertType](remote-communication-overview.md#ga4f79c1d41b9c586d99f1c22ed81b9aee) { RCP_CERT_PEM, RCP_CERT_DER, RCP_CERT_P12 } | 客户端证书类型。 |
| [Rcp_RemoteValidationType](remote-communication-overview.md#gaf9356aea6a8c2e447efe3cf7fa889b87) { RCP_REMOTE_VALIDATION_SYSTEM, RCP_REMOTE_VALIDATION_SKIP, RCP_REMOTE_VALIDATION_CERTIFICATE_AUTHORITY } | 远程验证类型。 |
| [Rcp_ProxyTunnelMode](remote-communication-overview.md#ga7ae11929cb19cd85be3dd97e712e2ac6) { RCP_PROXY_TUNNEL_AUTO, RCP_PROXY_TUNNEL_ALWAYS } | 用于控制何时创建代理隧道。 隧道或隧道传输意味着向代理发送HTTP CONNECT请求，要求它连接到特定端口号上的远程主机，然后流量只是通过代理。“auto”表示为HTTPS创建隧道，而不是为HTTP创建隧道。“always”表示始终创建隧道。 |
| [Rcp_DnsRuleType](remote-communication-overview.md#ga995c92778c5b31c9b4b586c737cfdd3c) { RCP_DNS_RULE_DNS_SERVERS, RCP_DNS_RULE_STATIC, RCP_DNS_RULE_DYNAMIC } | DNS规则类型。用于区分[Rcp_DnsRule](_rcp___dns_rule.md)中使用的dns规则类型。 |
| [Rcp_PathPreference](remote-communication-overview.md#ga9498d24addbd529f258fd6faacfd9c67) { RCP_PATH_PREFERENCE_AUTO, RCP_PATH_PREFERENCE_WIFI, RCP_PATH_PREFERENCE_CELLULAR } | 请求路径首选项。 |
| [Rcp_ProxyType](remote-communication-overview.md#gacfad61d189683cbc02c969a63e246ca1) { RCP_PROXY_SYSTEM, RCP_PROXY_CUSTOM, RCP_PROXY_NO_PROXY } | 代理类型。用于区分不同的代理配置。 |
| [Rcp_StatusCode](remote-communication-overview.md#ga97929a5349f04300f50318f50393b93e) {  RCP_NONE = 0, RCP_OK = 200, RCP_CREATED, RCP_ACCEPTED,  RCP_NOT_AUTHORITATIVE, RCP_NO_CONTENT, RCP_RESET, RCP_PARTIAL,  RCP_MULTI_CHOICE = 300, RCP_MOVED_PERMANENTLY, RCP_MOVED_TEMPORARILY, RCP_SEE_OTHER,  RCP_NOT_MODIFIED, RCP_USE_PROXY, RCP_BAD_REQUEST = 400, RCP_UNAUTHORIZED,  RCP_PAYMENT_REQUIRED, RCP_FORBIDDEN, RCP_NOT_FOUND, RCP_BAD_METHOD,  RCP_NOT_ACCEPTABLE, RCP_PROXY_AUTH, RCP_CLIENT_TIMEOUT, RCP_CONFLICT,  RCP_GONE, RCP_LENGTH_REQUIRED, RCP_PRECON_FAILED, RCP_ENTITY_TOO_LARGE,  RCP_REQ_TOO_LONG, RCP_UNSUPPORTED_TYPE, RCP_INTERNAL_ERROR = 500, RCP_NOT_IMPLEMENTED,  RCP_BAD_GATEWAY, RCP_UNAVAILABLE, RCP_GATEWAY_TIMEOUT, RCP_VERSION  } | 请求响应的状态码。 |
| [Rcp_DebugEvent](remote-communication-overview.md#gadff9eaa1b517bf01defd1273b2eeddbc) {  RCP_DEBUG_EVENT_TEXT, RCP_DEBUG_EVENT_HEADER_IN, RCP_DEBUG_EVENT_HEADER_OUT, RCP_DEBUG_EVENT_DATA_IN,  RCP_DEBUG_EVENT_DATA_OUT, RCP_DEBUG_EVENT_SSL_DATA_IN, RCP_DEBUG_EVENT_SSL_DATA_OUT  } | 描述调试信息的事件类型。 |
| [Rcp_SessionType](remote-communication-overview.md#ga4fa3aa6821b16425c260d837deace956) { RCP_SESSION_TYPE_HTTP = 0, RCP_SESSION_TYPE_MAX = 100 } | 会话类型。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) \* [HMS_Rcp_CreateForm](remote-communication-overview.md#gaf46149196c94385e7d8af6c17d1cfab0) (void) | 创建一个简单表单。 |
| void [HMS_Rcp_DestroyForm](remote-communication-overview.md#ga871fb9f3865c854e38594871b8e65b86) ([Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) \*form) | 销毁一个简单表单。 |
| uint32_t [HMS_Rcp_SetFormValue](remote-communication-overview.md#ga58aba2b2c4bb1bf93aef474c4427638f) ([Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) \*form, const char \*key, const [Rcp_FormFieldValue](_rcp___form_field_value.md) \*value) | 设置简单表单的键值对。 |
| [Rcp_FormFieldValue](_rcp___form_field_value.md) \* [HMS_Rcp_GetFormValue](remote-communication-overview.md#ga1b8e250780190403f0a0d63ab0604017) ([Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) \*form, const char \*key) | 通过键获取一个简单表单的对应值。 |
| [Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) \* [HMS_Rcp_CreateMultipartForm](remote-communication-overview.md#ga2d3c7ad8cd5d670bb4c40b400da52a63) (void) | 创建一个多部分表单。 |
| void [HMS_Rcp_DestroyMultipartForm](remote-communication-overview.md#ga449c4206aec628b1a0a4a2b9b7aafd53) ([Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) \*multipartForm) | 销毁一个多部分表单。 |
| uint32_t [HMS_Rcp_SetMultipartFormValue](remote-communication-overview.md#ga5148d54bff9d344085c3baa72918dbe9) ([Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) \*multipartForm, const char \*key, const [Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md) \*value) | 设置多部分表单的键值对。 |
| [Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md) \* [HMS_Rcp_GetMultipartFormValue](remote-communication-overview.md#ga22d2c7c599edf491eabf84d1eeaee533) ([Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) \*multipartForm, const char \*key) | 通过键获取多部分表单的值。 |
| [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \* [HMS_Rcp_CreateHeaders](remote-communication-overview.md#gab797b6fcc146d8b181fb138d424c4800) (void) | 为请求或响应创建标头。 |
| void [HMS_Rcp_DestroyHeaders](remote-communication-overview.md#gaee22e11cc947ae599214df9e84a59ae5) ([Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \*headers) | 销毁请求或响应的标头。 |
| uint32_t [HMS_Rcp_SetHeaderValue](remote-communication-overview.md#gafb04d92353985e2f4f9f6c2950019068) ([Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \*headers, const char \*name, const char \*value) | 设置请求或响应头的键值对。 |
| [Rcp_HeaderValue](_rcp___header_value.md) \* [HMS_Rcp_GetHeaderValue](remote-communication-overview.md#ga9c8f0d455b76b21dce29e7d425c31da3) ([Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \*headers, const char \*name) | 通过键获取请求或响应头的值。 |
| [Rcp_HeaderEntry](_rcp___header_entry.md) \* [HMS_Rcp_GetHeaderEntries](remote-communication-overview.md#ga94edbbabc6b1b76d0e0f729ca618458a) ([Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \*headers) | 获取请求或响应头的所有键值对。 |
| void [HMS_Rcp_DestroyHeaderEntries](remote-communication-overview.md#gabd8ecd09483ea431cd32cc7218a4ed27) ([Rcp_HeaderEntry](_rcp___header_entry.md) \*headerEntry) | 销毁[HMS_Rcp_GetHeaderEntries](remote-communication-overview.md#ga94edbbabc6b1b76d0e0f729ca618458a)中获取的所有键值对。 |
| [Rcp_Request](_rcp___request.md) \* [HMS_Rcp_CreateRequest](remote-communication-overview.md#ga63b1b532e9b37754281c6bdfdf198597) (const char \*url) | 创建请求。 |
| void [HMS_Rcp_DestroyRequest](remote-communication-overview.md#gae2eb219a9afd7ace912e071775058aa2) ([Rcp_Request](_rcp___request.md) \*request) | 销毁请求。 |
| [Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \* [HMS_Rcp_CreateRequestCookies](remote-communication-overview.md#gadb2b6465c6c1966d7983f57dda8582fc) (void) | 创建空的请求Cookie。 |
| void [HMS_Rcp_DestroyRequestCookies](remote-communication-overview.md#gaca5c542e4cb61a95d3fbd31ebc07d4d0) ([Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \*cookies) | 销毁请求Cookie。 |
| uint32_t [HMS_Rcp_SetRequestCookieValue](remote-communication-overview.md#ga27ca41ecf30e0f3a2d10fad61494130a) ([Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \*cookies, const char \*name, const char \*value) | 设置请求Cookie。 |
| char \* [HMS_Rcp_GetRequestCookieValue](remote-communication-overview.md#ga43a79371dfb3ff211321d1c18d4864b2) ([Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \*cookies, const char \*name) | 通过名称获取请求Cookie的值。 |
| [Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md) \* [HMS_Rcp_GetRequestCookieEntries](remote-communication-overview.md#ga5980d5baff59f1902ff009e557ae9756) ([Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \*cookies) | 获取请求Cookie中的所有键值对。 |
| void [HMS_Rcp_DestroyRequestCookieEntries](remote-communication-overview.md#ga4a75fce3b4d0b690eef330836977da14) ([Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md) \*cookieEntry) | 销毁从[HMS_Rcp_GetRequestCookieValue](remote-communication-overview.md#ga43a79371dfb3ff211321d1c18d4864b2)获取的所有与请求Cookie相关的键值对。 |
| const char \* [HMS_Rcp_GetResponseCookieAttrValue](remote-communication-overview.md#ga6538a77ca1dcabe15bb2891f941c377e) ([Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651) \*cookieAttributes, const char \*name) | 通过名称获取Cookie属性的值。 |
| [Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) \* [HMS_Rcp_GetResponseCookieAttrEntries](remote-communication-overview.md#ga8304b7906b7e81b7135a50d77d6eaf48) ([Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651) \*cookieAttributes) | 在[Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651)中获取所有响应Cookie属性。 |
| void [HMS_Rcp_DestroyResponseCookieAttrEntries](remote-communication-overview.md#ga83afc8703c589133bf3768e631157413) ([Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) \*entries) | 销毁响应Cookie属性。 |
| uint32_t [HMS_Rcp_CallNextRequestHandler](remote-communication-overview.md#gaa12f2da13b0aa095b7c6ae5e195c1536) ([Rcp_Request](_rcp___request.md) \*request, const [Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b) \*next, const [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) \*responseCallback) | 在拦截器[Rcp_Interceptor](_rcp___interceptor.md)的函数中可以调用下一个拦截器或defaultHandler。 |
| [Rcp_Response](_rcp___response.md) \* [HMS_Rcp_CallNextSyncRequestHandler](remote-communication-overview.md#ga2a4e9df33b7f4c146e6fb1ddc46dc84f) ([Rcp_Request](_rcp___request.md) \*request, const [Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea) \*next, uint32_t \*errCode) | 在拦截器[Rcp_SyncInterceptor](_rcp___sync_interceptor.md)的函数中可以调用下一个拦截器或默认处理器。 |
| [Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \* [HMS_Rcp_CreateSession](remote-communication-overview.md#gafc04f552e9d6b90d9d73abbc9535766e) (const [Rcp_SessionConfiguration](_rcp___session_configuration.md) \*configuration, uint32_t \*errCode) | 创建会话。 |
| const char \* [HMS_Rcp_GetSessionId](remote-communication-overview.md#ga10f2bd857b521b631838b9e2428925c3) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session) | 获取会话ID。 |
| const [Rcp_SessionConfiguration](_rcp___session_configuration.md) \* [HMS_Rcp_GetSessionConfiguration](remote-communication-overview.md#ga990339ef86baed18b48fe3ef10031388) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session) | 获取会话配置。 |
| [Rcp_Response](_rcp___response.md) \* [HMS_Rcp_FetchSync](remote-communication-overview.md#ga48a83535a4658e9872ded4b0dd8c812f) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, [Rcp_Request](_rcp___request.md) \*request, uint32_t \*errCode) | 发送同步请求并获取响应。 |
| uint32_t [HMS_Rcp_Fetch](remote-communication-overview.md#ga7ea546b69b9ea60ea4716ee64e8b04cb) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, [Rcp_Request](_rcp___request.md) \*request, const [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) \*responseCallback) | 发送异步请求并获取响应。 |
| uint32_t [HMS_Rcp_CancelRequest](remote-communication-overview.md#gae7974f60c9b17a16e853befd391b7f81) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, const [Rcp_Request](_rcp___request.md) \*request) | 取消一个请求。 |
| uint32_t [HMS_Rcp_CancelSession](remote-communication-overview.md#ga4ef7303528c1ce13cf5f1267c0650221) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session) | 取消会话。 |
| uint32_t [HMS_Rcp_CloseSession](remote-communication-overview.md#gaf659dbbb59360b9c587fb4081b52dd14) ([Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*\*session) | 关闭会话。 |
| uint32_t [HMS_Rcp_SetRequestOnBinaryDataRecvCallback](remote-communication-overview.md#section207321113884) ([Rcp_Request](remote-communication-overview.md#ga98dde966841135537e05053bf4da4d5b) \*request, [Rcp_OnBinaryReceiveCallback](remote-communication-overview.md#section118171139416) onBinaryReceiveCallback) | 为请求设置二进制数据接收回调函数。其回调点与[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)一致。设置后其回调函数会替换在[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)，功能上能够涵盖[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)的字符数据接收获取功能。 |

## 宏定义说明

支持设备PhonePC/2in1TabletTVWearable

### RCP_HOST_MAX_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_HOST_MAX_LEN   256
```

**描述**

主机名的最大长度。

**起始版本：** 5.0.0(12)

### RCP_IP_MAX_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_IP_MAX_LEN   40
```

**描述**

IP地址的最大长度。

**起始版本：** 5.0.0(12)

### RCP_MAX_CONTENT_TYPE_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_MAX_CONTENT_TYPE_LEN   64
```

**描述**

内容类型最大长度。

**起始版本：** 5.0.0(12)

### RCP_MAX_FILENAME_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_MAX_FILENAME_LEN   128
```

**描述**

文件名最大长度。

**起始版本：** 5.0.0(12)

### RCP_MAX_PATH_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_MAX_PATH_LEN   128
```

**描述**

路径的最大长度。

**起始版本：** 5.0.0(12)

### RCP_MAX_REQUEST_ID_LEN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_MAX_REQUEST_ID_LEN   32
```

**描述**

请求ID的最大长度。

**起始版本：** 5.0.0(12)

### RCP_METHOD_DELETE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_DELETE   "DELETE"
```

**描述**

HTTP delete方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_GET

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_GET   "GET"
```

**描述**

HTTP get方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_HEAD

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_HEAD   "HEAD"
```

**描述**

HTTP head方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_OPTIONS

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_OPTIONS   "OPTIONS"
```

**描述**

HTTP options方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_PATCH

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_PATCH   "PATCH"
```

**描述**

HTTP patch方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_POST

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_POST   "POST"
```

**描述**

HTTP post方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_PUT

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_PUT   "PUT"
```

**描述**

HTTP put方法。

**起始版本：** 5.0.0(12)

### RCP_METHOD_TRACE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define RCP_METHOD_TRACE   "TRACE"
```

**描述**

HTTP trace方法。

**起始版本：** 5.0.0(12)

## 类型定义说明

支持设备PhonePC/2in1TabletTVWearable

### Rcp_AuthenticationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_AuthenticationType Rcp_AuthenticationType
```

**描述**

枚举类型。服务器的身份验证类型。如果未设置，请与服务器协商。

**起始版本：** 5.0.0(12)

### Rcp_Buffer

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Buffer Rcp_Buffer
```

**描述**

文本存储结构。

**起始版本：** 5.0.0(12)

### Rcp_CertificateAuthority

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_CertificateAuthority Rcp_CertificateAuthority
```

**描述**

用于验证远程服务器标识的证书颁发机构（CA）。

**起始版本：** 5.0.0(12)

### Rcp_CertType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_CertType Rcp_CertType
```

**描述**

客户端证书类型。

**起始版本：** 5.0.0(12)

### Rcp_ClientCertificate

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ClientCertificate Rcp_ClientCertificate
```

**描述**

发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。

**起始版本：** 5.0.0(12)

### Rcp_Configuration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Configuration Rcp_Configuration
```

**描述**

请求配置。

**起始版本：** 5.0.0(12)

### Rcp_ConnectionConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ConnectionConfiguration Rcp_ConnectionConfiguration
```

**描述**

连接配置。

**起始版本：** 5.0.0(12)

### Rcp_ContentOrPathOrCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ContentOrPathOrCallback Rcp_ContentOrPathOrCallback
```

**描述**

[Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)中使用的简单表单数据字段值。

**起始版本：** 5.0.0(12)

### Rcp_ContentOrPathOrCallbackType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_ContentOrPathOrCallbackType Rcp_ContentOrPathOrCallbackType
```

**描述**

回调的内容、路径或类型。用于区分[Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md)中使用的数据。

**起始版本：** 5.0.0(12)

### Rcp_ContentType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_ContentType Rcp_ContentType
```

**描述**

内容类型。用于区分[Rcp_RequestContent](_rcp___request_content.md)中使用的数据。

**起始版本：** 5.0.0(12)

### Rcp_CookieAttributeEntry

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_CookieAttributeEntry Rcp_CookieAttributeEntry
```

**描述**

响应Cookie属性条目。

**起始版本：** 5.0.0(12)

### Rcp_CookieAttributes

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_CookieAttributes Rcp_CookieAttributes
```

**描述**

描述[Rcp_Response](_rcp___response.md)中Cookie属性的类型。

**起始版本：** 5.0.0(12)

### Rcp_Credential

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Credential Rcp_Credential
```

**描述**

凭据。按需设置，某些服务器或代理服务器需要用户名密码。

**起始版本：** 5.0.0(12)

### Rcp_DebugEvent

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_DebugEvent Rcp_DebugEvent
```

**描述**

描述调试信息的事件类型。

**起始版本：** 5.0.0(12)

### Rcp_DebugInfo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_DebugInfo Rcp_DebugInfo
```

**描述**

描述存储在[Rcp_Response](_rcp___response.md)中的调试信息的结构。

**起始版本：** 5.0.0(12)

### Rcp_DnsConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_DnsConfiguration Rcp_DnsConfiguration
```

**描述**

DNS解析配置。

**起始版本：** 5.0.0(12)

### Rcp_DnsOverHttps

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_DnsOverHttps Rcp_DnsOverHttps
```

**描述**

如果设置了HTTPS上的DNS配置，则首选由DOH DNS服务器解析的地址。

**起始版本：** 5.0.0(12)

### Rcp_DnsRule

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_DnsRule Rcp_DnsRule
```

**描述**

DNS规则配置。

**起始版本：** 5.0.0(12)

### Rcp_DnsRuleType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_DnsRuleType Rcp_DnsRuleType
```

**描述**

DNS规则类型。用于区分[Rcp_DnsRule](_rcp___dns_rule.md)中使用的dns规则类型。

**起始版本：** 5.0.0(12)

### Rcp_DnsServers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_DnsServers Rcp_DnsServers
```

**描述**

DNS服务器。[Rcp_DnsConfiguration.dnsRules](_rcp___dns_configuration.md#ab09aacb68c682d9beea100cae481eaa4)中的类型之一。

**起始版本：** 5.0.0(12)

### Rcp_DynamicDnsRuleFunction

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef Rcp_IpAddress*(* Rcp_DynamicDnsRuleFunction) (const char *host, uint16_t port)
```

**描述**

一个可以根据主机名和端口直接返回IP地址的函数。用于动态DNS解析。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| host | 主机名称。 |
| port | 端口号。 |

**返回：**

Rcp_IpAddress\* 指向[Rcp_IpAddress](_rcp___ip_address.md)的指针。基于主机名和端口的IP地址。

### Rcp_EventsHandler

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_EventsHandler Rcp_EventsHandler
```

**描述**

监听不同HTTP事件的回调函数。

**起始版本：** 5.0.0(12)

### Rcp_ExclusionFunction

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef bool(* Rcp_ExclusionFunction) (const char *url)
```

**描述**

判断host是否使用代理的函数指针。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| url | 请求的URL。 |

**返回：**

bool 返回是否使用代理。

### Rcp_Exclusions

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Exclusions Rcp_Exclusions
```

**描述**

代理配置中用于过滤不使用代理的URLs。

如果[Rcp_Request.url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7)匹配[Rcp_Exclusions](_rcp___exclusions.md)规则，则[Rcp_Request](_rcp___request.md)不会使用代理。

**起始版本：** 5.0.0(12)

### Rcp_ExclusionsValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_ExclusionsValueType Rcp_ExclusionsValueType
```

**描述**

代理排除中使用的数据类型。用于区分[Rcp_Exclusions](_rcp___exclusions.md)中使用的数据。

**起始版本：** 5.0.0(12)

### Rcp_Form

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Form Rcp_Form
```

**描述**

简单表单。

**起始版本：** 5.0.0(12)

### Rcp_FormFieldFileValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_FormFieldFileValue Rcp_FormFieldFileValue
```

**描述**

表单字段文件值。

**起始版本：** 5.0.0(12)

### Rcp_FormFieldValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_FormFieldValue Rcp_FormFieldValue
```

**描述**

简单表单数据字段值，参见[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)和[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。

**起始版本：** 5.0.0(12)

### Rcp_FormValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_FormValueType Rcp_FormValueType
```

**描述**

表单值类型。

**起始版本：** 5.0.0(12)

### Rcp_GetDataCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef int(* Rcp_GetDataCallback) (char *out, uint32_t size)
```

**描述**

通过回调函数获取数据。当API需要将数据的下一部分发送到服务器时，将调用此回调。

该回调可能使用在[Rcp_FormFieldFileValue.contentOrPathOrCb](_rcp___form_field_file_value.md#ae23c275b9e2f237b5e4492f998a7e7e4)和[Rcp_RequestContent](_rcp___request_content.md)中。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| out | 输出的数据 |
| size | 数据大小 |

**返回：**

int 返回值为-1表示错误，返回值0表示停止传输。

### Rcp_HeaderEntry

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_HeaderEntry Rcp_HeaderEntry
```

**描述**

请求或响应的标头的所有键值对。

**起始版本：** 5.0.0(12)

### Rcp_Headers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Headers Rcp_Headers
```

**描述**

请求或响应的标头。

**起始版本：** 5.0.0(12)

### Rcp_HeaderValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_HeaderValue Rcp_HeaderValue
```

**描述**

请求或响应的标头映射的值类型。

**起始版本：** 5.0.0(12)

### Rcp_InfoToCollect

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_InfoToCollect Rcp_InfoToCollect
```

**描述**

指定要收集的请求处理事件。可以通过响应对象检查收集的事件。

**起始版本：** 5.0.0(12)

### Rcp_Interceptor

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Interceptor Rcp_Interceptor
```

**描述**

异步拦截器。

**起始版本：** 5.0.0(12)

### Rcp_InterceptorArray

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_InterceptorArray Rcp_InterceptorArray
```

**描述**

异步拦截器数组。

**起始版本：** 5.0.0(12)

### Rcp_IpAddress

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_IpAddress Rcp_IpAddress
```

**描述**

指定静态DNS规则使用的IP地址组。用于[Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md)。

**起始版本：** 5.0.0(12)

### Rcp_IpAndPort

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_IpAndPort Rcp_IpAndPort
```

**描述**

该接口用在[Rcp_DnsServers](_rcp___dns_servers.md)中，表示一个DNS服务器的地址和端口。

**起始版本：** 5.0.0(12)

### Rcp_MultipartForm

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_MultipartForm Rcp_MultipartForm
```

**描述**

多部分表单。

**起始版本：** 5.0.0(12)

### Rcp_MultipartFormFieldValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_MultipartFormFieldValue Rcp_MultipartFormFieldValue
```

**描述**

多部分表单域值，在[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)中使用。

**起始版本：** 5.0.0(12)

### Rcp_MultipartValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_MultipartValueType Rcp_MultipartValueType
```

**描述**

多部分值类型。用于区分[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)中使用的数据。

**起始版本：** 5.0.0(12)

### Rcp_OnDataReceiveCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_OnDataReceiveCallback Rcp_OnDataReceiveCallback
```

**描述**

接收到数据时回调。[Rcp_EventsHandler](_rcp___events_handler.md)中的配置。

**起始版本：** 5.0.0(12)

### Rcp_OnDataReceiveCallbackFunc

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef size_t(* Rcp_OnDataReceiveCallbackFunc) (void *usrObject, const char *data)
```

**描述**

接收到响应正文时调用的回调函数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrObject | 用户定义的对象。 |
| data | 响应体。 |

**返回：**

size_t 响应体的长度。

### Rcp_OnBinaryReceiveCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_OnBinaryReceiveCallback Rcp_OnBinaryReceiveCallback
```

**描述**

响应的二进制数据接收回调函数。

**起始版本：**5.0.1(13)

### Rcp_OnBinaryReceiveCallbackFunc

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. typedef size_t(* Rcp_OnBinaryReceiveCallbackFunc) (void *usrObject, Rcp_Buffer *buffer)
```

**描述**

接收到响应正文时调用的二进制回调函数。其回调点与[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)一致。设置后其回调函数会替换在[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)，功能上能够涵盖[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)的字符数据接收获取功能。

**起始版本：**5.0.1(13)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrObject | 用户定义的对象。 |
| buffer | 响应体的二进制数据。 |

**返回：**

size_t 响应体二进制数据的长度。

### Rcp_OnHeaderReceiveCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_OnHeaderReceiveCallback Rcp_OnHeaderReceiveCallback
```

**描述**

[Rcp_EventsHandler](_rcp___events_handler.md)中配置的接收到的header的回调配置。

**起始版本：** 5.0.0(12)

### Rcp_OnHeaderReceiveCallbackFunc

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void(* Rcp_OnHeaderReceiveCallbackFunc) (void *usrObject, Rcp_Headers *headers)
```

**描述**

收到所有请求时调用的回调。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrObject | 用户定义的对象。 |
| headers | 接收到的请求头，指向[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。 |

### Rcp_OnProgressCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_OnProgressCallback Rcp_OnProgressCallback
```

**描述**

收发时回调配置，在[Rcp_EventsHandler](_rcp___events_handler.md)中配置。

**起始版本：** 5.0.0(12)

### Rcp_OnProgressCallbackFunc

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(* Rcp_OnProgressCallbackFunc) (void *usrObject, uint64_t totalSize, uint64_t transferredSize)
```

**描述**

请求/响应数据传输过程中调用的回调函数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrObject | 用户定义的对象。 |
| totalSize | 数据总大小。 |
| transferredSize | 已传输的数据大小。 |

### Rcp_OnVoidCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_OnVoidCallback Rcp_OnVoidCallback
```

**描述**

在[Rcp_EventsHandler](_rcp___events_handler.md)中配置的数据结束或已取消事件的回调配置。

**起始版本：** 5.0.0(12)

### Rcp_OnVoidCallbackFunc

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void(* Rcp_OnVoidCallbackFunc) (void *usrObject)
```

**描述**

请求的DataEnd或Canceled事件回调的回调函数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrObject | 用户定义的对象。 |

### Rcp_PathPreference

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_PathPreference Rcp_PathPreference
```

**描述**

请求路径首选项。

调用者的建议，最终由系统决定使用哪个路径。

**起始版本：** 5.0.0(12)

### Rcp_ProxyConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ProxyConfiguration Rcp_ProxyConfiguration
```

**描述**

代理配置。

**起始版本：** 5.0.0(12)

### Rcp_ProxyTunnelMode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_ProxyTunnelMode Rcp_ProxyTunnelMode
```

**描述**

用于控制何时创建代理隧道。 隧道或隧道传输意味着向代理发送HTTP CONNECT请求，要求它连接到特定端口号上的远程主机，然后流量只是通过代理。'auto'表示为HTTPS创建隧道，而不是为HTTP创建隧道。“always”表示始终创建隧道。

**起始版本：** 5.0.0(12)

### Rcp_ProxyType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_ProxyType Rcp_ProxyType
```

**描述**

代理类型。用于区分不同的代理配置。

**起始版本：** 5.0.0(12)

### Rcp_RemoteValidationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_RemoteValidationType Rcp_RemoteValidationType
```

**描述**

远程验证类型。

用于区分验证远程服务器身份的CA，在[Rcp_SecurityConfiguration](_rcp___security_configuration.md)中描述。

**起始版本：** 5.0.0(12)

### Rcp_Request

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Request Rcp_Request
```

**描述**

网络请求。

**起始版本：** 5.0.0(12)

### Rcp_RequestContent

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_RequestContent Rcp_RequestContent
```

**描述**

请求的内容。

**起始版本：** 5.0.0(12)

### Rcp_RequestCookieEntry

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_RequestCookieEntry Rcp_RequestCookieEntry
```

**描述**

描述请求的所有Cookie键值对。

**起始版本：** 5.0.0(12)

### Rcp_RequestCookies

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_RequestCookies Rcp_RequestCookies
```

**描述**

请求Cookie。

允许你在一个对象中指定你需要的所有Cookies，例如：{'name1'：'value1'，'name2'：'value2'}。

**起始版本：** 5.0.0(12)

### Rcp_RequestHandler

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_RequestHandler Rcp_RequestHandler
```

**描述**

与[Rcp_Interceptor](_rcp___interceptor.md)关联的异步处理器。

**起始版本：** 5.0.0(12)

### Rcp_Response

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Response Rcp_Response
```

**描述**

网络请求的响应。

**起始版本：** 5.0.0(12)

### Rcp_ResponseCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(* Rcp_ResponseCallback) (void *usrCtx, Rcp_Response *response, uint32_t errCode)
```

**描述**

响应回调函数指针。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| usrCtx | 用户上下文。 |
| response | 请求所生成的响应。指向[Rcp_Response](_rcp___response.md)的指针。 |
| errCode | [out] 表示常见的错误代码。  0 - 成功。  1007900001 - 不支持的协议。  1007900003 - URL使用了错误/非法的格式或缺少URL。  1007900005 - 无法解析代理名称。  1007900006 - 无法解析主机名。  1007900007 - 无法连接到服务器。  1007900008 - 异常的服务器回复。  1007900009 - 对远程资源的访问被拒绝。  1007900016 - HTTP2框架层中的错误。  1007900018 - 已传输部分文件。  1007900025 - 上载失败。  1007900026 - 无法从文件/应用程序中打开/读取本地数据。  1007900027 - 内存不足。  1007900028 - 已达到超时。  1007900047 - 重定向数达到最大数量。  1007900052 - 服务器没有返回任何内容（没有标头，没有数据）。  1007900055 - 向对等方发送数据失败。  1007900056 - 从对等方接收数据时失败。  1007900058 - 本地SSL证书有问题。  1007900059 - 无法使用指定的SSL密钥。  1007900060 - SSL对等证书或SSH远程密钥不正常。  1007900061 - 无法识别或错误的HTTP内容或传输编码。  1007900063 - 超过了最大文件大小。  1007900070 - 磁盘已满或分配超出。  1007900073 - 远程文件已存在。  1007900077 - SSL CA证书有问题 (路径？ 访问权限？)。  1007900078 - 找不到远程文件。  1007900992 - 请求已取消。  1007900993 - 会话已关闭或无效。  1007900094 - 身份验证函数返回了错误。  1007900995 - 获取系统代理失败。  1007900996 - 代理类型不受支持。  1007900997 - 无效的内容类型。  1007900998 - 方法不受支持。  1007900999 - 内部错误。  Others - 1007900000 + CURL_ERROR_CODE。 更多常见的错误码，请参见[curl错误码](https://curl.se/libcurl/c/libcurl-errors.html)。 |

### Rcp_ResponseCallbackObject

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ResponseCallbackObject Rcp_ResponseCallbackObject
```

**描述**

响应回调结构体。

**起始版本：** 5.0.0(12)

### Rcp_ResponseCookies

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ResponseCookies Rcp_ResponseCookies
```

**描述**

响应Cookie。

**起始版本：** 5.0.0(12)

### Rcp_SecurityConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SecurityConfiguration Rcp_SecurityConfiguration
```

**描述**

请求的安全配置。

**起始版本：** 5.0.0(12)

### Rcp_ServerAuthentication

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_ServerAuthentication Rcp_ServerAuthentication
```

**描述**

服务器身份验证。

**起始版本：** 5.0.0(12)

### Rcp_Session

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Session Rcp_Session
```

**描述**

会话。

**起始版本：** 5.0.0(12)

### Rcp_SessionConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SessionConfiguration Rcp_SessionConfiguration
```

**描述**

会话配置。

**起始版本：** 5.0.0(12)

### Rcp_SessionListener

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SessionListener Rcp_SessionListener
```

**描述**

关闭或取消会话事件的回调函数。

**起始版本：** 5.0.0(12)

### Rcp_SessionType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_SessionType Rcp_SessionType
```

**描述**

会话类型。

**起始版本：** 5.0.0(12)

### Rcp_StaticDnsRule

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_StaticDnsRule Rcp_StaticDnsRule
```

**描述**

静态DNS规则。

**起始版本：** 5.0.0(12)

### Rcp_StaticDnsRuleItem

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_StaticDnsRuleItem Rcp_StaticDnsRuleItem
```

**描述**

描述单个静态DNS规则。

**起始版本：** 5.0.0(12)

### Rcp_StatusCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Rcp_StatusCode Rcp_StatusCode
```

**描述**

请求响应的状态码。

**起始版本：** 5.0.0(12)

### Rcp_SyncInterceptor

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SyncInterceptor Rcp_SyncInterceptor
```

**描述**

同步拦截器。

**起始版本：** 5.0.0(12)

### Rcp_SyncInterceptorArray

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SyncInterceptorArray Rcp_SyncInterceptorArray
```

**描述**

同步拦截器数组。

**起始版本：** 5.0.0(12)

### Rcp_SyncRequestHandler

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_SyncRequestHandler Rcp_SyncRequestHandler
```

**描述**

与[Rcp_SyncInterceptor](_rcp___sync_interceptor.md)关联的同步处理器。

**起始版本：** 5.0.0(12)

### Rcp_TimeInfo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_TimeInfo Rcp_TimeInfo
```

**描述**

响应计时信息。

它将在[Rcp_Response.timeInfo](_rcp___response.md#a57d437be63e686ada47b96b3126067d8)中被收集，[Rcp_TracingConfiguration.collectTimeInfo](_rcp___tracing_configuration.md#aded07a3d27e7524e18362082264b9b94)决定是否收集它。

**起始版本：** 5.0.0(12)

### Rcp_Timeout

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Timeout Rcp_Timeout
```

**描述**

请求的超时配置。

**起始版本：** 5.0.0(12)

### Rcp_TracingConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_TracingConfiguration Rcp_TracingConfiguration
```

**描述**

请求追踪配置。

**起始版本：** 5.0.0(12)

### Rcp_TransferConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_TransferConfiguration Rcp_TransferConfiguration
```

**描述**

传输配置。

**起始版本：** 5.0.0(12)

### Rcp_TransferRange

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_TransferRange Rcp_TransferRange
```

**描述**

HTTP传输范围。该设置将转换为HTTP Range标头。具有范围标头的HTTP请求要求服务器仅发送回HTTP响应的一部分。

**起始版本：** 5.0.0(12)

### Rcp_Urls

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_Urls Rcp_Urls
```

**描述**

URLs，用于确定主机是否正在使用代理。

**起始版本：** 5.0.0(12)

### Rcp_WebProxy

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Rcp_WebProxy Rcp_WebProxy
```

**描述**

自定义代理配置。

**起始版本：** 5.0.0(12)

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### Rcp_AuthenticationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_AuthenticationType
```

**描述**

枚举类型。服务器的身份验证类型。如果未设置，请与服务器协商。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_AUTHENTICATION_AUTO | 自动 |
| RCP_AUTHENTICATION_BASIC | 基本类型 |
| RCP_AUTHENTICATION_NTLM | NTLM类型 |
| RCP_AUTHENTICATION_DIGEST | DIGEST类型 |

### Rcp_CertType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_CertType
```

**描述**

客户端证书类型。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_CERT_PEM | PEM证书类型。 |
| RCP_CERT_DER | DER证书类型。 |
| RCP_CERT_P12 | P12证书类型。 |

### Rcp_ContentOrPathOrCallbackType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_ContentOrPathOrCallbackType
```

**描述**

回调的内容、路径或类型。用于区分[Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md)中使用的数据。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_FILE_VALUE_TYPE_CONTENT | 表示内容类型。 |
| RCP_FILE_VALUE_TYPE_PATH | 表示路径类型。 |
| RCP_FILE_VALUE_TYPE_CALLBACK | 表示回调类型。 |

### Rcp_ContentType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_ContentType
```

**描述**

内容类型。用于区分[Rcp_RequestContent](_rcp___request_content.md)中使用的数据。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_CONTENT_TYPE_STRING | 文本。 |
| RCP_CONTENT_TYPE_FORM | 表格。 |
| RCP_CONTENT_TYPE_MULTIPARTFORM | 多部分表格。 |
| RCP_CONTENT_TYPE_GETCALLBACK | 回调函数。 |

### Rcp_DebugEvent

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_DebugEvent
```

**描述**

描述调试信息的事件类型。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_DEBUG_EVENT_TEXT | 文本事件。 |
| RCP_DEBUG_EVENT_HEADER_IN | 传入标头事件。 |
| RCP_DEBUG_EVENT_HEADER_OUT | 传出标头事件。 |
| RCP_DEBUG_EVENT_DATA_IN | 接收数据事件。 |
| RCP_DEBUG_EVENT_DATA_OUT | 外发数据事件。 |
| RCP_DEBUG_EVENT_SSL_DATA_IN | 传入SSL/TLS事件。 |
| RCP_DEBUG_EVENT_SSL_DATA_OUT | 传出SSL/TLS事件。 |

### Rcp_DnsRuleType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_DnsRuleType
```

**描述**

DNS规则类型。用于区分[Rcp_DnsRule](_rcp___dns_rule.md)中使用的dns规则类型。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_DNS_RULE_DNS_SERVERS | DNS服务器。 |
| RCP_DNS_RULE_STATIC | 静态DNS规则。 |
| RCP_DNS_RULE_DYNAMIC | 动态DNS规则。 |

### Rcp_ExclusionsValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_ExclusionsValueType
```

**描述**

代理排除中使用的数据类型. 用于区分[Rcp_Exclusions](_rcp___exclusions.md)中使用的数据。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_EXCLUSION_USE_URL_ARRAY | 表示在[Rcp_Exclusions](_rcp___exclusions.md)中使用urls。 |
| RCP_EXCLUSION_USE_CALLBACK | 在[Rcp_Exclusions](_rcp___exclusions.md)中使用回调函数[Rcp_ExclusionFunction](remote-communication-overview.md#gac6517b72e4a8c0feaf864f3669d2c127)。 |

### Rcp_FormValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_FormValueType
```

**描述**

表单值类型。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_FORM_VALUE_TYPE_INT32 | 表示INT32数据类型。 |
| RCP_FORM_VALUE_TYPE_INT64 | 表示INT64数据类型。 |
| RCP_FORM_VALUE_TYPE_BOOL | 表示bool数据类型。 |
| RCP_FORM_VALUE_TYPE_STRING | 表示string数据类型。 |
| RCP_FORM_VALUE_TYPE_DOUBLE | 表示double数据类型。 |

### Rcp_MultipartValueType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_MultipartValueType
```

**描述**

多部分值类型。用于区分[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)中使用的数据。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_TYPE_FORM_FIELD_VALUE | 表示使用[Rcp_FormFieldValue](_rcp___form_field_value.md)。 |
| RCP_TYPE_FORM_FIELD_FILE_VALUE | 表示使用[Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)。 |

### Rcp_PathPreference

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_PathPreference
```

**描述**

请求路径首选项。

这只是调用者的建议，系统决定使用哪个路径。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_PATH_PREFERENCE_AUTO | 自动。 |
| RCP_PATH_PREFERENCE_WIFI | 倾向WIFI网络。 |
| RCP_PATH_PREFERENCE_CELLULAR | 倾向蜂窝网路。 |

### Rcp_ProxyTunnelMode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_ProxyTunnelMode
```

**描述**

用于控制何时创建代理隧道。 隧道或隧道传输意味着向代理发送HTTP CONNECT请求，要求它连接到特定端口号上的远程主机，然后流量只是通过代理。“auto”表示为HTTPS创建隧道，而不是为HTTP创建隧道。“always”表示始终创建隧道。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_PROXY_TUNNEL_AUTO | 自动。 |
| RCP_PROXY_TUNNEL_ALWAYS | 总是创建。 |

### Rcp_ProxyType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_ProxyType
```

**描述**

代理类型。用于区分不同的代理配置。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_PROXY_SYSTEM | 系统代理。 |
| RCP_PROXY_CUSTOM | 使用自定义代理，选择后将解析[Rcp_ProxyConfiguration.customProxy](_rcp___proxy_configuration.md#a01dc17cde923a3499c90dd116ad68468)。 |
| RCP_PROXY_NO_PROXY | 不使用代理。 |

### Rcp_RemoteValidationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_RemoteValidationType
```

**描述**

远程验证类型。

用于区分验证远程服务器身份的CA在[Rcp_SecurityConfiguration](_rcp___security_configuration.md)中描述。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_REMOTE_VALIDATION_SYSTEM | 系统验证。 |
| RCP_REMOTE_VALIDATION_SKIP | 跳过验证。 |
| RCP_REMOTE_VALIDATION_CERTIFICATE_AUTHORITY | CA验证。 |

### Rcp_SessionType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_SessionType
```

**描述**

会话类型。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_SESSION_TYPE_HTTP | 使用HTTP会话。 |
| RCP_SESSION_TYPE_MAX | Rcp_SessionType的最大值。 |

### Rcp_StatusCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rcp_StatusCode
```

**描述**

请求响应的状态码。

**起始版本：** 5.0.0(12)

| 枚举值 | 描述 |
| --- | --- |
| RCP_NONE | 0。 |
| RCP_OK | 200。 |
| RCP_CREATED | 201。 |
| RCP_ACCEPTED | 202。 |
| RCP_NOT_AUTHORITATIVE | 203。 |
| RCP_NO_CONTENT | 204。 |
| RCP_RESET | 205。 |
| RCP_PARTIAL | 206。 |
| RCP_MULTI_CHOICE | 300。 |
| RCP_MOVED_PERMANENTLY | 301。 |
| RCP_MOVED_TEMPORARILY | 302。 |
| RCP_SEE_OTHER | 303。 |
| RCP_NOT_MODIFIED | 304。 |
| RCP_USE_PROXY | 305。 |
| RCP_BAD_REQUEST | 400。 |
| RCP_UNAUTHORIZED | 401。 |
| RCP_PAYMENT_REQUIRED | 402。 |
| RCP_FORBIDDEN | 403。 |
| RCP_NOT_FOUND | 404。 |
| RCP_BAD_METHOD | 405。 |
| RCP_NOT_ACCEPTABLE | 406。 |
| RCP_PROXY_AUTH | 407。 |
| RCP_CLIENT_TIMEOUT | 408。 |
| RCP_CONFLICT | 409。 |
| RCP_GONE | 410。 |
| RCP_LENGTH_REQUIRED | 411。 |
| RCP_PRECON_FAILED | 412。 |
| RCP_ENTITY_TOO_LARGE | 413。 |
| RCP_REQ_TOO_LONG | 414。 |
| RCP_UNSUPPORTED_TYPE | 415。 |
| RCP_INTERNAL_ERROR | 500。 |
| RCP_NOT_IMPLEMENTED | 501。 |
| RCP_BAD_GATEWAY | 502。 |
| RCP_UNAVAILABLE | 503。 |
| RCP_GATEWAY_TIMEOUT | 504。 |
| RCP_VERSION | 505。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### HMS_Rcp_CallNextRequestHandler()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_CallNextRequestHandler (Rcp_Request * request, const Rcp_RequestHandler * next, const Rcp_ResponseCallbackObject * responseCallback )
```

**描述**

在拦截器[Rcp_Interceptor](_rcp___interceptor.md)的函数中可以调用下一个拦截器或defaultHandler。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 指向[Rcp_Request](_rcp___request.md)的指针。 |
| next | 指向下一个异步处理器的指针[Rcp_RequestHandler](remote-communication-overview.md#ga5ac080855c3aaef66c58d5b5b371be2b)。 |
| responseCallback | 响应回调。指向[Rcp_ResponseCallbackObject](_rcp___response_callback_object.md)的指针。 |

**返回：**

uint32_t。401 - 参数错误 或 表示下一个异步处理器的返回值。

### HMS_Rcp_CallNextSyncRequestHandler()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Response* HMS_Rcp_CallNextSyncRequestHandler (Rcp_Request * request, const Rcp_SyncRequestHandler * next, uint32_t * errCode )
```

**描述**

在拦截器[Rcp_SyncInterceptor](_rcp___sync_interceptor.md)的函数中可以调用下一个拦截器或默认处理器。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 指向[Rcp_Request](_rcp___request.md)的指针。 |
| next | 指向下一个同步处理器的指针[Rcp_SyncRequestHandler](remote-communication-overview.md#ga2067d1b09b33afa0b8237a049687e9ea)。 |
| errCode | 输出项。401 - 参数错误 或 表示下一个同步处理器的返回值。 |

**返回：**

Rcp_Response\* 返回响应。

### HMS_Rcp_CancelRequest()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_CancelRequest (Rcp_Session * session, const Rcp_Request * request )
```

**描述**

取消一个请求。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 需要取消请求的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |
| request | 需要取消的请求。指向要关闭的[Rcp_Request](_rcp___request.md)的指针。 |

**返回：**

uint32_t 错误码。

0 - 成功。

201 - 权限不足。

401 - 参数错误。

1007900993 - 会话已关闭或无效。

### HMS_Rcp_CancelSession()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_CancelSession (Rcp_Session * session)
```

**描述**

取消会话。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数：**

| 名称 | 描述 |
| --- | --- |
| session | 需要取消的会话。指向要关闭的[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |

**返回：**

uint32_t 错误码。

0 - 成功。

201 - 权限不足。

401 - 参数错误。

1007900993 - 会话已关闭或无效。

### HMS_Rcp_CloseSession()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_CloseSession (Rcp_Session ** session)
```

**描述**

关闭会话。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 需要关闭的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)指针的指针。 |

**返回：**

uint32_t 错误码。

0 - 成功。

201 - 权限不足。

1007900993 - 会话已关闭或无效。

### HMS_Rcp_CreateForm()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Form* HMS_Rcp_CreateForm (void)
```

**描述**

创建一个简单表单。

**起始版本：** 5.0.0(12)

**返回：**

Rcp_Form\* 指向[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)的指针。

### HMS_Rcp_CreateHeaders()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Headers* HMS_Rcp_CreateHeaders (void)
```

**描述**

为请求或响应创建标头。

**起始版本：** 5.0.0(12)

**返回：**

Rcp_Headers\* 创建的标头。指向[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。

### HMS_Rcp_CreateMultipartForm()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_MultipartForm* HMS_Rcp_CreateMultipartForm (void)
```

**描述**

创建一个多部分表单。

**起始版本：** 5.0.0(12)

**返回：**

Rcp_MultipartForm\* 返回创建的多部分表单，指向[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)的指针。

### HMS_Rcp_CreateRequest()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Request* HMS_Rcp_CreateRequest (const char * url)
```

**描述**

创建请求。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| url | 请求URL。 |

**返回：**

Rcp_Request\* 返回创建的请求。指向[Rcp_Request](_rcp___request.md)的指针。

### HMS_Rcp_CreateRequestCookies()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_RequestCookies* HMS_Rcp_CreateRequestCookies (void)
```

**描述**

创建空的请求Cookie。

**起始版本：** 5.0.0(12)

**返回：**

Rcp_RequestCookies\* 返回指向已创建的[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)的指针。

### HMS_Rcp_CreateSession()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Session* HMS_Rcp_CreateSession (const Rcp_SessionConfiguration * configuration, uint32_t * errCode )
```

**描述**

创建会话。通过HMS_Rcp_CreateSession()最多能创建16个session实例。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| configuration | 会话配置。 |
| errCode | 0 - 成功。 401 - 参数错误。 201 - 权限不足。 1007900027 - 内存不足。 |

**返回：**

Rcp_Session\* 返回创建的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。

### HMS_Rcp_DestroyForm()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyForm (Rcp_Form * form)
```

**描述**

销毁一个简单表单。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| form | 要销毁的表格。指向[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)的指针。 |

### HMS_Rcp_DestroyHeaderEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyHeaderEntries (Rcp_HeaderEntry * headerEntry)
```

**描述**

销毁[HMS_Rcp_GetHeaderEntries](remote-communication-overview.md#ga94edbbabc6b1b76d0e0f729ca618458a)中获取的所有键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| headerEntry | 指向要销毁的[Rcp_HeaderEntry](_rcp___header_entry.md)的指针。 |

### HMS_Rcp_DestroyHeaders()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyHeaders (Rcp_Headers * headers)
```

**描述**

销毁请求或响应的标头。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| headers | 指向要销毁的[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。 |

### HMS_Rcp_DestroyMultipartForm()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyMultipartForm (Rcp_MultipartForm * multipartForm)
```

**描述**

销毁一个多部分表单。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| multipartForm | 要销毁的多部分表单。指向[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)的指针。 |

### HMS_Rcp_DestroyRequest()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyRequest (Rcp_Request * request)
```

**描述**

销毁请求。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 指向要销毁的[Rcp_Request](_rcp___request.md)的指针。 |

### HMS_Rcp_DestroyRequestCookieEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyRequestCookieEntries (Rcp_RequestCookieEntry * cookieEntry)
```

**描述**

销毁从[HMS_Rcp_GetRequestCookieValue](remote-communication-overview.md#ga43a79371dfb3ff211321d1c18d4864b2)获取的所有与请求Cookie相关的键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookieEntry | 指向要销毁的[Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md)的指针。 |

### HMS_Rcp_DestroyRequestCookies()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyRequestCookies (Rcp_RequestCookies * cookies)
```

**描述**

销毁请求Cookie。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookies | 指向要销毁的[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)的指针。 |

### HMS_Rcp_DestroyResponseCookieAttrEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void HMS_Rcp_DestroyResponseCookieAttrEntries (Rcp_CookieAttributeEntry * entries)
```

**描述**

销毁响应Cookie属性。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| entries | 指向要销毁的[Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md)的指针。 |

### HMS_Rcp_Fetch()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_Fetch (Rcp_Session * session, Rcp_Request * request, const Rcp_ResponseCallbackObject * responseCallback )
```

**描述**

发送异步请求并获取响应。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 发起请求使用的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |
| request | 发送的请求。指向[Rcp_Request](_rcp___request.md)的指针。 |
| responseCallback | 指向用户定义的响应回调函数的指针。详情请参见[Rcp_ResponseCallbackObject](_rcp___response_callback_object.md)。 |

**返回：**

uint32_t 错误码。0 - 成功。201 - 权限不足。401 - 参数错误。1007900993 - 会话已关闭或无效。

**权限：**

ohos.permission.INTERNET

ohos.permission.GET_NETWORK_INFO 如果你想在**PathPreference**中使用蜂窝网络。

### HMS_Rcp_FetchSync()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Response* HMS_Rcp_FetchSync (Rcp_Session * session, Rcp_Request * request, uint32_t * errCode )
```

**描述**

发送同步请求并获取响应。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 发起请求使用的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |
| request | 发送的请求。指向[Rcp_Request](_rcp___request.md)的指针。 |
| errCode | [out] 输出常见的错误代码。  0 - 成功。  201 - 权限不足。  401 - 参数错误。  1007900001 - 不支持的协议。  1007900003 - URL使用了错误/非法的格式或缺少URL。  1007900005 - 无法解析代理名称。  1007900006 - 无法解析主机名。  1007900007 - 无法连接到服务器。  1007900008 - 异常的服务器回复。  1007900009 - 对远程资源的访问被拒绝。  1007900016 - HTTP2框架层中的错误。  1007900018 - 已传输部分文件。  1007900025 - 上载失败。  1007900026 - 无法从文件/应用程序中打开/读取本地数据。  1007900027 - 内存不足。  1007900028 - 已达到超时。  1007900047 - 重定向数达到最大数量。  1007900052 - 服务器没有返回任何内容（没有标头，没有数据）。  1007900055 - 向对等方发送数据失败。  1007900056 - 从对等方接收数据时失败。  1007900058 - 本地SSL证书有问题。  1007900059 - 无法使用指定的SSL密钥。  1007900060 - SSL对等证书或SSH远程密钥不正常。  1007900061 - 无法识别或错误的HTTP内容或传输编码。  1007900063 - 超过了最大文件大小。  1007900070 - 磁盘已满或分配超出。  1007900073 - 远程文件已存在。  1007900077 - SSL CA证书有问题 (路径？ 访问权限?)。  1007900078 - 找不到远程文件。  1007900992 - 请求已取消。  1007900993 - 会话已关闭或无效。  1007900094 - 身份验证函数返回了错误。  1007900995 - 获取系统代理失败。  1007900996 - 代理类型不受支持。  1007900997 - 无效的内容类型。  1007900998 - 方法不受支持。  1007900999 - 内部错误。  Others - 1007900000 + CURL_ERROR_CODE。更多常见的错误码，请参见[curl错误码](https://curl.se/libcurl/c/libcurl-errors.html)。 |

**返回：**

Rcp_Response\* 返回的响应。指向[Rcp_Response](_rcp___response.md)的指针。

**权限：**

ohos.permission.INTERNET

ohos.permission.GET_NETWORK_INFO 如果你想在**PathPreference**中使用蜂窝网络。

### HMS_Rcp_GetFormValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```vbnet
1. Rcp_FormFieldValue* HMS_Rcp_GetFormValue (Rcp_Form * form, const char * key )
```

**描述**

通过键获取一个简单表单的对应值。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| form | 指向[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)的指针。 |
| key | 键。 |

**返回：**

Rcp_FormFieldValue\* 值。指向{@Rcp_FormFieldValue}的指针。

### HMS_Rcp_GetHeaderEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Rcp_HeaderEntry* HMS_Rcp_GetHeaderEntries (Rcp_Headers * headers)
```

**描述**

获取请求或响应头的所有键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| headers | 指向要获取所有键值对的[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。 |

**返回：**

Rcp_HeaderEntry\* 指向所有获取到的键值对[Rcp_HeaderEntry](_rcp___header_entry.md)。

### HMS_Rcp_GetHeaderValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_HeaderValue* HMS_Rcp_GetHeaderValue (Rcp_Headers * headers, const char * name )
```

**描述**

通过键获取请求或响应头的值。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| headers | 指向要获取值的[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。 |
| name | 键。 |

**返回：**

Rcp_HeaderValue\* 指向获得的[Rcp_HeaderValue](_rcp___header_value.md)的指针。

### HMS_Rcp_GetMultipartFormValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```vbnet
1. Rcp_MultipartFormFieldValue* HMS_Rcp_GetMultipartFormValue (Rcp_MultipartForm * multipartForm, const char * key )
```

**描述**

通过键获取多部分表单的值。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| multipartForm | 需要获取值的多部分表单。指向[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)的指针。 |
| key | 键。 |

**返回：**

Rcp_MultipartFormFieldValue\* 多部分表单的值。指向[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)的指针。

### HMS_Rcp_GetRequestCookieEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Rcp_RequestCookieEntry* HMS_Rcp_GetRequestCookieEntries (Rcp_RequestCookies * cookies)
```

**描述**

获取请求Cookie中的所有键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookies | 需要获取所有键值对的请求Cookie。指向[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)的指针。 |

**返回：**

Rcp_RequestCookieEntry\* 返回请求Cookie中的所有键值对。指向[Rcp_RequestCookieEntry](_rcp___request_cookie_entry.md)的指针。

### HMS_Rcp_GetRequestCookieValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* HMS_Rcp_GetRequestCookieValue (Rcp_RequestCookies * cookies, const char * name )
```

**描述**

通过名称获取请求Cookie的值。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookies | 需要获取值的请求Cookie。指向[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)的指针。 |
| name | 键。 |

**返回：**

char\* 返回请求Cookie的值。

### HMS_Rcp_GetResponseCookieAttrEntries()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Rcp_CookieAttributeEntry* HMS_Rcp_GetResponseCookieAttrEntries (Rcp_CookieAttributes * cookieAttributes)
```

**描述**

在[Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651)中获取所有响应Cookie属性。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookieAttributes | 指向要获取所有Cookie属性的[Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651)的指针。 |

**返回：**

[Rcp_CookieAttributeEntry](_rcp___cookie_attribute_entry.md) \* 响应的Cookie属性列表。

### HMS_Rcp_GetResponseCookieAttrValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* HMS_Rcp_GetResponseCookieAttrValue (Rcp_CookieAttributes * cookieAttributes, const char * name )
```

**描述**

通过名称获取Cookie属性的值。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookieAttributes | 指向要获取值的[Rcp_CookieAttributes](remote-communication-overview.md#ga08c7b992199bec7e5acdc50ce8ae2651)的指针。 |
| name | 键。 |

**返回：**

char\* Cookie属性中的值。

### HMS_Rcp_GetSessionConfiguration()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const Rcp_SessionConfiguration* HMS_Rcp_GetSessionConfiguration (Rcp_Session * session)
```

**描述**

获取会话配置。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 需要获取会话配置的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |

**返回：**

Rcp_SessionConfiguration\* 返回的会话配置。指向[Rcp_SessionConfiguration](_rcp___session_configuration.md)的指针。

### HMS_Rcp_GetSessionId()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* HMS_Rcp_GetSessionId (Rcp_Session * session)
```

**描述**

获取会话ID。

**系统能力：** SystemCapability.Collaboration.RemoteCommunication

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| session | 需要获取会话ID的会话。指向[Rcp_Session](remote-communication-overview.md#ga4f3a7d39c18fe6fdf01c52759213ddcd)的指针。 |

**返回：**

char\* 返回的会话ID。

### HMS_Rcp_SetFormValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_SetFormValue (Rcp_Form * form, const char * key, const Rcp_FormFieldValue * value )
```

**描述**

设置简单表单的键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| form | 需要设置键值对的表单。指向[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)的指针。 |
| key | 键。 |
| value | 值。 |

**返回：**

uint32_t 0 - 成功。 401 - 参数错误。 1007900027 - 内存不足。

### HMS_Rcp_SetHeaderValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_SetHeaderValue (Rcp_Headers * headers, const char * name, const char * value )
```

**描述**

设置请求或响应头的键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| headers | 指向要设置的[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)的指针。 |
| name | 键。 |
| value | 值。 |

**返回：**

uint32_t 0 - 成功。401 - 参数错误。1007900027 - 内存不足。

### HMS_Rcp_SetMultipartFormValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_SetMultipartFormValue (Rcp_MultipartForm * multipartForm, const char * key, const Rcp_MultipartFormFieldValue * value )
```

**描述**

设置多部分表单的键值对。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| multipartForm | 需要设置的多部分表单。指向[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)的指针。 |
| key | 键。 |
| value | 值。 |

**返回：**

uint32_t 0 - 成功. 401 - 参数错误. 1007900027 - 内存不足。

### HMS_Rcp_SetRequestCookieValue()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t HMS_Rcp_SetRequestCookieValue (Rcp_RequestCookies * cookies, const char * name, const char * value )
```

**描述**

设置请求Cookie。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| cookies | 需要设置的请求Cookie。指向[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)的指针。 |
| name | 键。 |
| value | 值。 |

**返回：**

uint32_t 0 - 成功。401 - 参数错误。1007900027 - 内存不足。

### HMS_Rcp_SetRequestOnBinaryDataRecvCallback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uin32_t HMS_SetRequestOnBinaryDataRecvCallback (Rcp_Request * request, Rcp_OnBinaryReceiveCallback onBinaryReceiveCallback);
```

**描述**

为请求设置二进制数据接收回调函数。其回调点与[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)一致。设置后其回调函数会替换在[Rcp_Configuration](_rcp___configuration.md)中配置的[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)，功能上能够涵盖[Rcp_OnDataReceiveCallback](remote-communication-overview.md#gacd66d521a147a876e340aed45a3ed1c4)的字符数据接收获取功能。

**起始版本：**5.0.1(13)

**参数:**

| 名称 | 描述 |
| --- | --- |
| request | 需要设置二进制数据回调的请求。指向[Rcp_Request](remote-communication-overview.md#ga98dde966841135537e05053bf4da4d5b)的指针。 |
| onBinaryReceiveCallback | 需要设置的二进制数据接收回调函数。 |

**返回：**

uint32_t 0 - 成功。401 - 参数错误。
