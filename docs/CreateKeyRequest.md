# CreateKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **datetime** | When the key stops working; &#x60;null&#x60; for no expiry. Service clients must set it at most 24 hours ahead. | [optional] 
**name** | **str** | A label for the key. | 
**replaces** | [**KeyReplacement**](KeyReplacement.md) |  | [optional] 
**scopes** | **List[Optional[str]]** | Defaults to &#x60;[\&quot;full\&quot;]&#x60;, the only scope accepted for now (other scopes: 422). | [optional] 

## Example

```python
from wordlift_client.models.create_key_request import CreateKeyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateKeyRequest from a JSON string
create_key_request_instance = CreateKeyRequest.from_json(json)
# print the JSON string representation of the object
print(CreateKeyRequest.to_json())

# convert the object into a dict
create_key_request_dict = create_key_request_instance.to_dict()
# create an instance of CreateKeyRequest from a dict
create_key_request_from_dict = CreateKeyRequest.from_dict(create_key_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


