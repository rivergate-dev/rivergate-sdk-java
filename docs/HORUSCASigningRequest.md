

# HORUSCASigningRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**parentCaId** | **String** |  |  |
|**name** | **String** |  |  |
|**commonName** | **String** |  |  |
|**keyAlgorithm** | [**KeyAlgorithmEnum**](#KeyAlgorithmEnum) |  |  |
|**csrPem** | **String** | PKCS#10 CSR; it contains the public key only. |  |
|**pathLength** | **Integer** |  |  [optional] |
|**validityDays** | **Integer** |  |  |
|**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: KeyAlgorithmEnum

| Name | Value |
|---- | -----|
| ECDSA_P256 | &quot;ECDSA_P256&quot; |
| ML_DSA_44 | &quot;ML_DSA_44&quot; |
| ML_DSA_65 | &quot;ML_DSA_65&quot; |
| ML_DSA_87 | &quot;ML_DSA_87&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |



