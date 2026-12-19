# Rivergate Java SDK

Typed Java client for Rivergate ANUBIS, HORUS and OSIRIS APIs. The generated APIs cover secrets and versions, project KMS, workload identity, dynamic credentials, certificate authorities and certificates, ACME, DNS providers, observability, operations and recovery.

## Install

Build with Java 17 or newer and Maven:

```sh
mvn install -DskipTests
```

## Use

Exchange a projected Kubernetes ServiceAccount JWT or a trusted OIDC workload JWT for the five-minute Rivergate bearer token. Keep that token in memory and use HTTPS outside loopback.

```java
import dev.rivergate.sdk.ApiClient;
import dev.rivergate.sdk.api.AuthenticationApi;
import dev.rivergate.sdk.api.AnubisSecretsApi;
import dev.rivergate.sdk.model.ExchangeWorkloadTokenRequest;
import dev.rivergate.sdk.model.WorkloadToken;

ApiClient client = new ApiClient();
client.setBasePath("https://rivergate.example.com");

WorkloadToken token = new AuthenticationApi(client).exchangeWorkloadToken(
    new ExchangeWorkloadTokenRequest()
        .clusterId("prod-cluster")
        .workloadToken(projectedOidcJwt));
client.setBearerToken(token.getAccessToken());

var secrets = new AnubisSecretsApi(client);
var page = secrets.listSecrets("org-id", "project-id", "prod", null, 100);
```

For a local HTTP deployment, use only a loopback origin such as `http://127.0.0.1:8080`. Never send workload JWTs or API tokens to a non-loopback HTTP URL. Use the generated API classes for typed requests and responses; `ApiClient` is available for transport customization.

## Generate from the API contract

`spec/openapi.yaml` is the versioned contract snapshot. To regenerate with the pinned OpenAPI Generator 7.28.0 Docker image, run:

```sh
./generate.sh
```

The source contract lives in [`rivergate/api/openapi.yaml`](https://github.com/rivergate-dev/rivergate/blob/main/api/openapi.yaml).
