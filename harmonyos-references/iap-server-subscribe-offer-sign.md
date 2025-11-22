---
title: 生成优惠签名购买参数-REST API-IAP Kit（应用内支付服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/iap-server-subscribe-offer-sign
generated: '2025-10-18 17:58:08'
---

开发者在促销优惠场景下需要传入JWT格式的jwsRepresentation参数，该参数包含购买订单涉及的优惠及商品信息。JSON Web Token（JWT）是一个开放标准（RFC 7519），定义了一种安全传输信息的方法，具体请参见[jwt.io](https://jwt.io/)。开发者可以使用从[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)下载的私钥签名生成JWT。密钥生成和下载请参见[配置密钥](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-set-necessary-parameters#section12796923310)。创建JWT格式的签名购买参数需要以下几步：

1. 创建JWT Header
2. 创建JWT Payload
3. 创建JWT格式的signature

## 创建JWT Header

Header参数如下：

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| alg | 是 | String | 算法类型，固定为ES256。 |
| typ | 是 | String | Token类型，固定为JWT。 |
| kid | 是 | String | 密钥ID，获取方式请参见[配置密钥](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-set-necessary-parameters#section12796923310)。如果有多个密钥，请使用对JWT进行签名的同一私钥的密钥ID。 |

## 创建JWT Payload

JWT负载包含访问服务端API的一些关键信息，例如密钥颁发者ID、JWT签发时间和JWT到期时间等。JWT负载参数如下：

| 参数 | 是否必选 | 参数类型 | 描述 |
| --- | --- | --- | --- |
| iss | 是 | String | 标识密钥颁发者ID（Issuer ID），获取方式请参见[配置密钥](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-set-necessary-parameters#section12796923310)的说明。 |
| aud | 是 | String | JWT的预期接收者，确保JWT是针对其自身的，固定为iap-v1。 |
| iat | 是 | Long | JWT签发时间，UTC时间戳，以秒为单位。 |
| exp | 是 | Long | JWT到期时间，UTC时间戳，以秒为单位。  （exp-iat）即为JWT的有效期，有效期不能超过1小时。 |
| aid | 是 | String | APP ID，获取方式参见[配置应用身份信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-config-app-identity-info)。 |
| data | 是 | String | 优惠信息扩展信息，为[PurchaseReservedInfo](iap-server-data-model.md#section13876141516408)结构的Json字符串。 |

## 创建JWT格式的signature

使用Header中指定的算法(ES256)以及密钥ID关联的私钥进行签名生成JWT，可以使用各种开源库来创建JWT格式的token，具体请参见[jwt.io](https://jwt.io/)。

### 代码示例

Java

收起

自动换行

深色代码主题

复制

```java
2. import com.auth0.jwt.JWT;
3. import com.auth0.jwt.algorithms.Algorithm;

5. import java.security.KeyFactory;
6. import java.security.NoSuchAlgorithmException;
7. import java.security.interfaces.ECPrivateKey;
8. import java.security.spec.InvalidKeySpecException;
9. import java.security.spec.PKCS8EncodedKeySpec;
10. import java.util.Base64;
11. import java.util.Map;

13. public class JwsRepresentationGenerator {
14. public static String createJwsRepresentation(String signingKey, Map<String, Object> jwtHeader,
15. Map<String, Object> jwtPayload) {
16. try {
17. // Configure a key and download the private key file in AppGallery Connect.
18. byte[] derEncodedSigningKey = Base64.getDecoder().decode(signingKey);
19. KeyFactory keyFactory = KeyFactory.getInstance("EC");
20. PKCS8EncodedKeySpec keySpec = new PKCS8EncodedKeySpec(derEncodedSigningKey);
21. ECPrivateKey ecPrivateKey = (ECPrivateKey) keyFactory.generatePrivate(keySpec);
22. return JWT.create().withHeader(jwtHeader).withPayload(jwtPayload).sign(Algorithm.ECDSA256(ecPrivateKey));
23. } catch (NoSuchAlgorithmException | InvalidKeySpecException e) {
24. // TODO: Need to replace it with the actual business logic.
25. throw new RuntimeException(e);
26. }
27. }
28. }
```
