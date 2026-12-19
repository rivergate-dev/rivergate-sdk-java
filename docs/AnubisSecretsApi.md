# AnubisSecretsApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createSecret**](AnubisSecretsApi.md#createSecret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | Create secret |
| [**deleteSecret**](AnubisSecretsApi.md#deleteSecret) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Delete secret |
| [**deleteSecretRotationPolicy**](AnubisSecretsApi.md#deleteSecretRotationPolicy) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Delete secret rotation policy |
| [**getSecretMetadata**](AnubisSecretsApi.md#getSecretMetadata) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Get secret metadata |
| [**getSecretRotationPolicy**](AnubisSecretsApi.md#getSecretRotationPolicy) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Get secret rotation policy |
| [**listSecretRotationRequests**](AnubisSecretsApi.md#listSecretRotationRequests) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-requests | List secret rotation requests |
| [**listSecretVersions**](AnubisSecretsApi.md#listSecretVersions) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions | List secret versions |
| [**listSecrets**](AnubisSecretsApi.md#listSecrets) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | List secrets |
| [**readCurrentSecretValue**](AnubisSecretsApi.md#readCurrentSecretValue) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/value | Read current secret value |
| [**readSecretVersion**](AnubisSecretsApi.md#readSecretVersion) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions/{version} | Read secret version |
| [**rollbackSecret**](AnubisSecretsApi.md#rollbackSecret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rollback | Rollback secret |
| [**setSecretRotationPolicy**](AnubisSecretsApi.md#setSecretRotationPolicy) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Set secret rotation policy |
| [**updateSecret**](AnubisSecretsApi.md#updateSecret) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Update secret |


<a id="createSecret"></a>
# **createSecret**
> Map&lt;String, Object&gt; createSecret(organization, project, environment, createSecretRequest, xCSRFToken)

Create secret

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    CreateSecretRequest createSecretRequest = new CreateSecretRequest(); // CreateSecretRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.createSecret(organization, project, environment, createSecretRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#createSecret");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **createSecretRequest** | [**CreateSecretRequest**](CreateSecretRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Resource created |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="deleteSecret"></a>
# **deleteSecret**
> deleteSecret(organization, project, environment, secret, xCSRFToken)

Delete secret

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.deleteSecret(organization, project, environment, secret, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#deleteSecret");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Secret soft-deleted |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="deleteSecretRotationPolicy"></a>
# **deleteSecretRotationPolicy**
> deleteSecretRotationPolicy(organization, project, environment, secret, xCSRFToken)

Delete secret rotation policy

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.deleteSecretRotationPolicy(organization, project, environment, secret, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#deleteSecretRotationPolicy");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Rotation schedule removed and pending request cancelled |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="getSecretMetadata"></a>
# **getSecretMetadata**
> Map&lt;String, Object&gt; getSecretMetadata(organization, project, environment, secret)

Get secret metadata

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    try {
      Map<String, Object> result = apiInstance.getSecretMetadata(organization, project, environment, secret);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#getSecretMetadata");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Resource metadata |  -  |
| **404** | Resource not found |  -  |

<a id="getSecretRotationPolicy"></a>
# **getSecretRotationPolicy**
> SecretRotationPolicy getSecretRotationPolicy(organization, project, environment, secret)

Get secret rotation policy

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    try {
      SecretRotationPolicy result = apiInstance.getSecretRotationPolicy(organization, project, environment, secret);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#getSecretRotationPolicy");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |

### Return type

[**SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Rotation schedule |  -  |
| **404** | Resource not found |  -  |

<a id="listSecretRotationRequests"></a>
# **listSecretRotationRequests**
> ListSecretRotationRequests200Response listSecretRotationRequests(organization, project, environment, secret)

List secret rotation requests

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    try {
      ListSecretRotationRequests200Response result = apiInstance.listSecretRotationRequests(organization, project, environment, secret);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#listSecretRotationRequests");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |

### Return type

[**ListSecretRotationRequests200Response**](ListSecretRotationRequests200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Recent rotation requests for this secret |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="listSecretVersions"></a>
# **listSecretVersions**
> InlineObject listSecretVersions(organization, project, environment, secret, before, limit)

List secret versions

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    Integer before = 56; // Integer | 
    Integer limit = 56; // Integer | 
    try {
      InlineObject result = apiInstance.listSecretVersions(organization, project, environment, secret, before, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#listSecretVersions");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **before** | **Integer**|  | [optional] |
| **limit** | **Integer**|  | [optional] |

### Return type

[**InlineObject**](InlineObject.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Collection result |  -  |

<a id="listSecrets"></a>
# **listSecrets**
> InlineObject listSecrets(organization, project, environment, cursor, limit)

List secrets

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String cursor = "cursor_example"; // String | 
    Integer limit = 56; // Integer | 
    try {
      InlineObject result = apiInstance.listSecrets(organization, project, environment, cursor, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#listSecrets");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **cursor** | **String**|  | [optional] |
| **limit** | **Integer**|  | [optional] |

### Return type

[**InlineObject**](InlineObject.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Collection result |  -  |

<a id="readCurrentSecretValue"></a>
# **readCurrentSecretValue**
> SecretValue readCurrentSecretValue(organization, project, environment, secret)

Read current secret value

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    try {
      SecretValue result = apiInstance.readCurrentSecretValue(organization, project, environment, secret);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#readCurrentSecretValue");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |

### Return type

[**SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current secret value after the durable read audit commits |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="readSecretVersion"></a>
# **readSecretVersion**
> SecretValue readSecretVersion(organization, project, environment, secret, version)

Read secret version

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    Integer version = 56; // Integer | 
    try {
      SecretValue result = apiInstance.readSecretVersion(organization, project, environment, secret, version);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#readSecretVersion");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **version** | **Integer**|  | |

### Return type

[**SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Secret value after the durable read audit commits |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="rollbackSecret"></a>
# **rollbackSecret**
> Map&lt;String, Object&gt; rollbackSecret(organization, project, environment, secret, rollbackSecretRequest, xCSRFToken)

Rollback secret

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    RollbackSecretRequest rollbackSecretRequest = new RollbackSecretRequest(); // RollbackSecretRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.rollbackSecret(organization, project, environment, secret, rollbackSecretRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#rollbackSecret");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **rollbackSecretRequest** | [**RollbackSecretRequest**](RollbackSecretRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Resource created |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="setSecretRotationPolicy"></a>
# **setSecretRotationPolicy**
> SecretRotationPolicy setSecretRotationPolicy(organization, project, environment, secret, setSecretRotationPolicyRequest, xCSRFToken)

Set secret rotation policy

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    SetSecretRotationPolicyRequest setSecretRotationPolicyRequest = new SetSecretRotationPolicyRequest(); // SetSecretRotationPolicyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      SecretRotationPolicy result = apiInstance.setSecretRotationPolicy(organization, project, environment, secret, setSecretRotationPolicyRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#setSecretRotationPolicy");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **setSecretRotationPolicyRequest** | [**SetSecretRotationPolicyRequest**](SetSecretRotationPolicyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Rotation schedule saved |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="updateSecret"></a>
# **updateSecret**
> Map&lt;String, Object&gt; updateSecret(organization, project, environment, secret, createSecretRequest, xCSRFToken)

Update secret

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisSecretsApi;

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

    AnubisSecretsApi apiInstance = new AnubisSecretsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String environment = "environment_example"; // String | 
    String secret = "secret_example"; // String | 
    CreateSecretRequest createSecretRequest = new CreateSecretRequest(); // CreateSecretRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.updateSecret(organization, project, environment, secret, createSecretRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisSecretsApi#updateSecret");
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
| **project** | **String**|  | |
| **environment** | **String**|  | |
| **secret** | **String**|  | |
| **createSecretRequest** | [**CreateSecretRequest**](CreateSecretRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

**Map&lt;String, Object&gt;**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Resource metadata |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

