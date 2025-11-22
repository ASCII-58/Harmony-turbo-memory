---
title: HiTSS-标准库 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/hitss-api-ref
generated: '2025-10-18 19:13:04'
---

## 简介

HiTSS是基于TPM（Trusted Platform Module）2.0规范开发的组件，它提供了访问TPM 2.0芯片的API，包括命令传输接口、系统级接口和序列化反序列化接口，使开发者可以更方便地使用TPM 2.0芯片用于执行各种TPM操作，例如创建密钥、签名验签等，帮助开发者轻松与TPM 2.0芯片进行通信。HiTSS目前只针对鸿蒙电脑企业客户开放。

## HiTSS版本

从API 20开始，HiTSS匹配TCG （Trusted Computing Group）TSS（TPM2 Software Stack）规范版本为：

- TCG TSS 2.0 Overview and Common Structures Specification Version 1.0 Revision 10, September 23 2021
- TCG TSS 2.0 Marshaling/Unmarshaling API Specification Version 1.0 Revision 07, 10 March 2020
- TCG TSS 2.0 System Level API (SAPI) Specification Version 1.1 Revision 36, October 1 2021
- TCG TSS 2.0 TPM Command Transmission Interface (TCTI) API Specification Version 1.0 Revision 18, 24 January 2020

## HiTSS支持的能力

