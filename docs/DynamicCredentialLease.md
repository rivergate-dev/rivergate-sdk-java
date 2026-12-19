

# DynamicCredentialLease


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**organizationId** | **String** |  |  |
|**projectId** | **String** |  |  |
|**providerId** | **String** |  |  |
|**principalId** | **String** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**expiresAt** | **OffsetDateTime** |  |  |
|**createdAt** | **OffsetDateTime** |  |  |
|**updatedAt** | **OffsetDateTime** |  |  |
|**revokedAt** | **OffsetDateTime** |  |  [optional] |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PROVISIONING | &quot;provisioning&quot; |
| ACTIVE | &quot;active&quot; |
| RENEWING | &quot;renewing&quot; |
| REVOKE_PENDING | &quot;revoke_pending&quot; |
| REVOKED | &quot;revoked&quot; |
| EXPIRED | &quot;expired&quot; |
| FAILED | &quot;failed&quot; |



