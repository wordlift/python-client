# KeyEventPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[KeyEvent]**](KeyEvent.md) |  | [optional] 
**next** | **str** | The link to the next page, &#x60;null&#x60; on the last page. | [optional] 
**var_self** | **str** | The link to this page. | [optional] 

## Example

```python
from wordlift_client.models.key_event_page import KeyEventPage

# TODO update the JSON string below
json = "{}"
# create an instance of KeyEventPage from a JSON string
key_event_page_instance = KeyEventPage.from_json(json)
# print the JSON string representation of the object
print(KeyEventPage.to_json())

# convert the object into a dict
key_event_page_dict = key_event_page_instance.to_dict()
# create an instance of KeyEventPage from a dict
key_event_page_from_dict = KeyEventPage.from_dict(key_event_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


