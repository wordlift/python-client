# WorkloadIdentityBindingRequest

The settings of the account's workload identity binding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed_events** | **List[str]** | Events whose jobs may exchange tokens; &#x60;pull_request&#x60; events are never allowed. | [optional] [default to ["schedule","workflow_dispatch","push"]]
**allowed_refs** | **List[str]** | Git refs whose jobs may exchange tokens. | [optional] [default to ["refs/heads/main"]]
**token_ttl_seconds** | **int** | Lifetime in seconds of the keys the exchange issues. | [optional] [default to 21600]
**workflow_path** | **str** | The only workflow whose jobs may exchange tokens. | [optional] [default to '.github/workflows/graph-sync.yml']

## Example

```python
from wordlift_client.models.workload_identity_binding_request import WorkloadIdentityBindingRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkloadIdentityBindingRequest from a JSON string
workload_identity_binding_request_instance = WorkloadIdentityBindingRequest.from_json(json)
# print the JSON string representation of the object
print(WorkloadIdentityBindingRequest.to_json())

# convert the object into a dict
workload_identity_binding_request_dict = workload_identity_binding_request_instance.to_dict()
# create an instance of WorkloadIdentityBindingRequest from a dict
workload_identity_binding_request_from_dict = WorkloadIdentityBindingRequest.from_dict(workload_identity_binding_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


