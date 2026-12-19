

# GrantPolicyBindingRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**principalId** | **String** |  |  |
|**scopeType** | [**ScopeTypeEnum**](#ScopeTypeEnum) |  |  |
|**scopeId** | **String** |  |  |
|**role** | [**RoleEnum**](#RoleEnum) |  |  |



## Enum: ScopeTypeEnum

| Name | Value |
|---- | -----|
| ORGANIZATION | &quot;organization&quot; |
| PROJECT | &quot;project&quot; |
| ENVIRONMENT | &quot;environment&quot; |
| SECRET | &quot;secret&quot; |



## Enum: RoleEnum

| Name | Value |
|---- | -----|
| OWNER | &quot;owner&quot; |
| ADMIN | &quot;admin&quot; |
| DEVELOPER | &quot;developer&quot; |
| SECRET_READER | &quot;secret_reader&quot; |
| AUDITOR | &quot;auditor&quot; |
| OPERATOR | &quot;operator&quot; |
| KEY_USER | &quot;key_user&quot; |



