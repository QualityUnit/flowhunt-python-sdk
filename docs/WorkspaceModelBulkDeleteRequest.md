# WorkspaceModelBulkDeleteRequest

Batch delete payload: up to 30 workspace model IDs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | **List[str]** |  | 

## Example

```python
from flowhunt.models.workspace_model_bulk_delete_request import WorkspaceModelBulkDeleteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelBulkDeleteRequest from a JSON string
workspace_model_bulk_delete_request_instance = WorkspaceModelBulkDeleteRequest.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelBulkDeleteRequest.to_json())

# convert the object into a dict
workspace_model_bulk_delete_request_dict = workspace_model_bulk_delete_request_instance.to_dict()
# create an instance of WorkspaceModelBulkDeleteRequest from a dict
workspace_model_bulk_delete_request_from_dict = WorkspaceModelBulkDeleteRequest.from_dict(workspace_model_bulk_delete_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


