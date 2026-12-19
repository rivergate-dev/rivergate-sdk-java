# AnubisKmsApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**confirmKMSKeyDestruction**](AnubisKmsApi.md#confirmKMSKeyDestruction) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/destroy | Confirm delayed key destruction |
| [**createKMSKey**](AnubisKmsApi.md#createKMSKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys | Create a customer managed AES-256-GCM key |
| [**decryptWithKMSKey**](AnubisKmsApi.md#decryptWithKMSKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/decrypt | Decrypt data using a retained or active key version |
| [**destroyKMSKey**](AnubisKmsApi.md#destroyKMSKey) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Request delayed destruction of a disabled KMS key |
| [**encryptWithKMSKey**](AnubisKmsApi.md#encryptWithKMSKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/encrypt | Encrypt data using the active KMS key version |
| [**generateKMSDataKey**](AnubisKmsApi.md#generateKMSDataKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys | Generate a DEK and return plaintext and wrapped copies |
| [**listKMSKeys**](AnubisKmsApi.md#listKMSKeys) | **GET** /api/v1/organizations/{organization}/projects/{project}/kms/keys | List project KMS key metadata |
| [**rotateKMSKey**](AnubisKmsApi.md#rotateKMSKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/rotate | Create and activate a new key version |
| [**setKMSKeyStatus**](AnubisKmsApi.md#setKMSKeyStatus) | **PUT** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Enable or disable a KMS key |
| [**unwrapKMSDataKey**](AnubisKmsApi.md#unwrapKMSDataKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys/decrypt | Unwrap a previously generated DEK |


<a id="confirmKMSKeyDestruction"></a>
# **confirmKMSKeyDestruction**
> KMSKey confirmKMSKeyDestruction(organization, project, key, xCSRFToken)

Confirm delayed key destruction

Requires a different key manager from the requester and a completed 24-hour delay. Wrapped key material is then irreversibly cleared.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSKey result = apiInstance.confirmKMSKeyDestruction(organization, project, key, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#confirmKMSKeyDestruction");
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
| **key** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Destroyed key tombstone |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createKMSKey"></a>
# **createKMSKey**
> KMSKey createKMSKey(organization, project, createKMSKeyRequest, xCSRFToken)

Create a customer managed AES-256-GCM key

Requires project key-management permission. The generated key is wrapped by the project&#39;s active key before PostgreSQL storage.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    CreateKMSKeyRequest createKMSKeyRequest = new CreateKMSKeyRequest(); // CreateKMSKeyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSKey result = apiInstance.createKMSKey(organization, project, createKMSKeyRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#createKMSKey");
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
| **createKMSKeyRequest** | [**CreateKMSKeyRequest**](CreateKMSKeyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Key created |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="decryptWithKMSKey"></a>
# **decryptWithKMSKey**
> DecryptWithKMSKey200Response decryptWithKMSKey(organization, project, key, decryptWithKMSKeyRequest, xCSRFToken)

Decrypt data using a retained or active key version

Requires project key-use permission. Plaintext is returned only after the durable audit event commits.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    DecryptWithKMSKeyRequest decryptWithKMSKeyRequest = new DecryptWithKMSKeyRequest(); // DecryptWithKMSKeyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      DecryptWithKMSKey200Response result = apiInstance.decryptWithKMSKey(organization, project, key, decryptWithKMSKeyRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#decryptWithKMSKey");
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
| **key** | **String**|  | |
| **decryptWithKMSKeyRequest** | [**DecryptWithKMSKeyRequest**](DecryptWithKMSKeyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**DecryptWithKMSKey200Response**](DecryptWithKMSKey200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plaintext as base64 bytes |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="destroyKMSKey"></a>
# **destroyKMSKey**
> KMSDestructionRequest destroyKMSKey(organization, project, key, xCSRFToken)

Request delayed destruction of a disabled KMS key

Starts a 24-hour destruction delay. A different project key manager must confirm after the delay. Re-enabling the key cancels the request. Requires project key-management permission.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSDestructionRequest result = apiInstance.destroyKMSKey(organization, project, key, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#destroyKMSKey");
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
| **key** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSDestructionRequest**](KMSDestructionRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Delayed destruction requested |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="encryptWithKMSKey"></a>
# **encryptWithKMSKey**
> KMSEnvelope encryptWithKMSKey(organization, project, key, kmSEncryptRequest, xCSRFToken)

Encrypt data using the active KMS key version

Requires project key-use permission. Plaintext is accepted only in the request body; returned envelope includes the authenticated encryption context.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    KMSEncryptRequest kmSEncryptRequest = new KMSEncryptRequest(); // KMSEncryptRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSEnvelope result = apiInstance.encryptWithKMSKey(organization, project, key, kmSEncryptRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#encryptWithKMSKey");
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
| **key** | **String**|  | |
| **kmSEncryptRequest** | [**KMSEncryptRequest**](KMSEncryptRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSEnvelope**](KMSEnvelope.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Authenticated ciphertext |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="generateKMSDataKey"></a>
# **generateKMSDataKey**
> KMSDataKey generateKMSDataKey(organization, project, key, xCSRFToken)

Generate a DEK and return plaintext and wrapped copies

Requires project key-use permission. The plaintext key is returned once; Rivergate does not persist it.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSDataKey result = apiInstance.generateKMSDataKey(organization, project, key, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#generateKMSDataKey");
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
| **key** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSDataKey**](KMSDataKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Generated data key |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listKMSKeys"></a>
# **listKMSKeys**
> InlineObject listKMSKeys(organization, project)

List project KMS key metadata

Requires project metadata access. Key material and wrapped key bytes are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      InlineObject result = apiInstance.listKMSKeys(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#listKMSKeys");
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
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="rotateKMSKey"></a>
# **rotateKMSKey**
> KMSKey rotateKMSKey(organization, project, key, xCSRFToken)

Create and activate a new key version

The previous version remains available for decrypting existing ciphertext. Requires project key-management permission.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSKey result = apiInstance.rotateKMSKey(organization, project, key, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#rotateKMSKey");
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
| **key** | **String**|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | New active version |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="setKMSKeyStatus"></a>
# **setKMSKeyStatus**
> KMSKey setKMSKeyStatus(organization, project, key, kmSKeyStatusRequest, xCSRFToken)

Enable or disable a KMS key

Disabling prevents new encryption and decryption operations. Requires project key-management permission.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    KMSKeyStatusRequest kmSKeyStatusRequest = new KMSKeyStatusRequest(); // KMSKeyStatusRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      KMSKey result = apiInstance.setKMSKeyStatus(organization, project, key, kmSKeyStatusRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#setKMSKeyStatus");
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
| **key** | **String**|  | |
| **kmSKeyStatusRequest** | [**KMSKeyStatusRequest**](KMSKeyStatusRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**KMSKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Updated metadata |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="unwrapKMSDataKey"></a>
# **unwrapKMSDataKey**
> UnwrapKMSDataKey200Response unwrapKMSDataKey(organization, project, key, unwrapKMSDataKeyRequest, xCSRFToken)

Unwrap a previously generated DEK

Requires project key-use permission and returns plaintext only after the durable audit event commits.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.AnubisKmsApi;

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

    AnubisKmsApi apiInstance = new AnubisKmsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String key = "key_example"; // String | 
    UnwrapKMSDataKeyRequest unwrapKMSDataKeyRequest = new UnwrapKMSDataKeyRequest(); // UnwrapKMSDataKeyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      UnwrapKMSDataKey200Response result = apiInstance.unwrapKMSDataKey(organization, project, key, unwrapKMSDataKeyRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnubisKmsApi#unwrapKMSDataKey");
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
| **key** | **String**|  | |
| **unwrapKMSDataKeyRequest** | [**UnwrapKMSDataKeyRequest**](UnwrapKMSDataKeyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**UnwrapKMSDataKey200Response**](UnwrapKMSDataKey200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Plaintext DEK as base64 bytes |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

