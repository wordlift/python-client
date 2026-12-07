# KeyReplacement

Rotation: the key the new one replaces, which stops working at `replaces.expires_at`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **datetime** | When the replaced key stops working: at most 30 days ahead, default 7 days; a time already past expires it now. Never moves an earlier expiry later. Must be absent for the original key, which stays active until it is revoked (409). | [optional] 
**key_id** | **str** | An active &#x60;live&#x60; key of the account, or its original key &#x60;key_legacy_&lt;account_id&gt;&#x60;. | 

## Example

```python
from wordlift_client.models.key_replacement import KeyReplacement

# TODO update the JSON string below
json = "{}"
# create an instance of KeyReplacement from a JSON string
key_replacement_instance = KeyReplacement.from_json(json)
# print the JSON string representation of the object
print(KeyReplacement.to_json())

# convert the object into a dict
key_replacement_dict = key_replacement_instance.to_dict()
# create an instance of KeyReplacement from a dict
key_replacement_from_dict = KeyReplacement.from_dict(key_replacement_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


