

# RegisterDynamicCredentialProviderRequestOneOf3


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**providerType** | [**ProviderTypeEnum**](#ProviderTypeEnum) |  |  |
|**mysqlDsn** | **String** | MySQL connection DSN using verified tls&#x3D;true and a DYNAMIC_CREDENTIAL_ALLOWED_TARGETS host; encrypted at rest and never returned. |  |
|**mysqlPrivileges** | [**Set&lt;MysqlPrivilegesEnum&gt;**](#Set&lt;MysqlPrivilegesEnum&gt;) |  |  [optional] |



## Enum: ProviderTypeEnum

| Name | Value |
|---- | -----|
| MYSQL | &quot;mysql&quot; |



## Enum: Set&lt;MysqlPrivilegesEnum&gt;

| Name | Value |
|---- | -----|
| SELECT | &quot;SELECT&quot; |
| INSERT | &quot;INSERT&quot; |
| UPDATE | &quot;UPDATE&quot; |
| DELETE | &quot;DELETE&quot; |



