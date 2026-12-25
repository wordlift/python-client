# MonitorCheckItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**MonitorCheckName**](MonitorCheckName.md) |  | 
**monitor_types** | [**List[ResourceType]**](ResourceType.md) |  | 

## Example

```python
from wordlift_client.models.monitor_check_item import MonitorCheckItem

# TODO update the JSON string below
json = "{}"
# create an instance of MonitorCheckItem from a JSON string
monitor_check_item_instance = MonitorCheckItem.from_json(json)
# print the JSON string representation of the object
print(MonitorCheckItem.to_json())

# convert the object into a dict
monitor_check_item_dict = monitor_check_item_instance.to_dict()
# create an instance of MonitorCheckItem from a dict
monitor_check_item_from_dict = MonitorCheckItem.from_dict(monitor_check_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


