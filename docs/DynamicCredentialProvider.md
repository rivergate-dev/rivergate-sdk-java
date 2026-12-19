

# DynamicCredentialProvider


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**organizationId** | **String** |  |  |
|**projectId** | **String** |  |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**host** | **String** |  |  |
|**port** | **Integer** |  |  |
|**database** | **String** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| POSTGRESQL | &quot;postgresql&quot; |
| REDIS | &quot;redis&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| DISABLED | &quot;disabled&quot; |



