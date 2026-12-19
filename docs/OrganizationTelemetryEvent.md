

# OrganizationTelemetryEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**occurredAt** | **OffsetDateTime** |  |  |
|**component** | [**ComponentEnum**](#ComponentEnum) |  |  |
|**action** | **String** |  |  |
|**outcome** | **String** |  |  |
|**route** | **String** |  |  [optional] |
|**durationMs** | **BigDecimal** |  |  [optional] |
|**traceId** | **String** |  |  [optional] |



## Enum: ComponentEnum

| Name | Value |
|---- | -----|
| ANUBIS | &quot;anubis&quot; |
| HORUS | &quot;horus&quot; |



