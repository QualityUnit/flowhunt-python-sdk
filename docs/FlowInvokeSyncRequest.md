# FlowInvokeSyncRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**human_input** | **str** | The human input | 
**variables** | **Dict[str, object]** | Flow input variables | [optional] 
**timeout_seconds** | **int** | How long to wait for the run to finish, a whole number of seconds from 1 to 120. When it passes, the run is cancelled and the response is HTTP 504. | [optional] [default to 120]

## Example

```python
from flowhunt.models.flow_invoke_sync_request import FlowInvokeSyncRequest

# TODO update the JSON string below
json = "{}"
# create an instance of FlowInvokeSyncRequest from a JSON string
flow_invoke_sync_request_instance = FlowInvokeSyncRequest.from_json(json)
# print the JSON string representation of the object
print(FlowInvokeSyncRequest.to_json())

# convert the object into a dict
flow_invoke_sync_request_dict = flow_invoke_sync_request_instance.to_dict()
# create an instance of FlowInvokeSyncRequest from a dict
flow_invoke_sync_request_from_dict = FlowInvokeSyncRequest.from_dict(flow_invoke_sync_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