- 命令传输接口，具体内容请参见[HiTSS支持的命令传输接口列表](hitss-api-ref.md#section27781593815)。
- 序列化反序列化接口，具体内容请参见[HiTSS支持的序列化和反序列化接口列表](hitss-api-ref.md#section9142142823511)。
- 系统级接口（由于芯片能力限制，HiTSS只支持部分系统级接口），具体内容请参见[HiTSS支持的系统级接口列表](hitss-api-ref.md#section1705271331)。

## 引入HiTSS能力

1. 开发应用时，在访问命令传输接口或系统级接口前，需要申请权限：ohos.permission.CALL_TPM_CMD，申请方式请参考：[申请使用受限权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions-in-acl)。
2. 如果开发者需要使用HiTSS相关能力，首先请添加头文件。

   收起

   自动换行

   深色代码主题

   复制

   ```c
   1. #include <tss2/tss2_common.h>
   2. #include <tss2/tss2_tpm2_types.h>
   3. #include <tss2/tss2_mu.h>
   4. #include <tss2/tss2_sys.h>
   5. #include <tss2/tss2_tcti.h>
   6. #include <tss2/tss2_tctildr.h>
   ```
3. 其次在CMakeLists.txt中添加以下动态链接库。

   收起

   自动换行

   深色代码主题

   复制

   ```c
   1. libtss2-mu.so
   2. libtss2-sys.so
   3. libtss2-tctildr.so
   ```

## 使用示例

收起

自动换行

深色代码主题

复制

```cpp
1. #include <stdio.h>
2. #include <tss2/tss2_tctildr.h>
3. #include <tss2/tss2_sys.h>
4. #include <tss2/tss2_mu.h>

6. #define SAFE_FREE(p) do { \
7. if ((p) != NULL) { \
8. free(p); \
9. (p) = NULL; \
10. } \
11. } while (false)

13. // 初始化上下文
14. TSS2_SYS_CONTEXT* InitSysCtx()
15. {
16. TSS2_TCTI_CONTEXT *tctiCtx = NULL;
17. const char *nameConf = "hmsa";
18. // nameConf参数字符串中不支持设定conf，conf必须为空
19. // 正确用法
20. // Tss2_TctiLdr_Initialize("hmsa", &tctiCtx);
21. // Tss2_TctiLdr_Initialize("hmsa:", &tctiCtx);
22. // 错误用法
23. // Tss2_TctiLdr_Initialize("hmsa:/dev/tpm0", &tctiCtx);
24. TSS2_RC rc = Tss2_TctiLdr_Initialize(nameConf, &tctiCtx);
25. if (rc != TSS2_RC_SUCCESS) {
26. return NULL;
27. }
28. size_t size = Tss2_Sys_GetContextSize(0);
29. TSS2_SYS_CONTEXT *sysCtx = (TSS2_SYS_CONTEXT *)calloc(1, size);
30. if (sysCtx == nullptr) {
31. return NULL;
32. }
33. TSS2_ABI_VERSION ver = TSS2_ABI_VERSION_CURRENT;
34. rc = Tss2_Sys_Initialize(sysCtx, size, tctiCtx, &ver);
35. if (rc != TSS2_RC_SUCCESS) {
36. Tss2_TctiLdr_Finalize(&tctiCtx);
37. SAFE_FREE(sysCtx);
38. return NULL;
39. }
40. return sysCtx;
41. }

43. // 释放上下文
44. void ReleaseSysCtx(TSS2_SYS_CONTEXT **sysCtx)
45. {
46. TSS2_TCTI_CONTEXT *tctiCtx = NULL;
47. TSS2_RC rc = Tss2_Sys_GetTctiContext(*sysCtx, &tctiCtx);
48. if (rc != TSS2_RC_SUCCESS) {
49. return;
50. }
51. if (tctiCtx != NULL) {
52. Tss2_TctiLdr_Finalize(&tctiCtx);
53. }
54. Tss2_Sys_Finalize(*sysCtx);
55. SAFE_FREE(*sysCtx);
56. }

58. // 通过Sys API获取随机数示例
59. void GetRandomExample()
60. {
61. TSS2_SYS_CONTEXT *sysCtx = InitSysCtx();
62. if (sysCtx == NULL) {
63. return;
64. }
65. TPM2B_DIGEST random = {};
66. TSS2_RC rc = Tss2_Sys_GetRandom(sysCtx, NULL, 32, &random, NULL); // 32: 随机数长度
67. if (rc != TSS2_RC_SUCCESS) {
68. printf("Failed to get random, error:%d.\n", rc);
69. }
70. ReleaseSysCtx(&sysCtx);
71. }

73. // 通过Sys API获取随机数示例
74. void GetRandomExample2()
75. {
76. TSS2_SYS_CONTEXT *sysCtx = InitSysCtx();
77. if (sysCtx == NULL) {
78. return;
79. }
80. TPM2B_DIGEST random = {};
81. do {
82. if (Tss2_Sys_GetRandom_Prepare(sysCtx, 32) != TSS2_RC_SUCCESS) { // 32: 随机数长度
83. break;
84. }
85. if (Tss2_Sys_Execute(sysCtx) != TSS2_RC_SUCCESS) {
86. break;
87. }
88. if (Tss2_Sys_GetRandom_Complete(sysCtx, &random) != TSS2_RC_SUCCESS) {
89. break;
90. }
91. } while(false);
92. ReleaseSysCtx(&sysCtx);
93. }

95. // MU API使用示例
96. void Int32MarshalUnmarshalExample()
97. {
98. INT32 data = 20;
99. uint8_t buffer[sizeof(data)] = { 0 };
100. size_t bufferSize = sizeof(data);
101. // 序列化data
102. TSS2_RC rc = Tss2_MU_INT32_Marshal(data, buffer, bufferSize, NULL);
103. if (rc != TSS2_RC_SUCCESS) {
104. printf("Failed to marshal data, error:%d.\n", rc);
105. }
106. INT32 dest = 0;
107. // 反序列化data，然后打印
108. rc = Tss2_MU_INT32_Unmarshal(buffer, bufferSize, NULL, &dest);
109. if (rc != TSS2_RC_SUCCESS) {
110. printf("Failed to unmarshal data, error:%d.\n", rc);
111. }
112. printf("The unmarshal result is %d.\n", dest);
113. }
```

## 错误码

说明

以下仅介绍HiTSS特有错误码，通用错误码请参考[TCG TSS 2.0 Overview and Common Structures Specification](https://trustedcomputinggroup.org/wp-content/uploads/TSS_Overview_Common_v1_r10_pub09232021.pdf)。

### TSS2_BASE_RC_INTERNAL_ERROR

**错误描述**

内部错误。

**可能原因**

代码内部处理逻辑与预期不符。

**处理步骤**

检查代码逻辑和芯片状态是否正确。

### TSS2_BASE_RC_SAPI_INIT

**错误描述**

SAPI上下文初始化失败。

**可能原因**

参数不正确。

**处理步骤**

检查函数入参是否正确。

### TSS2_BASE_RC_CANCEL

**错误描述**

命令取消错误。

**可能原因**

命令队列已满。

**处理步骤**

尝试重试。

### TSS2_TCTI_RC_MEMORY

**错误描述**

TCTI接口内存错误。

**可能原因**

设备内存不足或其它内存异常。

**处理步骤**

查看设备可用内存是否大于申请内存，并及时清理设备内存。

## 与TCG TSS标准规范的差异

以下类型和结构体与TCG TSS标准规范存在差异，HiTSS在标准规范基础上进行了能力扩充和错误修复。

收起

自动换行

深色代码主题

复制

```objectivec
1. // HiTSS新增宏定义
2. #define TPM2_ST_ATTEST_NV_DIGEST ((TPM2_ST) 0x801C)

4. // HiTSS新增nvDigest字段
5. typedef union TPMU_ATTEST TPMU_ATTEST;
6. union TPMU_ATTEST {
7. TPMS_CERTIFY_INFO certify; /* TPM2_ST_ATTEST_CERTIFY */
8. TPMS_CREATION_INFO creation; /* TPM2_ST_ATTEST_CREATION */
9. TPMS_QUOTE_INFO quote; /* TPM2_ST_ATTEST_QUOTE */
10. TPMS_COMMAND_AUDIT_INFO commandAudit; /* TPM2_ST_ATTEST_COMMAND_AUDIT */
11. TPMS_SESSION_AUDIT_INFO sessionAudit; /* TPM2_ST_ATTEST_SESSION_AUDIT */
12. TPMS_TIME_ATTEST_INFO time; /* TPM2_ST_ATTEST_TIME */
13. TPMS_NV_CERTIFY_INFO nv; /* TPM2_ST_ATTEST_NV */
14. TPMS_NV_DIGEST_CERTIFY_INFO nvDigest; /* TPM2_ST_ATTEST_NV_DIGEST */
15. };

17. // HiTSS新增类型
18. typedef TPM2_KEY_BITS TPMI_TDES_KEY_BITS;

20. // HiTSS新增tdes字段
21. typedef union TPMU_SYM_KEY_BITS TPMU_SYM_KEY_BITS;
22. union TPMU_SYM_KEY_BITS {
23. TPMI_TDES_KEY_BITS tdes; /* TPM2_ALG_TDES */
24. TPMI_AES_KEY_BITS aes; /* TPM2_ALG_AES */
25. TPMI_SM4_KEY_BITS sm4; /* TPM2_ALG_SM4 */
26. TPMI_CAMELLIA_KEY_BITS camellia; /* TPM2_ALG_CAMELLIA */
27. TPM2_KEY_BITS sym;
28. TPMI_ALG_HASH exclusiveOr; /* TPM2_ALG_XOR */
29. TPMS_EMPTY null; /* TPM2_ALG_NULL */
30. };

32. // HiTSS新增tdes字段
33. typedef union TPMU_SYM_MODE TPMU_SYM_MODE;
34. union TPMU_SYM_MODE {
35. TPMI_ALG_SYM_MODE tdes; /* TPM2_ALG_TDES */
36. TPMI_ALG_SYM_MODE aes; /* TPM2_ALG_AES */
37. TPMI_ALG_SYM_MODE sm4; /* TPM2_ALG_SM4 */
38. TPMI_ALG_SYM_MODE camellia; /* TPM2_ALG_CAMELLIA */
39. TPMI_ALG_SYM_MODE sym;
40. TPMS_EMPTY exclusiveOr; /* TPM2_ALG_XOR */
41. TPMS_EMPTY null; /* TPM2_ALG_NULL */
42. };

44. // TCG规范中缺失的定义
45. typedef UINT32 TPM2_AT;

47. // TCG规范中缺失的定义
48. #define TPM2_MAX_AC_CAPABILITIES (TPM2_MAX_CAP_BUFFER / sizeof(TPMS_AC_OUTPUT))

50. // 为方便用户使用，HiTSS新增TPM2B结构体
51. typedef struct {
52. UINT16 size;
53. BYTE buffer[];
54. } TPM2B;

56. // TCG规范中缺失的定义
57. typedef TPM2_HANDLE TPMI_RH_HIERARCHY_POLICY;

59. // TCG规范中错误定义了tag字段的类型，HiTSS进行了修正
60. typedef struct TPMS_AC_OUTPUT TPMS_AC_OUTPUT;
61. struct TPMS_AC_OUTPUT {
62. TPM2_AT tag;
63. UINT32 data;
64. };
```

## 相关参考

- [TCG TSS 2.0 Marshaling/Unmarshaling API Specification](https://trustedcomputinggroup.org/wp-content/uploads/TCG_TSS_Marshaling_Unmarshaling_API_v1p0_r07_pub.pdf)
- [TCG TSS 2.0 System Level API (SAPI) Specification](https://trustedcomputinggroup.org/wp-content/uploads/TSS_SAPI_v1p1_r36_pub10012021.pdf)
- [TCG TSS 2.0 TPM Command Transmission Interface (TCTI) API Specification](https://trustedcomputinggroup.org/wp-content/uploads/TCG_TSS_TCTI_v1p0_r18_pub.pdf)
- [TCG TSS 2.0 Overview and Common Structures Specification](https://trustedcomputinggroup.org/wp-content/uploads/TSS_Overview_Common_v1_r10_pub09232021.pdf)

## HiTSS支持的系统级接口列表

### 命令上下文管理

- Tss2_Sys_GetContextSize
- Tss2_Sys_Initialize
- Tss2_Sys_Finalize
- Tss2_Sys_GetTctiContext

### 命令准备

- Tss2_Sys_SetCmdAuths

### 命令执行

- Tss2_Sys_ExecuteAsync
- Tss2_Sys_ExecuteFinish
- Tss2_Sys_Execute
- Tss2_Sys_GetRspAuths

### TPM命令调用

| Prepare接口 | Complete接口 | 命令接口 |
| --- | --- | --- |
| Tss2_Sys_Startup_Prepare | Tss2_Sys_Startup_Complete | Tss2_Sys_Startup |
| Tss2_Sys_Shutdown_Prepare | Tss2_Sys_Shutdown_Complete | Tss2_Sys_Shutdown |
| Tss2_Sys_SelfTest_Prepare | Tss2_Sys_SelfTest_Complete | Tss2_Sys_SelfTest |
| Tss2_Sys_IncrementalSelfTest_Prepare | Tss2_Sys_IncrementalSelfTest_Complete | Tss2_Sys_IncrementalSelfTest |
| Tss2_Sys_GetTestResult_Prepare | Tss2_Sys_GetTestResult_Complete | Tss2_Sys_GetTestResult |
| Tss2_Sys_StartAuthSession_Prepare | Tss2_Sys_StartAuthSession_Complete | Tss2_Sys_StartAuthSession |
| Tss2_Sys_PolicyRestart_Prepare | Tss2_Sys_PolicyRestart_Complete | Tss2_Sys_PolicyRestart |
| Tss2_Sys_Create_Prepare | Tss2_Sys_Create_Complete | Tss2_Sys_Create |
| Tss2_Sys_Load_Prepare | Tss2_Sys_Load_Complete | Tss2_Sys_Load |
| Tss2_Sys_LoadExternal_Prepare | Tss2_Sys_LoadExternal_Complete | Tss2_Sys_LoadExternal |
| Tss2_Sys_ReadPublic_Prepare | Tss2_Sys_ReadPublic_Complete | Tss2_Sys_ReadPublic |
| Tss2_Sys_ActivateCredential_Prepare | Tss2_Sys_ActivateCredential_Complete | Tss2_Sys_ActivateCredential |
| Tss2_Sys_MakeCredential_Prepare | Tss2_Sys_MakeCredential_Complete | Tss2_Sys_MakeCredential |
| Tss2_Sys_Unseal_Prepare | Tss2_Sys_Unseal_Complete | Tss2_Sys_Unseal |
| Tss2_Sys_ObjectChangeAuth_Prepare | Tss2_Sys_ObjectChangeAuth_Complete | Tss2_Sys_ObjectChangeAuth |
| Tss2_Sys_CreateLoaded_Prepare | Tss2_Sys_CreateLoaded_Complete | Tss2_Sys_CreateLoaded |
| Tss2_Sys_Duplicate_Prepare | Tss2_Sys_Duplicate_Complete | Tss2_Sys_Duplicate |
| Tss2_Sys_Rewrap_Prepare | Tss2_Sys_Rewrap_Complete | Tss2_Sys_Rewrap |
| Tss2_Sys_Import_Prepare | Tss2_Sys_Import_Complete | Tss2_Sys_Import |
| Tss2_Sys_RSA_Encrypt_Prepare | Tss2_Sys_RSA_Encrypt_Complete | Tss2_Sys_RSA_Encrypt |
| Tss2_Sys_RSA_Decrypt_Prepare | Tss2_Sys_RSA_Decrypt_Complete | Tss2_Sys_RSA_Decrypt |
| Tss2_Sys_ECDH_KeyGen_Prepare | Tss2_Sys_ECDH_KeyGen_Complete | Tss2_Sys_ECDH_KeyGen |
| Tss2_Sys_ECDH_ZGen_Prepare | Tss2_Sys_ECDH_ZGen_Complete | Tss2_Sys_ECDH_ZGen |
| Tss2_Sys_ECC_Parameters_Prepare | Tss2_Sys_ECC_Parameters_Complete | Tss2_Sys_ECC_Parameters |
| Tss2_Sys_ZGen_2Phase_Prepare | Tss2_Sys_ZGen_2Phase_Complete | Tss2_Sys_ZGen_2Phase |
| Tss2_Sys_EncryptDecrypt_Prepare | Tss2_Sys_EncryptDecrypt_Complete | Tss2_Sys_EncryptDecrypt |
| Tss2_Sys_EncryptDecrypt2_Prepare | Tss2_Sys_EncryptDecrypt2_Complete | Tss2_Sys_EncryptDecrypt2 |
| Tss2_Sys_Hash_Prepare | Tss2_Sys_Hash_Complete | Tss2_Sys_Hash |
| Tss2_Sys_HMAC_Prepare | Tss2_Sys_HMAC_Complete | Tss2_Sys_HMAC |
| Tss2_Sys_GetRandom_Prepare | Tss2_Sys_GetRandom_Complete | Tss2_Sys_GetRandom |
| Tss2_Sys_StirRandom_Prepare | Tss2_Sys_StirRandom_Complete | Tss2_Sys_StirRandom |
| Tss2_Sys_HashSequenceStart_Prepare | Tss2_Sys_HashSequenceStart_Complete | Tss2_Sys_HashSequenceStart |
| Tss2_Sys_SequenceUpdate_Prepare | Tss2_Sys_SequenceUpdate_Complete | Tss2_Sys_SequenceUpdate |
| Tss2_Sys_SequenceComplete_Prepare | Tss2_Sys_SequenceComplete_Complete | Tss2_Sys_SequenceComplete |
| Tss2_Sys_Certify_Prepare | Tss2_Sys_Certify_Complete | Tss2_Sys_Certify |
| Tss2_Sys_CertifyCreation_Prepare | Tss2_Sys_CertifyCreation_Complete | Tss2_Sys_CertifyCreation |
| Tss2_Sys_Quote_Prepare | Tss2_Sys_Quote_Complete | Tss2_Sys_Quote |
| Tss2_Sys_Commit_Prepare | Tss2_Sys_Commit_Complete | Tss2_Sys_Commit |
| Tss2_Sys_EC_Ephemeral_Prepare | Tss2_Sys_EC_Ephemeral_Complete | Tss2_Sys_EC_Ephemeral |
| Tss2_Sys_VerifySignature_Prepare | Tss2_Sys_VerifySignature_Complete | Tss2_Sys_VerifySignature |
| Tss2_Sys_Sign_Prepare | Tss2_Sys_Sign_Complete | Tss2_Sys_Sign |
| Tss2_Sys_PCR_Extend_Prepare | Tss2_Sys_PCR_Extend_Complete | Tss2_Sys_PCR_Extend |
| Tss2_Sys_PCR_Event_Prepare | Tss2_Sys_PCR_Event_Complete | Tss2_Sys_PCR_Event |
| Tss2_Sys_PCR_Read_Prepare | Tss2_Sys_PCR_Read_Complete | Tss2_Sys_PCR_Read |
| Tss2_Sys_PCR_Allocate_Prepare | Tss2_Sys_PCR_Allocate_Complete | Tss2_Sys_PCR_Allocate |
| Tss2_Sys_PCR_Reset_Prepare | Tss2_Sys_PCR_Reset_Complete | Tss2_Sys_PCR_Reset |
| Tss2_Sys_PolicySigned_Prepare | Tss2_Sys_PolicySigned_Complete | Tss2_Sys_PolicySigned |
| Tss2_Sys_PolicySecret_Prepare | Tss2_Sys_PolicySecret_Complete | Tss2_Sys_PolicySecret |
| Tss2_Sys_PolicyTicket_Prepare | Tss2_Sys_PolicyTicket_Complete | Tss2_Sys_PolicyTicket |
| Tss2_Sys_PolicyOR_Prepare | Tss2_Sys_PolicyOR_Complete | Tss2_Sys_PolicyOR |
| Tss2_Sys_PolicyPCR_Prepare | Tss2_Sys_PolicyPCR_Complete | Tss2_Sys_PolicyPCR |
| Tss2_Sys_PolicyCommandCode_Prepare | Tss2_Sys_PolicyCommandCode_Complete | Tss2_Sys_PolicyCommandCode |
| Tss2_Sys_PolicyCpHash_Prepare | Tss2_Sys_PolicyCpHash_Complete | Tss2_Sys_PolicyCpHash |
| Tss2_Sys_PolicyAuthValue_Prepare | Tss2_Sys_PolicyAuthValue_Complete | Tss2_Sys_PolicyAuthValue |
| Tss2_Sys_PolicyPassword_Prepare | Tss2_Sys_PolicyPassword_Complete | Tss2_Sys_PolicyPassword |
| Tss2_Sys_PolicyGetDigest_Prepare | Tss2_Sys_PolicyGetDigest_Complete | Tss2_Sys_PolicyGetDigest |
| Tss2_Sys_CreatePrimary_Prepare | Tss2_Sys_CreatePrimary_Complete | Tss2_Sys_CreatePrimary |
| Tss2_Sys_HierarchyControl_Prepare | Tss2_Sys_HierarchyControl_Complete | Tss2_Sys_HierarchyControl |
| Tss2_Sys_Clear_Prepare | Tss2_Sys_Clear_Complete | Tss2_Sys_Clear |
| Tss2_Sys_ClearControl_Prepare | Tss2_Sys_ClearControl_Complete | Tss2_Sys_ClearControl |
| Tss2_Sys_HierarchyChangeAuth_Prepare | Tss2_Sys_HierarchyChangeAuth_Complete | Tss2_Sys_HierarchyChangeAuth |
| Tss2_Sys_DictionaryAttackLockReset_Prepare | Tss2_Sys_DictionaryAttackLockReset_Complete | Tss2_Sys_DictionaryAttackLockReset |
| Tss2_Sys_DictionaryAttackParameters_Prepare | Tss2_Sys_DictionaryAttackParameters_Complete | Tss2_Sys_DictionaryAttackParameters |
| Tss2_Sys_ContextSave_Prepare | Tss2_Sys_ContextSave_Complete | Tss2_Sys_ContextSave |
| Tss2_Sys_ContextLoad_Prepare | Tss2_Sys_ContextLoad_Complete | Tss2_Sys_ContextLoad |
| Tss2_Sys_FlushContext_Prepare | Tss2_Sys_FlushContext_Complete | Tss2_Sys_FlushContext |
| Tss2_Sys_EvictControl_Prepare | Tss2_Sys_EvictControl_Complete | Tss2_Sys_EvictControl |
| Tss2_Sys_GetCapability_Prepare | Tss2_Sys_GetCapability_Complete | Tss2_Sys_GetCapability |
| Tss2_Sys_TestParms_Prepare | Tss2_Sys_TestParms_Complete | Tss2_Sys_TestParms |
| Tss2_Sys_NV_DefineSpace_Prepare | Tss2_Sys_NV_DefineSpace_Complete | Tss2_Sys_NV_DefineSpace |
| Tss2_Sys_NV_UndefineSpace_Prepare | Tss2_Sys_NV_UndefineSpace_Complete | Tss2_Sys_NV_UndefineSpace |
| Tss2_Sys_NV_ReadPublic_Prepare | Tss2_Sys_NV_ReadPublic_Complete | Tss2_Sys_NV_ReadPublic |
| Tss2_Sys_NV_Write_Prepare | Tss2_Sys_NV_Write_Complete | Tss2_Sys_NV_Write |
| Tss2_Sys_NV_Increment_Prepare | Tss2_Sys_NV_Increment_Complete | Tss2_Sys_NV_Increment |
| Tss2_Sys_NV_Extend_Prepare | Tss2_Sys_NV_Extend_Complete | Tss2_Sys_NV_Extend |
| Tss2_Sys_NV_SetBits_Prepare | Tss2_Sys_NV_SetBits_Complete | Tss2_Sys_NV_SetBits |
| Tss2_Sys_NV_WriteLock_Prepare | Tss2_Sys_NV_WriteLock_Complete | Tss2_Sys_NV_WriteLock |
| Tss2_Sys_NV_GlobalWriteLock_Prepare | Tss2_Sys_NV_GlobalWriteLock_Complete | Tss2_Sys_NV_GlobalWriteLock |
| Tss2_Sys_NV_Read_Prepare | Tss2_Sys_NV_Read_Complete | Tss2_Sys_NV_Read |
| Tss2_Sys_NV_ReadLock_Prepare | Tss2_Sys_NV_ReadLock_Complete | Tss2_Sys_NV_ReadLock |
| Tss2_Sys_NV_ChangeAuth_Prepare | Tss2_Sys_NV_ChangeAuth_Complete | Tss2_Sys_NV_ChangeAuth |

## HiTSS支持的序列化和反序列化接口列表

| **序列化接口** | **反序列化接口** |
| --- | --- |
| Tss2_MU_INT8_Marshal | Tss2_MU_INT8_Unmarshal |
| Tss2_MU_UINT8_Marshal | Tss2_MU_UINT8_Unmarshal |
| Tss2_MU_INT16_Marshal | Tss2_MU_INT16_Unmarshal |
| Tss2_MU_UINT16_Marshal | Tss2_MU_UINT16_Unmarshal |
| Tss2_MU_INT32_Marshal | Tss2_MU_INT32_Unmarshal |
| Tss2_MU_UINT32_Marshal | Tss2_MU_UINT32_Unmarshal |
| Tss2_MU_INT64_Marshal | Tss2_MU_INT64_Unmarshal |
| Tss2_MU_UINT64_Marshal | Tss2_MU_UINT64_Unmarshal |
| Tss2_MU_BYTE_Marshal | Tss2_MU_BYTE_Unmarshal |
| Tss2_MU_TPM2_ALGORITHM_ID_Marshal | Tss2_MU_TPM2_ALGORITHM_ID_Unmarshal |
| Tss2_MU_TPM2_MODIFIER_INDICATOR_Marshal | Tss2_MU_TPM2_MODIFIER_INDICATOR_Unmarshal |
| Tss2_MU_TPM2_AUTHORIZATION_SIZE_Marshal | Tss2_MU_TPM2_AUTHORIZATION_SIZE_Unmarshal |
| Tss2_MU_TPM2_PARAMETER_SIZE_Marshal | Tss2_MU_TPM2_PARAMETER_SIZE_Unmarshal |
| Tss2_MU_TPM2_KEY_SIZE_Marshal | Tss2_MU_TPM2_KEY_SIZE_Unmarshal |
| Tss2_MU_TPM2_KEY_BITS_Marshal | Tss2_MU_TPM2_KEY_BITS_Unmarshal |
| Tss2_MU_TPM2_SPEC_Marshal | Tss2_MU_TPM2_SPEC_Unmarshal |
| Tss2_MU_TPM2_GENERATED_Marshal | Tss2_MU_TPM2_GENERATED_Unmarshal |
| Tss2_MU_TPM2_ALG_ID_Marshal | Tss2_MU_TPM2_ALG_ID_Unmarshal |
| Tss2_MU_TPM2_ECC_CURVE_Marshal | Tss2_MU_TPM2_ECC_CURVE_Unmarshal |
| Tss2_MU_TPM2_CC_Marshal | Tss2_MU_TPM2_CC_Unmarshal |
| Tss2_MU_TPM2_RC_Marshal | Tss2_MU_TPM2_RC_Unmarshal |
| Tss2_MU_TPM2_CLOCK_ADJUST_Marshal | Tss2_MU_TPM2_CLOCK_ADJUST_Unmarshal |
| Tss2_MU_TPM2_EO_Marshal | Tss2_MU_TPM2_EO_Unmarshal |
| Tss2_MU_TPM2_ST_Marshal | Tss2_MU_TPM2_ST_Unmarshal |
| Tss2_MU_TPM2_SU_Marshal | Tss2_MU_TPM2_SU_Unmarshal |
| Tss2_MU_TPM2_SE_Marshal | Tss2_MU_TPM2_SE_Unmarshal |
| Tss2_MU_TPM2_CAP_Marshal | Tss2_MU_TPM2_CAP_Unmarshal |
| Tss2_MU_TPM2_PT_Marshal | Tss2_MU_TPM2_PT_Unmarshal |
| Tss2_MU_TPM2_PT_PCR_Marshal | Tss2_MU_TPM2_PT_PCR_Unmarshal |
| Tss2_MU_TPM2_PS_Marshal | Tss2_MU_TPM2_PS_Unmarshal |
| Tss2_MU_TPM2_HANDLE_Marshal | Tss2_MU_TPM2_HANDLE_Unmarshal |
| Tss2_MU_TPM2_HT_Marshal | Tss2_MU_TPM2_HT_Unmarshal |
| Tss2_MU_TPM2_RH_Marshal | Tss2_MU_TPM2_RH_Unmarshal |
| Tss2_MU_TPM2_HC_Marshal | Tss2_MU_TPM2_HC_Unmarshal |
| Tss2_MU_TPMA_ALGORITHM_Marshal | Tss2_MU_TPMA_ALGORITHM_Unmarshal |
| Tss2_MU_TPMA_OBJECT_Marshal | Tss2_MU_TPMA_OBJECT_Unmarshal |
| Tss2_MU_TPMA_SESSION_Marshal | Tss2_MU_TPMA_SESSION_Unmarshal |
| Tss2_MU_TPMA_LOCALITY_Marshal | Tss2_MU_TPMA_LOCALITY_Unmarshal |
| Tss2_MU_TPMA_PERMANENT_Marshal | Tss2_MU_TPMA_PERMANENT_Unmarshal |
| Tss2_MU_TPMA_STARTUP_CLEAR_Marshal | Tss2_MU_TPMA_STARTUP_CLEAR_Unmarshal |
| Tss2_MU_TPMA_MEMORY_Marshal | Tss2_MU_TPMA_MEMORY_Unmarshal |
| Tss2_MU_TPMA_CC_Marshal | Tss2_MU_TPMA_CC_Unmarshal |
| Tss2_MU_TPMA_MODES_Marshal | Tss2_MU_TPMA_MODES_Unmarshal |
| Tss2_MU_TPMA_X509_KEY_USAGE_Marshal | Tss2_MU_TPMA_X509_KEY_USAGE_Unmarshal |
| Tss2_MU_TPMI_YES_NO_Marshal | Tss2_MU_TPMI_YES_NO_Unmarshal |
| Tss2_MU_TPMI_DH_OBJECT_Marshal | Tss2_MU_TPMI_DH_OBJECT_Unmarshal |
| Tss2_MU_TPMI_DH_PARENT_Marshal | Tss2_MU_TPMI_DH_PARENT_Unmarshal |
| Tss2_MU_TPMI_DH_PERSISTENT_Marshal | Tss2_MU_TPMI_DH_PERSISTENT_Unmarshal |
| Tss2_MU_TPMI_DH_ENTITY_Marshal | Tss2_MU_TPMI_DH_ENTITY_Unmarshal |
| Tss2_MU_TPMI_DH_PCR_Marshal | Tss2_MU_TPMI_DH_PCR_Unmarshal |
| Tss2_MU_TPMI_SH_AUTH_SESSION_Marshal | Tss2_MU_TPMI_SH_AUTH_SESSION_Unmarshal |
| Tss2_MU_TPMI_SH_HMAC_Marshal | Tss2_MU_TPMI_SH_HMAC_Unmarshal |
| Tss2_MU_TPMI_SH_POLICY_Marshal | Tss2_MU_TPMI_SH_POLICY_Unmarshal |
| Tss2_MU_TPMI_DH_CONTEXT_Marshal | Tss2_MU_TPMI_DH_CONTEXT_Unmarshal |
| Tss2_MU_TPMI_DH_SAVED_Marshal | Tss2_MU_TPMI_DH_SAVED_Unmarshal |
| Tss2_MU_TPMI_RH_HIERARCHY_Marshal | Tss2_MU_TPMI_RH_HIERARCHY_Unmarshal |
| Tss2_MU_TPMI_RH_ENABLES_Marshal | Tss2_MU_TPMI_RH_ENABLES_Unmarshal |
| Tss2_MU_TPMI_RH_HIERARCHY_AUTH_Marshal | Tss2_MU_TPMI_RH_HIERARCHY_AUTH_Unmarshal |
| Tss2_MU_TPMI_RH_HIERARCHY_POLICY_Marshal | Tss2_MU_TPMI_RH_HIERARCHY_POLICY_Unmarshal |
| Tss2_MU_TPMI_RH_PLATFORM_Marshal | Tss2_MU_TPMI_RH_PLATFORM_Unmarshal |
| Tss2_MU_TPMI_RH_OWNER_Marshal | Tss2_MU_TPMI_RH_OWNER_Unmarshal |
| Tss2_MU_TPMI_RH_ENDORSEMENT_Marshal | Tss2_MU_TPMI_RH_ENDORSEMENT_Unmarshal |
| Tss2_MU_TPMI_RH_PROVISION_Marshal | Tss2_MU_TPMI_RH_PROVISION_Unmarshal |
| Tss2_MU_TPMI_RH_CLEAR_Marshal | Tss2_MU_TPMI_RH_CLEAR_Unmarshal |
| Tss2_MU_TPMI_RH_NV_AUTH_Marshal | Tss2_MU_TPMI_RH_NV_AUTH_Unmarshal |
| Tss2_MU_TPMI_RH_LOCKOUT_Marshal | Tss2_MU_TPMI_RH_LOCKOUT_Unmarshal |
| Tss2_MU_TPMI_RH_NV_INDEX_Marshal | Tss2_MU_TPMI_RH_NV_INDEX_Unmarshal |
| Tss2_MU_TPMI_RH_AC_Marshal | Tss2_MU_TPMI_RH_AC_Unmarshal |
| Tss2_MU_TPMI_RH_ACT_Marshal | Tss2_MU_TPMI_RH_ACT_Unmarshal |
| Tss2_MU_TPMI_ALG_HASH_Marshal | Tss2_MU_TPMI_ALG_HASH_Unmarshal |
| Tss2_MU_TPMI_ALG_ASYM_Marshal | Tss2_MU_TPMI_ALG_ASYM_Unmarshal |
| Tss2_MU_TPMI_ALG_SYM_Marshal | Tss2_MU_TPMI_ALG_SYM_Unmarshal |
| Tss2_MU_TPMI_ALG_SYM_OBJECT_Marshal | Tss2_MU_TPMI_ALG_SYM_OBJECT_Unmarshal |
| Tss2_MU_TPMI_ALG_SYM_MODE_Marshal | Tss2_MU_TPMI_ALG_SYM_MODE_Unmarshal |
| Tss2_MU_TPMI_ALG_KDF_Marshal | Tss2_MU_TPMI_ALG_KDF_Unmarshal |
| Tss2_MU_TPMI_ALG_SIG_SCHEME_Marshal | Tss2_MU_TPMI_ALG_SIG_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ECC_KEY_EXCHANGE_Marshal | Tss2_MU_TPMI_ECC_KEY_EXCHANGE_Unmarshal |
| Tss2_MU_TPMI_ST_COMMAND_TAG_Marshal | Tss2_MU_TPMI_ST_COMMAND_TAG_Unmarshal |
| Tss2_MU_TPMI_ALG_MAC_SCHEME_Marshal | Tss2_MU_TPMI_ALG_MAC_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ALG_CIPHER_MODE_Marshal | Tss2_MU_TPMI_ALG_CIPHER_MODE_Unmarshal |
| Tss2_MU_TPMS_EMPTY_Marshal | Tss2_MU_TPMS_EMPTY_Unmarshal |
| Tss2_MU_TPMS_ALGORITHM_DESCRIPTION_Marshal | Tss2_MU_TPMS_ALGORITHM_DESCRIPTION_Unmarshal |
| Tss2_MU_TPMU_HA_Marshal | Tss2_MU_TPMU_HA_Unmarshal |
| Tss2_MU_TPMT_HA_Marshal | Tss2_MU_TPMT_HA_Unmarshal |
| Tss2_MU_TPM2B_DIGEST_Marshal | Tss2_MU_TPM2B_DIGEST_Unmarshal |
| Tss2_MU_TPM2B_DATA_Marshal | Tss2_MU_TPM2B_DATA_Unmarshal |
| Tss2_MU_TPM2B_NONCE_Marshal | Tss2_MU_TPM2B_NONCE_Unmarshal |
| Tss2_MU_TPM2B_AUTH_Marshal | Tss2_MU_TPM2B_AUTH_Unmarshal |
| Tss2_MU_TPM2B_OPERAND_Marshal | Tss2_MU_TPM2B_OPERAND_Unmarshal |
| Tss2_MU_TPM2B_EVENT_Marshal | Tss2_MU_TPM2B_EVENT_Unmarshal |
| Tss2_MU_TPM2B_MAX_BUFFER_Marshal | Tss2_MU_TPM2B_MAX_BUFFER_Unmarshal |
| Tss2_MU_TPM2B_MAX_NV_BUFFER_Marshal | Tss2_MU_TPM2B_MAX_NV_BUFFER_Unmarshal |
| Tss2_MU_TPM2B_TIMEOUT_Marshal | Tss2_MU_TPM2B_TIMEOUT_Unmarshal |
| Tss2_MU_TPM2B_IV_Marshal | Tss2_MU_TPM2B_IV_Unmarshal |
| Tss2_MU_TPMU_NAME_Marshal | Tss2_MU_TPMU_NAME_Unmarshal |
| Tss2_MU_TPM2B_NAME_Marshal | Tss2_MU_TPM2B_NAME_Unmarshal |
| Tss2_MU_TPMS_PCR_SELECT_Marshal | Tss2_MU_TPMS_PCR_SELECT_Unmarshal |
| Tss2_MU_TPMS_PCR_SELECTION_Marshal | Tss2_MU_TPMS_PCR_SELECTION_Unmarshal |
| Tss2_MU_TPMT_TK_CREATION_Marshal | Tss2_MU_TPMT_TK_CREATION_Unmarshal |
| Tss2_MU_TPMT_TK_VERIFIED_Marshal | Tss2_MU_TPMT_TK_VERIFIED_Unmarshal |
| Tss2_MU_TPMT_TK_AUTH_Marshal | Tss2_MU_TPMT_TK_AUTH_Unmarshal |
| Tss2_MU_TPMT_TK_HASHCHECK_Marshal | Tss2_MU_TPMT_TK_HASHCHECK_Unmarshal |
| Tss2_MU_TPMS_ALG_PROPERTY_Marshal | Tss2_MU_TPMS_ALG_PROPERTY_Unmarshal |
| Tss2_MU_TPMS_TAGGED_PROPERTY_Marshal | Tss2_MU_TPMS_TAGGED_PROPERTY_Unmarshal |
| Tss2_MU_TPMS_TAGGED_PCR_SELECT_Marshal | Tss2_MU_TPMS_TAGGED_PCR_SELECT_Unmarshal |
| Tss2_MU_TPMS_TAGGED_POLICY_Marshal | Tss2_MU_TPMS_TAGGED_POLICY_Unmarshal |
| Tss2_MU_TPML_CC_Marshal | Tss2_MU_TPML_CC_Unmarshal |
| Tss2_MU_TPML_CCA_Marshal | Tss2_MU_TPML_CCA_Unmarshal |
| Tss2_MU_TPML_ALG_Marshal | Tss2_MU_TPML_ALG_Unmarshal |
| Tss2_MU_TPML_HANDLE_Marshal | Tss2_MU_TPML_HANDLE_Unmarshal |
| Tss2_MU_TPML_DIGEST_Marshal | Tss2_MU_TPML_DIGEST_Unmarshal |
| Tss2_MU_TPML_DIGEST_VALUES_Marshal | Tss2_MU_TPML_DIGEST_VALUES_Unmarshal |
| Tss2_MU_TPML_PCR_SELECTION_Marshal | Tss2_MU_TPML_PCR_SELECTION_Unmarshal |
| Tss2_MU_TPML_ALG_PROPERTY_Marshal | Tss2_MU_TPML_ALG_PROPERTY_Unmarshal |
| Tss2_MU_TPML_TAGGED_TPM_PROPERTY_Marshal | Tss2_MU_TPML_TAGGED_TPM_PROPERTY_Unmarshal |
| Tss2_MU_TPML_TAGGED_PCR_PROPERTY_Marshal | Tss2_MU_TPML_TAGGED_PCR_PROPERTY_Unmarshal |
| Tss2_MU_TPML_ECC_CURVE_Marshal | Tss2_MU_TPML_ECC_CURVE_Unmarshal |
| Tss2_MU_TPML_TAGGED_POLICY_Marshal | Tss2_MU_TPML_TAGGED_POLICY_Unmarshal |
| Tss2_MU_TPMU_CAPABILITIES_Marshal | Tss2_MU_TPMU_CAPABILITIES_Unmarshal |
| Tss2_MU_TPMS_CAPABILITY_DATA_Marshal | Tss2_MU_TPMS_CAPABILITY_DATA_Unmarshal |
| Tss2_MU_TPMS_CLOCK_INFO_Marshal | Tss2_MU_TPMS_CLOCK_INFO_Unmarshal |
| Tss2_MU_TPMS_TIME_INFO_Marshal | Tss2_MU_TPMS_TIME_INFO_Unmarshal |
| Tss2_MU_TPMS_TIME_ATTEST_INFO_Marshal | Tss2_MU_TPMS_TIME_ATTEST_INFO_Unmarshal |
| Tss2_MU_TPMS_CERTIFY_INFO_Marshal | Tss2_MU_TPMS_CERTIFY_INFO_Unmarshal |
| Tss2_MU_TPMS_QUOTE_INFO_Marshal | Tss2_MU_TPMS_QUOTE_INFO_Unmarshal |
| Tss2_MU_TPMS_COMMAND_AUDIT_INFO_Marshal | Tss2_MU_TPMS_COMMAND_AUDIT_INFO_Unmarshal |
| Tss2_MU_TPMS_SESSION_AUDIT_INFO_Marshal | Tss2_MU_TPMS_SESSION_AUDIT_INFO_Unmarshal |
| Tss2_MU_TPMS_CREATION_INFO_Marshal | Tss2_MU_TPMS_CREATION_INFO_Unmarshal |
| Tss2_MU_TPMS_NV_CERTIFY_INFO_Marshal | Tss2_MU_TPMS_NV_CERTIFY_INFO_Unmarshal |
| Tss2_MU_TPMI_ST_ATTEST_Marshal | Tss2_MU_TPMI_ST_ATTEST_Unmarshal |
| Tss2_MU_TPMU_ATTEST_Marshal | Tss2_MU_TPMU_ATTEST_Unmarshal |
| Tss2_MU_TPMS_ATTEST_Marshal | Tss2_MU_TPMS_ATTEST_Unmarshal |
| Tss2_MU_TPM2B_ATTEST_Marshal | Tss2_MU_TPM2B_ATTEST_Unmarshal |
| Tss2_MU_TPMS_AUTH_COMMAND_Marshal | Tss2_MU_TPMS_AUTH_COMMAND_Unmarshal |
| Tss2_MU_TPMS_AUTH_RESPONSE_Marshal | Tss2_MU_TPMS_AUTH_RESPONSE_Unmarshal |
| Tss2_MU_TPMI_AES_KEY_BITS_Marshal | Tss2_MU_TPMI_AES_KEY_BITS_Unmarshal |
| Tss2_MU_TPMI_SM4_KEY_BITS_Marshal | Tss2_MU_TPMI_SM4_KEY_BITS_Unmarshal |
| Tss2_MU_TPMI_CAMELLIA_KEY_BITS_Marshal | Tss2_MU_TPMI_CAMELLIA_KEY_BITS_Unmarshal |
| Tss2_MU_TPMU_SYM_KEY_BITS_Marshal | Tss2_MU_TPMU_SYM_KEY_BITS_Unmarshal |
| Tss2_MU_TPMU_SYM_MODE_Marshal | Tss2_MU_TPMU_SYM_MODE_Unmarshal |
| Tss2_MU_TPMT_SYM_DEF_Marshal | Tss2_MU_TPMT_SYM_DEF_Unmarshal |
| Tss2_MU_TPMT_SYM_DEF_OBJECT_Marshal | Tss2_MU_TPMT_SYM_DEF_OBJECT_Unmarshal |
| Tss2_MU_TPM2B_SYM_KEY_Marshal | Tss2_MU_TPM2B_SYM_KEY_Unmarshal |
| Tss2_MU_TPMS_SYMCIPHER_PARMS_Marshal | Tss2_MU_TPMS_SYMCIPHER_PARMS_Unmarshal |
| Tss2_MU_TPM2B_LABEL_Marshal | Tss2_MU_TPM2B_LABEL_Unmarshal |
| Tss2_MU_TPMS_DERIVE_Marshal | Tss2_MU_TPMS_DERIVE_Unmarshal |
| Tss2_MU_TPM2B_DERIVE_Marshal | Tss2_MU_TPM2B_DERIVE_Unmarshal |
| Tss2_MU_TPMU_SENSITIVE_CREATE_Marshal | Tss2_MU_TPMU_SENSITIVE_CREATE_Unmarshal |
| Tss2_MU_TPM2B_SENSITIVE_DATA_Marshal | Tss2_MU_TPM2B_SENSITIVE_DATA_Unmarshal |
| Tss2_MU_TPMS_SENSITIVE_CREATE_Marshal | Tss2_MU_TPMS_SENSITIVE_CREATE_Unmarshal |
| Tss2_MU_TPM2B_SENSITIVE_CREATE_Marshal | Tss2_MU_TPM2B_SENSITIVE_CREATE_Unmarshal |
| Tss2_MU_TPMS_SCHEME_HASH_Marshal | Tss2_MU_TPMS_SCHEME_HASH_Unmarshal |
| Tss2_MU_TPMS_SCHEME_ECDAA_Marshal | Tss2_MU_TPMS_SCHEME_ECDAA_Unmarshal |
| Tss2_MU_TPMI_ALG_KEYEDHASH_SCHEME_Marshal | Tss2_MU_TPMI_ALG_KEYEDHASH_SCHEME_Unmarshal |
| Tss2_MU_TPMS_SCHEME_HMAC_Marshal | Tss2_MU_TPMS_SCHEME_HMAC_Unmarshal |
| Tss2_MU_TPMS_SCHEME_XOR_Marshal | Tss2_MU_TPMS_SCHEME_XOR_Unmarshal |
| Tss2_MU_TPMU_SCHEME_KEYEDHASH_Marshal | Tss2_MU_TPMU_SCHEME_KEYEDHASH_Unmarshal |
| Tss2_MU_TPMT_KEYEDHASH_SCHEME_Marshal | Tss2_MU_TPMT_KEYEDHASH_SCHEME_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_RSASSA_Marshal | Tss2_MU_TPMS_SIG_SCHEME_RSASSA_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_RSAPSS_Marshal | Tss2_MU_TPMS_SIG_SCHEME_RSAPSS_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_ECDSA_Marshal | Tss2_MU_TPMS_SIG_SCHEME_ECDSA_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_SM2_Marshal | Tss2_MU_TPMS_SIG_SCHEME_SM2_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_ECSCHNORR_Marshal | Tss2_MU_TPMS_SIG_SCHEME_ECSCHNORR_Unmarshal |
| Tss2_MU_TPMS_SIG_SCHEME_ECDAA_Marshal | Tss2_MU_TPMS_SIG_SCHEME_ECDAA_Unmarshal |
| Tss2_MU_TPMU_SIG_SCHEME_Marshal | Tss2_MU_TPMU_SIG_SCHEME_Unmarshal |
| Tss2_MU_TPMT_SIG_SCHEME_Marshal | Tss2_MU_TPMT_SIG_SCHEME_Unmarshal |
| Tss2_MU_TPMS_ENC_SCHEME_OAEP_Marshal | Tss2_MU_TPMS_ENC_SCHEME_OAEP_Unmarshal |
| Tss2_MU_TPMS_ENC_SCHEME_RSAES_Marshal | Tss2_MU_TPMS_ENC_SCHEME_RSAES_Unmarshal |
| Tss2_MU_TPMS_KEY_SCHEME_ECDH_Marshal | Tss2_MU_TPMS_KEY_SCHEME_ECDH_Unmarshal |
| Tss2_MU_TPMS_KEY_SCHEME_ECMQV_Marshal | Tss2_MU_TPMS_KEY_SCHEME_ECMQV_Unmarshal |
| Tss2_MU_TPMS_SCHEME_MGF1_Marshal | Tss2_MU_TPMS_SCHEME_MGF1_Unmarshal |
| Tss2_MU_TPMS_SCHEME_KDF1_SP800_56A_Marshal | Tss2_MU_TPMS_SCHEME_KDF1_SP800_56A_Unmarshal |
| Tss2_MU_TPMS_SCHEME_KDF2_Marshal | Tss2_MU_TPMS_SCHEME_KDF2_Unmarshal |
| Tss2_MU_TPMS_SCHEME_KDF1_SP800_108_Marshal | Tss2_MU_TPMS_SCHEME_KDF1_SP800_108_Unmarshal |
| Tss2_MU_TPMU_KDF_SCHEME_Marshal | Tss2_MU_TPMU_KDF_SCHEME_Unmarshal |
| Tss2_MU_TPMT_KDF_SCHEME_Marshal | Tss2_MU_TPMT_KDF_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ALG_ASYM_SCHEME_Marshal | Tss2_MU_TPMI_ALG_ASYM_SCHEME_Unmarshal |
| Tss2_MU_TPMU_ASYM_SCHEME_Marshal | Tss2_MU_TPMU_ASYM_SCHEME_Unmarshal |
| Tss2_MU_TPMT_ASYM_SCHEME_Marshal | Tss2_MU_TPMT_ASYM_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ALG_RSA_SCHEME_Marshal | Tss2_MU_TPMI_ALG_RSA_SCHEME_Unmarshal |
| Tss2_MU_TPMT_RSA_SCHEME_Marshal | Tss2_MU_TPMT_RSA_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ALG_RSA_DECRYPT_Marshal | Tss2_MU_TPMI_ALG_RSA_DECRYPT_Unmarshal |
| Tss2_MU_TPMT_RSA_DECRYPT_Marshal | Tss2_MU_TPMT_RSA_DECRYPT_Unmarshal |
| Tss2_MU_TPM2B_PUBLIC_KEY_RSA_Marshal | Tss2_MU_TPM2B_PUBLIC_KEY_RSA_Unmarshal |
| Tss2_MU_TPMI_RSA_KEY_BITS_Marshal | Tss2_MU_TPMI_RSA_KEY_BITS_Unmarshal |
| Tss2_MU_TPM2B_PRIVATE_KEY_RSA_Marshal | Tss2_MU_TPM2B_PRIVATE_KEY_RSA_Unmarshal |
| Tss2_MU_TPM2B_ECC_PARAMETER_Marshal | Tss2_MU_TPM2B_ECC_PARAMETER_Unmarshal |
| Tss2_MU_TPMS_ECC_POINT_Marshal | Tss2_MU_TPMS_ECC_POINT_Unmarshal |
| Tss2_MU_TPM2B_ECC_POINT_Marshal | Tss2_MU_TPM2B_ECC_POINT_Unmarshal |
| Tss2_MU_TPMI_ALG_ECC_SCHEME_Marshal | Tss2_MU_TPMI_ALG_ECC_SCHEME_Unmarshal |
| Tss2_MU_TPMI_ECC_CURVE_Marshal | Tss2_MU_TPMI_ECC_CURVE_Unmarshal |
| Tss2_MU_TPMT_ECC_SCHEME_Marshal | Tss2_MU_TPMT_ECC_SCHEME_Unmarshal |
| Tss2_MU_TPMS_ALGORITHM_DETAIL_ECC_Marshal | Tss2_MU_TPMS_ALGORITHM_DETAIL_ECC_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_RSA_Marshal | Tss2_MU_TPMS_SIGNATURE_RSA_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_RSASSA_Marshal | Tss2_MU_TPMS_SIGNATURE_RSASSA_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_RSAPSS_Marshal | Tss2_MU_TPMS_SIGNATURE_RSAPSS_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_ECC_Marshal | Tss2_MU_TPMS_SIGNATURE_ECC_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_ECDSA_Marshal | Tss2_MU_TPMS_SIGNATURE_ECDSA_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_ECDAA_Marshal | Tss2_MU_TPMS_SIGNATURE_ECDAA_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_SM2_Marshal | Tss2_MU_TPMS_SIGNATURE_SM2_Unmarshal |
| Tss2_MU_TPMS_SIGNATURE_ECSCHNORR_Marshal | Tss2_MU_TPMS_SIGNATURE_ECSCHNORR_Unmarshal |
| Tss2_MU_TPMU_SIGNATURE_Marshal | Tss2_MU_TPMU_SIGNATURE_Unmarshal |
| Tss2_MU_TPMT_SIGNATURE_Marshal | Tss2_MU_TPMT_SIGNATURE_Unmarshal |
| Tss2_MU_TPMU_ENCRYPTED_SECRET_Marshal | Tss2_MU_TPMU_ENCRYPTED_SECRET_Unmarshal |
| Tss2_MU_TPM2B_ENCRYPTED_SECRET_Marshal | Tss2_MU_TPM2B_ENCRYPTED_SECRET_Unmarshal |
| Tss2_MU_TPMI_ALG_PUBLIC_Marshal | Tss2_MU_TPMI_ALG_PUBLIC_Unmarshal |
| Tss2_MU_TPMU_PUBLIC_ID_Marshal | Tss2_MU_TPMU_PUBLIC_ID_Unmarshal |
| Tss2_MU_TPMS_KEYEDHASH_PARMS_Marshal | Tss2_MU_TPMS_KEYEDHASH_PARMS_Unmarshal |
| Tss2_MU_TPMS_ASYM_PARMS_Marshal | Tss2_MU_TPMS_ASYM_PARMS_Unmarshal |
| Tss2_MU_TPMS_RSA_PARMS_Marshal | Tss2_MU_TPMS_RSA_PARMS_Unmarshal |
| Tss2_MU_TPMS_ECC_PARMS_Marshal | Tss2_MU_TPMS_ECC_PARMS_Unmarshal |
| Tss2_MU_TPMU_PUBLIC_PARMS_Marshal | Tss2_MU_TPMU_PUBLIC_PARMS_Unmarshal |
| Tss2_MU_TPMT_PUBLIC_PARMS_Marshal | Tss2_MU_TPMT_PUBLIC_PARMS_Unmarshal |
| Tss2_MU_TPMT_PUBLIC_Marshal | Tss2_MU_TPMT_PUBLIC_Unmarshal |
| Tss2_MU_TPM2B_PUBLIC_Marshal | Tss2_MU_TPM2B_PUBLIC_Unmarshal |
| Tss2_MU_TPM2B_TEMPLATE_Marshal | Tss2_MU_TPM2B_TEMPLATE_Unmarshal |
| Tss2_MU_TPM2B_PRIVATE_VENDOR_SPECIFIC_Marshal | Tss2_MU_TPM2B_PRIVATE_VENDOR_SPECIFIC_Unmarshal |
| Tss2_MU_TPMU_SENSITIVE_COMPOSITE_Marshal | Tss2_MU_TPMU_SENSITIVE_COMPOSITE_Unmarshal |
| Tss2_MU_TPMT_SENSITIVE_Marshal | Tss2_MU_TPMT_SENSITIVE_Unmarshal |
| Tss2_MU_TPM2B_SENSITIVE_Marshal | Tss2_MU_TPM2B_SENSITIVE_Unmarshal |
| Tss2_MU__PRIVATE_Marshal | Tss2_MU__PRIVATE_Unmarshal |
| Tss2_MU_TPM2B_PRIVATE_Marshal | Tss2_MU_TPM2B_PRIVATE_Unmarshal |
| Tss2_MU_TPMS_ID_OBJECT_Marshal | Tss2_MU_TPMS_ID_OBJECT_Unmarshal |
| Tss2_MU_TPM2B_ID_OBJECT_Marshal | Tss2_MU_TPM2B_ID_OBJECT_Unmarshal |
| Tss2_MU_TPM2_NV_INDEX_Marshal | Tss2_MU_TPM2_NV_INDEX_Unmarshal |
| Tss2_MU_TPM2_NT_Marshal | Tss2_MU_TPM2_NT_Unmarshal |
| Tss2_MU_TPMS_NV_PIN_COUNTER_PARAMETERS_Marshal | Tss2_MU_TPMS_NV_PIN_COUNTER_PARAMETERS_Unmarshal |
| Tss2_MU_TPMA_NV_Marshal | Tss2_MU_TPMA_NV_Unmarshal |
| Tss2_MU_TPMS_NV_PUBLIC_Marshal | Tss2_MU_TPMS_NV_PUBLIC_Unmarshal |
| Tss2_MU_TPM2B_NV_PUBLIC_Marshal | Tss2_MU_TPM2B_NV_PUBLIC_Unmarshal |
| Tss2_MU_TPM2B_CONTEXT_SENSITIVE_Marshal | Tss2_MU_TPM2B_CONTEXT_SENSITIVE_Unmarshal |
| Tss2_MU_TPMS_CONTEXT_DATA_Marshal | Tss2_MU_TPMS_CONTEXT_DATA_Unmarshal |
| Tss2_MU_TPM2B_CONTEXT_DATA_Marshal | Tss2_MU_TPM2B_CONTEXT_DATA_Unmarshal |
| Tss2_MU_TPMS_CONTEXT_Marshal | Tss2_MU_TPMS_CONTEXT_Unmarshal |
| Tss2_MU_TPMS_CREATION_DATA_Marshal | Tss2_MU_TPMS_CREATION_DATA_Unmarshal |
| Tss2_MU_TPM2B_CREATION_DATA_Marshal | Tss2_MU_TPM2B_CREATION_DATA_Unmarshal |
| Tss2_MU_TPMS_ACT_DATA_Marshal | Tss2_MU_TPMS_ACT_DATA_Unmarshal |
| Tss2_MU_TPMA_ACT_Marshal | Tss2_MU_TPMA_ACT_Unmarshal |
| Tss2_MU_TPM2_AT_Marshal | Tss2_MU_TPM2_AT_Unmarshal |
| Tss2_MU_TPMS_NV_DIGEST_CERTIFY_INFO_Marshal | Tss2_MU_TPMS_NV_DIGEST_CERTIFY_INFO_Unmarshal |
| Tss2_MU_TPMI_TDES_KEY_BITS_Marshal | Tss2_MU_TPMI_TDES_KEY_BITS_Unmarshal |
| Tss2_MU_TPMS_AC_OUTPUT_Marshal | Tss2_MU_TPMS_AC_OUTPUT_Unmarshal |
| Tss2_MU_TPML_ACT_DATA_Marshal | Tss2_MU_TPML_ACT_DATA_Unmarshal |
| Tss2_MU_TPML_AC_CAPABILITIES_Marshal | Tss2_MU_TPML_AC_CAPABILITIES_Unmarshal |

## HiTSS支持的命令传输接口列表

- Tss2_TctiLdr_Initialize
- Tss2_TctiLdr_Initialize_Ex
- Tss2_TctiLdr_Finalize
- Tss2_TctiLdr_GetInfo
- Tss2_TctiLdr_FreeInfo
