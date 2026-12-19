

# CreateSecretRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**value** | **String** |  |  |
|**description** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  [optional] |
|**expiresAt** | **OffsetDateTime** |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| GENERIC | &quot;generic&quot; |
| DATABASE | &quot;database&quot; |
| API_KEY | &quot;api_key&quot; |
| PASSWORD | &quot;password&quot; |
| CERTIFICATE | &quot;certificate&quot; |
| JSON | &quot;json&quot; |



