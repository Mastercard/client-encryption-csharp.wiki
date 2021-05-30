## Table of Contents
- [Overview](#overview)
- [Configurations](#configurations)
    - [MDES Token Connect](#mdes-token-connect)
    - [MDES Digital Enablement API](#mdes-digital-enablement-api)
    - [Installment APIs](#installment-apis)
    - [Payment Account Management](#payment-account-management)
    - [Payment Account Reference Inquiry](#payment-account-reference-inquiry)
    - [Mastercard QR for Merchant Aggregators](#mastercard-qr-for-merchant-aggregators)
    - [Mastercard Directory Services](#mastercard-directory-services)
    - [Buyer Payment Agent](#buyer-payment-agent)
    - [Supplier Payment Agent](#supplier-payment-agent)

## Overview <a name="overview"></a>
Predefined service configurations for the [C# client encryption](https://github.com/Mastercard/client-encryption-csharp) library.

## Configurations <a name="configurations"></a>

### MDES Token Connect <a name="mdes-token-connect"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.pushFundingAccount.encryptedPayload.encryptedData", "$.pushFundingAccount.encryptedPayload")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithOaepPaddingDigestAlgorithm("SHA-512")
        .WithEncryptedValueFieldName("encryptedData")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .WithEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Hex)
        .Build();
```

### MDES Digital Enablement API <a name="mdes-digital-enablement-api"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.cardInfo.encryptedData", "$.cardInfo") // Before version 1.2.9
        .WithEncryptionPath("$.fundingAccountInfo.encryptedPayload.encryptedData", "$.fundingAccountInfo.encryptedPayload")
        .WithEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .WithDecryptionPath("$.tokenDetail", "$.tokenDetail.encryptedData")
        .WithDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithDecryptionKey(decryptionKey)
        .WithOaepPaddingDigestAlgorithm("SHA-512")
        .WithEncryptedValueFieldName("encryptedData")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .WithEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Hex)
        .Build();
```

### Installment APIs <a name="installment-apis-for-financial-and-non-financial-institutions"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.calculatorReqData.primaryAccountNumber", "$.calculatorReqData")
        .WithEncryptionPath("$.configReqData.primaryAccountNumber", "$.configReqData")
        .WithEncryptionPath("$.processInstallmentReqData.primaryAccountNumber", "$.processInstallmentReqData")
        .WithEncryptionPath("$.receiveIssuerApprReqData.primaryAccountNumber", "$.receiveIssuerApprReqData")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithOaepPaddingDigestAlgorithm("SHA-256")
        .WithEncryptedValueFieldName("primaryAccountNumber")
        .WithEncryptedKeyFieldName("wrappedKey")
        .WithIvFieldName("iv")
        .WithValueEncoding(FieldValueEncoding.Base64)
        .Build();
```

### Payment Account Management <a name="payment-account-management"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .WithDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithDecryptionKey(decryptionKey)
        .WithOaepPaddingDigestAlgorithm("SHA-512")
        .WithEncryptedValueFieldName("encryptedData")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .WithEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Hex)
        .Build();
```

### Payment Account Reference Inquiry <a name="payment-account-reference-inquiry"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.encryptedPayload.encryptedData", "$.encryptedPayload")
        .WithDecryptionPath("$.encryptedPayload", "$.encryptedPayload.encryptedData")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithDecryptionKey(decryptionKey)
        .WithOaepPaddingDigestAlgorithm("SHA-512")
        .WithEncryptedValueFieldName("encryptedData")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .WithEncryptionCertificateFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Hex)
        .Build();
```

### Mastercard QR for Merchant Aggregators <a name="mastercard-qr-for-merchant-aggregators"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithDecryptionPath("$", "$.items")
        .WithDecryptionKey(decryptionKey)
        .WithOaepPaddingDigestAlgorithm("SHA-512")
        .WithEncryptedValueFieldName("items")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepHashingAlgorithm")
        .WithValueEncoding(FieldValueEncoding.Base64)
        .Build();
```

### Mastercard Directory Services <a name="mastercard-directory-services"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$", "$.encrypted_payload")
        .WithDecryptionPath("$.encrypted_payload", "$")
        .WithEncryptionCertificate(encryptionCertificate)
        .WithDecryptionKey(decryptionKey)
        .WithOaepPaddingDigestAlgorithm("SHA-256")
        .WithEncryptedValueFieldName("data")
        .WithEncryptedKeyHeaderName("x-encrypted-key")
        .WithIvHeaderName("x-iv")
        .WithOaepPaddingDigestAlgorithmHeaderName("x-oaep-hashing-algorithm")
        .WithEncryptionKeyFingerprintHeaderName("x-public-key-fingerprint")
        .WithValueEncoding(FieldValueEncoding.Base64)
        .Build();
```

### Buyer Payment Agent <a name="buyer-payment-agent"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionCertificate(encryptionCertificate) 
        .WithDecryptionKey(decryptionKey) 
        .WithEncryptionPath("$.card", "$.encryptedCard") 
        .WithDecryptionPath("$.encryptedCard", "$.card") 
        .WithOaepPaddingDigestAlgorithm("SHA-256") 
        .WithEncryptedValueFieldName("encryptedValue") 
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv") 
        .WithOaepPaddingDigestAlgorithmFieldName("oaepPaddingDigestAlgorithm")
        .WithEncryptionKeyFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Base64) 
        .Build();
```

### Supplier Payment Agent <a name="supplier-payment-agent"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithDecryptionKey(decryptionKey)
        .WithDecryptionPath("$.encryptedCard", "$.card")
        .WithOaepPaddingDigestAlgorithm("SHA-256")
        .WithEncryptedValueFieldName("encryptedValue")
        .WithEncryptedKeyFieldName("encryptedKey")
        .WithIvFieldName("iv")
        .WithOaepPaddingDigestAlgorithmFieldName("oaepPaddingDigestAlgorithm")
        .WithEncryptionKeyFingerprintFieldName("publicKeyFingerprint")
        .WithValueEncoding(FieldValueEncoding.Base64)
        .Build();
```
