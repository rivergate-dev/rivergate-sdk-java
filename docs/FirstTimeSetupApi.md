# FirstTimeSetupApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**activateInstallation**](FirstTimeSetupApi.md#activateInstallation) | **POST** /api/v1/setup/complete | Confirm reviewed setup and activate Rivergate |
| [**configureInitialAccessPolicy**](FirstTimeSetupApi.md#configureInitialAccessPolicy) | **POST** /api/v1/setup/access-policy | Configure account creation policy and enabled login methods |
| [**createInitialOrganization**](FirstTimeSetupApi.md#createInitialOrganization) | **POST** /api/v1/setup/organization | Create the initial organization and owner binding |
| [**createInitialSuperAdministrator**](FirstTimeSetupApi.md#createInitialSuperAdministrator) | **POST** /api/v1/setup/admin | Create the initial instance-level Super Admin |
| [**createInstallationSetupSession**](FirstTimeSetupApi.md#createInstallationSetupSession) | **POST** /api/v1/setup/session | Claim the single expiring setup owner session |
| [**getInitialSetupReview**](FirstTimeSetupApi.md#getInitialSetupReview) | **GET** /api/v1/setup/review | Read a sanitized review of setup settings |
| [**getInstallationSetupStatus**](FirstTimeSetupApi.md#getInstallationSetupStatus) | **GET** /api/v1/setup/status | Read public installation and onboarding state |


<a id="activateInstallation"></a>
# **activateInstallation**
> activateInstallation(activateInstallationRequest, xCSRFToken)

Confirm reviewed setup and activate Rivergate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    ActivateInstallationRequest activateInstallationRequest = new ActivateInstallationRequest(); // ActivateInstallationRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.activateInstallation(activateInstallationRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#activateInstallation");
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
| **activateInstallationRequest** | [**ActivateInstallationRequest**](ActivateInstallationRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **200** | Installation is active; initial setup mutations are permanently closed |  -  |
| **400** | Request is invalid |  -  |
| **409** | Mandatory setup steps are incomplete |  -  |

<a id="configureInitialAccessPolicy"></a>
# **configureInitialAccessPolicy**
> configureInitialAccessPolicy(configureInitialAccessPolicyRequest, xCSRFToken)

Configure account creation policy and enabled login methods

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    ConfigureInitialAccessPolicyRequest configureInitialAccessPolicyRequest = new ConfigureInitialAccessPolicyRequest(); // ConfigureInitialAccessPolicyRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.configureInitialAccessPolicy(configureInitialAccessPolicyRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#configureInitialAccessPolicy");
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
| **configureInitialAccessPolicyRequest** | [**ConfigureInitialAccessPolicyRequest**](ConfigureInitialAccessPolicyRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **200** | Access policy saved |  -  |
| **400** | Request is invalid |  -  |
| **409** | Invalid setup transition or provider is not configured |  -  |

<a id="createInitialOrganization"></a>
# **createInitialOrganization**
> createInitialOrganization(createInitialOrganizationRequest, xCSRFToken)

Create the initial organization and owner binding

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    CreateInitialOrganizationRequest createInitialOrganizationRequest = new CreateInitialOrganizationRequest(); // CreateInitialOrganizationRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.createInitialOrganization(createInitialOrganizationRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#createInitialOrganization");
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
| **createInitialOrganizationRequest** | [**CreateInitialOrganizationRequest**](CreateInitialOrganizationRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **201** | Initial organization created |  -  |
| **200** | Initial organization updated before activation |  -  |
| **400** | Request is invalid |  -  |
| **409** | Invalid setup transition or organization slug is unavailable |  -  |

<a id="createInitialSuperAdministrator"></a>
# **createInitialSuperAdministrator**
> createInitialSuperAdministrator(createInitialSuperAdministratorRequest, xCSRFToken)

Create the initial instance-level Super Admin

Requires the active setup cookie, CSRF verifier, an incomplete installation, and a server-side sequential state transition. Password hashes use Argon2id and are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    CreateInitialSuperAdministratorRequest createInitialSuperAdministratorRequest = new CreateInitialSuperAdministratorRequest(); // CreateInitialSuperAdministratorRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.createInitialSuperAdministrator(createInitialSuperAdministratorRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#createInitialSuperAdministrator");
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
| **createInitialSuperAdministratorRequest** | [**CreateInitialSuperAdministratorRequest**](CreateInitialSuperAdministratorRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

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
| **201** | Initial administrator created |  -  |
| **200** | Initial administrator updated before activation |  -  |
| **400** | Request is invalid |  -  |
| **409** | Invalid setup transition or administrator already exists |  -  |

<a id="createInstallationSetupSession"></a>
# **createInstallationSetupSession**
> createInstallationSetupSession()

Claim the single expiring setup owner session

Available only before activation. Sets an installation-scoped HttpOnly setup cookie and a separate CSRF verifier cookie.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    try {
      apiInstance.createInstallationSetupSession();
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#createInstallationSetupSession");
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
| **204** | Setup session established |  -  |
| **409** | Setup is active, closed, or owned by another browser |  -  |

<a id="getInitialSetupReview"></a>
# **getInitialSetupReview**
> getInitialSetupReview()

Read a sanitized review of setup settings

Requires the active setup session. Passwords, OAuth credentials, and key material are never included.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    try {
      apiInstance.getInitialSetupReview();
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#getInitialSetupReview");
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
| **200** | Sanitized administrator, organization, access, and provider status |  -  |
| **401** | Missing, expired, revoked, or invalid credentials |  -  |
| **409** | Setup review is not available at the current step |  -  |

<a id="getInstallationSetupStatus"></a>
# **getInstallationSetupStatus**
> getInstallationSetupStatus()

Read public installation and onboarding state

Returns only sanitized lifecycle flags. PostgreSQL is authoritative; no setup credentials or provider secrets are returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.FirstTimeSetupApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    FirstTimeSetupApi apiInstance = new FirstTimeSetupApi(defaultClient);
    try {
      apiInstance.getInstallationSetupStatus();
    } catch (ApiException e) {
      System.err.println("Exception when calling FirstTimeSetupApi#getInstallationSetupStatus");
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
| **200** | Current infrastructure and onboarding state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

