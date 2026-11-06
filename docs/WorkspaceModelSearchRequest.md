# WorkspaceModelSearchRequest

Optional name filter for listing a workspace's models.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 

## Example

```python
from flowhunt.models.workspace_model_search_request import WorkspaceModelSearchRequest

# TODO update the JSON string below
json = "{}"
# create an instance of WorkspaceModelSearchRequest from a JSON string
workspace_model_search_request_instance = WorkspaceModelSearchRequest.from_json(json)
# print the JSON string representation of the object
print(WorkspaceModelSearchRequest.to_json())

# convert the object into a dict
workspace_model_search_request_dict = workspace_model_search_request_instance.to_dict()
# create an instance of WorkspaceModelSearchRequest from a dict
workspace_model_search_request_from_dict = WorkspaceModelSearchRequest.from_dict(workspace_model_search_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


