---
title: 公共说明-REST API-Payment Kit（鸿蒙支付服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/payment-rest-overview
generated: '2025-10-18 18:39:57'
---

## HTTPS安全要求

- 所有的API请求必须使用HTTPS。
- 支持的TLS协议版本：1.2 / 1.3。
- 支持的加密套件列表：

  收起

  自动换行

  深色代码主题

  复制

  ```undefined
  1. TLS_CHACHA20_POLY1305_SHA256
  2. TLS_AES_128_GCM_SHA256
  3. TLS_AES_256_GCM_SHA384
  4. TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
  5. TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  ```

## HTTP方法说明

当前Payment Kit对外接口涉及GET及POST两种HTTP METHOD。

- **GET**：对应于查询场景。适用于从服务器查询资源数据，如查询订单信息、查询签约信息等。
- **POST**：对应于新建/更新资源场景，如预下单、退款请求等。

## 数据格式

请求和响应报文统一使用JSON格式。

## 字符编码

Payment Kit所有请求默认支持UTF-8编码，如采用其他编码格式的报文可能导致验签失败、字段解析失败等问题。

HTTP METHOD方式为GET的接口请求，请求URL如涉及参数拼接，拼接后完整的请求URL不建议带特殊字符。如有需要，建议对URL中的特殊字符进行编码处理。URL特殊字符参考但不限于：

|  |
| --- |
| +, 空格, ?, %, #, &, = |

## 认证授权

