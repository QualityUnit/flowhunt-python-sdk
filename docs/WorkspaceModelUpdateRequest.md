# WorkspaceModelUpdateRequest

Partial update payload; only provided fields are changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**config** | [**List[WorkspaceModelConfigEntry]**](WorkspaceModelConfigEntry.md) |  | [optional] 
**is_default** | **bool** |  | [optional] 

## Example

```python
from flowhunt.models.workspace_model_update_request import WorkspaceModelUpdateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelUpdateRequest from a JSON string
workspace_model_update_request_instance = WorkspaceModelUpdateRequest.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelUpdateRequest.to_json())

# convert the object into a dict
workspace_model_update_request_dict = workspace_model_update_request_instance.to_dict()
# create an instance of WorkspaceModelUpdateRequest from a dict
workspace_model_update_request_from_dict = WorkspaceModelUpdateRequest.from_dict(workspace_model_update_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


