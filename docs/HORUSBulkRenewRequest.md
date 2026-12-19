

# HORUSBulkRenewRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**certificateId** | **String** |  |  |
|**csrPem** | **String** | Replacement PEM CSR. The caller retains its private key. |  |
|**acmeAccountId** | **String** | Include for ACME certificates. |  [optional] |
|**dnsProviderId** | **String** | Required for DNS-01; omit for HTTP-01 and TLS-ALPN-01. |  [optional] |
|**challengeType** | [**ChallengeTypeEnum**](#ChallengeTypeEnum) |  |  [optional] |



## Enum: ChallengeTypeEnum

| Name | Value |
|---- | -----|
| DNS_01 | &quot;dns-01&quot; |
| HTTP_01 | &quot;http-01&quot; |
| TLS_ALPN_01 | &quot;tls-alpn-01&quot; |



