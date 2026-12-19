# HorusPkiApi

All URIs are relative to *https://localhost:8080*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**bulkIssueCertificates**](HorusPkiApi.md#bulkIssueCertificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates/bulk | Bulk issue certificates |
| [**bulkRenewCertificates**](HorusPkiApi.md#bulkRenewCertificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/bulk-renew | Bulk renew certificates |
| [**checkCertificateOCSPStatus**](HorusPkiApi.md#checkCertificateOCSPStatus) | **POST** /api/v1/public/certificate-authorities/{ca}/ocsp | Check certificate OCSP status |
| [**configureDNSProvider**](HorusPkiApi.md#configureDNSProvider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dns-providers/{providerType} | Configure DNS provider |
| [**configureExternalCAESTEnrollment**](HorusPkiApi.md#configureExternalCAESTEnrollment) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/est | Configure external caest enrollment |
| [**createACMEAccount**](HorusPkiApi.md#createACMEAccount) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | Create ACME account |
| [**createCertificateDiscoveryTarget**](HorusPkiApi.md#createCertificateDiscoveryTarget) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | Create certificate discovery target |
| [**createIntermediateCertificateAuthority**](HorusPkiApi.md#createIntermediateCertificateAuthority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediates | Create intermediate certificate authority |
| [**createOfflineIntermediateRequest**](HorusPkiApi.md#createOfflineIntermediateRequest) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediate-requests | Create offline intermediate request |
| [**createRootCertificateAuthority**](HorusPkiApi.md#createRootCertificateAuthority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | Create root certificate authority |
| [**deleteCertificateDiscoveryTarget**](HorusPkiApi.md#deleteCertificateDiscoveryTarget) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets/{target} | Delete certificate discovery target |
| [**destroyCertificateAuthorityKey**](HorusPkiApi.md#destroyCertificateAuthorityKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/destroy | Destroy certificate authority key |
| [**getACMEHTTP01Challenge**](HorusPkiApi.md#getACMEHTTP01Challenge) | **GET** /.well-known/acme-challenge/{token} | Get acmehttp 01 challenge |
| [**getCertificate**](HorusPkiApi.md#getCertificate) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate} | Get certificate |
| [**getCertificateRevocationList**](HorusPkiApi.md#getCertificateRevocationList) | **GET** /api/v1/public/certificate-authorities/{ca}/crl | Get certificate revocation list |
| [**getPublicCACertificate**](HorusPkiApi.md#getPublicCACertificate) | **GET** /api/v1/public/certificate-authorities/{ca}/certificate | Get public CA certificate |
| [**importExternalCertificateAuthority**](HorusPkiApi.md#importExternalCertificateAuthority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/external | Import external certificate authority |
| [**importOfflineIntermediateCertificate**](HorusPkiApi.md#importOfflineIntermediateCertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests/{request}/import | Import offline intermediate certificate |
| [**issueACMECertificate**](HorusPkiApi.md#issueACMECertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates | Issue ACME certificate |
| [**issueACMECertificateHTTP01OrTLSALPN01**](HorusPkiApi.md#issueACMECertificateHTTP01OrTLSALPN01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates | Issue ACME certificate HTTP 01 or tlsalpn 01 |
| [**issueCertificate**](HorusPkiApi.md#issueCertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates | Issue certificate |
| [**listACMEAccounts**](HorusPkiApi.md#listACMEAccounts) | **GET** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | List ACME accounts |
| [**listCertificateAuthorities**](HorusPkiApi.md#listCertificateAuthorities) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | List certificate authorities |
| [**listCertificateDiscoveryTargets**](HorusPkiApi.md#listCertificateDiscoveryTargets) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | List certificate discovery targets |
| [**listCertificates**](HorusPkiApi.md#listCertificates) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates | List certificates |
| [**listDNSProviders**](HorusPkiApi.md#listDNSProviders) | **GET** /api/v1/organizations/{organization}/projects/{project}/dns-providers | List DNS providers |
| [**listPendingCARequests**](HorusPkiApi.md#listPendingCARequests) | **GET** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests | List pending CA requests |
| [**recoverCompromisedCA**](HorusPkiApi.md#recoverCompromisedCA) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/compromise | Recover compromised CA |
| [**renewACMECertificate**](HorusPkiApi.md#renewACMECertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates/{certificate}/renew | Renew ACME certificate |
| [**renewACMECertificateHTTP01OrTLSALPN01**](HorusPkiApi.md#renewACMECertificateHTTP01OrTLSALPN01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates/{certificate}/renew | Renew ACME certificate HTTP 01 or tlsalpn 01 |
| [**renewCertificate**](HorusPkiApi.md#renewCertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/renew | Renew certificate |
| [**revokeCertificate**](HorusPkiApi.md#revokeCertificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/revoke | Revoke certificate |
| [**rolloverACMEAccountKey**](HorusPkiApi.md#rolloverACMEAccountKey) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/key-rollover | Rollover ACME account key |
| [**rolloverIntermediateCA**](HorusPkiApi.md#rolloverIntermediateCA) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover | Rollover intermediate CA |
| [**rolloverRootCA**](HorusPkiApi.md#rolloverRootCA) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover-root | Rollover root CA |
| [**setCertificateAuthorityStatus**](HorusPkiApi.md#setCertificateAuthorityStatus) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/status | Set certificate authority status |


<a id="bulkIssueCertificates"></a>
# **bulkIssueCertificates**
> HORUSBulkCertificateResultSet bulkIssueCertificates(organization, project, ca, hoRUSBulkIssueInput, xCSRFToken)

Bulk issue certificates

Issues up to 20 CSRs independently and returns one result for each request. The operation is partially successful when some CSR or policy checks fail.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSBulkIssueInput hoRUSBulkIssueInput = new HORUSBulkIssueInput(); // HORUSBulkIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSBulkCertificateResultSet result = apiInstance.bulkIssueCertificates(organization, project, ca, hoRUSBulkIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#bulkIssueCertificates");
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
| **ca** | **String**|  | |
| **hoRUSBulkIssueInput** | [**HORUSBulkIssueInput**](HORUSBulkIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Per-request issuance results |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="bulkRenewCertificates"></a>
# **bulkRenewCertificates**
> HORUSBulkCertificateResultSet bulkRenewCertificates(organization, project, hoRUSBulkRenewInput, xCSRFToken)

Bulk renew certificates

Renews up to 20 certificates independently using replacement CSRs supplied by their key holders.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    HORUSBulkRenewInput hoRUSBulkRenewInput = new HORUSBulkRenewInput(); // HORUSBulkRenewInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSBulkCertificateResultSet result = apiInstance.bulkRenewCertificates(organization, project, hoRUSBulkRenewInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#bulkRenewCertificates");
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
| **hoRUSBulkRenewInput** | [**HORUSBulkRenewInput**](HORUSBulkRenewInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Per-request renewal results |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="checkCertificateOCSPStatus"></a>
# **checkCertificateOCSPStatus**
> File checkCertificateOCSPStatus(ca, body)

Check certificate OCSP status

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String ca = "ca_example"; // String | 
    File body = new File("/path/to/file"); // File | 
    try {
      File result = apiInstance.checkCertificateOCSPStatus(ca, body);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#checkCertificateOCSPStatus");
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
| **ca** | **String**|  | |
| **body** | **File**|  | |

### Return type

[**File**](File.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/ocsp-request
 - **Accept**: application/ocsp-response, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | DER encoded OCSP response |  -  |
| **400** | Request is invalid |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="configureDNSProvider"></a>
# **configureDNSProvider**
> HORUSDNSProvider configureDNSProvider(providerType, organization, project, hoRUSDNSProviderInput, xCSRFToken)

Configure DNS provider

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String providerType = "cloudflare"; // String | 
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    HORUSDNSProviderInput hoRUSDNSProviderInput = new HORUSDNSProviderInput(); // HORUSDNSProviderInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSDNSProvider result = apiInstance.configureDNSProvider(providerType, organization, project, hoRUSDNSProviderInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#configureDNSProvider");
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
| **providerType** | **String**|  | [enum: cloudflare, route53, gcloud, azuredns] |
| **organization** | **String**|  | |
| **project** | **String**|  | |
| **hoRUSDNSProviderInput** | [**HORUSDNSProviderInput**](HORUSDNSProviderInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSDNSProvider**](HORUSDNSProvider.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | DNS provider configured using a reference to an ANUBIS secret |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="configureExternalCAESTEnrollment"></a>
# **configureExternalCAESTEnrollment**
> configureExternalCAESTEnrollment(organization, project, ca, hoRUSESTEnrollmentInput, xCSRFToken)

Configure external caest enrollment

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSESTEnrollmentInput hoRUSESTEnrollmentInput = new HORUSESTEnrollmentInput(); // HORUSESTEnrollmentInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.configureExternalCAESTEnrollment(organization, project, ca, hoRUSESTEnrollmentInput, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#configureExternalCAESTEnrollment");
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
| **ca** | **String**|  | |
| **hoRUSESTEnrollmentInput** | [**HORUSESTEnrollmentInput**](HORUSESTEnrollmentInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | EST enrollment endpoint configured; Basic Auth secret remains in ANUBIS |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createACMEAccount"></a>
# **createACMEAccount**
> HORUSACMEAccount createACMEAccount(organization, project, hoRUSACMEAccountInput, xCSRFToken)

Create ACME account

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    HORUSACMEAccountInput hoRUSACMEAccountInput = new HORUSACMEAccountInput(); // HORUSACMEAccountInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSACMEAccount result = apiInstance.createACMEAccount(organization, project, hoRUSACMEAccountInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#createACMEAccount");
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
| **hoRUSACMEAccountInput** | [**HORUSACMEAccountInput**](HORUSACMEAccountInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSACMEAccount**](HORUSACMEAccount.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | ACME account registered with an ANUBIS protected account key |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createCertificateDiscoveryTarget"></a>
# **createCertificateDiscoveryTarget**
> HORUSCertificateDiscoveryTarget createCertificateDiscoveryTarget(organization, project, createCertificateDiscoveryTargetRequest, xCSRFToken)

Create certificate discovery target

Registers an exact host and port for scheduled TLS certificate inspection. The scanner performs a TLS handshake only and sends no application data.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    CreateCertificateDiscoveryTargetRequest createCertificateDiscoveryTargetRequest = new CreateCertificateDiscoveryTargetRequest(); // CreateCertificateDiscoveryTargetRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateDiscoveryTarget result = apiInstance.createCertificateDiscoveryTarget(organization, project, createCertificateDiscoveryTargetRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#createCertificateDiscoveryTarget");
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
| **createCertificateDiscoveryTargetRequest** | [**CreateCertificateDiscoveryTargetRequest**](CreateCertificateDiscoveryTargetRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateDiscoveryTarget**](HORUSCertificateDiscoveryTarget.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | TLS discovery target registered |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createIntermediateCertificateAuthority"></a>
# **createIntermediateCertificateAuthority**
> HORUSCertificateAuthority createIntermediateCertificateAuthority(organization, project, ca, hoRUSCAInput, xCSRFToken)

Create intermediate certificate authority

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSCAInput hoRUSCAInput = new HORUSCAInput(); // HORUSCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.createIntermediateCertificateAuthority(organization, project, ca, hoRUSCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#createIntermediateCertificateAuthority");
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
| **ca** | **String**|  | |
| **hoRUSCAInput** | [**HORUSCAInput**](HORUSCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created subordinate CA; key reference is not returned |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createOfflineIntermediateRequest"></a>
# **createOfflineIntermediateRequest**
> HORUSCASigningRequest createOfflineIntermediateRequest(organization, project, ca, hoRUSCAInput, xCSRFToken)

Create offline intermediate request

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSCAInput hoRUSCAInput = new HORUSCAInput(); // HORUSCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCASigningRequest result = apiInstance.createOfflineIntermediateRequest(organization, project, ca, hoRUSCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#createOfflineIntermediateRequest");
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
| **ca** | **String**|  | |
| **hoRUSCAInput** | [**HORUSCAInput**](HORUSCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCASigningRequest**](HORUSCASigningRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created protected intermediate key and CSR for offline parent signing |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="createRootCertificateAuthority"></a>
# **createRootCertificateAuthority**
> HORUSCertificateAuthority createRootCertificateAuthority(organization, project, hoRUSCAInput, xCSRFToken)

Create root certificate authority

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    HORUSCAInput hoRUSCAInput = new HORUSCAInput(); // HORUSCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.createRootCertificateAuthority(organization, project, hoRUSCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#createRootCertificateAuthority");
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
| **hoRUSCAInput** | [**HORUSCAInput**](HORUSCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created root CA with public certificate and opaque key reference omitted |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="deleteCertificateDiscoveryTarget"></a>
# **deleteCertificateDiscoveryTarget**
> deleteCertificateDiscoveryTarget(organization, project, target, xCSRFToken)

Delete certificate discovery target

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String target = "target_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.deleteCertificateDiscoveryTarget(organization, project, target, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#deleteCertificateDiscoveryTarget");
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
| **target** | **String**|  | |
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
| **204** | Discovery target and observation removed |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="destroyCertificateAuthorityKey"></a>
# **destroyCertificateAuthorityKey**
> destroyCertificateAuthorityKey(organization, project, ca, xCSRFToken)

Destroy certificate authority key

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.destroyCertificateAuthorityKey(organization, project, ca, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#destroyCertificateAuthorityKey");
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
| **ca** | **String**|  | |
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
| **204** | Encrypted CA private key destroyed; public certificate inventory retained |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="getACMEHTTP01Challenge"></a>
# **getACMEHTTP01Challenge**
> String getACMEHTTP01Challenge(token)

Get acmehttp 01 challenge

Public, short-lived HTTP-01 key authorization. DNS-01 and TLS-ALPN-01 do not use this endpoint.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String token = "token_example"; // String | 
    try {
      String result = apiInstance.getACMEHTTP01Challenge(token);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#getACMEHTTP01Challenge");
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
| **token** | **String**|  | |

### Return type

**String**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Key authorization as plain text |  -  |
| **404** | Resource not found |  -  |

<a id="getCertificate"></a>
# **getCertificate**
> HORUSCertificate getCertificate(organization, project, certificate)

Get certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String certificate = "certificate_example"; // String | 
    try {
      HORUSCertificate result = apiInstance.getCertificate(organization, project, certificate);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#getCertificate");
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
| **certificate** | **String**|  | |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Public X.509 certificate and lifecycle metadata |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="getCertificateRevocationList"></a>
# **getCertificateRevocationList**
> File getCertificateRevocationList(ca)

Get certificate revocation list

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String ca = "ca_example"; // String | 
    try {
      File result = apiInstance.getCertificateRevocationList(ca);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#getCertificateRevocationList");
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
| **ca** | **String**|  | |

### Return type

[**File**](File.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pkix-crl, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | DER encoded X.509 CRL |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="getPublicCACertificate"></a>
# **getPublicCACertificate**
> String getPublicCACertificate(ca)

Get public CA certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://localhost:8080");

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String ca = "ca_example"; // String | 
    try {
      String result = apiInstance.getPublicCACertificate(ca);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#getPublicCACertificate");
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
| **ca** | **String**|  | |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/x-pem-file, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | PEM encoded public CA certificate |  -  |
| **404** | Resource not found |  -  |

<a id="importExternalCertificateAuthority"></a>
# **importExternalCertificateAuthority**
> HORUSCertificateAuthority importExternalCertificateAuthority(organization, project, hoRUSExternalCAInput, xCSRFToken)

Import external certificate authority

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    HORUSExternalCAInput hoRUSExternalCAInput = new HORUSExternalCAInput(); // HORUSExternalCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.importExternalCertificateAuthority(organization, project, hoRUSExternalCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#importExternalCertificateAuthority");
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
| **hoRUSExternalCAInput** | [**HORUSExternalCAInput**](HORUSExternalCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Imported external CA public certificate; no signing key is stored |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="importOfflineIntermediateCertificate"></a>
# **importOfflineIntermediateCertificate**
> HORUSCertificateAuthority importOfflineIntermediateCertificate(organization, project, request, importOfflineIntermediateCertificateRequest, xCSRFToken)

Import offline intermediate certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String request = "request_example"; // String | 
    ImportOfflineIntermediateCertificateRequest importOfflineIntermediateCertificateRequest = new ImportOfflineIntermediateCertificateRequest(); // ImportOfflineIntermediateCertificateRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.importOfflineIntermediateCertificate(organization, project, request, importOfflineIntermediateCertificateRequest, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#importOfflineIntermediateCertificate");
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
| **request** | **String**|  | |
| **importOfflineIntermediateCertificateRequest** | [**ImportOfflineIntermediateCertificateRequest**](ImportOfflineIntermediateCertificateRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Imported the certificate signed for this pending CA request |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="issueACMECertificate"></a>
# **issueACMECertificate**
> HORUSCertificate issueACMECertificate(organization, project, account, provider, hoRUSIssueInput, xCSRFToken)

Issue ACME certificate

DNS-01 issuance uses a configured provider; the API token remains an ANUBIS secret.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String account = "account_example"; // String | 
    String provider = "provider_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.issueACMECertificate(organization, project, account, provider, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#issueACMECertificate");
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
| **account** | **String**|  | |
| **provider** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Issued and verified ACME certificate chain |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="issueACMECertificateHTTP01OrTLSALPN01"></a>
# **issueACMECertificateHTTP01OrTLSALPN01**
> HORUSCertificate issueACMECertificateHTTP01OrTLSALPN01(organization, project, account, hoRUSIssueInput, xCSRFToken)

Issue ACME certificate HTTP 01 or tlsalpn 01

Issues using HTTP-01 or TLS-ALPN-01. HTTP-01 requires public routing of /.well-known/acme-challenge/ to HORUS. TLS-ALPN-01 requires HORUS_TLS_ALPN_ADDR to receive public TCP/443 challenge connections.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String account = "account_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.issueACMECertificateHTTP01OrTLSALPN01(organization, project, account, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#issueACMECertificateHTTP01OrTLSALPN01");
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
| **account** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Issued and verified ACME certificate chain |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="issueCertificate"></a>
# **issueCertificate**
> HORUSCertificate issueCertificate(organization, project, ca, hoRUSIssueInput, xCSRFToken)

Issue certificate

Workload identities may call this operation with certificate.issue permission; CA private keys are never returned.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.issueCertificate(organization, project, ca, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#issueCertificate");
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
| **ca** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Issued public certificate after ANUBIS signing and durable audit |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listACMEAccounts"></a>
# **listACMEAccounts**
> ListACMEAccounts200Response listACMEAccounts(organization, project)

List ACME accounts

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListACMEAccounts200Response result = apiInstance.listACMEAccounts(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listACMEAccounts");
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

[**ListACMEAccounts200Response**](ListACMEAccounts200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Configured ACME accounts |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listCertificateAuthorities"></a>
# **listCertificateAuthorities**
> ListCertificateAuthorities200Response listCertificateAuthorities(organization, project)

List certificate authorities

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListCertificateAuthorities200Response result = apiInstance.listCertificateAuthorities(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listCertificateAuthorities");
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

[**ListCertificateAuthorities200Response**](ListCertificateAuthorities200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Certificate authorities |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listCertificateDiscoveryTargets"></a>
# **listCertificateDiscoveryTargets**
> ListCertificateDiscoveryTargets200Response listCertificateDiscoveryTargets(organization, project)

List certificate discovery targets

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListCertificateDiscoveryTargets200Response result = apiInstance.listCertificateDiscoveryTargets(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listCertificateDiscoveryTargets");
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

[**ListCertificateDiscoveryTargets200Response**](ListCertificateDiscoveryTargets200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Certificate discovery targets |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listCertificates"></a>
# **listCertificates**
> ListCertificates200Response listCertificates(organization, project)

List certificates

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListCertificates200Response result = apiInstance.listCertificates(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listCertificates");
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

[**ListCertificates200Response**](ListCertificates200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Issued certificate inventory |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listDNSProviders"></a>
# **listDNSProviders**
> ListDNSProviders200Response listDNSProviders(organization, project)

List DNS providers

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListDNSProviders200Response result = apiInstance.listDNSProviders(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listDNSProviders");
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

[**ListDNSProviders200Response**](ListDNSProviders200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Configured DNS providers |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="listPendingCARequests"></a>
# **listPendingCARequests**
> ListPendingCARequests200Response listPendingCARequests(organization, project)

List pending CA requests

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    try {
      ListPendingCARequests200Response result = apiInstance.listPendingCARequests(organization, project);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#listPendingCARequests");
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

[**ListPendingCARequests200Response**](ListPendingCARequests200Response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Pending offline CA signing requests |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="recoverCompromisedCA"></a>
# **recoverCompromisedCA**
> recoverCompromisedCA(organization, project, ca, xCSRFToken)

Recover compromised CA

Revokes the CA and descendants, revokes their leaf certificates, destroys managed descendant signing keys, and republishes the parent CRL when available. A compromised root still requires out-of-band trust-store replacement.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.recoverCompromisedCA(organization, project, ca, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#recoverCompromisedCA");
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
| **ca** | **String**|  | |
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
| **204** | Authority marked compromised and affected managed keys destroyed |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="renewACMECertificate"></a>
# **renewACMECertificate**
> HORUSCertificate renewACMECertificate(organization, project, account, provider, certificate, hoRUSIssueInput, xCSRFToken)

Renew ACME certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String account = "account_example"; // String | 
    String provider = "provider_example"; // String | 
    String certificate = "certificate_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.renewACMECertificate(organization, project, account, provider, certificate, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#renewACMECertificate");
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
| **account** | **String**|  | |
| **provider** | **String**|  | |
| **certificate** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Replacement ACME certificate issued and old certificate marked superseded |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="renewACMECertificateHTTP01OrTLSALPN01"></a>
# **renewACMECertificateHTTP01OrTLSALPN01**
> HORUSCertificate renewACMECertificateHTTP01OrTLSALPN01(organization, project, account, certificate, hoRUSIssueInput, xCSRFToken)

Renew ACME certificate HTTP 01 or tlsalpn 01

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String account = "account_example"; // String | 
    String certificate = "certificate_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.renewACMECertificateHTTP01OrTLSALPN01(organization, project, account, certificate, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#renewACMECertificateHTTP01OrTLSALPN01");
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
| **account** | **String**|  | |
| **certificate** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Replacement ACME certificate issued and old certificate marked superseded |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="renewCertificate"></a>
# **renewCertificate**
> HORUSCertificate renewCertificate(organization, project, certificate, hoRUSIssueInput, xCSRFToken)

Renew certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String certificate = "certificate_example"; // String | 
    HORUSIssueInput hoRUSIssueInput = new HORUSIssueInput(); // HORUSIssueInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificate result = apiInstance.renewCertificate(organization, project, certificate, hoRUSIssueInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#renewCertificate");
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
| **certificate** | **String**|  | |
| **hoRUSIssueInput** | [**HORUSIssueInput**](HORUSIssueInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Replacement certificate issued; the prior certificate is marked superseded |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="revokeCertificate"></a>
# **revokeCertificate**
> revokeCertificate(organization, project, certificate, revokeCertificateRequest, xCSRFToken)

Revoke certificate

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String certificate = "certificate_example"; // String | 
    RevokeCertificateRequest revokeCertificateRequest = new RevokeCertificateRequest(); // RevokeCertificateRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.revokeCertificate(organization, project, certificate, revokeCertificateRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#revokeCertificate");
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
| **certificate** | **String**|  | |
| **revokeCertificateRequest** | [**RevokeCertificateRequest**](RevokeCertificateRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Certificate revoked and cached CRL invalidated |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="rolloverACMEAccountKey"></a>
# **rolloverACMEAccountKey**
> rolloverACMEAccountKey(organization, project, account, xCSRFToken)

Rollover ACME account key

Creates a replacement protected key, rolls the registered ACME account key, and retains a recoverable pending key reference across interruptions.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String account = "account_example"; // String | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.rolloverACMEAccountKey(organization, project, account, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#rolloverACMEAccountKey");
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
| **account** | **String**|  | |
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
| **204** | ACME account key rolled over |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="rolloverIntermediateCA"></a>
# **rolloverIntermediateCA**
> HORUSCertificateAuthority rolloverIntermediateCA(organization, project, ca, hoRUSCAInput, xCSRFToken)

Rollover intermediate CA

Creates a new intermediate under the same parent and disables issuance from the old intermediate. Previously issued leaf certificates retain their old chain.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSCAInput hoRUSCAInput = new HORUSCAInput(); // HORUSCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.rolloverIntermediateCA(organization, project, ca, hoRUSCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#rolloverIntermediateCA");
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
| **ca** | **String**|  | |
| **hoRUSCAInput** | [**HORUSCAInput**](HORUSCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Replacement intermediate created and linked to the previous CA |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="rolloverRootCA"></a>
# **rolloverRootCA**
> HORUSCertificateAuthority rolloverRootCA(organization, project, ca, hoRUSCAInput, xCSRFToken)

Rollover root CA

Creates an independent replacement root, links it to the previous root, and disables issuance throughout the old CA hierarchy. Existing certificate chains are unchanged; the operator distributes the replacement root to relying parties out of band. The new root is not cross-signed by the previous one.

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    HORUSCAInput hoRUSCAInput = new HORUSCAInput(); // HORUSCAInput | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      HORUSCertificateAuthority result = apiInstance.rolloverRootCA(organization, project, ca, hoRUSCAInput, xCSRFToken);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#rolloverRootCA");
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
| **ca** | **String**|  | |
| **hoRUSCAInput** | [**HORUSCAInput**](HORUSCAInput.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

[**HORUSCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Replacement root created and old hierarchy disabled |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

<a id="setCertificateAuthorityStatus"></a>
# **setCertificateAuthorityStatus**
> setCertificateAuthorityStatus(organization, project, ca, setCertificateAuthorityStatusRequest, xCSRFToken)

Set certificate authority status

### Example
```java
// Import classes:
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.ApiException;
import dev.rivergate.sdk.Configuration;
import dev.rivergate.sdk.auth.*;
import dev.rivergate.sdk.models.*;
import dev.rivergate.sdk.api.HorusPkiApi;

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

    HorusPkiApi apiInstance = new HorusPkiApi(defaultClient);
    String organization = "organization_example"; // String | 
    String project = "project_example"; // String | 
    String ca = "ca_example"; // String | 
    SetCertificateAuthorityStatusRequest setCertificateAuthorityStatusRequest = new SetCertificateAuthorityStatusRequest(); // SetCertificateAuthorityStatusRequest | 
    String xCSRFToken = "xCSRFToken_example"; // String | Required for cookie-authenticated mutations; not used with bearer tokens.
    try {
      apiInstance.setCertificateAuthorityStatus(organization, project, ca, setCertificateAuthorityStatusRequest, xCSRFToken);
    } catch (ApiException e) {
      System.err.println("Exception when calling HorusPkiApi#setCertificateAuthorityStatus");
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
| **ca** | **String**|  | |
| **setCertificateAuthorityStatusRequest** | [**SetCertificateAuthorityStatusRequest**](SetCertificateAuthorityStatusRequest.md)|  | |
| **xCSRFToken** | **String**| Required for cookie-authenticated mutations; not used with bearer tokens. | [optional] |

### Return type

null (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | CA status updated |  -  |
| **400** | Request is invalid |  -  |
| **403** | Authentication succeeded but the operation is not authorized |  -  |
| **404** | Resource not found |  -  |
| **409** | Resource conflicts with current state |  -  |
| **503** | Dependency unavailable or durable operation could not commit |  -  |

