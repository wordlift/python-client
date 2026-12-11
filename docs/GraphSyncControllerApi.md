# wordlift_client.GraphSyncControllerApi

All URIs are relative to *https://api.wordlift.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create1**](GraphSyncControllerApi.md#create1) | **POST** /accounts/{account_id}/graph-sync | Provision the account&#39;s graph-sync project
[**delete**](GraphSyncControllerApi.md#delete) | **DELETE** /accounts/{account_id}/graph-sync | Remove the graph-sync binding, and with &#x60;delete_project&#x3D;true&#x60; the repository WordLift created
[**get3**](GraphSyncControllerApi.md#get3) | **GET** /accounts/{account_id}/graph-sync | 
[**update**](GraphSyncControllerApi.md#update) | **PUT** /accounts/{account_id}/graph-sync | Update the graph-sync binding, or attach an existing repository


# **create1**
> GraphSyncResponse create1(account_id, graph_sync_request)

Provision the account's graph-sync project

Creates the repository in the graph-sync organization, sets its `WORDLIFT_ACCOUNT_ID` variable and turns the account's workload identity binding on, so that its jobs exchange their OIDC token for short-lived keys: no WordLift key is stored in the repository. When the binding cannot be turned on, the repository is removed again. Bearer token of a user of the account, an administrator or a system client: keys get 403, as they may not turn GitHub access on. While the binding is on, `DELETE` answers 409. Records an audit event.

### Example

* Api Key Authentication (ApiKey):

```python
import wordlift_client
from wordlift_client.models.graph_sync_request import GraphSyncRequest
from wordlift_client.models.graph_sync_response import GraphSyncResponse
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
    api_instance = wordlift_client.GraphSyncControllerApi(api_client)
    account_id = 56 # int | 
    graph_sync_request = wordlift_client.GraphSyncRequest() # GraphSyncRequest | 

    try:
        # Provision the account's graph-sync project
        api_response = await api_instance.create1(account_id, graph_sync_request)
        print("The response of GraphSyncControllerApi->create1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GraphSyncControllerApi->create1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **graph_sync_request** | [**GraphSyncRequest**](GraphSyncRequest.md)|  | 

### Return type

[**GraphSyncResponse**](GraphSyncResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The project was provisioned. |  -  |
**401** | No valid credentials. |  -  |
**403** | A key: keys may not turn GitHub access on. |  -  |
**404** | No such account, the caller is not one of its users, or the project was removed meanwhile (&#x60;graph-sync-not-configured&#x60;). |  -  |
**409** | The account has a graph-sync project already, or the new repository changed meanwhile (&#x60;repository-id-mismatch&#x60;, &#x60;concurrent-change&#x60;); the project was cleaned up. |  -  |
**422** | Invalid request, or GitHub no longer knows the new repository (&#x60;repository-not-found&#x60;); the project was cleaned up. |  -  |
**502** | GitHub or the project generator failed, or the project was left without its binding: the detail says how to finish it. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete**
> delete(account_id, delete_project=delete_project)

Remove the graph-sync binding, and with `delete_project=true` the repository WordLift created

Turn the account's workload identity binding off first (`DELETE .../workload-identity`): provisioning turns it on, and while it is on this answers 409.

### Example

* Api Key Authentication (ApiKey):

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

# Configure API key authorization: ApiKey
configuration.api_key['ApiKey'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['ApiKey'] = 'Bearer'

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.GraphSyncControllerApi(api_client)
    account_id = 56 # int | 
    delete_project = False # bool |  (optional) (default to False)

    try:
        # Remove the graph-sync binding, and with `delete_project=true` the repository WordLift created
        await api_instance.delete(account_id, delete_project=delete_project)
    except Exception as e:
        print("Exception when calling GraphSyncControllerApi->delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **delete_project** | **bool**|  | [optional] [default to False]

### Return type

void (empty response body)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | The binding was removed. |  -  |
**409** | The workload identity binding is on, other accounts use the repository, WordLift did not create it, or it no longer matches the binding. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get3**
> GraphSyncResponse get3(account_id)



### Example

* Api Key Authentication (ApiKey):

```python
import wordlift_client
from wordlift_client.models.graph_sync_response import GraphSyncResponse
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
    api_instance = wordlift_client.GraphSyncControllerApi(api_client)
    account_id = 56 # int | 

    try:
        api_response = await api_instance.get3(account_id)
        print("The response of GraphSyncControllerApi->get3:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GraphSyncControllerApi->get3: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 

### Return type

[**GraphSyncResponse**](GraphSyncResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update**
> GraphSyncResponse update(account_id, graph_sync_request)

Update the graph-sync binding, or attach an existing repository

Updates the account's binding; only administrators and system clients may change `repository_name`. When the account has no binding, they attach the repository `repository_name` of the graph-sync organization as is: no repository, secret or project files are created, and `delete_project=true` never deletes it.

### Example

* Api Key Authentication (ApiKey):

```python
import wordlift_client
from wordlift_client.models.graph_sync_request import GraphSyncRequest
from wordlift_client.models.graph_sync_response import GraphSyncResponse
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
    api_instance = wordlift_client.GraphSyncControllerApi(api_client)
    account_id = 56 # int | 
    graph_sync_request = wordlift_client.GraphSyncRequest() # GraphSyncRequest | 

    try:
        # Update the graph-sync binding, or attach an existing repository
        api_response = await api_instance.update(account_id, graph_sync_request)
        print("The response of GraphSyncControllerApi->update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GraphSyncControllerApi->update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **graph_sync_request** | [**GraphSyncRequest**](GraphSyncRequest.md)|  | 

### Return type

[**GraphSyncResponse**](GraphSyncResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The binding was updated. |  -  |
**201** | The repository was attached; &#x60;Location&#x60; names the binding. |  -  |
**404** | No such account, or no binding and the caller is neither an administrator nor a system client. |  -  |
**409** | Another account of the repository uses &#x60;profile_name&#x60;, or the workload identity binding is on. |  -  |
**422** | Invalid names, or the graph-sync organization has no such repository. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