- **认证(Authentication)**：认证操作确认调用者身份，防抵赖和数据篡改。所有对商户开放接口均需要商户在请求头中传递[PayMercAuth](payment-model.md#section11744172016145)字段，在开放网关认证通过后方可进行后续流程。
- **授权(Authorization)**：授权确保给定接口仅特定调用者才有权限调用。部分接口仅特定商户申请开通后方可使用。

## 签名规则

**签名场景：**商户云侧请求的请求头中参数签名。

**签名算法：**SHA256WithRSA/PSS 或者 SM2。

**开发步骤：**

1. 筛选：排除请求JSON串中sign字段，只保留sign以外的其他字段。
2. 排序拼接：按key值的ASCII码顺序排序，并使用&拼接，列表场景使用符号“=”连接。

   具体可参考[示例代码](https://gitee.com/harmonyos_samples/paymentkit-sample-code-serverdemo-java)引入华为支付提供[Maven依赖（pay-java）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-server-connect#section379431652315)中SignStringUtil.java类的signString方法，排序拼接结果示例如下：

   收起

   自动换行

   深色代码主题

   复制

   ```bash
   1. "allocationType=DELAY_ORDER_ALLOCATION&callbackUrl=https://www.xxxxxx.com/hw/pay/callback&currency=CNY&mercNo=xxxxxx&mercOrderNo=xxxxxx&totalAmount=2&tradeSummary=杂志报刊"
   ```
3. 签名：调用给定算法对排序后的串完成签名。

   **SHA256WithRSA/PSS：**具体可参考[示例代码](https://gitee.com/harmonyos_samples/paymentkit-sample-code-serverdemo-java)引入华为支付提供[Maven依赖（pay-java）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-server-connect#section379431652315)中RSAUtils.java类的signByRSAWithPSS方法。

   **SM2：**具体可参考[Maven依赖（pay-java）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-server-connect#section379431652315)中Sm2Utils.java类中的sign方法。

   加签内容参考：

   收起

   自动换行

   深色代码主题

   复制

   ```cangjie
   1. POST请求：POST https://petalpay-developer.cloud.huawei.com.cn/api/v2/aggr/preorder/create/app
   2. {
   3. "appId": "5765880207854262xxx",
   4. "callbackUrl": "https://www.xxx.com/hw_notify",
   5. "currency": "CNY",
   6. "mercNo": "101723200xxx",
   7. "mercOrderNo": "2405171027547xxx",
   8. "payload": "shop|h8ahnJA8xxRXVw",
   9. "totalAmount": 5,
   10. "tradeSummary": "test",
   11. "subOrders": [
   12. {
   13. "mercNo": "101723200xxx",
   14. "mercOrderNo": "abcxxx1"
   15. },
   16. {
   17. "mercNo": "101723201xxx",
   18. "mercOrderNo": "abcxxx2"
   19. }
   20. ]
   21. }
   22. 加签内容：appId=5765880207854262xxx&callbackUrl=https://www.xxx.com/hw_notify&currency=CNY&mercNo=101723200xxx&mercOrderNo=2405171027547xxx&payload=shop|h8ahnJA8xxRXVw&subOrders=mercNo=101723200xxx&mercOrderNo=abcxxx1,mercNo=101723201xxx&mercOrderNo=abcxxx2&totalAmount=5&tradeSummary=test

   24. GET请求：GET https://petalpay-developer.cloud.huawei.com.cn/api/v2/aggr/transactions/merc-orders/20240507000000041809599950090xxx?mercNo=101540000089&sdkVersion=1.0.0
   25. 加签内容：/api/v2/aggr/transactions/merc-orders/20240507000000041809599950090xxx?mercNo=101540000089&sdkVersion=1.0.0
   ```

注意

字段值设置为null时，字段可不参与签名，设置为空字符时，则必须参与签名。

### 常用语言SHA256WithRSA/PSS加签示例代码参考

**go语言**

加签实现示例代码：

收起

自动换行

深色代码主题

复制

```go
1. package main
2. import (
3. "crypto"
4. "crypto/rand"
5. "crypto/rsa"
6. "crypto/sha256"
7. "crypto/x509"
8. "encoding/base64"
9. "fmt"
10. "testing"
11. )
12. func signSha256WithRsaPSS(message, privateKeyStr string) (string, error) {
13. privateKey, err := getPrivateKey(privateKeyStr)
14. if err != nil {
15. return "", err
16. }
17. hasher := sha256.New()
18. hasher.Write([]byte(message))
19. hashedMessage := hasher.Sum(nil)
20. opts := rsa.PSSOptions{
21. SaltLength: rsa.PSSSaltLengthEqualsHash,
22. Hash:       crypto.SHA256,
23. }
24. signature, err := rsa.SignPSS(rand.Reader, privateKey, crypto.SHA256, hashedMessage, &opts)
25. if err != nil {
26. return "", err
27. }
28. return base64.StdEncoding.EncodeToString(signature), nil
29. }

31. func getPrivateKey(privateKeyStr string) (*rsa.PrivateKey, error) {
32. decoded, err := base64.StdEncoding.DecodeString(privateKeyStr)
33. if err != nil {
34. return nil, err
35. }
36. privateKey, err := x509.ParsePKCS8PrivateKey(decoded)
37. if err != nil {
38. return nil, err
39. }
40. rsaPrivateKey, ok := privateKey.(*rsa.PrivateKey)
41. if !ok {
42. return nil, err
43. }
44. return rsaPrivateKey, nil
45. }

47. func TestRsaSign(t *testing.T) {
48. signature, err := signSha256WithRsaPSS("加签排序拼接内容","私钥")
49. fmt.Println(signature, err)
50. }
```

**JavaScript语言**

javascript可通过jsrsasign模块实现，如已[安装node环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-certificates-config#li971411417543)，可执行如下命令安装jsrsasign模块。

收起

自动换行

深色代码主题

复制

```undefined
1. npm install jsrsasign
```

加签实现示例代码：

收起

自动换行

深色代码主题

复制

```javascript
1. const jsrsasign = require('jsrsasign');
2. function signSha256WithRsaPSS(plainData, privateStr) {
3. let rsa = new jsrsasign.RSAKey();
4. // PEM 格式的私钥
5. const priKey = `-----BEGIN PRIVATE KEY-----\n${privateStr}\n-----END PRIVATE KEY-----\n`;
6. rsa = jsrsasign.KEYUTIL.getKey(priKey);
7. const sig = new jsrsasign.KJUR.crypto.Signature({
8. alg: 'SHA256withRSAandMGF1',
9. });
10. sig.init(rsa);
11. sig.updateString(plainData);
12. return jsrsasign.hextob64(sig.sign());
13. }
14. let signature = signSha256WithRsaPSS("加签排序拼接内容","私钥");
15. console.info(signature)
```

**python语言**

python可通过cryptography模块实现，可先执行如下命令安装cryptography模块：

收起

自动换行

深色代码主题

复制

```undefined
1. pip install cryptography
```

加签实现示例代码：

收起

自动换行

深色代码主题

复制

```python
1. import base64

3. from cryptography.hazmat.primitives import hashes
4. from cryptography.hazmat.primitives.asymmetric import padding
5. from cryptography.hazmat.backends import default_backend
6. from cryptography.hazmat.primitives.serialization import load_pem_private_key, load_pem_public_key

8. def signSha256WithRsaPSS(private_key_str, message):
9. # PEM 格式的私钥
10. prikey_content = "-----BEGIN PRIVATE KEY-----\n" + private_key_str +"\n-----END PRIVATE KEY-----\n";
11. private_key = load_pem_private_key(data=prikey_content.encode("utf-8"), password=None, backend=default_backend())

13. # 使用 RSA-PSS 算法生成签名
14. signature = private_key.sign(
15. message.encode("utf-8"),
16. padding.PSS(
17. mgf=padding.MGF1(hashes.SHA256()),
18. salt_length=padding.PSS.DIGEST_LENGTH
19. ),
20. hashes.SHA256()
21. )
22. return base64.b64encode(signature).decode('utf-8')

24. message = "加签排序拼接内容"
25. private_key_str = "私钥"
26. signature = signSha256WithRsaPSS(private_key_str, message)
27. print(signature)
```

**php语言**

php可通过phpseclib加密库实现，如已安装composer环境，可先通过以下命令导入phpseclib：

收起

自动换行

深色代码主题

复制

```bash
1. composer require phpseclib/phpseclib
```

phpseclib2加签实现示例代码：

收起

自动换行

深色代码主题

复制

```php
1. <?php
2. require_once 'vendor/autoload.php';
3. use phpseclib\Crypt\RSA;

5. function signSha256WithRsaPSS($content, $privateKeyStr) {
6. try {
7. $privateKey = "-----BEGIN PRIVATE KEY-----\n" . $privateKeyStr ."\n-----END PRIVATE KEY-----";
8. $signer = new \phpseclib\Crypt\RSA();
9. $signer->loadKey($privateKey, $password = false);
10. $signer->setHash('sha256');
11. $signer->setSignatureMode(RSA::SIGNATURE_PSS);
12. $signer->setMGFHash('sha256');
13. $signature = $signer->sign($content);

15. $sign = base64_encode($signature);
16. return $sign;
17. } catch (Exception $e) {
18. echo $e->getMessage();
19. }
20. return null;
21. }
22. $data = "加签排序拼接内容";
23. $privateKeyStr = "私钥";
24. echo signSha256WithRsaPSS($data, $privateKeyStr)
25. ?>
```

phpseclib3加签实现示例代码：

收起

自动换行

深色代码主题

复制

```php
1. <?php
2. require_once 'vendor/autoload.php';

4. use phpseclib3\Crypt\PublicKeyLoader;
5. use phpseclib3\Crypt\RSA;

7. function signSha256WithRsaPSS($data,$rsa_key){
8. $key = "-----BEGIN PRIVATE KEY-----\n" . $rsa_key . "-----END PRIVATE KEY-----";
9. $private = PublicKeyLoader::load($key, $password = false);
10. $private = $private->withPadding(RSA::SIGNATURE_PSS);
11. return base64_encode($private->sign($data));
12. }

14. $data = "加签排序拼接内容";
15. $privateKeyStr = "私钥";
16. echo signSha256WithRsaPSS($data, $privateKeyStr);
17. ?>
```

**C#语言**

C#可通过BouncyCastle库来实现，如已安装 [.NET SDK](https://dotnet.microsoft.com/download)，可先执行如下命令添加BouncyCastle：

收起

自动换行

深色代码主题

复制

```csharp
1. dotnet add package BouncyCastle
```

加签实现示例代码：

收起

自动换行

深色代码主题

复制

```csharp
1. using System.Text;
2. using Org.BouncyCastle.OpenSsl;
3. using Org.BouncyCastle.Crypto;
4. using Org.BouncyCastle.Crypto.Parameters;
5. using Org.BouncyCastle.Security;
6. using Org.BouncyCastle.Crypto.Signers;
7. using Org.BouncyCastle.Crypto.Engines;
8. using Org.BouncyCastle.Crypto.Digests;
9. class SignProgram
10. {
11. public static void Main(string[] args)
12. {
13. string res = RSASign("加签排序拼接内容","私钥");
14. Console.WriteLine("result：" + res);
15. }
16. public static string RSASign(string datastr,string privateStr)
17. {
18. var priKey = "-----BEGIN PRIVATE KEY-----\n"+ privateStr +"\n-----END PRIVATE KEY-----\n";
19. byte[] data = Encoding.UTF8.GetBytes(datastr);
20. // 创建PSS签名器
21. var signer = new PssSigner(new RsaEngine(), new Sha256Digest());
22. AsymmetricKeyParameter rsaPrivateKey = null;
23. using (var stringReader = new StringReader(priKey))
24. {
25. var pemReader = new PemReader(stringReader);
26. rsaPrivateKey = pemReader.ReadObject() as AsymmetricKeyParameter;
27. }
28. signer.Init(true, new ParametersWithRandom(rsaPrivateKey, new SecureRandom()));
29. signer.BlockUpdate(data, 0, data.Length);
30. byte[] signature = signer.GenerateSignature();
31. return Convert.ToBase64String(signature);
32. }
33. }
```

## 验签规则

**验签场景****：**商户需要对来自Payment Kit服务器的信息做验签，验证签名信息身份来自Payment Kit服务器。商户服务器对华为支付服务器返回的回调通知请求参数和退款通知请求参数验签。

**验签算法****：**SM2。

**开发步骤：**确认验证签名的公钥证书、确认参与签名字段将待签名字段转换为“key=value”并以符号“&”拼接、使用验签方法验证签名。

1. 获取华为支付公钥，此处公钥证书为[华为支付商户平台](https://petalpay-merchant.cloud.huawei.com/)获取的证书，可参见[下载华为支付证书](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-certificates-config#section377312802116)。
2. 获取参与签名的字段，转换为map并将map的“key-value”排序后以符号“&”拼接。
3. 使用SM2算法进行验签，具体参考[示例代码](https://gitee.com/harmonyos_samples/paymentkit-sample-code-serverdemo-java)引入华为支付提供[Maven依赖（pay-java）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-server-connect)中VerifyTools.java类的verifySign方法。

注意

因业务发展需要，接口字段可能发生变动，建议验签功能实现可扩展——即“先对回调通知的请求体进行验签处理，再转换成业务对象处理”，以确保在字段有变化时也可以正常验签。

### 常用语言SM2验签示例代码参考

**JavaScript语言**

javascript可通过sm-crypto模块实现，如已[安装node环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-certificates-config#li971411417543)，可执行如下命令安装：

收起

自动换行

深色代码主题

复制

```undefined
1. npm install sm-crypto
```

验签实现示例代码：

收起

自动换行

深色代码主题

复制

```javascript
1. const SmCrypto = require('sm-crypto');
2. function signSM2Verify(plainData, sign, publicStr) {
3. let signHex1 = base64ToHex(sign)
4. console.info("plainData: " + plainData)
5. console.info("sign: " + sign)
6. console.info("sign hex: " + signHex1)
7. return SmCrypto.sm2.doVerifySignature(plainData, signHex1, publicStr, {
8. hash: true,
9. der: true
10. })
11. }
12. function base64ToHex(base64String) {
13. const buffer = Buffer.from(base64String, 'base64');
14. return buffer.toString('hex');
15. }
16. let signSM2VerifyRes = signSM2Verify(
17. "验签排序拼接内容",
18. "验签sign",
19. "验签公钥"
20. );
21. console.info(signSM2VerifyRes)
```

## 通知回调接口说明

- 对于回调通知，如果Payment Kit未收到application/json类型响应的数据，或收到应答数据不是{"resultCode":"000000","resultDesc":"Success."} ，Payment Kit会通过一定的周期定期重新发起通知，但不保证通知最终能成功。
- 相同通知可能多次重复发送给商户服务器，商户服务器需要正确实现以应对重复请求，处理建议：
  - 在商户服务器收到通知进行业务处理前先检查对应业务状态，对于未处理过的场景才进行业务处理。已处理的场景则直接返回成功。
  - 在业务处理时，合理设计同步机制防止并发问题。
- 如果在预期时间内未收到Payment Kit的回调请求，请排查提供的callbackUrl网络是否连通。如排除网络连通性问题，请调用同步查询接口确认订单状态。排查建议：
  - 确认callbackUrl为商户系统真实地址，保证url中的域名或IP是外网可以正常访问的。不能填写localhost、127.0.0.1、192.168.x.x、10.xx.xx.xx等。
  - callbackUrl必须为https://开头的完整地址。
- 对于收到的异步回调请求，请务必进行验签处理并在验签通过后进行后续业务流程。否则可能因为信息泄露导致对商户潜在的攻击，造成资金损失。
- 因商户自身系统实现问题导致的业务异常，资金损失，由商户自行承担。
- 如商户对支付回调地址有IP防火墙策略限制，需要对以下网段开通允许名单，后续有变动时会在此处更新。
  - 124.70.118.0/24
  - 139.159.166.0/24
- 商户系统收到回调通知时，需要在**3秒内**返回应答响应，否则华为支付会认为通知失败，会触发重试机制。
- 商户系统收到异步通知并返回{"resultCode":"000000","resultDesc":"Success."}时，服务器异步通知参数callbackId才会失效。同一个异步通知请求的多次重试callbackId是不变的。

**接口约束**

- 请勿将开发者的服务器的IP允许清单设置成用于限制华为的出口IP地址。IP允许清单本身并不能提高安全性且会给业务发展带来约束，在消息层面已有更安全的RSA签名机制条件下，没有存在价值。若开发者不遵守此约定带来的后果将由开发者自行承担。
- 地址必须支持HTTPS协议且具有合法商用证书，否则无法正常接收通知消息。
- 支持的TLS协议版本：1.2 / 1.3。
- 支持的加密套件列表：

  收起

  自动换行

  深色代码主题

  复制

  ```undefined
  1. TLS_DHE_RSA_WITH_AES_128_GCM_SHA256
  2. TLS_DHE_RSA_WITH_AES_256_GCM_SHA384
  3. TLS_DHE_DSS_WITH_AES_128_GCM_SHA256
  4. TLS_DHE_DSS_WITH_AES_256_GCM_SHA384
  5. TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
  6. TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  7. TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
  8. TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  9. TLS_AES_128_GCM_SHA256
  ```
