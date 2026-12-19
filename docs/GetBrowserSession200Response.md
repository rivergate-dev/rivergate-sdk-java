

# GetBrowserSession200Response


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**principalId** | **String** |  |  [optional] |
|**email** | **String** |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**expiresAt** | **OffsetDateTime** |  |  [optional] |
|**authMethod** | [**AuthMethodEnum**](#AuthMethodEnum) |  |  [optional] |
|**passwordChangeRequired** | **Boolean** |  |  [optional] |
|**systemAdmin** | **Boolean** |  |  [optional] |



## Enum: AuthMethodEnum

| Name | Value |
|---- | -----|
| LOCAL | &quot;local&quot; |
| OIDC | &quot;oidc&quot; |



