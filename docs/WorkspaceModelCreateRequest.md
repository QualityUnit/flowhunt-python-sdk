# WorkspaceModelCreateRequest

Payload to create a workspace model (``config`` is an ordered model list).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**config** | [**List[WorkspaceModelConfigEntry]**](WorkspaceModelConfigEntry.md) |  | 
**is_default** | **bool** |  | [optional] [default to False]

## Example

```python
from flowhunt.models.workspace_model_create_request import WorkspaceModelCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelCreateRequest from a JSON string
workspace_model_create_request_instance = WorkspaceModelCreateRequest.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelCreateRequest.to_json())

# convert the object into a dict
workspace_model_create_request_dict = workspace_model_create_request_instance.to_dict()
# create an instance of WorkspaceModelCreateRequest from a dict
workspace_model_create_request_from_dict = WorkspaceModelCreateRequest.from_dict(workspace_model_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


