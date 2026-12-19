

# HORUSCAInput


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**commonName** | **String** |  |  |
|**keyAlgorithm** | [**KeyAlgorithmEnum**](#KeyAlgorithmEnum) | Signing algorithm for the new CA key. ML-DSA certificates require compatible clients. |  [optional] |
|**validityDays** | **Integer** |  |  |
|**pathLength** | **Integer** |  |  [optional] |
|**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  |  |



## Enum: KeyAlgorithmEnum

| Name | Value |
|---- | -----|
| ECDSA_P256 | &quot;ECDSA_P256&quot; |
| ML_DSA_44 | &quot;ML_DSA_44&quot; |
| ML_DSA_65 | &quot;ML_DSA_65&quot; |
| ML_DSA_87 | &quot;ML_DSA_87&quot; |



