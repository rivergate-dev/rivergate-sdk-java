# PlatformOperationsApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getInstanceAccessPolicy**](PlatformOperationsApi.md#getInstanceAccessPolicy) | **GET** /api/v1/system/access-policy | Read instance-wide account creation policy |
| [**getSystemObservabilityOverview**](PlatformOperationsApi.md#getSystemObservabilityOverview) | **GET** /api/v1/system/observability | Read deployment-wide Rivergate service health |
| [**updateInstanceAccessPolicy**](PlatformOperationsApi.md#updateInstanceAccessPolicy) | **PUT** /api/v1/system/access-policy | Update instance-wide account creation policy |


<a id="getInstanceAccessPolicy"></a>
# **getInstanceAccessPolicy**
> getInstanceAccessPolicy()

Read instance-wide account creation policy

Restricted to human system administrators. Reports provider availability but no credentials.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformOperationsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformOperationsApi apiInstance = new PlatformOperationsApi(defaultClient);
    try {
      apiInstance.getInstanceAccessPolicy();
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformOperationsApi#getInstanceAccessPolicy");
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
| **200** | Access policy and sanitized authentication method status |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="getSystemObservabilityOverview"></a>
# **getSystemObservabilityOverview**
> ObservabilityOverview getSystemObservabilityOverview()

Read deployment-wide Rivergate service health

Restricted to Rivergate system administrators. This deployment-level view is separate from organization-scoped OSIRIS dashboards.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformOperationsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformOperationsApi apiInstance = new PlatformOperationsApi(defaultClient);
    try {
      ObservabilityOverview result = apiInstance.getSystemObservabilityOverview();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformOperationsApi#getSystemObservabilityOverview");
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

[**ObservabilityOverview**](ObservabilityOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Live component health, API process counters, PostgreSQL and Redis pool snapshots, aggregate rotation state and worker job outcomes |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="updateInstanceAccessPolicy"></a>
# **updateInstanceAccessPolicy**
> updateInstanceAccessPolicy(updateInstanceAccessPolicyRequest, xCSRFToken)

Update instance-wide account creation policy

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.PlatformOperationsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    PlatformOperationsApi apiInstance = new PlatformOperationsApi(defaultClient);
    UpdateInstanceAccessPolicyRequest updateInstanceAccessPolicyRequest = new UpdateInstanceAccessPolicyRequest(); // UpdateInstanceAccessPolicyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.updateInstanceAccessPolicy(updateInstanceAccessPolicyRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling PlatformOperationsApi#updateInstanceAccessPolicy");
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
| **updateInstanceAccessPolicyRequest** | [**UpdateInstanceAccessPolicyRequest**](UpdateInstanceAccessPolicyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Access policy updated and audited |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Provider configuration does not permit this selection |  -  |

