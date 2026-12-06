# WorkloadIdentityBinding

Lets GitHub Actions jobs of the account's graph-sync repository obtain short-lived keys of the account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **int** |  | [optional] 
**allowed_events** | **List[str]** |  | [optional] 
**allowed_refs** | **List[str]** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**created_by** | **str** |  | [optional] 
**id** | **str** | Changes every time the binding is turned on; keys issued through it carry it. | [optional] 
**last_used_at** | **datetime** | When the binding last issued a key, or &#x60;null&#x60;. | [optional] 
**repository_id** | **int** | GitHub&#39;s immutable repository id. | [optional] 
**repository_name** | **str** |  | [optional] 
**token_ttl_seconds** | **int** | Lifetime in seconds of the keys the exchange issues. | [optional] 
**workflow_path** | **str** |  | [optional] 

## Example

```python
from wordlift_client.models.workload_identity_binding import WorkloadIdentityBinding

# TODO update the JSON string below
json = "{}"
# create an instance of WorkloadIdentityBinding from a JSON string
workload_identity_binding_instance = WorkloadIdentityBinding.from_json(json)
# print the JSON string representation of the object
print(WorkloadIdentityBinding.to_json())

# convert the object into a dict
workload_identity_binding_dict = workload_identity_binding_instance.to_dict()
# create an instance of WorkloadIdentityBinding from a dict
workload_identity_binding_from_dict = WorkloadIdentityBinding.from_dict(workload_identity_binding_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


