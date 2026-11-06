# WorkspaceOptionResponse

One workspace in the target picker — the switcher's fields, nothing more.  Distinct from :class:`WorkspaceQueueSummaryResponse` on purpose: a picker lists every workspace, including ones with an empty queue, so the queue counters would be meaningless here.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **str** |  | 
**workspace_name** | **str** |  | 
**owner_email** | **str** |  | [optional] 
**owner_name** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.workspace_option_response import WorkspaceOptionResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceOptionResponse from a JSON string
workspace_option_response_instance = WorkspaceOptionResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceOptionResponse.to_json())

# convert the object into a dict
workspace_option_response_dict = workspace_option_response_instance.to_dict()
# create an instance of WorkspaceOptionResponse from a dict
workspace_option_response_from_dict = WorkspaceOptionResponse.from_dict(workspace_option_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


