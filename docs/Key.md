# Key

An API key of the account, without its secret.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**compromised_at** | **datetime** | When GitHub secret scanning found the key in public code; the key still works until it is revoked. &#x60;null&#x60;: not reported. | [optional] 
**created_at** | **datetime** |  | [optional] 
**created_by** | [**KeyActor**](KeyActor.md) |  | [optional] 
**display_hint** | **str** | The start and end of the key, for humans. | [optional] 
**expires_at** | **datetime** | &#x60;null&#x60;: no expiry. | [optional] 
**id** | **str** | &#x60;key_&lt;ULID&gt;&#x60;, or &#x60;key_legacy_&lt;account_id&gt;&#x60; for the account&#39;s original key. | [optional] 
**kind** | **str** | &#x60;live&#x60;, &#x60;ephemeral&#x60; (at most 24 h) or &#x60;legacy&#x60;. | [optional] 
**last_used_at** | **datetime** | Updated at most every 15 minutes. | [optional] 
**name** | **str** | The owner&#39;s label. | [optional] 
**replaces_key_id** | **str** | The key this one replaced, possibly the original key &#x60;key_legacy_&lt;account_id&gt;&#x60;. | [optional] 
**revoked_at** | **datetime** |  | [optional] 
**scopes** | **List[str]** | What the key may do; &#x60;full&#x60; only for now. | [optional] 
**status** | **str** |  | [optional] 

## Example

```python
from wordlift_client.models.key import Key

# TODO update the JSON string below
json = "{}"
# create an instance of Key from a JSON string
key_instance = Key.from_json(json)
# print the JSON string representation of the object
print(Key.to_json())

# convert the object into a dict
key_dict = key_instance.to_dict()
# create an instance of Key from a dict
key_from_dict = Key.from_dict(key_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


