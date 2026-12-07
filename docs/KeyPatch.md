# KeyPatch


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **datetime** | An earlier expiry; a time already past expires the key now. It cannot be removed or moved later. | [optional] 
**name** | **str** | A new label for the key. | [optional] 

## Example

```python
from wordlift_client.models.key_patch import KeyPatch

# TODO update the JSON string below
json = "{}"
# create an instance of KeyPatch from a JSON string
key_patch_instance = KeyPatch.from_json(json)
# print the JSON string representation of the object
print(KeyPatch.to_json())

# convert the object into a dict
key_patch_dict = key_patch_instance.to_dict()
# create an instance of KeyPatch from a dict
key_patch_from_dict = KeyPatch.from_dict(key_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


