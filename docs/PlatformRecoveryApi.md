# PlatformRecoveryApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createPlatformBackup**](PlatformRecoveryApi.md#createPlatformBackup) | **POST** /api/v1/system/recovery/backups | Queue an encrypted PostgreSQL and configuration backup |
| [**getPlatformRecoveryStatus**](PlatformRecoveryApi.md#getPlatformRecoveryStatus) | **GET** /api/v1/system/recovery/ | Read encrypted platform backup and recovery status |
| [**listPlatformBackups**](PlatformRecoveryApi.md#listPlatformBackups) | **GET** /api/v1/system/recovery/backups | List encrypted recovery points |
| [**listPlatformRecoveryJobs**](PlatformRecoveryApi.md#listPlatformRecoveryJobs) | **GET** /api/v1/system/recovery/jobs | List backup, verification and restore-test jobs |
| [**runPlatformRestoreExercise**](PlatformRecoveryApi.md#runPlatformRestoreExercise) | **POST** /api/v1/system/recovery/backups/{backup}/restore-tests | Restore into the configured empty isolated recovery database and verify it |
| [**verifyPlatformBackup**](PlatformRecoveryApi.md#verifyPlatformBackup) | **POST** /api/v1/system/recovery/backups/{backup}/verify | Queue manifest, encryption and PostgreSQL archive verification |


<a id="createPlatformBackup"></a>
# **createPlatformBackup**
> Map&lt;String, Object&gt; createPlatformBackup(xCSRFToken)

Queue an encrypted PostgreSQL and configuration backup

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.createPlatformBackup(xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#createPlatformBackup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Resource created |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="getPlatformRecoveryStatus"></a>
# **getPlatformRecoveryStatus**
> PlatformRecoveryStatus getPlatformRecoveryStatus()

Read encrypted platform backup and recovery status

System-admin only. Reports key references and fingerprints, never key bytes.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    try {
      PlatformRecoveryStatus result = apiInstance.getPlatformRecoveryStatus();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#getPlatformRecoveryStatus");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**PlatformRecoveryStatus**](PlatformRecoveryStatus.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Recovery configuration and status |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="listPlatformBackups"></a>
# **listPlatformBackups**
> ListPlatformBackups200Response listPlatformBackups()

List encrypted recovery points

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    try {
      ListPlatformBackups200Response result = apiInstance.listPlatformBackups();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#listPlatformBackups");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ListPlatformBackups200Response**](ListPlatformBackups200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Recovery catalog |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="listPlatformRecoveryJobs"></a>
# **listPlatformRecoveryJobs**
> listPlatformRecoveryJobs()

List backup, verification and restore-test jobs

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    try {
      apiInstance.listPlatformRecoveryJobs();
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#listPlatformRecoveryJobs");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Recent recovery jobs |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="runPlatformRestoreExercise"></a>
# **runPlatformRestoreExercise**
> Map&lt;String, Object&gt; runPlatformRestoreExercise(backup, xCSRFToken)

Restore into the configured empty isolated recovery database and verify it

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    String backup = "backup_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.runPlatformRestoreExercise(backup, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#runPlatformRestoreExercise");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **backup** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Resource created |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="verifyPlatformBackup"></a>
# **verifyPlatformBackup**
> Map&lt;String, Object&gt; verifyPlatformBackup(backup, xCSRFToken)

Queue manifest, encryption and PostgreSQL archive verification

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformRecoveryApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformRecoveryApi apiInstance = new PlatformRecoveryApi(defaultClient);
    String backup = "backup_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.verifyPlatformBackup(backup, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformRecoveryApi#verifyPlatformBackup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **backup** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Resource created |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

