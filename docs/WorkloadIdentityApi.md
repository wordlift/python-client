# wordlift_client.WorkloadIdentityApi

All URIs are relative to *https://api.wordlift.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete1**](WorkloadIdentityApi.md#delete1) | **DELETE** /accounts/{account_id}/graph-sync/workload-identity | Turn the binding off
[**get11**](WorkloadIdentityApi.md#get11) | **GET** /accounts/{account_id}/graph-sync/workload-identity | Get the binding
[**put**](WorkloadIdentityApi.md#put) | **PUT** /accounts/{account_id}/graph-sync/workload-identity | Turn the binding on, or replace its settings


# **delete1**
> delete1(account_id)

Turn the binding off

Revokes the keys the binding issued. Idempotent: answers 204 when it is off too.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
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

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.WorkloadIdentityApi(api_client)
    account_id = 56 # int | 

    try:
        # Turn the binding off
        await api_instance.delete1(account_id)
    except Exception as e:
        print("Exception when calling WorkloadIdentityApi->delete1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The binding is off. |  -  |
**401** | No valid bearer token. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get11**
> WorkloadIdentityBinding get11(account_id)

Get the binding

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.workload_identity_binding import WorkloadIdentityBinding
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

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.WorkloadIdentityApi(api_client)
    account_id = 56 # int | 

    try:
        # Get the binding
        api_response = await api_instance.get11(account_id)
        print("The response of WorkloadIdentityApi->get11:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkloadIdentityApi->get11: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 

### Return type

[**WorkloadIdentityBinding**](WorkloadIdentityBinding.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The binding, which is on. |  -  |
**401** | No valid bearer token. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | The binding is off, or the account has no graph-sync repository. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put**
> WorkloadIdentityBinding put(account_id, workload_identity_binding_request)

Turn the binding on, or replace its settings

Binds the account's graph-sync repository. Replacing the settings keeps the binding's id, so keys it issued stay valid until they expire; turn it off to revoke them. Records an audit event.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.workload_identity_binding import WorkloadIdentityBinding
from wordlift_client.models.workload_identity_binding_request import WorkloadIdentityBindingRequest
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

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.WorkloadIdentityApi(api_client)
    account_id = 56 # int | 
    workload_identity_binding_request = wordlift_client.WorkloadIdentityBindingRequest() # WorkloadIdentityBindingRequest | 

    try:
        # Turn the binding on, or replace its settings
        api_response = await api_instance.put(account_id, workload_identity_binding_request)
        print("The response of WorkloadIdentityApi->put:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WorkloadIdentityApi->put: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **workload_identity_binding_request** | [**WorkloadIdentityBindingRequest**](WorkloadIdentityBindingRequest.md)|  | 

### Return type

[**WorkloadIdentityBinding**](WorkloadIdentityBinding.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The binding, now on. |  -  |
**401** | No valid bearer token. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | The account has no graph-sync repository. |  -  |
**409** | GitHub now knows the repository&#39;s name by another id, or the binding or repository changed meanwhile. |  -  |
**422** | Invalid body, or GitHub no longer knows the repository. |  -  |
**502** | GitHub could not be asked about the repository. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

