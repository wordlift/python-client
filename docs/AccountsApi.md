# wordlift_client.AccountsApi

All URIs are relative to *https://api.wordlift.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_account**](AccountsApi.md#get_account) | **GET** /accounts/{id} | Get an account.
[**list_accounts**](AccountsApi.md#list_accounts) | **GET** /accounts | List
[**patch_account**](AccountsApi.md#patch_account) | **PATCH** /accounts/{id} | Patch an account.
[**update_account**](AccountsApi.md#update_account) | **PUT** /accounts/{id} | Update an account.


# **get_account**
> Account get_account(id)

Get an account.

Get the account

### Example

* OAuth Authentication (OAuth2):
* Basic Authentication (BasicAuth):

```python
import wordlift_client
from wordlift_client.models.account import Account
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

# Configure HTTP basic authorization: BasicAuth
configuration = wordlift_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.AccountsApi(api_client)
    id = 56 # int | 

    try:
        # Get an account.
        api_response = await api_instance.get_account(id)
        print("The response of AccountsApi->get_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->get_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**Account**](Account.md)

### Authorization

[OAuth2](../README.md#OAuth2), [BasicAuth](../README.md#BasicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Found |  -  |
**401** | Authentication Failure |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_accounts**
> PageActiveAccount list_accounts(cursor=cursor, limit=limit, can_content_generation=can_content_generation, include_entity_count=include_entity_count, include_all_accounts=include_all_accounts, include_subscription=include_subscription, url=url, ng_dataset_id=ng_dataset_id, package_type=package_type, q=q, user_id=user_id)

List

List the accounts the caller may see, in ascending `id` order. All the filters are combined with AND and are kept in the `next` / `prev` cursors. A request that sends a cursor and filters uses its own filters from the cursor's position, so start a new search without a cursor; a request that sends only a cursor uses the cursor's filters. `include_all_accounts`, `include_entity_count` and `include_subscription` aren't kept: send them with every request.

### Example

* OAuth Authentication (OAuth2):
* Basic Authentication (BasicAuth):

```python
import wordlift_client
from wordlift_client.models.page_active_account import PageActiveAccount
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

# Configure HTTP basic authorization: BasicAuth
configuration = wordlift_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.AccountsApi(api_client)
    cursor = 'cursor_example' # str | The cursor (optional)
    limit = 10 # int | The page size, at least 1. (optional) (default to 10)
    can_content_generation = True # bool | Filter accounts that can or cannot do Content Generation (optional)
    include_entity_count = False # bool | Add entity count data (optional) (default to False)
    include_all_accounts = False # bool | Include all the accounts the user has access to (optional) (default to False)
    include_subscription = False # bool | Include the subscription data (optional) (default to False)
    url = 'url_example' # str | The URL (optional)
    ng_dataset_id = 'ng_dataset_id_example' # str | The dataset id (optional)
    package_type = ['package_type_example'] # List[str] | Keep the accounts whose package type is one of these (repeat the parameter or separate the values with commas). Combined with `can_content_generation` with AND: only the package types matching both are kept. An unknown package type matches no account. (optional)
    q = 'q_example' # str | Case-insensitive search: keep the accounts whose URL or key contains this text (at most 255 characters, the trailing slash is ignored, `%` and `_` match literally). A blank `q` adds no filter. (optional)
    user_id = 56 # int | Keep the accounts of this user. Honoured only for administrators with `include_all_accounts=true`; ignored otherwise, any other caller gets only their own accounts. (optional)

    try:
        # List
        api_response = await api_instance.list_accounts(cursor=cursor, limit=limit, can_content_generation=can_content_generation, include_entity_count=include_entity_count, include_all_accounts=include_all_accounts, include_subscription=include_subscription, url=url, ng_dataset_id=ng_dataset_id, package_type=package_type, q=q, user_id=user_id)
        print("The response of AccountsApi->list_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->list_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **str**| The cursor | [optional] 
 **limit** | **int**| The page size, at least 1. | [optional] [default to 10]
 **can_content_generation** | **bool**| Filter accounts that can or cannot do Content Generation | [optional] 
 **include_entity_count** | **bool**| Add entity count data | [optional] [default to False]
 **include_all_accounts** | **bool**| Include all the accounts the user has access to | [optional] [default to False]
 **include_subscription** | **bool**| Include the subscription data | [optional] [default to False]
 **url** | **str**| The URL | [optional] 
 **ng_dataset_id** | **str**| The dataset id | [optional] 
 **package_type** | [**List[str]**](str.md)| Keep the accounts whose package type is one of these (repeat the parameter or separate the values with commas). Combined with &#x60;can_content_generation&#x60; with AND: only the package types matching both are kept. An unknown package type matches no account. | [optional] 
 **q** | **str**| Case-insensitive search: keep the accounts whose URL or key contains this text (at most 255 characters, the trailing slash is ignored, &#x60;%&#x60; and &#x60;_&#x60; match literally). A blank &#x60;q&#x60; adds no filter. | [optional] 
 **user_id** | **int**| Keep the accounts of this user. Honoured only for administrators with &#x60;include_all_accounts&#x3D;true&#x60;; ignored otherwise, any other caller gets only their own accounts. | [optional] 

### Return type

[**PageActiveAccount**](PageActiveAccount.md)

### Authorization

[OAuth2](../README.md#OAuth2), [BasicAuth](../README.md#BasicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/vnd.wordlift.accounts+json;version=1, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Found |  -  |
**400** | Invalid parameters |  -  |
**401** | Authentication Failure |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **patch_account**
> Account patch_account(id, body)

Patch an account.

Patch an account.

### Example

* OAuth Authentication (OAuth2):
* Basic Authentication (BasicAuth):

```python
import wordlift_client
from wordlift_client.models.account import Account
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

# Configure HTTP basic authorization: BasicAuth
configuration = wordlift_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.AccountsApi(api_client)
    id = 56 # int | 
    body = None # object | 

    try:
        # Patch an account.
        api_response = await api_instance.patch_account(id, body)
        print("The response of AccountsApi->patch_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->patch_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **body** | **object**|  | 

### Return type

[**Account**](Account.md)

### Authorization

[OAuth2](../README.md#OAuth2), [BasicAuth](../README.md#BasicAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Found |  -  |
**401** | Authentication Failure |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_account**
> Account update_account(id, update_account_request)

Update an account.

Update the account

### Example

* OAuth Authentication (OAuth2):
* Basic Authentication (BasicAuth):

```python
import wordlift_client
from wordlift_client.models.account import Account
from wordlift_client.models.update_account_request import UpdateAccountRequest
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

# Configure HTTP basic authorization: BasicAuth
configuration = wordlift_client.Configuration(
    username = os.environ["USERNAME"],
    password = os.environ["PASSWORD"]
)

# Enter a context with an instance of the API client
async with wordlift_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = wordlift_client.AccountsApi(api_client)
    id = 56 # int | 
    update_account_request = wordlift_client.UpdateAccountRequest() # UpdateAccountRequest | 

    try:
        # Update an account.
        api_response = await api_instance.update_account(id, update_account_request)
        print("The response of AccountsApi->update_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AccountsApi->update_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **update_account_request** | [**UpdateAccountRequest**](UpdateAccountRequest.md)|  | 

### Return type

[**Account**](Account.md)

### Authorization

[OAuth2](../README.md#OAuth2), [BasicAuth](../README.md#BasicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Found |  -  |
**401** | Authentication Failure |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

