# AuthenticationApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**changeLocalAdministratorPassword**](AuthenticationApi.md#changeLocalAdministratorPassword) | **POST** /auth/local/password | Change local administrator password |
| [**completeOIDCLogin**](AuthenticationApi.md#completeOIDCLogin) | **GET** /auth/oidc/callback | OIDC provider callback |
| [**configureOIDCProvider**](AuthenticationApi.md#configureOIDCProvider) | **PUT** /auth/oidc/provider | Configure OIDC provider |
| [**configureWorkloadTrust**](AuthenticationApi.md#configureWorkloadTrust) | **PUT** /auth/workload/clusters/{cluster} | Configure explicit issuer and JWKS trust for a workload trust ID |
| [**createAPIToken**](AuthenticationApi.md#createAPIToken) | **POST** /auth/tokens | Create a personal API token; its value is returned once |
| [**disableWorkloadIdentityMapping**](AuthenticationApi.md#disableWorkloadIdentityMapping) | **DELETE** /auth/workload/clusters/{cluster}/mappings/{mapping} | Disable a workload mapping and revoke its active Rivergate tokens |
| [**disableWorkloadTrust**](AuthenticationApi.md#disableWorkloadTrust) | **DELETE** /auth/workload/clusters/{cluster} | Disable a workload trust ID and reject its token exchanges |
| [**exchangeWorkloadToken**](AuthenticationApi.md#exchangeWorkloadToken) | **POST** /auth/workload/token-exchange | Exchange a trusted workload OIDC JWT for a five-minute Rivergate token |
| [**getBrowserSession**](AuthenticationApi.md#getBrowserSession) | **GET** /auth/session | Get the current browser identity |
| [**getOIDCProviderConfiguration**](AuthenticationApi.md#getOIDCProviderConfiguration) | **GET** /auth/oidc/provider | Get OIDC provider configuration |
| [**getOIDCSignInStatus**](AuthenticationApi.md#getOIDCSignInStatus) | **GET** /auth/oidc/status | Check whether browser OIDC sign-in is configured |
| [**grantOIDCSystemAdministrator**](AuthenticationApi.md#grantOIDCSystemAdministrator) | **POST** /auth/identities/{principal}/system-admin | Grant OIDC system administrator |
| [**listAPITokens**](AuthenticationApi.md#listAPITokens) | **GET** /auth/tokens | List the current user&#39;s token metadata |
| [**listRivergateIdentities**](AuthenticationApi.md#listRivergateIdentities) | **GET** /auth/identities | List rivergate identities |
| [**listWorkloadMappings**](AuthenticationApi.md#listWorkloadMappings) | **GET** /auth/workload/clusters/{cluster}/mappings | List exact workload identity mappings |
| [**listWorkloadTrust**](AuthenticationApi.md#listWorkloadTrust) | **GET** /auth/workload/clusters | List configured workload issuer trust |
| [**loginLocalAdministrator**](AuthenticationApi.md#loginLocalAdministrator) | **POST** /auth/local/login | Sign in with the local bootstrap or explicitly activated recovery account |
| [**logoutBrowserSession**](AuthenticationApi.md#logoutBrowserSession) | **POST** /auth/logout | Logout browser session |
| [**mapWorkloadIdentity**](AuthenticationApi.md#mapWorkloadIdentity) | **POST** /auth/workload/clusters/{cluster}/mappings | Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal |
| [**revokeAPIToken**](AuthenticationApi.md#revokeAPIToken) | **DELETE** /auth/tokens/{token} | Revoke API token |
| [**setOIDCIdentityStatus**](AuthenticationApi.md#setOIDCIdentityStatus) | **PUT** /auth/identities/{principal}/status | Set OIDC identity status |
| [**startOIDCLogin**](AuthenticationApi.md#startOIDCLogin) | **GET** /auth/oidc/login | Start browser OIDC sign-in |


<a id="changeLocalAdministratorPassword"></a>
# **changeLocalAdministratorPassword**
> changeLocalAdministratorPassword(changeLocalAdministratorPasswordRequest, xCSRFToken)

Change local administrator password

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    ChangeLocalAdministratorPasswordRequest changeLocalAdministratorPasswordRequest = new ChangeLocalAdministratorPasswordRequest(); // ChangeLocalAdministratorPasswordRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.changeLocalAdministratorPassword(changeLocalAdministratorPasswordRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#changeLocalAdministratorPassword");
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
| **changeLocalAdministratorPasswordRequest** | [**ChangeLocalAdministratorPasswordRequest**](ChangeLocalAdministratorPasswordRequest.md)|  | |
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
| **204** | Password changed; sign in again |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="completeOIDCLogin"></a>
# **completeOIDCLogin**
> completeOIDCLogin()

OIDC provider callback

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      apiInstance.completeOIDCLogin();
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#completeOIDCLogin");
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
| **303** | Browser session established; redirect to dashboard |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |

<a id="configureOIDCProvider"></a>
# **configureOIDCProvider**
> configureOIDCProvider(configureOIDCProviderRequest, xCSRFToken)

Configure OIDC provider

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    ConfigureOIDCProviderRequest configureOIDCProviderRequest = new ConfigureOIDCProviderRequest(); // ConfigureOIDCProviderRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.configureOIDCProvider(configureOIDCProviderRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#configureOIDCProvider");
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
| **configureOIDCProviderRequest** | [**ConfigureOIDCProviderRequest**](ConfigureOIDCProviderRequest.md)|  | |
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
| **200** | Provider configured; client secret is never returned |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="configureWorkloadTrust"></a>
# **configureWorkloadTrust**
> configureWorkloadTrust(cluster, configureWorkloadTrustRequest, xCSRFToken)

Configure explicit issuer and JWKS trust for a workload trust ID

HTTPS issuer and JWKS URLs only. Supports Kubernetes, cloud provider OIDC and other JWT workloads. Updating trust revokes previously issued workload tokens for that ID.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String cluster = "cluster_example"; // String | 
    ConfigureWorkloadTrustRequest configureWorkloadTrustRequest = new ConfigureWorkloadTrustRequest(); // ConfigureWorkloadTrustRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.configureWorkloadTrust(cluster, configureWorkloadTrustRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#configureWorkloadTrust");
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
| **cluster** | **String**|  | |
| **configureWorkloadTrustRequest** | [**ConfigureWorkloadTrustRequest**](ConfigureWorkloadTrustRequest.md)|  | |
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
| **200** | Trust saved and audited |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="createAPIToken"></a>
# **createAPIToken**
> CreateAPIToken201Response createAPIToken(createAPITokenRequest, xCSRFToken)

Create a personal API token; its value is returned once

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    CreateAPITokenRequest createAPITokenRequest = new CreateAPITokenRequest(); // CreateAPITokenRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      CreateAPIToken201Response result = apiInstance.createAPIToken(createAPITokenRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#createAPIToken");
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
| **createAPITokenRequest** | [**CreateAPITokenRequest**](CreateAPITokenRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**CreateAPIToken201Response**](CreateAPIToken201Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Token issued after its audit record commits |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="disableWorkloadIdentityMapping"></a>
# **disableWorkloadIdentityMapping**
> disableWorkloadIdentityMapping(cluster, mapping, xCSRFToken)

Disable a workload mapping and revoke its active Rivergate tokens

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String cluster = "cluster_example"; // String | 
    String mapping = "mapping_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.disableWorkloadIdentityMapping(cluster, mapping, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#disableWorkloadIdentityMapping");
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
| **cluster** | **String**|  | |
| **mapping** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **204** | Mapping disabled and tokens revoked |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="disableWorkloadTrust"></a>
# **disableWorkloadTrust**
> disableWorkloadTrust(cluster, xCSRFToken)

Disable a workload trust ID and reject its token exchanges

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String cluster = "cluster_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.disableWorkloadTrust(cluster, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#disableWorkloadTrust");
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
| **cluster** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **204** | Trust disabled and issued tokens revoked |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="exchangeWorkloadToken"></a>
# **exchangeWorkloadToken**
> WorkloadToken exchangeWorkloadToken(exchangeWorkloadTokenRequest)

Exchange a trusted workload OIDC JWT for a five-minute Rivergate token

Rivergate validates the exact configured issuer, JWKS signature, audience and time bounds. Authorization requires an active exact OIDC subject mapping or a Kubernetes namespace, ServiceAccount name and UID mapping. The exchange is durably audited before the opaque token is returned. TokenReview is not used. The legacy service_account_token field remains supported for Kubernetes clients.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    ExchangeWorkloadTokenRequest exchangeWorkloadTokenRequest = new ExchangeWorkloadTokenRequest(); // ExchangeWorkloadTokenRequest | 
    try {
      WorkloadToken result = apiInstance.exchangeWorkloadToken(exchangeWorkloadTokenRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#exchangeWorkloadToken");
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
| **exchangeWorkloadTokenRequest** | [**ExchangeWorkloadTokenRequest**](ExchangeWorkloadTokenRequest.md)|  | |

### Return type

[**WorkloadToken**](WorkloadToken.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Opaque bearer token returned once; expires in five minutes |  -  |
| **400** | Request is invalid |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="getBrowserSession"></a>
# **getBrowserSession**
> GetBrowserSession200Response getBrowserSession()

Get the current browser identity

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      GetBrowserSession200Response result = apiInstance.getBrowserSession();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#getBrowserSession");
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

[**GetBrowserSession200Response**](GetBrowserSession200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Active session identity |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |

<a id="getOIDCProviderConfiguration"></a>
# **getOIDCProviderConfiguration**
> getOIDCProviderConfiguration()

Get OIDC provider configuration

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      apiInstance.getOIDCProviderConfiguration();
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#getOIDCProviderConfiguration");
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
| **200** | OIDC metadata without the client secret |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="getOIDCSignInStatus"></a>
# **getOIDCSignInStatus**
> GetOIDCSignInStatus200Response getOIDCSignInStatus()

Check whether browser OIDC sign-in is configured

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      GetOIDCSignInStatus200Response result = apiInstance.getOIDCSignInStatus();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#getOIDCSignInStatus");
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

[**GetOIDCSignInStatus200Response**](GetOIDCSignInStatus200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OIDC sign-in availability without provider credentials |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="grantOIDCSystemAdministrator"></a>
# **grantOIDCSystemAdministrator**
> grantOIDCSystemAdministrator(principal, xCSRFToken)

Grant OIDC system administrator

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String principal = "principal_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.grantOIDCSystemAdministrator(principal, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#grantOIDCSystemAdministrator");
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
| **principal** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **204** | Role granted and normal local login disabled |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Target identity is unavailable |  -  |

<a id="listAPITokens"></a>
# **listAPITokens**
> ListAPITokens200Response listAPITokens()

List the current user&#39;s token metadata

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      ListAPITokens200Response result = apiInstance.listAPITokens();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#listAPITokens");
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

[**ListAPITokens200Response**](ListAPITokens200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Token metadata; token values are never listed |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |

<a id="listRivergateIdentities"></a>
# **listRivergateIdentities**
> listRivergateIdentities()

List rivergate identities

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      apiInstance.listRivergateIdentities();
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#listRivergateIdentities");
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
| **200** | Identity metadata including human or machine kind, exact subject and system administrator status |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="listWorkloadMappings"></a>
# **listWorkloadMappings**
> listWorkloadMappings(cluster)

List exact workload identity mappings

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String cluster = "cluster_example"; // String | 
    try {
      apiInstance.listWorkloadMappings(cluster);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#listWorkloadMappings");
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
| **cluster** | **String**|  | |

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
| **200** | Mappings and machine principal IDs; system administrator only |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="listWorkloadTrust"></a>
# **listWorkloadTrust**
> listWorkloadTrust()

List configured workload issuer trust

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      apiInstance.listWorkloadTrust();
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#listWorkloadTrust");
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
| **200** | Explicit issuer, JWKS URL, audience and status; system administrator only |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="loginLocalAdministrator"></a>
# **loginLocalAdministrator**
> loginLocalAdministrator(loginLocalAdministratorRequest)

Sign in with the local bootstrap or explicitly activated recovery account

The initial password must be changed before privileged requests. After OIDC administrator handoff, login is available only during an operator activated recovery window.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    LoginLocalAdministratorRequest loginLocalAdministratorRequest = new LoginLocalAdministratorRequest(); // LoginLocalAdministratorRequest | 
    try {
      apiInstance.loginLocalAdministrator(loginLocalAdministratorRequest);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#loginLocalAdministrator");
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
| **loginLocalAdministratorRequest** | [**LoginLocalAdministratorRequest**](LoginLocalAdministratorRequest.md)|  | |

### Return type

null (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Browser session cookies set; includes password_change_required |  -  |
| **400** | Request is invalid |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="logoutBrowserSession"></a>
# **logoutBrowserSession**
> logoutBrowserSession(xCSRFToken)

Logout browser session

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.logoutBrowserSession(xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#logoutBrowserSession");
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

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Session revoked |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="mapWorkloadIdentity"></a>
# **mapWorkloadIdentity**
> mapWorkloadIdentity(cluster, mapWorkloadIdentityRequest, xCSRFToken)

Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String cluster = "cluster_example"; // String | 
    MapWorkloadIdentityRequest mapWorkloadIdentityRequest = new MapWorkloadIdentityRequest(); // MapWorkloadIdentityRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.mapWorkloadIdentity(cluster, mapWorkloadIdentityRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#mapWorkloadIdentity");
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
| **cluster** | **String**|  | |
| **mapWorkloadIdentityRequest** | [**MapWorkloadIdentityRequest**](MapWorkloadIdentityRequest.md)|  | |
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
| **201** | Mapping and non-human machine principal created; grant organization policy separately |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="revokeAPIToken"></a>
# **revokeAPIToken**
> revokeAPIToken(token, xCSRFToken)

Revoke API token

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String token = "token_example"; // String | Token identifier, not the token value
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.revokeAPIToken(token, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#revokeAPIToken");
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
| **token** | **String**| Token identifier, not the token value | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **204** | Token revoked |  -  |
| **404** | Resource not found |  -  |

<a id="setOIDCIdentityStatus"></a>
# **setOIDCIdentityStatus**
> setOIDCIdentityStatus(principal, setOIDCIdentityStatusRequest, xCSRFToken)

Set OIDC identity status

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");
    
    // Configure API key authorization: BrowserSession
    ApiKeyAuth BrowserSession = (ApiKeyAuth) defaultClient.getAuthentication("BrowserSession");
    BrowserSession.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //BrowserSession.setApiKeyPrefix("Token");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    String principal = "principal_example"; // String | 
    SetOIDCIdentityStatusRequest setOIDCIdentityStatusRequest = new SetOIDCIdentityStatusRequest(); // SetOIDCIdentityStatusRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.setOIDCIdentityStatus(principal, setOIDCIdentityStatusRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#setOIDCIdentityStatus");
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
| **principal** | **String**|  | |
| **setOIDCIdentityStatusRequest** | [**SetOIDCIdentityStatusRequest**](SetOIDCIdentityStatusRequest.md)|  | |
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
| **204** | Status updated; disabling revokes existing sessions and API tokens |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Identity is unavailable or is the last active OIDC system administrator |  -  |

<a id="startOIDCLogin"></a>
# **startOIDCLogin**
> startOIDCLogin()

Start browser OIDC sign-in

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AuthenticationApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    AuthenticationApi apiInstance = new AuthenticationApi(defaultClient);
    try {
      apiInstance.startOIDCLogin();
    } catch (ApiException e) {
      System.err.println("Exception when calling AuthenticationApi#startOIDCLogin");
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
| **302** | Redirect to configured OIDC provider |  -  |
| **400** | Sign-in host does not match the configured callback host |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

