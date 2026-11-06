# WorkspaceModelResponse

A workspace model as returned by the API.  ``config`` is the ordered list of model references; each entry omits ``custom_model_id`` unless it is a custom model (routes serialise with ``response_model_exclude_none=True``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_model_id** | **str** |  | 
**name** | **str** |  | 
**config** | [**List[WorkspaceModelConfigEntry]**](WorkspaceModelConfigEntry.md) |  | [optional] 
**is_default** | **bool** |  | [optional] [default to False]
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from flowhunt.models.workspace_model_response import WorkspaceModelResponse

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelResponse from a JSON string
workspace_model_response_instance = WorkspaceModelResponse.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelResponse.to_json())

# convert the object into a dict
workspace_model_response_dict = workspace_model_response_instance.to_dict()
# create an instance of WorkspaceModelResponse from a dict
workspace_model_response_from_dict = WorkspaceModelResponse.from_dict(workspace_model_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


