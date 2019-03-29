## Table of Contents
- [Overview](#overview)
- [Configurations](#configurations)
    - [MDES Token Connect](#mdes-token-connect)
    - [MDES Digital Enablement API](#mdes-digital-enablement-api)
    - [Installment APIs for Financial and Non-Financial Institutions](#installment-apis-for-financial-and-non-financial-institutions)
    - [Payment Account Management](#payment-account-management)
    - [Payment Account Reference Inquiry](#payment-account-reference-inquiry)
    - [Mastercard Pay-As-You-Go](#mastercard-pay-as-you-go)
    - [Mastercard QR for Merchant Aggregators](#mastercard-qr-for-merchant-aggregators)
    - [Mastercard Directory Services](#mastercard-directory-services)

## Overview <a name="overview"></a>
Service configurations for the [C# client encryption](https://github.com/Mastercard/client-encryption-csharp) library.

## Configurations <a name="configurations"></a>

### [MDES Token Connect](https://developer.mastercard.com/documentation/mdes-token-connect) <a name="mdes-token-connect"></a>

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
        .WithEncryptionCertificateFingerprint(encryptionCertificateFingerprint)
        .WithValueEncoding(FieldLevelEncryptionConfig.FieldValueEncoding.HEX)
        .Build();
```

### [MDES  Digital Enablement API](https://developer.mastercard.com/documentation/mdes-digital-enablement-api) <a name="mdes-digital-enablement-api"></a>

```cs
var config = FieldLevelEncryptionConfigBuilder.AFieldLevelEncryptionConfig()
        .WithEncryptionPath("$.cardInfo.encryptedData", "$.cardInfo")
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
        .WithEncryptionCertificateFingerprint(encryptionCertificateFingerprint)
        .WithValueEncoding(FieldValueEncoding.HEX)
        .Build();
```

### Installment APIs for [Financial](https://developer.mastercard.com/documentation/installments-api-fi) and [Non-Financial](https://developer.mastercard.com/documentation/installments-api-non-fi) Institutions <a name="installment-apis-for-financial-and-non-financial-institutions"></a>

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
        .WithValueEncoding(FieldValueEncoding.BASE64)
        .Build();
```

### [Payment Account Management](https://developer.mastercard.com/documentation/payment-account-management) <a name="payment-account-management"></a>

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
        .WithEncryptionCertificateFingerprint(encryptionCertificateFingerprint)
        .WithValueEncoding(FieldValueEncoding.HEX)
        .Build();
```

### [Payment Account Reference Inquiry](https://developer.mastercard.com/documentation/payment-account-reference) <a name="payment-account-reference-inquiry"></a>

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
        .WithEncryptionCertificateFingerprint(encryptionCertificateFingerprint)
        .WithValueEncoding(FieldValueEncoding.Hex)
        .Build();
```

### [Mastercard Pay-As-You-Go](https://developer.mastercard.com/documentation/mpqr-paygo) <a name="mastercard-pay-as-you-go"></a>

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

### [Mastercard QR for Merchant Aggregators](https://developer.mastercard.com/documentation/mpqr-transaction-notification-service) <a name="mastercard-qr-for-merchant-aggregators"></a>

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

### [Mastercard Directory Services](https://developer.mastercard.com/documentation/mastercard-directory-services) <a name="mastercard-directory-services"></a>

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
        .WithEncryptionKeyFingerprint(encryptionKeyFingerprint)
        .WithValueEncoding(FieldValueEncoding.Base64)
        .Build();
```
