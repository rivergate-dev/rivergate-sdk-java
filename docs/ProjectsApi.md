# ProjectsApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createProject**](ProjectsApi.md#createProject) | **POST** /api/v1/organizations/{organization}/projects | Create project |
| [**deleteProject**](ProjectsApi.md#deleteProject) | **DELETE** /api/v1/organizations/{organization}/projects/{project} | Delete project |
| [**getDEKReencryption**](ProjectsApi.md#getDEKReencryption) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job} | Read DEK re-encryption progress |
| [**getProject**](ProjectsApi.md#getProject) | **GET** /api/v1/organizations/{organization}/projects/{project} | Get project |
| [**getProjectKeyRotation**](ProjectsApi.md#getProjectKeyRotation) | **GET** /api/v1/organizations/{organization}/projects/{project}/key-rotations/{job} | Read project-key rotation status |
| [**listDEKReencryptionItems**](ProjectsApi.md#listDEKReencryptionItems) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job}/items | List secret versions selected for re-encryption |
| [**listProjects**](ProjectsApi.md#listProjects) | **GET** /api/v1/organizations/{organization}/projects | List projects |
| [**startDEKReencryption**](ProjectsApi.md#startDEKReencryption) | **POST** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions | Start fresh-DEK re-encryption for a project |
| [**startProjectKeyRotation**](ProjectsApi.md#startProjectKeyRotation) | **POST** /api/v1/organizations/{organization}/projects/{project}/key-rotations | Start or resume the current project-key rewrap job |
| [**updateProject**](ProjectsApi.md#updateProject) | **PUT** /api/v1/organizations/{organization}/projects/{project} | Update project |


<a id="createProject"></a>
# **createProject**
> Map&lt;String, Object&gt; createProject(organization, requestBody, xCSRFToken)

Create project

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    Map<String, Object> requestBody = null; // Map<String, Object> | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.createProject(organization, requestBody, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#createProject");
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
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |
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

<a id="deleteProject"></a>
# **deleteProject**
> deleteProject(organization, project, xCSRFToken)

Delete project

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.deleteProject(organization, project, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#deleteProject");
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
| **204** | Project soft-deleted |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |

<a id="getDEKReencryption"></a>
# **getDEKReencryption**
> DEKReencryptionJob getDEKReencryption(organization, project, job)

Read DEK re-encryption progress

Requires project key-management permission. Returns job identifiers and progress counts only.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String job = "job_example"; // String | 
    try {
      DEKReencryptionJob result = apiInstance.getDEKReencryption(organization, project, job);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#getDEKReencryption");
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
| **job** | **String**|  | |

### Return type

[**DEKReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current re-encryption progress |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="getProject"></a>
# **getProject**
> Map&lt;String, Object&gt; getProject(organization, project)

Get project

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      Map<String, Object> result = apiInstance.getProject(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#getProject");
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

<a id="getProjectKeyRotation"></a>
# **getProjectKeyRotation**
> ProjectKeyRotationJob getProjectKeyRotation(organization, project, job)

Read project-key rotation status

Requires project key-management permission. Job state contains key references and progress counts only.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String job = "job_example"; // String | 
    try {
      ProjectKeyRotationJob result = apiInstance.getProjectKeyRotation(organization, project, job);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#getProjectKeyRotation");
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
| **job** | **String**|  | |

### Return type

[**ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Current rotation progress |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listDEKReencryptionItems"></a>
# **listDEKReencryptionItems**
> DEKReencryptionItems listDEKReencryptionItems(organization, project, job, limit, offset)

List secret versions selected for re-encryption

Requires project key-management permission. Returns secret and version identifiers with per-item progress only.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String job = "job_example"; // String | 
    Integer limit = 100; // Integer | 
    Integer offset = 0; // Integer | 
    try {
      DEKReencryptionItems result = apiInstance.listDEKReencryptionItems(organization, project, job, limit, offset);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#listDEKReencryptionItems");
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
| **job** | **String**|  | |
| **limit** | **Integer**|  | [optional] [default to 100] |
| **offset** | **Integer**|  | [optional] [default to 0] |

### Return type

[**DEKReencryptionItems**](DEKReencryptionItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Snapshotted secret versions |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listProjects"></a>
# **listProjects**
> InlineObject listProjects(organization)

List projects

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    try {
      InlineObject result = apiInstance.listProjects(organization);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#listProjects");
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

<a id="startDEKReencryption"></a>
# **startDEKReencryption**
> DEKReencryptionJob startDEKReencryption(organization, project, xCSRFToken, startDEKReencryptionRequest)

Start fresh-DEK re-encryption for a project

Requires project key-management permission. With neither version_ids nor dek_ids, snapshots all stored project versions. Supply version_ids to select logical versions directly, or dek_ids to identify every stored version using a compromised DEK; the two selectors cannot be combined. The job items identify affected secrets and versions. Each envelope is replaced using a fresh DEK and the current crypto mode. Logical version IDs and numbers remain stable; plaintext and key material are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    StartDEKReencryptionRequest startDEKReencryptionRequest = new StartDEKReencryptionRequest(); // StartDEKReencryptionRequest | 
    try {
      DEKReencryptionJob result = apiInstance.startDEKReencryption(organization, project, xCSRFToken, startDEKReencryptionRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#startDEKReencryption");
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
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |
| **startDEKReencryptionRequest** | [**StartDEKReencryptionRequest**](StartDEKReencryptionRequest.md)|  | [optional] |

### Return type

[**DEKReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Re-encryption job accepted |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="startProjectKeyRotation"></a>
# **startProjectKeyRotation**
> ProjectKeyRotationJob startProjectKeyRotation(organization, project, xCSRFToken)

Start or resume the current project-key rewrap job

Requires project key-management permission. Activates a new project key and asynchronously rewraps historical secret DEKs and customer-managed KMS key versions in durable PostgreSQL batches. Data ciphertext and plaintext are not changed or returned; previous keys are retained.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      ProjectKeyRotationJob result = apiInstance.startProjectKeyRotation(organization, project, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#startProjectKeyRotation");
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
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Rotation job accepted |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="updateProject"></a>
# **updateProject**
> Map&lt;String, Object&gt; updateProject(organization, project, requestBody, xCSRFToken)

Update project

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.ProjectsApi;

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

    ProjectsApi apiInstance = new ProjectsApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    Map<String, Object> requestBody = null; // Map<String, Object> | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      Map<String, Object> result = apiInstance.updateProject(organization, project, requestBody, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ProjectsApi#updateProject");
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
| **requestBody** | [**Map&lt;String, Object&gt;**](Object.md)|  | |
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

