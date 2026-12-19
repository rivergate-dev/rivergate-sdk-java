

# ProcessTelemetry


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**service** | [**ServiceEnum**](#ServiceEnum) |  |  |
|**startedAt** | **OffsetDateTime** |  |  |
|**uptimeSeconds** | **BigDecimal** |  |  |
|**requestsSinceStart** | **Integer** |  |  |
|**serverErrorsSinceStart** | **Integer** |  |  |
|**averageRequestSeconds** | **BigDecimal** |  |  |
|**otlpExportConfigured** | **Boolean** |  |  |
|**otlpLogsConfigured** | **Boolean** |  |  |
|**otlpMetricsConfigured** | **Boolean** |  |  |
|**otlpTracesConfigured** | **Boolean** |  |  |
|**prometheusScrapeConfigured** | **Boolean** |  |  |
|**secretOperationsSinceStart** | **Integer** |  |  |
|**secretFailuresSinceStart** | **Integer** |  |  |
|**keyOperationsSinceStart** | **Integer** |  |  |
|**keyFailuresSinceStart** | **Integer** |  |  |
|**horusOperationsSinceStart** | **Integer** |  |  |
|**horusFailuresSinceStart** | **Integer** |  |  |



## Enum: ServiceEnum

| Name | Value |
|---- | -----|
| RIVERGATE_API | &quot;rivergate-api&quot; |



