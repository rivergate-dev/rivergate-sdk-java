

# RegisterDynamicCredentialProviderRequestOneOf2


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**providerType** | [**ProviderTypeEnum**](#ProviderTypeEnum) |  |  |
|**uri** | **String** | MongoDB administrative connection URI for a deployment supporting createUser |  |
|**mongoDatabase** | **String** |  |  |
|**mongoRoles** | [**Set&lt;MongoRolesEnum&gt;**](#Set&lt;MongoRolesEnum&gt;) |  |  |



## Enum: ProviderTypeEnum

| Name | Value |
|---- | -----|
| MONGODB | &quot;mongodb&quot; |



## Enum: Set&lt;MongoRolesEnum&gt;

| Name | Value |
|---- | -----|
| READ | &quot;read&quot; |
| READ_WRITE | &quot;readWrite&quot; |



