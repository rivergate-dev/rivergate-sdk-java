

# HierarchyRotationJob


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**scope** | [**ScopeEnum**](#ScopeEnum) |  |  |
|**organizationId** | **String** |  |  [optional] |
|**fromKeyId** | **String** |  |  [optional] |
|**fromKeyVersion** | **Integer** |  |  [optional] |
|**toKeyId** | **String** |  |  |
|**toKeyVersion** | **Integer** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**processed** | **Long** |  |  |
|**total** | **Long** |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**completedAt** | **OffsetDateTime** |  |  [optional] |



## Enum: ScopeEnum

| Name | Value |
|---- | -----|
| ORGANIZATION | &quot;organization&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| RUNNING | &quot;running&quot; |
| COMPLETED | &quot;completed&quot; |



