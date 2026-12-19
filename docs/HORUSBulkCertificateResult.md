

# HORUSBulkCertificateResult


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**index** | **Integer** | Zero-based index in the submitted batch. |  |
|**certificate** | [**HORUSCertificate**](HORUSCertificate.md) |  |  [optional] |
|**errorCode** | [**ErrorCodeEnum**](#ErrorCodeEnum) |  |  [optional] |



## Enum: ErrorCodeEnum

| Name | Value |
|---- | -----|
| INVALID_REQUEST | &quot;invalid_request&quot; |
| FORBIDDEN | &quot;forbidden&quot; |
| NOT_FOUND | &quot;not_found&quot; |
| CONFLICT | &quot;conflict&quot; |
| SERVICE_UNAVAILABLE | &quot;service_unavailable&quot; |
| OPERATION_CANCELLED | &quot;operation_cancelled&quot; |



