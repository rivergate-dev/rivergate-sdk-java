

# ProjectKeyRotationJob


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**organizationId** | **String** |  |  |
|**projectId** | **String** |  |  |
|**fromKeyId** | **String** |  |  |
|**fromKeyVersion** | **Integer** |  |  |
|**toKeyId** | **String** |  |  |
|**toKeyVersion** | **Integer** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**processed** | **Long** |  |  |
|**total** | **Long** |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**completedAt** | **OffsetDateTime** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| RUNNING | &quot;running&quot; |
| COMPLETED | &quot;completed&quot; |



