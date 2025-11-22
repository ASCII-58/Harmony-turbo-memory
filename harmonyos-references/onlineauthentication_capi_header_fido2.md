---
title: fido2_api.h-头文件-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/onlineauthentication_capi_header_fido2
generated: '2025-10-18 11:16:22'
---

## 概述

支持设备PhonePC/2in1Tablet

定义身份认证扩展的接口。

**库：** libfido2_ndk.z.so

**引用文件：** <OnlineAuthenticationKit/fido2_api.h>

**系统能力：** SystemCapability.Security.FIDO2

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 结构体

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| struct [Uint8Buff](_uint8_buff.md) | 定义uint8_t字节流。 |
| struct [AuthenticationExtensionsClientOutputs](_authentication_extensions_client_outputs.md) | 身份认证扩展。 |
| struct [FIDO2_AuthenticatorResponse](_f_i_d_o2___authenticator_response.md) | 定义获取认证器断言响应的结构体。 |
| struct [FIDO2_PublicKeyAssertionCredential](_f_i_d_o2___public_key_assertion_credential.md) | 定义获取认证结果结构体。 |
| struct [FIDO2_AuthenticatorTransportArray](_f_i_d_o2___authenticator_transport_array.md) | 认证器传输方式数组。 |
| struct [FIDO2_AuthenticatorAttestationResponse](_f_i_d_o2___authenticator_attestation_response.md) | 认证器声明响应。 |
| struct [FIDO2_PublicKeyAttestationCredential](_f_i_d_o2___public_key_attestation_credential.md) | 定义获取注册结果结构体。 |
| struct [FIDO2_AuthenticatorSelectionCriteria](_f_i_d_o2___authenticator_selection_criteria.md) | 由webAuthn依赖方（即接入协议的应用或网页）指定，与认证器有关。 |
| struct [FIDO2_PublicKeyCredentialDescriptor](_f_i_d_o2___public_key_credential_descriptor.md) | 用于注册或认证凭据的参数。 |
| struct [FIDO2_PublicKeyCredentialParameters](_f_i_d_o2___public_key_credential_parameters.md) | 认证凭据的附加参数。 |
| struct [FIDO2_PublicKeyCredentialUserEntity](_f_i_d_o2___public_key_credential_user_entity.md) | 创建新凭据时用户的属性。 |
| struct [FIDO2_PublicKeyCredentialRpEntity](_f_i_d_o2___public_key_credential_rp_entity.md) | 创建新凭据时依赖方的属性。 |
| struct [FIDO2_PublicKeyCredentialDescriptorArray](_f_i_d_o2___public_key_credential_descriptor_array.md) | PublicKey凭证描述符数组。 |
| struct [FIDO2_PublicKeyCredentialHintArray](_f_i_d_o2___public_key_credential_hint_array.md) | 认证方式指示数组。 |
| struct [FIDO2_PublicKeyCredentialRequestOptions](_f_i_d_o2___public_key_credential_request_options.md) | 定义通行密钥认证请求参数。 |
| struct [FIDO2_CredentialCreationOptionArray](_f_i_d_o2___credential_creation_option_array.md) | 认证凭据的附加参数数组。 |
| struct [FIDO2_AttestationFormatsArray](_f_i_d_o2___attestation_formats_array.md) | 依赖方的数组可以使用此成员指定一个关于认证方使用的证明语句格式的首选项。 |
| struct [FIDO2_PublicKeyCredentialCreationOptions](_f_i_d_o2___public_key_credential_creation_options.md) | 创建新的认证凭据的选项。 |
| struct [FIDO2_CredentialCreationOptions](_f_i_d_o2___credential_creation_options.md) | 凭据请求的选项。 |
| struct [FIDO2_AuthenticatorMetadata](_f_i_d_o2___authenticator_metadata.md) | 认证器元数据。 |
| struct [FIDO2_CredentialRequestOptions](_f_i_d_o2___credential_request_options.md) | 认证信息字典对象。 |
| struct [FIDO2_AuthenticatorMetadataArray](_f_i_d_o2___authenticator_metadata_array.md) | 描述支持的认证器数组。 |
| struct [FIDO2_Capability](_f_i_d_o2___capability.md) | 通行密钥能力的结构体。 |
| struct [FIDO2_CapabilityArray](_f_i_d_o2___capability_array.md) | 描述能力数组。 |
| struct [FIDO2_TokenBinding](_f_i_d_o2___token_binding.md) | Token binding协议，用于客户端与依赖方通信。 |

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef struct [Uint8Buff](_uint8_buff.md) [Uint8Buff](passkey.md#ga8cab8c65834776e285ccd286c92a642b) | 定义uint8_t字节流。 |
| typedef enum [FIDO2_TokenBindingStatus](passkey.md#ga3a0c5c93081cd75c8ecd7a1efac8252e) [FIDO2_TokenBindingStatus](passkey.md#ga1ae0f0eb0c0c608a7fcc72f7cf406c16) | TokenBinding协议的状态。 |
| typedef enum [FIDO2_AttestationConveyancePreference](passkey.md#ga1e33947b822678781f03c849ade9f45f) [FIDO2_AttestationConveyancePreference](passkey.md#ga49ab300e6aeca4a1c98c345431155ca4) | 供WebAuthn依赖方在生成凭据时参考，以指定凭据传递的首选项。 |
| typedef enum [FIDO2_UserVerificationRequirement](passkey.md#ga632b7b26c16a519650398ccfc3515f7a) [FIDO2_UserVerificationRequirement](passkey.md#ga0c7660a5c83a231ad0c1f7c6d874bd06) | 依赖方可能需要对某些操作进行用户鉴权（认证当前用户是否为用户）， 但不需要对其他操作进行认证。定义枚举类型是为了区分不同的需求级别。 |
| typedef enum [FIDO2_AuthenticatorAttachment](passkey.md#gaa6aa2fca2e7690e98f6d1d273324e471) [FIDO2_AuthenticatorAttachment](passkey.md#ga4dc2ec8c4f6c553dd2852726c9a79c3b) | 认证器信息（平台、漫游）。 |
| typedef enum [FIDO2_AuthenticatorTransport](passkey.md#ga02592e5b749c266e7297333afce03cec) [FIDO2_AuthenticatorTransport](passkey.md#gad4101bf2c242b7ff9263b0f8ad146856) | 认证器传输方式的枚举。 |
| typedef enum [FIDO2_Algorithm](passkey.md#ga27cd96fc7f972c4cd8cfe4d92737920a) [FIDO2_Algorithm](passkey.md#ga273bffd9251572eac19da58a910b9bb6) | 加密算法的枚举。 |
| typedef enum [FIDO2_PublicKeyCredentialHint](passkey.md#gab7b1367ea48debe767ae103f8ac9e96c) [FIDO2_PublicKeyCredentialHint](passkey.md#ga4a6398c601fd44bf26ff2b2953cb2532) | 认证方式指示的枚举。 |
| typedef enum [FIDO2_PublicKeyCredentialType](passkey.md#gaa46edbba8f1162737d26681080eea727) [FIDO2_PublicKeyCredentialType](passkey.md#ga72f2e8f694b926204f917ae7c5d54715) | 公钥凭据类型的枚举。 |
| typedef enum [FIDO2_Uvm](passkey.md#ga60fda18b064802349b186de072b43e98) [FIDO2_Uvm](passkey.md#ga432d421e134e783bfab234fee9c9a81a) | UVM的枚举。 |
| typedef enum [FIDO2_ClientCapability](passkey.md#gae8cdc5641132b84e0313c7412d13bbbe) [FIDO2_ClientCapability](passkey.md#gae997777dcf71d750e456a9eecafbd3ea) | 客户端能力的枚举。 |
| typedef enum [FIDO2_CredentialMediationRequirement](passkey.md#ga16035d1941d25a1ea71203ad72809b93) [FIDO2_CredentialMediationRequirement](passkey.md#gafdaefa0e120bb74bf4ebafef76437242) | 用户介入要求的枚举。 |
| typedef enum [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) [FIDO2_ErrorCode](passkey.md#ga313648b7100419fc2cd6c1a73b0ad7ec) | 错误码定义。 |
| typedef struct [AuthenticationExtensionsClientOutputs](_authentication_extensions_client_outputs.md) [AuthenticationExtensionsClientOutputs](passkey.md#ga880558921a13840936325beb26efe45b) | 身份认证扩展。 |
| typedef struct [FIDO2_AuthenticatorResponse](_f_i_d_o2___authenticator_response.md) [FIDO2_AuthenticatorResponse](passkey.md#gaca490762d995a753f559380626aa60ee) | 定义获取认证器断言响应的结构体。 |
| typedef struct [FIDO2_PublicKeyAssertionCredential](_f_i_d_o2___public_key_assertion_credential.md) [FIDO2_PublicKeyAssertionCredential](passkey.md#gaf60e65485855aee47dbad266920de8a7) | 定义获取认证结果结构体。 |
| typedef struct [FIDO2_AuthenticatorTransportArray](_f_i_d_o2___authenticator_transport_array.md) [FIDO2_AuthenticatorTransportArray](passkey.md#ga5d080d620d78fd43051d4af61fef77a9) | 认证器传输方式数组。 |
| typedef struct [FIDO2_AuthenticatorAttestationResponse](_f_i_d_o2___authenticator_attestation_response.md) [FIDO2_AuthenticatorAttestationResponse](passkey.md#ga006189911a767560f30a97e22b9be84e) | 认证器声明响应。 |
| typedef struct [FIDO2_PublicKeyAttestationCredential](_f_i_d_o2___public_key_attestation_credential.md) [FIDO2_PublicKeyAttestationCredential](passkey.md#gaeb82b4593aeff244d31cd40be08eb368) | 定义获取注册结果结构体。 |
| typedef struct [FIDO2_AuthenticatorSelectionCriteria](_f_i_d_o2___authenticator_selection_criteria.md) [FIDO2_AuthenticatorSelectionCriteria](passkey.md#ga0816ff84d850cc5bc64fd60b0198765e) | 由webAuthn依赖方指定，与认证器有关。 |
| typedef struct [FIDO2_PublicKeyCredentialDescriptor](_f_i_d_o2___public_key_credential_descriptor.md) [FIDO2_PublicKeyCredentialDescriptor](passkey.md#gaa99238931c603213556f2d4742a7af04) | 用于注册或认证凭据的参数。 |
| typedef struct [FIDO2_PublicKeyCredentialParameters](_f_i_d_o2___public_key_credential_parameters.md) [FIDO2_PublicKeyCredentialParameters](passkey.md#gac43d4448abcb19a8ef63ebfb83b1ad6a) | 认证凭据的附加参数。 |
| typedef struct [FIDO2_PublicKeyCredentialUserEntity](_f_i_d_o2___public_key_credential_user_entity.md) [FIDO2_PublicKeyCredentialUserEntity](passkey.md#gafdbfb4f0e894bfe4b9bffa2e04a6d3eb) | 创建新凭据时用户的属性。 |
| typedef struct [FIDO2_PublicKeyCredentialRpEntity](_f_i_d_o2___public_key_credential_rp_entity.md) [FIDO2_PublicKeyCredentialRpEntity](passkey.md#ga810af4d05788d90543b3b10a5ffadf9e) | 创建新凭据时依赖方的属性。 |
| typedef struct [FIDO2_PublicKeyCredentialDescriptorArray](_f_i_d_o2___public_key_credential_descriptor_array.md) [FIDO2_PublicKeyCredentialDescriptorArray](passkey.md#gaaa0a2bd23e9d18811cd1cf0ea04bc9a6) | PublicKey凭证描述符数组。 |
| typedef struct [FIDO2_PublicKeyCredentialHintArray](_f_i_d_o2___public_key_credential_hint_array.md) [FIDO2_PublicKeyCredentialHintArray](passkey.md#ga49183130db95a71da3c945452e702676) | 认证方式指示数组。 |
| typedef struct [FIDO2_PublicKeyCredentialRequestOptions](_f_i_d_o2___public_key_credential_request_options.md) [FIDO2_PublicKeyCredentialRequestOptions](passkey.md#ga509d2dcd89ac955c0f03bb5e4238abb5) | 定义通行密钥认证请求参数。 |
| typedef struct [FIDO2_CredentialCreationOptionArray](_f_i_d_o2___credential_creation_option_array.md) [FIDO2_CredentialCreationOptionArray](passkey.md#ga2c517a89040b570e15517f7719ed4cad) | 认证凭据的附加参数数组。 |
| typedef struct [FIDO2_AttestationFormatsArray](_f_i_d_o2___attestation_formats_array.md) [FIDO2_AttestationFormatsArray](passkey.md#gae6d363b5e0bb786bbb1b28d4863c84c2) | 依赖方的数组可以使用此成员指定一个关于认证方使用的证明语句格式的首选项。 |
| typedef struct [FIDO2_PublicKeyCredentialCreationOptions](_f_i_d_o2___public_key_credential_creation_options.md) [FIDO2_PublicKeyCredentialCreationOptions](passkey.md#ga41d2d104407689b7cfc1ed38c1ed2726) | 创建新的认证凭据的选项。 |
| typedef struct [FIDO2_CredentialCreationOptions](_f_i_d_o2___credential_creation_options.md) [FIDO2_CredentialCreationOptions](passkey.md#ga6cd8020c0afbf089d298aaf751345bff) | 凭据请求的选项。 |
| typedef struct [FIDO2_AuthenticatorMetadata](_f_i_d_o2___authenticator_metadata.md) [FIDO2_AuthenticatorMetadata](passkey.md#gafdb5807d009529053a96c737b2ee7c55) | 认证器元数据。 |
| typedef struct [FIDO2_CredentialRequestOptions](_f_i_d_o2___credential_request_options.md) [FIDO2_CredentialRequestOptions](passkey.md#ga4db55935548b74ad18c5fb6f15f80a7b) | 认证信息字典对象。 |
| typedef struct [FIDO2_AuthenticatorMetadataArray](_f_i_d_o2___authenticator_metadata_array.md) [FIDO2_AuthenticatorMetadataArray](passkey.md#ga1e40d19100575390959d7d7dfe13a52a) | 描述支持的认证器数组。 |
| typedef struct [FIDO2_Capability](_f_i_d_o2___capability.md) [FIDO2_Capability](passkey.md#ga483e50693a9bf926f524ba9ed1178f0b) | 通行密钥能力的结构体。 |
| typedef struct [FIDO2_CapabilityArray](_f_i_d_o2___capability_array.md) [FIDO2_CapabilityArray](passkey.md#ga674019e8f264253ca8f3390ce93ad46f) | 描述能力数组。 |
| typedef struct [FIDO2_TokenBinding](_f_i_d_o2___token_binding.md) [FIDO2_TokenBinding](passkey.md#ga80db96062ec07eff0f2807e516b5a5f1) | Token binding（协议），用于客户端与依赖方通信。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_TokenBindingStatus](passkey.md#ga3a0c5c93081cd75c8ecd7a1efac8252e) { FIDO2_PRESENT = 0, FIDO2_SUPPORTED = 1 } | TokenBinding协议的状态。 |
| [FIDO2_AttestationConveyancePreference](passkey.md#ga1e33947b822678781f03c849ade9f45f) { FIDO2_NONE = 0, FIDO2_INDIRECT = 1, FIDO2_DIRECT = 2, FIDO2_ENTERPRISE = 3 } | 供WebAuthn依赖方在生成凭据时参考，以指定凭据传递的首选项。 |
| [FIDO2_UserVerificationRequirement](passkey.md#ga632b7b26c16a519650398ccfc3515f7a) { FIDO2_REQUIRED = 0, FIDO2_PREFERRED = 1, FIDO2_DISCOURAGED = 2 } | 依赖方可能需要对某些操作进行用户鉴权（认证当前用户是否为用户）， 但不需要对其他操作进行认证。定义枚举类型是为了区分不同的需求级别。 |
| [FIDO2_AuthenticatorAttachment](passkey.md#gaa6aa2fca2e7690e98f6d1d273324e471) { FIDO2_PLATFORM = 0, FIDO2_CROSS_PLATFORM = 1 } | 认证器信息（平台、漫游）。 |
| [FIDO2_AuthenticatorTransport](passkey.md#ga02592e5b749c266e7297333afce03cec) {  FIDO2_USB = 0, FIDO2_NFC = 1, FIDO2_BLE = 2, FIDO2_SMART_CARD = 3,  FIDO2_HYBRID = 4, FIDO2_INTERNAL = 5  } | 认证器传输方式的枚举。 |
| [FIDO2_Algorithm](passkey.md#ga27cd96fc7f972c4cd8cfe4d92737920a) {  FIDO2_ES256 = -7, FIDO2_ES384 = -35, FIDO2_ES512 = -36, FIDO2_RS256 = -257,  FIDO2_RS384 = -258, FIDO2_RS512 = -259, FIDO2_PS256 = -37, FIDO2_PS384 = -38,  FIDO2_PS512 = -39  } | 算法的枚举。 |
| [FIDO2_PublicKeyCredentialHint](passkey.md#gab7b1367ea48debe767ae103f8ac9e96c) { FIDO2_SECURITY_KEY = 0, FIDO2_CLIENT_DEVICE = 1, FIDO2_HINT_HYBRID = 2 } | 认证方式指示的枚举。 |
| [FIDO2_PublicKeyCredentialType](passkey.md#gaa46edbba8f1162737d26681080eea727) { FIDO2_PUBLIC_KEY = 0 } | 公钥凭据类型的枚举。 |
| [FIDO2_Uvm](passkey.md#ga60fda18b064802349b186de072b43e98) { FIDO2_UVM_FINGERPRINT = 2, FIDO2_UVM_PIN = 4, FIDO2_UVM_FACEPRINT = 16 } | UVM的枚举。 |
| [FIDO2_ClientCapability](passkey.md#gae8cdc5641132b84e0313c7412d13bbbe) {  FIDO2_CONDITIONAL_CREATE = 0, FIDO2_CONDITIONAL_GET = 1, FIDO2_HYBRID_TRANSPORT = 2, FIDO2_PASSKEY_PLATFORM_AUTHENTICATOR = 3,  FIDO2_USER_VERIFYING_PLATFORM_AUTHENTICATOR = 4, FIDO2_RELATED_ORIGINS = 5, FIDO2_SIGNAL_ALL_ACCEPTED_CREDENTIALS = 6, FIDO2_SIGNAL_CURRENT_USER_DETAILS = 7,  FIDO2_SIGNAL_UNKNOWN_CREDENTIAL = 8, FIDO2_EXTENSION_UVI = 9  } | 客户端能力的枚举。 |
| [FIDO2_CredentialMediationRequirement](passkey.md#ga16035d1941d25a1ea71203ad72809b93) { FIDO2_SILENT = 0, FIDO2_OPTIONAL = 1, FIDO2_CONDITIONAL = 2, FIDO2_MEDIATION_REQUIRED = 3 } | 用户介入要求的枚举。 |
| [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) {  FIDO2_SUCCESS = 0, FIDO2_PERMISSION_DENIED = 201, FIDO2_NOT_SUPPORT = 1021300001, FIDO2_INVALID_STATE = 1021300002,  FIDO2_INTEGRITY_CHECK_FAILED = 1021300003, FIDO2_USER_ABORT = 1021300004, FIDO2_TIMEOUT = 1021300005, FIDO2_ENCODING_ERROR = 1021300006,  FIDO2_UNKNOWN_ERROR = 1021300007, FIDO2_CONSTRAINT_ERROR = 1021300008, FIDO2_DATA_ERROR = 1021300009, FIDO2_USER_REJECTS = 1021300010,  FIDO2_CONNECT_SERVICE_FAILED = 1021300011, FIDO2_MAX_CRED_NUM_REACHED = 1021300012, FIDO2_INVALID_CTAP_COMMAND = 1021310001, FIDO2_INVALID_PARAMETERS = 1021310002, FIDO2_INVALID_MESSAGE_OR_ATTRIBUTE_LENGTH = 1021310003,  FIDO2_INVALID_CBOR_OR_UNPREDICTABLE = 1021310004, FIDO2_PARSE_CBOR_FAILED = 1021310005, FIDO2_INVALID_CREDENTIALS = 1021310006, FIDO2_NOT_ALLOWED = 1021310007,  FIDO2_USER_VERIFICATION_FAILED = 1021310008, FIDO2_OTHER_ERROR = 1021310009  } | 错误码定义。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| void [HMS_FIDO2_initCreationOptions](passkey.md#ga1d655e31c512e2cb8dfc3c1e616d03aa) ([FIDO2_CredentialCreationOptions](_f_i_d_o2___credential_creation_options.md) \*options) | 初始化FIDO2_CredentialCreationOptions结构。 |
| void [HMS_FIDO2_initTokenBinding](passkey.md#ga46853c19611bf506dca76820b2446c19) ([FIDO2_TokenBinding](_f_i_d_o2___token_binding.md) \*tokenBinding) | 初始化FIDO2_TokenBinding结构体。 |
| void [HMS_FIDO2_initRequestOptions](passkey.md#ga5ae4e44e8d06e0c247308d7329970c3a) ([FIDO2_CredentialRequestOptions](_f_i_d_o2___credential_request_options.md) \*options) | 初始化FIDO2_CredentialRequestOptions结构。 |
| [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) [HMS_FIDO2_getClientCapability](passkey.md#ga3745265749b2776403960fbeece3de77) ([FIDO2_CapabilityArray](_f_i_d_o2___capability_array.md) \*\*capability) | 查询当前设备/版本支持的客户端能力列表。当给定功能的值为true时，表示通行密钥客户端当前支持该能力。 |
| [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) [HMS_FIDO2_getPlatformAuthenticator](passkey.md#ga18b569cb28a659f4282acbb64e198195) ([FIDO2_AuthenticatorMetadataArray](_f_i_d_o2___authenticator_metadata_array.md) \*\*authenticators) | 获取支持的平台身份认证器列表。 |
| [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) [HMS_FIDO2_register](passkey.md#gaaaed812197e7dc4d5f9a3354d5349665) (const [FIDO2_CredentialCreationOptions](_f_i_d_o2___credential_creation_options.md) options, const [FIDO2_TokenBinding](_f_i_d_o2___token_binding.md) tokenBinding, const char \*origin, [FIDO2_PublicKeyAttestationCredential](_f_i_d_o2___public_key_attestation_credential.md) \*\*publicKeyAttestationCredential) | 通行密钥注册。 |
| [FIDO2_ErrorCode](passkey.md#ga759dad4964a084008360c4b99e2ec693) [HMS_FIDO2_authenticate](passkey.md#gaac4365229064efc78dc25dceb7c932a3) (const [FIDO2_CredentialRequestOptions](_f_i_d_o2___credential_request_options.md) options, const [FIDO2_TokenBinding](_f_i_d_o2___token_binding.md) tokenBinding, const char \*origin, [FIDO2_PublicKeyAssertionCredential](_f_i_d_o2___public_key_assertion_credential.md) \*\*publicKeyAssertionCredential) | 基于fido2的认证。 |
| void [HMS_FIDO2_CapabilityArray_Destroy](passkey.md#ga4287e078ad1dbe55804ea73133173949) ([FIDO2_CapabilityArray](_f_i_d_o2___capability_array.md) \*capability) | 释放能力的数组。 |
| void [HMS_FIDO2_AuthenticatorMetadataArray_Destroy](passkey.md#gaa5f5050def714db82bfed358922c897c) ([FIDO2_AuthenticatorMetadataArray](_f_i_d_o2___authenticator_metadata_array.md) \*authenticators) | 释放认证者元数据数组。 |
| void [HMS_FIDO2_PublicKeyAttestationCredential_Destroy](passkey.md#ga10cff1c35e596a604fbd4289abc5696b) ([FIDO2_PublicKeyAttestationCredential](_f_i_d_o2___public_key_attestation_credential.md) \*publicKeyAttestationCredential) | 释放PublicKeyAttestationCredential的结构体。 |
| void [HMS_FIDO2_PublicKeyAssertionCredential_Destroy](passkey.md#gaba286b4df1149f3632d5a44c15a5ee1e) ([FIDO2_PublicKeyAssertionCredential](_f_i_d_o2___public_key_assertion_credential.md) \*publicKeyAssertionCredential) | 释放PublicKeyAssertionCredential的结构体。 |
