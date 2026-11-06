# WorkspaceModelConfigEntry

A single model reference inside a workspace model's ``config`` list.  Either a built-in model (identified by ``model_name``) or a workspace custom model (``custom_model`` is true and ``custom_model_id`` points at the ``custom_models`` row). ``custom_model_id`` is required for a custom model and dropped for a built-in one, so the serialised entry omits the field entirely unless it applies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**custom_model** | **bool** |  | 
**model_name** | **str** |  | 
**custom_model_id** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.workspace_model_config_entry import WorkspaceModelConfigEntry

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelConfigEntry from a JSON string
workspace_model_config_entry_instance = WorkspaceModelConfigEntry.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelConfigEntry.to_json())

# convert the object into a dict
workspace_model_config_entry_dict = workspace_model_config_entry_instance.to_dict()
# create an instance of WorkspaceModelConfigEntry from a dict
workspace_model_config_entry_from_dict = WorkspaceModelConfigEntry.from_dict(workspace_model_config_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


