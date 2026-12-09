# wordlift_client.TokenExchangeApi

All URIs are relative to *https://api.wordlift.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**exchange**](TokenExchangeApi.md#exchange) | **POST** /token-exchanges | Exchange a GitHub Actions OIDC token for a key


# **exchange**
> TokenExchangeResponse exchange()

Exchange a GitHub Actions OIDC token for a key

RFC 8693 token exchange: `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token` (GitHub OIDC token with `aud` `https://api.wordlift.io`), `subject_token_type=urn:ietf:params:oauth:token-type:jwt`, `audience=account:<account_id>`, optional `requested_token_type=urn:wordlift:params:oauth:token-type:api-key` and `scope=full`. The account's workload identity binding must accept the token's repository, workflow, ref and event. Returns an ephemeral `wle_` key once, with `Cache-Control: no-store`. At most 60 exchanges per binding per hour.

### Example

* Api Key Authentication (ApiKey):

```python
import wordlift_client
from wordlift_client.models.token_exchange_response import TokenExchangeResponse
from wordlift_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.wordlift.io
# See configuration.py for a list of all supported configuration parameters.
configuration = wordlift_client.Configuration(
    host = "https://api.wordlift.io"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.TokenExchangeApi(api_client)

    try:
        # Exchange a GitHub Actions OIDC token for a key
        api_response = await api_instance.exchange()
        print("The response of TokenExchangeApi->exchange:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TokenExchangeApi->exchange: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**TokenExchangeResponse**](TokenExchangeResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The key. |  -  |
**400** | Problem JSON with the RFC 6749 &#x60;error&#x60;: &#x60;invalid_request&#x60;, &#x60;unsupported_grant_type&#x60;, &#x60;invalid_grant&#x60; (the token does not verify, does not match the binding or was already exchanged), &#x60;invalid_target&#x60; (no binding of the account accepts the token&#39;s repository), &#x60;invalid_scope&#x60;. |  -  |
**415** | The body is not &#x60;application/x-www-form-urlencoded&#x60; (RFC 8693 §2.1), e.g. JSON. |  -  |
**429** | The binding&#39;s hourly limit is reached; see &#x60;Retry-After&#x60;. |  -  |
**503** | GitHub&#39;s keys or the replay guard are unreachable; see &#x60;Retry-After&#x60;. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

