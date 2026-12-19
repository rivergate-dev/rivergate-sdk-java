

# HORUSCertificateAuthority


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**organizationId** | **String** |  |  |
|**projectId** | **String** |  |  |
|**parentCaId** | **String** |  |  [optional] |
|**replacesCaId** | **String** | Previous intermediate authority replaced by this rollover. |  [optional] |
|**name** | **String** |  |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**keyAlgorithm** | [**KeyAlgorithmEnum**](#KeyAlgorithmEnum) |  |  [optional] |
|**keyProvider** | [**KeyProviderEnum**](#KeyProviderEnum) | Provider holding the CA signing key. |  [optional] |
|**estEnabled** | **Boolean** | External CA has an active EST simpleenroll configuration. |  |
|**certificatePem** | **String** |  |  |
|**certificateChainPem** | **String** | PEM certificates ordered from this CA certificate through its parent chain. |  [optional] |
|**pathLength** | **Integer** |  |  [optional] |
|**policy** | [**HORUSPolicy**](HORUSPolicy.md) |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**notAfter** | **OffsetDateTime** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| ROOT | &quot;root&quot; |
| INTERMEDIATE | &quot;intermediate&quot; |
| EXTERNAL | &quot;external&quot; |



## Enum: KeyAlgorithmEnum

| Name | Value |
|---- | -----|
| EXTERNAL | &quot;external&quot; |
| ECDSA_P256 | &quot;ECDSA_P256&quot; |
| ML_DSA_44 | &quot;ML_DSA_44&quot; |
| ML_DSA_65 | &quot;ML_DSA_65&quot; |
| ML_DSA_87 | &quot;ML_DSA_87&quot; |



## Enum: KeyProviderEnum

| Name | Value |
|---- | -----|
| EXTERNAL | &quot;external&quot; |
| SOFTWARE | &quot;software&quot; |
| PKCS11 | &quot;pkcs11&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| DISABLED | &quot;disabled&quot; |
| REVOKED | &quot;revoked&quot; |
| DESTROYED | &quot;destroyed&quot; |



