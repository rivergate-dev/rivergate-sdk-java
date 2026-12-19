# OsirisObservabilityApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getOrganizationOSIRISOverview**](OsirisObservabilityApi.md#getOrganizationOSIRISOverview) | **GET** /api/v1/organizations/{organization}/osiris/overview | Read organization-scoped ANUBIS, HORUS and API telemetry |


<a id="getOrganizationOSIRISOverview"></a>
# **getOrganizationOSIRISOverview**
> OrganizationOSIRISOverview getOrganizationOSIRISOverview(organization)

Read organization-scoped ANUBIS, HORUS and API telemetry

Requires the observability.read organization action. The server authorizes the principal against the organization before querying tenant-filtered history. Secret values, actor IDs, resource IDs and credentials are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.OsirisObservabilityApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    // Configure HTTP bearer authorization: BearerToken
    HttpBearerAuth BearerToken = (HttpBearerAuth) defaultClient.getAuthentication("BearerToken");
    BearerToken.setBearerToken("BEARER TOKEN");

    OsirisObservabilityApi apiInstance = new OsirisObservabilityApi(defaultClient);
    String organization = "organization_example"; // String | 
    try {
      OrganizationOSIRISOverview result = apiInstance.getOrganizationOSIRISOverview(organization);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OsirisObservabilityApi#getOrganizationOSIRISOverview");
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
| **organization** | **String**|  | |

### Return type

[**OrganizationOSIRISOverview**](OrganizationOSIRISOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Organization-scoped telemetry |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

