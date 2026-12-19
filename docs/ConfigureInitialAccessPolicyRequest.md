

# ConfigureInitialAccessPolicyRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountCreationPolicy** | [**AccountCreationPolicyEnum**](#AccountCreationPolicyEnum) |  |  |
|**allowedEmailDomains** | **List&lt;String&gt;** |  |  [optional] |
|**enabledAuthMethods** | [**List&lt;EnabledAuthMethodsEnum&gt;**](#List&lt;EnabledAuthMethodsEnum&gt;) |  |  |
|**edit** | **Boolean** |  |  [optional] |



## Enum: AccountCreationPolicyEnum

| Name | Value |
|---- | -----|
| INVITE_ONLY | &quot;invite_only&quot; |
| ANYONE | &quot;anyone&quot; |



## Enum: List&lt;EnabledAuthMethodsEnum&gt;

| Name | Value |
|---- | -----|
| EMAIL_PASSWORD | &quot;email_password&quot; |
| OIDC | &quot;oidc&quot; |



