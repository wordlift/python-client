# wordlift_client.APIKeysApi

All URIs are relative to *https://api.wordlift.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create1**](APIKeysApi.md#create1) | **POST** /accounts/{account_id}/keys | Create a key
[**get21**](APIKeysApi.md#get21) | **GET** /accounts/{account_id}/keys/{key_id} | Get a key
[**list1**](APIKeysApi.md#list1) | **GET** /accounts/{account_id}/key-events | List the key events
[**list1_0**](APIKeysApi.md#list1_0) | **GET** /accounts/{account_id}/keys | List the keys
[**revoke**](APIKeysApi.md#revoke) | **DELETE** /accounts/{account_id}/keys/{key_id} | Revoke a key
[**update1**](APIKeysApi.md#update1) | **PATCH** /accounts/{account_id}/keys/{key_id} | Change a key


# **create1**
> CreatedKey create1(account_id, create_key_request, idempotency_key=idempotency_key)

Create a key

Returns the secret in this response only. Owners and administrators create `live` keys (at most 20 active per account); a `keys.write` service client creates `ephemeral` keys expiring within 24 hours. With `replaces`, rotates a key: the new key works at once and the replaced one stops at `replaces.expires_at` (7 days by default); the original key is never expired this way. Records audit events.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.create_key_request import CreateKeyRequest
from wordlift_client.models.created_key import CreatedKey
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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    create_key_request = wordlift_client.CreateKeyRequest() # CreateKeyRequest | 
    idempotency_key = 'idempotency_key_example' # str | A random UUID generated once per create: a retry with the same key and body within 24 hours replays the response, secret included, instead of creating another key. Not a UUID, or the same key with another body: 400; while the first request runs: 409. (optional)

    try:
        # Create a key
        api_response = await api_instance.create1(account_id, create_key_request, idempotency_key=idempotency_key)
        print("The response of APIKeysApi->create1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling APIKeysApi->create1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **create_key_request** | [**CreateKeyRequest**](CreateKeyRequest.md)|  | 
 **idempotency_key** | **str**| A random UUID generated once per create: a retry with the same key and body within 24 hours replays the response, secret included, instead of creating another key. Not a UUID, or the same key with another body: 400; while the first request runs: 409. | [optional] 

### Return type

[**CreatedKey**](CreatedKey.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The key and its secret; &#x60;Cache-Control: no-store&#x60;. |  -  |
**400** | An &#x60;Idempotency-Key&#x60; that is not a UUID, or one used with another body or account. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account, or no such key in the account. |  -  |
**409** | The account already has 20 active keys, the replaced key is not active, &#x60;replaces.expires_at&#x60; is set for the original key, or a request with this &#x60;Idempotency-Key&#x60; is running. |  -  |
**422** | Invalid body, a scope other than &#x60;full&#x60;, an invalid &#x60;expires_at&#x60;, or a &#x60;replaces.key_id&#x60; that is not a live key or the original key of the account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get21**
> Key get21(account_id, key_id)

Get a key

Never returns the secret.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.key import Key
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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    key_id = 'key_id_example' # str | 

    try:
        # Get a key
        api_response = await api_instance.get21(account_id, key_id)
        print("The response of APIKeysApi->get21:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling APIKeysApi->get21: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **key_id** | **str**|  | 

### Return type

[**Key**](Key.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The key. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account, or no such key in the account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list1**
> KeyEventPage list1(account_id, limit=limit, cursor=cursor, key_id=key_id)

List the key events

Who created, rotated, changed or revoked the account's keys, who exchanged tokens for ephemeral keys and who changed the graph-sync binding, newest first (to the millisecond). The IP address and User-Agent of administrators' events are shown to administrators only.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.key_event_page import KeyEventPage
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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    limit = 20 # int | Page size, 1 to 100. (optional) (default to 20)
    cursor = 'cursor_example' # str | The cursor of the `next` link; omit for the first page. (optional)
    key_id = 'key_id_example' # str | Only the events of this key, e.g. `key_01JEZ8M3Q4X5Y6Z7A8B9C0D1E2`. (optional)

    try:
        # List the key events
        api_response = await api_instance.list1(account_id, limit=limit, cursor=cursor, key_id=key_id)
        print("The response of APIKeysApi->list1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling APIKeysApi->list1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **limit** | **int**| Page size, 1 to 100. | [optional] [default to 20]
 **cursor** | **str**| The cursor of the &#x60;next&#x60; link; omit for the first page. | [optional] 
 **key_id** | **str**| Only the events of this key, e.g. &#x60;key_01JEZ8M3Q4X5Y6Z7A8B9C0D1E2&#x60;. | [optional] 

### Return type

[**KeyEventPage**](KeyEventPage.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of events. |  -  |
**400** | Invalid &#x60;limit&#x60; or &#x60;cursor&#x60;. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list1_0**
> KeyPage list1_0(account_id, limit=limit, cursor=cursor, status=status)

List the keys

Newest first, the account's original (legacy) key last. Never returns secrets.

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.key_page import KeyPage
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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    limit = 20 # int | Page size, 1 to 100. (optional) (default to 20)
    cursor = 'cursor_example' # str | The cursor of the `next` link; omit for the first page. (optional)
    status = 'status_example' # str | Comma-separated statuses to include: `active`, `expired`, `revoked`. Default: all. (optional)

    try:
        # List the keys
        api_response = await api_instance.list1_0(account_id, limit=limit, cursor=cursor, status=status)
        print("The response of APIKeysApi->list1_0:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling APIKeysApi->list1_0: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **limit** | **int**| Page size, 1 to 100. | [optional] [default to 20]
 **cursor** | **str**| The cursor of the &#x60;next&#x60; link; omit for the first page. | [optional] 
 **status** | **str**| Comma-separated statuses to include: &#x60;active&#x60;, &#x60;expired&#x60;, &#x60;revoked&#x60;. Default: all. | [optional] 

### Return type

[**KeyPage**](KeyPage.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A page of keys. |  -  |
**400** | Invalid &#x60;limit&#x60;, &#x60;cursor&#x60; or &#x60;status&#x60;. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account, or no such key in the account. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revoke**
> revoke(account_id, key_id)

Revoke a key

Revokes the key now and purges the gateway's caches of it. Idempotent: `204` again for a revoked key. The key stays readable with `status: revoked`, for audit. The original (legacy) key cannot be revoked yet (`409`).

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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    key_id = 'key_id_example' # str | 

    try:
        # Revoke a key
        await api_instance.revoke(account_id, key_id)
    except Exception as e:
        print("Exception when calling APIKeysApi->revoke: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **key_id** | **str**|  | 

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
**204** | The key is revoked. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account, or no such key in the account. |  -  |
**409** | The original key is still used by WordLift services. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update1**
> Key update1(account_id, key_id, key_patch)

Change a key

A JSON merge-patch (RFC 7396) of `name` and `expires_at`: the expiry may only move earlier, and neither may be removed. Purges the gateway's caches of the key when its expiry changes. Records an audit event. The original (legacy) key cannot be changed yet (`409`).

### Example

* OAuth Authentication (OAuth2):

```python
import wordlift_client
from wordlift_client.models.key import Key
from wordlift_client.models.key_patch import KeyPatch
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
    api_instance = wordlift_client.APIKeysApi(api_client)
    account_id = 56 # int | 
    key_id = 'key_id_example' # str | 
    key_patch = wordlift_client.KeyPatch() # KeyPatch | 

    try:
        # Change a key
        api_response = await api_instance.update1(account_id, key_id, key_patch)
        print("The response of APIKeysApi->update1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling APIKeysApi->update1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **int**|  | 
 **key_id** | **str**|  | 
 **key_patch** | [**KeyPatch**](KeyPatch.md)|  | 

### Return type

[**Key**](Key.md)

### Authorization

[OAuth2](../README.md#OAuth2)

### HTTP request headers

 - **Content-Type**: application/merge-patch+json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The changed key. |  -  |
**401** | No valid credentials. |  -  |
**403** | Not the account&#39;s owner nor an administrator, or a key. |  -  |
**404** | No such account, or no such key in the account. |  -  |
**409** | The key is revoked or expired, or it is the original key. |  -  |
**422** | An invalid name, a &#x60;null&#x60; member, or a later expiry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

