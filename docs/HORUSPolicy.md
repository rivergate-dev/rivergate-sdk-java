

# HORUSPolicy


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**maxValidityDays** | **Integer** |  |  |
|**allowedDns** | **List&lt;String&gt;** |  |  |
|**allowedIpCidrs** | **List&lt;String&gt;** |  |  [optional] |
|**allowedEmailDomains** | **List&lt;String&gt;** |  |  [optional] |
|**allowIp** | **Boolean** |  |  [optional] |
|**allowEmail** | **Boolean** |  |  [optional] |
|**allowedEku** | [**List&lt;AllowedEkuEnum&gt;**](#List&lt;AllowedEkuEnum&gt;) |  |  |
|**requiredEku** | [**List&lt;RequiredEkuEnum&gt;**](#List&lt;RequiredEkuEnum&gt;) |  |  [optional] |



## Enum: List&lt;AllowedEkuEnum&gt;

| Name | Value |
|---- | -----|
| SERVER_AUTH | &quot;server_auth&quot; |
| CLIENT_AUTH | &quot;client_auth&quot; |
| CODE_SIGNING | &quot;code_signing&quot; |
| EMAIL_PROTECTION | &quot;email_protection&quot; |



## Enum: List&lt;RequiredEkuEnum&gt;

| Name | Value |
|---- | -----|
| SERVER_AUTH | &quot;server_auth&quot; |
| CLIENT_AUTH | &quot;client_auth&quot; |
| CODE_SIGNING | &quot;code_signing&quot; |
| EMAIL_PROTECTION | &quot;email_protection&quot; |



