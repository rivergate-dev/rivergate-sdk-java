

# HORUSCertificate


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**organizationId** | **String** |  |  |
|**projectId** | **String** |  |  |
|**caId** | **String** |  |  |
|**serialNumber** | **String** |  |  |
|**certificatePem** | **String** |  |  |
|**certificateChainPem** | **String** | PEM certificates ordered from the issued certificate through its issuer chain. |  [optional] |
|**subject** | **Object** |  |  |
|**dnsNames** | **List&lt;String&gt;** |  |  [optional] |
|**ipAddresses** | **List&lt;String&gt;** |  |  [optional] |
|**emailAddresses** | **List&lt;String&gt;** |  |  [optional] |
|**purpose** | **String** |  |  |
|**ownerPrincipalId** | **String** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**notBefore** | **OffsetDateTime** |  |  |
|**notAfter** | **OffsetDateTime** |  |  |
|**revokedAt** | **OffsetDateTime** |  |  [optional] |
|**revocationReason** | **Integer** |  |  [optional] |
|**supersedesCertificateId** | **String** |  |  [optional] |
|**provenance** | [**ProvenanceEnum**](#ProvenanceEnum) |  |  [optional] |
|**acmeAccountId** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| REVOKED | &quot;revoked&quot; |
| EXPIRED | &quot;expired&quot; |
| SUPERSEDED | &quot;superseded&quot; |



## Enum: ProvenanceEnum

| Name | Value |
|---- | -----|
| INTERNAL | &quot;internal&quot; |
| KUBERNETES | &quot;kubernetes&quot; |
| ACME | &quot;acme&quot; |
| EXTERNAL | &quot;external&quot; |



