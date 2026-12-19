# AnubisDynamicCredentialsApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getDynamicCredentialLease**](AnubisDynamicCredentialsApi.md#getDynamicCredentialLease) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Read lease metadata |
| [**issueDynamicCredential**](AnubisDynamicCredentialsApi.md#issueDynamicCredential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers/{provider}/leases | Issue a dynamic credential with a time-limited lease |
| [**listDynamicCredentialLeases**](AnubisDynamicCredentialsApi.md#listDynamicCredentialLeases) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases | List recent project dynamic credential leases |
| [**listDynamicCredentialProviders**](AnubisDynamicCredentialsApi.md#listDynamicCredentialProviders) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | List dynamic credential providers |
| [**registerDynamicCredentialProvider**](AnubisDynamicCredentialsApi.md#registerDynamicCredentialProvider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | Register a dynamic credential target |
| [**renewDynamicCredential**](AnubisDynamicCredentialsApi.md#renewDynamicCredential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease}/renew | Rotate the password and extend an active lease |
| [**revokeDynamicCredential**](AnubisDynamicCredentialsApi.md#revokeDynamicCredential) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Revoke a lease immediately |


<a id="getDynamicCredentialLease"></a>
# **getDynamicCredentialLease**
> DynamicCredentialLease getDynamicCredentialLease(organization, project, lease)

Read lease metadata

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String lease = "lease_example"; // String | 
    try {
      DynamicCredentialLease result = apiInstance.getDynamicCredentialLease(organization, project, lease);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#getDynamicCredentialLease");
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
| **lease** | **String**|  | |

### Return type

[**DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Lease metadata without credential material |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="issueDynamicCredential"></a>
# **issueDynamicCredential**
> IssuedDynamicCredential issueDynamicCredential(idempotencyKey, organization, project, provider, issueDynamicCredentialRequest, xCSRFToken)

Issue a dynamic credential with a time-limited lease

Requires secret-write permission. The generated password is returned once and never stored by Rivergate. Default duration is 3600 seconds and the hard maximum is 86400 seconds. PostgreSQL login expiry is followed by asynchronous role revocation and session termination; Redis ACL users, MongoDB users and MySQL users are asynchronously removed by the worker.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String provider = "provider_example"; // String | 
    IssueDynamicCredentialRequest issueDynamicCredentialRequest = new IssueDynamicCredentialRequest(); // IssueDynamicCredentialRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      IssuedDynamicCredential result = apiInstance.issueDynamicCredential(idempotencyKey, organization, project, provider, issueDynamicCredentialRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#issueDynamicCredential");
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
| **idempotencyKey** | **String**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | |
| **organization** | **String**|  | |
| **project** | **String**|  | |
| **provider** | **String**|  | |
| **issueDynamicCredentialRequest** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Credential issued after its durable audit event committed |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listDynamicCredentialLeases"></a>
# **listDynamicCredentialLeases**
> DynamicCredentialLeaseItems listDynamicCredentialLeases(organization, project, limit)

List recent project dynamic credential leases

Requires project metadata access. Returns lease lifecycle metadata only; credential passwords are never stored or returned by this operation.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    Integer limit = 100; // Integer | 
    try {
      DynamicCredentialLeaseItems result = apiInstance.listDynamicCredentialLeases(organization, project, limit);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#listDynamicCredentialLeases");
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
| **limit** | **Integer**|  | [optional] [default to 100] |

### Return type

[**DynamicCredentialLeaseItems**](DynamicCredentialLeaseItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Recent lease metadata |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listDynamicCredentialProviders"></a>
# **listDynamicCredentialProviders**
> DynamicCredentialProviderList listDynamicCredentialProviders(organization, project)

List dynamic credential providers

Requires project metadata access. Provider credentials are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      DynamicCredentialProviderList result = apiInstance.listDynamicCredentialProviders(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#listDynamicCredentialProviders");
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

### Return type

[**DynamicCredentialProviderList**](DynamicCredentialProviderList.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Dynamic credential provider metadata; target credentials are never returned. |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="registerDynamicCredentialProvider"></a>
# **registerDynamicCredentialProvider**
> Map&lt;String, Object&gt; registerDynamicCredentialProvider(organization, project, registerDynamicCredentialProviderRequest, xCSRFToken)

Register a dynamic credential target

Requires project key-management permission. Provider configuration is organization-KEK-wrapped and encrypted at rest. PostgreSQL targets are checked for verified TLS, safe parameter logging, and installed provider functions. Redis targets use ACL users restricted to a key prefix and command allowlist. MongoDB users receive database-scoped read or readWrite roles over verified TLS. MySQL users receive database-scoped SELECT, INSERT, UPDATE and DELETE privileges over verified TLS. Lease expiry and revocation require the Rivergate worker.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    RegisterDynamicCredentialProviderRequest registerDynamicCredentialProviderRequest = new RegisterDynamicCredentialProviderRequest(); // RegisterDynamicCredentialProviderRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.registerDynamicCredentialProvider(organization, project, registerDynamicCredentialProviderRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#registerDynamicCredentialProvider");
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
| **registerDynamicCredentialProviderRequest** | [**RegisterDynamicCredentialProviderRequest**](RegisterDynamicCredentialProviderRequest.md)|  | |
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
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="renewDynamicCredential"></a>
# **renewDynamicCredential**
> IssuedDynamicCredential renewDynamicCredential(idempotencyKey, organization, project, lease, issueDynamicCredentialRequest, xCSRFToken)

Rotate the password and extend an active lease

Requires secret-write permission from the lease owner. The replacement password is returned once and is never stored by Rivergate.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String lease = "lease_example"; // String | 
    IssueDynamicCredentialRequest issueDynamicCredentialRequest = new IssueDynamicCredentialRequest(); // IssueDynamicCredentialRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      IssuedDynamicCredential result = apiInstance.renewDynamicCredential(idempotencyKey, organization, project, lease, issueDynamicCredentialRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#renewDynamicCredential");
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
| **idempotencyKey** | **String**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | |
| **organization** | **String**|  | |
| **project** | **String**|  | |
| **lease** | **String**|  | |
| **issueDynamicCredentialRequest** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Renewed credential after its durable audit event committed |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="revokeDynamicCredential"></a>
# **revokeDynamicCredential**
> DynamicCredentialLease revokeDynamicCredential(idempotencyKey, organization, project, lease, xCSRFToken)

Revoke a lease immediately

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisDynamicCredentialsApi;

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

    AnubisDynamicCredentialsApi apiInstance = new AnubisDynamicCredentialsApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | Caller-generated key for safe operation retries; the same key cannot issue a second credential.
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String lease = "lease_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      DynamicCredentialLease result = apiInstance.revokeDynamicCredential(idempotencyKey, organization, project, lease, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisDynamicCredentialsApi#revokeDynamicCredential");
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
| **idempotencyKey** | **String**| Caller-generated key for safe operation retries; the same key cannot issue a second credential. | |
| **organization** | **String**|  | |
| **project** | **String**|  | |
| **lease** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Revoked lease metadata |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

