

# HORUSIssueInput


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**csrPem** | **String** | PEM CSR. The CSR private key remains with the caller. |  |
|**purpose** | [**PurposeEnum**](#PurposeEnum) |  |  |
|**challengeType** | [**ChallengeTypeEnum**](#ChallengeTypeEnum) | Defaults to dns-01 on the DNS-provider route and http-01 on the direct route. |  [optional] |



## Enum: PurposeEnum

| Name | Value |
|---- | -----|
| SERVER_AUTH | &quot;server_auth&quot; |
| CLIENT_AUTH | &quot;client_auth&quot; |
| CODE_SIGNING | &quot;code_signing&quot; |
| EMAIL_PROTECTION | &quot;email_protection&quot; |



## Enum: ChallengeTypeEnum

| Name | Value |
|---- | -----|
| DNS_01 | &quot;dns-01&quot; |
| HTTP_01 | &quot;http-01&quot; |
| TLS_ALPN_01 | &quot;tls-alpn-01&quot; |



