

# HORUSCertificateDiscoveryTarget


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**name** | **String** |  |  |
|**host** | **String** |  |  |
|**port** | **Integer** |  |  |
|**serverName** | **String** |  |  |
|**scanStatus** | [**ScanStatusEnum**](#ScanStatusEnum) |  |  |
|**certificateStatus** | **String** |  |  [optional] |
|**certificateFingerprint** | **String** |  |  [optional] |
|**certificatePem** | **String** |  |  [optional] |
|**certificateChainPem** | **String** |  |  [optional] |
|**notAfter** | **OffsetDateTime** |  |  [optional] |
|**lastScanAt** | **OffsetDateTime** |  |  [optional] |
|**lastError** | **String** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |



## Enum: ScanStatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| SCANNED | &quot;scanned&quot; |
| FAILED | &quot;failed&quot; |



