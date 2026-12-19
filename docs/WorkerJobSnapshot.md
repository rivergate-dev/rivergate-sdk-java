

# WorkerJobSnapshot


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**kind** | [**KindEnum**](#KindEnum) |  |  |
|**runs** | **Integer** |  |  |
|**failures** | **Integer** |  |  |
|**workedBatches** | **Integer** |  |  |
|**averageDurationSeconds** | **BigDecimal** |  |  |



## Enum: KindEnum

| Name | Value |
|---- | -----|
| AUDIT_CHECKPOINT | &quot;audit_checkpoint&quot; |
| PROJECT_KEY_ROTATION | &quot;project_key_rotation&quot; |
| KEY_HIERARCHY_ROTATION | &quot;key_hierarchy_rotation&quot; |
| DYNAMIC_CREDENTIAL_EXPIRY | &quot;dynamic_credential_expiry&quot; |
| SECRET_ROTATION_SCHEDULE | &quot;secret_rotation_schedule&quot; |
| PLATFORM_RECOVERY | &quot;platform_recovery&quot; |
| HORUS_CRL_PUBLICATION | &quot;horus_crl_publication&quot; |



