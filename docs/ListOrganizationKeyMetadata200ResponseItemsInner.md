

# ListOrganizationKeyMetadata200ResponseItemsInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  [optional] |
|**organizationId** | **String** |  |  [optional] |
|**projectId** | **String** |  |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  [optional] |
|**version** | **Integer** |  |  [optional] |
|**status** | [**StatusEnum**](#StatusEnum) |  |  [optional] |
|**parentKeyId** | **String** |  |  [optional] |
|**parentKeyVersion** | **Integer** |  |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  [optional] |
|**updatedAt** | **OffsetDateTime** |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| ORGANIZATION_KEK | &quot;organization_kek&quot; |
| PROJECT_KEY | &quot;project_key&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| ACTIVE | &quot;active&quot; |
| RETAINED | &quot;retained&quot; |
| REVOKED | &quot;revoked&quot; |



