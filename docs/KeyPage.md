# KeyPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[Key]**](Key.md) |  | [optional] 
**next** | **str** | The link to the next page, &#x60;null&#x60; on the last page. | [optional] 
**var_self** | **str** | The link to this page. | [optional] 

## Example

```python
from wordlift_client.models.key_page import KeyPage

# TODO update the JSON string below
json = "{}"
# create an instance of KeyPage from a JSON string
key_page_instance = KeyPage.from_json(json)
# print the JSON string representation of the object
print(KeyPage.to_json())

# convert the object into a dict
key_page_dict = key_page_instance.to_dict()
# create an instance of KeyPage from a dict
key_page_from_dict = KeyPage.from_dict(key_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


