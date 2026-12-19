# DefaultApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getOpenAPISpecification**](DefaultApi.md#getOpenAPISpecification) | **GET** /openapi.yaml | Download this OpenAPI document |
| [**healthLiveness**](DefaultApi.md#healthLiveness) | **GET** /health/live | Check whether the API process is alive |
| [**healthReadiness**](DefaultApi.md#healthReadiness) | **GET** /health/ready | Check whether PostgreSQL and Redis are ready |


<a id="getOpenAPISpecification"></a>
# **getOpenAPISpecification**
> getOpenAPISpecification()

Download this OpenAPI document

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    try {
      apiInstance.getOpenAPISpecification();
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#getOpenAPISpecification");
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

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OpenAPI YAML |  -  |

<a id="healthLiveness"></a>
# **healthLiveness**
> healthLiveness()

Check whether the API process is alive

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    try {
      apiInstance.healthLiveness();
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#healthLiveness");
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

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Process is alive |  -  |

<a id="healthReadiness"></a>
# **healthReadiness**
> healthReadiness()

Check whether PostgreSQL and Redis are ready

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.DefaultApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    DefaultApi apiInstance = new DefaultApi(defaultClient);
    try {
      apiInstance.healthReadiness();
    } catch (ApiException e) {
      System.err.println("Exception when calling DefaultApi#healthReadiness");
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

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Required dependencies are ready |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

