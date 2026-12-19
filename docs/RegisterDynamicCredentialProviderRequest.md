

# RegisterDynamicCredentialProviderRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**providerType** | [**ProviderTypeEnum**](#ProviderTypeEnum) |  |  |
|**dsn** | **String** | Sensitive PostgreSQL connection string; never returned. |  |
|**address** | **String** | Redis host and port. Must match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. |  |
|**username** | **String** | Redis administrative ACL username. |  |
|**password** | **String** | Redis administrative ACL password; encrypted at rest and never returned. |  |
|**database** | **Integer** |  |  [optional] |
|**tls** | **Boolean** |  |  [optional] |
|**keyPrefix** | **String** | Every issued Redis ACL user is restricted to keys beginning with this prefix. |  |
|**commands** | [**Set&lt;CommandsEnum&gt;**](#Set&lt;CommandsEnum&gt;) |  |  [optional] |
|**uri** | **String** | MongoDB administrative connection URI for a deployment supporting createUser, updateUser and dropUser. Must use verified TLS and match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. Encrypted at rest and never returned. |  |
|**mongoDatabase** | **String** |  |  |
|**mongoRoles** | [**Set&lt;MongoRolesEnum&gt;**](#Set&lt;MongoRolesEnum&gt;) |  |  |
|**mysqlDsn** | **String** | MySQL connection DSN using verified tls&#x3D;true and a DYNAMIC_CREDENTIAL_ALLOWED_TARGETS host; encrypted at rest and never returned. |  |
|**mysqlPrivileges** | [**Set&lt;MysqlPrivilegesEnum&gt;**](#Set&lt;MysqlPrivilegesEnum&gt;) |  |  [optional] |



## Enum: ProviderTypeEnum

| Name | Value |
|---- | -----|
| MYSQL | &quot;mysql&quot; |



## Enum: Set&lt;CommandsEnum&gt;

| Name | Value |
|---- | -----|
| GET | &quot;get&quot; |
| SET | &quot;set&quot; |
| DEL | &quot;del&quot; |
| EXISTS | &quot;exists&quot; |
| EXPIRE | &quot;expire&quot; |
| TTL | &quot;ttl&quot; |
| INCR | &quot;incr&quot; |
| DECR | &quot;decr&quot; |
| HGET | &quot;hget&quot; |
| HSET | &quot;hset&quot; |
| HDEL | &quot;hdel&quot; |
| LRANGE | &quot;lrange&quot; |
| LPUSH | &quot;lpush&quot; |
| RPUSH | &quot;rpush&quot; |
| SADD | &quot;sadd&quot; |
| SREM | &quot;srem&quot; |
| SMEMBERS | &quot;smembers&quot; |
| ZADD | &quot;zadd&quot; |
| ZRANGE | &quot;zrange&quot; |
| ZREM | &quot;zrem&quot; |
| MGET | &quot;mget&quot; |
| MSET | &quot;mset&quot; |



## Enum: Set&lt;MongoRolesEnum&gt;

| Name | Value |
|---- | -----|
| READ | &quot;read&quot; |
| READ_WRITE | &quot;readWrite&quot; |



## Enum: Set&lt;MysqlPrivilegesEnum&gt;

| Name | Value |
|---- | -----|
| SELECT | &quot;SELECT&quot; |
| INSERT | &quot;INSERT&quot; |
| UPDATE | &quot;UPDATE&quot; |
| DELETE | &quot;DELETE&quot; |



