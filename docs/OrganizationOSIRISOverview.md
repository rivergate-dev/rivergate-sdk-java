

# OrganizationOSIRISOverview


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**sampledAt** | **OffsetDateTime** |  |  |
|**api** | [**Map&lt;String, OrganizationRequestSummary&gt;**](OrganizationRequestSummary.md) |  |  |
|**usageTrend** | [**List&lt;OrganizationDailyUsage&gt;**](OrganizationDailyUsage.md) |  |  |
|**anubis** | [**Map&lt;String, OrganizationOperationSummary&gt;**](OrganizationOperationSummary.md) |  |  |
|**horus** | [**Map&lt;String, OrganizationOperationSummary&gt;**](OrganizationOperationSummary.md) |  |  |
|**authorities** | [**List&lt;OrganizationAuthorityHealth&gt;**](OrganizationAuthorityHealth.md) |  |  |
|**expiringAuthorities** | **Integer** | Registered non-revoked CA certificates expiring within 30 days. |  |
|**expiredAuthorities** | **Integer** | Registered non-revoked CA certificates past their not-after date. |  |
|**certificateStatus** | [**OrganizationCertificateStatusHealth**](OrganizationCertificateStatusHealth.md) |  |  |
|**expiredCertificates** | **Integer** |  |  |
|**expiryTimeline** | [**List&lt;CertificateExpiryBucket&gt;**](CertificateExpiryBucket.md) |  |  |
|**events** | [**List&lt;OrganizationTelemetryEvent&gt;**](OrganizationTelemetryEvent.md) |  |  |
|**components** | [**List&lt;ComponentStatus&gt;**](ComponentStatus.md) |  |  |
|**alerts** | **List&lt;String&gt;** |  |  |



