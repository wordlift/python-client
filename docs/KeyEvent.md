# KeyEvent

An audit event of the account's keys or graph-sync binding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**actor** | [**KeyActor**](KeyActor.md) |  | [optional] 
**at** | **datetime** |  | [optional] 
**details** | **Dict[str, Optional[object]]** | Event-specific facts, e.g. the key&#39;s kind or the binding&#39;s repository. | [optional] 
**id** | **str** |  | [optional] 
**ip** | **str** | The request&#39;s &#x60;X-Forwarded-For&#x60; chain as received (only the last entries, added by WordLift&#39;s proxies, are trustworthy), else the peer address; &#x60;null&#x60; on administrators&#39; events unless the caller is one. | [optional] 
**key_id** | **str** | The key the event is about; &#x60;null&#x60; for binding events. | [optional] 
**type** | **str** | What happened: &#x60;created&#x60;, &#x60;rotated&#x60;, &#x60;updated&#x60;, &#x60;revoked&#x60;, &#x60;exchanged&#x60;, &#x60;binding_created&#x60;, &#x60;binding_updated&#x60;, &#x60;binding_deleted&#x60;, &#x60;graph_sync_attached&#x60;, &#x60;compromised&#x60; (GitHub secret scanning found the key in public code). Clients must accept other values. | [optional] 
**user_agent** | **str** | &#x60;null&#x60; on administrators&#39; events unless the caller is one. | [optional] 

## Example

```python
from wordlift_client.models.key_event import KeyEvent

# TODO update the JSON string below
json = "{}"
# create an instance of KeyEvent from a JSON string
key_event_instance = KeyEvent.from_json(json)
# print the JSON string representation of the object
print(KeyEvent.to_json())

# convert the object into a dict
key_event_dict = key_event_instance.to_dict()
# create an instance of KeyEvent from a dict
key_event_from_dict = KeyEvent.from_dict(key_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


